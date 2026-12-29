---
id: "51bfca2d-af21-53ac-a1fc-a5a93ad0c16d"
slug: overview
title: Limits and continuity
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/limits-and-continuity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - understanding-limits-from-graphs-and-tables
  - computing-limits-algebraically-and-squeeze-theorem
  - continuity-and-the-intermediate-value-theorem
  - infinite-limits-and-limits-at-infinity
---

# Limits and continuity

## The story

Calculus begins by asking what a function approaches as its input gets close to a target, even when the output at that exact target is missing. This unit reads limits from graphs and tables, computes them with algebraic laws and the Squeeze Theorem, defines continuity and the Intermediate Value Theorem, and tracks unbounded growth through vertical and horizontal asymptotes.

## In picture-book words

```quarry-eli5
text: |-
  Imagine walking along a wooden boardwalk toward a painted mile marker where a single plank has been lifted out. You cannot stand on that exact spot, yet someone watching you approach from the left and someone watching you approach from the right can both tell the exact height of the missing plank.

  A **limit** is that target height. It cares about what happens right next to an input, not whether a point sits directly on it. Once you can predict where a curve is heading, you can test whether a graph stays unbroken, prove a curve crosses a target height, and trace where a curve climbs without bound or levels off far away.
visual:
  kind: graph
  params:
    fn: line
    m: 1
    c: 1
    xr:
    - -1
    - 5
    yr:
    - 0
    - 7
    holes:
    - - 2
      - 3
      - missing plank at (2, 3)
  caption: Both sides of y = x + 1 point toward height 3 as x approaches 2, even with the point removed.
```

## The plan

```quarry-plan
know:
- A finite two-sided limit exists if and only if the left-hand and right-hand limits both exist and equal the same finite number L; two one-sided limits of +∞ give a two-sided infinite limit of +∞, and two one-sided limits of −∞ give −∞.
- Direct substitution gives the two-sided limit for every polynomial, and for any rational, root, trig, exponential, or log expression when the target lies in the interior of its domain (with an open interval around the target in the domain); at a closed domain endpoint a that bounds an interval of domain points on one side (such as x = 0 for √{x}, defined on [0, ∞)), direct substitution gives the matching one-sided limit from that side (an isolated domain point such as x = 0 for √{−x²} has no one-sided limit).
- Getting [[0|0]] is an indeterminate form, not an answer; it calls for rewriting or further analysis, such as factoring to cancel a common factor, multiplying by a radical conjugate, combining fractions, or applying a trig limit or the Squeeze Theorem.
- 'Continuity at an interior point x = c requires three checks: f(c) is defined, the two-sided limit as x approaches c exists as a finite number, and the limit equals f(c); at closed endpoints of [a, b] with a < b, use the matching one-sided limit (any real-valued function on a singleton [a, a] is trivially continuous).'
- At negative infinity, √{x²} equals −x because x is negative.
rebuild:
- 'Horizontal asymptotes of rational functions: divide numerator and denominator by the highest power of x in the denominator, then let terms of the form [[c|x^{p}]] (constant numerator, p > 0) shrink to 0.'
- 'The Squeeze Theorem: trap a wild expression between two simpler functions that meet at the same limit.'
sheet:
- lim_{θ → 0} [[sin θ|θ]] = 1 and lim_{θ → 0} [[1 − cos θ|θ]] = 0 (θ in radians).
- 'Intermediate Value Theorem: if a < b, f is continuous on [a, b], and N lies strictly between f(a) and f(b), then f(c) = N for some c ∈ (a, b) (if N may equal f(a) or f(b), then c ∈ [a, b]).'
- Vertical asymptote at x = a when a reduced rational function has denominator 0 and nonzero numerator at a.
devices:
- 'Approach, do not land: a limit watches the neighborhood around a.'
- Zero over zero is not an answer; it signals that further rewriting or limit analysis is needed.
- 'Defined, limit, match: the three checks of continuity.'
```

## Refreshers

```quarry-refresh
id: calculus-1/limits-and-continuity/refresh/factoring-a-quadratic-and-difference-of-squares
title: Factoring a quadratic and a difference of squares
plain: Factoring rewrites a sum as a product so a shared factor in a fraction can cancel. For a difference of squares, a² − b² = (a − b)(a + b). For x² + bx + c, look for two numbers whose product is c and whose sum is b. It is like unpacking a rectangular area back into its length and width.
why: Expanding (a − b)(a + b) gives a² + ab − ab − b² = a² − b² because the middle terms cancel. Expanding (x + p)(x + q) gives x² + (p + q)x + pq, which matches the sum and product pattern.
steps:
- 'The problem: factor x² + 2x − 15 and simplify [[x² + 2x − 15|x − 3]] for x ≠ 3.'
- 'Find two numbers multiplying to −15 and adding to 2: 5 and −3 work because 5 · (−3) = −15 and 5 + (−3) = 2.'
- Write the numerator as (x + 5)(x − 3).
- Cancel the shared factor (x − 3) with the denominator, valid because x ≠ 3, leaving x + 5.
- Check by expanding (x + 5)(x − 3) = x² + 5x − 3x − 15 = x² + 2x − 15; because x − 3 ≠ 0 on the stated domain x ≠ 3, canceling (x − 3) holds for every x ≠ 3 (illustrated at x = 4, where [[16 + 8 − 15|4 − 3]] = 9 = 4 + 5).
tryit:
- id: calculus-1/limits-and-continuity/refresh/factoring-a-quadratic-and-difference-of-squares/try/factor-x2-49
  q: Factor x² − 49.
  a: (x − 7)(x + 7).
- id: calculus-1/limits-and-continuity/refresh/factoring-a-quadratic-and-difference-of-squares/try/simplify-rational-quadratic
  q: Simplify [[x² − x − 12|x − 4]] for x ≠ 4.
  a: '[[(x − 4)(x + 3)|x − 4]] = x + 3.'
counter:
- wrong: x² + 9 = (x + 3)(x − 3).
  why: Multiplying (x + 3)(x − 3) gives x² − 9, not x² + 9; a quadratic sum of squares x² + c² (with c ≠ 0) has no real linear factors.
  right: x² − 9 = (x + 3)(x − 3), while x² + 9 cannot be factored into real linear factors.
tips:
- 'Check the sign of the constant term first: in x² + bx + c = (x + p)(x + q), a negative constant c means the two constants p and q have opposite signs.'
- Always multiply your factored form back out to confirm the middle term.
visual:
  kind: area
  params:
    rows:
    - x
    - −3
    cols:
    - x
    - "+5"
    cells:
    - - x²
      - "5x"
    - - −3x
      - −15
  caption: A signed multiplication grid for (x − 3)(x + 5) multiplies each row and column term (including negative signs) and sums to x² + 2x − 15.
```

```quarry-refresh
id: calculus-1/limits-and-continuity/refresh/reading-open-and-closed-intervals
title: Reading open and closed intervals
plain: 'An interval names every real number between two endpoints. Square brackets [a, b] include the endpoints a and b, while parentheses (a, b) leave the endpoints out. Infinity always takes a parenthesis because infinity is not a real number you can land on. Picture a stretch of road between two mileposts: a bracket keeps the milepost in the stretch, and a parenthesis leaves it out.'
why: Continuity and the Intermediate Value Theorem depend on whether endpoints belong to a set, while limits examine open intervals around a point without requiring the point itself.
steps:
- 'The problem: write the set of all real numbers strictly between −2 and 5, excluding 1.'
- 'Write the left open stretch from −2 to 1: (−2, 1).'
- 'Write the right open stretch from 1 to 5: (1, 5).'
- 'Join the two stretches with a union sign: (−2, 1) ∪ (1, 5).'
- 'Check: every real x satisfying −2 < x < 5 with x ≠ 1 satisfies either −2 < x < 1 or 1 < x < 5, and conversely every number in either open interval satisfies −2 < x < 5 with x ≠ 1 (excluding −2, 1, and 5).'
tryit:
- id: calculus-1/limits-and-continuity/refresh/reading-open-and-closed-intervals/try/write-closed-interval
  q: Write −3 ≤ x ≤ 4 in interval notation.
  a: '[−3, 4].'
- id: calculus-1/limits-and-continuity/refresh/reading-open-and-closed-intervals/try/write-punctured-domain
  q: Write all real numbers except x = 2 in interval notation.
  a: (−∞, 2) ∪ (2, ∞).
counter:
- wrong: All numbers 3 or greater is written [3, ∞].
  why: Infinity is not a real number and cannot be included with a square bracket.
  right: '[3, ∞).'
tips:
- 'Write the left endpoint no greater than the right endpoint: for two distinct endpoints, put the smaller on the left and the larger on the right (a single-point interval has equal endpoints, such as [3, 3]).'
- Open dot matches parenthesis; filled dot matches square bracket.
visual:
  kind: number_line
  params:
    pieces:
    - - -2
      - 1
      - false
      - false
    - - 1
      - 5
      - false
      - false
    notation: true
  caption: The punctured interval (−2, 1) ∪ (1, 5) includes numbers close to 1 without including 1 itself.
```

## Vocabulary

```quarry-vocab
- id: calculus-1/limits-and-continuity/term/limit
  term: limit
  pronunciation: LIM-it
  plain: For a finite two-sided limit, the single finite value a function's outputs approach as its inputs get arbitrarily close to a target from both sides (one-sided limits and infinite limits are defined separately).
  like: The height of a missing bridge plank predicted by the pavement on both sides.
  example: For f(x) = x + 3 with x = 2 removed, lim_{x → 2} f(x) = 5.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 3
      xr:
      - 0
      - 4
      yr:
      - 2
      - 8
      holes:
      - - 2
        - 5
        - limit 5
    caption: A limit tracks the height 5 approached near x = 2.
- id: calculus-1/limits-and-continuity/term/one-sided-limit
  term: one-sided limit
  pronunciation: wun-SY-did LIM-it
  plain: The value a function approaches as inputs move toward a target from the left alone (x → a^{−}) or from the right alone (x → a^{+}).
  like: Checking the road elevation coming uphill from the west separately from the east.
  example: For a step jump at x = 0, the left limit may be 1 while the right limit is 4.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -0.1
      - -0.01
      - 0.01
      - 0.1
      "y":
      - 1
      - 1
      - 4
      - 4
      eval:
      - -0.01
      - 0.01
    caption: As inputs x approach 0 from the left (x < 0) and from the right (x > 0), the sampled outputs f(x) sit at 1 on the left and 4 on the right.
- id: calculus-1/limits-and-continuity/term/indeterminate-form
  term: indeterminate form
  pronunciation: in-dih-TER-mih-nit form
  plain: A limit shape such as [[0|0]] or [[∞|∞]] whose value cannot be told from the form alone; settling the limit requires further analysis, such as algebraic rewriting, bounds like the Squeeze Theorem, or known limit results.
  like: A blurred photo that hides whether two runners finished tied or yards apart.
  example: Plugging x = 3 into [[x² − 9|x − 3]] gives [[0|0]], while the true limit is 6.
  visual:
    kind: area
    params:
      rows:
      - x
      - −3
      cols:
      - x
      - "+3"
      cells:
      - - x²
        - "3x"
      - - −3x
        - −9
    caption: A signed multiplication grid for (x − 3)(x + 3) cancels +3x and −3x to sum to x² − 9, exposing the shared factor (x − 3) behind a 0/0 form.
- id: calculus-1/limits-and-continuity/term/continuous-function
  term: continuous function
  pronunciation: kun-TIN-yoo-us FUNK-shun
  plain: 'A function that is continuous at every point c of its domain D: wherever inputs in D approach c, f(x) approaches f(c) (for example, f(x) = [[1|x]] is continuous on its domain (−∞, 0) ∪ (0, ∞), while x = 0 lies outside its domain).'
  like: A hiking path with no lifted planks, no sudden cliffs, and no breaks anywhere on the trail itself (continuity is judged only at points in the domain).
  example: Every polynomial such as f(x) = x³ − 3 is continuous for all real numbers.
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      h: 0
      k: -3
      xr:
      - -2
      - 2
      yr:
      - -12
      - 6
      points:
      - - 0
        - -3
        - (0, −3)
    caption: The cubic curve y = x³ − 3 runs smoothly through (0, −3) and every point with no break.
- id: calculus-1/limits-and-continuity/term/removable-discontinuity
  term: removable discontinuity
  pronunciation: rih-MOO-vuh-bul dis-kon-tih-NOO-ih-tee
  plain: A point x = a where the relevant domain limit (the two-sided limit when domain inputs approach a from both sides, even if a itself is missing from the domain as at x = 2 in [[x² − 4|x − 2]], or the one-sided limit when domain inputs approach a from only one side) exists and is finite, yet f(a) is either undefined or set to a different value, so redefining f(a) to that limit repairs continuity there.
  like: A single pothole on an otherwise level highway that one patch repairs.
  example: f(x) = [[x² − 4|x − 2]] has a removable discontinuity at x = 2 with limit 4.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 2
      xr:
      - -1
      - 5
      yr:
      - 0
      - 8
      holes:
      - - 2
        - 4
        - hole (2, 4)
    caption: For f(x) = (x² − 4)/(x − 2), the limit at x = 2 is 4 while f(2) is undefined, leaving a removable hole at (2, 4).
- id: calculus-1/limits-and-continuity/term/vertical-asymptote
  term: vertical asymptote
  pronunciation: VER-tih-kul AS-im-toht
  plain: A vertical line x = a where a function's outputs grow without bound toward ∞ or −∞ from at least one side.
  like: A sheer canyon wall that nearby branches of a curve climb or plunge beside (even if a single point is assigned on the line itself).
  example: f(x) = [[1|x − 2]] has a vertical asymptote at x = 2.
  visual:
    kind: graph
    params:
      fn: recip
      a: 1
      h: 2
      k: 0
      xr:
      - -2
      - 6
      yr:
      - -6
      - 6
      marks:
      - asymptotes
    caption: Near x = 2, y = 1/(x − 2) plunges toward −∞ on the left and shoots toward ∞ on the right.
- id: calculus-1/limits-and-continuity/term/horizontal-asymptote
  term: horizontal asymptote
  pronunciation: hor-ih-ZON-tul AS-im-toht
  plain: A horizontal line y = L that a function's graph approaches as x grows toward ∞ or decreases toward −∞.
  like: The room temperature a hot cup of tea approaches as hours pass.
  example: f(x) = [[3x|x + 1]] has the horizontal asymptote y = 3.
  visual:
    kind: graph
    params:
      fn: recip
      a: -3
      h: -1
      k: 3
      xr:
      - -8
      - 8
      yr:
      - -4
      - 10
      hlines:
      - 3
    caption: As x grows large in either direction, y = 3x/(x + 1) approaches the horizontal line y = 3 arbitrarily closely without ever reaching it.
```
