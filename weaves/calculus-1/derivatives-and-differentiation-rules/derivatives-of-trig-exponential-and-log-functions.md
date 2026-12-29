---
id: "9abd12b7-b22d-5862-9344-266115532e7c"
slug: derivatives-of-trig-exponential-and-log-functions
title: Trig, exponential, and log derivatives
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Trig, exponential, and log derivatives

## In plain words

Trigonometric, exponential, and logarithmic functions describe waves, compounding growth, and decibel or pH scales, and each family has a remarkably compact derivative. Picture an account compounding continuously at a 100% annual rate: at every instant, the rate at which new dollars flow into the balance equals the balance on hand, so doubling the balance doubles its instantaneous growth speed. That everyday balance-equals-growth-rate property is why the natural exponential e^{x} is its own derivative (its height and its steepness are always equal), while its inverse, the natural logarithm ln x, has derivative [[1|x]]. In radians, the slope of sin x at every point equals cos x, and the slope of cos x equals −sin x.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  A: 1
  w: 1
  phi: 0
  B: 0
  xr:
  - -3.141592653589793
  - 6.283185307179586
  yr:
  - -1.5
  - 1.5
  compare:
    fn: cos
    A: 1
    w: 1
    phi: 0
    B: 0
  marks:
  - keypoints
  points:
  - - 0
    - 0
    - slope 1
caption: 'At every x in radians, the slope of y = sin x (solid) equals the height of y = cos x (dashed): slope 1 at x = 0, slope 0 at x = π/2, and slope −1 at x = π.'
```

![The graph of y = sin x for x from −π to 2π, solid, beside y = cos x, dashed, with the key points marked.](./assets/diagrams/derivatives-of-trig-exponential-and-log-functions-picture-1.svg)

## Why it works

Using sin(x + h) = sin x cos h + cos x sin h in the difference quotient produces sin x · [[cos h − 1|h]] + cos x · [[sin h|h]]. By the unit-circle Squeeze Theorem argument (in radians), lim_{h → 0} [[sin h|h]] = 1, and multiplying [[cos h − 1|h]] by [[cos h + 1|cos h + 1]] gives [[−sin² h|h(cos h + 1)]] = −[[sin h|h]] · [[sin h|cos h + 1]] → −1 · 0 = 0, so (sin x)' = cos x. Likewise, cos(x + h) = cos x cos h − sin x sin h gives cos x · [[cos h − 1|h]] − sin x · [[sin h|h]] → 0 − sin x · 1 = −sin x. From (sin x)' = cos x and (cos x)' = −sin x, the Quotient Rule builds the other four trigonometric derivatives wherever their denominators are nonzero: (tan x)' = ([[sin x|cos x]])' = [[cos² x + sin² x|cos² x]] = [[1|cos² x]] = sec² x; (cot x)' = ([[cos x|sin x]])' = [[−sin² x − cos² x|sin² x]] = −[[1|sin² x]] = −csc² x; (sec x)' = ([[1|cos x]])' = [[0 · cos x − 1 · (−sin x)|cos² x]] = [[sin x|cos² x]] = sec x tan x; and (csc x)' = ([[1|sin x]])' = [[0 · sin x − 1 · cos x|sin² x]] = −[[cos x|sin² x]] = −csc x cot x. Similarly, for any exponential a^{x} (a > 0), [[a^{x + h} − a^{x}|h]] = a^{x} · [[a^{h} − 1|h]], where lim_{h → 0} [[a^{h} − 1|h]] is the slope of y = a^{x} at x = 0. Starting from the continuous-compounding constant e = lim_{n → ∞} (1 + [[1|n]])^{n}, we obtain the real-variable limit lim_{u → 0} (1 + u)^{1/u} = e on both sides: for 0 < u < 1, let n >= 1 be the integer part of [[1|u]], so n <= [[1|u]] < n + 1 and [[1|n + 1]] < u <= [[1|n]]; then (1 + [[1|n + 1]])^{n} <= (1 + u)^{1/u} <= (1 + [[1|n]])^{n + 1}, where the left bound equals (1 + [[1|n + 1]])^{n + 1} · (1 + [[1|n + 1]])^{−1} → e · 1 = e and the right bound equals (1 + [[1|n]])^{n} · (1 + [[1|n]]) → e · 1 = e as n → ∞, squeezing lim_{u → 0^{+}} (1 + u)^{1/u} = e. For −1 < u < 0, setting v = −[[u|1 + u]] > 0 gives 1 + u = (1 + v)^{−1}, [[1|u]] = −(1 + [[1|v]]), and v → 0^{+} as u → 0^{−}, so (1 + u)^{1/u} = (1 + v)^{1 + 1/v} = (1 + v) · (1 + v)^{1/v} → 1 · e = e, establishing the two-sided limit lim_{u → 0} (1 + u)^{1/u} = e. Now substitute u = e^{h} − 1 for h ≠ 0 (so 1 + u = e^{h}, h = ln(1 + u), and u → 0 as h → 0 by continuity of e^{h}): then [[e^{h} − 1|h]] = [[u|ln(1 + u)]] = [[1|ln((1 + u)^{1/u})]], and continuity of ln at e sends this quotient to [[1|ln e]] = 1. Thus the continuous-compounding base e has exact tangent slope 1 at x = 0, which gives lim_{h → 0} [[e^{h} − 1|h]] = 1 and yields (e^{x})' = e^{x}.

## The rule

(sin x)' = cos x, (cos x)' = −sin x, (tan x)' = sec² x, (cot x)' = −csc² x, (sec x)' = sec x tan x, (csc x)' = −csc x cot x (x in radians, where defined). (e^{x})' = e^{x}, (a^{x})' = a^{x} ln a (a > 0), (ln x)' = [[1|x]] (x > 0), (log_{a} x)' = [[1|x ln a]] (x > 0, a > 0, a ≠ 1).

## How to do it

1. Confirm the variable is in the exponent (a^{x}) rather than the base (x^{a}) before picking the exponential rule over the Power Rule.
2. For logarithms (x > 0), identify the base: apply [[1|x]] for the natural logarithm ln x (base e), or [[1|x ln a]] for log_{a} x (with a > 0 and a ≠ 1).
3. Match each of the six trig functions to its derivative, placing a minus sign on the three c-functions (cos, cot, and csc).
4. Combine with the Product and Quotient Rules whenever trig, exponential, or log factors multiply or divide.

## Table

```quarry-table
head:
- Function f(x)
- Derivative f'(x)
- Note
rows:
- - sin x
  - cos x
  - radians
- - cos x
  - −sin x
  - starts with c (minus)
- - tan x
  - sec² x
  - from sin x / cos x
- - cot x
  - −csc² x
  - starts with c (minus)
- - sec x
  - sec x tan x
  - from 1 / cos x
- - csc x
  - −csc x cot x
  - starts with c (minus)
- - e^{x}
  - e^{x}
  - own derivative
- - a^{x}
  - a^{x} ln a
  - a > 0
- - ln x
  - '[[1|x]]'
  - x > 0
- - log_{a} x
  - '[[1|x ln a]]'
  - x > 0, a > 0, a ≠ 1
```

## Worked example

```quarry-example
id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/example
title: Differentiating a product of e^x and cosine
q: Find g'(x) for g(x) = e^{x} cos x and evaluate the tangent slope at x = 0.
steps:
- do: Apply the Product Rule with f(x) = e^{x} (f' = e^{x}) and k(x) = cos x (k' = −sin x).
  because: Two variable functions are multiplied together.
- do: 'Combine terms: g''(x) = e^{x} cos x + e^{x}(−sin x) = e^{x}(cos x − sin x).'
  because: The Product Rule f'(x)k(x) + f(x)k'(x) differentiates e^{x} in the first term ((e^{x})' cos x = e^{x} cos x) and differentiates cos x in the second term (e^{x}(cos x)' = e^{x}(−sin x)); both terms share the factor e^{x}, which factors out to make evaluation and sign checks immediate.
- do: 'Evaluate at x = 0: g''(0) = e⁰(cos 0 − sin 0) = 1(1 − 0) = 1.'
  because: e⁰ = 1, cos 0 = 1, and sin 0 = 0.
a: g'(x) = e^{x}(cos x − sin x); g'(0) = 1.
check: 'At x = 0, [[g(0.01) − g(0)|0.01]] ≈ [[1.0100 − 1|0.01]] = 1.00 confirms g''(0) = 1. To test the sign of the sine term (which vanishes at 0), check x = [[π|2]]: g''([[π|2]]) = −e^{π/2} ≈ −4.810, matching the centered secant [[g([[π|2]] + 0.01) − g([[π|2]] − 0.01)|0.02]] ≈ −4.811.'
```

## The trap

Using the Power Rule on e^{x} or 3^{x}, writing x · e^{x − 1} or x · 3^{x − 1}. The Power Rule applies to x^{n} with a variable base and a constant exponent, whereas the exponential rule (a^{x})' = a^{x} ln a applies directly when a fixed positive base a > 0 is raised to x. As a preview for the next lesson, composite exponents a^{g(x)} use the Chain Rule, and variable-base-and-exponent expressions such as x^{x} (for x > 0) can be handled either by rewriting x^{x} = e^{x ln x} and applying the Chain and Product Rules directly (giving x^{x}(ln x + 1)) or by using logarithmic differentiation.

## Other ways to see it

```quarry-ways
- label: Quarter-period shift of sine and cosine
  text: 'On the unit circle, sin x is the vertical height and cos x is the horizontal coordinate. Shifting the sine wave left by [[π|2]] (one quarter period) produces the cosine wave: sin(x + [[π|2]]) = cos x, which matches how each derivative shifts the graph left by [[π|2]] (sin → cos → −sin → −cos → sin).'
- label: Why base e is special for exponentials and logs
  text: For any exponential y = a^{x} (a > 0), the difference quotient at x = 0 is [[a^{h} − 1|h]]. When a = 1, the function 1^{x} = 1 is constant with slope 0 = 1^{x} ln 1. When a > 0 and a ≠ 1, rewriting a^{h} = e^{h ln a} and setting u = h ln a (so u → 0 as h → 0) gives lim_{h → 0} [[e^{h ln a} − 1|h]] = (ln a) · lim_{u → 0} [[e^{u} − 1|u]] = ln a, since the base e ≈ 2.71828 is the unique number whose starting slope lim_{u → 0} [[e^{u} − 1|u]] equals 1. That is why (e^{x})' = e^{x} needs no extra scaling constant while (a^{x})' = a^{x} ln a. Reflecting across y = x turns y = e^{x} into y = ln x and swaps coordinates (p, q) with (q, p), which swaps the rise Δy and run Δx of every secant line; because y = e^{x} is strictly increasing with nonzero tangent slope e^{t} at (t, e^{t}), each reflected secant on y = ln x has reciprocal slope [[Δx|Δy]] and approaches the reciprocal [[1|e^{t}]] = [[1|x]] at (e^{t}, t) = (x, ln x).
  visual:
    kind: graph
    params:
      fn: exp
      a: 1
      b: 1
      h: 0
      k: 0
      xr:
      - -2
      - 2.5
      yr:
      - -2
      - 8
      compare:
        fn: log
        a: 1
        b: 1
        h: 0
        k: 0
      points:
      - - 0
        - 1
        - (0, 1) slope 1
      - - 1
        - 0
        - (1, 0) slope 1
    caption: y = e^x (solid) equals its own slope everywhere, while its dashed inverse y = ln x has slope 1/x.
```

## Ways to say and write it

```quarry-forms
words: the derivative of e to the x is e to the x, and the derivative of natural log of x is one over x
sentence: Sine differentiates to cosine, cosine to negative sine, natural exponential to itself, and natural logarithm to the reciprocal of x.
math:
- '[[d|dx]](sin x) = cos x'
- '[[d|dx]](e^{x}) = e^{x}'
- '[[d|dx]](ln x) = [[1|x]]'
analogy: On a steadily turning Ferris wheel, your vertical climb speed peaks as you pass the middle height and drops to zero right at the top and bottom, mirroring how the slope of sin x tracks cos x.
```

## Common mistakes

```quarry-counter
- wrong: '[[d|dx]](2^{x}) = x · 2^{x − 1}.'
  why: The Power Rule applies only to x^{n} with a fixed exponent n, not to an exponential a^{x} with variable x in the exponent.
  right: '[[d|dx]](2^{x}) = (ln 2) · 2^{x}.'
```

## Tips

- Pair tan x with sec x: (tan x)' = sec² x and (sec x)' = sec x tan x; cot x and csc x mirror the exact same pattern with minus signs.
- Treat constants such as e² or ln 5 as plain numbers: their derivatives are 0.

## Reminders

```quarry-remind
- skill: The sine wave from the unit circle
  text: In radians, sin 0 = 0, cos 0 = 1, and sin² x + cos² x = 1.
- skill: The number e and continuous growth
  text: e ≈ 2.71828 is the base of the natural exponential e^{x} and natural logarithm ln x.
- skill: Common and natural logarithms
  text: ln x = log_{e} x has domain x > 0 and satisfies ln(1) = 0 and ln(e) = 1.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/ladder/rung-1-linear-combo
  title: 'Rung 1: sum of trig and exponential terms'
  q: Find y' and y'(0) for y = 3 sin x − 5 cos x + 2e^{x}.
  steps:
  - do: 'Differentiate term by term: y'' = 3 cos x − 5(−sin x) + 2e^{x} = 3 cos x + 5 sin x + 2e^{x}.'
    because: (sin x)' = cos x, (cos x)' = −sin x, and (e^{x})' = e^{x}.
  - do: 'Evaluate at x = 0: y''(0) = 3(1) + 5(0) + 2(1) = 5.'
    because: cos 0 = 1, sin 0 = 0, and e⁰ = 1.
  a: y' = 3 cos x + 5 sin x + 2e^{x}; y'(0) = 5.
  check: Since y(0) = −5 + 2 = −3, the difference quotient at 0 is [[y(x) − y(0)|x]] = 3 · [[sin x|x]] − 5 · [[cos x − 1|x]] + 2 · [[e^{x} − 1|x]]; by the lesson's three fundamental limits as x → 0, this tends to 3(1) − 5(0) + 2(1) = 5, confirming y'(0) = 5.
- id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/ladder/rung-2-product-with-tan
  title: 'Rung 2: applying (tan x)'' inside a product'
  q: Differentiate h(x) = x tan x and evaluate h'([[π|4]]).
  steps:
  - do: 'Apply the Product Rule with f(x) = x and g(x) = tan x: h''(x) = (1)(tan x) + x(sec² x) = tan x + x sec² x.'
    because: We differentiate x as 1 and use (tan x)' = sec² x from the rule.
  - do: 'Evaluate at x = [[π|4]]: tan([[π|4]]) = 1 and sec²([[π|4]]) = [[1|cos²([[π|4]])]] = [[1|1/2]] = 2, so h''([[π|4]]) = 1 + [[π|4]] · 2 = 1 + [[π|2]] ≈ 2.571.'
    because: cos([[π|4]]) = [[√{2}|2]], so squaring gives [[1|2]] and its reciprocal is 2.
  a: h'(x) = tan x + x sec² x; h'([[π|4]]) = 1 + [[π|2]] ≈ 2.571.
  check: Near x = [[π|4]] ≈ 0.7854, the centered secant [[h([[π|4]] + 0.01) − h([[π|4]] − 0.01)|0.02]] ≈ 2.571 matches 1 + [[π|2]] ≈ 2.571.
- id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/ladder/rung-3-general-base-exp-log
  title: 'Rung 3: non-e exponential and logarithm'
  q: Differentiate h(x) = 3^{x} + log_{2} x for x > 0.
  steps:
  - do: 'Differentiate 3^{x} using (a^{x})'' = a^{x} ln a: 3^{x} ln 3.'
    because: Base 3 carries the natural-log scaling factor ln 3.
  - do: 'Differentiate log_{2} x using (log_{a} x)'' = [[1|x ln a]]: [[1|x ln 2]], giving h''(x) = 3^{x} ln 3 + [[1|x ln 2]].'
    because: Change of base writes log_{2} x = [[ln x|ln 2]], and [[1|ln 2]] is a constant.
  a: h'(x) = 3^{x} ln 3 + [[1|x ln 2]]
  check: At x = 1, the formula gives h'(1) = 3 ln 3 + [[1|ln 2]] ≈ 3.2958 + 1.4427 = 4.7385; evaluating h(x) = 3^{x} + log_{2} x gives h(1) = 3 and h(1.001) ≈ 3.004740, so [[h(1.001) − h(1)|0.001]] ≈ 4.7396, matching 4.7385.
```

## Flash cards

```quarry-flash
- id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/flash/trig-derivatives-six
  q: What are the derivatives of sin x, cos x, and tan x (in radians)?
  a: (sin x)' = cos x, (cos x)' = −sin x, and (tan x)' = sec² x.
- id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/flash/exp-and-log-general
  q: What are the derivatives of a^{x} and log_{a} x?
  a: (a^{x})' = a^{x} ln a (for a > 0) and (log_{a} x)' = [[1|x ln a]] (for x > 0, a > 0, a ≠ 1).
- id: calculus-1/derivatives-and-differentiation-rules/derivatives-of-trig-exponential-and-log-functions/flash/sec-and-csc-derivatives
  q: What are the derivatives of sec x and csc x?
  a: (sec x)' = sec x tan x and (csc x)' = −csc x cot x.
```
