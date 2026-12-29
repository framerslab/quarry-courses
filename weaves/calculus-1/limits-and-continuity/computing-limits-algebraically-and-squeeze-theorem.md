---
id: e08fd801-8574-503b-99a3-8007a5336692
slug: computing-limits-algebraically-and-squeeze-theorem
title: Limit laws and the Squeeze Theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Limit laws and the Squeeze Theorem

## In plain words

Picture walking down a corridor whose floor and ceiling pinch together toward the same height L, or reading a blueprint to find a room's exact ceiling height without guessing from sample points. **Limit laws** let you compute limits algebraically from simpler pieces.

Direct substitution gives the two-sided limit whenever the expression is built from polynomials, sums, differences, products, quotients with a nonzero denominator at x = a, and roots defined at and on both sides of x = a: evaluate the formula directly at x = a.

When direct substitution produces the **indeterminate form** [[0|0]], the limit requires extra work. Try rewriting the expression for x ≠ a by factoring, multiplying by a conjugate, or combining fractions over a common denominator so a shared factor cancels; for trigonometric or oscillating forms, use special limits or the **Squeeze Theorem**, which traps the function between two outer curves that converge to the same limit L.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 0
  k: 0
  xr:
  - -2.5
  - 2.5
  yr:
  - -5
  - 5
  compare:
    fn: square
    a: -1
    h: 0
    k: 0
  points:
  - - 0
    - 0
    - pinched to 0
caption: The curves y = x² and y = −x² pinch together at (0, 0), squeezing any curve between them to 0.
```

![The graph of y = x² for x from −2.5 to 2.5, solid, beside y = −x², dashed.](./assets/diagrams/computing-limits-algebraically-and-squeeze-theorem-picture-1.svg)

## Why it works

When f(x) stays within small error of L and g(x) stays within small error of M, the error in f(x) + g(x) is bounded by the sum of their individual errors, and the error in f(x)g(x) is bounded using |f(x)g(x) − LM| ≤ |f(x)|·|g(x) − M| + |M|·|f(x) − L|; for a quotient with M ≠ 0, keeping g(x) close to M bounds |g(x)| away from 0 (for instance |g(x)| ≥ |M|/2), preventing small numerator or denominator errors from being magnified without bound. When two functions agree at every point near a except a itself, their limits at a must be identical because a limit never evaluates at a.

## The rule

If lim_{x → a} f(x) = L and lim_{x → a} g(x) = M both exist as finite real numbers, then limits distribute over sums (L + M), differences (L − M), products (LM), and quotients ([[L|M]] when M ≠ 0). Squeeze Theorem: if g(x) ≤ f(x) ≤ h(x) near a and lim_{x → a} g(x) = lim_{x → a} h(x) = L, then lim_{x → a} f(x) = L. Special trig limits (radians): lim_{θ → 0} [[sin θ|θ]] = 1 and lim_{θ → 0} [[1 − cos θ|θ]] = 0 (since for θ near 0 with 1 + cos θ ≠ 0, [[1 − cos θ|θ]] = [[1 − cos²θ|θ(1 + cos θ)]] = ([[sin θ|θ]]) · [[sin θ|1 + cos θ]] → 1 · [[0|2]] = 0).

## How to do it

1. Try direct substitution first: when direct substitution applies for the two-sided limit at x = a, evaluate f(a) and stop.
2. If [[0|0]] appears, analyze the limit by algebraic rewriting (factoring, radical conjugates, common denominators), bounds such as the Squeeze Theorem, or known trigonometric limits such as lim_{θ → 0} [[sin θ|θ]] = 1.
3. When an algebraic rewrite exposes a shared factor (x − a), cancel it for x ≠ a; if the reduced expression is continuous at x = a, substitute x = a, and otherwise analyze the reduced expression (for example, [[x|x²]] reduces to [[1|x]] for x ≠ 0 and has no finite two-sided limit at 0).
4. For a product u(x) sin([[1|x]]) or u(x) cos([[1|x]]), use |sin([[1|x]])| ≤ 1 (or |cos([[1|x]])| ≤ 1) to write |u(x) sin([[1|x]])| ≤ |u(x)|, which gives the two-sided bound −|u(x)| ≤ u(x) sin([[1|x]]) ≤ |u(x)| for the original product (even if u(x) changes sign). These outer bounds share a limit when |u(x)| → 0, in which case both approach 0 and the Squeeze Theorem forces the product to 0; if two outer bounds approach different limits, that pair of bounds does not settle the limit and tighter bounds or another method are needed.

## Worked example

```quarry-example
id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/example
title: Evaluating a 0/0 limit by factoring
q: 'Compute lim_{x → −2} [[2x² + 7x + 6|x + 2]]. In plain words: check substitution, factor out the zero factor, then evaluate.'
steps:
- do: 'Plug in x = −2: numerator 2(−2)² + 7(−2) + 6 = 8 − 14 + 6 = 0 and denominator −2 + 2 = 0.'
  because: Direct substitution produces the indeterminate form [[0|0]], signaling a common (x + 2) factor to cancel for x ≠ −2.
- do: 'Factor the numerator: [[(2x + 3)(x + 2)|x + 2]].'
  because: Expanding (2x + 3)(x + 2) gives 2x² + 4x + 3x + 6 = 2x² + 7x + 6.
- do: Cancel (x + 2) for x ≠ −2 to obtain lim_{x → −2} (2x + 3) = 2(−2) + 3 = −1.
  because: Two expressions that agree for all x ≠ −2 share the same limit as x → −2, and because 2x + 3 is a continuous polynomial, its limit at −2 equals its direct value 2(−2) + 3 = −1.
a: −1
check: For all x ≠ −2, the reduced expression 2x + 3 satisfies |(2x + 3) − (−1)| = 2|x + 2|, which tends to 0 as x → −2 and verifies the exact limit −1 (illustrated at x = −1.99, where the value is −0.98).
```

## The trap

Applying the quotient limit law when the denominator's limit is 0. You cannot split lim_{x → 2} [[x² − 4|x − 2]] into [[0|0]]; the quotient law holds only when the denominator approaches a nonzero number.

## Other ways to see it

```quarry-ways
- label: Direct substitution first
  text: Before doing any algebra, check whether the formula is known to be continuous at x = a. For polynomials and any rational, root, trig, exponential, or log function where a lies in the interior of the domain, the two-sided limit equals f(a) by direct substitution; at a closed domain endpoint a that bounds an interval of domain points on one side (such as x = 0 for √{x}, defined on [0, ∞)), direct substitution gives the matching one-sided limit from that side (whereas an isolated domain point such as x = 0 for √{−x²} has no nearby domain inputs and no one-sided limit).
- label: Clearing a 0/0 form
  text: If substitution produces [[0|0]], try factoring polynomials, rationalizing radicals with a conjugate (a − b)(a + b) = a² − b², or merging fractions over a common denominator. These techniques sometimes expose a common factor (x − a) that can be canceled for x ≠ a; a [[0|0]] form alone does not guarantee algebraic cancellation, as expressions such as [[sin x|x]] near 0 require other methods.
  visual:
    kind: area
    params:
      rows:
      - √{x}
      - −3
      cols:
      - √{x}
      - "+3"
      cells:
      - - x
        - "3√{x}"
      - - −3√{x}
        - −9
    caption: A signed multiplication grid for (√{x} − 3)(√{x} + 3) cancels +3√{x} and −3√{x} to leave x − 9.
- label: Trapping with the Squeeze Theorem
  text: For f(x) = x² sin([[1|x]]) near x = 0, direct substitution fails and sin([[1|x]]) oscillates infinitely often, yet because −1 ≤ sin([[1|x]]) ≤ 1 we have −x² ≤ x² sin([[1|x]]) ≤ x². Since both outer parabolas meet at 0 as x → 0, the Squeeze Theorem forces lim_{x → 0} x² sin([[1|x]]) = 0.
```

## Ways to say and write it

```quarry-forms
words: if g is at most f and f is at most h, and g and h meet at L, then f meets at L
sentence: A function sandwiched between two bounds that share a common limit at a is forced to share that same limit.
math:
- g(x) ≤ f(x) ≤ h(x)
- lim_{x → a} g(x) = lim_{x → a} h(x) = L ⇒ lim_{x → a} f(x) = L
- lim_{θ → 0} [[sin θ|θ]] = 1
analogy: A hiker walking between two valley walls that pinch into a single pass must emerge at the pass.
```

## Strategy

```quarry-strategy
title: Choosing an algebraic limit method
steps:
- First check whether direct substitution gives the two-sided limit at x = a; if so, evaluate f(a).
- 'Otherwise inspect the form at x = a: [[0|0]], nonzero over zero, a piecewise boundary, or a domain endpoint.'
- Apply factoring, conjugates, common denominators, special trig limits, or the Squeeze Theorem as appropriate.
flow:
- ask: Does direct substitution give the two-sided limit at x = a?
  "yes": Evaluate f(a) directly.
  "no": Check whether substituting x = a into a quotient gives [[0|0]] (or inspect one-sided limits at a piecewise boundary or closed domain endpoint).
- ask: Is the form [[0|0]]?
  "yes": A [[0|0]] form signals that further analysis is needed without ensuring any single rewrite will succeed. Try factoring, conjugate multiplication, combining fractions over a common denominator, the special limit [[sin θ|θ]] → 1, or upper and lower bounds via the Squeeze Theorem, then evaluate the resulting limit.
  "no": For a quotient whose numerator approaches a nonzero number and whose denominator approaches 0 with a fixed sign on a side, that one-sided limit is +∞ or −∞; if the denominator changes sign infinitely often near a (as in [[1|x sin([[1|x]])]] near 0), or for other forms such as piecewise boundaries, endpoints, or oscillations, analyze each side separately.
```

## Common mistakes

```quarry-counter
- wrong: lim_{x → 0} [[sin(5x)|x]] = 1 because lim_{θ → 0} [[sin θ|θ]] = 1.
  why: The angle inside sine is 5x, so the matching denominator must also be 5x, not x.
  right: 'Multiply top and bottom by 5: 5 · lim_{x → 0} [[sin(5x)|5x]] = 5 · 1 = 5.'
- wrong: Because −1 ≤ cos([[1|x]]) ≤ 1, multiplying by x gives −x ≤ x cos([[1|x]]) ≤ x for all x ≠ 0.
  why: When x < 0, multiplying by x reverses the inequalities.
  right: 'Use absolute values instead: |x cos([[1|x]])| = |x| · |cos([[1|x]])| ≤ |x|, which gives −|x| ≤ x cos([[1|x]]) ≤ |x| for all x ≠ 0, and both outer bounds approach 0.'
```

## Tips

- Keep writing the lim_{x → a} symbol on every algebraic rewrite line until the step where you actually evaluate the limit, whether by direct substitution, a limit law, or a theorem such as the Squeeze Theorem.
- Leave the denominator factored when multiplying by a conjugate so the canceled factor stays visible.

## Reminders

```quarry-remind
- skill: Factoring quadratics
  text: Factor a² − b² = (a − b)(a + b) and look for (x − a) whenever a polynomial equals 0 at x = a.
- skill: Multiplying by a conjugate
  text: (√{A} − B)(√{A} + B) = A − B² removes the square root cleanly.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/ladder/rung-1-direct-substitution
  title: 'Rung 1: direct substitution'
  q: Compute lim_{x → −2} (3x² − 4x + 5).
  steps:
  - do: 'Substitute x = −2 into each term: 3(−2)² − 4(−2) + 5.'
    because: Polynomials allow direct substitution at every real number.
  - do: 'Evaluate the arithmetic: 3(4) + 8 + 5 = 12 + 8 + 5 = 25.'
    because: (−2)² = 4 and −4(−2) = +8.
  a: "25"
  check: Because 3x² − 4x + 5 is a polynomial, it is continuous at −2, so evaluating 3(−2)² − 4(−2) + 5 = 25 verifies the exact limit (illustrated at x = −1.99, where the value is 24.8403).
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/ladder/rung-2-conjugate-rationalization
  title: 'Rung 2: rationalizing with a conjugate'
  q: Compute lim_{x → 9} [[√{x} − 3|x − 9]].
  steps:
  - do: As x → 9, both the numerator √{x} − 3 and the denominator x − 9 approach 0, giving the indeterminate form [[0|0]]. Multiply top and bottom by the conjugate √{x} + 3.
    because: Multiplying by [[√{x} + 3|√{x} + 3]] clears the square root in the numerator without changing the value.
  - do: 'Simplify the numerator: (√{x} − 3)(√{x} + 3) = x − 9, giving [[x − 9|(x − 9)(√{x} + 3)]].'
    because: (a − b)(a + b) = a² − b² leaves the matching factor (x − 9).
  - do: 'Cancel (x − 9) for x ≠ 9 and substitute x = 9: [[1|√{9} + 3]] = [[1|6]].'
    because: The denominator √{x} + 3 is nonzero at x = 9.
  a: '[[1|6]]'
  check: For x ≥ 0 with x ≠ 9, the expression equals [[1|√{x} + 3]], which is continuous at x = 9 and evaluates there to [[1|√{9} + 3]] = [[1|6]], verifying the limit (illustrated at x = 9.0601, where the value is about 0.1664).
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/ladder/rung-3-combining-fractions
  title: 'Rung 3: combining a complex fraction'
  q: Compute lim_{x → 0} [[[[1|x + 5]] − [[1|5]]|x]].
  steps:
  - do: 'Plug in x = 0: [[1|0 + 5]] − [[1|5]] = 0 in the numerator and 0 in the denominator.'
    because: Direct substitution yields the indeterminate form [[0|0]], so rewrite the complex fraction to expose a factor of x.
  - do: 'Combine the numerator over the common denominator 5(x + 5): [[5 − (x + 5)|5(x + 5)]] = [[−x|5(x + 5)]].'
    because: Merging the numerator fractions simplifies the difference to −x, exposing the factor of x to cancel.
  - do: 'Divide by x (cancel x ≠ 0): lim_{x → 0} [[−1|5(x + 5)]] = [[−1|25]].'
    because: Once x cancels, direct substitution yields a finite value.
  a: −[[1|25]]
  check: For x ≠ 0 and x ≠ −5, the expression equals [[−1|5(x + 5)]], which is continuous at x = 0 and evaluates there to [[−1|5(5)]] = −[[1|25]], verifying the limit (illustrated at x = 0.01, where the value is about −0.03992).
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/ladder/rung-4-squeeze-theorem
  title: 'Rung 4: Squeeze Theorem on an oscillation'
  q: Compute lim_{x → 0} x² sin([[3|x]]).
  steps:
  - do: 'Bound the sine factor: −1 ≤ sin([[3|x]]) ≤ 1 for all x ≠ 0.'
    because: Sine stays between −1 and 1 no matter how fast [[3|x]] grows.
  - do: 'Multiply through by x² ≥ 0: −x² ≤ x² sin([[3|x]]) ≤ x².'
    because: Because x² > 0 for every x ≠ 0, multiplying by this positive factor preserves the weak inequalities.
  - do: 'Take limits of both bounds: lim_{x → 0} (−x²) = 0 and lim_{x → 0} x² = 0, so lim_{x → 0} x² sin([[3|x]]) = 0.'
    because: By the Squeeze Theorem, the trapped expression must match the shared limit 0.
  a: "0"
  check: For every x ≠ 0 in any punctured interval around 0, |x² sin([[3|x]])| ≤ x², and since x² → 0 as x → 0, the limit is verified as 0 (for instance, at x = 0.01 the bound gives |x² sin(300)| ≤ 0.0001).
```

## Flash cards

```quarry-flash
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/flash/indeterminate-form
  q: indeterminate form
  a: A limit shape such as [[0|0]] or [[∞|∞]] whose value cannot be told from the form alone; settling the limit requires further analysis, such as algebraic rewriting, bounds like the Squeeze Theorem, or known limit results.
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/flash/squeeze-theorem-statement
  q: State the Squeeze Theorem.
  a: If g(x) ≤ f(x) ≤ h(x) near a and lim_{x → a} g(x) = lim_{x → a} h(x) = L, then lim_{x → a} f(x) = L.
- id: calculus-1/limits-and-continuity/computing-limits-algebraically-and-squeeze-theorem/flash/fundamental-trig-limit
  q: What is lim_{θ → 0} [[sin θ|θ]] when θ is in radians?
  a: "1."
```
