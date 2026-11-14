# The RTT floor between two instances in a cluster placement group is not fixed

Question: is the network round-trip time between two instances in one cluster placement group a
constant of the pair? Observed 2026-11-13 on c8gn.2xlarge spot instances in eu-west-1 while
measuring TCP request/response latency ([uring_tcp_pingpong_latency.md](uring_tcp_pingpong_latency.md)).
Kernel 6.12, ENA 2.17.5g, RX moderation fixed at 0.

## Evidence

Two levels about 13 us apart were seen on equal-size pairs, each with tight jitter (ICMP mdev
typically 2 to 5 us); one mixed-size pair sat 7 us above the fast level (one sample, cause unknown:
another path or the larger instance):

| instance pair | ICMP RTT min / avg (`ping -i 0.001`) | TCP ping-pong p50, 64 B, NAPI busy poll |
| --- | --- | --- |
| pair 1, eu-west-1a, first 27 min after launch (44 runs) | 24 to 28 / 28 to 32 us | 17.8 us (4 runs) |
| pair 1, after a shift, for at least 15 min until terminated | 41 to 45 / 46 to 49 us | 30.3 to 33.5 us (16 runs) |
| pair 2, launched into the same AZ and group right after pair 1 was terminated | 42 / 46 us | 30.3 us |
| pair 3, eu-west-1c | 23 to 25 / 26 to 29 us | 18.6 us (3 runs) |
| 2026-11-14, eu-west-1c, three further 2xlarge pairs | 26 to 29 / 29 to 33 us | 18.0 to 18.3 us (256 B) |
| 2026-11-14, eu-west-1c, 2xlarge server with a 4xlarge client | 33 / 36 to 37 us | 25.2 us (256 B) |

- The shift on pair 1 fell into the ~10 s between two consecutive 20 s runs, while the harness
  re-applied the same host settings it had applied before each of the 44 earlier runs. Hosts were
  idle apart from the benchmark, uptime continuous, no ENA reset, and all allowance counters
  stayed at zero. ICMP moved by the same amount in both directions and the TCP result rose by 12
  to 16 us (busy-polled 17.8 -> 30.3 to 33.5 us on pair 1; interrupt-driven 20.1 -> 35.6 us, the
  latter on pair 2), so the added time is outside both guests. Pair 2 was at the slow level from
  boot, before any host tuning.
- In the slow state the TCP RTT depended on the client source port in three steps: of 16
  consecutive ports, 3 gave 30.3 us, 11 gave 31.6 to 32.4 us and 2 gave 33.5 us. In the fast
  state runs on different ephemeral ports all gave the same median.

## Interpretation (not verified)

A constant offset with unchanged jitter, equal in both directions, plus a port-dependent spread
that only exists in the slow state, fits a longer forwarding path with several equal-cost routes,
as opposed to congestion or shaping. Whether the path changed in the fabric or on a Nitro card,
and why it changed for a running pair, is unknown; AWS documents no such behaviour. Pair 2 very
likely reused pair 1's hosts, so it does not separate "this pair of hosts" from "this time".
The instance size is a burst ("up to") size ([nitro_card_sharing.md](nitro_card_sharing.md)), but
the load was under 0.1 Gbit/s and far below any baseline.

## Implications

- Record a guest-independent network reference next to every latency result and compare
  configurations only within one reference level. A 13 us step is larger than the whole gain from
  host tuning (about 7 us from the bulk-transfer setup to the best configuration).
- A cluster placement group does not guarantee the short path, at launch or over time. If a pair
  starts or ends up on the slow level, replacing it in the same AZ did not help once; another AZ
  did once. Two samples, not a rule.
- Fix the source port when comparing runs: in the slow state the port alone moves the median by
  up to 3 us. The same per-5-tuple dependence is the basis of
  [ena_steering.md](ena_steering.md) on the host side and applies to the path as well.
