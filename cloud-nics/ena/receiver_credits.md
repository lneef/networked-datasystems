# Receiver-paced credits keep an incast under the ENA allowance

How to build receiver-driven flow control that avoids the drops and the queue of the ENA
ingress shaper ([allowance_shaper.md](allowance_shaper.md)).

Source: netbench `--mode CREDIT` (DPDK, UDP), 2026-11-27. Two c8gn.4xlarge senders into one
c8gn.4xlarge, cluster placement group, 9 KB frames, 16 backlogged flows per sender, one run per
setting. Results: netbench `results/20261127T*-credit-*`.

## Scheme

Senders announce per flow how many frames they want to send. The receiver permits them with
grants, round-robin over flows, from a token bucket at rate R, and a sender transmits only what
was granted. Nothing is acknowledged: data frames repeat the remaining demand, and a flow that
hears nothing asks again.

## Guidelines

- **Grant at or just below the measured ingress allowance.** This removed all loss and queueing
  at 99.7 % of the uncontrolled goodput. Without credits 16 % of the frames were lost and p99
  was 14 ms; with credits none were lost and p99 stayed below 0.1 ms.
- **Measure the allowance, do not use the nominal rate.** It was 50.15 Gbit/s here, and R up to
  50.0 ran clean. R = 50.5 (0.7 % over) lasts only until the burst credit is spent (0.15 s) and
  then behaves as without credits.
- **Permit several frames per grant packet.** One grant per frame costs a 64 B packet per data
  frame and about doubles the endpoint CPU work per frame (~250 ns of credit handling). Both
  fall with 1/K for K frames per grant. What stays is ~20 ns of pacing and ~15 ns of demand
  tracking per frame.
- **Keep a batch (K frames) well below the burst budgets.**
  - 0.6 MB (64 frames): no loss, p99 below 0.1 ms. A good default.
  - 4.6 MB: no loss, but the shaper starts to count packets (burst credit ~6.8 MB) and the last
    frame of a batch waits milliseconds.
  - 37 MB: a sender that works a grant off on its one flow falls to the per-flow limit
    ([ENA.md](ENA.md)), ~11 Gbit/s instead of 25. Spread a large grant over several flows, or
    keep it small.
  - Batches of concurrent senders add up at the receiver's shaper.
- **Keep the token bucket shallow.** 64 frames worked; the depth has to stay below the burst
  credit.
- **Scale the re-demand timer with the round** (flows x K / R). A timer shorter than a round
  floods the receiver with repeated demands.
- **Round-robin gives even shares.** The two senders got the same number of grants within
  0.03 %. Without credits the loss split unevenly (25 % and 7 %).
- **Pacing is cheap.** The pacing thread used 1.5 % of its core at 50 Gbit/s, so it can share a
  core with the receiving loop (deduction, not measured).
- **Use credits for backlogged flows only.** A short message waits a round trip for its first
  grant, and one that fits in the burst credit loses nothing without credits, so send it
  directly. R then needs headroom for the ungranted traffic (deduction).

## Open

- R is static. A changing allowance or other inbound traffic is untested.
- Recovery from lost grants or demands was not exercised, since nothing was lost.
- Only 2 senders, 32 flows and one RX queue.
- Allowance counters at 0 do not prove a clean path: in the per-flow-limited state one run lost
  0.15 % of the frames with all of them at 0. Cause unknown.
