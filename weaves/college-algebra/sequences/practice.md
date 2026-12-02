---
id: "34cbf3b4-a47b-50ab-946f-1258dddaadc7"
slug: practice
title: 'Sequences: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Sequences: practice

## Worked examples

```quarry-examples
- title: Arithmetic, geometric or neither
  q: 'Three lists: (a) 4, 11, 18, 25; (b) 2, 6, 18, 54; (c) 1, 4, 9, 16. Say whether the terms shown are arithmetic, geometric or neither, and for the first two give an explicit formula that fits. In plain words: subtract to test for a common difference, divide to test for a common ratio.'
  steps:
  - do: '(a) Differences: 11 − 4 = 7, 18 − 11 = 7, 25 − 18 = 7.'
    because: The same difference every time means the terms shown are arithmetic with d = 7.
  - do: (a) a_{n} = 4 + 7(n − 1) = 7n − 3.
    because: The first term is 4, and n − 1 steps of 7 reach the nth term.
  - do: '(b) Ratios: [[6|2]] = 3, [[18|6]] = 3, [[54|18]] = 3, so a_{n} = 2 · 3^{n−1}.'
    because: The same ratio every time means the terms shown are geometric with r = 3 and first term 2.
  - do: '(c) Differences: 3, 5, 7. Ratios: 4, 2.25, about 1.78.'
    because: Neither the differences nor the ratios are constant, so the terms shown are neither arithmetic nor geometric.
  a: (a) arithmetic, a_{n} = 7n − 3; (b) geometric, a_{n} = 2 · 3^{n−1}; (c) neither
  check: "7n − 3 at n = 1, 2, 3, 4 gives 4, 11, 18, 25. 2 · 3^{n−1} at n = 1, 2, 3, 4 gives 2, 6, 18, 54. In list (c), 4 − 1 = 3 but 9 − 4 = 5, and [[4|1]] = 4 but [[9|4]] = 2.25, so it has no common difference and no common ratio."
  id: college-algebra/sequences/example/arithmetic-geometric-or-neither
- title: Two savings plans
  q: 'Plan A starts with $100 in month 1 and adds $50 each month. Plan B starts with $100 in month 1 and grows by 20% each month. How much does each plan hold in month 6? In plain words: A is arithmetic with d = 50; B is geometric with r = 1.2.'
  steps:
  - do: 'A: a_{n} = 100 + 50(n − 1), so a_{6} = 100 + 50 · 5 = 350.'
    because: Month 6 is 5 steps after month 1, and each step adds 50.
  - do: 'B: b_{n} = 100 · 1.2^{n−1}.'
    because: Growing by 20% keeps the whole amount and adds 20% of it, which multiplies by 1.2 at each step.
  - do: b_{6} = 100 · 1.2⁵ = 100 · 2.48832 = 248.832.
    because: Month 6 is 5 steps after month 1; the power is found first and then multiplied by 100.
  - do: To the nearest cent, Plan B holds $248.83.
    because: "248.832 rounds down in the second decimal place, since the next digit is 2."
  a: 'Plan A: $350; Plan B: about $248.83'
  check: 'Month by month, A: 100, 150, 200, 250, 300, 350. B: 100, 120, 144, 172.80, 207.36, 248.832, each 1.2 times the one before.'
  id: college-algebra/sequences/example/two-savings-plans
```

## Traps

```quarry-traps
- Reading a_{n} as a times n; the n is a label for the position.
- Giving a recursive rule without its starting term or terms.
- 'Splitting a factorial across a sum or a product: (2 + 3)! is 120, and 2! + 3! is 8.'
- 'Using n steps to reach the nth term: both a_{1} + (n − 1)d and a_{1} · r^{n−1} use n − 1 steps.'
- Calling a list of three or more terms arithmetic or geometric after testing only one pair of consecutive terms; every consecutive pair has to pass the test.
```

## Quick checks

```quarry-quick
- q: Row n of a theater has a_{n} = 3n + 26 seats. How many seats are in row 14?
  a: "3 · 14 + 26 = 68 seats."
  id: college-algebra/sequences/quick/row-n-of-a-theater-has
- q: a_{1} = 4 and a_{n} = a_{n−1} + 6 for n ≥ 2. What is a_{3}?
  a: a_{2} = 10, so a_{3} = 16.
  id: college-algebra/sequences/quick/a-1-4-and-a-n
- q: What is 4!?
  a: "4 · 3 · 2 · 1 = 24."
  id: college-algebra/sequences/quick/what-is-4
- q: Simplify [[5!|3!]].
  a: "5 · 4 = 20."
  id: college-algebra/sequences/quick/simplify-5-3
- q: What is the common difference of 12, 9, 6, 3, …?
  a: −3.
  id: college-algebra/sequences/quick/what-is-the-common-difference-of
- q: An arithmetic sequence has a_{1} = 7 and d = 2. What is a_{10}?
  a: "7 + 9 · 2 = 25."
  id: college-algebra/sequences/quick/an-arithmetic-sequence-has-a-1
- q: What is the common ratio of 2, 10, 50, 250, …?
  a: "5."
  id: college-algebra/sequences/quick/what-is-the-common-ratio-of
- q: A geometric sequence has a_{1} = 3 and r = 2. What is a_{5}?
  a: "3 · 2⁴ = 48."
  id: college-algebra/sequences/quick/a-geometric-sequence-has-a-1
```
