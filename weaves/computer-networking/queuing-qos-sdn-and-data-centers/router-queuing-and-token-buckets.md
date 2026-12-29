---
id: "203d554a-5b4c-583e-b6ba-0cf129b9c8c2"
slug: router-queuing-and-token-buckets
title: Router queuing and token buckets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/queuing-qos-sdn-and-data-centers/router-queuing-and-token-buckets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-qos
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 6.2 Queuing Disciplines and 6.5 Quality of Service'
    url: https://book.systemsapproach.org/congestion/queuing.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: rfc-2474
    publisher: IETF
    title: 'RFC 2474: Definition of the Differentiated Services Field (DS Field)'
    url: https://www.rfc-editor.org/rfc/rfc2474.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: kurose-ross-ch4
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): What''s Inside a Router?'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# Router queuing and token buckets

## In plain words

Inside a router, packets enter **input ports**, cross a **switching fabric**, and contend for **output queues** whose delay grows nonlinearly as link utilization approaches 100%. Scheduling policies (**FIFO drop-tail**, **Priority Queuing**, and **Weighted Fair Queuing (WFQ)**) plus **token bucket** shapers and **DiffServ** QoS markings determine packet service order and burst bounds. [src:peterson-davie-qos] [src:kurose-ross-ch4]

In a classic **M/M/1 queue**, mean time in system divided by mean service time equals `1 / (1 - rho)` (while mean waiting time in the queue alone divided by mean service time is `rho / (1 - rho)`), where `rho` is arrival rate divided by service rate: at 50% load the system-time ratio is `2x`, at 80% load it is `5x`, and at 95% load it reaches `20x`. Inside an input-queued switch, a packet waiting for a busy output port can stall packets behind it bound for idle output ports (**head-of-line blocking**); input ports using **virtual output queues (VOQs)** maintain a separate input buffer per output port, and higher-speedup switching fabrics transfer packets faster than a single link's line rate. [src:peterson-davie-qos]

At output ports, **FIFO drop-tail** serves packets in arrival order and discards newcomers when full, so a bursty UDP flow or bulk backup can queue ahead of interactive calls. **Strict Priority Queuing** serves high-priority packets (marked via IP **DSCP** DiffServ bits) ahead of lower-priority queues, risking starvation of lower classes unless paired with rate limits. **Weighted Fair Queuing (WFQ)** gives each class a separate queue and allocates each active class a minimum bandwidth share proportional to weight `w_i / sum(w)`. To enforce rate envelopes at network edges, a **token bucket** accumulates tokens at steady rate `r` up to cap `b`; sending an `L`-byte packet consumes `L` tokens, bounding bytes emitted over any interval `t` to at most **`r * t + b`**. [src:peterson-davie-qos] [src:rfc-2474]

## Picture

```quarry-visual
caption: Calculated M/M/1 values of mean time in system divided by mean service time, 1 / (1 - rho), climb nonlinearly as utilization rho approaches 1 (mean queue wait alone divided by service time is rho / (1 - rho)). [src:peterson-davie-qos]
alt: Line chart plotting calculated M/M/1 values of 1 / (1 - rho) (mean time in system divided by mean service time) at utilization rho from 0.1 (1.11) and 0.5 (2) up to 0.8 (5), 0.9 (10), and 0.95 (20). [src:peterson-davie-qos]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Queue delay factor vs link load
      data:
        values:
        - rho: 0.1
          mult: 1.11
        - rho: 0.3
          mult: 1.43
        - rho: 0.5
          mult: 2
        - rho: 0.7
          mult: 3.33
        - rho: 0.8
          mult: 5
        - rho: 0.85
          mult: 6.67
        - rho: 0.9
          mult: 10
        - rho: 0.95
          mult: 20
      mark: line
      encoding:
        x:
          field: rho
          type: quantitative
          title: Utilization (rho)
        "y":
          field: mult
          type: quantitative
          title: Delay factor
  alt: Line chart plotting calculated M/M/1 values of 1 / (1 - rho) (mean time in system divided by mean service time) at utilization rho from 0.1 (1.11) and 0.5 (2) up to 0.8 (5), 0.9 (10), and 0.95 (20). [src:peterson-davie-qos]
```

![Line chart plotting calculated M/M/1 values of 1 / (1 - rho) (mean time in system divided by mean service time) at utilization rho from 0.1 (1.11) and 0.5 (2) up to 0.8 (5), 0.9 (10), and 0.95 (20).](./assets/diagrams/router-queuing-and-token-buckets-picture-1.svg)

## Why it works

Running links at 95% average utilization drives the M/M/1 system-time ratio `1 / (1 - rho)` to 20x service time because delay diverges near `rho = 1`. [src:peterson-davie-qos] WFQ and token buckets specify explicit bandwidth shares and burst-rate envelopes when allocating egress capacity among voice, video, database control, and bulk flows. [src:rfc-2474]

## The rule

Provision link headroom below the steep M/M/1 queuing knee, allocate bandwidth shares across traffic classes with WFQ and DiffServ DSCP markings, and bound bursty edge sources with a token bucket (`max bytes in interval t <= r*t + b`). [src:peterson-davie-qos] [src:rfc-2474]

## How to do it

1. Identify whether contention sits at input ports (HOL blocking) or output ports (multiple flows converging onto one slower egress link). [src:kurose-ross-ch4]
2. Compute each WFQ class's minimum bandwidth share as `R_i = R * (w_i / sum(w))` across active queues. [src:peterson-davie-qos]
3. Size a token bucket by specifying steady refill rate `r`, burst depth `b`, and peak egress link rate `P` (`P > r`); maximum burst duration at peak rate `P` is `T_burst = b / (P - r)`. [src:peterson-davie-qos]
4. Distinguish **traffic shaping** (buffering excess packets until tokens refill) from **policing** (dropping or remarking excess packets immediately). [src:rfc-2474]

## Worked example

```quarry-example
- id: computer-networking/queuing-qos-sdn-and-data-centers/router-queuing-and-token-buckets/token-bucket-and-wfq-math
  title: Compute token-bucket max burst duration and WFQ rate shares
  code: |-
    python3 - <<'EOF'
    b_mb, r_mbps, p_mbps = 2, 2, 10
    t_burst = b_mb / (p_mbps - r_mbps)
    burst_mb = p_mbps * t_burst

    link_mbps = 100
    w = [5, 3, 2]
    active_all = [link_mbps * wi / sum(w) for wi in w]
    active_12 = [link_mbps * wi / sum(w[:2]) for wi in w[:2]]

    print(f"Max burst duration: {t_burst:.2f} s ({burst_mb:.1f} MB sent at {p_mbps} MB/s before throttling to {r_mbps} MB/s)")
    print(f"WFQ active shares: {active_all[0]:.0f} / {active_all[1]:.0f} / {active_all[2]:.0f} Mbps (work-conserving: {active_12[0]:.1f} / {active_12[1]:.1f} Mbps when Class 3 is idle)")
    EOF
  stdin: ""
  output: |
    Max burst duration: 0.25 s (2.5 MB sent at 10 MB/s before throttling to 2 MB/s)
    WFQ active shares: 50 / 30 / 20 Mbps (work-conserving: 62.5 / 37.5 Mbps when Class 3 is idle)
  text: 'While the bucket drains at peak rate `10 MB/s`, fresh tokens arrive at `2 MB/s`, so the net drain rate is `8 MB/s`, sustaining the burst for `0.25 s` (`2.5 MB`). WFQ is work-conserving: unused capacity from idle classes redistributes proportionally to active weights. [src:peterson-davie-qos]'
```

## Trace

```quarry-trace
caption: Compare three output schedulers and one token-bucket shaper handling a 10 Mbps bulk flow beside a 1 Mbps voice flow [src:peterson-davie-qos] [src:rfc-2474]
columns:
- Discipline
- Voice behavior
- Tradeoff
rows:
- cells:
  - FIFO Drop-Tail
  - Queued behind bulk burst
  - Simplest hardware, zero flow isolation
  text: An aggressive sender fills the shared queue and adds queuing delay for other flows. [src:peterson-davie-qos]
- cells:
  - Strict Priority
  - Served ahead of queued lower-priority packets (after any packet already in transmission)
  - High-priority flood can starve lower queues
  text: A packet already being transmitted finishes first; without admission control or policing, high-priority traffic can starve lower queues. [src:peterson-davie-qos]
- cells:
  - Weighted Fair Queuing
  - Served from its own weighted queue
  - Allocates weighted share while staying work-conserving
  text: Places each class in its own queue and serves backlogged queues in proportion to their assigned weights, allocating each active class a minimum rate share of `w_i / sum(w)`. [src:peterson-davie-qos]
- cells:
  - Token Bucket Shaper
  - Bounded burst ingress
  - Enforces `r*t + b` rate envelope at network edge
  text: Buffers excess packets until tokens accumulate at rate `r`. [src:rfc-2474]
```

## The trap

Do not assume a token bucket of burst size `b = 2 MB` can transmit only `2 MB` during a peak burst: tokens keep refilling at rate `r` while the bucket drains, so total data emitted at peak rate `P` before hitting steady rate `r` is `P * b / (P - r)` (`2.5 MB` above), strictly larger than `b`. [src:peterson-davie-qos]

## Quick checks

```quarry-quick
- id: computer-networking/queuing-qos-sdn-and-data-centers/router-queuing-and-token-buckets/token-bucket-burst-formula
  q: A token bucket has capacity `b = 1 MB`, refill rate `r = 5 MB/s`, and peak egress rate `P = 25 MB/s`. Starting full, how long can it transmit at peak rate `25 MB/s`?
  a: '`0.05 s` (50 ms).'
  why: Net bucket drain rate is `P - r = 20 MB/s`, so `T = 1 MB / 20 MB/s = 0.05 s`.
  cite: peterson-davie-qos
- id: computer-networking/queuing-qos-sdn-and-data-centers/router-queuing-and-token-buckets/wfq-idle-redistribution
  q: A 100 Mbps router egress link schedules three classes with WFQ weights `w1 = 3`, `w2 = 2`, `w3 = 5`. When class 3 has no packets queued while classes 1 and 2 remain continuously backlogged, what throughput does each active class obtain?
  a: Class 1 receives `60 Mbps` and class 2 receives `40 Mbps`.
  why: 'Because WFQ is work-conserving, the idle weight is redistributed across active classes: total active weight is `3 + 2 = 5`, giving class 1 `3/5` of 100 Mbps (60 Mbps) and class 2 `2/5` (40 Mbps).'
  cite: peterson-davie-qos
- id: computer-networking/queuing-qos-sdn-and-data-centers/router-queuing-and-token-buckets/shaping-vs-policing
  q: What is the operational difference between a traffic shaper and a traffic policer when packets exceed the token bucket?
  a: A shaper buffers excess packets until tokens accumulate; a policer drops or re-marks excess packets immediately without delaying them.
  why: Shapers smooth bursty egress at the cost of buffer delay, whereas policers enforce strict ingress caps immediately.
  cite: rfc-2474
```
