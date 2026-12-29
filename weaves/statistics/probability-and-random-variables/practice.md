---
id: "0e50dcf6-024d-58af-b000-85b11e9ed2c4"
slug: practice
title: 'Probability and random variables: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/probability-and-random-variables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Probability and random variables: practice

## Worked examples

```quarry-examples
- id: statistics/probability-and-random-variables/example/binomial-at-least-one-seed
  title: At least one sprouting seed with a binomial complement
  q: Each planted seed sprouts independently with probability p = 0.30. If you plant n = 4 seeds, find the probability that at least 1 seed sprouts.
  steps:
  - do: Compute the complement P(X = 0) = C(4, 0)(0.30)^{0}(0.70)^{4} = 1 × 1 × 0.2401 = 0.2401.
    because: Zero sprouting means all four independent seeds fail, each with chance 0.70.
  - do: 'Subtract from 1: P(X ≥ 1) = 1 − 0.2401 = 0.7599 (about 76.0%).'
    because: At least one is the complement of zero.
  a: "0.7599 (about 76.0%)."
  check: "0.7² = 0.49 and 0.49² = 0.2401; 0.2401 + 0.7599 = 1.0000."
- id: statistics/probability-and-random-variables/example/bayes-spam-filter
  title: Updating a spam filter with Bayes' Theorem
  q: Suppose 25% of incoming emails are spam (S). The word 'prize' appears in 60% of spam emails and 5% of regular emails. Given that an email contains 'prize', find P(S | prize).
  steps:
  - do: 'Compute both ''prize'' branches: P(S ∩ prize) = 0.25 × 0.60 = 0.15; P(S^{c} ∩ prize) = 0.75 × 0.05 = 0.0375.'
    because: Regular mail makes up 1 − 0.25 = 0.75 of the inbox, and the multiplication rule multiplies each email type's prior share by its conditional probability of containing 'prize' (P(S) · P(prize | S) and P(S^{c}) · P(prize | S^{c})).
  - do: 'Add both branches: P(prize) = 0.15 + 0.0375 = 0.1875.'
    because: Total probability of seeing 'prize' combines spam and regular mail.
  - do: 'Divide spam-with-prize by all emails with prize: P(S | prize) = [[0.15|0.1875]] = [[4|5]] = 0.80 (80%).'
    because: Conditioning on 'prize' restricts the sample space to all emails containing 'prize' (making P(prize) = 0.1875 the denominator), and 0.15 ÷ 0.1875 simplifies exactly to 0.80.
  a: "0.80 (80%)."
  check: 'Out of 400 emails: 100 are spam (60 contain ''prize'') and 300 are regular (15 contain ''prize''); [[60|75]] = [[4|5]] = 80%.'
- id: statistics/probability-and-random-variables/example/poisson-typos-per-page
  title: Poisson probabilities for typos per page
  q: Draft pages average λ = 2 typos per page following a Poisson model. Find P(X = 0) and P(X ≥ 1) on one randomly chosen page.
  steps:
  - do: 'Set k = 0 in the Poisson PMF: P(X = 0) = [[2^{0} e^{−2}|0!]] = e^{−2} ≈ 0.1353.'
    because: "2^{0} = 1, 0! = 1, and e^{−2} ≈ 0.1353."
  - do: 'Use the complement for at least one typo: P(X ≥ 1) = 1 − e^{−2} ≈ 1 − 0.1353 = 0.8647 (about 86.5%).'
    because: At least one typo is the complement of zero typos.
  a: P(X = 0) ≈ 0.1353; P(X ≥ 1) ≈ 0.8647.
  check: Since e ≈ 2.71828, e² ≈ 7.38906 gives P(X = 0) = [[1|e²]] ≈ [[1|7.38906]] ≈ 0.1353, and the complement sums to approximately 0.1353 + 0.8647 = 1.0000, confirming P(X ≥ 1) ≈ 0.8647.
```

## Traps

```quarry-traps
- Assuming mutually exclusive (disjoint) events are independent; disjoint events that each have positive probability are always dependent.
- Forgetting to subtract P(A ∩ B) when adding probabilities of overlapping events.
- Reversing P(A | B) and P(B | A) in diagnostic testing and ignoring low base rates.
- Adding standard deviations directly instead of adding variances of independent random variables first.
- Applying the binomial model when independent trials with a common positive success probability stop at the first success (geometric) or when counting events in a fixed interval that satisfy Poisson-process assumptions (Poisson).
- Forgetting to take 1 minus the left-tail area when a normal probability asks for 'more than' or 'at least'.
```

## Quick checks

```quarry-quick
- id: statistics/probability-and-random-variables/quick/complement-rule
  q: If P(rain) = 0.32, what is P(no rain)?
  a: "0.68, because 1 − 0.32 = 0.68."
- id: statistics/probability-and-random-variables/quick/independent-product
  q: Events A and B are independent with P(A) = 0.5 and P(B) = 0.4. Find P(A ∩ B) and P(A ∪ B).
  a: P(A ∩ B) = 0.20, and P(A ∪ B) = 0.5 + 0.4 − 0.2 = 0.70.
- id: statistics/probability-and-random-variables/quick/conditional-from-joint
  q: If P(A ∩ B) = 0.12 and P(B) = 0.30, find P(A | B).
  a: "0.40, because [[0.12|0.30]] = 0.40."
- id: statistics/probability-and-random-variables/quick/binomial-mean
  q: Find the mean and standard deviation of Binomial(n = 100, p = 0.2).
  a: μ = 20 and σ = √{100(0.2)(0.8)} = √{16} = 4.
- id: statistics/probability-and-random-variables/quick/linear-variance
  q: If Var(X) = 9, what is Var(2X + 5)?
  a: "36, because Var(2X + 5) = 2² · Var(X) = 4 × 9 = 36 (adding 5 does not change spread)."
- id: statistics/probability-and-random-variables/quick/z-score-calc
  q: In N(μ = 70, σ = 8), what is the z-score of x = 58?
  a: z = −1.5, because [[58 − 70|8]] = [[−12|8]] = −1.5.
```
