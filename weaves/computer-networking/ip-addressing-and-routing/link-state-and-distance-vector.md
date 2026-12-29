---
id: "7c073c51-9bae-5cef-abc6-61f93e882739"
slug: link-state-and-distance-vector
title: Link-state and distance-vector
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/ip-addressing-and-routing/link-state-and-distance-vector
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-routing
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.4 Routing (Distance-Vector and Link-State)'
    url: https://book.systemsapproach.org/internetworking/routing.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: rfc-2328
    publisher: IETF
    title: 'RFC 2328: OSPF Version 2'
    url: https://www.rfc-editor.org/rfc/rfc2328.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: kurose-ross-ch5
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Chapter 5: The Network Layer: Control Plane'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# Link-state and distance-vector

## In plain words

Networking separates the **data plane** (per-packet hardware forwarding via a local FIB) from the **control plane** (routing algorithms that compute the forwarding table). Inside one organization, **link-state** protocols (like **OSPF**) flood local link states across the applicable flooding scope so each router runs **Dijkstra's algorithm**, whereas **distance-vector** protocols (like **RIP**) advertise destination distance metrics to direct neighbors iteratively via **Bellman-Ford**. [src:peterson-davie-routing] [src:rfc-2328]

In **link-state routing**, every router floods a small **Link-State Advertisement (LSA)** listing its directly attached links and weights across its flooding scope (for example, within its OSPF area). Once every router holds the identical area topology graph, each runs Dijkstra's greedy algorithm from itself: repeatedly lock in the closest unvisited node `u` and relax every neighbor `v` whenever `D(u) + c(u, v) < D(v)`. Link-state converges fast and avoids routing loops, at the cost of flooding topology changes across the area. [src:rfc-2328]

In **distance-vector routing**, no router ever learns the full graph. Instead, router `x` stores a vector of estimated costs `D_x(y)` to destinations `y`, advertises destination metrics to its direct routing neighbors (as full, partial, or filtered updates), and updates `D_x(y) = min_v (c(x, v) + D_v(y))`. Good news (a link cost dropping) spreads rapidly, but bad news (a link failing or its cost rising sharply) can trigger the **count-to-infinity** loop as neighbors bounce stale lower-cost routes back and forth; **split horizon with poisoned reverse** mitigates two-node loops by advertising infinite cost back toward the neighbor used as next hop. [src:peterson-davie-routing] [src:kurose-ross-ch5]

## Picture

```quarry-visual
caption: Dijkstra's algorithm from A finds A -> B -> C -> D (cost 5), beating direct A -> C (5) + C -> D (2). [src:peterson-davie-routing]
alt: Left-to-right weighted router graph with four nodes A, B, C, D and edges A to B (cost 2), A to C (cost 5), B to C (cost 1), B to D (cost 6), and C to D (cost 2). [src:peterson-davie-routing]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Router A] -->|2| B[Router B]
        A -->|5| C[Router C]
        B -->|1| C
        B -->|6| D[Router D]
        C -->|2| D
    title: Weighted graph for Dijkstra
  alt: Left-to-right weighted router graph with four nodes A, B, C, D and edges A to B (cost 2), A to C (cost 5), B to C (cost 1), B to D (cost 6), and C to D (cost 2). [src:peterson-davie-routing]
```

![Left-to-right weighted router graph with four nodes A, B, C, D and edges A to B (cost 2), A to C (cost 5), B to C (cost 1), B to D (cost 6), and C to D (cost 2).](./assets/diagrams/link-state-and-distance-vector-picture-1.svg)

## Why it works

Enterprise campuses and ISP backbones run intra-domain IGPs such as OSPF or IS-IS so forwarding tables recompute automatically when a link fails. [src:rfc-2328] Link-state protocols flood topology changes and run Dijkstra on a shared map, whereas classic distance-vector protocols such as RIP exchange neighbor estimates iteratively via Bellman-Ford. [src:peterson-davie-routing]

## The rule

Compute intra-AS forwarding tables in the control plane using either link-state flooding plus Dijkstra (`min` unvisited node relaxation, OSPF) or iterative neighbor Bellman-Ford relaxation (`D_x(y) = min_v(c(x,v) + D_v(y))`), guarding distance-vector against count-to-infinity. [src:peterson-davie-routing] [src:rfc-2328]

## How to do it

1. Initialize Dijkstra from source `A`: set `D(A) = 0` and every other node's tentative distance to infinity, then add `A` to `N'` and relax each direct outgoing link `(A, v)` to set `D(v) = c(A, v)` with predecessor `A` (nodes without a direct link from `A` remain at infinity). [src:peterson-davie-routing]
2. Pick the unvisited node `u` with the smallest tentative distance `D(u)` and add `u` to the confirmed set `N'`. [src:peterson-davie-routing]
3. Relax every unvisited neighbor `v` of `u`: if `D(u) + c(u, v) < D(v)`, update `D(v)` and record `u` as `v`'s predecessor, then repeat selecting and relaxing until all reachable nodes are confirmed in `N'`. [src:peterson-davie-routing]
4. Build `A`'s forwarding table (FIB) by tracing each destination's predecessor chain back to the first hop leaving `A`. [src:kurose-ross-ch5]

## Worked example

```quarry-example
- id: computer-networking/ip-addressing-and-routing/link-state-and-distance-vector/dijkstra-4node-trace
  title: Run Dijkstra's algorithm from Router A on the 4-node graph
  code: |-
    python3 - <<'EOF'
    adj = {
        "A": {"B": 2, "C": 5},
        "B": {"C": 1, "D": 6},
        "C": {"D": 2},
        "D": {},
    }
    dist = {n: float("inf") for n in adj}
    prev = {}
    dist["A"] = 0
    unvisited = set(adj)
    while unvisited:
        u = min(unvisited, key=lambda n: dist[n])
        unvisited.remove(u)
        for v, w in adj[u].items():
            if v in unvisited and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                prev[v] = u

    def path_of(node):
        p = [node]
        while p[-1] in prev:
            p.append(prev[p[-1]])
        return "-".join(reversed(p))

    print(f"Shortest distances from A: B={dist['B']}, C={dist['C']} ({path_of('C')}), D={dist['D']} ({path_of('D')})")
    hops = {path_of(n).split("-")[1] for n in ("B", "C", "D")}
    print(f"All three destinations forward out of Router A via next hop {next(iter(hops))}")
    EOF
  stdin: ""
  output: |
    Shortest distances from A: B=2, C=3 (A-B-C), D=5 (A-B-C-D)
    All three destinations forward out of Router A via next hop B
  text: Relaxing via `B` improves `D(C)` from `5` to `3`, and relaxing via `C` improves `D(D)` from `8` to `5`. Even though `A` has a direct link to `C` of weight 5, the two-hop path `A-B-C` costs only 3, so `A`'s FIB routes `B`, `C`, and `D` through next hop `B`. [src:peterson-davie-routing]
```

## Trace

```quarry-trace
caption: Step-by-step Dijkstra distance table from Router A [src:peterson-davie-routing]
columns:
- Confirmed set N'
- D(B), prev
- D(C), prev
- D(D), prev
rows:
- cells:
  - '`{A}`'
  - '`2, A`'
  - '`5, A`'
  - '`inf`'
  text: Initial distances equal direct link weights from `A`; smallest unvisited is `B` (2). [src:peterson-davie-routing]
- cells:
  - '`{A, B}`'
  - locked (2)
  - '`3, B`'
  - '`8, B`'
  text: Path `A-B-C` (2+1=3) beats direct `A-C` (5); `B-D` sets tentative `D(D) = 8`. [src:peterson-davie-routing]
- cells:
  - '`{A, B, C}`'
  - locked (2)
  - locked (3)
  - '`5, C`'
  text: Path `A-B-C-D` (3+2=5) beats `A-B-D` (8). [src:peterson-davie-routing]
- cells:
  - '`{A, B, C, D}`'
  - locked (2)
  - locked (3)
  - locked (5)
  text: Every node is confirmed; next hop from `A` for `B`, `C`, and `D` is `B`. [src:peterson-davie-routing]
```

## The trap

Do not assume poisoned reverse resolves count-to-infinity on ALL topologies: poisoned reverse breaks loops involving two directly adjacent routers, but a loop spanning three or more routers can still bounce stale costs upward until hitting the protocol's infinity cap (16 hops in RIP). Also note Dijkstra assumes non-negative link weights. [src:peterson-davie-routing] [src:kurose-ross-ch5]

## Quick checks

```quarry-quick
- id: computer-networking/ip-addressing-and-routing/link-state-and-distance-vector/control-vs-data-plane
  q: What is the key difference between a router's data plane and control plane?
  a: The data plane forwards individual packets at line speed using the local forwarding table (FIB), while the control plane runs routing protocols (OSPF, BGP) to compute those tables.
  why: Separating millisecond-scale routing computations from nanosecond-scale packet lookups lets hardware switch millions of packets per second.
  cite: kurose-ross-ch5
- id: computer-networking/ip-addressing-and-routing/link-state-and-distance-vector/dijkstra-vs-bellman-ford
  q: In link-state routing (OSPF), what information does each router flood, compared with what a distance-vector router advertises?
  a: An OSPF router floods information about its local links and costs within its applicable flooding scope (such as its area); a distance-vector router advertises destination distance metrics to its direct routing neighbors.
  why: Area-scoped LSA flooding gives every OSPF router the topology graph for Dijkstra, whereas distance-vector protocols exchange destination metrics (full, partial, or filtered updates) with direct neighbors.
  cite: peterson-davie-routing
- id: computer-networking/ip-addressing-and-routing/link-state-and-distance-vector/count-to-infinity-trigger
  q: When does the count-to-infinity problem happen in distance-vector routing?
  a: When a link fails or its cost rises sharply ('bad news'), and neighbors mistakenly adopt each other's stale lower-cost advertisements in a loop.
  why: Because routers lack full topology visibility, a neighbor may advertise a path that actually routes back through the failed link.
  cite: peterson-davie-routing
```
