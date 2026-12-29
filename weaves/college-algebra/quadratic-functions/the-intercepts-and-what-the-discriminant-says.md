---
id: "0824275c-4ce8-5617-b707-9fbd9c154b84"
slug: the-intercepts-and-what-the-discriminant-says
title: The intercepts and what the discriminant says
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The intercepts and what the discriminant says

## In plain words

**The big picture:** You will find where a quadratic graph meets each axis. The discriminant tells how many times the graph meets the x-axis before you solve. This adds intercepts to the vertex and limits used earlier. Together, these features prepare you to sketch and check a whole parabola.

Imagine the x-axis as a waterline. A parabola may cross it twice, touch it once or miss it. Those meeting points are the **x-intercepts**. Set the output to zero to find them. For the **y-intercept**, set the input to zero. The **discriminant**, b² − 4ac, counts the real crossings before you solve.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 1
  k: -4
  xr:
  - -3
  - 5
  yr:
  - -5
  - 8
  points:
  - - -1
    - 0
    - x-intercept (−1, 0)
  - - 3
    - 0
    - x-intercept (3, 0)
  - - 0
    - -3
    - y-intercept (0, −3)
caption: On the graph of f(x) = x² − 2x − 3, the two points on the x-axis have y = 0 and the one point on the y-axis has x = 0.
```

![The graph of y = (x − 1)² − 4 for x from −3 to 5.](./assets/diagrams/the-intercepts-and-what-the-discriminant-says-picture-1.svg)

## Why it works

Every point on the y-axis has x = 0, so plug in 0: f(0) = a·0² + b·0 + c = c. Every point on the x-axis has y = 0, so the x-intercepts come from solving ax² + bx + c = 0. The quadratic formula does that, and its only two-way choice is ± √{b² − 4ac}. A positive number under the root gives something real to add and to subtract: two answers. Zero adds and subtracts nothing: one answer. A negative number has no real square root: no answers, so the graph never reaches the x-axis.

## The rule

For f(x) = ax² + bx + c with a ≠ 0:
y-intercept: (0, c), because f(0) = c.
x-intercepts: the real solutions of ax² + bx + c = 0, which are x = [[−b ± √{b² − 4ac}|2a]], each written as a point (x, 0).
The discriminant D = b² − 4ac counts them: D > 0 gives two x-intercepts, D = 0 gives one (the vertex, sitting on the x-axis), D < 0 gives none.

## How to do it

1. Match f(x) = x² − 2x − 8 to ax² + bx + c. Read a = 1, b = −2 and c = −8, keeping the signs because the discriminant and formula use those signed numbers.
2. Apply the y-intercept rule by setting x = 0: f(0) = −8. Write (0, −8), because every point on the y-axis has input zero.
3. Use D = b² − 4ac: D = (−2)² − 4(1)(−8) = 4 + 32 = 36. The discriminant rule predicts two x-intercepts because D > 0. If D were 0, the graph would touch the x-axis once, at the vertex. If D were negative, it would miss the x-axis, and the formula would give two complex roots using i.
4. Use the x-intercept rule by setting the output to zero: x² − 2x − 8 = 0. Apply the quadratic formula: x = [[−(−2) ± √{36}|2(1)]] = [[2 ± 6|2]].
5. Work both signs in the formula: (2 + 6) ÷ 2 = 4 and (2 − 6) ÷ 2 = −2. Write the intercepts as (4, 0) and (−2, 0), since points on the x-axis have output zero.
6. Check by substitution: f(4) = 16 − 8 − 8 = 0, f(−2) = 4 + 4 − 8 = 0, and f(0) = −8. These verify every intercept, and the two distinct x-intercepts match the positive discriminant.

## Table

```quarry-table
head:
- b² − 4ac
- What the ± does
- x-intercepts
- Vertex, if it opens up
- Vertex, if it opens down
- Sample
rows:
- - Positive
  - 'Adds and subtracts a real root: two answers'
  - Two
  - Below the x-axis
  - Above the x-axis
  - 'x² − 4x + 3: 16 − 12 = 4'
- - Zero
  - 'Adds and subtracts 0: one answer'
  - One
  - On the x-axis
  - On the x-axis
  - 'x² − 6x + 9: 36 − 36 = 0'
- - Negative
  - 'No real square root: no answers'
  - None
  - Above the x-axis
  - Below the x-axis
  - 'x² + 2x + 5: 4 − 20 = −16'
```

## Worked example

```quarry-example
title: All three intercepts of one parabola
q: Find every intercept of f(x) = x² − 2x − 8.
steps:
- do: 'Name the coefficients: a = 1, b = −2, c = −8.'
  because: The function is already in general form ax² + bx + c. The sign in front of each number belongs to that number.
- do: 'y-intercept: f(0) = 0² − 2(0) − 8 = −8. The point is (0, −8).'
  because: Every point on the y-axis has x = 0. Plugging in 0 wipes out both x terms and leaves c.
- do: 'Discriminant: b² − 4ac = (−2)² − 4(1)(−8) = 4 + 32 = 36.'
  because: (−2)² = 4, and −4 times 1 times −8 is +32, since a negative times a negative is positive.
- do: 'Read the sign: 36 is positive, so expect two x-intercepts.'
  because: A positive number under the square root gives two different answers from the ± sign.
- do: 'Set the output equal to 0: x² − 2x − 8 = 0.'
  because: This finds the inputs whose output is 0, which are the places where the graph sits on the x-axis.
- do: 'Use the quadratic formula: x = [[−(−2) ± √{36}|2(1)]] = [[2 ± 6|2]].'
  because: −b is −(−2) = 2, the number under the root is the 36 already found, and √{36} = 6.
- do: 'Split the ±: x = [[2 + 6|2]] = [[8|2]] = 4, and x = [[2 − 6|2]] = [[−4|2]] = −2.'
  because: ± means work it twice, once adding and once subtracting.
- do: 'Plug both back in: f(4) = 16 − 8 − 8 = 0 and f(−2) = 4 + 4 − 8 = 0.'
  because: An x-intercept must give an output of 0. Both inputs do.
- do: 'Write the points: (−2, 0) and (4, 0).'
  because: An intercept is a point on the graph, so it needs both coordinates. On the x-axis the y-coordinate is 0.
a: |-
  y-intercept: (0, −8)
  x-intercepts: (−2, 0) and (4, 0)
  Discriminant: 36, positive, which matches the two x-intercepts
check: 'A second way, by factoring: x² − 2x − 8 = (x − 4)(x + 2), because −4 × 2 = −8 and −4 + 2 = −2. The brackets are zero at x = 4 and x = −2, the same two answers. Symmetry agrees: the axis of symmetry is x = [[−b|2a]] = [[2|2]] = 1, and the point halfway between −2 and 4 is [[−2 + 4|2]] = 1.'
visual:
  kind: graph
  params:
    fn: square
    a: 1
    h: 1
    k: -9
    xr:
    - -4
    - 6
    yr:
    - -10
    - 10
    marks:
    - vertex
    points:
    - - -2
      - 0
      - (−2, 0)
    - - 4
      - 0
      - (4, 0)
    - - 0
      - -8
      - (0, −8)
  caption: The two x-intercepts sit 3 units left and 3 units right of the axis of symmetry x = 1, and the y-intercept sits at the height c = −8.
id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/example
asks: Locate every point where the parabola meets an axis.
plan: Set x to zero for the y-intercept. Use the discriminant, then solve for real zeros and check both points.
```

## The trap

Wrong: square a negative coefficient without parentheses. Right: b² squares the whole signed value; compute −4ac separately.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Start with y = x², whose vertex rests on the x-axis at (0, 0). It touches the axis at that one point, and its discriminant is 0² − 4(1)(0) = 0. Slide the whole curve down 4 to get y = x² − 4. Now the vertex is under the axis and the two arms cut through it at x = −2 and x = 2. The discriminant is 0² − 4(1)(−4) = 16, positive. Slide it up 4 instead to get y = x² + 4. The curve floats above the axis and never touches it. The discriminant is 0² − 4(1)(4) = −16, negative.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: -4
      xr:
      - -4
      - 4
      yr:
      - -5
      - 10
      compare:
        fn: square
        a: 1
        h: 0
        k: 4
      points:
      - - -2
        - 0
        - (−2, 0)
      - - 2
        - 0
        - (2, 0)
    caption: The solid parabola dips below the x-axis and crosses it twice, while the dashed one sits above the axis and never touches it.
- label: As a story
  text: 'Stand below a shelf, toss a ball straight up beside it, let it drop back to the floor, and ask: when is the ball exactly at shelf height? If the toss peaks above the shelf, the ball passes shelf height twice, once rising and once falling. If the toss peaks exactly at shelf height, it is there once. If the toss falls short, it is never there. The graph of the ball''s height against time is a parabola that opens down. Subtract the shelf''s height from the height rule, so the shelf plays the part of the x-axis, and the discriminant of that new quadratic tells you which kind of toss you have: positive for two passes, zero for one, negative for none.'
- label: With small numbers
  text: x² = 4 has two answers, 2 and −2. x² = 0 has one answer, 0. x² = −4 has no real answer, because no real number times itself is negative. Every quadratic equation turns into one of these three once you complete the square. For example, x² − 2x − 8 = 0 becomes (x − 1)² = 9, so x − 1 is 3 or −3, and x is 4 or −2. The number on the right side always has the same sign as the discriminant. That is the whole reason the sign of b² − 4ac decides the count.
  visual:
    kind: squares
    params: {}
    caption: The graph of y = x² never goes below the x-axis, so a square can equal a positive number in two ways, zero in one way and a negative number in no way.
- label: Why it must be true
  text: 'Plug the vertex''s x-value, [[−b|2a]], into ax² + bx + c and the output is k = c − [[b²|4a]] = [[−(b² − 4ac)|4a]]. So the height of the vertex is the discriminant with its sign changed, divided by 4a. Take a parabola that opens up, so a is positive. A positive discriminant makes k negative: the lowest point is under the axis and the arms climb forever, so they must cross twice. A zero discriminant makes k = 0: the vertex rests on the axis. A negative discriminant makes k positive: the lowest point is above the axis, and nothing on the curve is lower. When the parabola opens down, both signs flip and the count comes out the same. With numbers: x² − 2x − 8 has discriminant 36, so k = [[−36|4]] = −9, which matches its vertex (1, −9).'
- label: As a rule of thumb
  text: 'Say it as a chant: positive, two. Zero, one. Negative, none. There is also a free shortcut. If a and c have opposite signs, then −4ac is positive, and adding it to b² (which is never negative) gives a positive discriminant. So opposite signs on a and c always mean two x-intercepts. The picture agrees: with a positive and c negative, the y-intercept (0, c) is below the axis and the parabola opens up, so it has to cross the axis on both sides.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: the discriminant is b squared minus four a c. Positive means two x-intercepts, zero means one, negative means none. The y-intercept is at c.'
sentence: The number b² − 4ac, built from the three coefficients of a quadratic function in general form, tells how many times its parabola meets the x-axis, and the constant c tells where it crosses the y-axis.
math:
- D = b² − 4ac
- 'D > 0: two x-intercepts'
- 'D = 0: one x-intercept, the vertex'
- 'D < 0: no x-intercepts'
- 'x-intercepts: solve ax² + bx + c = 0, write each as (x, 0)'
- 'y-intercept: f(0) = c, written (0, c)'
analogy: The x-axis is the water line of a lake. A valley that dips under it has two shores, one that rests on it has one, and one that stays above it has none. The discriminant is the depth gauge you read before you go looking for the shore.
visual:
  kind: note
  params:
    lines:
    - D = b² − 4ac
    - 'D > 0: two x-intercepts'
    - 'D = 0: one x-intercept (the vertex)'
    - 'D < 0: no x-intercepts'
    - 'y-intercept: always (0, c)'
  caption: The sign of the discriminant gives the number of x-intercepts, while the y-intercept is always there at (0, c).
```

## Going further

```quarry-parts
- title: 'Discriminant positive: two x-intercepts'
  plain: |-
    What it asks: Find two real intercepts.

    A positive discriminant has a positive real square root. Adding and subtracting that root gives two different solutions.
  facts:
  - 'Sign: b² − 4ac > 0'
  - 'Solutions of ax² + bx + c = 0: two different real numbers'
  - 'x-intercepts: two, the same distance left and right of the axis of symmetry'
  - 'Vertex: below the x-axis when the parabola opens up, above it when the parabola opens down'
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
      - 6
      marks:
      - vertex
      points:
      - - 1
        - 0
        - (1, 0)
      - - 3
        - 0
        - (3, 0)
    caption: The vertex (2, −1) is below the x-axis and the parabola opens up, so the curve crosses the axis once on each side.
  example:
    title: Two crossings
    q: How many x-intercepts does g(x) = x² − 4x + 3 have, and where are they?
    steps:
    - do: 'Name the coefficients: a = 1, b = −4, c = 3.'
      because: The function is in general form, and each sign travels with its number.
    - do: 'Discriminant: (−4)² − 4(1)(3) = 16 − 12 = 4.'
      because: (−4)² = 16, and 4 × 1 × 3 = 12 is subtracted.
    - do: "4 is positive, so there are two x-intercepts."
      because: Positive, two.
    - do: 'Solve x² − 4x + 3 = 0 with the formula: x = [[4 ± √{4}|2]] = [[4 ± 2|2]].'
      because: Setting the output to 0 finds the inputs that land on the x-axis. −b is −(−4) = 4 and √{4} = 2.
    - do: x = [[4 + 2|2]] = 3 and x = [[4 − 2|2]] = 1. The points are (1, 0) and (3, 0).
      because: Work the ± once with plus and once with minus, then write each answer as a point with y = 0.
    a: 'Two x-intercepts: (1, 0) and (3, 0)'
    check: 'By factoring: x² − 4x + 3 = (x − 1)(x − 3), because −1 × −3 = 3 and −1 + −3 = −4. The brackets are zero at x = 1 and x = 3. The vertex agrees with the count: x = [[4|2]] = 2 and g(2) = 4 − 8 + 3 = −1, so the vertex (2, −1) is below the axis on a parabola that opens up.'
    id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/parts/discriminant-positive-two-x-intercepts/example
    asks: Find two real intercepts.
    plan: Compute b squared minus four times a times c. A positive result gives two real roots. Solve by factoring or the quadratic formula. Write both intercepts with zero second and substitute to check.
  strategy:
    title: The plan
    steps:
    - Compute b squared minus four times a times c.
    - A positive result gives two real roots.
    - Solve by factoring or the quadratic formula.
    - Write both intercepts with zero second and substitute to check.
  tips:
  - 'Wrong: use the discriminant as an intercept. Right: use it inside the quadratic formula.'
- title: 'Discriminant zero: one x-intercept, the vertex'
  plain: |-
    What it asks: Find the single real intercept.

    A zero discriminant makes the square-root term zero. Adding or subtracting zero gives the same root. The vertex touches the axis there.
  facts:
  - 'Sign: b² − 4ac = 0'
  - 'Solutions of ax² + bx + c = 0: one real number, x = [[−b|2a]]'
  - 'x-intercepts: one, and it is the vertex'
  - 'The formula is a times a perfect square: f(x) = a(x − h)², with k = 0'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 3
      k: 0
      xr:
      - -1
      - 7
      yr:
      - -2
      - 10
      marks:
      - vertex
      points:
      - - 3
        - 0
        - (3, 0)
      - - 0
        - 9
        - (0, 9)
    caption: The parabola touches the x-axis at its vertex (3, 0) and turns back up without crossing.
  example:
    title: One touch
    q: How many x-intercepts does g(x) = x² − 6x + 9 have, and where?
    steps:
    - do: 'Name the coefficients: a = 1, b = −6, c = 9.'
      because: The function is in general form.
    - do: 'Discriminant: (−6)² − 4(1)(9) = 36 − 36 = 0.'
      because: (−6)² = 36 and 4 × 1 × 9 = 36.
    - do: The discriminant is 0, so there is one x-intercept.
      because: Zero, one. A discriminant of 0 does not mean zero intercepts.
    - do: 'Solve x² − 6x + 9 = 0: x = [[6 ± 0|2]] = [[6|2]] = 3.'
      because: Setting the output to 0 finds the input that lands on the x-axis. Adding 0 and subtracting 0 give the same number.
    - do: 'Plug it back in: g(3) = 9 − 18 + 9 = 0. The point is (3, 0).'
      because: The output is 0, so the point is on the x-axis.
    a: 'One x-intercept: (3, 0), which is also the vertex'
    check: 'A second way: x² − 6x + 9 = (x − 3)², since (x − 3)(x − 3) = x² − 3x − 3x + 9. That is vertex form with h = 3 and k = 0, so the vertex is (3, 0), a point on the x-axis. A square is 0 only when the inside is 0, so x = 3 is the only answer.'
    id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/parts/discriminant-zero-one-x-intercept-the-vertex/example
    asks: Find the single real intercept.
    plan: Confirm the discriminant equals zero. Compute negative b divided by twice a. Write that input with zero as the output. Check that it is the vertex.
  strategy:
    title: The plan
    steps:
    - Confirm the discriminant equals zero.
    - Compute negative b divided by twice a.
    - Write that input with zero as the output.
    - Check that it is the vertex.
  tips:
  - 'Wrong: zero discriminant means zero intercepts. Right: it means one repeated root.'
- title: 'Discriminant negative: no x-intercepts'
  plain: |-
    What it asks: Find the intercepts when no real roots exist.

    A negative discriminant has no real square root. The graph stays above or below the x-axis. Complex roots exist, but they are not x-intercepts.
  facts:
  - 'Sign: b² − 4ac < 0'
  - 'Solutions of ax² + bx + c = 0: no real numbers'
  - 'x-intercepts: none'
  - 'y-intercept: (0, c)'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -1
      k: 4
      xr:
      - -5
      - 3
      yr:
      - -2
      - 12
      marks:
      - vertex
      points:
      - - 0
        - 5
        - (0, 5)
    caption: The minimum height is 4, above the x-axis; the y-intercept is (0, 5).
  example:
    title: No crossing
    q: Find the intercepts of g(x) = x² + 2x + 5.
    steps:
    - do: 'Name the coefficients: a = 1, b = 2, c = 5.'
      because: The function is in general form.
    - do: 'y-intercept: g(0) = 0 + 0 + 5 = 5. The point is (0, 5).'
      because: On the y-axis x = 0, and plugging in 0 leaves c.
    - do: 'Discriminant: 2² − 4(1)(5) = 4 − 20 = −16.'
      because: "2² = 4 and 4 × 1 × 5 = 20."
    - do: −16 is negative, so there are no x-intercepts. Stop.
      because: The formula would need √{−16}, and no real number squared gives −16.
    a: |-
      y-intercept: (0, 5)
      x-intercepts: none
    check: 'A second way, by completing the square: x² + 2x + 5 = (x + 1)² + 4. A square is never negative, so the output is never less than 4. The minimum value is 4, at the vertex (−1, 4), and an output of 0 is out of reach.'
    id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/parts/discriminant-negative-no-x-intercepts/example
    asks: Find the intercepts when no real roots exist.
    plan: Compute the discriminant. A negative result means no x-intercepts. Substitute zero for x to find the y-intercept. Check that the vertex and opening keep the curve on one side of the x-axis.
  strategy:
    title: The plan
    steps:
    - Compute the discriminant.
    - A negative result means no x-intercepts.
    - Substitute zero for x to find the y-intercept.
    - Check that the vertex and opening keep the curve on one side of the x-axis.
  tips:
  - 'Wrong: no x-intercepts means no intercepts at all. Right: the y-intercept remains.'
- title: Solve an isolated square
  plain: 'What it asks: Find both solutions when a square equals a number.'
  strategy:
    title: The plan
    steps:
    - Isolate the square on one side.
    - For a positive right side, take the positive and negative square roots.
    - For zero, the squared expression equals zero.
    - For a negative right side over complex numbers, use i times the square root of the number without its minus sign.
    - Simplify square factors and undo any shift inside the square.
    - Square both results to check.
  tips:
  - 'Wrong: keep only the positive sign. Right: use both signs unless the square root is zero.'
  - 'Trick: an isolated square can be solved without expanding.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 48
      xr:
      - -5
      - 5
      yr:
      - -8
      - 58
      marks:
      - vertex
      points:
      - - 0
        - 48
        - (0, 48)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
- title: Use the quadratic formula over the complex numbers
  plain: 'What it asks: Find all roots when the discriminant is negative.'
  strategy:
    title: The plan
    steps:
    - Move all terms to one side and read a, b and c.
    - Compute b² − 4ac, keeping each sign.
    - Put the values into x = [[−b ± √{b² − 4ac}|2a]].
    - Use i² = −1 to rewrite the negative radical; remove perfect-square factors.
    - Divide both numerator terms by the whole denominator.
    - Check by completing the square or substituting each root.
  tips:
  - 'Wrong: simplify only the radical term over the denominator. Right: divide both numerator terms.'
  - 'Trick: the two nonreal roots have equal real parts and opposite imaginary parts.'
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: 2
      k: 3
      xr:
      - -3
      - 7
      yr:
      - -8
      - 13
      marks:
      - vertex
      points:
      - - 2
        - 3
        - (2, 3)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
- title: Make one side zero
  plain: 'What it asks: Solve a product equation whose other side is not 0.'
  strategy:
    title: The plan
    steps:
    - Expand the product.
    - Move every term to one side so the other side is zero.
    - Combine like terms to identify the quadratic.
    - Factor if convenient, or use the quadratic formula.
    - Substitute each solution into the original equation.
  tips:
  - 'Wrong: set each factor to zero while the product equals a nonzero number. Right: first make one side zero.'
- title: Sketch every feature
  plain: 'What it asks: Draw a quadratic even when it misses the x-axis.'
  strategy:
    title: The plan
    steps:
    - Find h as negative b divided by twice a, then evaluate f(h) for k.
    - Mark (h, k), draw the line x = h and read the opening from a.
    - Plot the y-intercept by setting x to zero.
    - Use the discriminant to find the real x-intercepts, if any.
    - Choose a point away from the vertex and reflect it across the fold.
    - Draw a smooth symmetric curve through the points.
  tips:
  - 'Wrong: plot complex roots on the real x-axis. Right: label no real x-intercepts when the discriminant is negative.'
  - 'Trick: reflect a known point to get its partner without another evaluation.'
  visual:
    kind: graph
    params:
      fn: square
      a: -3
      h: 0.5
      k: -3.25
      xr:
      - -4.5
      - 5.5
      yr:
      - -11.25
      - 10
      marks:
      - vertex
      points:
      - - 0.5
        - -3.25
        - (0.5, −3.25)
      - - 0
        - -4
        - (0, −4)
      - - 1
        - -4
        - (1, −4)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
```

## Common mistakes

```quarry-counter
- wrong: 'For f(x) = x² − 5x + 6: the discriminant is −5² − 4(1)(6) = −25 − 24 = −49, so there are no x-intercepts.'
  why: b is −5, and its square is (−5)(−5) = 25, a positive number. Writing −5² without parentheses squares the 5 first and then attaches the minus sign.
  right: (−5)² − 4(1)(6) = 25 − 24 = 1, which is positive, so there are two x-intercepts. The formula gives x = [[5 ± 1|2]], so the points are (2, 0) and (3, 0).
- wrong: The discriminant of x² − 6x + 9 is 0, so the parabola has zero x-intercepts.
  why: The discriminant is not the count. It is the number under the square root. A 0 there means the ± adds and subtracts nothing, which leaves one answer, not none.
  right: A discriminant of 0 means one x-intercept. Here it is (3, 0), the vertex. Only a negative discriminant means none.
- wrong: f(x) = (x − 2)² − 9 has y-intercept (0, −9), because −9 is the constant at the end.
  why: The constant at the end gives the y-intercept in general form. In vertex form the last number is k, the height of the vertex, and it matches the y-intercept's height only when h = 0.
  right: 'Plug in 0: f(0) = (0 − 2)² − 9 = 4 − 9 = −5. The y-intercept is (0, −5). The −9 belongs to the vertex (2, −9).'
- wrong: 'For f(x) = 3x − x² + 4, read the numbers in the order written: a = 3, b = −1, c = 4. Then b² − 4ac = 1 − 48 = −47, so there are no x-intercepts.'
  why: a is the number on x², b is the number on x and c is the number standing alone, wherever they appear in the line. The order they are written in does not matter.
  right: Rewrite it as −x² + 3x + 4, so a = −1, b = 3, c = 4. Then b² − 4ac = 9 + 16 = 25, and x = [[−3 ± 5|−2]] gives x = −1 and x = 4. The x-intercepts are (−1, 0) and (4, 0).
- wrong: For y = 3x − 6, take a = 0, b = 3, c = −6. Then b² − 4ac = 9, which is positive, so the graph has two x-intercepts.
  why: The rule is only for a quadratic function, where a ≠ 0. With a = 0 there is no x² term, the graph is a straight line, and the quadratic formula would divide by 2a = 0.
  right: A line that is not flat crosses the x-axis once. Solve 3x − 6 = 0 to get x = 2, so the only x-intercept is (2, 0).
- wrong: g(x) = x² + 2x + 5 has a negative discriminant, so it has no intercepts at all.
  why: The discriminant speaks only about the x-axis. The domain of a quadratic function is every real number, so 0 is always an allowed input and f(0) always exists.
  right: 'There are no x-intercepts, but there is a y-intercept: g(0) = 5, the point (0, 5). Every quadratic function has exactly one y-intercept.'
```

## Tips

- Discriminant positive: two real roots. Zero: one repeated root. Negative: two nonreal roots.
- If a and c have opposite signs, b² − 4ac is positive.
- Two real roots average to the vertex input.
- Over the complex numbers, a negative discriminant is a reason to use i.

## Reminders

```quarry-remind
- skill: Squaring a negative number
  text: 'A negative times a negative is positive, so (−5)² = (−5)(−5) = 25. Keep the parentheses: −5² without them means −25.'
- skill: Multiplying signed numbers
  text: 'Count the negative signs. An even count gives a positive product, an odd count gives a negative one: −4(1)(−8) = +32 and −4(−2)(−5) = −40.'
- skill: The quadratic formula
  text: The solutions of ax² + bx + c = 0 are x = [[−b ± √{b² − 4ac}|2a]]. For x² + 5x + 4 = 0 that is x = [[−5 ± 3|2]], so x = −1 or x = −4.
- skill: The ± sign
  text: '± means do the work twice, once with plus and once with minus: [[2 ± 6|2]] is [[8|2]] = 4 and [[−4|2]] = −2.'
- skill: Solving by factoring
  text: 'If two brackets multiply to 0, one of them is 0: (x − 4)(x + 2) = 0 means x = 4 or x = −2.'
- skill: The axis of symmetry
  text: For f(x) = ax² + bx + c, the axis of symmetry and the vertex are at x = [[−b|2a]]. For x² − 2x − 8 that is x = [[2|2]] = 1.
- skill: Reading a point
  text: A point is written (x, y), across first and then up or down. (4, 0) is 4 to the right on the x-axis. (0, 4) is 4 up on the y-axis.
- skill: Simplifying a square root
  text: 'Pull out the largest perfect square: √{28} = √{4 × 7} = 2√{7}.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: all plus signs, whole-number answers'
  q: Find the y-intercept and the x-intercepts of f(x) = x² + 5x + 4.
  steps:
  - do: 'Name the coefficients: a = 1, b = 5, c = 4.'
    because: The function is in general form ax² + bx + c.
  - do: 'y-intercept: f(0) = 0 + 0 + 4 = 4. The point is (0, 4).'
    because: On the y-axis x = 0, and plugging in 0 leaves c.
  - do: 'Discriminant: 5² − 4(1)(4) = 25 − 16 = 9. Positive, so two x-intercepts.'
    because: Positive, two.
  - do: 'Solve x² + 5x + 4 = 0: x = [[−5 ± √{9}|2(1)]] = [[−5 ± 3|2]].'
    because: Setting the output to 0 finds the inputs on the x-axis. √{9} = 3.
  - do: x = [[−5 + 3|2]] = [[−2|2]] = −1 and x = [[−5 − 3|2]] = [[−8|2]] = −4.
    because: Work the ± once with plus and once with minus.
  - do: 'Plug back in: f(−1) = 1 − 5 + 4 = 0 and f(−4) = 16 − 20 + 4 = 0. The points are (−4, 0) and (−1, 0).'
    because: Both outputs are 0, so both points are on the x-axis.
  a: |-
    y-intercept: (0, 4)
    x-intercepts: (−4, 0) and (−1, 0)
  check: 'By factoring: x² + 5x + 4 = (x + 1)(x + 4), because 1 × 4 = 4 and 1 + 4 = 5. The brackets are zero at x = −1 and x = −4, the same answers.'
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-1-all-plus-signs-whole-number-answers
  asks: Find the real intercepts of the quadratic.
  plan: Substitute zero for x. Compute the discriminant and solve for every real root; give points with zero second.
- title: 'Rung 2: a missing middle term'
  q: Find the intercepts of f(x) = x² − 9.
  steps:
  - do: 'Name the coefficients: a = 1, b = 0, c = −9.'
    because: There is no x term, so b is 0. A missing term has coefficient 0, not 1.
  - do: 'y-intercept: f(0) = 0² − 9 = −9. The point is (0, −9).'
    because: On the y-axis x = 0.
  - do: 'Discriminant: 0² − 4(1)(−9) = 0 + 36 = 36. Positive, so two x-intercepts.'
    because: −4 × 1 × −9 = +36, since a negative times a negative is positive.
  - do: 'Solve x² − 9 = 0: x = [[0 ± √{36}|2]] = [[0 ± 6|2]], so x = 3 and x = −3.'
    because: Setting the output to 0 finds the inputs on the x-axis. [[6|2]] = 3 and [[−6|2]] = −3.
  - do: 'Plug back in: f(3) = 9 − 9 = 0 and f(−3) = 9 − 9 = 0. The points are (−3, 0) and (3, 0).'
    because: Both outputs are 0.
  a: |-
    y-intercept: (0, −9)
    x-intercepts: (−3, 0) and (3, 0)
  check: 'By factoring: x² − 9 = (x − 3)(x + 3), because −3 × 3 = −9 and −3 + 3 = 0, which matches b = 0. The picture agrees: this is y = x² shifted down 9, so the vertex (0, −9) is below the axis, the parabola opens up, and the two crossings are mirror images across the y-axis.'
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-2-a-missing-middle-term
  asks: Find the real intercepts of the quadratic.
  plan: Substitute zero for x. Compute the discriminant and solve for every real root; give points with zero second.
- title: 'Rung 3: a negative number in front of x²'
  q: Find the intercepts of f(x) = −x² + 2x + 3.
  steps:
  - do: 'Name the coefficients: a = −1, b = 2, c = 3.'
    because: −x² means −1 times x², so a = −1.
  - do: 'y-intercept: f(0) = 0 + 0 + 3 = 3. The point is (0, 3).'
    because: On the y-axis x = 0, and plugging in 0 leaves c.
  - do: 'Discriminant: 2² − 4(−1)(3) = 4 + 12 = 16. Positive, so two x-intercepts.'
    because: −4 × −1 × 3 = +12. Here a and c have opposite signs, which always makes the discriminant positive.
  - do: 'Solve −x² + 2x + 3 = 0: x = [[−2 ± √{16}|2(−1)]] = [[−2 ± 4|−2]].'
    because: Setting the output to 0 finds the inputs on the x-axis. The bottom is 2a = 2 × (−1) = −2, so keep its sign.
  - do: x = [[−2 + 4|−2]] = [[2|−2]] = −1 and x = [[−2 − 4|−2]] = [[−6|−2]] = 3.
    because: A positive divided by a negative is negative, and a negative divided by a negative is positive.
  - do: 'Plug back in: f(−1) = −(−1)² + 2(−1) + 3 = −1 − 2 + 3 = 0 and f(3) = −9 + 6 + 3 = 0. The points are (−1, 0) and (3, 0).'
    because: 'Square first, then apply the minus sign in front: −(−1)² = −1. Both outputs are 0.'
  a: |-
    y-intercept: (0, 3)
    x-intercepts: (−1, 0) and (3, 0)
  check: 'By symmetry: the axis of symmetry is x = [[−b|2a]] = [[−2|−2]] = 1, and the point halfway between −1 and 3 is [[−1 + 3|2]] = 1. The vertex agrees with the count: f(1) = −1 + 2 + 3 = 4, so the vertex (1, 4) is above the axis on a parabola that opens down, and the curve must come down through the axis on both sides.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 1
      k: 4
      xr:
      - -3
      - 5
      yr:
      - -6
      - 6
      marks:
      - vertex
      points:
      - - -1
        - 0
        - (−1, 0)
      - - 3
        - 0
        - (3, 0)
      - - 0
        - 3
        - (0, 3)
    caption: The parabola opens down from its vertex (1, 4), which sits above the x-axis, so it crosses the axis twice.
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-3-a-negative-number-in-front-of-x2
  asks: Find the real intercepts of the quadratic.
  plan: Substitute zero for x. Compute the discriminant and solve for every real root; give points with zero second.
- title: 'Rung 4: one x-intercept, with a fraction'
  q: Find the intercepts of f(x) = 4x² − 12x + 9.
  steps:
  - do: 'Name the coefficients: a = 4, b = −12, c = 9.'
    because: The function is in general form.
  - do: 'y-intercept: f(0) = 9. The point is (0, 9).'
    because: On the y-axis x = 0, and plugging in 0 leaves c.
  - do: 'Discriminant: (−12)² − 4(4)(9) = 144 − 144 = 0. So there is one x-intercept.'
    because: (−12)² = 144 and 4 × 4 × 9 = 144. Zero, one.
  - do: 'Solve 4x² − 12x + 9 = 0: x = [[−(−12) ± √{0}|2(4)]] = [[12 ± 0|8]] = [[12|8]] = [[3|2]].'
    because: Setting the output to 0 finds the input on the x-axis. Divide the top and bottom of [[12|8]] by 4 to reduce it.
  - do: 'Plug back in: f([[3|2]]) = 4 · [[9|4]] − 12 · [[3|2]] + 9 = 9 − 18 + 9 = 0. The point is ([[3|2]], 0).'
    because: ([[3|2]])² = [[9|4]], and 4 × [[9|4]] = 9. The output is 0.
  a: |-
    y-intercept: (0, 9)
    x-intercept: ([[3|2]], 0), which is also the vertex
  check: 'A second way: 4x² − 12x + 9 = (2x − 3)², because (2x)² = 4x², 2 · (2x)(−3) = −12x and (−3)² = 9. A square is 0 only when the inside is 0: 2x − 3 = 0 gives x = [[3|2]]. The vertex formula agrees: [[−b|2a]] = [[12|8]] = [[3|2]].'
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-4-one-x-intercept-with-a-fraction
  asks: Find the real intercepts of the quadratic.
  plan: Substitute zero for x. Compute the discriminant and solve for every real root; give points with zero second.
- title: 'Rung 5: no x-intercepts, opening down'
  q: Find the intercepts of f(x) = −2x² + 4x − 5.
  steps:
  - do: 'Name the coefficients: a = −2, b = 4, c = −5.'
    because: Each sign travels with its number.
  - do: 'y-intercept: f(0) = −5. The point is (0, −5).'
    because: On the y-axis x = 0, and plugging in 0 leaves c.
  - do: 'Discriminant: 4² − 4(−2)(−5) = 16 − 40 = −24.'
    because: 'Work −4ac as its own piece: −4 × −2 = 8, and 8 × −5 = −40.'
  - do: −24 is negative, so there are no x-intercepts. Stop.
    because: Negative, none. The formula would need √{−24}, which is not a real number.
  a: |-
    y-intercept: (0, −5)
    x-intercepts: none
  check: 'A second way, through the vertex: x = [[−b|2a]] = [[−4|−4]] = 1, and f(1) = −2 + 4 − 5 = −3. The vertex is (1, −3). Since a is negative the parabola opens down, so the maximum value is −3. Every output is −3 or less, and 0 is never reached.'
  visual:
    kind: graph
    params:
      fn: square
      a: -2
      h: 1
      k: -3
      xr:
      - -2
      - 4
      yr:
      - -12
      - 2
      marks:
      - vertex
      points:
      - - 0
        - -5
        - (0, −5)
    caption: The highest point of the parabola is (1, −3), below the x-axis, so the curve never reaches the axis but still crosses the y-axis at (0, −5).
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-5-no-x-intercepts-opening-down
  asks: Find the real intercepts of the quadratic.
  plan: Substitute zero for x. Compute the discriminant and solve for every real root; give points with zero second.
- title: 'Rung 6: starting from vertex form'
  q: Find the intercepts of f(x) = (x − 2)² − 9.
  steps:
  - do: 'y-intercept: f(0) = (0 − 2)² − 9 = 4 − 9 = −5. The point is (0, −5).'
    because: On the y-axis x = 0. The −9 is k, the height of the vertex, not the y-intercept, so you must plug in 0.
  - do: 'Multiply out to reach general form: (x − 2)² = x² − 4x + 4, so f(x) = x² − 4x + 4 − 9 = x² − 4x − 5.'
    because: The discriminant needs a, b and c, and those are read from general form.
  - do: 'Name the coefficients: a = 1, b = −4, c = −5.'
    because: Notice that c = −5 matches the y-intercept found in the first step.
  - do: 'Discriminant: (−4)² − 4(1)(−5) = 16 + 20 = 36. Positive, so two x-intercepts.'
    because: −4 × 1 × −5 = +20.
  - do: 'Solve x² − 4x − 5 = 0: x = [[4 ± √{36}|2]] = [[4 ± 6|2]], so x = [[10|2]] = 5 and x = [[−2|2]] = −1.'
    because: Setting the output to 0 finds the inputs on the x-axis. −b is 4 and √{36} = 6.
  - do: 'Write the points: (−1, 0) and (5, 0).'
    because: Each x-intercept has y = 0.
  a: |-
    y-intercept: (0, −5)
    x-intercepts: (−1, 0) and (5, 0)
  check: 'Plug into the original form: f(5) = (5 − 2)² − 9 = 9 − 9 = 0 and f(−1) = (−1 − 2)² − 9 = 9 − 9 = 0. Symmetry agrees: the vertex form shows the axis of symmetry x = 2, and the point halfway between −1 and 5 is [[−1 + 5|2]] = 2.'
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-6-starting-from-vertex-form
  asks: Find intercepts from a squared bracket.
  plan: Substitute zero for x for the y-intercept. Expand to general form, use the discriminant, then solve with the quadratic formula.
- title: 'Rung 7: answers that keep a square root'
  q: Find the intercepts of f(x) = x² − 6x + 2. Give exact answers, then decimals.
  steps:
  - do: 'Name the coefficients: a = 1, b = −6, c = 2.'
    because: The function is in general form.
  - do: 'y-intercept: f(0) = 2. The point is (0, 2).'
    because: On the y-axis x = 0, and plugging in 0 leaves c.
  - do: 'Discriminant: (−6)² − 4(1)(2) = 36 − 8 = 28. Positive, so two x-intercepts.'
    because: Positive, two. Since 28 is not a perfect square, the answers will keep a square root and factoring with whole numbers will not work.
  - do: 'Solve x² − 6x + 2 = 0: x = [[6 ± √{28}|2]].'
    because: Setting the output to 0 finds the inputs on the x-axis. −b is −(−6) = 6.
  - do: 'Simplify the root: √{28} = √{4 × 7} = 2√{7}, so x = [[6 ± 2√{7}|2]].'
    because: "4 is a perfect square inside 28, and √{4} = 2 comes out in front."
  - do: 'Divide both terms on top by 2: x = 3 ± √{7}. The points are (3 − √{7}, 0) and (3 + √{7}, 0).'
    because: '[[6|2]] = 3 and [[2√{7}|2]] = √{7}. The bottom divides every term on top, not only the first.'
  - do: 'Decimals: √{7} ≈ 2.646, so x ≈ 0.354 and x ≈ 5.646, rounded to three decimal places.'
    because: "3 − 2.646 = 0.354 and 3 + 2.646 = 5.646."
  a: |-
    y-intercept: (0, 2)
    x-intercepts, exact: (3 − √{7}, 0) and (3 + √{7}, 0)
    x-intercepts, rounded: about (0.354, 0) and (5.646, 0)
  check: 'Plug in x = 3 + √{7}: (3 + √{7})² = 9 + 6√{7} + 7 = 16 + 6√{7}, and −6(3 + √{7}) = −18 − 6√{7}. Adding these and the 2 gives 16 + 6√{7} − 18 − 6√{7} + 2 = 0. Symmetry agrees: the point halfway between 3 − √{7} and 3 + √{7} is 3, and the axis of symmetry is x = [[−b|2a]] = [[6|2]] = 3. With the rounded value, f(0.354) ≈ 0.001, which is 0 up to rounding.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 3
      k: -7
      xr:
      - -1
      - 7
      yr:
      - -8
      - 6
      marks:
      - vertex
      points:
      - - 0.354
        - 0
        - "3 − √{7}"
      - - 5.646
        - 0
        - "3 + √{7}"
      - - 0
        - 2
        - (0, 2)
    caption: The two x-intercepts sit √{7} units to the left and to the right of the axis of symmetry x = 3.
  id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/rung-7-answers-that-keep-a-square-root
  asks: Find the real intercepts of the quadratic.
  plan: Substitute zero for x. Compute the discriminant and solve for every real root; give points with zero second.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/imaginary-square-1
  title: 'Worked example: a negative square'
  q: Solve x² = −48 over the complex numbers. Give both solutions.
  steps:
  - do: A real square cannot be negative. Define i by i² = −1.
    because: The symbol i extends the number system so negative squares have solutions. It is not a point on the real x-axis.
  - do: x = ±√{−48} = ±i√{48}.
    because: Take the square root of both sides and keep both signs. √{−48} = √{−1} × √{48} = i√{48}.
  - do: "48 = 16 × 3, so √{48} = 4√{3}."
    because: Pull a perfect square out of the radical. Its square root becomes the factor outside.
  - do: x = ±4i√{3}
    because: Keep both signs. Using only the positive sign loses a solution.
  a: x = ±4i√{3}
  check: (±4i√{3})² = 16 × (−1) × 3 = −48. Independently, x² + 48 = (x − 4i√{3})(x + 4i√{3}).
  hints:
  - Use i² = −1 and factor a perfect square out of the radical.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 48
      xr:
      - -5
      - 5
      yr:
      - -8
      - 58
      marks:
      - vertex
      points:
      - - 0
        - 48
        - (0, 48)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
  asks: Find both complex square roots of a negative number.
  plan: Take both signs. Use i for the square root of negative one, then remove perfect-square factors from the radical.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/imaginary-square-2
  title: 'Practice 1: a negative square'
  q: Solve x² = −72 over the complex numbers. Give both solutions.
  steps:
  - do: A real square cannot be negative. Define i by i² = −1.
    because: The symbol i extends the number system so negative squares have solutions. It is not a point on the real x-axis.
  - do: x = ±√{−72} = ±i√{72}.
    because: Take the square root of both sides and keep both signs. √{−72} = √{−1} × √{72} = i√{72}.
  - do: "72 = 36 × 2, so √{72} = 6√{2}."
    because: Pull a perfect square out of the radical. Its square root becomes the factor outside.
  - do: x = ±6i√{2}
    because: Keep both signs. Using only the positive sign loses a solution.
  a: x = ±6i√{2}
  check: (±6i√{2})² = 36 × (−1) × 2 = −72. Independently, x² + 72 = (x − 6i√{2})(x + 6i√{2}).
  hints:
  - Use i² = −1 and factor a perfect square out of the radical.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 72
      xr:
      - -5
      - 5
      yr:
      - -8
      - 82
      marks:
      - vertex
      points:
      - - 0
        - 72
        - (0, 72)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
  asks: Find both complex square roots of a negative number.
  plan: Take both signs. Use i for the square root of negative one, then remove perfect-square factors from the radical.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/imaginary-square-3
  title: 'Practice 2: a negative square'
  q: Solve x² = −180 over the complex numbers. Give both solutions.
  steps:
  - do: A real square cannot be negative. Define i by i² = −1.
    because: The symbol i extends the number system so negative squares have solutions. It is not a point on the real x-axis.
  - do: x = ±√{−180} = ±i√{180}.
    because: Take the square root of both sides and keep both signs. √{−180} = √{−1} × √{180} = i√{180}.
  - do: "180 = 36 × 5, so √{180} = 6√{5}."
    because: Pull a perfect square out of the radical. Its square root becomes the factor outside.
  - do: x = ±6i√{5}
    because: Keep both signs. Using only the positive sign loses a solution.
  a: x = ±6i√{5}
  check: (±6i√{5})² = 36 × (−1) × 5 = −180. Independently, x² + 180 = (x − 6i√{5})(x + 6i√{5}).
  hints:
  - Use i² = −1 and factor a perfect square out of the radical.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 180
      xr:
      - -5
      - 5
      yr:
      - -8
      - 190
      marks:
      - vertex
      points:
      - - 0
        - 180
        - (0, 180)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
  asks: Find both complex square roots of a negative number.
  plan: Take both signs. Use i for the square root of negative one, then remove perfect-square factors from the radical.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/complex-formula-1
  title: 'Worked example: complex roots with a coefficient'
  q: Solve 2x² − 8x + 11 = 0 over the complex numbers. Simplify both roots.
  steps:
  - do: a = 2, b = −8, c = 11. Compute D = (−8)² − 4(2)(11) = 64 − 88 = −24.
    because: D is the discriminant, the number under the root in the quadratic formula.
  - do: 'Put the numbers into the quadratic formula: x = [[−(−8) ± √{−24}|2(2)]] = [[8 ± √{−24}|4]].'
    because: The quadratic formula finds the inputs whose output is zero. A negative D gives two nonreal roots.
  - do: √{−24} = i√{24}.
    because: Use i² = −1. Simplify the positive radical by pulling out its perfect-square factor.
  - do: √{24} = √{4 × 6} = 2√{6}. Then x = [[8 ± 2i√{6}|4]].
    because: A perfect square inside the radical comes out as its positive square root.
  - do: x = [[8|4]] ± [[2i√{6}|4]] = 2 ± [[i√{6}|2]]
    because: Divide every term in the numerator by the denominator. Keep the real and imaginary parts together.
  a: x = 2 ± [[i√{6}|2]]
  check: Completing the square gives 2(x − 2)² + 3 = 0, so (x − 2)² = −[[3|2]]. Either answer gives x − 2 = ±[[i√{6}|2]], and (±[[i√{6}|2]])² = [[6 × (−1)|4]] = −[[3|2]]. So both answers make the equation true.
  hints:
  - Keep the denominator under both numerator terms, and use √(−N) = i√N.
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: 2
      k: 3
      xr:
      - -3
      - 7
      yr:
      - -8
      - 13
      marks:
      - vertex
      points:
      - - 2
        - 3
        - (2, 3)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
  asks: Find and simplify both complex roots.
  plan: Keep coefficient signs in the quadratic formula. Replace the negative radical with i times a positive radical, then simplify the whole fraction.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/complex-formula-2
  title: 'Practice 1: complex roots with a coefficient'
  q: Solve 3x² + 6x + 7 = 0 over the complex numbers. Simplify both roots.
  steps:
  - do: a = 3, b = 6, c = 7. Compute D = 6² − 4(3)(7) = 36 − 84 = −48.
    because: D is the discriminant, the number under the root in the quadratic formula.
  - do: 'Put the numbers into the quadratic formula: x = [[−6 ± √{−48}|2(3)]] = [[−6 ± √{−48}|6]].'
    because: The quadratic formula finds the inputs whose output is zero. A negative D gives two nonreal roots.
  - do: √{−48} = i√{48}.
    because: Use i² = −1. Simplify the positive radical by pulling out its perfect-square factor.
  - do: √{48} = √{16 × 3} = 4√{3}. Then x = [[−6 ± 4i√{3}|6]].
    because: A perfect square inside the radical comes out as its positive square root.
  - do: x = [[−6|6]] ± [[4i√{3}|6]] = −1 ± [[2i√{3}|3]]
    because: Divide every term in the numerator by the denominator. Keep the real and imaginary parts together.
  a: x = −1 ± [[2i√{3}|3]]
  check: Completing the square gives 3(x + 1)² + 4 = 0, so (x + 1)² = −[[4|3]]. Either answer gives (±[[2i√{3}|3]])² = −[[12|9]] = −[[4|3]]. Substituting gives 3(−[[4|3]]) + 4 = 0.
  hints:
  - Keep the denominator under both numerator terms, and use √(−N) = i√N.
  visual:
    kind: graph
    params:
      fn: square
      a: 3
      h: -1
      k: 4
      xr:
      - -6
      - 4
      yr:
      - -8
      - 14
      marks:
      - vertex
      points:
      - - -1
        - 4
        - (−1, 4)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
  asks: Find and simplify both complex roots.
  plan: Keep coefficient signs in the quadratic formula. Replace the negative radical with i times a positive radical, then simplify the whole fraction.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/complex-formula-3
  title: 'Practice 2: complex roots with a coefficient'
  q: Solve 4x² − 12x + 13 = 0 over the complex numbers. Simplify both roots.
  steps:
  - do: a = 4, b = −12, c = 13. Compute D = (−12)² − 4(4)(13) = 144 − 208 = −64.
    because: D is the discriminant, the number under the root in the quadratic formula.
  - do: 'Put the numbers into the quadratic formula: x = [[−(−12) ± √{−64}|2(4)]] = [[12 ± √{−64}|8]].'
    because: The quadratic formula finds the inputs whose output is zero. A negative D gives two nonreal roots.
  - do: √{−64} = i√{64}.
    because: Use i² = −1. Here 64 is itself a perfect square.
  - do: √{64} = 8. Then x = [[12 ± 8i|8]].
    because: A perfect square inside the radical comes out as its positive square root.
  - do: x = [[12|8]] ± [[8i|8]] = [[3|2]] ± i
    because: Divide every term in the numerator by the denominator. Keep the real and imaginary parts together.
  a: x = [[3|2]] ± i
  check: Completing the square gives 4(x − [[3|2]])² + 4 = 0, so (x − [[3|2]])² = −1. Either answer gives x − [[3|2]] = ±i, and (±i)² = −1. So both answers make the equation true.
  hints:
  - Keep the denominator under both numerator terms, and use √(−N) = i√N.
  visual:
    kind: graph
    params:
      fn: square
      a: 4
      h: 1.5
      k: 4
      xr:
      - -3.5
      - 6.5
      yr:
      - -8
      - 14
      marks:
      - vertex
      points:
      - - 1.5
        - 4
        - (1.5, 4)
    caption: The turning point and opening keep the curve above the real x-axis. Complex roots are not real x-intercepts.
  asks: Find and simplify both complex roots.
  plan: Keep coefficient signs in the quadratic formula. Replace the negative radical with i times a positive radical, then simplify the whole fraction.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/product-equation-1
  title: 'Worked example: make one side zero'
  q: Solve x(x − 6) = 8. Give exact solutions.
  steps:
  - do: x² − 6x = 8.
    because: Multiply x into both terms in the bracket. You cannot set a factor to zero when the product is not zero.
  - do: x² − 6x − 8 = 0.
    because: Subtract the right side from both sides. The quadratic formula applies to an equation with zero on one side.
  - do: a = 1, b = −6, c = −8. D = (−6)² − 4(1)(−8) = 36 + 32 = 68. So x = [[6 ± √{68}|2]].
    because: Use the quadratic formula x = [[−b ± √{b² − 4ac}|2a]]. Here b is negative, so −b is positive.
  - do: √{68} = √{4 × 17} = 2√{17}, so x = [[6 ± 2√{17}|2]] = 3 ± √{17}
    because: Pull the perfect square out of the radical, then divide both terms on top by 2.
  a: x = 3 ± √{17}
  check: Completing the square gives (x − 3)² = 17. Substitution in the original product gives (3 ± √{17})(−3 ± √{17}) = 17 − 9 = 8.
  hints:
  - Expand the product and subtract the right side before choosing coefficients.
  asks: Solve a product equation whose other side is nonzero.
  plan: Expand, move every term to one side, then solve the quadratic. Substitute into the original product to check.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/product-equation-2
  title: 'Practice 1: make one side zero'
  q: Solve x(x − 8) = 3. Give exact solutions.
  steps:
  - do: x² − 8x = 3.
    because: Multiply x into both terms in the bracket. You cannot set a factor to zero when the product is not zero.
  - do: x² − 8x − 3 = 0.
    because: Subtract the right side from both sides. The quadratic formula applies to an equation with zero on one side.
  - do: a = 1, b = −8, c = −3. D = (−8)² − 4(1)(−3) = 64 + 12 = 76. So x = [[8 ± √{76}|2]].
    because: Use the quadratic formula x = [[−b ± √{b² − 4ac}|2a]]. Here b is negative, so −b is positive.
  - do: √{76} = √{4 × 19} = 2√{19}, so x = [[8 ± 2√{19}|2]] = 4 ± √{19}
    because: Pull the perfect square out of the radical, then divide both terms on top by 2.
  a: x = 4 ± √{19}
  check: Completing the square gives (x − 4)² = 19. Substitution in the original product gives (4 ± √{19})(−4 ± √{19}) = 19 − 16 = 3.
  hints:
  - Expand the product and subtract the right side before choosing coefficients.
  asks: Solve a product equation whose other side is nonzero.
  plan: Expand, move every term to one side, then solve the quadratic. Substitute into the original product to check.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/product-equation-3
  title: 'Practice 2: make one side zero'
  q: Solve x(x − 10) = 2. Give exact solutions.
  steps:
  - do: x² − 10x = 2.
    because: Multiply x into both terms in the bracket. You cannot set a factor to zero when the product is not zero.
  - do: x² − 10x − 2 = 0.
    because: Subtract the right side from both sides. The quadratic formula applies to an equation with zero on one side.
  - do: a = 1, b = −10, c = −2. D = (−10)² − 4(1)(−2) = 100 + 8 = 108. So x = [[10 ± √{108}|2]].
    because: Use the quadratic formula x = [[−b ± √{b² − 4ac}|2a]]. Here b is negative, so −b is positive.
  - do: √{108} = √{36 × 3} = 6√{3}, so x = [[10 ± 6√{3}|2]] = 5 ± 3√{3}
    because: Pull the perfect square out of the radical, then divide both terms on top by 2.
  a: x = 5 ± 3√{3}
  check: Completing the square gives (x − 5)² = 27. Since 3√{3} = √{27}, substitution in the original product gives (5 ± √{27})(−5 ± √{27}) = 27 − 25 = 2.
  hints:
  - Expand the product and subtract the right side before choosing coefficients.
  asks: Solve a product equation whose other side is nonzero.
  plan: Expand, move every term to one side, then solve the quadratic. Substitute into the original product to check.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/complete-sketch-1
  title: 'Worked example: sketch without x-intercepts'
  q: Sketch f(x) = −3x² + 3x − 4. Give the vertex, axis, opening and all real intercepts.
  steps:
  - do: a = −3, b = 3, c = −4. The vertex input is h = [[−b|2a]] = [[−3|2(−3)]] = [[−3|−6]] = 0.5.
    because: The vertex lies halfway between matching heights. The formula gives that horizontal position.
  - do: k = f(0.5) = −3(0.5)² + 3(0.5) − 4 = −0.75 + 1.5 − 4 = −3.25.
    because: Substitute the vertex input into the original formula to find its height.
  - do: 'Vertex: (0.5, −3.25). Axis: x = 0.5. Opens down.'
    because: The axis goes vertically through the vertex. The sign of a sets the opening.
  - do: 'y-intercept: f(0) = −4, so (0, −4). D = 3² − 4(−3)(−4) = 9 − 48 = −39, so there are no real x-intercepts.'
    because: Set x to zero for the y-intercept. A negative discriminant means no real input gives output zero.
  - do: Plot the vertex, (0, −4), and its mirror (1, −4). Draw a smooth curve opening down.
    because: Mirroring across x = h gives a second point at the same height. The whole curve stays on one side of the x-axis.
  a: |-
    Vertex: (0.5, −3.25)
    Axis: x = 0.5
    Opens down
    y-intercept: (0, −4)
    x-intercepts: none
  check: 'Vertex form: f(x) = −3(x − 0.5)² − 3.25. Multiplying out gives −3x² + 3x − 0.75 − 3.25 = −3x² + 3x − 4, the original. f(1) = −3 + 3 − 4 = −4, the same height as f(0). The curve opens down from a vertex below the x-axis, so it never reaches the x-axis.'
  hints:
  - Find the vertex first. Use the discriminant to decide whether real x-intercepts exist.
  visual:
    kind: graph
    params:
      fn: square
      a: -3
      h: 0.5
      k: -3.25
      xr:
      - -4.5
      - 5.5
      yr:
      - -11.25
      - 10
      marks:
      - vertex
      points:
      - - 0.5
        - -3.25
        - (0.5, −3.25)
      - - 0
        - -4
        - (0, −4)
      - - 1
        - -4
        - (1, −4)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
  asks: Sketch the parabola with its vertex, symmetry and real intercepts.
  plan: Find the vertex and opening, calculate the intercepts, then reflect a point across the symmetry line.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/complete-sketch-2
  title: 'Practice 1: sketch without x-intercepts'
  q: Sketch f(x) = 2x² + 2x + 5. Give the vertex, axis, opening and all real intercepts.
  steps:
  - do: a = 2, b = 2, c = 5. The vertex input is h = [[−b|2a]] = [[−2|2(2)]] = [[−2|4]] = −0.5.
    because: The vertex lies halfway between matching heights. The formula gives that horizontal position.
  - do: k = f(−0.5) = 2(−0.5)² + 2(−0.5) + 5 = 0.5 − 1 + 5 = 4.5.
    because: Substitute the vertex input into the original formula to find its height.
  - do: 'Vertex: (−0.5, 4.5). Axis: x = −0.5. Opens up.'
    because: The axis goes vertically through the vertex. The sign of a sets the opening.
  - do: 'y-intercept: f(0) = 5, so (0, 5). D = 2² − 4(2)(5) = 4 − 40 = −36, so there are no real x-intercepts.'
    because: Set x to zero for the y-intercept. A negative discriminant means no real input gives output zero.
  - do: Plot the vertex, (0, 5), and its mirror (−1, 5). Draw a smooth curve opening up.
    because: Mirroring across x = h gives a second point at the same height. The whole curve stays on one side of the x-axis.
  a: |-
    Vertex: (−0.5, 4.5)
    Axis: x = −0.5
    Opens up
    y-intercept: (0, 5)
    x-intercepts: none
  check: 'Vertex form: f(x) = 2(x + 0.5)² + 4.5. Multiplying out gives 2x² + 2x + 0.5 + 4.5 = 2x² + 2x + 5, the original. f(−1) = 2 − 2 + 5 = 5, the same height as f(0). The curve opens up from a vertex above the x-axis, so it never reaches the x-axis.'
  hints:
  - Find the vertex first. Use the discriminant to decide whether real x-intercepts exist.
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: -0.5
      k: 4.5
      xr:
      - -5.5
      - 4.5
      yr:
      - -8
      - 14.5
      marks:
      - vertex
      points:
      - - -0.5
        - 4.5
        - (−0.5, 4.5)
      - - 0
        - 5
        - (0, 5)
      - - -1
        - 5
        - (−1, 5)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
  asks: Sketch the parabola with its vertex, symmetry and real intercepts.
  plan: Find the vertex and opening, calculate the intercepts, then reflect a point across the symmetry line.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/ladder/complete-sketch-3
  title: 'Practice 2: sketch without x-intercepts'
  q: Sketch f(x) = −2x² − 6x − 7. Give the vertex, axis, opening and all real intercepts.
  steps:
  - do: a = −2, b = −6, c = −7. The vertex input is h = [[−b|2a]] = [[−(−6)|2(−2)]] = [[6|−4]] = −1.5.
    because: The vertex lies halfway between matching heights. The formula gives that horizontal position.
  - do: k = f(−1.5) = −2(−1.5)² − 6(−1.5) − 7 = −4.5 + 9 − 7 = −2.5.
    because: Substitute the vertex input into the original formula to find its height.
  - do: 'Vertex: (−1.5, −2.5). Axis: x = −1.5. Opens down.'
    because: The axis goes vertically through the vertex. The sign of a sets the opening.
  - do: 'y-intercept: f(0) = −7, so (0, −7). D = (−6)² − 4(−2)(−7) = 36 − 56 = −20, so there are no real x-intercepts.'
    because: Set x to zero for the y-intercept. A negative discriminant means no real input gives output zero.
  - do: Plot the vertex, (0, −7), and its mirror (−3, −7). Draw a smooth curve opening down.
    because: Mirroring across x = h gives a second point at the same height. The whole curve stays on one side of the x-axis.
  a: |-
    Vertex: (−1.5, −2.5)
    Axis: x = −1.5
    Opens down
    y-intercept: (0, −7)
    x-intercepts: none
  check: 'Vertex form: f(x) = −2(x + 1.5)² − 2.5. Multiplying out gives −2x² − 6x − 4.5 − 2.5 = −2x² − 6x − 7, the original. f(−3) = −18 + 18 − 7 = −7, the same height as f(0). The curve opens down from a vertex below the x-axis, so it never reaches the x-axis.'
  hints:
  - Find the vertex first. Use the discriminant to decide whether real x-intercepts exist.
  visual:
    kind: graph
    params:
      fn: square
      a: -2
      h: -1.5
      k: -2.5
      xr:
      - -6.5
      - 3.5
      yr:
      - -10.5
      - 10
      marks:
      - vertex
      points:
      - - -1.5
        - -2.5
        - (−1.5, −2.5)
      - - 0
        - -7
        - (0, −7)
      - - -3
        - -7
        - (−3, −7)
    caption: The vertex and two points at the same height, one on each side of the axis of symmetry.
  asks: Sketch the parabola with its vertex, symmetry and real intercepts.
  plan: Find the vertex and opening, calculate the intercepts, then reflect a point across the symmetry line.
```

## Flash cards

```quarry-flash
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/flash/picture-the-x-axis-as-the-water
  q: Picture the x-axis as the water line of a lake and the parabola as the land. What does the sign of the discriminant b² − 4ac tell you?
  a: |-
    How many shores the valley has, which means how many x-intercepts the graph has.
    Positive: two.
    Zero: one, the vertex sitting on the x-axis.
    Negative: none.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/flash/why-is-the-y-intercept-of-f-x
  q: Why is the y-intercept of f(x) = ax² + bx + c always the point (0, c)?
  a: |-
    Every point on the y-axis has x = 0.
    Plug in 0: a·0² + b·0 + c = c.
    Only c is left, so the point is (0, c).
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/flash/how-many-x-intercepts-does-f-x
  q: How many x-intercepts does f(x) = x² + 2x − 8 have? Use the discriminant.
  a: |-
    a = 1, b = 2, c = −8.
    b² = (2)² = 4.
    −4ac = −4(1)(−8) = +32.
    D = 4 + 32 = 36.
    36 is positive, so there are two x-intercepts.
- id: college-algebra/quadratic-functions/the-intercepts-and-what-the-discriminant-says/flash/when-b-5-what-is
  q: When b = −5, what is b², and what slip should you watch for?
  a: |-
    b² = (−5)² = 25.
    The slip is writing −5² = −25.
    Put the negative number in parentheses before you square it. b² can never be negative.
```
