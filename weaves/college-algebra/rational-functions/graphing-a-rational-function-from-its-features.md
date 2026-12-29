---
id: "85d78553-f532-5981-986d-00749d284988"
slug: graphing-a-rational-function-from-its-features
title: Graphing a rational function from its features
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Graphing a rational function from its features

## In plain words

Think of drawing a road on a map before you have driven it. First you mark what you already know. Dashed fences the road can never cross, or must run beside: those are the asymptotes. Pins the road must pass through: those are the intercepts. One missing paving stone: that is a hole. Then, in each stretch between fences and pins, you send one scout to report whether the road is north or south of the main street, which is the x-axis. That scout is a test point. With fences, pins, the missing stone and one scout per stretch on the map, you can sketch the road's shape, adding a point or two wherever you need to see a turn, and you draw it last.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: -6
  h: -1
  k: 2
  xr:
  - -9
  - 7
  yr:
  - -8
  - 12
  marks:
  - asymptotes
  points:
  - - -4
    - 4
    - (−4, 4)
  - - -2
    - 8
    - (−2, 8)
  - - 0
    - -4
    - (0, −4)
  - - 2
    - 0
    - (2, 0)
  - - 3
    - 0.5
    - (3, 1/2)
caption: 'A finished sketch of g(x) = [[2x − 4|x + 1]]: the dashed asymptotes go down first, then the plotted points, then one branch on each side of x = −1.'
```

![The graph of y = −6/(x + 1) + 2 for x from −9 to 7, with the asymptotes marked.](./assets/diagrams/graphing-a-rational-function-from-its-features-picture-1.svg)

## Why it works

A fraction is positive when its top and bottom have the same sign and negative when their signs differ. The top and the bottom are polynomials, and a polynomial can change sign only by passing through zero. So the whole function can change sign only where the top is zero or where the bottom is zero. Each such place is an x-intercept, a vertical asymptote or a hole. Between two neighboring places like that, the graph is stuck on one side of the x-axis, so one test point speaks for the whole interval. The asymptotes then say what the curve does at the edges, which leaves very little freedom.

## The rule

For a top that is not the constant 0, split the x-axis at every x-intercept, every vertical asymptote and every hole. On each interval between neighboring split points, f(x) keeps one sign, so one test point tells whether the graph is above or below the x-axis there. The sketch is: dashed asymptotes, plotted intercepts, an open circle at each hole, one test point per interval, then smooth branches that never cross a vertical asymptote and, at the far left and far right, level toward the horizontal asymptote or slant asymptote. When the top's degree is two or more above the bottom's, there is neither, and the far ends follow the polynomial quotient that division gives.

## How to do it

1. Factor the top and the bottom completely. Set the original bottom equal to 0 to find the inputs to throw out, and write the domain.
2. Cancel any factor the top and bottom share. Each canceled factor (x − a) with no copy of it left in the bottom marks a hole at x = a: plug a into the simplified formula to get the hole's height, and plan an open circle there.
3. Set the simplified bottom equal to 0. Each solution is a vertical asymptote. Draw a dashed vertical line at each one.
4. Compare the degrees of top and bottom to get the horizontal asymptote, or divide when the top's degree is one more to get the slant asymptote. Draw it dashed.
5. Find the intercepts: f(0) for the y-intercept when 0 is in the domain, and for the x-intercepts the zeros of the simplified top where the original bottom is not 0. Plot them.
6. Mark every x-intercept, vertical asymptote and hole on the x-axis; with a top that is not the constant 0 there are finitely many. These split points cut the axis into intervals.
7. Pick one test point inside each interval, plug it in, and plot the point. A positive output means that stretch is above the x-axis. A negative output means it is below.
8. Draw each branch last: through its plotted points, climbing or diving beside each vertical asymptote on the side its test point says, and, at the far left and far right, leveling toward the horizontal or slant asymptote, or following the quotient from division when there is neither. Put the open circle at each hole.
9. Check with one input very close to each vertical asymptote and one input far out, such as x = 100.

## Table

```quarry-table
head:
- Feature
- Where it comes from
- How to draw it
rows:
- - Hole (removable discontinuity)
  - A zero of the bottom that is no longer a zero of the bottom after canceling
  - Open circle at the height the simplified formula gives
- - Vertical asymptote
  - A zero of the bottom after canceling
  - Dashed vertical line. The curve never crosses it
- - Horizontal asymptote
  - Comparing the degrees of top and bottom
  - Dashed level line. The curve levels toward it at the far left and far right
- - Slant asymptote
  - The quotient, when the top's degree is one more than the bottom's
  - Dashed slanted line. The curve follows it at the far ends
- - x-intercept
  - A zero of the simplified top where the original bottom is not 0
  - Dot on the x-axis
- - y-intercept
  - f(0), when 0 is in the domain
  - Dot on the y-axis
- - Test point
  - One input chosen inside each interval between neighboring split points
  - Dot. It shows whether that stretch is above or below the x-axis
```

## Worked example

```quarry-example
title: A sketch with a hole, a wall and a level line
q: 'Sketch the graph of f(x) = [[x² − x − 2|x² − 4]]. In plain words: find every feature of the graph from the formula, then draw the one curve that fits all of them.'
steps:
- do: 'Factor the top and the bottom: f(x) = [[(x − 2)(x + 1)|(x − 2)(x + 2)]].'
  because: Factors show where the top and bottom are zero. For the top, −2 and 1 multiply to −2 and add to −1. The bottom is a difference of squares.
- do: 'Set the original bottom equal to 0: (x − 2)(x + 2) = 0 gives x = 2 and x = −2. The domain is all real numbers except −2 and 2.'
  because: 'This finds the two inputs that would make the bottom zero, so we can throw them out. Plug back: 2² − 4 = 0 and (−2)² − 4 = 0.'
- do: Cancel the shared factor (x − 2). The simplified formula is [[x + 1|x + 2]], with x ≠ 2. The hole is at x = 2, at height [[2 + 1|2 + 2]] = [[3|4]]. Plan an open circle at (2, [[3|4]]).
  because: This factor cancels with no copy of it left in the bottom, so it gives a hole, also called a removable discontinuity, not a wall. The simplified formula tells the height the curve is heading for.
- do: 'Set the simplified bottom equal to 0: x + 2 = 0 gives x = −2. Draw a dashed vertical line at x = −2.'
  because: 'A zero of the bottom that survives canceling is a vertical asymptote. Plug back: −2 + 2 = 0, and the top there is −1, not zero.'
- do: 'Compare degrees: top degree 2, bottom degree 2. The leading coefficients are 1 and 1, so the horizontal asymptote is y = [[1|1]] = 1. Draw a dashed level line at y = 1.'
  because: When the degrees are equal, the far-out height is the ratio of the leading coefficients.
- do: 'Find the intercepts. Simplified top: x + 1 = 0 gives x = −1, so the x-intercept is (−1, 0). At x = 0: f(0) = [[0 − 0 − 2|0 − 4]] = [[−2|−4]] = [[1|2]], so the y-intercept is (0, [[1|2]]).'
  because: The graph meets the x-axis where the simplified top is zero and the original bottom is not, and it meets the y-axis at the input 0. A negative divided by a negative is positive.
- do: 'Mark the split points −2, −1 and 2 on the x-axis. They make four intervals: (−∞, −2), (−2, −1), (−1, 2) and (2, ∞).'
  because: The sign of f can change only at an x-intercept, a vertical asymptote or a hole. Look at the open dots on the sign chart.
- do: Test one input in each interval with the simplified formula. f(−3) = [[−2|−1]] = 2. f(−1.5) = [[−0.5|0.5]] = −1. f(0) = [[1|2]]. f(3) = [[4|5]]. Plot (−3, 2), (−1.5, −1) and (3, [[4|5]]).
  because: 'One output per interval tells the side of the x-axis for the whole interval: above, below, above, above. The y-intercept already serves as the test point for (−1, 2).'
- do: Draw the left branch. It passes through (−3, 2), climbs without bound as x approaches −2 from the left, and levels toward y = 1 at the far left.
  because: The test point says this stretch is above the x-axis, so beside the wall the curve must go up. Far out it must follow the horizontal asymptote.
- do: Draw the right branch. It starts far below, immediately right of x = −2, rises through (−1.5, −1), (−1, 0) and (0, [[1|2]]), has an open circle at (2, [[3|4]]), passes (3, [[4|5]]), and levels toward y = 1.
  because: The test point −1.5 says the curve is below the x-axis next to the wall, so it comes up from below. The open circle shows that x = 2 is not in the domain.
a: |-
  Domain: all real numbers except −2 and 2.
  Hole (removable discontinuity): open circle at (2, [[3|4]]).
  Vertical asymptote: x = −2.
  Horizontal asymptote: y = 1.
  Intercepts: (−1, 0) and (0, [[1|2]]).
  Left branch: above y = 1, through (−3, 2), climbing as x approaches −2 from the left.
  Right branch: rising from far below beside x = −2, through (−1.5, −1), (−1, 0), (0, [[1|2]]), the open circle at (2, [[3|4]]) and (3, [[4|5]]), leveling toward y = 1 from below.
check: 'Test the sketch with numbers it has not seen. Near the wall: f(−2.1) = [[−1.1|−0.1]] = 11, large and positive, and f(−1.9) = [[−0.9|0.1]] = −9, large and negative. Both match the branches. Far out: f(98) = [[99|100]] = 0.99, close to 1 and below it. Near the hole: f(2.1) = [[3.1|4.1]] ≈ 0.756 (rounded), close to [[3|4]], so nothing blows up there. The original formula agrees with the simplified one at x = 3: [[9 − 3 − 2|9 − 4]] = [[4|5]].'
visuals:
- kind: number_line
  params:
    pieces:
    - - null
      - -2
      - false
      - false
    - - -2
      - -1
      - false
      - false
    - - -1
      - 2
      - false
      - false
    - - 2
      - null
      - false
      - false
    notation: false
    marks:
    - - -3
      - +
    - - -2
      - −2
    - - -1.5
      - −
    - - -1
      - −1
    - - 0
      - +
    - - 2
      - "2"
    - - 3
      - +
  caption: 'Three split points, four intervals, four test points: above, below, above, above.'
- kind: graph
  params:
    fn: recip
    a: -1
    h: -2
    k: 1
    xr:
    - -8
    - 6
    yr:
    - -5
    - 7
    marks:
    - asymptotes
    points:
    - - -3
      - 2
      - (−3, 2)
    - - -1.5
      - -1
      - (−1.5, −1)
    - - -1
      - 0
      - (−1, 0)
    - - 0
      - 0.5
      - (0, 1/2)
    - - 3
      - 0.8
      - (3, 4/5)
    holes:
    - - 2
      - 0.75
      - hole (2, 3/4)
  caption: 'The finished sketch: the open circle at (2, [[3|4]]) marks the hole, because the function has no output at x = 2.'
id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/example
```

## The trap

The most common mistake is to plot a handful of points and join them all in one stroke, straight through a vertical asymptote. The function has no output at a vertical asymptote, so no part of the curve may pass through that dashed line. Draw every asymptote first, lift the pencil at each vertical one, and let the test point on each side decide whether that side climbs or dives.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Look at the finished sketch of f(x) = [[x|x − 2]]. Two dashed lines form a cross: the vertical asymptote x = 2 and the horizontal asymptote y = 1. The dot at (0, 0) is the only intercept. The other dots are test points. Each branch sits in one corner of the cross, passes through its dots, and bends along both dashed lines.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 2
      h: 2
      k: 1
      xr:
      - -6
      - 10
      yr:
      - -5
      - 7
      marks:
      - asymptotes
      points:
      - - -2
        - 0.5
        - (−2, 1/2)
      - - 0
        - 0
        - (0, 0)
      - - 1
        - -1
        - (1, −1)
      - - 3
        - 3
        - (3, 3)
    caption: The dashed cross is the frame, the dots are the evidence, and each branch is a smooth curve drawn to fit both.
- label: As a story
  text: 'A dot-to-dot puzzle hands you numbered dots. Here you make the dots yourself: the intercepts and the test points. The asymptotes are the rules printed on the page. Never draw across a dashed vertical line. Finish each end of the drawing along the dashed level line or the dashed slanted line. When there is neither, follow the curve that the quotient from division draws. A hole is one dot you draw hollow, because the curve passes that spot without owning it.'
- label: With small numbers
  text: Take f(x) = [[x|x − 2]]. The top is zero at x = 0 and the bottom is zero at x = 2, so the split points are 0 and 2. Test one input in each interval. f(−1) = [[−1|−3]] = [[1|3]], which is positive. f(1) = [[1|−1]] = −1, which is negative. f(3) = [[3|1]] = 3, which is positive. So the graph is above the x-axis, then below it, then above it again.
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 0
        - false
        - false
      - - 0
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
      notation: false
      marks:
      - - -1
        - +
      - - 0
        - "0"
      - - 1
        - −
      - - 2
        - "2"
      - - 3
        - +
    caption: Two split points make three intervals, and three test points give the signs +, −, +.
- label: Why it must be true
  text: The sign of a fraction depends only on the signs of its top and its bottom. Neither one can change sign without passing through zero. A zero of the top is an x-intercept, unless it also makes the bottom 0. A zero of the bottom is a vertical asymptote or a hole. Those are exactly the split points. So inside an interval, with no split point in it, nothing is able to flip the sign.
- label: As a rule of thumb
  text: 'Friendly Hikers Visit Hills In The Summer: Factor, Holes, Vertical asymptotes, Horizontal or slant asymptote, Intercepts, Test points, Sketch. The pencil draws the curve only at the last word. Everything before it is dashed lines and dots.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: f is negative between negative two and negative one, so the graph is below the x-axis there.'
sentence: On the interval from −2 to −1, every output of f is negative, so that whole stretch of the graph lies below the x-axis.
math:
- f(x) < 0 on (−2, −1)
- 'test point: f(−1.5) = −1, and −1 < 0'
- 'sign of f on (−2, −1): −'
analogy: One scout per stretch of road. His report covers the whole stretch, because the road cannot switch sides without a crossing or a fence.
visual:
  kind: number_line
  params:
    pieces:
    - - null
      - -2
      - false
      - false
    - - -2
      - -1
      - false
      - false
    - - -1
      - 2
      - false
      - false
    - - 2
      - null
      - false
      - false
    notation: false
    marks:
    - - -3
      - +
    - - -2
      - −2
    - - -1.5
      - −
    - - -1
      - −1
    - - 0
      - +
    - - 2
      - "2"
    - - 3
      - +
  caption: 'The sign chart for f(x) = [[x² − x − 2|x² − 4]]: open dots are the split points, and the sign above each interval comes from its one test point.'
```

## Strategy

```quarry-strategy
title: 'Sketching a rational function: Friendly Hikers Visit Hills In The Summer'
steps:
- 'Factor: factor top and bottom, and write the domain from the original bottom.'
- 'Holes: cancel shared factors. Each canceled factor (x − a) with no copy of it left in the bottom gives an open circle at x = a, with its height from the simplified formula.'
- 'Vertical asymptotes: the zeros of the simplified bottom. Draw them dashed.'
- 'Horizontal or slant asymptote: compare degrees, or divide when the top''s degree is one more. Draw it dashed.'
- 'Intercepts: f(0) for the y-intercept when 0 is in the domain; for the x-intercepts, zeros of the simplified top where the original bottom is not 0.'
- 'Test points: one input inside each interval between split points. Plot each one.'
- 'Sketch: one smooth branch at a time, obeying every dashed line, then check with numbers.'
flow:
- ask: Do the top and bottom share a factor?
  "yes": Cancel it. If no copy of it is left in the bottom, mark a hole at the x that makes that factor zero, and get its height from the simplified formula.
  "no": There are no holes. Go on.
- ask: Does the simplified bottom still have a zero?
  "yes": Each zero is a vertical asymptote. Draw a dashed vertical line there.
  "no": There is no vertical asymptote. The graph is one unbroken curve, apart from any hole.
- ask: Is the top's degree less than the bottom's degree?
  "yes": The horizontal asymptote is y = 0.
  "no": Go on.
- ask: Are the two degrees equal?
  "yes": The horizontal asymptote is y = (leading coefficient of the top) ÷ (leading coefficient of the bottom).
  "no": Go on.
- ask: Is the top's degree exactly one more than the bottom's?
  "yes": Divide. The quotient, without the remainder, is the slant asymptote.
  "no": 'There is no horizontal or slant asymptote. Divide: the quotient polynomial shows where the ends go.'
- ask: Does the simplified top have a zero?
  "yes": Each zero where the original bottom is not 0 is an x-intercept. Plot it on the x-axis.
  "no": The graph never touches the x-axis.
- ask: Is 0 in the domain?
  "yes": Plot the y-intercept (0, f(0)).
  "no": There is no y-intercept.
- ask: Does every interval between split points have a test point?
  "yes": Draw the branches.
  "no": Pick an input inside the empty interval, plug it in, and plot it first.
```

## Common mistakes

```quarry-counter
- wrong: For f(x) = [[x² − x − 2|x² − 4]], drawing dashed vertical lines at both x = 2 and x = −2 because both make the bottom zero.
  why: 'The factor (x − 2) cancels, so near x = 2 the outputs stay near [[3|4]] and never grow huge: f(2.1) ≈ 0.756. A vertical asymptote needs outputs that grow without bound.'
  right: Cancel first. x = 2 gives a hole at (2, [[3|4]]), and only x = −2 is a vertical asymptote.
- wrong: Believing a graph can never touch its horizontal asymptote, and bending the curve to avoid it.
  why: A horizontal asymptote describes only the far left and far right. For f(x) = [[2x|x² − 4]] the horizontal asymptote is y = 0, yet f(0) = 0, so the graph passes through the line y = 0 at the origin.
  right: 'Only a vertical asymptote can never be crossed. To find where a graph meets its horizontal asymptote, set f(x) equal to the asymptote''s height and solve: [[2x|x² − 4]] = 0 gives x = 0.'
- wrong: Assuming the graph always switches sides at a vertical asymptote, and testing only one side of it.
  why: For f(x) = [[1|(x − 2)²]], f(1) = 1 and f(3) = 1. Both sides are positive and both branches climb beside x = 2, because a squared factor never changes sign.
  right: Put a test point on each side of every vertical asymptote and let each one speak for its own side.
- wrong: Calling x = 2 an x-intercept of f(x) = [[(x − 2)(x + 1)|(x − 2)(x + 2)]] because it makes the top zero.
  why: At x = 2 the bottom is zero too, so f(2) does not exist. A point that does not exist cannot sit on the x-axis.
  right: Take x-intercepts from the top after canceling, keeping only inputs where the original bottom is not 0. Here that leaves only (−1, 0), and x = 2 is a hole.
```

## Tips

- Memory device for the order: Friendly Hikers Visit Hills In The Summer. Factor, Holes, Vertical asymptotes, Horizontal or slant asymptote, Intercepts, Test points, Sketch.
- Draw asymptotes dashed. They are guides for the curve, not part of the graph.
- Choose test points that keep the arithmetic light: a whole number when the interval holds one, and 0 whenever 0 is inside an interval. The y-intercept already counts as the test point for its interval.
- Plug test points into the simplified formula. It gives the same output as the original at every input except the hole, with less arithmetic.
- Count the intervals: the number of intervals is the number of split points plus 1. Three split points mean four intervals and four test points.
- To see whether the curve levels toward the horizontal asymptote from above or from below, look at the sign of f(x) minus the asymptote's height far out: the division's remainder over the bottom gives it. A far input such as x = 100 or x = −100 is a quick check of that sign.
- If a branch still looks uncertain, plot one more point in that interval. An extra point never hurts a sketch.

## Reminders

```quarry-remind
- skill: Factoring a difference of squares
  text: 'a² − b² = (a − b)(a + b), so x² − 4 = (x − 2)(x + 2). Multiply back to check: x² + 2x − 2x − 4 = x² − 4.'
- skill: Factoring a trinomial
  text: For x² − x − 2, find two numbers that multiply to −2 and add to −1. They are −2 and 1, so x² − x − 2 = (x − 2)(x + 1).
- skill: Hole or vertical asymptote
  text: A factor that cancels with no copy of it left in the bottom gives a hole, also called a removable discontinuity. A zero of the bottom that is left after canceling gives a vertical asymptote. In [[(x − 2)(x + 1)|(x − 2)(x + 2)]], x = 2 is a hole and x = −2 is a vertical asymptote.
- skill: Horizontal or slant asymptote from the degrees
  text: 'Top degree less: y = 0. Degrees equal: y = ratio of leading coefficients, so [[2x − 4|x + 1]] has y = 2. Top degree one more: divide, and the quotient is the slant asymptote.'
- skill: Intercepts
  text: 'The y-intercept is f(0), when 0 is in the domain. The x-intercepts are the zeros of the top after canceling where the original bottom is not 0. For [[2x − 4|x + 1]]: f(0) = −4 and 2x − 4 = 0 at x = 2.'
- skill: Signs in a fraction
  text: 'Same signs give a positive, different signs give a negative: [[−2|−1]] = 2 and [[−0.5|0.5]] = −1.'
- skill: Arrow notation
  text: 'The arrow notation ''as x → 3 from the left, f(x) → −∞'' means: as the inputs close in on 3 from smaller numbers, the outputs fall without bound. For [[2|x − 3]], f(2.9) = −20.'
- skill: Interval notation
  text: (−2, −1) means every number between −2 and −1, with both ends left out. −1.5 is in it. −2 is not.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one wall, no x-intercept'
  q: 'Sketch the graph of f(x) = [[2|x − 3]]. In plain words: find the features from the formula, then draw the curve that fits them.'
  steps:
  - do: 'Factor: nothing factors. Set the bottom equal to 0: x − 3 = 0 gives x = 3. The domain is all real numbers except 3.'
    because: 'This finds the one input that would make the bottom zero, so we can throw it out. Plug back: 3 − 3 = 0.'
  - do: Look for a shared factor. There is none, so there is no hole.
    because: A hole needs a factor that cancels from top and bottom.
  - do: The bottom is zero at x = 3 and nothing canceled, so x = 3 is a vertical asymptote. Draw it dashed.
    because: A zero of the bottom after canceling is a vertical asymptote.
  - do: 'Compare degrees: the top is the constant 2 (degree 0) and the bottom has degree 1. The horizontal asymptote is y = 0.'
    because: When the top's degree is less than the bottom's, the outputs shrink toward 0 far out.
  - do: 'Intercepts: the top is 2 and is never zero, so there is no x-intercept. f(0) = [[2|0 − 3]] = −[[2|3]], so the y-intercept is (0, −[[2|3]]).'
    because: A fraction is zero only when its top is zero. The y-intercept is the output at the input 0.
  - do: 'The only split point is 3, so the intervals are (−∞, 3) and (3, ∞). Test: f(2) = [[2|−1]] = −2 and f(4) = [[2|1]] = 2. One more point for shape: f(5) = [[2|2]] = 1.'
    because: 'One test point per interval tells the side of the x-axis: below on the left, above on the right.'
  - do: Draw the left branch below the x-axis through (0, −[[2|3]]) and (2, −2), diving as x approaches 3 from the left and hugging y = 0 at the far left. Draw the right branch above the x-axis through (4, 2) and (5, 1), climbing beside x = 3 and leveling toward y = 0.
    because: Each branch must fit its points and obey both dashed lines.
  a: |-
    Domain: all real numbers except 3.
    No hole and no x-intercept.
    Vertical asymptote: x = 3.
    Horizontal asymptote: y = 0.
    y-intercept: (0, −[[2|3]]).
    Left branch below the x-axis, diving beside x = 3.
    Right branch above the x-axis, climbing beside x = 3.
  check: 'Near the wall: f(2.9) = [[2|−0.1]] = −20 and f(3.1) = [[2|0.1]] = 20, so the left side dives and the right side climbs. Far out: f(103) = [[2|100]] = 0.02, close to 0.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 2
      h: 3
      k: 0
      xr:
      - -3
      - 9
      yr:
      - -6
      - 6
      marks:
      - asymptotes
      points:
      - - 0
        - -0.6667
        - (0, −2/3)
      - - 2
        - -2
        - (2, −2)
      - - 4
        - 2
        - (4, 2)
      - - 5
        - 1
        - (5, 1)
    caption: 'One wall at x = 3 and the level line y = 0: the left branch stays below the x-axis and the right branch stays above it.'
  id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/ladder/rung-1-one-wall-no-x-intercept
- title: 'Rung 2: one of each feature, no hole'
  q: 'Sketch the graph of f(x) = [[2x − 4|x + 1]]. In plain words: find the features from the formula, then draw the curve that fits them.'
  steps:
  - do: 'Factor: the top is 2(x − 2) and the bottom is x + 1. Set the bottom equal to 0: x = −1. The domain is all real numbers except −1.'
    because: 'This finds the input that would make the bottom zero, so we can throw it out. Plug back: −1 + 1 = 0.'
  - do: No factor is shared, so there is no hole. The vertical asymptote is x = −1. Draw it dashed.
    because: Nothing cancels, so the zero of the bottom stays a wall.
  - do: 'Compare degrees: 1 and 1. The leading coefficients are 2 and 1, so the horizontal asymptote is y = [[2|1]] = 2. Draw it dashed.'
    because: Equal degrees give the ratio of the leading coefficients.
  - do: 'Intercepts: 2(x − 2) = 0 gives x = 2, so the x-intercept is (2, 0). f(0) = [[0 − 4|0 + 1]] = −4, so the y-intercept is (0, −4).'
    because: 'Plug back for the x-intercept: f(2) = [[0|3]] = 0.'
  - do: 'Split points: −1 and 2. Intervals: (−∞, −1), (−1, 2), (2, ∞). Test: f(−2) = [[−8|−1]] = 8. f(0) = −4. f(3) = [[2|4]] = [[1|2]]. One more point for shape: f(−4) = [[−12|−3]] = 4.'
    because: 'The signs are positive, negative, positive. Look at the sign chart: one sign sits over each interval.'
  - do: 'Left branch: through (−4, 4) and (−2, 8), climbing as x approaches −1 from the left, leveling toward y = 2 at the far left. Right branch: rising from far below beside x = −1, through (0, −4), (2, 0) and (3, [[1|2]]), leveling toward y = 2.'
    because: Left of the wall the test point is positive, so the curve goes up there. Right of the wall the test point is negative, so the curve comes from below.
  a: |-
    Domain: all real numbers except −1.
    No hole.
    Vertical asymptote: x = −1.
    Horizontal asymptote: y = 2.
    Intercepts: (2, 0) and (0, −4).
    Left branch above y = 2, climbing beside x = −1.
    Right branch rising from far below, through (0, −4) and (2, 0), leveling toward y = 2 from below.
  check: 'Near the wall: f(−1.1) = [[−6.2|−0.1]] = 62 and f(−0.9) = [[−5.8|0.1]] = −58. Far out: f(99) = [[194|100]] = 1.94 and f(−101) = [[−206|−100]] = 2.06, both close to 2, one below and one above, as drawn.'
  visuals:
  - kind: number_line
    params:
      pieces:
      - - null
        - -1
        - false
        - false
      - - -1
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
      notation: false
      marks:
      - - -2
        - +
      - - -1
        - −1
      - - 0
        - −
      - - 2
        - "2"
      - - 3
        - +
    caption: Split points −1 and 2 give three intervals with signs +, −, +.
  - kind: graph
    params:
      fn: recip
      a: -6
      h: -1
      k: 2
      xr:
      - -9
      - 7
      yr:
      - -8
      - 12
      marks:
      - asymptotes
      points:
      - - -4
        - 4
        - (−4, 4)
      - - -2
        - 8
        - (−2, 8)
      - - 0
        - -4
        - (0, −4)
      - - 2
        - 0
        - (2, 0)
      - - 3
        - 0.5
        - (3, 1/2)
    caption: The right branch crosses the x-axis at (2, 0) and then levels under the dashed line y = 2.
  id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/ladder/rung-2-one-of-each-feature-no-hole
- title: 'Rung 3: both sides of the wall go the same way'
  q: 'Sketch the graph of f(x) = [[x² − 4x + 3|x² − 4x + 4]]. In plain words: find the features from the formula, then draw the curve that fits them.'
  steps:
  - do: 'Factor. Top: −1 and −3 multiply to 3 and add to −4, so the top is (x − 1)(x − 3). Bottom: −2 and −2 multiply to 4 and add to −4, so the bottom is (x − 2)². Set the bottom equal to 0: x = 2. The domain is all real numbers except 2.'
    because: 'This finds the one input that would make the bottom zero, so we can throw it out. Plug back: 4 − 8 + 4 = 0.'
  - do: No factor is shared, so there is no hole. The vertical asymptote is x = 2.
    because: The top's factors are (x − 1) and (x − 3). Neither one matches (x − 2).
  - do: 'Compare degrees: 2 and 2, with leading coefficients 1 and 1. The horizontal asymptote is y = 1.'
    because: Equal degrees give the ratio of the leading coefficients.
  - do: 'Intercepts: (x − 1)(x − 3) = 0 gives x = 1 and x = 3, so the x-intercepts are (1, 0) and (3, 0). f(0) = [[3|4]], so the y-intercept is (0, [[3|4]]).'
    because: Zeros of the simplified top where the original bottom is not 0 are x-intercepts. At x = 0 only the constants remain.
  - do: 'Split points: 1, 2 and 3. Intervals: (−∞, 1), (1, 2), (2, 3), (3, ∞). Test with the factored form: f(0) = [[3|4]]. f(1.5) = [[(0.5)(−1.5)|(−0.5)²]] = [[−0.75|0.25]] = −3. f(2.5) = [[(1.5)(−0.5)|(0.5)²]] = [[−0.75|0.25]] = −3. f(4) = [[(3)(1)|(2)²]] = [[3|4]].'
    because: The signs are +, −, −, +. The sign does not change across x = 2, because the squared bottom is positive on both sides.
  - do: 'Left branch: leveling near y = 1 at the far left, through (0, [[3|4]]) and (1, 0), then diving through (1.5, −3) as x approaches 2 from the left. Right branch: coming up from far below beside x = 2, through (2.5, −3), (3, 0) and (4, [[3|4]]), leveling toward y = 1.'
    because: Both test points next to the wall are negative, so both branches dive beside it.
  a: |-
    Domain: all real numbers except 2.
    No hole.
    Vertical asymptote: x = 2, with the graph diving on both sides.
    Horizontal asymptote: y = 1.
    Intercepts: (1, 0), (3, 0) and (0, [[3|4]]).
    Both branches stay below y = 1 and mirror each other across x = 2.
  check: 'Near the wall: f(1.9) = [[(0.9)(−1.1)|0.01]] = −99 and f(2.1) = [[(1.1)(−0.9)|0.01]] = −99, both large and negative. Far out: f(102) = [[101 · 99|100²]] = [[9999|10000]] = 0.9999, close to 1 and below it.'
  visuals:
  - kind: number_line
    params:
      pieces:
      - - null
        - 1
        - false
        - false
      - - 1
        - 2
        - false
        - false
      - - 2
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
      notation: false
      marks:
      - - 0
        - +
      - - 1
        - "1"
      - - 1.5
        - −
      - - 2
        - "2"
      - - 2.5
        - −
      - - 3
        - "3"
      - - 4
        - +
    caption: 'Notice the two minus signs on either side of 2: the sign does not flip at this wall.'
  - kind: graph
    params:
      fn: recip2
      a: -1
      h: 2
      k: 1
      xr:
      - -4
      - 8
      yr:
      - -8
      - 4
      marks:
      - asymptotes
      points:
      - - 0
        - 0.75
        - (0, 3/4)
      - - 1
        - 0
        - (1, 0)
      - - 1.5
        - -3
        - (1.5, −3)
      - - 2.5
        - -3
        - (2.5, −3)
      - - 3
        - 0
        - (3, 0)
      - - 4
        - 0.75
        - (4, 3/4)
    caption: Both branches dive beside x = 2, as the two test points next to the wall confirm.
  id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/ladder/rung-3-both-sides-of-the-wall-go-the-same-way
- title: 'Rung 4: two walls, and a curve that crosses its level line'
  q: 'Sketch the graph of f(x) = [[2x|x² − 4]]. In plain words: find the features from the formula, then draw the curve that fits them.'
  steps:
  - do: 'Factor: the top is 2x and the bottom is (x − 2)(x + 2). Set the bottom equal to 0: x = 2 and x = −2. The domain is all real numbers except −2 and 2.'
    because: 'This finds the two inputs that would make the bottom zero, so we can throw them out. Plug back: 2² − 4 = 0 and (−2)² − 4 = 0.'
  - do: No factor is shared, so there is no hole. The vertical asymptotes are x = −2 and x = 2. Draw both dashed.
    because: Both zeros of the bottom survive, so there are two walls and three branches.
  - do: 'Compare degrees: top degree 1, bottom degree 2. The horizontal asymptote is y = 0.'
    because: When the top's degree is less, the outputs shrink toward 0 far out.
  - do: 'Intercepts: 2x = 0 gives x = 0, so the x-intercept is (0, 0). f(0) = [[0|−4]] = 0, so the y-intercept is the same point.'
    because: The origin is on both axes, so one point serves as both intercepts.
  - do: 'Split points: −2, 0 and 2. Intervals: (−∞, −2), (−2, 0), (0, 2), (2, ∞). Test: f(−3) = [[−6|5]] = −[[6|5]]. f(−1) = [[−2|−3]] = [[2|3]]. f(1) = [[2|−3]] = −[[2|3]]. f(3) = [[6|5]]. Two more points for shape: f(−4) = [[−8|12]] = −[[2|3]] and f(4) = [[8|12]] = [[2|3]].'
    because: 'The signs are −, +, −, +. Look at the sign chart: the sign flips at every split point here.'
  - do: 'Left branch: below the x-axis, hugging y = 0 at the far left, through (−4, −[[2|3]]) and (−3, −[[6|5]]), diving as x approaches −2 from the left. Middle branch: falling from far above beside x = −2, through (−1, [[2|3]]), (0, 0) and (1, −[[2|3]]), diving as x approaches 2 from the left. Right branch: falling from far above beside x = 2, through (3, [[6|5]]) and (4, [[2|3]]), leveling toward y = 0.'
    because: Each branch goes up or down beside a wall according to the test point on that side.
  a: |-
    Domain: all real numbers except −2 and 2.
    No hole.
    Vertical asymptotes: x = −2 and x = 2.
    Horizontal asymptote: y = 0.
    Intercept: (0, 0) only.
    Three branches: below the x-axis left of −2, a falling middle branch through the origin, and above the x-axis right of 2.
    The middle branch crosses the horizontal asymptote y = 0 at the origin.
  check: 'Near the walls, rounded to one decimal: f(−2.1) = [[−4.2|0.41]] ≈ −10.2, f(−1.9) = [[−3.8|−0.39]] ≈ 9.7, f(1.9) = [[3.8|−0.39]] ≈ −9.7, f(2.1) = [[4.2|0.41]] ≈ 10.2. Each matches its branch. Far out: f(100) = [[200|9996]] ≈ 0.02, close to 0.'
  visuals:
  - kind: number_line
    params:
      pieces:
      - - null
        - -2
        - false
        - false
      - - -2
        - 0
        - false
        - false
      - - 0
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
      notation: false
      marks:
      - - -3
        - −
      - - -2
        - −2
      - - -1
        - +
      - - 0
        - "0"
      - - 1
        - −
      - - 2
        - "2"
      - - 3
        - +
    caption: 'Three split points, four intervals, and the signs alternate: −, +, −, +.'
  - kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -6
      - 6
      yr:
      - -4
      - 4
      points:
      - - -4
        - -0.6667
        - (−4, −2/3)
      - - -3
        - -1.2
        - (−3, −6/5)
      - - -1
        - 0.6667
        - (−1, 2/3)
      - - 0
        - 0
        - (0, 0)
      - - 1
        - -0.6667
        - (1, −2/3)
      - - 3
        - 1.2
        - (3, 6/5)
      - - 4
        - 0.6667
        - (4, 2/3)
    caption: 'The plotted points only: the line along the x-axis is the horizontal asymptote y = 0, and your three branches join the dots without crossing x = −2 or x = 2.'
  id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/ladder/rung-4-two-walls-and-a-curve-that-crosses-its-level-line
- title: 'Rung 5: a slant asymptote'
  q: 'Sketch the graph of f(x) = [[x² − 4|x − 1]]. In plain words: find the features from the formula, then draw the curve that fits them.'
  steps:
  - do: 'Factor: the top is (x − 2)(x + 2) and the bottom is x − 1. Set the bottom equal to 0: x = 1. The domain is all real numbers except 1.'
    because: 'This finds the one input that would make the bottom zero, so we can throw it out. Plug back: 1 − 1 = 0.'
  - do: No factor is shared, so there is no hole. The vertical asymptote is x = 1.
    because: Nothing cancels, so the zero of the bottom stays a wall.
  - do: 'Compare degrees: top degree 2, bottom degree 1. The top''s degree is one more, so divide. x² − 4 = (x − 1)(x + 1) − 3, so the quotient is x + 1 and the remainder is −3. The slant asymptote is y = x + 1. Draw it dashed.'
    because: 'Check the division by multiplying back: (x − 1)(x + 1) − 3 = x² − 1 − 3 = x² − 4. Far out, the leftover piece [[−3|x − 1]] shrinks toward 0, so the curve follows the quotient line.'
  - do: 'Intercepts: (x − 2)(x + 2) = 0 gives x = 2 and x = −2, so the x-intercepts are (2, 0) and (−2, 0). f(0) = [[−4|−1]] = 4, so the y-intercept is (0, 4).'
    because: Zeros of the simplified top where the original bottom is not 0 are x-intercepts. A negative divided by a negative is positive.
  - do: 'Split points: −2, 1 and 2. Intervals: (−∞, −2), (−2, 1), (1, 2), (2, ∞). Test: f(−3) = [[5|−4]] = −[[5|4]]. f(0) = 4. f(1.5) = [[2.25 − 4|0.5]] = [[−1.75|0.5]] = −3.5. f(3) = [[5|2]].'
    because: The signs are −, +, −, +. Look at the sign chart.
  - do: 'Left branch: following the line y = x + 1 at the far left, rising through (−3, −[[5|4]]), (−2, 0) and (0, 4), climbing as x approaches 1 from the left. Right branch: rising from far below beside x = 1, through (1.5, −3.5), (2, 0) and (3, [[5|2]]), then following the line y = x + 1.'
    because: The test point 0 is positive, so the curve climbs on the left side of the wall. The test point 1.5 is negative, so the curve comes from below on the right side.
  a: |-
    Domain: all real numbers except 1.
    No hole.
    Vertical asymptote: x = 1.
    Slant asymptote: y = x + 1.
    Intercepts: (−2, 0), (2, 0) and (0, 4).
    Left branch: rising, a little above the slant line far out, climbing beside x = 1.
    Right branch: rising from far below, a little below the slant line far out.
  check: 'Far out, compare the curve with the line. f(11) = [[117|10]] = 11.7 and the line gives 11 + 1 = 12. f(−9) = [[77|−10]] = −7.7 and the line gives −9 + 1 = −8. Both are close. Near the wall: f(0.9) = [[0.81 − 4|−0.1]] = 31.9 and f(1.1) = [[1.21 − 4|0.1]] = −27.9, matching the two branches.'
  visuals:
  - kind: number_line
    params:
      pieces:
      - - null
        - -2
        - false
        - false
      - - -2
        - 1
        - false
        - false
      - - 1
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
      notation: false
      marks:
      - - -3
        - −
      - - -2
        - −2
      - - 0
        - +
      - - 1
        - "1"
      - - 1.5
        - −
      - - 2
        - "2"
      - - 3
        - +
    caption: 'Split points −2, 1 and 2: the middle one is the wall, the outer two are x-intercepts.'
  - kind: graph
    params:
      fn: line
      m: 1
      c: 1
      xr:
      - -6
      - 6
      yr:
      - -8
      - 10
      points:
      - - -3
        - -1.25
        - (−3, −5/4)
      - - -2
        - 0
        - (−2, 0)
      - - 0
        - 4
        - (0, 4)
      - - 1.5
        - -3.5
        - (1.5, −3.5)
      - - 2
        - 0
        - (2, 0)
      - - 3
        - 2.5
        - (3, 5/2)
    caption: 'The line is the slant asymptote y = x + 1 and the dots are the plotted points: the left dots sit above the line, the right dots below it, with the wall x = 1 between them.'
  id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/ladder/rung-5-a-slant-asymptote
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/flash/on-the-map-picture-what-job
  q: On the map picture, what job does a test point do?
  a: 'It is the scout for one stretch of road. Plug it in: a positive output means that stretch is above the x-axis, a negative output means it is below.'
- id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/flash/which-three-kinds-of-places-split
  q: Which three kinds of places split the x-axis into intervals?
  a: |-
    Every x-intercept.
    Every vertical asymptote.
    Every hole.
- id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/flash/why-is-one-test-point-enough
  q: Why is one test point enough for a whole interval?
  a: The function can change sign only where the top or the bottom is zero. Those places are the split points, so between two neighbors the graph stays on one side of the x-axis.
- id: college-algebra/rational-functions/graphing-a-rational-function-from-its-features/flash/a-factor-cancels-from-the-top
  q: A factor cancels from the top and the bottom, and the simplified bottom is not 0 at its zero. What does that zero mark, and how do you find its height?
  a: It marks a hole. Plug that x into the simplified formula to get the height, then draw an open circle there.
```
