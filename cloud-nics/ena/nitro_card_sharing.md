# Which c7gn/c8gn sizes get their own network card

Question: at which instance size does an ENA device stop sharing the Nitro network card's
capacity with neighbouring VMs, and which sizes are burst ("Up to") rather than sustained?
Source: `aws ec2 describe-instance-types` (us-east-1, 2026-10-27), fields
`NetworkInfo.NetworkCards[].BaselineBandwidthInGbps/PeakBandwidthInGbps` and `MaximumNetworkCards`.

## Evidence

| Size | vCPU | Advertised | Baseline / peak Gbit/s | Cards |
| --- | --- | --- | --- | --- |
| medium | 1 | Up to 25 | 3.125 / 25 | 1 |
| large | 2 | Up to 30 | 6.25 / 30 | 1 |
| xlarge | 4 | Up to 40 | 12.5 / 40 | 1 |
| 2xlarge | 8 | Up to 50 | 25 / 50 | 1 |
| 4xlarge | 16 | 50 | 50 / 50 | 1 |
| 8xlarge | 32 | 100 | 100 / 100 | 1 |
| 12xlarge | 48 | 150 | 150 / 150 | 1 |
| 16xlarge | 64 | 200 | 200 / 200 | 1 |
| c8gn.24xlarge | 96 | 300 | 300 / 300 | 1 |
| c8gn.48xlarge, metal-48xl | 192 | 600 | 300+300 | 2 |
| c7gn.metal | 64 | 200 | 200 / 200 | 1 |

c7gn and c8gn are identical up to 16xlarge; c8gn adds 24xlarge and 48xlarge.

## Interpretation

- **4xlarge is the smallest size with a sustained allocation.** Below it, baseline is less than
  peak: the VM gets a guaranteed share and can burst into card headroom on credits, so measured
  bandwidth and tail latency depend on what neighbours do. From 4xlarge up, baseline equals peak.
  AWS documents the credit model: instances with 16 vCPUs or fewer are listed "up to", burst lasts
  5 to 60 minutes per credit bucket, separate buckets for in and out, and "instance burst is on a
  best effort basis, even when the instance has credits available, as burst bandwidth is a shared
  resource" ([EC2 instance network bandwidth](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html)).
- **No virtualised size has a physically private card.** Every non-metal size is an ENA PCIe VF of
  the host's Nitro card(s); a c8gn host has two 300 Gbit/s cards (600 Gbit/s on 48xlarge), so a
  4xlarge is one of up to six tenants of a card's bandwidth and packet budget. A sustained
  allocation guarantees bandwidth, not freedom from PCIe/packet-pipeline contention, which can
  still show up as RTT jitter. Only c8gn.24xlarge (a whole card by bandwidth) and the metal sizes
  avoid that. The VF model is documented: "each PCIe function provided by a Nitro Card is
  sub-divided into virtual functions using SR-IOV" and the hypervisor assigns them to VMs
  ([Nitro security design whitepaper](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-components-of-the-nitro-system.html)).
  The tenant count per card is a deduction from the bandwidth numbers; AWS does not publish it.
  Nitro v6 cards are 400 Gbit/s raw, exposed as 300 Gbit/s network plus 30 Gbit/s EBS per card
  ([The Register, 2025-07-02](https://www.theregister.com/2025/07/02/amazons_graviton_4_network/)).
- The ENA driver exposes allowance counters (`bw_in_allowance_exceeded`, `bw_out_allowance_exceeded`,
  `pps_allowance_exceeded`, `conntrack_allowance_exceeded`, `linklocal_allowance_exceeded`) via
  `ethtool -S` and DPDK xstats. Non-zero values mean the VM hit its own allocation, which separates
  self-inflicted shaping from neighbour effects when a latency result looks noisy.
  How the allowance treats traffic once exceeded: [allowance_shaper.md](allowance_shaper.md).

## Implications

- For a per-packet latency benchmark, 4xlarge is the cheapest size whose numbers are not
  credit-dependent; smaller sizes are only valid for short bursts. In c8gn.4xlarge ping-pong runs
  the largest outlier (~1 ms against a 16 us p99.99) was a flow's first packet, which a warm-up
  burst removes ([first_packet_latency.md](first_packet_latency.md)).
- Comparing c7gn and c8gn at the same size changes the Nitro card generation and CPU, not the
  allocation shape; see [uring_tcp_line_rate.md](uring_tcp_line_rate.md) for c7gn.8xlarge baselines.
