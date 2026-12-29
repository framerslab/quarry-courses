---
id: de09e5d9-22cb-5094-9a5d-cc977599dd29
slug: solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn
title: Solving sin t = c, cos t = c and tan t = c on one turn
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Solving sin t = c, cos t = c and tan t = c on one turn

## In plain words

Until now you went forward, from an angle to its sine. Now you go backward. You are given the sine, a number c such as −[[1|2]], and you want every angle on one turn that has it. Picture a Ferris wheel seat and its height above the hub, where below the hub counts as negative. On one ride round, the seat passes each height twice, once going up and once coming down; only the top and the bottom are passed once. Two moves find both spots. The size of c, with its sign dropped, points to a small first quadrant angle called the reference angle. The sign of c picks the two quadrants. Then you place the reference angle in each of them.

## Picture

```quarry-visual
kind: quadrants
params: {}
caption: 'When the equation has answers and none sits on an axis, find the sign of c for your function: exactly two quadrants show it, and one answer lives in each.'
```

![When the equation has answers and none sits on an axis, find the sign of c for your function: exactly two quadrants show it, and one answer lives in each.](./assets/diagrams/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn-picture-1.svg)

## Why it works

On the unit circle, the points with reference angle α form a family of four, one in each quadrant. Each is a mirror image of the Quadrant I point: flipped across the y-axis, across the x-axis, or across both. A mirror never changes a distance, so all four points have coordinates of the same sizes, and so the same size of sine, cosine and tangent. Only the signs differ. That is why the size of c fixes α and the sign of c picks the quadrants. Each sign shows up in exactly two quadrants, so most values of c give exactly two answers.

## The rule

For 0 ≤ t < 2π, when c is not an axis value and the function can reach it: the **size** of c gives the reference angle α, the table angle whose sine, cosine or tangent has that size; the **sign** of c gives the two quadrants where that function has that sign; the answers are α in I, π − α in II, π + α in III and 2π − α in IV. The axis values, 0, 1 and −1 for sine and cosine and 0 for tangent, put the answers on the axes instead, and sine and cosine have no answer when c is above 1 or below −1.

## How to do it

1. Get the function alone on one side: sin t = c, cos t = c or tan t = c.
2. Say what the question asks: every angle t with 0 ≤ t < 2π whose sine (or cosine, or tangent) equals c.
3. Rule out the special cases. For sine or cosine, c > 1 or c < −1 has no solution. If c is 0, or 1 or −1 for sine and cosine, the answers sit on the axes: read them off the circle, check them and stop.
4. Drop the sign of c and find that size in your function's column of the table. The angle at the start of that row is the reference angle α.
5. Use the sign of c and All Students Take Calculus to pick the two quadrants where your function has that sign.
6. Place α in each of those quadrants: α in I, π − α in II, π + α in III, 2π − α in IV. Rewrite π or 2π with the same bottom as α, then combine the tops.
7. Check: put each answer back into the original equation. Name its quadrant and reference angle, read the size from the table, attach that quadrant's sign, and confirm you get c.

## Table

```quarry-table
head:
- reference angle α
- in degrees
- sin α
- cos α
- tan α
rows:
- - '[[π|6]]'
  - "30°"
  - '[[1|2]]'
  - '[[√{3}|2]]'
  - '[[√{3}|3]], also written [[1|√{3}]]'
- - '[[π|4]]'
  - "45°"
  - '[[√{2}|2]]'
  - '[[√{2}|2]]'
  - "1"
- - '[[π|3]]'
  - "60°"
  - '[[√{3}|2]]'
  - '[[1|2]]'
  - √{3}
```

## Worked example

```quarry-example
title: 'Worked example: cos t = −[[√{3}|2]] on one turn'
q: Solve cos t = −[[√{3}|2]] for 0 ≤ t < 2π. Give exact answers.
steps:
- do: 'Say what it asks: which angles t, from 0 up to but not including 2π, put the point of the unit circle at x = −[[√{3}|2]], a little less than 1 unit left of the center?'
  because: Cosine is the x coordinate. We know the output, so we are looking for every input angle that produces it.
- do: 'Check the special cases: −[[√{3}|2]] is about −0.87, between −1 and 1, and it is not 0, 1 or −1.'
  because: Outside −1 to 1 there would be no solution, and 0, 1 or −1 would put the answers on the axes. Neither happens, so the main method applies.
- do: 'Drop the sign: the size is [[√{3}|2]]. In the cos α column of the table, [[√{3}|2]] sits in the [[π|6]] row, so the reference angle is α = [[π|6]].'
  because: All four mirror points with reference angle [[π|6]] have a cosine of size [[√{3}|2]]; the table names the Quadrant I one.
- do: c is negative, and cosine is negative in Quadrants II and III.
  because: 'All Students Take Calculus: cosine is positive only in I (All) and IV (Calculus), so it is negative in II and III, left of the y-axis.'
- do: 'Quadrant II: t = π − [[π|6]] = [[6π|6]] − [[π|6]] = [[5π|6]], which is 150°.'
  because: 'A Quadrant II angle stops short of a half turn by α. Writing π as [[6π|6]] gives one bottom, so the tops subtract: 6 − 1 = 5.'
- do: 'Quadrant III: t = π + [[π|6]] = [[6π|6]] + [[π|6]] = [[7π|6]], which is 210°.'
  because: 'A Quadrant III angle goes past a half turn by α: 6 + 1 = 7.'
- do: Both answers lie between 0 and 2π = [[12π|6]], so both are solutions on one turn.
  because: The question asks only for angles on this turn, and 5 and 7 are both less than 12.
a: |-
  t = [[5π|6]]
  t = [[7π|6]]
check: 'Put each answer back. [[5π|6]] is in Quadrant II with reference angle [[π|6]], and cosine is negative there, so cos [[5π|6]] = −[[√{3}|2]]. [[7π|6]] is in Quadrant III with reference angle [[π|6]], cosine negative again, so cos [[7π|6]] = −[[√{3}|2]]. A second way: the points are (−[[√{3}|2]], [[1|2]]) and (−[[√{3}|2]], −[[1|2]]), mirror images across the x-axis, and both x coordinates are −[[√{3}|2]].'
visuals:
- kind: explorer
  name: exact-chain
  params:
    fn: cos
    deg: 150
  caption: 'The chain for cos 150°, which is [[5π|6]]: Quadrant II, reference angle 30°, a negative sign, value −[[√{3}|2]].'
- kind: explorer
  name: exact-chain
  params:
    fn: cos
    deg: 210
  caption: 'The chain for cos 210°, which is [[7π|6]]: Quadrant III, reference angle 30°, a negative sign, value −[[√{3}|2]].'
id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/example
```

## The trap

Stopping at the table. The table gives only the size of c, so answering t = [[π|6]] to sin t = −[[1|2]] loses the sign: sin [[π|6]] is +[[1|2]]. After the table, always pick the two quadrants from the sign of c, write an angle in each, and put both answers back into the equation.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the unit circle and a horizontal line at height c. Each place the line meets the circle is a point whose sine is c, so its angle is an answer. A horizontal line at a height strictly between −1 and 1 meets the circle at two points, one on each side of the y-axis, mirror images of each other. For cos t = c, use a vertical line at x = c instead: for c strictly between −1 and 1, two points, one above and one below the x-axis. A line touching the circle at its very top or bottom, or at its far left or right, meets it once, and a line beyond the circle misses it.'
  visual:
    kind: explorer
    name: unit-circle
    params:
      deg: 210
    caption: 'Start at 210°, then pick 330°: sin reads −[[1|2]] both times, while the point moves from the left half of the circle to the right half.'
- label: As a story
  text: 'You ride a Ferris wheel. Your seat starts level with the hub, on the right, 1 unit from it. As the wheel turns, the seat''s height above the hub is the sine of the angle turned; below the hub counts as negative. You want a photo when you are [[1|2]] unit below the hub. On one ride round you reach that height twice: once sinking on the left side, once rising on the right side. The first time you are [[π|6]] past the half turn, at [[7π|6]]. The second time you are [[π|6]] short of the full turn, at [[11π|6]]. One small angle, [[π|6]], places both photos.'
- label: As a rule of thumb
  text: 'Size picks the angle, sign picks the quadrants. First check two things: c is not an axis value (0 for all three, 1 or −1 for sine and cosine), and for sine and cosine c lies between −1 and 1. Then find the size of c in the table to get α. Use the sign of c with All Students Take Calculus to get two quadrants. Write the angle for each of those quadrants, then put both answers back into the equation.'
  visual:
    kind: note
    params:
      lines:
      - 'Size picks the angle: find the size of c in the table, read α.'
      - 'Sign picks the quadrants: All Students Take Calculus.'
      - 'Quadrant I: t = α'
      - 'Quadrant II: t = π − α'
      - 'Quadrant III: t = π + α'
      - 'Quadrant IV: t = 2π − α'
      - Put each answer back into the equation.
    caption: 'The whole method on one card: two lookups, then one formula per quadrant.'
- label: Why it must be true
  text: Take the Quadrant I point at angle α, at (x, y). Flip it across the y-axis to get (−x, y), the point at π − α. Flip it across the x-axis to get (x, −y), the point at 2π − α. Flip it both ways to get (−x, −y), the point at π + α. All four have coordinates of the same sizes, so their sines, cosines and tangents have the same sizes; only the signs change. No other point on the circle has coordinates of those sizes, so every answer off the axes comes from this family, and the sign of c says which two members. Answers on the axes, for c = 0, or c = 1 or −1 with sine and cosine, sit in no quadrant and are read straight off the circle.
- label: With numbers
  text: 'The picture lists the four angles with reference angle [[π|6]] and the sine of each. Every output has size [[1|2]]; only the sign changes. Solving sin t = −[[1|2]] means starting in the output row: the two cells holding −[[1|2]] sit under [[7π|6]] and [[11π|6]], the Quadrant III and Quadrant IV angles. Those are the answers, and sin t = [[1|2]] gets the other two, [[π|6]] and [[5π|6]].'
  visual:
    kind: fntable
    params:
      in: t
      out: sin t
      x:
      - '[[π|6]]'
      - '[[5π|6]]'
      - '[[7π|6]]'
      - '[[11π|6]]'
      "y":
      - '[[1|2]]'
      - '[[1|2]]'
      - −[[1|2]]
      - −[[1|2]]
      solve: −[[1|2]]
    caption: 'Solving reads the table upward: the two −[[1|2]] cells in the output row point up to [[7π|6]] and [[11π|6]].'
```

## Ways to say and write it

```quarry-forms
words: 'Sine of t equals c, for t from zero up to but not including two pi: find every such t.'
sentence: A solution on one turn of sin t = c is an angle t with 0 ≤ t < 2π whose sine equals c. When c lies strictly between −1 and 1 and is not 0, the size of c gives the reference angle and the sign of c gives the two quadrants.
math:
- sin t = c, 0 ≤ t < 2π
- t in [0, 2π)
- '{t | sin t = c, 0 ≤ t < 2π}'
- 'sin t = −[[1|2]] on one turn: t = [[7π|6]] or t = [[11π|6]]'
- 'in degrees: sin t = −[[1|2]], 0° ≤ t < 360°: t = 210° or t = 330°'
- 'graph words: the t values where the line y = c meets one turn of the sine wave'
analogy: 'Like asking at which moments of one Ferris wheel ride your seat is at a given height: once on the way up, once on the way down.'
visual:
  kind: graph
  params:
    fn: sin
    A: 1
    w: 1
    phi: 0
    B: 0
    xr:
    - 0
    - 6.283185307179586
    yr:
    - -1.5
    - 1.5
    hlines:
    - -0.5
    points:
    - - 3.665191429188092
      - -0.5
      - '[[7π|6]]'
    - - 5.759586531581287
      - -0.5
      - '[[11π|6]]'
  caption: The wave is the height sin t as t runs over one turn; the line y = −[[1|2]] crosses it twice, at [[7π|6]] and [[11π|6]], the two answers.
```

## Strategy

```quarry-strategy
title: Solving a basic trigonometric equation on one turn
steps:
- Get sin t, cos t or tan t alone on one side.
- 'Check the special cases: no solution, or an axis value read off the circle.'
- The size of c gives the reference angle α from the table.
- The sign of c gives the two quadrants, by All Students Take Calculus.
- 'Write the answers: α in I, π − α in II, π + α in III, 2π − α in IV.'
- Put each answer back into the original equation.
flow:
- ask: Is sin t, cos t or tan t alone on one side?
  "yes": Go on.
  "no": Undo any adding or subtracting first, then any multiplying, until it stands alone.
- ask: Is it sine or cosine, with c > 1 or c < −1?
  "yes": 'Stop: there is no solution, because every point on the unit circle has coordinates from −1 to 1.'
  "no": Go on.
- ask: Is c equal to 0, or is it sine or cosine with c = 1 or c = −1?
  "yes": 'The answers sit on the axes: read them off the circle (for example, cos t = −1 gives only t = π), check them and stop.'
  "no": Go on.
- ask: With its sign dropped, is c in your function's column of the table?
  "yes": The angle in that row is the reference angle α.
  "no": The answers are not special angles; a calculator method later in this unit finishes such equations.
- ask: Is c positive?
  "yes": 'Sine: Quadrants I and II. Cosine: I and IV. Tangent: I and III.'
  "no": 'Sine: Quadrants III and IV. Cosine: II and III. Tangent: II and IV.'
```

## Going further

```quarry-parts
- title: 'Sine: sin t = c asks for a height'
  plain: 'Sine is the height of the point on the unit circle: positive above the x-axis, negative below it. So sin t = c asks for every point at height c. Above the axis that means Quadrants I and II; below it, Quadrants III and IV. Draw a horizontal line at height c across the circle. When c is strictly between −1 and 1, it meets the circle at two points, one on each side of the y-axis, like two riders at the same height on opposite sides of a Ferris wheel. At c = 1 or c = −1 it touches the circle once, at the top or the bottom, and past those values it misses the circle.'
  facts:
  - 'Sine is the y coordinate: the height of the point.'
  - "0 < c < 1: Quadrants I and II, so t = α and t = π − α."
  - '−1 < c < 0: Quadrants III and IV, so t = π + α and t = 2π − α.'
  - 'Axis values: sin t = 0 gives t = 0 and t = π; sin t = 1 gives only t = [[π|2]]; sin t = −1 gives only t = [[3π|2]].'
  - 'No solution when c > 1 or c < −1: no point on the unit circle is that high or that low.'
  - 'Pair check: the two answers add to π when 0 < c < 1 and to 3π when −1 < c < 0.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      hlines:
      - -0.7071067811865476
      points:
      - - 3.926990816987241
        - -0.7071067811865476
        - '[[5π|4]]'
      - - 5.497787143782138
        - -0.7071067811865476
        - '[[7π|4]]'
    caption: The wave is the height sin t as t runs over one turn; the line at height −[[√{2}|2]] crosses it twice, at [[5π|4]] and [[7π|4]], both below the x-axis.
  example:
    title: sin t = −[[√{2}|2]] on one turn
    q: Solve sin t = −[[√{2}|2]] for 0 ≤ t < 2π.
    steps:
    - do: 'Say what it asks: which angles t on one turn put the point at height −[[√{2}|2]], below the x-axis?'
      because: Sine is the height, so we know the output and look for every input angle that gives it.
    - do: '−[[√{2}|2]] is about −0.71: between −1 and 1, and not 0, 1 or −1.'
      because: So there are answers, and they do not sit on the axes.
    - do: 'Drop the sign: [[√{2}|2]] sits in the [[π|4]] row of the sin α column, so α = [[π|4]].'
      because: The size of c names the reference angle; the sign is handled next.
    - do: c is negative, and sine is negative in Quadrants III and IV.
      because: Below the x-axis every height is negative.
    - do: 'Quadrant III: t = π + [[π|4]] = [[4π|4]] + [[π|4]] = [[5π|4]].'
      because: 'A Quadrant III angle goes past a half turn by α; writing π as [[4π|4]] gives matching bottoms, so the tops add: 4 + 1 = 5.'
    - do: 'Quadrant IV: t = 2π − [[π|4]] = [[8π|4]] − [[π|4]] = [[7π|4]].'
      because: A Quadrant IV angle stops short of a full turn by α; 2π is [[8π|4]], and 8 − 1 = 7.
    a: |-
      t = [[5π|4]]
      t = [[7π|4]]
    check: 'Put each answer back. [[5π|4]] is in Quadrant III with reference angle [[π|4]], and sine is negative there, so sin [[5π|4]] = −[[√{2}|2]]. [[7π|4]] is in Quadrant IV with reference angle [[π|4]], sine negative again, so sin [[7π|4]] = −[[√{2}|2]]. Second way: [[5π|4]] + [[7π|4]] = [[12π|4]] = 3π, the sum two sine answers below the x-axis always have.'
    id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/parts/sine-sin-t-c-asks-for-a-height/example
  tips:
  - Sine answers sit at the same height, one left and one right of the y-axis; if your two answers are not mirror images like that, recheck the quadrants.
- title: 'Cosine: cos t = c asks for a left or right position'
  plain: 'Cosine is the x coordinate of the point: how far right of the center it sits, with left of the center counting as negative. So cos t = c asks for every point at that sideways position. Right of the y-axis means Quadrants I and IV; left of it means II and III. Draw a vertical line at x = c. When c is strictly between −1 and 1, it meets the circle at two points, one above and one below the x-axis, like the tip of a lamp post and its reflection in a still lake. At c = 1 or c = −1 it touches the circle once, at the far right or the far left, and past those values it misses the circle.'
  facts:
  - 'Cosine is the x coordinate: right of center is positive, left is negative.'
  - "0 < c < 1: Quadrants I and IV, so t = α and t = 2π − α."
  - '−1 < c < 0: Quadrants II and III, so t = π − α and t = π + α.'
  - 'Axis values: cos t = 0 gives t = [[π|2]] and t = [[3π|2]]; cos t = 1 gives only t = 0; cos t = −1 gives only t = π.'
  - 'No solution when c > 1 or c < −1: no point on the unit circle is that far right or left.'
  - 'Pair check: for c strictly between −1 and 1, the two answers add to 2π.'
  - 'Gotcha: cos t = 1 does not give 2π, because the turn stops short of 2π.'
  visual:
    kind: unit_circle
    params:
      deg: 60
      coords: true
      label: '[[π|3]]'
    caption: The point at [[π|3]] sits [[1|2]] to the right of center, so cos [[π|3]] = [[1|2]]; its mirror image below the x-axis, at [[5π|3]], sits [[1|2]] to the right as well.
  example:
    title: cos t = [[1|2]] on one turn
    q: Solve cos t = [[1|2]] for 0 ≤ t < 2π.
    steps:
    - do: 'Say what it asks: which angles t on one turn put the point [[1|2]] to the right of center?'
      because: Cosine is the x coordinate, so we know the output and look for every input angle that gives it.
    - do: '[[1|2]] is between −1 and 1 and is not 0, 1 or −1.'
      because: So there are answers, and they do not sit on the axes.
    - do: In the cos α column of the table, [[1|2]] sits in the [[π|3]] row, so α = [[π|3]].
      because: 'Read the cosine column, not the sine column: sin [[π|6]] is also [[1|2]], but that belongs to the other function.'
    - do: c is positive, and cosine is positive in Quadrants I and IV.
      because: 'All Students Take Calculus: All in I, Cosine in IV. Both sit right of the y-axis.'
    - do: 'Quadrant I: t = α = [[π|3]].'
      because: In Quadrant I the angle is the reference angle itself.
    - do: 'Quadrant IV: t = 2π − [[π|3]] = [[6π|3]] − [[π|3]] = [[5π|3]].'
      because: A Quadrant IV angle stops short of a full turn by α; 2π is [[6π|3]], and 6 − 1 = 5.
    a: |-
      t = [[π|3]]
      t = [[5π|3]]
    check: 'Put each answer back. cos [[π|3]] = [[1|2]] from the table. [[5π|3]] is in Quadrant IV with reference angle [[π|3]], and cosine is positive there, so cos [[5π|3]] = [[1|2]]. Second way: [[π|3]] + [[5π|3]] = [[6π|3]] = 2π, the sum two cosine answers always have.'
    id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/parts/cosine-cos-t-c-asks-for-a-left-or-right-position/example
  tips:
  - Cosine answers sit at the same left or right position, one above and one below the x-axis.
- title: 'Tangent: tan t = c asks for a steepness'
  plain: 'Tangent is the sine divided by the cosine: y divided by x. Think of it as the steepness of the spoke from the center to the point, like the slope of a ramp. It is positive where x and y have the same sign, Quadrants I and III, and negative where they differ, Quadrants II and IV. Unlike sine and cosine, tangent is not kept between −1 and 1: a spoke can be as steep as you like, so tan t = √{3} has answers. At [[π|2]] and [[3π|2]] the x coordinate is 0, and tangent does not exist.'
  facts:
  - Tangent is [[sin t|cos t]], the y coordinate divided by the x coordinate.
  - Its special values come from that division, for example tan [[π|3]] = [[√{3}|2]] ÷ [[1|2]] = √{3}; all three are in the table.
  - 'c > 0: Quadrants I and III, so t = α and t = π + α.'
  - 'c < 0: Quadrants II and IV, so t = π − α and t = 2π − α.'
  - 'Axis value: tan t = 0 gives t = 0 and t = π. tan t = 1 and tan t = −1 are not axis values: their reference angle is [[π|4]].'
  - 'Never an answer: [[π|2]] and [[3π|2]], where cos t = 0 and tangent does not exist.'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -4
      - 4
      hlines:
      - -1
      points:
      - - 2.356194490192345
        - -1
        - '[[3π|4]]'
      - - 5.497787143782138
        - -1
        - '[[7π|4]]'
      marks:
      - asymptotes
    caption: On one turn the line y = −1 meets the tangent graph twice, at [[3π|4]] and [[7π|4]]; at [[π|2]] and [[3π|2]] the graph breaks, because tangent does not exist there.
  example:
    title: tan t = −√{3} on one turn
    q: Solve tan t = −√{3} for 0 ≤ t < 2π.
    steps:
    - do: 'Say what it asks: which angles t on one turn have a tangent, y divided by x, equal to −√{3}?'
      because: We know the output of tangent and look for every input angle that gives it.
    - do: −√{3} is not 0, so it is not an axis value for tangent, and there is no size limit to check.
      because: Only tan t = 0 sits on the axes, and a division can give any number.
    - do: 'Drop the sign: √{3} sits in the [[π|3]] row of the tan α column, so α = [[π|3]].'
      because: At [[π|3]] the point has x = [[1|2]] and y = [[√{3}|2]], and [[√{3}|2]] ÷ [[1|2]] = √{3}.
    - do: c is negative, and tangent is negative in Quadrants II and IV.
      because: There x and y have opposite signs, and dividing numbers of opposite signs gives a negative.
    - do: 'Quadrant II: t = π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]].'
      because: A Quadrant II angle stops short of a half turn by α; π is [[3π|3]], and 3 − 1 = 2.
    - do: 'Quadrant IV: t = 2π − [[π|3]] = [[6π|3]] − [[π|3]] = [[5π|3]].'
      because: A Quadrant IV angle stops short of a full turn by α; 2π is [[6π|3]], and 6 − 1 = 5.
    a: |-
      t = [[2π|3]]
      t = [[5π|3]]
    check: Divide y by x at each point. At [[2π|3]] the point is (−[[1|2]], [[√{3}|2]]), and [[√{3}|2]] ÷ (−[[1|2]]) = −√{3}. At [[5π|3]] the point is ([[1|2]], −[[√{3}|2]]), and (−[[√{3}|2]]) ÷ [[1|2]] = −√{3}. Both give −√{3}.
    id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/parts/tangent-tan-t-c-asks-for-a-steepness/example
  tips:
  - 'Check a tangent answer by dividing the point''s y by its x: the signs of the two coordinates decide the sign of the result.'
```

## Common mistakes

```quarry-counter
- wrong: sin t = −[[√{3}|2]], and sin [[π|3]] = [[√{3}|2]], so t = [[π|3]].
  why: The table gives sizes only. At [[π|3]] the point is above the x-axis, so sin [[π|3]] = +[[√{3}|2]], not −[[√{3}|2]].
  right: 'Use [[π|3]] as the reference angle and place it where sine is negative, Quadrants III and IV: t = [[4π|3]] and t = [[5π|3]].'
- wrong: cos t = [[1|2]], so t = [[π|6]] and t = [[5π|6]].
  why: 'That reads the sine column (sin [[π|6]] = [[1|2]]) and uses sine''s quadrants. Put [[π|6]] back: cos [[π|6]] = [[√{3}|2]], not [[1|2]].'
  right: 'In the cosine column [[1|2]] sits in the [[π|3]] row, and cosine is positive in I and IV: t = [[π|3]] and t = [[5π|3]].'
- wrong: Every basic equation has two answers on one turn, so cos t = −1 needs a second answer besides π.
  why: −1 is the far left of the circle. The vertical line x = −1 only touches the circle, at one point, and that point is its own mirror image across the x-axis.
  right: cos t = −1 has one answer, t = π. So do sin t = 1 (t = [[π|2]]), sin t = −1 (t = [[3π|2]]) and cos t = 1 (t = 0).
- wrong: cos t = 1, so t = 0 and t = 2π.
  why: "0 and 2π name the same point. The turn 0 ≤ t < 2π stops short of 2π so that each point is counted once."
  right: On one turn, cos t = 1 has the single answer t = 0.
- wrong: 'sin t = −[[1|2]]: turning back [[π|6]] from 0 gives t = −[[π|6]].'
  why: −[[π|6]] ends at a correct point, but it is a negative angle, outside 0 ≤ t < 2π.
  right: 'Name the same point going forward: 2π − [[π|6]] = [[11π|6]]. Together with [[7π|6]], that is the whole answer.'
- wrong: 'tan t = −1 is negative, so use sine''s negative quadrants III and IV: t = [[5π|4]] and t = [[7π|4]].'
  why: Tangent has its own sign pattern. At [[5π|4]] both coordinates are −[[√{2}|2]], and (−[[√{2}|2]]) ÷ (−[[√{2}|2]]) = 1, not −1.
  right: 'Tangent is negative in II and IV: t = [[3π|4]] and t = [[7π|4]].'
- wrong: 'sin t = √{3}: the table shows √{3} in the [[π|3]] row, so t = [[π|3]].'
  why: That √{3} is in the tangent column. As a sine, √{3} (about 1.73) is higher than any point on the unit circle, whose heights run from −1 to 1.
  right: sin t = √{3} has no solution. tan t = √{3} is the equation with answers [[π|3]] and [[4π|3]].
```

## Tips

- Size from the table, sign from the quadrants. The table never tells you the sign; that is always its own step.
- Quadrant shortcut: for c > 0 the answers are in Quadrant I and in your function's own quadrant from All Students Take Calculus (Sine II, Tangent III, Cosine IV); for c < 0 they are in the other two quadrants.
- Bottoms match: written in lowest terms, answers built from [[π|6]] have 6 on the bottom ([[5π|6]], [[7π|6]], [[11π|6]]), from [[π|4]] a 4, from [[π|3]] a 3. A different bottom on a fraction in lowest terms means an arithmetic slip.
- Pair check: two sine answers add to π when c > 0, since α + (π − α) = π, and to 3π when c < 0, since (π + α) + (2π − α) = 3π; two cosine answers always add to 2π.
- Always put each answer back: name its quadrant and reference angle, read the size, attach the sign. If you do not get c back, redo the quadrant step.
- Sketch both answers on a circle: sine answers sit at the same height, cosine answers at the same left or right position.
- Every answer must obey 0 ≤ t < 2π: no negative angles, and never 2π itself.
- You may think in degrees (30°, 150°, 210°, 330°) and convert at the end: multiply by [[π|180]], so 210° becomes [[210π|180]] = [[7π|6]].

## Reminders

```quarry-remind
- skill: Reference angle
  text: The acute angle between the terminal side and the x-axis. For [[5π|6]] it is π − [[5π|6]] = [[π|6]]; for [[7π|4]] it is 2π − [[7π|4]] = [[π|4]].
- skill: Signs by quadrant
  text: 'All Students Take Calculus: in Quadrant I all three are positive, in II sine, in III tangent, in IV cosine. At [[4π|3]], in Quadrant III, tangent is positive while sine and cosine are negative.'
- skill: Sine and cosine as coordinates
  text: On the unit circle the point at angle t is (cos t, sin t). At [[5π|6]] the point is (−[[√{3}|2]], [[1|2]]), so cos [[5π|6]] = −[[√{3}|2]] and sin [[5π|6]] = [[1|2]].
- skill: Tangent from sine and cosine
  text: 'tan t = [[sin t|cos t]]. At [[π|3]]: [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] × [[2|1]] = √{3}, because dividing by a fraction means multiplying by its flip.'
- skill: One number, two forms
  text: '[[1|√{3}]] = [[√{3}|3]]: multiply the top and bottom by √{3}, and the bottom becomes √{3} × √{3} = 3.'
- skill: Fractions with π
  text: 'Give π or 2π the same bottom as α, then combine the tops: 2π − [[π|3]] = [[6π|3]] − [[π|3]] = [[5π|3]].'
- skill: Solving a linear equation
  text: 'Undo adding or subtracting first, then multiplying, doing the same to both sides: 2 sin t − 1 = 0 becomes 2 sin t = 1, then sin t = [[1|2]].'
- skill: One turn
  text: "0 ≤ t < 2π includes 0 and stops short of 2π, because 2π is the same point as 0. So sin t = 0 has the answers 0 and π on the turn, and 2π is not counted."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: an axis value'
  q: Solve cos t = −1 for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: which angles t on one turn put the point of the unit circle at x = −1?'
    because: Cosine is the x coordinate of the point, so we know the output and look for every input angle that gives it.
  - do: '−1 is an axis value: it is the farthest left the circle reaches, and only the left point (−1, 0) has it.'
    because: The circle has radius 1, so nothing sits farther left than −1, and a vertical line at that x touches the circle at one point only.
  - do: 'The left point is half a turn from the start: t = π, which is 180°.'
    because: A half turn is π.
  a: t = π
  check: 'Put it back: the point at π is (−1, 0), so cos π = −1. There is no second answer: the left point is its own mirror image across the x-axis, so the usual pair shrinks to one.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      coords: false
      label: π
    caption: The left point of the circle is at x = −1, and one turn reaches it only once.
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/ladder/rung-1-almost-trivial-an-axis-value
- title: 'Rung 2: a positive value'
  q: Solve sin t = [[√{3}|2]] for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: which angles t on one turn put the point at height [[√{3}|2]]?'
    because: We know the output, a height, and look for every input angle that gives it.
  - do: '[[√{3}|2]] is about 0.87: between −1 and 1, and not 0, 1 or −1.'
    because: So there are answers, and they do not sit on the axes.
  - do: In the sin α column of the table, [[√{3}|2]] sits in the [[π|3]] row, so α = [[π|3]].
    because: The size of c names the reference angle.
  - do: c is positive, and sine is positive in Quadrants I and II.
    because: Above the x-axis every height is positive.
  - do: 'Quadrant I: t = [[π|3]]. Quadrant II: t = π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]].'
    because: A Quadrant II angle stops short of a half turn by α; writing π as [[3π|3]] gives matching bottoms, and 3 − 1 = 2.
  a: |-
    t = [[π|3]]
    t = [[2π|3]]
  check: 'sin [[π|3]] = [[√{3}|2]] from the table. [[2π|3]] is in Quadrant II with reference angle [[π|3]], where sine is positive, so sin [[2π|3]] = [[√{3}|2]]. Second way: [[π|3]] + [[2π|3]] = [[3π|3]] = π, the sum two sine answers above the x-axis always have.'
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/ladder/rung-2-a-positive-value
- title: 'Rung 3: a negative value, and a tempting negative angle'
  q: Solve sin t = −[[1|2]] for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: which angles t on one turn put the point at height −[[1|2]], half a unit below the center?'
    because: Sine is the height, and a negative height is below the x-axis.
  - do: 'Drop the sign: [[1|2]] sits in the [[π|6]] row of the sin α column, so α = [[π|6]].'
    because: The table gives only sizes; the sign is the next step.
  - do: c is negative, and sine is negative in Quadrants III and IV.
    because: Below the x-axis every height is negative.
  - do: 'Quadrant III: t = π + [[π|6]] = [[6π|6]] + [[π|6]] = [[7π|6]].'
    because: A Quadrant III angle goes past a half turn by α; π is [[6π|6]], and 6 + 1 = 7.
  - do: 'Quadrant IV: t = 2π − [[π|6]] = [[12π|6]] − [[π|6]] = [[11π|6]].'
    because: 'Gotcha: turning back [[π|6]] from 0 gives −[[π|6]], which ends at the same point but is not between 0 and 2π. A full turn minus [[π|6]] reaches that point and stays on the turn.'
  a: |-
    t = [[7π|6]]
    t = [[11π|6]]
  check: '[[7π|6]] is in Quadrant III with reference angle [[π|6]], and sine is negative there, so sin [[7π|6]] = −[[1|2]]. [[11π|6]] is in Quadrant IV with reference angle [[π|6]], and sine is negative there too, so sin [[11π|6]] = −[[1|2]]. Second way: [[7π|6]] + [[11π|6]] = [[18π|6]] = 3π, the sum two sine answers below the x-axis always have.'
  visuals:
  - kind: coterminal
    params:
      a: -30
      b: 330
    caption: '−30° and 330° end on the same side: −[[π|6]] and [[11π|6]] name one point, but only [[11π|6]] is on the turn.'
  - kind: wedges
    params:
      total: 12
      count: 11
      unit: '[[π|6]]'
    caption: A full turn is twelve wedges of [[π|6]]; take one away and eleven are left, so 2π − [[π|6]] = [[11π|6]].
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/ladder/rung-3-a-negative-value-and-a-tempting-negative-angle
- title: 'Rung 4: tangent, with its own pair of quadrants'
  q: Solve tan t = √{3} for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: which angles t on one turn have a tangent, y divided by x, equal to √{3}?'
    because: We know the output of tangent and look for every input angle that gives it.
  - do: √{3} is about 1.73, more than 1. That is allowed for tangent.
    because: Tangent is a division, and a division can give any number; only sine and cosine, which are coordinates, stay between −1 and 1.
  - do: In the tan α column, √{3} sits in the [[π|3]] row, so α = [[π|3]].
    because: tan [[π|3]] = [[√{3}|2]] ÷ [[1|2]] = √{3}.
  - do: c is positive, and tangent is positive in Quadrants I and III.
    because: 'All Students Take Calculus: All in I, Tangent in III. In III both coordinates are negative, and a negative divided by a negative is positive.'
  - do: 'Quadrant I: t = [[π|3]]. Quadrant III: t = π + [[π|3]] = [[3π|3]] + [[π|3]] = [[4π|3]].'
    because: A Quadrant III angle goes past a half turn by α; π is [[3π|3]], and 3 + 1 = 4.
  a: |-
    t = [[π|3]]
    t = [[4π|3]]
  check: Divide y by x at each point. At [[π|3]] the point is ([[1|2]], [[√{3}|2]]), and [[√{3}|2]] ÷ [[1|2]] = √{3}. At [[4π|3]] the point is (−[[1|2]], −[[√{3}|2]]), and (−[[√{3}|2]]) ÷ (−[[1|2]]) = √{3}. Both give √{3}.
  visual:
    kind: unit_circle
    params:
      deg: 240
      coords: true
      label: '[[4π|3]]'
    caption: 'At [[4π|3]] both legs point the negative way, so y divided by x is positive: the tangent is √{3}, the same as at [[π|3]].'
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/ladder/rung-4-tangent-with-its-own-pair-of-quadrants
- title: 'Rung 5: get the cosine alone first'
  q: Solve 2 cos t + √{2} = 0 for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: which angles t on one turn make 2 cos t + √{2} equal 0? The cosine is not alone yet, so first find the value cos t must have.'
    because: The table can be read only once we know the value of cos t.
  - do: 'Subtract √{2} from both sides: 2 cos t = −√{2}.'
    because: Undo the adding first; doing the same to both sides keeps them equal.
  - do: 'Divide both sides by 2: cos t = −[[√{2}|2]].'
    because: Undo the multiplying next. This step finds the one value of cos t that makes the left side 0.
  - do: 'Drop the sign: [[√{2}|2]] sits in the [[π|4]] row of the cos α column, so α = [[π|4]].'
    because: The size of c names the reference angle.
  - do: c is negative, and cosine is negative in Quadrants II and III.
    because: Left of the y-axis every x coordinate is negative.
  - do: 'Quadrant II: t = π − [[π|4]] = [[4π|4]] − [[π|4]] = [[3π|4]]. Quadrant III: t = π + [[π|4]] = [[4π|4]] + [[π|4]] = [[5π|4]].'
    because: Quadrant II stops short of a half turn by α and Quadrant III goes past it by α; π is [[4π|4]].
  a: |-
    t = [[3π|4]]
    t = [[5π|4]]
  check: Put each answer into the original equation. [[3π|4]] is in Quadrant II with reference angle [[π|4]], so cos [[3π|4]] = −[[√{2}|2]], and 2 × (−[[√{2}|2]]) + √{2} = −√{2} + √{2} = 0. [[5π|4]] is in Quadrant III with the same reference angle, and cosine is negative there too, so the same sum gives 0. Both work.
  visual:
    kind: balance
    params:
      left: "2 cos t + √{2}"
      right: "0"
    caption: 'Keep the scale level: take √{2} off both sides, then halve both sides.'
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/ladder/rung-5-get-the-cosine-alone-first
- title: 'Rung 6: genuinely hard, a tangent value in disguise'
  q: Solve 3 tan t + √{3} = 0 for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: which angles t on one turn make 3 tan t + √{3} equal 0? First find the value tan t must have.'
    because: The table can be read only with tan t alone.
  - do: 'Subtract √{3} from both sides: 3 tan t = −√{3}. Divide both sides by 3: tan t = −[[√{3}|3]].'
    because: Undo the adding, then the multiplying. This finds the one value of tan t that makes the left side 0.
  - do: 'Drop the sign: [[√{3}|3]] sits in the [[π|6]] row of the tan α column, so α = [[π|6]].'
    because: 'Gotcha: some tables write this value as [[1|√{3}]]. It is the same number: multiplying the top and bottom of [[1|√{3}]] by √{3} gives [[√{3}|3]], since √{3} × √{3} = 3.'
  - do: c is negative, and tangent is negative in Quadrants II and IV.
    because: There x and y have opposite signs, so y divided by x is negative.
  - do: 'Quadrant II: t = π − [[π|6]] = [[6π|6]] − [[π|6]] = [[5π|6]]. Quadrant IV: t = 2π − [[π|6]] = [[12π|6]] − [[π|6]] = [[11π|6]].'
    because: Quadrant II stops short of a half turn by α, and Quadrant IV stops short of a full turn by α.
  a: |-
    t = [[5π|6]]
    t = [[11π|6]]
  check: At [[5π|6]] the point is (−[[√{3}|2]], [[1|2]]), so tan [[5π|6]] = [[1|2]] ÷ (−[[√{3}|2]]) = −[[1|√{3}]] = −[[√{3}|3]], and 3 × (−[[√{3}|3]]) + √{3} = −√{3} + √{3} = 0. At [[11π|6]] the point is ([[√{3}|2]], −[[1|2]]), so tan [[11π|6]] = −[[1|2]] ÷ [[√{3}|2]] = −[[√{3}|3]] as well, and the sum is 0 again. Both work.
  visual:
    kind: explorer
    name: exact-chain
    params:
      fn: tan
      deg: 150
    caption: 'Follow the chain for tan 150°, the same angle as [[5π|6]]: Quadrant II, reference angle 30°, a negative sign, and the value −[[√{3}|3]].'
  id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/ladder/rung-6-genuinely-hard-a-tangent-value-in-disguise
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/flash/when-you-solve-sin-t
  q: When you solve sin t = c, cos t = c or tan t = c, what does the size of c tell you, and what does its sign tell you?
  a: |-
    The **size** of c, with its sign dropped, points to the reference angle α in the table.
    The **sign** of c picks the two quadrants where your function has that sign.
    Axis values are the exception: when sin t or cos t is 0, 1 or −1, or tan t is 0, the answers sit on the axes and are read straight from the circle. For example, cos t = 1 only at t = 0.
- id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/flash/why-is-t-4-a
  q: Why is t = [[π|4]] a wrong answer to cos t = −[[√{2}|2]]?
  a: |-
    It has the wrong sign: cos [[π|4]] = +[[√{2}|2]]. The table gives only the size of c.
    Cosine is negative in II and III, so place α = [[π|4]] there.
    II: t = π − [[π|4]] = [[3π|4]]
    III: t = π + [[π|4]] = [[5π|4]]
- id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/flash/solve-tan-t-3-for
  q: Solve tan t = −√{3} for 0 ≤ t < 2π.
  a: |-
    The size √{3} gives α = [[π|3]].
    All Students Take Calculus: tangent is positive in I and III, so it is negative in II and IV.
    II: t = π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]]
    IV: t = 2π − [[π|3]] = [[6π|3]] − [[π|3]] = [[5π|3]]
- id: trigonometry/trigonometric-equations/solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn/flash/how-many-solutions-does-sin-t
  q: How many solutions does sin t = [[3|2]] have for 0 ≤ t < 2π?
  a: |-
    None.
    Sine is never more than 1 or less than −1, the way a Ferris wheel seat never goes above the top of the wheel or below the bottom.
    Do not mistake [[3|2]], which is 1.5, for the table value [[√{3}|2]], which is less than 1.
```
