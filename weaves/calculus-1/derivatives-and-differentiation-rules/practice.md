---
id: df639e1e-a900-5e29-80e3-ccf74b7ea68c
slug: practice
title: 'Derivatives and differentiation rules: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/derivatives-and-differentiation-rules
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Derivatives and differentiation rules: practice

## Worked examples

```quarry-examples
- id: calculus-1/derivatives-and-differentiation-rules/example/product-rule-with-exponential-and-polynomial
  title: Product Rule with an exponential and polynomial
  q: Find f'(x) and f''(x) for f(x) = (x² − 3x)e^{x}.
  steps:
  - do: 'Apply the Product Rule to f(x) = (x² − 3x)e^{x}: f''(x) = (2x − 3)e^{x} + (x² − 3x)e^{x}.'
    because: Differentiate the first factor times the second, plus the first factor times the derivative of e^{x} (which is e^{x}).
  - do: 'Factor out e^{x}: f''(x) = (x² − x − 3)e^{x}.'
    because: Collecting like polynomial terms before differentiating again keeps the algebra clean.
  - do: 'Differentiate f''(x) with the Product Rule: f''''(x) = (2x − 1)e^{x} + (x² − x − 3)e^{x} = (x² + x − 4)e^{x}.'
    because: Applying the Product Rule a second time gives the second derivative.
  a: |-
    f'(x) = (x² − x − 3)e^{x}
    f''(x) = (x² + x − 4)e^{x}
  check: Writing f(x) = x²e^{x} − 3xe^{x} and applying the Product Rule term by term confirms f'(x) = (x² + 2x − 3x − 3)e^{x} = (x² − x − 3)e^{x} and f''(x) = (x² + x − 4)e^{x}; at x = 0, the difference quotients [[f(0.001) − f(0)|0.001]] ≈ −3.002 and [[f'(0.001) − f'(0)|0.001]] ≈ −4.0015 match f'(0) = −3 and f''(0) = −4.
- id: calculus-1/derivatives-and-differentiation-rules/example/implicit-tangent-on-cubic-curve
  title: Finding horizontal tangents on an implicit cubic curve
  q: Find [[dy|dx]] for the cubic curve x³ − 3x + y² − 2y = 6, and locate every point on the curve where the tangent line is horizontal.
  steps:
  - do: 'Differentiate both sides with respect to x: 3x² − 3 + 2y [[dy|dx]] − 2 [[dy|dx]] = 0.'
    because: Completing the square gives (y − 1)² = 7 + 3x − x³, which defines smooth local branches y = 1 ± √{7 + 3x − x³} wherever 7 + 3x − x³ > 0 (where y ≠ 1). Apply the Power Rule to x³ − 3x and the Chain Rule to y² − 2y.
  - do: 'Factor out [[dy|dx]] and solve: (2y − 2)[[dy|dx]] = 3 − 3x², so [[dy|dx]] = [[3(1 − x²)|2(y − 1)]] (where y ≠ 1).'
    because: Grouping all [[dy|dx]] terms isolates the derivative linearly.
  - do: 'Set the numerator equal to 0: 3(1 − x²) = 0 gives x = 1 or x = −1.'
    because: A horizontal tangent requires [[dy|dx]] = 0 with a nonzero denominator (y ≠ 1).
  - do: 'Substitute x = 1 into the original curve: 1 − 3 + y² − 2y = 6 gives y² − 2y − 8 = (y − 4)(y + 2) = 0, so y = 4 or y = −2. Substitute x = −1: −1 + 3 + y² − 2y = 6 gives y² − 2y − 4 = 0, so y = 1 ± √{5}.'
    because: Every candidate must lie on the original equation x³ − 3x + y² − 2y = 6; at all four points y ≠ 1, so the denominator 2(y − 1) is nonzero.
  a: |-
    [[dy|dx]] = [[3(1 − x²)|2(y − 1)]] (for y ≠ 1)
    Horizontal tangents at (1, 4), (1, −2), (−1, 1 + √{5}), and (−1, 1 − √{5}).
  check: Rewriting the curve as y = 1 ± √{7 + 3x − x³} shows the radicand g(x) = 7 + 3x − x³ has g'(x) = 3 − 3x² = 0 at x = ±1, with g(1) = 9 (giving y = 1 ± 3 = 4, −2) and g(−1) = 5 (giving y = 1 ± √{5}).
- id: calculus-1/derivatives-and-differentiation-rules/example/chain-rule-with-logarithm
  title: Differentiating a logarithm of a trig expression
  q: Differentiate g(x) = ln(3 + cos(2x)).
  steps:
  - do: Outer layer ln(u) gives [[1|u]] · u' = [[1|3 + cos(2x)]] · [[d|dx]](3 + cos(2x)).
    because: The Chain Rule multiplies [[1|u]] by the derivative of the inside u = 3 + cos(2x).
  - do: 'Differentiate 3 + cos(2x): 0 + (−sin(2x)) · 2 = −2 sin(2x).'
    because: cos(2x) is itself a composite function with inner derivative 2.
  - do: 'Combine the factors: g''(x) = [[−2 sin(2x)|3 + cos(2x)]].'
    because: Substituting the inner derivative (3 + cos(2x))' = −2 sin(2x) into the Chain Rule product [[1|3 + cos(2x)]] · (−2 sin(2x)) produces [[−2 sin(2x)|3 + cos(2x)]]; because 3 + cos(2x) >= 2 > 0 everywhere, the formula is defined for all real x.
  a: g'(x) = [[−2 sin(2x)|3 + cos(2x)]]
  check: At x = [[π|4]], the formula gives g'([[π|4]]) = −[[2|3]] ≈ −0.6667; evaluating g(x) = ln(3 + cos(2x)) gives [[g([[π|4]] + 0.001) − g([[π|4]])|0.001]] ≈ −0.6669, matching −[[2|3]].
```

## Traps

```quarry-traps
- Claiming (f · g)' = f' · g' instead of using the Product Rule f'g + fg'.
- Reversing the subtraction in the Quotient Rule and writing [[fg' − f'g|g²]], which flips the sign of the entire derivative.
- Applying the Power Rule to an exponential function such as 2^{x} and writing x · 2^{x − 1} instead of 2^{x} ln 2.
- Forgetting to multiply by the inner derivative g'(x) when using the Chain Rule.
- Forgetting to multiply by [[dy|dx]] when differentiating through y during implicit differentiation (or forgetting the Product Rule on product terms like 2xy), or leaving a right-hand constant nonzero instead of 0.
- Using degrees instead of radians in trigonometric derivatives (the formulas (sin x)' = cos x and (cos x)' = −sin x require radians).
```

## Quick checks

```quarry-quick
- id: calculus-1/derivatives-and-differentiation-rules/quick/power-rule-polynomial
  q: Find f'(x) for f(x) = 5x⁴ − 3x² + 9.
  a: "20x³ − 6x."
- id: calculus-1/derivatives-and-differentiation-rules/quick/power-rule-negative-exponent
  q: Differentiate g(x) = [[4|x³]].
  a: Rewrite as 4x^{−3}; g'(x) = −12x^{−4} = −[[12|x⁴]].
- id: calculus-1/derivatives-and-differentiation-rules/quick/product-rule-basic
  q: Differentiate y = x³ sin x.
  a: "3x² sin x + x³ cos x."
- id: calculus-1/derivatives-and-differentiation-rules/quick/exponential-and-log
  q: Differentiate h(x) = 6e^{x} − 5 ln x.
  a: "6e^{x} − [[5|x]]."
- id: calculus-1/derivatives-and-differentiation-rules/quick/chain-rule-exp
  q: Differentiate y = e^{4x − 1}.
  a: "4e^{4x − 1}."
- id: calculus-1/derivatives-and-differentiation-rules/quick/inverse-trig-arctan
  q: Differentiate y = arctan(5x).
  a: '[[5|1 + 25x²]].'
- id: calculus-1/derivatives-and-differentiation-rules/quick/differentiability-vs-continuity
  q: 'True or false: if a function is continuous at x = 0, it must be differentiable at x = 0.'
  a: False; f(x) = |x| is continuous at x = 0 yet has no derivative there.
```
