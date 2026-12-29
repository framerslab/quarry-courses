---
id: ae227dd6-ae08-5480-80f1-d97a74607c41
slug: antiderivatives-and-riemann-sums
title: Antiderivatives and Riemann sums
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Antiderivatives and Riemann sums

## In plain words

Suppose a dam gauge records river inflow every hour, and you want the total volume added over a shift: multiplying each reading by one hour and adding the strips estimates the total. In the same way, **Riemann sums** approximate signed area under a curve using narrow rectangles (while the Trapezoidal Rule refines that estimate with trapezoids). Reversing differentiation gives an **antiderivative** (or **indefinite integral**): a whole family of functions F(x) + C whose derivative recovers f(x).

## Picture

```quarry-visual
kind: fntable
params:
  in: x
  out: "3x − 2"
  x:
  - "1"
  - "3"
  - "5"
  - "7"
  "y":
  - "1"
  - "7"
  - "13"
  - "19"
  eval:
  - "1"
  - "7"
caption: Heights of f(x) = 3x − 2 on [1, 7] give left heights (1, 7, 13) for L_{3} = 42, right heights (7, 13, 19) for R_{3} = 78, and T_{3} = 60.
```

![A table of the inputs x and the outputs 3x − 2: 1 gives 1, 3 gives 7, 5 gives 13 and 7 gives 19.](./assets/diagrams/antiderivatives-and-riemann-sums-picture-1.svg)

## Why it works

Real sensors record speed, power, or flow rate at discrete clock ticks rather than as closed-form equations. Riemann sums (using the sampled points available) and the Trapezoidal Rule estimate total accumulation from a data table, while for an integrable function given on all of [a, b], the refinement limit of Riemann sums defines exact integration.

## The rule

Indefinite power rule: ∫ x^{n} dx = [[x^{n + 1}|n + 1]] + C for n ≠ −1 on intervals where the powers are defined, and ∫ [[1|x]] dx = ln|x| + C on any interval avoiding 0 (with independent constants on x > 0 and x < 0 if both sides of the disconnected domain are used). Definite integral (for integrable f, such as continuous f on [a, b]): ∫_{a}^{b} f(x) dx = lim_{n → ∞} Σ_{k = 1}^{n} f(x_{k}^{*}) Δx with Δx = [[b − a|n]]. Trapezoidal Rule: T_{n} = [[Δx|2]](f(x₀) + 2f(x₁) + ... + 2f(x_{n − 1}) + f(x_{n})).

## How to do it

1. For an indefinite integral, rewrite roots and fractions as powers, apply antiderivative rules term by term, and append + C.
2. Differentiate your antiderivative mentally to verify it matches the integrand exactly.
3. For a Riemann sum on [a, b] with n equal strips, find Δx = [[b − a|n]] and list x_{k} = a + kΔx.
4. Evaluate f at the chosen sample points, add the heights, and multiply by Δx; for T_{n}, double interior heights and multiply by [[Δx|2]].

## Worked example

```quarry-example
id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/example
title: Left, right, and trapezoidal sums vs exact area
q: Estimate ∫_{1}^{7} (3x − 2) dx using n = 3 equal subintervals with L_{3}, R_{3}, and T_{3}, then find the general antiderivative of f(x) = 3x − 2 and check against the exact trapezoidal area.
steps:
- do: Find Δx = [[7 − 1|3]] = 2, giving grid points x = 1, 3, 5, 7 and heights f(x) = 1, 7, 13, 19.
  because: Computing all four endpoint values once supplies left, right, and trapezoidal sums.
- do: Compute L_{3} = 2 · (1 + 7 + 13) = 42 and R_{3} = 2 · (7 + 13 + 19) = 78.
  because: Left endpoints use the first three heights; right endpoints use the last three heights.
- do: Compute T_{3} = [[2|2]](1 + 2(7) + 2(13) + 19) = 60, matching [[L_{3} + R_{3}|2]] = [[42 + 78|2]] = 60.
  because: On a uniform grid, the Trapezoidal Rule equals the average of the left and right Riemann sums.
- do: 'Find ∫ (3x − 2) dx = [[3|2]]x² − 2x + C, and check exact trapezoid geometry on [1, 7]: [[1 + 19|2]] · 6 = 60.'
  because: Differentiating [[3|2]]x² − 2x + C recovers 3x − 2, and T_{3} is exact because 3x − 2 is linear.
a: L_{3} = 42, R_{3} = 78, T_{3} = 60 (exact), and ∫ (3x − 2) dx = [[3|2]]x² − 2x + C.
check: The left heights (1, 7, 13) average 7 and the right heights (7, 13, 19) average 13, giving totals 6 · 7 = 42 and 6 · 13 = 78 over width 6; the full trapezoid has area [[6(1 + 19)|2]] = 60 = [[42 + 78|2]]. Differentiating the antiderivative confirms [[d|dx]]([[3|2]]x² − 2x + C) = 3x − 2.
```

## The trap

Applying the reverse power rule to ∫ [[1|x]] dx and dividing by zero ([[x^{0}|0]]) instead of using ∫ [[1|x]] dx = ln|x| + C.

## Other ways to see it

```quarry-ways
- label: Reversing derivative rules and keeping + C
  text: Every derivative rule read backwards gives an antiderivative rule. Adding a constant C to an antiderivative F of f on an interval produces another antiderivative because any constant differentiates to 0. Conversely, if F and G are any two antiderivatives of f on an interval, then (F − G)' = f − f = 0, so by the Mean Value Theorem F − G is constant on that interval, meaning every antiderivative has the form F(x) + C. Supplying one point such as F(0) = 2 fixes the constant C.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 2
      xr:
      - -3
      - 3
      yr:
      - -3
      - 8
      compare:
        fn: square
        a: 1
        h: 0
        k: -1
      points:
      - - 0
        - 2
        - C = 2
      - - 0
        - -1
        - C = −1
    caption: Vertical shifts x² + 2 and x² − 1 share identical tangent slope 2x at every x.
- label: Building left, right, midpoint, and trapezoidal sums
  text: Partition [a, b] into n strips of width Δx = [[b − a|n]] with grid points x_{k} = a + kΔx. Sampling left edges gives L_{n}, right edges gives R_{n}, and midpoints gives M_{n}. Joining adjacent heights with straight segments produces the Trapezoidal Rule T_{n}, which equals [[L_{n} + R_{n}|2]] on uniform grids.
  visual:
    kind: area
    params:
      rows:
      - height
      cols:
      - strip 1 (Δx)
      - strip 2 (Δx)
      cells:
      - - f(x₀) · Δx
        - f(x₁) · Δx
    caption: A left Riemann sum multiplies each strip's left height f(x_{k − 1}) by width Δx.
- label: Passing to the limit for net signed area
  text: When f is continuous on [a, b], L_{n}, R_{n}, M_{n}, and T_{n} all approach one single number as n → ∞, written ∫_{a}^{b} f(x) dx. Regions where f(x) > 0 add positive area, while regions where f(x) < 0 add negative signed area.
```

## Ways to say and write it

```quarry-forms
words: reverse the derivative rules with plus C for indefinite integrals, or sum signed strip areas and let strip width approach zero
sentence: Antiderivatives undo differentiation symbolically, while definite integrals take the limit of Riemann sums to measure net signed area.
math:
- ∫ x^{n} dx = [[x^{n + 1}|n + 1]] + C for n ≠ −1 (on intervals where defined); for n = −1, ∫ [[1|x]] dx = ln|x| + C (on an interval avoiding 0)
- ∫_{a}^{b} f(x) dx = lim_{n → ∞} Σ_{k = 1}^{n} f(x_{k}^{*}) Δx
- T_{n} = [[L_{n} + R_{n}|2]]
analogy: Estimating the distance a cyclist travels by multiplying each speedometer reading by the minutes between readings and adding the strips.
```

## Strategy

```quarry-strategy
title: Choosing between symbolic antiderivatives and numerical sums
steps:
- If asked for ∫ f(x) dx with no bounds, rewrite terms that are constant multiples of powers of x (such as roots or fractions of powers) into power form before using the reverse power rule, and add + C; terms that are not power multiples, such as the reciprocal [[1|x² + 1]], require a different antiderivative rule (here arctan x + C).
- If asked to approximate ∫_{a}^{b} f(x) dx from n strips or a table, compute each strip width Δx_{k} = x_{k} − x_{k − 1}, multiply each rectangle's height by its strip width Δx_{k} (or each trapezoid's average endpoint height [[f(x_{k − 1}) + f(x_{k})|2]] by its strip width Δx_{k}), and then add those strip areas.
flow:
- ask: Is the subinterval spacing equal across the table?
  "yes": Factor Δx = [[b − a|n]] outside the sum (or [[Δx|2]] for the Trapezoidal Rule).
  "no": Weight each strip by its own width Δx_{k} = x_{k} − x_{k − 1} before summing.
```

## Common mistakes

```quarry-counter
- wrong: A left Riemann sum always underestimates a definite integral.
  why: On [0, 2] for the decreasing function f(x) = 4 − x, L_{2} = 1 · (4 + 3) = 7 exceeds the exact integral 6.
  right: Left sums underestimate increasing functions and overestimate decreasing functions.
- wrong: Every definite integral of a continuous function is nonnegative.
  why: For f(x) = −3 on [0, 2], ∫_{0}^{2} (−3) dx = −6 because the strip lies below the x-axis.
  right: Definite integrals measure net signed area, which is negative whenever more area lies below the axis than above.
```

## Tips

- On an increasing function, left sums underestimate and right sums overestimate, so the exact area is always bracketed between L_{n} and R_{n}.
- Verify every antiderivative by differentiating your answer back, and include + C on every indefinite integral because constants differentiate to 0.

## Reminders

```quarry-remind
- skill: Power, product, and quotient rules
  text: Every antiderivative power rule reverses [[d|dx]](x^{n}) = nx^{n − 1} term by term.
- skill: Sigma notation and rewriting powers
  text: Rewriting radicals and reciprocals as rational or negative powers makes the exponent n (for n ≠ −1) clear when applying the reverse power rule.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/ladder/rung-1-general-antideriv
  title: 'Rung 1: general polynomial antiderivative'
  q: Find the general antiderivative ∫ (6x² − 4x + 7) dx.
  steps:
  - do: 'Raise each power by 1 and divide by the new exponent: 6 · [[x³|3]] − 4 · [[x²|2]] + 7x + C.'
    because: Indefinite integration distributes across sums and constant multiples.
  - do: Simplify coefficients to obtain 2x³ − 2x² + 7x + C.
    because: Differentiating 2x³ − 2x² + 7x + C returns 6x² − 4x + 7.
  a: "2x³ − 2x² + 7x + C."
  check: '[[d|dx]](2x³ − 2x² + 7x + C) = 6x² − 4x + 7.'
- id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/ladder/rung-2-initial-condition
  title: 'Rung 2: particular antiderivative from one point'
  q: Find f(x) if f'(x) = 3x² + 2 and f(1) = 8.
  steps:
  - do: Integrate f'(x) to get the general family f(x) = x³ + 2x + C.
    because: The derivative of x³ + 2x + C is 3x² + 2.
  - do: 'Substitute x = 1, f(1) = 8: 1³ + 2(1) + C = 8 gives C = 5, so f(x) = x³ + 2x + 5.'
    because: One point fixes the vertical shift C uniquely.
  a: f(x) = x³ + 2x + 5.
  check: f'(x) = 3x² + 2 and f(1) = 1 + 2 + 5 = 8.
- id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/ladder/rung-3-midpoint-sum
  title: 'Rung 3: Midpoint Riemann sum'
  q: Use a Midpoint sum M_{2} with n = 2 equal strips to estimate ∫_{0}^{4} x² dx.
  steps:
  - do: Compute Δx = [[4 − 0|2]] = 2, partitioning [0, 4] into [0, 2] and [2, 4] with midpoints 1 and 3.
    because: Each strip's midpoint is the average of its left and right edges.
  - do: 'Sum midpoint heights times Δx: M_{2} = 2 · (1² + 3²) = 2 · (1 + 9) = 20.'
    because: Each midpoint rectangle has area f(m_{k}) · Δx.
  a: M_{2} = 20.
  check: For increasing f(x) = x² on [0, 4], L_{2} = 2(0² + 2²) = 8 and R_{2} = 2(2² + 4²) = 40 must bracket M_{2} = 20, and the exact integral [[4³|3]] = [[64|3]] ≈ 21.33 sits slightly above 20 because x² bends upward.
```

## Flash cards

```quarry-flash
- id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/flash/antiderivative
  q: antiderivative
  a: A function F whose derivative equals f on an interval; every antiderivative has the form F(x) + C.
- id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/flash/riemann-sum
  q: Riemann sum
  a: A finite sum Σ_{k = 1}^{n} f(x_{k}^{*}) Δx_{k} of signed rectangle areas approximating an integral on [a, b] (simplifying to Σ_{k = 1}^{n} f(x_{k}^{*}) Δx in the equal-width case Δx = [[b − a|n]]).
- id: calculus-1/integration-and-the-fundamental-theorem/antiderivatives-and-riemann-sums/flash/definite-integral
  q: definite integral
  a: For an integrable function f on [a, b] (for example, continuous on [a, b]), the limit ∫_{a}^{b} f(x) dx = lim_{n → ∞} Σ_{k = 1}^{n} f(x_{k}^{*}) Δx, giving net signed area from a to b.
```
