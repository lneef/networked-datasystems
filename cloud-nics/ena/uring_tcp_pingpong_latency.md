# Kernel TCP over io_uring on ENA: request/response latency (c8gn.2xlarge)

Local measurements, 2026-11-13. Question: how low does the round-trip time of a small message get
with kernel TCP driven by io_uring between two instances, and which knobs move it. The throughput
recipe of [uring_tcp_line_rate.md](uring_tcp_line_rate.md) is the starting point.

## Core findings

- **17.8 us median, 16.4 us minimum round trip for a 64 B message** (17.0 / 15.7 us at 16 B,
  18.3 / 16.7 us at 1 KiB), one flow, one message in flight, one busy core per node.
- **Distance to DPDK is not measured.** The only DPDK reference is a 64 B UDP ping-pong at 12.0 us
  median on c8gn.4xlarge in other regions ([first_packet_latency.md](first_packet_latency.md)),
  which would put kernel TCP about 6 us above. That compares different instance sizes, regions
  and instance pairs, and the path floor alone differs by about 1 us between good pairs and by
  13 us between path levels ([placement_rtt_floor.md](placement_rtt_floor.md)). Run DPDK on the
  same pair before quoting a gap.
- **The throughput recipe unchanged gives 24.7 us median.** Three changes account for the gap, in
  this order of size: where the receive interrupt runs, NAPI busy polling, copy instead of
  zero-copy send.
- **Placement inverts relative to bulk transfer, but only at low load.** With one to four
  messages in flight the RX interrupt belongs on the thread's core; once the thread saturates, a
  separate IRQ core wins again because it adds capacity.
- **One thread saturates at 430 to 444k small round trips per second** (NAPI busy poll, 64 B).
  Up to 4 flows the 18.3 us median is unchanged; beyond saturation latency is queueing.
- **Threads scale linearly up to the device's queue count**: 8 threads on an 8-vCPU node carry
  3.16M round trips/s (256 B, 128 flows, median 41 us), or 1.68M at a 19 us median with four
  flows per thread.
- **io_uring NAPI busy polling is the step that gets below 18 us.** It beats an interrupt-driven
  blocking wait by 2.3 us and a user-space spin on the completion queue by 1 us.
- **Zero-copy send does not pay for small messages** and couples the receive path to TX
  completion interrupts.
- **ENA's default adaptive RX moderation must be switched off**: it leaves a closed-loop
  request/response flow stuck at 69 or 131 us in a fraction of runs.
- **Congestion control is irrelevant here**: cubic, reno and BBR are identical.

## Conditions

- Two c8gn.2xlarge (8 vCPU, Graviton4), eu-west-1, same AZ, cluster placement group, spot.
  AL2023 kernel 6.12, ENA 2.17.5g, MTU 9001, 8 queues. Driver defaults: adaptive RX on,
  rx-usecs 20, tx-usecs 64. 2xlarge is a burst ("up to") size
  ([nitro_card_sharing.md](nitro_card_sharing.md)); the load here is under 0.1 Gbit/s and no
  allowance counter moved.
- Workload: one TCP connection, TCP_NODELAY. The client writes a counter into the message and
  sends it, the server returns the same bytes, the client checks the counter and sends the next.
  RTT = time between consecutive replies seen by the client application, so it includes both
  nodes' turnaround. 20 s per run after a 1 s warm-up (which also absorbs the first-packet cost).
- Both nodes: one pinned thread, its own ring with DEFER_TASKRUN | SINGLE_ISSUER, plain `recv`
  with MSG_WAITALL, RSS restricted to one queue, identity IRQ affinity and XPS
  ([ena_steering.md](ena_steering.md)).
- Resolution: percentiles from a histogram with 0.25 us buckets in this range. Identical runs on
  one instance pair repeated to the same bucket (4 of 4 at 17.8, 2 of 2 at 20.1, 4 of 4 at 24.7),
  so differences of one bucket are at the limit and are called "within noise" below.

## Results

Median / minimum / p99 RTT in us, first instance pair. Each row adds one change to the row above
(incremental), except where a row names its own baseline.

| configuration | p50 | min | p99 |
| --- | --- | --- | --- |
| throughput recipe, 1 KiB: `send_zc`, RX IRQ on another core, blocking wait, rx-usecs 0 | 24.7 | 20.4 | 28.3 |
| + RX IRQ on the thread's own core | 20.6 | 19.3 | 23.9 |
| + 64 B message and copying send (2 runs) | 20.1 | 18.7 to 18.9 | 22.4 |
| + user-space spin on the completion queue | 18.8 | 17.3 | 21.1 |
| NAPI busy poll instead of the spin (4 runs) | 17.8 | 16.4 to 16.5 | 20.1 |
| NAPI busy poll, 16 B (3 runs) | 17.0 to 17.3 | 15.7 to 15.8 | 19.3 |
| NAPI busy poll, 1 KiB (2 runs) | 18.3 | 16.7 to 16.8 | 21.6 |

A second instance pair in another AZ reproduced the ranking at +0.3 to +0.8 us (25.0 / 20.6 /
18.6 for recipe / interrupt-driven copy / NAPI at 64 B). p99.99 is 23 to 41 us in every
configuration above; the tail is not where the configurations differ.

## What each change does

- **Interrupt on the thread's core (24.7 -> 20.6, isolated, same message and send path).** With
  one message in flight the thread is asleep when the reply arrives, so the socket-backlog
  hand-off that makes separate cores cheaper for bulk receive never happens; a separate IRQ core
  only adds a cross-core wake-up. It also moves TX completions and RX onto one queue.
- **NAPI busy poll (20.1 -> 17.8 over interrupt-driven, 18.8 -> 17.8 over spin; same message and
  copy send).** `IORING_REGISTER_NAPI` with a busy-poll time longer than the reply gap makes the
  blocking wait poll the socket's NIC queue from the waiting thread, so the reply is processed in
  thread context with no interrupt, softirq or wake-up. On 6.12 the queue is picked up
  automatically when a recv arms its poll, and polling a queue owned by another core works
  equally. From reading the 6.12 wait path (not measured): the busy loop only runs in a blocking
  wait, a zero-wait `io_uring_enter` returns before it.
- **Deferring the hard interrupt is optional.** `napi_defer_hard_irqs=2` with
  `gro_flush_timeout=200000` and prefer-busy-poll brought NIC interrupts from one per round trip
  to zero but left the RTT unchanged (17.8 both). It adds about one 220 us outlier per run (the
  flush timer); without it the maximum was 75 us. With deferral, a busy-poll time shorter than
  the reply gap is harmful (50 us: p99 255 us).
- **Copy instead of zero copy (mean RTT, same everything else):** 64 B interrupt-driven 20.1 vs
  20.4; 1 KiB interrupt-driven 20.6 vs 20.7 (no difference); 64 B NAPI 17.8 to 18.0 vs 18.4;
  1 KiB NAPI 18.5 vs 18.8. The copying send used IOSQE_CQE_SKIP_SUCCESS with MSG_WAITALL, so a
  round trip is one `io_uring_enter` and one completion.
- **Zero-copy hazard.** A `send_zc` buffer is released by its notification, which waits for the
  TX completion interrupt as well as the ACK. With tx-usecs 64 and a 25 us round trip, completions
  arrive in batches of two to three sends. With two buffers per flow the next recv waited for a
  notification in more than half of the round trips and the median rose to 32.4 us (p90 44.8).
  With three buffers a third of the round trips still waited, but the notification came before
  the reply and the RTT was unaffected. tx-usecs 0 removes the waits without changing the RTT.
- **Message size (NAPI, copy send, mean RTT).** 16 B 17.2, 32 B 18.0, 64 B 17.9, 1 KiB 18.5 us:
  16 B is 0.7 us faster than 32 B and 64 B, which are equal. A 16 B message makes an 82 B frame, under the 96 B that ENA sends inline in the LLQ
  descriptor; 32 B makes 98 B. That this threshold is the cause is a deduction, not tested.

## Under load: 1 to 64 flows on one thread per node

Same setup, one message in flight per flow, all flows on one thread and one queue per node, 10 s
runs on a further (on-demand) pair. Cells: thousand round trips/s, median / p99 RTT in us.

| configuration (64 B) | 1 flow | 4 flows | 16 flows | 64 flows |
| --- | --- | --- | --- | --- |
| NAPI busy poll, copy send | 54, 18.3 / 20.4 | 218, 18.3 / 20.9 | 405, 40.2 / 51.5 | 430 to 444, 144 to 149 / 151 to 155 |
| NAPI busy poll, `send_zc` | 53, 18.6 / 20.6 | 213, 18.6 / 21.1 | 375, 42.8 / 56.6 | 398, 161 / 167 |
| completion-queue spin, copy | 52, 19.1 / 21.1 | 198, 19.8 / 24.2 | 355, 44.3 / 67.1 | 372, 179 / 247 |
| interrupt-driven, IRQ on thread core, copy | 49, 20.1 / 22.1 | 172, 23.2 / 28.0 | 341, 45.3 / 72.2 | 362 to 364, 185 / 243 to 245 |
| interrupt-driven, IRQ on another core, copy | 41, 24.2 / 26.8 | 161, 24.4 / 30.6 | 398, 39.7 / 58.1 | 518 to 521, 146 to 149 / 169 to 171 |
| interrupt-driven, adaptive RX moderation | 49, 20.4 / 22.4 | 58, 69.1 / 71.2 | 211, 69.1 / 138 | 293, 208 / 358 |

The 64-flow cells with a range are two runs; all others are single runs, so read differences
under about 3 % as noise (the spread of the repeated NAPI cell).

- **NAPI busy poll keeps its lead on one core at every load**: +10, +27, +19 and +18 to 22 %
  round trips/s over the interrupt-driven wait on the same core, and a tighter distribution at
  saturation (p99/p50 1.04 vs 1.3). Its lead over the spin grows from 4 to 16-19 %.
- **Copy keeps its lead over `send_zc` and the gap grows**: +2, +2, +8, +8 to 12 % with NAPI.
- **Placement flips at saturation.** A separate IRQ core loses at 1 and 4 flows and wins at 16
  and 64, but it spends 1.9 busy cores for 520k round trips/s (about 275k per core) against one
  core for 430 to 444k with NAPI.
- **Adaptive RX moderation loses at every load above one flow**, by 3x at 4 flows (stuck at the
  69 us level, reproduced on a second pair) and by 20 to 38 % at 16 and 64.
- 1 KiB messages cost 13 to 16 % of the 64-flow NAPI rate.

## Several threads: 128 flows on 1 to 8 threads per node

T pinned threads per node, each with its own ring and NIC queue (8 queues on this size); the
server has one SO_REUSEPORT listener per thread chosen by the SYN's CPU. Flow i belongs to thread
i mod T on both nodes: the client source port is chosen so that the request hashes to that
thread's queue on the server and the reply to that thread's queue on the client (per-queue packet
counts matched per-thread message counts on both nodes). 128 flows in total, 256 B, 10 s runs,
on-demand pair. Cells: round trips/s, median / p99 RTT in us, busy cores on the client.

| threads | NAPI busy poll | interrupt-driven, IRQ on thread core | interrupt-driven, IRQ on other cores |
| --- | --- | --- | --- |
| 1 | 412k, 309 / 326, 1.0 | 356k, 363 / 569, 0.9 | 465k, 216 / 424, 1.8 |
| 2 | 850k, 151 / 159, 1.9 | 691k, 189 / 261, 1.8 | 940k, 159 / 189, 3.6 |
| 4 | 1.71M, 74 / 81, 3.9 | 1.32M, 101 / 136, 3.4 | 1.86M, 68 / 98, 6.9 |
| 8 | 3.16M, 41 / 53, 7.7 | 2.63M, 47 / 75, 7.4 | needs 16 cores |

The 4- and 8-thread NAPI cells, the 8-thread interrupt cell and the 4-thread split cell were run
twice and repeated to under 1 %.

- **Linear scaling**: 7.7x from 1 to 8 threads with NAPI, 7.4x interrupt-driven. No allowance
  counter moved and nothing was retransmitted at 3.2M packets/s per direction.
- **NAPI leads the interrupt-driven layout on the same cores by 16 to 29 %** at every thread
  count, and copy leads `send_zc` by 8 to 12 %.
- **With a fixed core budget, busy polling on every queue wins**: the split layout is 8 to 13 %
  faster at equal thread count but needs twice the cores, so on 8 vCPUs its best is 1.86M against
  3.16M. This confirms the per-core deduction of the single-thread runs.
- **Below saturation the single-flow latency holds on all threads at once**: one flow per thread
  437k round trips/s at 18.3 us median; four per thread 1.68M at 18.8 us (p99 23.9). The
  interrupt-driven layout gives 387k at 20.6 us and 1.34M at 23.4 us (p99 30.6).
- **Adaptive RX moderation** carries 29 to 41 % fewer round trips at a higher median, but on
  about half the busy cores, so per busy core it is 7 to 12 % more efficient. It trades latency
  and peak rate for CPU; it is not simply worse.
- Message size at 8 threads: 64 B 3.20M, 256 B 3.16M, 1 KiB 2.87M round trips/s.
- **Port picking caveat**: source ports that satisfy a queue on both ends come in clusters, so a
  sequential scan from a base port can exhaust the port range (it did at 8 queues and 128 flows).
  Classify the whole range by (server queue, client queue) first, then hand ports out.

## Adaptive RX moderation

With the driver default (adaptive RX on), 3 of 15 runs ran at a median of 69.1 or 130.6 us for
their whole duration, with settings identical to neighbours at 20 to 25 us, and with exactly two
interrupts per round trip. The values match one or both nodes holding a 64 us RX delay, one of
the five steps the driver's DIM can select; that reading is a deduction. None of about 50 runs
with `ethtool -C <if> adaptive-rx off rx-usecs 0` showed it, and the good adaptive runs equal
rx-usecs 0 (24.7 both). An earlier driver-reading note predicted up to 256 us of added delay from
DIM; this is the measured confirmation on hardware.

## Measured as neutral (within one 0.25 us bucket)

cubic vs reno vs BBR (five paired runs across the three configurations and three message sizes),
TCP timestamps off, GRO off, THP off for the buffers, tx-usecs 0, 60 s vs 20 s runs.
DEFER_TASKRUN off was 0.2 to 0.3 us slower in two single runs.

## Guidelines

- Fix RX moderation (`adaptive-rx off rx-usecs 0`) before measuring any request/response latency
  on ENA, and record the moderation state with every result.
- Put the flow's RX queue interrupt on the thread's core, and scale by adding polling threads
  with their own queues up to the device's queue count before moving interrupts to other cores:
  per core, busy polling carries about 1.5x what the split layout does (measured at 1 to 8
  threads).
- Steer every flow to its owning thread's queue in both directions; see
  [ena_steering.md](ena_steering.md) for the forward direction.
- Use a copying send for messages up to at least 1 KiB.
- If a core per endpoint may be burned, register NAPI busy polling on the ring and keep the wait
  blocking; add interrupt deferral only to save the interrupts, not for latency.
- Take a network reference (ICMP) with every run: the path between two instances can change by
  more than all of the above together, see [placement_rtt_floor.md](placement_rtt_floor.md).

## Limits

Closed loop only (one message in flight per flow), so there is no result for open-loop arrival
rates or for latency below saturation at a fixed rate; no other load on the cores or the NIC; one
kernel and driver version; 2xlarge (8 queues) only. Multishot recv, provided buffers and
`SO_BUSY_POLL` were not tried.
