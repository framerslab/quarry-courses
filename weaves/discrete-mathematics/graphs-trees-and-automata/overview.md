---
id: "648f04ff-6ef8-5013-8b61-1d963567bc56"
slug: overview
title: Graphs, trees, and automata
version: "1.0.0"
contentType: reference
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
  lessons:
  - graphs-degrees-and-paths
  - trees-traversals-and-spanning-trees
  - planarity-coloring-and-matching
  - finite-automata-and-regular-languages
---

# Graphs, trees, and automata

## The story

Networks, hierarchies, schedules, and parsers all share one mathematical language: vertices linked by edges and states linked by transitions. This unit covers graph representations, the handshaking lemma, Euler and Hamiltonian paths, trees, BFS/DFS traversals, spanning trees, planar graphs and Euler's formula, graph coloring, bipartite matching, and finite automata with regular languages.

## In picture-book words

```quarry-eli5
text: |-
  Strip a subway map down to bare essentials: stations become dots (vertices) and direct track segments become connecting lines (edges). The exact curve of a track drops away; only which stations connect to which matters. That clean abstraction is a graph.

  If you delete one edge at a time from a current cycle in a connected network until no cycles remain, every deletion preserves connectivity, leaving a spanning tree: the leanest backbone that connects every node with exactly |V| − 1 edges. Walking a graph level by level (BFS) discovers shortest hop paths, while diving down each branch (DFS) exposes cycles and dependencies.

  Finally, turn vertices into machine states, label each arrow with an input symbol, pick a designated start state, and specify which states are accepting: you have built a finite automaton, a minimal computer with fixed memory that determines which strings it accepts, recognizes regular text patterns, and reveals the hard boundary of what finite memory can compute.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A((A)) --- B((B))
        A --- C((C))
        B --- D((D))
        C --- D
        B --- C
    title: Undirected graph with 4 vertices and 5 edges
  caption: Four vertices with degrees 2, 3, 3, and 2 sum to 10 = 2(5), illustrating the handshaking lemma.
```

## The plan

```quarry-plan
know:
- In every finite undirected graph, vertex degrees sum to twice the edge count (∑ deg(v) = 2|E|), forcing an even number of odd-degree vertices.
- 'In a finite undirected graph with edges whose positive-degree vertices lie in one connected component, an Euler trail (closed or open) exists iff 0 or 2 vertices have odd degree: 0 odd vertices yields a closed Euler circuit, and 2 yields an open Euler trail between them.'
- A tree on |V| vertices is connected and acyclic with exactly |E| = |V| − 1 edges; BFS finds shortest unweighted paths while DFS traces depth and cycles.
- Connected plane graphs obey Euler's formula V − E + F = 2, and simple planar graphs with V ≥ 3 obey E ≤ 3V − 6 (or E ≤ 2V − 4 if triangle-free); chromatic number chi(G) measures conflict-free coloring, and Hall's theorem characterizes matchings in finite bipartite graphs.
- 'DFAs, NFAs, and regular expressions recognize the exact same class of regular languages, while finite memory prevents recognizing {0^{n}1^{n} : n ≥ 0}.'
rebuild:
- 'Why K₅ is non-planar: K₅ has V = 5 and E = 10 edges, violating the planar simple-graph bound E ≤ 3V − 6 = 9.'
- 'Why {0^{n}1^{n} : n ≥ 0} is not regular: assume a k-state DFA recognizes it, pick k + 1 prefixes 0^{0}, 0^{1}, ..., 0^{k} so two distinct prefixes 0^{i} and 0^{j} land in the same state by the pigeonhole principle, and append the shared suffix 1^{i}: by determinism both 0^{i}1^{i} and 0^{j}1^{i} reach the same final state, contradicting the assumption that the DFA recognizes {0^{n}1^{n} : n ≥ 0}.'
sheet:
- 'Handshaking Lemma (finite undirected graph): ∑_{v ∈ V} deg(v) = 2|E|.'
- 'Tree edge count: |E| = |V| − 1 (for a connected acyclic graph).'
- 'Euler''s planar formula (connected plane graph): V − E + F = 2; simple planar graph with V ≥ 3: E ≤ 3V − 6 (and E ≤ 2V − 4 if also triangle-free).'
- 'Hall''s Marriage Theorem (finite bipartite graph (X, Y)): a matching covers all of X iff |N(S)| ≥ |S| for every subset S of X.'
- 'DFA 5-tuple: M = (Q, Σ, δ, q₀, F), with transition function δ : Q × Σ → Q.'
devices:
- 'Euler uses every edge once (first check all positive-degree vertices lie in one connected component, then count odd degrees: 0 for a circuit, 2 for an open trail); Hamilton visits every vertex once.'
- BFS uses a Queue (wide waves); DFS uses a Stack (deep dives).
- 'V − E + F = 2: Vertices minus Edges plus Faces (including the outer unbounded face) equals 2.'
```

## Refreshers

```quarry-refresh
id: discrete-mathematics/graphs-trees-and-automata/refresh/queues-and-stacks
title: Queues and stacks in traversals
plain: A queue removes elements in First-In, First-Out (FIFO) order like a checkout line, while a stack removes elements in Last-In, First-Out (LIFO) order like a pile of plates. In graph traversals, BFS relies on a FIFO queue to explore layer by layer, while DFS relies on a LIFO stack (or recursion) to follow one branch deeply before backtracking.
why: Understanding FIFO versus LIFO explains why BFS expands outward in nondecreasing distance rings while DFS follows the first available branch until it can go no farther before backtracking (which may finish a shorter branch before exploring a longer one, depending on neighbor order).
steps:
- 'The problem: push items A, B, C in order and remove two items from (a) a queue and (b) a stack.'
- 'For the queue (FIFO): enqueue A, B, C → [A, B, C]. Removing from the front returns A first, then B, leaving [C].'
- 'For the stack (LIFO): push A, B, C → [A, B, C] (top on right). Popping from the top returns C first, then B, leaving [A].'
- 'Compare outputs: queue yields A, B; stack yields C, B.'
- 'Check: dequeueing from the front of [A, B, C] takes A to leave [B, C], then takes the new front B to leave [C]; popping from the top of [A, B, C] takes C to leave [A, B], then takes the new top B to leave [A]. When pushes and pops interleave, LIFO pops the most recently pushed item remaining on the stack (not already popped), rather than reversing the whole arrival sequence.'
tryit:
- id: discrete-mathematics/graphs-trees-and-automata/refresh/queues-and-stacks/try/fifo-vs-lifo-order
  q: Insert 1, 2, 3, then remove one item, insert 4, and remove another. What two items leave a stack?
  a: 'First 3 pops (top), then 4 is pushed on top and immediately pops: outputs are 3, then 4.'
- id: discrete-mathematics/graphs-trees-and-automata/refresh/queues-and-stacks/try/which-structure-powers-bfs
  q: Which data structure ensures BFS visits all distance-1 neighbors before any distance-2 vertex?
  a: A FIFO queue, because all distance-1 vertices enter before any distance-2 vertex.
counter:
- wrong: Interleaving pushes and pops on a stack outputs the entire arrival sequence in reverse.
  why: A stack only reverses items that are on it simultaneously; popping an item early removes it before later items are pushed.
  right: 'Trace each push and pop in order: every pop returns the most recently pushed item still on the stack, whereas a queue always removes the oldest item still waiting at the front.'
tips:
- 'Track both ends clearly: a queue adds at the back (enqueue) and removes from the front (dequeue), while a stack adds and removes at the same top end (push and pop).'
- 'Function recursion uses the runtime call stack automatically: each nested call is pushed on top and must return (pop) before its caller resumes.'
visual:
  kind: value_rows
  params:
    headings:
    - Structure
    - Rule
    - Traversal
    rows:
    - - Queue
      - FIFO
      - BFS (waves)
    - - Stack
      - LIFO
      - DFS (branches)
    focus:
    - 1
    - 2
  caption: Queues follow First-In, First-Out (FIFO) to power breadth-first search, while stacks follow Last-In, First-Out (LIFO) to power depth-first search.
```

```quarry-refresh
id: discrete-mathematics/graphs-trees-and-automata/refresh/alphabets-and-strings
title: Alphabets, strings, and languages
plain: 'Think of letters and words: an alphabet Σ is a finite nonempty set of symbols (such as {0, 1}), a string over Σ is a finite sequence of symbols from Σ (including the empty string λ of length 0), Σ* is the set of all finite strings over Σ, and a formal language L over Σ is any subset of Σ*.'
why: Finite automata and regular expressions accept or reject strings, so cleanly separating the empty string λ from the empty language ∅ avoids major bugs in language theory.
steps:
- 'The problem: over Σ = {a, b}, list all strings of length at most 2 and compute |Σ²|.'
- 'General rule: a length-k string over Σ fills k independent positions with |Σ| choices each, giving |Σ^{k}| = |Σ|^{k} strings (here |Σ| = 2, so length k gives 2^{k} strings).'
- 'Length 0 gives only the empty string: {λ} (count 1 = 2⁰).'
- 'Length 1 gives single-symbol strings: {a, b} (count 2 = 2¹).'
- 'Length 2 gives pairs: {aa, ab, ba, bb} (count 4 = 2²).'
- 'Total strings of length ≤ 2: 1 + 2 + 4 = 7. Check: the 2 × 2 = 4 ordered pairs aa, ab, ba, bb exhaust length 2, and summing length classes 0, 1, and 2 gives 1 + 2 + 4 = 7 strings altogether.'
tryit:
- id: discrete-mathematics/graphs-trees-and-automata/refresh/alphabets-and-strings/try/empty-string-vs-empty-language
  q: 'One machine accepts the empty string λ and rejects every nonempty string, while a second machine rejects every string (including λ). Which formal language does each machine recognize: {λ} or ∅?'
  a: The first machine recognizes {λ} (accepting only the length-0 string λ), whereas the second machine recognizes ∅ (accepting zero strings).
- id: discrete-mathematics/graphs-trees-and-automata/refresh/alphabets-and-strings/try/count-strings-length-3-ternary
  q: Over Σ = {0, 1, 2}, how many strings have length 3?
  a: "3³ = 27 strings, because there are 3 independent positions with 3 choices from {0, 1, 2} at each position (3 · 3 · 3 = 27)."
counter:
- wrong: The empty string λ and the empty language ∅ are the same object.
  why: λ is a string (a single word of length 0), whereas ∅ is a set containing zero strings.
  right: '|∅| = 0 while |{λ}| = 1.'
tips:
- Kleene star Σ* always includes the empty string λ (0 repetitions), while Σ⁺ starts at length 1.
- 'Check whether the target language contains λ first when designing a DFA: a DFA accepts λ if and only if its start state is an accepting state.'
visual:
  kind: bit_tickets
  params:
    width: 3
  caption: All 2³ = 8 binary strings of length 3 form the set Σ³ over alphabet Σ = {0, 1}.
```

## Vocabulary

```quarry-vocab
- id: discrete-mathematics/graphs-trees-and-automata/term/handshaking-lemma
  term: handshaking lemma
  pronunciation: HAND-shay-king LEM-uh
  plain: 'The theorem that summing the degrees of all vertices in any finite undirected graph equals twice the number of edges: ∑ deg(v) = 2|E|.'
  like: 'Counting total hands shaken at a finite party: every handshake involves two hands, so the sum of everyone''s count is always an even number.'
  example: A finite undirected graph with 6 edges must have vertex degrees summing to 12.
  visual:
    kind: balance
    params:
      left: ∑ deg(v)
      right: "2 · |E|"
    caption: In any finite undirected graph, each edge contributes 1 to each endpoint (or 2 to a self-loop's single vertex), so total degree equals twice the edge count.
- id: discrete-mathematics/graphs-trees-and-automata/term/bipartite-graph
  term: bipartite graph
  pronunciation: by-PAR-tyt graf
  plain: A graph whose vertex set splits into two disjoint groups X and Y so every edge connects a vertex in X to a vertex in Y (no edges inside X or inside Y).
  like: Matching job applicants on the left only to open positions on the right.
  example: Every even cycle C₄ or C₆ is bipartite; any triangle C₃ is not bipartite.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          X1((x1)) --- Y1((y1))
          X1 --- Y2((y2))
          X2((x2)) --- Y1
          X2 --- Y3((y3))
      title: Bipartite graph (X, Y)
    caption: Every edge crosses between left group X and right group Y with zero internal edges.
- id: discrete-mathematics/graphs-trees-and-automata/term/spanning-tree
  term: spanning tree
  pronunciation: SPAN-ing tree
  plain: A subgraph of a connected graph G that is a tree containing every single vertex of G using exactly |V| − 1 edges.
  like: Keeping a cycle-free set of cables that connects every office without redundant loops (picking the cheapest such set gives a minimum spanning tree).
  example: Any 5-vertex connected graph has spanning trees with exactly 4 edges.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          R((A)) --- B((B))
          R --- C((C))
          B --- D((D))
          C --- E((E))
      title: "5-vertex spanning tree (4 edges)"
    caption: Connecting all 5 vertices without cycles requires exactly 5 − 1 = 4 edges.
- id: discrete-mathematics/graphs-trees-and-automata/term/planar-graph
  term: planar graph
  pronunciation: PLAY-ner graf
  plain: A graph that can be drawn in the plane so no two edges cross except at shared endpoints.
  like: A single-layer printed circuit board where copper traces never intersect.
  example: K₅ has 5 vertices and 10 edges, violating E ≤ 3V − 6 (10 > 9); K_{3,3} has 6 vertices, 9 edges, and no triangles, violating E ≤ 2V − 4 (9 > 8). Neither can be drawn in the plane without edge crossings.
  visual:
    kind: value_rows
    params:
      headings:
      - Graph
      - V, E
      - Planar?
      rows:
      - - K₄
        - "4, 6"
        - Yes (F = 4)
      - - K₅
        - "5, 10"
        - No (10 > 9)
      - - K₃,₃
        - "6, 9"
        - No (9 > 8)
      focus:
      - 2
      - 3
    caption: For simple planar graphs with V ≥ 3, Euler's edge bounds E ≤ 3V − 6 and E ≤ 2V − 4 (triangle-free) rule out planar drawings for K₅ and K_{3,3}.
- id: discrete-mathematics/graphs-trees-and-automata/term/chromatic-number
  term: chromatic number
  pronunciation: kroh-MAT-ik NUM-ber
  plain: The minimum number of colors chi(G) needed to color every vertex of G so no two adjacent vertices share the same color.
  like: The fewest exam time slots needed so no student has two exams scheduled simultaneously.
  example: chi(C₅) = 3 for a 5-cycle; chi(Kₙ) = n for an n-vertex complete graph.
  visual:
    kind: fntable
    params:
      in: Graph
      out: chi(G)
      x:
      - Tree (V ≥ 2)
      - C₄
      - C₅
      - K₄
      - K₅
      "y":
      - 2
      - 2
      - 3
      - 4
      - 5
      eval:
      - C₅
    caption: A one-vertex tree has chromatic number 1; every bipartite graph with at least one edge (such as trees with V ≥ 2 or even cycles) needs 2 colors, odd cycles need 3, and complete graphs Kₙ need n.
- id: discrete-mathematics/graphs-trees-and-automata/term/deterministic-finite-automaton
  term: deterministic finite automaton (DFA)
  pronunciation: dih-ter-muh-NIS-tik FY-nyt aw-TOM-uh-ton
  plain: A finite-state machine with a fixed start state, accepting states, and exactly one outgoing transition per symbol from every state.
  like: A vending machine moving cleanly from one total-inserted state to the next as each coin drops in.
  example: A 2-state DFA tracks whether the count of 1s seen so far is even (accept) or odd (reject).
  visual:
    kind: mermaid
    params:
      source: |-
        stateDiagram-v2
          state "Even (acc)" as Even
          [*] --> Even
          Even --> Even : 0
          Even --> Odd : 1
          Odd --> Odd : 0
          Odd --> Even : 1
      title: Two-state parity DFA with self-loops on input 0
    caption: Reading 1 toggles between Even and Odd while 0 loops in place at both states; Even is marked accepting directly so halting in Even accepts strings with evenly many 1s.
```
