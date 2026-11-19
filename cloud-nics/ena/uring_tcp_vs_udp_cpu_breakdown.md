# Where kernel TCP spends more than UDP for small requests (io_uring, ENA, 8 threads)

Local measurements, 2026-11-14. Question: for small open-loop request/response messages on 8
threads, which layers account for TCP's extra CPU over UDP, does it grow with the thread count,
and which part can be removed. Follows [uring_open_loop_tcp_udp.md](uring_open_loop_tcp_udp.md).

## Core findings

- **TCP costs 5 % more CPU per request than UDP** (3.63 vs 3.46 us on the client, 2.94 vs
  2.79 us on the server; +5 to 13 % instructions, +5 % cycles, +45 to 90 % cache misses), with
  one completion per UDP send. Against UDP sends that post no completion the gap is 10 %
  (3.29 / 2.68 us), but such sends leave the application blind to a parked send still reading
  its buffer.
- **TCP's own code is a quarter of the per-request CPU** (0.92 us) against 9 % (0.32 us) for
  UDP. The rest is common: driver and IP about 0.9 to 1.0 us, io_uring plus syscall and
  interrupt entry 1.0 us, the application 0.5 to 0.7 us.
- **The small extra cost becomes a 30 to 35 % higher median only through utilisation**: at 2M
  requests/s the client's 8 cores are about 94 % busy with TCP and 88 to 91 % with UDP.
- **Thread count adds nothing**: one thread at the same per-thread rate costs the same time
  and the same instructions per request, for both protocols.
- **The effective lever is flows per thread, not a knob**: with one flow per thread TCP
  coalesces and is as fast as or faster than UDP at the same rate (25.2 vs 26.0 us median).
- **Socket memory accounting against a memory cgroup is the one removable item** (0.1 us per
  request per node; 2 us of median latency at 2M, more near saturation).

## Conditions

- Two c8gn.2xlarge (8 vCPU, 8 queues), one AZ, cluster placement group, on-demand, AL2023
  kernel 6.12, ENA 2.17.5g. 8 pinned threads per node, one queue each, 128 flows (16 per thread)
  unless stated, 256 B messages, Poisson arrivals at a fixed total rate, copying sends.
- TCP: everything queued for a flow goes out in one send op (bundle), one op outstanding per
  flow; the server returns whatever one receive delivered. UDP: one datagram per message, a
  completion per send (the buffer is reused only after it).
- CPU attribution: both nodes profiled mid-run on all CPUs (wall-clock sampling with call
  chains, 5 s) plus hardware counters (4 s), **interrupt-driven** so that idle time is visible.
  Each sample is assigned to the first network layer found walking its call chain from the
  leaf, so allocation, copy and lock time counts for the layer that called it; ACK-only
  transmissions are counted as one item over their whole path. Share of samples x 8 CPUs /
  rate = us of CPU per request. Two TCP profiles of one configuration agreed within 0.025 us per layer.
- Latency rows are separate runs with NAPI busy polling and no profiler.

## CPU per request by layer (2M requests/s, us)

| layer | client TCP | client UDP | server TCP | server UDP |
| --- | --- | --- | --- | --- |
| protocol send (sendmsg incl. payload copy, build segment/datagram) | 0.309 | 0.250 | 0.234 | 0.183 |
| protocol receive (lookup, state, queue) | 0.139 | 0.069 | 0.152 | 0.172 |
| ACK processing, freeing acknowledged segments | 0.146 | - | 0.134 | - |
| ACK-only packets, whole transmit path | 0.126 | - | 0.012 | - |
| socket memory accounting | 0.097 | 0.005 | 0.118 | 0.016 |
| retransmit and loss-probe timers | 0.062 | - | 0.060 | - |
| cloning each segment for the retransmit queue | 0.038 | - | 0.034 | - |
| IP, qdisc, driver TX, TX completion | 0.436 | 0.419 | 0.425 | 0.566 |
| driver RX, GRO, IP RX | 0.499 | 0.585 | 0.540 | 0.576 |
| wake-up of the ring and copy to user | 0.315 | 0.358 | 0.375 | 0.387 |
| io_uring core, syscall and interrupt entry | 0.961 | 1.059 | 0.715 | 0.697 |
| application and its clock reads | 0.507 | 0.712 | 0.147 | 0.194 |
| total busy | 3.63 | 3.46 | 2.94 | 2.79 |
| instructions per request | 22.4k | 19.9k | 21.3k | 20.3k |
| cache misses per request | 188 | 130 | 176 | 93 |

- Below IP and above the socket TCP is as cheap or cheaper: it receives 0.88 segments per
  request (replies coalesce) where UDP receives one datagram, and one bundle send op covers
  1.1 messages where UDP needs a send op and a completion per datagram.
- The UDP server spends 0.13 us more in IP transmit because it replies on an unconnected
  socket (a route lookup per datagram); a connected socket per peer would remove that.
- Load dependence (TCP, client): 5.04 us per request at 1M requests/s (wake-ups and syscalls
  spread over fewer requests), 3.63 at 2M, 1.94 at 4M (1.5 messages per send, 2.2 per receive).
- One thread at 250k requests/s: TCP 3.61 us and 22.6k instructions per request against 3.63 /
  22.5k on 8 threads; UDP (sends without completions in both) 3.28 / 20.1k against 3.29 / 20.0k.

## ACK-only packets

TCP sent 1.11 segments per request: 0.94 carrying data and 0.16 pure ACKs. 92 % of the pure
ACKs were sent from the receive call, not from segment arrival: Linux acknowledges when a read
empties the socket while small pushed segments are still unacknowledged (`__tcp_cleanup_rbuf`
in 6.12). With one message in flight per flow the next request always carries the ACK and
there are none; with independent arrivals a flow often receives two replies without sending in
between. The fraction stayed at 0.15 to 0.21 per request for 1, 4 and 16 flows per thread. No
knob for it was found.

## What can be removed (8 threads, median / p99 us, busy polling)

| variant | 2M requests/s | 3M requests/s |
| --- | --- | --- |
| TCP, 16 flows per thread | 35.1 / 66.0 | 62.7 / 112 |
| + process in the root cgroup (no memcg socket accounting), isolated | 33.0 / 61.7 | |
| + TCP timestamps off, isolated | 34.6 / 66.0 | |
| + tail loss probe off (tcp_early_retrans 0), isolated | 34.6 / 66.0 | |
| all three together | 32.6 / 60.7 | 55.6 / 101 |
| TCP, 4 flows per thread | 29.8 / 47.9 | |
| TCP, 1 flow per thread | 25.2 / 35.6 | |
| UDP, 16 flows per thread, completion per send | 26.2 / 47.4 | 42.2 / 90.6 |
| UDP, 16 flows per thread, sends without completion | 25.7 / 46.3 | 40.7 / 86.5 |
| UDP, 1 flow per thread, sends without completion | 26.0 / 47.4 | |

- Root cgroup: the accounting item fell from 0.10 / 0.12 to 0.02 us per request (client /
  server); cycles per request fell 0.5 % / 1.7 %. UDP in the root cgroup: unchanged.
- Timestamps and loss probes alone are within run-to-run noise (about 0.5 us).
- Fewer flows per thread raise coalescing (1.06 -> 1.32 messages per send, 1.11 -> 1.66 per
  receive from 16 to 1 flows per thread) and cut segments per request from 1.11 to 0.91 out
  and 0.94 to 0.74 in. Interrupt-driven busy cores at 2M fall from 7.51 / 5.69 to 7.22 / 5.05
  (UDP without send completions: 7.01 / 5.26 regardless of the flow count).

## A larger client (c8gn.4xlarge against the same c8gn.2xlarge server)

The 4xlarge has 16 vCPUs but still 8 queues, so the client stays at 8 threads. This pair sat on
a higher path level (closed-loop single-flow median 25.2 us against 18.0 to 18.3 us), so only
differences within the pair count. Median / p99 us, busy polling:

| client layout | TCP 2M | UDP 2M | TCP 3M | UDP 3M |
| --- | --- | --- | --- | --- |
| 8 threads, IRQs on the threads' cores (as on the 2xlarge) | 41.7 / 73.2 | 33.0 / 53.0 | 69.1 / 118 | 46.8 / 88.6 |
| 8 threads on the extra cores, IRQs on the other 8 | 38.1 / 61.2 | 32.4 / 49.4 | 57.6 / 94.7 | 41.7 / 78.3 |
| 16 threads, two per queue | 37.6 / 72.2 | 31.6 / 50.4 | 57.6 / 124 | 41.7 / 85.5 |

- The unchanged layout reproduces the 2xlarge client above the floor (TCP 16.5 vs 16.6 us,
  UDP 7.8 vs 8.2 us).
- The extra cores take a third off the TCP-UDP gap (8.7 -> 5.7 us at 2M, 22.3 -> 15.9 us at
  3M) but do not close it: interrupt-driven, the thread cores stay 90 % (TCP) / 83 % (UDP)
  busy with interrupts elsewhere, since receive softirq work is replaced by cross-core
  wake-ups (11.6 instead of 7.4 client cores for TCP), and the server runs at 71 to 75 % (TCP)
  against 66 to 67 % (UDP). A client with more queues is needed to take it out of the picture.

## Guidelines

- Expect 5 to 10 % more CPU per small request from TCP at 16 flows per thread, and budget
  latency by utilisation: near 90 % busy that difference is a third of the median.
- Multiplex requests over few connections per thread; that is where TCP wins back its cost.
- Run latency-critical TCP services outside a memory-limited cgroup, or accept 0.1 us per
  request per node.
- A UDP sender that reuses buffers needs the send completion: a send that finds the socket
  buffer full is retried later and reads the buffer again.

## Limits

One instance pair, 256 B, 16 flows per thread for the attribution; one profile per
configuration and protocol. Profiler overhead is in the per-request figures of both protocols.
The application share is this benchmark's generator and echo loop. Receive-side cost of
ACK-only packets on the peer is inside its driver/IP/ACK rows, not separated.
