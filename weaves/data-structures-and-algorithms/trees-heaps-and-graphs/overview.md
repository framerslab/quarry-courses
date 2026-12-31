---
id: e2d009e3-9022-5184-9d7d-ee640ff38e35
slug: overview
title: Trees, heaps and graphs
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/trees-heaps-and-graphs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - binary-trees-traversals-and-bsts
  - heaps-priority-queues-and-tries
  - graph-representations-bfs-dfs-and-topological-sort
  - dijkstra-shortest-paths-and-minimum-spanning-trees
---

# Trees, heaps and graphs

## The story

Traverse hierarchical trees, maintain ordered keys in BSTs, extract priorities in O(log n) with binary heaps, index prefixes with tries, and solve reachability, ordering, shortest paths, and spanning trees on graphs.

## Vocabulary

```quarry-vocab
- id: binary-search-tree
  term: Binary search tree
  plain: A binary tree where every key in a node's left subtree is strictly smaller than the node's key and every key in its right subtree is strictly larger.
- id: binary-heap
  term: Binary heap
  plain: A complete binary tree stored compactly in an array where every parent is less than or equal to (min-heap) or greater than or equal to (max-heap) its children.
- id: topological-sort
  term: Topological sort
  plain: A linear ordering of the vertices of a directed acyclic graph such that every directed edge u -> v places u before v.
- id: minimum-spanning-tree
  term: Minimum spanning tree
  plain: A subset of edges that connects all vertices of a connected undirected weighted graph with no cycles and the smallest possible total edge weight.
```
