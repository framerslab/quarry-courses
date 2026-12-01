---
id: a766927e-e60b-5dcc-b788-c8e055b76260
slug: practice
title: 'Systems of two linear equations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Systems of two linear equations: practice

## Worked examples

```quarry-examples
- title: When two phone plans cost the same
  q: 'Plan A costs $20 a month plus $0.10 a minute; plan B costs $5 a month plus $0.25 a minute. For how many minutes do they cost the same, and what is that cost? In plain words: solve C = 0.10m + 20 and C = 0.25m + 5.'
  steps:
  - do: "0.10m + 20 = 0.25m + 5."
    because: The plans cost the same exactly when the two cost expressions are equal, so set them equal and solve for m.
  - do: "15 = 0.15m, so m = 100."
    because: Subtract 0.10m and 5 from both sides, then divide by 0.15.
  - do: C = 0.10 · 100 + 20 = 30.
    because: Put m = 100 into plan A.
  a: "100 minutes, at $30 a month"
  check: 'Plan B at 100 minutes: 0.25 · 100 + 5 = 30, the same cost.'
  id: college-algebra/systems-of-two-linear-equations/example/when-two-phone-plans-cost-the-same
- title: Two investments
  q: '$10,000 is split between an account paying 4% a year and one paying 6% a year, and together they earn $520 in a year. How much is in each? In plain words: one equation for the money and one for the interest.'
  steps:
  - do: x + y = 10,000 and 0.04x + 0.06y = 520.
    because: x dollars at 4%, y dollars at 6%.
  - do: y = 10,000 − x, so 0.04x + 600 − 0.06x = 520 and −0.02x = −80.
    because: Substitute and combine like terms.
  - do: x = 4,000 and y = 6,000.
    because: Divide by −0.02, then subtract from 10,000.
  a: $4,000 at 4% and $6,000 at 6%
  check: "4,000 + 6,000 = 10,000, and 160 + 360 = 520 dollars of interest."
  id: college-algebra/systems-of-two-linear-equations/example/two-investments
```

## Traps

```quarry-traps
- Checking a pair in only one equation.
- Leaving out the brackets when substituting an expression.
- Multiplying only some terms of an equation in elimination.
- Reading 0 = 0 as no solution, or 0 = 2 as infinitely many.
- Swapping the facts of a story, such as the number of tickets and the money.
```

## Quick checks

```quarry-quick
- q: Is (3, 1) a solution of x + y = 4 and x − y = 2?
  a: 'Yes: 3 + 1 = 4 and 3 − 1 = 2.'
  id: college-algebra/systems-of-two-linear-equations/quick/is-3-1-a-solution-of
- q: Solve y = x + 1 and x + y = 7.
  a: '(3, 4): x + x + 1 = 7 gives x = 3.'
  id: college-algebra/systems-of-two-linear-equations/quick/solve-y-x-1
- q: Solve x + y = 8 and x − y = 2.
  a: '(5, 3): adding gives 2x = 10.'
  id: college-algebra/systems-of-two-linear-equations/quick/solve-x-y-8
- q: How many solutions has y = 5x − 2 and y = 5x + 7?
  a: 'None: the lines are parallel, with the same slope 5 and different intercepts.'
  id: college-algebra/systems-of-two-linear-equations/quick/how-many-solutions-has-y
- q: Elimination leaves 0 = 0. What does that mean?
  a: 'The equations describe the same line: infinitely many solutions.'
  id: college-algebra/systems-of-two-linear-equations/quick/elimination-leaves-0-0-what
- q: Two numbers add to 20 and differ by 4. What are they?
  a: "12 and 8."
  id: college-algebra/systems-of-two-linear-equations/quick/two-numbers-add-to-20-and
```
