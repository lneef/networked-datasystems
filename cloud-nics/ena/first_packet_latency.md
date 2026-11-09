# First packet of a new flow costs ~1 ms on Nitro

Question: why does a DPDK UDP ping-pong between two c8gn.4xlarge show a single ~1 ms outlier
while p99.99 is 16 us? Measured 2026-10-27, us-east-1c, cluster placement group, igb_uio with
write-combining, DPDK 26.07, one lcore per side, 10 s runs (netbench `results/20261027T09*`).

## Evidence

| Burst size | Replies | Max RTT | Where | Next-largest |
| --- | --- | --- | --- | --- |
| 1 | 826k | 1059 us, reply #0 (instrumented) | first packet | 61 us |
| 1 | 832k | 1009 us | one packet | 161 us |
| 32 | 8.87M | 1069 us | exactly 32 packets at 750 to 1069 us | 338 us |

- Confirmation: after adding a warm-up burst that is sent and drained before the timed loop, the
  same setup (kernel 6.18 AMI, burst 1, 828k replies) shows max 36.9 us at reply #573713 and no
  sample above 37 us; p50/p99/p99.9/p99.99 unchanged at 12.0/13.6/15.3/16.0 us.
- With burst 32, all 32 packets of the first burst are delayed and spread over ~300 us, i.e. after
  the initial lookup the remaining packets of the still-uncached flow drain at ~10 us each.
- The pong side's per-burst receive overhead histogram shows no matching 1 ms stall, so the delay
  is in the network path, not on either CPU.
- Steady state is unaffected: p50 12.0 us, p99 13.6 us, p99.99 16 us at burst 1.

## Mechanism

AWS documents that the Nitro card "evaluates the full flow for the first packet that's sent or
received between the two endpoints" of a 5-tuple and caches security-group, ACL and route results
for later packets; idle flows get de-prioritised and must re-enter the exception path
([Nitro performance tuning](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ena-nitro-perf.html)).
The ~1 ms magnitude is a local measurement; AWS publishes no figure. Whether the first packet is
held on the card during a mapping-service lookup or detoured through a gateway is not documented;
the per-packet spread of the first burst fits serial exception-path processing after one lookup.

## Implications

- Send a warm-up burst on the same 5-tuple immediately before the measurement window, inside the
  same process; a pause between warm-up and run risks the idle de-prioritisation exception.
- Each distinct source port is its own flow and pays the cost once; RSS steering by source port
  (see [ena_rss_steer.py](ena_rss_steer.py); for Linux TCP, step 6 of [ena_steering.md](ena_steering.md))
  multiplies the number of first packets.
- CPU isolation (isolcpus/nohz_full/rcu_nocbs on the DPDK cores) did not change p99.9 or p99.99
  at burst 1 (15.3 vs 15.5 us, 15.9 vs 16.4 us); the tail above p99.99 is this one packet.
