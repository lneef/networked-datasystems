# Kernel TCP and UDP over io_uring on ENA: open-loop request/response (c8gn.2xlarge)

Local measurements, 2026-11-13/14. Question: what do latency and capacity of small
request/response messages look like when requests arrive on a schedule that ignores replies
(open loop), for kernel TCP and kernel UDP behind io_uring, and what explains the difference.
Closed-loop results are in [uring_tcp_pingpong_latency.md](uring_tcp_pingpong_latency.md) and
[uring_tcp_request_response_scaling.md](uring_tcp_request_response_scaling.md).

## Core findings

- **Pipelined TCP carries far more than its closed-loop figure.** One flow on one busy-polling
  thread carries 2.4M requests/s at a 29.6 us median (p99 45.3) because TCP coalesces queued
  messages (9.8 per send, 13 per receive); the same thread saturates at 350 to 440k round
  trips/s in closed loop. 8 threads carry 8M requests/s (median 123 us).
- **The send strategy decides whether the result is an artifact.** One message per send op with
  one op outstanding per flow caps a thread at 300 to 370k requests/s; sending everything queued
  per op (send bundle, or one plain send over the queued bytes: equal) removes the cap.
- **UDP is about 1 us faster at low load and clearly faster with many flows below saturation**
  (16 flows, 300k requests/s on one thread: 26 us median against 41 for TCP), **but a thread
  saturates at 440 to 540k datagrams/s**, after which datagrams are lost. TCP has no such cliff.
- **The TCP/UDP gap below saturation is modest protocol CPU amplified by queueing**, not slow
  start, not GSO and not the receive mechanism: TCP needs about 0.5 us more CPU per request,
  which at 300k requests/s leaves the client core 6 % idle instead of 12 %.
- **tcp_autocorking plus TX interrupt moderation is a tail hazard** for interrupt-driven
  pipelined small sends (p99 88 us at 20k requests/s).
- **Deferred interrupts with busy polling fail once the thread stops blocking**, and **UDP GRO
  combined with busy polling is harmful**.

## Conditions

- Two c8gn.2xlarge (8 vCPU, 8 queues), eu-west-1, one AZ, cluster placement group, on-demand,
  AL2023 kernel 6.12, ENA 2.17.5g. ICMP reference 27 to 32 us avg in every run.
- Workload: Poisson arrivals at a fixed total rate, each request on a random flow, 256 B.
  Latency = reply time minus scheduled send time, so user-space queueing counts. 10 s after a
  1 s warm-up. The server returns the bytes (TCP: whatever one receive delivered, in one send).
- Both nodes: one pinned thread per queue, DEFER_TASKRUN ring, copying send, rx-usecs 0, IRQ on
  the thread's core, io_uring NAPI busy poll of 1000 us **without** napi_defer_hard_irqs unless
  stated, tcp_autocorking off, flows steered to their thread's queue in both directions.
- UDP: one connected socket per flow on the client, one datagram per message; one SO_REUSEPORT
  socket per server thread selected by interrupt CPU; multishot receive into provided buffers
  on both sides. ENA hashes UDP on the 4-tuple, so port-based steering works as for TCP.
- Resolution: histogram buckets of 0.25 to 0.5 us in the range reported; repeated runs agreed
  to within 1 us at the median (2 us for one message per op).

## Results (median / p99 in us; "k/s" = carried rate when the offered rate was not carried)

| setup, offered requests/s | TCP, all queued per op | TCP, one message per op | UDP, one send per datagram |
| --- | --- | --- | --- |
| 1 flow, 20k | 18.8 / 23.4 | 18.8 / 23.7 | 17.8 / 22.1 |
| 1 flow, 300k | 25.2 / 34.6 | 250k/s | 26.8 / 48.9 |
| 1 flow, 600k | 26.8 / 36.6 | 278k/s | 441k/s, 26 % lost |
| 1 flow, 2.4M | 29.6 / 45.3 | 296k/s | 273k/s |
| 16 flows, 100k | 21.1 / 33.0 | 21.1 / 33.5 | 19.1 / 27.0 |
| 16 flows, 300k | 40.7 / 78.3 | 51.5 / 117 | 26.2 / 48.9 |
| 16 flows, 600k | 95.7 / 157 | 373k/s | 539k/s |
| 16 flows, 1.2M | 127.5 / 204 | 370k/s | 354k/s |
| 8 threads, 128 flows, 2M | 34.0 / 65.3 | 37.1 / 79.4 | 25.5 / 45.3 |
| 8 threads, 128 flows, 4M | 85.5 / 142 | 2.9M/s | 3.2M/s, 19 % lost |
| 8 threads, 128 flows, 8M | 123.4 / 198 | 2.9M/s | 1.8M/s, 77 % lost |

- Closed-loop reference on the same pair: 18.3 us median (1 flow, 55k round trips/s).
- More flows at the same rate are slower for TCP (16 flows 40.7 us against 25.2 us on one flow
  at 300k): messages of different flows share neither a segment nor an op. UDP does not care.
- A separate IRQ core is the fastest 16-flow TCP layout from 300k requests/s (35.6 / 56.6 us at
  300k, 98.8 / 134 us at 1.2M) at 1.5 to 1.8 cores per node.
- io_uring does not order several outstanding sends on one stream socket: a send that cannot
  complete inline is retried after sends issued behind it. A control variant that issued one
  send op per message anyway was equal at low load, worse from 300k requests/s, and delivered
  the stream out of order from 1.2M requests/s on one flow, as expected.
- UDP software GSO (ENA has no UDP segmentation offload) alone changes nothing. GSO plus UDP
  GRO on both nodes, interrupt-driven, is within 2 us of plain datagrams below saturation and
  carries more above it (one flow: 600k at 62 / 121 us, 949k of 1.2M offered; 8 threads: 4M at
  130 / 277 us).

## Why TCP is slower than UDP at 16 flows and 300k requests/s

Measured, not assumed:

- Receive mechanism (incremental): giving TCP the same multishot receive into provided buffers
  on both nodes (the server still with one send outstanding per flow) moved the median from
  40.7 to 36.6 us; UDP 26.2. No change at 100k; 2 to 4 us at 600k and on 8 threads.
- Slow start: every flow sat at cwnd 20, application-limited, with 1 to 2 packets unacked;
  congestion-control code was 0.06 % of the client core.
- GSO: messages are below the MSS, ENA has no TSO, and GSO off left the median unchanged.
- Profile of the client core (interrupt-driven, one 5 s window per protocol):

  | share of the client core | TCP | UDP |
  | --- | --- | --- |
  | send op down to the driver | 36.1 % (1.20 us per request) | 25.8 % (0.86 us) |
  | receive softirq | 29.1 % | 25.2 % |
  | receive op | 16.6 % | 17.1 % |
  | idle | about 5 % | about 12 % |

  TCP-only parts: ACK processing 5.6 % (freeing acknowledged segments 4.1 %), sending ACK-only
  packets 2.6 % (1.085 segments sent per request), stream skb allocation 3.3 %, retransmit and
  loss-probe timers 2 to 3 %. A second profile on another instance pair gave the same shares
  within 2 points.
- Interpretation: the latency above the ~19 us floor is queueing in a client thread at 88 %
  (UDP) or 94 % (TCP) utilisation; halving the idle share roughly doubles it (interrupt-driven
  30.8 vs 41.2 us). At 100k requests/s the gap is 2 us. The load generator itself used 15 to
  20 % of that core, so the one-thread rows are client-limited.

A layer-by-layer attribution on 8 threads is in
[uring_tcp_vs_udp_cpu_breakdown.md](uring_tcp_vs_udp_cpu_breakdown.md).

## Hazards found on the way

- **tcp_autocorking** (default on) holds a small send while an earlier packet of the socket
  awaits its TX completion; with ENA's tx-usecs 64 that is up to 64 us. Interrupt-driven, one
  flow, 20k requests/s: p99 87.6 us, with autocorking off 28.3 us, with tx-usecs 0 28.5 us.
  Busy polling reaps TX completions itself and hides it (p99 25.0 us). TCP_NODELAY does not
  disable autocorking. Closed loop never triggers it.
- **Busy polling with napi_defer_hard_irqs** relies on the thread entering a blocking wait.
  A thread that always has work never polls, so replies wait for the gro_flush_timeout (200 us
  here): 16 flows 66 / 208 us at 300k and 506 / 2146 us at 600k requests/s, against 41 / 78 and
  96 / 157 us without deferral. Without deferral, busy polling degrades to interrupts.
- **UDP GRO under busy polling**: 16 flows at 300k requests/s 163 / 1237 us against 26 / 49
  without GRO; interrupt-driven GRO costs 2 us there. Mechanism not verified.
- **Timed waits in a load generator**: ending the ring wait by its own timeout adds a sleep and
  a timer wake-up, 4.5 us per request at 20k requests/s. A timeout op that ends the busy poll
  as task work, armed 3 us early with a user-space spin to the deadline, brought the open-loop
  median to within 0.5 us of the closed-loop one.

## Guidelines

- For pipelined TCP, send everything queued for a flow per op and wait for its completion; a
  plain send over contiguous buffers does as well as a send bundle.
- Keep few flows per thread when latency matters; coalescing only works within a flow.
- Set `tcp_autocorking=0` (or tx-usecs 0) for interrupt-driven small-message TCP.
- Use busy polling without interrupt deferral unless every thread provably blocks often.
- Use UDP for small requests only with headroom below about 450k datagrams/s per thread, and
  do not combine UDP GRO with busy polling.

## Limits

UDP rows were measured with sends that post no completion. No run recorded a UDP send-buffer
error, so none had a parked send, but that design can transmit a reused buffer; with a completion
per send the medians are 0.2 to 1.5 us higher (16 flows 300k: 27.3 us, 8 threads 2M: 26.2 us).
One instance pair and kernel, 256 B only, 10 s runs. The profile is one window per protocol
with the profiler adding load. UDP losses are excluded from the latency distribution. A first
version of the receive-mechanism comparison and of the profile used a server with several sends
outstanding per flow; both were repeated on a second instance pair with one send outstanding
per flow and agreed within 2 us and 2 points. No DPDK comparison on the same pair.
