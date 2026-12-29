---
id: c1c707d5-adff-5c2d-9a28-29482b642adc
slug: graph-incidence-and-network-matrices
title: Graph incidence and network matrices
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Graph incidence and network matrices

## In plain words

Picture a pipe network of n junctions (nodes) linked by m pipes, each marked with an arrow (directed edge) as a chosen reference direction for signed flow (positive along the arrow, negative against it). Encoding each pipe from tail junction i to distinct head junction j as a row with −1 at column i and +1 at column j builds the m × n **incidence matrix** A of a loopless directed graph.

When you assign a pressure (potential) xᵢ to each junction, the **column space C(A)** in ℝ^{m} holds all edge potential differences Ax along the pipes: entry xⱼ − xᵢ is the head-minus-tail pressure difference across the pipe from i to j (the negative of the forward drop xᵢ − xⱼ). The **nullspace N(A)** (solutions to Ax = 0) holds pressures that are constant across every junction in each weakly connected piece of the network, giving zero pressure difference across every pipe.

When you assign a signed flow y_{e} to each pipe, summing flows entering minus leaving each junction computes A^{T}y. The **left nullspace N(A^{T})** (solutions to A^{T}y = 0) holds all Kirchhoff-conserved circulations, steady signed flows (individual closed loops and any linear combinations of signed cycles) with zero net accumulation at every junction. The **row space C(A^{T})** in ℝⁿ holds junction vectors summing to 0 on each weakly connected piece, representing balanced net inflows and outflows across the piece.

Forming **L = A^{T}A** builds the symmetric positive semidefinite **graph Laplacian** of the underlying undirected pipe network (counting every directed pipe as one undirected edge, retaining multiplicity): for any junction pressures x, its quadratic form x^{T}Lx = ||Ax||² sums (xⱼ − xᵢ)² over all pipes to measure how unevenly pressure varies across the network.

Separately, recording direct pipe connections in the n × n **adjacency matrix** M (where Mᵢⱼ counts directed pipes from junction i to junction j) lets powers M^{k} count exact k-step directed walks between junctions, where (M^{k})ᵢⱼ is the number of ways to follow k consecutive directed pipes from junction i to junction j.

## Picture

```quarry-visual
kind: matrix_grid
params:
  heading: Laplacian L = A^T A
  labels:
  - n₁
  - n₂
  - n₃
  rows:
  - - 2
    - -1
    - -1
  - - -1
    - 2
    - -1
  - - -1
    - -1
    - 2
  augmented: false
caption: For the 3-node triangle graph, L = A^{T}A has degree 2 on its diagonal and −1 on edges.
```

![Laplacian L = A^T A. Columns: n₁, n₂, n₃. Row 1: 2, -1, -1. Row 2: -1, 2, -1. Row 3: -1, -1, 2](./assets/diagrams/graph-incidence-and-network-matrices-picture-1.svg)

## Why it works

In any incidence matrix A, Ax = 0 forces xⱼ = xᵢ across every edge, leaving one free constant potential per weakly connected component (dim N(A) = c); Rank-Nullity then gives rank r = n − c on A and dim N(A^{T}) = m − r = m − n + c independent signed cycles on A^{T}. Those exact identities turn power grids, web link graphs, circuits, and traffic networks into linear algebra.

## The rule

For a loopless directed graph with n nodes, m edges, and c weakly connected components (connected components of the underlying undirected graph, ignoring orientations): its m × n incidence matrix A has rank r = n − c. Thus: (1) dim N(A) = c (one constant-potential vector per weakly connected component). (2) dim N(A^{T}) = m − n + c (Euler's formula for independent signed cycles in the underlying graph; Kirchhoff's Current Law is A^{T}y = 0). (3) The n × n graph Laplacian L = A^{T}A = D_{undir} − M_{undir} uses the total-degree diagonal matrix D_{undir} and symmetric adjacency matrix M_{undir} of the underlying undirected graph (orientations ignored, edge multiplicities retained); L is symmetric positive semidefinite with x^{T}Lx = ||Ax||² = ∑_{edges (i,j)} (xⱼ − xᵢ)² ≥ 0. A walk of length k is a sequence of k consecutive edges (vertices and edges may repeat); for the directed adjacency matrix M (where Mᵢⱼ counts the number of directed edges from i to j), entry (M^{k})ᵢⱼ counts the exact number of directed walks of length k from node i to node j.

## How to do it

1. Build m × n incidence matrix A (loopless graph) by giving each edge one row with −1 at its tail node, +1 at its distinct head node, and 0 elsewhere.
2. Find a maximal linearly independent set of original rows of A (for example, via the pivot columns of A^{T}): those actual edges form a spanning forest (one spanning tree per weakly connected component, where a spanning tree connects every node in its component without forming a cycle), giving rank r = n − c.
3. Find N(A) (constant potentials on each weakly connected component) and N(A^{T}) (all signed circulations obeying Kirchhoff's Current Law A^{T}y = 0, with independent signed cycle vectors forming a basis).
4. Form the graph Laplacian L = A^{T}A = D_{undir} − M_{undir} (underlying undirected degrees on diagonal, minus undirected edge multiplicities off diagonal) to measure smoothness x^{T}Lx.
5. To count directed walks of length k between nodes, form the n × n directed adjacency matrix M (Mᵢⱼ = number of edges from i to j) and compute M^{k}.

## Table

```quarry-table
head:
- Algebraic object
- Dimension or matrix size (weakly connected)
- Physical / network meaning
rows:
- - Nullspace N(A)
  - "1 (span{⟨1, ..., 1⟩})"
  - Constant potentials produce zero voltage difference
- - Row space C(A^{T})
  - n − 1
  - Node vectors summing to 0; maximal independent original rows form a spanning tree
- - Column space C(A)
  - n − 1
  - Edge potential differences Ax in ℝ^{m}
- - Left nullspace N(A^{T})
  - m − n + 1
  - 'All divergence-free flows obeying Kirchhoff''s Current Law (A^{T}y = 0): linear combinations of a basis of m − n + 1 independent signed cycle vectors'
- - Graph Laplacian L = A^{T}A
  - n × n (rank n − 1)
  - Underlying undirected D_{undir} − M_{undir} (counting every directed edge as one undirected edge, retaining multiplicity, so opposite arcs contribute twice); energy ∑ (xⱼ − xᵢ)²
- - Adjacency power M^{k}
  - n × n
  - (M^{k})ᵢⱼ = exact count of directed length-k walks from i to j
```

## Worked example

```quarry-example
id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/example
title: Incidence subspaces and Laplacian of a triangle graph
q: 'For the directed 3-node triangle with edges e₁: 1 → 2, e₂: 2 → 3, e₃: 1 → 3, write incidence matrix A, find bases for N(A) and N(A^{T}), and compute the graph Laplacian L = A^{T}A.'
steps:
- do: 'Write A = [−1, 1, 0; 0, −1, 1; −1, 0, 1] (3 × 3). Row-reduce: R₃ ← R₃ − R₁ gives [0, −1, 1], then R₃ ← R₃ − R₂ gives [0, 0, 0], so rank r = 2.'
  because: Two independent edges (e₁ and e₂) form a spanning tree of the 3 connected nodes, while e₃ closes a loop.
- do: 'Solve Ax = 0: −x₁ + x₂ = 0 and −x₂ + x₃ = 0 give x₁ = x₂ = x₃, so N(A) = span{⟨1, 1, 1⟩} (dim 1).'
  because: Shifting every node's potential by the same constant leaves every edge difference xⱼ − xᵢ unchanged.
- do: In the original incidence matrix A, original row 3 equals original row 1 plus original row 2 (so 1 · (row 1) + 1 · (row 2) − 1 · (row 3) = 0), giving N(A^{T}) = span{⟨1, 1, −1⟩} (dim 3 − 2 = 1).
  because: A flow of magnitude 1 along e₁ (1 → 2, coordinate +1), magnitude 1 along e₂ (2 → 3, coordinate +1), and magnitude 1 from node 3 to node 1 (running against e₃, coordinate −1) circulates cleanly around the triangle with zero net accumulation at every node.
- do: Compute L = A^{T}A = [2, −1, −1; −1, 2, −1; −1, −1, 2].
  because: Each node has degree 2 (diagonal 2) and connects to both other nodes (off-diagonal −1).
a: A = [−1, 1, 0; 0, −1, 1; −1, 0, 1]; N(A) = span{⟨1, 1, 1⟩}; N(A^{T}) = span{⟨1, 1, −1⟩}; L = [2, −1, −1; −1, 2, −1; −1, −1, 2]
check: Each row matches its arrow (−1 at tail, +1 at head for 1 → 2, 2 → 3, 1 → 3); rows 1 and 2 are independent while row 3 = row 1 + row 2, giving rank 2, A⟨1, 1, 1⟩ = ⟨0, 0, 0⟩, and A^{T}⟨1, 1, −1⟩ = ⟨0, 0, 0⟩; column dot products of A give diagonal entries 2 and off-diagonal entries −1, verifying L = A^{T}A.
```

## The trap

Confusing the incidence matrix A (m × n, edges by nodes, entries −1, 0, +1) with the adjacency matrix M (n × n, nodes by nodes, where Mᵢⱼ counts directed edges from i to j). Compute the graph Laplacian via L = A^{T}A (equivalently D_{undir} − M_{undir} on the underlying undirected graph), while powers M^{k} of the adjacency matrix count length-k directed walks.

## Other ways to see it

```quarry-ways
- label: As Kirchhoff's laws in matrix form
  text: 'Kirchhoff''s Voltage Law states that signed potential changes (and equivalently their negatives, the forward voltage drops −Ax) around any closed loop sum to 0: because each edge entry of Ax equals head minus tail (xⱼ − xᵢ), summing Ax or −Ax along any closed cycle telescopes identically to 0 (matching y^{T}(Ax) = (A^{T}y)^{T}x = 0 and y^{T}(−Ax) = 0 for every loop vector y ∈ N(A^{T})). Kirchhoff''s Current Law (net internal flow into every node equals 0 with no external sources) is A^{T}y = 0 (y ∈ N(A^{T})), where y is the vector of signed edge currents (positive in the chosen edge orientation). Letting C be the diagonal matrix of edge conductances and f be the vector of external currents injected at the nodes (fᵢ > 0 for injection at node i), Ohm''s law gives y = −CAx and node conservation A^{T}y = −f yields the weighted Laplacian equation A^{T}CAx = f.'
- label: As counting walks via matrix powers
  text: In M², entry (i, j) = ∑_{r} Mᵢ_{r} M_{r}ⱼ multiplies the number of edges i → r by the number of edges r → j for each intermediate node r (for example, 2 edges i → r and 3 edges r → j contribute 6 walks through r), counting every two-step walk automatically.
```

## Ways to say and write it

```quarry-forms
words: Every loopless weakly connected graph with n nodes and m edges has incidence rank n − 1 and m − n + 1 independent signed cycles.
sentence: The graph Laplacian L = A^{T}A is symmetric positive semidefinite and measures total squared difference across edges.
math:
- 'r = n − 1 ⇒ #independent signed cycles = m − n + 1 (weakly connected)'
- L = A^{T}A = D_{undir} − M_{undir} (underlying undirected graph)
- x^{T}Lx = ||Ax||² = ∑ (xⱼ − xᵢ)²
analogy: 'Think of a graph as a water-pipe network: x is water pressure at junctions, Ax is head-minus-tail pressure difference (so −Ax is the pressure drop along each arrow), and A^{T}y = 0 says water neither appears nor vanishes at any junction.'
```

## Strategy

```quarry-strategy
title: Analyzing a directed graph with its incidence matrix
steps:
- Write one row per edge (−1 at tail, +1 at distinct head) to build m × n matrix A.
- Verify rank r = n − c and independent signed cycle count m − n + c (n − 1 and m − n + 1 when weakly connected).
- Choose a spanning forest (via maximal independent original rows of A); for each edge outside the forest, combine that edge with the unique forest path between its endpoints (or with a parallel forest edge to form a 2-edge cycle) to form a fundamental cycle, then turn that cycle into a vector in N(A^{T}) by picking a traversal direction around the cycle and placing +1 on edges traversed with their arrow, −1 on edges traversed against their arrow, and 0 on all other edges, giving a cycle basis of N(A^{T}).
- Compute L = A^{T}A and verify every row of L sums to 0.
flow:
- ask: Does the graph have zero signed cycles (a forest; a tree if weakly connected)?
  "yes": A has linearly independent rows, m = n − c (so m = n − 1 for a connected tree), and N(A^{T}) = {0}.
  "no": With c weakly connected components, the m − n + c non-forest edges (m − n + 1 when weakly connected) each close one independent signed cycle in N(A^{T}).
```

## Common mistakes

```quarry-counter
- wrong: Square the incidence matrix A² to count two-step walks in a graph.
  why: Incidence matrix A is m × n (usually not even square), and its rows are edges rather than nodes.
  right: Use M^{k} (adjacency matrix powers) to count k-step walks, and A^{T}A for the graph Laplacian.
```

## Tips

- Reversing the arrow on an edge negates its row in A and leaves the graph Laplacian L = A^{T}A completely unchanged.
- The number of zero eigenvalues of L = A^{T}A always equals the number of weakly connected components of the graph.

## Reminders

```quarry-remind
- skill: Four subspaces and rank-nullity
  text: Core topological identities of a directed graph (constant potentials on connected components, spanning-tree edge counts, and Euler's loop count) are direct readings of the four fundamental subspaces of its incidence matrix A.
- skill: Symmetric matrices and positive tests
  text: The graph Laplacian L = A^{T}A is symmetric positive semidefinite, so its eigenvalues are all real and ≥ 0.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/ladder/incidence-matrix-of-a-tree
  title: Subspaces of a 3-node path (tree)
  q: Write the incidence matrix A for the path 1 → 2 → 3 and find dim N(A) and dim N(A^{T}).
  steps:
  - do: Write A = [−1, 1, 0; 0, −1, 1] (2 × 3), already in echelon form with 2 pivots (rank r = 2).
    because: Both edges are independent; no cycle exists.
  - do: dim N(A) = 3 − 2 = 1 (constant potentials ⟨1, 1, 1⟩) and dim N(A^{T}) = 2 − 2 = 0 (no closed loops).
    because: Every tree with n nodes has m = n − 1 edges and zero loops.
  a: A = [−1, 1, 0; 0, −1, 1]; dim N(A) = 1; dim N(A^{T}) = 0
  check: 'Each row matches its directed arrow (−1 at tail, +1 at head): edge 1 → 2 gives row 1 = [−1, 1, 0] and edge 2 → 3 gives row 2 = [0, −1, 1]. A⟨1, 1, 1⟩ = ⟨−1 + 1, −1 + 1⟩ = ⟨0, 0⟩ confirms the constant null direction; because the two rows are linearly independent (rank 2), dim N(A) = 3 − 2 = 1 and dim N(A^{T}) = 2 − 2 = 0 (matching m − n + 1 = 0).'
- id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/ladder/euler-loop-count-formula
  title: Counting independent loops with Euler's formula
  q: A loopless weakly connected network has n = 5 nodes and m = 7 edges. How many independent signed cycles (loops) exist in N(A^{T})?
  steps:
  - do: Because the graph is connected, rank(A) = n − 1 = 5 − 1 = 4.
    because: Four edges form a spanning tree reaching all 5 nodes.
  - do: By Rank-Nullity on A^{T}, dim N(A^{T}) = m − r = 7 − 4 = 3 independent loops.
    because: Each of the 3 non-tree edges creates one independent closed cycle.
  a: "3 independent loops"
  check: Any spanning tree on 5 nodes uses 5 − 1 = 4 edges, leaving 7 − 4 = 3 non-tree edges; adding each non-tree edge back to the tree closes one fundamental cycle containing that unique non-tree edge, so the 3 cycles are linearly independent and form a basis of N(A^{T}).
- id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/ladder/counting-walks-with-adjacency-square
  title: Counting two-step walks via M²
  q: For the undirected triangle graph, each undirected edge can be traversed in either direction and therefore contributes a 1 in both Mᵢⱼ and Mⱼᵢ (so the same M^{k} walk-counting rule applies). Given its symmetric adjacency matrix M = [0, 1, 1; 1, 0, 1; 1, 1, 0], compute M² and interpret its entries.
  steps:
  - do: Multiply M² = [0, 1, 1; 1, 0, 1; 1, 1, 0]² = [2, 1, 1; 1, 2, 1; 1, 1, 2].
    because: Diagonal entries dot each row with itself (node degree 2); off-diagonals count common neighbors (1).
  - do: Read that from any node there are 2 length-2 walks returning to itself (out to either neighbor and back) and 1 length-2 walk to each other node (via the third node).
    because: (M^{k})ᵢⱼ counts every exact walk of length k from i to j.
  a: M² = [2, 1, 1; 1, 2, 1; 1, 1, 2]
  check: From node 1, the two length-2 return walks are 1 → 2 → 1 and 1 → 3 → 1 (diagonal entry 2), and the sole length-2 walk to node 2 is 1 → 3 → 2 (off-diagonal entry 1); triangle symmetry then gives 2 on the entire diagonal and 1 on every off-diagonal entry.
- id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/ladder/laplacian-energy-form
  title: Evaluating graph Laplacian energy x^{T}Lx
  q: For the 3-node triangle Laplacian L = [2, −1, −1; −1, 2, −1; −1, −1, 2] and node values x = ⟨1, 3, 4⟩, compute x^{T}Lx two ways.
  steps:
  - do: 'Edge-sum method: (x₂ − x₁)² + (x₃ − x₂)² + (x₃ − x₁)² = (3 − 1)² + (4 − 3)² + (4 − 1)² = 4 + 1 + 9 = 14.'
    because: x^{T}Lx = ||Ax||² sums squared jumps across every edge.
  - do: 'Matrix method: Lx = ⟨2 − 3 − 4, −1 + 6 − 4, −1 − 3 + 8⟩ = ⟨−5, 1, 4⟩, so x^{T}Lx = 1(−5) + 3(1) + 4(4) = −5 + 3 + 16 = 14.'
    because: The quadratic form x^{T}Lx is the dot product of x with Lx, multiplying each entry of x by the matching entry of Lx and summing; in general, L is positive semidefinite because x^{T}Lx = ||Ax||² ≥ 0 for every real x.
  a: x^{T}Lx = 14
  check: Directly, Ax = [−1, 1, 0; 0, −1, 1; −1, 0, 1]⟨1, 3, 4⟩ = ⟨2, 1, 3⟩ has squared norm ||Ax||² = 4 + 1 + 9 = 14, matching x^{T}Lx = −5 + 3 + 16 = 14.
```

## Flash cards

```quarry-flash
- id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/flash/rank-of-connected-graph-incidence
  q: What is the rank of the incidence matrix A of any loopless weakly connected graph with n nodes?
  a: n − 1, because N(A) is 1-dimensional (spanned by ⟨1, 1, ..., 1⟩).
- id: linear-algebra/bases-complex-spaces-and-networks/graph-incidence-and-network-matrices/flash/meaning-of-adjacency-power
  q: What does entry (i, j) of M³ count when M is a graph's adjacency matrix?
  a: The exact number of walks of length 3 from node i to node j (following edge directions when the graph is directed).
```
