---
id: "8804e025-12b9-5f94-8cee-7d8b2b4124d7"
slug: practice
title: 'Rational functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rational functions: practice

## Worked examples

```quarry-examples
- title: Every feature of one rational function
  q: 'List the domain, the asymptotes and the intercepts of f(x) = [[3x + 6|x − 1]], then describe its graph. In plain words: find where the formula breaks, where the graph levels off, and where it crosses each axis.'
  steps:
  - do: 'Factor the top: 3x + 6 = 3(x + 2). The bottom, x − 1, cannot be factored further. The top and the bottom share no factor, so nothing cancels.'
    because: Only a shared factor can make a hole. With none, every zero of the bottom is a vertical asymptote.
  - do: 'Set the bottom equal to 0: x − 1 = 0, so x = 1. This finds the one input that makes the bottom zero, so you can throw it out. Plug it back: 1 − 1 = 0. The domain is all real numbers except 1, written (−∞, 1) ∪ (1, ∞).'
    because: Dividing by zero has no answer, so that input cannot be used.
  - do: 'Vertical asymptote: x = 1.'
    because: At x = 1 the bottom is zero and the top is not (3 · 1 + 6 = 9), so the outputs blow up near 1.
  - do: 'Compare degrees. The top, 3x + 6, has degree 1. The bottom, x − 1, has degree 1. The degrees are equal, so divide the leading coefficients: 3 ÷ 1 = 3. Horizontal asymptote: y = 3.'
    because: Far out, the + 6 and the − 1 are tiny next to 3x and x, so the fraction acts like [[3x|x]] = 3.
  - do: 'y-intercept: put in x = 0. f(0) = [[3 · 0 + 6|0 − 1]] = [[6|−1]] = −6. The point is (0, −6).'
    because: The graph crosses the y-axis where the input is 0.
  - do: 'x-intercept: set the top equal to 0. 3x + 6 = 0 gives 3x = −6, so x = −2. This finds the input whose output is 0. Plug it back: f(−2) = [[0|−3]] = 0. The point is (−2, 0).'
    because: A fraction is zero only when its top is zero and its bottom is not.
  - do: Get a point on each side of the vertical asymptote. The left side already has (−2, 0) and (0, −6). On the right side, f(2) = [[12|1]] = 12 and f(4) = [[18|3]] = 6.
    because: The asymptote x = 1 splits the graph into two pieces, and each piece needs at least one known point.
  - do: 'Describe the graph. Left of x = 1: the curve comes in under the line y = 3, crosses the x-axis at (−2, 0), passes (0, −6) and dives as x → 1^{−}. Right of x = 1: the curve starts very high, passes (2, 12) and (4, 6), and settles down toward y = 3.'
    because: Each piece must pass through its known points and follow both asymptotes.
  a: |-
    Domain: all real x except 1.
    Vertical asymptote: x = 1.
    Horizontal asymptote: y = 3.
    y-intercept: (0, −6).
    x-intercept: (−2, 0).
    No holes.
  check: 'Divide instead of comparing degrees: 3x + 6 = 3(x − 1) + 9, so f(x) = 3 + [[9|x − 1]]. Far out, the fraction [[9|x − 1]] shrinks toward 0 and leaves 3. With numbers: f(1001) = [[3009|1000]] = 3.009, already close to 3.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 9
      h: 1
      k: 3
      xr:
      - -8
      - 10
      yr:
      - -12
      - 18
      marks:
      - asymptotes
      points:
      - - -2
        - 0
        - (−2, 0)
      - - 0
        - -6
        - (0, −6)
      - - 2
        - 12
        - (2, 12)
      - - 4
        - 6
        - (4, 6)
    caption: The two pieces of the curve sit on opposite sides of x = 1, and both flatten toward y = 3.
  id: college-algebra/rational-functions/example/every-feature-of-one-rational-function
- title: A hole and an asymptote in the same function
  q: 'Find the domain, the hole, the asymptotes and the intercepts of g(x) = [[x² − x − 6|x² − 9]]. In plain words: find every input the bottom forbids, then decide which forbidden input is a single missing point and which one is a wall.'
  steps:
  - do: Factor the top. Two numbers that multiply to −6 and add to −1 are −3 and 2, so x² − x − 6 = (x − 3)(x + 2).
    because: (−3) × 2 = −6 and −3 + 2 = −1, which match the last number and the number in front of x.
  - do: 'Factor the bottom: x² − 9 = (x − 3)(x + 3).'
    because: It is a square minus a square, x² − 3², and that pattern always splits this way.
  - do: 'Find the domain from the original bottom. (x − 3)(x + 3) = 0 when x = 3 or x = −3. This finds the two inputs that make the bottom zero, so you can throw them out. Plug them back: 3² − 9 = 0 and (−3)² − 9 = 0. Domain: all real x except −3 and 3.'
    because: The domain is always read before canceling. A canceled input is still forbidden.
  - do: 'Cancel the shared factor (x − 3): g(x) = [[x + 2|x + 3]] for x ≠ 3.'
    because: (x − 3) multiplies the whole top and the whole bottom, so it divides out.
  - do: 'The canceled factor gives a hole at x = 3. Find its height by putting 3 into the simplified formula: [[3 + 2|3 + 3]] = [[5|6]]. The hole is at (3, [[5|6]]).'
    because: The factor that made the bottom zero at 3 is gone, so the graph does not blow up there. It is only missing one point, a removable discontinuity.
  - do: 'Vertical asymptote: x = −3.'
    because: The factor (x + 3) is still in the bottom after canceling, and the top there is −3 + 2 = −1, not zero.
  - do: 'Compare degrees in the original: top degree 2, bottom degree 2. They are equal, so divide the leading coefficients: 1 ÷ 1 = 1. Horizontal asymptote: y = 1.'
    because: Far out, the fraction acts like [[x²|x²]] = 1.
  - do: 'y-intercept: g(0) = [[0 − 0 − 6|0 − 9]] = [[−6|−9]] = [[2|3]]. The point is (0, [[2|3]]).'
    because: The graph crosses the y-axis where the input is 0, and a negative divided by a negative is positive.
  - do: 'x-intercepts: the top is zero at x = 3 and x = −2. The input 3 is the hole, so only x = −2 survives. Plug it back: g(−2) = [[4 + 2 − 6|4 − 9]] = [[0|−5]] = 0. The point is (−2, 0).'
    because: An x-intercept needs an input that is in the domain, and 3 is not.
  a: |-
    Domain: all real x except −3 and 3.
    Hole: (3, [[5|6]]).
    Vertical asymptote: x = −3.
    Horizontal asymptote: y = 1.
    y-intercept: (0, [[2|3]]).
    x-intercept: (−2, 0).
  check: 'Test numbers near each forbidden input in the original formula. Near 3: g(2.9) = [[−0.49|−0.59]] ≈ 0.831 and g(3.1) = [[0.51|0.61]] ≈ 0.836, both next to [[5|6]] ≈ 0.833 (all three rounded), so the outputs stay calm: a hole. Near −3: g(−2.9) = [[5.31|−0.59]] = −9 and g(−2.99) = [[5.9301|−0.0599]] = −99, so the outputs blow up: an asymptote.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -3
        - false
        - false
      - - -3
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
      marks:
      - - -3
        - asymptote
      - - 3
        - hole
    caption: 'The domain leaves out two inputs: the graph has a wall at −3 and a single missing point at 3.'
  id: college-algebra/rational-functions/example/a-hole-and-an-asymptote-in-the-same-function
- title: A slant asymptote with two x-intercepts
  q: 'Find the asymptotes and the intercepts of h(x) = [[x² − 2x − 3|x − 1]]. In plain words: find the wall, find the line the graph follows far out, and find where the graph crosses the axes.'
  steps:
  - do: Factor the top. Two numbers that multiply to −3 and add to −2 are −3 and 1, so x² − 2x − 3 = (x − 3)(x + 1). The bottom is x − 1. Nothing is shared, so nothing cancels and there is no hole.
    because: (−3) × 1 = −3 and −3 + 1 = −2. Neither top factor equals the bottom factor.
  - do: 'Set the bottom equal to 0: x − 1 = 0, so x = 1. This finds the one input to throw out. Plug it back: 1 − 1 = 0. Domain: all real x except 1. Vertical asymptote: x = 1.'
    because: At x = 1 the bottom is zero and the top is 1 − 2 − 3 = −4, not zero, so the outputs blow up.
  - do: 'Compare degrees: the top has degree 2 and the bottom has degree 1. The top is exactly one degree higher, so there is no horizontal asymptote. There is a slant asymptote, and division finds it.'
    because: When the top's degree is one more, the fraction acts like a line far out, not like a constant.
  - do: 'Divide, round one. x² ÷ x = x. Multiply: x(x − 1) = x² − x. Subtract: (x² − 2x − 3) − (x² − x) = −x − 3.'
    because: Matching the leading terms removes the x².
  - do: 'Divide, round two. −x ÷ x = −1. Multiply: −1(x − 1) = −x + 1. Subtract: (−x − 3) − (−x + 1) = −4. The quotient is x − 1 and the remainder is −4.'
    because: −4 has no x, so the divisor no longer fits and the division stops.
  - do: 'Write h(x) = x − 1 − [[4|x − 1]]. Slant asymptote: y = x − 1.'
    because: Far out, the fraction [[4|x − 1]] shrinks toward 0, so the graph hugs the quotient line. The remainder is dropped.
  - do: 'y-intercept: h(0) = [[0 − 0 − 3|0 − 1]] = [[−3|−1]] = 3. The point is (0, 3).'
    because: The graph crosses the y-axis where the input is 0.
  - do: 'x-intercepts: set the top equal to 0. (x − 3)(x + 1) = 0 gives x = 3 or x = −1. This finds the inputs whose output is 0. Plug them back: h(3) = [[9 − 6 − 3|2]] = 0 and h(−1) = [[1 + 2 − 3|−2]] = 0. The points are (3, 0) and (−1, 0).'
    because: Both inputs are in the domain, and a fraction is zero when its top is zero and its bottom is not.
  a: |-
    Vertical asymptote: x = 1.
    Slant asymptote: y = x − 1.
    No horizontal asymptote and no holes.
    y-intercept: (0, 3).
    x-intercepts: (−1, 0) and (3, 0).
  check: 'Multiply back: (x − 1)(x − 1) − 4 = x² − 2x + 1 − 4 = x² − 2x − 3, the original top. With numbers: h(101) = [[10201 − 202 − 3|100]] = [[9996|100]] = 99.96, and the line gives 101 − 1 = 100. The gap is 0.04, which is [[4|100]], the leftover fraction.'
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: -1
      xr:
      - -10
      - 10
      yr:
      - -10
      - 10
      points:
      - - -7
        - -7.5
        - (−7, −7.5)
      - - -3
        - -3
        - (−3, −3)
      - - -1
        - 0
        - (−1, 0)
      - - 0
        - 3
        - (0, 3)
      - - 2
        - -3
        - (2, −3)
      - - 3
        - 0
        - (3, 0)
      - - 5
        - 3
        - (5, 3)
      - - 9
        - 7.5
        - (9, 7.5)
    caption: 'The line is the slant asymptote y = x − 1 and the dots are points of h: the far dots sit close to the line, the dots near x = 1 do not.'
  id: college-algebra/rational-functions/example/a-slant-asymptote-with-two-x-intercepts
- title: Sketching from features and test points
  q: 'Sketch p(x) = [[2x − 4|x² − 1]] by finding its features and testing one point in each interval. In plain words: mark the walls and the crossings, then find out whether the curve is above or below the x-axis in each stretch between them.'
  steps:
  - do: 'Factor. Top: 2x − 4 = 2(x − 2), because 2 · x = 2x and 2 · (−2) = −4. Bottom: x² − 1 = (x − 1)(x + 1). Nothing is shared, so there are no holes.'
    because: The bottom is a square minus a square, x² − 1². The top factor (x − 2) is not one of the bottom factors.
  - do: 'Set the bottom equal to 0: (x − 1)(x + 1) = 0 gives x = 1 or x = −1. This finds the inputs to throw out. Plug them back: 1² − 1 = 0 and (−1)² − 1 = 0. Domain: all real x except −1 and 1. Vertical asymptotes: x = −1 and x = 1.'
    because: 'At those inputs the bottom is zero and the top is not: 2(1) − 4 = −2 and 2(−1) − 4 = −6.'
  - do: 'Compare degrees: top degree 1, bottom degree 2. The bottom''s degree is higher, so the horizontal asymptote is y = 0.'
    because: The bottom grows faster than the top, so the fraction shrinks toward 0 far out.
  - do: 'y-intercept: p(0) = [[0 − 4|0 − 1]] = [[−4|−1]] = 4. The point is (0, 4).'
    because: The graph crosses the y-axis where the input is 0.
  - do: 'x-intercept: set the top equal to 0. 2x − 4 = 0 gives x = 2. This finds the input whose output is 0. Plug it back: p(2) = [[0|3]] = 0. The point is (2, 0).'
    because: A fraction is zero only when its top is zero and its bottom is not.
  - do: 'Mark −1, 1 and 2 on a number line. They cut it into four intervals: x < −1, then −1 < x < 1, then 1 < x < 2, then x > 2.'
    because: This curve can switch between above and below the x-axis only at an x-intercept or a vertical asymptote, so its side stays the same inside each interval.
  - do: 'Test one input from each interval, as in the table. The column under −3: p(−3) = [[−10|8]] = −1.25. Under 0: p(0) = 4. Under 1.5: p(1.5) = [[−1|1.25]] = −0.8. Under 3: p(3) = [[2|8]] = 0.25.'
    because: 'One output per interval tells you the side for the whole interval: negative means below the x-axis, positive means above.'
  - do: 'Sketch. For x < −1 the curve is below the axis: it hugs y = 0 far left and dives as x → −1^{−}. Between −1 and 1 it is above: it comes down from very high, passes (0, 4) and climbs again as x → 1^{−}. Between 1 and 2 it is below: it rises from far down to (2, 0). For x > 2 it is a little above the axis: it rises from (2, 0) to a low high point, then sinks back toward y = 0. The test value p(3) = 0.25 shows how low that stretch stays.'
    because: Each piece must match its test point, pass through its intercepts and follow the asymptotes at its ends.
  a: |-
    Vertical asymptotes: x = −1 and x = 1.
    Horizontal asymptote: y = 0.
    y-intercept: (0, 4).
    x-intercept: (2, 0).
    Sides: below the x-axis for x < −1, above for −1 < x < 1, below for 1 < x < 2, above for x > 2.
    The curve crosses its horizontal asymptote y = 0 at (2, 0), which is allowed, because a horizontal asymptote describes only the far ends.
  check: 'Find each sign a second way, by counting negative factors in [[2(x − 2)|(x − 1)(x + 1)]]. At x = −3: (x − 2), (x − 1) and (x + 1) are all negative, three negatives, so the result is negative. At x = 0: (x − 2) and (x − 1) are negative, two negatives, so positive. At x = 1.5: only (x − 2) is negative, so negative. At x = 3: no negatives, so positive. All four match the table.'
  visual:
    kind: fntable
    params:
      in: x
      out: p(x)
      x:
      - -3
      - 0
      - 1.5
      - 3
      "y":
      - -1.25
      - 4
      - -0.8
      - 0.25
    caption: 'One test input from each interval: the sign of each output says whether that stretch of the curve is above or below the x-axis.'
  id: college-algebra/rational-functions/example/sketching-from-features-and-test-points
- title: Building a formula from a graph's features
  q: 'A graph has vertical asymptotes x = −1 and x = 3, x-intercepts (−2, 0) and (1, 0), and y-intercept (0, 2). It also levels off toward y = 3 at both far ends. Write a rational function for it. In plain words: turn each feature into a factor, then use one known point to fix the stretch.'
  steps:
  - do: Turn the x-intercepts into top factors. A zero at −2 gives (x + 2). A zero at 1 gives (x − 1).
    because: 'The top must be zero at those inputs: x + 2 is zero when x = −2, and x − 1 is zero when x = 1.'
  - do: Turn the vertical asymptotes into bottom factors. An asymptote at −1 gives (x + 1). An asymptote at 3 gives (x − 3).
    because: The bottom must be zero at those inputs, and those factors must not cancel.
  - do: 'Write the formula with an unknown number a in front: f(x) = [[a(x + 2)(x − 1)|(x + 1)(x − 3)]].'
    because: Multiplying by a number moves no zero and no vertical asymptote, so the features used so far cannot tell you what a is.
  - do: 'Use the point (0, 2). Put in x = 0: f(0) = [[a(2)(−1)|(1)(−3)]] = [[−2a|−3]] = [[2a|3]]. Set it equal to 2: [[2a|3]] = 2.'
    because: The graph passes through (0, 2), so the input 0 must give the output 2.
  - do: 'Solve for a. Multiply both sides by 3: 2a = 6. Divide both sides by 2: a = 3. This finds the one stretch that makes the curve pass through the point. Plug it back: [[2 · 3|3]] = 2.'
    because: Doing the same thing to both sides keeps the equation balanced.
  - do: 'Write the answer: f(x) = [[3(x + 2)(x − 1)|(x + 1)(x − 3)]].'
    because: Every feature now has its factor, and a is known.
  a: f(x) = [[3(x + 2)(x − 1)|(x + 1)(x − 3)]]
  check: 'Test the formula against the graph. f(−2) = 0 and f(1) = 0, because a top factor is zero. The bottom is zero at −1 and at 3 while the top is not (it is 3(1)(−2) = −6 at −1 and 3(5)(2) = 30 at 3), so both are vertical asymptotes. f(0) = [[3(2)(−1)|(1)(−3)]] = [[−6|−3]] = 2. Last, a feature that was not used to build it: top and bottom both have degree 2, with leading coefficients 3 and 1, so the horizontal asymptote is y = 3 ÷ 1 = 3, which matches the graph.'
  visual:
    kind: note
    params:
      lines:
      - 'Vertical asymptotes: x = −1 and x = 3'
      - 'x-intercepts: (−2, 0) and (1, 0)'
      - 'y-intercept: (0, 2)'
      - 'Far ends: level off toward y = 3'
    caption: 'The features read from the graph: zeros go in the top, vertical asymptotes go in the bottom, and one point sets the number in front.'
  id: college-algebra/rational-functions/example/building-a-formula-from-a-graph-s-features
```

## Traps

```quarry-traps
- 'Calling every zero of the bottom a vertical asymptote. Factor and cancel first: a factor that cancels with no copy of it left in the bottom gives a hole, a single missing point, and only the factors left in the bottom after canceling give vertical asymptotes.'
- Canceling terms instead of factors. In [[x + 3|x + 2]] the x's cannot be crossed out, because they are added, not multiplied. Only a piece that multiplies the whole top and the whole bottom cancels.
- Reading the domain from the simplified formula. A canceled input is still forbidden. Always find the domain from the original bottom, before canceling.
- Dividing the leading coefficients when the degrees are not equal. That ratio works only for equal degrees. If the bottom's degree is higher, the horizontal asymptote is y = 0. If the top's degree is higher, there is no horizontal asymptote.
- Believing a graph can never cross an asymptote. It can never touch a vertical asymptote, because there is no output there. It may cross a horizontal asymptote or a slant asymptote in the middle of the graph, because those lines describe only the far ends.
- Setting the bottom equal to zero to find x-intercepts. The x-intercepts come from the zeros of the simplified top where the original bottom is not 0. Zeros of the bottom give asymptotes or holes, never intercepts.
- Keeping the remainder in a slant asymptote. After dividing, the slant asymptote is the quotient alone, y = mx + b. The leftover fraction shrinks toward zero far out, so it is dropped.
```

## Quick checks

```quarry-quick
- q: What is the domain of f(x) = [[x + 5|x² − 16]]?
  a: All real x except −4 and 4, or (−∞, −4) ∪ (−4, 4) ∪ (4, ∞). The bottom factors as (x − 4)(x + 4), which is zero at those two inputs.
  id: college-algebra/rational-functions/quick/what-is-the-domain-of-f-x
- q: For f(x) = [[x − 1|(x − 1)(x + 6)]], what happens at x = 1 and at x = −6?
  a: |-
    Hole at x = 1: the factor (x − 1) cancels, leaving [[1|x + 6]], so the hole is at (1, [[1|7]]).
    Vertical asymptote at x = −6: that factor stays in the bottom.
  id: college-algebra/rational-functions/quick/for-f-x-x-1-x
- q: What is the horizontal asymptote of f(x) = [[5x² + 1|2x² − 3]]?
  a: 'y = [[5|2]]. The degrees are equal (both 2), so divide the leading coefficients: 5 ÷ 2.'
  id: college-algebra/rational-functions/quick/what-is-the-horizontal-asymptote-of
- q: What is the horizontal asymptote of f(x) = [[7x|x² + 1]]?
  a: 'y = 0. The bottom has the higher degree (2 against 1), so it outgrows the top and the fraction shrinks toward 0. Check: f(100) = [[700|10001]] ≈ 0.07.'
  id: college-algebra/rational-functions/quick/what-is-the-horizontal-asymptote-of-2
- q: What kind of asymptote does f(x) = [[x² + 4|x − 2]] have far out, and what is its equation?
  a: 'A slant asymptote, because the top''s degree (2) is exactly one more than the bottom''s (1). Dividing gives x + 2 with remainder 8, so the line is y = x + 2. Check: (x − 2)(x + 2) + 8 = x² − 4 + 8 = x² + 4.'
  id: college-algebra/rational-functions/quick/what-kind-of-asymptote-does-f-x
- q: Find the intercepts of f(x) = [[x − 6|x + 2]].
  a: |-
    y-intercept: f(0) = [[−6|2]] = −3, the point (0, −3).
    x-intercept: the top is zero at x = 6 and the bottom is not, the point (6, 0).
  id: college-algebra/rational-functions/quick/find-the-intercepts-of-f-x
- q: For f(x) = [[1|x]], finish both sentences. As x → 0^{−}, f(x) → ? As x → ∞, f(x) → ?
  a: |-
    As x → 0^{−}, f(x) → −∞: for example, f(−0.01) = −100.
    As x → ∞, f(x) → 0: for example, f(1000) = 0.001.
  id: college-algebra/rational-functions/quick/for-f-x-1-x-finish-both
- q: A rational function has one vertical asymptote, x = 4, one x-intercept, (1, 0), and passes through (5, 8). Write a formula for it.
  a: |-
    Start with f(x) = [[a(x − 1)|x − 4]]. The point gives f(5) = [[a · 4|1]] = 4a = 8, so a = 2.
    f(x) = [[2(x − 1)|x − 4]]. Check: f(5) = [[2 · 4|1]] = 8.
  id: college-algebra/rational-functions/quick/a-rational-function-has-one-vertical
```
