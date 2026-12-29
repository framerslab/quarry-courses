---
id: "4423ba69-0be9-5231-a59f-1a5f86eb52fd"
slug: integration-by-u-substitution
title: Integration by u-substitution
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Integration by u-substitution

## In plain words

Converting a whole receipt from euros to dollars once up front is easier than translating each item back and forth. **u-substitution** does the same for integrals of composite functions: you rename the inner expression u = g(x) and replace g'(x) dx with du, turning a tangled integral into a simpler one in u by running the Chain Rule in reverse.

## Picture

```quarry-visual
kind: machine
params:
  input: ∫ (x² + 3)^{4} · 2x dx
  rule: u = x² + 3, du = 2x dx
  output: ∫ u^{4} du
caption: Setting u = x² + 3 matches 2x dx with du, turning ∫ (x² + 3)^{4} · 2x dx into the plain power integral ∫ u^{4} du.
```

![A function machine: ∫ (x² + 3)⁴ · 2x dx goes in, the rule is u = x² + 3, du = 2x dx, and ∫ u⁴ du comes out.](./assets/diagrams/integration-by-u-substitution-picture-1.svg)

## Why it works

Plain antiderivative tables cover only simple inputs like x^{n}, e^{x}, or cos(x). Real models almost always wrap inner expressions inside roots, exponents, or trig functions, making u-substitution the main workhorse for evaluating integrals.

## The rule

When g is continuously differentiable on the interval and f is continuous on an interval containing the range of g (with u = g(x), du = g'(x) dx): indefinite u-substitution gives ∫ f(g(x)) g'(x) dx = F(g(x)) + C whenever F' = f (evaluating ∫ f(u) du = F(u) + C and substituting back u = g(x)); definite u-substitution gives ∫_{a}^{b} f(g(x)) g'(x) dx = ∫_{g(a)}^{g(b)} f(u) du. On [−a, a]: continuous odd f integrates to 0; continuous even f integrates to 2 ∫_{0}^{a} f(x) dx.

## How to do it

1. Select u = g(x) as an inner expression whose derivative matches another factor up to a constant.
2. Differentiate to write du = g'(x) dx and isolate the piece multiplying dx.
3. Translate the entire integrand into u and du; if leftover x-factors remain, express them directly in terms of u (or solve u = g(x) for x on intervals where g is one-to-one, splitting into separate branches if needed).
4. Convert definite limits to u = g(a) and u = g(b) (or, for indefinite integrals, replace u with g(x) at the end and add + C).

## Worked example

```quarry-example
id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution/example
title: Back-substitution and definite u-substitution with u = cos(2x)
q: Evaluate (a) ∫ x√{x + 3} dx using back-substitution and (b) ∫_{0}^{π/4} sin(2x) cos²(2x) dx by changing limits.
steps:
- do: For (a), let u = x + 3 so du = dx and x = u − 3; rewrite as ∫ (u − 3)u^{1/2} du.
  because: Setting u = x + 3 replaces x + 3 inside the radical so √{x + 3} becomes √{u}, and solving for the separate factor x gives x = u − 3 (with du = dx), rewriting the entire integrand in terms of u so it expands into plain power terms.
- do: 'Distribute and integrate: ∫ (u^{3/2} − 3u^{1/2}) du = [[2|5]]u^{5/2} − 2u^{3/2} + C = [[2|5]](x + 3)^{5/2} − 2(x + 3)^{3/2} + C.'
  because: By the reverse power rule, ∫ u^{3/2} du = [[u^{5/2}|5/2]] + C₁ = [[2|5]]u^{5/2} + C₁ and ∫ (−3u^{1/2}) du = −3 · [[2|3]]u^{3/2} + C₂ = −2u^{3/2} + C₂; combining the constants into C and replacing u with x + 3 finishes the indefinite integral in the original variable x.
- do: 'For (b), let u = cos(2x) so du = −2 sin(2x) dx and sin(2x) dx = −[[1|2]] du. Update bounds: x = 0 gives u = 1; x = [[π|4]] gives u = cos([[π|2]]) = 0.'
  because: cos(2x) sits inside the square and its derivative matches sin(2x) up to the constant −2.
- do: 'Integrate with updated u-bounds: ∫_{1}^{0} −[[1|2]]u² du = [[1|2]] ∫_{0}^{1} u² du = [[1|2]][ [[u³|3]] ]_{0}^{1} = [[1|6]].'
  because: Swapping limits [1, 0] to [0, 1] cancels the minus sign cleanly.
a: (a) [[2|5]](x + 3)^{5/2} − 2(x + 3)^{3/2} + C; (b) [[1|6]].
check: Differentiating (a) gives (x + 3)^{3/2} − 3(x + 3)^{1/2} = x√{x + 3}; differentiating −[[1|6]]cos³(2x) gives sin(2x)cos²(2x) with 0 − (−[[1|6]]) = [[1|6]].
```

## The trap

Pulling a factor that depends on the integration variable across the integral sign (such as writing ∫ √{x² + 1} dx = [[1|2x]] ∫ √{u} du with u = x² + 1): only factors independent of the variable of integration can factor outside an integral (so a parameter independent of the integration variable can come out, whereas here [[1|2x]] cannot come outside ∫ √{u} du because x depends on u on each branch).

## Other ways to see it

```quarry-ways
- label: Matching u and du to undo the Chain Rule
  text: When an integrand contains an inner expression g(x) alongside a constant multiple of g'(x), setting u = g(x) collapses f(g(x)) g'(x) dx into f(u) du. Integrate in u, then substitute g(x) back for indefinite integrals.
- label: Converting definite integral bounds to u
  text: For a definite integral, converting x = a and x = b directly to u = g(a) and u = g(b) lets you finish entirely in u without ever substituting back to x.
  visual:
    kind: mapping
    params:
      pairs:
      - - x = 0
        - u = 3
      - - x = 2
        - u = 7
      ok: true
    caption: Under u = x² + 3, x-bounds 0 and 2 map directly to u-bounds 3 and 7.
- label: Back-substitution and even/odd symmetry on [−a, a]
  text: If an extra x remains after substituting du (as in ∫ x(x − 1)⁵ dx), solve u = x − 1 for x = u + 1, substitute to get ∫ (u + 1)u⁵ du = ∫ (u⁶ + u⁵) du, and integrate term by term. On any symmetric interval [−a, a] with continuous f, odd symmetry (f(−x) = −f(x)) makes ∫_{−a}^{a} f(x) dx = 0, while even symmetry (f(−x) = f(x)) gives 2 ∫_{0}^{a} f(x) dx.
  visual:
    kind: graph
    params:
      fn: cube
      xr:
      - -2
      - 2
      yr:
      - -8
      - 8
      points:
      - - -2
        - -8
        - (−2, −8)
      - - 2
        - 8
        - (2, 8)
    caption: Odd symmetry of y = x³ on [−2, 2] cancels negative and positive areas to 0.
```

## Ways to say and write it

```quarry-forms
words: Set u = g(x) and du = g'(x) dx, integrate f(u) du, then substitute back to x (or convert the bounds to g(a) and g(b)).
sentence: u-substitution simplifies composite integrals by running the Chain Rule backwards.
math:
- ∫ f(g(x)) g'(x) dx = ∫ f(u) du = F(g(x)) + C
- ∫_{a}^{b} f(g(x)) g'(x) dx = ∫_{g(a)}^{g(b)} f(u) du
analogy: Converting a recipe written in mixed scoops into one standard cup unit, scaling the whole dish in cups, and converting back at the end.
```

## Strategy

```quarry-strategy
title: Choosing u and handling leftovers
steps:
- Check symmetry first if limits are [−a, a].
- Try setting u to an inner argument (inside a power, radical, exponent, or denominator).
- Verify every x converts cleanly into u before integrating.
flow:
- ask: Does an extra x factor remain after substituting du?
  "yes": Check if u = g(x) solves cleanly for x (for example u = x − 1 gives x = u + 1) and back-substitute before expanding.
  "no": Factor any leftover constant outside the integral and integrate in u directly.
```

## Common mistakes

```quarry-counter
- wrong: Any definite integral ∫_{−a}^{a} f(x) dx equals 0 whenever f(0) = 0.
  why: For f(x) = x², f(0) = 0 yet f is even, so ∫_{−2}^{2} x² dx = 2 ∫_{0}^{2} x² dx = [[16|3]] ≠ 0.
  right: For an integrable (such as continuous) function on [−a, a], odd symmetry f(−x) = −f(x) gives ∫_{−a}^{a} f(x) dx = 0, whereas f(0) = 0 alone does not; odd symmetry is sufficient but not necessary (for a > 0, the even function x² − [[a²|3]] also integrates to 0 on [−a, a]).
- wrong: After substituting u = g(x), always place the smaller u-number on the bottom without changing signs.
  why: If g is decreasing, g(a) > g(b), so swapping them without negating flips the sign of the answer.
  right: Always map lower x-bound to lower u-bound and upper x-bound to upper u-bound; negate only if you swap them.
```

## Tips

- Never mix x and u inside the same integral sign; finish translating every piece before integrating.
- For ∫ tan(x) dx = ∫ [[sin x|cos x]] dx, letting u = cos x gives −ln|cos x| + C in two lines.

## Reminders

```quarry-remind
- skill: Chain Rule and implicit differentiation
  text: u-substitution literally reverses [[d|dx]] F(g(x)) = F'(g(x)) g'(x).
- skill: Fundamental Theorem of Calculus
  text: Updating bounds to g(a) and g(b) lets FTC Part 2 finish definite substitutions directly in u.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution/ladder/rung-1-power-sub
  title: 'Rung 1: constant scaling in u-substitution'
  q: Evaluate ∫ 5x(x² − 4)³ dx.
  steps:
  - do: Set u = x² − 4, giving du = 2x dx and x dx = [[1|2]] du.
    because: The inner quadratic's derivative 2x matches the factor x up to a constant.
  - do: Integrate [[5|2]] ∫ u³ du = [[5|2]] · [[u^{4}|4]] + C = [[5|8]](x² − 4)^{4} + C.
    because: By the reverse power rule, ∫ u³ du = [[u^{4}|4]] + C, and multiplying by the factor [[5|2]] gives [[5|8]]u^{4} + C; then replace u with x² − 4 so the final answer is in x.
  a: '[[5|8]](x² − 4)^{4} + C.'
  check: '[[d|dx]]([[5|8]](x² − 4)^{4}) = [[5|2]](x² − 4)³ · 2x = 5x(x² − 4)³.'
- id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution/ladder/rung-2-log-definite
  title: 'Rung 2: definite integral yielding a natural log'
  q: Evaluate ∫_{0}^{3} [[2x|x² + 1]] dx.
  steps:
  - do: Let u = x² + 1 so du = 2x dx; x = 0 gives u = 1 and x = 3 gives u = 10.
    because: The numerator 2x is the exact derivative of the denominator.
  - do: Evaluate ∫_{1}^{10} [[1|u]] du = [ ln|u| ]_{1}^{10} = ln 10 − ln 1 = ln 10.
    because: ln 1 = 0 and both bounds are positive.
  a: ln 10.
  check: Differentiating F(x) = ln(x² + 1) returns [[2x|x² + 1]], and FTC Part 2 gives F(3) − F(0) = ln 10 − ln 1 = ln 10.
- id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution/ladder/rung-3-odd-symmetry
  title: 'Rung 3: exploiting odd symmetry'
  q: Evaluate ∫_{−5}^{5} [[x³|x^{4} + 7]] dx.
  steps:
  - do: 'Check continuity and symmetry: x^{4} + 7 ≥ 7 > 0 everywhere, and f(−x) = [[(−x)³|(−x)^{4} + 7]] = −f(x).'
    because: The denominator never vanishes and the function is odd.
  - do: Conclude ∫_{−5}^{5} [[x³|x^{4} + 7]] dx = 0 by odd symmetry on [−5, 5].
    because: Equal and opposite signed areas on [−5, 0] and [0, 5] cancel completely.
  a: "0."
  check: Substituting u = x^{4} + 7 (so du = 4x³ dx) maps both x = −5 and x = 5 to u = 632, giving [[1|4]] ∫_{632}^{632} [[1|u]] du = 0.
```

## Flash cards

```quarry-flash
- id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution/flash/u-substitution
  q: u-substitution
  a: When g is continuously differentiable and f is continuous on an interval containing the range of g (with F' = f), setting u = g(x) and du = g'(x) dx gives ∫ f(g(x)) g'(x) dx = F(g(x)) + C.
- id: calculus-1/integration-and-the-fundamental-theorem/integration-by-u-substitution/flash/definite-bound-change
  q: How do definite integral bounds change under u = g(x)?
  a: When g is continuously differentiable on [a, b] and f is continuous on an interval containing the range of g, lower bound a becomes g(a) and upper bound b becomes g(b), so ∫_{a}^{b} f(g(x)) g'(x) dx = ∫_{g(a)}^{g(b)} f(u) du.
```
