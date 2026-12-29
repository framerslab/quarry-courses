---
id: "3b1826fa-0e63-5e6f-b5cb-ce2f1e5b626b"
slug: linear-approximation-newtons-method-and-lhopital
title: Linearization, Newton, and L'Hopital
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Linearization, Newton, and L'Hopital

## In plain words

On a gently curving path, walking straight along your current heading for a few steps keeps you close to the actual trail. In the same way, close to any point x = a where a curve is differentiable, the graph hugs its tangent line, and that local straightness powers three calculus tools.

**Linearization** replaces the curve near a with its tangent line L(x) = f(a) + f'(a)(x − a) to estimate nearby values, while differentials dy = f'(x) dx estimate how small measurement errors propagate.

**Newton's method** solves f(x) = 0 by repeatedly following the tangent line to the x-axis. When f has a continuous second derivative near a simple root (where f' ≠ 0) and the initial guess starts close enough, the iterates converge rapidly; a poor start, such as x_{0} = 0 for f(x) = x³ − 2x + 2 (which cycles 0 → 1 → 0), can cycle or fail to converge.

**L'Hopital's Rule** resolves [[0|0]] and [[∞|∞]] indeterminate limits by replacing the ratio of two vanishing or unbounded quantities with the ratio of their local slopes, f'(x) and g'(x), under the rule's hypotheses.

## Picture

```quarry-visual
kind: graph
params:
  fn: sqrt
  a: 1
  h: 0
  k: 0
  xr:
  - 0
  - 9
  yr:
  - 0
  - 4
  compare:
    fn: line
    m: 0.25
    c: 1
  points:
  - - 4
    - 2
    - tangent (4, 2)
caption: The tangent line L(x) = 0.25x + 1 hugs y = √x near (4, 2) and sits slightly above the concave-down curve.
```

![The graph of y = √x for x from 0 to 9, solid, beside y = 0.25x + 1, dashed.](./assets/diagrams/linear-approximation-newtons-method-and-lhopital-picture-1.svg)

![The graph of y = √x for x from 0 to 9, solid, beside y = 0.25x + 1, dashed.](./assets/diagrams/linear-approximation-newtons-method-and-lhopital-picture-2.svg)

## Why it works

1. Linearization: Zooming in on a differentiable curve makes it look straight, because f(x) = f(a) + f'(a)(x − a) + error where the error shrinks faster than |x − a|. That is why the tangent line gives accurate local estimates near a.

2. Newton's method: Setting the tangent line f(x_{n}) + f'(x_{n})(x − x_{n}) = 0 and dividing by f'(x_{n}) ≠ 0 solves for the tangent line's x-intercept x_{n + 1} = x_{n} − [[f(x_{n})|f'(x_{n})]]. A step can overshoot or move farther from a root of f (as in the 0 → 1 → 0 cycle), but for a sufficiently smooth function near a simple root (f'(r) ≠ 0), starting close enough makes the iterates converge quadratically.

3. L'Hopital's Rule (direct [[0|0]] tangent-line argument): When f and g are differentiable at a with f(a) = g(a) = 0 and g'(a) ≠ 0, rewriting [[f(x)|g(x)]] = [[(f(x) − f(a))/(x − a)|(g(x) − g(a))/(x − a)]] yields lim_{x → a} [[f(x)|g(x)]] = [[f'(a)|g'(a)]] (the height ratio of two tangent lines through (a, 0) equals their slope ratio). Continuity of f' and g' at a is a sufficient condition for lim_{x → a} [[f'(x)|g'(x)]] to equal [[f'(a)|g'(a)]]. The general proof covering arbitrary [[0|0]], [[∞|∞]], and x → ±∞ cases uses Cauchy's Mean Value Theorem and is worked out in the explanation section of the next lesson once the Mean Value Theorem is established.

## The rule

Linearization: L(x) = f(a) + f'(a)(x − a); differential: dy = f'(x) dx. Newton's method: x_{n + 1} = x_{n} − [[f(x_{n})|f'(x_{n})]] (when f'(x_{n}) ≠ 0). L'Hopital's Rule: suppose f and g are differentiable on a punctured interval around a (or the relevant one-sided or infinite interval) with g'(x) ≠ 0 there, lim_{x → a} f(x) and lim_{x → a} g(x) give the indeterminate form [[0|0]] or [[∞|∞]] (either sign on ∞), and lim_{x → a} [[f'(x)|g'(x)]] exists as a finite number or ±∞; then lim_{x → a} [[f(x)|g(x)]] = lim_{x → a} [[f'(x)|g'(x)]].

## How to do it

1. For linear approximation, choose a convenient nearby anchor a where f(a) and f'(a) are exact, build L(x) = f(a) + f'(a)(x − a), and evaluate at the target x.
2. For estimating measurement error with differentials, use the measured input value a as the anchor, take the possible input measurement deviation as dx, compute dy = f'(a) dx, and estimate the maximum output error magnitude as |f'(a)| · |dx|_{max}.
3. For Newton's method updates: choose an initial guess x_{0} near the root. Before each step, check whether f(x_{n}) = 0 (if so, stop at that exact root); otherwise verify that f'(x_{n}) exists and is nonzero, and compute x_{n + 1} = x_{n} − [[f(x_{n})|f'(x_{n})]] until both step size |x_{n + 1} − x_{n}| and residual |f(x_{n + 1})| fall within your stopping tolerance.
4. Verify or recover from Newton's method: because small step size and residual do not by themselves bound distance to a root, check continuous f for a sign change on a small bracket [x_{n + 1} − δ, x_{n + 1} + δ] to confirm by IVT that a root lies within distance δ. A sign change cannot bracket an isolated even-multiplicity root by itself (such as f(x) = (x − 1)², where f stays nonnegative around x = 1); in that case inspect f directly (for instance factoring, solving f'(x) = 0 to locate candidate tangent roots and substituting each candidate into f to verify f(x) = 0, or checking an algebraic lower bound). If f(x_{n}) ≠ 0 and f'(x_{n}) is zero or does not exist (such as at a corner), or if iterates cycle or diverge, restart from a new initial guess or switch to bisection on a sign-changing bracket.
5. Bisection fallback procedure: pick an interval [a, b] where continuous f has opposite endpoint signs (f(a) and f(b) have opposite signs). Evaluate f at midpoint m = [[a + b|2]]; stop if f(m) = 0, otherwise compare the signs of f(a) and f(b) with f(m) and replace the endpoint whose value shares the sign of f(m). Repeat halving until the bracket width is at most 2δ, so its midpoint lies within distance δ of a root in [a, b] (if [a, b] has multiple roots, bisection need not converge to the same root Newton started toward).
6. For L'Hopital's Rule, determine the separate limits of numerator and denominator to verify [[0|0]] or [[∞|∞]], confirm f and g are differentiable near the target with g'(x) ≠ 0 away from it, differentiate top and bottom separately, simplify, and check whether the new limit exists.

## Worked example

```quarry-example
id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/example
title: Estimating √{4.12} by linear approximation
q: Use the linearization of f(x) = √{x} at a = 4 to estimate √{4.12}, and state whether the estimate is slightly high or low.
steps:
- do: 'Compute anchor value and slope: f(4) = √{4} = 2, f''(x) = [[1|2√{x}]], so f''(4) = [[1|4]] = 0.25.'
  because: a = 4 is close to 4.12 with an exact integer root √{4} = 2; rewriting √{x} = x^{1/2} and applying the Power Rule gives f'(x) = [[1|2]] x^{−1/2} = [[1|2√{x}]], so f'(4) = [[1|4]].
- do: 'Write L(x) = 2 + 0.25(x − 4) and substitute x = 4.12: L(4.12) = 2 + 0.25(0.12) = 2.03.'
  because: The tangent line climbs by 0.25 per unit across a step of 0.12.
- do: 'Square the estimate to check its direction: 2.03² = (2 + 0.03)² = 4 + 0.12 + 0.0009 = 4.1209 > 4.12, so 2.03 is a slight overestimate.'
  because: Since 2.03² = 4.1209 > 4.12 and √{x} increases for x > 0, taking square roots yields 2.03 > √{4.12}, confirming that the tangent-line estimate 2.03 is a slight overestimate.
a: √{4.12} ≈ 2.03 (slight overestimate).
check: Bracketing gives 2.0297² ≈ 4.11968 < 4.12 < 4.12009 ≈ 2.0298², confirming √{4.12} ≈ 2.02978; since f''(x) = −[[1|4]] x^{−3/2} < 0 for x > 0, the curve bends downward, so the tangent-line estimate 2.03 sits slightly above the true root.
```

## The trap

Applying L'Hopital's Rule to a quotient that is not in [[0|0]] or [[∞|∞]] form, whether on the first step or after a prior step resolves the indeterminacy. For example, in lim_{x → 1} [[x² − 1|x² − x]], the first L'Hopital step gives lim_{x → 1} [[2x|2x − 1]] = [[2|1]] = 2 directly; differentiating top and bottom a second time violates the indeterminate-form hypothesis and produces [[2|2]] = 1 instead of 2.

## Other ways to see it

```quarry-ways
- label: Local straightness of y = x² near x = 3
  text: 'Zooming in on y = x² at (3, 9), the tangent line L(x) = 9 + 6(x − 3) = 6x − 9 matches the parabola closely: at x = 3.1, L(3.1) = 9.60 versus 3.1² = 9.61 (an error of only 0.01, and an underestimate because x² curves upward).'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - 1
      - 5
      yr:
      - 0
      - 26
      compare:
        fn: line
        m: 6
        c: -9
      points:
      - - 3
        - 9
        - (3, 9)
    caption: Near (3, 9), y = x² sits slightly above its tangent line L(x) = 6x − 9.
- label: Why L'Hopital's Rule compares f'(x) to g'(x)
  text: Think of L'Hopital's Rule as comparing how fast numerator and denominator race toward 0 or ∞. For [[x³|x²]] near 0, both numerator and denominator vanish, yet differentiating once gives [[3x²|2x]] → 0 because x³ approaches 0 much faster than x².
- label: Handling other indeterminate forms
  text: Rewrite 0 · ∞ as a quotient by replacing one factor with its reciprocal, such as uv = [[u|1/v]] (where v ≠ 0), and verify L'Hopital's Rule hypotheses for the rewritten quotient. Rewrite ∞ − ∞ into a quotient using an algebraic rearrangement such as a common denominator, factoring, or multiplying by a conjugate, again verifying L'Hopital's hypotheses before differentiating. For 1^{∞}, 0⁰, or ∞⁰ with a positive base near the target, set y = f(x)^{g(x)}, compute L = lim ln y = lim g(x) ln f(x) (using L'Hopital's Rule only if this product can be rewritten as a quotient satisfying the rule's hypotheses), and convert back to lim y = e^{L} (or 0 if L = −∞, ∞ if L = ∞).
```

## Ways to say and write it

```quarry-forms
words: L of x equals f of a plus f prime of a times the difference x minus a.
sentence: Near a, the output of f changes by roughly the tangent slope f'(a) multiplied by the input step (x − a).
math:
- L(x) = f(a) + f'(a)(x − a)
- x_{n + 1} = x_{n} − [[f(x_{n})|f'(x_{n})]] (when f'(x_{n}) ≠ 0)
- 'Under L''Hopital''s hypotheses (f, g differentiable and g'' ≠ 0 on a punctured interval around a, form [[0|0]] or [[∞|∞]], and lim [[f''|g'']] finite or ±∞): lim_{x → a} [[f(x)|g(x)]] = lim_{x → a} [[f''(x)|g''(x)]]'
analogy: Dead reckoning on a gently curving path by walking straight along your current compass heading for a short distance.
```

## Strategy

```quarry-strategy
title: Applying L'Hopital's Rule
steps:
- Evaluate the separate limits lim_{x → a} f(x) and lim_{x → a} g(x) (do not rely on raw substitution if f or g is discontinuous, undefined at a, or tending to ±∞).
- Rewrite non-quotient indeterminate forms (products, differences, or powers) into [[0|0]] or [[∞|∞]] before applying L'Hopital's Rule.
- Differentiate numerator and denominator independently; if lim [[f'(x)|g'(x)]] exists (finite or ±∞), it equals the original limit; repeat only if the new quotient again satisfies L'Hopital's hypotheses.
flow:
- ask: Do the separate limits give [[0|0]] or [[∞|∞]], with f and g differentiable and g' ≠ 0 on a punctured interval near the target?
  "yes": Differentiate top and bottom separately to study lim [[f'(x)|g'(x)]]; if that limit is finite or ±∞, it equals the original limit.
  "no": Rewrite into a single quotient (or take ln y for indeterminate powers) if indeterminate; otherwise evaluate directly without L'Hopital's Rule.
```

## Common mistakes

```quarry-counter
- wrong: lim_{x → 1} [[x² + 1|x + 1]] = lim_{x → 1} [[2x|1]] = 2 by L'Hopital's Rule.
  why: At x = 1 the fraction is [[2|2]], not [[0|0]] or [[∞|∞]], so L'Hopital's Rule does not apply.
  right: Direct substitution gives [[1² + 1|1 + 1]] = [[2|2]] = 1.
```

## Tips

- Write the indeterminate form ([[0|0]] or [[∞|∞]]) beside every L'Hopital step so you never differentiate a determinate fraction.
- When f'(x_{n}) = 0, the Newton update divides by zero and is undefined (if f(x_{n}) ≠ 0, the horizontal tangent is parallel to the x-axis with no intercept; if f(x_{n}) = 0, it lies along the x-axis and x_{n} is already a root), so pick x_{0} away from flat spots where f' = 0.

## Reminders

```quarry-remind
- skill: Limit definition of the derivative
  text: The tangent line to y = f(x) at x = a is y = f(a) + f'(a)(x − a).
- skill: Limit laws and the Squeeze Theorem
  text: Direct limit laws evaluate limits when numerator and denominator have finite limits with nonzero denominator, and the Squeeze Theorem bounds oscillating products such as x² sin([[1|x]]) where L'Hopital's Rule does not apply.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/ladder/rung-1-differentials-error
  title: 'Rung 1: estimating error with differentials'
  q: A circular disk's radius is measured as r = 10 cm with a maximum error dr = ±0.05 cm. Use differentials to estimate the maximum error in its area A = πr².
  steps:
  - do: 'Compute the differential: dA = A''(r) dr = 2πr dr.'
    because: 'Multiplying a small change in radius Δr by the circumference 2πr estimates the resulting change in area: ΔA ≈ 2πr Δr (so dA = 2πr dr).'
  - do: 'Substitute r = 10 and |dr| = 0.05: the maximum differential magnitude is exactly |dA| = 2π(10)(0.05) = π cm² ≈ 3.14 cm² (signed dA = ±π cm²), which estimates the actual maximum area error of 1.0025π cm².'
    because: Multiplying 20π by 0.05 gives exactly π cm².
  a: π cm² (about 3.14 cm²; signed differential estimates −π cm² and +π cm²)
  check: 'Because A(r) = πr² is strictly increasing on [9.95, 10.05], its extreme deviations from A(10) occur at the endpoints: A(9.95) − A(10) = π(99.0025 − 100) = −0.9975π cm² and A(10.05) − A(10) = π(101.0025 − 100) = +1.0025π cm². Thus the exact maximum absolute error is 1.0025π cm² ≈ 3.149 cm², closely approximated by the differential estimate π cm² ≈ 3.14 cm².'
- id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/ladder/rung-2-newtons-method
  title: 'Rung 2: two steps of Newton''s method'
  q: Use Newton's method on f(x) = x² − 7 with x_{0} = 3 to compute x_{1} and x_{2} approximating √{7}.
  steps:
  - do: 'Compute f''(x) = 2x and first update: x_{1} = 3 − [[3² − 7|2(3)]] = 3 − [[2|6]] = [[8|3]] ≈ 2.6667.'
    because: At x_{0} = 3, the curve has height f(3) = 2 and tangent slope f'(3) = 6, so descending from height 2 to height 0 at slope 6 moves left by [[2|6]] = [[1|3]], landing at 3 − [[1|3]] = [[8|3]].
  - do: 'Second update: x_{2} = [[8|3]] − [[64/9 − 7|16/3]] = [[8|3]] − [[1/9|16/3]] = [[8|3]] − [[1|48]] = [[127|48]] ≈ 2.64583.'
    because: At x_{1} = [[8|3]], f([[8|3]]) = [[64|9]] − 7 = [[1|9]] and f'([[8|3]]) = 2([[8|3]]) = [[16|3]]; dividing [[1|9]] by [[16|3]] gives [[1|9]] · [[3|16]] = [[1|48]], and subtracting [[1|48]] from [[8|3]] = [[128|48]] yields [[127|48]].
  a: |-
    x_{1} = [[8|3]] ≈ 2.6667
    x_{2} = [[127|48]] ≈ 2.64583
  check: At x_{0} = 3, the tangent line y = 2 + 6(x − 3) evaluates to 2 + 6([[8|3]] − 3) = 0 at x_{1} = [[8|3]]; at x_{1} = [[8|3]], the tangent line y = [[1|9]] + [[16|3]](x − [[8|3]]) evaluates to [[1|9]] + [[16|3]](−[[1|48]]) = 0 at x_{2} = [[127|48]], verifying both Newton updates as the required x-intercepts (and ([[127|48]])² = [[16129|2304]] ≈ 7.00043 lies within 0.0005 of 7).
- id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/ladder/rung-3-repeated-lhopital
  title: 'Rung 3: applying L''Hopital''s Rule twice'
  q: Evaluate lim_{x → 0} [[e^{2x} − 1 − 2x|x²]].
  steps:
  - do: 'Check the form as x → 0: the numerator e^{2x} − 1 − 2x → 1 − 1 − 0 = 0 and the denominator x² → 0, so the quotient is undefined at x = 0 and has indeterminate form [[0|0]]. Both e^{2x} − 1 − 2x and x² are differentiable on a punctured interval around 0 with denominator derivative 2x ≠ 0 for x ≠ 0, so apply L''Hopital once: lim_{x → 0} [[2e^{2x} − 2|2x]].'
    because: Both numerator and denominator are differentiable on a punctured interval around 0 and the denominator derivative 2x is nonzero there, so differentiating top and bottom separately preserves the limit whenever the resulting limit exists.
  - do: 'Recheck the form as x → 0: the numerator 2e^{2x} − 2 → 2 − 2 = 0 and the denominator 2x → 0, so this quotient is also undefined at x = 0 and has indeterminate form [[0|0]]. Both 2e^{2x} − 2 and 2x are differentiable on a punctured interval around 0 with denominator derivative 2 ≠ 0 for x ≠ 0, so apply L''Hopital a second time: lim_{x → 0} [[4e^{2x}|2]] = [[4|2]] = 2.'
    because: Both functions remain differentiable on a punctured interval around 0 with nonzero denominator derivative 2, and direct substitution evaluates the resulting limit to 2, which also confirms the first application.
  a: "2"
  check: 'Alternative check via substitution and the derivative definition: set u = 2x (so x = [[u|2]], x² = [[u²|4]], and u → 0 with u ≠ 0 as x → 0 with x ≠ 0) to rewrite [[e^{2x} − 1 − 2x|x²]] = 4 · [[e^{u} − 1 − u|u²]]. As u → 0, both e^{u} − 1 − u → 0 and u² → 0 (indeterminate form [[0|0]]), both functions are differentiable on a punctured interval around 0, and (u²)'' = 2u ≠ 0 for u ≠ 0. For the ratio of derivatives, lim_{u → 0} [[e^{u} − 1|2u]] = [[1|2]] · lim_{u → 0} [[e^{u} − e^{0}|u − 0]] = [[1|2]] · e^{0} = [[1|2]], using the definition of the derivative of e^{u} at u = 0. Because this limit exists, one application of L''Hopital''s Rule gives lim_{u → 0} [[e^{u} − 1 − u|u²]] = [[1|2]], so the original limit equals 4 · [[1|2]] = 2.'
```

## Flash cards

```quarry-flash
- id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/flash/linearization
  q: linearization
  a: The tangent-line function L(x) = f(a) + f'(a)(x − a) used to approximate f(x) for inputs x close to a.
- id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/flash/newtons-method-formula
  q: Write the update formula for Newton's method.
  a: x_{n + 1} = x_{n} − [[f(x_{n})|f'(x_{n})]], provided f'(x_{n}) ≠ 0.
- id: calculus-1/applications-of-derivatives/linear-approximation-newtons-method-and-lhopital/flash/lhopital-requirements
  q: Which indeterminate forms allow direct use of L'Hopital's Rule?
  a: The direct indeterminate forms are [[0|0]] and [[∞|∞]] (with either sign on ∞), together with the hypotheses that f and g are differentiable and g'(x) ≠ 0 on a punctured interval near the target and lim [[f'(x)|g'(x)]] exists as a finite number or ±∞; other indeterminate forms such as 0 · ∞, ∞ − ∞, or 1^{∞} must be rewritten into [[0|0]] or [[∞|∞]] first.
```
