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
  - id: dordal-perf
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 8 Abstract Sliding Windows'
    url: https://intronetworks.cs.luc.edu/current2/html/slidingwindows.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "8.2 Sliding Windows; 8.2.1 Bandwidth × Delay; 8.3 Linear Bottlenecks"
  - id: dordal-packets
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 7 Packets'
    url: https://intronetworks.cs.luc.edu/current2/html/packets.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "7.1 Packet Delay; 7.1.1 Delay examples"
  - id: dordal-ch1
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 1 An Overview of Networks'
    url: https://intronetworks.cs.luc.edu/current2/html/intro.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "1.2 Data Rate, Throughput and Bandwidth; 1.7 Congestion; 1.8 Packets Again; 1.9 LANs and Ethernet"
  - id: hpbn-latency
    publisher: O'Reilly Media
    title: 'High Performance Browser Networking: Primer on Latency and Bandwidth'
    url: https://hpbn.co/primer-on-latency-and-bandwidth/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: The Many Components of Latency; Speed of Light and Propagation Latency
  - id: hpbn-tcp
    publisher: O'Reilly Media
    title: 'High Performance Browser Networking: Building Blocks of TCP'
    url: https://hpbn.co/building-blocks-of-tcp/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Bandwidth-Delay Product
---

# Delay, loss, throughput, and BDP

## In plain words

Every packet-switched hop adds four delays: **processing** to inspect headers, **queuing** in router buffers, **transmission** (`L/R`) to push bits onto the link, and **propagation** (`d/s`) across the wire. [src:hpbn-latency] Multiplying link bandwidth by round-trip time yields the **bandwidth-delay product (BDP)**, the amount of data in flight needed to fill the pipe. [src:dordal-perf] [src:peterson-davie-perf]

Transmission delay depends strictly on packet length `L` (in bits) and link rate `R` (in bits per second): a 1500-byte (12,000-bit) packet takes 0.12 ms to transmit onto a 100 Mbps link, regardless of cable length. [src:dordal-packets] [src:hpbn-latency] Propagation delay depends strictly on distance `d` and signal speed `s` (roughly `2 x 10^8 m/s` in fiber or copper): 1000 km of fiber adds 5 ms of one-way propagation delay whether the link runs at 10 Mbps or 100 Gbps. [src:peterson-davie-perf] [src:dordal-packets]

While packets arrive faster than a router's outgoing link drains, the output queue grows. If that lasts until the finite buffer is full, further packets are dropped, which is **packet loss**. [src:dordal-ch1] Across a multi-hop path with no competing cross-traffic, steady-state **throughput** is capped by the slowest **bottleneck link** (`min(R1, R2, ..., Rn)`). [src:dordal-perf] In store-and-forward switches, each router waits until the entire packet arrives before starting transmission onto the next hop. [src:dordal-ch1]

## Picture

```quarry-visual
caption: Across a 1000 km, 100 Mbps WAN hop for a 1500-byte packet (assuming a signal speed of 2 x 10^8 m/s), calculated propagation (5 ms) and an illustrative queuing delay (2.5 ms) dominate over calculated transmission (0.12 ms) and illustrative processing (0.05 ms) times.
alt: 'Bar chart of one-way hop delay components in milliseconds for a 1500-byte packet on a 1000 km, 100 Mbps hop (assuming a signal speed of 2 x 10^8 m/s): illustrative Proc 0.05 ms, calculated Trans 0.12 ms, illustrative Queue 2.5 ms, and calculated Prop 5 ms.'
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
  alt: 'Bar chart of one-way hop delay components in milliseconds for a 1500-byte packet on a 1000 km, 100 Mbps hop (assuming a signal speed of 2 x 10^8 m/s): illustrative Proc 0.05 ms, calculated Trans 0.12 ms, illustrative Queue 2.5 ms, and calculated Prop 5 ms.'
```

![Bar chart of one-way hop delay components in milliseconds for a 1500-byte packet on a 1000 km, 100 Mbps hop (assuming a signal speed of 2 x 10^8 m/s): illustrative Proc 0.05 ms, calculated Trans 0.12 ms, illustrative Queue 2.5 ms, and calculated Prop 5 ms.](./assets/diagrams/delay-loss-throughput-and-bdp-picture-1.svg)

## Why it works

Upgrading a transcontinental fiber link from 100 Mbps to 10 Gbps cuts transmission delay by 100x but cannot shrink speed-of-light propagation delay. [src:peterson-davie-perf] [src:dordal-packets] Computing BDP reveals why small TCP window sizes crawl on high-speed long-distance paths: if your window holds fewer bytes than `R x RTT / 8` (with `R` in bits per second), the sender sits idle waiting for acknowledgments. [src:hpbn-tcp] [src:dordal-perf]

## The rule

Compute nodal delay as `d_proc + d_queue + L/R + d/s` with matching bit and second units, [src:hpbn-latency] [src:dordal-packets] cap multi-hop throughput at the bottleneck link rate, and to sustain rate `R` over a path with round-trip time `RTT`, size the in-flight window to allow about `BDP = R x RTT` bits in flight. [src:dordal-perf]

## How to do it

1. Convert bytes to bits (`1 byte = 8 bits`) and decimal SI link prefixes (`1 Mbps = 10^6 bit/s`, `1 Gbps = 10^9 bit/s`) before dividing. [src:dordal-ch1] [src:hpbn-latency]
2. Work out `L/R` and `d/s` separately and compare them before buying a faster link: for 1500 bytes over 1000 km at 100 Mbps they are 0.12 ms and 5 ms, so a higher `R` would shorten the trip very little. [src:peterson-davie-perf]
3. For a single packet crossing `N` identical store-and-forward links with zero queuing and processing delay, multiply `(L/R + d/s)` by `N`; for `P` packets of equal length sent back to back, add another `(P - 1) x L/R` in total, because the packets overlap along the path. [src:dordal-packets]
4. Compute one-way BDP as `R x d_prop` to count bits in transit in one direction, and round-trip BDP as `R x RTT`, divided by 8, to size the required sender window in bytes while waiting for acknowledgments. [src:peterson-davie-perf] [src:dordal-perf]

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
  text: The physical 1000 km fiber adds 5 ms one way while pushing the 1500-byte packet takes only 0.12 ms. [src:dordal-packets] At a 40 ms RTT, sustaining 100 Mbps requires allowing 500,000 bytes in flight before the first acknowledgment returns. [src:peterson-davie-perf] [src:dordal-perf]
```

## Trace

```quarry-trace
caption: Trace how each metric responds when link rate R doubles from 100 Mbps to 200 Mbps
columns:
- Quantity
- At 100 Mbps
- At 200 Mbps
rows:
- cells:
  - Transmission `L/R` (1500 B)
  - "0.12 ms"
  - "0.06 ms"
  text: The same bits leave twice as fast, so a long run of packets also clears the link in half the time. [src:hpbn-latency]
- cells:
  - Propagation `d/s` (1000 km)
  - "5 ms"
  - "5 ms"
  text: Speed of light in fiber stays fixed regardless of link bandwidth. [src:peterson-davie-perf]
- cells:
  - Round-trip BDP (`RTT = 40 ms`)
  - "500 KB"
  - "1000 KB"
  text: A faster link requires twice as many bytes in flight during one RTT to stay full. [src:hpbn-tcp]
- cells:
  - Two-hop throughput (`R2 = 50 Mbps`)
  - "50 Mbps (`R1 = 100 Mbps`)"
  - "50 Mbps (`R1 = 200 Mbps`)"
  text: Because R2 stays at 50 Mbps, the bottleneck link caps end-to-end throughput at 50 Mbps in both cases. [src:dordal-perf]
```

## The trap

Never mix bytes with bits or binary MiB with decimal networking Mbps: networking bit rates use decimal powers of 10 (`1 Mbps = 1,000,000 bits/s`), while packet sizes are given in bytes (`x 8` to convert to bits). Dividing bytes by bits per second makes a transmission delay 8 times too small, and reading a BDP in bits as bytes makes a window 8 times too large. [src:hpbn-latency] [src:dordal-ch1]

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
  why: No flow can run faster than the slowest link on its path, so the limit is `min(1000, 40, 100) = 40 Mbps`.
  cite: dordal-perf
```
