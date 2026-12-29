---
id: edc24d85-b9ad-53d3-8e70-d33d6559cce4
slug: graph-representations-bfs-dfs-and-topological-sort
title: Graphs, BFS, DFS and topological sort
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/trees-heaps-and-graphs/graph-representations-bfs-dfs-and-topological-sort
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
    title: 'Algorithms: Depth-First Search and Graph Traversals'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020) Syllabus"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: morin-ods
    publisher: Athabasca University Press
    title: 'Open Data Structures: Graphs'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Graphs and Union-Find'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
---

# Graphs, BFS, DFS and topological sort

## In plain words

A graph models entities as vertices V and relationships as edges E, stored compactly as an adjacency list in O(V + E) space or an adjacency matrix in O(V^2) space. Breadth-first search (BFS) finds shortest unweighted paths in O(V + E) time, depth-first search (DFS) explores reachability and cycles, Kahn's algorithm topologically orders directed acyclic graphs (DAGs), and Union-Find tracks connected components near O(1) per operation. [src:erickson-alg] [src:mit-6006]

Nearly every network, dependency, and state-space problem reduces to choosing the right representation and traversal order. [src:sedgewick-algs4]

## Picture

```quarry-visual
caption: 'DAG of five tasks: A must precede B and C, both precede D, and D precedes E [src:mit-6006]'
alt: Left-to-right directed acyclic graph with edges A to B, A to C, B to D, C to D, and D to E. Valid topological orderings include A, B, C, D, E and A, C, B, D, E.
drawing:
  kind: mermaid
  params:
    title: Directed acyclic graph (DAG)
    source: |-
      flowchart LR
        A((A)) --> B((B))
        A --> C((C))
        B --> D((D))
        C --> D
        D --> E((E))
  alt: Left-to-right directed acyclic graph with edges A to B, A to C, B to D, C to D, and D to E. Valid topological orderings include A, B, C, D, E and A, C, B, D, E.
```

![Left-to-right directed acyclic graph with edges A to B, A to C, B to D, C to D, and D to E. Valid topological orderings include A, B, C, D, E and A, C, B, D, E.](./assets/diagrams/graph-representations-bfs-dfs-and-topological-sort-picture-1.svg)

## Why it works

Most real-world graphs (maps, web links, package dependencies) are sparse (`E << V^2`), so adjacency lists avoid wasting O(V^2) memory on absent edges and let BFS and DFS scan each vertex and edge at most once in O(V + E) time. [src:morin-ods] BFS uses a FIFO queue so it finishes dequeuing and processing all vertices at distance d before dequeuing any vertex at distance d + 1, guaranteeing the first time a vertex is seen gives its minimum hop count; by contrast, DFS follows one branch deeply before backtracking, so it can reach a vertex along a longer detour before exploring shorter paths. [src:erickson-alg]

Kahn's topological sort counts each vertex's in-degree, enqueues vertices with in-degree 0, and decrements neighbors' in-degrees as vertices are emitted; if fewer than V vertices are emitted, the graph contains a directed cycle. For undirected dynamic connectivity, Disjoint Set Union (Union-Find) with path compression and union by rank merges sets and detects cycles in amortized O(alpha(V)) time, which is effectively constant. [src:sedgewick-algs4]

## The rule

Store sparse graphs in adjacency lists so BFS, DFS, and Kahn's topological sort each run in O(V + E) time. Mark vertices visited when enqueued in BFS to guarantee shortest unweighted hop counts, and use Union-Find with path compression to maintain undirected components. [src:erickson-alg] [src:mit-6006]

## How to do it

1. Represent a graph as a dictionary mapping each vertex to a list of its outgoing neighbors (`{u: [v1, v2, ...]}`), adding both directions for undirected edges. [src:morin-ods]
2. For BFS shortest hops, initialize `dist = {start: 0}` and `q = deque([start])`, then repeatedly remove the front vertex with `q.popleft()` (preserving FIFO order) and set `dist[v] = dist[u] + 1` before appending each unvisited neighbor `v` to `q`. [src:mit-6006]
3. For Kahn's topological sort, initialize `indeg[u] = 0` for all vertices, increment `indeg[v]` per edge `u -> v`, queue 0-in-degree vertices, then drain the queue by appending each popped vertex `u` to `order`, decrementing `indeg[v]` for each outgoing neighbor `v`, and queueing `v` whenever `indeg[v]` reaches 0; finally verify `len(order) == len(graph)` to detect cycles. [src:erickson-alg]
4. For Union-Find, compress parent links during `find(x)` and check `find(a) == find(b)` to test connectivity or detect an undirected cycle before uniting. [src:sedgewick-algs4]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/trees-heaps-and-graphs/graph-representations-bfs-dfs-and-topological-sort/bfs-toposort-and-union-find
  title: Run BFS hops, Kahn topological sort, and Union-Find
  code: |
    from collections import deque

    def bfs_shortest_hops(graph, start):
        dist = {start: 0}
        q = deque([start])
        while q:
            u = q.popleft()
            for v in graph[u]:
                if v not in dist:
                    dist[v] = dist[u] + 1
                    q.append(v)
        return dist

    def kahn_toposort(graph):
        indeg = {u: 0 for u in graph}
        for u in graph:
            for v in graph[u]:
                indeg[v] += 1
        q = deque(u for u in graph if indeg[u] == 0)
        order = []
        while q:
            u = q.popleft()
            order.append(u)
            for v in graph[u]:
                indeg[v] -= 1
                if indeg[v] == 0:
                    q.append(v)
        if len(order) != len(graph):
            return None
        return order

    class UnionFind:
        def __init__(self, n):
            self.parent = list(range(n))

        def find(self, x):
            while self.parent[x] != x:
                self.parent[x] = self.parent[self.parent[x]]
                x = self.parent[x]
            return x

        def union(self, a, b):
            ra, rb = self.find(a), self.find(b)
            if ra == rb:
                return False
            self.parent[rb] = ra
            return True

    dag = {"A": ["B", "C"], "B": ["D"], "C": ["D"], "D": ["E"], "E": []}
    print(bfs_shortest_hops(dag, "A"))
    print(kahn_toposort(dag), kahn_toposort({"X": ["Y"], "Y": ["X"]}))
    uf = UnionFind(4)
    print(uf.union(0, 1), uf.union(1, 2), uf.union(0, 2))
  stdin: ""
  output: |
    {'A': 0, 'B': 1, 'C': 1, 'D': 2, 'E': 3}
    ['A', 'B', 'C', 'D', 'E'] None
    True True False
  text: BFS computes exact shortest hop counts from A to every reachable vertex in O(V + E). Kahn's algorithm verifies `len(order) == len(graph)`, emitting all five vertices in valid dependency order for `dag` and returning `None` when given the 2-vertex cycle. Union-Find reports `False` on `union(0, 2)` because 0 and 2 are already connected via 1. [src:erickson-alg] [src:sedgewick-algs4]
```

## Trace

```quarry-trace
caption: Kahn's topological sort stepping through the 5-vertex DAG [src:mit-6006]
columns:
- Dequeued
- Updated in-degrees
- Queue after
- Order so far
rows:
- cells:
  - init
  - A:0 B:1 C:1 D:2 E:1
  - '[A]'
  - '[]'
  text: Only A starts with in-degree 0 and enters the queue. [src:mit-6006]
- cells:
  - A
  - B:0 C:0 D:2 E:1
  - '[B, C]'
  - '[A]'
  text: Removing A frees both B and C to enter the queue. [src:mit-6006]
- cells:
  - B
  - C:0 D:1 E:1
  - '[C]'
  - '[A, B]'
  text: D's in-degree drops from 2 to 1; still waiting on C. [src:mit-6006]
- cells:
  - C
  - D:0 E:1
  - '[D]'
  - '[A, B, C]'
  text: D reaches in-degree 0 and enters the queue. [src:mit-6006]
- cells:
  - D, then E
  - E:0, then done
  - '[]'
  - '[A, B, C, D, E]'
  text: All 5 vertices emitted, confirming the graph is acyclic. [src:mit-6006]
```

## The trap

Marking a vertex visited only when popped from the BFS queue (instead of when enqueued) lets the same vertex be queued multiple times, bloating queue size and runtime on dense graphs. Also remember that a directed cycle cannot be detected with a single boolean visited set in DFS: reaching an already-finished vertex along another branch is not a cycle, whereas reaching an active vertex on the current recursion path is, so you need three states (unvisited, active on current path, finished) or Kahn's remaining-count check. [src:erickson-alg] [src:mit-6006]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/trees-heaps-and-graphs/graph-representations-bfs-dfs-and-topological-sort/kahn-cycle-detection
  q: How does Kahn's algorithm tell that a directed graph contains a cycle?
  a: The emitted topological order contains fewer than V vertices when the queue empties.
  why: Every vertex in a cycle always retains an in-degree of at least 1 from its predecessor in the cycle, so none of them ever enter the 0-in-degree queue.
  cite: mit-6006
- id: data-structures-and-algorithms/trees-heaps-and-graphs/graph-representations-bfs-dfs-and-topological-sort/bfs-vs-dfs-unweighted
  q: Why does BFS find shortest paths in an unweighted graph while DFS does not?
  a: BFS explores vertices in non-decreasing order of distance from the start, whereas DFS plunges down an arbitrary path first.
  why: Because a FIFO queue appends newly discovered distance-(k + 1) neighbors to the back, BFS finishes processing every distance-k vertex before dequeuing any distance-(k + 1) vertex, whereas DFS follows one branch deeply and may reach a vertex via a longer detour first.
  cite: erickson-alg
```
