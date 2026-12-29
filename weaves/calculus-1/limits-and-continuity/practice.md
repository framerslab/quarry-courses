---
id: "9a6d05ee-05f0-5209-854d-17b35da4cd63"
slug: practice
title: 'Limits and continuity: practice'
version: "1.0.0"
contentType: exercise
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
---

# Limits and continuity: practice

## Worked examples

```quarry-examples
- id: calculus-1/limits-and-continuity/example/limit-by-factoring-and-canceling
  title: Removing a 0/0 hole by factoring
  q: 'Evaluate lim_{x → −3} [[x² + 5x + 6|x² − 9]]. In plain words: test substitution first, factor top and bottom if you get [[0|0]], cancel, then substitute.'
  steps:
  - do: 'Substitute x = −3: numerator (−3)² + 5(−3) + 6 = 9 − 15 + 6 = 0; denominator (−3)² − 9 = 0.'
    because: Direct substitution yields the indeterminate form [[0|0]], signaling a shared factor of (x + 3).
  - do: 'Factor both polynomials: [[(x + 3)(x + 2)|(x + 3)(x − 3)]].'
    because: "3 · 2 = 6 with 3 + 2 = 5 for the top, and x² − 9 is a difference of squares."
  - do: Cancel (x + 3) for x ≠ −3 to obtain [[x + 2|x − 3]].
    because: A limit near −3 evaluates only inputs close to −3, never x = −3 itself, so x + 3 ≠ 0.
  - do: 'Substitute x = −3 into the reduced fraction: [[−3 + 2|−3 − 3]] = [[−1|−6]] = [[1|6]].'
    because: The reduced rational expression is continuous at x = −3.
  a: '[[1|6]]'
  check: For x ≠ ±3, the expression equals [[x + 2|x − 3]], which is continuous at x = −3 and evaluates there to [[−1|−6]] = [[1|6]], verifying the limit (illustrated at x = −2.99, where the ratio is about 0.1653).
- id: calculus-1/limits-and-continuity/example/matching-a-piecewise-boundary
  title: Choosing a parameter for continuity
  q: Find the constant m that makes f(x) continuous at x = 4, where f(x) = mx − 5 for x < 4 and f(x) = x² − 2x + 3 for x ≥ 4.
  steps:
  - do: 'Compute the right-hand limit and value at x = 4: f(4) = 4² − 2(4) + 3 = 16 − 8 + 3 = 11.'
    because: The branch x ≥ 4 is a polynomial, so both f(4) and lim_{x → 4^{+}} f(x) equal 11.
  - do: 'Compute the left-hand limit: lim_{x → 4^{−}} (mx − 5) = 4m − 5.'
    because: A linear branch approaches its endpoint value as x approaches 4 from below.
  - do: 'Set the two sides equal and solve: 4m − 5 = 11 gives 4m = 16, so m = 4.'
    because: Continuity at x = 4 requires the left limit, the right limit, and f(4) to agree.
  a: m = 4
  check: 'With m = 4, both polynomial branches are continuous: lim_{x → 4^{−}} (4x − 5) = 11 and lim_{x → 4^{+}} (x² − 2x + 3) = 11, matching f(4) = 11 and verifying continuity at x = 4 (illustrated by f(3.99) = 10.96).'
- id: calculus-1/limits-and-continuity/example/end-behavior-of-a-rational-function
  title: Finding horizontal and vertical asymptotes
  q: Find all vertical and horizontal asymptotes of r(x) = [[4x² − 12x|x² − 4x + 3]].
  steps:
  - do: 'Factor top and bottom: r(x) = [[4x(x − 3)|(x − 3)(x − 1)]].'
    because: Factoring lets us cancel shared factors to form the reduced denominator, which determines whether an excluded input is a hole (zero removed from the denominator) or a vertical asymptote (a factor at that input survives in the reduced denominator, as (x − 3) does in [[x − 3|(x − 3)²]]).
  - do: Cancel (x − 3) for x ≠ 3 to get [[4x|x − 1]]; check x = 3 and x = 1.
    because: At x = 3 the limit is [[12|2]] = 6 (a removable hole, not an asymptote), while at x = 1 the reduced numerator is 4 and denominator is 0, giving a vertical asymptote x = 1.
  - do: 'Divide top and bottom of [[4x|x − 1]] by x: [[4|1 − [[1|x]]]]. As x → ±∞, [[1|x]] → 0, so r(x) → 4.'
    because: Both infinite directions approach the same finite height 4, giving the horizontal asymptote y = 4.
  a: |-
    Vertical asymptote: x = 1
    Horizontal asymptote: y = 4
    Hole: (3, 6)
  check: 'The original denominator vanishes at x = 3 while the reduced expression [[4x|x − 1]] approaches [[4(3)|3 − 1]] = 6 as x → 3, confirming the hole at (3, 6). For x ≠ 3 and x ≠ 1, rewriting r(x) = [[4x|x − 1]] = 4 + [[4|x − 1]] verifies both asymptotes directly: [[4|x − 1]] → 0 gives the horizontal asymptote y = 4 as x → ±∞, while near x = 1 we have x − 1 → 0^{−} as x → 1^{−} so r(x) → −∞ and x − 1 → 0^{+} as x → 1^{+} so r(x) → +∞, verifying the vertical asymptote x = 1 (illustrated by r(1000) ≈ 4.004 and r(1.001) = 4004).'
```

## Traps

```quarry-traps
- Evaluating f(a) and calling it the limit when the graph has a hole or a displaced dot at x = a.
- Writing [[0|0]] = 0 or [[0|0]] = 1 instead of analyzing the limit through algebraic rewriting, bounds, or known trig limits.
- Forgetting to check both left-hand and right-hand limits before declaring that a two-sided limit exists.
- Applying the Intermediate Value Theorem without first verifying that the function is continuous on the entire closed interval [a, b].
- Labeling every denominator zero as a vertical asymptote without checking whether the factor cancels to leave a hole.
- Replacing √{x²} with +x instead of −x when taking a limit as x → −∞.
```

## Quick checks

```quarry-quick
- id: calculus-1/limits-and-continuity/quick/two-sided-limit-agreement
  q: If lim_{x → 5^{−}} f(x) = 3 and lim_{x → 5^{+}} f(x) = −3, what is lim_{x → 5} f(x)?
  a: It does not exist, because the left-hand and right-hand limits disagree.
- id: calculus-1/limits-and-continuity/quick/direct-substitution-polynomial
  q: Compute lim_{x → 2} (x³ − 4x + 7).
  a: "2³ − 4(2) + 7 = 8 − 8 + 7 = 7."
- id: calculus-1/limits-and-continuity/quick/cancel-zero-over-zero
  q: Compute lim_{x → 6} [[x² − 36|x − 6]].
  a: Factor as [[(x + 6)(x − 6)|x − 6]] = x + 6 for x ≠ 6, giving 6 + 6 = 12.
- id: calculus-1/limits-and-continuity/quick/standard-trig-limit-scaled
  q: Compute lim_{x → 0} [[sin(4x)|x]].
  a: Rewrite as 4 · [[sin(4x)|4x]], which approaches 4 · 1 = 4.
- id: calculus-1/limits-and-continuity/quick/continuity-three-parts
  q: A function satisfies f(2) = 9 and lim_{x → 2} f(x) = 5. Is it continuous at x = 2?
  a: No; the limit 5 does not equal f(2) = 9, so x = 2 is a removable discontinuity.
- id: calculus-1/limits-and-continuity/quick/horizontal-asymptote-ratio
  q: Compute lim_{x → ∞} [[7x³ − 2x|2x³ + 5x² + 1]].
  a: Dividing numerator and denominator by x³ (for x ≠ 0) gives (7 − [[2|x²]]) ÷ (2 + [[5|x]] + [[1|x³]]); taking the limit as x → ∞ gives [[7|2]].
- id: calculus-1/limits-and-continuity/quick/one-sided-infinite-limit
  q: Compute lim_{x → 4^{+}} [[−3|x − 4]].
  a: −∞, because the numerator is negative (−3) and x − 4 approaches 0 through positive numbers.
```
