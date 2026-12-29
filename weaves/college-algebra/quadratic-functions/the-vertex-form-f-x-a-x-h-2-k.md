---
id: "4431e70c-5ce5-5e91-a3fa-0effc9f976b7"
slug: the-vertex-form-f-x-a-x-h-2-k
title: The vertex form f(x) = a(x - h)^2 + k
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k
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
    claim: The form f(x) = a(x − h)² + k, the standard or vertex form, has its vertex at (h, k).
---

# The vertex form f(x) = a(x - h)^2 + k

## In plain words

**The big picture:** You will read a quadratic graph from vertex form. The formula shows its turning point, opening and width. These are the features you named in the last lesson. Next, you will rewrite other quadratic formulas in this form.

Vertex form is a set of moving instructions for the bowl y = x². In f(x) = a(x − h)² + k, h moves it sideways and k moves it vertically. The sign of a chooses the opening; its size changes the width. The turning point lands at (h, k).

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 2
  k: 3
  xr:
  - -4
  - 6
  yr:
  - -1
  - 10
  compare:
    fn: square
    a: 1
    h: 0
    k: 0
  marks:
  - vertex
  points:
  - - 0
    - 0
    - (0, 0)
  - - 2
    - 3
    - (2, 3)
caption: Notice that f(x) = (x − 2)² + 3 is the dashed y = x² moved 2 right and 3 up, so its vertex is (2, 3), the h and k in the formula.
```

![The graph of y = (x − 2)² + 3 for x from −4 to 6, solid, beside y = x², dashed, with the vertex marked.](./assets/diagrams/the-vertex-form-f-x-a-x-h-2-k-picture-1.svg)

## Why it works

The squared piece (x − h)² is never negative, because any number times itself is 0 or positive. Its smallest value is 0, and that happens only when x = h. When a is positive, a(x − h)² adds 0 or more to k, so no output is below k, and the output is exactly k at x = h. So (h, k) is the lowest point. When a is negative, the same piece takes away 0 or more, so (h, k) is the highest point. The minus in (x − h) is a convention: it makes h the vertex's own x-coordinate.

## The rule

Vertex form: f(x) = a(x − h)² + k, where a ≠ 0. The vertex is (h, k) and the axis of symmetry is x = h. [src:openstax] If a > 0 the parabola opens up and the vertex is its lowest point. If a < 0 it opens down and the vertex is its highest point. If a is larger than 1 or smaller than −1 the parabola is narrower than y = x². If a is between −1 and 1 it is wider.

## How to do it

1. Match f(x) = −2(x + 3)² + 5 to the vertex form rule a(x − h)² + k. Read a = −2 and k = 5 from their positions; keep their signs.
2. Find h by making the squared bracket zero: x + 3 = 0 gives h = −3. The vertex occurs there because the square contributes zero to the output.
3. Apply the vertex and symmetry rules: (h, k) gives (−3, 5), and x = h gives x = −3. These locate the turning point and its vertical symmetry line.
4. Apply the opening and width rules. Since a = −2 is negative, the graph opens down. Since −2 is less than −1, it is narrower than y = x².
5. Use vertex form to find nearby points. At x = −2 and x = −4, the bracket is 1 or −1, so its square is 1. Both outputs are −2(1) + 5 = 3, giving (−2, 3) and (−4, 3).
6. Check by substitution: f(−3) = −2(0)² + 5 = 5 and f(−4) = −2(−1)² + 5 = 3. The points on either side have equal heights below the vertex, as the symmetry and downward opening require.

## Table

```quarry-table
head:
- Letter
- Where it sits
- What it does to y = x²
- In f(x) = −2(x + 3)² + 5
rows:
- - a
  - In front, multiplying the squared bracket
  - 'Positive: opens up. Negative: opens down. Past 1 in size: narrower. Between 0 and 1 in size: wider. Never 0.'
  - 'a = −2: opens down, narrower'
- - h
  - Inside the bracket, after the minus sign
  - 'Slides the vertex sideways to x = h. Positive h: right. Negative h: left.'
  - 'h = −3: 3 to the left'
- - k
  - Outside the bracket, added at the end
  - 'Lifts or lowers the vertex to y = k. Positive k: up. Negative k: down.'
  - 'k = 5: 5 up'
```

## Worked example

```quarry-example
title: Read everything from f(x) = −2(x + 3)² + 5
q: For f(x) = −2(x + 3)² + 5, find the vertex, the axis of symmetry, which way the parabola opens, and whether it is narrower or wider than the plain parabola. Then name two more points on it.
steps:
- do: 'Say what the question asks: the function is already in vertex form. Find its turning point, its fold line, its direction and its width, then two more points for a sketch.'
  because: 'Naming the task tells you which letters you need: h and k for the vertex and the axis of symmetry, a for the direction and the width.'
- do: 'Write the pattern above the function. Pattern: a(x − h)² + k. Function: −2(x + 3)² + 5.'
  because: Lining the two up shows which number plays which part.
- do: Read a = −2.
  because: a is the number multiplying the squared bracket.
- do: 'Find the x that makes the bracket 0: x + 3 = 0 gives x = −3. So h = −3.'
  because: 'This finds the one input where the squared piece is 0, which is where the vertex sits. Plug it back: (−3 + 3)² = 0² = 0. Another way to see it: x + 3 is the same as x − (−3), so matching (x − h) gives h = −3.'
- do: Read k = 5.
  because: k is the number added outside the bracket, with the sign you see.
- do: 'Write the vertex: (h, k) = (−3, 5).'
  because: In vertex form the vertex is always the point (h, k).
- do: 'Write the axis of symmetry: x = −3.'
  because: The axis of symmetry is the vertical line through the vertex, and every point on that line has x = h.
- do: 'Decide the opening: a = −2 is negative, so the parabola opens down and the vertex is its highest point.'
  because: A negative a makes a(x − h)² take away from k everywhere except at x = h.
- do: 'Decide the width: −2 is smaller than −1, so the parabola is narrower than y = x².'
  because: Its size is 2, so the curve falls 2 for every 1 that y = x² rises.
- do: Find a point one step right of the vertex. The input is −2. f(−2) = −2(−2 + 3)² + 5 = −2(1)² + 5 = −2 + 5 = 3. The point is (−2, 3).
  because: Bracket first, then the square, then multiply by −2, then add 5.
- do: Mirror that point across the axis of symmetry x = −3. One step left of −3 is −4, at the same height. The point is (−4, 3).
  because: A parabola is the same on both sides of its axis of symmetry.
a: |-
  Vertex: (−3, 5)
  Axis of symmetry: x = −3
  Opens down, so the vertex is the highest point
  Narrower than y = x²
  Two more points: (−2, 3) and (−4, 3)
check: 'Plug in directly, without using the pattern. f(−3) = −2(−3 + 3)² + 5 = −2(0)² + 5 = 5, which matches k. f(−4) = −2(−4 + 3)² + 5 = −2(−1)² + 5 = −2(1) + 5 = 3, which matches the mirror point without using symmetry. Both neighbors give 3, which is less than 5, so the curve falls away on both sides of (−3, 5): it opens down. As shifts: y = x² has its vertex at (0, 0), and moving 3 left and 5 up lands on (−3, 5).'
visual:
  kind: graph
  params:
    fn: square
    a: -2
    h: -3
    k: 5
    xr:
    - -7
    - 3
    yr:
    - -5
    - 9
    compare:
      fn: square
      a: 1
      h: 0
      k: 0
    marks:
    - vertex
    points:
    - - -3
      - 5
      - (−3, 5)
    - - -2
      - 3
      - (−2, 3)
    - - -4
      - 3
      - (−4, 3)
  caption: Notice that the vertex (−3, 5) is the top of the solid curve, and the points (−2, 3) and (−4, 3) sit at the same height on either side of it.
id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/example
asks: Read the vertex, symmetry, opening and width; find two more points.
plan: Make the bracket zero, read the outside shift, then use a to place a point on each side.
```

## The trap

Wrong: read the sign inside the bracket as h. Right: choose the x that makes the bracket zero.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw y = x² as a dashed curve with its vertex at (0, 0). Now draw f(x) = −(x + 1)² + 4 on top of it. It is the same curve, turned upside down because a = −1, slid 1 to the left because h = −1, and lifted 4 because k = 4. The vertex moved from (0, 0) to (−1, 4). Those two numbers are the h and the k in the formula.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: -1
      k: 4
      xr:
      - -5
      - 4
      yr:
      - -3
      - 7
      compare:
        fn: square
        a: 1
        h: 0
        k: 0
      marks:
      - vertex
      points:
      - - 0
        - 0
        - (0, 0)
      - - -1
        - 4
        - (−1, 4)
    caption: Notice that the solid curve is the dashed y = x² flipped over, with its vertex carried from (0, 0) to (−1, 4).
- label: As a story
  text: Think of y = x² as a bowl resting on a table at the spot (0, 0). The vertex form is a moving order for the bowl. h says how far to slide it sideways. k says how far to lift it. a says whether to turn it upside down (a negative) and whether to squeeze it thinner or spread it wider. a is never 0, since a = 0 flattens the bowl into a straight line. Wherever the bowl ends up, its bottom (or its top, if flipped) is at (h, k). Move the sliders and watch the vertex follow h and k.
  visual:
    kind: explorer
    name: transformations
    params:
      fn: sq
      a: 1
      b: 1
      h: 2
      k: 3
    caption: With x² chosen, b left at 1 and a never 0, slide h, k and a and notice that the vertex lands at (h, k) while the dashed y = x² stays put.
- label: With small numbers
  text: 'Look at the table for f(x) = (x − 2)² + 3. The output row reads 7, 4, 3, 4, 7. The smallest output, 3, sits in the column under the input 2. That column is the vertex (2, 3). The outputs on either side of it match in pairs: the two 4s, then the two 7s. That is the axis of symmetry x = 2 showing up in the numbers. For y = x² the outputs around x = 0 read 4, 1, 0, 1, 4. Here every output is 3 more, and the pattern is centered 2 to the right.'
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
      "y":
      - 7
      - 4
      - 3
      - 4
      - 7
      eval:
      - 2
    caption: Notice that the smallest output, 3, sits under the input 2, and the outputs match in pairs on either side.
- label: Why it must be true
  text: A square is never negative. So (x − h)² is 0 at best, and it is 0 only when x = h. If a is positive, a(x − h)² adds 0 or more to k. The output can never drop below k, and it equals k only at x = h. That makes (h, k) the lowest point. If a is negative, the same piece takes something away from k everywhere except at x = h, so (h, k) is the highest point.
  visual:
    kind: squares
    params: {}
    caption: 'Notice that the curve never dips below the x-axis: a square is never negative, and it is 0 at one input only.'
- label: As a rule of thumb
  text: 'Inside lies, outside tells the truth. The number inside the bracket shows the opposite sign of h: (x + 3) means h = −3, and (x − 3) means h = 3. The number outside the bracket is k with the sign you see: + 5 means k = 5, and − 5 means k = −5. For a: positive is a smile (opens up), negative is a frown (opens down).'
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of x equals a times the quantity x minus h, squared, plus k.'
sentence: A quadratic function is in vertex form when it is written as a number a times the squared bracket (x − h), plus a number k. Its parabola has its vertex at the point (h, k).
math:
- f(x) = a(x − h)² + k, with a ≠ 0
- y = a(x − h)² + k
- 'vertex: (h, k)'
- 'axis of symmetry: x = h'
- 'a > 0: opens up'
- 'a < 0: opens down'
analogy: 'A moving order taped to a bowl: slide it h sideways, lift it k, and let a decide whether to flip it and how thin to make it.'
visual:
  kind: note
  params:
    lines:
    - f(x) = a(x − h)² + k
    - 'vertex: (h, k)'
    - 'axis of symmetry: x = h'
    - 'a > 0: opens up'
    - 'a < 0: opens down'
    - 'inside: opposite sign. outside: same sign.'
  caption: Notice that h and k in the formula are the same two numbers that make the vertex (h, k).
```

## Going further

```quarry-parts
- title: 'h: the sideways slide'
  plain: |-
    What it asks: Find the horizontal shift.

    The squared bracket becomes zero at x = h. This places the turning point h units along the horizontal axis.
  facts:
  - 'Where it sits: inside the bracket, after the minus sign.'
  - 'What it does: moves the vertex to x = h. Positive h slides right. Negative h slides left.'
  - 'How to read it: take the opposite of the sign you see. (x − 4) gives h = 4. (x + 4) gives h = −4.'
  - 'When it is missing: a plain x² means h = 0. No sideways slide.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 4
      k: 0
      xr:
      - -3
      - 8
      yr:
      - -1
      - 9
      compare:
        fn: square
        a: 1
        h: 0
        k: 0
      marks:
      - vertex
      points:
      - - 4
        - 0
        - (4, 0)
    caption: Notice that y = (x − 4)² is the dashed y = x² slid 4 to the right, even though the bracket shows a minus.
  example:
    title: A slide only
    q: Where is the vertex of g(x) = (x − 4)²?
    steps:
    - do: Read a = 1 and k = 0.
      because: No number is written in front of the bracket and nothing is added after it.
    - do: 'Find the x that makes the bracket 0: x − 4 = 0 gives x = 4. So h = 4.'
      because: 'This finds the one input where the squared piece is as small as it can be. Plug it back: (4 − 4)² = 0² = 0.'
    - do: 'Write the vertex: (4, 0).'
      because: The vertex is (h, k) with h = 4 and k = 0.
    a: |-
      Vertex: (4, 0)
      The parabola is y = x² slid 4 to the right.
    check: 'g(4) = (4 − 4)² = 0. One step each side: g(3) = (−1)² = 1 and g(5) = (1)² = 1. Both are above 0 and equal, so (4, 0) is the lowest point.'
    id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/parts/h-the-sideways-slide/example
    asks: Find the horizontal shift.
    plan: Make the squared bracket zero. Read that solution as h. Write the vertex with h first and the outside constant second.
  counter:
  - wrong: (x − 4)² has a minus, so the parabola moves 4 to the left.
    why: The bracket is 0 when x = 4, and 4 is to the right of 0. The vertex goes where the bracket is 0.
    right: (x − 4)² moves the parabola 4 to the right. Its vertex is (4, 0).
  strategy:
    title: The plan
    steps:
    - Make the squared bracket zero.
    - Read that solution as h.
    - Write the vertex with h first and the outside constant second.
  tips:
  - 'Wrong: move in the direction of the sign inside. Right: solve the bracket equals zero.'
- title: 'k: the lift'
  plain: |-
    What it asks: Find the vertical shift.

    Adding k moves every output by the same amount. The vertex moves to height k.
  facts:
  - 'Where it sits: outside the bracket, at the end.'
  - 'What it does: moves the vertex to the height y = k. Positive k lifts. Negative k lowers.'
  - 'How to read it: as written, sign included. + 5 gives k = 5. − 5 gives k = −5.'
  - 'When it is missing: k = 0. The vertex sits on the x-axis.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: -5
      xr:
      - -4
      - 4
      yr:
      - -6
      - 6
      compare:
        fn: square
        a: 1
        h: 0
        k: 0
      marks:
      - vertex
      points:
      - - 0
        - -5
        - (0, −5)
    caption: Notice that y = x² − 5 is the dashed y = x² lowered 5, with nothing moved sideways.
  example:
    title: A lift only
    q: Where is the vertex of g(x) = x² − 5?
    steps:
    - do: Rewrite x² as (x − 0)². So h = 0.
      because: Subtracting 0 changes nothing, and it makes the formula match the pattern (x − h)².
    - do: Read k = −5.
      because: The number outside the square is − 5, and k keeps the sign you see.
    - do: 'Write the vertex: (0, −5).'
      because: The vertex is (h, k).
    a: |-
      Vertex: (0, −5)
      The parabola is y = x² lowered 5.
    check: 'g(0) = 0² − 5 = −5. One step each side: g(1) = 1 − 5 = −4 and g(−1) = 1 − 5 = −4. Both are above −5 and equal, so (0, −5) is the lowest point.'
    id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/parts/k-the-lift/example
    asks: Find the vertical shift.
    plan: Read the number added outside the square. Keep its written sign; this is k. With no horizontal shift, write the vertex as (0, k).
  counter:
  - wrong: x² − 5 has a minus, so flip the sign and put the vertex at (5, 0).
    why: The − 5 is outside the square. It changes the outputs (the heights), not the inputs, and nothing outside the bracket gets its sign flipped.
    right: 'The vertex of x² − 5 is (0, −5): no slide, 5 down.'
  strategy:
    title: The plan
    steps:
    - Read the number added outside the square.
    - Keep its written sign; this is k.
    - With no horizontal shift, write the vertex as (0, k).
  tips:
  - 'Wrong: reverse the outside sign. Right: keep the sign on k.'
- title: 'a: the flip and the stretch'
  plain: |-
    What it asks: Read the opening and width.

    The coefficient a multiplies heights measured from the vertex. Its sign flips the opening. A larger absolute value makes heights change faster, so the curve is narrower.
  facts:
  - 'Where it sits: in front of the bracket, multiplying it.'
  - 'Sign: a > 0 opens up. a < 0 opens down.'
  - 'Size: larger than 1 or smaller than −1 is narrower than y = x². Between −1 and 1 is wider. Exactly 1 or −1 is the same width.'
  - 'When it is missing: a = 1. A lone minus sign in front means a = −1.'
  - a is never 0. With a = 0 the squared piece disappears and no parabola is left.
  visual:
    kind: graph
    params:
      fn: square
      a: -3
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -10
      - 5
      compare:
        fn: square
        a: 1
        h: 0
        k: 0
      marks:
      - vertex
      points:
      - - 0
        - 0
        - (0, 0)
      - - 1
        - -3
        - (1, −3)
      - - -1
        - -3
        - (−1, −3)
    caption: Notice that y = −3x² keeps the vertex at (0, 0) but opens down and falls three times as fast as the dashed y = x² rises.
  example:
    title: A flip and a stretch only
    q: Describe the parabola g(x) = −3x².
    steps:
    - do: Rewrite as −3(x − 0)² + 0. So h = 0 and k = 0, and the vertex is (0, 0).
      because: Nothing is subtracted inside the square and nothing is added outside.
    - do: Read a = −3. It is negative, so the parabola opens down.
      because: A negative a turns every height above the vertex into a drop below it.
    - do: The size of a is 3, which is past 1, so the parabola is narrower than y = x².
      because: Every drop is 3 times as big, so the curve falls away faster and its arms stay closer to the axis of symmetry.
    a: |-
      Vertex: (0, 0)
      Opens down
      Narrower than y = x²
    check: 'g(0) = −3 · 0² = 0. One step each side: g(1) = −3 · 1 = −3 and g(−1) = −3 · 1 = −3. Both are below 0, so (0, 0) is the highest point. One step from the vertex, y = x² changes by 1 and this curve changes by 3, so it is steeper.'
    id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/parts/a-the-flip-and-the-stretch/example
    asks: Read the opening and width.
    plan: Read the coefficient a, including its sign. Positive opens up; negative opens down. An absolute value above one is narrower; between zero and one is wider. If no shifts appear, the vertex is the origin.
  counter:
  - wrong: a = −3 moves the parabola down 3.
    why: a multiplies, it does not add. At the vertex the squared piece is 0, and −3 · 0 = 0, so the vertex does not move at all.
    right: a = −3 flips the parabola to open down and makes it narrower. Only k moves it up or down.
  strategy:
    title: The plan
    steps:
    - Read the coefficient a, including its sign.
    - Positive opens up; negative opens down.
    - An absolute value above one is narrower; between zero and one is wider.
    - If no shifts appear, the vertex is the origin.
  tips:
  - 'Wrong: a larger absolute value means wider. Right: it rises or falls faster, so it is narrower.'
- title: Write a formula from a description
  plain: 'What it asks: Build vertex form from shifts, opening and width.'
  strategy:
    title: The plan
    steps:
    - Put the vertex coordinates into a(x − h)² + k.
    - Choose the sign of a from the opening.
    - Choose its absolute value from the stated width.
    - Check that x = h gives k.
  tips:
  - 'Wrong: use the same sign as h inside the bracket. Right: subtract h.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: 3
      xr:
      - -4
      - 6
      yr:
      - -1
      - 10
      compare:
        fn: square
        a: 1
        h: 0
        k: 0
      marks:
      - vertex
      points:
      - - 0
        - 0
        - (0, 0)
      - - 2
        - 3
        - (2, 3)
    caption: Notice that f(x) = (x − 2)² + 3 is the dashed y = x² moved 2 right and 3 up, so its vertex is (2, 3), the h and k in the formula.
- title: Recover a formula from graph points
  plain: 'What it asks: Find a formula when the vertex and another point are given.'
  strategy:
    title: The plan
    steps:
    - Read the vertex (h, k).
    - Write y = a(x − h)² + k.
    - Substitute a point away from the vertex for x and y.
    - Subtract k, then divide by the squared horizontal distance to find a.
    - Expand the square and collect terms if general form is asked for.
    - Check the second point and the vertex in your formula.
  tips:
  - 'Wrong: divide by the horizontal distance. Right: divide by its square.'
  - 'Trick: a point one unit from the vertex gives a as its height minus k.'
  visual:
    kind: graph
    params:
      fn: square
      a: 0.5
      h: 4
      k: -3
      xr:
      - -1
      - 9
      yr:
      - -11
      - 10
      marks:
      - vertex
      points:
      - - 4
        - -3
        - (4, −3)
      - - 0
        - 5
        - (0, 5)
      - - 8
        - 5
        - (8, 5)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
```

## Common mistakes

```quarry-counter
- wrong: f(x) = (x + 3)² + 5 has its vertex at (3, 5).
  why: 'The bracket is 0 when x = −3, not when x = 3. Test both: f(3) = (6)² + 5 = 41, and f(−3) = (0)² + 5 = 5. The low point is at x = −3.'
  right: The vertex is (−3, 5). Inside the bracket, take the opposite of the sign you see.
- wrong: f(x) = (x − 2)² − 6 has its vertex at (2, 6), because signs get flipped in vertex form.
  why: 'Only the number inside the bracket takes the opposite sign. The number outside is added directly to the output, so it is read as written. Test it: f(2) = (0)² − 6 = −6.'
  right: The vertex is (2, −6).
- wrong: g(x) = (2x − 6)² + 1 has h = 6, so its vertex is (6, 1).
  why: 'The pattern needs a plain x inside the bracket. Here x carries a 2. The bracket is 0 when 2x − 6 = 0, which is x = 3. Test both: g(6) = (6)² + 1 = 37, and g(3) = (0)² + 1 = 1.'
  right: The vertex is (3, 1). Rewritten with a plain x, (2x − 6)² is (2(x − 3))² = 4(x − 3)², so g(x) = 4(x − 3)² + 1 with a = 4.
- wrong: p(x) = x² − 6x + 1 has a 6 and a 1 in it, so its vertex is (6, 1).
  why: 'This function is not in vertex form. There is no squared bracket, so no h or k is in sight. Test it: p(6) = 36 − 36 + 1 = 1, but p(3) = 9 − 18 + 1 = −8, which is lower. So (6, 1) is not the lowest point.'
  right: Read a vertex only from the shape a(x − h)² + k. A function written like p(x) must be rewritten first, which the next lesson teaches.
- wrong: f(x) = 0(x − 2)² + 3 is a parabola with vertex (2, 3).
  why: "0 times anything is 0, so the squared piece disappears and f(x) = 3 for every input. The graph is a flat horizontal line with no turning point."
  right: Vertex form requires a ≠ 0. Without a squared piece there is no parabola and no vertex.
```

## Tips

- Make the bracket zero to find h; keep the written sign of k.
- From the vertex, a step sideways changes the height by a times the squared step.
- The sign of a chooses the opening; its absolute value chooses the width.

## Reminders

```quarry-remind
- skill: Subtracting a negative
  text: 'Subtracting a negative number is adding: x − (−3) = x + 3. So the bracket (x + 3) is (x − h) with h = −3.'
- skill: Squaring a negative
  text: 'A negative times a negative is positive, so a square is never negative: (−1)² = 1 and (−2)² = 4.'
- skill: Order of operations
  text: 'Bracket first, then the square, then multiply, then add. −2(1)² + 5 is −2 · 1 + 5 = 3. The minus sign is not squared: −(3)² = −9.'
- skill: Multiplying by 0 and by 1
  text: "0 times any number is 0, so a · 0² = 0. 1 times any number leaves it alone, so (x − 2)² means 1(x − 2)²."
- skill: Half of a number
  text: 'Multiplying by [[1|2]] cuts a number in half: [[1|2]] · 4 = 2, so −[[1|2]] · 4 = −2.'
- skill: Shifts and stretches
  text: 'From the refresher: y = (x − 2)² is y = x² moved 2 right, y = x² + 3 is y = x² moved 3 up, and y = 2x² is y = x² made narrower.'
- skill: Vertex and axis of symmetry
  text: 'From the last lesson: the vertex is the turning point of a parabola, and the axis of symmetry is the vertical line through it. For a vertex at (2, 3) the axis is x = 2.'
- skill: Function notation
  text: 'f(−3) means the input is −3. Replace every x with −3 and work out the output: for f(x) = x² + 1, f(−3) = 9 + 1 = 10.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: both shifts in plain sight'
  q: Find the vertex of f(x) = (x − 2)² + 3 and say which way the parabola opens.
  steps:
  - do: 'Say what is asked: where is the turning point, and does the curve open up or down?'
    because: You need h and k for the vertex and the sign of a for the opening.
  - do: Read a = 1.
    because: No number is written in front of the bracket, and 1 times anything leaves it unchanged.
  - do: Read h = 2.
    because: 'The bracket (x − 2) already matches (x − h). It is 0 when x = 2: (2 − 2)² = 0.'
  - do: Read k = 3.
    because: The number added outside the bracket is + 3.
  - do: Write the vertex (2, 3). Since a = 1 is positive, the parabola opens up.
    because: The vertex is (h, k), and a positive a opens up.
  a: |-
    Vertex: (2, 3)
    Opens up
    Same width as y = x²
  check: 'f(2) = (2 − 2)² + 3 = 0 + 3 = 3. One step each side: f(1) = (−1)² + 3 = 4 and f(3) = (1)² + 3 = 4. Both are above 3, so (2, 3) is the lowest point and the parabola opens up.'
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-1-both-shifts-in-plain-sight
  asks: Read the requested features from vertex form.
  plan: Make the squared bracket zero for h. Read k and a, then use their values for the vertex, opening and width.
- title: 'rung 2: a plus inside, a minus outside'
  q: Find the vertex and the axis of symmetry of f(x) = (x + 4)² − 1.
  steps:
  - do: 'Say what is asked: find the turning point and the vertical fold line through it.'
    because: Both come from h and k.
  - do: 'Find the x that makes the bracket 0: x + 4 = 0 gives x = −4. So h = −4.'
    because: 'This finds the input where the squared piece is 0. Plug it back: (−4 + 4)² = 0² = 0. The plus inside means h is negative.'
  - do: Read k = −1.
    because: Outside the bracket the sign is read as written, and it shows − 1.
  - do: Write the vertex (−4, −1) and the axis of symmetry x = −4.
    because: The vertex is (h, k) and the axis of symmetry is x = h.
  a: |-
    Vertex: (−4, −1)
    Axis of symmetry: x = −4
    Opens up, because a = 1
  check: 'f(−4) = (−4 + 4)² − 1 = 0 − 1 = −1. One step each side: f(−3) = (1)² − 1 = 0 and f(−5) = (−1)² − 1 = 0. Both are above −1 and equal, so (−4, −1) is the lowest point.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -4
      k: -1
      xr:
      - -8
      - 1
      yr:
      - -3
      - 8
      marks:
      - vertex
      points:
      - - -4
        - -1
        - (−4, −1)
      - - -5
        - 0
        - (−5, 0)
      - - -3
        - 0
        - (−3, 0)
    caption: Notice that the vertex sits 4 to the left and 1 down, the opposite of the + 4 inside and the same as the − 1 outside.
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-2-a-plus-inside-a-minus-outside
  asks: Read the requested features from vertex form.
  plan: Make the squared bracket zero for h. Read k and a, then use their values for the vertex, opening and width.
- title: 'rung 3: a lone minus sign in front'
  q: Find the vertex of f(x) = −(x − 1)² + 6 and say which way the parabola opens.
  steps:
  - do: 'Say what is asked: where is the turning point, and is it the top or the bottom of the curve?'
    because: The sign of a decides top or bottom.
  - do: Read a = −1.
    because: A lone minus sign in front of the bracket means the bracket is multiplied by −1.
  - do: Read h = 1 and k = 6.
    because: The bracket (x − 1) is 0 when x = 1, and + 6 is added outside.
  - do: Write the vertex (1, 6). Since a is negative, the parabola opens down.
    because: A negative a turns the bowl upside down, so the vertex is the highest point.
  a: |-
    Vertex: (1, 6)
    Opens down
    Same width as y = x²
  check: 'f(1) = −(0)² + 6 = 6. One step each side: f(0) = −(−1)² + 6 = −1 + 6 = 5 and f(2) = −(1)² + 6 = −1 + 6 = 5. Both are below 6, so (1, 6) is the highest point.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 1
      k: 6
      xr:
      - -3
      - 5
      yr:
      - -3
      - 8
      marks:
      - vertex
      points:
      - - 1
        - 6
        - (1, 6)
      - - 0
        - 5
        - (0, 5)
      - - 2
        - 5
        - (2, 5)
    caption: Notice that the vertex (1, 6) is the top of the curve, because a is negative.
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-3-a-lone-minus-sign-in-front
  asks: Read the requested features from vertex form.
  plan: Make the squared bracket zero for h. Read k and a, then use their values for the vertex, opening and width.
- title: 'rung 4: no bracket to be seen'
  q: Find the vertex of f(x) = 3x² − 7, and say whether the parabola is narrower or wider than the plain parabola.
  steps:
  - do: 'Say what is asked: find the turning point, then compare the width with the plain parabola.'
    because: The vertex needs h and k. The width needs the size of a.
  - do: Rewrite x² as (x − 0)², so f(x) = 3(x − 0)² − 7. Read h = 0.
    because: Subtracting 0 changes nothing, and it shows there is no sideways slide.
  - do: Read a = 3 and k = −7.
    because: "3 multiplies the square, and − 7 is outside it."
  - do: Write the vertex (0, −7). Since a = 3 is positive and larger than 1, the parabola opens up and is narrower than y = x².
    because: Every height above the vertex is tripled, so the curve climbs faster.
  a: |-
    Vertex: (0, −7)
    Opens up
    Narrower than y = x²
  check: 'f(0) = 3 · 0² − 7 = −7. One step each side: f(1) = 3 · 1 − 7 = −4 and f(−1) = 3 · 1 − 7 = −4. Both are above −7, so (0, −7) is the lowest point. One step from the vertex the curve rises 3, where y = x² rises 1, so it is steeper.'
  visual:
    kind: graph
    params:
      fn: square
      a: 3
      h: 0
      k: -7
      xr:
      - -3
      - 3
      yr:
      - -9
      - 6
      compare:
        fn: square
        a: 1
        h: 0
        k: -7
      marks:
      - vertex
      points:
      - - 0
        - -7
        - (0, −7)
      - - 1
        - -4
        - (1, −4)
      - - -1
        - -4
        - (−1, −4)
    caption: Notice that the solid curve with a = 3 climbs faster than the dashed curve with a = 1 from the same vertex, so it looks narrower.
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-4-no-bracket-to-be-seen
  asks: Read the requested features from vertex form.
  plan: Make the squared bracket zero for h. Read k and a, then use their values for the vertex, opening and width.
- title: 'rung 5: a fraction in front and nothing added'
  q: 'Describe the parabola f(x) = −[[1|2]](x + 6)²: its vertex, its opening and its width.'
  steps:
  - do: 'Say what is asked: where is the turning point, which way does the curve open, and is it thinner or wider than y = x²?'
    because: That is one question for h and k, one for the sign of a, and one for the size of a.
  - do: Read a = −[[1|2]].
    because: It is the number multiplying the squared bracket.
  - do: 'Find the x that makes the bracket 0: x + 6 = 0 gives x = −6. So h = −6.'
    because: 'Plug it back: (−6 + 6)² = 0² = 0. The plus inside means h is negative.'
  - do: Read k = 0.
    because: Nothing is added after the bracket, and adding nothing is adding 0.
  - do: Write the vertex (−6, 0). a is negative, so the parabola opens down. a is between −1 and 1, so it is wider than y = x².
    because: Every drop is cut in half, so the curve falls away more slowly.
  a: |-
    Vertex: (−6, 0)
    Opens down
    Wider than y = x²
  check: 'f(−6) = −[[1|2]](0)² = 0. Two steps each side: f(−4) = −[[1|2]](2)² = −[[1|2]] · 4 = −2 and f(−8) = −[[1|2]](−2)² = −[[1|2]] · 4 = −2. Both are below 0 and equal, so (−6, 0) is the highest point.'
  visual:
    kind: graph
    params:
      fn: square
      a: -0.5
      h: -6
      k: 0
      xr:
      - -11
      - -1
      yr:
      - -9
      - 2
      compare:
        fn: square
        a: -1
        h: -6
        k: 0
      marks:
      - vertex
      points:
      - - -6
        - 0
        - (−6, 0)
      - - -4
        - -2
        - (−4, −2)
      - - -8
        - -2
        - (−8, −2)
    caption: Notice that the solid curve with a = −[[1|2]] spreads wider than the dashed curve with a = −1 from the same vertex.
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-5-a-fraction-in-front-and-nothing-added
  asks: Read the requested features from vertex form.
  plan: Make the squared bracket zero for h. Read k and a, then use their values for the vertex, opening and width.
- title: 'rung 6: the pieces written in a different order'
  q: Find the vertex of f(x) = 5 − 2(x − 7)² and say which way the parabola opens.
  steps:
  - do: 'Say what is asked: where is the turning point, and is it the top or the bottom?'
    because: The formula is out of order, so the first job is to find which number is a and which is k.
  - do: 'Rewrite with the squared piece first: f(x) = −2(x − 7)² + 5.'
    because: Adding in a different order does not change a sum, and the minus sign travels with the 2 it stands in front of.
  - do: Read a = −2, h = 7 and k = 5.
    because: −2 multiplies the bracket, the bracket (x − 7) is 0 when x = 7, and 5 stands alone outside.
  - do: Write the vertex (7, 5). Since a is negative, the parabola opens down.
    because: The vertex is (h, k), and a negative a opens down.
  a: |-
    Vertex: (7, 5)
    Opens down
    Narrower than y = x²
  check: 'Use the original order. f(7) = 5 − 2(0)² = 5. One step each side: f(8) = 5 − 2(1)² = 3 and f(6) = 5 − 2(−1)² = 3. Both are below 5, so (7, 5) is the highest point.'
  visual:
    kind: graph
    params:
      fn: square
      a: -2
      h: 7
      k: 5
      xr:
      - 3
      - 11
      yr:
      - -5
      - 7
      marks:
      - vertex
      points:
      - - 7
        - 5
        - (7, 5)
      - - 6
        - 3
        - (6, 3)
      - - 8
        - 3
        - (8, 3)
    caption: Notice that the 5 written first in the formula is the height of the vertex, not the number in front of the bracket.
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-6-the-pieces-written-in-a-different-order
  asks: Read the requested features from vertex form.
  plan: Make the squared bracket zero for h. Read k and a, then use their values for the vertex, opening and width.
- title: 'rung 7: backwards, from a description to the formula'
  q: A parabola has its vertex at (3, −4), opens down, and has the same width as y = 2x². Write its function in vertex form.
  steps:
  - do: 'Say what is asked: you are told the turning point, the direction and the width. Find a, h and k and put them into a(x − h)² + k.'
    because: The vertex form is built from exactly these three numbers.
  - do: From the vertex (3, −4), read h = 3 and k = −4.
    because: The vertex is (h, k).
  - do: Decide a. The same width as y = 2x² means the size of a is 2. Opening down means a is negative. So a = −2.
    because: The size of a sets the width and the sign of a sets the direction.
  - do: 'Fill in the pattern: f(x) = −2(x − 3)² + (−4), which is f(x) = −2(x − 3)² − 4.'
    because: Adding −4 is the same as subtracting 4. Inside the bracket, h = 3 appears as x − 3.
  a: f(x) = −2(x − 3)² − 4
  check: 'f(3) = −2(0)² − 4 = −4, so the point (3, −4) is on the curve. One step each side: f(4) = −2(1)² − 4 = −6 and f(2) = −2(−1)² − 4 = −6. Both are below −4, so the curve opens down, and one step from the vertex it changes by 2, the same size as y = 2x².'
  visual:
    kind: graph
    params:
      fn: square
      a: -2
      h: 3
      k: -4
      xr:
      - -1
      - 7
      yr:
      - -14
      - 1
      marks:
      - vertex
      points:
      - - 3
        - -4
        - (3, −4)
      - - 4
        - -6
        - (4, −6)
      - - 2
        - -6
        - (2, −6)
    caption: Notice that the formula built from the description puts the top of the curve at (3, −4).
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-7-backwards-from-a-description-to-the-formula
  asks: Write vertex form from a vertex, an opening and a width.
  plan: Put h and k into vertex form. Choose the sign and size of a from the description.
- title: 'rung 8: backwards, with a to be found'
  q: A parabola has its vertex at (−1, 2) and passes through the point (1, 14). Write its function in vertex form.
  steps:
  - do: 'Say what is asked: you know the turning point and one other point on the curve. Find a, h and k.'
    because: The vertex gives h and k at once. The other point is what pins down a.
  - do: From the vertex, h = −1 and k = 2. Write f(x) = a(x − (−1))² + 2, which is f(x) = a(x + 1)² + 2.
    because: Subtracting −1 is the same as adding 1.
  - do: 'Use the point (1, 14): the input 1 must give the output 14. So 14 = a(1 + 1)² + 2.'
    because: Every point on the graph makes the formula true.
  - do: 'Work out the bracket: (1 + 1)² = 2² = 4. The equation is 14 = 4a + 2.'
    because: Bracket first, then the square.
  - do: 'Subtract 2 from both sides: 12 = 4a.'
    because: This undoes the + 2 and keeps both sides equal.
  - do: 'Divide both sides by 4: a = 3.'
    because: 'This undoes the multiplying by 4. Plug it back: 4 · 3 + 2 = 14.'
  - do: 'Write the function: f(x) = 3(x + 1)² + 2.'
    because: 'All three numbers are now known: a = 3, h = −1, k = 2.'
  a: |-
    f(x) = 3(x + 1)² + 2
    It opens up and is narrower than y = x².
  check: f(−1) = 3(0)² + 2 = 2, so the vertex (−1, 2) is on the curve. f(1) = 3(2)² + 2 = 12 + 2 = 14, so (1, 14) is on it too. The mirror point two steps left of the axis of symmetry x = −1 is x = −3, and f(−3) = 3(−2)² + 2 = 12 + 2 = 14, the same height, as symmetry requires.
  visual:
    kind: graph
    params:
      fn: square
      a: 3
      h: -1
      k: 2
      xr:
      - -5
      - 3
      yr:
      - -1
      - 16
      marks:
      - vertex
      points:
      - - -1
        - 2
        - (−1, 2)
      - - 1
        - 14
        - (1, 14)
      - - -3
        - 14
        - (−3, 14)
    caption: Notice that (1, 14) and its mirror point (−3, 14) sit at the same height, two steps on either side of the vertex.
  id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/rung-8-backwards-with-a-to-be-found
  asks: Build a quadratic formula from the vertex and another point.
  plan: Put the vertex into a(x − h)² + k. Substitute the other point to find a; expand if general form is requested.
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/graph-to-general-1
  title: 'Worked example: build a formula from graph points'
  q: Use the graph to find a formula in general form, ax² + bx + c. Read the vertex and one other marked point first. The two coordinates of a point are its input and output.
  steps:
  - do: Read the turning point (4, −3). Write f(x) = a(x − 4)² − 3.
    because: The vertex fixes h and k. Like a bowl with a known bottom, its width is the part left to find.
  - do: 'Use the point (0, 5): 5 = a(0 − 4)² − 3. Since (0 − 4)² = 16, this is 5 = 16a − 3.'
    because: A point on the curve must give its own height when its input goes into the formula.
  - do: 'Add 3 to both sides: 8 = 16a. Divide both sides by 16: a = [[1|2]].'
    because: Undo the − 3 first, then undo the multiplying by 16. A positive a means the curve opens up, as the picture shows.
  - do: f(x) = [[1|2]](x − 4)² − 3.
    because: Put the scale into vertex form. Its sign also checks the opening in the picture.
  - do: (x − 4)² = x² − 8x + 16. Multiply by [[1|2]], then subtract 3.
    because: Multiply the bracket by itself. The two cross products make the middle term.
  - do: f(x) = [[1|2]]x² − 4x + 5.
    because: Half of x² − 8x + 16 is [[1|2]]x² − 4x + 8, and 8 − 3 = 5.
  a: f(x) = [[1|2]]x² − 4x + 5
  check: 'Vertex form gives f(4) = [[1|2]](0)² − 3 = −3, and the point gives [[1|2]] × 16 − 3 = 5. The general form gives the same values: f(4) = 8 − 16 + 5 = −3 and f(0) = 5.'
  hints:
  - Read h and k at the turning point. Substitute the other point to solve for a before expanding.
  visual:
    kind: graph
    params:
      fn: square
      a: 0.5
      h: 4
      k: -3
      xr:
      - -1
      - 9
      yr:
      - -11
      - 10
      marks:
      - vertex
      points:
      - - 4
        - -3
        - (4, −3)
      - - 0
        - 5
        - (0, 5)
      - - 8
        - 5
        - (8, 5)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
  asks: Build a quadratic formula from the vertex and another point.
  plan: Put the vertex into a(x − h)² + k. Substitute the other point to find a; expand if general form is requested.
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/graph-to-general-2
  title: 'Practice 1: build a formula from graph points'
  q: Use the graph to find a formula in general form, ax² + bx + c. Read the vertex and one other marked point first. The two coordinates of a point are its input and output.
  steps:
  - do: Read the turning point (−3, 6), so h = −3 and k = 6. Write f(x) = a(x − (−3))² + 6, which is f(x) = a(x + 3)² + 6.
    because: The vertex fixes h and k. Like a bowl with a known bottom, its width is the part left to find.
  - do: 'Use the point (1, −2): −2 = a(1 + 3)² + 6. Since (1 + 3)² = 16, this is −2 = 16a + 6.'
    because: A point on the curve must give its own height when its input goes into the formula.
  - do: 'Subtract 6 from both sides: −8 = 16a. Divide both sides by 16: a = −[[1|2]].'
    because: Undo the + 6 first, then undo the multiplying by 16. A negative a means the curve opens down, as the picture shows.
  - do: f(x) = −[[1|2]](x + 3)² + 6.
    because: Put the scale into vertex form. Its sign also checks the opening in the picture.
  - do: (x + 3)² = x² + 6x + 9. Multiply by −[[1|2]], then add 6.
    because: Multiply the bracket by itself. The two cross products make the middle term.
  - do: f(x) = −[[1|2]]x² − 3x + [[3|2]].
    because: −[[1|2]] times x² + 6x + 9 is −[[1|2]]x² − 3x − [[9|2]], and −[[9|2]] + 6 = [[3|2]].
  a: f(x) = −[[1|2]]x² − 3x + [[3|2]]
  check: 'Vertex form gives f(−3) = 6, and the point gives −[[1|2]] × 16 + 6 = −2. The general form gives the same value: f(1) = −[[1|2]] − 3 + [[3|2]] = −2.'
  hints:
  - Read h and k at the turning point. Substitute the other point to solve for a before expanding.
  visual:
    kind: graph
    params:
      fn: square
      a: -0.5
      h: -3
      k: 6
      xr:
      - -8
      - 2
      yr:
      - -8
      - 16
      marks:
      - vertex
      points:
      - - -3
        - 6
        - (−3, 6)
      - - 1
        - -2
        - (1, −2)
      - - -7
        - -2
        - (−7, −2)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
  asks: Build a quadratic formula from the vertex and another point.
  plan: Put the vertex into a(x − h)² + k. Substitute the other point to find a; expand if general form is requested.
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/ladder/graph-to-general-3
  title: 'Practice 2: build a formula from graph points'
  q: Use the graph to find a formula in general form, ax² + bx + c. Read the vertex and one other marked point first. The two coordinates of a point are its input and output.
  steps:
  - do: Read the turning point (2, −5). Write f(x) = a(x − 2)² − 5.
    because: The vertex fixes h and k. Like a bowl with a known bottom, its width is the part left to find.
  - do: 'Use the point (−2, 7): 7 = a(−2 − 2)² − 5. Since (−2 − 2)² = (−4)² = 16, this is 7 = 16a − 5.'
    because: A point on the curve must give its own height when its input goes into the formula.
  - do: 'Add 5 to both sides: 12 = 16a. Divide both sides by 16: a = [[12|16]] = [[3|4]].'
    because: Undo the − 5 first, then undo the multiplying by 16, and reduce the fraction. A positive a means the curve opens up.
  - do: f(x) = [[3|4]](x − 2)² − 5.
    because: Put the scale into vertex form. Its sign also checks the opening in the picture.
  - do: (x − 2)² = x² − 4x + 4. Multiply by [[3|4]], then subtract 5.
    because: Multiply the bracket by itself. The two cross products make the middle term.
  - do: f(x) = [[3|4]]x² − 3x − 2.
    because: '[[3|4]] times x² − 4x + 4 is [[3|4]]x² − 3x + 3, and 3 − 5 = −2.'
  a: f(x) = [[3|4]]x² − 3x − 2
  check: 'Vertex form gives f(2) = −5, and the point gives [[3|4]] × 16 − 5 = 7. The general form gives the same value: f(−2) = 3 + 6 − 2 = 7.'
  hints:
  - Read h and k at the turning point. Substitute the other point to solve for a before expanding.
  visual:
    kind: graph
    params:
      fn: square
      a: 0.75
      h: 2
      k: -5
      xr:
      - -3
      - 7
      yr:
      - -13
      - 10
      marks:
      - vertex
      points:
      - - 2
        - -5
        - (2, −5)
      - - -2
        - 7
        - (−2, 7)
      - - 6
        - 7
        - (6, 7)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
  asks: Build a quadratic formula from the vertex and another point.
  plan: Put the vertex into a(x − h)² + k. Substitute the other point to find a; expand if general form is requested.
```

## Flash cards

```quarry-flash
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/flash/what-is-the-vertex-of-f-x
  q: What is the vertex of f(x) = 3(x − 2)² + 7, and what is its axis of symmetry?
  a: |-
    The vertex is (2, 7).
    The axis of symmetry is x = 2.
    Reason: x = 2 makes the bracket 0, so h = 2. The number outside the bracket is + 7, so k = 7. Think of the bowl slid 2 to the right and lifted 7.
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/flash/for-f-x-x-5-2
  q: For f(x) = −(x + 5)² − 1, what are a, h and k, and which way does the parabola open?
  a: |-
    a = −1, because a lone minus sign means −1.
    h = −5, because x = −5 makes the bracket 0.
    k = −1, read as written.
    The vertex is (−5, −1). Since a is negative, the bowl is turned upside down: it opens down and the vertex is the highest point.
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/flash/when-a-is-positive-why-is
  q: When a is positive, why is (h, k) the lowest point of f(x) = a(x − h)² + k?
  a: |-
    The squared piece (x − h)² is never negative. Its smallest value is 0, and that happens only at x = h.
    So a(x − h)² adds 0 or more to k. No output can be below k, and the output is exactly k at x = h. That is the bottom of the bowl.
- id: college-algebra/quadratic-functions/the-vertex-form-f-x-a-x-h-2-k/flash/is-f-x-1-2-x-1-2
  q: Is f(x) = [[1|2]](x − 1)² + 4 narrower or wider than the plain parabola, and how can you check its vertex?
  a: |-
    Wider, because a = [[1|2]] is between −1 and 1.
    The vertex is (1, 4).
    Check: put x = 1 in. The bracket becomes 0, so the output is 4. Then try x = 0 and x = 2. Both give [[1|2]] · 1 + 4 = [[9|2]], which match each other and sit above 4.
```
