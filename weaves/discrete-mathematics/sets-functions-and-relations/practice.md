---
id: "4e5b1a10-67cc-55f4-8c7c-52a1a7ac8c87"
slug: practice
title: 'Sets, functions, and relations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/sets-functions-and-relations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Sets, functions, and relations: practice

## Worked examples

```quarry-examples
- id: discrete-mathematics/sets-functions-and-relations/example/proving-set-distributive-identity
  title: Proving set intersection distributes over union
  q: Prove A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) by element chasing.
  steps:
  - do: For any element x, x ∈ A ∩ (B ∪ C) ⇔ (x ∈ A) ∧ (x ∈ B ∨ x ∈ C).
    because: Unpack intersection as ∧ and union as ∨.
  - do: By propositional distributivity, (x ∈ A) ∧ (x ∈ B ∨ x ∈ C) ⇔ ((x ∈ A) ∧ (x ∈ B)) ∨ ((x ∈ A) ∧ (x ∈ C)).
    because: AND distributes over OR.
  - do: 'Convert each conjunction into an intersection, ((x ∈ A) ∧ (x ∈ B)) ∨ ((x ∈ A) ∧ (x ∈ C)) ⇔ (x ∈ A ∩ B) ∨ (x ∈ A ∩ C), then repack the outer disjunction as a union: ⇔ x ∈ (A ∩ B) ∪ (A ∩ C).'
    because: Applying the definitions of intersection and union as exact ⇔ equivalences proves both inclusions at once.
  a: A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C)
  check: 'Membership-table check across all 8 combinations of (x ∈ A, x ∈ B, x ∈ C): the four rows with x ∉ A evaluate to False on both sides; among the four rows with x ∈ A, (T, F, F) evaluates to False on both sides, while (T, T, T), (T, T, F), and (T, F, T) evaluate to True on both sides, matching on all 8 rows.'
- id: discrete-mathematics/sets-functions-and-relations/example/cantor-theorem-power-set
  title: Why no surjection maps A onto P(A)
  q: 'Outline Cantor''s proof that for any set A, no function f : A → P(A) can be surjective.'
  steps:
  - do: 'Suppose f : A → P(A) is any function. Define the diagonal subset D = {x ∈ A : x ∉ f(x)}, which is a subset of A and hence an element of P(A).'
    because: D collects every element left out of its own assigned subset.
  - do: Suppose for contradiction that some a ∈ A satisfies f(a) = D. Ask whether a ∈ D.
    because: By the law of excluded middle, either a ∈ D or a ∉ D.
  - do: 'If a ∈ D then by definition of D, a ∉ f(a) = D (contradiction). If a ∉ D then a ∉ f(a), so a ∈ D (contradiction). Thus D has no preimage and f is not surjective. Meanwhile, g : A → P(A) defined by g(x) = {x} is injective, giving |A| ≤ |P(A)|.'
    because: The injection x ↦ {x} establishes |A| ≤ |P(A)|, and the nonexistence of a surjection A → P(A) rules out a bijection, proving the strict inequality |A| < |P(A)|.
  a: No surjection A → P(A) exists; together with the injection x ↦ {x}, this proves |A| < |P(A)| for every set A.
  check: 'For any function f : A → P(A) and every x ∈ A, the definition of D = {t ∈ A : t ∉ f(t)} ensures that x ∈ D iff x ∉ f(x), so exactly one of D and f(x) contains x; hence D ≠ f(x) for every x ∈ A, confirming D is absent from the image of f (while x ↦ {x} injects A into P(A)).'
- id: discrete-mathematics/sets-functions-and-relations/example/build-dependency-topological-sort
  title: Scheduling software modules by topological sort
  q: 'Modules have prerequisites: A before B and C; B before D; C before D and E. Find a valid build order and identify which modules can compile in parallel.'
  steps:
  - do: Only A has zero prerequisites (minimal element), so A must build first.
    because: Every other module depends directly or transitively on A.
  - do: Removing A frees both B and C (incomparable), so B and C can compile in parallel.
    because: Neither B nor C depends on the other.
  - do: After C finishes, E becomes ready even if B is still pending (so {B, E} can compile in parallel). Once both B and C finish, D and E are incomparable and can compile in parallel, giving a valid build order A, B, C, D, E.
    because: Every prerequisite arrow points forward in A, B, C, D, E, and the three incomparable pairs are {B, C}, {B, E}, and {D, E}.
  a: 'Valid build order: A, B, C, D, E; possible parallel pairs: {B, C}, {B, E}, and {D, E}.'
  check: All five constraints (A < B, A < C, B < D, C < D, C < E) move forward in A, B, C, D, E; none of {B, C}, {B, E}, or {D, E} has a dependency path in either direction, while every other pair is ordered.
```

## Traps

```quarry-traps
- Confusing ∈ (member of) with subset inclusion, especially on nested sets like {∅} or P(A).
- Claiming |P(∅)| = 0 instead of 2⁰ = 1.
- Declaring a function surjective without checking that the solved preimage x actually lives in the domain A.
- Assuming ℚ is uncountable because rational numbers lie densely on the number line.
- Treating symmetric and antisymmetric as logical opposites (equality satisfies both).
- Leaving transitive shortcut edges inside a Hasse diagram or confusing minimal with least.
```

## Quick checks

```quarry-quick
- id: discrete-mathematics/sets-functions-and-relations/quick/size-of-power-set-4
  q: If a finite set A has |P(A)| = 16 subsets and B = {0, 1}, what is |A × B|?
  a: Since 2^{|A|} = 16 gives |A| = 4 and B = {0, 1} has |B| = 2 distinct elements, |A × B| = 4 · 2 = 8 ordered pairs.
- id: discrete-mathematics/sets-functions-and-relations/quick/set-difference-example
  q: For A = {1, 2, 3, 4} and B = {3, 4, 5}, compute A ∖ B and B ∖ A.
  a: A ∖ B = {1, 2} and B ∖ A = {5}.
- id: discrete-mathematics/sets-functions-and-relations/quick/check-injective-x-squared-on-n
  q: 'Is f : ℕ → ℕ defined by f(n) = n² injective? Is it surjective?'
  a: Injective (since inputs n, m ∈ ℕ are nonnegative, n² = m² implies n = m), not surjective (2 has no natural square root).
- id: discrete-mathematics/sets-functions-and-relations/quick/cardinality-of-even-integers
  q: Does the set of even integers 2ℤ have the same cardinality as ℤ?
  a: 'Yes, via the bijection f : ℤ → 2ℤ given by f(n) = 2n.'
- id: discrete-mathematics/sets-functions-and-relations/quick/classes-modulo-5
  q: How many equivalence classes does congruence modulo 5 create on ℤ?
  a: "5 classes: [0], [1], [2], [3], and [4]."
- id: discrete-mathematics/sets-functions-and-relations/quick/matrix-diagonal-property
  q: Which relation property corresponds to having all 1s along the main diagonal of a relation's 0/1 matrix?
  a: Reflexivity.
- id: discrete-mathematics/sets-functions-and-relations/quick/hasse-edges-divisors-of-6
  q: List the covering edges in the Hasse diagram of ({1, 2, 3, 6}, ∣).
  a: "1 → 2, 1 → 3, 2 → 6, and 3 → 6 (omitting 1 → 6)."
- id: discrete-mathematics/sets-functions-and-relations/quick/when-dag-has-topological-sort
  q: Why can a directed graph with a cycle 1 → 2 → 3 → 1 never have a topological sort?
  a: Any linear order would require 1 before 2, 2 before 3, and 3 before 1 simultaneously, which is impossible.
```
