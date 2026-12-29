---
id: "1593b853-7f8b-55c3-88a1-e6c63177a9dd"
slug: practice
title: 'Applications of derivatives: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/applications-of-derivatives
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Applications of derivatives: practice

## Worked examples

```quarry-examples
- id: calculus-1/applications-of-derivatives/example/lhopital-on-product-form
  title: Converting 0 · ∞ into a L'Hopital fraction
  q: Evaluate lim_{x → 0^{+}} x ln x using L'Hopital's Rule.
  steps:
  - do: 'Check the form: as x → 0^{+}, x → 0 and ln x → −∞, giving the indeterminate product 0 · (−∞).'
    because: L'Hopital's Rule requires a quotient [[0|0]] or [[∞|∞]], so we must rewrite the product as a fraction first.
  - do: Rewrite x ln x as [[ln x|1/x]] = [[ln x|x^{−1}]], which has form [[−∞|∞]].
    because: Rewriting x ln x as [[ln x|x^{−1}]] produces a [[−∞|∞]] form whose numerator and denominator derivatives, [[1|x]] and −[[1|x²]], divide to simplify algebraically to −x (whereas placing ln x in the denominator as [[x|(ln x)^{−1}]] would produce a more complicated (ln x)^{−2} factor).
  - do: 'Differentiate numerator and denominator separately: lim_{x → 0^{+}} [[1/x|−x^{−2}]] = lim_{x → 0^{+}} (−x) = 0.'
    because: Both ln x and [[1|x]] are differentiable on (0, 1) (a punctured right-hand neighborhood of 0) and the denominator derivative −[[1|x²]] is nonzero throughout (0, 1), which licenses L'Hopital's Rule; dividing [[1|x]] by −[[1|x²]] then simplifies to −x, which approaches 0 as x → 0^{+}.
  a: "0"
  check: 'Independent check without L''Hopital: for u ≥ 1, h(u) = u − 1 − ln u satisfies h(1) = 0 and h''(u) = 1 − [[1|u]] ≥ 0, so h is nondecreasing and ln u ≤ u − 1. For 0 < x ≤ 1, setting u = [[1|√{x}]] ≥ 1 gives −[[1|2]] ln x ≤ [[1|√{x}]] − 1 < [[1|√{x}]], so 0 ≤ −x ln x ≤ 2√{x}; since 2√{x} → 0 as x → 0^{+}, the Squeeze Theorem verifies lim_{x → 0^{+}} x ln x = 0 (illustrated by 0.001 · ln(0.001) ≈ −0.0069 and 0.00001 · ln(0.00001) ≈ −0.000115).'
- id: calculus-1/applications-of-derivatives/example/closed-interval-extrema
  title: Absolute extrema on a closed interval
  q: Find the absolute maximum and absolute minimum of f(x) = 2x³ − 3x² − 12x + 5 on [−2, 3].
  steps:
  - do: Find critical numbers from f'(x) = 6x² − 6x − 12 = 6(x − 2)(x + 1) = 0, giving x = −1 and x = 2.
    because: Because f is a polynomial, it is continuous on [−2, 3] and differentiable throughout (−2, 3) (so there are no interior inputs where f' is undefined); hence solving f'(x) = 0 gives all interior critical numbers, x = −1 and x = 2, both inside (−2, 3).
  - do: 'Evaluate f at endpoints and critical numbers: f(−2) = 1, f(−1) = 12, f(2) = −15, and f(3) = −4.'
    because: Continuity on the closed interval [−2, 3] ensures via the Extreme Value Theorem that absolute extrema are attained, while Fermat's theorem implies any interior extremum of this differentiable polynomial must occur where f'(x) = 0; therefore both global extrema appear among these four candidate values.
  - do: 'Compare outputs: absolute maximum is 12 at x = −1; absolute minimum is −15 at x = 2.'
    because: The preceding step established that the four candidates {−2, −1, 2, 3} exhaust all possible locations of absolute extrema on [−2, 3], and comparing their outputs {1, 12, −15, −4} shows that 12 is the largest (the absolute maximum) and −15 is the smallest (the absolute minimum).
  a: |-
    Absolute max: 12 at x = −1
    Absolute min: −15 at x = 2
  check: 'Verify all four candidates: f(−2) = 2(−8) − 3(4) − 12(−2) + 5 = 1, f(−1) = −2 − 3 + 12 + 5 = 12, f(2) = 16 − 12 − 24 + 5 = −15, and f(3) = 2(27) − 3(9) − 36 + 5 = −4; thus 12 is the absolute maximum and −15 is the absolute minimum on [−2, 3].'
- id: calculus-1/applications-of-derivatives/example/minimum-cost-cylindrical-can
  title: Minimizing surface area for a fixed cylinder volume
  q: A closed cylindrical can must hold 16π cm³ of liquid. Find the radius r and height h that minimize its total surface area S = 2πr² + 2πrh.
  steps:
  - do: Use the volume constraint πr²h = 16π to express h = [[16|r²]] (for r > 0).
    because: Eliminating h writes total surface area as a function of r alone.
  - do: 'Substitute into surface area: S(r) = 2πr² + 2πr([[16|r²]]) = 2πr² + 32πr^{−1}.'
    because: Rewriting [[1|r]] as r^{−1} prepares for the Power Rule.
  - do: 'Differentiate and set to 0: S''(r) = 4πr − [[32π|r²]] = 0 gives 4πr³ = 32π, so r³ = 8 and r = 2 cm; then h = [[16|4]] = 4 cm.'
    because: The lone positive critical point is r = 2 cm, and S''(r) = 4π + [[64π|r³]] > 0 for all r > 0, proving a global minimum.
  a: r = 2 cm, h = 4 cm (minimum surface area 24π cm²)
  check: For all r > 0, S(r) − 24π = 2πr² + [[32π|r]] − 24π = [[2π(r³ − 12r + 16)|r]] = [[2π(r − 2)²(r + 4)|r]] ≥ 0, with equality if and only if r = 2 (giving h = 4), which verifies the unique global minimum 24π cm² (illustrated by S(1) = 34π and S(4) = 40π).
```

## Traps

```quarry-traps
- Plugging snapshot numbers into a related-rates equation before taking [[d|dt]], which turns variables into constants with derivative 0.
- Claiming an object is speeding up whenever acceleration a(t) > 0, forgetting that v < 0 with a > 0 means slowing down.
- Applying L'Hopital's Rule to a fraction whose separate numerator and denominator limits do not give [[0|0]] or [[∞|∞]] (such as [[2|1]], or without checking differentiability and g' ≠ 0 near the target), producing a false answer.
- 'Confusing L''Hopital''s Rule with the Quotient Rule: L''Hopital takes [[f''(x)|g''(x)]], whereas differentiating [[f|g]] takes [[f''g − fg''|g²]].'
- Assuming every point where f''(c) = 0 is an inflection point (for f(x) = x⁴, f''(0) = 0 yet concavity stays up on both sides).
- Finding a critical point in optimization and skipping the verification step that confirms it is a maximum rather than a minimum.
```

## Quick checks

```quarry-quick
- id: calculus-1/applications-of-derivatives/quick/speeding-up-condition
  q: A particle has velocity v(3) = −4 m/s and acceleration a(3) = −2 m/s². Is it speeding up or slowing down at t = 3?
  a: Speeding up, because velocity and acceleration share the same (negative) sign.
- id: calculus-1/applications-of-derivatives/quick/related-rates-square
  q: A square metal plate expands uniformly as its side length s grows at 3 mm/s. How fast is its area A = s² increasing when s = 8 mm?
  a: '[[dA|dt]] = 2s [[ds|dt]] = 2(8)(3) = 48 mm²/s.'
- id: calculus-1/applications-of-derivatives/quick/linearization-cube
  q: Write the linearization L(x) of g(x) = ∛x at a = 8.
  a: g(8) = 2 and g'(x) = [[1|3]] x^{−2/3} gives g'(8) = [[1|12]], so L(x) = 2 + [[1|12]](x − 8).
- id: calculus-1/applications-of-derivatives/quick/lhopital-basic
  q: Evaluate lim_{x → 0} [[e^{3x} − 1|x]] using L'Hopital's Rule.
  a: Form is [[0|0]]; differentiating top and bottom gives lim_{x → 0} [[3e^{3x}|1]] = 3.
- id: calculus-1/applications-of-derivatives/quick/critical-numbers-quadratic
  q: Find all critical numbers of f(x) = x² − 8x + 15.
  a: f'(x) = 2x − 8 = 0 gives x = 4.
- id: calculus-1/applications-of-derivatives/quick/second-derivative-test
  q: If f'(5) = 0 and f''(5) = −7, what does the Second Derivative Test conclude at x = 5?
  a: f has a strict local maximum at x = 5, because f'(5) = 0 and f''(5) = −7 < 0 satisfy the Second Derivative Test.
- id: calculus-1/applications-of-derivatives/quick/mvt-average-slope
  q: For h(x) = 2x² − 5x on [1, 5], what value of c in (1, 5) satisfies h'(c) = [[h(5) − h(1)|5 − 1]]?
  a: "4c − 5 = [[25 − (−3)|4]] = 7, so 4c = 12 and c = 3."
```
