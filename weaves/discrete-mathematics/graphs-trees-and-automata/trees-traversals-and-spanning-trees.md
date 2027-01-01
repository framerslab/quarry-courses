---
id: "112b1998-1329-57d8-a92a-71079b3c3780"
slug: trees-traversals-and-spanning-trees
title: Trees, BFS/DFS, and spanning trees
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Trees, BFS/DFS, and spanning trees

## In plain words

Picture folders nested inside a main drive starting from one top folder: the top folder has no parent, and every item below it sits under one parent with a single path back to the top and zero circular loops. In graph theory, a **tree** is a connected acyclic graph, equivalently a graph with a unique simple path between every pair of vertices and exactly **|E| = |V| − 1** edges. Picking a **root** turns a tree into a parent-child hierarchy (in a **binary tree**, each node has at most one left child and one right child, and a **binary search tree (BST)** places smaller keys left and larger keys right). Now picture a small campus network where redundant cable loops link the buildings: exploring outward level by level (**BFS** with a queue) finds fewest-hop routes, following one corridor to its end before backtracking (**DFS** with a stack) exposes cycles, and keeping the cheapest cycle-free cables linking all buildings builds a **minimum spanning tree (MST)**. On any finite graph, BFS and DFS span the vertices reachable from the start (which on a finite undirected graph is that vertex's connected component, and restarting across unvisited vertices builds a spanning forest across all components), while greedy cut rules find MSTs on finite connected weighted undirected graphs.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      R((8)) --> L((4))
      R --> RT((12))
      L --> LL((2))
      L --> LR((6))
      RT --> RL((10))
      RT --> RR((14))
  title: Binary search tree (7 nodes, 6 edges)
caption: This 7-node BST has 6 edges; inorder reads 2, 4, 6, 8, 10, 12, 14 and BFS reads 8, 4, 12, 2, 6, 10, 14.
```

![Binary search tree (7 nodes, 6 edges). 8 leads to 4 and 12. 4 leads to 2 and 6. 12 leads to 10 and 14.](./assets/diagrams/trees-traversals-and-spanning-trees-picture-1.svg)

## Why it works

File systems, HTML DOMs, syntax parse trees, database B-trees, and network backbones are trees. In unweighted networks, BFS guarantees shortest hop routes because its FIFO queue expands vertices in nondecreasing distance layers: every vertex at distance d is enqueued and dequeued before any vertex at distance d + 1 is expanded, so the first time BFS discovers a vertex v, no shorter path to v can exist. DFS instead plunges down branches to detect cycles and order dependencies via finish times. Kruskal's and Prim's MST algorithms achieve minimum total cost by the cut property: define a cut as a partition of the vertices into two nonempty disjoint sets (S, V \ S). At any greedy step, pick a cut that no already-selected edges cross and select a lightest crossing edge e; starting with an MST T* containing all earlier choices, if T* omits e then adding e creates a cycle containing another crossing edge e' of weight at least w(e), and replacing e' by e preserves a spanning tree without increasing total weight.

## The rule

For a finite undirected n-vertex graph G, any two of (1) connected, (2) acyclic, and (3) |E| = n − 1 imply the third (making G a tree). Every finite, connected, weighted undirected graph has a Minimum Spanning Tree found greedily by Kruskal (cheapest non-cycle edges) or Prim (cheapest cut edges).

## How to do it

1. Verify a graph is a tree by checking any two of the three conditions: connected, acyclic, or |E| = |V| − 1 (a forest with c components has |E| = |V| − c).
2. Walk a rooted binary tree recursively: Preorder visits (Root, Left, Right), Inorder visits (Left, Root, Right), and Postorder visits (Left, Right, Root). On a BST, because every left-subtree key is smaller than the root and every right-subtree key is larger, Inorder prints all keys in ascending sorted order. (Measure tree height h as the number of edges on the longest root-to-leaf path, so a single root has h = 0.)
3. Trace BFS using a FIFO queue: mark the start node visited (distance 0, no parent) and enqueue it; repeatedly dequeue the front vertex u, and for each unvisited neighbor v, mark v visited immediately, record parent(v) = u and distance(v) = distance(u) + 1, and enqueue v so no vertex enters the queue twice; afterward, follow parent links backward from any reached target to the start to recover a shortest unweighted path.
4. On a directed graph (whose edges are ordered arrows u → v), run DFS to detect directed cycles (an edge to a vertex currently on the active recursion stack). A vertex's finish time is the moment its DFS call returns after every outgoing neighbor has been fully explored. If no directed cycle exists, the graph is a directed acyclic graph (DAG) and reversing the finish order gives a topological order: for example, on the 3-node DAG with edges A → B, A → C, and B → C, starting at A (exploring B before C) visits A → B → C, finishes C first (no outgoing edges), then B, then A (seeing C already finished, not active), giving finish order C, B, A and topological order A, B, C.
5. Build a Minimum Spanning Tree on n vertices by Kruskal's algorithm: sort edges by increasing weight and add each edge that does not create a cycle until n − 1 edges are chosen.

## Table

```quarry-table
head:
- Algorithm / Walk
- Data structure / Rule
- Key guarantee
rows:
- - BFS
  - FIFO queue
  - Finds shortest path (fewest edges) in unweighted graphs
- - DFS
  - LIFO stack / recursion
  - 'Detects cycles via back edges (a non-tree edge to an ancestor on the active recursion stack: in directed graphs any edge to an active ancestor, and in undirected simple graphs an edge to an already-visited neighbor other than the parent), finds connected components in undirected graphs (one per DFS restart), and topologically sorts a DAG (reverse DFS finish times)'
- - Preorder / Inorder / Postorder
  - Root first / middle / last
  - Inorder on a BST prints keys in sorted order
- - Kruskal's MST
  - Sort edges ascending, skip cycles
  - Selects n − 1 edges minimizing total spanning weight
- - Prim's MST
  - Grow one tree via cheapest crossing edge
  - Maintains a single connected tree reaching all n vertices
```

## Worked example

```quarry-example
id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/example
title: Comparing BFS and DFS on a 5-vertex graph
q: Let G have vertices {A, B, C, D, E} and edges AB, AC, BD, CD, DE. Starting at A (visiting neighbors in alphabetical order), list both the BFS visit order with distances from A and the DFS visit order.
steps:
- do: 'BFS from A (distance 0): enqueue A. Dequeue A → discover B (dist 1) and C (dist 1). Queue: [B, C].'
  because: A starts at distance 0, edges AB and AC connect A to unvisited neighbors B and C (putting both at distance 0 + 1 = 1), and processing neighbors alphabetically enqueues B ahead of C to form [B, C].
- do: 'Dequeue B → discover D (dist 2). Dequeue C → neighbor D is already visited, skip. Dequeue D → discover E (dist 3). BFS order: A, B, C, D, E.'
  because: Dequeuing B first discovers and marks D at distance 2 (so C skips the already-visited D when dequeued next), and dequeuing D then discovers its unvisited neighbor E at distance 3.
- do: 'DFS from A (alphabetical recursive walk): visit A → plunge to B → plunge to D → visit C (unvisited neighbor of D) → backtrack to D → visit E. DFS order: A, B, D, C, E.'
  because: 'At each vertex, alphabetical DFS advances to its first unvisited neighbor and finishes that branch before trying the next: A picks B, B skips visited A and picks D, D examines {B, C, E} alphabetically (skipping visited B and exploring C before E), C has only visited neighbors {A, D} and backtracks to D, and D finally visits E.'
a: 'BFS: A(0), B(1), C(1), D(2), E(3); DFS: A, B, D, C, E.'
check: BFS layers are {A} at distance 0, {B, C} at distance 1, {D} at distance 2, and {E} at distance 3; alphabetical neighbor processing at A enqueues B before C and the FIFO queue preserves that order, confirming A, B, C, D, E. Replaying alphabetical DFS moves A → B → D → C (no unvisited neighbors), backtracks to D, and discovers E last (with DFS finish order C, E, D, B, A), confirming visit order A, B, D, C, E (reaching C at depth 3 even though C is distance 1 from A).
```

## The trap

Treating |E| = |V| − 1 alone as a tree test without also confirming connectivity or acyclicity, or running unweighted BFS on a weighted graph (BFS minimizes edge count, not total edge weight, so a 1-edge path of weight 10 is chosen ahead of a 2-edge path of total weight 2).

## Other ways to see it

```quarry-ways
- label: As Kruskal's greedy MST trace
  text: 'On a 4-vertex network with edges (A-B: 1), (B-C: 2), (A-C: 3), (C-D: 4), (B-D: 5), Kruskal sorts by weight, accepts 1 and 2, rejects 3 (closes cycle A-B-C), and accepts 4 to complete a 3-edge MST of total weight 7.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Keep AB (1)
        - Cost 1 (1 edge)
      - - Keep BC (2)
        - Cost 3 (2 edges)
      - - Skip AC (3)
        - Cost 3 (2 edges)
      - - Keep CD (4)
        - Cost 7 (3 edges)
    caption: Kruskal skips cycle-forming edge AC (weight 3) and finishes the 4-vertex MST at total weight 7.
- label: As proving |E| = |V| − 1 by induction
  text: 'Base case (n = 1): a 1-vertex tree has 0 = 1 − 1 edges. Inductive step (n ≥ 2): every tree with n ≥ 2 vertices has at least two leaves (vertices of degree 1: take a longest simple path; each endpoint can have only one neighbor, else the path extends or closes a cycle). Deleting one leaf and its single incident edge creates no cycle and preserves connectivity among the remaining n − 1 vertices (no simple path between two other vertices can pass through a degree-1 leaf), leaving a tree on n − 1 vertices with (n − 1) − 1 edges; restoring the leaf and its edge yields |E| = n − 1 = |V| − 1.'
```

## Ways to say and write it

```quarry-forms
words: 'On a fixed vertex set, trees are minimally connected and maximally acyclic: deleting any edge disconnects a tree, and adding any edge between two existing vertices closes their unique tree path into a unique cycle.'
sentence: BFS discovers unweighted shortest paths in wave order, while Kruskal and Prim find minimum-cost spanning trees greedily.
math:
- 'Tree: |E| = |V| − 1; Forest with c components: |E| = |V| − c'
- Binary tree of height h (longest root-to-leaf path in edges; single root has h = 0) has at most 2^{h + 1} − 1 nodes and 2^{h} leaves
analogy: 'A spanning tree is a road network with zero redundant loops: every town stays reachable, and blocking any single road splits the map.'
```

## Strategy

```quarry-strategy
title: Choosing between BFS, DFS, and MST
steps:
- 'Ask whether edges carry numeric weights and whether you need minimum total network cost (MST: Kruskal/Prim).'
- For unweighted shortest-hop distance from a source s, choose BFS with a FIFO queue.
- For cycle detection, connected components, or topological sorting of a directed acyclic graph (a DAG, ordering vertices so every directed edge u → v places u before v by reversing DFS finish times), choose DFS.
- Always verify your final spanning tree has exactly |V| − 1 edges and zero cycles.
flow:
- ask: Do you need the fewest edges from source s to target t in an unweighted graph?
  "yes": Run BFS from s; the first time t is discovered gives the exact shortest hop distance (and following recorded parent links back to s reconstructs a shortest path). If the queue empties before t is discovered, no path exists from s to t.
  "no": Use DFS for cycle/structure checks, or Kruskal/Prim for minimum-weight spanning trees.
```

## Common mistakes

```quarry-counter
- wrong: Every 4-vertex graph with 3 edges is a tree.
  why: 'Take a triangle on {A, B, C} (3 edges) plus one isolated vertex D (0 edges): |V| = 4 and |E| = 3 = |V| − 1, yet it has a cycle and is disconnected.'
  right: '|E| = |V| − 1 guarantees a tree ONLY when paired with either ''connected'' OR ''acyclic''.'
```

## Tips

- In Kruskal's algorithm on a connected graph, stop as soon as you collect |V| − 1 edges: the selected edges already span every vertex in one tree, so every remaining edge (whether heavier or tied in weight) closes a cycle.
- Remember that a Minimum Spanning Tree minimizes total network edge weight, NOT necessarily the shortest path between two specific vertices.

## Reminders

```quarry-remind
- skill: Graphs, degrees, and Euler paths
  text: The Handshaking Lemma ∑ deg(v) = 2|E| combines with |E| = |V| − 1 to give ∑ deg(v) = 2|V| − 2 for every tree.
- skill: Strong induction and invariants
  text: Structural induction on full binary trees (where every internal vertex has exactly two children) proves leaves = internal vertices + 1 directly from their recursive construction (for arbitrary binary trees it can fail, as a root with one child has L = I = 1).
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/ladder/forest-edge-count-components
  title: Counting components in an acyclic forest
  q: An acyclic graph (forest) has 20 vertices and 16 edges. How many connected components (trees) does it have?
  steps:
  - do: Apply the forest identity |E| = |V| − c, where c is the number of connected components.
    because: Each component Tᵢ is a tree with |Vᵢ| − 1 edges, summing to |V| − c.
  - do: Solve 16 = 20 − c to get c = 4 components.
    because: Adding c and subtracting 16 on both sides of 16 = 20 − c isolates c = 20 − 16 = 4.
  a: "4 connected components."
  check: Substituting c = 4 into the forest identity |E| = |V| − c gives 20 − 4 = 16, which determines c = |V| − |E| = 4 uniquely for any 20-vertex, 16-edge forest (and four 5-vertex trees provide a concrete example with 4 · 5 = 20 vertices and 4 · 4 = 16 edges).
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/ladder/binary-tree-traversals-three-orders
  title: Preorder, inorder, and postorder walks
  q: For a binary tree with root M, left child E (whose left child is A and right child is G), and right child T, list preorder, inorder, and postorder traversals.
  steps:
  - do: 'Preorder (Root, Left, Right): M, then left subtree (E, A, G), then right subtree (T) → M, E, A, G, T.'
    because: Each subtree prints its root before descending.
  - do: 'Inorder (Left, Root, Right): left subtree (A, E, G), then M, then T → A, E, G, M, T.'
    because: Inorder visits the entire left subtree, then the root, then the right subtree for any binary tree (applying that rule recursively to E's subtree yields A, E, G before M and T).
  - do: 'Postorder (Left, Right, Root): left subtree (A, G, E), then T, then M → A, G, E, T, M.'
    because: Postorder visits every child before its parent (useful for freeing memory or evaluating expression trees).
  a: 'Pre: M, E, A, G, T; In: A, E, G, M, T; Post: A, G, E, T, M.'
  check: In E's subtree, preorder is E, A, G, inorder is A, E, G, and postorder is A, G, E; placing root M first for preorder (M, E, A, G, T), between the complete left and right traversals for inorder (A, E, G, M, T), and last for postorder (A, G, E, T, M) confirms all three orders.
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/ladder/tree-degrees-leaf-count
  title: Finding leaves in a tree from vertex degrees
  q: A tree has one vertex of degree 4, one vertex of degree 3, one vertex of degree 2, and all remaining vertices are leaves (degree 1). How many leaves does the tree have?
  steps:
  - do: Let L be the number of leaves. The tree has |V| = 3 + L vertices, so |E| = |V| − 1 = L + 2 edges, and the Handshaking Lemma gives ∑ deg(v) = 2(L + 2) = 2L + 4.
    because: Combining |E| = |V| − 1 with ∑ deg(v) = 2|E| expresses the total degree sum in terms of L.
  - do: Sum the vertex degrees directly as 4 + 3 + 2 + L = L + 9, set L + 9 = 2L + 4, and solve to get L = 5.
    because: Equating the two expressions for ∑ deg(v) determines L without knowing |V| in advance.
  a: "5 leaves."
  check: With L = 5, |V| = 3 + 5 = 8 and |E| = 7; the degrees sum to 4 + 3 + 2 + 5(1) = 14 = 2(7).
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/flash/tree-edge-count
  q: How many edges does a forest with 25 vertices and 4 connected components have?
  a: "21 edges (|E| = |V| − c = 25 − 4 = 21)."
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/flash/bfs-vs-dfs-shortest-path
  q: Which traversal (BFS or DFS) is guaranteed to find shortest paths from the starting vertex in an unweighted graph?
  a: BFS finds shortest paths from the starting vertex to every reachable vertex in an unweighted graph, because its FIFO queue visits vertices in nondecreasing distance order.
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/flash/kruskal-rejection-rule
  q: When running Kruskal's MST algorithm, when do you skip a candidate edge?
  a: Whenever adding that edge would create a cycle with already-selected edges.
- id: discrete-mathematics/graphs-trees-and-automata/trees-traversals-and-spanning-trees/flash/tree
  q: tree
  a: a connected acyclic graph, equivalently a graph with a unique simple path between every pair of vertices and exactly |E| = |V| − 1 edges.
```
