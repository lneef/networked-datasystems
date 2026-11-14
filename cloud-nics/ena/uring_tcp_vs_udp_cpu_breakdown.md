# Where kernel TCP spends more than UDP for small requests (io_uring, ENA, 8 threads)

Local measurements, 2026-11-14. Question: for small open-loop request/response messages on 8
threads, which layers account for TCP's extra CPU over UDP, does it grow with the thread count,
and which part can be removed. Follows [uring_open_loop_tcp_udp.md](uring_open_loop_tcp_udp.md).

## Core findings

- **TCP costs about 10 % more CPU per request than UDP** (3.63 vs 3.29 us on the client, 2.93
  vs 2.68 us on the server; +7 to 12 % instructions, +6 to 7 % cycles, +40 to 85 % cache misses).
- **TCP's own code is 23 % of the per-request CPU** (0.83 us) against 7 % (0.25 us) for UDP.
  The other three quarters are common: driver and IP 0.9 to 1.0 us, io_uring plus syscall and
  interrupt entry 1.1 us, the application 0.5 to 0.6 us.
- **The extra 10 % becomes a 35 % higher median only through utilisation**: at 2M requests/s
  the client's 8 cores are 94 % busy with TCP and 88 % with UDP.
- **Thread count adds nothing**: one thread at the same per-thread rate costs the same time
  and the same instructions per request, for both protocols.
- **The effective lever is flows per thread, not a knob**: with one flow per thread TCP
  coalesces and is faster than UDP at the same rate (25.2 vs 26.0 us median).
- **Socket memory accounting against a memory cgroup is the one removable item** (0.1 us per
  request per node; 2 us of median latency at 2M, more near saturation).

## Conditions

- Two c8gn.2xlarge (8 vCPU, 8 queues), one AZ, cluster placement group, on-demand, AL2023
  kernel 6.12, ENA 2.17.5g. 8 pinned threads per node, one queue each, 128 flows (16 per thread)
  unless stated, 256 B messages, Poisson arrivals at a fixed total rate, copying sends.
- TCP: everything queued for a flow goes out in one send op (bundle), one op outstanding per
  flow; the server returns whatever one receive delivered. UDP: one datagram per message.
- CPU attribution: both nodes profiled mid-run on all CPUs (wall-clock sampling with call
  chains, 5 s) plus hardware counters (4 s), **interrupt-driven** so that idle time is visible.
  Each sample is assigned to the first network layer found walking its call chain from the
  leaf, so allocation, copy and lock time counts for the layer that called it; ACK-only
  transmissions are counted as one item over their whole path. Share of samples x 8 CPUs /
  rate = us of CPU per request. One profile per configuration; two independent TCP profiles (default
  and root cgroup) agreed within 0.025 us in every layer except the accounting item.
- Latency rows are separate runs with NAPI busy polling and no profiler.

## CPU per request by layer (2M requests/s, us)

| layer | client TCP | client UDP | server TCP | server UDP |
| --- | --- | --- | --- | --- |
| protocol send (sendmsg, build segment/datagram) | 0.230 | 0.164 | 0.213 | 0.168 |
| protocol receive (lookup, state, queue) | 0.141 | 0.072 | 0.145 | 0.104 |
| ACK processing, freeing acknowledged segments | 0.140 | - | 0.133 | - |
| ACK-only packets, whole transmit path | 0.127 | - | 0.013 | - |
| socket memory accounting | 0.098 | 0.010 | 0.121 | 0.017 |
| retransmit and loss-probe timers | 0.058 | - | 0.056 | - |
| cloning each segment for the retransmit queue | 0.038 | - | 0.037 | - |
| IP, qdisc, driver TX, TX completion | 0.442 | 0.418 | 0.434 | 0.569 |
| driver RX, GRO, IP RX | 0.476 | 0.563 | 0.532 | 0.570 |
| wake-up of the ring and copy to user | 0.270 | 0.314 | 0.336 | 0.362 |
| io_uring core, syscall and interrupt entry | 1.095 | 1.109 | 0.755 | 0.670 |
| application and its clock reads | 0.517 | 0.643 | 0.158 | 0.222 |
| total busy | 3.63 | 3.29 | 2.93 | 2.68 |

- Below IP and above the socket TCP is as cheap or cheaper: it receives 0.88 segments per
  request (replies coalesce) where UDP receives one datagram.
- The UDP server spends 0.13 us more in IP transmit because it replies on an unconnected
  socket (a route lookup per datagram); a connected socket per peer would remove that.
- At 1M requests/s both cost more per request (TCP 5.04, UDP 4.24 us on the client) because
  wake-ups and syscalls are spread over fewer requests; at 4M TCP costs 1.94 us (1.5 messages
  per send, 2.2 per receive). One thread at 250k requests/s: TCP 3.61 us and 22.6k
  instructions, UDP 3.28 us and 20.1k, against 3.63 / 22.5k and 3.29 / 20.0k on 8 threads.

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
| UDP, 16 flows per thread | 25.7 / 46.3 | 40.7 / 86.5 |
| UDP, 1 flow per thread | 26.0 / 47.4 | |

- Root cgroup: the accounting item fell from 0.10 / 0.12 to 0.02 us per request (client /
  server); cycles per request fell 0.5 % / 1.7 %, and the client's total stayed at 3.63 us
  within the per-layer noise. UDP in the root cgroup: unchanged (25.5).
- Timestamps and loss probes alone are within run-to-run noise (about 0.5 us).
- Fewer flows per thread raise coalescing (1.06 -> 1.32 messages per send, 1.11 -> 1.66 per
  receive from 16 to 1 flows per thread) and cut segments per request from 1.11 to 0.91 out
  and 0.94 to 0.74 in. Interrupt-driven busy cores at 2M fall from 7.51 / 5.69 to 7.22 / 5.05
  (UDP: 7.01 / 5.26 regardless of the flow count).

## Guidelines

- Expect about 10 % more CPU per small request from TCP at 16 flows per thread, and budget
  latency by utilisation: near 90 % busy a 10 % cost difference doubles the queueing delay.
- Multiplex requests over few connections per thread; that is where TCP wins back its cost.
- Run latency-critical TCP services outside a memory-limited cgroup, or accept 0.1 us per
  request per node.

## Limits

One instance pair, 256 B, 16 flows per thread for the attribution; one profile per
configuration; profiler overhead is in the per-request figures of both protocols. The
application share is this benchmark's generator and echo loop. Receive-side cost of ACK-only
packets on the peer is inside its driver/IP/ACK rows, not separated.
