---
id: "07720bf3-c7e2-5e8f-994b-b16c4eb84254"
slug: continuity-and-the-intermediate-value-theorem
title: Continuity and the IVT
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Continuity and the IVT

## In plain words

A **continuous function** is continuous at every point c of its domain: whenever nearby domain inputs approach c, the outputs approach f(c). On any interval lying inside the domain, its graph has no holes, no jumps, and no vertical breaks (so [[1|x]] is continuous on its domain (−∞, 0) ∪ (0, ∞) even though x = 0 lies outside its domain). Like a thermometer whose reading rises smoothly from 50°F to 75°F and must pass 68°F along the way, the **Intermediate Value Theorem (IVT)** guarantees that a function continuous on a closed interval [a, b] hits every height between f(a) and f(b) at least once.

## Picture

```quarry-visual
kind: graph
params:
  fn: cube
  a: 1
  h: 0
  k: -3
  xr:
  - -1
  - 3
  yr:
  - -5
  - 10
  hlines:
  - 0
  points:
  - - 1
    - -2
    - (1, −2)
  - - 2
    - 5
    - (2, 5)
caption: Because y = x³ − 3 is continuous on [1, 2] with f(1) = −2 and f(2) = 5, it must cross y = 0 in between.
```

![The graph of y = x³ − 3 for x from −1 to 3.](./assets/diagrams/continuity-and-the-intermediate-value-theorem-picture-1.svg)

## Why it works

Constant and identity functions are continuous directly from the limit definition, and sums, differences, products, quotients (where the denominator is nonzero), and compositions of continuous functions stay continuous by the limit laws. For the Intermediate Value Theorem, if a continuous curve starts below a target height N at x = a and finishes above N at x = b, repeatedly halving the interval narrows down a crossing point c in (a, b) where f(c) = N, because continuity prevents the curve from jumping over N.

## The rule

f is continuous at an interior point x = c if and only if f(c) is defined, lim_{x → c} f(x) exists as a finite number, and lim_{x → c} f(x) = f(c). On a non-degenerate closed interval [a, b] with a < b, f is continuous if it is continuous at every interior point c ∈ (a, b), right-continuous at a (lim_{x → a^{+}} f(x) = f(a)), and left-continuous at b (lim_{x → b^{−}} f(x) = f(b)); on a singleton interval [a, a], every real-valued function is trivially continuous. Intermediate Value Theorem: if a < b, f is continuous on [a, b], and N lies strictly between f(a) and f(b), then there exists at least one c ∈ (a, b) such that f(c) = N (allowing N to equal f(a) or f(b) ensures c ∈ [a, b]).

## How to do it

1. At an interior point c, check all three conditions: f(c) is defined, lim_{x → c} f(x) exists and is finite, and the two values are equal.
2. On a closed interval [a, b], verify interior continuity on (a, b) and one-sided continuity at the two endpoints.
3. To apply the IVT on [a, b], state why f is continuous on [a, b], compute f(a) and f(b), and verify the target N lies strictly between f(a) and f(b).

## Worked example

```quarry-example
id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/example
title: Proving a cubic equation has a root with the IVT
q: 'Show that f(x) = x³ + 2x − 5 has at least one real root in the interval [1, 2]. In plain words: verify continuity on [1, 2], evaluate both endpoints, and check that 0 lies between them.'
steps:
- do: Note that f(x) = x³ + 2x − 5 is a polynomial, so it is continuous on the closed interval [1, 2].
  because: Every polynomial is continuous on all real numbers and hence on [1, 2], satisfying the continuity hypothesis of the Intermediate Value Theorem.
- do: 'Evaluate the endpoints: f(1) = 1³ + 2(1) − 5 = −2 and f(2) = 2³ + 2(2) − 5 = 7.'
  because: The IVT compares the target value 0 against the endpoint outputs f(1) and f(2); here f(1) = −2 and f(2) = 7 have opposite signs, so 0 lies strictly between them.
- do: Since −2 < 0 < 7, the IVT ensures at least one number c in (1, 2) with f(c) = 0.
  because: A continuous curve cannot move from height −2 to height 7 without crossing height 0.
a: By the IVT, there is at least one c in (1, 2) with f(c) = 0.
check: 'Narrowing the interval: f(1.3) = 2.197 + 2.6 − 5 = −0.203 < 0 and f(1.4) = 2.744 + 2.8 − 5 = 0.544 > 0, so a root lies inside (1.3, 1.4).'
```

## The trap

Applying the IVT across a break in the domain. For f(x) = [[1|x]] (whose domain inside [−1, 1] is [−1, 0) ∪ (0, 1], since it is undefined at 0), f(−1) = −1 and f(1) = 1 have opposite signs, yet f(x) never equals 0 because its numerator is 1 (never 0) at every x ≠ 0. This does not contradict the IVT because f fails the theorem's requirement to be defined and continuous throughout all of [−1, 1].

## Other ways to see it

```quarry-ways
- label: The three-part continuity checklist
  text: A point passes the continuity test when the point is plotted, both sides aim at the same finite height, and that target height equals the plotted dot. Breaking any one of those three conditions creates a discontinuity such as a hole, a jump, a vertical asymptote, or endless oscillation.
- label: Kinds of discontinuities
  text: For the piecewise function f(x) = 2x − 1 when x ≠ 2 and f(2) = 6, the graph follows the line y = 2x − 1 toward an open hole at (2, 3), while the plotted dot sits above it at (2, 6). Redefining f(2) = 3 repairs this removable discontinuity cleanly (as when filling a missing point), whereas a jump gap or vertical blow-up cannot be patched by changing a single point.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: -1
      xr:
      - -1
      - 4
      yr:
      - -3
      - 7
      holes:
      - - 2
        - 3
        - limit 3
      points:
      - - 2
        - 6
        - f(2) = 6
    caption: 'A removable discontinuity: for f(x) = 2x − 1 (x ≠ 2) with f(2) = 6, lim_{x → 2} f(x) = 3 exists, yet f(2) = 6 sits above the hole at (2, 3).'
- label: Using the IVT to trap a root
  text: If f is continuous on [a, b] and f(a) and f(b) have opposite signs, then 0 lies strictly between them, so f(c) = 0 for at least one c ∈ (a, b). You do not need to solve the equation algebraically to prove a solution exists.
```

## Ways to say and write it

```quarry-forms
words: f is continuous at c when the limit of f(x) as x approaches c equals f(c).
sentence: At an interior point c of its domain, a function is continuous when its value is defined at c, its finite two-sided limit exists there, and the two agree; on a closed interval [a, b], continuity forces the curve to attain every intermediate height between f(a) and f(b).
math:
- lim_{x → c} f(x) = f(c)
- If a < b, f is continuous on [a, b], and f(a) < N < f(b), then some c ∈ (a, b) satisfies f(c) = N
analogy: A hiker climbing continuously from 200 feet to 900 feet must pass through 500 feet at least once.
```

## Strategy

```quarry-strategy
title: Classifying a discontinuity at x = a
steps:
- Check whether f(a) is defined and matches the limit from nearby domain points.
- 'If domain inputs approach x = a from only one side, evaluate that one-sided limit from within the domain: if it tends to ∞ or −∞, x = a is an infinite discontinuity (vertical asymptote, as with [[1|√{x}]] as x → 0^{+}); if it fails to settle (neither finite nor ±∞), it is essential; if it equals a finite number L, f is one-sided continuous at a when a is in the domain and f(a) = L, and has a removable discontinuity (repaired by setting f(a) = L) when f(a) is undefined or f(a) ≠ L.'
- 'If domain inputs approach x = a from both sides, evaluate both the left-hand and right-hand limits as x → a: first check whether either side tends to +∞ or −∞, in which case x = a is an infinite discontinuity (vertical asymptote); only if neither side tends to ±∞, classify x = a as an essential discontinuity whenever either side fails to settle as a finite number.'
- When both one-sided limits are finite, compare them to each other and to f(a) to distinguish jump, removable, and continuous behavior.
flow:
- ask: Do domain inputs approach a from both sides?
  "yes": Evaluate both the left-hand and right-hand limits as x → a in the next step.
  "no": 'When domain inputs approach a from only one side, evaluate that one-sided limit: if it tends to ∞ or −∞, infinite discontinuity / vertical asymptote (for example, [[1|√{x}]] as x → 0^{+}); if it equals a finite number L and a is in the domain with f(a) = L, one-sided continuous (as with √{x} at 0); if it equals a finite number L while f(a) is undefined or f(a) ≠ L, removable discontinuity; otherwise (oscillatory or nonexistent one-sided limit, as with sin([[1|x]]) on (0, ∞)), essential discontinuity. When neither side supplies nearby domain inputs: if a is in the domain (an isolated domain point), f is trivially continuous; if a is outside the domain, a lies outside the closure of the domain and has no discontinuity to classify.'
- ask: With inputs approaching a from both sides, does either one-sided limit go to +∞ or −∞?
  "yes": Infinite discontinuity (vertical asymptote at x = a).
  "no": Neither side tends to ±∞, so check whether both one-sided limits exist as finite numbers.
- ask: With neither side tending to ±∞, do both the left-hand and right-hand limits exist as finite numbers?
  "yes": Compare those two finite one-sided limits.
  "no": Essential (oscillatory or nonexistent-limit) discontinuity, as with sin([[1|x]]) near 0.
- ask: Are those two finite one-sided limits equal to the same number L?
  "yes": If f(a) ≠ L or f(a) is undefined, removable discontinuity; if f(a) = L, f is continuous at a.
  "no": Jump discontinuity (the two finite one-sided limits disagree).
```

## Common mistakes

```quarry-counter
- wrong: Because f(−1) = [[3|4]] and f(1) = [[3|4]] have the same sign for f(x) = x² − [[1|4]], the IVT proves f has no root in [−1, 1].
  why: The IVT guarantees a root when endpoint values have opposite signs, but it says nothing when both endpoints have the same sign.
  right: 'Same-sign endpoints do not rule out roots: x² − [[1|4]] crosses zero twice in [−1, 1], at x = −[[1|2]] and x = [[1|2]].'
```

## Tips

- Whenever an IVT question asks you to justify a root, write the continuity sentence first before checking signs.
- The IVT ensures that a continuous function changing sign from f(a) to f(b) attains the value 0 (at least one root c in (a, b) where f(c) = 0), never that c is unique or that the sign changes strictly at an individual root.

## Reminders

```quarry-remind
- skill: Limits from graphs and tables
  text: A finite two-sided limit lim_{x → a} f(x) exists only when both one-sided limits agree at the same finite number; matching one-sided limits of +∞ or −∞ give the corresponding two-sided infinite limit (+∞ or −∞).
- skill: Interval notation
  text: Closed interval [a, b] includes endpoints a and b; open interval (a, b) excludes them.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/ladder/rung-1-removable-hole
  title: 'Rung 1: identifying and patching a removable discontinuity'
  q: Classify the discontinuity of f(x) = [[x² − 25|x − 5]] at x = 5, and state what value f(5) would make it continuous.
  steps:
  - do: For x ≠ 5, simplify [[(x − 5)(x + 5)|x − 5]] = x + 5, so lim_{x → 5} f(x) = 10.
    because: For all x ≠ 5, f(x) agrees with the continuous polynomial x + 5, so its two-sided limit as x → 5 equals lim_{x → 5} (x + 5) = 5 + 5 = 10.
  - do: Since f(5) is undefined while the limit is 10, x = 5 is a removable discontinuity; defining f(5) = 10 makes f continuous at 5.
    because: Setting the value equal to the limit satisfies all three continuity conditions.
  a: Removable discontinuity; set f(5) = 10.
  check: After defining f(5) = 10, the repaired function agrees with the continuous polynomial x + 5 throughout a neighborhood of 5 (including at x = 5), which verifies continuity at 5 (illustrated by f(4.99) = 9.99 and f(5.01) = 10.01).
- id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/ladder/rung-2-piecewise-constant
  title: 'Rung 2: solving for a constant in a piecewise function'
  q: Find k so g(x) is continuous at x = 2, where g(x) = 3x + k for x < 2 and g(x) = x² + 5 for x ≥ 2.
  steps:
  - do: 'Find the right-hand limit and value at 2: g(2) = lim_{x → 2^{+}} (x² + 5) = 4 + 5 = 9.'
    because: Including x = 2 in the right branch gives g(2) = 2² + 5 = 9, and the right-hand limit equals 9 because the branch formula x² + 5 is continuous at x = 2.
  - do: 'Set the left-hand limit equal to 9: lim_{x → 2^{−}} (3x + k) = 6 + k = 9, giving k = 3.'
    because: The linear branch 3x + k is continuous at x = 2, so its left-hand limit is 3(2) + k = 6 + k, and continuity at x = 2 requires both branches to approach height 9.
  a: k = 3
  check: With k = 3, 3(2) + 3 = 9 matches 2² + 5 = 9.
- id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/ladder/rung-3-infinite-discontinuity
  title: 'Rung 3: recognizing an infinite discontinuity'
  q: Classify the discontinuity of k(x) = [[3|x + 7]] at x = −7.
  steps:
  - do: 'Check one-sided behavior: as x → −7^{−}, x + 7 is tiny and negative so k(x) → −∞; as x → −7^{+}, x + 7 is tiny and positive so k(x) → ∞.'
    because: Dividing 3 by a denominator approaching 0 drives the magnitude beyond every finite bound.
  - do: Conclude that x = −7 is an infinite discontinuity.
    because: No single finite value can remove a vertical asymptote.
  a: Infinite discontinuity at x = −7.
  check: For any M > 0, whenever 0 < |x + 7| < [[3|M]] we get |k(x)| = [[3|&#124;x + 7&#124;]] > M, with k(x) < −M for x < −7 and k(x) > M for x > −7 (illustrated by k(−7.001) = −3000 and k(−6.999) = 3000).
```

## Flash cards

```quarry-flash
- id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/flash/continuous-function
  q: continuous function
  a: 'A function that is continuous at every point c of its domain D: wherever inputs in D approach c, f(x) approaches f(c) (for example, f(x) = [[1|x]] is continuous on its domain (−∞, 0) ∪ (0, ∞), while x = 0 lies outside its domain).'
- id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/flash/removable-discontinuity
  q: removable discontinuity
  a: A point x = a where the relevant domain limit (the two-sided limit when domain inputs approach a from both sides, even if a itself is missing from the domain as at x = 2 in [[x² − 4|x − 2]], or the one-sided limit when domain inputs approach a from only one side) exists and is finite, yet f(a) is either undefined or set to a different value, so redefining f(a) to that limit repairs continuity there.
- id: calculus-1/limits-and-continuity/continuity-and-the-intermediate-value-theorem/flash/ivt-conditions
  q: What must hold before you can apply the Intermediate Value Theorem on [a, b]?
  a: f must be continuous on the entire closed interval [a, b], and the target value N must lie strictly between f(a) and f(b) to guarantee c ∈ (a, b) (or inclusively between them to guarantee c ∈ [a, b]).
```
