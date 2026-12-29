---
id: "04349702-384e-517f-81e2-7cdb32c073d4"
slug: practice
title: 'Proof techniques and induction: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/proof-techniques-and-induction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Proof techniques and induction: practice

## Worked examples

```quarry-examples
- id: discrete-mathematics/proof-techniques-and-induction/example/chocolates-bar-breaks-strong-induction
  title: Breaking a chocolate bar via strong induction
  q: Prove by strong induction that if each break splits one existing piece along a groove into two smaller nonempty pieces (no stacking), breaking a chocolate bar of n ≥ 1 squares into n individual squares always takes exactly n − 1 breaks, regardless of where each break is made.
  steps:
  - do: 'Base case (n = 1): a single square needs 0 = 1 − 1 breaks.'
    because: No breaks are needed when the bar is already a single square.
  - do: Assume every bar of j squares (1 ≤ j ≤ k) requires exactly j − 1 breaks. For a bar of k + 1 squares, make any first break into two pieces of sizes a and b with a + b = k + 1 and 1 ≤ a, b ≤ k.
    because: Both resulting pieces are strictly smaller than k + 1 and at least size 1.
  - do: By strong IH, the two pieces need (a − 1) and (b − 1) further breaks. Total breaks = 1 + (a − 1) + (b − 1) = a + b − 1 = (k + 1) − 1.
    because: After the first break divides the bar into disjoint pieces of sizes a and b, every subsequent break splits a piece inside either the a-side or the b-side (never both, since stacking is prohibited), so the remaining breaks partition cleanly into (a − 1) + (b − 1).
  a: Exactly n − 1 breaks for every n ≥ 1.
  check: A 4-square bar takes 3 breaks whether split as 2 + 2 (1 + 1 + 1 = 3) or 1 + 3 (1 + 0 + 2 = 3).
- id: discrete-mathematics/proof-techniques-and-induction/example/parity-of-square-mod-4
  title: Remainders of perfect squares modulo 4
  q: Prove by cases that for every integer n, n² leaves remainder 0 or 1 when divided by 4.
  steps:
  - do: 'Case 1 (n is even): write n = 2k for k ∈ ℤ. Then n² = (2k)² = 4k², leaving remainder 0 mod 4.'
    because: Every even square is an exact multiple of 4.
  - do: 'Case 2 (n is odd): write n = 2k + 1 for k ∈ ℤ. Then n² = 4k² + 4k + 1 = 4(k² + k) + 1, leaving remainder 1 mod 4.'
    because: Factoring 4 out of the first two terms leaves remainder 1.
  a: Every integer square has remainder 0 or 1 upon division by 4.
  check: Squares 0, 1, 4, 9, 16, 25 leave remainders 0, 1, 0, 1, 0, 1 mod 4, never 2 or 3.
- id: discrete-mathematics/proof-techniques-and-induction/example/log2-3-irrational-contradiction
  title: Proving log₂(3) is irrational by contradiction
  q: Use proof by contradiction to show that log₂(3) is irrational.
  steps:
  - do: By definition, t = log₂(3) is the real exponent satisfying 2^{t} = 3. Because 2^{t} ≤ 1 whenever t ≤ 0 while 2^{t} = 3 > 1, we must have t > 0. Suppose for contradiction that t is rational; then t = [[a|b]] for positive integers a, b ∈ ℤ⁺.
    because: Because 2^{t} is increasing with 2⁰ = 1, any t ≤ 0 would give 2^{t} ≤ 1, contradicting 2^{t} = 3 and forcing t > 0; then for a/b > 0 (a, b ∈ ℤ, b ≠ 0), a and b share the same sign, so multiplying both by −1 when negative yields positive integers a, b ∈ ℤ⁺.
  - do: Substituting t = [[a|b]] into 2^{t} = 3 gives 2^{[[a|b]]} = 3; raising both sides to the positive integer power b yields 2^{a} = 3^{b}.
    because: By the standard exponent law (x^{r})^{b} = x^{rb}, raising 2^{a/b} to the b-th power cancels the denominator b to yield 2^{a}.
  - do: Since a ≥ 1, 2^{a} = 2 · 2^{a−1} is even; since b ≥ 1, 3^{b} is a product of odd integers and is therefore odd. Thus 2^{a} = 3^{b} equates an even integer with an odd integer, a contradiction.
    because: Two odd integers multiply to an odd integer since (2r + 1)(2s + 1) = 2(2rs + r + s) + 1; by induction on b ≥ 1, multiplying b copies of the odd integer 3 keeps 3^{b} odd, whereas 2^{a} is even, and no integer is both even and odd.
  a: log₂(3) is irrational.
  check: For every positive integer a and b, 2^{a} is even and 3^{b} is odd, so 2^{a} = 3^{b} has no positive integer solution; by contrast, 2^{a} = 4^{b} = 2^{2b} has powers of 2 on both sides and is solved by a = 2b.
```

## Traps

```quarry-traps
- Concluding a universal statement holds from several numerical examples when elements of the domain remain unchecked.
- Reusing the same integer variable letter (such as 2k) for two independent even or odd numbers.
- Assuming the conclusion Q at the start of a direct proof and working backward to an identity.
- Claiming Euclid's number p₁···pₙ + 1 must itself be prime instead of noting it has a new prime divisor.
- Leaving out the base case in mathematical induction or ignoring whether the step holds at k = b.
- Applying a multi-step lookback formula in strong induction without verifying enough base cases (or proving early transitions separately) so no referenced index falls below the starting bound b.
```

## Quick checks

```quarry-quick
- id: discrete-mathematics/proof-techniques-and-induction/quick/counterexample-n-squared-greater-n
  q: Find a counterexample in ℤ to 'For all integers n, n² > n'.
  a: n = 0 (0² = 0) or n = 1 (1² = 1).
- id: discrete-mathematics/proof-techniques-and-induction/quick/parity-of-odd-times-odd
  q: Write the algebraic product of two odd integers 2k + 1 and 2m + 1 to show it is odd.
  a: (2k + 1)(2m + 1) = 4km + 2k + 2m + 1 = 2(2km + k + m) + 1, which is odd.
- id: discrete-mathematics/proof-techniques-and-induction/quick/contrapositive-of-product-even
  q: For integers a and b, state the contrapositive of 'If ab is even, then a is even or b is even'.
  a: If a is odd and b is odd, then ab is odd.
- id: discrete-mathematics/proof-techniques-and-induction/quick/contradiction-assumption-for-p-implies-q
  q: What assumption begins a proof by contradiction of 'If n > 2 is prime, then n is odd'?
  a: Assume there exists a prime n > 2 that is even.
- id: discrete-mathematics/proof-techniques-and-induction/quick/base-case-sum-of-odds
  q: Check the base case n = 1 for ∑_{i=1}^{n} (2i − 1) = n².
  a: LHS = 2(1) − 1 = 1 and RHS = 1² = 1, so the base case holds.
- id: discrete-mathematics/proof-techniques-and-induction/quick/induction-step-sum-of-odds
  q: In proving ∑_{i=1}^{n} (2i − 1) = n², what do you add to k² in the inductive step?
  a: Add the (k + 1)-th odd number, 2k + 1, giving k² + 2k + 1 = (k + 1)².
- id: discrete-mathematics/proof-techniques-and-induction/quick/base-cases-4-and-5-stamps
  q: If a strong induction step uniformly adds a 4-cent stamp to (k + 1) − 4 = k − 3 for every k + 1 past the base cases, how many consecutive base cases suffice?
  a: "4 consecutive base cases, one for each remainder modulo 4."
- id: discrete-mathematics/proof-techniques-and-induction/quick/invariant-termination-role
  q: In a loop invariant proof, which two facts combine at loop exit to prove the postcondition?
  a: The loop invariant I and the negation of the loop guard (~guard).
```
