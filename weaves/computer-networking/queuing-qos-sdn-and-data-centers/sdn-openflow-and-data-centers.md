---
id: "748ddb5a-659e-50c0-9211-b17733c328de"
slug: sdn-openflow-and-data-centers
title: SDN, OpenFlow, and data centers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/queuing-qos-sdn-and-data-centers/sdn-openflow-and-data-centers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-sdn
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.5 Implementation & Software-Defined Networks'
    url: https://book.systemsapproach.org/internetworking/impl.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch4
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Generalized Forwarding and SDN'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
  - id: kurose-ross-ch6
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Data Center Networking'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
  - id: ucb-cs168
    publisher: University of California, Berkeley
    title: 'UC Berkeley CS 168: Introduction to the Internet: Data Center Networks & SDN'
    url: https://cs168.io/
    accessed: "2026-12-09"
    license: All rights reserved
---

# SDN, OpenFlow, and data centers

## In plain words

**Software-Defined Networking (SDN)** decouples a logically centralized software **controller** from commodity switches programmed via **match-action** flow tables (such as **OpenFlow**). Inside hyperscale data centers, flat **Clos / leaf-spine** and **fat-tree** topologies replace single-root trees and use **Equal-Cost Multi-Path (ECMP)** flow hashing across parallel east-west paths between servers. [src:peterson-davie-sdn] [src:kurose-ross-ch4]

In a traditional router, each box runs its own monolithic control plane (OSPF/BGP) and forwards solely by destination IP longest-prefix match. In **SDN**, the switch data plane executes generalized **match-action rules** installed by a remote controller over a control channel: match any combination of MAC, VLAN, IP, and TCP/UDP port fields, increment packet/byte counters, and execute actions such as forwarding out a port, rewriting headers, dropping (firewalling), or encapsulating to the controller. [src:peterson-davie-sdn]

Classic 3-tier enterprise trees experience **oversubscription** at their upper tiers when microservice containers exchange east-west RPCs, and Spanning Tree blocks redundant links to maintain a loop-free forwarding topology rather than using parallel links simultaneously. A **Clos (leaf-spine) / fat-tree** fabric connects every Top-of-Rack **leaf** switch to every **spine** switch with bidirectional links, creating as many active 2-hop equal-cost leaf-spine-leaf paths between any two racks as there are spine switches; when total leaf downlink capacity matches total spine uplink capacity, the leaf has a 1:1 downlink-to-uplink oversubscription ratio. Routers spread traffic across parallel spines using **ECMP**: hashing each packet's **5-tuple** `(src IP, dst IP, proto, src port, dst port)` maps all packets of one flow to a single next-hop spine while the next-hop set stays unchanged, whereas per-packet round-robin striping sends consecutive segments of a TCP flow across different spines whose queue depths differ, which can deliver segments out of order and trigger duplicate ACKs. [src:kurose-ross-ch6] [src:ucb-cs168]

## Picture

```quarry-visual
caption: An SDN controller programs Leaf-Spine switches connected by bidirectional links so ECMP can hash flows across two equal-cost spine paths between racks. [src:peterson-davie-sdn]
alt: 'Top-down Clos fabric diagram: SDN Controller at top programs Spine 1, Spine 2, Leaf 1 (Rack A), and Leaf 2 (Rack B); bidirectional links connect each Spine to both Leaf 1 and Leaf 2, creating two equal-cost paths between racks. [src:peterson-davie-sdn] [src:kurose-ross-ch6]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        C[SDN Controller] -.-> S1[Spine 1]
        C -.-> S2[Spine 2]
        C -.-> L1[Leaf 1 Rack A]
        C -.-> L2[Leaf 2 Rack B]
        S1 <--> L1
        S1 <--> L2
        S2 <--> L1
        S2 <--> L2
    title: SDN-managed Leaf-Spine Clos
  alt: 'Top-down Clos fabric diagram: SDN Controller at top programs Spine 1, Spine 2, Leaf 1 (Rack A), and Leaf 2 (Rack B); bidirectional links connect each Spine to both Leaf 1 and Leaf 2, creating two equal-cost paths between racks. [src:peterson-davie-sdn] [src:kurose-ross-ch6]'
```

![Top-down Clos fabric diagram: SDN Controller at top programs Spine 1, Spine 2, Leaf 1 (Rack A), and Leaf 2 (Rack B); bidirectional links connect each Spine to both Leaf 1 and Leaf 2, creating two equal-cost paths between racks.](./assets/diagrams/sdn-openflow-and-data-centers-picture-1.svg)

## Why it works

Cloud virtual private clouds (VPCs), load balancers, and modern AI training clusters depend directly on SDN match-action pipelines and Clos topologies. [src:peterson-davie-sdn] Per-flow 5-tuple ECMP hashing spreads flows across parallel spines while keeping each flow's packets ordered, and it is also why two large elephant flows can still collide on one spine link. [src:kurose-ross-ch6]

## The rule

Use SDN match-action tables (`match header fields -> forward/drop/modify/controller`) to unify routing, NAT, and firewalling in software, wire data centers in multi-path Clos leaf-spine fabrics with bidirectional leaf-spine links, and hash flows across equal-cost spines using 5-tuple ECMP. [src:peterson-davie-sdn] [src:kurose-ross-ch6]

## How to do it

1. Read an OpenFlow table from highest priority down: match packet fields (`in_port`, `eth_dst`, `ipv4_dst`, `tcp_dst`), update counters, and execute the matched action. [src:peterson-davie-sdn]
2. Count parallel equal-cost paths between any two distinct racks in a leaf-spine fabric: it equals the number of spine switches `S`. [src:kurose-ross-ch6]
3. Verify a leaf switch's oversubscription ratio by comparing total downlink bandwidth to servers against total uplink bandwidth to all spines (`downlinks / uplinks`). [src:kurose-ross-ch6]
4. Compute ECMP path selection as `hash(src_ip, dst_ip, proto, src_port, dst_port) mod N_paths`; while the set of available spine next hops stays unchanged, packets with the same 5-tuple follow the same spine. [src:kurose-ross-ch6]

## Worked example

```quarry-example
- id: computer-networking/queuing-qos-sdn-and-data-centers/sdn-openflow-and-data-centers/openflow-table-and-clos-bisection
  title: Evaluate an OpenFlow match-action table and Leaf-Spine capacity
  code: |-
    python3 - <<'EOF'
    import ipaddress

    rules = [
        (200, ipaddress.IPv4Network("10.1.2.0/24"), 22, "DROP"),
        (100, ipaddress.IPv4Network("10.1.2.0/24"), None, "OUTPUT(port=3)"),
        (0, ipaddress.IPv4Network("0.0.0.0/0"), None, "CONTROLLER"),
    ]
    def evaluate(dst_ip, tcp_dst):
        addr = ipaddress.IPv4Address(dst_ip)
        for prio, net, port, action in sorted(rules, key=lambda r: -r[0]):
            if addr in net and (port is None or port == tcp_dst):
                return prio, action

    pa = evaluate("10.1.2.5", 22)
    pb = evaluate("10.1.2.5", 443)
    print(f"Packet A (SSH): {pa[1]} by rule {pa[0]} | Packet B (HTTPS): {pb[1]} by rule {pb[0]}")

    spines = 4
    uplink_g = spines * 100
    downlink_g = 16 * 25
    ratio = downlink_g // uplink_g
    print(f"Clos fabric: {ratio}:1 oversubscription ratio (downlink-to-uplink), {spines} equal-cost ECMP paths between any two leaves")
    EOF
  stdin: ""
  output: |
    Packet A (SSH): DROP by rule 200 | Packet B (HTTPS): OUTPUT(port=3) by rule 100
    Clos fabric: 1:1 oversubscription ratio (downlink-to-uplink), 4 equal-cost ECMP paths between any two leaves
  text: One OpenFlow switch evaluates rules in priority order, dropping SSH via rule 200 and forwarding HTTPS to `10.1.2.0/24` out port 3 via rule 100. Pairing `400G` of server downlinks with `400G` of spine uplinks yields a 1:1 downlink-to-uplink oversubscription ratio and 4 equal-cost ECMP paths between any two leaves. [src:peterson-davie-sdn] [src:kurose-ross-ch6]
```

## Trace

```quarry-trace
caption: Trace how a Leaf switch hashes two TCP flows across 4 Spines with ECMP (illustrative hash residues) [src:kurose-ross-ch6]
columns:
- Flow 5-tuple
- Illustrative hash mod 4
- Chosen path
rows:
- cells:
  - Flow 1 (`10.0.1.5:51000 -> 10.0.2.8:443, TCP`)
  - '`1`'
  - Leaf 1 -> Spine 2 -> Leaf 2 (packets of Flow 1 while path set is stable)
  text: Per-flow hashing maps all packets with the same 5-tuple to one next-hop spine while the next-hop set stays unchanged (residue `1` is illustrative because the hash function is unspecified). [src:kurose-ross-ch6]
- cells:
  - Flow 2 (`10.0.1.5:51001 -> 10.0.2.8:443, TCP`)
  - '`3`'
  - Leaf 1 -> Spine 4 -> Leaf 2 (packets of Flow 2 while path set is stable)
  text: Changing only the source port can map Flow 2 onto a separate spine link (residue `3` is illustrative). [src:kurose-ross-ch6]
- cells:
  - Spine 2 fails
  - Rehash mod 3
  - Control plane removes Spine 2; active flows rehash across 3 remaining spines
  text: Losing Spine 2 removes one of four paths and reduces total uplink capacity by 25% when all four uplinks have equal capacity. [src:ucb-cs168]
```

## The trap

Never balance TCP packets across ECMP spines by per-packet round-robin. Slight queue-length differences between spines cause packets from the same TCP flow to arrive out of order, triggering 3 duplicate ACKs and causing TCP to needlessly reduce `cwnd` even when links are uncongested. Hash per-flow (5-tuple) instead. [src:kurose-ross-ch6]

## Quick checks

```quarry-quick
- id: computer-networking/queuing-qos-sdn-and-data-centers/sdn-openflow-and-data-centers/why-5tuple-ecmp
  q: Why does ECMP hash each packet's 5-tuple instead of spraying packets of one TCP connection round-robin across all spine switches?
  a: Per-packet round-robin striping sends consecutive segments across different spines with different queue depths, which can deliver segments out of order and trigger duplicate ACKs, whereas 5-tuple hashing maps all packets of one TCP connection to a single spine path while the next-hop set stays unchanged.
  why: Every packet of one TCP connection shares the same 5-tuple `(src IP, dst IP, proto, src port, dst port)`, so deterministic hashing selects one next-hop spine while the path set is stable.
  cite: kurose-ross-ch6
- id: computer-networking/queuing-qos-sdn-and-data-centers/sdn-openflow-and-data-centers/openflow-match-action
  q: How does an OpenFlow match-action table generalize a traditional IP router's forwarding table?
  a: It matches combinations of Layer 2, 3, and 4 header fields (MAC, VLAN, IP, ports) and can forward, drop, modify headers, or punt packets to a central controller.
  why: Traditional IP forwarding matches only destination IP prefixes and chooses an egress interface, whereas match-action unifies switching, routing, NAT, and firewalling.
  cite: peterson-davie-sdn
- id: computer-networking/queuing-qos-sdn-and-data-centers/sdn-openflow-and-data-centers/clos-vs-tree
  q: Why did hyperscale data centers replace traditional 3-tier trees with Clos leaf-spine / fat-tree topologies?
  a: Connecting every leaf switch to every spine switch creates parallel 2-hop active equal-cost east-west paths across commodity switches (equal in count to the number of spines), whereas Spanning Tree on a 3-tier tree blocks redundant links to maintain a loop-free forwarding topology.
  why: Server-to-server east-west traffic dominates cloud clusters, and Clos fabrics forward across all parallel spine paths simultaneously rather than blocking redundant links as Spanning Tree does.
  cite: ucb-cs168
```
