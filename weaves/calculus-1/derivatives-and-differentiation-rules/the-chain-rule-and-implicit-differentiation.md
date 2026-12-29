---
id: e89c49d2-3af9-5b4f-b05a-1248bb75f5b2
slug: the-chain-rule-and-implicit-differentiation
title: Chain Rule and implicit derivatives
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Chain Rule and implicit derivatives

## In plain words

The **Chain Rule** differentiates a function wrapped inside another function: differentiate the outer layer while keeping the inside untouched, then multiply by the derivative of the inside, written [[dy|dx]] = [[dy|du]] · [[du|dx]]. Picture three meshed gears: if the middle gear turns 3 times as fast as the first gear and the final gear turns 4 times as fast as the middle gear, the final gear turns 4 · 3 = 12 times as fast as the first. The same rule powers **implicit differentiation**, logarithmic differentiation, and inverse function derivatives.

## Picture

```quarry-visual
kind: compose
params:
  x: x
  inner: u = 3x² + 1
  mid: "3x² + 1"
  outer: y = u⁵
  out: (3x² + 1)⁵
caption: Composing u = 3x² + 1 with y = u⁵ produces (3x² + 1)⁵; the Chain Rule multiplies the outer rate 5u⁴ by the inner rate du/dx = 6x.
```

![Two machines in a row: x goes into u = 3x² + 1, 3x² + 1 comes out and goes into y = u⁵, and (3x² + 1)⁵ comes out.](./assets/diagrams/the-chain-rule-and-implicit-differentiation-picture-1.svg)

## Why it works

Let u = g(x) and Δu = g(x + Δx) − g(x). Define the error function E(Δu) = [[f(u + Δu) − f(u)|Δu]] − f'(u) for Δu ≠ 0 and E(0) = 0; because f is differentiable at u, E(Δu) → 0 as Δu → 0. Rearranging gives the exact identity f(g(x + Δx)) − f(g(x)) = (f'(u) + E(Δu)) · Δu, which holds even when Δu = 0 (both sides are 0). Dividing by Δx ≠ 0 yields [[f(g(x + Δx)) − f(g(x))|Δx]] = (f'(u) + E(Δu)) · [[Δu|Δx]]. As Δx → 0, continuity of g at x forces Δu → 0, so E(Δu) → 0 while [[Δu|Δx]] → g'(x); thus the error term E(Δu) · [[Δu|Δx]] vanishes and the limit equals f'(g(x)) · g'(x) even when g'(x) = 0 or Δu = 0 arbitrarily close to x. With the Chain Rule in hand, the general real-exponent Power Rule follows directly for any real n and x > 0: write x^{n} = e^{n ln x}, differentiate the outer exponential e^{u} and multiply by the inner derivative (n ln x)' = [[n|x]] to get (x^{n})' = e^{n ln x} · [[n|x]] = x^{n} · [[n|x]] = n x^{n − 1}.

## The rule

Chain Rule: if g is differentiable at x and f is differentiable at g(x), then f ∘ g is differentiable at x and [[d|dx]][f(g(x))] = f'(g(x)) · g'(x) (or [[dy|dx]] = [[dy|du]] · [[du|dx]] at u = g(x)). Inverse derivative: if f is continuous and one-to-one on an open interval containing a, then f^{−1} is continuous at b = f(a); under this hypothesis (or, under the weaker alternative hypothesis that f is one-to-one with f^{−1} defined on an open interval around b = f(a) and continuous at b), if f'(a) exists and f'(a) ≠ 0, then f^{−1} is differentiable at b and (f^{−1})'(b) = [[1|f'(a)]]. Inverse trig: (arcsin x)' = [[1|√{1 − x²}]] (−1 < x < 1), (arccos x)' = −[[1|√{1 − x²}]] (−1 < x < 1), (arctan x)' = [[1|1 + x²]] (all real x).

## How to do it

1. Identify the outermost function f(u) and the inner expression u = g(x).
2. Differentiate f with respect to u while copying u unchanged inside, then multiply by g'(x); repeat if g(x) itself is nested.
3. For implicit equations, differentiate both sides with respect to x using the rule matching each term's structure (for example, the Product or Quotient Rule on products or quotients of x and y such as (2xy)' = 2y + 2x [[dy|dx]], and the Chain and Sum Rules on compositions such as (sin(x + y))' = cos(x + y)(1 + [[dy|dx]])), multiplying by [[dy|dx]] whenever differentiating through y; then collect [[dy|dx]] terms on one side and divide where the coefficient is nonzero.
4. For variable-exponent powers y = f(x)^{g(x)} on intervals where f(x) > 0 (so y > 0), take ln of both sides, bring g(x) down as a product, differentiate implicitly, and multiply through by y.

## Worked example

```quarry-example
id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/example
title: Differentiating a composite power
q: Find y' for y = (4x³ − 5x + 1)⁶ and evaluate y'(0).
steps:
- do: Name outer u⁶ (derivative 6u⁵) and inner u = 4x³ − 5x + 1 (derivative u' = 12x² − 5).
  because: Separating the layers keeps the inside unchanged in the first factor; the Power Rule gives (u⁶)' = 6u⁵, and the Power, Constant-Multiple, Constant, and Sum Rules give (4x³ − 5x + 1)' = 12x² − 5.
- do: 'Multiply outer derivative at u by inner derivative: y'' = 6(4x³ − 5x + 1)⁵(12x² − 5).'
  because: The Chain Rule multiplies f'(g(x)) by g'(x).
- do: 'Substitute x = 0: y''(0) = 6(1)⁵(−5) = −30.'
  because: At x = 0, u = 1 and u' = −5.
a: y' = 6(4x³ − 5x + 1)⁵(12x² − 5); y'(0) = −30.
check: At x = 0.001, (1 − 0.005 + 4 · 10^{−9})⁶ ≈ 0.995⁶ ≈ 0.97037, giving [[0.97037 − 1|0.001]] ≈ −29.63, approaching −30.
```

## The trap

Differentiating the inside expression inside the outer derivative, such as writing [[d|dx]][sin(x²)] = cos(2x) instead of cos(x²) · 2x. The inner expression stays untouched inside the outer derivative and its derivative multiplies on the outside.

## Other ways to see it

```quarry-ways
- label: Leibniz gear-ratio notation
  text: 'Writing y = f(u) and u = g(x) turns the Chain Rule into [[dy|dx]] = [[dy|du]] · [[du|dx]]. The intermediate du acts like a linked rate unit: (miles per gallon) · (gallons per hour) = miles per hour.'
- label: Implicit differentiation on curves not solved for y
  text: For x² + y² = 25, solving explicitly requires two separate branches y = ±√{25 − x²} and a radical derivative, whereas implicit differentiation yields 2x + 2y [[dy|dx]] = 0 in one line, giving [[dy|dx]] = −[[x|y]] for both upper and lower semicircles at once.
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
    caption: At about 53° on x² + y² = 25 (the point (3, 4)), the radius has slope [[y|x]] = [[4|3]] and implicit differentiation gives the perpendicular tangent slope [[dy|dx]] = −[[x|y]] = −[[3|4]].
- label: Logarithmic and inverse derivatives
  text: 'For variable bases raised to variable powers such as y = x^{x} (where x > 0), take ln of both sides first (ln y = x ln x), then differentiate implicitly to get [[1|y]] [[dy|dx]] = ln x + 1. If f is continuous and one-to-one on an open interval containing a with f(a) = b and f''(a) ≠ 0, then f^{−1} is continuous at b; setting x = f^{−1}(y) turns the inverse difference quotient [[f^{−1}(y) − f^{−1}(b)|y − b]] into [[x − a|f(x) − f(a)]] = [[1|[[f(x) − f(a)|x − a]]]], which tends to [[1|f''(a)]] as y → b (since x → a), establishing differentiability of f^{−1} at b and confirming the Chain Rule identity from f(f^{−1}(y)) = y. Applying this reciprocal-slope rule to the principal inverse trig branches fixes every sign: for y = arcsin x (−[[π|2]] <= y <= [[π|2]], −1 < x < 1), x = sin y gives [[dy|dx]] = [[1|cos y]], and since cos y > 0 on (−[[π|2]], [[π|2]]), cos y = +√{1 − sin²y} = +√{1 − x²}, yielding [[1|√{1 − x²}]]; for y = arccos x (0 <= y <= π, −1 < x < 1), x = cos y gives [[dy|dx]] = [[1|−sin y]], and since sin y > 0 on (0, π), sin y = +√{1 − cos²y} = +√{1 − x²}, yielding −[[1|√{1 − x²}]]; and for y = arctan x (−[[π|2]] < y < [[π|2]]), x = tan y gives [[dy|dx]] = [[1|sec²y]] = [[1|1 + tan²y]] = [[1|1 + x²]].'
```

## Ways to say and write it

```quarry-forms
words: the derivative of f of g of x is f prime of g of x times g prime of x
sentence: Differentiate the outer layer at the unchanged inner expression, then multiply by the derivative of the inner expression.
math:
- '[[d|dx]][f(g(x))] = f''(g(x)) · g''(x) (g differentiable at x, f differentiable at g(x))'
- '[[dy|dx]] = [[dy|du]] · [[du|dx]]'
- If f is continuous and one-to-one on an open interval containing a, f(a) = b, and f'(a) ≠ 0, then (f^{−1})'(b) = [[1|f'(a)]]
analogy: If a bicycle's rear wheel makes 3 turns per pedal turn and travels 2 meters per wheel turn, each pedal turn moves the bike 3 · 2 = 6 meters forward.
```

## Strategy

```quarry-strategy
title: Selecting Chain Rule, implicit, or logarithmic differentiation
steps:
- Check whether y is isolated explicitly on one side.
- If y is explicit, check whether the variable appears in both base and exponent, whether the outer operation is a composition f(g(x)), or whether another outer rule applies (Sum, Difference, Product, Quotient, or elementary rule).
- Use logarithmic differentiation for f(x)^{g(x)} where f(x) > 0, the Chain Rule for a composition f(g(x)), the matching outer-operation rule otherwise, or implicit differentiation if x and y are mixed.
flow:
- ask: Are x and y mixed inside an equation rather than solved as y = ...?
  "yes": 'Where the equation locally defines y as a differentiable function of x near the point in question, use implicit differentiation (How step 3): differentiate both sides with respect to x, multiply by [[dy|dx]] whenever differentiating through y, and solve for [[dy|dx]] where its algebraic coefficient is nonzero.'
  "no": Check whether the variable appears in both base and exponent.
- ask: Does the variable appear in both base and exponent (such as x^{x} for x > 0)?
  "yes": Where the base f(x) > 0, take ln of both sides and use logarithmic differentiation.
  "no": Check whether the expression's outer operation is a composition f(g(x)).
- ask: Is the expression's outer operation a composition f(g(x))?
  "yes": 'Apply the Chain Rule from the outermost layer inward: f''(g(x)) · g''(x).'
  "no": Apply the differentiation rule matching the expression's outer operation (Sum, Difference, Product, Quotient, or an elementary rule, such as the Sum Rule for sin x + e^{x}).
```

## Common mistakes

```quarry-counter
- wrong: '[[d|dx]][cos(5x)] = −sin(5).'
  why: The inner function 5x must stay inside −sin(·), with its derivative 5 multiplied outside.
  right: '[[d|dx]][cos(5x)] = −5 sin(5x).'
- wrong: From x² + y² = 25, differentiating gives 2x + 2y = 25.
  why: 'Two errors: [[d|dx]](y²) needs [[dy|dx]], and the derivative of the constant 25 is 0.'
  right: "2x + 2y [[dy|dx]] = 0, so [[dy|dx]] = −[[x|y]] wherever y ≠ 0 (with vertical tangents at (±5, 0))."
```

## Tips

- Say 'derivative of the outside, copy the inside, times derivative of the inside' aloud on every composite.
- In an inverse derivative problem (f^{−1})'(b), always find a = f^{−1}(b) such that f(a) = b first, and evaluate f' at a (which equals b only when f(b) = b, as for f(x) = 2x at b = 0).

## Reminders

```quarry-remind
- skill: Decomposing a composite function
  text: Write h(x) = f(g(x)) by naming the inside job g(x) applied first and the outside job f(u) applied to its output.
- skill: Inverse functions
  text: If f(a) = b for a one-to-one function, then f^{−1}(b) = a.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/ladder/rung-1-nested-chain
  title: 'Rung 1: two nested layers in the Chain Rule'
  q: Differentiate f(x) = sin(e^{2x}).
  steps:
  - do: 'Differentiate the outer sine at e^{2x}: cos(e^{2x}) · [[d|dx]](e^{2x}).'
    because: Keep the inside e^{2x} unchanged while differentiating sin.
  - do: Differentiate e^{2x} as e^{2x} · 2 to get f'(x) = 2e^{2x} cos(e^{2x}).
    because: A second Chain Rule step multiplies by the derivative of 2x.
  a: f'(x) = 2e^{2x} cos(e^{2x})
  check: At x = 0, the formula gives f'(0) = 2 cos 1 ≈ 1.0806; evaluating f(x) = sin(e^{2x}) gives [[f(0.001) − f(0)|0.001]] ≈ [[0.842551 − 0.841471|0.001]] = 1.0800 (and symmetric [[f(0.001) − f(−0.001)|0.002]] ≈ 1.0806), matching 2 cos 1.
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/ladder/rung-2-implicit-circle
  title: 'Rung 2: implicit differentiation with a product term'
  q: Find [[dy|dx]] for x² + xy + y² = 7 and evaluate the tangent slope at (1, 2).
  steps:
  - do: 'Differentiate both sides with respect to x, applying the Product Rule to xy: 2x + (1 · y + x [[dy|dx]]) + 2y [[dy|dx]] = 0.'
    because: Every term containing y brings out a factor of [[dy|dx]] by the Chain Rule, and xy is a product of x and y.
  - do: 'Group the [[dy|dx]] terms: (x + 2y) [[dy|dx]] = −(2x + y), so [[dy|dx]] = −[[2x + y|x + 2y]].'
    because: Isolating [[dy|dx]] requires moving non-derivative terms to the right and dividing by x + 2y ≠ 0.
  - do: 'Substitute (1, 2): [[dy|dx]] = −[[2(1) + 2|1 + 2(2)]] = −[[4|5]].'
    because: (1, 2) lies on the curve since 1² + 1(2) + 2² = 7, and 1 + 2(2) = 5 ≠ 0.
  a: '[[dy|dx]] = −[[2x + y|x + 2y]]; at (1, 2), slope = −[[4|5]].'
  check: Near (1, 2), moving dx = 0.01 along the tangent gives dy ≈ −0.008; testing (1.01, 1.992) gives 1.01² + 1.01(1.992) + 1.992² = 1.0201 + 2.01192 + 3.968064 = 7.000084 ≈ 7.
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/ladder/rung-3-logarithmic-diff
  title: 'Rung 3: logarithmic differentiation on a variable base and exponent'
  q: Find [[dy|dx]] for y = (x + 1)^{3x} (x > −1).
  steps:
  - do: 'Take natural logs of both sides: ln y = ln((x + 1)^{3x}) = 3x ln(x + 1).'
    because: Logarithms bring the variable exponent 3x down as a multiplicative factor.
  - do: 'Differentiate implicitly with the Product Rule: [[1|y]] [[dy|dx]] = 3 ln(x + 1) + 3x · [[1|x + 1]].'
    because: The derivative of ln y with respect to x is [[1|y]] [[dy|dx]], and [[d|dx]][ln(x + 1)] = [[1|x + 1]].
  - do: 'Multiply by y = (x + 1)^{3x}: [[dy|dx]] = (x + 1)^{3x} (3 ln(x + 1) + [[3x|x + 1]]).'
    because: Replacing y expresses the derivative purely in terms of x.
  a: '[[dy|dx]] = (x + 1)^{3x} (3 ln(x + 1) + [[3x|x + 1]]).'
  check: Rewriting y = e^{3x ln(x + 1)} and applying the Chain Rule gives e^{3x ln(x + 1)} · [[d|dx]][3x ln(x + 1)] = (x + 1)^{3x}(3 ln(x + 1) + [[3x|x + 1]]), matching at x = 0 where y(0) = 1 and y'(0) = 0.
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/ladder/rung-4-inverse-and-inverse-trig
  title: 'Rung 4: inverse function and arctan derivatives'
  q: Find [[d|dx]][arctan(3x)], and find (f^{−1})'(9) given that f is continuous and one-to-one on an open interval containing 2 with f(2) = 9 and f'(2) = 4.
  steps:
  - do: 'For arctan(3x), apply (arctan u)'' = [[u''|1 + u²]] with u = 3x (u'' = 3): [[3|1 + 9x²]].'
    because: Both the arctan rule and the Chain Rule factor 3 apply.
  - do: For (f^{−1})'(9), locate a = f^{−1}(9) = 2, then compute (f^{−1})'(9) = [[1|f'(2)]] = [[1|4]].
    because: Since f is continuous and one-to-one on an open interval around 2 and f'(2) = 4 ≠ 0, f^{−1} is differentiable at 9 with reciprocal slope.
  a: |-
    [[d|dx]][arctan(3x)] = [[3|1 + 9x²]]
    (f^{−1})'(9) = [[1|4]]
  check: 'For arctan(3x), evaluating at x = 0 gives [[3|1 + 0]] = 3, matching the linear approximation arctan(3x) ≈ 3x near 0. For the inverse derivative, test the concrete function f(x) = 4x + 1: f(2) = 9 and f''(2) = 4, while f^{−1}(y) = [[y − 1|4]] has constant derivative [[1|4]], matching [[1|f''(2)]] = [[1|4]].'
```

## Flash cards

```quarry-flash
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/flash/chain-rule
  q: Chain Rule
  a: If g is differentiable at x and f is differentiable at g(x), then [[d|dx]][f(g(x))] = f'(g(x)) · g'(x).
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/flash/implicit-differentiation
  q: implicit differentiation
  a: Differentiating both sides of an equation in x and y with respect to x using the rules matching each term's structure (such as the Product or Quotient Rule on products or quotients of x and y, or the Chain and Sum Rules on compositions like sin(x + y)) and multiplying by [[dy|dx]] whenever differentiating through y via the Chain Rule.
- id: calculus-1/derivatives-and-differentiation-rules/the-chain-rule-and-implicit-differentiation/flash/inverse-derivative-rule
  q: If f is continuous and one-to-one on an open interval containing a (so f^{−1} is continuous at b = f(a)) and f'(a) ≠ 0, what is (f^{−1})'(b)?
  a: '[[1|f''(a)]].'
```
