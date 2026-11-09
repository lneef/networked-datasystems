# ENA Cloud NIC

## General Information
- ENA enforces a flow limit of up to 10 Gbps per flow -> to use the full BW use many flows
  - How many flows kernel TCP needed for 100 Gbit/s on c7gn.8xlarge:
    [uring_tcp_line_rate.md](uring_tcp_line_rate.md).
- ENA supports Jumbo Frames within an AZ with an MTU of 9001 B
- ENA paces incoming and outgoing traffic. The counters can be retrieved via `ethtool` on Linux
and extended statistics on `DPDK`
  - Counter names and what a non-zero value says: [nitro_card_sharing.md](nitro_card_sharing.md).
  - What the allowance does to traffic above it: [allowance_shaper.md](allowance_shaper.md).

## Tension

- **Pacing or a token bucket?**
  - This note (2026-10-24, no source given): ENA paces incoming and outgoing traffic.
  - [allowance_shaper.md](allowance_shaper.md) (measured 2026-11-02): the allowance is a token
    bucket that forwards a ~1 ms burst at the offered rate, explicitly not timestamp pacing.
- **Per-flow limit: 10 or ~9.5 Gbit/s?**
  - This note (2026-10-24, no source given): up to 10 Gbps per flow.
  - [uring_tcp_line_rate.md](uring_tcp_line_rate.md) (2026-10-23/24): ~9.5 Gbit/s, citing this
    note, from which it derives a minimum of 11 flows per 100 Gbit/s.
