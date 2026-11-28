# ENA bandwidth allowance: a token bucket, then a fixed ~11 MB queue

How an instance's bandwidth allowance treats traffic arriving above it. Source: netbench (DPDK,
open-loop UDP echo), c8gn.4xlarge (50 Gbit/s) and c8gn.8xlarge (100 Gbit/s) receivers fed by
larger senders in one cluster placement group, 9018 B frames, us-east-1, 2026-11-02. Ten runs,
each on a different instance pair.

## Findings

- **The allowance is a token bucket: a hard limit, no hockey stick.**
  - Delivered locks at the allowance.
  - The RTT stays at its unloaded value up to the limit, then steps up. A ramp shows the same.
  - It is not timestamp pacing (Carousel-style), which would delay a burst from its first packet.
- **Bucket depth is ~1 ms of the allowance**: 6.5-7.4 MB at 50 Gbit/s, 12.6-14.4 MB at 100,
  ~40 MB at 300 on metal. The burst is forwarded at the offered rate, not buffered (< 0.6 MB
  outstanding meanwhile), and the bucket refills when idle.
- **When the tokens run out, the RTT steps up with almost nothing queued** (< 0.6 MB). The step
  shows first in p99.
- **Packets that find no token wait in one ~11 MB FIFO (~1,250 x 9018 B).** It is the same on
  both sizes, and beyond it packets are dropped. It fills in ~20-30 ms at a few Gbit/s of
  excess. Stopping the sender and counting what still arrives finds 11.3-11.6 MB, released in
  send order at exactly the allowance.
- **The mean is the invariant: mean added delay = ~11 MB / allowance.**
  - 1.8 ms at 50 Gbit/s, 0.9 ms at 100: half, because the same bytes drain twice as fast.
  - Identical across runs regardless of excess, flows, RX queues or ENIs, while p50 and p99 vary
    2-3x between runs.
- **The mean averages two classes.** ~88 % of packets pass in < 0.2 ms, and ~12 % wait in the
  FIFO for 7-14 ms (p90 7.2 / 13.6 ms). Arriving packets that find a token take most of the
  allowance, so the FIFO is served slowly until arrivals stop. Size the queue from the mean
  (Little's law), not a tail percentile: p90 x allowance would suggest 85-90 MB.
- **Several receiving ENIs change nothing.** There is one bucket and one queue per instance,
  with the same burst, bytes held and mean with one or two ENIs. How the queue splits between
  ENIs varied between runs (even, or almost all on one). Per-ENI `bw_in_allowance_exceeded`
  does not show whose packets were delayed.

## Implications

- An incast shorter than ~1 ms of allowance is invisible in RTT. When the RTT rises, the queue
  is still nearly empty, so RTT-based congestion signals arrive late.
- Mean added delay at a saturated receiver is ~11 MB / allowance (~0.3 ms at 300 Gbit/s,
  extrapolated). The queued minority waits ~8x the mean.
- Extra ENIs add neither queue nor bandwidth.

## Open

- Only 9001 B frames, so a queue limit in bytes or in packets is undecided.
- What decides the per-ENI split is unknown.
- RTT does not show where the queue sits.
- Avoiding the queue and the drops with receiver-paced grants: [receiver_credits.md](receiver_credits.md).
- Related: [nitro_card_sharing.md](nitro_card_sharing.md); sending-side ENI sharing in
  `multi_eni.md` (branch `ena-multi-eni`).
- Bears on the late-RTT-signal implication: kernel TCP at the 100 Gbit/s cap of a c7gn.8xlarge
  retransmits 0.05-0.1 % in duplex with cubic, while BBR stays at 85 Gbit/s with near-zero loss
  and the lowest RTT ([uring_tcp_line_rate.md](uring_tcp_line_rate.md)).

## Tension

- **Pacing or a token bucket?**
  - [ENA.md](ENA.md) (2026-10-24, no source given): ENA paces incoming and outgoing traffic.
  - This note (measured 2026-11-02): a token bucket that forwards a ~1 ms burst at the offered
    rate, explicitly not timestamp pacing.
