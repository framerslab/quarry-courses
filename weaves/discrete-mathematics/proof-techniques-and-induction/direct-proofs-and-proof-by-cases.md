---
id: "0b71afb5-c61f-5dbd-8016-eb4acae74ace"
slug: direct-proofs-and-proof-by-cases
title: Direct proofs and proof by cases
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Direct proofs and proof by cases

## In plain words

Confirming that every vehicle meeting a route's entry rule clears every bridge requires reasoning over all eligible vehicles, not checking a handful of runs. A **direct proof** establishes an implication P → Q by assuming P holds for an arbitrary eligible element and deriving Q step by step using relevant definitions, established results, and valid deductions. When one formula splits naturally across subsets of the elements satisfying P, **proof by cases** verifies Q on every exhaustive branch, while a single **counterexample** suffices to disprove a universal claim.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      H["Assume P(x) for arbitrary x"] --> S{Single proof path?}
      S -->|Yes| D["Derive Q(x) directly from P(x)"]
      S -->|No, e.g. integer parity| C1["Case 1 (x = 2k, k in Z): P(x) -> derive Q(x)"]
      S -->|No, e.g. integer parity| C2["Case 2 (x = 2k+1, k in Z): P(x) -> derive Q(x)"]
      C1 --> J{"All cases proved?"}
      C2 --> J
      J -->|Yes| Q(("P(x) -> Q(x) for every x in domain"))
      D --> Q
  title: Direct proof and case analysis
caption: Direct proof derives Q(x) from P(x) along one path; when cases are needed (for example, an integer parity split x = 2k or 2k + 1 with k ∈ ℤ), each branch derives Q(x) from P(x) before concluding P(x) → Q(x) for every x in the domain.
```

![Direct proof and case analysis. Assume P(x) for arbitrary x leads to Single proof path? Single proof path? leads to Derive Q(x) directly from P(x) (Yes), Case 1 (x = 2k, k in Z): P(x) -> derive Q(x) (No, e.g. integer parity) and Case 2 (x = 2k+1, k in Z): P(x) -> derive Q(x) (No, e.g. integer parity). Derive Q(x) directly from P(x) leads to P(x) -> Q(x) for every x in domain. Case 1 (x = 2k, k in Z): P(x) -> derive Q(x) leads to All cases proved? Case 2 (x = 2k+1, k in Z): P(x) -> derive Q(x) leads to All cases proved? All cases proved? leads to P(x) -> Q(x) for every x in domain (Yes). Single proof path? and All cases proved? stand in diamonds. P(x) -> Q(x) for every x in domain has round ends.](./assets/diagrams/direct-proofs-and-proof-by-cases-picture-1.svg)

## Why it works

Checking finite test values proves a universal statement only when those values exhaust the domain; whenever cases remain unchecked (as on infinite sets like ℤ or ℝ), finite testing leaves the claim unproved. Direct proofs and case splits turn definitions into airtight deductions covering every eligible element at once, while counterexamples catch false conjectures immediately.

## The rule

To prove ∀x (P(x) → Q(x)) directly, fix an arbitrary x satisfying P(x) and derive Q(x) from definitions. To split into cases C₁ ∨ ... ∨ Cₙ, cover every x satisfying P(x) and derive Q(x) in each case while retaining P(x) as a hypothesis.

## How to do it

1. Identify the exact hypothesis P(x) and target conclusion Q(x) of the claim.
2. Fix an arbitrary element (such as 'Let n ∈ ℤ be odd') without picking a concrete number.
3. Unpack definitions into equations (for example, n = 2k + 1 for some k ∈ ℤ) using distinct variable letters for independent objects.
4. When an expression behaves differently by sign, parity, or remainder, split along its natural branch points (such as x ≥ 0 vs x < 0 for |x|, or residue classes mod d) so each branch simplifies cleanly without losing boundary points like 0.
5. Rewrite the result in the exact form required by Q(x) and cite closure properties of the domain.

## Table

```quarry-table
head:
- Goal
- Method
- What you must show
rows:
- - Prove ∀x (P(x) → Q(x))
  - Direct proof
  - Arbitrary x with P(x) forces Q(x)
- - Prove ∀x (P(x) → Q(x)) with split structure
  - Proof by cases
  - Cases cover all x satisfying P(x), and P(x) together with each case implies Q(x)
- - Prove there exists x with P(x)
  - Constructive witness
  - Exhibit one concrete element c satisfying P(c)
- - Disprove ∀x (P(x) → Q(x))
  - Counterexample
  - Exhibit one element c with P(c) True and Q(c) False
```

## Worked example

```quarry-example
id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/example
title: Direct proof of divisibility transitivity
q: Prove that for all integers a, b, c, if a ∣ b and b ∣ c, then a ∣ c.
steps:
- do: Let a, b, c ∈ ℤ be arbitrary integers and assume a ∣ b and b ∣ c.
  because: Direct proof starts by assuming the hypothesis for arbitrary domain elements.
- do: By definition of divisibility, there exist integers k and m such that b = ak and c = bm.
  because: Use distinct letters k and m since the two quotients need not match.
- do: Substitute b = ak into c = bm to get c = (ak)m = a(km).
  because: Replacing b with the equal quantity ak in c = bm gives c = (ak)m, and associativity of integer multiplication regroups it as a(km).
- do: Since k, m ∈ ℤ, their product km is an integer, so a ∣ c.
  because: c equals a times an integer, satisfying the exact definition of a ∣ c.
a: Therefore a ∣ c (proved directly).
check: 'Test with a = 3, b = 12, c = 60: 12 = 3 · 4 and 60 = 12 · 5 give 60 = 3 · (4 · 5) = 3 · 20.'
```

## The trap

Proving by example (checking n = 1, 2, 3 and declaring 'therefore true for all n') or reasoning backward by starting with the conclusion Q and reaching a tautology like 0 = 0.

## Other ways to see it

```quarry-ways
- label: As exhaustive parity cases
  text: To prove n² + n is even for every integer n, split ℤ into even (2k) and odd (2k + 1). Both branches factor out 2, covering every integer without exception.
  visual:
    kind: value_rows
    params:
      headings:
      - Case
      - n² + n factored
      - Parity
      rows:
      - - n = 2k
        - "2(2k² + k)"
        - Even
      - - n = 2k + 1
        - "2(2k² + 3k + 1)"
        - Even
      focus:
      - 1
      - 2
    caption: Both exhaustive parity cases yield an explicit multiple of 2, proving n² + n is always even.
- label: As working from both ends on scratch paper
  text: On scratch paper, unpack P at the top and unpack Q at the bottom so you can see the exact algebraic target you need to reach. In the final written proof, read cleanly top to bottom from P to Q rather than assuming Q (unless every step is proved to be a reversible equivalence).
- label: As refuting false claims by counterexample
  text: Before spending twenty minutes trying to prove a conjecture, test boundary values like 0, 1, −1, 2, and small composites. One input where P holds and Q fails settles the question completely.
```

## Ways to say and write it

```quarry-forms
words: 'Compare two similar claims on ℤ: ''if 4 ∣ n then 2 ∣ n'' holds directly because n = 4k = 2(2k), whereas ''if 2 ∣ n then 4 ∣ n'' falls immediately to the single counterexample n = 6.'
sentence: 'When splitting into cases, check that boundary values are not omitted: x > 0 and x < 0 misses x = 0, whereas x ≥ 0 and x < 0 covers all real numbers.'
math:
- n = 2k + 1 ⇒ n² = 4k² + 4k + 1 = 2(2k² + 2k) + 1
- a ∣ b and b ∣ c ⇒ b = ak, c = bm ⇒ c = a(km) ⇒ a ∣ c
analogy: 'Proving by cases is like inspecting every bridge into an island: if every bridge is rated for at least 10 tons, any truck weighing up to 10 tons meets the load limit whichever bridge it uses.'
```

## Strategy

```quarry-strategy
title: Choosing between direct proof, cases, and counterexample
steps:
- 'Read the quantifiers and domain first: verify whether x ranges over ℤ, ℕ, ℚ, or ℝ, since a claim true on ℕ (such as n² ≥ n) can fail on ℚ.'
- Inspect the predicate for piecewise, sign, or modular structure (such as |x|, max(a, b), or remainders mod d) that calls for a case split.
- Identify the exact form required by Q(x) (such as 2 · integer for even, or a · integer for divisibility) so your deduction aims straight at it.
- 'Audit the finished draft for silent flaws: confirm independent variables use distinct names, no step divides by a possibly zero quantity, and every implication reads forward from hypothesis to conclusion.'
flow:
- ask: Does the claim involve |x|, max(a, b), or parity of an arbitrary integer?
  "yes": 'Match the split to the operator: x ≥ 0 vs x < 0 eliminates |x|, a ≥ b vs a < b evaluates max(a, b), and even vs odd turns parity into 2k or 2k + 1 so standard algebra takes over.'
  "no": Unpack definitions directly and chain equations forward from P to Q.
```

## Common mistakes

```quarry-counter
- wrong: Checking 1 + 3 = 4, 3 + 5 = 8, and 5 + 7 = 12 proves that the sum of any two odd integers is even.
  why: Three examples verify only three pairs out of infinitely many pairs of odd integers.
  right: Write arbitrary odd integers as 2k + 1 and 2m + 1 to get 2(k + m + 1), covering all pairs at once.
```

## Tips

- When proving a claim about divisibility or remainders modulo a positive integer d, split into all d residue classes (such as 3k, 3k + 1, and 3k + 2 for remainders 0, 1, and 2 mod 3) so every integer falls into a branch (for a negative divisor d, use |d| classes; division by 0 has no remainder).
- Whenever a direct proof builds a new expression (such as a product of integers or a ratio of integers), verify every required domain condition explicitly, especially closure (km ∈ ℤ) and nonzero denominators (bd ≠ 0).

## Reminders

```quarry-remind
- skill: Predicate logic and quantifiers
  text: Universal statements are proved either by exhausting a finite domain or by proving the claim for an arbitrary domain member, whereas a single counterexample disproves them.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/ladder/sum-of-two-rationals
  title: Sum of two rational numbers is rational
  q: Prove directly that the sum of any two rational numbers r and s is rational.
  steps:
  - do: Write r = [[a|b]] and s = [[c|d]] for integers a, b, c, d with b ≠ 0 and d ≠ 0.
    because: A rational number is a ratio of two integers with nonzero denominator.
  - do: 'Combine over a common denominator: r + s = [[ad + bc|bd]].'
    because: Standard fraction addition yields one single ratio.
  - do: Note ad + bc ∈ ℤ, bd ∈ ℤ, and bd ≠ 0 (since b ≠ 0 and d ≠ 0), so r + s is rational.
    because: Both numerator and nonzero denominator are integers.
  a: r + s = [[ad + bc|bd]] ∈ ℚ.
  check: For [[1|2]] + [[2|3]], the formula yields [[3 + 4|6]] = [[7|6]] ∈ ℚ.
- id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/ladder/triangle-inequality-by-cases
  title: Proof by cases on absolute value
  q: Prove that for every real number x, −|x| ≤ x ≤ |x|.
  steps:
  - do: 'Case 1 (x ≥ 0): |x| = x, and since −x ≤ 0 ≤ x, we have −|x| = −x ≤ x = |x|.'
    because: When x is nonnegative, |x| equals x.
  - do: 'Case 2 (x < 0): |x| = −x > 0, so −|x| = x < 0 < −x = |x|, giving −|x| ≤ x ≤ |x|.'
    because: When x is negative, |x| equals −x.
  - do: Because every real number satisfies either x ≥ 0 or x < 0, the claim holds for all x ∈ ℝ.
    because: The two cases exhaust ℝ.
  a: −|x| ≤ x ≤ |x| for all x ∈ ℝ.
  check: 'At x = −4: −4 ≤ −4 ≤ 4; at x = 5: −5 ≤ 5 ≤ 5.'
- id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/ladder/disproving-sum-of-squares-claim
  title: Disproving with a counterexample
  q: 'Disprove the claim: ''For every integer n ≥ 2, 2^{n} − 1 is prime.'''
  steps:
  - do: 'Check small exponents from the boundary n = 2: n = 2 gives 3 (prime), n = 3 gives 7 (prime), and n = 4 gives 2⁴ − 1 = 15.'
    because: Testing from the start of the domain n = 2 checks boundary values first and exposes the first composite output at composite exponent n = 4.
  - do: Factor 15 = 3 · 5, showing 15 is composite while n = 4 ≥ 2 satisfies the hypothesis.
    because: One single element satisfying the hypothesis and failing the conclusion refutes the universal claim.
  a: False; counterexample n = 4 gives 2⁴ − 1 = 15 = 3 · 5.
  check: 'Verify the counterexample n = 4 directly: 4 is an integer with 4 ≥ 2 (in the domain), and 2⁴ − 1 = 16 − 1 = 15 = 3 · 5 is composite.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/flash/disprove-universal-claim
  q: How many counterexamples are needed to disprove ∀x (P(x) → Q(x))?
  a: One element c in the domain where P(c) is True and Q(c) is False is enough.
- id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/flash/case-split-requirement
  q: What essential property must the branches of a proof by cases satisfy?
  a: They must cover every element satisfying the hypothesis P(x), and every branch must derive Q(x) from its case condition with P(x) available as a hypothesis.
- id: discrete-mathematics/proof-techniques-and-induction/direct-proofs-and-proof-by-cases/flash/why-distinct-letters
  q: 'Find the flaw in this proof of ''the difference of any two odd integers is divisible by 4'': ''Let both odd integers be 2k + 1; then (2k + 1) − (2k + 1) = 0 = 4 · 0.'''
  a: Reusing the same letter k forces both odd integers to be equal; for distinct odd integers such as 5 and 3, the difference is 5 − 3 = 2, which is not divisible by 4.
```
