---
id: "984d0d7d-74c2-5b9b-a0b9-2fef015ee916"
slug: what-it-means-to-solve-a-trigonometric-equation
title: What it means to solve a trigonometric equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# What it means to solve a trigonometric equation

## In plain words

A **trigonometric equation** has sine, cosine or another trig function of an unknown angle t in it, like sin t = [[1|2]]. It asks: at which angles does the sine come out to [[1|2]]? Picture a Ferris wheel with spokes 1 unit long. Your seat starts level with the hub, the wheel's center, on the right. After the wheel turns counterclockwise through angle t, sin t is how high your seat is above the hub. Most of the time it is not at height [[1|2]], so the equation is false at most angles. Each ride, your seat passes that height twice: once climbing on the right, once sinking on the left. The next ride repeats both moments. Solving means finding every one of them.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  A: 1
  w: 1
  phi: 0
  B: 0
  xr:
  - 0
  - 12.566370614359172
  yr:
  - -1.5
  - 1.5
  marks:
  - period
  hlines:
  - 0.5
  points:
  - - 0.5235987755982988
    - 0.5
    - '[[π|6]]'
  - - 2.6179938779914944
    - 0.5
    - '[[5π|6]]'
  - - 6.806784082777885
    - 0.5
    - '[[13π|6]]'
  - - 8.901179185171081
    - 0.5
    - '[[17π|6]]'
caption: Plot the height sin t against the angle t and you get this wave. On each turn of length 2π it meets the line y = [[1|2]] twice, and the same pair comes back one turn later.
```

![The graph of y = sin x for x from 0 to 4π, with the period marked.](./assets/diagrams/what-it-means-to-solve-a-trigonometric-equation-picture-1.svg)

## Why it works

On the unit circle, sin t is the height of the point at angle t. A level (horizontal) line at height [[1|2]] cuts the circle at exactly two points, so the equation holds at their angles and fails everywhere else. The circle is the same on both sides of the vertical axis, so the two points are mirror images with equal heights. Both are above the horizontal axis, in quadrants I and II, the two quadrants that share sine's plus sign. A full extra turn, 2π, puts every point back where it was, so each solution comes back on every turn.

## The rule

A solution of a **trigonometric equation** is an angle t that makes it true. For sin t = c with −1 < c < 1 and c ≠ 0, one turn, 0 ≤ t < 2π, holds exactly two solutions, in the two quadrants where sine has the sign of c; and if t is a solution, so is t plus or minus any number of full turns 2π.

## How to do it

1. Read the question in plain words. 'Solve sin t = c on [0, 2π)' asks for every **solution on one turn**: every angle from 0 up to, but not including, 2π whose sine is c.
2. To test one angle, work out its sine and compare it with c. Equal means the angle is a solution; different means it is not.
3. To find every solution on one turn, follow the strategy in this lesson. When −1 < c < 1 and c ≠ 0, do not stop until you have two angles.
4. To list solutions on other turns, add 2π to each answer once for every turn forward, or take 2π away once for every turn back.

## Table

```quarry-table
head:
- Value of c in sin t = c
- Solutions on one turn
- Where the points are
- Example
rows:
- - c > 1
  - "0"
  - the level line passes above the circle
  - 'sin t = [[3|2]]: none'
- - c = 1
  - "1"
  - the top point
  - 'sin t = 1: t = [[π|2]]'
- - "0 < c < 1"
  - "2"
  - quadrants I and II, mirror images
  - 'sin t = [[1|2]]: t = [[π|6]] and [[5π|6]]'
- - c = 0
  - "2"
  - the two ends of the horizontal axis
  - 'sin t = 0: t = 0 and π'
- - −1 < c < 0
  - "2"
  - quadrants III and IV, mirror images
  - 'sin t = −[[1|2]]: t = [[7π|6]] and [[11π|6]]'
- - c = −1
  - "1"
  - the bottom point
  - 'sin t = −1: t = [[3π|2]]'
- - c < −1
  - "0"
  - the level line passes below the circle
  - 'sin t = −2: none'
```

## Worked example

```quarry-example
title: Every angle whose sine is [[√{3}|2]]
q: Solve sin t = [[√{3}|2]] on one turn, 0 ≤ t < 2π. Then give the two solutions on the next turn, 2π ≤ t < 4π.
steps:
- do: 'Say what it asks: the output of sine is [[√{3}|2]]; find every angle t in one turn that gives that output, then the ones in the turn after.'
  because: Solving means finding all the angles that make the equation true, not stopping at the first one.
- do: 'Size up the value: [[√{3}|2]] ≈ 0.87 (rounded). It is positive, it is between −1 and 1, and it is neither 0 nor 1.'
  because: sin t is a height on a circle of radius 1, so only values from −1 to 1 can happen; a value strictly between 0 and 1 gives two points, one in quadrant I and one in quadrant II.
- do: Picture the unit circle with a level line at height [[√{3}|2]], high up, a little below the top point.
  because: The solutions are the angles of the points of the circle that sit at that height.
- do: 'The line meets the circle twice: once right of the vertical axis, in quadrant I, and once left of it, in quadrant II.'
  because: Sine is positive above the horizontal axis, in quadrants I and II, and the two crossings are mirror images across the vertical axis.
- do: The quadrant I point is ([[1|2]], [[√{3}|2]]), at the special angle t = [[π|3]].
  because: The special angles refresher gives sin [[π|3]] = [[√{3}|2]], so this point is at the right height.
- do: Its mirror image across the vertical axis is (−[[1|2]], [[√{3}|2]]), which the special angles refresher lists at t = [[2π|3]].
  because: The mirror flips the sign of the x coordinate and keeps the height, so sin [[2π|3]] = [[√{3}|2]] too.
- do: 'Answer for one turn: t = [[π|3]] and t = [[2π|3]].'
  because: No other point of the circle is at that height, and each point has exactly one angle in 0 ≤ t < 2π.
- do: 'Next turn: add 2π, written as [[6π|3]], to each. [[π|3]] + [[6π|3]] = [[7π|3]] and [[2π|3]] + [[6π|3]] = [[8π|3]].'
  because: A full turn brings each point back to the same spot, so its height, the sine, is unchanged; writing 2π as [[6π|3]] gives the fractions the same bottom.
- do: 'Make sure both are in the next turn: 2π = [[6π|3]] and 4π = [[12π|3]], and [[7π|3]] and [[8π|3]] lie between them.'
  because: The question asked for 2π ≤ t < 4π only, and 6 ≤ 7 < 12 and 6 ≤ 8 < 12.
a: |-
  One turn: t = [[π|3]] and t = [[2π|3]]
  Next turn: t = [[7π|3]] and t = [[8π|3]]
check: 'Put each answer back: sin [[π|3]] = [[√{3}|2]] and sin [[2π|3]] = [[√{3}|2]] from the special angles, and [[7π|3]] − 2π = [[π|3]] and [[8π|3]] − 2π = [[2π|3]], the same two points. Second way, by the mirror: twins above the horizontal axis sit equally far on either side of the top point [[π|2]]. [[π|2]] − [[π|3]] = [[3π|6]] − [[2π|6]] = [[π|6]], and [[2π|3]] − [[π|2]] = [[4π|6]] − [[3π|6]] = [[π|6]]. The distances match, so the pair is right.'
visuals:
- kind: unit_circle
  params:
    deg: 60
    label: '[[π|3]]'
  caption: The point at [[π|3]] stands [[√{3}|2]] above the horizontal axis.
- kind: unit_circle
  params:
    deg: 120
    label: '[[2π|3]]'
  caption: Its mirror image at [[2π|3]] stands at the same height on the left.
id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/example
```

## The trap

Stopping at the first angle you find. When −1 < c < 1 and c ≠ 0, sin t = c has a second solution on one turn, the mirror image across the vertical axis, and every solution comes back after each full turn. Before you finish, ask two questions: did I find both points, and does the question want one turn or more?

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the unit circle and a level line at height [[1|2]]. The line cuts the circle at two points: one on the right, in quadrant I, at the angle [[π|6]], and its mirror image on the left, in quadrant II, at [[5π|6]]. Because sin t is the height of the point, those two angles make sin t = [[1|2]] true, and no other angle in one turn does.'
  visual:
    kind: unit_circle
    params:
      deg: 30
      label: '[[π|6]]'
    caption: The point at [[π|6]] is [[1|2]] above the horizontal axis; its mirror image on the left, at [[5π|6]], is at the same height.
- label: As a story
  text: 'You ride the Ferris wheel, and a friend on the ground wants a photo of you when your seat is half a spoke above the hub. Your friend gets two chances each ride: once as you climb on the right, once as you sink on the left. Miss both, and the next ride gives the same two chances at the same spots on the wheel. Two chances per turn, repeated every turn: that is the pattern of a sine equation whose value lies strictly between −1 and 1. A photo at the very top or the very bottom of the wheel gets one chance per turn, and a photo above the top gets none.'
- label: By the signs
  text: Sine is positive above the horizontal axis, in quadrants I and II, and negative below it, in quadrants III and IV. Each sign is shared by two quadrants. So a positive value such as [[1|2]] shows up once in quadrant I and once in quadrant II ([[π|6]] and [[5π|6]]), and a negative value such as −[[1|2]] shows up once in quadrant III and once in quadrant IV ([[7π|6]] and [[11π|6]]).
  visual:
    kind: quadrants
    params: {}
    caption: 'Sine is + in I and II and − in III and IV: each sign belongs to two quadrants, and that is where the two solutions live.'
- label: With numbers
  text: 'Test five angles in sin t = [[1|2]]; the table in the picture shows each angle with its sine. The cells under [[π|6]], [[5π|6]] and [[13π|6]] hold [[1|2]], so those angles are solutions. The cell under [[π|3]] holds [[√{3}|2]], about 0.87 (rounded), and the cell under [[7π|6]] holds −[[1|2]], so the equation is false at those two. [[13π|6]] works because it is [[π|6]] plus one full turn: the same point, reached again.'
  visual:
    kind: fntable
    params:
      in: t
      out: sin t
      x:
      - '[[π|6]]'
      - '[[π|3]]'
      - '[[5π|6]]'
      - '[[7π|6]]'
      - '[[13π|6]]'
      "y":
      - '[[1|2]]'
      - '[[√{3}|2]]'
      - '[[1|2]]'
      - −[[1|2]]
      - '[[1|2]]'
      solve: '[[1|2]]'
    caption: 'The three cells holding [[1|2]] have arrows up to [[π|6]], [[5π|6]] and [[13π|6]]: those inputs are solutions, the other two are not.'
- label: Why it must be true
  text: 'Fold the unit circle along the vertical axis and the left half lands exactly on the right half, so every point on one side has a twin at the same height on the other. A level line strictly between the top and the bottom meets the circle once on each side: exactly two points. When the height is not 0, neither twin is on an axis, so they sit in two quadrants on the same side of the horizontal axis, the two where sine has that sign. And a full turn of 2π ends where it started, so every solution comes back each turn: sine repeats with **period** 2π.'
  visual:
    kind: coterminal
    params:
      a: 30
      b: 390
    caption: A turn of [[π|6]] and a turn of [[13π|6]], one full turn more, end on the same side, so they have the same sine.
```

## Ways to say and write it

```quarry-forms
words: 'Say it out loud: sine of t equals one half. Which angles t, in one turn, make that true?'
sentence: Find every angle t, from 0 up to but not including 2π, whose sine is one half.
math:
- sin t = [[1|2]] with 0 ≤ t < 2π
- solve sin t = [[1|2]] on [0, 2π)
- '{t | 0 ≤ t < 2π and sin t = [[1|2]]} = {[[π|6]], [[5π|6]]}'
- 'graph words: the values of t where the wave y = sin t meets the line y = [[1|2]]'
analogy: At which moments of a Ferris wheel ride is your seat half a spoke above the hub? Two moments each ride, and the same two on every ride after it.
visual:
  kind: unit_circle
  params:
    deg: 150
    label: '[[5π|6]]'
  caption: 'The point at [[5π|6]] sits at height [[1|2]], level with the point at [[π|6]] on the right: two angles, one value of sine.'
```

## Strategy

```quarry-strategy
title: Finding every solution of sin t = c on one turn
steps:
- 'Say what it asks: the output of sine is c; find every angle t with 0 ≤ t < 2π that gives it.'
- Picture the unit circle and a level line at height c.
- Use the decision map to count the points where the line meets the circle and to see where they are.
- 'Name each point''s angle: one from the special angles, the other as its mirror image across the vertical axis, which the special angles also list.'
- Put every angle back into sin t = c to make sure it is true.
- If the question covers more than one turn, add 2π to each answer (or take 2π away) once for each extra turn.
flow:
- ask: Is c greater than 1 or less than −1?
  "yes": 'No solution: no point of the unit circle is that high or that low. Stop.'
  "no": Go on.
- ask: Is c equal to 1?
  "yes": 'One solution, the top point: t = [[π|2]].'
  "no": Go on.
- ask: Is c equal to −1?
  "yes": 'One solution, the bottom point: t = [[3π|2]].'
  "no": Go on.
- ask: Is c equal to 0?
  "yes": 'Two solutions, the two ends of the horizontal axis: t = 0 and t = π.'
  "no": Go on.
- ask: Is c positive?
  "yes": Two solutions, mirror images in quadrants I and II.
  "no": Two solutions, mirror images in quadrants III and IV.
```

## Common mistakes

```quarry-counter
- wrong: Treat sin t = [[1|2]] as true at every angle, like a rule about sine.
  why: 'That describes an identity, such as sin² t + cos² t = 1, which holds at every angle. sin t = [[1|2]] fails at most angles: at t = 0, sin 0 = 0, not [[1|2]].'
  right: 'Solving finds the angles where it holds: [[π|6]] and [[5π|6]] on one turn, and those plus or minus full turns.'
- wrong: Divide both sides of sin t = [[1|2]] by sin to get t = [[1|2 sin]].
  why: sin is not a number multiplying t. It names a rule that takes an angle in and gives a height out, the way 'the height of the seat at' names a rule. You cannot divide by the name of a rule.
  right: 'Ask which angles the rule sends to [[1|2]], and read them off the circle: t = [[π|6]] and t = [[5π|6]] on one turn.'
- wrong: sin t = [[1|2]] has one solution on one turn, t = [[π|6]], the first angle that comes to mind.
  why: '[[π|6]] is the quadrant I point, but the level line at height [[1|2]] crosses the circle twice. Stopping at [[π|6]] throws away the point on the left.'
  right: 'Two solutions on one turn: t = [[π|6]] and t = [[5π|6]].'
- wrong: '[[π|6]] solves sin t = [[1|2]], so [[π|6]] + π = [[7π|6]] solves it too.'
  why: 'Half a turn carries the point to the opposite side of the circle, where the height has the other sign: sin [[7π|6]] = −[[1|2]]. A whole turn brings the point back to where it started, so the height is the same again.'
  right: 'Add 2π: [[π|6]] + 2π = [[13π|6]], and sin [[13π|6]] = [[1|2]].'
- wrong: Every sine equation has two solutions on one turn, so sin t = 1 has two.
  why: The level line y = 1 touches the circle only at the top point (0, 1). That point is on the vertical axis, so it is its own mirror image and has no twin. A line above the circle, such as y = 2, touches nothing at all.
  right: sin t = 1 has one solution on one turn, t = [[π|2]]; sin t = −1 has one, t = [[3π|2]]; sin t = 2 has none.
- wrong: 'sin t = 0 on [0, 2π) has three solutions: t = 0, t = π and t = 2π.'
  why: "2π is the same point as 0, one full turn later. The round bracket in [0, 2π) leaves 2π out so that each point of the circle is counted once."
  right: 'Two solutions: t = 0 and t = π.'
```

## Tips

- Memory cue, the Ferris wheel: every height strictly between the top and the bottom is passed twice per ride, once going up and once coming down. Two solutions per turn.
- Found only one angle? If c is strictly between −1 and 1 and is not 0, look across the vertical axis for its twin: same height, other side.
- Pair check: two solutions above the horizontal axis add up to π, and two below it add up to 3π, because twins sit evenly around the top point [[π|2]] or the bottom point [[3π|2]]. For [[π|6]] and [[5π|6]]: [[π|6]] + [[5π|6]] = [[6π|6]] = π.
- Putting an answer back is the final word: if the sine of your angle is not c, it is not a solution, however you found it.
- Read the interval before you answer: [0, 2π) wants one turn's solutions only; a longer stretch wants each one repeated every 2π inside it.

## Reminders

```quarry-remind
- skill: Reading sine off the unit circle
  text: 'sin t is the y coordinate, the height, of the point at angle t on the unit circle: the point at [[π|6]] is ([[√{3}|2]], [[1|2]]), so sin [[π|6]] = [[1|2]].'
- skill: The sign of sine in each quadrant
  text: 'Sine is positive above the horizontal axis, in quadrants I and II, and negative below it, in III and IV: sin [[5π|6]] = [[1|2]], but sin [[7π|6]] = −[[1|2]].'
- skill: Adding a full turn to a fraction of π
  text: 'Write 2π over the same bottom first: [[π|6]] + 2π = [[π|6]] + [[12π|6]] = [[13π|6]].'
- skill: Reading the interval [0, 2π)
  text: The square bracket means 0 is in; the round bracket means 2π is out. So [0, 2π) is one trip around the circle with each point counted once.
- skill: Negative angles
  text: 'A negative angle turns clockwise: −[[π|3]] ends where [[5π|3]] ends, because [[5π|3]] − 2π = [[5π|3]] − [[6π|3]] = −[[π|3]].'
- skill: t and θ
  text: Both letters name an angle. The pictures label the angle θ; this unit calls it t, so y = sin θ in a picture means sin t here.
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: test one angle'
  q: Is t = [[π|4]] a solution of sin t = [[√{2}|2]]?
  steps:
  - do: 'Say what it asks: the input is [[π|4]]; work out sin [[π|4]] and see whether it equals [[√{2}|2]].'
    because: A solution is an angle that makes the equation true, so testing one angle means working out the left side and comparing it with the right side.
  - do: 'Find the point at [[π|4]] on the unit circle: ([[√{2}|2]], [[√{2}|2]]).'
    because: '[[π|4]] is one of the special angles, so its point is in the special angles refresher.'
  - do: 'Read its height: sin [[π|4]] = [[√{2}|2]].'
    because: sin t is the y coordinate, the height, of the point.
  - do: 'Compare the two sides: [[√{2}|2]] on the left, [[√{2}|2]] on the right.'
    because: They are equal, so the equation is true at this angle.
  a: 'Yes: t = [[π|4]] is a solution.'
  check: 'Second way: [[π|4]] is halfway between the horizontal axis and the vertical axis, so the point''s two legs are equal. The legs and the radius 1 make a right triangle, so the squares of the legs add up to 1² = 1 (the Pythagorean theorem), and each square is [[1|2]]. Since ([[√{2}|2]])² = [[2|4]] = [[1|2]], each leg, and so the height, is [[√{2}|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 45
      label: '[[π|4]]'
    caption: The point at [[π|4]] sits halfway between the axes, with two equal legs of length [[√{2}|2]].
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/ladder/rung-1-test-one-angle
- title: 'rung 2: some angles work, some do not'
  q: Which of t = [[π|6]], t = [[5π|6]] and t = [[7π|6]] solve sin t = −[[1|2]]?
  steps:
  - do: 'Say what it asks: for each of the three inputs, find the sine, and keep only the inputs whose output is −[[1|2]].'
    because: The equation is true at some angles and false at others; testing each one sorts them.
  - do: 't = [[π|6]]: the point is ([[√{3}|2]], [[1|2]]), so sin [[π|6]] = [[1|2]].'
    because: The height is [[1|2]], above the horizontal axis, not −[[1|2]], so [[π|6]] is not a solution.
  - do: 't = [[5π|6]]: the point is (−[[√{3}|2]], [[1|2]]), the mirror image of the first, so sin [[5π|6]] = [[1|2]].'
    because: The height is again [[1|2]], so [[5π|6]] is not a solution either.
  - do: 't = [[7π|6]]: the point is (−[[√{3}|2]], −[[1|2]]), in quadrant III, so sin [[7π|6]] = −[[1|2]].'
    because: This height matches −[[1|2]], so [[7π|6]] is a solution.
  - do: 'Look at the output row in the picture: only the cell under [[7π|6]] holds −[[1|2]].'
    because: The up arrow in the picture runs from that cell to its input, the one solution in the list.
  a: Only t = [[7π|6]].
  check: 'Second way, by the signs: −[[1|2]] is negative, so a solution must sit below the horizontal axis, in quadrant III or IV. [[π|6]] is in quadrant I and [[5π|6]] is in quadrant II, both above it, so they fail; [[7π|6]] is in quadrant III. Same single answer. Its twin in quadrant IV, [[11π|6]], also solves the equation but was not on the list.'
  visual:
    kind: fntable
    params:
      in: t
      out: sin t
      x:
      - '[[π|6]]'
      - '[[5π|6]]'
      - '[[7π|6]]'
      "y":
      - '[[1|2]]'
      - '[[1|2]]'
      - −[[1|2]]
      solve: −[[1|2]]
    caption: Only the cell under [[7π|6]] holds −[[1|2]] in the output row, so only that input is a solution.
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/ladder/rung-2-some-angles-work-some-do-not
- title: 'rung 3: both solutions on one turn'
  q: Solve sin t = [[√{2}|2]] on one turn, 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle t with 0 ≤ t < 2π whose point on the unit circle is at height [[√{2}|2]].'
    because: The solutions on one turn are all the angles in that stretch that make the equation true.
  - do: 'Size up the value: [[√{2}|2]] ≈ 0.71 (rounded) is positive and strictly between 0 and 1.'
    because: So the level line crosses the circle twice, in quadrants I and II, where sine is positive.
  - do: 'Quadrant I: t = [[π|4]], the angle tested in rung 1.'
    because: sin [[π|4]] = [[√{2}|2]].
  - do: 'Quadrant II: the mirror image of ([[√{2}|2]], [[√{2}|2]]) across the vertical axis is (−[[√{2}|2]], [[√{2}|2]]), which the special angles list at t = [[3π|4]].'
    because: The mirror flips the sign of x and keeps the height [[√{2}|2]].
  - do: Stop at two.
    because: A straight line meets a circle at most twice, so there is no third point at that height.
  a: t = [[π|4]] and t = [[3π|4]]
  check: 'Put back: sin [[3π|4]] = [[√{2}|2]] in the special angles, and sin [[π|4]] = [[√{2}|2]] from rung 1. Second way: twins above the horizontal axis sit equally far on either side of the top point [[π|2]], so they add up to 2 × [[π|2]] = π. Here [[π|4]] + [[3π|4]] = [[4π|4]] = π.'
  visual:
    kind: unit_circle
    params:
      deg: 135
      label: '[[3π|4]]'
    caption: The twin of the [[π|4]] point, on the left, at the same height [[√{2}|2]].
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/ladder/rung-3-both-solutions-on-one-turn
- title: 'rung 4: a negative value'
  q: Solve sin t = −[[√{3}|2]] on one turn, 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle t with 0 ≤ t < 2π whose point is at height −[[√{3}|2]], below the horizontal axis.'
    because: The meaning is the same as before; only the sign of the height has changed.
  - do: 'Size up the value: −[[√{3}|2]] ≈ −0.87 (rounded) is negative and strictly between −1 and 0.'
    because: So there are two solutions, both below the horizontal axis, in quadrants III and IV, where sine is negative.
  - do: 'Quadrant IV: flip the [[π|3]] point ([[1|2]], [[√{3}|2]]) across the horizontal axis to get ([[1|2]], −[[√{3}|2]]), which the special angles list at t = [[5π|3]].'
    because: Flipping across the horizontal axis keeps x and changes the sign of the height.
  - do: 'Quadrant III: the mirror image of that point across the vertical axis is (−[[1|2]], −[[√{3}|2]]), listed at t = [[4π|3]].'
    because: The mirror across the vertical axis keeps the height −[[√{3}|2]].
  - do: 'Write them in turning order: [[4π|3]], then [[5π|3]].'
    because: Turning counterclockwise from 0, you pass quadrant III before quadrant IV.
  a: t = [[4π|3]] and t = [[5π|3]]
  check: 'Put back: sin [[4π|3]] = −[[√{3}|2]] and sin [[5π|3]] = −[[√{3}|2]] in the special angles. Second way: twins below the horizontal axis sit equally far on either side of the bottom point [[3π|2]], so they add up to 2 × [[3π|2]] = 3π. Here [[4π|3]] + [[5π|3]] = [[9π|3]] = 3π.'
  visuals:
  - kind: unit_circle
    params:
      deg: 240
      label: '[[4π|3]]'
    caption: The point at [[4π|3]] hangs [[√{3}|2]] below the horizontal axis, in quadrant III.
  - kind: unit_circle
    params:
      deg: 300
      label: '[[5π|3]]'
    caption: Its twin at [[5π|3]] hangs at the same depth, in quadrant IV.
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/ladder/rung-4-a-negative-value
- title: 'rung 5: the same answers turn after turn'
  q: List every solution of sin t = −[[√{3}|2]] with 0 ≤ t < 6π, three full turns. Then give the two solutions in the turn before 0, −2π ≤ t < 0.
  steps:
  - do: 'Say what it asks: the equation from rung 4, but now every solution in three full turns, and then the two in the turn before 0.'
    because: Each extra turn holds its own copy of the two solutions.
  - do: 'First turn: t = [[4π|3]] and t = [[5π|3]], from rung 4.'
    because: Every later solution is one of these two points, reached again.
  - do: 'Second turn: add 2π, written [[6π|3]]. [[4π|3]] + [[6π|3]] = [[10π|3]] and [[5π|3]] + [[6π|3]] = [[11π|3]].'
    because: A full turn brings each point back, so the sine stays −[[√{3}|2]]; writing 2π as [[6π|3]] gives the fractions the same bottom.
  - do: 'Third turn: add [[6π|3]] again. [[10π|3]] + [[6π|3]] = [[16π|3]] and [[11π|3]] + [[6π|3]] = [[17π|3]].'
    because: The same reason, one more turn.
  - do: 'Stop: the next pair would be [[22π|3]] and [[23π|3]], but the stretch ends at 6π = [[18π|3]].'
    because: The question asks for t < 6π, and 22 and 23 are both more than 18.
  - do: 'Turn before 0: take [[6π|3]] away from the first pair. [[4π|3]] − [[6π|3]] = −[[2π|3]] and [[5π|3]] − [[6π|3]] = −[[π|3]].'
    because: A full turn backward, clockwise, also lands on the same two points.
  a: |-
    Three turns: t = [[4π|3]], [[5π|3]], [[10π|3]], [[11π|3]], [[16π|3]] and [[17π|3]]
    Turn before 0: t = −[[2π|3]] and t = −[[π|3]]
  check: 'Count: two solutions per turn for three turns makes 6, and the list has 6. Second way for the negative pair: −[[π|3]] turns clockwise from the right end of the circle by [[π|3]], down to the point ([[1|2]], −[[√{3}|2]]); −[[2π|3]] turns farther, to (−[[1|2]], −[[√{3}|2]]). Both points are at height −[[√{3}|2]]: they are the [[5π|3]] and [[4π|3]] points again.'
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
      - 18.84955592153876
      yr:
      - -1.5
      - 1.5
      hlines:
      - -0.8660254037844386
      points:
      - - 4.1887902047863905
        - -0.8660254037844386
        - '[[4π|3]]'
      - - 5.235987755982989
        - -0.8660254037844386
        - '[[5π|3]]'
      - - 10.471975511965978
        - -0.8660254037844386
        - '[[10π|3]]'
      - - 11.519173063162574
        - -0.8660254037844386
        - '[[11π|3]]'
      - - 16.755160819145562
        - -0.8660254037844386
        - '[[16π|3]]'
      - - 17.802358370342162
        - -0.8660254037844386
        - '[[17π|3]]'
    caption: 'On each of the three turns the wave crosses the line y = −[[√{3}|2]] twice, near its lowest point: six solutions in all.'
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/ladder/rung-5-the-same-answers-turn-after-turn
- title: 'rung 6: the edge cases at the right, the middle and outside'
  q: 'How many solutions does each equation have on one turn, 0 ≤ t < 2π, and what are they: cos t = 1, cos t = 0 and cos t = −[[5|4]]?'
  steps:
  - do: 'Say what it asks: three separate equations; for each one, count the points of the unit circle at that x position and name their angles.'
    because: Cosine is the x coordinate of the point, so the count of solutions on one turn is the count of points at that x.
  - do: 'cos t = 1: the vertical line x = 1 touches the circle only at the right point (1, 0), at t = 0.'
    because: "1 is the largest x on the circle; the right point sits on the horizontal axis, so it is its own mirror image and has no twin. The angle 2π gives the same point and is left out of the turn."
  - do: 'cos t = 0: the line x = 0 is the vertical axis itself, which meets the circle at (0, 1) and (0, −1), at t = [[π|2]] and t = [[3π|2]].'
    because: 'Those are the two points with x = 0: the top and the bottom of the circle.'
  - do: 'cos t = −[[5|4]]: the line x = −[[5|4]] lies to the left of the whole circle and never meets it.'
    because: No point of a circle of radius 1 is farther left than −1, so no angle has cosine −[[5|4]].
  a: |-
    cos t = 1: one solution, t = 0
    cos t = 0: two solutions, t = [[π|2]] and t = [[3π|2]]
    cos t = −[[5|4]]: no solution
  check: 'Put back: cos 0 = 1, cos [[π|2]] = 0 and cos [[3π|2]] = 0. Second way, on the wave in the picture: y = cos t starts at its highest point, 1, at t = 0 and reaches 1 again only at 2π, the start of the next turn; it crosses height 0 at [[π|2]] and [[3π|2]]; and it never drops below −1, so the counts are 1, 2 and 0 again.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -2
      - 2
      hlines:
      - 1
      - 0
      - -1.25
      points:
      - - 0
        - 1
        - "0"
      - - 1.5707963267948966
        - 0
        - '[[π|2]]'
      - - 4.71238898038469
        - 0
        - '[[3π|2]]'
    caption: The line y = 1 touches the wave only at its highest point on the turn, t = 0; y = 0 crosses it at [[π|2]] and [[3π|2]]; and y = −[[5|4]] never meets it. The right edge, 2π, starts the next turn.
  id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/ladder/rung-6-the-edge-cases-at-the-bottom-the-middle-and-outside
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/flash/is-t-0-a-solution
  q: Does t = π make sin t = −[[1|2]] true?
  a: |-
    No.
    At t = π the wheel has made half a turn, so your seat is level with the hub, on the left: sin π = 0.
    A solution must make the equation true, and 0 ≠ −[[1|2]].
- id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/flash/why-does-sin-t-1-2
  q: Why does sin t = [[2|5]] have exactly two solutions on one turn, 0 ≤ t < 2π?
  a: |-
    Your seat's height above the hub is sin t, and a level line at height [[2|5]] crosses the circle your seat rides on at exactly two points.
    One is on the right, in quadrant I, as your seat climbs.
    The other is its mirror image across the vertical axis, on the left, in quadrant II, as your seat sinks.
    You can count the two solutions without knowing the angles.
- id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/flash/in-which-quadrants-are-the-two
  q: In which quadrants are the two solutions of sin t = −[[1|2]] on one turn?
  a: |-
    Quadrants III and IV, the two quadrants where sine is negative.
    A height of −[[1|2]] puts your seat below the hub: once sinking on the left, in quadrant III, and once climbing on the right, in quadrant IV.
- id: trigonometry/trigonometric-equations/what-it-means-to-solve-a-trigonometric-equation/flash/the-angle-t-6-solves
  q: The angle t = [[5π|4]] solves sin t = −[[√{2}|2]]. Which solutions does that give one turn forward and one turn back?
  a: |-
    One turn forward: [[5π|4]] + 2π = [[5π|4]] + [[8π|4]] = [[13π|4]].
    One turn back: [[5π|4]] − 2π = [[5π|4]] − [[8π|4]] = −[[3π|4]].
    A full turn puts your seat back at the same height, so the sine is still −[[√{2}|2]].
```
