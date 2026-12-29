---
id: "01bb4152-3a0c-5f9f-becb-9495fd2c4d0a"
slug: limit-definition-of-the-derivative
title: Limit definition of the derivative
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Limit definition of the derivative

## In plain words

Picture a smooth road climbing a hill: the slope between two mile markers is an average grade, while the grade directly beneath your tires at one spot is the **derivative**. Mathematically, the derivative of f at x is that instantaneous rate of change, found by shrinking the step h in the difference quotient [[f(x + h) − f(x)|h]] toward zero. Geometrically, a secant line joins two points on a curve; as the second point slides into the first, the secant lines pivot into the **tangent line** whenever their slopes approach a single finite limit, giving the curve's local slope at that point. Sharp corners and vertical tangents have no finite limiting slope, and where a tangent line does exist, it can cross the curve at the point of tangency (as y = 0 does for y = x³) or intersect the curve again elsewhere.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 0
  k: 0
  xr:
  - -1
  - 4
  yr:
  - -1
  - 10
  compare:
    fn: line
    m: 2
    c: -1
  points:
  - - 1
    - 1
    - (1, 1)
  - - 3
    - 9
    - (3, 9)
caption: The graph marks (1, 1) and (3, 9) on y = x² (their secant line has slope [[9 − 1|3 − 1]] = 4) and shows the dashed tangent line y = 2x − 1 of slope 2 at (1, 1).
```

![The graph of y = x² for x from −1 to 4, solid, beside y = 2x − 1, dashed.](./assets/diagrams/limit-definition-of-the-derivative-picture-1.svg)

## Why it works

Computing a secant slope from coordinates uses two distinct points on the curve, so setting h = 0 directly in the difference quotient produces the undefined form [[0|0]]; unlike a line given by an equation such as y = 2x − 1 (whose slope is read directly as 2), a curve's tangent slope at a single point (a, f(a)) is not directly given by that one coordinate pair alone. Taking the limit of secant slopes through (a, f(a)) and a nearby point (a + h, f(a + h)) as h → 0 keeps h nonzero at every step while tracking the limiting steepness of the tangent line that hugs the curve locally.

## The rule

f'(x) = lim_{h → 0} [[f(x + h) − f(x)|h]] (equivalently f'(a) = lim_{x → a} [[f(x) − f(a)|x − a]]). In Leibniz notation, [[dy|dx]] (read 'the derivative of y with respect to x') names the same derivative f'(x), and [[d|dx]][f(x)] means 'differentiate f(x) with respect to x'. Tangent line at (a, f(a)) when f'(a) exists: y − f(a) = f'(a)(x − a). Differentiable at a ⇒ continuous at a.

## How to do it

1. Write f(x + h) carefully by replacing every x with (x + h) in parentheses and form the difference quotient [[f(x + h) − f(x)|h]] for h ≠ 0.
2. In algebraic cases where the numerator simplifies so every surviving term carries a factor of h (such as polynomials, rational functions after combining fractions, or radicals after multiplying by a conjugate), expand or rewrite f(x + h) − f(x) to expose that factor.
3. Factor out and cancel h with the denominator (valid because h ≠ 0 inside the limit) when that simplification applies.
4. Take lim_{h → 0} to obtain f'(x), substituting h = 0 when the reduced expression is continuous at h = 0; for other limits or to decide whether a finite derivative exists, follow the strategy below (for instance using one-sided limits or special trig limits). When f'(a) exists, use y − f(a) = f'(a)(x − a) for the tangent line.

## Worked example

```quarry-example
id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/example
title: Derivative and tangent line of a quadratic
q: Use the limit definition to find f'(x) for f(x) = 3x² − 2x, then write the tangent line at x = 2.
steps:
- do: Compute f(x + h) = 3(x + h)² − 2(x + h) = 3x² + 6xh + 3h² − 2x − 2h.
  because: Substitute (x + h) into every copy of x and expand (x + h)² = x² + 2xh + h².
- do: 'Subtract f(x): f(x + h) − f(x) = 6xh + 3h² − 2h = h(6x + 3h − 2).'
  because: Every term without h cancels completely, leaving a factor of h.
- do: 'Divide by h and take the limit: f''(x) = lim_{h → 0} (6x + 3h − 2) = 6x − 2.'
  because: Canceling h removes the [[0|0]] form so h = 0 substitutes cleanly.
- do: At x = 2, f(2) = 3(4) − 4 = 8 and f'(2) = 6(2) − 2 = 10, giving y − 8 = 10(x − 2), or y = 10x − 12.
  because: Point-slope form uses the point (2, 8) and tangent slope 10.
a: |-
  f'(x) = 6x − 2
  Tangent line at x = 2: y = 10x − 12
check: 'Substitute x = 2 into y = 10x − 12 to verify the point of tangency: y = 10(2) − 12 = 8 = f(2). For the slope, the simplified difference quotient 6(2) + 3h − 2 = 10 + 3h tends to 10 as h → 0 (illustrated by the secant slope from x = 2 to x = 2.01: [[8.1003 − 8|0.01]] = 10.03).'
```

## The trap

Writing f(x + h) as f(x) + h instead of substituting (x + h) for x, or using f'(x) itself as the slope in y − f(a) = m(x − a) instead of the number f'(a).

## Other ways to see it

```quarry-ways
- label: Explore the tangent line slope
  text: The tangent line to y = x² at (1, 1) has slope m = 2 and intercept b = −1, giving y = 2x − 1. Move m and b to feel how slope tilts the line while intercept shifts it vertically.
  visual:
    kind: explorer
    name: lines
    params:
      m: 2
      b: -1
    caption: Move m and b on y = mx + b to inspect the tangent line y = 2x − 1.
- label: Alternate form at a fixed point a
  text: 'Instead of writing x + h, you can let a moving input x approach a fixed number a: f''(a) = lim_{x → a} [[f(x) − f(a)|x − a]]. Both formulas measure the exact same limit of secant slopes.'
- label: Differentiability implies continuity, not the reverse
  text: 'If a function is **differentiable** at a, it must be continuous there: for h ≠ 0, write f(a + h) − f(a) = h · [[f(a + h) − f(a)|h]]; as h → 0, the first factor tends to 0 and the difference quotient tends to the finite number f''(a), so f(a + h) − f(a) → 0 · f''(a) = 0, giving lim_{h → 0} f(a + h) = f(a). The reverse fails at sharp corners (like |x| at 0), cusps (like x^{2/3} at 0), and vertical tangents (like ∛x at 0), where the difference quotient fails to approach a single finite number.'
  visual:
    kind: graph
    params:
      fn: abs
      a: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 4
      points:
      - - 0
        - 0
        - corner at (0, 0)
    caption: y = |x| is unbroken at 0, yet its left slope (−1) and right slope (+1) disagree.
```

## Ways to say and write it

```quarry-forms
words: f prime of x equals the limit as h goes to zero of f of x plus h minus f of x, all over h
sentence: The derivative f'(x) is the limit of the average rate of change over the signed change in input h (an interval of width |h| between x and x + h) as h approaches 0.
math:
- f'(x) = lim_{h → 0} [[f(x + h) − f(x)|h]]
- '[[dy|dx]]'
- y = f(a) + f'(a)(x − a)
analogy: Measuring average speed over shorter nonzero stopwatch intervals (such as 1 second, 0.01 second, and 0.0001 second, never dividing by 0) to see the limit the speeds approach as the interval length approaches 0.
```

## Strategy

```quarry-strategy
title: Choosing the limit method for a difference quotient
steps:
- 'Classify the formula inside f(x + h) − f(x): polynomial, rational, square root, piecewise or absolute value, or trigonometric.'
- Use direct algebraic cancellation (expanding, common denominators, or radical conjugates) when it removes the h in the denominator; otherwise evaluate one-sided limits or apply a special trig limit.
- Confirm that a single finite two-sided limit exists as h → 0 before concluding f is differentiable at x.
flow:
- ask: After algebraic simplification for h ≠ 0, is the resulting expression continuous at h = 0?
  "yes": Substitute h = 0 directly (this handles polynomials, rational functions with nonzero denominator at x, and √{u(x)} when u is algebraic with u(x) > 0).
  "no": Evaluate lim_{h → 0} using one-sided limits, special trig limits, or product-of-limits factoring. For a general differentiable radicand u with u(x) > 0, rationalizing gives [[u(x + h) − u(x)|h]] · [[1|√{u(x + h)} + √{u(x)}]] → [[u'(x)|2√{u(x)}]]. Where a radicand vanishes or a formula splits into branches (such as a corner, cusp, or vertical tangent like ∛x at x = 0, whose quotient [[∛h|h]] = [[1|h^{2/3}]] grows without bound), evaluate the left-hand and right-hand limits separately to check whether they share a single finite value.
```

## Common mistakes

```quarry-counter
- wrong: The tangent line to y = x² at (2, 4) is y − 4 = 2x(x − 2).
  why: "2x is the slope function, not a constant slope; multiplying by (x − 2) creates a parabola instead of a line."
  right: 'Evaluate f''(2) = 4 first: y − 4 = 4(x − 2), or y = 4x − 4.'
- wrong: For f(x) = x², f(x + h) = x² + h.
  why: The entire input (x + h) must be squared, not x alone.
  right: f(x + h) = (x + h)² = x² + 2xh + h².
```

## Tips

- After simplifying f(x + h) − f(x) for any polynomial, every remaining term must contain h; if a term without h survives, check your sign distribution.
- Always verify your tangent line by confirming both that it passes through (a, f(a)) and that its slope equals f'(a).

## Reminders

```quarry-remind
- skill: The difference quotient
  text: The average rate of change from x to x + h is [[f(x + h) − f(x)|h]] with h ≠ 0.
- skill: Limit laws and the Squeeze Theorem
  text: Rewrite [[0|0]] forms by factoring, conjugates, or common denominators before applying limit laws, and use the Squeeze Theorem when outer bounds pinch a harder limit to one value.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/ladder/rung-1-linear-function
  title: 'Rung 1: limit definition on a linear function'
  q: Use the limit definition to find g'(x) for g(x) = −4x + 11.
  steps:
  - do: Form [[g(x + h) − g(x)|h]] = [[−4(x + h) + 11 − (−4x + 11)|h]] = [[−4h|h]].
    because: Both −4x and 11 cancel cleanly in the numerator.
  - do: 'Cancel h (for h ≠ 0) and take the limit: lim_{h → 0} (−4) = −4.'
    because: Since h ≠ 0 inside the difference quotient, [[−4h|h]] simplifies to the constant −4, whose limit as h → 0 is −4.
  a: g'(x) = −4
  check: The line y = −4x + 11 has constant slope −4 everywhere.
- id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/ladder/rung-2-reciprocal-function
  title: 'Rung 2: limit definition on 1/x'
  q: Use the limit definition to find g'(x) for g(x) = [[1|x]] (x ≠ 0).
  steps:
  - do: 'Combine the numerator: [[1|x + h]] − [[1|x]] = [[x − (x + h)|x(x + h)]] = [[−h|x(x + h)]].'
    because: A common denominator exposes the factor of h.
  - do: 'Divide by h and take the limit: lim_{h → 0} [[−1|x(x + h)]] = −[[1|x²]].'
    because: After canceling h, letting h → 0 replaces x + h with x.
  a: g'(x) = −[[1|x²]]
  check: At x = 2, g'(2) = −[[1|4]] = −0.25; from x = 2 to 2.01, ([[1|2.01]] − 0.5) ÷ 0.01 ≈ −0.2488.
- id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/ladder/rung-3-square-root-at-a-point
  title: 'Rung 3: alternate form on a square root'
  q: Use f'(a) = lim_{x → a} [[f(x) − f(a)|x − a]] to find p'(6) for p(x) = √{x + 3}.
  steps:
  - do: Set up p'(6) = lim_{x → 6} [[√{x + 3} − 3|x − 6]] and multiply top and bottom by √{x + 3} + 3.
    because: p(6) = √{9} = 3, and multiplying by the conjugate removes the root in the top.
  - do: Simplify to lim_{x → 6} [[(x + 3) − 9|(x − 6)(√{x + 3} + 3)]] = lim_{x → 6} [[1|√{x + 3} + 3]] = [[1|6]].
    because: x − 6 cancels cleanly, leaving √{9} + 3 = 6 in the denominator.
  a: '[[1|6]]'
  check: At x = 6.0601, √{9.0601} = 3.01, giving [[3.01 − 3|0.0601]] ≈ 0.1664 ≈ [[1|6]].
```

## Flash cards

```quarry-flash
- id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/flash/derivative
  q: derivative
  a: The limit of the difference quotient lim_{h → 0} [[f(x + h) − f(x)|h]], giving the instantaneous rate of change and tangent slope at x.
- id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/flash/tangent-line
  q: tangent line
  a: When f'(a) exists as a finite number, the nonvertical straight line through (a, f(a)) with slope f'(a) that best approximates the curve near x = a (a curve can also have a vertical tangent line x = a where no finite derivative exists).
- id: calculus-1/derivatives-and-differentiation-rules/limit-definition-of-the-derivative/flash/differentiable
  q: differentiable
  a: Having a finite two-sided derivative f'(a) at a point x = a, which means the tangent line L(x) = f(a) + f'(a)(x − a) is the first-order linear approximation to f at a (the error |f(x) − L(x)| shrinks faster than |x − a| as x → a, even if f is not smooth throughout a surrounding interval).
```
