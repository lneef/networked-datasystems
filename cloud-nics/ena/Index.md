# ENA

Research insights from performance engineering of the AWS ENA network path.

## Structure

| Topic | Path | Insights |
| --- | --- | --- |
| General facts | [ENA.md](ENA.md) | Short, unsourced ENA facts (per-flow limit, jumbo MTU, allowance counters), linked to the notes that measure them; see its Tension section. |
| RSS simulation | [ena_toeplitz.py](ena_toeplitz.py) | AWS-provided RSS simulator for reasoning about flow steering across platforms. |
| DPDK flow placement | [ena_rss_steer.py](ena_rss_steer.py) | Source-port selection for keeping ingress and egress on the same queue/core in DPDK. |
| Linux TCP flow placement | [ena_steering.md](ena_steering.md) | Deterministic mapping of flows to queues and CPU threads with Linux ENA, including configuration and verification guidance. |
| io_uring TCP at line rate | [uring_tcp_line_rate.md](uring_tcp_line_rate.md) | CPU costs and tuning tradeoffs for kernel TCP over io_uring on AWS ENA, one-way (1 send + 2.2 receive cores per 100 Gbit/s) and full duplex (3.0 to 3.3 cores per node, ACK steering to the sender's queue), with measured bottlenecks and reproduction guidance. |
| Nitro card sharing | [nitro_card_sharing.md](nitro_card_sharing.md) | Which c7gn/c8gn sizes have sustained vs burst bandwidth, which share the host card, and how to tell allowance shaping from neighbour noise. |
| Allowance shaper | [allowance_shaper.md](allowance_shaper.md) | How the bandwidth allowance limits traffic above it: a token bucket with ~1 ms of burst, then a fixed queue; the latency it adds and why extra ENIs do not change it. |
| Receiver-paced credits | [receiver_credits.md](receiver_credits.md) | Guidelines for receiver-driven flow control that keeps an incast under the ingress allowance: grant rate, frames per grant, batch size limits, re-demand timer, when not to use credits. |
| io_uring TCP request/response latency | [uring_tcp_pingpong_latency.md](uring_tcp_pingpong_latency.md) | How low a small-message TCP round trip gets with kernel TCP over io_uring and which changes get there: interrupt placement, NAPI busy polling, copy vs zero-copy send, the adaptive RX moderation hazard, what is neutral. |
| io_uring TCP request/response scaling | [uring_tcp_request_response_scaling.md](uring_tcp_request_response_scaling.md) | What happens to the latency recipe with 1 to 64 flows per thread and 1 to 8 threads: saturation point of a thread, linear scaling over queues, busy polling vs split interrupt cores under a core budget, adaptive moderation as a CPU-for-latency trade. |
| io_uring TCP and UDP request/response, open loop | [uring_open_loop_tcp_udp.md](uring_open_loop_tcp_udp.md) | Fixed-rate arrivals instead of one message in flight: how far pipelined TCP scales and why the send strategy matters, where UDP is faster and where it saturates, what the TCP/UDP gap consists of (profiled), and the autocorking, deferred-interrupt and UDP GRO hazards. |
| TCP vs UDP CPU per small request, by layer | [uring_tcp_vs_udp_cpu_breakdown.md](uring_tcp_vs_udp_cpu_breakdown.md) | Profiled attribution of kernel TCP's extra cost over UDP on 8 threads: protocol code, ACK-only packets, memory accounting, timers; why it does not grow with threads, how flows per thread and the memory cgroup change it. |
| RTT floor of an instance pair | [placement_rtt_floor.md](placement_rtt_floor.md) | The network RTT between two instances in a cluster placement group sits on one of two levels and can switch while they run; why every latency result needs a network reference and a fixed source port. |
| First-packet latency | [first_packet_latency.md](first_packet_latency.md) | The first packet of each 5-tuple costs ~1 ms on the Nitro exception path; warm-up guidance and why CPU isolation does not remove it. |
