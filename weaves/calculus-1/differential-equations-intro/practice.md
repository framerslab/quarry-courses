---
id: ab72dcfc-2fda-5135-9d21-2814c449decc
slug: practice
title: 'Introductory differential equations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/differential-equations-intro
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Introductory differential equations: practice

## Worked examples

```quarry-examples
- id: calculus-1/differential-equations-intro/example/separable-polynomial-ivp
  title: Solve a separable initial value problem and verify by substitution
  q: Solve the initial value problem [[dy|dx]] = [[2x|y²]] with y(0) = 3, and verify that your solution satisfies both the equation and the initial condition.
  steps:
  - do: 'Separate variables by multiplying both sides by y² dx: y² dy = 2x dx.'
    because: Multiplying both sides by y² is valid on the original equation's domain y ≠ 0, which contains the initial value y = 3; multiplying by dx then separates the differentials for integration.
  - do: 'Integrate both sides: ∫ y² dy = ∫ 2x dx gives [[y³|3]] = x² + C, so y³ = 3x² + K (writing K = 3C).'
    because: By the reverse power rule, ∫ y² dy = [[y³|3]] + C_{left} (checking [[d|dy]]([[y³|3]]) = y²) and ∫ 2x dx = x² + C_{right} (checking [[d|dx]](x²) = 2x); one combined constant C = C_{right} − C_{left} then absorbs both indefinite integration constants.
  - do: 'Apply y(0) = 3: 3³ = 3(0)² + K gives K = 27. Take the cube root: y(x) = (3x² + 27)^{1/3}.'
    because: Substituting (0, 3) determines K = 27. Because y ↦ y³ is strictly increasing (one-to-one) on all real numbers, y³ = 3x² + 27 has exactly one real value of y for each x, so taking the real cube root yields the unique real solution y(x) = (3x² + 27)^{1/3}.
  - do: 'Verify: [[dy|dx]] = [[1|3]](3x² + 27)^{−2/3} · 6x = [[2x|(3x² + 27)^{2/3}]] = [[2x|y²]], and y(0) = 27^{1/3} = 3.'
    because: Both the differential equation and the starting point hold identically.
  a: y(x) = (3x² + 27)^{1/3}.
  check: For all real x, 3x² + 27 >= 27 > 0 so y(x) = (3x² + 27)^{1/3} ≠ 0, y'(x) = [[2x|(3x² + 27)^{2/3}]] = [[2x|y²]] throughout (−∞, ∞), and y(0) = 27^{1/3} = 3.
- id: calculus-1/differential-equations-intro/example/exponential-growth-model
  title: Predict a population from a proportional growth law
  q: A bacterial culture grows according to [[dP|dt]] = kP. It starts at P(0) = 500 cells and reaches P(4) = 1500 cells after 4 hours. Find P(t) and the population at t = 8 hours.
  steps:
  - do: 'Separate and integrate for P > 0: [[1|P]] dP = k dt gives ln P = kt + C₁, so P(t) = P₀ e^{kt}.'
    because: Exponentiating turns additive constant C₁ into the multiplicative initial size P₀.
  - do: Plug in P(0) = 500 to get P(t) = 500 e^{kt}.
    because: At t = 0, e^{0} = 1 so P₀ equals the initial count.
  - do: 'Plug in P(4) = 1500: 500 e^{4k} = 1500 gives e^{4k} = 3, so k = [[ln 3|4]] ≈ 0.2747 per hour.'
    because: A second measurement determines the growth rate constant k.
  - do: 'Evaluate at t = 8: P(8) = 500 e^{8k} = 500(e^{4k})² = 500 · 3² = 4500 cells.'
    because: Rewriting e^{8k} as (e^{4k})² keeps the answer exact without decimal rounding.
  a: P(t) = 500 · 3^{t/4} = 500 e^{(ln 3)t/4}, and P(8) = 4500 cells.
  check: Differentiating P(t) = 500 e^{(ln 3)t/4} gives P'(t) = [[ln 3|4]] P(t) (solving [[dP|dt]] = kP with k = [[ln 3|4]]), and substitution gives P(0) = 500, P(4) = 1500, and P(8) = 4500.
  visual:
    kind: fntable
    params:
      in: t (hours)
      out: P(t) cells
      x:
      - "0"
      - "4"
      - "8"
      - "12"
      "y":
      - "500"
      - "1500"
      - "4500"
      - "13500"
      eval:
      - "8"
    caption: Under [[dP|dt]] = kP, equal 4-hour steps multiply the population by the same factor 3.
- id: calculus-1/differential-equations-intro/example/newtons-cooling
  title: Model cooling with Newton's Law of Cooling
  q: A pot of soup at 92°C sits in a 20°C kitchen and cools at rate [[dT|dt]] = −k(T − 20). After 10 minutes its temperature is 56°C. Find T(t) and its temperature after 20 minutes.
  steps:
  - do: 'Note equilibrium T = 20 (room temperature). For T > 20, separate: [[1|T − 20]] dT = −k dt.'
    because: Dividing by T − 20 is valid while the soup remains warmer than 20°C.
  - do: 'Integrate: ln(T − 20) = −kt + C₁ gives T(t) = 20 + A e^{−kt}. Initial condition T(0) = 92 sets A = 92 − 20 = 72.'
    because: For T > 20, exponentiating ln(T − 20) = −kt + C₁ gives T − 20 = e^{C₁} e^{−kt} = A e^{−kt} (with A = e^{C₁} > 0), and setting t = 0 with T(0) = 92 gives e^{C₁} = 92 − 20 = 72.
  - do: 'Use T(10) = 56: 56 = 20 + 72 e^{−10k} gives 36 = 72 e^{−10k}, so e^{−10k} = [[1|2]] and k = [[ln 2|10]].'
    because: Excess temperature above room temperature drops by half (72°C to 36°C) in 10 minutes.
  - do: 'At t = 20: T(20) = 20 + 72(e^{−10k})² = 20 + 72 · [[1|4]] = 38°C.'
    because: Another 10 minutes halves the excess temperature again, from 36°C down to 18°C above 20°C.
  a: T(t) = 20 + 72([[1|2]])^{t/10}, and T(20) = 38°C.
  check: Differentiating T(t) = 20 + 72 e^{−(ln 2)t/10} gives T'(t) = −[[ln 2|10]] · 72 e^{−(ln 2)t/10} = −[[ln 2|10]](T − 20), with T(0) = 92°C, T(10) = 56°C, and T(20) = 38°C.
```

## Traps

```quarry-traps
- Adding + C at the very end (y = e^{kt} + C) instead of right after integrating (ln|y| = kt + C₁ ⇒ y = A e^{kt}).
- Trying to separate an additive equation like [[dy|dx]] = x + y directly in (x, y) as dy − y = x dx; direct separation in the original variables applies only to products or quotients f(x) h(y) (whereas substituting u = x + y turns y' = x + y into the separable equation u' = 1 + u).
- Dropping the negative branch when removing absolute value in |y| = e^{C₁} e^{x²} while the initial condition has y₀ < 0.
- Dividing by h(y) without recording constant equilibrium solutions where h(y) = 0.
- Reading horizontal dashes in a slope field as y = 0 instead of [[dy|dx]] = 0.
```

## Quick checks

```quarry-quick
- id: calculus-1/differential-equations-intro/quick/verify-exp
  q: Verify whether y = 5e^{3x} is a solution to [[dy|dx]] = 3y.
  a: 'Yes: [[dy|dx]] = 15e^{3x} = 3(5e^{3x}) = 3y.'
- id: calculus-1/differential-equations-intro/quick/equilibria
  q: Find all constant equilibrium solutions of [[dy|dt]] = y² − 9.
  a: Set y² − 9 = 0 to get y = 3 and y = −3.
- id: calculus-1/differential-equations-intro/quick/slope-at-point
  q: In the slope field for [[dy|dx]] = x − 2y, what is the slope at (4, 1)?
  a: "4 − 2(1) = 2."
- id: calculus-1/differential-equations-intro/quick/separable-check
  q: Is [[dy|dx]] = x² + y² separable?
  a: No. In any product f(x) h(y), the ratio of rates at two fixed x-values is constant in y wherever defined, whereas for x² + y² at x = 1 and x = 2, the ratio [[1 + y²|4 + y²]] changes from [[1|4]] at y = 0 to [[2|5]] at y = 1.
- id: calculus-1/differential-equations-intro/quick/sep-ivp-root
  q: Solve [[dy|dx]] = [[1|2y]] with y(0) = 4.
  a: "2y dy = dx gives y² = x + C; y(0) = 4 sets C = 16, so y = √{x + 16} on the maximal solution interval (−16, ∞) (positive root to match y(0) = 4; at x = −16, y = 0 makes [[1|2y]] undefined)."
- id: calculus-1/differential-equations-intro/quick/half-life-quick
  q: A sample with half-life 6 hours starts at 80 grams. How many grams remain after 18 hours?
  a: "18 hours equals 3 half-lives, leaving 80 · ([[1|2]])³ = 10 grams."
```
