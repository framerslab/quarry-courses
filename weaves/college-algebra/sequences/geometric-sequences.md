---
id: "27eb0c55-563f-58c5-a944-5ada32215cb0"
slug: geometric-sequences
title: Geometric sequences
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences/geometric-sequences
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Geometric sequences

## In plain words

In a **geometric sequence** each term is the one before times the same nonzero number. That number is the **common ratio**, r, and the first term is not 0. In 3, 6, 12, 24, … every term is 2 times the term before, so r = 2. A ratio between 0 and 1 makes the terms shrink in size, as in 80, 40, 20, 10, … with r = [[1|2]], and a negative ratio makes the signs alternate, as in 2, −6, 18, −54, … with r = −3. It is like folding a sheet of paper: each fold doubles the layers, 2, 4, 8, 16, so the count is multiplied, not added to, at every step.

## Picture

```quarry-visual
kind: fntable
params:
  in: "n"
  out: a_{n}
  x:
  - 1
  - 2
  - 3
  - 4
  - 5
  "y":
  - 3
  - 6
  - 12
  - 24
  - 48
caption: 'Multiply by 2 each time: a geometric sequence with a_{1} = 3 and r = 2.'
```

![A table of the inputs n and the outputs a_(n): 1 gives 3, 2 gives 6, 3 gives 12, 4 gives 24 and 5 gives 48.](./assets/diagrams/geometric-sequences-picture-1.svg)

## Why it works

Getting from the 1st term to the nth term takes n − 1 steps, and each step multiplies by r. So the nth term is the first term times r multiplied in n − 1 times: a_{n} = a_{1} · r^{n−1}. The count of steps sits in the exponent, which is what ties geometric sequences to exponential functions.

## The rule

A sequence with a_{1} ≠ 0 is geometric when a_{n} = r · a_{n−1} at every position n ≥ 2 of the sequence, with the same nonzero number r. Then every term is nonzero, each ratio [[a_{n}|a_{n−1}]] equals r, and a_{n} = a_{1} · r^{n−1} for every position n.

## How to do it

1. Check that no term shown is 0. Then, with at least two terms shown, divide consecutive terms to find r, and check that every ratio shown is the same; a single nonzero term alone fits every nonzero r.
2. Write a_{n} = a_{1} · r^{n−1} with the first term and r.
3. To find a term, put its position in for n and compute the power before multiplying.
4. To find r from two terms, divide the later by the earlier: the quotient is r raised to the number of steps between them. Then take the root that matches that number of steps: an odd number of steps gives one real r; an even number gives two real values, r and −r, when the quotient is positive, and no real r when the quotient is negative.

## Worked example

```quarry-example
title: A machine losing value
q: 'A machine is worth $20,000 at the start of year 1 and loses 15% of its value each year. What is it worth at the start of year 6? In plain words: a geometric sequence with first term 20,000 and common ratio 0.85.'
steps:
- do: r = 1 − 0.15 = 0.85.
  because: Losing 15% of the value keeps the other 85% of it, so each year multiplies the value by 0.85.
- do: a_{n} = 20,000 · 0.85^{n−1}.
  because: The value at the start of year 1 is the first term, and the start of year n is n − 1 yearly steps later.
- do: a_{6} = 20,000 · 0.85⁵ = 20,000 · 0.4437053125 = 8,874.10625.
  because: The start of year 6 is 5 steps after the start of year 1; the power is found first and then multiplied by 20,000.
- do: To the nearest cent the machine is worth $8,874.11.
  because: "8,874.10625 rounds up in the second decimal place, since the next digit is 6."
a: about $8,874.11
check: 'Year by year: 20,000, 17,000, 14,450, 12,282.50, 10,440.125, 8,874.10625, each 0.85 times the one before; the sixth value rounds to $8,874.11.'
id: college-algebra/sequences/geometric-sequences/example
```

## The trap

Testing for a geometric sequence by subtracting. For 3, 6, 12, 24 the differences are 3, 6 and 12, which are not constant, yet the list is geometric because each ratio is 2. When no term is 0, dividing consecutive terms is the test for a common ratio; subtracting them is the test for a common difference.

## Other ways to see it

```quarry-ways
- label: Test by dividing
  text: 'First check that no term is 0, because a geometric sequence has no zero term. Then divide each term by the one before it. For 3, 6, 12, 24: [[6|3]] = 2, [[12|6]] = 2, [[24|12]] = 2. The ratios are all the same, so the terms shown are geometric with r = 2. For 3, 6, 9, 12 the ratios are 2, 1.5 and about 1.33, so that list is not geometric; its differences are all 3, so it is arithmetic.'
- label: Recursive form
  text: 'a_{n} = r · a_{n−1} at every position n ≥ 2, with a_{1} given. For 3, 6, 12, 24, …: a_{1} = 3 and a_{n} = 2a_{n−1}.'
- label: Explicit form
  text: 'a_{n} = a_{1} · r^{n−1}. For a_{1} = 3 and r = 2: a_{n} = 3 · 2^{n−1}, so a_{10} = 3 · 2⁹ = 3 · 512 = 1,536.'
- label: On a graph
  text: When r is positive and not 1, the points (n, a_{n}) lie on the exponential curve y = a_{1} · r^{x−1}. A geometric sequence with such a ratio is an exponential function looked at only at the positions 1, 2, 3, … When r = 1 every term is the same. When r is negative and the sequence has two or more terms, the signs alternate, so the points do not all lie on one curve of that form.
  visual:
    kind: graph
    params:
      fn: exp
      a: 3
      base: 2
      h: 1
      xr:
      - 0
      - 5
      yr:
      - 0
      - 30
      points:
      - - 1
        - 3
        - "3"
      - - 2
        - 6
        - "6"
      - - 3
        - 12
        - "12"
      - - 4
        - 24
        - "24"
    caption: The terms 3, 6, 12, 24 sit at n = 1, 2, 3, 4 on the curve y = 3 · 2^{x−1}. Only the dots belong to the sequence.
```

## Common mistakes

```quarry-counter
- wrong: For the geometric sequence 5, 15, 45, …, the 4th term is 5 · 3⁴ = 405.
  why: The 1st term is 5 with no factor of 3 yet, so the 4th term is 3 steps later, not 4.
  right: a_{4} = 5 · 3³ = 135; 405 is a_{5}.
- wrong: "10, 5, 0, −5 is geometric with r = [[1|2]], because [[5|10]] = [[1|2]]."
  why: The next ratio, [[0|5]], is 0, so the ratios are not the same, and a geometric sequence has no zero term.
  right: The list is arithmetic, with d = −5.
```

## Tips

- No zero terms and the same ratio every time: geometric.
- a_{n} = a_{1} · r^{n−1}.
- A negative r makes the signs alternate.

## Reminders

```quarry-remind
- skill: A percent change as a factor
  text: A 15% decrease multiplies by 1 − 0.15 = 0.85, and a 15% increase multiplies by 1.15.
- skill: Powers of a negative number
  text: '(−3)² = 9 and (−3)³ = −27: for a negative base, an even exponent gives a positive result and an odd exponent a negative one.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the common ratio'
  q: The sequence 5, 15, 45, 135, … is geometric. Find r and the next two terms.
  steps:
  - do: r = [[15|5]] = 3.
    because: The common ratio is any term divided by the term before it; [[45|15]] and [[135|45]] are 3 as well.
  - do: "135 · 3 = 405 and 405 · 3 = 1,215."
    because: Each next term multiplies the term before by r.
  a: r = 3; the next terms are 405 and 1,215
  check: '[[15|5]] = [[45|15]] = [[135|45]] = 3 confirms r. With a_{n} = 5 · 3^{n−1}: a_{5} = 5 · 3⁴ = 5 · 81 = 405 and a_{6} = 5 · 3⁵ = 5 · 243 = 1,215.'
  id: college-algebra/sequences/geometric-sequences/ladder/rung-1-the-common-ratio
- title: 'Rung 2: a far term'
  q: A geometric sequence has a_{1} = 64 and r = [[1|2]]. Find a_{7}.
  steps:
  - do: a_{7} = a_{1} · r⁶.
    because: From the 1st term to the 7th there are 7 − 1 = 6 steps, each multiplying by r.
  - do: a_{7} = 64 · ([[1|2]])⁶ = 64 · [[1|64]] = 1.
    because: "2⁶ = 64, so ([[1|2]])⁶ = [[1|64]], and 64 times [[1|64]] is 1."
  a: a_{7} = 1
  check: 'Halving step by step: 64, 32, 16, 8, 4, 2, 1. The 7th term is 1.'
  id: college-algebra/sequences/geometric-sequences/ladder/rung-2-a-far-term
- title: 'Rung 3: a negative ratio'
  q: A geometric sequence has a_{1} = 2 and r = −3. Write the first five terms.
  steps:
  - do: a_{2} = 2 · (−3) = −6 and a_{3} = −6 · (−3) = 18.
    because: Multiplying by a negative number flips the sign each time.
  - do: a_{4} = 18 · (−3) = −54 and a_{5} = −54 · (−3) = 162.
    because: The same factor −3 takes each term to the next.
  a: "2, −6, 18, −54, 162"
  check: With a_{n} = 2 · (−3)^{n−1}, the powers of −3 at n = 1, 2, 3, 4, 5 are 1, −3, 9, −27, 81, and 2 times each gives 2, −6, 18, −54, 162.
  id: college-algebra/sequences/geometric-sequences/ladder/rung-3-a-negative-ratio
- title: 'Rung 4: from two terms'
  q: A geometric sequence of real numbers has a_{2} = 12 and a_{5} = 96. Find r and a_{1}.
  steps:
  - do: '[[a_{5}|a_{2}]] = r³, so r³ = [[96|12]] = 8.'
    because: From position 2 to position 5 there are 5 − 2 = 3 steps, each multiplying by r.
  - do: r = 2.
    because: "2 is the only real number whose cube is 8."
  - do: a_{1} = [[a_{2}|r]] = [[12|2]] = 6.
    because: Going back one step from a_{2} divides by r.
  a: r = 2 and a_{1} = 6
  check: 'With a_{n} = 6 · 2^{n−1}: a_{2} = 6 · 2 = 12 and a_{5} = 6 · 2⁴ = 6 · 16 = 96.'
  id: college-algebra/sequences/geometric-sequences/ladder/rung-4-from-two-terms
```

## Flash cards

```quarry-flash
- q: What is the common ratio of 81, 27, 9, 3, …?
  a: '[[1|3]]: each term is one third of the one before.'
  id: college-algebra/sequences/geometric-sequences/flash/what-is-the-common-ratio-of
- q: Write the explicit formula for a geometric sequence.
  a: a_{n} = a_{1} · r^{n−1}.
  id: college-algebra/sequences/geometric-sequences/flash/write-the-explicit-formula-for-a
- q: a_{1} = 4 and r = 3. What is a_{4}?
  a: "4 · 3³ = 108."
  id: college-algebra/sequences/geometric-sequences/flash/a-1-4-and-r
```
