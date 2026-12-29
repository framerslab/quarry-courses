---
id: d9059ef0-2c89-51cd-8775-33d27cb8dcb1
slug: power-product-and-quotient-rules
title: Power, product, and quotient rules
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Power, product, and quotient rules

## In plain words

Computing limits from scratch for every formula is slow, so we distill the limit definition into reusable differentiation rules. The **Power Rule** differentiates powers of x in one step by bringing the exponent down in front and lowering the exponent by 1. For products and ratios, derivatives do not pass straight across multiplication or division. Picture expanding both sides of a tiled floor: enlarging the length and width adds a strip along the right edge and a strip along the top edge, which is why the **Product Rule** combines two cross-terms instead of multiplying the two individual derivatives. Ratios of changing quantities follow the **Quotient Rule**, balancing how changes in the numerator and denominator pull the fraction in opposite directions. Differentiating a derivative again yields **higher-order derivatives** such as f''(x).

## Picture

```quarry-visual
kind: area
params:
  rows:
  - g(x)
  - Δg
  cols:
  - f(x)
  - Δf
  cells:
  - - f · g
    - g · Δf
  - - f · Δg
    - Δf · Δg
caption: For positive, increasing factors f(x) > 0 and g(x) > 0 that are differentiable at x, growing a rectangle by Δf and Δg adds strips g·Δf and f·Δg plus the corner Δf·Δg; after dividing by Δx, the corner term ([[Δf|Δx]]) · Δg tends to f'(x) · 0 = 0 as Δx → 0 (because differentiability makes [[Δf|Δx]] → f'(x) finite and continuity forces Δg → 0), while the two strip rates tend to gf' + fg'.
```

![For positive, increasing factors f(x) > 0 and g(x) > 0 that are differentiable at x, growing a rectangle by Δf and Δg adds strips g·Δf and f·Δg plus the corner Δf·Δg; after dividing by Δx, the corner term (Δf/Δx) · Δg tends to f'(x) · 0 = 0 as Δx → 0 (because differentiability makes Δf/Δx → f'(x) finite and continuity forces Δg → 0), while the two strip rates tend to gf' + fg'.](./assets/diagrams/power-product-and-quotient-rules-picture-1.svg)

## Why it works

When n is a positive integer, multiplying out (x + h)^{n} produces x^{n} from picking x in all n slots, followed by n distinct terms equal to x^{n − 1}h (each picking h from one slot and x from the remaining n − 1), and finally terms carrying h² or higher powers. Removing x^{n}, dividing through by h, and sending h → 0 leaves (x^{n})' = n x^{n − 1}. Negative integer exponents follow from the Quotient Rule (differentiating [[1|x^{k}]]), and every real exponent (including rational powers) on x > 0 follows later in the Chain Rule lesson by rewriting x^{n} = e^{n ln x}. For a product f(x)g(x), inserting −f(x)g(x + h) + f(x)g(x + h) into the numerator of [[f(x + h)g(x + h) − f(x)g(x)|h]] separates the quotient into g(x + h)[[f(x + h) − f(x)|h]] + f(x)[[g(x + h) − g(x)|h]]; as h → 0, continuity of the differentiable factor g gives f'(x)g(x) + f(x)g'(x). For a quotient with g(x) ≠ 0, placing [[f(x + h)|g(x + h)]] − [[f(x)|g(x)]] over the shared denominator g(x + h)g(x), dividing by h, and inserting −f(x)g(x) + f(x)g(x) in the numerator yields [[g(x)[[f(x + h) − f(x)|h]] − f(x)[[g(x + h) − g(x)|h]]|g(x + h)g(x)]], which converges to [[f'(x)g(x) − f(x)g'(x)|g(x)²]] as h → 0 since g(x + h) → g(x).

## The rule

Constant: (c)' = 0 everywhere (including c = 1 at x = 0). Power Rule: (x^{n})' = n x^{n − 1} for every real n on x > 0; when n ≠ 0, the same formula holds for all real x if n is a positive integer, for all x ≠ 0 if n is a negative integer, and wherever else x^{n} is defined and differentiable (for n = 0, (1)' = 0 by the Constant Rule). Sum/multiple: for constants a, b and differentiable f, g, (af + bg)' = af' + bg'. Product Rule: (fg)' = f'g + fg' for differentiable f and g. Quotient Rule: ([[f|g]])' = [[f'g − fg'|g²]] wherever f and g are differentiable and g(x) ≠ 0.

## How to do it

1. Rewrite roots and single-term denominators as rational or negative powers before differentiating.
2. For a product f(x)g(x), list f, f', g, and g' separately, then assemble f'g + fg'.
3. For a quotient [[f(x)|g(x)]], list f, f', g, and g', then assemble [[f'g − fg'|g²]] without expanding g² unless it simplifies.
4. For higher-order derivatives f''(x), f'''(x), simplify each derivative before differentiating again.

## Worked example

```quarry-example
id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/example
title: Differentiating a rational function with the Quotient Rule
q: Find h'(x) for h(x) = [[2x² + 1|x − 3]].
steps:
- do: Identify f(x) = 2x² + 1 with f'(x) = 4x, and g(x) = x − 3 with g'(x) = 1.
  because: The Power, Constant-Multiple, Constant, and Sum Rules give f'(x) = 2(2x) + 0 = 4x and g'(x) = 1 − 0 = 1; listing all four pieces prevents swapped signs or dropped terms.
- do: 'Substitute into the Quotient Rule: h''(x) = [[(4x)(x − 3) − (2x² + 1)(1)|(x − 3)²]].'
  because: The Quotient Rule places f'g first and subtracts fg' over g².
- do: 'Expand and simplify the numerator: [[4x² − 12x − 2x² − 1|(x − 3)²]] = [[2x² − 12x − 1|(x − 3)²]].'
  because: Distributing the minus sign across (2x² + 1) combines the x² terms cleanly.
a: h'(x) = [[2x² − 12x − 1|(x − 3)²]]
check: At x = 4, h'(4) = [[32 − 48 − 1|1]] = −17; secant from 4 to 4.01 gives [[32.8319 − 33|0.01]] ≈ −16.81, matching −17.
```

## The trap

Writing (x² · x³)' = (2x)(3x²) = 6x³ instead of using the Product Rule (or adding exponents first to get (x⁵)' = 5x⁴). Multiplying derivatives directly almost always gives the wrong answer.

## Other ways to see it

```quarry-ways
- label: Power Rule quick table
  text: Rewriting roots and reciprocals as powers of x lets the Power Rule handle polynomials, radicals, and negative powers uniformly, while constants differentiate to 0 by the Constant Rule.
  visual:
    kind: fntable
    params:
      in: f(x)
      out: f'(x)
      x:
      - "5"
      - x
      - x²
      - x³
      - "1/x"
      - √x
      "y":
      - "0"
      - "1"
      - "2x"
      - "3x²"
      - −1/x²
      - "1/(2√x)"
      eval:
      - x³
      - "1/x"
    caption: Highlighted columns x³ → 3x² and 1/x (= x^{−1}) → −1/x² (= −x^{−2}) show positive and negative powers following the same bring-down-and-subtract-1 pattern, while the constant 5 gives 0 and √x (= x^{1/2}) gives [[1|2√{x}]].
- label: Why the Product Rule has two terms
  text: 'Test the Product Rule on f(x) = x² and g(x) = x³: multiplying first gives x⁵, whose derivative is 5x⁴. Applying f''g + fg'' gives (2x)(x³) + (x²)(3x²) = 2x⁴ + 3x⁴ = 5x⁴, showing why both cross-terms are needed.'
- label: Checking the Quotient Rule with the Product Rule
  text: 'You can always check a Quotient Rule result by multiplying back: if q(x) = [[f(x)|g(x)]], then f = q · g, so f'' = q''g + qg''. Solving for q'' gives q'' = [[f'' − qg''|g]] = [[f''g − fg''|g²]], confirming the minus sign sits in front of fg''.'
```

## Ways to say and write it

```quarry-forms
words: the derivative of f over g is f prime times g minus f times g prime, all over g squared
sentence: Differentiate sums term by term, expand products into two cross-terms, and subtract cross-terms over the squared denominator for quotients.
math:
- '[[d|dx]](x^{n}) = n x^{n − 1} (real n, x > 0)'
- (fg)' = f'g + fg'
- ([[f|g]])' = [[f'g − fg'|g²]] (g ≠ 0)
analogy: When both ticket price and attendance change over time, revenue's growth rate adds the extra money from higher prices on current tickets plus the extra money from new tickets at the current price.
```

## Strategy

```quarry-strategy
title: Choosing between rewrite, Product Rule, and Quotient Rule
steps:
- Check whether algebraic or trigonometric simplification (applying identities, expanding a product of powers, or splitting a sum of power terms over a single constant or power of x) turns the expression into a sum of powers c · x^{n}, while keeping any original domain restrictions from canceled denominators.
- Use the Product Rule when two distinct non-constant factors remain multiplied.
- Use the Quotient Rule for any remaining quotient [[f(x)|g(x)]] with a nonconstant denominator where g(x) ≠ 0 (such as a multi-term denominator or [[sin x|x²]], which can also be rewritten as x^{−2} sin x and differentiated with the Product Rule).
flow:
- ask: Can you rewrite the expression into a sum of power terms c · x^{n} (by expanding a product of polynomials like (x² + 3)(5x − 2), or by splitting a sum of power terms over a single constant or power of x like 4 or x²)?
  "yes": Rewrite as separate power terms c · x^{n} and apply the Power Rule term by term, while keeping any original domain restrictions when algebraic simplification cancels a denominator (for example, [[x³|x²]] = x only for x ≠ 0, so the original function has derivative 1 for x ≠ 0 and is undefined, hence not differentiable, at x = 0).
  "no": Check whether the remaining expression is a quotient or a product.
- ask: Does a quotient with a non-constant denominator remain?
  "yes": Apply the Quotient Rule ([[f'g − fg'|g²]]) (or, if the denominator is a single power such as x² in [[sin x|x²]], you may rewrite as x^{−2} sin x and use the Product Rule).
  "no": If two non-constant factors remain multiplied, apply the Product Rule (f'g + fg').
```

## Common mistakes

```quarry-counter
- wrong: '[[d|dx]](x(x² + 1)) = (1)(2x) = 2x.'
  why: Derivatives do not multiply factor by factor; differentiating each piece separately drops half of the Product Rule.
  right: 'By the Product Rule: (1)(x² + 1) + x(2x) = 3x² + 1 (matching the expanded derivative of x³ + x).'
- wrong: '[[d|dx]]([[x²|x + 1]]) = [[2x|1]] = 2x.'
  why: You cannot differentiate numerator and denominator separately.
  right: 'Use the Quotient Rule: [[2x(x + 1) − x²(1)|(x + 1)²]] = [[x² + 2x|(x + 1)²]].'
```

## Tips

- Always put parentheses around the subtracted fg' term in the Quotient Rule so every sign distributes.
- Check Product Rule answers on polynomials by expanding first and using the Power Rule.

## Reminders

```quarry-remind
- skill: Limit definition of the derivative
  text: Every differentiation rule is a proved shortcut for lim_{h → 0} [[f(x + h) − f(x)|h]].
- skill: Negative and rational exponents
  text: '[[1|x^{n}]] = x^{−n} and √{x} = x^{1/2} turn fractions and roots into power terms.'
```

## Practice ladder

```quarry-ladder
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/ladder/rung-1-power-rule-rewrite
  title: 'Rung 1: Power Rule after rewriting roots and reciprocals'
  q: Differentiate f(x) = 4x³ − [[6|x²]] + 8√{x}.
  steps:
  - do: 'Rewrite as powers: f(x) = 4x³ − 6x^{−2} + 8x^{1/2}.'
    because: The original expression requires x > 0 (so √{x} is defined and x² ≠ 0), and the exponent identities [[1|x²]] = x^{−2} and √{x} = x^{1/2} convert each term into c · x^{n} form so the Power Rule applies directly.
  - do: 'Differentiate term by term: f''(x) = 12x² + 12x^{−3} + 4x^{−1/2} = 12x² + [[12|x³]] + [[4|√{x}]].'
    because: −6(−2) = +12 with exponent −2 − 1 = −3, and 8([[1|2]]) = 4 with exponent [[1|2]] − 1 = −[[1|2]].
  a: f'(x) = 12x² + [[12|x³]] + [[4|√{x}]]
  check: At x = 1, the formula gives f'(1) = 12 + 12 + 4 = 28; evaluating the original function gives f(1) = 6 and f(1.001) ≈ 6.027993, so [[f(1.001) − f(1)|0.001]] ≈ 27.993, confirming 28.
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/ladder/rung-2-product-rule
  title: 'Rung 2: Product Rule and cross-check by expanding'
  q: Differentiate g(x) = (x² + 3)(5x − 2) using the Product Rule.
  steps:
  - do: Set f = x² + 3 (f' = 2x) and k = 5x − 2 (k' = 5), giving g'(x) = (2x)(5x − 2) + (x² + 3)(5).
    because: Apply f'k + fk'.
  - do: 'Expand and combine like terms: 10x² − 4x + 5x² + 15 = 15x² − 4x + 15.'
    because: Adding the two quadratic pieces simplifies to one polynomial.
  a: g'(x) = 15x² − 4x + 15
  check: Expanding first gives g(x) = 5x³ − 2x² + 15x − 6, whose Power Rule derivative is 15x² − 4x + 15.
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/ladder/rung-3-quotient-rule
  title: 'Rung 3: Quotient Rule on a linear ratio'
  q: Differentiate r(x) = [[3x + 4|2x − 1]].
  steps:
  - do: 'Apply the Quotient Rule: r''(x) = [[3(2x − 1) − (3x + 4)(2)|(2x − 1)²]].'
    because: (3x + 4)' = 3 and (2x − 1)' = 2.
  - do: 'Simplify the numerator: [[6x − 3 − 6x − 8|(2x − 1)²]] = [[−11|(2x − 1)²]].'
    because: The 6x terms cancel, leaving a negative slope everywhere x ≠ [[1|2]].
  a: r'(x) = [[−11|(2x − 1)²]]
  check: At x = 1, r(1) = 7 and r'(1) = −11; at x = 1.01, r(1.01) = [[7.03|1.02]] ≈ 6.892, a change of −0.108 over 0.01 giving a secant slope of about −10.8, matching −11.
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/ladder/rung-4-higher-derivatives
  title: 'Rung 4: first, second, and third derivatives'
  q: Find s'(t), s''(t), and s'''(t) for s(t) = t⁴ − 6t² + 9t.
  steps:
  - do: 'First derivative: s''(t) = 4t³ − 12t + 9.'
    because: Apply the Power Rule to each term.
  - do: 'Second derivative: s''''(t) = 12t² − 12; third derivative: s''''''(t) = 24t.'
    because: To find s''(t) from s'(t) = 4t³ − 12t + 9, apply the Power Rule to 4t³ and −12t to get (4t³)' = 4(3t²) = 12t² and (−12t)' = −12, while the Constant Rule removes the constant term (9)' = 0, giving s''(t) = 12t² − 12. To find s'''(t) from s''(t) = 12t² − 12, apply the Power Rule to get (12t²)' = 12(2t) = 24t, while the Constant Rule removes (−12)' = 0, giving s'''(t) = 24t.
  a: |-
    s'(t) = 4t³ − 12t + 9
    s''(t) = 12t² − 12
    s'''(t) = 24t
  check: 'At t = 2, the formulas give s''(2) = 17, s''''(2) = 36, and s''''''(2) = 48; independent difference quotients at h = 0.001 confirm all three: [[s(2.001) − s(2)|0.001]] ≈ 17.018, [[s''(2.001) − s''(2)|0.001]] ≈ 36.024, and [[s''''(2.001) − s''''(2)|0.001]] = 48.012.'
```

## Flash cards

```quarry-flash
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/flash/product-rule
  q: Product Rule
  a: 'The rule for differentiating a product of two differentiable functions: (f · g)'' = f'' · g + f · g''.'
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/flash/higher-order-derivative
  q: higher-order derivative
  a: The result of differentiating a function at least twice, such as the second derivative f''(x), which is the rate of change of f'(x).
- id: calculus-1/derivatives-and-differentiation-rules/power-product-and-quotient-rules/flash/quotient-rule-formula
  q: State the Quotient Rule for ([[f|g]])'.
  a: '[[f''g − fg''|g²]], wherever f and g are differentiable and g(x) ≠ 0.'
```
