---
id: fe4637af-df97-5f81-bd20-56d5ecd09241
slug: practice
title: 'Combinatorics and probability: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/combinatorics-recurrences-and-probability
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Combinatorics and probability: practice

## Worked examples

```quarry-examples
- id: discrete-mathematics/combinatorics-recurrences-and-probability/example/expected-collisions-hashing
  title: Expected hash-table collisions via indicators
  q: Hash m = 10 keys independently and uniformly into n = 20 buckets. What is the expected number of colliding unordered pairs of keys?
  steps:
  - do: 'Count all unordered pairs of keys: there are C(10, 2) = [[10 · 9|2]] = 45 pairs.'
    because: A colliding pair consists of 2 distinct keys chosen from 10 without regard to order ({i, j} and {j, i} are the same pair), giving C(10, 2) = 45 pairs.
  - do: For each pair {i, j}, define indicator I_{ij} = 1 if key i and key j land in the same bucket. Then E[I_{ij}] = [[1|20]].
    because: Once key i picks a bucket, key j matches it with probability [[1|20]].
  - do: 'Sum by linearity of expectation: E[collisions] = 45 · [[1|20]] = 2.25 pairs.'
    because: Linearity holds even though pair collisions are not mutually independent.
  a: "2.25 expected colliding pairs."
  check: 'Independent counting check over all 20^{10} equally likely assignments: each of the C(10, 2) = 45 unordered pairs collides in 20 · 20⁸ = 20⁹ assignments (20 shared-bucket choices for the pair, 20 choices for each of the other 8 keys), giving 45 · 20⁹ total colliding pair-occurrences and mean [[45 · 20⁹|20^{10}]] = [[45|20]] = 2.25.'
- id: discrete-mathematics/combinatorics-recurrences-and-probability/example/bit-strings-no-consecutive-zeros
  title: Counting bit strings without consecutive 0s via recurrence
  q: Let aₙ be the number of n-bit strings containing no '00'. Find the recurrence for aₙ and compute a₅.
  steps:
  - do: 'Base cases: a₁ = 2 (''0'', ''1'') and a₂ = 3 (''01'', ''10'', ''11'').'
    because: '''00'' is the only forbidden 2-bit string.'
  - do: 'For n ≥ 3, partition valid n-bit strings by their ending: those ending in ''1'' extend any valid (n − 1)-bit string (a_{n − 1} ways); those ending in ''0'' have at least two bits so the preceding bit must be ''1'', meaning they end in ''10'' and extend any valid (n − 2)-bit string (a_{n − 2} ways).'
    because: Dropping a trailing '1' pairs valid strings ending in '1' one-to-one with valid (n − 1)-bit strings, and dropping a forced trailing '10' pairs valid strings ending in '0' one-to-one with valid (n − 2)-bit strings.
  - do: 'Combine for n ≥ 3: aₙ = a_{n − 1} + a_{n − 2}. Step forward: a₃ = 5, a₄ = 8, a₅ = 13.'
    because: Because the '1'-ending and '10'-ending cases are disjoint and exhaustive, the sum rule adds their counts for every n ≥ 3, letting each term build directly from the two prior values.
  a: aₙ = a_{n − 1} + a_{n − 2} for n ≥ 3 (with a₁ = 2, a₂ = 3); a₅ = 13.
  check: 'Independent recurrence check by the FIRST bit (for n ≥ 3): valid n-bit strings split disjointly into those starting with ''1'' (followed by any valid (n − 1)-bit suffix: a_{n − 1} strings) and those starting with ''0'' (whose second bit must be ''1'', so they start with ''01'' followed by any valid (n − 2)-bit suffix: a_{n − 2} strings), confirming aₙ = a_{n − 1} + a_{n − 2}. Direct count of valid 5-bit strings by number of 0s: 1 string with zero 0s (11111), 5 with one 0, 6 with two nonadjacent 0s (01011, 01101, 01110, 10101, 10110, 11010), and 1 with three nonadjacent 0s (01010), totaling 1 + 5 + 6 + 1 = 13.'
- id: discrete-mathematics/combinatorics-recurrences-and-probability/example/pie-surjective-functions-count
  title: Counting surjective functions via Inclusion-Exclusion
  q: How many surjective (onto) functions map a 4-element domain A onto a 3-element codomain B = {1, 2, 3}?
  steps:
  - do: Total functions A → B equal 3⁴ = 81. Let Bᵢ be the bad set of functions that miss codomain element i.
    because: A function fails to be surjective iff it misses at least one element of B.
  - do: 'Count bad intersections: each |Bᵢ| = 2⁴ = 16 (3 choices), each |Bᵢ ∩ Bⱼ| = 1⁴ = 1 (3 pairs), and |B₁ ∩ B₂ ∩ B₃| = 0.'
    because: Missing k targets leaves (3 − k)⁴ choices for the 4 inputs.
  - do: 'Apply PIE: surjections = 3⁴ − C(3, 1)2⁴ + C(3, 2)1⁴ = 81 − 48 + 3 = 36.'
    because: Alternating signs remove every non-surjective mapping exactly once.
  a: "36 surjective functions."
  check: 'Direct count: pick which target receives 2 inputs (3 ways), choose which 2 of the 4 inputs map to that target (C(4, 2) = 6 ways, giving 3 · 6 = 18 choices so far), and assign the remaining 2 inputs to the remaining 2 targets in 2! = 2 ways, yielding 3 · 6 · 2 = 36.'
```

## Traps

```quarry-traps
- Overcounting 'at least one' problems by picking a forced element first and multiplying by the rest instead of subtracting the complement.
- Using k · m instead of k(m − 1) + 1 for the worst-case Generalized Pigeonhole threshold.
- Forgetting to flip the sign to + on triple intersections in 3-set Inclusion-Exclusion.
- Forgetting the extra factor n on the second term (α + βn)r^{n} when a characteristic equation has a repeated root.
- 'Confusing P(A | B) with P(B | A) (base-rate neglect): a 95% test sensitivity P(Alert | Fault) does not mean P(Fault | Alert) is 95%; before reading off a posterior probability, multiply by the prior base rate P(Fault) and divide by the total alert rate P(Alert).'
- Applying Markov's inequality when X takes negative values with positive probability (violating X ≥ 0 almost surely), or dropping the 2·Cov(X, Y) term when adding variances of variables with nonzero covariance (for finite variances, Var(X + Y) = Var(X) + Var(Y) + 2·Cov(X, Y), and Cov(X, Y) can be 0 even under dependence).
```

## Quick checks

```quarry-quick
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/combinations-c-7-2
  q: Compute C(7, 2) and P(7, 2).
  a: P(7, 2) = 7 · 6 = 42 and C(7, 2) = 42 / 2 = 21.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/stars-and-bars-6-cookies-3-kids
  q: In how many ways can 6 identical cookies be distributed among 3 children (children may get 0)?
  a: C(6 + 3 − 1, 3 − 1) = C(8, 2) = 28 ways.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/pigeonhole-10-pigeons-3-holes
  q: Among 30 people, what is the largest number guaranteed to have been born on the same day of the week?
  a: "5 people: treating the 7 days of the week as boxes gives ceil(30 / 7) = 5, and the split (5, 5, 4, 4, 4, 4, 4) summing to 30 shows 6 cannot be guaranteed."
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/pie-two-sets-count
  q: If |A| = 18, |B| = 15, and |A ∩ B| = 6, what is |A ∪ B|?
  a: "18 + 15 − 6 = 27."
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/characteristic-roots-recurrence
  q: Find the characteristic roots of aₙ = a_{n − 1} + 6a_{n − 2}.
  a: r² − r − 6 = (r − 3)(r + 2) = 0 gives r = 3 and r = −2.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/asymptotic-dominant-term
  q: Give a tight Big-Theta bound for f(n) = 5n² + 100n log₂ n + 999.
  a: Θ(n²), because n² dominates n log₂ n and constants for large n.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/binomial-mean-and-variance
  q: For X ~ Binomial(n = 20, p = 0.25), compute E[X] and Var(X).
  a: E[X] = 20(0.25) = 5 and Var(X) = 20(0.25)(0.75) = 3.75.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/quick/markov-bound-mean-12
  q: If X ≥ 0 has E[X] = 12, what upper bound does Markov's inequality give on P(X ≥ 36)?
  a: At most [[12|36]] = [[1|3]].
```
