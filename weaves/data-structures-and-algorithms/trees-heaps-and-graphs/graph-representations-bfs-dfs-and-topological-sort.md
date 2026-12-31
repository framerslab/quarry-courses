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
    title: 'Algorithms, Chapter 6: Depth-First Search'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/book/06-dfs.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Classifying Vertices and Edges
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Lecture 10: Depth-First Search"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/f3e349e0eb3288592289d2c81e0c4f4d_MIT6_006S20_lec10.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: morin-ods
    publisher: Athabasca University Press
    title: 'Open Data Structures (in pseudocode), chapter 12: Graphs'
    url: https://opendatastructures.org/ods-python.pdf#page=251
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 1.5 Case Study: Union-Find'
    url: https://algs4.cs.princeton.edu/15uf/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mit-graphs-and-bfs
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Lecture 9: Breadth-First Search"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/196a95604877d326c6586e60477b59d4_MIT6_006S20_lec9.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: cornell-graphs
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 21. Graphs'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec21/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sedgewick-digraph-slides
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 4.2 Directed Graphs (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/42DirectedGraphs.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: washington-bfs
    publisher: University of Washington
    title: 'CSE 417 reading: Graph Search'
    url: https://courses.cs.washington.edu/courses/cse417/25au/readings/bfsdfs.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Breadth-first search (BFS)
  - id: cornell-shortest-paths
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 23. Shortest Paths'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec23/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Unweighted Graphs
  - id: opendsa-topsort
    publisher: OpenDSA Project
    title: 'CS3 Data Structures & Algorithms, 14.4: Topological Sort'
    url: https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/GraphTopsort.html
    accessed: "2026-12-24"
    license: MIT License
  - id: usaco-topsort
    publisher: USACO Guide
    title: Topological Sort
    url: https://usaco.guide/gold/toposort
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: BFS
  - id: stanford-topsort
    publisher: Stanford University
    title: 'CS 106X Lecture 25: Topological Sort (lecture slides)'
    url: https://web.stanford.edu/class/archive/cs/cs106x/cs106x.1192/lectures/Lecture25/Lecture25.pdf
    accessed: "2026-12-25"
    license: CC BY 2.5
    section: 'Kahn''s Algorithm: Runtime'
  - id: algs4-uf
    publisher: Princeton University
    title: 'algs4.jar documentation: Class UF'
    url: https://algs4.cs.princeton.edu/code/javadoc/edu/princeton/cs/algs4/UF.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sedgewick-mst-slides
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 4.3 Minimum Spanning Trees (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/43MinimumSpanningTrees.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Kruskal''s algorithm: implementation challenge'
  - id: psf-datastructures
    publisher: Python Software Foundation
    title: 'Python 3.13 Tutorial: Data Structures'
    url: https://docs.python.org/3.13/tutorial/datastructures.html#using-lists-as-queues
    accessed: "2026-12-23"
    license: Python Software Foundation License Version 2
    section: "5.1.2. Using Lists as Queues"
---

# Graphs, BFS, DFS and topological sort

## In plain words

A graph models entities as vertices V and relationships as edges E, stored compactly as an adjacency list in O(V + E) space or an adjacency matrix in O(V^2) space. [src:morin-ods] Breadth-first search (BFS) finds shortest unweighted paths in O(V + E) time on an adjacency list [src:cornell-shortest-paths] [src:washington-bfs], depth-first search (DFS) explores reachability and cycles, Kahn's algorithm topologically orders directed acyclic graphs (DAGs), and Union-Find tracks connected components as edges are added, at a cost close to O(1) per operation. [src:mit-6006] [src:usaco-topsort] [src:sedgewick-algs4]

Networks, task dependencies and the states of a puzzle or game can all be modeled as graphs. [src:mit-graphs-and-bfs] [src:opendsa-topsort]

## Picture

```quarry-visual
caption: 'DAG of five tasks: A must precede B and C, both precede D, and D precedes E'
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

Most real-world graphs (maps, web links, package dependencies) are sparse (`E << V^2`), so adjacency lists avoid wasting O(V^2) memory on absent edges and let BFS and DFS look at each vertex and each adjacency-list entry at most once, in O(V + E) time. [src:sedgewick-digraph-slides] [src:cornell-graphs] [src:morin-ods] BFS uses a FIFO queue so it finishes dequeuing and processing all vertices at distance d before dequeuing any vertex at distance d + 1, so the first time a vertex is seen gives its minimum hop count; by contrast, DFS follows one branch deeply before backtracking, so it can reach a vertex along a longer detour before exploring shorter paths. [src:washington-bfs] [src:cornell-shortest-paths] [src:mit-6006]

Kahn's topological sort counts each vertex's in-degree, enqueues vertices with in-degree 0, and decrements neighbors' in-degrees as vertices are emitted; if fewer than V vertices are emitted, the graph contains a directed cycle. [src:opendsa-topsort] [src:usaco-topsort] When edges are added to an undirected graph one by one and none is removed, Disjoint Set Union (Union-Find) keeps track of the components and spots an edge that closes a cycle. With path compression and union by rank or size, each operation takes amortized O(alpha(V)) time, which is effectively constant. [src:algs4-uf] [src:sedgewick-algs4] [src:sedgewick-mst-slides]

## The rule

Store sparse graphs in adjacency lists so BFS, DFS, and Kahn's topological sort each run in O(V + E) time. [src:cornell-graphs] [src:morin-ods] [src:stanford-topsort] In BFS, mark a vertex visited when it is enqueued, so none is queued twice. [src:washington-bfs] In an unweighted graph, BFS first reaches a vertex by a path with the fewest edges. [src:cornell-shortest-paths] Use Union-Find with path compression and union by size to track undirected components as edges are added. [src:sedgewick-algs4]

## How to do it

1. Represent a graph as a dictionary mapping each vertex to a list of its outgoing neighbors (`{u: [v1, v2, ...]}`), adding both directions for undirected edges. Give every vertex a key, with an empty list when it has no outgoing neighbor. [src:mit-graphs-and-bfs]
2. For BFS shortest hops, initialize `dist = {start: 0}` and `q = deque([start])`, then repeatedly remove the front vertex with `q.popleft()` (preserving FIFO order) and set `dist[v] = dist[u] + 1` before appending each unvisited neighbor `v` to `q`. [src:cornell-shortest-paths] [src:washington-bfs] [src:psf-datastructures]
3. For Kahn's topological sort, initialize `indeg[u] = 0` for all vertices, increment `indeg[v]` per edge `u -> v`, queue 0-in-degree vertices, then drain the queue by appending each popped vertex `u` to `order`, decrementing `indeg[v]` for each outgoing neighbor `v`, and queueing `v` whenever `indeg[v]` reaches 0; finally verify `len(order) == len(graph)` to detect cycles. [src:opendsa-topsort] [src:usaco-topsort]
4. For Union-Find, compress parent links during `find(x)` and hang the smaller tree under the larger one when uniting. To detect a cycle in an undirected graph, take each edge once: if `find(a) == find(b)` before uniting, that edge closes a cycle. [src:algs4-uf] [src:sedgewick-algs4] [src:sedgewick-mst-slides]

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
            self.size = [1] * n

        def find(self, x):
            while self.parent[x] != x:
                self.parent[x] = self.parent[self.parent[x]]
                x = self.parent[x]
            return x

        def union(self, a, b):
            ra, rb = self.find(a), self.find(b)
            if ra == rb:
                return False
            if self.size[ra] < self.size[rb]:
                ra, rb = rb, ra
            self.parent[rb] = ra
            self.size[ra] += self.size[rb]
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
  text: BFS computes exact shortest hop counts from A to every reachable vertex in O(V + E). Kahn's algorithm verifies `len(order) == len(graph)`, emitting all five vertices in valid dependency order for `dag` and returning `None` when given the 2-vertex cycle. Union-Find shortens paths in `find` by linking each visited node to its grandparent, and hangs the smaller tree under the larger. It reports `False` on `union(0, 2)` because 0 and 2 are already connected via 1.
```

## Trace

```quarry-trace
caption: Kahn's topological sort stepping through the 5-vertex DAG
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
  text: Only A starts with in-degree 0 and enters the queue.
- cells:
  - A
  - B:0 C:0 D:2 E:1
  - '[B, C]'
  - '[A]'
  text: Removing A frees both B and C to enter the queue.
- cells:
  - B
  - C:0 D:1 E:1
  - '[C]'
  - '[A, B]'
  text: D's in-degree drops from 2 to 1; still waiting on C.
- cells:
  - C
  - D:0 E:1
  - '[D]'
  - '[A, B, C]'
  text: D reaches in-degree 0 and enters the queue.
- cells:
  - D, then E
  - E:0, then done
  - '[]'
  - '[A, B, C, D, E]'
  text: All 5 vertices emitted, confirming the graph is acyclic.
```

## The trap

In BFS, mark a vertex when it is first seen and enqueued, not when it is popped: that keeps duplicates out of the queue, whereas a stack-based DFS that marks a vertex only on processing it can hold the same vertex more than once. [src:washington-bfs] Also remember that a directed cycle cannot be detected with a single boolean visited set in DFS: reaching an already-finished vertex along another branch is not a cycle, whereas reaching an active vertex on the current recursion path is, so you need three states (unvisited, active on current path, finished) or Kahn's remaining-count check. [src:erickson-alg] [src:opendsa-topsort]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/trees-heaps-and-graphs/graph-representations-bfs-dfs-and-topological-sort/kahn-cycle-detection
  q: How does Kahn's algorithm tell that a directed graph contains a cycle?
  a: The emitted topological order contains fewer than V vertices when the queue empties.
  why: Every vertex in a cycle always retains an in-degree of at least 1 from its predecessor in the cycle, so none of them ever enter the 0-in-degree queue.
  cite: opendsa-topsort
- id: data-structures-and-algorithms/trees-heaps-and-graphs/graph-representations-bfs-dfs-and-topological-sort/bfs-vs-dfs-unweighted
  q: Why does BFS find shortest paths in an unweighted graph while DFS does not?
  a: BFS explores vertices in non-decreasing order of distance from the start, whereas DFS plunges down an arbitrary path first.
  why: Because a FIFO queue appends newly discovered distance-(k + 1) neighbors to the back, BFS finishes processing every distance-k vertex before dequeuing any distance-(k + 1) vertex, whereas DFS follows one branch deeply and may reach a vertex via a longer detour first.
  cite: cornell-shortest-paths
```
