---
id: "9597ccd6-d692-5d2a-889f-8db0483ba6f6"
slug: delay-loss-throughput-and-bdp
title: Delay, loss, throughput, and BDP
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/network-architecture-and-apps/delay-loss-throughput-and-bdp
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-perf
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 1.5 Performance'
    url: https://book.systemsapproach.org/foundation/performance.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch1
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Delay, Loss, and Throughput'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
  - id: dordal-perf
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: Bandwidth and Delay'
    url: https://intronetworks.cs.luc.edu/
    accessed: "2026-12-09"
    license: CC BY-NC-ND 3.0
---

# Delay, loss, throughput, and BDP

## In plain words

Every packet-switched hop adds four delays: **processing** to inspect headers, **queuing** in router buffers, **transmission** (`L/R`) to push bits onto the link, and **propagation** (`d/s`) across the wire. Multiplying link bandwidth by round-trip time yields the **bandwidth-delay product (BDP)**, the bytes in flight needed to fill the pipe. [src:peterson-davie-perf] [src:kurose-ross-ch1]

Transmission delay depends strictly on packet length `L` (in bits) and link rate `R` (in bits per second): a 1500-byte (12,000-bit) packet takes 0.12 ms to transmit onto a 100 Mbps link, regardless of cable length. Propagation delay depends strictly on distance `d` and signal speed `s` (roughly `2 x 10^8 m/s` in fiber or copper): 1000 km of fiber adds 5 ms of one-way propagation delay whether the link runs at 10 Mbps or 100 Gbps. [src:peterson-davie-perf]

When packets arrive faster than a router's outgoing link drains, the output queue grows until the finite buffer overflows and **packet loss** occurs. Across a multi-hop path with no competing cross-traffic, steady-state **throughput** is capped by the slowest **bottleneck link** (`min(R1, R2, ..., Rn)`). In store-and-forward switches, each router waits until the entire packet arrives before starting transmission onto the next hop. [src:kurose-ross-ch1] [src:dordal-perf]

## Picture

```quarry-visual
caption: Across a 1000 km, 100 Mbps WAN hop for a 1500-byte packet (assuming a signal speed of 2 x 10^8 m/s), calculated propagation (5 ms) and an illustrative queuing delay (2.5 ms) dominate over calculated transmission (0.12 ms) and illustrative processing (0.05 ms) times. [src:peterson-davie-perf] [src:kurose-ross-ch1]
alt: 'Bar chart of one-way hop delay components in milliseconds for a 1500-byte packet on a 1000 km, 100 Mbps hop (assuming a signal speed of 2 x 10^8 m/s): illustrative Proc 0.05 ms, calculated Trans 0.12 ms, illustrative Queue 2.5 ms, and calculated Prop 5 ms. [src:peterson-davie-perf] [src:kurose-ross-ch1]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: WAN hop delay components (ms)
      data:
        values:
        - part: Proc
          ms: 0.05
        - part: Trans
          ms: 0.12
        - part: Queue
          ms: 2.5
        - part: Prop
          ms: 5
      mark: bar
      encoding:
        x:
          field: part
          type: nominal
          sort: null
          title: Component
        "y":
          field: ms
          type: quantitative
          title: Delay (ms)
  alt: 'Bar chart of one-way hop delay components in milliseconds for a 1500-byte packet on a 1000 km, 100 Mbps hop (assuming a signal speed of 2 x 10^8 m/s): illustrative Proc 0.05 ms, calculated Trans 0.12 ms, illustrative Queue 2.5 ms, and calculated Prop 5 ms. [src:peterson-davie-perf] [src:kurose-ross-ch1]'
```

![Bar chart of one-way hop delay components in milliseconds for a 1500-byte packet on a 1000 km, 100 Mbps hop (assuming a signal speed of 2 x 10^8 m/s): illustrative Proc 0.05 ms, calculated Trans 0.12 ms, illustrative Queue 2.5 ms, and calculated Prop 5 ms.](./assets/diagrams/delay-loss-throughput-and-bdp-picture-1.svg)

## Why it works

Upgrading a transcontinental fiber link from 100 Mbps to 10 Gbps cuts transmission delay by 100x but cannot shrink speed-of-light propagation delay. [src:peterson-davie-perf] Computing BDP reveals why small TCP window sizes crawl on high-speed long-distance paths: if your window holds fewer bytes than `R x RTT`, the sender sits idle waiting for acknowledgments. [src:dordal-perf]

## The rule

Compute nodal delay as `d_proc + d_queue + L/R + d/s` with matching bit and second units, cap multi-hop throughput at the bottleneck link rate, and to sustain rate `R` over a path with round-trip time `RTT`, size the in-flight window to allow about `BDP = R x RTT` bits in flight. [src:peterson-davie-perf] [src:kurose-ross-ch1]

## How to do it

1. Convert bytes to bits (`1 byte = 8 bits`) and decimal SI link prefixes (`1 Mbps = 10^6 bit/s`, `1 Gbps = 10^9 bit/s`) before dividing. [src:peterson-davie-perf]
2. Compute transmission delay `d_trans = L / R` (packet size over link rate) and propagation delay `d_prop = d / s` (distance over signal speed). [src:peterson-davie-perf]
3. For a single packet crossing `N` identical store-and-forward links with zero queuing, multiply `(L/R + d/s)` by `N`; for `P` pipelined packets, only the first packet pays all `N` hops while each remaining packet adds `L/R`. [src:kurose-ross-ch1]
4. Compute one-way BDP as `R x d_prop` to count bits in transit in one direction, and round-trip BDP as `R x RTT`, divided by 8, to size the required sender window in bytes while waiting for acknowledgments. [src:dordal-perf]

## Worked example

```quarry-example
- id: computer-networking/network-architecture-and-apps/delay-loss-throughput-and-bdp/calc-delay-and-bdp
  title: Compute transmission delay, propagation delay, and round-trip BDP
  code: |-
    python3 - <<'EOF'
    l_bits = 1500 * 8
    r_bps = 100_000_000
    d_m = 1_000_000
    s_mps = 200_000_000
    rtt_s = 0.040

    d_trans_ms = (l_bits / r_bps) * 1000
    d_prop_ms = (d_m / s_mps) * 1000
    bdp_bits = int(r_bps * rtt_s)
    bdp_bytes = bdp_bits // 8

    print(f"d_trans   = {d_trans_ms:.2f} ms")
    print(f"d_prop    = {d_prop_ms:.0f} ms (one-way)")
    print(f"BDP (RTT) = {bdp_bits:,} bits = {bdp_bytes:,} bytes ({bdp_bytes // 1000} KB)")
    EOF
  stdin: ""
  output: |
    d_trans   = 0.12 ms
    d_prop    = 5 ms (one-way)
    BDP (RTT) = 4,000,000 bits = 500,000 bytes (500 KB)
  text: The physical 1000 km fiber adds 5 ms one way while pushing the 1500-byte packet takes only 0.12 ms. At a 40 ms RTT, sustaining 100 Mbps requires allowing 500,000 bytes in flight before the first acknowledgment returns. [src:peterson-davie-perf] [src:dordal-perf]
```

## Trace

```quarry-trace
caption: Trace how each metric responds when link rate R doubles from 100 Mbps to 200 Mbps [src:peterson-davie-perf]
columns:
- Quantity
- At 100 Mbps
- At 200 Mbps
rows:
- cells:
  - Transmission `L/R` (1500 B)
  - "0.12 ms"
  - "0.06 ms"
  text: Doubling link rate halves the time needed to push bits onto the wire. [src:peterson-davie-perf]
- cells:
  - Propagation `d/s` (1000 km)
  - "5 ms"
  - "5 ms"
  text: Speed of light in fiber stays fixed regardless of link bandwidth. [src:peterson-davie-perf]
- cells:
  - Round-trip BDP (`RTT = 40 ms`)
  - "500 KB"
  - "1000 KB"
  text: A faster link requires twice as many bytes in flight during one RTT to stay full. [src:dordal-perf]
- cells:
  - Two-hop throughput (`R2 = 50 Mbps`)
  - "50 Mbps (`R1 = 100 Mbps`)"
  - "50 Mbps (`R1 = 200 Mbps`)"
  text: Because R2 stays at 50 Mbps, the bottleneck link caps end-to-end throughput at 50 Mbps in both cases. [src:kurose-ross-ch1]
```

## The trap

Never mix bytes with bits or binary MiB with decimal networking Mbps: networking bit rates use decimal powers of 10 (`1 Mbps = 1,000,000 bits/s`), while packet sizes are given in bytes (`x 8` to convert to bits). Forgetting the factor of 8 makes every transmission delay and BDP calculation off by 8x. [src:peterson-davie-perf]

## Quick checks

```quarry-quick
- id: computer-networking/network-architecture-and-apps/delay-loss-throughput-and-bdp/transmission-delay-10mbps
  q: How long is the transmission delay `L/R` to send a 1250-byte packet onto a 10 Mbps link?
  a: "1 ms (0.001 seconds)."
  why: "1250 bytes equals 10,000 bits; dividing 10,000 bits by 10,000,000 bits/s gives 0.001 s = 1 ms."
  cite: peterson-davie-perf
- id: computer-networking/network-architecture-and-apps/delay-loss-throughput-and-bdp/bdp-bytes-calculation
  q: A 1 Gbps link has an RTT of 80 ms. How many bytes of data must be in flight to keep the link 100% utilized?
  a: "10,000,000 bytes (10 MB)."
  why: BDP = 10^9 bits/s x 0.080 s = 80,000,000 bits; dividing by 8 bits/byte gives 10,000,000 bytes.
  cite: dordal-perf
- id: computer-networking/network-architecture-and-apps/delay-loss-throughput-and-bdp/bottleneck-link-rate
  q: A flow crosses three dedicated links with capacities 1 Gbps, 40 Mbps, and 100 Mbps and no other traffic. What is its maximum steady-state throughput?
  a: "40 Mbps."
  why: Steady-state throughput equals the minimum capacity along the path, `min(1000, 40, 100) = 40 Mbps`.
  cite: kurose-ross-ch1
```
