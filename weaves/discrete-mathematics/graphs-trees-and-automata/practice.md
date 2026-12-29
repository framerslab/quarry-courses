---
id: "3ac7a0fe-852b-5fbb-bb53-d5bce04f8861"
slug: practice
title: 'Graphs, trees, and automata: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/graphs-trees-and-automata
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Graphs, trees, and automata: practice

## Worked examples

```quarry-examples
- id: discrete-mathematics/graphs-trees-and-automata/example/exam-scheduling-graph-coloring
  title: Scheduling conflict-free exams via graph coloring
  q: Five courses {M, P, C, B, H} have shared students on pairs MP, MC, PC, CB, BH, and MH. Find the minimum number of exam time slots required.
  steps:
  - do: Model courses as vertices and shared-student conflicts as edges. Notice {M, P, C} forms a triangle K₃ (all three pairwise linked).
    because: Three mutually conflicting exams require at least 3 distinct time slots (chi(G) ≥ 3).
  - do: Assign Slot 1 to M, Slot 2 to P, and Slot 3 to C to satisfy the triangle.
    because: All three edges inside {M, P, C} now have distinct endpoint colors.
  - do: 'Color remaining vertices: B conflicts with C (Slot 3), so assign B to Slot 1; H conflicts with M (Slot 1) and B (Slot 1), so assign H to Slot 2.'
    because: 'Check all 6 edges: MP(1,2), MC(1,3), PC(2,3), CB(3,1), BH(1,2), MH(1,2); zero conflicts.'
  a: "3 exam slots: {M, B}, {P, H}, and {C}."
  check: The triangle K₃ gives chi(G) ≥ 3, and the valid 3-coloring {M, B}, {P, H}, {C} gives chi(G) ≤ 3, proving chi(G) = 3.
- id: discrete-mathematics/graphs-trees-and-automata/example/prim-mst-campus-fiber
  title: Wiring campus buildings with Prim's MST
  q: 'Five buildings {A, B, C, D, E} have weighted links: AB:2, AC:5, BC:1, BD:4, CD:3, CE:6, DE:2. Find a Minimum Spanning Tree starting from A.'
  steps:
  - do: Start tree T = {A}. Cheapest edge leaving {A} is AB (weight 2) → add B.
    because: Prim's algorithm always adds the lightest edge crossing from visited to unvisited vertices.
  - do: From {A, B}, cheapest crossing edge is BC (weight 1) → add C. From {A, B, C}, cheapest crossing edge is CD (weight 3) → add D.
    because: From {A, B}, the crossing edges are BC(1), BD(4), and AC(5), so BC(1) is lightest; once C joins, AC becomes internal and the crossing edges from {A, B, C} are CD(3), BD(4), and CE(6), so CD(3) is lightest.
  - do: From {A, B, C, D}, cheapest crossing edge to E is DE (weight 2) → add E. Total weight = 2 + 1 + 3 + 2 = 8.
    because: The crossing edges from {A, B, C, D} to {E} are DE(2) and CE(6), so DE(2) is lightest; four edges now connect all 5 buildings with no cycles, and the cut property from the trees lesson guarantees that picking a lightest crossing edge at each step yields a minimum-weight spanning tree.
  a: 'MST edges: {AB, BC, CD, DE} with total weight 8.'
  check: Kruskal's algorithm selects BC(1), then AB(2) and DE(2) in either tie-breaking order, then CD(3), and stops immediately upon reaching |V| − 1 = 4 edges (never examining the heavier edges BD(4), AC(5), CE(6)), yielding the same edge set {AB, BC, CD, DE} with total weight 1 + 2 + 2 + 3 = 8.
- id: discrete-mathematics/graphs-trees-and-automata/example/dfa-no-consecutive-11
  title: Designing a DFA rejecting consecutive '11'
  q: Build a DFA over Σ = {0, 1} accepting all strings that do NOT contain '11' as a substring.
  steps:
  - do: 'Create three states: q₀ (start, accepting: safe and last bit was not 1), q₁ (accepting: safe and last bit was 1), and q₂ (rejecting trap state: saw ''11'').'
    because: Once '11' appears, no future suffix can undo it, so q₂ traps all further input.
  - do: 'Set transitions: from q₀: 0→q₀, 1→q₁; from q₁: 0→q₀, 1→q₂; from q₂: 0→q₂, 1→q₂.'
    because: Reading 0 from either safe state (q₀ or q₁) resets to q₀ because the prefix no longer ends in 1; reading 1 from q₀ moves to q₁, whereas a second consecutive 1 from q₁ forms '11' and enters trap state q₂, where both 0 and 1 loop forever.
  - do: 'Test ''1010'': q₀ → q₁ → q₀ → q₁ → q₀ (accepts). Test ''0110'': q₀ → q₀ → q₁ → q₂ → q₂ (rejects).'
    because: Accepting states are F = {q₀, q₁}, matching all strings free of '11'.
  a: "3-state DFA with F = {q₀, q₁} and trap state q₂."
  check: 'State invariants: q₀ tracks a ''11''-free prefix that is empty or ends in 0 (0→q₀, 1→q₁), q₁ tracks a ''11''-free prefix ending in 1 (0→q₀, 1→q₂), and q₂ traps any prefix containing ''11'' (0→q₂, 1→q₂); every transition preserves these meanings.'
```

## Traps

```quarry-traps
- 'Assuming an even degree sum guarantees a simple graph exists: (3, 3, 1, 1) sums to 8 (even), yet two degree-3 vertices on 4 nodes must connect to both other vertices, forcing every vertex to have degree at least 2.'
- 'Using unweighted BFS or a Minimum Spanning Tree for weighted shortest paths: in a triangle with weights AB:2, BC:2, AC:3, the MST picks AB and BC (total weight 4), whereas the shortest A-to-C path is the omitted edge AC (weight 3).'
- 'Flagging a cycle in a directed graph whenever DFS meets ANY already-visited vertex instead of checking whether that vertex is currently on the active recursion stack: in the acyclic diamond A → B, A → C, B → D, C → D (exploring B before C), D is already finished when C inspects D, so C → D is a cross edge (an edge to an already-finished vertex in another branch) rather than a cycle.'
- 'Applying V − E + F = 2 to a disconnected plane drawing: two disjoint triangles have V = 6, E = 6, and F = 3 (two bounded interiors plus one shared outer face), giving V − E + F = 3 = 1 + 2 components instead of 2.'
- 'Checking Hall''s condition |N(S)| ≥ |S| only on small subsets and the full set X: with 5 tasks where T₁, T₂, T₃, T₄ each link to {S₁, S₂, S₃} and T₅ links to {S₃, S₄, S₅}, every subset of size 1, 2, or 3 and the full 5-task set all satisfy |N(S)| ≥ |S|, yet locating the size-4 subset S = {T₁, T₂, T₃, T₄} exposes |N(S)| = 3 < 4.'
- 'Testing only q₀ ∈ F to decide whether an NFA with λ-transitions accepts the empty string λ: in a 2-state NFA with a λ-edge q₀ → q₁ and F = {q₁}, q₀ itself is non-accepting yet λ is accepted because q₁ lies in the λ-closure of {q₀}.'
```

## Quick checks

```quarry-quick
- id: discrete-mathematics/graphs-trees-and-automata/quick/edges-from-degree-sequence
  q: How many edges does a graph with degree sequence (4, 3, 3, 2, 2) have?
  a: "7 edges, since (4 + 3 + 3 + 2 + 2) / 2 = 14 / 2 = 7."
- id: discrete-mathematics/graphs-trees-and-automata/quick/euler-check-four-odd-vertices
  q: A connected graph has 4 vertices of odd degree. Does it have an Euler path?
  a: No; an Euler path allows at most 2 odd-degree vertices.
- id: discrete-mathematics/graphs-trees-and-automata/quick/edges-in-12-vertex-tree
  q: How many edges are in any spanning tree of a connected 12-vertex graph?
  a: "11 edges (|V| − 1)."
- id: discrete-mathematics/graphs-trees-and-automata/quick/inorder-of-binary-search-tree
  q: Which traversal prints the keys of a Binary Search Tree in ascending sorted order?
  a: Inorder traversal (Left, Root, Right).
- id: discrete-mathematics/graphs-trees-and-automata/quick/euler-formula-faces-cube
  q: A planar graph of a cube has V = 8 vertices and E = 12 edges. Find F via Euler's formula.
  a: F = 2 − V + E = 2 − 8 + 12 = 6 faces.
- id: discrete-mathematics/graphs-trees-and-automata/quick/chromatic-number-even-cycle
  q: What is the chromatic number chi(C₆) of a 6-vertex cycle?
  a: "2, because every even cycle is bipartite."
- id: discrete-mathematics/graphs-trees-and-automata/quick/dfa-missing-transition-invalid
  q: If a 4-state DFA over Σ = {a, b, c} is complete, how many total transitions must it define?
  a: "4 · 3 = 12 transitions (one per state-symbol pair)."
- id: discrete-mathematics/graphs-trees-and-automata/quick/regex-a-star-b-star
  q: Does the regular expression a*b* accept the empty string λ?
  a: Yes, by repeating both a and b zero times.
```
