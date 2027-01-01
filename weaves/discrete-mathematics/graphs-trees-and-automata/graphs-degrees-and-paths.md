---
id: "47818c55-b9e2-5923-a010-5d091493cf01"
slug: graphs-degrees-and-paths
title: Graphs, degrees, and Euler paths
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Graphs, degrees, and Euler paths

## In plain words

Picture a subway map stripped down to stations (**vertices** V) and direct track links (**edges** E), where a station's **degree** counts how many track ends meet there; in a simple graph G = (V, E), there are no self-loops (edges from a vertex to itself) and at most one undirected track links any pair of distinct stations (whereas a multigraph allows parallel tracks). You can store that map either as a station-by-station neighbor list (**adjacency list**, e.g., station A lists neighbors B and C) or as a 0/1 **adjacency matrix** (putting 1 in row A, column B when a direct track links A and B, or an edge count for a multigraph). Counting track endpoints across all stations yields the **Handshaking Lemma** (∑ deg(v) = 2|E|).

Following connected tracks step by step produces a walk (a sequence of adjacent vertices that may repeat vertices or edges); a path (also called a simple path) is a walk that never repeats a vertex, and a cycle is a closed walk of length at least 1 that repeats no edge and no vertex except its start and end (in a simple graph every cycle has length at least 3, whereas in a multigraph a self-loop is a cycle of length 1 and two parallel edges form a cycle of length 2), where a cycle's length is its number of edges. Two classic routing questions ask for different kinds of tours: an **Euler trail** (often called an 'Euler path', or a closed **Euler circuit** when it returns to the start) traverses every track once and may revisit stations, whereas a **Hamiltonian cycle** visits every station once without repeating intermediate stations and returns directly to its starting station (stopping at the last station without returning is only a Hamiltonian path). Finally, a **bipartite** map splits stations into two color groups so every track crosses between groups and no odd cycle exists. Three standard families appear throughout the unit: the cycle graph Cₙ links n ≥ 3 vertices in a single loop of length n, the complete graph Kₙ connects every pair of its n vertices (C(n, 2) edges), and the complete bipartite graph K_{m, n} connects every vertex in an m-vertex group to every vertex in an n-vertex group (m + n vertices, mn edges).

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A((A:2)) --- B((B:3))
      A --- C((C:3))
      B --- C
      B --- D((D:2))
      C --- D
  title: Euler path graph (2 odd degrees)
caption: With exactly two odd-degree vertices (B and C), an Euler path traces all 5 edges starting at B and ending at C.
```

![Euler path graph (2 odd degrees). A:2 is joined to B:3 and C:3. B:3 is joined to C:3 and D:2. C:3 is joined to D:2.](./assets/diagrams/graphs-degrees-and-paths-picture-1.svg)

## Why it works

Social networks, road routing, packet forwarding, and compiler interference graphs are modeled as graphs. Along any Euler trail, every visit that enters and leaves a vertex pairs two incident edges: in a closed Euler circuit every incidence pairs up (forcing all degrees even), and in an open Euler trail only the first departure at the start and final arrival at the end stay unpaired (giving those two endpoints odd degree even if the trail passes through them earlier, while all other vertices have even degree). Conversely, if all positive-degree vertices lie in one connected component and every degree is even, walking unused edges until returning to the start builds a closed trail, and splicing in closed trails from any vertex on the current closed trail that is incident to an unused edge covers every edge (since all positive-degree vertices lie in one connected component, some vertex on the current trail meets an unused edge whenever any remain); when exactly two vertices u and v have odd degree, temporarily adding one new edge e* between u and v (possibly parallel to an existing edge if u and v are already adjacent) makes every degree even and yields an Euler circuit, and deleting that same temporary edge e* leaves an open Euler trail from u to v. That parity pairing explains why Euler existence reduces to connectivity and degree parity. Bipartiteness rests on a separate parity argument: in each connected component, start a BFS or DFS search from a chosen root vertex r, recording the single parent edge by which each newly reached vertex is first discovered (so following parent edges backward from any reached vertex traces a unique discovery path back to r, and any two discovery paths share a common prefix from r up to their last shared vertex w). Coloring r first and assigning each newly discovered vertex the opposite color of its parent either 2-colors the component cleanly or meets an edge uv joining two same-colored vertices; because colors alternate at every step along the discovery paths, the paths from r to u and from r to v have equal length parity, and removing their shared prefix from r to w leaves two segments from w to u and from w to v that meet only at w and have equal length parity, so adding edge uv closes a simple odd-length cycle. Hamiltonian cycles cannot be decided by degree parity: both the 5-cycle C₅ (degrees 2, 2, 2, 2, 2) and the bowtie graph (two triangles sharing a center vertex, degrees 2, 2, 4, 2, 2) are connected 5-vertex graphs whose degrees are all even (both have Euler circuits), yet C₅ has a Hamiltonian cycle while the bowtie has none because removing its center vertex disconnects the graph.

## The rule

Handshaking Lemma (finite undirected graph): ∑_{v ∈ V} deg(v) = 2|E|. For a finite undirected graph with edges, an Euler circuit exists iff all positive-degree vertices lie in one connected component and every vertex has even degree; an open Euler trail exists iff all positive-degree vertices lie in one connected component and exactly 2 vertices have odd degree. An undirected graph is bipartite iff it contains no odd-length cycle.

## How to do it

1. Choose a neighbor list (adjacency list) when a graph has relatively few edges compared to |V|² (it stores only the links that actually exist, using space proportional to |V| + |E|), or choose a 0/1 adjacency matrix (edge-count entries for multigraphs) when most vertex pairs are linked or when you want single-step edge lookup by reading row i, column j directly (at the cost of storing a |V| × |V| grid of all pairs).
2. Sum all vertex degrees and divide by 2 to verify the edge count via the Handshaking Lemma; reject any proposed degree sequence whose sum is odd.
3. Check Eulerian existence on a finite undirected graph with edges by first confirming all positive-degree vertices belong to one connected component (a maximal set of mutually reachable vertices: start from any positive-degree vertex and follow edges to mark every vertex reachable from it, verifying no positive-degree vertex stays unreached), then counting odd-degree vertices: 0 gives an Euler circuit; 2 gives an open Euler trail starting and ending at those two odd vertices; more than 2 gives neither.
4. Test bipartiteness by alternating two colors along a traversal from an uncolored starting vertex in each connected component: color the start Red, and whenever exploring from a colored vertex, assign the opposite color only to its uncolored neighbors; if an edge links two vertices already assigned the same color, report a conflict (an odd cycle exists and G is not bipartite).
5. Separate Euler (every edge once) from Hamilton (every vertex once): a graph can be Hamiltonian without being Eulerian (like the complete graph K₄, where all 4 vertices have odd degree 3) or Eulerian without being Hamiltonian.

## Table

```quarry-table
head:
- Graph property
- Key condition / characterization
- Example
rows:
- - Degree sum (necessary for simple graphs)
  - ∑ deg(v) = 2|E| must be even (necessary parity check only; realizing a simple graph also requires an explicit construction with no loops or parallel edges)
  - Degrees (3, 3, 2, 2) sum to 10 → 5 edges
- - Euler circuit (finite undirected graph with edges)
  - Iff all positive-degree vertices lie in one connected component and every vertex has even degree (can start at any positive-degree vertex; build by splicing closed unused-edge walks)
  - Octahedron and K₅ (all deg 4); cycles Cₙ (all deg 2)
- - Euler trail, open (finite undirected graph with edges)
  - Iff all positive-degree vertices lie in one connected component and 2 vertices have odd degree (must start at one odd vertex and end at the other)
  - Lesson figure above ({A, B, C, D} with edges AB, AC, BC, BD, CD; trail B-A-C-D-B-C between odd nodes B and C)
- - Hamiltonian cycle
  - Visits every vertex once and returns to its start (no simple degree iff)
  - K₄ is Hamiltonian (deg 3) yet not Eulerian
- - Bipartite (2-colorable)
  - 'Iff: contains NO odd-length cycle'
  - Trees, even cycles C₄, C₆, and complete bipartite graphs K_{m, n}
```

## Worked example

```quarry-example
id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/example
title: Using the Handshaking Lemma to test realizable graphs
q: Can a simple graph have 5 vertices with degrees (4, 3, 3, 2, 1)? What about (4, 3, 2, 2, 1)?
steps:
- do: 'Sum the first sequence: 4 + 3 + 3 + 2 + 1 = 13, which is odd.'
  because: By the Handshaking Lemma, ∑ deg(v) = 2|E| must be even.
- do: 'Reject (4, 3, 3, 2, 1) immediately: zero finite undirected graphs (even multigraphs) can have an odd degree sum.'
  because: There are 3 odd-degree vertices, violating the even-odd-count corollary.
- do: 'Sum the second sequence: 4 + 3 + 2 + 2 + 1 = 12 = 2(6), suggesting 6 edges. Construct it on {A, B, C, D, E}: connect A (deg 4) to all four B, C, D, E; connect B (deg 3) to C and D (giving deg B = 3, C = 2, D = 2, E = 1).'
  because: Exhibiting a concrete simple graph proves the sequence is realizable.
a: '(4, 3, 3, 2, 1): impossible; (4, 3, 2, 2, 1): valid simple graph with 6 edges.'
check: For (4, 3, 3, 2, 1), counting its three odd-degree vertices (3, 3, 1) violates the Handshaking Lemma; for (4, 3, 2, 2, 1), edges {AB, AC, AD, AE, BC, BD} total 6 edges with degrees A:4, B:3, C:2, D:2, E:1.
```

## The trap

Claiming a graph with all even degrees automatically has an Euler circuit without checking that all positive-degree vertices lie in one connected component, or applying the Euler degree test to a Hamiltonian cycle question.

## Other ways to see it

```quarry-ways
- label: As an adjacency matrix
  text: An undirected simple graph's adjacency matrix M has 0s down the diagonal, Mᵢⱼ = Mⱼᵢ = 1 when {i, j} ∈ E, and each row sum equals deg(vᵢ). Raising M to the k-th power even counts walks of length k between every vertex pair.
  visual:
    kind: matrix_grid
    params:
      heading: Adjacency matrix of P3
      labels:
      - "1"
      - "2"
      - "3"
      rows:
      - - 0
        - 1
        - 0
      - - 1
        - 0
        - 1
      - - 0
        - 1
        - 0
      augmented: false
    caption: Path 1-2-3 has row sums 1, 2, 1 summing to 4 = 2(2 edges) and symmetric 0/1 entries.
- label: As the Seven Bridges of Konigsberg
  text: Euler launched graph theory in 1736 by shrinking Konigsberg's four landmasses into four vertices and its seven bridges into seven edges. Their degrees were 3, 3, 3, and 5 (four odd-degree vertices). Because entering and leaving every intermediate landmass pairs bridges by twos, any walk crossing every bridge once can leave at most two odd-degree vertices (its start and end), so four odd-degree vertices prove no such walk exists.
- label: As local edge parity versus global vertex structure
  text: Edge-covering (Euler) and vertex-covering (Hamilton) respond to completely different features of a graph. In a 6-vertex triangular prism (triangles A-B-C and D-E-F joined by edges AD, BE, CF), every vertex has odd degree 3, so local degree parity immediately rules out any Euler trail, yet the global cycle A-B-C-F-E-D-A visits all 6 vertices once and returns to A using 6 of the 9 edges. By contrast, a 4-cycle A-B-C-D-A with one diagonal chord BD has 2 odd-degree vertices (B and D) and admits both an open Euler trail (B-A-D-C-B-D) and a Hamiltonian cycle (A-B-C-D-A). Because adding or removing one edge flips degree parities locally while Hamiltonian cycles depend on global routing without revisiting vertices, the two properties vary independently.
```

## Ways to say and write it

```quarry-forms
words: Every edge adds 2 to the total degree sum; Euler tours depend on degree parity, while bipartiteness depends on forbidding odd cycles.
sentence: In any finite undirected graph, the number of vertices of odd degree is always even.
math:
- ∑_{v ∈ V} deg(v) = 2|E|
- Complete graph Kₙ has |E| = C(n, 2) = [[n(n − 1)|2]]
analogy: An Euler circuit is a snowplow route clearing every street once; a Hamiltonian cycle is a delivery route stopping at every address once.
```

## Strategy

```quarry-strategy
title: Choosing the right graph test
steps:
- 'Identify the goal first: degree realizability uses the Handshaking Lemma, crossing every edge once is an Euler problem (local degree parity), visiting every vertex once is a Hamilton problem (global structure), and splitting vertices into two conflict-free groups is bipartiteness.'
- Run the Euler decision check below (or the 2-coloring test above) before trying to construct a route or partition by hand.
- 'For a Hamiltonian cycle, look first for structural obstructions: a degree-0 or degree-1 vertex, a cut vertex whose removal disconnects the graph, or a bipartite graph with unequal part sizes (because a Hamiltonian cycle alternates between the two sides and therefore must visit equally many vertices from each).'
- Whenever you claim a graph has the requested structure, verify it by exhibiting an explicit realization, trail, cycle, or bipartition.
flow:
- ask: Does the graph have at least one edge, with all positive-degree vertices in one connected component and every degree even?
  "yes": The graph has an Euler circuit starting and ending at any positive-degree vertex.
  "no": If the graph has no edges and at least one vertex, a length-zero Euler circuit starts at any vertex (an empty graph with zero vertices has no starting vertex); if it has edges whose positive-degree vertices lie in one component with exactly 2 odd-degree vertices, an open Euler trail connects them; otherwise no Euler trail exists.
```

## Common mistakes

```quarry-counter
- wrong: A graph consisting of two separate triangles (6 vertices, every vertex degree 2) has an Euler circuit.
  why: Every degree is even, yet no single continuous walk can jump from the first triangle to the disconnected second triangle.
  right: Euler's theorem requires both that all positive-degree vertices lie in one connected component and that every degree is even.
```

## Tips

- An isolated vertex (degree 0) has no incident edges to traverse, so adding isolated vertices to a connected Eulerian graph (such as a triangle plus one lone vertex) never breaks an Euler trail or circuit; connectivity is required only among vertices of positive degree.
- For n ≥ 2, a simple graph on n vertices cannot have both a vertex of degree 0 and a vertex of degree n − 1 (since a degree-(n − 1) vertex is adjacent to every other vertex), leaving at most n − 1 possible degree values across n vertices — so by the pigeonhole principle at least two vertices must share the same degree (see the reminder below).

## Reminders

```quarry-remind
- skill: Pigeonhole and inclusion-exclusion
  text: The pigeonhole principle proves that every simple graph with at least 2 vertices contains two vertices of equal degree.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/ladder/edges-in-k-regular-graph
  title: Counting edges in a regular graph
  q: How many edges does a 3-regular graph (one in which every vertex has degree 3) on 10 vertices have? Can a 3-regular graph have 9 vertices?
  steps:
  - do: 'On 10 vertices of degree 3: ∑ deg(v) = 10 · 3 = 30 = 2|E|, so |E| = 15 edges.'
    because: Divide the degree sum by 2 via the Handshaking Lemma.
  - do: 'On 9 vertices of degree 3: ∑ deg(v) = 9 · 3 = 27 (odd), which is impossible.'
    because: An odd number of odd-degree vertices violates ∑ deg(v) = 2|E|.
  a: "15 edges for 10 vertices; impossible for 9 vertices."
  check: 'For 10 vertices, a concrete 3-regular witness is a 10-cycle on vertices 0 through 9 (edges {i, (i + 1) mod 10}) plus the 5 opposite-vertex chords {i, i + 5} for i = 0, 1, 2, 3, 4: every vertex has degree 2 + 1 = 3 and the graph has 10 + 5 = 15 edges; for 9 vertices, 9 · 3 = 27 is odd and cannot equal 2|E| for any integer edge count |E|.'
- id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/ladder/testing-bipartiteness-by-2-coloring
  title: Checking bipartiteness of a cube graph Q₃
  q: Show that the 3-dimensional hypercube Q₃ (vertices are 3-bit strings, edges join strings differing in 1 bit) is bipartite.
  steps:
  - do: 'Partition the 8 vertices by parity of their number of 1-bits: X = {000, 011, 101, 110} (even 1s) and Y = {001, 010, 100, 111} (odd 1s).'
    because: Flipping exactly 1 bit always changes the count of 1s by ±1, flipping its parity.
  - do: Observe that every edge connects an even-parity vertex in X to an odd-parity vertex in Y, with zero edges inside X or Y.
    because: A valid 2-coloring proves Q₃ is bipartite and contains no odd cycles.
  a: Q₃ is bipartite with parts X (even 1-count) and Y (odd 1-count).
  check: 'Listing the three one-bit flips from each vertex in X = {000, 011, 101, 110}: 000 → {001, 010, 100}, 011 → {001, 010, 111}, 101 → {001, 100, 111}, and 110 → {010, 100, 111}; all 12 edges connect a vertex in X to a vertex in Y.'
- id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/ladder/euler-circuit-on-complete-graphs
  title: When complete graphs Kₙ have an Euler circuit
  q: For which integers n ≥ 3 does the complete graph Kₙ have an Euler circuit?
  steps:
  - do: In Kₙ, every vertex connects to all n − 1 other vertices, so every vertex has degree n − 1.
    because: Kₙ is connected and (n − 1)-regular.
  - do: An Euler circuit exists iff every degree n − 1 is even, which happens iff n is ODD (n = 3, 5, 7, ...).
    because: For even n ≥ 4, all n ≥ 4 vertices have odd degree, forbidding even an Euler path.
  a: For every odd integer n ≥ 3.
  check: For odd n = 2k + 1 (k ≥ 1), every vertex of Kₙ has even degree 2k and Kₙ is connected, guaranteeing an Euler circuit; for even n = 2k (k ≥ 2), every vertex has odd degree 2k − 1 (giving n ≥ 4 odd vertices), ruling out any Euler circuit.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/flash/handshaking-lemma-statement
  q: What does the Handshaking Lemma state for any finite undirected graph G = (V, E)?
  a: ∑_{v ∈ V} deg(v) = 2|E|, which implies the number of odd-degree vertices in any finite undirected graph is always even.
- id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/flash/euler-path-vs-circuit
  q: In a finite connected undirected graph with edges, how many odd-degree vertices allow an Euler circuit versus an open Euler trail?
  a: "0 odd-degree vertices for an Euler circuit; 2 odd-degree vertices for an open Euler trail."
- id: discrete-mathematics/graphs-trees-and-automata/graphs-degrees-and-paths/flash/bipartite-cycle-characterization
  q: Which cycles are forbidden in every bipartite graph?
  a: Odd-length cycles (triangles, 5-cycles, etc.).
```
