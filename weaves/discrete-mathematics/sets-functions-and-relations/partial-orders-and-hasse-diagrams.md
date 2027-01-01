---
id: "45f3250e-607a-5658-b9b2-baeb0b5adda9"
slug: partial-orders-and-hasse-diagrams
title: Partial orders and Hasse diagrams
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Partial orders and Hasse diagrams

## In plain words

Getting dressed or compiling software modules imposes a prerequisite order where some steps must come first while independent steps can run in either order. A **partial order** on a set A denotes a **reflexive**, **antisymmetric**, and **transitive** binary relation ≤, and the pair (A, ≤) forms a **partially ordered set (poset)** where some pairs may be incomparable, like 2 and 3 under divisibility (where a ∣ b means b = ak for some integer k). A **Hasse diagram** draws a finite poset upward without self-loops or transitive edges, and **topological sorting** extends any finite poset or directed acyclic graph (DAG) into a valid linear sequence.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart BT
      D1[1] --> D2[2]
      D1 --> D3[3]
      D2 --> D4[4]
      D2 --> D6[6]
      D3 --> D6
      D4 --> D12[12]
      D6 --> D12
  title: 'Hasse diagram: divisors of 12'
caption: In ({1, 2, 3, 4, 6, 12}, ∣), 1 is least, 12 is greatest, and 4 and 6 are incomparable.
```

![Hasse diagram: divisors of 12. 1 leads to 2 and 3. 2 leads to 4 and 6. 3 leads to 6. 4 leads to 12. 6 leads to 12.](./assets/diagrams/partial-orders-and-hasse-diagrams-picture-1.svg)

## Why it works

Software build graphs, package managers, and spreadsheet recalculation engines use partial orders to maximize parallelism: incomparable tasks whose prerequisites are complete can run concurrently on separate workers, while Hasse diagrams strip away redundant edges and topological sort produces a linear schedule whenever tasks must execute one at a time.

## The rule

A relation ≤ on a set A is a partial order (making (A, ≤) a poset) when, for all a, b, c ∈ A: a ≤ a (reflexive), a ≤ b ∧ b ≤ a → a = b (antisymmetric), and a ≤ b ∧ b ≤ c → a ≤ c (transitive). Write a < b for the strict order meaning a ≤ b and a ≠ b; a Hasse diagram displays only covering relations, drawing an upward edge from a to b exactly when a < b and no intermediate element c satisfies a < c < b.

## How to do it

1. Verify reflexivity, antisymmetry, and transitivity for the relation ≤, then form the strict order a < b from the rule (for example, proper divisibility a ∣ b with a ≠ b, or proper subset inclusion A ⊂ B).
2. Test whether every pair is comparable: if yes, the poset is a total order (chain); if at least one pair is incomparable, the poset is not totally ordered.
3. Build the Hasse diagram from bottom to top: place minimal elements on the lowest level, and draw upward edges only for the cover pairs defined in the rule.
4. Read extrema from the Hasse diagram by checking cover edges rather than row height (an isolated element on the bottom row is both minimal and maximal): minimal elements have no downward cover edges, maximal elements have no upward cover edges, and a least or greatest element lies below or above every other node.
5. Produce a topological sort of a finite poset by forming the directed graph of strict prerequisites (reflexive loops excluded), repeatedly picking a remaining vertex of in-degree 0 (no incoming prerequisite edge), appending it to the output, and removing it along with its outgoing edges.

## Table

```quarry-table
head:
- Poset term
- Definition
- Unique?
rows:
- - Minimal element m
  - No element x satisfies x < m
  - No (can have several)
- - Least element g
  - g ≤ x for every x ∈ A
  - Yes (at most one)
- - Maximal element M
  - No element x satisfies M < x
  - No (can have several)
- - Greatest element G
  - x ≤ G for every x ∈ A
  - Yes (at most one)
- - Total order (chain)
  - Every pair x, y satisfies x ≤ y or y ≤ x (finite nonempty chain draws as a single vertical path)
  - Not applicable (property of the poset)
```

## Worked example

```quarry-example
id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/example
title: Analyzing the divisibility poset on {2, 3, 4, 6, 8, 12}
q: Consider the poset A = {2, 3, 4, 6, 8, 12} ordered by divisibility (a ∣ b). List its covering edges, minimal/maximal elements, and one valid topological sort.
steps:
- do: 'Find direct covering edges (no intermediate divisor in A): 2 → 4, 2 → 6, 3 → 6, 4 → 8, 4 → 12, and 6 → 12.'
  because: Omit transitive shortcuts 2 → 8 (via 4), 2 → 12 (via 4 or 6), and 3 → 12 (via 6).
- do: 'Identify minimal elements (no divisors below in A): 2 and 3. Since two exist, there is no least element.'
  because: Neither 2 nor 3 has a distinct divisor in A, whereas every other element of A does (2 ∣ 4, 2 ∣ 6, 4 ∣ 8, 6 ∣ 12); because two minimal elements exist, neither divides the other and no least element exists.
- do: 'Identify maximal elements (no multiples above in A): 8 and 12. Since two exist, there is no greatest element.'
  because: Neither 8 nor 12 has a distinct multiple in A, whereas every other element of A does (2 ∣ 4, 3 ∣ 6, 4 ∣ 8, 6 ∣ 12); because two maximal elements exist, neither divides the other and no greatest element exists.
- do: 'Peel minimal elements one by one for a topological sort: pick 2, then 3, then 4, then 6, then 8, then 12 → (2, 3, 4, 6, 8, 12).'
  because: Whenever a ∣ b and a ≠ b in A, a appears strictly before b in this sequence.
a: 'Covering edges: 2 → 4, 2 → 6, 3 → 6, 4 → 8, 4 → 12, 6 → 12; minimals: 2, 3 (no least); maximals: 8, 12 (no greatest); one topological sort: 2, 3, 4, 6, 8, 12.'
check: All 9 strict divisibility pairs in A are (2, 4), (2, 6), (2, 8), (2, 12), (3, 6), (3, 12), (4, 8), (4, 12), and (6, 12); omitting only the three with an intermediate divisor in A (4 between 2 and 8, 4 or 6 between 2 and 12, and 6 between 3 and 12) leaves the exact 6 covers 2→4, 2→6, 3→6, 4→8, 4→12, 6→12. From these covers, exactly 2 and 3 have no lower cover (minimals), exactly 8 and 12 have no upper cover (maximals), and every cover runs left to right in (2, 3, 4, 6, 8, 12).
```

## The trap

Drawing transitive shortcut edges (such as 1 → 12 or 2 → 12) in a Hasse diagram, or calling a minimal element 'the least element' when another incomparable minimal element exists.

## Other ways to see it

```quarry-ways
- label: As topological sorting of a DAG
  text: Every finite poset corresponds to a directed acyclic graph (DAG). Repeatedly outputting a task with zero unfinished prerequisites yields a valid linear schedule, and multiple valid schedules exist whenever two tasks are incomparable.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          T1[Task 1] --> T2[Task 2]
          T2 --> T3[Task 3]
          T3 --> T4[Task 4]
          T2 --> T5[Task 5]
      title: Task dependency DAG for topological sort
    caption: Because Task 3 and Task 5 are incomparable, both (T1, T2, T3, T4, T5) and (T1, T2, T5, T3, T4) are valid topological orders.
- label: As minimal versus least elements
  text: 'On {{a}, {b}, {a, b}} ordered by ⊆, both {a} and {b} are minimal (neither has another member strictly below it) and there is no least element; adding ∅ creates a unique least element. Infinite posets behave differently still: (ℤ, ≤) is totally ordered yet has zero minimal elements (every integer k has k − 1 < k below it), illustrating why finiteness matters when guaranteeing minimal elements.'
```

## Ways to say and write it

```quarry-forms
words: Partial orders arrange elements into an acyclic hierarchy where incomparable pairs coexist and every dependency respects transitivity.
sentence: Every finite nonempty poset has at least one minimal element, which guarantees that topological sorting always succeeds.
math:
- 'Poset: reflexive + antisymmetric + transitive'
- 'Hasse diagram: upward cover edges only (no self-loops or transitive shortcuts)'
analogy: 'A recipe prep sheet is a partial order: chopping onions must come before sautéing them, while preheating the oven and chopping carrots can happen in either order.'
```

## Strategy

```quarry-strategy
title: Drawing a Hasse diagram and reading its extrema
steps:
- List all minimal elements and place them along the bottom row.
- Place every remaining element strictly above all of its strict predecessors before drawing cover edges (elements covering minimal elements can still be comparable to one another).
- Repeat upward until all elements are placed; double-check that every transitive shortcut (like 1 → 6 via 2) is omitted.
- Verify the finished Hasse diagram by checking that every drawn upward edge a → b satisfies a < b in the original order, every strict pair a < b has an upward path of one or more cover edges, no drawn edge can be bypassed by a longer upward path, any claimed least element reaches every other vertex by an upward path, and any claimed greatest element is reachable from every other vertex by an upward path.
flow:
- ask: Is there exactly one minimal element in a finite nonempty poset?
  "yes": In a finite nonempty poset, descending along strict predecessors from any element cannot continue forever and must reach some minimal element; when only one minimal element exists, every element lies above it, making it the least element.
  "no": A finite nonempty poset with more than one minimal element has no least element, because no minimal element can lie below another distinct minimal element.
```

## Common mistakes

```quarry-counter
- wrong: In {2, 3, 4, 6} under divisibility, 2 is the least element because 2 < 3 < 4 < 6.
  why: The poset order here is divisibility (∣), not numeric ≤. Because 2 does not divide 3, 2 is only minimal, not least.
  right: Always test extrema using the poset's own partial order ≤ (here divisibility ∣), never the default numeric order.
```

## Tips

- In a Hasse diagram, x ≤ y holds iff there is a purely upward path of zero or more edges from x to y.
- Remember: a finite directed graph has a topological sort iff it has no directed cycles (it is a finite DAG); an infinite acyclic graph such as ... → 2 → 1 → 0 can lack a first element.

## Reminders

```quarry-remind
- skill: Relations and equivalence classes
  text: Partial orders replace symmetry with antisymmetry while keeping reflexivity and transitivity.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/ladder/divisibility-on-integers-vs-naturals
  title: Why divisibility fails antisymmetry on ℤ
  q: Explain why divisibility (∣) is a partial order on positive integers ℤ⁺, yet not a partial order on all integers ℤ.
  steps:
  - do: 'Verify reflexivity and transitivity on ℤ⁺: for any a ∈ ℤ⁺, a = a · 1 so a ∣ a (reflexive); if a ∣ b and b ∣ c, then b = ak and c = bℓ for positive integers k, ℓ, giving c = a(kℓ) with kℓ ∈ ℤ⁺, so a ∣ c (transitive).'
    because: Every positive integer divides itself via multiplier 1, and positive integer multipliers compose under multiplication.
  - do: 'Verify antisymmetry on ℤ⁺: if a ∣ b and b ∣ a with a, b ∈ ℤ⁺, then b = ak and a = bℓ for k, ℓ ∈ ℤ⁺, so a = a(kℓ) and kℓ = 1, forcing k = ℓ = 1 and a = b.'
    because: The only positive integer factor pair of 1 is 1 · 1.
  - do: 'Test ℤ with a = 3 and b = −3: 3 ∣ (−3) since −3 = 3(−1), and (−3) ∣ 3 since 3 = (−3)(−1), yet 3 ≠ −3.'
    because: Opposite signs break antisymmetry on ℤ.
  a: On ℤ⁺, divisibility is reflexive (a = a · 1), antisymmetric (mutual positive multipliers give kℓ = 1, so k = ℓ = 1 and a = b), and transitive (b = ak, c = bℓ ⇒ c = a(kℓ)), making it a partial order; on ℤ, 3 ∣ (−3) and (−3) ∣ 3 with 3 ≠ −3 violates antisymmetry.
  check: 'Verify all three axioms: on ℤ⁺, a = a · 1 confirms reflexivity and b = ak, c = bℓ ⇒ c = a(kℓ) confirms transitivity; for antisymmetry, mutual divisibility of nonzero integers gives |a| ≤ |b| and |b| ≤ |a|, forcing |a| = |b| and b = ±a, where positivity on ℤ⁺ forces b = a while ℤ allows opposite signs (3 and −3).'
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/ladder/subset-poset-incomparable-pairs
  title: Reading extrema in a subset poset
  q: In the poset of all nonempty proper subsets of {a, b, c} ordered by subset inclusion, find all minimal and maximal elements.
  steps:
  - do: 'List the elements: {a}, {b}, {c} (size 1) and {a, b}, {a, c}, {b, c} (size 2), since ∅ and {a, b, c} are excluded.'
    because: Proper nonempty subsets have size 1 or 2.
  - do: 'Minimal elements: {a}, {b}, {c} (no smaller set in the poset). Maximal elements: {a, b}, {a, c}, {b, c} (no larger set in the poset).'
    because: Each singleton has no allowed proper subset and lies inside a two-element member (so only {a}, {b}, {c} are minimal), while each two-element subset contains a singleton and has no allowed proper superset (so only {a, b}, {a, c}, {b, c} are maximal); having multiple extrema rules out least and greatest elements.
  a: 'Minimals: {a}, {b}, {c}; Maximals: {a, b}, {a, c}, {b, c}; neither least nor greatest exists.'
  check: 'Hasse cover check: the six covering edges are {a} → {a, b}, {a} → {a, c}, {b} → {a, b}, {b} → {b, c}, {c} → {a, c}, and {c} → {b, c}. Each singleton has 0 incoming and 2 outgoing covers (minimals only), while each size-2 subset has 2 incoming and 0 outgoing covers (maximals only), independently verifying both lists of extrema.'
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/ladder/counting-topological-sorts
  title: Finding all topological sorts of a diamond poset
  q: How many valid topological sorts exist for the subset poset P({a, b}) = {∅, {a}, {b}, {a, b}}?
  steps:
  - do: The least element ∅ must come first, and the greatest element {a, b} must come last.
    because: ∅ sits below every other set and {a, b} sits above every other set.
  - do: 'The middle two elements {a} and {b} are incomparable, so they may appear in either order: (∅, {a}, {b}, {a, b}) or (∅, {b}, {a}, {a, b}).'
    because: No ordering constraint restricts {a} relative to {b}.
  a: "2 valid topological sorts."
  check: Every valid order must place ∅ first (since ∅ ⊂ x for all other x) and {a, b} last (since x ⊂ {a, b} for all other x), leaving only the two permutations of {a} and {b} in the middle; both respect every strict inclusion, confirming there are exactly 2 topological sorts.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/flash/three-properties-poset
  q: What three properties define a partial order?
  a: Reflexive, antisymmetric, and transitive.
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/flash/what-hasse-omits
  q: Which two kinds of edges are omitted when turning a poset's digraph into a Hasse diagram?
  a: All reflexive self-loops (a → a) and all transitive shortcut edges (a → c when a < b < c).
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/flash/minimal-vs-least
  q: What is the difference between a minimal element and a least element of a poset?
  a: Nothing lies strictly below a minimal element (several may exist); a least element lies below every element of the poset (at most one exists).
- id: discrete-mathematics/sets-functions-and-relations/partial-orders-and-hasse-diagrams/flash/partial-order
  q: Which partial-order property fails for strict inequality (<) on ℤ, and which fails for divisibility (a ∣ b defined as b = ak for some k ∈ ℤ, including 0 ∣ 0) on ℤ?
  a: Strict inequality (<) fails reflexivity (a < a is false), whereas under b = ak for some k ∈ ℤ (so 0 = 0 · 1 gives 0 ∣ 0), divisibility on ℤ is reflexive and transitive and fails only antisymmetry (3 ∣ −3 and −3 ∣ 3 with 3 ≠ −3).
```
