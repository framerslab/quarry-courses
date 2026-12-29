---
id: "4a26de78-a06b-5c86-8347-78dedcf9f4d1"
slug: practice
title: 'Integration and the Fundamental Theorem: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/integration-and-the-fundamental-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Integration and the Fundamental Theorem: practice

## Worked examples

```quarry-examples
- id: calculus-1/integration-and-the-fundamental-theorem/example/riemann-and-trapezoid
  title: Compare Midpoint and Trapezoidal estimates to the exact integral
  q: Approximate ∫_{0}^{4} (x² + 1) dx using n = 4 equal subintervals with both the Midpoint Rule M_{4} and the Trapezoidal Rule T_{4}, then compare both to the exact value.
  steps:
  - do: Find strip width Δx = [[4 − 0|4]] = 1, partitioning [0, 4] into [0, 1], [1, 2], [2, 3], and [3, 4].
    because: Equal subintervals of width Δx = [[b − a|n]] let you factor Δx outside the sum.
  - do: 'Evaluate f(x) = x² + 1 at midpoints 0.5, 1.5, 2.5, and 3.5 to get 1.25, 3.25, 7.25, and 13.25; sum them: M_{4} = 1 · (1.25 + 3.25 + 7.25 + 13.25) = 25.'
    because: The Midpoint Rule sets each rectangle's height at the midpoint of its strip.
  - do: 'Use endpoint heights 1, 2, 5, 10, and 17 for the Trapezoidal Rule: T_{4} = [[1|2]](1 + 2(2) + 2(5) + 2(10) + 17) = [[52|2]] = 26.'
    because: Interior endpoints sit on two adjacent trapezoids and receive weight 2, while outer endpoints receive weight 1.
  - do: 'Evaluate exactly with FTC Part 2: [ [[x³|3]] + x ]_{0}^{4} = [[64|3]] + 4 = [[76|3]] ≈ 25.333.'
    because: Because [[d|dx]]([[x³|3]] + x) = x² + 1 and x² + 1 is continuous on [0, 4], FTC Part 2 evaluates the integral exactly as [[76|3]]. Since f(x) = x² + 1 is concave up (f''(x) = 2 > 0), each secant lies above the curve so the trapezoids overestimate (T_{4} = 26), while each midpoint tangent lies below the curve and has the same integral over its strip as the midpoint rectangle so the midpoint rectangles underestimate (M_{4} = 25).
  a: M_{4} = 25, T_{4} = 26, and the exact value is [[76|3]] ≈ 25.333.
  check: On each unit strip [k, k + 1], the exact integral is k² + k + [[4|3]] while the midpoint strip is k² + k + [[5|4]] (short by [[1|12]]) and the trapezoid is k² + k + [[3|2]] (over by [[1|6]]); across 4 strips, M_{4} = [[76|3]] − [[1|3]] = 25 and T_{4} = [[76|3]] + [[2|3]] = 26.
  visual:
    kind: fntable
    params:
      in: x
      out: x² + 1
      x:
      - "0"
      - "1"
      - "2"
      - "3"
      - "4"
      "y":
      - "1"
      - "2"
      - "5"
      - "10"
      - "17"
    caption: Endpoint heights of x² + 1 on [0, 4] feed directly into the Trapezoidal Rule.
- id: calculus-1/integration-and-the-fundamental-theorem/example/ftc-chain-and-usub
  title: Differentiate an integral bound and evaluate a definite u-substitution
  q: (a) Find g'(x) when g(x) = ∫_{2}^{x³} √{t² + 5} dt. (b) Evaluate ∫_{0}^{2} 6x(x² + 1)² dx by changing limits.
  steps:
  - do: 'For part (a), apply FTC Part 1 with Chain Rule on upper bound u = x³: g''(x) = √{(x³)² + 5} · [[d|dx]](x³).'
    because: Because √{t² + 5} is continuous everywhere, FTC Part 1 differentiates the accumulation function F(u) = ∫_{2}^{u} √{t² + 5} dt with respect to its upper limit u, giving F'(u) = √{u² + 5}, and the Chain Rule multiplies by the derivative of the upper bound u(x) = x³, namely 3x².
  - do: 'Simplify: g''(x) = 3x² √{x^{6} + 5}.'
    because: (x³)² = x^{6} and [[d|dx]](x³) = 3x²; the constant lower bound 2 drops out.
  - do: 'For part (b), let u = x² + 1 so du = 2x dx and 6x dx = 3 du. Convert limits: x = 0 gives u = 1; x = 2 gives u = 5.'
    because: Translating x, dx, and both endpoints removes x from the definite integral.
  - do: 'Integrate in u: ∫_{1}^{5} 3u² du = [ u³ ]_{1}^{5} = 125 − 1 = 124.'
    because: With updated u-limits, FTC Part 2 finishes the calculation without restoring x.
  a: (a) g'(x) = 3x² √{x^{6} + 5}; (b) 124.
  check: For (a), factoring [[g(x + h) − g(x)|h]] as ([[1|(x + h)³ − x³]] ∫_{x³}^{(x + h)³} √{t² + 5} dt) · [[(x + h)³ − x³|h]] sends the average integrand to √{x^{6} + 5} and the endpoint rate to 3x², giving 3x² √{x^{6} + 5}. For (b), expanding 6x(x² + 1)² = 6x^{5} + 12x³ + 6x integrates to [ x^{6} + 3x^{4} + 3x² ]_{0}^{2} = 64 + 48 + 12 = 124.
- id: calculus-1/integration-and-the-fundamental-theorem/example/washer-volume
  title: Find a solid's volume with the washer method
  q: Find the volume of the solid formed by rotating the region bounded by y = √{x} and y = x around the x-axis.
  steps:
  - do: Solve √{x} = x to get x = x², so x(x − 1) = 0 and the curves meet at x = 0 and x = 1.
    because: The intersection x-coordinates determine the integration interval [0, 1].
  - do: 'Test x = 0.25: √{0.25} = 0.5 > 0.25, so outer radius R(x) = √{x} and inner radius r(x) = x.'
    because: Because √{x} and x are continuous and never intersect inside (0, 1), their order cannot switch there, so one interior test confirms √{x} stays farther from the rotation axis y = 0 (outer rim) across all of (0, 1).
  - do: 'Set up the washer integral: V = π ∫_{0}^{1} ((√{x})² − x²) dx = π ∫_{0}^{1} (x − x²) dx.'
    because: Each thin ring slice perpendicular to the x-axis has cross-sectional area π(R² − r²).
  - do: 'Evaluate with FTC Part 2: V = π [ [[x²|2]] − [[x³|3]] ]_{0}^{1} = π([[1|2]] − [[1|3]]) = [[π|6]].'
    because: Both antiderivative terms equal 0 at x = 0, leaving π([[1|2]] − [[1|3]]).
  a: V = [[π|6]] cubic units.
  check: Rewriting the cross-sectional area as π([[1|4]] − (x − [[1|2]])²) and setting u = x − [[1|2]] gives 2π ∫_{0}^{1/2} ([[1|4]] − u²) du = 2π([[1|8]] − [[1|24]]) = [[π|6]], confirming the exact volume.
  visual:
    kind: graph
    params:
      fn: sqrt
      xr:
      - 0
      - 1.3
      yr:
      - 0
      - 1.3
      compare:
        fn: identity
      points:
      - - 0
        - 0
        - (0, 0)
      - - 1
        - 1
        - (1, 1)
    caption: Between x = 0 and x = 1, y = √x sits above y = x, setting outer radius √x and inner radius x.
```

## Traps

```quarry-traps
- 'Omitting + C on an indefinite integral: ∫ 4x³ dx = x^{4} + C represents the full vertical family, not x^{4} alone.'
- 'Confusing net displacement with total distance: ∫_{0}^{3} (3t² − 12) dt = −9 m, whereas total distance splits at t = 2 to give 16 + 7 = 23 m.'
- 'Forgetting the Chain Rule factor in FTC Part 1: [[d|dx]] ∫_{1}^{x²} cos(t) dt is 2x cos(x²), not cos(x²).'
- 'Mixing old x-limits with a new u-antiderivative: always convert x-bounds to u-bounds or restore x before plugging in endpoints.'
- 'Writing a washer area as π(R − r)² instead of π(R² − r²): always square outer and inner radii separately before subtracting.'
- 'Integrating (f(x) − g(x)) across an interior crossing without splitting: unless the integrand keeps absolute values as |f(x) − g(x)|, writing area as explicit top-minus-bottom (or right-minus-left) integrals requires splitting at every crossing into subintervals where curve order stays fixed.'
```

## Quick checks

```quarry-quick
- id: calculus-1/integration-and-the-fundamental-theorem/quick/poly-antideriv
  q: Find the general antiderivative ∫ (10x^{4} − 6x + 3) dx.
  a: "2x^{5} − 3x² + 3x + C."
- id: calculus-1/integration-and-the-fundamental-theorem/quick/right-riemann
  q: Estimate ∫_{0}^{4} (x + 1) dx using a Right Riemann sum R_{4} with n = 4 equal strips.
  a: Δx = 1 and right endpoints 1, 2, 3, 4 give R_{4} = 1 · (2 + 3 + 4 + 5) = 14.
- id: calculus-1/integration-and-the-fundamental-theorem/quick/ftc-part-1
  q: Find [[d|dx]] ∫_{5}^{x} [[1|t³ + 2]] dt.
  a: '[[1|x³ + 2]] for x > −∛2 by FTC Part 1 (at or below −∛2, the integration path from 5 reaches the discontinuity t = −∛2, so the ordinary definite integral is undefined).'
- id: calculus-1/integration-and-the-fundamental-theorem/quick/avg-value
  q: Find the average value of g(x) = 4x³ − 1 on [0, 2].
  a: '[[1|2 − 0]] ∫_{0}^{2} (4x³ − 1) dx = [[1|2]][ x^{4} − x ]_{0}^{2} = [[1|2]](16 − 2) = 7.'
- id: calculus-1/integration-and-the-fundamental-theorem/quick/exp-usub
  q: Evaluate ∫_{0}^{1} e^{4x} dx.
  a: '[[1|4]][ e^{4x} ]_{0}^{1} = [[e^{4} − 1|4]].'
- id: calculus-1/integration-and-the-fundamental-theorem/quick/area-curves
  q: Find the area enclosed between the parabola y = 6 − x² and the line y = x.
  a: They intersect where 6 − x² = x, giving x = −3 and x = 2 with 6 − x² ≥ x, so ∫_{−3}^{2} (6 − x − x²) dx = [ 6x − [[x²|2]] − [[x³|3]] ]_{−3}^{2} = [[22|3]] − (−[[27|2]]) = [[125|6]].
```
