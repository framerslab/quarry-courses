---
id: "49b09fe5-400d-5e30-9d58-db497dfd937d"
slug: the-fundamental-theorem-of-calculus
title: Fundamental Theorem of Calculus
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Fundamental Theorem of Calculus

## In plain words

Think of water pouring from a faucet into a bucket: the rate at which the running total climbs equals the faucet's flow rate at that instant. The **Fundamental Theorem of Calculus** makes this two-way link between derivatives and definite integrals exact. Part 1 says that differentiating an area-so-far function recovers the height of the curve itself. Part 2 says that you can evaluate a definite integral by finding any antiderivative F and computing F(b) − F(a), avoiding Riemann sums altogether.

Together with integral properties (zero width, bound reversal, and interval additivity), the **net change** theorem, displacement versus total distance, and average value turn accumulation into direct calculation.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  xr:
  - 0
  - 3.4
  yr:
  - 0
  - 10
  hlines:
  - 3
  points:
  - - 0
    - 0
    - (0, 0)
  - - 3
    - 9
    - (3, 9)
caption: Area under y = x² on [0, 3] equals 9, matching a 3-by-3 rectangle of average height 3.
```

![The graph of y = x² for x from 0 to 3.4.](./assets/diagrams/the-fundamental-theorem-of-calculus-picture-1.svg)

## Why it works

For any integrable function, the limit of Riemann sums defines and equals the exact definite integral, though evaluating that limit algebraically becomes difficult on most curves. The Fundamental Theorem of Calculus (Part 2) provides a direct shortcut whenever an antiderivative can be found and evaluated at the endpoints, while Part 1 gives exact derivatives of integral-defined functions.

## The rule

FTC Part 1: when f is continuous on an interval containing a and all nearby values of g(u) for u near x (with g(x) interior to that interval) and g is differentiable at x, [[d|dx]] ∫_{a}^{g(x)} f(t) dt = f(g(x)) g'(x). FTC Part 2: ∫_{a}^{b} f(x) dx = F(b) − F(a) when f is continuous on [a, b] and F' = f. Net Change: ∫_{a}^{b} F'(t) dt = F(b) − F(a) when F' is integrable on [a, b] (for instance continuous). Average value: f_{avg} = [[1|b − a]] ∫_{a}^{b} f(x) dx for integrable f and b > a.

## How to do it

1. To differentiate an integral with one variable bound and one constant bound, place the variable bound on top (swapping bounds with a minus sign if it starts on the bottom), substitute it into f, and multiply by its derivative; when both bounds vary from h(x) to g(x), split at a constant c in the interval of continuity and differentiate each piece to get f(g(x)) g'(x) − f(h(x)) h'(x), under the stated continuity and differentiability conditions.
2. To evaluate ∫_{a}^{b} f(x) dx, verify f is continuous on [a, b], find one antiderivative F(x), and compute F(b) − F(a).
3. For total distance, integrate |v(t)| directly using total distance = ∫_{a}^{b} |v(t)| dt. When [a, b] divides into finitely many constant-sign pieces, split at every boundary where v(t) changes sign, including both zeros where v(t) = 0 and jumps where v(t) switches sign, integrate v(t) on each piece, take absolute values, and add.
4. For average value on [a, b], compute ∫_{a}^{b} f(x) dx and divide by (b − a).

## Worked example

```quarry-example
id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/example
title: Displacement, total distance, and average velocity
q: A cart moves along a straight rail with velocity v(t) = 3t² − 12 meters per second on [0, 3]. Find (a) its displacement, (b) its total distance traveled, and (c) its average velocity on [0, 3].
steps:
- do: 'Find an antiderivative of v(t) = 3t² − 12: s(t) = t³ − 12t.'
  because: Differentiating t³ − 12t returns 3t² − 12.
- do: 'Compute displacement: ∫_{0}^{3} (3t² − 12) dt = [ t³ − 12t ]_{0}^{3} = (27 − 36) − 0 = −9 meters.'
  because: By the Net Change Theorem, integrating signed velocity gives net change in position.
- do: 'Solve v(t) = 0 on [0, 3]: 3t² − 12 = 0 gives t = 2. Split at t = 2: on [0, 2], s(2) − s(0) = −16; on [2, 3], s(3) − s(2) = −9 − (−16) = 7.'
  because: Velocity is zero at t = 2, strictly negative on [0, 2), and strictly positive on (2, 3], so the cart reverses direction at t = 2.
- do: 'Sum absolute legs for total distance: |−16| + |7| = 23 meters; compute average velocity: v_{avg} = [[−9|3 − 0]] = −3 meters per second.'
  because: Total distance integrates speed |v(t)|, while average velocity divides displacement by duration.
a: (a) Displacement −9 m; (b) total distance 23 m; (c) average velocity −3 m/s.
check: Signed legs sum to −16 + 7 = −9 m for displacement; integrating speed |v(t)| separately gives ∫_{0}^{2} (12 − 3t²) dt = 16 m and ∫_{2}^{3} (3t² − 12) dt = 7 m, totaling 16 + 7 = 23 m for distance; multiplying average velocity by duration gives (−3 m/s)(3 s) = −9 m, matching the net displacement.
```

## The trap

Applying FTC Part 2 across an infinite discontinuity inside [a, b], such as writing ∫_{−1}^{1} [[1|x²]] dx = [ −[[1|x]] ]_{−1}^{1} = −2 even though [[1|x²]] is always positive and undefined at x = 0.

## Other ways to see it

```quarry-ways
- label: 'Part 1: differentiating an accumulation function with Chain Rule'
  text: 'If A(x) = ∫_{a}^{x} f(t) dt measures signed area up to a moving right edge x, nudging x by a tiny width h adds a thin strip of approximate height f(x) and area f(x) · h, so the rate of area gain per unit width is A''(x) = f(x) (at a jump of f, A(x) can have a corner; at an interval endpoint only the matching one-sided derivative applies). When the upper bound is a differentiable function g(x), the Chain Rule multiplies by g''(x) under the rule''s continuity conditions: [[d|dx]] ∫_{a}^{g(x)} f(t) dt = f(g(x)) · g''(x).'
- label: 'Part 2: evaluating definite integrals and core integral properties'
  text: 'If f is continuous on [a, b] and F'' = f on [a, b], then ∫_{a}^{b} f(x) dx = F(b) − F(a). By Part 1, the accumulation function A(x) = ∫_{a}^{x} f(t) dt is continuous on [a, b] and satisfies A''(x) = f(x) = F''(x) on (a, b), so by the Mean Value Theorem A(x) = F(x) + C for a constant C on [a, b]. Evaluating at x = a gives 0 = A(a) = F(a) + C, so C = −F(a) and ∫_{a}^{b} f(x) dx = A(b) = F(b) − F(a); any other antiderivative F(x) + k gives the same result because k cancels in (F(b) + k) − (F(a) + k). Core rules hold for all integrable functions: ∫_{a}^{a} f = 0, swapping bounds negates the integral, and ∫_{a}^{c} f + ∫_{c}^{b} f = ∫_{a}^{b} f.'
- label: Net Change Theorem, total distance, and average value
  text: 'Writing Part 2 as ∫_{a}^{b} F''(t) dt = F(b) − F(a) states the Net Change Theorem whenever F'' is integrable on [a, b] (continuity of F'' is a sufficient introductory assumption): integrating a rate gives net change. For motion with integrable velocity, ∫_{a}^{b} v(t) dt gives displacement while ∫_{a}^{b} |v(t)| dt gives total distance. For integrable f on [a, b] with b > a, dividing ∫_{a}^{b} f(x) dx by (b − a) yields the average value f_{avg}.'
  visual:
    kind: area
    params:
      rows:
      - f_{avg}
      cols:
      - b − a
      cells:
      - - ∫_{a}^{b} f(x) dx
    caption: Average height f_{avg} times width (b − a) equals the exact integral ∫_{a}^{b} f(x) dx.
```

## Ways to say and write it

```quarry-forms
words: for a continuous integrand, differentiating an accumulation integral recovers the integrand (times g'(x) for a differentiable bound g), and evaluating a definite integral subtracts an antiderivative at the bounds
sentence: For continuous integrands, the Fundamental Theorem of Calculus makes differentiation and integration inverse operations.
math:
- '[[d|dx]] ∫_{a}^{g(x)} f(t) dt = f(g(x)) g''(x)'
- ∫_{a}^{b} f(x) dx = F(b) − F(a) (f continuous on [a, b], F' = f)
- f_{avg} = [[1|b − a]] ∫_{a}^{b} f(x) dx (f integrable, b > a)
analogy: Finding a hike's net elevation change by subtracting starting altitude from ending altitude instead of summing every uphill and downhill step along the trail.
```

## Strategy

```quarry-strategy
title: Selecting Part 1 vs Part 2 and handling variable bounds
steps:
- 'If a problem asks for [[d|dx]] of an integral with x in a limit, apply FTC Part 1 directly instead of integrating first only when the integrand depends solely on the dummy variable t (not on x). When x also appears inside the integrand, FTC Part 1 does not apply directly: split or factor any x-only piece out of the integral and use the Product Rule before applying FTC Part 1; if x cannot be separated from t, evaluate the integral directly when the methods taught can compute it (general non-separable parameter integrals lie outside this lesson''s scope).'
- If a problem asks for a number ∫_{a}^{b} f(x) dx, check continuity on [a, b] and apply FTC Part 2.
flow:
- ask: Do both the lower bound h(x) and upper bound g(x) depend on x?
  "yes": 'Pick a constant c in the interval of continuity and split: ∫_{h(x)}^{g(x)} f(t) dt = ∫_{c}^{g(x)} f(t) dt − ∫_{c}^{h(x)} f(t) dt, giving f(g(x)) g''(x) − f(h(x)) h''(x) under the rule''s hypotheses.'
  "no": Move the variable bound g(x) to the top (adding a minus sign if flipped) and apply f(g(x)) g'(x) under the rule's hypotheses (watch for jump discontinuities of f, where the derivative of the accumulation integral can fail to exist).
```

## Common mistakes

```quarry-counter
- wrong: If ∫_{0}^{4} v(t) dt = 0, then the object remained at rest across [0, 4].
  why: For v(t) = t − 2, displacement is 0, yet the object moved 2 units backward and 2 units forward for total distance 4.
  right: Zero integral means net displacement is 0; the object can travel back and forth and return to its starting position.
- wrong: Differentiating ∫_{x}^{x²} f(t) dt gives f(x²) − f(x).
  why: Splitting at c gives ∫_{c}^{x²} f(t) dt − ∫_{c}^{x} f(t) dt, and the upper bound x² requires a Chain Rule factor 2x.
  right: Under the rule's continuity conditions, the derivative is 2x f(x²) − f(x).
```

## Tips

- Always scan [a, b] for vertical asymptotes or denominator zeros before applying FTC Part 2.
- Wrap F(a) in parentheses when evaluating F(b) − F(a) so subtraction distributes over every term.

## Reminders

```quarry-remind
- skill: Antiderivatives and Riemann sums
  text: FTC Part 2 computes the exact Riemann-sum limit using one antiderivative subtraction.
- skill: Chain Rule and implicit differentiation
  text: By the Chain Rule, differentiating a composite function gives [[d|dx]] F(g(x)) = F'(g(x)) g'(x); when F is an accumulation integral, F' = f.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/ladder/rung-1-eval-ftc2
  title: 'Rung 1: evaluating a definite integral with FTC Part 2'
  q: Evaluate ∫_{1}^{4} (6√{x} − 2) dx.
  steps:
  - do: Rewrite 6√{x} as 6x^{1/2} and find antiderivative F(x) = 4x^{3/2} − 2x.
    because: "6 · [[2|3]]x^{3/2} = 4x^{3/2}, and differentiating returns 6x^{1/2} − 2."
  - do: Compute F(4) − F(1) = (4(8) − 8) − (4(1) − 2) = 24 − 2 = 22.
    because: "4^{3/2} = (√{4})³ = 8."
  a: "22."
  check: Differentiating F(x) = 4x^{3/2} − 2x gives F'(x) = 4 · [[3|2]]x^{1/2} − 2 = 6√{x} − 2, and the endpoint values are F(4) = 4(8) − 8 = 24 and F(1) = 4(1) − 2 = 2, giving F(4) − F(1) = 24 − 2 = 22.
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/ladder/rung-2-lower-var-bound
  title: 'Rung 2: FTC Part 1 with variable lower bound'
  q: Find [[d|dx]] ∫_{x}^{7} sin(t²) dt.
  steps:
  - do: 'Swap the limits and insert a minus sign: −∫_{7}^{x} sin(t²) dt.'
    because: By the bound-reversal property ∫_{a}^{b} f(t) dt = −∫_{b}^{a} f(t) dt, swapping the limits introduces a minus sign and places the variable x in the upper bound where FTC Part 1 applies.
  - do: Differentiate directly to get −sin(x²).
    because: The integrand sin(t²) is continuous everywhere.
  a: −sin(x²).
  check: For every x, the change from x to x + h is ∫_{x + h}^{7} sin(t²) dt − ∫_{x}^{7} sin(t²) dt = −∫_{x}^{x + h} sin(t²) dt; dividing by h and letting h → 0 gives −sin(x²) by continuity of sin(t²).
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/ladder/rung-3-average-value
  title: 'Rung 3: average value on a closed interval'
  q: Find the average value of f(x) = e^{x} on [0, ln 5].
  steps:
  - do: 'Evaluate the integral: ∫_{0}^{ln 5} e^{x} dx = [ e^{x} ]_{0}^{ln 5} = e^{ln 5} − e^{0} = 5 − 1 = 4.'
    because: e^{x} is its own antiderivative and e^{ln 5} = 5.
  - do: 'Divide by interval length ln 5 − 0: f_{avg} = [[4|ln 5]].'
    because: Average value divides total integral by width (b − a).
  a: '[[4|ln 5]] ≈ 2.485.'
  check: Multiplying the claimed average [[4|ln 5]] by the interval width ln 5 recovers the accumulated integral 4 = e^{ln 5} − e^{0}, and [[4|ln 5]] ≈ 2.485 lies between 1 and 5.
```

## Flash cards

```quarry-flash
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/flash/fundamental-theorem-of-calculus
  q: Fundamental Theorem of Calculus
  a: For f continuous on [a, b], Part 1 gives [[d|dx]] ∫_{a}^{x} f(t) dt = f(x) for a < x < b, and Part 2 gives ∫_{a}^{b} f(x) dx = F(b) − F(a) for an antiderivative F of f.
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/flash/net-change
  q: net change
  a: Total change F(b) − F(a) of a quantity over [a, b], found by integrating its integrable (for instance continuous) rate ∫_{a}^{b} F'(t) dt.
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/flash/ftc-part-1-moving-bound
  q: How do you differentiate ∫_{a}^{g(x)} f(t) dt when the upper limit is a differentiable function g(x)?
  a: 'Under FTC Part 1''s continuity conditions, substitute g(x) into f and multiply by g''(x): f(g(x)) g''(x).'
- id: calculus-1/integration-and-the-fundamental-theorem/the-fundamental-theorem-of-calculus/flash/average-value-of-a-function
  q: How do you compute the average value f_{avg} of an integrable function f on [a, b] (with b > a)?
  a: 'Divide the definite integral by the interval width: f_{avg} = [[1|b − a]] ∫_{a}^{b} f(x) dx.'
```
