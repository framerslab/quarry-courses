---
id: c08cb3e4-ab22-5470-af35-69f1fa3f1e5a
slug: inter-as-routing-with-bgp
title: Inter-AS routing with BGP
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/ip-addressing-and-routing/inter-as-routing-with-bgp
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-4271
    publisher: IETF
    title: 'RFC 4271: A Border Gateway Protocol 4 (BGP-4)'
    url: https://www.rfc-editor.org/rfc/rfc4271.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-bgp
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 4.1 Global Internet (BGP)'
    url: https://book.systemsapproach.org/scaling/global.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch5
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Routing Among the ISPs: BGP'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# Inter-AS routing with BGP

## In plain words

The global internet is a federation of tens of thousands of independently operated networks called **Autonomous Systems (ASes)** glued together by **BGP (Border Gateway Protocol)**. Unlike shortest-path intra-AS routing, BGP is a **path-vector** protocol running over TCP port 179 that selects routes by **business policy** first (`LOCAL-PREF`, customer over peer over provider) and detects inter-AS loops by checking the full **`AS-PATH`**. [src:rfc-4271] [src:peterson-davie-bgp]

Border routers speak **eBGP** across AS boundaries to advertise reachable CIDR prefixes paired with path attributes: most importantly `AS-PATH` (each eBGP router prepends its own AS number when announcing a route to an external neighbor, recording the list of AS numbers traversed) and `NEXT-HOP` (the router IP to reach the first hop). Inside an AS, routers propagate those external routes using **iBGP**, while relying on the intra-AS IGP (like OSPF) to reach the `NEXT-HOP` via **hot-potato routing**, handing traffic off to the closest exit border router to minimize internal backbone cost. [src:rfc-4271]

BGP export policies follow the **Gao-Rexford valley-free** economic rule: an AS earns revenue from its **customers**, exchanges traffic settlement-free with **peers**, and pays its upstream **providers**. Therefore, an AS advertises its customer routes to everyone, but advertises peer and provider routes **only to its own customers**, never carrying unpaid transit between two peers or two providers. When choosing among competing routes to the same prefix, BGP evaluates: (1) highest `LOCAL-PREF` (policy), (2) shortest `AS-PATH`, (3) closest IGP `NEXT-HOP` (hot-potato), and (4) lowest router ID tie-breaker. Because classic BGP trusts neighbor announcements, operators deploy **RPKI (Resource Public Key Infrastructure)** cryptographic Route Origin Authorizations to validate origin AS announcements against accidental or malicious **BGP prefix hijacks**. [src:peterson-davie-bgp] [src:kurose-ross-ch5]

## Picture

```quarry-visual
caption: Valley-free BGP exports customer routes to all neighbors, but blocks transit between peers or providers. [src:peterson-davie-bgp]
alt: 'Top-down AS relationship flowchart: Tier-1 AS1 connects down as provider to ISP AS2 and Peer AS3; AS2 and AS3 are joined by an undirected peer link (no peer-to-peer transit), with AS3 drawn below AS2 in the top-down layout; ISP AS2 serves Customer AS4 below. [src:peterson-davie-bgp]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        P[Tier-1 AS1] -->|provider| A[ISP AS2]
        P -->|provider| B[Peer AS3]
        A ---|peer| B
        A -->|customer| C[Cust AS4]
    title: Valley-free AS relationships
  alt: 'Top-down AS relationship flowchart: Tier-1 AS1 connects down as provider to ISP AS2 and Peer AS3; AS2 and AS3 are joined by an undirected peer link (no peer-to-peer transit), with AS3 drawn below AS2 in the top-down layout; ISP AS2 serves Customer AS4 below. [src:peterson-davie-bgp]'
```

![Top-down AS relationship flowchart: Tier-1 AS1 connects down as provider to ISP AS2 and Peer AS3; AS2 and AS3 are joined by an undirected peer link (no peer-to-peer transit), with AS3 drawn below AS2 in the top-down layout; ISP AS2 serves Customer AS4 below.](./assets/diagrams/inter-as-routing-with-bgp-picture-1.svg)

## Why it works

A single mistaken BGP announcement can blackhole traffic across a large network because routers propagate more-specific prefixes globally. [src:peterson-davie-bgp] Across Autonomous Systems, route selection and propagation are governed by `LOCAL-PREF`, `AS-PATH`, valley-free export policies, and RPKI origin validation. [src:rfc-4271] [src:peterson-davie-bgp]

## The rule

Normally exclude any received BGP route whose `AS-PATH` already contains your own ASN (subject to configured exceptions), pick routes by `LOCAL-PREF` before shortest `AS-PATH` and hot-potato exit cost, apply valley-free export policy (only carry transit when a paying customer is on at least one end), and prepend your own ASN to `AS-PATH` on outgoing eBGP announcements. [src:rfc-4271] [src:peterson-davie-bgp]

## How to do it

1. Inspect `AS-PATH` on every incoming eBGP update and by default exclude any route that already contains your own ASN (subject to configured exceptions). [src:rfc-4271]
2. Classify each neighbor link as customer (pays you), peer (settlement-free), or provider (you pay them) to assign `LOCAL-PREF`. [src:peterson-davie-bgp]
3. Rank eligible candidate routes to the same prefix in order: highest `LOCAL-PREF` (customer > peer > provider), shortest `AS-PATH`, lowest IGP distance to `NEXT-HOP` (hot-potato). [src:kurose-ross-ch5]
4. Apply valley-free export filtering to the selected route (exporting customer routes to everyone, and peer or provider routes ONLY to customers), and prepend your own AS number to `AS-PATH` on each outgoing eBGP announcement. [src:rfc-4271] [src:peterson-davie-bgp]

## Worked example

```quarry-example
- id: computer-networking/ip-addressing-and-routing/inter-as-routing-with-bgp/bgp-decision-and-valley-free
  title: Evaluate competing BGP routes and valley-free export filtering
  code: |-
    python3 - <<'EOF'
    routes = [
        {"name": "Route 1", "via": "Provider AS 65001", "local_pref": 100, "as_path": [65001, 65009]},
        {"name": "Route 2", "via": "Customer AS 65004", "local_pref": 200, "as_path": [65004, 65008, 65009]},
    ]
    winner = min(routes, key=lambda r: (-r["local_pref"], len(r["as_path"])))
    print(f"Selected route: {winner['name']} via {winner['via']} (LOCAL-PREF {winner['local_pref']} beats shorter AS-PATH)")

    def allow_export(learned_from, export_to):
        return learned_from == "customer" or export_to == "customer"

    to_cust = "ALLOWED" if allow_export("peer", "customer") else "BLOCKED"
    to_prov = "ALLOWED" if allow_export("peer", "provider") else "BLOCKED"
    print(f"Export rule: Peer route -> Customer {to_cust}; Peer route -> Provider {to_prov}")
    EOF
  stdin: ""
  output: |
    Selected route: Route 2 via Customer AS 65004 (LOCAL-PREF 200 beats shorter AS-PATH)
    Export rule: Peer route -> Customer ALLOWED; Peer route -> Provider BLOCKED
  text: 'Policy outranks hop count in BGP: even though the customer route crosses 3 AS hops versus 2 through the upstream provider, higher `LOCAL-PREF` prefers the paying customer link. Blocking export of peer routes to providers enforces valley-free routing. [src:rfc-4271] [src:peterson-davie-bgp]'
```

## Trace

```quarry-trace
caption: Trace valley-free BGP route export decisions at ISP AS2 [src:peterson-davie-bgp]
columns:
- Route learned from
- Export to Customer?
- Export to Peer / Provider?
rows:
- cells:
  - Own prefixes / Customer AS4
  - "Yes"
  - Yes (both peers and providers)
  text: Customer pays AS2 for global reachability, so AS2 advertises customer prefixes everywhere. [src:peterson-davie-bgp]
- cells:
  - Peer AS3
  - "Yes"
  - No (blocked)
  text: AS2 will not haul unpaid transit traffic from a peer up to a paid provider or across to another peer. [src:peterson-davie-bgp]
- cells:
  - Provider AS1
  - "Yes"
  - No (blocked)
  text: AS2 pays AS1 for transit, so it sells that reachability only to its own customers. [src:peterson-davie-bgp]
```

## The trap

Never assume BGP always picks the shortest `AS-PATH` or the lowest physical latency. `LOCAL-PREF` (economic policy) beats `AS-PATH` length, and an AS hop count says nothing about whether a single AS spans one city or an entire continent. Also remember that advertising a more-specific `/24` inside someone else's `/16` hijacks traffic globally because routers always apply longest-prefix match first, which is why operators deploy RPKI Route Origin Validation. [src:rfc-4271] [src:peterson-davie-bgp]

## Quick checks

```quarry-quick
- id: computer-networking/ip-addressing-and-routing/inter-as-routing-with-bgp/bgp-loop-prevention
  q: How does BGP detect and prevent inter-domain routing loops without running Dijkstra across the entire global internet?
  a: In ordinary eBGP, each router prepends its own AS number to `AS-PATH` on outgoing announcements and checks received `AS-PATH` lists for its own ASN to detect loops, excluding those routes from selection by default (subject to configured exceptions).
  why: Carrying the full path of traversed Autonomous Systems lets a router spot announcements looping back through its own AS and exclude them by default.
  cite: rfc-4271
- id: computer-networking/ip-addressing-and-routing/inter-as-routing-with-bgp/local-pref-beats-as-path
  q: An ISP learns a prefix via a provider (`LOCAL-PREF = 100`, `AS-PATH` length 2) and via a peer (`LOCAL-PREF = 150`, `AS-PATH` length 4). Which route does BGP choose?
  a: The peer route (`LOCAL-PREF = 150`).
  why: BGP evaluates `LOCAL-PREF` strictly before `AS-PATH` length so business policy overrides hop count.
  cite: peterson-davie-bgp
- id: computer-networking/ip-addressing-and-routing/inter-as-routing-with-bgp/hot-potato-meaning
  q: What is hot-potato routing in BGP?
  a: Choosing the eBGP exit router with the lowest intra-AS IGP cost so traffic leaves your own network as soon as possible.
  why: When two exits tie on `LOCAL-PREF` and `AS-PATH`, handing the packet to the neighboring AS quickly saves internal backbone capacity.
  cite: kurose-ross-ch5
```
