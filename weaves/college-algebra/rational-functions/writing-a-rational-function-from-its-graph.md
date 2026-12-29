---
id: "92bd3158-7102-546e-92d0-f46f611ae097"
slug: writing-a-rational-function-from-its-graph
title: Writing a rational function from its graph
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Writing a rational function from its graph

## In plain words

So far you were handed a formula and you drew its graph. This lesson runs the other way: you are handed the graph of a rational function and you write its formula. Think of tasting a soup and writing down the recipe. Each flavor you notice names one ingredient. On a graph, each feature names one piece of the formula. A place where the graph crosses the x-axis puts a piece on the top of the fraction. A vertical asymptote, the dashed wall the graph never touches, puts a piece on the bottom. A hole puts the same piece on both. The last question is how much: one number out in front, and one extra point on the graph tells you what it is.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: -9
  b: 1
  h: -1
  k: 3
  xr:
  - -10
  - 8
  yr:
  - -12
  - 18
  marks:
  - asymptotes
  points:
  - - 2
    - 0
    - (2, 0)
  - - 0
    - -6
    - (0, −6)
caption: 'Notice the crossing at x = 2, the wall at x = −1 and the point (0, −6): they give the top factor, the bottom factor and a = 3 in f(x) = [[3(x − 2)|x + 1]].'
```

![The graph of y = −9/(x + 1) + 3 for x from −10 to 8, with the asymptotes marked.](./assets/diagrams/writing-a-rational-function-from-its-graph-picture-1.svg)

## Why it works

Every earlier fact works in both directions. A zero of the simplified top where the original bottom is not 0 is an x-intercept, so an x-intercept at x = 1 means the top holds the factor (x − 1), the piece that equals 0 when x is 1. A zero of the bottom that survives is a vertical asymptote, so a wall at x = −2 means the bottom holds (x + 2). Multiplying the whole fraction by a number a ≠ 0 moves no crossing and no wall, because a times 0 is still 0. So the crossings and walls cannot tell you a. Once the factors are chosen, one point off the x-axis can, and so can the height of a horizontal asymptote other than 0.

## The rule

The first candidate formula, with the simplest factors, for a graph that crosses the x-axis at x = p and x = q, has vertical asymptotes at x = r and x = s, and has a hole at x = c is f(x) = a · [[(x − p)(x − q)(x − c)|(x − r)(x − s)(x − c)]] with a ≠ 0. With no hole, leave out both (x − c) factors. Find a by plugging in one more point of the graph that is not on the x-axis. If the graph goes the same way on both sides of a vertical asymptote, square that bottom factor, the simplest even power. If the graph touches the x-axis at an intercept and turns back, square that top factor. Check the candidate against the rest of the graph: a graph can call for higher powers or for factors with no real zero, such as x² + 1.

## How to do it

1. Say what the question asks: build the fraction whose graph has exactly the features you see.
2. List the x-intercepts. For a crossing at x = p, write the factor (x − p) on the top, and for a touch that turns back, (x − p)². If there are no x-intercepts, try a top with no x in it, the simplest choice; the rest of the graph can still call for a factor with no real zero, such as x² + 1.
3. List the vertical asymptotes. For a wall at x = r, write the factor (x − r) on the bottom. If the graph goes the same way (both up or both down) on the two sides of the wall, write (x − r)² instead.
4. Look for a hole (an open circle). For a hole at x = c, write (x − c) on both the top and the bottom.
5. Put an unknown number a in front of the fraction.
6. Pick one point on the graph that is not on the x-axis and is not the hole. The y-intercept is usually the most convenient. Plug in its x and its y, then solve for a.
7. Write the finished formula. Check it against a feature you did not use: the horizontal asymptote or a second point.

## Table

```quarry-table
head:
- What you see on the graph
- The simplest thing to write
- Why
rows:
- - Crosses the x-axis at x = p
  - (x − p) on the top
  - The top is 0 there, so the output is 0.
- - Touches the x-axis at x = p and turns back
  - (x − p)² on the top
  - A square is never negative, so the output keeps its sign on both sides.
- - Vertical asymptote at x = r, one side up and one side down
  - (x − r) on the bottom
  - The bottom is 0 there and changes sign as x passes r.
- - Vertical asymptote at x = r, both sides the same way
  - (x − r)² on the bottom
  - A square is never negative, so both sides keep the same sign, as on the graph of [[1|x²]].
- - Hole at x = c
  - (x − c) on the top and on the bottom
  - The factor cancels and leaves a gap at the one input that makes it 0.
- - Horizontal asymptote y = 0
  - A lower degree on the top than on the bottom, or a top that is the constant 0
  - When the bottom has the larger degree, the outputs shrink toward 0. A top that is the constant 0 makes every output 0.
- - Horizontal asymptote y = k with k ≠ 0
  - Equal degrees on top and bottom; with factors like (x − p), a = k
  - With equal degrees the graph levels off at the ratio of leading coefficients, which is a.
- - One more point (x, y) off the x-axis
  - Plug in x and y, solve for a
  - Only one value of a makes the formula true at that point.
```

## Worked example

```quarry-example
title: One crossing, one wall, one point
q: 'The graph shows a rational function. It has a vertical asymptote at x = −2, crosses the x-axis at (1, 0), crosses the y-axis at (0, −1), and levels off at the horizontal asymptote y = 2. Write a formula for it. In plain words: build the fraction whose graph has exactly these features.'
visual:
  kind: graph
  params:
    fn: recip
    a: -6
    b: 1
    h: -2
    k: 2
    xr:
    - -10
    - 6
    yr:
    - -8
    - 12
    marks:
    - asymptotes
    points:
    - - 1
      - 0
      - (1, 0)
    - - 0
      - -1
      - (0, −1)
  caption: Notice the wall at x = −2, the crossing at (1, 0), the point (0, −1) and the level line y = 2.
steps:
- do: 'List what the graph tells you: a wall at x = −2, a crossing at x = 1, the point (0, −1), and a horizontal asymptote at y = 2.'
  because: These four facts are everything the picture gives. The first three build the formula. The fourth is saved for the check.
- do: The x-intercept is at x = 1, so write (x − 1) on the top.
  because: (x − 1) is 0 when x = 1, since 1 − 1 = 0. A top of 0 gives an output of 0, which is a crossing.
- do: The vertical asymptote is at x = −2, so write (x + 2) on the bottom.
  because: x − (−2) = x + 2, and −2 + 2 = 0. A bottom of 0 that does not cancel makes the wall.
- do: 'There is no hole, so no factor is shared. Put a in front: f(x) = a · [[x − 1|x + 2]].'
  because: The crossing and the wall fix the factors. They cannot fix the number in front, so it stays a letter for now.
- do: 'Plug in the point (0, −1): −1 = a · [[0 − 1|0 + 2]] = a · [[−1|2]].'
  because: The point is on the graph, so its input 0 and output −1 must make the formula true. This step finds the one value of a that does it.
- do: 'Multiply both sides by −2: a = 2.'
  because: '[[−1|2]] times −2 is 1, which leaves a alone. On the other side, (−1)(−2) = 2.'
- do: 'Write the formula: f(x) = [[2(x − 1)|x + 2]].'
  because: Every piece is now known. Multiplied out, the top is 2x − 2.
a: f(x) = [[2(x − 1)|x + 2]], which multiplies out to [[2x − 2|x + 2]]
check: 'Use the feature that was held back. The top and the bottom both have degree 1, so the horizontal asymptote is the ratio of leading coefficients: y = [[2|1]] = 2. The graph levels off at y = 2. Plugging back in also works: f(1) = [[2(0)|3]] = 0 and f(0) = [[2(−1)|2]] = −1.'
id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/example
```

## The trap

Stopping after the factors. [[x − 1|x + 2]] has the right crossing and the right wall, but its graph passes through (0, −[[1|2]]) and levels off at y = 1. The graph in the example passes through (0, −1) and levels off at y = 2. Always write a in front and use a point to find it, even when a turns out to be 1.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Flatten the graph onto the x-axis and keep only two kinds of marks. An open circle sits where a wall stands: the function has no output there, so that number goes into a bottom factor. A tick sits where the graph crosses: the output is 0 there, so that number goes into a top factor. For the lesson''s first graph, f(x) = [[3(x − 2)|x + 1]], the open circle at −1 gives (x + 1) on the bottom and the tick at 2 gives (x − 2) on the top.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -1
        - false
        - false
      - - -1
        - null
        - false
        - false
      marks:
      - - 2
        - crossing
    caption: 'The open circle at −1 is the wall and the tick at 2 is the crossing: bottom factor (x + 1), top factor (x − 2).'
- label: As a story
  text: 'A friend describes a house over the phone: a door here, a wall there. You can draw the floor plan from that. You cannot tell how tall the house is until your friend gives you one measurement. Crossings and walls are the floor plan of the graph: they give the simplest factors of the formula. The one extra point, off the x-axis and away from the walls, is the measurement, and it sets a.'
- label: With small numbers
  text: 'Start with [[1|x]], whose wall is at x = 0. You want the wall at x = 5, so make the bottom x − 5: now the bottom is 0 at 5, since 5 − 5 = 0. Suppose the graph passes through (6, 4). The formula [[1|x − 5]] gives [[1|6 − 5]] = 1 at x = 6. That is four times too low, so a = 4. The formula is [[4|x − 5]], and [[4|6 − 5]] = 4.'
- label: Why it must be true
  text: Take any formula with the right factors and multiply it by 5. Where the top was 0, 5 × 0 is still 0, so the crossings stay. Where the bottom was 0, it is still 0, so the walls stay. Many formulas share the same crossings and walls, one for each value of a other than 0. A single point off the x-axis picks out one of them, because at that point different values of a give different heights.
- label: With your hands
  text: 'Slide h. The wall stands at x = h every time, because the bottom x − h is 0 there. Now slide a to any value other than 0. The wall does not move and no crossing appears. Only the height of the curve at each input changes: the curve stretches, and a negative a also flips it over the x-axis. That is the reason a wall alone cannot give you a, and one point can.'
  visual:
    kind: explorer
    name: transformations
    params:
      fn: recip
      a: 2
      b: 1
      h: 3
      k: 0
    caption: Sliding h moves the wall, and sliding a changes the curve without moving the wall.
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of x equals a, times the crossing factors, over the wall factors.'
sentence: A first candidate formula is a number a times one factor for each x-intercept, divided by one factor for each vertical asymptote, with the factor of any hole written on both the top and the bottom. Square a factor where the graph touches the x-axis and turns back, or where it goes the same way on both sides of a vertical asymptote. Then check the candidate against the rest of the graph, which can call for higher powers or for factors with no real zero.
math:
- f(x) = a · [[(x − p)(x − q)|(x − r)(x − s)]]
- 'x-intercept at x = p where the graph crosses: factor (x − p) on the top'
- 'x-intercept at x = p where the graph touches and turns back: factor (x − p)² on the top'
- 'vertical asymptote at x = r, one side up and one side down: factor (x − r) on the bottom'
- 'vertical asymptote at x = r, both sides the same way: factor (x − r)² on the bottom'
- 'hole at x = c: factor (x − c) on the top and on the bottom'
- 'point (x_{0}, y_{0}) on the graph: solve y_{0} = f(x_{0}) for a'
analogy: 'Tasting a soup and writing the recipe: each flavor names an ingredient, and one spoonful tells you how much salt.'
visual:
  kind: note
  params:
    lines:
    - 'crossing at x = p: (x − p) on the top'
    - 'wall at x = r: (x − r) on the bottom'
    - 'hole at x = c: (x − c) on both'
    - a in front
    - one point off the x-axis gives a
  caption: Each feature of the graph becomes one piece of the formula, and the extra point sets a.
```

## Strategy

```quarry-strategy
title: Writing a rational function from its graph
steps:
- 'List every feature the graph shows: x-intercepts, vertical asymptotes, holes, the horizontal asymptote, and at least one other point.'
- 'Turn each x-intercept at x = p into a factor on the top: (x − p) where the graph crosses, (x − p)² where it touches and turns back.'
- Turn each vertical asymptote at x = r into a factor (x − r) on the bottom, squared if both sides of the wall go the same way.
- Turn each hole at x = c into a factor (x − c) on both the top and the bottom.
- Write a in front, plug in a point that is off the x-axis and is not the hole, and solve for a.
- Check the finished formula against a feature you did not use.
flow:
- ask: Does the graph meet the x-axis?
  "yes": For each crossing at x = p, put (x − p) on the top; for each touch that turns back, put (x − p)².
  "no": 'Try the simplest top, with no x in it: only the number a. Check it against the rest of the graph.'
- ask: Is there a vertical asymptote?
  "yes": For each wall at x = r, put (x − r) on the bottom.
  "no": Go on.
- ask: Does the graph go the same way (both up or both down) on the two sides of a wall?
  "yes": 'Square that bottom factor: (x − r)².'
  "no": Leave that factor to the first power, the simplest choice.
- ask: Is there a hole (an open circle)?
  "yes": Put (x − c) on both the top and the bottom. Keep it there in the final answer, or cancel it and write x ≠ c beside the formula.
  "no": Go on.
- ask: Do you have a point that is off the x-axis and is not the hole?
  "yes": Plug in its x and y and solve for a.
  "no": If the top and bottom have the same number of x factors, a is the height of the horizontal asymptote.
- ask: Does the finished formula match every feature and point the graph shows?
  "yes": You are done.
  "no": 'Recheck the signs inside the factors and the arithmetic for a. If those hold, the graph needs other powers or more factors: build a new candidate.'
```

## Common mistakes

```quarry-counter
- wrong: A crossing at x = 1 gives (x + 1) on the top, and a wall at x = −2 gives (x − 2) on the bottom.
  why: (x + 1) is 0 at x = −1, not at 1. (x − 2) is 0 at x = 2, not at −2. The signs inside the factors are backwards.
  right: 'The factor is x minus the number. A crossing at 1 gives (x − 1). A wall at −2 gives x − (−2) = x + 2. Test each one: plugging the number in must give 0.'
- wrong: Using the x-intercept (1, 0) to find a in f(x) = a · [[x − 1|x + 2]].
  why: Plugging in gives 0 = a · [[0|3]], which is 0 = 0. That is true for every a, so it tells you nothing.
  right: 'Use a point off the x-axis, such as the y-intercept (0, −1): −1 = a · [[−1|2]], so a = 2.'
- wrong: 'Putting the wall factor on the top and the crossing factor on the bottom: [[x + 2|x − 1]] for a wall at −2 and a crossing at 1.'
  why: That fraction is 0 at x = −2 and has a bottom of 0 at x = 1. Its crossing and its wall have traded places.
  right: 'Crossings go on the top, walls go on the bottom: [[x − 1|x + 2]], then find a.'
- wrong: Finding a by plugging the x of a hole into the uncanceled formula.
  why: At the hole both the top and the bottom are 0, so the formula reads 0 over 0, which has no value.
  right: Use a different point, or cancel the shared factor first and then plug in the hole to check its height.
- wrong: 'Canceling the shared factor in the final answer: writing [[3(x − 1)|x − 2]] for a graph with a hole at x = −1.'
  why: The canceled formula has an ordinary point at x = −1, so its graph has no hole.
  right: 'Keep the factor on both the top and the bottom: [[3(x − 1)(x + 1)|(x − 2)(x + 1)]].'
```

## Tips

- Memory device: crossings on top, walls below, holes on both, a out front.
- Check every factor by plugging its number in. The factor must come out 0: for a wall at −2, (x + 2) gives −2 + 2 = 0.
- The y-intercept is usually the most convenient point for finding a, because plugging in x = 0 leaves only the numbers inside the factors.
- Compare degrees against the horizontal asymptote, counting each factor like (x − p) once for each power. An asymptote at y = 0 means a lower degree on the top than on the bottom, or a top that is the constant 0. An asymptote at another height means equal degrees, and with factors like (x − p), that height equals a. A slant asymptote means the top's degree is one more than the bottom's.
- Hold one feature back. Build the formula from the crossings, the walls and one point, then test it on the horizontal asymptote or a second point.
- A sketch can fit more than one formula. Start with the simplest candidate, the one with the fewest factors, and raise a power or add a factor with no real zero only when the graph calls for it.

## Reminders

```quarry-remind
- skill: Subtracting a negative
  text: x − (−2) = x + 2. A crossing or a wall at a negative number gives a plus sign inside the factor.
- skill: When a factor is zero
  text: (x − 4) is 0 only at x = 4, because 4 − 4 = 0.
- skill: Reading a point
  text: '(0, −1) means the input is 0 and the output is −1: x = 0 and f(x) = −1.'
- skill: Undoing a multiplication
  text: 'To free a in −3a = 6, divide both sides by −3: a = −2.'
- skill: Signs when multiplying and dividing
  text: 'Two negatives make a positive: (−1)(−2) = 2 and [[−4|−6]] = [[2|3]]. One negative makes a negative: 6 ÷ (−3) = −2.'
- skill: Horizontal asymptote by degrees
  text: 'Same degree on top and bottom: y is the ratio of leading coefficients, so [[2x − 2|x + 2]] levels off at y = [[2|1]] = 2. Larger degree on the bottom: y = 0.'
- skill: Height of a hole
  text: 'Cancel the shared factor first, then plug in: [[3(x − 1)(x + 1)|(x − 2)(x + 1)]] becomes [[3(x − 1)|x − 2]], and at x = −1 that is [[−6|−3]] = 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one wall, no crossing'
  q: 'The graph of a rational function has a vertical asymptote at x = 3 and a horizontal asymptote at y = 0. It never crosses the x-axis. It passes through (4, 2) and (5, 1). Write a formula. In plain words: find the fraction whose graph has this wall and passes through these points.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 2
      b: 1
      h: 3
      k: 0
      xr:
      - -3
      - 9
      yr:
      - -8
      - 8
      marks:
      - asymptotes
      points:
      - - 4
        - 2
        - (4, 2)
      - - 5
        - 1
        - (5, 1)
    caption: Notice the wall at x = 3, no crossing of the x-axis, and the points (4, 2) and (5, 1).
  steps:
  - do: 'Look for x-intercepts. There are none, so try the simplest top, with no x in it: only the number a.'
    because: A factor such as (x − p) on the top would make the output 0 at p, and this graph never reaches height 0. A top that is only a number is the simplest choice that fits.
  - do: 'The wall is at x = 3, so write (x − 3) on the bottom: f(x) = [[a|x − 3]].'
    because: (x − 3) is 0 when x = 3, since 3 − 3 = 0. A bottom of 0 is what makes the wall.
  - do: 'Plug in the point (4, 2): 2 = [[a|4 − 3]] = [[a|1]] = a.'
    because: The point is on the graph, so its input 4 and output 2 must make the formula true. This step finds the one value of a that does it.
  - do: 'Write the formula with a = 2: f(x) = [[2|x − 3]].'
    because: Every unknown is now filled in.
  a: f(x) = [[2|x − 3]]
  check: 'Use the point that was not used. At x = 5: [[2|5 − 3]] = [[2|2]] = 1, and the graph passes through (5, 1). Also the top has degree 0 and the bottom has degree 1, so the horizontal asymptote is y = 0, as the graph shows.'
  id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/ladder/rung-1-one-wall-no-crossing
- title: 'Rung 2: one crossing, one wall, and a negative a'
  q: 'The graph of a rational function has a vertical asymptote at x = 1, crosses the x-axis at (−3, 0), crosses the y-axis at (0, 6), and levels off at the horizontal asymptote y = −2. Write a formula. In plain words: build the fraction with this crossing and this wall that also passes through (0, 6).'
  visual:
    kind: graph
    params:
      fn: recip
      a: -8
      b: 1
      h: 1
      k: -2
      xr:
      - -9
      - 9
      yr:
      - -14
      - 12
      marks:
      - asymptotes
      points:
      - - -3
        - 0
        - (−3, 0)
      - - 0
        - 6
        - (0, 6)
    caption: Notice the wall at x = 1, the crossing at (−3, 0), the point (0, 6) and the level line y = −2.
  steps:
  - do: The x-intercept is at x = −3, so write (x + 3) on the top.
    because: x − (−3) = x + 3, and −3 + 3 = 0, so this factor is 0 at the crossing.
  - do: 'The wall is at x = 1, so write (x − 1) on the bottom: f(x) = a · [[x + 3|x − 1]].'
    because: (x − 1) is 0 when x = 1, since 1 − 1 = 0.
  - do: 'Plug in the point (0, 6): 6 = a · [[0 + 3|0 − 1]] = a · [[3|−1]] = −3a.'
    because: The y-intercept is on the graph and off the x-axis, so it can find a. 3 divided by −1 is −3.
  - do: 'Solve −3a = 6 by dividing both sides by −3: a = −2.'
    because: "6 ÷ (−3) = −2. A positive divided by a negative is negative. A negative a is allowed: it flips the graph over."
  - do: 'Write the formula: f(x) = [[−2(x + 3)|x − 1]].'
    because: Every piece is now known. Multiplied out, the top is −2x − 6.
  a: f(x) = [[−2(x + 3)|x − 1]], which multiplies out to [[−2x − 6|x − 1]]
  check: 'The top and bottom both have degree 1, so the horizontal asymptote is the ratio of leading coefficients: y = [[−2|1]] = −2. The graph levels off at y = −2. Also f(−3) = [[−2(0)|−4]] = 0, the crossing.'
  id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/ladder/rung-2-one-crossing-one-wall-and-a-negative-a
- title: 'Rung 3: both sides of the wall go up'
  q: 'The graph of a rational function has a vertical asymptote at x = 1. On both sides of the wall the graph shoots up. It never crosses the x-axis, its horizontal asymptote is y = 0, and it passes through (2, 3) and (0, 3). Write a formula. In plain words: find the fraction whose graph climbs on both sides of the wall and passes through these points.'
  visual:
    kind: graph
    params:
      fn: recip2
      a: 3
      b: 1
      h: 1
      k: 0
      xr:
      - -5
      - 7
      yr:
      - -2
      - 10
      marks:
      - asymptotes
      points:
      - - 2
        - 3
        - (2, 3)
      - - 0
        - 3
        - (0, 3)
    caption: Notice that the graph goes up on both sides of the wall at x = 1 and sits at height 3 one step to each side.
  steps:
  - do: 'There are no x-intercepts, so try the simplest top: only the number a.'
    because: The graph never reaches height 0, so the top can never be 0.
  - do: 'The wall is at x = 1, so the bottom needs the factor (x − 1). Try the first power: [[a|x − 1]].'
    because: (x − 1) is 0 when x = 1, which makes the wall.
  - do: Test the trial against the two points. At x = 2 the bottom is 2 − 1 = 1. At x = 0 the bottom is 0 − 1 = −1. The bottoms have opposite signs, so the two outputs would have opposite signs. The graph shows both at height 3.
    because: A first power changes sign as x passes the wall, which sends one side up and the other side down. That is not this graph.
  - do: 'Square the factor: f(x) = [[a|(x − 1)²]].'
    because: 'A square is never negative: (1)² = 1 and (−1)² = 1. Both sides of the wall now have the same sign, so both go the same way.'
  - do: 'Plug in the point (2, 3): 3 = [[a|(2 − 1)²]] = [[a|1]] = a. So a = 3.'
    because: The point is on the graph, so it must make the formula true. This finds a.
  - do: 'Write the formula: f(x) = [[3|(x − 1)²]].'
    because: Every piece is now known.
  a: f(x) = [[3|(x − 1)²]]
  check: 'Use the other point. At x = 0: [[3|(0 − 1)²]] = [[3|1]] = 3, and the graph passes through (0, 3). The top has degree 0 and the bottom has degree 2, so the horizontal asymptote is y = 0, as on the graph.'
  id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/ladder/rung-3-both-sides-of-the-wall-go-up
- title: 'Rung 4: a hole in the graph'
  q: 'The graph of a rational function has a vertical asymptote at x = 2, crosses the x-axis at (1, 0), has a hole (an open circle, also called a removable discontinuity) at (−1, 2), and passes through (3, 6). Write a formula. In plain words: build the fraction with this crossing, this wall and this gap that also passes through (3, 6).'
  visual:
    kind: graph
    params:
      fn: recip
      a: 3
      b: 1
      h: 2
      k: 3
      xr:
      - -7
      - 9
      yr:
      - -6
      - 12
      marks:
      - asymptotes
      points:
      - - 1
        - 0
        - (1, 0)
      - - 3
        - 6
        - (3, 6)
      holes:
      - - -1
        - 2
        - hole (−1, 2)
    caption: The open circle at (−1, 2) marks the one point the graph skips.
  steps:
  - do: The x-intercept is at x = 1, so write (x − 1) on the top.
    because: "1 − 1 = 0, so this factor makes the output 0 at the crossing."
  - do: The wall is at x = 2, so write (x − 2) on the bottom.
    because: "2 − 2 = 0, so this factor makes the bottom 0 at the wall."
  - do: The hole is at x = −1, so write (x + 1) on both the top and the bottom.
    because: 'A factor on both top and bottom cancels, here with no copy of it left in the bottom, so it leaves a hole at the input that makes it 0: −1 + 1 = 0.'
  - do: 'Put a in front: f(x) = a · [[(x − 1)(x + 1)|(x − 2)(x + 1)]].'
    because: The features fix the factors but not the number in front.
  - do: 'Plug in the point (3, 6): 6 = a · [[(3 − 1)(3 + 1)|(3 − 2)(3 + 1)]] = a · [[(2)(4)|(1)(4)]] = a · [[8|4]] = 2a.'
    because: Use a point that is not the hole and not on the x-axis. At the hole the uncanceled formula would read 0 over 0, which has no value.
  - do: 'Solve 2a = 6 by dividing both sides by 2: a = 3.'
    because: "6 ÷ 2 = 3."
  - do: 'Write the formula: f(x) = [[3(x − 1)(x + 1)|(x − 2)(x + 1)]]. Keep (x + 1) on both the top and the bottom, or cancel it and write x ≠ −1 beside the formula.'
    because: If you cancel (x + 1) and write nothing more, the formula forgets the hole.
  a: f(x) = [[3(x − 1)(x + 1)|(x − 2)(x + 1)]]
  check: 'Use the height of the hole, which was not used. Cancel (x + 1) to get [[3(x − 1)|x − 2]], then plug in x = −1: [[3(−2)|−3]] = [[−6|−3]] = 2. The hole on the graph is at height 2.'
  id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/ladder/rung-4-a-hole-in-the-graph
- title: 'Rung 5: two walls and two crossings'
  q: 'The graph of a rational function has vertical asymptotes at x = −2 and x = 3, and it goes opposite ways on the two sides of each wall. It crosses the x-axis at (−4, 0) and (1, 0), crosses the y-axis at (0, 2), passes through (−3, −2), and levels off at the horizontal asymptote y = 3. Write a formula. In plain words: build the fraction with both crossings and both walls that also passes through (0, 2).'
  visuals:
  - kind: note
    params:
      lines:
      - 'walls: x = −2 and x = 3'
      - 'crossings: (−4, 0) and (1, 0)'
      - 'y-intercept: (0, 2)'
      - 'another point: (−3, −2)'
      - levels off at y = 3
    caption: 'These are the five facts read off the graph: three build the formula and two are saved for the check.'
  - kind: number_line
    params:
      pieces:
      - - null
        - -2
        - false
        - false
      - - -2
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
      marks:
      - - -4
        - crossing
      - - 1
        - crossing
    caption: The open circles at −2 and 3 are the walls, and the ticks at −4 and 1 are the crossings.
  steps:
  - do: The crossings are at x = −4 and x = 1, so the top is (x + 4)(x − 1).
    because: x − (−4) = x + 4 is 0 at −4, and (x − 1) is 0 at 1. Each crossing needs its own factor.
  - do: The walls are at x = −2 and x = 3, so the bottom is (x + 2)(x − 3).
    because: x − (−2) = x + 2 is 0 at −2, and (x − 3) is 0 at 3. The graph goes opposite ways at each wall, so neither factor is squared.
  - do: 'Put a in front: f(x) = a · [[(x + 4)(x − 1)|(x + 2)(x − 3)]].'
    because: There is no hole, so no factor is shared. The number in front is still unknown.
  - do: 'Plug in the point (0, 2): 2 = a · [[(0 + 4)(0 − 1)|(0 + 2)(0 − 3)]] = a · [[(4)(−1)|(2)(−3)]] = a · [[−4|−6]] = a · [[2|3]].'
    because: A negative divided by a negative is positive, and 4 and 6 both divide by 2, so [[−4|−6]] = [[2|3]].
  - do: 'Solve [[2|3]] · a = 2. Multiply both sides by 3 to get 2a = 6, then divide both sides by 2: a = 3.'
    because: Multiplying by 3 clears the bottom of the fraction. Dividing by 2 leaves a alone.
  - do: 'Write the formula: f(x) = [[3(x + 4)(x − 1)|(x + 2)(x − 3)]].'
    because: Every piece is now known. Multiplied out, the top is 3x² + 9x − 12 and the bottom is x² − x − 6.
  a: f(x) = [[3(x + 4)(x − 1)|(x + 2)(x − 3)]], which multiplies out to [[3x² + 9x − 12|x² − x − 6]]
  check: 'Two features were held back. Horizontal asymptote: the top and bottom both have degree 2 and the leading coefficients are 3 and 1, so y = [[3|1]] = 3, as on the graph. The point (−3, −2): [[3(−3 + 4)(−3 − 1)|(−3 + 2)(−3 − 3)]] = [[3(1)(−4)|(−1)(−6)]] = [[−12|6]] = −2.'
  id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/ladder/rung-5-two-walls-and-two-crossings
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/flash/a-graph-has-a-hole-an
  q: A graph has a hole (an open circle) at x = 5. Where does the factor (x − 5) go in the formula?
  a: On both the top and the bottom of the fraction. A hole puts the same piece in both places.
- id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/flash/the-graph-goes-up-on-both
  q: The graph goes up on both sides of the vertical asymptote at x = 4. How do you write that bottom factor?
  a: 'Squared, as the simplest choice: (x − 4)². When the graph goes the same way on both sides of the wall, the factor needs an even power, and 2 is the smallest.'
- id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/flash/the-crossing-and-the-wall-give
  q: The crossing and the wall give f(x) = a · [[x − 1|x + 2]]. The graph passes through (0, −1). What is a?
  a: |-
    a = 2.
    Plug in x = 0 and y = −1: a · [[−1|2]] = −1, so a = 2.
- id: college-algebra/rational-functions/writing-a-rational-function-from-its-graph/flash/why-can-the-x-intercepts-and-vertical
  q: Why can the x-intercepts and vertical asymptotes not tell you the number a in front?
  a: 'Multiplying the fraction by a ≠ 0 moves no crossing and no wall, because a times 0 is still 0. It is like tasting a soup: the flavors name the ingredients, not how much of each. So they leave a open, and you need one more fact, such as a point off the x-axis.'
```
