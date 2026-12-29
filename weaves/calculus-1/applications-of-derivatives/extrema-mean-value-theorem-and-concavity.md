---
id: "733905a3-4d71-598a-bed7-39dedb1e40e5"
slug: extrema-mean-value-theorem-and-concavity
title: Extrema, MVT, and concavity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Extrema, MVT, and concavity

## In plain words

Picture a smooth drive over rolling hills: on any stretch, you match your average rate of climb at least once, the road's grade tells whether you are rising or falling, and how that grade shifts tells whether the road cups upward through a dip or arches downward over a crest. Knowing every grade and bend fixes the full shape of the route, while one starting elevation sets how high above sea level the road sits.

Calculus captures that same geometry with the first two derivatives. On any interval where f' exists throughout, f' and f'' determine the shape of a graph (intervals of increase and decrease, concavity, local turning points, and inflection points) up to a single vertical shift, while function values (such as intercepts and plotted points) fix its height (for example, x² and x² + 1 share f' and f'' everywhere yet differ in height, intercepts, and minimum value). Across a discontinuity where f' is undefined, that single-shift relation breaks down: two functions can share f' wherever it exists yet have different jump sizes or different extrema.

Where f'(x) is positive, the graph climbs; where f'(x) is negative, it falls; where f'(x) is 0 or undefined at an interior point of the domain, a **critical number** marks a candidate peak or valley (included domain endpoints are checked separately). The **Mean Value Theorem** ensures that a curve continuous on [a, b] and differentiable on (a, b) hits its exact average slope at least once inside (a, b), while the second derivative f''(x) governs **concavity** and locates **inflection points** where bending reverses.

## Picture

```quarry-visual
kind: graph
params:
  fn: cube
  a: 1
  h: 1
  k: 2
  xr:
  - -1
  - 3
  yr:
  - -6
  - 10
  points:
  - - 1
    - 2
    - inflection (1, 2)
caption: y = (x − 1)³ + 2 bends concave down for x < 1 and concave up for x > 1, switching at (1, 2).
```

![The graph of y = (x − 1)³ + 2 for x from −1 to 3.](./assets/diagrams/extrema-mean-value-theorem-and-concavity-picture-1.svg)

## Why it works

To see why the Mean Value Theorem holds when f is continuous on [a, b] (a < b) and differentiable on (a, b), define h(x) = f(x) − [f(a) + [[f(b) − f(a)|b − a]](x − a)], the vertical gap between f and its secant line; h is continuous on [a, b], differentiable on (a, b) with h'(x) = f'(x) − [[f(b) − f(a)|b − a]], and satisfies h(a) = h(b) = 0. By the Extreme Value Theorem, h attains its absolute maximum and minimum on [a, b]: if both equal 0, then h is constant and h'(c) = 0 for every c in (a, b), and otherwise a nonzero extremum occurs at an interior point c in (a, b) where Fermat's theorem forces h'(c) = 0, giving f'(c) = [[f(b) − f(a)|b − a]] in either case. Every sign conclusion for increasing and decreasing then rests directly on the Mean Value Theorem: if f'(x) > 0 on an interval and a < b, then f(b) − f(a) = f'(c)(b − a) > 0, proving f(b) > f(a). Applying that same fact to f' proves that f'' > 0 forces slopes to increase, bending the graph upward.

This same secant-gap proof extends to Cauchy's Mean Value Theorem: when f, g are continuous on [u, v] (u < v), differentiable on (u, v), and g' ≠ 0 on (u, v), define H(x) = [f(v) − f(u)]g(x) − [g(v) − g(u)]f(x). Expanding gives H(u) = f(v)g(u) − g(v)f(u) = H(v), so applying the same Rolle/extremum argument gives c in (u, v) with H'(c) = [f(v) − f(u)]g'(c) − [g(v) − g(u)]f'(c) = 0; by the ordinary Mean Value Theorem, g(v) − g(u) = g'(d)(v − u) ≠ 0 (since g' ≠ 0 on (u, v)), so dividing by g'(c)[g(v) − g(u)] yields [[f(v) − f(u)|g(v) − g(u)]] = [[f'(c)|g'(c)]]. This proves the general L'Hopital's Rule from the previous lesson:
- General finite [[0|0]] case: extending f(a) = g(a) = 0 continuously gives [[f(x)|g(x)]] = [[f'(c)|g'(c)]] for some c between a and x; as x → a, c is squeezed to a, so [[f(x)|g(x)]] shares the limit of [[f'(c)|g'(c)]].
- General [[∞|∞]] case: for any target tolerance d > 0 (when the derivative ratio tends to finite L), first choose and fix b close enough to a that g(t) ≠ 0 and |[[f'(t)|g'(t)]] − L| < [[d|2]] at every t between a and b; then for any x between a and b (so g(x) ≠ 0), Cauchy's Mean Value Theorem gives c between x and b with [[f(x)|g(x)]] = [[f'(c)|g'(c)]](1 − [[g(b)|g(x)]]) + [[f(b)|g(x)]]. Holding b fixed while x → a with |g(x)| → ∞ makes |[[f'(c)|g'(c)]] · ([[−g(b)|g(x)]]) + [[f(b)|g(x)]]| < [[d|2]], so |[[f(x)|g(x)]] − L| < [[d|2]] + [[d|2]] = d. When [[f'(t)|g'(t)]] → +∞ (and analogously for −∞), for any target bound M > 0 first fix b so g(t) ≠ 0 and [[f'(t)|g'(t)]] > 2M + 1 between a and b, then take x close enough to a that 1 − [[g(b)|g(x)]] > [[1|2]] and |[[f(b)|g(x)]]| < [[1|2]], forcing [[f(x)|g(x)]] > M.
- Limits as x → ±∞: substituting t = [[1|x]] reduces these to one-sided limits at 0 because the Chain Rule factor −[[1|t²]] cancels in the derivative ratio.

## The rule

Extreme Value Theorem and Fermat's theorem: continuity on [a, b] (a < b) ensures that f attains an absolute max and an absolute min on [a, b], while Fermat's theorem shows that any interior extremum where f is differentiable must satisfy f'(c) = 0, restricting absolute extrema to the endpoints or interior critical numbers (where f'(c) = 0 or f'(c) does not exist). Mean Value Theorem: if a < b and f is continuous on [a, b] and differentiable on (a, b), there exists c in (a, b) with f'(c) = [[f(b) − f(a)|b − a]]. First Derivative Test: if f is continuous at a critical number c and f' is positive on an adjoining interval to the left of c and negative on an adjoining interval to the right, f(c) is a local max; if f' is negative to the left and positive to the right, f(c) is a local min. Second Derivative Test: if f'(c) = 0 and f''(c) > 0, then f(c) is a local min; if f'(c) = 0 and f''(c) < 0, then f(c) is a local max.

## How to do it

1. Find the domain of f, compute f'(x), and list all critical numbers (interior points c of the domain where f'(c) = 0 or f'(c) is undefined); check any included domain endpoints separately as boundary candidates.
2. Build a sign chart for f'(x) using all critical numbers and domain breaks as partition points. On each open subinterval where f' is continuous and nonzero, test one sample point to determine whether f is increasing (f' > 0) or decreasing (f' < 0); before classifying a sign change across a critical number c as a local extremum, confirm that f is continuous at c.
3. Compute f''(x) and mark every point where f''(x) = 0 or is undefined along with domain breaks. Test one sample point on each open subinterval where f'' is continuous and nonzero to identify concave up (f'' > 0) or concave down (f'' < 0); an inflection point occurs where f is continuous and concavity changes sign across the point.
4. For absolute extrema of a function continuous on a closed interval [a, b], first verify continuity on [a, b], then evaluate f at every critical number inside (a, b) and at both endpoints a and b.
5. To apply the Mean Value Theorem on [a, b], first verify that f is continuous on [a, b] and differentiable on (a, b), compute the secant slope [[f(b) − f(a)|b − a]], and solve f'(c) = [[f(b) − f(a)|b − a]] for c in the open interval (a, b).

## Worked example

```quarry-example
id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/example
title: Full derivative analysis of a cubic
q: Find the increasing/decreasing intervals, local extrema, concavity, and inflection point of f(x) = x³ − 6x² + 9x + 1.
steps:
- do: Compute f'(x) = 3x² − 12x + 9 = 3(x − 1)(x − 3), giving critical numbers x = 1 and x = 3.
  because: A polynomial is differentiable everywhere, so critical numbers are the zeros of f'.
- do: 'Test signs of f'': f''(0) = +9 > 0, f''(2) = −3 < 0, f''(4) = +9 > 0. Thus f increases on (−∞, 1) and (3, ∞), decreases on (1, 3), has a local max at (1, 5), and a local min at (3, 1).'
  because: Because f'(x) is continuous with no other zeros, the sign-chart rule ensures each test point sets the sign on its entire open interval; since f is continuous and f' switches + to − at x = 1 and − to + at x = 3, the First Derivative Test gives a local max at x = 1 with f(1) = 1 − 6 + 9 + 1 = 5 and a local min at x = 3 with f(3) = 27 − 54 + 27 + 1 = 1.
- do: Compute f''(x) = 6x − 12 = 6(x − 2). For x < 2, f'' < 0 (concave down); for x > 2, f'' > 0 (concave up); inflection point is at (2, 3).
  because: Concavity changes sign cleanly across x = 2, and f(2) = 8 − 24 + 18 + 1 = 3.
a: |-
  Increasing: (−∞, 1), (3, ∞); decreasing: (1, 3)
  Local max: (1, 5); local min: (3, 1)
  Concave down: (−∞, 2); concave up: (2, ∞); inflection point: (2, 3)
check: For f'(x) = 3(x − 1)(x − 3), both factors are negative on (−∞, 1) (product positive, increasing), have opposite signs on (1, 3) (product negative, decreasing), and are positive on (3, ∞) (product positive, increasing). Second Derivative Test verifies f'(1) = 0 with f''(1) = −6 < 0 (local max) and f'(3) = 0 with f''(3) = 6 > 0 (local min); direct evaluation verifies f(1) = 1 − 6 + 9 + 1 = 5, f(3) = 27 − 54 + 27 + 1 = 1, and f(2) = 8 − 24 + 18 + 1 = 3; and f''(x) = 6(x − 2) is negative for all x < 2 and positive for all x > 2, verifying both concavity intervals and the inflection point (2, 3).
```

## The trap

Concluding that f''(c) = 0 automatically produces an inflection point, or that f'(c) = 0 automatically produces a local extremum. For y = x³, f'(0) = 0 yet the graph climbs straight through (0, 0); for y = x⁴, f''(0) = 0 yet the graph stays concave up on both sides.

## Other ways to see it

```quarry-ways
- label: First Derivative Test on a sign chart
  text: Plot all critical numbers and domain breaks on a number line, then test one sample point on each open subinterval where f' is continuous and nonzero. Because a continuous function cannot change sign without hitting zero, the sign at a single test point tells you whether f climbs or falls across the entire interval.
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 1
        - false
        - false
      - - 1
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
      marks:
      - - 1
        - max (+ to −)
      - - 3
        - min (− to +)
      notation: false
    caption: For f(x) = x³ − 6x² + 9x + 1, f' switches + to − at x = 1 (max) and − to + at x = 3 (min).
- label: Mean Value Theorem as a highway speed trap
  text: 'Apply the Mean Value Theorem to cumulative distance traveled D(t) (whose derivative is instantaneous speed D''(t) ≥ 0, even when a trip changes direction): if you cover 120 miles of cumulative distance smoothly in 2 hours (average speed 60 mph), the Mean Value Theorem proves your instantaneous speed equaled 60 mph at least once during the trip. Rolle''s Theorem is the special case where start and finish heights match, forcing a horizontal tangent f''(c) = 0 in between.'
- label: Second derivative for concavity and curve sketching
  text: 'If f''''(x) > 0 throughout an interval, slopes increase and the curve cups upward (concave up) there. If f''''(x) < 0 throughout an interval, slopes decrease and the curve arches downward (concave down) there. At a single stationary point c with f''(c) = 0, the Second Derivative Test needs only the sign of f''''(c) itself (not concavity on a whole interval): f''''(c) > 0 forces [[f''(x) − f''(c)|x − c]] = [[f''(x)|x − c]] > 0 near c, so f'' switches from negative to positive across c (strict local minimum), while f''''(c) < 0 forces f'' to switch from positive to negative across c (strict local maximum), even if f'''' changes sign arbitrarily close to c.'
```

## Ways to say and write it

```quarry-forms
words: if a < b and f is continuous on [a, b] and differentiable on (a, b), there is a c in (a, b) where the tangent slope equals the secant slope
sentence: f' controls rising and falling; f'' controls bending upward or downward; MVT links instantaneous slope to overall change.
math:
- f'(c) = [[f(b) − f(a)|b − a]]
- f'(x) > 0 throughout an interval ⇒ f is increasing on that interval
- f''(x) > 0 throughout an interval ⇒ f is concave up on that interval
analogy: A smooth drive over rolling hills must match its average grade at least once; whether the road's grade increases (cupping upward) or decreases (arching downward) as you move forward corresponds to concavity.
```

## Strategy

```quarry-strategy
title: Complete curve sketching with f' and f''
steps:
- Find domain, intercepts, and asymptotes.
- Use f'(x) for critical numbers, monotonicity, and local extrema.
- Use f''(x) for concavity and inflection points, then plot key points and draw each piece according to its monotonicity and concavity, preserving any corners, cusps, holes, jumps, or asymptotes.
flow:
- ask: Is f'(c) = 0 and f''(c) quick to evaluate?
  "yes": Use the Second Derivative Test (f''(c) > 0 gives a strict local minimum, f''(c) < 0 gives a strict local maximum); if f''(c) = 0, fall back to the First Derivative Test after confirming continuity at c.
  "no": Confirm that f is continuous at c, then check whether f' changes sign across c with a First Derivative Test sign chart (if f is discontinuous at c, compare f(c) directly with nearby values).
```

## Common mistakes

```quarry-counter
- wrong: A function can only have a local extremum where f'(c) = 0, so f(x) = |x| has no local minimum at x = 0.
  why: Critical numbers include points where f'(c) does not exist, not only where f'(c) = 0.
  right: x = 0 is a critical number of |x| (f'(0) does not exist), and f' switches from −1 to +1 across 0, giving a strict local minimum.
- wrong: Because f''(0) = 0 for f(x) = −x⁴, the Second Derivative Test proves x = 0 is neither a maximum nor a minimum.
  why: When f''(c) = 0, the Second Derivative Test is inconclusive; it proves nothing on its own.
  right: 'Check the First Derivative Test: f''(x) = −4x³ switches from positive to negative at 0, so x = 0 is a strict local maximum.'
```

## Tips

- Always report increasing, decreasing, and concavity intervals using x-values, never y-values.
- Check that a critical number lies in the interior of the domain of f; excluded points such as a vertical asymptote split a sign chart without being local extrema, and included domain endpoints are checked separately.

## Reminders

```quarry-remind
- skill: Local maxima and minima
  text: When f is continuous at the turning point, rising then falling creates a local maximum and falling then rising creates a local minimum.
- skill: Reading sign charts of factored expressions
  text: Test one sample point in each open interval between consecutive domain breaks, points where the derivative is undefined (such as x = 0 for f(x) = |x|), and zeros of the derivative.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/ladder/rung-1-closed-interval-evt
  title: 'Rung 1: absolute extrema via the Extreme Value Theorem'
  q: Find the absolute maximum and absolute minimum of g(x) = x³ − 3x + 4 on [−2, 3].
  steps:
  - do: 'First verify continuity: g(x) = x³ − 3x + 4 is a polynomial, so it is continuous on the closed interval [−2, 3], which ensures by the Extreme Value Theorem that both absolute extrema are attained. Next solve g''(x) = 3x² − 3 = 3(x − 1)(x + 1) = 0 to get critical numbers x = −1 and x = 1 (both inside (−2, 3)).'
    because: The Extreme Value Theorem requires continuity on the closed interval [−2, 3] to ensure that a global maximum and minimum exist, and any interior extremum of a differentiable function occurs at a critical number.
  - do: 'Evaluate endpoints and critical points: g(−2) = 2, g(−1) = 6, g(1) = 2, g(3) = 22.'
    because: Comparing all four candidates reveals the global maximum 22 at x = 3 and global minimum 2 at x = −2 and x = 1.
  a: |-
    Absolute max: 22 at x = 3
    Absolute min: 2 at x = −2 and x = 1
  check: 'Verify all four candidates: g(−2) = −8 + 6 + 4 = 2, g(−1) = −1 + 3 + 4 = 6, g(1) = 1 − 3 + 4 = 2, and g(3) = 27 − 9 + 4 = 22, confirming both the absolute maximum 22 at x = 3 (beating the local max 6) and the tied absolute minimum 2 at x = −2 and x = 1.'
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/ladder/rung-2-mean-value-theorem
  title: 'Rung 2: finding c in the Mean Value Theorem'
  q: Verify the Mean Value Theorem hypotheses for h(x) = x² − 2x on [1, 4], and find c in (1, 4) where h'(c) equals the average rate of change.
  steps:
  - do: Note h is a polynomial (continuous on [1, 4], differentiable on (1, 4)), and compute [[h(4) − h(1)|4 − 1]] = [[8 − (−1)|3]] = 3.
    because: h(4) = 16 − 8 = 8 and h(1) = 1 − 2 = −1.
  - do: Solve h'(c) = 2c − 2 = 3 to get 2c = 5, so c = [[5|2]] = 2.5, which lies inside (1, 4).
    because: The Mean Value Theorem calls for a point c ∈ (1, 4) where the tangent slope h'(c) = 2c − 2 equals the secant slope 3; setting 2c − 2 = 3 gives 2c = 5, so c = [[5|2]] = 2.5.
  a: c = [[5|2]]
  check: h'(2.5) = 2(2.5) − 2 = 3, matching the secant slope 3.
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/ladder/rung-3-rolles-and-second-test
  title: 'Rung 3: Rolle''s Theorem and Second Derivative Test'
  q: For p(x) = x⁴ − 8x² on its full real domain (−∞, ∞), apply Rolle's Theorem on [−2, 2] to explain why a horizontal tangent exists and find the Rolle point in (−2, 2), then classify all critical numbers of p on (−∞, ∞) using the Second Derivative Test.
  steps:
  - do: Compute p(−2) = 16 − 32 = −16 and p(2) = 16 − 32 = −16; since p is smooth on [−2, 2] and p(−2) = p(2), Rolle's Theorem ensures some c in (−2, 2) with p'(c) = 0.
    because: Equal endpoint heights force the average slope to be 0.
  - do: 'Solve p''(x) = 4x³ − 16x = 4x(x − 2)(x + 2) = 0 on (−∞, ∞) to get the stationary inputs x = −2, 0, and 2; among these, c = 0 is the only Rolle point in the open interval (−2, 2). Evaluate p''''(x) = 12x² − 16: p''''(0) = −16 < 0 (local max at (0, 0)), while p''''(±2) = 32 > 0 (local mins at (−2, −16) and (2, −16)).'
    because: 'Because the endpoints −2 and 2 lie outside (−2, 2), only c = 0 satisfies Rolle''s Theorem on (−2, 2). On the full domain (−∞, ∞), the Second Derivative Test applies only after establishing p''(x) = 0 at each stationary input (here x = −2, 0, and 2): at such a stationary point, p''''(x) < 0 gives a strict local maximum and p''''(x) > 0 gives a strict local minimum.'
  a: Rolle's Theorem holds at c = 0; local max (0, 0); local mins (−2, −16) and (2, −16).
  check: For 0 < |x| < 2√{2}, p(x) = x²(x² − 8) < 0 while p(0) = 0, verifying (0, 0) as an interior local maximum on (−2, 2); directly, c = 0 lies in (−2, 2) and satisfies p'(0) = 4(0)³ − 16(0) = 0 (matching Fermat's theorem at the verified interior maximum (0, 0)), confirming the Rolle point. Completing the square writes p(x) = (x² − 4)² − 16 ≥ −16 with equality if and only if x = ±2, verifying the two symmetric minima of −16 at (−2, −16) and (2, −16).
```

## Flash cards

```quarry-flash
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/flash/critical-number
  q: critical number
  a: An interior point c of the domain of f where either f'(c) = 0 or f'(c) does not exist; included domain endpoints are checked separately as boundary candidates.
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/flash/concavity
  q: concavity
  a: 'The direction a curve bends on an interval: for a differentiable function, nondecreasing slopes give concave up and nonincreasing slopes give concave down (f''''(x) > 0 is sufficient for concave up and f''''(x) < 0 is sufficient for concave down).'
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/flash/inflection-point
  q: inflection point
  a: A point on a continuous curve where its strict concavity reverses between strictly concave up and strictly concave down (entering or leaving a straight segment of constant slope alone does not establish an inflection point).
- id: calculus-1/applications-of-derivatives/extrema-mean-value-theorem-and-concavity/flash/mean-value-theorem
  q: State the Mean Value Theorem.
  a: If a < b and f is continuous on [a, b] and differentiable on (a, b), then there exists c in (a, b) such that f'(c) = [[f(b) − f(a)|b − a]].
```
