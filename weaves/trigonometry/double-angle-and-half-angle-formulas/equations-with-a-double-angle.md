---
id: "1181487f-7899-57b1-900e-6c7d8a0f0c90"
slug: equations-with-a-double-angle
title: Equations with a double angle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Equations with a double angle

## In plain words

Picture two Ferris wheels, each of radius 1. Both riders start level with the centers; the second wheel turns twice as fast. The slow rider's height above the center is sin t; the fast rider's is sin 2t. So sin 2t = sin t asks: when, during one turn of the slow wheel, are the riders equally high? First rewrite the fast height so it uses the angle t alone. Then move everything to one side, so the other side is 0, and split that side into pieces that multiply, called factors. If pieces multiply to 0, one piece is 0, so each factor gives its own answers. Never divide by sin t: that throws away the moments when both riders are level with the centers.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  A: 1
  w: 2
  phi: 0
  B: 0
  xr:
  - 0
  - 6.283185307179586
  yr:
  - -1.5
  - 1.5
  compare:
    fn: sin
    A: 1
    w: 1
    phi: 0
    B: 0
  points:
  - - 0
    - 0
    - "0"
  - - 1.0471975511965976
    - 0.8660254037844386
    - '[[π|3]]'
  - - 3.141592653589793
    - 0
    - π
  - - 5.235987755982989
    - -0.8660254037844386
    - '[[5π|3]]'
caption: The solid y = sin 2t and the dashed y = sin t cross four times for 0 ≤ t < 2π, at 0, [[π|3]], π and [[5π|3]] (the crossing drawn at the right edge, 2π, is left out by the < sign), and dividing by sin t would lose the two crossings on the axis.
```

![The graph of y = sin 2x for x from 0 to 2π, solid, beside y = sin x, dashed.](./assets/diagrams/equations-with-a-double-angle-picture-1.svg)

## Why it works

The two sides use different angles, 2t and t, but the unit circle answers questions about one angle, so the double-angle formula rewrites sin 2t using t alone. Zero makes splitting possible: if two numbers multiply to 0, one of them is 0, but numbers that multiply to 5 could be 1 and 5, or 2 and 2.5. So everything goes to one side first. You may divide both sides only by something that is never 0. At t = 0 and t = π, sin t is 0 and both sides equal 0, so dividing by sin t deletes two true answers.

## The rule

If A · B = 0, then A = 0 or B = 0 (the zero-product property).
To solve an equation with a double angle for 0 ≤ t < 2π: rewrite the double angle so only t appears, move every term to one side so the other side is 0, factor, and set each factor equal to 0. Never divide both sides by sin t or cos t, which can be 0.
The pattern: sin 2t = sin t becomes 2 sin t cos t − sin t = 0, then sin t (2 cos t − 1) = 0, so sin t = 0 or cos t = [[1|2]].

## How to do it

1. Say what the question asks: every angle t with 0 ≤ t < 2π that makes the two sides equal.
2. Rewrite the double angle so only t appears: sin 2t = 2 sin t cos t. For cos 2t, use 1 − 2sin²t when the rest of the equation is in sine and 2cos²t − 1 when it is in cosine.
3. Move every term to one side by adding or subtracting, so the other side is 0. Never divide by anything that contains t.
4. Factor: pull out the piece every term shares, or factor the quadratic.
5. Set each factor equal to 0, and solve each small equation on the unit circle with the table in this lesson.
6. Collect every angle from every factor, once each and in order around the circle, then check each one in the original equation.

## Table

```quarry-table
head:
- Small equation
- Where on the unit circle
- Answers with 0 ≤ t < 2π
rows:
- - sin t = 0
  - 'height 0: the right and left ends of the horizontal axis'
  - "0 and π"
- - cos t = 0
  - 'x coordinate 0: the top and the bottom'
  - '[[π|2]] and [[3π|2]]'
- - sin t = 1
  - the top, (0, 1)
  - '[[π|2]]'
- - sin t = −1
  - the bottom, (0, −1)
  - '[[3π|2]]'
- - cos t = 1
  - the right end, (1, 0)
  - "0"
- - cos t = −1
  - the left end, (−1, 0)
  - π
- - sin t = a number between 0 and 1, reference angle α
  - Quadrants I and II, the top half
  - α and π − α
- - sin t = a number between −1 and 0, reference angle α
  - Quadrants III and IV, the bottom half
  - π + α and 2π − α
- - cos t = a number between 0 and 1, reference angle α
  - Quadrants I and IV, the right half
  - α and 2π − α
- - cos t = a number between −1 and 0, reference angle α
  - Quadrants II and III, the left half
  - π − α and π + α
- - sin t or cos t = a number above 1 or below −1
  - 'nowhere: every point of the circle has x and y between −1 and 1'
  - no answer
```

## Worked example

```quarry-example
title: Four answers from sin 2t = √{2} sin t
q: Solve sin 2t = √{2} sin t for every t with 0 ≤ t < 2π.
steps:
- do: 'Say what the question asks: find every angle t in one lap, from 0 up to but not including 2π, at which sin 2t and √{2} sin t are equal.'
  because: The answer is a list of angles, so you keep going after the first one you find.
- do: 'Rewrite the left side with the double-angle formula: 2 sin t cos t = √{2} sin t.'
  because: The left side used the angle 2t and the right side the angle t. Now both use t alone, and the unit circle can answer questions about t.
- do: 'Subtract √{2} sin t from both sides: 2 sin t cos t − √{2} sin t = 0.'
  because: Subtracting the same thing from both sides keeps them equal, and the 0 on the right is what lets you split the left side two steps from now. Dividing both sides by sin t instead would delete the angles where sin t = 0.
- do: 'Factor out the piece both terms share, sin t: sin t (2 cos t − √{2}) = 0.'
  because: Both terms contain sin t. Multiplying back, sin t · 2 cos t − sin t · √{2} = 2 sin t cos t − √{2} sin t, which is the line above, as the area picture shows.
- do: 'Split into two small equations: sin t = 0 or 2 cos t − √{2} = 0.'
  because: If two numbers multiply to 0, one of them is 0. Each small equation finds the angles that make one factor zero, and that makes the whole left side zero.
- do: 'Solve sin t = 0: the height on the unit circle is 0 only on the horizontal axis, at t = 0 and t = π.'
  because: 'Those are the right and left ends of the axis (the table''s first row), and 2π is left out by the < sign; it names the same point of the circle as 0. Plug back in: at t = π the left side is sin π · (2 cos π − √{2}) = 0 · (−2 − √{2}) = 0.'
- do: 'Solve 2 cos t − √{2} = 0: add √{2} to both sides, then divide both sides by 2, to get cos t = [[√{2}|2]].'
  because: Adding undoes the subtracting, and dividing undoes the multiplying by 2. Dividing by 2 is safe, because 2 is never 0.
- do: 'Find the angles: cos [[π|4]] = [[√{2}|2]], so the reference angle is α = [[π|4]]. The value is positive, so t is in Quadrant I or IV: t = [[π|4]] or t = 2π − [[π|4]] = [[8π|4]] − [[π|4]] = [[7π|4]].'
  because: 'Cosine, the x coordinate, is positive on the right half of the circle, and an angle in Quadrant IV with reference angle α is 2π − α (the table''s row for cos t between 0 and 1). Plug back in: 2 cos [[π|4]] − √{2} = 2 · [[√{2}|2]] − √{2} = √{2} − √{2} = 0.'
- do: 'Collect every angle from both factors, in order around the circle: 0, [[π|4]], π, [[7π|4]].'
  because: Each of the four makes one factor zero, so each makes the equation true. Dropping a factor's list would drop answers.
a: |-
  t = 0 (0°)
  t = [[π|4]] (45°)
  t = π (180°)
  t = [[7π|4]] (315°)
check: 'Plug each answer into the original equation. At t = 0: sin 0 = 0 and √{2} sin 0 = 0. At t = [[π|4]]: sin [[π|2]] = 1 and √{2} · [[√{2}|2]] = [[2|2]] = 1. At t = π: sin 2π = 0 and √{2} sin π = 0. At t = [[7π|4]]: 2t = [[7π|2]], one full lap past [[3π|2]], so sin [[7π|2]] = sin [[3π|2]] = −1, and √{2} · (−[[√{2}|2]]) = −1. The graph agrees: y = sin 2t and y = √{2} sin t cross exactly four times in one lap, at these four angles.'
visuals:
- kind: area
  params:
    rows:
    - sin t
    cols:
    - "2 cos t"
    - −√{2}
    cells:
    - - "2 sin t cos t"
      - −√{2} sin t
  caption: The shared piece sin t runs down the side, and the two cells add up to the left side of step 3, so sin t (2 cos t − √{2}) is the same thing written as a product.
- kind: graph
  params:
    fn: sin
    A: 1
    w: 2
    phi: 0
    B: 0
    xr:
    - 0
    - 6.283185307179586
    yr:
    - -1.6
    - 1.6
    compare:
      fn: sin
      A: 1.4142135623730951
      w: 1
      phi: 0
      B: 0
    points:
    - - 0
      - 0
      - "0"
    - - 0.7853981633974483
      - 1
      - '[[π|4]]'
    - - 3.141592653589793
      - 0
      - π
    - - 5.497787143782138
      - -1
      - '[[7π|4]]'
  caption: The solid y = sin 2t and the dashed y = √{2} sin t cross at the four answers; the crossing drawn at the right edge, 2π, is left out by the < sign, since 2π names the same point of the circle as 0.
id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/example
```

## The trap

Dividing both sides by sin t (or cos t) to make the equation shorter. It looks harmless, but wherever sin t = 0 that is a division by 0, and those angles are answers: dividing sin 2t = sin t by sin t loses t = 0 and t = π. Subtract instead, factor sin t out, and give sin t = 0 its own small equation.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw each side as a graph over one lap: y = sin 2t is the solid curve and y = sin t the dashed one. Every place they cross with 0 ≤ t < 2π is an answer, and there are four such crossings; the crossing drawn at 2π is left out by the < sign. Two of the four sit on the horizontal axis, at 0 and π, where both heights are 0. Those are the angles where sin t = 0, the very ones that dividing by sin t cannot see.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      compare:
        fn: sin
        A: 1
        w: 1
        phi: 0
        B: 0
      points:
      - - 0
        - 0
        - "0"
      - - 3.141592653589793
        - 0
        - π
    caption: 'The crossings at 0 and π lie on the axis, where sin t = 0: factoring keeps them, and dividing by sin t throws them away.'
- label: As a story
  text: 'A paycheck is the hours worked times the pay per hour. If a paycheck shows 0 dollars, then the hours were 0 or the pay per hour was 0, and you must look at both to know which. In sin t (2 cos t − 1) = 0, sin t plays the hours and 2 cos t − 1 plays the pay: either one being 0 gives its own set of answers. Dividing by sin t is like assuming the hours were not 0 without checking, so you miss every case where they were.'
- label: The same trap in plain algebra
  text: 'Solve x² = x. Dividing both sides by x gives x = 1, and the answer x = 0 is gone, even though 0² = 0. Subtracting instead gives x² − x = 0, so x(x − 1) = 0, and x = 0 or x = 1. The equation sin 2t = sin t has the same shape once it is rewritten as 2 sin t cos t = sin t: sin t plays the part of x, and dividing by it loses the angles where it is 0.'
- label: Why it must be true
  text: 'Suppose A · B = 0 and A is not 0. Then you may divide both sides by A and get B = [[0|A]] = 0. So if one factor is not 0, the other must be: one of them is always 0. That division was allowed only because A was not 0. Division by 0 has no answer, since 6 ÷ 0 would need a number that gives 6 when multiplied by 0, and none does. At t = 0 and t = π, sin t is 0, so dividing by sin t is not allowed there, and the answers at those angles would vanish.'
  visual:
    kind: divzero
    params:
      "n": 6
    caption: Six shared among 3, 2 or 1 groups works, but shared among 0 groups has no answer, which is why dividing by sin t is safe only where sin t is not 0, and the angles where it is 0 need a check of their own.
- label: As a rule of thumb
  text: Move, don't divide. Whatever you feel like dividing both sides by, factor it out instead and give it its own small equation. A plain number such as 2 or √{3} may be divided away, because it is never 0.
  visual:
    kind: note
    params:
      lines:
      - Move, don't divide.
      - sin 2t = sin t
      - "2 sin t cos t − sin t = 0"
      - sin t (2 cos t − 1) = 0
      - sin t = 0 or cos t = [[1|2]]
      - "0 ≤ t < 2π: t = 0, [[π|3]], π, [[5π|3]]"
    caption: Each line keeps both sides equal without dividing, so all four answers survive to the last line.
```

## Ways to say and write it

```quarry-forms
words: 'Say: sine of two t equals sine of t, for t from zero up to, but not including, two pi.'
sentence: Find every angle t in one lap, from 0 up to but not including 2π, at which the sine of twice the angle equals the sine of the angle.
math:
- sin 2t = sin t, with 0 ≤ t < 2π
- sin 2t = sin t, with t in [0, 2π)
- '{t | 0 ≤ t < 2π and sin 2t = sin t} = {0, [[π|3]], π, [[5π|3]]}'
- sin t (2 cos t − 1) = 0, so sin t = 0 or cos t = [[1|2]]
- 'Graph words: the values of t in one lap where the graphs of y = sin 2t and y = sin t cross'
analogy: Like asking when, during one turn of the slow Ferris wheel, the slow rider and the fast rider are at the same height.
visual:
  kind: number_line
  params:
    lo: 0
    hi: 6.283185307179586
    lo_closed: true
    hi_closed: false
    hi_label: "2π"
    marks:
    - - 1.0471975511965976
      - '[[π|3]]'
    - - 3.141592653589793
      - π
    - - 5.235987755982989
      - '[[5π|3]]'
  caption: The stretch is one lap, with 0 kept (filled dot) and 2π left out (open dot), and the answers to sin 2t = sin t are the left end, 0, and the three marked points.
```

## Strategy

```quarry-strategy
title: Solving an equation with a double angle
steps:
- 'Read: the answer is every angle t with 0 ≤ t < 2π that makes the two sides equal.'
- 'Rewrite: replace sin 2t with 2 sin t cos t. Replace cos 2t with the form that matches the rest of the equation: 1 − 2sin²t next to sine, 2cos²t − 1 next to cosine.'
- 'Move: add or subtract until one side is 0. Divide only by a plain number, never by sin t or cos t.'
- 'Factor: pull out the shared piece, such as sin t, or write u for the one function and factor the quadratic.'
- 'Split: set each factor equal to 0. Each small equation finds the angles that make that factor zero, which makes the whole side zero.'
- 'Read the circle: solve each small equation with the table. A value above 1 or below −1 has no angle.'
- 'Collect and check: list every angle once, in order, without 2π, and plug each one into the original equation.'
flow:
- ask: Is there a sin 2t?
  "yes": Replace it with 2 sin t cos t.
  "no": Go on.
- ask: Is there a cos 2t?
  "yes": Use 1 − 2sin²t if the rest of the equation is in sine, and 2cos²t − 1 if it is in cosine.
  "no": Go on.
- ask: Is one side already 0?
  "yes": Go on.
  "no": Add or subtract terms until it is. Do not divide by sin t or cos t.
- ask: Does every term share a piece such as sin t or cos t?
  "yes": 'Pull it out in front: 2 sin t cos t − sin t = sin t (2 cos t − 1).'
  "no": Write u for the one function and factor the quadratic, as in 2u² − u − 1 = (2u + 1)(u − 1).
- ask: Does a factor say sin t or cos t equals a number above 1 or below −1?
  "yes": 'That factor has no angle: cross it out and keep the others.'
  "no": Solve it on the unit circle.
- ask: Is the value 0, 1 or −1?
  "yes": 'Read the angle off an axis: the first six rows of the table.'
  "no": Find the reference angle α from the value without its sign, choose the two quadrants from the sign, and build the angles with α, π − α, π + α or 2π − α.
```

## Common mistakes

```quarry-counter
- wrong: Divide sin 2t = sin t by sin t to get 2 cos t = 1, so t = [[π|3]] or t = [[5π|3]], and stop.
  why: 'At t = 0 and t = π, sin t = 0, so the division was a division by 0 exactly there. Both angles are answers: at t = 0 both sides are 0, and at t = π the left side is sin 2π = 0 and the right side is sin π = 0. The shorter equation is false at both: 2 cos 0 = 2 and 2 cos π = −2, not 1.'
  right: 'Subtract instead: 2 sin t cos t − sin t = 0, so sin t (2 cos t − 1) = 0. Then sin t = 0 gives 0 and π, and cos t = [[1|2]] gives [[π|3]] and [[5π|3]]: four answers in all.'
- wrong: Rewrite sin 2t as 2 sin t, as if the 2 could slide out in front.
  why: The sine is not a number times 2t, so the 2 cannot be pulled out. At t = [[π|2]], sin 2t = sin π = 0, but 2 sin [[π|2]] = 2.
  right: Use the double-angle formula, sin 2t = 2 sin t cos t. At t = [[π|2]] it gives 2 · 1 · 0 = 0, which matches sin π = 0.
- wrong: Reach sin t (2 cos t − √{2}) = 0 and solve only 2 cos t − √{2} = 0, because sin t = 0 looks like it says nothing.
  why: Either factor being 0 makes the product 0, so each factor carries its own answers. Skipping sin t = 0 loses t = 0 and t = π.
  right: 'Solve every factor: sin t = 0 gives 0 and π, and cos t = [[√{2}|2]] gives [[π|4]] and [[7π|4]].'
- wrong: From sin t (2 cos t − 3) = 0, write cos t = [[3|2]] and hunt for its angle, or decide the whole equation has no answer.
  why: The value cos t is the x coordinate of a point on a circle of radius 1, so it is never above 1, and that factor gives no angle. The other factor is untouched by this.
  right: 'Cross out cos t = [[3|2]] and keep sin t = 0: the answers are t = 0 and t = π.'
- wrong: List 2π among the answers for 0 ≤ t < 2π, because sin 2t = sin t is true there.
  why: "2π is a full lap, the same spot as 0, and the < sign leaves it out; listing it counts one point twice."
  right: 'List 0 once and stop before 2π: the answers are 0, [[π|3]], π and [[5π|3]].'
```

## Tips

- Memory cue: **move, don't divide**. If you are about to divide both sides by something with t in it, subtract instead and factor that thing out.
- Dividing by a plain number such as 2 or √{3} is safe, because it is never 0. Only pieces that can be 0, such as sin t or cos t, are off limits.
- Check each answer in the original equation, not the factored one, so a slip in the rewriting or the factoring shows up.
- The graphs of the two sides meet once for each answer in the lap. For sin 2t = sin t they cross four times, so a list of two answers is a warning sign.
- Write the answers in order around the circle, from 0 toward 2π, so a factor whose angles never made it onto the list stands out.
- Before you factor, make sure one side is exactly 0. A factored side equal to 5 tells you nothing about either factor.
- When a factor asks for sin t or cos t above 1 or below −1, cross out that factor only; the other factors still give answers.

## Reminders

```quarry-remind
- skill: The double-angle formula for sine
  text: 'sin 2t = 2 sin t cos t. At t = [[π|6]]: sin [[π|3]] = [[√{3}|2]], and 2 · [[1|2]] · [[√{3}|2]] = [[√{3}|2]] too.'
- skill: The three forms of cos 2t
  text: 'cos 2t = cos²t − sin²t = 2cos²t − 1 = 1 − 2sin²t. At t = [[π|6]]: 1 − 2 · ([[1|2]])² = 1 − 2 · [[1|4]] = 1 − [[1|2]] = [[1|2]], which is cos [[π|3]].'
- skill: The zero-product property
  text: 'If two numbers multiply to 0, one of them is 0: x(x − 4) = 0 gives x = 0 or x = 4.'
- skill: Factoring out a shared piece
  text: 'Pull out what every term contains, then multiply back to check: 5x² − 10x = 5x(x − 2), since 5x · x − 5x · 2 = 5x² − 10x.'
- skill: Factoring a quadratic
  text: "2x² + x − 1 = (2x − 1)(x + 1); expanding gives 2x² + 2x − x − 1 = 2x² + x − 1."
- skill: Reading the unit circle
  text: 'On the unit circle, cos t is the x coordinate and sin t the y coordinate of the point at angle t: at t = [[π|2]] the point is (0, 1), so cos [[π|2]] = 0 and sin [[π|2]] = 1.'
- skill: Special values
  text: 'From the special triangles: sin [[π|6]] = [[1|2]], sin [[π|4]] = [[√{2}|2]], sin [[π|3]] = [[√{3}|2]]; cosine runs the same values backward, so cos [[π|6]] = [[√{3}|2]], cos [[π|4]] = [[√{2}|2]] and cos [[π|3]] = [[1|2]].'
- skill: Signs by quadrant
  text: 'All Students Take Calculus: all are positive in Quadrant I, sine in II, tangent in III, cosine in IV. So cos t < 0 in Quadrants II and III.'
- skill: An angle from its reference angle
  text: 'With reference angle α: Quadrant I is α, II is π − α, III is π + α, IV is 2π − α. For α = [[π|6]], Quadrant III gives π + [[π|6]] = [[7π|6]].'
- skill: Adding and subtracting fractions with π
  text: 'Write both over the same bottom first: π + [[π|4]] = [[4π|4]] + [[π|4]] = [[5π|4]].'
- skill: A full lap lands on the same spot
  text: 'Angles 2π apart end at the same point: [[7π|3]] = 2π + [[π|3]], so sin [[7π|3]] = sin [[π|3]] = [[√{3}|2]].'
- skill: One lap in interval notation
  text: '[0, 2π) means 0 ≤ t < 2π: the square bracket keeps 0, and the round one leaves out 2π, the same spot as 0.'
- skill: Dividing by zero
  text: 'Division by 0 has no answer: 6 ÷ 2 = 3 because 2 · 3 = 6, but no number times 0 gives 6.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: sin t = 0'
  q: Solve sin t = 0 for every t with 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle in one lap whose sine is 0.'
    because: Every equation in this lesson ends with small equations like this one, so this is the move the rest depends on.
  - do: Picture the unit circle, where sin t is the height, the y coordinate, of the point at angle t.
    because: That is what sine means on the unit circle.
  - do: 'Find the points of the circle with height 0: (1, 0) and (−1, 0), where the circle meets the horizontal axis.'
    because: A height of 0 means the point is neither above nor below the axis, and the circle meets that axis at only those two points.
  - do: 'Name their angles: (1, 0) is at t = 0, and (−1, 0) is half a lap around, at t = π.'
    because: The angle starts at the right end and turns counterclockwise, and half a lap is π.
  - do: Leave out 2π.
    because: A full lap, 2π, lands back on (1, 0), the same spot as 0, and the < sign in 0 ≤ t < 2π leaves it out. Listing it would count one point twice.
  a: |-
    t = 0 (0°)
    t = π (180°)
  check: 'Reading the points (1, 0) and (−1, 0): sin 0 = 0 and sin π = 0. Every other point of the circle is above or below the axis, so no other angle in the lap has sine 0.'
  visuals:
  - kind: unit_circle
    params:
      deg: 0
      coords: false
    caption: At t = 0 the point sits on the horizontal axis, so its height, sin t, is 0.
  - kind: unit_circle
    params:
      deg: 180
      coords: false
    caption: Half a lap later, at t = π, the point is on the axis again, so sin π = 0.
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/ladder/rung-1-almost-trivial-sin-t-0
- title: 'rung 2: a product equal to zero, sin 2t = 0'
  q: Solve sin 2t = 0 for every t with 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle in one lap at which the sine of the double angle is 0.'
    because: The answer is a list of angles t, and the double angle 2t is only a stop along the way.
  - do: 'Rewrite with the double-angle formula: 2 sin t cos t = 0.'
    because: Now only the angle t appears, so the unit circle can answer.
  - do: 'Divide both sides by 2: sin t cos t = 0.'
    because: Dividing is safe here because 2 is never 0. The danger is dividing by something that can be 0, such as sin t.
  - do: 'Split: sin t = 0 or cos t = 0.'
    because: If two numbers multiply to 0, one of them is 0, so each small equation finds the angles that make one factor zero.
  - do: 'Solve sin t = 0: t = 0 or t = π.'
    because: 'This is rung 1, the table''s first row. Plug back in: sin 0 = 0 and sin π = 0, so the product sin t cos t is 0 at both.'
  - do: 'Solve cos t = 0: cos t is the x coordinate, which is 0 at the top (0, 1) and the bottom (0, −1), so t = [[π|2]] or t = [[3π|2]].'
    because: 'Those are the only points of the circle on the vertical axis (the table''s row for cos t = 0). Plug back in: cos [[π|2]] = 0 and cos [[3π|2]] = 0.'
  - do: 'Collect all four, in order: 0, [[π|2]], π, [[3π|2]].'
    because: Each makes one factor zero, so each makes the product, and with it sin 2t, zero.
  a: |-
    t = 0 (0°)
    t = [[π|2]] (90°)
    t = π (180°)
    t = [[3π|2]] (270°)
  check: 'Double each answer: 2t is 0, π, 2π and 3π. Each of those ends on the horizontal axis (2π is a full lap, and 3π is a full lap plus π), where the sine is 0. A second way to see that none is missing: as t runs over one lap, 2t runs over two laps, from 0 up to 4π, and in two laps the sine is 0 only at 0, π, 2π and 3π; halving those gives the same four angles.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      points:
      - - 0
        - 0
        - "0"
      - - 1.5707963267948966
        - 0
        - '[[π|2]]'
      - - 3.141592653589793
        - 0
        - π
      - - 4.71238898038469
        - 0
        - '[[3π|2]]'
    caption: The curve y = sin 2t crosses the axis four times in one lap, at the four answers, because the double angle goes around the circle twice.
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/ladder/rung-2-a-product-equal-to-zero-sin-2t-0
- title: 'rung 3: the shared piece is cos t'
  q: Solve sin 2t = √{3} cos t for every t with 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle in one lap at which sin 2t equals √{3} cos t.'
    because: Here the piece every term will share is cos t, not sin t, so watch which function appears in both terms.
  - do: 'Rewrite with the double-angle formula: 2 sin t cos t = √{3} cos t.'
    because: Both sides now use the angle t alone.
  - do: 'Subtract √{3} cos t from both sides: 2 sin t cos t − √{3} cos t = 0.'
    because: This puts 0 on one side. Dividing by cos t instead would lose the angles where cos t = 0.
  - do: 'Factor out cos t: cos t (2 sin t − √{3}) = 0.'
    because: Both terms contain cos t. Multiplying back gives 2 sin t cos t − √{3} cos t, the line above.
  - do: 'Split: cos t = 0 or 2 sin t − √{3} = 0.'
    because: If two numbers multiply to 0, one of them is 0, so each small equation finds the angles that make one factor zero.
  - do: 'Solve cos t = 0: t = [[π|2]] or t = [[3π|2]].'
    because: 'The x coordinate is 0 only at the top and the bottom of the circle (the table''s row for cos t = 0). Plug back in: cos [[π|2]] = 0 and cos [[3π|2]] = 0, so the product is 0 at both.'
  - do: 'Solve 2 sin t − √{3} = 0: add √{3}, then divide by 2, to get sin t = [[√{3}|2]].'
    because: Adding undoes the subtracting, and dividing undoes the multiplying by 2. Dividing by 2 is safe, because 2 is never 0.
  - do: 'Find the angles: sin [[π|3]] = [[√{3}|2]], so the reference angle is α = [[π|3]]. The value is positive, so t is in Quadrant I or II: t = [[π|3]] or t = π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]].'
    because: 'Sine, the height, is positive on the top half of the circle, and an angle in Quadrant II with reference angle α is π − α (the table''s row for sin t between 0 and 1). Plug back in: 2 sin [[2π|3]] − √{3} = 2 · [[√{3}|2]] − √{3} = 0.'
  - do: 'Collect all four, in order: [[π|3]], [[π|2]], [[2π|3]], [[3π|2]].'
    because: Each makes one of the two factors zero, and each angle is listed once.
  a: |-
    t = [[π|3]] (60°)
    t = [[π|2]] (90°)
    t = [[2π|3]] (120°)
    t = [[3π|2]] (270°)
  check: 'Plug each answer into the original equation. At t = [[π|3]]: sin [[2π|3]] = [[√{3}|2]] and √{3} · cos [[π|3]] = √{3} · [[1|2]] = [[√{3}|2]]. At t = [[2π|3]]: sin [[4π|3]] = −[[√{3}|2]] and √{3} · cos [[2π|3]] = √{3} · (−[[1|2]]) = −[[√{3}|2]]. At t = [[π|2]]: sin π = 0 and √{3} · 0 = 0. At t = [[3π|2]]: sin 3π = 0, since 3π is a full lap plus π, and √{3} · 0 = 0.'
  visuals:
  - kind: unit_circle
    params:
      deg: 60
    caption: At [[π|3]], which is 60°, the height of the point, sin t, is [[√{3}|2]].
  - kind: unit_circle
    params:
      deg: 120
    caption: Its mirror image across the vertical axis, at [[2π|3]], which is 120°, has the same height, so sin [[2π|3]] = [[√{3}|2]] as well.
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/ladder/rung-3-the-shared-piece-is-cos-t
- title: 'rung 4: a negative value sends you to the left half'
  q: Solve sin 2t + √{3} sin t = 0 for every t with 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle in one lap at which sin 2t + √{3} sin t equals 0.'
    because: The 0 on the right is already in place, which is the setup factoring needs.
  - do: 'Rewrite with the double-angle formula: 2 sin t cos t + √{3} sin t = 0.'
    because: Now only the angle t appears, and since one side is already 0 there is nothing to move.
  - do: 'Factor out sin t: sin t (2 cos t + √{3}) = 0.'
    because: Both terms contain sin t. Multiplying back gives 2 sin t cos t + √{3} sin t, the line above.
  - do: 'Split: sin t = 0 or 2 cos t + √{3} = 0.'
    because: If two numbers multiply to 0, one of them is 0.
  - do: 'Solve sin t = 0: t = 0 or t = π.'
    because: 'The height is 0 only at the two ends of the horizontal axis (the table''s first row). Plug back in: sin 0 = 0 and sin π = 0.'
  - do: 'Solve 2 cos t + √{3} = 0: subtract √{3}, then divide by 2, to get cos t = −[[√{3}|2]].'
    because: Subtracting undoes the adding, and dividing undoes the multiplying by 2. Dividing by 2 is safe.
  - do: 'Find the reference angle from the value without its sign: cos [[π|6]] = [[√{3}|2]], so α = [[π|6]].'
    because: The reference angle is the angle between the point's ray and the horizontal axis, so it ignores the sign; the sign is used in the next step.
  - do: 'The value is negative, so t is in Quadrant II or III: t = π − [[π|6]] = [[5π|6]] or t = π + [[π|6]] = [[7π|6]].'
    because: 'The x coordinate is negative on the left half of the circle (All Students Take Calculus: cosine is positive only in I and IV). Quadrant II is π − α and Quadrant III is π + α (the table''s row for cos t between −1 and 0), and π − [[π|6]] = [[6π|6]] − [[π|6]] = [[5π|6]]. Plug back in: 2 cos [[5π|6]] + √{3} = 2 · (−[[√{3}|2]]) + √{3} = −√{3} + √{3} = 0.'
  - do: 'Collect all four, in order: 0, [[5π|6]], π, [[7π|6]].'
    because: Both factors gave answers, and each angle is listed once.
  a: |-
    t = 0 (0°)
    t = [[5π|6]] (150°)
    t = π (180°)
    t = [[7π|6]] (210°)
  check: 'Plug each answer into the original equation. At t = [[5π|6]]: sin [[5π|3]] = −[[√{3}|2]] and √{3} sin [[5π|6]] = √{3} · [[1|2]] = [[√{3}|2]], which add to 0. At t = [[7π|6]]: [[7π|3]] is one full lap past [[π|3]], so sin [[7π|3]] = [[√{3}|2]], and √{3} sin [[7π|6]] = √{3} · (−[[1|2]]) = −[[√{3}|2]], which add to 0. At t = 0 and t = π both terms are 0, since sin 0, sin 2π and sin π are all 0.'
  visuals:
  - kind: quadrants
    params: {}
    caption: Cosine is negative in Quadrants II and III, the left half, so cos t = −[[√{3}|2]] has one answer in each.
  - kind: unit_circle
    params:
      deg: 150
    caption: At [[5π|6]], which is 150°, the point is left of the vertical axis, and its x coordinate is −[[√{3}|2]].
  - kind: unit_circle
    params:
      deg: 210
    caption: At [[7π|6]], which is 210°, the point is below the axis and still left of it, with the same x coordinate, −[[√{3}|2]].
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/ladder/rung-4-a-negative-value-sends-you-to-the-left-half
- title: 'rung 5: one factor has no answers'
  q: Solve sin 2t = 3 sin t for every t with 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle in one lap at which sin 2t equals 3 sin t.'
    because: The answer is a list of angles, and it may turn out shorter than in the earlier rungs.
  - do: 'Rewrite with the double-angle formula: 2 sin t cos t = 3 sin t.'
    because: Both sides now use the angle t alone.
  - do: 'Subtract 3 sin t from both sides: 2 sin t cos t − 3 sin t = 0.'
    because: This puts 0 on one side without dividing by sin t.
  - do: 'Factor out sin t: sin t (2 cos t − 3) = 0.'
    because: Both terms contain sin t, and multiplying back gives the line above.
  - do: 'Split: sin t = 0 or 2 cos t − 3 = 0.'
    because: If two numbers multiply to 0, one of them is 0.
  - do: 'Solve sin t = 0: t = 0 or t = π.'
    because: 'The table''s first row. Plug back in: sin 0 = 0 and sin π = 0, so the left side, sin t (2 cos t − 3), is 0 at both.'
  - do: 'Solve 2 cos t − 3 = 0: add 3, then divide by 2, to get cos t = [[3|2]], which is 1.5.'
    because: Adding undoes the subtracting, and dividing undoes the multiplying by 2.
  - do: 'Cross out this factor: no angle has cos t = [[3|2]].'
    because: 'The value cos t is the x coordinate of a point on a circle of radius 1, so it is never more than 1 (the table''s last row). Plug in the largest value cos t ever reaches, 1, at t = 0: 2 · 1 − 3 = −1, still not 0.'
  - do: 'Keep the answers from the other factor: 0 and π.'
    because: A factor with no answers takes nothing away from the other factor.
  a: |-
    t = 0 (0°)
    t = π (180°)
  check: 'Plug in: at t = 0, sin 0 = 0 and 3 sin 0 = 0; at t = π, sin 2π = 0 and 3 sin π = 0. The graph agrees: in one lap the solid y = sin 2t and the dashed y = 3 sin t meet only at 0 and π.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -3.5
      - 3.5
      compare:
        fn: sin
        A: 3
        w: 1
        phi: 0
        B: 0
      points:
      - - 0
        - 0
        - "0"
      - - 3.141592653589793
        - 0
        - π
    caption: The solid y = sin 2t and the dashed y = 3 sin t meet only at 0 and π for 0 ≤ t < 2π (the meeting drawn at the right edge, 2π, is left out by the < sign), because the factor 2 cos t − 3 is never 0.
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/ladder/rung-5-one-factor-has-no-answers
- title: 'rung 6: genuinely hard, cos 2t and a quadratic'
  q: Solve cos 2t + sin t = 0 for every t with 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle in one lap at which cos 2t + sin t equals 0.'
    because: One side is already 0, so the work is to turn the other side into factors.
  - do: 'Pick the form of cos 2t that uses sine, 1 − 2sin²t, and put it in: 1 − 2sin²t + sin t = 0.'
    because: The rest of the equation is in sin t, so this form makes everything one function. The form 2cos²t − 1 would leave cos²t beside sin t, a mix you would have to convert anyway.
  - do: 'Multiply both sides by −1 and order the terms by power: 2sin²t − sin t − 1 = 0.'
    because: Multiplying both sides by the same number keeps them equal, and −1 · 0 is still 0. A positive squared term first is the shape you factor in algebra.
  - do: 'Write u for sin t: 2u² − u − 1 = 0.'
    because: One letter in place of sin t shows the plain quadratic underneath.
  - do: 'Factor: (2u + 1)(u − 1) = 0.'
    because: 'The first terms must multiply to 2u² and the last terms to −1. Expanding checks the middle term: 2u · u = 2u², 2u · (−1) = −2u, 1 · u = u and 1 · (−1) = −1, which add to 2u² − u − 1, as the area picture shows.'
  - do: 'Split and put sin t back: 2 sin t + 1 = 0 or sin t − 1 = 0, so sin t = −[[1|2]] or sin t = 1.'
    because: If two numbers multiply to 0, one of them is 0. For the first, subtract 1 and divide by 2; for the second, add 1.
  - do: 'Solve sin t = 1: the height is 1 only at the top of the circle, so t = [[π|2]].'
    because: 'The table''s row for sin t = 1. Plug back in: sin [[π|2]] − 1 = 1 − 1 = 0.'
  - do: 'Solve sin t = −[[1|2]]: sin [[π|6]] = [[1|2]], so α = [[π|6]]. The value is negative, so t is in Quadrant III or IV: t = π + [[π|6]] = [[7π|6]] or t = 2π − [[π|6]] = [[11π|6]].'
    because: 'The height is negative on the bottom half of the circle (the table''s row for sin t between −1 and 0). Over a common bottom, [[6π|6]] + [[π|6]] = [[7π|6]] and [[12π|6]] − [[π|6]] = [[11π|6]]. Plug back in: 2 · (−[[1|2]]) + 1 = −1 + 1 = 0.'
  - do: 'Collect all three, in order: [[π|2]], [[7π|6]], [[11π|6]].'
    because: Every factor has been solved, and each angle is listed once.
  a: |-
    t = [[π|2]] (90°)
    t = [[7π|6]] (210°)
    t = [[11π|6]] (330°)
  check: 'Plug each answer into the original equation. At t = [[π|2]]: cos π + sin [[π|2]] = −1 + 1 = 0. At t = [[7π|6]]: [[7π|3]] is one full lap past [[π|3]], so cos [[7π|3]] = [[1|2]], and sin [[7π|6]] = −[[1|2]]; they add to 0. At t = [[11π|6]]: [[11π|3]] is one full lap past [[5π|3]], so cos [[11π|3]] = [[1|2]], and sin [[11π|6]] = −[[1|2]]; they add to 0.'
  visuals:
  - kind: area
    params:
      rows:
      - "2u"
      - "1"
      cols:
      - u
      - −1
      cells:
      - - "2u²"
        - −2u
      - - u
        - −1
    caption: The four cells, 2u², −2u, u and −1, add up to 2u² − u − 1, so (2u + 1)(u − 1) is the right factoring.
  - kind: graph
    params:
      fn: cos
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      compare:
        fn: sin
        A: -1
        w: 1
        phi: 0
        B: 0
      points:
      - - 1.5707963267948966
        - -1
        - '[[π|2]]'
      - - 3.665191429188092
        - 0.5
        - '[[7π|6]]'
      - - 5.759586531581287
        - 0.5
        - '[[11π|6]]'
    caption: Moving sin t to the other side gives cos 2t = −sin t, and the solid y = cos 2t meets the dashed y = −sin t three times in one lap, touching at their lowest point, −1, at [[π|2]].
  id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/ladder/rung-6-genuinely-hard-cos-2t-and-a-quadratic
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/flash/why-must-one-side-be-0
  q: Why must one side be 0 before you split the equation into factors?
  a: |-
    If factors multiply to 0, one of them is 0 (the zero-product property), so each factor gives its own answers.
    Factors that multiply to 5 could be 1 and 5, or 2 and 2.5, so you cannot say what either one is.
- id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/flash/what-goes-wrong-if-you-divide
  q: What goes wrong if you divide both sides of sin 2t = sin t by sin t?
  a: |-
    You lose t = 0 and t = π, the moments when both Ferris wheel riders are level with the centers.
    At those angles sin t = 0, so you divided by 0. Both sides equal 0 there, so they are true answers.
    Subtract instead, factor out sin t, and solve sin t = 0 on its own.
- id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/flash/in-cos-2t-cos-t
  q: In cos 2t = cos t, which form of cos 2t do you use, and why?
  a: "2cos²t − 1, because the rest of the equation is in cosine.\nThen only cos t appears: 2cos²t − cos t − 1 = 0.\nThat factors as (2cos t + 1)(cos t − 1) = 0."
- id: trigonometry/double-angle-and-half-angle-formulas/equations-with-a-double-angle/flash/in-sin-2t-cos-t
  q: In sin 2t = cos t, rewrite the double angle, move every term to one side, and factor. Which two small equations are left?
  a: "2 sin t cos t − cos t = 0, so cos t (2 sin t − 1) = 0.\ncos t = 0 or sin t = [[1|2]].\nThe shared piece here is cos t: factor it out, never divide by it."
```
