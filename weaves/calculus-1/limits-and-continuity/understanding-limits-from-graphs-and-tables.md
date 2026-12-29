---
id: "47c3b800-5652-5780-90fd-1c066a3b9bc4"
slug: understanding-limits-from-graphs-and-tables
title: Limits from graphs and tables
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Limits from graphs and tables

## In plain words

A **finite two-sided limit** is the single finite height a function's outputs approach as its inputs move arbitrarily close to a target number a from both sides (one-sided limits and infinite limits are defined separately). What happens directly at x = a does not change the limit at all. Think of walking from both ends of a hallway toward a closed door: even if the floor tile under the threshold is missing or painted a different color, both walkers head toward the exact same floor height. On a graph, you trace along the curve from left and right; in a table, you watch outputs settle toward a candidate value as x steps closer to a.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 1
  c: 3
  xr:
  - -1
  - 5
  yr:
  - 0
  - 9
  holes:
  - - 2
    - 5
    - hole (2, 5)
  points:
  - - 1
    - 4
    - (1, 4)
  - - 3
    - 6
    - (3, 6)
caption: The line y = x + 3 with a hole at (2, 5) approaches 5 as x nears 2 from either side.
```

![The graph of y = x + 3 for x from −1 to 5.](./assets/diagrams/understanding-limits-from-graphs-and-tables-picture-1.svg)

## Why it works

Algebra breaks down whenever a formula divides by zero at a single point, as in average velocity over a zero time gap. Looking at nearby inputs instead of the exact point lets us capture the trend cleanly, turning a missing point or hole into an exact numerical prediction.

## The rule

A finite two-sided limit lim_{x → a} f(x) = L (L real) exists if and only if lim_{x → a^{−}} f(x) = L and lim_{x → a^{+}} f(x) = L; the value f(a) need not exist and need not equal L. For infinite limits, matching one-sided limits of +∞ give lim_{x → a} f(x) = +∞, and matching one-sided limits of −∞ give lim_{x → a} f(x) = −∞.

## How to do it

1. Identify the target input a on the x-axis (not the output y).
2. Trace the graph or inspect table inputs slightly smaller than a to estimate the left-hand behavior toward lim_{x → a^{−}} f(x).
3. Trace the graph or inspect table inputs slightly larger than a to estimate the right-hand behavior toward lim_{x → a^{+}} f(x).
4. Treat a finite table as numerical evidence for an estimate rather than proof; confirm exact limits analytically (by a direct error bound here, or by limit laws and continuity in later lessons).
5. Compare both confirmed one-sided limits: if they match at a finite number L, write L; otherwise report that no finite two-sided limit exists.

## Worked example

```quarry-example
id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/example
title: Estimating a hole limit from nearby values
q: 'Use nearby inputs to estimate lim_{x → 4} [[x² − 16|x − 4]]. In plain words: test x-values slightly below 4 and slightly above 4 without plugging in 4.'
steps:
- do: 'Evaluate on the left: at x = 3.9, [[15.21 − 16|−0.1]] = 7.9; at x = 3.99, [[15.9201 − 16|−0.01]] = 7.99.'
  because: These sampled outputs move upward toward 8 as x approaches 4 from below, suggesting a left-hand limit of 8.
- do: 'Evaluate on the right: at x = 4.1, [[16.81 − 16|0.1]] = 8.1; at x = 4.01, [[16.0801 − 16|0.01]] = 8.01.'
  because: These sampled outputs move downward toward 8 as x approaches 4 from above, suggesting a right-hand limit of 8.
- do: 'Verify exactly using algebra: for x ≠ 4, [[x² − 16|x − 4]] = [[(x + 4)(x − 4)|x − 4]] = x + 4, so lim_{x → 4} [[x² − 16|x − 4]] = lim_{x → 4} (x + 4) = 8.'
  because: Finitely many samples estimate the limit, while for x ≠ 4 we have f(x) = x + 4 and |f(x) − 8| = |(x + 4) − 8| = |x − 4|, which can be made arbitrarily small by choosing x close to 4 (matching direct substitution in x + 4) even though x = 4 is a hole.
a: "8"
check: Because f(x) = x + 4 for all x ≠ 4, the exact error |f(x) − 8| = |x − 4| approaches 0 as x → 4 (for instance, 0.001 at x = 3.999), confirming the exact limit 4 + 4 = 8.
```

## The trap

Reading the height of an isolated filled dot at x = a as the limit. If a graph approaches height 5 from both sides of x = 2, and a separate filled dot sits at (2, 9), the limit remains 5 while f(2) = 9.

## Other ways to see it

```quarry-ways
- label: From a table of nearby inputs
  text: Plug inputs on both sides of x = 2 into f(x) = [[x² + x − 6|x − 2]], such as 1.9, 1.99, 1.999 and 2.001, 2.01, 2.1. The formula refuses x = 2, yet both sides squeeze steadily toward 5.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1.9
      - 1.99
      - 1.999
      - 2.001
      - 2.01
      - 2.1
      "y":
      - 4.9
      - 4.99
      - 4.999
      - 5.001
      - 5.01
      - 5.1
      eval:
      - 1.999
      - 2.001
    caption: As x closes in on 2 from either side, f(x) narrows toward 5.
- label: Left-hand and right-hand agreement
  text: Write lim_{x → a^{−}} f(x) for the **one-sided limit** approaching from values smaller than a, and lim_{x → a^{+}} f(x) from values larger than a. A finite two-sided limit exists if and only if both one-sided limits exist and agree on the same finite value L.
  visual:
    kind: note
    params:
      lines:
      - g(x) = x + 1 for x < 2, g(x) = x + 3 for x ≥ 2
      - lim_{x → 2^{−}} g(x) = 3 (left branch)
      - lim_{x → 2^{+}} g(x) = 5 (right branch)
      - "3 ≠ 5 ⇒ lim_{x → 2} g(x) does not exist"
    caption: At the boundary x = 2, the left branch approaches 3 while the right branch approaches 5, so the two-sided limit does not exist.
- label: Three ways a limit can fail to exist
  text: 'A finite two-sided limit fails to exist in three classic ways: a jump where left and right sides disagree, unbounded growth toward ±∞, or endless oscillation (such as sin([[1|x]]) near 0) that never settles on one height.'
```

## Ways to say and write it

```quarry-forms
words: the limit of f of x as x approaches a equals L
sentence: When domain inputs approach a from both sides, for any desired error tolerance all domain inputs x sufficiently close to a (with x ≠ a) produce outputs f(x) within that tolerance of L, even if the outputs oscillate around L.
math:
- lim_{x → a} f(x) = L
- lim_{x → a^{−}} f(x) = L
- lim_{x → a^{+}} f(x) = L
analogy: Two friends walking toward a lifted plank from opposite ends of a bridge both reach the same height.
```

## Strategy

```quarry-strategy
title: Estimating and confirming a limit from a graph or table
steps:
- Find x = a on the horizontal axis.
- Follow the curve or table inputs from the left toward x = a to estimate the left-hand y-height.
- Follow the curve or table inputs from the right toward x = a to estimate the right-hand y-height.
- Confirm any graphical or tabular estimate with an analytic check.
flow:
- ask: Are you relying on a finite table of sample values alone?
  "yes": Check that left and right entries approach the same target, then verify that estimate analytically rather than stopping at the table.
  "no": If you have only an approximate sketch or plot without exact defining properties, treat visually read values as estimates and note that confirming an exact limit requires exact analytic information (such as an explicit formula, exact bounds, or an exact geometric specification near a). With exact information, check whether both sides approach finite numbers.
- ask: Do both sides approach finite numbers?
  "yes": Check whether the left and right numbers are equal.
  "no": No finite two-sided limit exists (unbounded behavior or oscillation).
- ask: Are the confirmed left-hand and right-hand limits equal?
  "yes": That shared number is lim_{x → a} f(x).
  "no": No finite two-sided limit exists (jump).
```

## Common mistakes

```quarry-counter
- wrong: Because f(2) is undefined in f(x) = [[x² + x − 6|x − 2]], lim_{x → 2} f(x) does not exist.
  why: A limit never plugs in x = 2 itself; it tracks outputs for inputs arbitrarily close to 2.
  right: lim_{x → 2} f(x) = 5, even though the graph has a hole at (2, 5).
- wrong: A table showing f(1.9) = 3.9 and f(1.99) = 3.99 proves lim_{x → 2} f(x) = 4.
  why: Those inputs test only finitely many points on the left side; the right side could jump, or an oscillation or narrower jump could hide between sampled inputs.
  right: Sample both sides near x = 2 (such as 1.999 and 2.001) to estimate, then confirm the limit analytically rather than stopping at a finite table.
```

## Tips

- Cover the vertical line x = a with a pencil tip when reading a limit from a graph so a displaced dot cannot fool you.
- When building a numerical table to estimate a two-sided limit, test inputs on both sides (such as a − 0.1, a − 0.01, ... and a + 0.1, a + 0.01, ...); for a one-sided limit (including at a domain endpoint), sample only from the requested side.

## Reminders

```quarry-remind
- skill: Vertical asymptotes and holes
  text: Canceling a common factor (x − a) leaves an open circle (hole) at x = a only when the reduced expression has a finite limit there; for a fully reduced rational function whose denominator is 0 and numerator is nonzero at x = a (such as [[x − a|(x − a)²]] reducing to [[1|x − a]]), the graph has a vertical asymptote at x = a instead.
- skill: Piecewise functions
  text: Check which inequality branch an input satisfies before substituting into its formula.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/ladder/rung-1-reading-a-table
  title: 'Rung 1: reading a limit from a table'
  q: From the table below, estimate lim_{x → 4} g(x).
  visual:
    kind: fntable
    params:
      x:
      - 3.9
      - 3.99
      - 3.999
      - 4.001
      - 4.01
      - 4.1
      "y":
      - -3.2
      - -3.02
      - -3.002
      - -2.998
      - -2.98
      - -2.8
      eval:
      - 3.999
      - 4.001
      in: x
      out: g(x)
    caption: Values of g(x) for inputs closing in on x = 4 from both sides.
  steps:
  - do: 'Read the left side: as x moves 3.9, 3.99, 3.999, g(x) moves −3.2, −3.02, −3.002 toward −3.'
    because: These inputs approach 4 from below (x < 4).
  - do: 'Read the right side: as x moves 4.1, 4.01, 4.001, g(x) moves −2.8, −2.98, −2.998 toward −3.'
    because: The right-hand values descend toward −3, agreeing with the left-hand trend and supporting an estimate of −3 (finite tables suggest a limit without proving it).
  a: −3
  check: Across these six sampled inputs, each tenfold shrink in |x − 4| matches a tenfold shrink in |g(x) − (−3)| (from 0.2 down to 0.002), supporting −3 as a tabular estimate rather than a verified exact limit; proving lim_{x → 4} g(x) = −3 requires an explicit formula or analytic bound for g.
- id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/ladder/rung-2-meeting-piecewise-branches
  title: 'Rung 2: piecewise branches that meet'
  q: Find lim_{x → 5} r(x) where r(x) = 3x − 4 for x < 5 and r(x) = 21 − 2x for x ≥ 5.
  steps:
  - do: 'Left-hand limit: lim_{x → 5^{−}} (3x − 4) = 3(5) − 4 = 11.'
    because: For x < 5, r(x) = 3x − 4, and |(3x − 4) − 11| = 3|x − 5| approaches 0 as x → 5^{−}.
  - do: 'Right-hand limit: lim_{x → 5^{+}} (21 − 2x) = 21 − 2(5) = 11.'
    because: For x > 5, r(x) = 21 − 2x, and |(21 − 2x) − 11| = 2|x − 5| approaches 0 as x → 5^{+}; since both one-sided limits equal 11, the two-sided limit is 11.
  a: "11"
  check: The exact errors |(3x − 4) − 11| = 3|x − 5| for x < 5 and |(21 − 2x) − 11| = 2|x − 5| for x > 5 both vanish as x → 5 (illustrated by r(4.99) = 10.97 and r(5.01) = 10.98), confirming lim_{x → 5} r(x) = 11.
- id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/ladder/rung-3-jump-discontinuity
  title: 'Rung 3: piecewise branches with a jump'
  q: Determine lim_{x → 3^{−}} w(x), lim_{x → 3^{+}} w(x), and lim_{x → 3} w(x) where w(x) = x² − 3 for x < 3 and w(x) = 4x − 1 for x ≥ 3.
  steps:
  - do: 'Left-hand limit: lim_{x → 3^{−}} (x² − 3) = 3² − 3 = 6.'
    because: For x < 3, |(x² − 3) − 6| = |x² − 9| = |x + 3| · |x − 3|; when 2 < x < 3, |x + 3| < 6, so |w(x) − 6| < 6|x − 3| → 0 as x → 3^{−}.
  - do: 'Right-hand limit: lim_{x → 3^{+}} (4x − 1) = 4(3) − 1 = 11.'
    because: For x > 3, |(4x − 1) − 11| = 4|x − 3| → 0 as x → 3^{+}.
  - do: Since 6 ≠ 11, lim_{x → 3} w(x) does not exist.
    because: A finite two-sided limit requires both one-sided limits to match.
  a: |-
    Left limit: 6
    Right limit: 11
    Two-sided limit: does not exist
  check: The error bounds |w(x) − 6| < 6|x − 3| (for 2 < x < 3) and |w(x) − 11| = 4|x − 3| (for x > 3) verify a left-hand limit of 6, a right-hand limit of 11, and a jump of 11 − 6 = 5 units (illustrated by w(2.99) = 5.9401 and w(3.01) = 11.04).
```

## Flash cards

```quarry-flash
- id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/flash/limit
  q: limit
  a: For a finite two-sided limit, the single finite value a function's outputs approach as its inputs get arbitrarily close to a target from both sides (one-sided limits and infinite limits are defined separately).
- id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/flash/one-sided-limit
  q: one-sided limit
  a: The value a function approaches as inputs move toward a target from the left alone (x → a^{−}) or from the right alone (x → a^{+}).
- id: calculus-1/limits-and-continuity/understanding-limits-from-graphs-and-tables/flash/when-does-a-two-sided-limit-exist
  q: When does a finite two-sided limit lim_{x → a} f(x) = L exist?
  a: If and only if both lim_{x → a^{−}} f(x) = L and lim_{x → a^{+}} f(x) = L for the same finite number L.
```
