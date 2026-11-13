# Kernel TCP over io_uring on ENA: request/response under load and over threads

Local measurements, 2026-11-13, continuing [uring_tcp_pingpong_latency.md](uring_tcp_pingpong_latency.md)
(setup, workload and the single-flow results are there). Question: which of the single-flow
latency findings survive when many flows share a thread, and how does it scale over threads.

Conditions: two c8gn.2xlarge (8 vCPU, 8 queues), on-demand, eu-west-1c, cluster placement group,
kernel 6.12, ENA 2.17.5g, RX moderation fixed at 0 unless named. Closed loop: every flow keeps
exactly one message in flight, so the offered load is the number of flows. Copying send unless
named. "Interrupt-driven" = blocking wait on the completion queue.

## Under load: 1 to 64 flows on one thread per node

One message in flight per flow, all flows on one thread and one queue per node, 64 B, 10 s runs. Cells: thousand round trips/s, median / p99 RTT in us.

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
  about half the busy cores, so per busy core it is 6 to 12 % more efficient. It trades latency
  and peak rate for CPU; it is not simply worse.
- Message size at 8 threads: 64 B 3.20M, 256 B 3.16M, 1 KiB 2.87M round trips/s.
- **Port picking caveat**: source ports that satisfy a queue on both ends come in clusters, so a
  sequential scan from a base port can exhaust the port range (it did at 8 queues and 128 flows).
  Classify the whole range by (server queue, client queue) first, then hand ports out.
