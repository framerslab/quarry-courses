---
id: d54d0226-78ef-59c8-acf7-e49973301a89
slug: strong-induction-and-invariants
title: Strong induction and invariants
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Strong induction and invariants

## In plain words

Splitting a chocolate bar or factoring a number into smaller pieces often reaches back several steps instead of only one. **Strong induction** strengthens the inductive hypothesis to assume P(b), P(b + 1), ..., P(k) all hold simultaneously when proving P(k + 1); this makes multi-step lookbacks direct, though ordinary induction can prove the same result using the cumulative predicate 'P(j) holds for every j from b through k'. Closely allied are the **well-ordering principle**, **structural induction** on recursively defined objects like trees, and **loop invariants** for proving algorithms correct.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      B["Base: 2 is prime"] --> IH["Assume every j in 2..k factors into primes"]
      IH -->|k + 1 composite: a * b| F["Both factors a, b lie in 2..k"]
      F ==> N(("Concatenate prime lists for k + 1"))
  title: Strong induction on composite factors
caption: When a composite k + 1 splits into smaller factors a and b anywhere in 2..k, strong induction supplies prime factorizations for both at once.
```

![Strong induction on composite factors. Base: 2 is prime leads to Assume every j in 2..k factors into primes. Assume every j in 2..k factors into primes leads to Both factors a, b lie in 2..k (k + 1 composite: a * b). Both factors a, b lie in 2..k leads to Concatenate prime lists for k + 1 (a heavy line). Concatenate prime lists for k + 1 has round ends.](./assets/diagrams/strong-induction-and-invariants-picture-1.svg)

## Why it works

Factoring a composite integer n = ab produces divisors a and b at most [[n|2]], so P(n − 1) alone does not reach them, and recurrences like Fibonacci reach back two steps. Ordinary (weak) induction hands you only P(k), whereas strong induction gives you every smaller case at once, and invariants extend the exact same preservation logic to loops and state machines.

## The rule

In strong induction, verify enough base cases so every step looks back into covered values (for a uniform lookback of distance r, b, ..., b + r − 1 suffices), assume P(j) holds for all b ≤ j ≤ k, and prove P(k + 1). For a loop invariant I, prove Initialization (before loop), Maintenance (I ∧ guard ⇒ I after body), and the exit step (I ∧ ~guard ⇒ postcondition) for partial correctness, plus a halting proof for total correctness.

## How to do it

1. Inspect which earlier indices P(k + 1) depends on (for example, k − 2 for a 3-cent stamp, or divisors a, b < k + 1 for factoring) and verify enough base cases so every later step looks back into covered values ≥ b.
2. Fix an arbitrary integer k at or above the last base case and state the strong inductive hypothesis: 'Assume P(j) holds for every integer j with b ≤ j ≤ k.'
3. Derive P(k + 1) using whichever covered cases P(j) (b ≤ j ≤ k) the structure needs, then conclude that P(n) holds for every integer n ≥ b.
4. For structural induction on recursively defined sets (strings or binary trees), prove P for every base object and prove every constructor preserves P; because every object is built from base objects in finitely many constructor steps, P holds across the entire set.
5. To design a loop invariant, trace the first few iterations and express how each changing variable (such as an accumulator res and counter i) records the work completed so far (for example, res = a^{i} with 0 ≤ i ≤ n); verify Initialization and Maintenance to establish the invariant, combine the invariant with the negated guard (exit step) for partial correctness, and add a halting proof (such as a nonnegative integer halting variant) when proving total correctness.

## Table

```quarry-table
head:
- Technique
- Base check
- Step check
- Signature use case
rows:
- - Weak (ordinary) induction
  - P(b)
  - P(k) ⇒ P(k + 1)
  - Sums, powers, divisibility
- - Strong induction
  - P(b), ..., P(b + r − 1)
  - P(b) ∧ ... ∧ P(k) ⇒ P(k + 1)
  - Prime factorization, recurrences, stamps
- - Structural induction
  - Base structures (empty/leaf)
  - Constructors preserve P
  - Binary trees, formulas, strings
- - Well-Ordering
  - Assume nonempty counterexample set C
  - Minimality of c ∈ C yields a contradiction (e.g., a smaller member of C or proving c satisfies P)
  - Existence of prime divisors, division
- - Loop invariant
  - I holds before first iteration
  - I ∧ guard ⇒ I after body
  - Algorithm correctness proofs
```

## Worked example

```quarry-example
id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/example
title: Existence of prime factorization via strong induction
q: Prove by strong induction that every integer n ≥ 2 is either prime or a product of primes.
steps:
- do: 'Base case (n = 2): 2 is prime, so P(2) holds.'
  because: The only positive divisors of 2 are 1 and 2, so 2 is prime and satisfies 'prime or a product of primes' at n = 2.
- do: 'Strong inductive hypothesis: fix k ≥ 2 and assume every integer j with 2 ≤ j ≤ k is prime or a product of primes.'
  because: The composite step requires the claim for arbitrary smaller factors below k + 1 rather than only for k.
- do: 'Inductive step for k + 1: Case 1: if k + 1 is prime, P(k + 1) holds immediately. Case 2: if k + 1 is composite, write k + 1 = ab with 2 ≤ a ≤ k and 2 ≤ b ≤ k.'
  because: A composite integer splits into two strictly smaller factors ≥ 2.
- do: By the strong inductive hypothesis, each of a and b is either prime (a one-element list of primes) or a product of primes (a finite list of primes), so their product ab = k + 1 is a product of primes.
  because: Treating a prime factor as a one-element list of primes and concatenating the finite prime lists for a and b yields a finite list of primes whose product is ab.
a: Every integer n ≥ 2 can be factored into primes.
check: Verify 4 = 2 · 2 directly; then 12 = 3 · 4 combines the prime 3 with the prime factorization 2 · 2 of 4 to give 12 = 2 · 2 · 3.
```

## The trap

Checking only one base case in a strong induction proof whose step reaches back two or three positions, leaving a gap where the lookback index falls below the starting bound b.

## Other ways to see it

```quarry-ways
- label: As postage-stamp base coverage
  text: Every amount n ≥ 8 cents can be made with 3-cent and 5-cent stamps. Once you check n = 8, 9, and 10 directly, any k + 1 ≥ 11 adds one 3-cent stamp to (k + 1) − 3 = k − 2 ≥ 8.
  visual:
    kind: value_rows
    params:
      headings:
      - Amount n
      - Stamp split
      - Source
      rows:
      - - "8"
        - "3 + 5"
        - Base 1
      - - "9"
        - "3 + 3 + 3"
        - Base 2
      - - "10"
        - "5 + 5"
        - Base 3
      - - k + 1 ≥ 11
        - (k − 2) + 3
        - IH at k − 2
      focus:
      - 4
    caption: Three consecutive base cases cover every remainder mod 3 so strong induction steps cleanly by +3.
- label: As equivalence to Well-Ordering
  text: 'Weak induction, strong induction, and the Well-Ordering Principle are logically equivalent principles on ℕ. To see how Well-Ordering implies strong induction, suppose P(b) holds and the strong inductive step holds for every k ≥ b (or, if the step starts after a base block b, ..., b + r − 1, suppose the entire base block holds and the step holds for every k ≥ b + r − 1), yet the counterexample set C = {n ≥ b : ~P(n)} is nonempty: by Well-Ordering, C has a least element c. Because the base case(s) hold, c lies past them (so k = c − 1 is in range of the step), and by minimality P(j) holds for every b ≤ j ≤ c − 1; applying the strong inductive step at k = c − 1 then forces P(c), contradicting c ∈ C.'
```

## Ways to say and write it

```quarry-forms
words: 'Ask two diagnostic checks: on integers, does step k + 1 reach back past k (like k − 2 or a divisor a < k + 1), signaling strong induction; on a loop, what relation between variables holds before entry, after each pass, and at exit?'
sentence: 'Match the tool to the structure: strong induction handles multi-step recurrences like Fibonacci (reaching back to F(k) and F(k − 1) after bases F(0), F(1)), structural induction handles recursive syntax trees from leaves to operator nodes, and loop invariants track program state across iterations.'
math:
- (∀j ∈ {b, ..., k}, P(j)) → P(k + 1)
- Initialization ∧ Maintenance ∧ (I ∧ ~guard ⇒ postcondition) ⇒ Partial correctness (add halting for total correctness)
analogy: Strong induction builds a tower using any completed lower floor as support, rather than relying solely on the floor directly beneath.
```

## Strategy

```quarry-strategy
title: Selecting the right induction or invariant tool
steps:
- 'Before writing a strong induction step, verify every lookback index actually lies in [b, k]: an out-of-range index below b signals a missing base case, while a sub-object not strictly smaller signals a missing case split (such as separating primes from composites).'
- 'On recursive data types, match your proof structure one-for-one to the grammar: write one base lemma per base constructor and one step lemma per recursive constructor so no formation rule is omitted.'
- When a minimal-element contradiction feels cleaner than building upward, frame the negation as a nonempty counterexample set in ℕ and apply Well-Ordering.
- For a loop invariant, check the boundary case of zero iterations (guard already False before entry) as well as a general iteration, and choose a nonnegative integer variant expression that strictly decreases each pass to establish halting.
flow:
- ask: Does your step break k + 1 into variable-size pieces (like nontrivial factors or subtrees) rather than shifting back by a constant?
  "yes": Handle the indivisible objects (such as primes or single-leaf trees) directly, then invoke the strong hypothesis on each strictly smaller piece after confirming it stays ≥ b.
  "no": Compute the exact transition threshold where the constant shift first lands at or above b, prove every smaller starting value directly, and run the uniform step from that threshold onward.
```

## Common mistakes

```quarry-counter
- wrong: In the 3-cent and 5-cent stamp proof for n ≥ 8, check only n = 8 and then step from k − 2 to k + 1.
  why: To prove n = 9 you need n = 6, and to prove n = 10 you need n = 7; neither 6 nor 7 lies in the range n ≥ 8.
  right: Check all three base cases n = 8, 9, and 10 so every step for n ≥ 11 reaches back to n − 3 ≥ 8.
```

## Tips

- To compute where a recurrence step first applies, solve smallest_lookback ≥ b: for a recurrence aₙ = aₙ₋₁ + 2aₙ₋₃ defined for n ≥ 0, solving n − 3 ≥ 0 gives n ≥ 3, so you must verify bases n = 0, 1, and 2 before invoking the recurrence at n = 3.
- When a counted loop needs an exact exit index, include a range bound such as 0 ≤ i ≤ n in the invariant so it combines with the negated guard (i ≥ n) to force i = n.

## Reminders

```quarry-remind
- skill: Mathematical induction
  text: Strong induction keeps the same base-and-step architecture while letting the step draw on every case from b up to k.
- skill: Contrapositive and contradiction
  text: Well-Ordering proofs combine proof by contradiction with taking the smallest element of a nonempty counterexample set in ℕ.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/ladder/structural-induction-binary-tree
  title: Structural induction on full binary trees
  q: A full binary tree is either a single leaf node, or a root joined to two full binary subtrees T₁ and T₂. Prove by structural induction that every full binary tree has L = I + 1, where L is the number of leaves and I is the number of internal nodes (non-leaf nodes with two children).
  steps:
  - do: 'Base case (single leaf): L = 1 and I = 0, so L = 0 + 1 = I + 1 holds.'
    because: Check the atomic base constructor first.
  - do: 'Inductive step: let T join a new root to subtrees T₁ and T₂ satisfying L₁ = I₁ + 1 and L₂ = I₂ + 1.'
    because: Structural IH gives the property on both recursive children.
  - do: 'Count T''s nodes: L = L₁ + L₂ and I = I₁ + I₂ + 1 (adding the new root). Then L = (I₁ + 1) + (I₂ + 1) = (I₁ + I₂ + 1) + 1 = I + 1.'
    because: The two disjoint subtrees T₁ and T₂ supply all L₁ + L₂ leaves and all I₁ + I₂ existing internal nodes, while the new root adds one internal node (so I = I₁ + I₂ + 1), giving L = (I₁ + 1) + (I₂ + 1) = I + 1.
  a: L = I + 1 for every full binary tree.
  check: A tree with 1 root and 2 leaves has I = 1 and L = 2 = 1 + 1; splitting one leaf gives I = 2 and L = 3.
- id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/ladder/loop-invariant-power-calculation
  title: Proving a loop invariant for exponentiation
  q: Consider computing a^{n} for a real number a and a nonnegative integer n ∈ ℕ (with 0⁰ = 1 as the empty product) by setting res = 1, i = 0, and while i < n doing res = res · a and i = i + 1. State and prove the loop invariant.
  steps:
  - do: 'State invariant I: i ∈ ℤ, 0 ≤ i ≤ n, and res = a^{i}.'
    because: It ties the accumulator res directly to the integer loop counter i and keeps i within bounds.
  - do: 'Initialization: before the loop, i = 0 ∈ ℤ, 0 ≤ 0 ≤ n (since n ∈ ℕ), and res = 1 = a⁰ (with 0⁰ = 1), so I holds.'
    because: Base check before iteration 1.
  - do: 'Maintenance: assume I holds and the guard i < n is true. Since i, n ∈ ℤ and i < n, we have i + 1 ≤ n; after the body, i'' = i + 1 ∈ ℤ satisfies 0 ≤ i'' ≤ n, and res'' = res · a = a^{i} · a = a^{i+1} = a^{i''}, so I holds again.'
    because: Starting at 0 and incrementing by 1 keeps i integral, i < n forces i + 1 ≤ n for integers, and multiplying by a preserves res = a^{i}.
  - do: 'Halting and exit step: the nonnegative integer variant n − i ∈ ℕ strictly decreases by 1 each iteration, so by Well-Ordering the loop must halt. At exit, I (0 ≤ i ≤ n) and the negated guard (i ≥ n) force i = n, giving res = a^{n}.'
    because: If the loop ran forever, the nonempty set of nonnegative integer values attained by n − i would have a least member by Well-Ordering, yet the next iteration would produce a strictly smaller nonnegative value (n − (i + 1)), a contradiction; hence the loop halts, and at exit I ∧ ~guard forces i = n so res = a^{n}.
  a: 'Invariant I: i ∈ ℤ, 0 ≤ i ≤ n, and res = a^{i} (with halting variant n − i ∈ ℕ) guarantees res = a^{n} at exit.'
  check: 'Trace a = 3, n = 3: (i, res) moves (0, 1) → (1, 3) → (2, 9) → (3, 27 = 3³).'
- id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/ladder/well-ordering-no-infinite-descent
  title: Well-ordering proof of a minimal counterexample
  q: Using the Well-Ordering Principle, prove that every integer n ≥ 2 has at least one prime divisor.
  steps:
  - do: 'Let C = {n ∈ ℕ : n ≥ 2 and n has no prime divisor}. Suppose for contradiction that C is nonempty.'
    because: Well-Ordering turns an existence proof into a clash at the smallest counterexample.
  - do: By Well-Ordering, C has a least element c ≥ 2. Note c cannot be prime (else c divides itself), so c = ab with 2 ≤ a < c and 2 ≤ b < c.
    because: Any composite integer factors into smaller integers ≥ 2.
  - do: Since a < c and c is the minimum of C, a ∉ C, so a has a prime divisor p. Since p ∣ a and a ∣ c, p ∣ c, contradicting c ∈ C.
    because: Minimality of c places a outside C (giving a a prime divisor p), and transitivity of divisibility transfers p ∣ a and a ∣ c to p ∣ c, forcing C to be empty.
  a: Every integer n ≥ 2 has a prime divisor.
  check: For example, 35 = 5 · 7 is composite with smaller divisor 5, and the prime divisor 5 of 5 divides 35.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/flash/strong-vs-weak-hypothesis
  q: How does the inductive hypothesis in strong induction differ from weak (ordinary) induction?
  a: Weak (ordinary) induction assumes only P(k), whereas strong induction assumes P(j) holds for all integers j from the base b up through k.
- id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/flash/well-ordering-domain
  q: Why does the Well-Ordering Principle fail for ℤ even though it is adopted as a foundational principle of ℕ = {0, 1, 2, ...}?
  a: 'Well-ordering is adopted as a foundational principle of ℕ: counting upward from 0 (0, 1, 2, ...), any nonempty subset S ⊆ ℕ must meet a first member belonging to S, which is its minimum. By contrast, ℤ lacks a lower bound, so nonempty subsets like {..., −3, −2, −1} descend forever with no least element.'
- id: discrete-mathematics/proof-techniques-and-induction/strong-induction-and-invariants/flash/three-loop-invariant-parts
  q: Name the three loop-invariant obligations for partial correctness, and state what extra proof is required for total correctness.
  a: Initialization (I holds before the loop), Maintenance (I ∧ guard implies I after the body), and the exit implication (I ∧ ~guard implies the postcondition) prove partial correctness; a separate halting proof (such as a strictly decreasing variant in ℕ) is required for total correctness.
```
