---
id: "85718ab8-73dd-59e4-97c3-16196615f122"
slug: the-parabola-and-its-parts
title: The parabola and its parts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions/the-parabola-and-its-parts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.2 Quadratic Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-2-quadratic-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: A quadratic function's graph is a parabola; its vertex is the lowest point (the minimum value) when it opens up and the highest (the maximum value) when it opens down; the axis of symmetry is the vertical line through the vertex.
---

# The parabola and its parts

## In plain words

**The big picture:** You will name the main features of a quadratic graph. Its turning point, the vertex, locates its line of symmetry. This builds on reading points and shifting graphs. Next, vertex form puts those features into a formula.

A tossed ball traces an arch called a **parabola**. Flip the arch and it becomes a cup. Its turning point is the **vertex**. The vertical fold through that point is the **axis of symmetry**. Where the curve meets an axis is an **intercept**. A quadratic function has the form f(x) = ax² + bx + c, where a is not 0. Its graph is a parabola.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 2
  k: -1
  xr:
  - -1
  - 5
  yr:
  - -2
  - 8
  marks:
  - vertex
  hlines:
  - 3
  points:
  - - 2
    - -1
    - (2, −1)
  - - 1
    - 0
    - (1, 0)
  - - 3
    - 0
    - (3, 0)
  - - 0
    - 3
    - (0, 3)
  - - 4
    - 3
    - (4, 3)
caption: Notice that the vertex (2, −1) is the lowest point, and that (0, 3) and (4, 3) sit at the same height, two steps left and two steps right of the fold line x = 2.
```

![The graph of y = (x − 2)² − 1 for x from −1 to 5, with the vertex marked.](./assets/diagrams/the-parabola-and-its-parts-picture-1.svg)

## Why it works

Start with the plainest quadratic function, f(x) = x². Squaring erases the sign: (−3)² and 3² are both 9. So the points three steps left and three steps right of 0 sit at the same height. That is the mirror. A square is never negative, so the lowest height is 0, reached only at x = 0. That is the vertex. The refresher on shifts and stretches showed that sliding, stretching or flipping a graph moves the whole picture as one piece, so the mirror line and the turning point travel with it. Every parabola in this unit is y = x² moved that way.

## The rule

A **quadratic function** is f(x) = ax² + bx + c, where a, b and c are numbers and a ≠ 0. Its graph is a **parabola**. [src:openstax]
**Vertex**: the one turning point. If a > 0 the parabola opens up and the vertex is its lowest point; the y-coordinate of the vertex is the **minimum value**. If a < 0 it opens down and the vertex is its highest point; the y-coordinate of the vertex is the **maximum value**.
**Axis of symmetry**: the vertical line through the vertex. If the vertex is (h, k), the line is x = h. [src:openstax]
y-intercept: the one point of the graph with x = 0. x-intercepts: the points of the graph with y = 0. There are two, one or none.

## How to do it

1. Use the worked example’s graph of f(x) = −x² + 2x + 3. By the opening rule, a = −1 makes it open down; the arms fall on both sides.
2. Use the vertex definition: find the turning point in the picture, (1, 4). Because the graph opens down, its highest output is 4, reached at x = 1.
3. Use the symmetry rule x = h. The vertex has h = 1, so write x = 1 for the vertical line through it.
4. Use the y-intercept definition: x = 0. The picture marks (0, 3), so that is the point where the graph meets the y-axis.
5. Use the x-intercept definition: y = 0. The picture marks (−1, 0) and (3, 0), so both belong in the answer.
6. Check by substitution into the given formula: f(1) = −1 + 2 + 3 = 4, f(0) = 3, f(−1) = −1 − 2 + 3 = 0, and f(3) = −9 + 6 + 3 = 0. The two x-intercepts also average to (−1 + 3) ÷ 2 = 1, as symmetry requires.

## Table

```quarry-table
head:
- Part
- What it is
- How to write it
- On the graph of f(x) = x² − 4x + 3
rows:
- - Opening
  - The direction both arms point
  - 'A word: up or down'
  - Up
- - Vertex
  - The one turning point
  - A point, two numbers
  - (2, −1)
- - Axis of symmetry
  - The vertical fold line through the vertex
  - An equation, x = number
  - x = 2
- - Minimum value or maximum value
  - How low or how high the curve gets
  - One number, the y-coordinate of the vertex
  - Minimum value −1
- - y-intercept
  - Where the curve crosses the y-axis
  - A point (0, number)
  - (0, 3)
- - x-intercepts
  - Where the curve meets the x-axis
  - Points (number, 0)
  - (1, 0) and (3, 0)
```

## Worked example

```quarry-example
title: Reading every part of a parabola from its graph
q: The picture shows the graph of f(x) = −x² + 2x + 3, with five of its points labeled. Read off the direction it opens, the vertex, the axis of symmetry, the maximum value or minimum value, the y-intercept and the x-intercepts.
visual:
  kind: graph
  params:
    fn: square
    a: -1
    h: 1
    k: 4
    xr:
    - -2
    - 4
    yr:
    - -6
    - 5
    marks:
    - vertex
    points:
    - - 1
      - 4
      - (1, 4)
    - - -1
      - 0
      - (−1, 0)
    - - 3
      - 0
      - (3, 0)
    - - 0
      - 3
      - (0, 3)
    - - 2
      - 3
      - (2, 3)
  caption: Notice that the highest point is (1, 4) and that the labeled points to its left and right come in pairs at equal heights.
steps:
- do: Look at the arms. Moving away from the middle in either direction, the curve falls. The parabola opens down.
  because: The number multiplying x² in the rule is −1, which is negative, and a negative number there turns the cup into a hill.
- do: Find the turning point. The curve rises to the point 1 across and 4 up, then falls. The vertex is (1, 4).
  because: On a parabola that opens down, the turn happens at the highest point.
- do: 'Write the axis of symmetry: x = 1.'
  because: The fold line is the vertical line through the vertex, and every point on that line has x-coordinate 1.
- do: 'Read the y-coordinate of the vertex: 4. The maximum value is 4. There is no minimum value.'
  because: No point of the curve is higher than the vertex, so 4 is the largest output. The arms fall forever, so there is no smallest output.
- do: Go to the y-axis. The curve crosses it at height 3. The y-intercept is (0, 3).
  because: Every point on the y-axis has x = 0, so the 0 goes in the first slot.
- do: Go along the x-axis. The curve crosses it at −1 and at 3. The x-intercepts are (−1, 0) and (3, 0).
  because: Every point on the x-axis has y = 0, so the 0 goes in the second slot.
a: |-
  Opens down
  Vertex: (1, 4)
  Axis of symmetry: x = 1
  Maximum value: 4, reached at x = 1
  y-intercept: (0, 3)
  x-intercepts: (−1, 0) and (3, 0)
check: 'Second way, with the rule instead of the picture. f(1) = −(1)² + 2(1) + 3 = −1 + 2 + 3 = 4. f(0) = 0 + 0 + 3 = 3. f(−1) = −(−1)² + 2(−1) + 3 = −1 − 2 + 3 = 0. f(3) = −(3)² + 2(3) + 3 = −9 + 6 + 3 = 0. Every point read from the picture satisfies the rule. Mirror check: halfway between the x-intercepts is (−1 + 3) ÷ 2 = 1, and halfway between (0, 3) and (2, 3) is (0 + 2) ÷ 2 = 1. Both land on the axis x = 1.'
id: college-algebra/quadratic-functions/the-parabola-and-its-parts/example
asks: Name the opening, turning point, fold line, maximum or minimum value and intercepts.
plan: Read the vertex first, then the opening and the axes. Use equal-height points to check symmetry.
```

## The trap

Wrong: a maximum is the point (h, k). Right: the vertex is (h, k); the maximum is the height k.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw the parabola on paper and fold the paper along the vertical line through the turning point. The two arms land on top of each other. The crease is the axis of symmetry, and the point where the curve touches the crease is the vertex. Every other point has a twin on the other arm, at the same height and the same distance from the crease.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 9
      marks:
      - vertex
      hlines:
      - 4
      points:
      - - 0
        - 0
        - (0, 0)
      - - -2
        - 4
        - (−2, 4)
      - - 2
        - 4
        - (2, 4)
    caption: Notice that (−2, 4) and (2, 4) are at the same height and the same distance from the fold line through the vertex.
- label: As a story
  text: 'A ball thrown straight up passes head height twice: once on the way up and once on the way down. If it passes head height 1 second before reaching the top, it passes head height again 1 second after the top. The top of the flight is the vertex. On the graph of height against time, the vertical line at the moment of the top is the axis of symmetry. How high the ball got is the maximum value. If it is thrown up from the ground, the moments it leaves the ground and lands are the x-intercepts.'
- label: With small numbers
  text: 'Look at the table for f(x) = x². Read the output row from left to right: 9, 4, 1, 0, 1, 4, 9. The outputs fall to 0 and then climb back through the same numbers in reverse order. They turn around in the column under 0, so the vertex is the point (0, 0). The two 4s, under −2 and 2, are a mirror pair. So are the two 1s and the two 9s.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - 9
      - 4
      - 1
      - 0
      - 1
      - 4
      - 9
      solve: 4
    caption: Notice that the output 4 appears twice, under −2 and under 2, the same distance on each side of the turning column under 0.
- label: Why it must be true
  text: 'Squaring cannot tell a number from its negative: (−5)² = 25 and 5² = 25. So in y = x², stepping the same distance left or right of 0 always gives the same height. That forces the mirror. And since a square is never below 0, the curve can never dip under its height at x = 0. That forces a single lowest point. Shift the graph, stretch it or flip it, and both facts come along: there is one turning point and one fold line through it.'
- label: As a rule of thumb
  text: Vertex first. Once you know the vertex, most of the other parts are free. Its x-coordinate, with x = in front, is the axis of symmetry. Its y-coordinate is the minimum value if the parabola opens up, or the maximum value if it opens down. Only the intercepts need a separate look, one along each axis.
```

## Ways to say and write it

```quarry-forms
words: 'Say: the vertex is at two, negative one. The axis of symmetry is the line x equals two. The parabola opens up, and its minimum value is negative one.'
sentence: The parabola opens up, its vertex is the point (2, −1), its axis of symmetry is the line x = 2, and its minimum value is −1.
math:
- f(x) = x² − 4x + 3
- 'vertex: (2, −1)'
- 'axis of symmetry: x = 2'
- 'minimum value: f(2) = −1'
- f(x) >= −1 for every x
- 'y-intercept: (0, 3), because f(0) = 3'
- 'x-intercepts: (1, 0) and (3, 0), because f(1) = 0 and f(3) = 0'
analogy: 'A valley between two matching hillsides: the vertex is the bottom of the valley, the axis of symmetry is the line straight up from the bottom, and the minimum value is how low the valley floor is.'
visual:
  kind: graph
  params:
    fn: square
    a: 1
    h: 2
    k: -1
    xr:
    - -1
    - 5
    yr:
    - -2
    - 8
    marks:
    - vertex
    points:
    - - 2
      - -1
      - vertex (2, −1)
    - - 0
      - 3
      - (0, 3)
    - - 1
      - 0
      - (1, 0)
    - - 3
      - 0
      - (3, 0)
  caption: 'Notice the four labeled points: the vertex at the bottom, one crossing of the vertical axis and two crossings of the horizontal axis.'
```

## Going further

```quarry-parts
- title: The vertex
  plain: |-
    What it asks: Find the turning point and its height.

    The vertex is the bottom of a bowl or the top of an arch. Its coordinates give a location; its height gives the maximum or minimum value.
  facts:
  - 'It is a point, so it is written with two numbers: (x, y).'
  - 'Opens up: the vertex is the lowest point, and its y-coordinate is the **minimum value** of the function.'
  - 'Opens down: the vertex is the highest point, and its y-coordinate is the **maximum value** of the function.'
  - The x-coordinate says where the turn happens. The y-coordinate says how low or how high the curve gets.
  - A parabola that opens up has no maximum value, because its arms rise forever. A parabola that opens down has no minimum value.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -1
      k: 2
      xr:
      - -3
      - 1
      yr:
      - -1
      - 7
      marks:
      - vertex
      points:
      - - -1
        - 2
        - (−1, 2)
      - - -2
        - 3
        - (−2, 3)
      - - 0
        - 3
        - (0, 3)
    caption: Notice that the curve comes down to (−1, 2), turns, and goes back up, so (−1, 2) is the vertex.
  example:
    title: Naming the vertex and the minimum value
    q: The picture shows a parabola that opens up. Its lowest point is labeled (−1, 2), and the points (−2, 3) and (0, 3) are also labeled. Name the vertex and the minimum value.
    steps:
    - do: Find the turning point. The curve comes down to (−1, 2) and then goes back up.
      because: The parabola opens up, so the turn happens at the lowest point.
    - do: 'Write the vertex as a point: (−1, 2).'
      because: 'A vertex is a location, so it needs both coordinates: 1 to the left and 2 up.'
    - do: 'Read the y-coordinate of the vertex: 2. The minimum value is 2.'
      because: The minimum value is the smallest output the function ever gives. It is a height, so it is the y-coordinate alone.
    a: |-
      Vertex: (−1, 2)
      Minimum value: 2, reached at x = −1
    check: The labeled neighbors (−2, 3) and (0, 3) are one step to each side of the vertex, and both sit at height 3, which is higher than 2. Nothing on the curve is below height 2.
    id: college-algebra/quadratic-functions/the-parabola-and-its-parts/parts/the-vertex/example
    asks: Find the turning point and its height.
    plan: Find the lowest point of an upward opening or highest point of a downward opening. Read both coordinates as (h, k). Give k alone when asked for the minimum or maximum value.
  counter:
  - wrong: The minimum value is (−1, 2).
    why: (−1, 2) is a point. A minimum value is one number, the smallest output.
    right: The vertex is (−1, 2). The minimum value is 2.
  strategy:
    title: The plan
    steps:
    - Find the lowest point of an upward opening or highest point of a downward opening.
    - Read both coordinates as (h, k).
    - Give k alone when asked for the minimum or maximum value.
  tips:
  - 'Wrong: give two coordinates for a value. Right: a value is the height alone.'
  - 'Trick: the vertex gives both the turning point and the maximum or minimum value.'
- title: The axis of symmetry
  plain: |-
    What it asks: Find the vertical fold line.

    Points at the same height sit equally far from the fold. Their midpoint locates the axis of symmetry.
  facts:
  - 'It is a line, not a number, so it is written as an equation: x = (the x-coordinate of the vertex).'
  - It is vertical, and it passes through the vertex.
  - 'Twins: two points of the parabola at the same height are the same distance from the axis, one on each side.'
  - 'Halfway rule: the axis sits halfway between any pair of twins. Add their x-coordinates and divide by 2.'
  - It is a guide line for your eye. It is not part of the graph of the function.
  visual:
    kind: walk
    params:
      lo: -4
      hi: 8
      start: -3
      moves:
      - 5
      - 5
    caption: Notice that five steps from −3 lands on 2 and five more lands on 7, so 2 is halfway between −3 and 7.
  example:
    title: Finding the axis of symmetry from two twins
    q: A parabola passes through (−3, 5) and (7, 5). Find its axis of symmetry.
    steps:
    - do: Notice that both points have y-coordinate 5.
      because: Two points of a parabola at the same height are mirror twins, so the fold line is halfway between them.
    - do: 'Add the x-coordinates: −3 + 7 = 4.'
      because: Halfway between two numbers is their average, and an average starts with a sum.
    - do: 'Divide by 2: 4 ÷ 2 = 2.'
      because: Averaging two numbers means splitting their sum in half.
    - do: 'Write the line: x = 2.'
      because: A vertical line is named by the x-coordinate that all of its points share.
    a: x = 2
    check: Count steps on the number line. From −3 to 2 is 5 steps. From 2 to 7 is 5 steps. The line x = 2 is the same distance from both points.
    id: college-algebra/quadratic-functions/the-parabola-and-its-parts/parts/the-axis-of-symmetry/example
    asks: Find the vertical fold line.
    plan: Choose two distinct points at the same height. Add their x-values and divide by two to find h. Write the line as x = h.
  tips:
  - 'Wrong: average the heights. Right: average the two x-values.'
  - 'Trick: any equal-height pair gives the same fold line.'
  - The vertex is on this line too. So the vertex of this parabola has x-coordinate 2, and you know that before knowing how high or low the vertex is.
  strategy:
    title: The plan
    steps:
    - Choose two distinct points at the same height.
    - Add their x-values and divide by two to find h.
    - Write the line as x = h.
- title: Which way it opens
  plain: |-
    What it asks: Decide the opening and whether the vertex is a maximum or a minimum.

    An upward opening has a bottom, so it has a minimum. A downward opening has a top, so it has a maximum.
  facts:
  - 'a > 0 (positive): opens up, the vertex is the lowest point, the function has a minimum value.'
  - 'a < 0 (negative): opens down, the vertex is the highest point, the function has a maximum value.'
  - 'Memory device: a positive a draws a smile, a negative a draws a frown.'
  - Only the sign of a decides the direction. The numbers b and c do not change it.
  - When no number is written in front of x², a is 1. When only a minus sign is written, a is −1.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 1
      xr:
      - -2.5
      - 2.5
      yr:
      - -8
      - 8
      compare:
        fn: square
        a: -1
        h: 0
        k: -1
    caption: Notice that the solid curve y = x² + 1 opens up like a smile and the dashed curve y = −x² − 1 opens down like a frown.
  example:
    title: Telling the direction from the rule
    q: Without graphing, which way does the parabola of f(x) = −2x² + 8x + 1 open? Does f have a maximum value or a minimum value?
    steps:
    - do: 'Find a, the number multiplying x²: a = −2.'
      because: The direction depends only on the sign of this one number.
    - do: −2 is negative, so the parabola opens down.
      because: A negative a makes the far-out heights large and negative, so both arms fall.
    - do: A parabola that opens down has a highest point, so f has a maximum value and no minimum value.
      because: The vertex is the top of the hill, and the arms drop forever below it.
    a: |-
      It opens down.
      It has a maximum value, not a minimum value.
    check: Try inputs far from the middle. f(10) = −2(100) + 8(10) + 1 = −200 + 80 + 1 = −119. f(−10) = −2(100) + 8(−10) + 1 = −200 − 80 + 1 = −279. Both far-out points are far below the x-axis, while f(0) = 1 is above it. The arms point down.
    id: college-algebra/quadratic-functions/the-parabola-and-its-parts/parts/which-way-it-opens/example
    asks: Decide the opening and whether the vertex is a maximum or a minimum.
    plan: Find a, the number multiplying x², including its sign. A positive a opens up; a negative a opens down. Name a minimum for an upward opening or a maximum for a downward opening.
  counter:
  - wrong: f(x) = 5 − x² opens up, because the first number, 5, is positive.
    why: a is the number multiplying x², wherever that term is written. Here the x² term is −x², so a = −1.
    right: f(x) = 5 − x² opens down.
  strategy:
    title: The plan
    steps:
    - Find a, the number multiplying x², including its sign.
    - A positive a opens up; a negative a opens down.
    - Name a minimum for an upward opening or a maximum for a downward opening.
  tips:
  - 'Wrong: use the constant term to choose the opening. Right: use the sign on x squared.'
- title: The y-intercept
  plain: |-
    What it asks: Read the point on the vertical axis.

    On the y-axis, the input is zero. The curve crosses it at the height the function gives for that input.
  facts:
  - 'Written as a point: (0, number).'
  - The 0 comes first, because x = 0 everywhere on the y-axis.
  - There is always exactly one.
  - To check a reading, put 0 into the rule. The output f(0) must match the height you read.
  - The y-intercept is usually not the vertex. They are the same point only when the axis of symmetry is the y-axis itself.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: -2
      k: 5
      xr:
      - -5
      - 1
      yr:
      - -5
      - 6
      points:
      - - 0
        - 1
        - (0, 1)
      - - -2
        - 5
        - (−2, 5)
      - - -4
        - 1
        - (−4, 1)
    caption: Notice that the curve crosses the vertical axis at height 1, well away from its vertex (−2, 5).
  example:
    title: Reading a y-intercept
    q: The picture shows the graph of f(x) = −x² − 4x + 1. Where is its y-intercept?
    steps:
    - do: Find the y-axis, the vertical axis.
      because: The y-intercept is on this axis, where every x-coordinate is 0.
    - do: Follow the curve to where it crosses that axis. The crossing is at height 1.
      because: The crossing point belongs to both the curve and the axis.
    - do: 'Write it as a point: (0, 1).'
      because: The x-coordinate is 0 on the y-axis, and the height read from the picture is 1.
    a: (0, 1)
    check: 'Put 0 into the rule: f(0) = −(0)² − 4(0) + 1 = 0 − 0 + 1 = 1. The output 1 matches the height read from the picture. Its twin across the axis x = −2 is (−4, 1), and f(−4) = −(−4)² − 4(−4) + 1 = −16 + 16 + 1 = 1 as well.'
    id: college-algebra/quadratic-functions/the-parabola-and-its-parts/parts/the-y-intercept/example
    asks: Read the point on the vertical axis.
    plan: Locate the vertical axis, where x is zero. Read the height where the curve crosses it. Write the point with zero first.
  strategy:
    title: The plan
    steps:
    - Locate the vertical axis, where x is zero.
    - Read the height where the curve crosses it.
    - Write the point with zero first.
  tips:
  - 'Wrong: put zero second. Right: a y-intercept has zero first.'
  - 'Trick: in general form the constant gives the y-intercept height.'
- title: The x-intercepts
  plain: |-
    What it asks: Read the horizontal intercepts and their midpoint.

    An x-intercept is where the output is zero. A parabola can cross twice, touch once or miss the axis.
  facts:
  - 'Written as points: (number, 0). The 0 comes second, because y = 0 everywhere on the x-axis.'
  - 'Two: the curve crosses the x-axis once on each side of the axis of symmetry.'
  - 'One: the vertex sits exactly on the x-axis.'
  - 'None: the vertex is above the x-axis and the parabola opens up, or the vertex is below the x-axis and the parabola opens down.'
  - When there are two, they are twins, so the axis of symmetry is halfway between them.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -1
      k: -4
      xr:
      - -4
      - 2
      yr:
      - -5
      - 6
      marks:
      - vertex
      points:
      - - -3
        - 0
        - (−3, 0)
      - - 1
        - 0
        - (1, 0)
      - - -1
        - -4
        - (−1, −4)
    caption: Notice that the curve crosses the horizontal axis twice, at −3 and at 1, with the vertex halfway between.
  example:
    title: Reading x-intercepts and using them
    q: The picture shows the graph of f(x) = x² + 2x − 3. Name the x-intercepts, then use them to find the axis of symmetry.
    steps:
    - do: Look along the x-axis. The curve crosses it at −3 and at 1.
      because: x-intercepts are the points of the curve that lie on the x-axis.
    - do: 'Write them as points: (−3, 0) and (1, 0).'
      because: On the x-axis the height is 0, so the 0 goes in the second slot.
    - do: 'Add the two x-coordinates and divide by 2: (−3 + 1) ÷ 2 = −2 ÷ 2 = −1.'
      because: Both points are at height 0, so they are twins, and the fold line is halfway between twins.
    - do: 'Write the axis of symmetry: x = −1.'
      because: A vertical line is named by the x-coordinate all its points share.
    a: |-
      x-intercepts: (−3, 0) and (1, 0)
      Axis of symmetry: x = −1
    check: Put each x into the rule. f(−3) = (−3)² + 2(−3) − 3 = 9 − 6 − 3 = 0. f(1) = 1 + 2 − 3 = 0. Both outputs are 0, so both points are on the x-axis. The lowest point on the picture is (−1, −4), and f(−1) = 1 − 2 − 3 = −4, so the vertex is on the line x = −1.
    id: college-algebra/quadratic-functions/the-parabola-and-its-parts/parts/the-x-intercepts/example
    asks: Read the horizontal intercepts and their midpoint.
    plan: Locate every place the curve meets the horizontal axis. Write each point with zero second. For two intercepts, average their x-values to get the symmetry line.
  strategy:
    title: The plan
    steps:
    - Locate every place the curve meets the horizontal axis.
    - Write each point with zero second.
    - For two intercepts, average their x-values to get the symmetry line.
  tips:
  - 'Wrong: give the midpoint as another intercept. Right: it locates the fold line.'
- title: Read a table
  plain: 'What it asks: Find the fold and vertex from equal outputs.'
  strategy:
    title: The plan
    steps:
    - Find two distinct inputs with equal outputs.
    - Average those inputs to locate the fold.
    - Read the output there, or evaluate the given formula there.
    - Use nearby outputs to decide whether the vertex is a top or bottom.
  tips:
  - 'Wrong: pick the smallest listed output as the vertex without checking the fold. Right: first locate the fold.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 11
      - 6
      - 3
      - 2
      - 3
      - 6
      - 11
      solve: 3
    caption: Notice that the output 3 appears twice, under 2 and under 4, and that the outputs turn around in the column between them.
- title: An exact vertex between grid lines
  plain: 'What it asks: Find the exact vertex when it falls between grid lines.'
  strategy:
    title: The plan
    steps:
    - Read two distinct equal-height points.
    - Average their x-values to find h.
    - Substitute h into the formula to find k.
    - Write the vertex (h, k) and the maximum or minimum value k.
  tips:
  - 'Wrong: round a coordinate to the nearest grid line. Right: use the formula for an exact value.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 0.5
      k: 2.25
      xr:
      - -2
      - 3
      yr:
      - -5
      - 3
      points:
      - - -1
        - 0
        - (−1, 0)
      - - 2
        - 0
        - (2, 0)
      - - 0
        - 2
        - (0, 2)
      - - 1
        - 2
        - (1, 2)
      - - 0.5
        - 2.25
        - vertex
    caption: Notice that the top of the curve lies between x = 0 and x = 1, a little above height 2.
```

## Common mistakes

```quarry-counter
- wrong: The axis of symmetry of the parabola with vertex (2, −1) is 2.
  why: The axis of symmetry is a line, and a line is named by an equation. The bare number 2 is a single spot on a number line, not a line on the graph.
  right: The axis of symmetry is x = 2.
- wrong: A parabola that opens down with vertex (1, 4) has maximum value (1, 4), or maximum value 1.
  why: A maximum value is the largest output, which is one number. The point (1, 4) is where it happens, and 1 is the input that produces it.
  right: The maximum value is 4. It is reached at x = 1.
- wrong: The curve crosses the y-axis at height 3, so the x-intercept is (3, 0).
  why: Crossing the y-axis gives the y-intercept, and every point on the y-axis has x = 0. The point (3, 0) is 3 to the right on the x-axis, a different place.
  right: The y-intercept is (0, 3). The x-intercepts are wherever the curve meets the x-axis, where y = 0.
- wrong: Every parabola has two x-intercepts.
  why: The parabola of f(x) = x² + 1 opens up from its vertex (0, 1). Since x² is never negative, x² + 1 is never below 1, so the curve never comes down to height 0.
  right: A parabola has two, one or no x-intercepts. Look at the picture and count.
- wrong: This parabola opens up, so it has a maximum value, because it keeps going up.
  why: Going up forever means there is no highest point, so there is no largest output.
  right: A parabola that opens up has a minimum value at its vertex and no maximum value.
- wrong: The V-shaped graph of the absolute value function folds onto itself, so it is a parabola.
  why: A fold line alone does not make a parabola. The V has a sharp corner and straight arms, and its rule has no x². A parabola turns smoothly and its arms curve.
  right: Only a function with a rule f(x) = ax² + bx + c, a ≠ 0, is a quadratic function, and only its graph is a parabola in this unit.
- wrong: f(x) = 0x² + 3x + 1 is a quadratic function, because it has an x² term.
  why: With a = 0 the x² term disappears and the rule is 3x + 1, a straight line. A line has no turning point and no fold line of this kind.
  right: A quadratic function needs a ≠ 0.
```

## Tips

- Vertex first: (h, k) gives the fold x = h and the highest or lowest height k.
- An intercept has zero in the coordinate named for the other axis.
- Average two distinct equal-height inputs to locate the fold.

## Reminders

```quarry-remind
- skill: Reading a point
  text: In (x, y) the first number is how far across and the second is how far up or down. (3, −2) is 3 to the right and 2 down.
- skill: Halfway between two numbers
  text: Add them and divide by 2. Halfway between −1 and 3 is (−1 + 3) ÷ 2 = 2 ÷ 2 = 1.
- skill: Adding signed numbers
  text: 'Start at the first number and walk: −3 + 7 means start at −3 and go 7 to the right, landing on 4.'
- skill: Evaluating a function
  text: f(2) means put 2 in place of every x. For f(x) = x² − 4x + 3, f(2) = 4 − 8 + 3 = −1.
- skill: A minus sign in front of a square
  text: 'Square first, then apply the minus: −3² = −9. With parentheses the negative number itself is squared: (−3)² = 9.'
- skill: The equation of a vertical line
  text: Every point on a vertical line has the same x-coordinate, so the line is written x = that number. The line through (2, 0), (2, 1) and (2, 5) is x = 2.
- skill: Adding fractions
  text: 'Make the bottoms match first, then add the tops: [[1|2]] + [[1|4]] = [[2|4]] + [[1|4]] = [[3|4]].'
- skill: What a makes y = x² do
  text: 'From the refresher on shifts and stretches: a positive a keeps the cup upright, and a negative a flips it over. y = −x² is y = x² turned upside down.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the plain parabola y = x²'
  q: The picture shows the graph of f(x) = x². Name the direction it opens, the vertex, the axis of symmetry, the minimum value and every intercept.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 9
      marks:
      - vertex
      points:
      - - 0
        - 0
        - (0, 0)
      - - -2
        - 4
        - (−2, 4)
      - - 2
        - 4
        - (2, 4)
    caption: Notice that the turning point sits at (0, 0), where the two axes cross.
  steps:
  - do: Both arms rise, so the parabola opens up.
    because: The number multiplying x² is 1, which is positive.
  - do: The lowest point is where the two axes cross, the point (0, 0). The vertex is (0, 0).
    because: A square is never negative, and 0² = 0 is the smallest a square can be.
  - do: 'Axis of symmetry: x = 0. This line is the y-axis itself.'
    because: The vertical line through the vertex is the line where every x-coordinate is 0.
  - do: 'Minimum value: 0.'
    because: It is the y-coordinate of the vertex of a parabola that opens up.
  - do: 'y-intercept: (0, 0). x-intercept: (0, 0), the only one.'
    because: 'The vertex sits on both axes at once, so one point does three jobs: vertex, y-intercept and x-intercept.'
  a: |-
    Opens up
    Vertex: (0, 0)
    Axis of symmetry: x = 0
    Minimum value: 0
    y-intercept: (0, 0)
    x-intercept: (0, 0), the only one
  check: (−2)² = 4 and 2² = 4, so (−2, 4) and (2, 4) are twins. Halfway between them is (−2 + 2) ÷ 2 = 0, which matches the axis x = 0.
  id: college-algebra/quadratic-functions/the-parabola-and-its-parts/ladder/rung-1-the-plain-parabola-y-x2
  asks: Read the named parts of the graph.
  plan: Read the vertex and opening, then the symmetry line, highest or lowest height and intercepts.
- title: 'Rung 2: opens up, and one point is two intercepts'
  q: The picture shows the graph of f(x) = x² + 4x. Name the direction it opens, the vertex, the axis of symmetry, the minimum value, the y-intercept and the x-intercepts.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -2
      k: -4
      xr:
      - -5
      - 1
      yr:
      - -5
      - 6
      marks:
      - vertex
      points:
      - - -2
        - -4
        - (−2, −4)
      - - -4
        - 0
        - (−4, 0)
      - - 0
        - 0
        - (0, 0)
    caption: Notice that the curve passes through (0, 0), a point that lies on both axes.
  steps:
  - do: 'Both arms rise: the parabola opens up.'
    because: No number is written in front of x², so a = 1, which is positive.
  - do: The lowest point is 2 to the left and 4 down. The vertex is (−2, −4).
    because: A parabola that opens up turns at its lowest point.
  - do: 'Axis of symmetry: x = −2. Minimum value: −4.'
    because: The axis takes the x-coordinate of the vertex, and the minimum value takes the y-coordinate.
  - do: The curve crosses the y-axis at (0, 0). That is the y-intercept.
    because: It is the point of the curve with x = 0.
  - do: The curve meets the x-axis at −4 and at 0. The x-intercepts are (−4, 0) and (0, 0).
    because: These are the points of the curve with y = 0. The point (0, 0) is on both axes, so it counts as the y-intercept and as one of the x-intercepts.
  a: |-
    Opens up
    Vertex: (−2, −4)
    Axis of symmetry: x = −2
    Minimum value: −4
    y-intercept: (0, 0)
    x-intercepts: (−4, 0) and (0, 0)
  check: 'With the rule: f(−4) = (−4)² + 4(−4) = 16 − 16 = 0, f(0) = 0 + 0 = 0, and f(−2) = (−2)² + 4(−2) = 4 − 8 = −4. Halfway between the x-intercepts is (−4 + 0) ÷ 2 = −2, which matches the axis x = −2.'
  id: college-algebra/quadratic-functions/the-parabola-and-its-parts/ladder/rung-2-opens-up-and-one-point-is-two-intercepts
  asks: Read the named parts of the graph.
  plan: Read the vertex and opening, then the symmetry line, highest or lowest height and intercepts.
- title: 'Rung 3: opens down, and the vertex sits on the x-axis'
  q: The picture shows the graph of f(x) = −x² + 4x − 4. Name the direction it opens, the vertex, the axis of symmetry, the maximum value, the y-intercept and the x-intercepts.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 2
      k: 0
      xr:
      - -1
      - 5
      yr:
      - -10
      - 2
      marks:
      - vertex
      points:
      - - 2
        - 0
        - (2, 0)
      - - 0
        - -4
        - (0, −4)
      - - 4
        - -4
        - (4, −4)
    caption: Notice that the curve rises to touch the horizontal axis at one point and turns back without crossing it.
  steps:
  - do: 'Both arms fall: the parabola opens down.'
    because: Only a minus sign is written in front of x², so a = −1, which is negative.
  - do: The highest point is (2, 0). That is the vertex.
    because: A parabola that opens down turns at its highest point.
  - do: 'Axis of symmetry: x = 2. Maximum value: 0.'
    because: The axis takes the x-coordinate of the vertex, and the maximum value takes the y-coordinate.
  - do: The curve crosses the y-axis 4 below the x-axis. The y-intercept is (0, −4).
    because: It is the point of the curve with x = 0.
  - do: 'The curve meets the x-axis at one point only, the vertex. There is one x-intercept: (2, 0).'
    because: The vertex is the highest point and its height is 0, so every other point of the curve is below the x-axis.
  a: |-
    Opens down
    Vertex: (2, 0)
    Axis of symmetry: x = 2
    Maximum value: 0
    y-intercept: (0, −4)
    x-intercept: (2, 0), the only one
  check: 'With the rule: f(2) = −(2)² + 4(2) − 4 = −4 + 8 − 4 = 0 and f(0) = −4. One step to each side of the vertex, f(1) = −1 + 4 − 4 = −1 and f(3) = −9 + 12 − 4 = −1, both below the x-axis, so the curve touches the axis once. The twins (0, −4) and (4, −4) check the axis: f(4) = −16 + 16 − 4 = −4, and (0 + 4) ÷ 2 = 2.'
  id: college-algebra/quadratic-functions/the-parabola-and-its-parts/ladder/rung-3-opens-down-and-the-vertex-sits-on-the-x-axis
  asks: Read the named parts of the graph.
  plan: Read the vertex and opening, then the symmetry line, highest or lowest height and intercepts.
- title: 'Rung 4: from a table, with no x-intercepts'
  q: The table lists seven points on the graph of the quadratic function f(x) = x² − 6x + 11. Without drawing the graph, find the axis of symmetry, the vertex, the direction it opens, the minimum value or maximum value, and the y-intercept, and say how many x-intercepts there are.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 11
      - 6
      - 3
      - 2
      - 3
      - 6
      - 11
      solve: 3
    caption: Notice that the output 3 appears twice, under 2 and under 4, and that the outputs turn around in the column between them.
  steps:
  - do: Find a repeated output. The two 3s in the output row sit under the inputs 2 and 4.
    because: Two points at the same height are twins, and the fold line is halfway between twins.
  - do: 'Average their inputs: (2 + 4) ÷ 2 = 3. The axis of symmetry is x = 3.'
    because: Halfway between two numbers is their sum divided by 2.
  - do: Look at the column under 3. The output is 2. The vertex is (3, 2).
    because: The vertex is the point of the parabola on the axis of symmetry.
  - do: 'Read the output row from left to right: 11, 6, 3, 2, 3, 6, 11. The outputs fall to 2 and then rise, so the parabola opens up and the minimum value is 2.'
    because: A turn from falling to rising is the bottom of a cup. This agrees with a = 1, which is positive.
  - do: Look at the column under 0. The output is 11. The y-intercept is (0, 11).
    because: The y-intercept is the point with x = 0.
  - do: There are no x-intercepts.
    because: An x-intercept needs an output of 0. The smallest output is 2 and the arms only go up from there, so no output is ever 0.
  a: |-
    Axis of symmetry: x = 3
    Vertex: (3, 2)
    Opens up
    Minimum value: 2
    y-intercept: (0, 11)
    x-intercepts: none
  check: 'Use the other repeated outputs. The two 6s sit under 1 and 5, and (1 + 5) ÷ 2 = 3. The two 11s sit under 0 and 6, and (0 + 6) ÷ 2 = 3. All three pairs give the same axis. With the rule: f(3) = 9 − 18 + 11 = 2, matching the vertex.'
  id: college-algebra/quadratic-functions/the-parabola-and-its-parts/ladder/rung-4-from-a-table-with-no-x-intercepts
  asks: Read the vertex and intercept count from the table.
  plan: Pair equal outputs to locate the fold. Evaluate there if needed, then use the opening and vertex height.
- title: 'Rung 5: the vertex falls between the grid lines'
  q: The picture shows the graph of f(x) = −x² + x + 2. It crosses the x-axis at −1 and at 2, and it passes through (0, 2) and (1, 2). The top of the curve is not at a grid crossing, so it cannot be read exactly. Find the axis of symmetry, the vertex and the maximum value exactly.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 0.5
      k: 2.25
      xr:
      - -2
      - 3
      yr:
      - -5
      - 3
      points:
      - - -1
        - 0
        - (−1, 0)
      - - 2
        - 0
        - (2, 0)
      - - 0
        - 2
        - (0, 2)
      - - 1
        - 2
        - (1, 2)
      - - 0.5
        - 2.25
        - vertex
    caption: Notice that the top of the curve lies between x = 0 and x = 1, a little above height 2.
  steps:
  - do: 'Pick twins: the x-intercepts (−1, 0) and (2, 0) are both at height 0.'
    because: The fold line is halfway between any two points at the same height.
  - do: 'Average their x-coordinates: (−1 + 2) ÷ 2 = [[1|2]]. The axis of symmetry is x = [[1|2]].'
    because: −1 + 2 = 1, and half of 1 is [[1|2]].
  - do: The vertex is on that line, so its x-coordinate is [[1|2]]. Its height is f([[1|2]]) = −([[1|2]])² + [[1|2]] + 2.
    because: The vertex is the point of the parabola on the axis of symmetry, and the rule gives the height at any x.
  - do: 'Square first: ([[1|2]])² = [[1|4]]. The height is −[[1|4]] + [[1|2]] + 2.'
    because: The minus sign in front of x² is applied after the squaring.
  - do: 'Write everything over 4: −[[1|4]] + [[2|4]] + [[8|4]] = [[9|4]].'
    because: 'Fractions add only when their bottoms match: [[1|2]] = [[2|4]] and 2 = [[8|4]]. Then −1 + 2 + 8 = 9.'
  - do: The vertex is ([[1|2]], [[9|4]]). The parabola opens down, so the maximum value is [[9|4]], which is exactly 2.25.
    because: a = −1 is negative, so the vertex is the highest point and its y-coordinate is the largest output.
  a: |-
    Axis of symmetry: x = [[1|2]]
    Vertex: ([[1|2]], [[9|4]])
    Maximum value: [[9|4]] = 2.25, reached at x = [[1|2]]
  check: Use the second pair of twins. f(0) = 2 and f(1) = −1 + 1 + 2 = 2, so (0, 2) and (1, 2) are at the same height, and (0 + 1) ÷ 2 = [[1|2]], the same axis. In decimals, f(0.5) = −0.25 + 0.5 + 2 = 2.25, which matches [[9|4]] and is a little above the twins' height of 2, as the top of the curve must be.
  id: college-algebra/quadratic-functions/the-parabola-and-its-parts/ladder/rung-5-the-vertex-falls-between-the-grid-lines
  asks: Find the exact vertex when the drawing cannot show it precisely.
  plan: Average the two intercepts to find the fold, then substitute that input into the formula.
```

## Flash cards

```quarry-flash
- id: college-algebra/quadratic-functions/the-parabola-and-its-parts/flash/a-tossed-ball-draws-an-arch
  q: A tossed ball draws an arch, a **parabola** that opens down. Which point of the arch is the **vertex**, and what does its y-coordinate tell you?
  a: |-
    The vertex is the top of the arch, the one point where the ball stops climbing and starts to fall.
    Its y-coordinate is the **maximum value**: how high the ball gets.
- id: college-algebra/quadratic-functions/the-parabola-and-its-parts/flash/a-parabola-opens-down-and-its
  q: A parabola opens down and its vertex is (1, 4). Give the **axis of symmetry** and the **maximum value**.
  a: |-
    Axis of symmetry: x = 1. It is a line, so it is written as an equation using the x-coordinate of the vertex.
    Maximum value: 4. It is one number, the y-coordinate of the vertex.
- id: college-algebra/quadratic-functions/the-parabola-and-its-parts/flash/two-points-on-a-parabola-sit
  q: 'Two points on a parabola sit at the same height: (2, 5) and (8, 5). Where is the axis of symmetry?'
  a: |-
    Add the two x-coordinates and divide by 2: [[2 + 8|2]] = 5.
    The axis of symmetry is x = 5, the fold line halfway between the mirror pair.
- id: college-algebra/quadratic-functions/the-parabola-and-its-parts/flash/in-f-x-ax2-bx
  q: In f(x) = ax² + bx + c, what does the sign of a tell you about the parabola?
  a: |-
    If a > 0, the parabola opens up like a cup. The vertex is the lowest point and its y-coordinate is the **minimum value**.
    If a < 0, the parabola opens down like an arch. The vertex is the highest point and its y-coordinate is the **maximum value**.
```
