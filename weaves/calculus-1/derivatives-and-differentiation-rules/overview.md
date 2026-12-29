---
id: e40449a8-10b8-5c24-96ab-9b18c6227798
slug: overview
title: Derivatives and differentiation rules
version: "1.0.0"
contentType: reference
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
  lessons:
  - limit-definition-of-the-derivative
  - power-product-and-quotient-rules
  - derivatives-of-trig-exponential-and-log-functions
  - the-chain-rule-and-implicit-differentiation
---

# Derivatives and differentiation rules

## The story

A derivative turns a limit of average rates of change into an exact instantaneous slope at a single point. This unit builds the derivative from the difference quotient, unlocks fast algebraic shortcuts through the power, product, and quotient rules, establishes the derivatives of trigonometric, exponential, and logarithmic functions, and handles composite, implicit, and inverse relationships with the Chain Rule.

## In picture-book words

```quarry-eli5
text: |-
  Your car's odometer and watch tell you an average speed over an hour, such as 60 miles per hour, even if you stopped at traffic lights and sped onto a highway. Your speedometer shows how fast you are moving at one instant. Calculus captures that exact instantaneous rate by taking average speeds over shorter and shorter time windows and letting the window shrink to zero.

  The **derivative** extends that idea to any changing quantity, tracking both how fast it changes and whether it is rising or falling. On a graph, it gives the slope of the **tangent line** matching the curve's steepness at a single point. First we compute derivatives directly with a limit so we see why each rule works; then we build fast rules that differentiate almost any formula in seconds.
visual:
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
    - -2
    - 10
    compare:
      fn: line
      m: 4
      c: -4
    points:
    - - 2
      - 4
      - tangent at (2, 4)
  caption: At (2, 4), the dashed tangent line y = 4x − 4 matches the exact steepness of y = x².
```

## The plan

```quarry-plan
know:
- The derivative f'(x) is lim_{h → 0} [[f(x + h) − f(x)|h]], the instantaneous rate of change and tangent slope.
- Differentiability at x = a implies continuity at x = a, yet continuity alone does not imply differentiability (corners, cusps, vertical tangents).
- 'Power Rule: [[d|dx]](x^{n}) = n x^{n − 1} (for every real n and x > 0, extending to all real x for positive integers n and all x ≠ 0 for negative integers n; constants have derivative 0). Product Rule: (fg)'' = f''g + fg''. Quotient Rule: ([[f|g]])'' = [[f''g − fg''|g²]] where g(x) ≠ 0.'
- 'Chain Rule: if g is differentiable at x and f is differentiable at g(x), then [[d|dx]][f(g(x))] = f''(g(x)) · g''(x); differentiate the outer function at the inner expression, then multiply by the inner derivative.'
- 'Implicit differentiation treats y as a differentiable function of x: differentiate each term with respect to x using the rule matching its structure (such as the Product or Quotient Rule on products or quotients of x and y, or the Chain and Sum Rules on compositions like sin(x + y)) and multiply by [[dy|dx]] whenever differentiating through y.'
rebuild:
- The derivatives of tan x, cot x, sec x, and csc x from sin x and cos x using the Quotient Rule.
- General exponential and log derivatives from e^{x} and ln x via a^{x} = e^{x ln a} and log_{a} x = [[ln x|ln a]].
- Inverse function derivative (f^{−1})'(b) = [[1|f'(a)]] (for f continuous and one-to-one on an open interval containing a, with f(a) = b and f'(a) ≠ 0) via reciprocal difference quotients and the Chain Rule on f(f^{−1}(x)) = x.
sheet:
- (sin x)' = cos x, (cos x)' = −sin x, (tan x)' = sec² x, (cot x)' = −csc² x, (sec x)' = sec x tan x, (csc x)' = −csc x cot x.
- (e^{x})' = e^{x}, (a^{x})' = a^{x} ln a (a > 0), (ln x)' = [[1|x]] (x > 0), (log_{a} x)' = [[1|x ln a]] (x > 0, a > 0, a ≠ 1).
- (arcsin x)' = [[1|√{1 − x²}]] (−1 < x < 1), (arccos x)' = −[[1|√{1 − x²}]] (−1 < x < 1), (arctan x)' = [[1|1 + x²]] (all real x).
devices:
- 'Quotient Rule: low d-high minus high d-low, over low squared.'
- The three trigonometric functions starting with c (cos, cot, and csc) carry negative signs in their derivatives.
- 'Chain Rule: peel the onion from the outside in, multiplying by each inside derivative.'
```

## Refreshers

```quarry-refresh
id: calculus-1/derivatives-and-differentiation-rules/refresh/negative-and-fractional-exponents
title: Rewriting roots and reciprocals as exponents
plain: 'The Power Rule acts directly on x^{n}, so rewriting roots and denominators as exponents turns messy fractions into single power terms. For x ≠ 0, a reciprocal flips the sign of an integer exponent: [[1|x^{n}]] = x^{−n}. A root turns into a fractional exponent: √{x} = x^{1/2} (for x >= 0) and ∛x = x^{1/3} (for all real x), with x > 0 ensuring every rational power is real. Picture converting mixed coins into cents so every piece adds in the same unit.'
why: 'For positive real bases x > 0, exponent laws extend to all rational exponents so that x^{a} · x^{b} = x^{a + b} holds consistently: x^{n} · x^{−n} = x⁰ = 1 (valid for any x ≠ 0 when n is an integer), and (x^{1/2})² = x¹ = x (where √{x} = x^{1/2} allows x >= 0, while the reciprocal [[1|√{x}]] = x^{−1/2} in the worked steps requires x > 0).'
steps:
- 'The problem: rewrite [[5|x³]] − [[2|√{x}]] as a sum of power terms c · x^{n}.'
- 'Move x³ out of the denominator by negating its exponent: [[5|x³]] = 5x^{−3}.'
- 'Write √{x} as x^{1/2}, then move it out of the denominator by negating its exponent: [[2|√{x}]] = 2x^{−1/2}.'
- 'Combine the rewritten terms: 5x^{−3} − 2x^{−1/2}.'
- 'Check at x = 4: [[5|64]] − [[2|2]] = [[5|64]] − 1, and 5(4^{−3}) − 2(4^{−1/2}) = [[5|64]] − 2([[1|2]]) = [[5|64]] − 1.'
tryit:
- id: calculus-1/derivatives-and-differentiation-rules/refresh/negative-and-fractional-exponents/try/rewrite-reciprocal-root
  q: Write [[7|x⁴]] using a negative exponent.
  a: "7x^{−4}."
- id: calculus-1/derivatives-and-differentiation-rules/refresh/negative-and-fractional-exponents/try/rewrite-cube-root-squared
  q: For x > 0, write (∛x)² as a fractional power of x.
  a: x^{2/3}.
counter:
- wrong: '[[1|3x²]] = 3x^{−2}.'
  why: The coefficient 3 is in the denominator too, so it stays [[1|3]], not 3.
  right: '[[1|3x²]] = [[1|3]]x^{−2}.'
tips:
- Keep constant denominators in front as a fraction before negating the variable's exponent.
- 'Subtracting 1 from a negative exponent makes it more negative: −2 − 1 = −3, not −1.'
visual:
  kind: mapping
  params:
    pairs:
    - - "5/x³"
      - "5x⁻³"
    - - √x
      - x^(1/2)
    - - "2/√x"
      - "2x^(−1/2)"
    ok: true
  caption: Rewriting roots and reciprocals maps each term to the power form c · x^{n} ready for the Power Rule.
```

```quarry-refresh
id: calculus-1/derivatives-and-differentiation-rules/refresh/spotting-inside-and-outside-functions
title: Decomposing a composite function
plain: 'A composite function f(g(x)) runs an inside rule g first and feeds its output into an outside rule f. Before applying the Chain Rule, name the inside expression u = g(x) and the outer shell y = f(u). Think of a wrapped gift: the outer layer is what you touch first when peeling back the layers.'
why: Every step of the Chain Rule matches one layer of a composition; missing an inside layer drops a factor from the derivative.
steps:
- 'The problem: decompose y = cos(5x² − 1) into an outer function f(u) and an inner function u = g(x).'
- 'Ask what is computed first on x: square x, multiply by 5, subtract 1, giving u = 5x² − 1.'
- 'Replace that whole inner block with u to read the outer rule: y = cos(u).'
- 'Check by substituting back: f(g(x)) = cos(5x² − 1), the original expression.'
tryit:
- id: calculus-1/derivatives-and-differentiation-rules/refresh/spotting-inside-and-outside-functions/try/decompose-power-chain
  q: Name the inner u and outer f(u) for y = (3x + 7)⁵.
  a: u = 3x + 7 and f(u) = u⁵.
- id: calculus-1/derivatives-and-differentiation-rules/refresh/spotting-inside-and-outside-functions/try/decompose-exp-chain
  q: Name the inner u and outer f(u) for y = e^{−4x}.
  a: u = −4x and f(u) = e^{u}.
counter:
- wrong: In y = sin² x, the outer function is sin(u) and the inner function is u = x².
  why: sin² x means (sin x)², which takes sine first and squares the result.
  right: Inner u = sin x, outer f(u) = u².
tips:
- Rewrite sin^{n}(x) as (sin x)^{n} before naming inner and outer functions.
- Always test your decomposition by substituting u back into f(u).
visual:
  kind: compose
  params:
    x: x
    inner: u = 5x² − 1
    mid: u
    outer: y = cos u
    out: cos(5x² − 1)
  caption: Reading a composition from left to right identifies the inner u before the outer shell.
```

## Vocabulary

```quarry-vocab
- id: calculus-1/derivatives-and-differentiation-rules/term/derivative
  term: derivative
  pronunciation: duh-RIV-uh-tiv
  plain: The limit of the difference quotient lim_{h → 0} [[f(x + h) − f(x)|h]], giving the instantaneous rate of change and tangent slope at x.
  like: A car's speedometer giving a real-time physical estimate of your instantaneous speed at one moment.
  example: For f(x) = x², the derivative is f'(x) = 2x.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -2
      - 3
      yr:
      - -1
      - 9
      compare:
        fn: line
        m: 2
        c: -1
      points:
      - - 1
        - 1
        - f'(1) = 2
    caption: The derivative f'(1) = 2 is the slope of the tangent line at (1, 1).
- id: calculus-1/derivatives-and-differentiation-rules/term/tangent-line
  term: tangent line
  pronunciation: TAN-junt lyne
  plain: When f'(a) exists as a finite number, the nonvertical straight line through (a, f(a)) with slope f'(a) that best approximates the curve near x = a (a curve can also have a vertical tangent line x = a where no finite derivative exists).
  like: A straight beam balanced flush against a curved hill at one point.
  example: At (1, 1), the tangent line to y = x² is y = 2x − 1.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: -1
      xr:
      - -1
      - 3
      yr:
      - -3
      - 5
      marks:
      - slope
      points:
      - - 1
        - 1
        - (1, 1)
    caption: A tangent line carries the point (1, 1) and the instantaneous slope m = 2.
- id: calculus-1/derivatives-and-differentiation-rules/term/differentiable
  term: differentiable
  pronunciation: dif-uh-REN-shuh-bul
  plain: Having a finite two-sided derivative f'(a) at a point x = a, which means the tangent line L(x) = f(a) + f'(a)(x − a) is the first-order linear approximation to f at a (the error |f(x) − L(x)| shrinks faster than |x − a| as x → a, even if f is not smooth throughout a surrounding interval).
  like: A bent metal wire with no sharp kink or sudden vertical drop.
  example: f(x) = |x| is continuous at x = 0 but not differentiable there because of its sharp corner.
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
        - not differentiable
    caption: The sharp corner of y = |x| at (0, 0) has slope −1 on the left and +1 on the right.
- id: calculus-1/derivatives-and-differentiation-rules/term/product-rule
  term: Product Rule
  pronunciation: PROD-ukt rool
  plain: 'The rule for differentiating a product of two differentiable functions: (f · g)'' = f'' · g + f · g''.'
  like: Measuring the two new strips along the right and top edges of a growing rectangle.
  example: For (x² + 1)(x³ − 2), the derivative is (2x)(x³ − 2) + (x² + 1)(3x²) = 5x⁴ + 3x² − 4x.
  visual:
    kind: area
    params:
      rows:
      - g
      - Δg
      cols:
      - f
      - Δf
      cells:
      - - f·g
        - g·Δf
      - - f·Δg
        - Δf·Δg
    caption: Dividing the area change by Δx gives g·(Δf/Δx) + f·(Δg/Δx) + (Δf·Δg)/Δx; as Δx → 0, the corner term vanishes and the two strip rates tend to gf' + fg'.
- id: calculus-1/derivatives-and-differentiation-rules/term/chain-rule
  term: Chain Rule
  pronunciation: chayn rool
  plain: 'The rule for differentiating a composite function: if g is differentiable at x and f is differentiable at g(x), then [[d|dx]][f(g(x))] = f''(g(x)) · g''(x).'
  like: 'Three meshed gears in a chain: gear A drives gear B at rate g''(x) and gear B drives gear C at rate f''(u) (with u = g(x)), so gear C turns at the product f''(g(x)) · g''(x) of the two successive gear ratios.'
  example: For (3x + 1)⁴, the derivative is 4(3x + 1)³ · 3 = 12(3x + 1)³.
  visual:
    kind: compose
    params:
      x: x
      inner: u = 3x + 1
      mid: "3x + 1"
      outer: y = u⁴
      out: (3x + 1)⁴
    caption: Composing u = 3x + 1 with y = u⁴ produces (3x + 1)⁴; the Chain Rule multiplies the outer rate 4u³ by the inner rate 3.
- id: calculus-1/derivatives-and-differentiation-rules/term/implicit-differentiation
  term: implicit differentiation
  pronunciation: im-PLIS-it dif-uh-ren-shee-AY-shun
  plain: Differentiating both sides of an equation in x and y with respect to x using the rules matching each term's structure (such as the Product or Quotient Rule on products or quotients of x and y, or the Chain and Sum Rules on compositions like sin(x + y)) and multiplying by [[dy|dx]] whenever differentiating through y via the Chain Rule.
  like: Finding the slope along a circular track without splitting it into top and bottom halves.
  example: From x² + y² = 25, 2x + 2y [[dy|dx]] = 0 gives [[dy|dx]] = −[[x|y]] wherever y ≠ 0 (at (±5, 0), the circle has vertical tangents).
  visual:
    kind: circle
    params:
      deg: 53
      show:
      - radius
      - arc
      labels:
        r: "5"
        theta: θ
    caption: At about 53° on x² + y² = 25 (the point (3, 4)), implicit differentiation gives tangent slope −[[x|y]] = −[[3|4]].
- id: calculus-1/derivatives-and-differentiation-rules/term/higher-order-derivative
  term: higher-order derivative
  pronunciation: HY-er OR-der duh-RIV-uh-tiv
  plain: The result of differentiating a function repeatedly, such as the second derivative f''(x), which measures how fast the slope itself changes.
  like: 'How quickly a car heading straight forward picks up or loses speed: velocity tracks how fast position changes, and acceleration tracks how fast velocity changes.'
  example: For f(x) = x⁴, f'(x) = 4x³ and f''(x) = 12x².
  visual:
    kind: mapping
    params:
      pairs:
      - - f(x) = x⁴
        - f'(x) = 4x³
      - - f'(x) = 4x³
        - f''(x) = 12x²
      ok: true
    caption: Differentiating once maps f(x) = x⁴ to its first derivative f'(x) = 4x³, and differentiating again maps f'(x) = 4x³ to the second derivative f''(x) = 12x².
```
