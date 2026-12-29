---
id: b3fd8e32-b139-54a2-acc9-9043e8c274f2
slug: infinite-limits-and-limits-at-infinity
title: Infinite limits and asymptotes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Infinite limits and asymptotes

## In plain words

Infinity appears in calculus in two distinct ways. Near a finite number a, a function has a **vertical asymptote** x = a whenever at least one one-sided limit equals +∞ or −∞; a **two-sided infinite limit** exists only when both sides tend to the same signed infinity (+∞ or −∞). When inputs x march far out toward ∞ or −∞ and the curve levels off near a finite height L, we have a limit at infinity and a **horizontal asymptote** y = L. Picture zooming in on a sheer vertical cliff versus looking miles down a flat highway toward the horizon.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: 1
  h: 2
  k: 1
  xr:
  - -4
  - 8
  yr:
  - -5
  - 7
  marks:
  - asymptotes
  hlines:
  - 1
caption: y = 1/(x − 2) + 1 climbs and plunges along the vertical asymptote x = 2 and approaches y = 1 arbitrarily closely far out.
```

![The graph of y = 1/(x − 2) + 1 for x from −4 to 8, with the asymptotes marked.](./assets/diagrams/infinite-limits-and-limits-at-infinity-picture-1.svg)

## Why it works

Near a reduced denominator zero, dividing a nonzero number by an ever-smaller fraction magnifies the quotient past every bound; the signs of numerator and denominator pick +∞ or −∞. Unbounded outputs alone do not create an infinite limit: an oscillating function such as [[1|x]] sin([[1|x]]) hits arbitrarily large positive and negative values near 0 while also returning to 0 at x = [[1|nπ]] for every nonzero integer n, so neither side tends to +∞ or −∞. Far away from the origin, the highest power of x swamps every lower power, so the ratio of leading terms dictates end behavior.

## The rule

Vertical asymptote x = a: at least one of lim_{x → a^{−}} f(x) or lim_{x → a^{+}} f(x) is ∞ or −∞. Horizontal asymptote y = L: lim_{x → ∞} f(x) = L or lim_{x → −∞} f(x) = L. For any real p > 0, lim_{x → ∞} [[c|x^{p}]] = 0 and lim_{x → ±∞} [[c|&#124;x&#124;^{p}]] = 0 (and lim_{x → −∞} [[c|x^{p}]] = 0 whenever x^{p} is real for negative x, such as positive integer p). When x < 0, √{x²} = |x| = −x.

## How to do it

1. For vertical asymptotes of a rational function, cancel any common factors first; every remaining denominator zero gives a vertical asymptote.
2. For one-sided infinite limits of a rational function at a denominator zero x = a, first cancel any common factors so the reduced numerator is nonzero at a, then compare the signs of the reduced numerator and denominator on the chosen side of a.
3. For limits as x → ±∞ of rational functions, divide numerator and denominator by the highest power of x in the denominator; for radical ratios, divide by the effective dominant growth power of the denominator (for example, √{x⁴ + 1} grows like x², not x⁴), using √{x²} = |x|.
4. Once every remaining piece in the numerator and denominator approaches a finite limit (with a nonzero denominator limit), apply the finite arithmetic limit laws and replace each [[c|x^{p}]] term (where p > 0 and x^{p} is real in the limit direction) with 0, using √{x²} = −x whenever x → −∞; never replace one sub-expression by 0 while another factor diverges (for example, x(√{1 + [[1|x]]} − 1) → [[1|2]] as x → ∞, whereas replacing [[1|x]] by 0 first gives 0).

## Worked example

```quarry-example
id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/example
title: Asymptotes of a rational function
q: Find all vertical and horizontal asymptotes of r(x) = [[6x² + 5x − 1|2x² − 8]].
steps:
- do: 'Factor the denominator: 2x² − 8 = 2(x − 2)(x + 2), with zeros x = 2 and x = −2.'
  because: Candidates for vertical asymptotes occur where the denominator is 0.
- do: 'Test the numerator at both zeros: 6(2)² + 5(2) − 1 = 33 ≠ 0 and 6(−2)² + 5(−2) − 1 = 13 ≠ 0.'
  because: Canceling (x − 2) or (x + 2) would require the numerator polynomial to vanish at x = 2 or x = −2 by the Factor Theorem; since the numerator is nonzero at both inputs, neither factor cancels and both x = 2 and x = −2 are vertical asymptotes.
- do: 'Divide top and bottom by x²: r(x) = [[6 + [[5|x]] − [[1|x²]]|2 − [[8|x²]]]] (for x ≠ 0, ±2). As x → ±∞, r(x) → [[6|2]] = 3.'
  because: Each term with a constant numerator and a positive power of x in the denominator approaches 0 as x grows large in magnitude.
a: |-
  Vertical asymptotes: x = −2, x = 2
  Horizontal asymptote: y = 3
check: The normalized ratio [[6 + [[5|x]] − [[1|x²]]|2 − [[8|x²]]]] has numerator tending to 6 and denominator tending to 2 as x → ±∞, verifying the horizontal asymptote y = 3; meanwhile, the surviving factors (x − 2) and (x + 2) in the denominator with nonzero numerator values 33 and 13 verify the vertical asymptotes x = 2 and x = −2 (illustrated by r(100) ≈ 3.026 and r(2.001) ≈ 4127.59).
```

## The trap

Assuming every function has at most one horizontal asymptote, or writing √{x²} = x as x → −∞. For example, [[√{4x² + 1}|x + 3]] approaches +2 as x → ∞ and −2 as x → −∞, giving two distinct horizontal asymptotes.

## Other ways to see it

```quarry-ways
- label: Shifted reciprocal asymptotes
  text: With a ≠ 0 and b ≠ 0, the shifted reciprocal curve y = [[a|b(x − h)]] + k has vertical asymptote x = h (from the horizontal shift h) and horizontal asymptote y = k (from the vertical shift k). If a = 0 and b ≠ 0 the graph is the constant line y = k with a hole at x = h; if b = 0 the formula is undefined everywhere.
  visual:
    kind: graph
    params:
      fn: recip
      a: -2
      b: 1
      h: -1
      k: 3
      xr:
      - -7
      - 5
      yr:
      - -3
      - 9
      marks:
      - asymptotes
    caption: The shifted reciprocal curve y = [[a|b(x − h)]] + k shown with a = −2, b = 1, h = −1, and k = 3 has vertical asymptote x = −1 (x = h) and horizontal asymptote y = 3 (y = k).
- label: Even vs odd denominator powers
  text: Near x = 1, [[1|(x − 1)²]] stays positive on both sides so both branches climb to +∞. By contrast, [[1|x − 1]] changes sign across x = 1, plunging to −∞ on the left and climbing to +∞ on the right.
  visual:
    kind: graph
    params:
      fn: recip2
      a: 1
      h: 1
      k: 0
      xr:
      - -3
      - 5
      yr:
      - -1
      - 8
      marks:
      - asymptotes
    caption: For y = 1/(x − 1)², the squared denominator stays positive, sending both sides to +∞.
- label: Dividing by the highest power of x
  text: 'Watch [[3x² + 5|x² − 1]] as x grows: at x = 10 it equals [[305|99]] ≈ 3.081; at x = 100 it equals [[30005|9999]] ≈ 3.0008; at x = 1000 it equals [[3000005|999999]] ≈ 3.000008. As |x| grows, lower-degree terms become negligible compared to x², so the ratio locks onto the leading-coefficient quotient [[3|1]] = 3.'
```

## Ways to say and write it

```quarry-forms
words: the limit as x approaches infinity equals L
sentence: As x grows without bound in the positive direction, f(x) settles arbitrarily close to the horizontal line y = L.
math:
- lim_{x → a^{+}} f(x) = ∞
- lim_{x → ∞} f(x) = L
- lim_{x → −∞} f(x) = L
analogy: A skyscraper wall rises straight up at one street address (vertical asymptote), while a long bridge levels out toward sea level miles ahead (horizontal asymptote).
```

## Strategy

```quarry-strategy
title: Finding horizontal asymptotes of a rational function
steps:
- 'First check whether the numerator is identically 0 (with a nonzero denominator): if so, the rational function equals 0 on its domain and has horizontal asymptote y = 0.'
- Otherwise compare the highest degree n of the nonzero numerator terms with the highest degree d of the nonzero denominator terms.
- Divide every term in numerator and denominator by x^{d} and evaluate the surviving terms as x → ±∞.
flow:
- ask: Is the numerator identically 0 (with a nonzero denominator)?
  "yes": The rational function equals 0 on its domain and has horizontal asymptote y = 0.
  "no": Compare the degrees n and d of the highest nonzero terms in the numerator and denominator.
- ask: Is numerator degree n less than denominator degree d?
  "yes": The horizontal asymptote is y = 0.
  "no": Check whether n equals d.
- ask: Does n equal d?
  "yes": The horizontal asymptote is y = (leading top coefficient) ÷ (leading bottom coefficient).
  "no": The function grows without bound and has no horizontal asymptote.
```

## Common mistakes

```quarry-counter
- wrong: f(x) = [[x² − 16|x² − 5x + 4]] has vertical asymptotes at both x = 1 and x = 4 because the denominator vanishes at both points.
  why: Factoring gives [[(x − 4)(x + 4)|(x − 4)(x − 1)]], so the factor (x − 4) cancels for x ≠ 4; as x → 4, f(x) approaches [[8|3]], leaving a removable hole rather than an infinite blow-up.
  right: Only x = 1 is a vertical asymptote (the surviving factor in the reduced denominator); x = 4 is a removable hole at (4, [[8|3]]).
```

## Tips

- Determine the eventual sign as x → −∞ from the signs of the dominant leading terms for arbitrarily large negative x (a single test value such as x = −100 can mislead, as in [[x + 101|x]], which is negative at −100 yet positive for all x < −101 and tends to 1).
- A graph can cross its own horizontal asymptote at finite inputs; the asymptote describes behavior only as x → ±∞.

## Reminders

```quarry-remind
- skill: Horizontal and slant asymptotes
  text: For a rational function, the ratio of leading terms governs large-|x| behavior and gives the horizontal asymptote when numerator and denominator share the same degree.
- skill: Limit laws and the Squeeze Theorem
  text: When every individual piece has a finite limit, sum limits and quotient limits whose denominator limit is nonzero evaluate piece by piece.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/ladder/rung-1-one-sided-infinite
  title: 'Rung 1: sign analysis of a one-sided infinite limit'
  q: Evaluate lim_{x → 3^{−}} [[5|x − 3]].
  steps:
  - do: 'Check signs as x approaches 3 from the left (such as x = 2.999): numerator is +5, denominator x − 3 = −0.001 is tiny and negative.'
    because: A positive number divided by a tiny negative number is a large negative number.
  - do: Conclude lim_{x → 3^{−}} [[5|x − 3]] = −∞.
    because: The magnitude grows without bound while the sign stays negative.
  a: −∞
  check: For any M > 0, whenever 0 < 3 − x < [[5|M]] we have [[5|x − 3]] < −M, verifying the limit −∞ (illustrated at x = 2.9999, where the quotient is −50000).
- id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/ladder/rung-2-bottom-heavy-infinity
  title: 'Rung 2: limit at infinity when denominator degree is larger'
  q: Evaluate lim_{x → ∞} [[4x + 7|x² + 1]].
  steps:
  - do: 'Divide top and bottom by x²: [[[[4|x]] + [[7|x²]]|1 + [[1|x²]]]].'
    because: x² is the highest power in the denominator.
  - do: 'Let x → ∞: [[0 + 0|1 + 0]] = 0.'
    because: Each term [[4|x]], [[7|x²]], and [[1|x²]] has a constant numerator and a positive power of x in the denominator, so each tends to 0 as x → ∞.
  a: "0"
  check: In the normalized expression [[[[4|x]] + [[7|x²]]|1 + [[1|x²]]]], the numerator tends to 0 and the denominator tends to 1 as x → ∞, verifying the exact limit 0 (illustrated at x = 1000, where the value is about 0.004).
- id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/ladder/rung-3-radical-at-negative-infinity
  title: 'Rung 3: radical ratio as x approaches −∞'
  q: Evaluate lim_{x → −∞} [[√{9x² + 4}|2x − 1]].
  steps:
  - do: 'Factor x² out inside the square root: √{9x² + 4} = √{x²} · √{9 + [[4|x²]]} = −x √{9 + [[4|x²]]} for x < 0.'
    because: A principal square root is always nonnegative, and for negative x we have |x| = −x > 0.
  - do: 'Divide top and bottom by x: [[−√{9 + [[4|x²]]}|2 − [[1|x]]]].'
    because: Factoring x from both numerator and denominator removes the ∞/∞ form.
  - do: 'Let x → −∞: [[−√{9 + 0}|2 − 0]] = −[[3|2]].'
    because: Both [[4|x²]] and [[1|x]] approach 0.
  a: −[[3|2]]
  check: In the normalized ratio [[−√{9 + [[4|x²]]}|2 − [[1|x]]]] for x < 0, the numerator tends to −√{9} = −3 and the denominator tends to 2 as x → −∞, verifying the exact limit −[[3|2]] (illustrated at x = −100, where the value is about −1.493).
```

## Flash cards

```quarry-flash
- id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/flash/vertical-asymptote
  q: vertical asymptote
  a: A vertical line x = a where a function's outputs grow without bound toward ∞ or −∞ from at least one side.
- id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/flash/horizontal-asymptote
  q: horizontal asymptote
  a: A horizontal line y = L that a function's graph approaches as x grows toward ∞ or decreases toward −∞.
- id: calculus-1/limits-and-continuity/infinite-limits-and-limits-at-infinity/flash/sqrt-x-squared-negative-infinity
  q: What does √{x²} equal when taking a limit as x → −∞?
  a: −x, because √{x²} = |x| and |x| = −x whenever x < 0.
```
