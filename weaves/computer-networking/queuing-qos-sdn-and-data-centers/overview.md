---
id: "6f993ece-f051-5c1f-bc59-cee8df296a54"
slug: overview
title: Queuing, QoS, SDN, and data centers
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/queuing-qos-sdn-and-data-centers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - router-queuing-and-token-buckets
  - aqm-ecn-and-bufferbloat
  - sdn-openflow-and-data-centers
---

# Queuing, QoS, SDN, and data centers

## The story

Trace router queues, fair scheduling, and token buckets, address bufferbloat with active queue management and ECN, and design programmable SDN and Clos leaf-spine data center fabrics with ECMP.

## Vocabulary

```quarry-vocab
- id: wfq
  term: Weighted Fair Queuing (WFQ)
  plain: A packet scheduler that isolates flows into separate queues and serves each backlogged queue in proportion to its assigned weight.
- id: token-bucket
  term: token bucket
  plain: A traffic shaper or policer parameterized by steady refill rate r and maximum burst capacity b, permitting short bursts while enforcing a long-term average rate.
- id: bufferbloat
  term: bufferbloat
  plain: Excessive queuing latency caused by oversized drop-tail buffers filling completely under loss-based TCP load.
- id: aqm
  term: Active Queue Management (AQM)
  plain: Router queue policies such as RED and CoDel that drop or ECN-mark packets before a buffer overflows based on queue occupancy or packet sojourn time.
- id: ecn
  term: Explicit Congestion Notification (ECN)
  plain: IP and TCP header markings (ECT/CE in IP, ECE/CWR in TCP) letting routers signal congestion directly to endpoints instead of dropping marked packets.
- id: sdn
  term: Software-Defined Networking (SDN)
  plain: An architecture separating a logically centralized software control plane from programmable match-action data-plane switches via protocols like OpenFlow.
- id: ecmp
  term: Equal-Cost Multi-Path (ECMP)
  plain: Forwarding traffic across multiple equal-cost routes by hashing each packet's 5-tuple to map packets of a flow to one next hop while the path set remains unchanged.
```
