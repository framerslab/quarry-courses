---
id: c401352f-6302-5a36-b971-c8249cd27a30
slug: mathematical-induction
title: Mathematical induction
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Mathematical induction

## In plain words

Climbing an infinite staircase requires two assurances: you can step onto the first stair, and from any stair you can reach the next. **Mathematical induction** turns that same idea into a proof method for integer-indexed statements P(n), anchoring at a **base case** P(b) and advancing via an **inductive step** powered by an **inductive hypothesis** to lock P(n) true for every integer from b upward.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Triangular sum S(n) = n(n+1)/2
    data:
      values:
      - "n": "1"
        sum: 1
      - "n": "2"
        sum: 3
      - "n": "3"
        sum: 6
      - "n": "4"
        sum: 10
      - "n": "5"
        sum: 15
      - "n": "6"
        sum: 21
    mark: bar
    encoding:
      x:
        field: "n"
        type: nominal
        title: "n"
      "y":
        field: sum
        type: quantitative
        title: "1 + 2 + ... + n"
caption: Starting from S(1) = 1, each bar after the first adds (k + 1) to the preceding total k(k + 1)/2, landing on (k + 1)(k + 2)/2.
```

![Triangular sum S(n) = n(n+1)/2. 1 + 2 + ... + n by n. 1 at 1, 3 at 2, 6 at 3, 10 at 4, 15 at 5 and 21 at 6.](./assets/diagrams/mathematical-induction-picture-1.svg)

## Why it works

Formulas for sums, powers, divisibility, and algorithm bounds depend on an integer parameter n that ranges to infinity. Because every integer n ≥ b sits a finite number of successor steps above b, verifying the starting case P(b) and proving the reusable transition P(k) → P(k + 1) guarantees the chain reaches every n ≥ b in finitely many steps.

## The rule

To prove ∀n ≥ b, P(n): (1) prove P(b) holds (base case), and (2) fix an arbitrary k ≥ b, assume P(k) (inductive hypothesis), and prove P(k + 1) (inductive step).

## How to do it

1. Write out the predicate P(n) clearly as a true/false proposition about n (such as an equation, inequality, divisibility claim, or structural property), never a bare expression.
2. Base case: verify that the proposition P(b) holds at the starting integer n = b (evaluating both sides independently for an equation, or checking the definition directly for other claims).
3. Inductive hypothesis: write 'Assume for an arbitrary integer k ≥ b that P(k) holds.'
4. Inductive step: derive P(k + 1) from P(k) by any valid argument (such as rewriting one side of P(k + 1) to expose P(k) and substituting, or applying definitions and bounds).
5. Verify that your step works for every k ≥ b, including the first transition k = b → b + 1.

## Table

```quarry-table
head:
- Induction part
- Purpose
- Common mistake to avoid
rows:
- - Predicate P(n)
  - Defines exact claim at integer n
  - Writing a bare expression instead of an equation/claim
- - Base case P(b)
  - Anchors the chain at the first valid n
  - Skipping it leaves the induction proof incomplete; the inductive step alone does not in general establish P for any integer
- - Inductive hypothesis
  - Assumes P(k) for one arbitrary k ≥ b
  - Assuming P(n) holds for all n (circular reasoning)
- - Inductive step
  - Derives P(k + 1) using P(k)
  - Failing at k = b (as in the same-color horses fallacy)
```

## Worked example

```quarry-example
id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/example
title: Proving a divisibility identity by induction
q: Prove by mathematical induction that 3 divides 4^{n} − 1 for every integer n ≥ 1.
steps:
- do: 'Base case (n = 1): 4¹ − 1 = 3 = 3 · 1, so 3 divides 4¹ − 1.'
  because: We verify P(1) holds directly at the smallest integer n = 1.
- do: 'Inductive hypothesis: fix an arbitrary k ≥ 1 and assume 3 ∣ (4^{k} − 1), meaning 4^{k} − 1 = 3m for some m ∈ ℤ.'
  because: Unpacking divisibility gives a clean equation to substitute.
- do: 'Inductive step: rewrite 4^{k+1} − 1 = 4 · 4^{k} − 1 = 4(4^{k} − 1) + 3.'
  because: Adding and subtracting 4 exposes the exact expression 4^{k} − 1 from the hypothesis.
- do: 'Substitute 4^{k} − 1 = 3m: 4^{k+1} − 1 = 4(3m) + 3 = 3(4m + 1). Since 4m + 1 ∈ ℤ, 3 divides 4^{k+1} − 1.'
  because: Closure of ℤ under multiplication and addition ensures 4m + 1 ∈ ℤ, so 4^{k+1} − 1 = 3(4m + 1) meets the definition of divisibility by 3.
a: "3 ∣ (4^{n} − 1) for all n ≥ 1."
check: 'Check n = 2: 16 − 1 = 15 = 3 · 5; check n = 3: 64 − 1 = 63 = 3 · 21.'
```

## The trap

Omitting the base case (without it you can 'prove' the false claim n = n + 1, because k = k + 1 implies k + 1 = k + 2) or letting the inductive step silently fail at the very first transition k = 1 → 2.

## Other ways to see it

```quarry-ways
- label: As verifying step differences
  text: For a partial sum S(n) = ∑_{i=b}^{n} a_{i} of a fixed sequence and candidate formula F(n), the inductive step checks whether F(k + 1) − F(k) = a_{k+1}, the term at index k + 1. Comparing F(k + 1) − F(k) with a_{k+1} pinpoints the exact bridge before writing out the full proof.
  visual:
    kind: value_rows
    params:
      headings:
      - Candidate F(n)
      - F(k+1) − F(k)
      - Next term
      rows:
      - - n² (odds)
        - "2k + 1"
        - "2k + 1"
      - - "2^{n+1} − 1"
        - "2^{k+1}"
        - "2^{k+1}"
      - - n(n + 1)/2
        - k + 1
        - k + 1
      focus:
      - 1
      - 2
      - 3
    caption: Matching F(k + 1) − F(k) against the (k + 1)-th summand isolates the exact algebraic bridge needed in the inductive step.
- label: As shifting the base case
  text: The base case does not have to be n = 0 or n = 1. For example, 2^{n} > n² fails at n = 2, 3, 4 and holds for every integer from n = 5 onward, so the base case starts at b = 5 and the inductive step assumes k ≥ 5.
```

## Ways to say and write it

```quarry-forms
words: 'Keep the two variable letters distinct: n indexes the universal claim over all integers ≥ b, whereas k is one fixed arbitrary integer ≥ b inside the inductive step.'
sentence: In the inductive step, assume P(k) and prove P(k + 1) by any valid argument; after drafting the step, mark where P(k) is invoked (if P(k) is unused, the inductive step was proved directly, and the base case together with that step still gives a valid proof by induction).
math:
- (P(b) ∧ ∀k ≥ b (P(k) → P(k + 1))) → ∀n ≥ b, P(n)
- ∑_{i=1}^{n} i = [[n(n + 1)|2]]
analogy: 'Picture an infinite relay race: handing the baton to runner b (base case) and proving every runner k passes the baton to runner k + 1 (inductive step) ensures every runner from b onward gets the baton, whereas a dropped pass at k = b halts the race right there.'
```

## Strategy

```quarry-strategy
title: Executing the inductive step cleanly
steps:
- Write down your goal P(k + 1) on scratch paper so you know the exact statement to prove.
- 'Connect P(k + 1) back to P(k): for a formula or inequality, start from one side of P(k + 1) and split off the k-sized piece (peel a sum term or factor out a base power); for a divisibility or structural predicate, express the (k + 1)-th object in terms of the k-th object.'
- Apply the inductive hypothesis P(k) to the exposed k-sized piece or k-th object.
- Complete the derivation with valid steps (common denominators, factoring, inequality bounds, or integer closure) to establish P(k + 1).
flow:
- ask: Is P(n) a divisibility statement like 'd divides f(n)'?
  "yes": Rewrite f(k + 1) in terms of f(k) plus an explicit multiple of d, then apply the inductive hypothesis.
  "no": One common tactic is rewriting P(k + 1) to expose a P(k) substructure (such as peeling off the (k + 1)-th sum term or factoring a base out of 4^{k+1} = 4 · 4^{k}) and applying P(k); when direct rewriting does not fit, prove P(k) → P(k + 1) by any valid method, such as a case split on k or the contrapositive ~P(k + 1) → ~P(k).
```

## Common mistakes

```quarry-counter
- wrong: 'In any set of n horses, all horses have the same color: remove the last horse (all k match) and remove the first horse (all k match), so they overlap and all k + 1 match.'
  why: At k = 1 (moving from 1 horse to 2 horses), removing the last horse leaves {H₁} and removing the first leaves {H₂}, whose intersection is empty.
  right: The two k-horse subsets only overlap when k ≥ 2, so the transition from 1 horse to 2 horses breaks and the claim is false.
```

## Tips

- If an inequality inductive step gets stuck (for instance, trying to prove ∑_{i=1}^{n} 1/i² < 2 directly), strengthen the predicate to a tighter bound (such as ≤ 2 − 1/n) so the stronger hypothesis gives you the algebraic room needed to close the step.
- For an inequality induction such as 2^{n} > n², solve the step inequality (here 2k² ≥ (k + 1)², which holds for k ≥ 3) separately from finding the smallest valid base case (n = 5), and start your base check at the larger of the two.

## Reminders

```quarry-remind
- skill: Direct proofs and proof by cases
  text: The inductive step proves the conditional implication P(k) → P(k + 1) for an arbitrary integer k ≥ b, using direct proof, cases, contrapositive, or any other valid proof method.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/ladder/gauss-sum-induction
  title: Sum of the first n positive integers
  q: Prove by induction that 1 + 2 + ... + n = [[n(n + 1)|2]] for all integers n ≥ 1.
  steps:
  - do: 'Base case (n = 1): LHS = 1 and RHS = [[1 · 2|2]] = 1, so P(1) holds.'
    because: Both sides match at n = 1.
  - do: 'Fix an arbitrary integer k ≥ 1 and assume P(k): 1 + 2 + ... + k = [[k(k + 1)|2]]. Then 1 + 2 + ... + k + (k + 1) = (1 + 2 + ... + k) + (k + 1) = [[k(k + 1)|2]] + (k + 1).'
    because: Splitting off the final term (k + 1) exposes the sum through k, allowing direct substitution of the inductive hypothesis P(k).
  - do: 'Factor (k + 1): (k + 1)([[k|2]] + 1) = [[(k + 1)(k + 2)|2]], establishing P(k + 1).'
    because: The result matches the target formula with n replaced by k + 1.
  a: Proved for all integers n ≥ 1.
  check: 'At n = 5: 1 + 2 + 3 + 4 + 5 = 15 and [[5 · 6|2]] = 15.'
- id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/ladder/geometric-power-of-two-sum
  title: Sum of powers of 2
  q: Prove by induction that ∑_{i=0}^{n} 2^{i} = 2^{n+1} − 1 for every integer n ≥ 0.
  steps:
  - do: 'Base case (n = 0): LHS = 2⁰ = 1 and RHS = 2¹ − 1 = 1.'
    because: Check the starting index n = 0 directly.
  - do: Fix an arbitrary integer k ≥ 0 and assume ∑_{i=0}^{k} 2^{i} = 2^{k+1} − 1. Then ∑_{i=0}^{k+1} 2^{i} = (2^{k+1} − 1) + 2^{k+1} = 2 · 2^{k+1} − 1 = 2^{k+2} − 1.
    because: Splitting off the i = k + 1 term leaves ∑_{i=0}^{k} 2^{i}, which the inductive hypothesis replaces with 2^{k+1} − 1; adding the separated 2^{k+1} gives 2 · 2^{k+1} − 1 = 2^{k+2} − 1, matching P(k + 1).
  a: ∑_{i=0}^{n} 2^{i} = 2^{n+1} − 1 for all n ≥ 0.
  check: 'At n = 3: 1 + 2 + 4 + 8 = 15 = 2⁴ − 1.'
- id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/ladder/inequality-induction-shifted-base
  title: Induction on an inequality with base n = 5
  q: Prove that 2^{n} > n² for every integer n ≥ 5.
  steps:
  - do: 'Base case (n = 5): 2⁵ = 32 > 25 = 5², so P(5) holds.'
    because: Evaluating both sides directly gives 2⁵ = 32 and 5² = 25, and 32 > 25 confirms P(5) at the starting bound n = 5.
  - do: 'Fix an arbitrary integer k ≥ 5 and assume 2^{k} > k². Multiply by 2: 2^{k+1} = 2 · 2^{k} > 2k² = k² + k².'
    because: Multiplying both sides by positive 2 preserves the inequality.
  - do: Since k ≥ 5, k² = k · k ≥ 5k > 2k + 1 (as 3k ≥ 15 > 1), so 2^{k+1} > k² + 2k + 1 = (k + 1)².
    because: Replacing k² with the smaller quantity 2k + 1 reaches the exact target (k + 1)².
  a: "2^{n} > n² for all integers n ≥ 5."
  check: 'At n = 6: 2⁶ = 64 > 36 = 6².'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/flash/two-required-parts
  q: What two components must every proof by ordinary mathematical induction contain?
  a: A verified base case P(b) and an inductive step proving P(k) → P(k + 1) for every arbitrary integer k ≥ b.
- id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/flash/why-base-case-matters
  q: Why does P(k) → P(k + 1) alone fail to prove P(n) is true?
  a: Because a false claim like n = n + 1 satisfies the step (k = k + 1 ⇒ k + 1 = k + 2) while failing every single value of n.
- id: discrete-mathematics/proof-techniques-and-induction/mathematical-induction/flash/horses-fallacy-break-point
  q: At which value of k does the 'all horses have the same color' induction proof break?
  a: At k = 1 (stepping from 1 to 2 horses), where the two subsets of size 1 have empty overlap.
```
