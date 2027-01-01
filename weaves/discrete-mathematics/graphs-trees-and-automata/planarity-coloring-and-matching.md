---
id: "637eb5a9-a2d6-5b6d-ac96-037e8b998618"
slug: planarity-coloring-and-matching
title: Planarity, coloring, and matching
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Planarity, coloring, and matching

## In plain words

Picture laying copper wires on a flat circuit board without crossings, scheduling exams into time slots so conflicting courses never collide, and assigning job applicants to roles they qualify for. Those three everyday constraints lead to **planarity**, **graph coloring**, and **bipartite matching**. A **planar graph** can be drawn on a flat sheet with zero edge crossings; once fixed with a specific crossing-free drawing (which defines its faces), it is called a **plane graph**, where **Euler's formula** links vertices, edges, and regions to cap how densely edges can pack. **Graph coloring** assigns conflict-free labels to vertices to find the fewest needed colors **chi(G)**, while a matching pairs vertices along edges with no shared endpoints; in a finite bipartite graph (X, Y), a matching that covers every vertex in X is called an **X-saturating matching**, and writing **N(S)** for the neighborhood of S (all vertices in Y adjacent to at least one vertex in S), **Hall's Marriage Theorem** tests whether an X-saturating matching exists.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A1[Alice] === J1[Backend]
      A1 --- J2[Design]
      A2[Ben] === J2
      A3[Cara] --- J1
      A3 === J3[Data]
  title: Bipartite matching (heavy edges)
caption: Heavy edges match all three applicants to distinct qualified roles, satisfying Hall's condition |N(S)| ≥ |S|.
```

![Bipartite matching (heavy edges). Alice is joined to Backend (a heavy line) and Design. Backend is joined to Cara. Design is joined to Ben (a heavy line). Cara is joined to Data (a heavy line).](./assets/diagrams/planarity-coloring-and-matching-picture-1.svg)

## Why it works

Each rule captures the exact bottleneck behind its real-world problem. Euler's formula V − E + F = 2 holds for any finite connected plane graph by reducing cycles: deleting an edge on a cycle preserves connectivity while lowering both E and F by 1 (merging the two faces on its two sides), keeping V − E + F unchanged; repeating until no cycles remain leaves a spanning tree with E = V − 1 and F = 1 (only the unbounded face), where V − (V − 1) + 1 = 2. In a connected simple plane graph with at least 3 vertices, walking each face boundary counts at least 3 edge-boundary occurrences per face (at least 4 if triangle-free), while each edge contributes 2 boundary occurrences in total (even when both sides lie on the same face), forcing 3F ≤ 2E (or 4F ≤ 2E) and capping how many edges fit without crossings. In compiler register allocation and exam timetabling, every mutually conflicting clique or odd cycle forces extra colors. In finite bipartite matching (applicants to roles, riders to drivers, or organs to recipients), Hall's condition is necessary because any subset S with fewer than |S| eligible partners cannot all be paired by the pigeonhole principle, and it is also sufficient: if a maximum matching leaves some x ∈ X unmatched, an alternating search from x (crossing unmatched edges X → Y and matched edges Y → X) cannot reach a free vertex in Y (otherwise flipping matched and unmatched edges along that alternating path would increase the matching size by 1, contradicting that the matching has maximum size); hence every y ∈ N(S) (for the set S of reached vertices in X) is matched to a distinct vertex in S \ {x}, and conversely every vertex in S \ {x} was reached along its matched edge from a vertex in N(S), giving |N(S)| = |S| − 1 < |S| and contradicting Hall's condition.

## The rule

Connected plane graph: V − E + F = 2 (counting the unbounded outer face; with c components, V − E + F = 1 + c). Simple planar graph with V ≥ 3: E ≤ 3V − 6; simple triangle-free planar graph with V ≥ 3: E ≤ 2V − 4. Kuratowski's Theorem: a finite graph is non-planar iff it contains a subdivision (obtained by inserting degree-2 vertices along edges) of K₅ or K_{3,3}. Four Color Theorem: every loopless planar graph has chi(G) ≤ 4. Hall's Theorem (finite bipartite graph (X, Y)): a matching covers all of X iff |N(S)| ≥ |S| for every subset S of X.

## How to do it

1. On a connected plane drawing, count vertices V, edges E, and bounded plus 1 unbounded outer face F to check V − E + F = 2 (for a disconnected plane drawing with c components, check V − E + F = 1 + c).
2. To prove a simple graph with V ≥ 3 is non-planar, test whether E > 3V − 6 (or E > 2V − 4 when triangle-free), or exhibit a subdivision of K₅ or K_{3,3}.
3. Bound chi(G) from below with a clique (a set of k pairwise adjacent vertices, i.e., a copy of Kₖ, which requires at least k distinct colors, as the exam-scheduling triangle {M, P, C} shows) or an odd cycle (requiring at least 3 colors), and bound chi(G) from above with a valid greedy coloring; if the bounds disagree, narrow the gap using the structural checks in the tips.
4. To test whether a finite bipartite graph (X, Y) has an X-saturating matching, either exhibit the matching explicitly or find a bottleneck subset S of X with |N(S)| < |S| violating Hall's condition.
5. For stable matching (Gale-Shapley), unlike Hall's unweighted matching test (which only checks whether every vertex in X can be paired at all), two equal-sized groups each hold complete, strict preference rankings over the other side; a blocking pair is two people (a, b) not paired with each other who each prefer the other to their assigned partner, and a matching is stable when it has no blocking pair. Free proposers propose down their lists while receivers keep their best offer so far and reject others (e.g., if A and B both prefer 1 over 2, while 1 prefers B over A and 2 prefers A over B: both propose to 1, 1 holds B and rejects A, then A proposes to 2, yielding {(B, 1), (A, 2)}, which has no blocking pair because between the two pairs not matched to each other, A prefers 1 while 1 prefers assigned partner B, and B prefers assigned partner 1 over 2).

## Table

```quarry-table
head:
- Theorem / Concept
- Formula or condition
- Classic application
rows:
- - Euler's planar formula
  - V − E + F = 2 (connected plane graph; 1 + c for c components)
  - Polyhedra & planar map regions
- - Planar edge bounds
  - 'Simple planar with V ≥ 3: E ≤ 3V − 6; if also triangle-free: E ≤ 2V − 4'
  - Ruling out K₅ (V = 5, E = 10 > 9) via 3V − 6, or bipartite K_{3,4} (V = 7, E = 12 > 10) via 2V − 4
- - Chromatic number chi(G)
  - Min colors with adjacent vertices distinct
  - Exam scheduling & CPU register allocation
- - Four Color Theorem
  - Every loopless planar graph has chi(G) ≤ 4
  - Coloring geographic maps with 4 colors
- - Hall's Marriage Theorem
  - 'Finite bipartite (X, Y): X-saturating matching iff ∀S of X, |N(S)| ≥ |S|'
  - Task/worker assignment & bottleneck detection
```

## Worked example

```quarry-example
id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/example
title: Proving K_{3,3} is non-planar via Euler's formula
q: Prove that the complete bipartite graph K_{3,3} (3 houses wired to 3 utilities) cannot be drawn in the plane without crossings.
steps:
- do: 'Count vertices and edges of K_{3,3}: V = 3 + 3 = 6 and E = 3 · 3 = 9.'
  because: Every house connects to every utility.
- do: Observe that K_{3,3} is simple, connected, and bipartite with V = 6 ≥ 3, so every face boundary walk in a hypothetical planar drawing has length at least 4.
  because: A boundary walk of length 2 would require parallel edges or a single-edge graph (impossible in a simple graph with V = 6), and a boundary walk of length 3 would form a triangle (impossible because a bipartite graph has no odd cycles).
- do: 'Apply the triangle-free planar edge bound: 4F ≤ 2E ⇒ F ≤ [[E|2]], so 2 = V − E + F ≤ V − [[E|2]], giving E ≤ 2V − 4.'
  because: Counting boundary occurrences with multiplicity, every edge contributes 2 to the sum of face-boundary lengths.
- do: 'Substitute V = 6 and E = 9: 9 ≤ 2(6) − 4 = 8 is FALSE. This contradiction proves K_{3,3} is non-planar.'
  because: The previous step showed that any planar drawing of simple, triangle-free K_{3,3} must satisfy E ≤ 2V − 4, so the false inequality 9 ≤ 8 refutes the assumption that a crossing-free drawing exists.
a: K_{3,3} is non-planar (9 > 2(6) − 4 = 8).
check: In a hypothetical planar embedding of K_{3,3}, Euler's formula gives F = 2 − 6 + 9 = 5 faces; since each face boundary has length at least 4, those 5 faces require at least 20 face-boundary occurrences, whereas 9 edges supply only 2 · 9 = 18.
```

## The trap

Thinking that satisfying E ≤ 3V − 6 proves a graph IS planar (it is only a necessary condition: bipartite K_{4,4} has V = 8 and E = 16 ≤ 3(8) − 6 = 18, yet fails the triangle-free bound 16 ≤ 2(8) − 4 = 12 and is non-planar), or forgetting to count the unbounded outer region in Euler's formula V − E + F = 2.

## Other ways to see it

```quarry-ways
- label: As Euler's formula across classic solids
  text: Opening one face of any convex polyhedron and stretching the rest of its surface flat through that open face (like looking into a wire cube from right in front of one square face) draws every edge without crossings; counting that opened face as the unbounded outer face preserves V, E, and F so V − E + F = 2 holds.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Euler formula V − E + F = 2 on solids
        data:
          values:
          - solid: Tetra
            "n": 4
            part: V
          - solid: Tetra
            "n": 6
            part: E
          - solid: Tetra
            "n": 4
            part: F
          - solid: Cube
            "n": 8
            part: V
          - solid: Cube
            "n": 12
            part: E
          - solid: Cube
            "n": 6
            part: F
          - solid: Octa
            "n": 6
            part: V
          - solid: Octa
            "n": 12
            part: E
          - solid: Octa
            "n": 8
            part: F
        mark: bar
        encoding:
          x:
            field: solid
            type: nominal
            sort: null
            title: Polyhedron
          "y":
            field: "n"
            type: quantitative
            title: Count
          color:
            field: part
            type: nominal
          xOffset:
            field: part
            type: nominal
    caption: Tetrahedron (4−6+4), Cube (8−12+6), and Octahedron (6−12+8) all satisfy V − E + F = 2.
- label: As deriving E ≤ 3V − 6 from face degrees
  text: 'In a connected simple plane graph with V ≥ 3, every face boundary walk has length at least 3 (counting a bridge (an edge whose removal disconnects the graph) twice when its two sides belong to the same face), and summing boundary lengths counts every edge twice, so 3F ≤ 2E, meaning F ≤ [[2|3]]E. Substituting into V − E + F = 2 gives 2 ≤ V − E + [[2|3]]E = V − [[1|3]]E, which rearranges to E ≤ 3V − 6. If the graph is also triangle-free (and connected with V ≥ 3), every face boundary walk has length at least 4, giving 4F ≤ 2E and E ≤ 2V − 4. Both bounds extend to any disconnected simple planar graph with V ≥ 3: join its c components into one connected planar graph by drawing c − 1 crossing-free bridge edges across shared faces (adding bridges keeps the graph simple, introduces no cycles and hence no triangles, and raises E while fixing V, so the original edge count satisfies E < E + (c − 1) ≤ 3V − 6, or ≤ 2V − 4 if triangle-free).'
```

## Ways to say and write it

```quarry-forms
words: 'All three graph problems share a certificate-versus-obstruction duality: a planar drawing certifies planarity while an edge-count bound or Kuratowski subdivision refutes it; an explicit k-coloring bounds chi(G) from above while a clique or odd cycle bounds it from below; and an explicit X-saturating matching certifies matchability while a Hall-deficient subset S with |N(S)| < |S| refutes it.'
sentence: For any finite loopless graph with maximum vertex degree Δ(G), greedy coloring in any order uses at most Δ(G) + 1 colors (each vertex sees at most Δ(G) colored neighbors, leaving at least one color free), giving the universal upper bound chi(G) ≤ Δ(G) + 1.
math:
- 'Minimum-degree corollary (simple planar graph, V ≥ 1): from 2E = ∑ deg(v) ≤ 6V − 12 for V ≥ 3 (and deg ≤ 1 for V ≤ 2), average degree is strictly below 6, so every finite simple planar graph has a vertex of degree at most 5'
- 'Regular bipartite corollary (k-regular finite bipartite graph (X, Y), k ≥ 1): counting edges leaving any S ⊆ X gives k|S| ≤ k|N(S)|, so |N(S)| ≥ |S| yields an X-saturating matching; counting all edges from both sides gives k|X| = k|Y|, so k ≥ 1 forces |X| = |Y| and the matching covers Y too (perfect)'
analogy: Hall's bottleneck test says you cannot assign 3 drivers to distinct routes if those 3 drivers together are only licensed for 2 routes.
```

## Strategy

```quarry-strategy
title: Finding chromatic number and verifying Hall's condition
steps:
- 'Identify which structural question is being asked: planarity (Euler bounds or Kuratowski subdivisions), vertex coloring (chromatic number chi(G)), or bipartite matching (Hall''s condition).'
- For planarity, verify the graph is simple with V ≥ 3 before applying E ≤ 3V − 6 or E ≤ 2V − 4 (when also triangle-free); for coloring, order vertices by descending degree before greedy coloring.
- For bipartite matching, check subsets S of the side X you need to cover and compare |N(S)| against |S|; a single violating subset proves no X-saturating matching exists (in particular, if |X| > |Y| then S = X itself violates Hall's condition).
flow:
- ask: In a bipartite assignment problem, do two equal-sized groups hold complete, strict preference rankings over every member of the opposite side?
  "yes": Use Gale-Shapley stable matching to pair everyone with no blocking pair (Hall's unweighted test checks only edge feasibility, not preference stability).
  "no": For unweighted allowed/forbidden edges, use Hall's theorem and alternating-path search either to build an X-saturating matching or to extract a bottleneck subset S with |N(S)| < |S| (ranked settings with unequal sizes or incomplete lists use extended Gale-Shapley variants that allow unmatched participants).
```

## Common mistakes

```quarry-counter
- wrong: A triangle drawn in the plane has V = 3, E = 3, and F = 1 (the inside), so V − E + F = 1.
  why: Every finite plane graph divides the plane into zero or more bounded interior regions PLUS 1 unbounded exterior face (a plane tree has 0 bounded faces and F = 1, whereas a triangle has 1 bounded face plus the unbounded face, giving F = 2).
  right: Counting both the inside and outside faces gives F = 2, so V − E + F = 3 − 3 + 2 = 2.
```

## Tips

- When the largest clique gives a lower bound smaller than the k colors in your best coloring found, look for an odd cycle or a hub vertex adjacent to every vertex of a subgraph that already needs k − 1 colors (as in W₅), or test whether attempting a (k − 1)-coloring forces a contradiction.
- In Hall's Marriage Theorem, checking |N(S)| ≥ |S| for single elements is not enough; check subsets of size 2, 3, and higher for bottlenecks.

## Reminders

```quarry-remind
- skill: Graphs, degrees, and Euler paths
  text: Bipartite graphs have no odd cycles, so chi(G) ≤ 2 and they are triangle-free; when a bipartite graph is also simple and planar with V ≥ 3, triangle-freeness unlocks the sharper bound E ≤ 2V − 4 (which the planar 3-cube Q₃ hits tightly at V = 8, E = 12 = 2(8) − 4, while non-planar bipartite K_{3,5} violates with 15 > 12).
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/ladder/chromatic-number-wheel-graph
  title: Finding chromatic number of a wheel graph W₅
  q: A wheel graph W₅ has a central hub vertex connected to every vertex of an outer 5-cycle C₅ (6 vertices total). Determine chi(W₅) and prove it.
  steps:
  - do: 'Lower bound: the outer cycle C₅ is an odd cycle, which requires at least 3 colors on its own. Because the central hub is adjacent to EVERY vertex of C₅, the hub cannot reuse any of those 3 colors, forcing chi(W₅) ≥ 4.'
    because: Alternating 2 colors around C₅ assigns colors 1, 2, 1, 2 to the first four vertices, forcing the fifth vertex to touch both color 1 and color 2 and require a 3rd color; the hub then touches all 3 rim colors and needs a 4th.
  - do: 'Upper bound: color the 5-cycle alternating Red, Blue, Red, Blue, Green (valid 3-coloring of C₅) and color the central hub Yellow (4th color). Every adjacent pair has distinct colors.'
    because: Exhibiting a valid 4-coloring shows chi(W₅) ≤ 4.
  a: chi(W₅) = 4.
  check: C₅ is an odd cycle needing at least 3 colors and the hub sees every rim vertex, proving chi(W₅) ≥ 4; the displayed 4-coloring gives distinct colors to every adjacent rim pair and assigns the fourth color Yellow to the hub, proving chi(W₅) ≤ 4.
- id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/ladder/hall-bottleneck-counterexample
  title: Detecting a Hall's Theorem bottleneck
  q: 'Four tasks X = {T₁, T₂, T₃, T₄} can be run by servers Y = {S₁, S₂, S₃, S₄} with valid edges: T₁→{S₁, S₂}, T₂→{S₁}, T₃→{S₂}, T₄→{S₁, S₂, S₃, S₄}. Can all four tasks run simultaneously on distinct servers?'
  steps:
  - do: Inspect subset S = {T₁, T₂, T₃} of size |S| = 3.
    because: Tasks T₁, T₂, T₃ only connect to servers S₁ and S₂.
  - do: Compute the combined neighborhood N(S) = {S₁, S₂}, which has size |N(S)| = 2 < 3 = |S|.
    because: By Hall's Marriage Theorem, |N(S)| < |S| proves no X-saturating matching exists.
  a: No; S = {T₁, T₂, T₃} has only 2 eligible servers {S₁, S₂}, violating Hall's condition.
  check: For S = {T₁, T₂, T₃}, the combined neighborhood is N(S) = {S₁, S₂} ∪ {S₁} ∪ {S₂} = {S₁, S₂}, so |N(S)| = 2 < 3 = |S|; by Hall's theorem, 3 tasks cannot fit on 2 distinct servers even though total servers = total tasks = 4.
- id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/ladder/euler-faces-from-v-and-e
  title: Computing planar faces from V and E
  q: A connected planar graph has 9 vertices and 15 edges. How many faces (including the outer face) does every planar drawing have?
  steps:
  - do: 'Plug V = 9 and E = 15 into Euler''s formula V − E + F = 2: 9 − 15 + F = 2.'
    because: Euler's formula holds for every crossing-free planar embedding of a connected graph.
  - do: Solve F = 2 − 9 + 15 = 8 faces (7 bounded regions plus 1 outer face).
    because: The face count depends only on V and E, never on which planar drawing you choose.
  a: "8 faces."
  check: Substituting F = 8 back into Euler's formula gives 9 − 15 + 8 = 2, verifying the face count directly without assuming simplicity.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/flash/eulers-planar-formula
  q: State Euler's formula for a connected planar graph with V vertices, E edges, and F faces.
  a: V − E + F = 2 (including the unbounded outer face).
- id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/flash/two-kuratowski-obstructions
  q: What are the two Kuratowski obstructions whose subdivisions characterize non-planar graphs?
  a: 'K₅ (5 vertices, 10 edges) and K_{3,3} (6 vertices, 9 edges): a finite graph is non-planar iff it contains a subdivision of either one.'
- id: discrete-mathematics/graphs-trees-and-automata/planarity-coloring-and-matching/flash/halls-marriage-condition
  q: State Hall's condition for a finite bipartite graph (X, Y) to have a matching covering every vertex of X.
  a: For every subset S of X, |N(S)| ≥ |S|.
```
