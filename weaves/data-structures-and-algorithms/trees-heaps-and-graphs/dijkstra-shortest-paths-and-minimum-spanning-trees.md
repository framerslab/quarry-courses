---
id: f82fb905-4b3d-560f-9463-2a89b5d43127
slug: dijkstra-shortest-paths-and-minimum-spanning-trees
title: Dijkstra, Bellman-Ford and MSTs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/trees-heaps-and-graphs/dijkstra-shortest-paths-and-minimum-spanning-trees
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: erickson-alg
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms: Shortest Paths and Minimum Spanning Trees'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020) Syllabus"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Minimum Spanning Trees and Shortest Paths'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
  - id: psf-heapq
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: heapq'
    url: https://docs.python.org/3.13/library/heapq.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
---

# Dijkstra, Bellman-Ford and MSTs

## In plain words

On weighted graphs, Dijkstra's algorithm computes single-source shortest paths in O((V + E) log V) time when all edge weights are non-negative, while Bellman-Ford handles negative edge weights and detects negative cycles in O(V * E) time. Minimum spanning tree (MST) algorithms, Kruskal's and Prim's, connect all vertices of an undirected weighted graph at minimum total edge weight using the cut property. [src:erickson-alg] [src:sedgewick-algs4]

Shortest-path algorithms and MST algorithms solve fundamentally different objectives: shortest distance from one source (via greedy min-heap relaxation in Dijkstra or repeated full-edge relaxation passes in Bellman-Ford) versus the cheapest acyclic network linking every vertex (via greedy edge selection with Union-Find in Kruskal or a min-heap in Prim). [src:mit-6006]

## Picture

```quarry-visual
caption: 'Weighted graph: shortest S-to-T path S -> A -> C -> T has cost 5; undirected MST has cost 6 [src:sedgewick-algs4]'
alt: Left-to-right directed weighted graph showing vertices S, A, B, C, and T connected by labeled edges from source S to target T.
text: Edges carry weights S to A (2), S to B (5), A to C (1), B to C (1), A to T (6), and C to T (2); the shortest directed path from S to T is S -> A -> C -> T with total cost 5. [src:sedgewick-algs4]
drawing:
  kind: mermaid
  params:
    title: Weighted graph for Dijkstra and MST
    source: |-
      flowchart LR
        S((S)) -->|2| A((A))
        S -->|5| B((B))
        A -->|1| C((C))
        B -->|1| C
        A -->|6| T((T))
        C -->|2| T
  alt: Left-to-right directed weighted graph showing vertices S, A, B, C, and T connected by labeled edges from source S to target T.
```

![Left-to-right directed weighted graph showing vertices S, A, B, C, and T connected by labeled edges from source S to target T.](./assets/diagrams/dijkstra-shortest-paths-and-minimum-spanning-trees-picture-1.svg)

## Why it works

Dijkstra maintains tentative shortest distances and pops the unsettled vertex u with minimum distance `d` from a min-heap. Because every remaining edge has weight >= 0, no future path through another unsettled vertex can ever beat `d`, so u's distance is permanently settled and every outgoing edge `(u, v, w)` is relaxed (`if d + w < dist[v]`). [src:erickson-alg] When negative edges exist, that guarantee breaks; Bellman-Ford instead relaxes every edge V - 1 times (the maximum edges in any simple path) and runs one V-th pass: if any distance still shrinks, a reachable negative cycle exists. [src:mit-6006]

For an undirected MST, the cut property guarantees that the lightest edge crossing any partition of vertices belongs to some MST. Kruskal's algorithm sorts edges by weight in O(E log E) and adds each edge whose endpoints lie in different Union-Find components, while Prim's grows one tree from a start vertex with a min-heap in O((V + E) log V). [src:sedgewick-algs4]

## The rule

Use Dijkstra with a min-heap in O((V + E) log V) for non-negative weighted shortest paths, Bellman-Ford in O(V * E) whenever negative weights or negative-cycle detection are needed, and Kruskal's or Prim's algorithm to build a minimum spanning tree of V - 1 edges. [src:erickson-alg] [src:sedgewick-algs4]

## How to do it

1. In Dijkstra with Python's `heapq`, push `(new_dist, v)` on every relaxation and skip stale heap entries immediately with `if d > dist[u]: continue`. [src:psf-heapq]
2. In Bellman-Ford, repeat edge relaxation over all edges `V - 1` times; run one extra pass and flag a negative cycle if any `dist[u] + w < dist[v]`. [src:mit-6006]
3. In Kruskal's MST, sort `(weight, u, v)` tuples ascending, scan each edge in order, accept it when `find(u) != find(v)` and immediately unite the two components (`parent[rv] = ru`), and skip cycle-closing edges where `find(u) == find(v)` (stopping early once V - 1 edges are chosen is an optional optimization on a connected graph). [src:sedgewick-algs4]
4. Check graph properties before choosing: unweighted -> BFS, DAG -> topological relaxation in O(V + E), non-negative weights -> Dijkstra, negative weights -> Bellman-Ford. [src:mit-6006]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/trees-heaps-and-graphs/dijkstra-shortest-paths-and-minimum-spanning-trees/dijkstra-and-kruskal
  title: Compute shortest paths with Dijkstra and MST with Kruskal
  code: |
    import heapq

    def dijkstra(graph, start):
        dist = {start: 0}
        heap = [(0, start)]
        while heap:
            d, u = heapq.heappop(heap)
            if d > dist[u]:
                continue
            for v, w in graph[u]:
                nd = d + w
                if nd < dist.get(v, float("inf")):
                    dist[v] = nd
                    heapq.heappush(heap, (nd, v))
        return dist

    def kruskal_mst(nodes, edges):
        parent = {u: u for u in nodes}
        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x
        total = 0
        chosen = []
        for w, u, v in sorted(edges):
            ru, rv = find(u), find(v)
            if ru != rv:
                parent[rv] = ru
                total += w
                chosen.append((u, v, w))
        return total, chosen

    g = {
        "S": [("A", 2), ("B", 5)],
        "A": [("C", 1), ("T", 6)],
        "B": [("C", 1)],
        "C": [("T", 2)],
        "T": [],
    }
    edges = [(2, "S", "A"), (5, "S", "B"), (1, "A", "C"), (1, "B", "C"), (6, "A", "T"), (2, "C", "T")]
    print(dijkstra(g, "S"))
    print(kruskal_mst(["S", "A", "B", "C", "T"], edges))
  stdin: ""
  output: |
    {'S': 0, 'A': 2, 'B': 5, 'C': 3, 'T': 5}
    (6, [('A', 'C', 1), ('B', 'C', 1), ('C', 'T', 2), ('S', 'A', 2)])
  text: Dijkstra first sets `dist['T'] = 8` via `A -> T`, then relaxes `T` down to `5` via `C -> T` and skips the stale `(8, 'T')` heap entry. Kruskal selects the four lightest acyclic edges summing to 6 and rejects heavier cycle-closing edges `(S, B)` and `(A, T)`. [src:erickson-alg] [src:sedgewick-algs4]
```

## Trace

```quarry-trace
caption: Dijkstra priority-queue pops and edge relaxations from source S [src:erickson-alg]
columns:
- Popped (d, u)
- Relaxed edges
- Updated dist
- Stale skipped?
rows:
- cells:
  - (0, S)
  - S->A (2), S->B (5)
  - S:0, A:2, B:5
  - "no"
  text: Source S settles at 0 and seeds A and B. [src:erickson-alg]
- cells:
  - (2, A)
  - A->C (3), A->T (8)
  - C:3, T:8
  - "no"
  text: A settles at 2, setting initial tentative distance 8 for T. [src:erickson-alg]
- cells:
  - (3, C)
  - C->T (5 < 8)
  - T:5
  - "no"
  text: C settles at 3 and improves T from 8 to 5, pushing (5, T). [src:erickson-alg]
- cells:
  - (5, B), (5, T)
  - B->C (6 >= 3)
  - unchanged
  - "no"
  text: B and T settle at 5 with no shorter paths found. [src:erickson-alg]
- cells:
  - (8, T)
  - none
  - unchanged
  - yes (8 > 5)
  text: Stale entry skipped immediately by `d > dist[u]`. [src:psf-heapq]
```

## The trap

Running Dijkstra on a graph with negative edge weights can return a wrong answer permanently once a vertex is settled early: a shorter path using a negative edge might arrive later. Also never confuse a shortest-path tree with an MST: minimizing total edge sum across all nodes is different from minimizing distance from a single root. [src:mit-6006] [src:sedgewick-algs4]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/trees-heaps-and-graphs/dijkstra-shortest-paths-and-minimum-spanning-trees/why-dijkstra-needs-nonnegative
  q: Why does Dijkstra's algorithm fail when a graph contains negative edge weights?
  a: A negative edge can later create a shorter path to a vertex that Dijkstra already popped and assumed was settled.
  why: Dijkstra's greedy invariant depends on path lengths never decreasing when an extra edge is added.
  cite: mit-6006
- id: data-structures-and-algorithms/trees-heaps-and-graphs/dijkstra-shortest-paths-and-minimum-spanning-trees/mst-edge-count
  q: How many edges does a minimum spanning tree of a connected undirected graph with V vertices always contain?
  a: Exactly V - 1 edges.
  why: Any connected acyclic graph (a tree) on V vertices has exactly V - 1 edges; fewer leaves it disconnected and more creates a cycle.
  cite: sedgewick-algs4
```
