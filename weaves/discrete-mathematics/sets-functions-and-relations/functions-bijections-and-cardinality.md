---
id: "405bcd6b-0167-5246-aa97-6e1b7405fa04"
slug: functions-bijections-and-cardinality
title: Functions, bijections, and infinity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Functions, bijections, and infinity

## In plain words

Assigning stadium seats to ticket holders illustrates three mapping benchmarks: a function f : A → B is **injective** (one-to-one) when distinct inputs produce distinct outputs (no two guests share a seat), **surjective** (onto) when every b ∈ B is hit (no seat stays empty), and **bijective** when both hold. Two sets share the same **cardinality** when a bijection pairs them, revealing that ℕ, ℤ, and ℚ are **countably infinite**, while Cantor's diagonal argument proves ℝ is **uncountable**.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      R1[r1: 0.5 1 4 ...] --> D["d_n = 7 if digit = 3, else 3"]
      R2[r2: 0.2 3 8 ...] --> D
      R3[r3: 0.7 0 6 ...] --> D
      D ==> NEW(("d = 0.373... misses every row"))
  title: Cantor diagonal construction
caption: Setting dₙ = 7 when the n-th digit of row n is 3 and dₙ = 3 otherwise (here yielding d = 0.373... ∈ (0, 1)) avoids 0 and 9, preventing equivalent decimal expansions and guaranteeing a real number absent from every row.
```

![Cantor diagonal construction. r1: 0.5 1 4 ... leads to d_n = 7 if digit = 3, else 3. d_n = 7 if digit = 3, else 3 leads to d = 0.373... misses every row (a heavy line). r2: 0.2 3 8 ... leads to d_n = 7 if digit = 3, else 3. r3: 0.7 0 6 ... leads to d_n = 7 if digit = 3, else 3. d = 0.373... misses every row has round ends.](./assets/diagrams/functions-bijections-and-cardinality-picture-1.svg)

## Why it works

Bijections are the ruler of discrete mathematics: in combinatorics, pairing a hard-to-count set bijectively with a familiar set solves the count directly; in computer science, Cantor's diagonalization explains why there are strictly more problems (functions ℕ → {0, 1}) than programs (countable finite strings), proving uncomputable problems exist.

## The rule

To prove f is injective, assume f(x₁) = f(x₂) and deduce x₁ = x₂. To prove f is surjective, fix any y ∈ B and exhibit x ∈ A with f(x) = y. A set A is countable iff there is an injection A → ℕ. Cardinalities compare by writing |A| ≤ |B| when an injection A → B exists and |A| < |B| when an injection exists but no bijection does; Cantor's theorem shows |A| < |P(A)| for every set A.

## How to do it

1. To test for a collision (disproving injectivity), scan f for symmetries or many-to-one steps (such as even powers where f(−1) = f(1), absolute values, or remainders) and exhibit two distinct inputs x₁ ≠ x₂ in A with f(x₁) = f(x₂); otherwise prove injectivity using the algebraic test in the rule.
2. Check surjectivity by fixing an arbitrary y ∈ B, solving f(x) = y for x, and confirming that x actually lies inside the domain A.
3. Verify a bijection by proving both injectivity and surjectivity, or by constructing an explicit two-sided inverse g : B → A with g(f(x)) = x and f(g(y)) = y.
4. Prove a set is countably infinite by displaying a bijection with ℕ: for ℚ, list positive integer pairs (p, q) in order of increasing sum s = p + q (s = 2, 3, 4, ...), breaking ties within each sum block by increasing numerator p, and keep only pairs whose greatest common divisor satisfies gcd(p, q) = 1 (because every positive rational has a unique lowest-terms fraction with positive numerator and denominator sharing no common factor above 1); then place 0 first and interleave each positive reduced fraction with its negative.
5. Prove uncountability of ℝ by Cantor diagonalization: assume every real in (0, 1) is listed as r₁, r₂, ..., then construct d = 0.d₁d₂... ∈ (0, 1) by setting dₙ = 7 when the n-th decimal digit of rₙ is 3, and dₙ = 3 otherwise. Because the only real numbers with two distinct decimal expansions are terminating decimals and their repeating-9 equivalents (like 0.5000... = 0.4999...), avoiding 0 and 9 guarantees d ∈ (0, 1) has a unique decimal expansion and cannot equal any listed rₙ.

## Table

```quarry-table
head:
- Property / Set
- Formal test or cardinality
- Example
rows:
- - Injective (one-to-one)
  - f(x₁) = f(x₂) ⇒ x₁ = x₂
  - 'f : ℤ → ℤ, f(n) = 2n (injective, not onto)'
- - Surjective (onto)
  - ∀y ∈ B, some x ∈ A has f(x) = y
  - 'f : ℝ → [0, ∞), f(x) = x² (onto, not 1-to-1)'
- - Bijective
  - Both injective and surjective
  - 'f : ℝ → ℝ, f(x) = 3x − 1 (invertible)'
- - Countably infinite
  - Bijection with ℕ
  - ℕ, ℤ, ℚ, finite binary strings {0, 1}*
- - Uncountable
  - Strictly larger than ℕ
  - ℝ, interval (0, 1), P(ℕ)
```

## Worked example

```quarry-example
id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/example
title: Testing injectivity and surjectivity on ℤ vs ℝ
q: 'For f(x) = 2x + 1, prove that f : ℝ → ℝ is a bijection, while g : ℤ → ℤ with g(n) = 2n + 1 is injective but not surjective.'
steps:
- do: 'Injectivity (holds for both ℝ and ℤ): assume 2x₁ + 1 = 2x₂ + 1. Subtract 1 to get 2x₁ = 2x₂, then divide by 2 to get x₁ = x₂.'
  because: Subtracting 1 from both sides and dividing by the nonzero factor 2 preserve equality over both ℝ and ℤ.
- do: 'Surjectivity on ℝ: fix any y ∈ ℝ and set x = [[y − 1|2]] ∈ ℝ. Then f(x) = 2([[y − 1|2]]) + 1 = y.'
  because: Dividing by 2 stays inside ℝ, so every real y has a preimage.
- do: 'Non-surjectivity on ℤ: pick y = 4 ∈ ℤ. Solving 2n + 1 = 4 gives n = [[3|2]] ∉ ℤ, so no integer n maps to 4.'
  because: "2n + 1 is always odd, so g misses every even integer in codomain ℤ."
a: 'f : ℝ → ℝ is bijective; g : ℤ → ℤ is injective but not surjective.'
check: 'For f : ℝ → ℝ, f⁻¹(y) = [[y − 1|2]] satisfies both f⁻¹(f(x)) = [[(2x + 1) − 1|2]] = x and f(f⁻¹(y)) = 2([[y − 1|2]]) + 1 = y; for g : ℤ → ℤ, the map y ↦ [[y − 1|2]] on the image of g sends each output back to its unique integer input (verifying injectivity), while solving g(n) = 4 gives real solution [[3|2]] ∉ ℤ, confirming 4 has no integer preimage.'
```

## The trap

Forgetting to verify that a candidate preimage x actually lives inside the domain A during a surjectivity proof, or claiming ℚ is uncountable merely because fractions sit densely between integers.

## Other ways to see it

```quarry-ways
- label: As a function-graph horizontal line check
  text: 'On a graph of f : ℝ → ℝ, injectivity matches the horizontal line test: f(x) = x² fails because horizontal lines above 0 cross twice, whereas f(x) = x³ crosses every horizontal line once and is bijective.'
  visual:
    kind: graph
    params:
      fn: square
      compare:
        fn: cube
      xr:
      - -2.5
      - 2.5
      yr:
      - -3
      - 4
      hlines:
      - 1
      points:
      - - -1
        - 1
        - (-1, 1)
      - - 1
        - 1
        - (1, 1)
    caption: The horizontal line y = 1 crosses y = x² (solid) twice at (−1, 1) and (1, 1), failing injectivity on ℝ, whereas it crosses y = x³ (dashed) once at (1, 1).
- label: As finite-set equal-size shortcuts
  text: 'When A and B are finite sets of equal size (|A| = |B|), injectivity and surjectivity become equivalent: any injective function is automatically surjective, and any surjective function is automatically injective. On infinite sets this equivalence breaks: f(n) = 2n on ℕ is injective yet misses every odd number.'
```

## Ways to say and write it

```quarry-forms
words: Injections never collide, surjections never miss a target, and bijections pair sets element for element, even across infinity.
sentence: Cantor diagonalization proves no list indexed by ℕ can ever capture all real numbers or all subsets of ℕ.
math:
- f injective ⇔ ∀x₁, x₂ (f(x₁) = f(x₂) → x₁ = x₂)
- '|ℕ| = |ℤ| = |ℚ| < |ℝ|, and |A| < |P(A)| for every set A'
analogy: Diagonalization is like choosing your n-th answer opposite to student n's n-th answer so your sheet cannot match anyone's sheet in the room.
```

## Strategy

```quarry-strategy
title: Diagnosing bijectivity and spotting failures early
steps:
- Inspect the declared domain A and codomain B first for structural obstructions (such as even powers on ℝ or division on ℤ).
- 'When a property looks false, exhibit a concrete counterexample: two distinct inputs in A sharing one output (breaking injectivity), or one codomain element y ∈ B with no preimage in A (breaking surjectivity).'
- 'When both properties look plausible, solve y = f(x) for x in terms of y to propose a candidate inverse g : B → A.'
- Verify both compositions g(f(x)) = x for all x ∈ A and f(g(y)) = y for all y ∈ B to certify bijectivity and the inverse formula together.
flow:
- ask: When solving y = f(x) for x, does every y ∈ B have at least one solution inside domain A (for instance, an integer when A = ℤ)?
  "yes": Substitute your in-domain formula x back into f(x) to verify f(x) = y, completing the surjectivity proof.
  "no": Pick a value y ∈ B and show that no solution of f(x) = y lies inside A (ruling out every in-domain candidate, not merely one out-of-domain root); that y proves f is not surjective.
```

## Common mistakes

```quarry-counter
- wrong: There are infinitely many fractions between 0 and 1, so ℚ must be uncountable like ℝ.
  why: 'Density and countability are separate properties: density means another fraction lies between any two distinct fractions, whereas countability asks whether all elements can be listed in a bijection with ℕ (and the listing order need not match numeric < order).'
  right: ℚ is countably infinite (|ℚ| = |ℕ|), whereas ℝ is uncountable.
```

## Tips

- To classify countability quickly, check whether a set injects into ℕ or finite tuples of integers (any subset of a countable set is countable), whereas any set containing an uncountable subset such as (0, 1) is uncountable.
- When testing a candidate inverse g : B → A, verify both compositions g(f(x)) = x on A and f(g(y)) = y on B: checking only one direction can pass for a non-bijection.

## Reminders

```quarry-remind
- skill: Sets, operations, and power sets
  text: Every finite set A has |P(A)| = 2^{|A|} > |A|, which motivates Cantor's general theorem |A| < |P(A)| proved later in this unit's worked examples.
- skill: Contrapositive and contradiction
  text: 'Cantor''s diagonal proof is a proof by contradiction: assume a bijection with ℕ exists and construct a missing element.'
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/ladder/bijection-between-n-and-z
  title: Bijection proving ℤ is countable
  q: 'Define a bijection f : ℕ → ℤ (with ℕ = {0, 1, 2, ...}) and compute f(0), f(1), f(2), f(3), f(4).'
  steps:
  - do: 'Send even indices to nonnegative integers and odd indices to negative integers: f(n) = [[n|2]] if n is even, and f(n) = −[[n + 1|2]] if n is odd.'
    because: Interleaving the two halves lists every integer without skipping any.
  - do: 'Evaluate the first five values: f(0) = 0, f(1) = −1, f(2) = 1, f(3) = −2, f(4) = 2.'
    because: Every integer m ≥ 0 appears uniquely at 2m, and every m < 0 appears uniquely at −2m − 1.
  a: f(n) = [[n|2]] (even n), −[[n + 1|2]] (odd n); outputs 0, −1, 1, −2, 2.
  check: 'Define g : ℤ → ℕ by g(m) = 2m (m ≥ 0) and g(m) = −2m − 1 (m < 0). For m ≥ 0, f(g(m)) = f(2m) = [[2m|2]] = m; for m < 0, −2m − 1 is odd and nonnegative, giving f(g(m)) = −[[(−2m − 1) + 1|2]] = m. Conversely, for even n = 2k, g(f(2k)) = g(k) = 2k = n, and for odd n = 2k + 1, g(f(2k + 1)) = g(−(k + 1)) = −2(−k − 1) − 1 = 2k + 1 = n.'
- id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/ladder/cantor-diagonal-binary-strings
  title: Cantor diagonalization on infinite bit strings
  q: 'Given the first four rows of a supposed list of all infinite binary sequences: s₁ = 0101..., s₂ = 1110..., s₃ = 0011..., s₄ = 1000..., construct the first four bits of the diagonal sequence d not in the list.'
  steps:
  - do: 'Read the n-th bit of row n: bit 1 of s₁ is 0, bit 2 of s₂ is 1, bit 3 of s₃ is 1, bit 4 of s₄ is 0.'
    because: The diagonal extracts one coordinate per listed sequence.
  - do: 'Flip each diagonal bit (0 ↔ 1): d starts with 1, 0, 0, 1, ....'
    because: Bit n of d disagrees with bit n of sₙ for every n ≥ 1, so d ≠ sₙ for every row.
  a: d = 1001...
  check: 'Compare d with s₁ (bit 1: 1 ≠ 0), s₂ (bit 2: 0 ≠ 1), s₃ (bit 3: 0 ≠ 1), s₄ (bit 4: 1 ≠ 0).'
- id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/ladder/composition-of-injections
  title: Composition of two injections is injective
  q: 'Prove that if g : A → B and f : B → C are both injective, then f ∘ g : A → C is injective.'
  steps:
  - do: Assume (f ∘ g)(x₁) = (f ∘ g)(x₂), meaning f(g(x₁)) = f(g(x₂)).
    because: Start from equal outputs of the composite function.
  - do: Since f is injective, f(g(x₁)) = f(g(x₂)) forces g(x₁) = g(x₂).
    because: Peeling off the outer injection equates its inputs.
  - do: Since g is injective, g(x₁) = g(x₂) forces x₁ = x₂, proving f ∘ g is injective.
    because: Peeling off the inner injection recovers equal original inputs.
  a: f ∘ g is injective.
  check: 'Verify by contrapositive for arbitrary distinct inputs x₁ ≠ x₂ in A: since g : A → B is injective, g(x₁) ≠ g(x₂) in B; since f : B → C is injective, f(g(x₁)) ≠ f(g(x₂)) in C, confirming f ∘ g maps distinct inputs in A to distinct outputs in C.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/flash/definition-of-injective
  q: 'State the formal algebraic definition of an injective function f : A → B.'
  a: For all x₁, x₂ ∈ A, if f(x₁) = f(x₂) then x₁ = x₂.
- id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/flash/countable-vs-uncountable-sets
  q: Which of ℕ, ℤ, ℚ, and ℝ are countable, and which is uncountable?
  a: ℕ, ℤ, and ℚ are countably infinite; ℝ is uncountable.
- id: discrete-mathematics/sets-functions-and-relations/functions-bijections-and-cardinality/flash/bijection-and-inverse
  q: 'Exactly which functions f : A → B have a two-sided inverse function f⁻¹ : B → A?'
  a: Bijections (functions that are both injective and surjective).
```
