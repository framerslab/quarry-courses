---
id: "4388baa2-ce39-5e39-856c-a99aec61c04e"
slug: practice
title: 'Linear and rational equations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Linear and rational equations: practice

## Worked examples

```quarry-examples
- title: Two phone plans
  q: 'Plan A costs $20 a month plus $0.10 for each minute of calls. Plan B costs $32 a month plus $0.04 for each minute. For how many minutes in a month do the two plans cost the same? In plain words: set the two costs equal and solve for the minutes.'
  steps:
  - do: "20 + 0.10m = 32 + 0.04m, where m is the number of minutes."
    because: Each side is a plan's monthly fee plus its charge per minute times the minutes.
  - do: "20 + 0.06m = 32."
    because: Subtracting 0.04m from both sides collects the m-terms on the left.
  - do: "0.06m = 12."
    because: Subtracting 20 from both sides leaves the m-term alone.
  - do: m = 200.
    because: Dividing both sides by 0.06 gives 12 ÷ 0.06 = 200.
  a: "200 minutes"
  check: 'Plan A: 20 + 0.10 · 200 = 20 + 20 = 40 dollars. Plan B: 32 + 0.04 · 200 = 32 + 8 = 40 dollars. The costs agree.'
  id: college-algebra/linear-and-rational-equations/example/two-phone-plans
- title: A rational equation with a check
  q: 'Solve [[3|x − 1]] + [[1|2]] = [[5|x − 1]]. In plain words: note the excluded value, multiply every term by the LCD, solve and compare.'
  steps:
  - do: x ≠ 1.
    because: The denominator x − 1 is 0 at x = 1.
  - do: "6 + (x − 1) = 10."
    because: The LCD of x − 1 and 2 is 2(x − 1). Multiplying every term by it gives 2(x − 1) · [[3|x − 1]] = 6, 2(x − 1) · [[1|2]] = x − 1 and 2(x − 1) · [[5|x − 1]] = 10.
  - do: x + 5 = 10, so x = 5.
    because: "6 − 1 = 5; subtracting 5 from both sides leaves x alone, and 5 is not the excluded value."
  a: x = 5
  check: 'At x = 5: [[3|4]] + [[1|2]] = [[3|4]] + [[2|4]] = [[5|4]], and [[5|5 − 1]] = [[5|4]]. The sides agree.'
  id: college-algebra/linear-and-rational-equations/example/a-rational-equation-with-a-check
```

## Traps

```quarry-traps
- Doing an operation to only part of a side, such as dividing some terms by 2 and not others.
- Reading x = 0 as “no solution”; 0 is a number. A linear equation has no solution when a false statement is left, and a rational equation has none when every candidate is an excluded value.
- Multiplying only the fractions by the LCD and leaving the other terms unmultiplied.
- Keeping a candidate that makes a denominator of the original equation 0.
- Leaving the chosen variable on both sides when solving a formula for it.
```

## Quick checks

```quarry-quick
- q: Solve 5x − 3 = 12.
  a: "5x = 15, so x = 3."
  id: college-algebra/linear-and-rational-equations/quick/solve-5x-3-12
- q: Solve 11x + 2 = 5x + 38.
  a: "6x = 36, so x = 6."
  id: college-algebra/linear-and-rational-equations/quick/solve-11x-2-5x
- q: Solving a linear equation ends at 7 = 7. What is the solution set?
  a: Every real number.
  id: college-algebra/linear-and-rational-equations/quick/solving-a-linear-equation-ends-at
- q: Solving a linear equation ends at 2 = 5. What is the solution set?
  a: There is no solution.
  id: college-algebra/linear-and-rational-equations/quick/solving-a-linear-equation-ends-at-2
- q: Solve [[x|4]] + 1 = 3.
  a: x + 4 = 12, so x = 8.
  id: college-algebra/linear-and-rational-equations/quick/solve-x-4-1-3
- q: What value is excluded in [[7|x + 4]] = 1?
  a: x = −4.
  id: college-algebra/linear-and-rational-equations/quick/what-value-is-excluded-in-7-x
- q: Solve [[8|x]] = 2.
  a: x ≠ 0; 8 = 2x, so x = 4.
  id: college-algebra/linear-and-rational-equations/quick/solve-8-x-2
- q: Solve I = Prt for r, given that Pt ≠ 0.
  a: r = [[I|Pt]].
  id: college-algebra/linear-and-rational-equations/quick/solve-i-prt-for-r
```
