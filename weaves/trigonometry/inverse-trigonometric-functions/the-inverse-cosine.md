---
id: c236809e-9971-58f8-b41c-9130e9650206
slug: the-inverse-cosine
title: The inverse cosine
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The inverse cosine

## In plain words

Picture a protractor, the half-circle ruler for measuring angles, with its straight edge at the bottom. Number that edge −1 at the left end, 0 in the middle and 1 at the right end. Pick a spot on the edge, look straight up to the curved rim and read the angle there. Each spot lines up with exactly one angle, from 0° at the right end to 180° at the left. That is the inverse cosine. Cosine takes an angle and tells you how far left or right its point on the unit circle sits. The inverse cosine runs backward: give it the left-right position, and it hands back the one angle on the top half of the circle with that position.

## Picture

```quarry-visual
kind: angle
params:
  deg: 180
  hi: ""
  label: '[0, π]'
  square: false
  axes: true
caption: 'Every answer of the inverse cosine lies on this half-turn over the top: 0 at the right, [[π|2]] straight up, π at the left. This is the cap in Sine takes the Side, Cosine takes the Cap.'
```

![An angle of 180°, turned counterclockwise from the positive x axis.](./assets/diagrams/the-inverse-cosine-picture-1.svg)

## Why it works

Why not reuse the inverse sine's right half, from −[[π|2]] to [[π|2]]? There the left-right position is never negative, so arccos(−[[1|2]]) would have no answer, and positions repeat: −[[π|3]] and [[π|3]] both sit at [[1|2]]. Over the top half, from 0 to π, the position slides from 1 down to −1 without turning back, so each number from −1 to 1 appears exactly once, passing the horizontal line test. The bottom half would work too. The top is the convention because it starts at 0 and puts inputs between 0 and 1 in the first quadrant, as right triangles do; calculators follow it, so another half would disagree with them.

## The rule

The inverse cosine (arccos) is the inverse function of cosine on the restricted domain [0, π]. So y = arccos x, also written y = cos^{−1} x, means cos y = x and 0 <= y <= π.
Domain of arccos: [−1, 1]. Range of arccos: [0, π].

## How to do it

1. Check the input. It must be from −1 to 1, ends included. If it is not, stop: the inverse cosine is undefined there, because no point on the unit circle sits farther left than −1 or farther right than 1.
2. Say the question in words: find the angle from 0 to π whose cosine is the input. On the unit circle, that is the point on the top half whose x-coordinate equals the input.
3. Use the sign of the input to pick the quarter. A positive input puts the point on the top-right quarter, so the answer is from 0 up to [[π|2]]. An input of 0 puts it straight up, at [[π|2]]. A negative input puts it on the top-left quarter, so the answer is past [[π|2]], up to π.
4. In that quarter, name the special angle whose point has the input as its x-coordinate. For a negative input, find the positive twin first (the angle whose cosine is the same number without the minus sign) and mirror it across the vertical axis: the angle θ becomes π − θ. The table in this lesson lists all nine special inputs.
5. Check before you write: the cosine of your answer must equal the input, and the answer must lie from 0 to π. Give the exact value in radians unless the question asks for degrees.

## Table

```quarry-table
head:
- input x
- arccos x
- the same angle in degrees
- arcsin x, for contrast
rows:
- - "1"
  - "0"
  - "0°"
  - '[[π|2]]'
- - '[[√{3}|2]]'
  - '[[π|6]]'
  - "30°"
  - '[[π|3]]'
- - '[[√{2}|2]]'
  - '[[π|4]]'
  - "45°"
  - '[[π|4]]'
- - '[[1|2]]'
  - '[[π|3]]'
  - "60°"
  - '[[π|6]]'
- - "0"
  - '[[π|2]]'
  - "90°"
  - "0"
- - −[[1|2]]
  - '[[2π|3]]'
  - "120°"
  - −[[π|6]]
- - −[[√{2}|2]]
  - '[[3π|4]]'
  - "135°"
  - −[[π|4]]
- - −[[√{3}|2]]
  - '[[5π|6]]'
  - "150°"
  - −[[π|3]]
- - −1
  - π
  - "180°"
  - −[[π|2]]
```

## Worked example

```quarry-example
title: 'A negative input: arccos(−[[1|2]])'
q: 'Find the exact value of arccos(−[[1|2]]). In words: the input is −[[1|2]]; find the one angle from 0 to π whose cosine is −[[1|2]].'
steps:
- do: 'Check the input: −[[1|2]] is between −1 and 1.'
  because: Only numbers from −1 to 1 are left-right positions on the unit circle, so only they have an inverse cosine.
- do: 'Turn the question into a picture: find the point on the top half of the unit circle whose x-coordinate is −[[1|2]].'
  because: The cosine of an angle is the x-coordinate of its point, and the inverse cosine answers only with angles from 0 to π, which sweep the top half.
- do: The input is negative, so look on the top-left quarter, past [[π|2]].
  because: Left of the vertical axis every x-coordinate is negative, and the top-left quarter is the part of the top half that lies there.
- do: 'Start from the positive twin: the 60° point is ([[1|2]], [[√{3}|2]]), so cos 60° = [[1|2]].'
  because: "60° is the special angle whose point sits [[1|2]] to the right of center."
- do: 'Mirror that point across the vertical axis: it becomes (−[[1|2]], [[√{3}|2]]), at 180° − 60° = 120°.'
  because: The mirror keeps the height, flips the sign of the x-coordinate, and turns 60° into 180° − 60°, which lands in the top-left quarter as required.
- do: 'Convert to radians: 120° × [[π|180°]] = [[120π|180]] = [[2π|3]].'
  because: π radians is 180°, and 120 over 180 reduces to 2 over 3 when you divide top and bottom by 60.
- do: 'Write the answer: arccos(−[[1|2]]) = [[2π|3]].'
  because: '[[2π|3]] lies from 0 to π and its cosine is −[[1|2]], which is exactly what the definition asks for.'
a: arccos(−[[1|2]]) = [[2π|3]], which is 120°
check: 'Take the cosine of the answer: cos [[2π|3]] = −[[1|2]], the x-coordinate of the 120° point, and [[2π|3]] ≈ 2.09 (rounded) lies from 0 to π ≈ 3.14. The tempting −[[π|3]] fails both checks: it is below 0, and cos(−[[π|3]]) = +[[1|2]].'
visual:
  kind: unit_circle
  params:
    deg: 120
    coords: true
    label: "2π/3"
  caption: The point at 120° on the top half has x-coordinate −[[1|2]], so arccos(−[[1|2]]) = [[2π|3]].
id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/example
```

## The trap

Answering a negative input with a negative angle, the way the inverse sine does: arccos(−[[1|2]]) = −[[π|3]] is wrong. The inverse cosine never answers below 0. A negative input puts the point left of the vertical axis on the top half, so the answer is past [[π|2]], up to π: here [[2π|3]]. Catch the slip by taking the cosine of what you wrote: cos(−[[π|3]]) = +[[1|2]], the wrong sign.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw the unit circle and keep only its top half. Find the input on the horizontal axis, go straight up until you meet the circle, and the angle to that point is the answer. For the input [[1|2]] you meet the point at 60°, so arccos [[1|2]] = [[π|3]]. For any input strictly between −1 and 1, going up you meet the circle once and going down you would meet a second point, which is why the bottom half is left out. At 1 and −1 the two halves touch, so there is only the one point.
  visual:
    kind: unit_circle
    params:
      deg: 60
      coords: true
      label: π/3
    caption: Straight up from x = [[1|2]] you meet the top half once, at 60°, so arccos [[1|2]] = [[π|3]].
- label: As a story
  text: 'Think of a fuel gauge whose needle swings over the top of its dial, from pointing straight right to pointing straight left, and never dips below its pivot. If someone tells you only how far left or right the tip of the needle is, you can still name the exact reading, because the needle passes over each left-right spot once. A clock hand does not work this way: it goes all the way around, and the hand pointing at 2 sits exactly as far right as the hand pointing at 4.'
- label: With small numbers
  text: 'Walk along the top half and watch the cosine. In the table picture, the output row falls steadily from 1 down to −1 and never repeats a number, so cosine on the top half is a one-to-one function. That means you can read the table backward, from an output up to its input, and always get one answer: the highlighted −[[1|2]] points up to [[2π|3]].'
  visual:
    kind: fntable
    params:
      in: θ
      out: cos θ
      x:
      - "0"
      - π/3
      - π/2
      - "2π/3"
      - π
      "y":
      - "1"
      - "1/2"
      - "0"
      - −1/2
      - −1
      solve: −1/2
    caption: Along the top half the cosine only falls, so each output points back to exactly one angle.
- label: Why the inverse sine's half fails here
  text: 'Try the inverse sine''s half, the right side from −[[π|2]] up to [[π|2]]. Every point there sits on or to the right of the vertical axis, so every cosine there is 0 or more: no angle on that half has cosine −[[1|2]]. Also, the points at −[[π|3]] and [[π|3]] sit at the same left-right position, [[1|2]], so cosine on that half reaches [[1|2]] twice and cannot be run backward. The top half fixes both problems at once.'
  visual:
    kind: angle
    params:
      deg: 180
      start: -90
      hi: ""
      label: −90° to 90°
      square: false
      axes: true
    caption: The inverse sine's half-turn runs up the right side, where x is never negative, so it cannot serve the inverse cosine.
- label: As a rule of thumb
  text: Between 0 and 1 in, first quadrant out; 1 in, 0 out. Zero in, [[π|2]] out. Between −1 and 0 in, second quadrant out; −1 in, π out. The answer is never negative and never more than π, which is about 3.14, and an input above 1 or below −1 has no answer.
  visual:
    kind: quadrants
    params: {}
    caption: 'Inverse cosine answers live on the top half, from 0 to π: cosine is positive in quadrant I and negative in quadrant II, so the sign of the input picks the quadrant, and the inputs 1, 0 and −1 land on the axes at 0, [[π|2]] and π.'
```

## Ways to say and write it

```quarry-forms
words: Say arc cosine of x, inverse cosine of x, or cosine inverse of x. All three mean the angle whose cosine is x.
sentence: y is the inverse cosine of x when y is the angle from 0 to π, both ends included, whose cosine is x.
math:
- y = arccos x
- y = cos^{−1} x
- cos y = x and 0 <= y <= π
- 'Domain: −1 <= x <= 1, written [−1, 1] or {x | −1 <= x <= 1}'
- 'Range: 0 <= y <= π, written [0, π] or {y | 0 <= y <= π}'
analogy: 'A protractor: pick a spot on its straight edge, look straight up, and read the one angle on the curved rim above that spot.'
visual:
  kind: unit_circle
  params:
    deg: 45
    coords: true
    label: π/4
  caption: The input is the left-right leg, here [[√{2}|2]]; the answer is the angle to the point above it on the top half, here [[π|4]].
```

## Strategy

```quarry-strategy
title: Finding arccos x exactly
steps:
- 'Domain check: the input must be from −1 to 1. If it is not, write undefined and stop.'
- 'Sign check: a positive input lands on the top-right quarter, 0 lands straight up at [[π|2]], a negative input lands on the top-left quarter.'
- Name the special angle in that quarter whose point has the input as its x-coordinate, mirroring the positive twin when the input is negative.
- 'Test the answer: its cosine equals the input, and it lies from 0 to π.'
flow:
- ask: Is the input from −1 to 1, ends included?
  "yes": Go on.
  "no": 'Stop: arccos x is undefined, because no point on the unit circle has that x-coordinate.'
- ask: Is the input 0?
  "yes": The answer is [[π|2]], the top of the circle.
  "no": Go on.
- ask: Is the input positive?
  "yes": 'Look on the top-right quarter: the answer is from 0 up to [[π|2]].'
  "no": The input is negative, so look on the top-left quarter. The answer is past [[π|2]], up to π, and never negative.
- ask: Does the cosine of your answer equal the input, and is the answer from 0 to π?
  "yes": 'Done: write the exact value in radians unless degrees are asked for.'
  "no": 'Go back: you picked the wrong point or the wrong half.'
```

## Common mistakes

```quarry-counter
- wrong: arccos(−[[1|2]]) = −[[π|3]], because a negative input should give a negative angle, the way the inverse sine works.
  why: 'The inverse cosine never answers with a negative angle: its range is [0, π]. And −[[π|3]] does not even have the right cosine: turning 60° clockwise lands on the bottom right, where x is positive, so cos(−[[π|3]]) = [[1|2]].'
  right: arccos(−[[1|2]]) = [[2π|3]], the top-left point at 120°, where cos [[2π|3]] = −[[1|2]].
- wrong: arccos(−[[1|2]]) = [[4π|3]], because cos [[4π|3]] = −[[1|2]].
  why: The cosine is right, but [[4π|3]] (240°) is on the bottom half, past π. Many angles have cosine −[[1|2]]; the inverse cosine returns only its principal value, the one from 0 to π.
  right: arccos(−[[1|2]]) = [[2π|3]], the only angle from 0 to π with cosine −[[1|2]].
- wrong: cos^{−1} 0 = [[1|cos 0]] = 1, reading the small −1 as a power.
  why: In cos^{−1} the small −1 means run cosine backward, not one over cosine. One over cosine is a different function with its own name, secant.
  right: cos^{−1} 0 = arccos 0 = [[π|2]], because cos [[π|2]] = 0 and [[π|2]] lies from 0 to π.
- wrong: arccos 2 is some angle; look for it on the circle.
  why: The x-coordinates on the unit circle only reach from −1 to 1, so no angle has cosine 2. The number 2 is outside the domain [−1, 1].
  right: 'arccos 2 is undefined: there is no angle to find.'
```

## Tips

- Memory cue: **Sine takes the Side, Cosine takes the Cap.** Inverse sine answers sit on the right side of the circle, from −[[π|2]] to [[π|2]]; inverse cosine answers sit on the cap, the top half, from 0 to π.
- Check every answer before you write it: the cosine of your answer must give back the input, and the answer must lie from 0 to π. Both checks must pass.
- Small angle, big x: a small turn leaves the point far to the right. So [[√{3}|2]], the bigger x-value, goes with the smaller angle [[π|6]], and [[1|2]] goes with the bigger angle [[π|3]].
- Pattern for checking table work: in every row of this lesson's table, arccos x and arcsin x add to [[π|2]]. For x = −[[1|2]]: [[2π|3]] + (−[[π|6]]) = [[4π|6]] − [[π|6]] = [[3π|6]] = [[π|2]]. If your two answers do not add to [[π|2]], one or both are wrong: check each value and the half it sits on.
- Do not memorize the table. Rebuild any row in seconds: picture the top half of the unit circle, find the point whose x-coordinate is the input, and name its angle.
- Write the final answer as an exact value in radians, such as [[2π|3]], not 120° or 2.09, unless the question asks for degrees or a decimal.

## Reminders

```quarry-remind
- skill: Cosine is the x-coordinate
  text: 'The point at angle θ on the unit circle is (cos θ, sin θ): the 60° point is ([[1|2]], [[√{3}|2]]), so cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].'
- skill: Signs by quadrant
  text: 'Left of the vertical axis every x-coordinate is negative, so cosine is negative in quadrant II: cos 150° = −[[√{3}|2]].'
- skill: Mirror across the vertical axis
  text: 'Reflecting a point across the vertical axis keeps its height, flips the sign of its x-coordinate, and turns the angle θ into 180° − θ: the 60° point ([[1|2]], [[√{3}|2]]) becomes the 120° point (−[[1|2]], [[√{3}|2]]).'
- skill: Degrees to radians
  text: 'Multiply by [[π|180°]] and reduce: 120° × [[π|180°]] = [[120π|180]] = [[2π|3]].'
- skill: Square brackets include the end
  text: '[0, π] contains 0 and π themselves, so arccos 1 = 0 and arccos(−1) = π are allowed answers.'
- skill: The horizontal line test
  text: 'A function can be run backward only if no horizontal line crosses its graph twice: y = x² fails, since the line y = 4 crosses it at x = −2 and at x = 2.'
- skill: The inverse sine's range
  text: 'arcsin x answers from −[[π|2]] to [[π|2]], the right half of the circle, so a negative input gives a negative angle: arcsin(−[[√{2}|2]]) = −[[π|4]].'
- skill: Rough sizes of √{2}, √{3} and π
  text: √{2} ≈ 1.41, √{3} ≈ 1.73 and π ≈ 3.14, all rounded, so [[√{2}|2]] ≈ 0.71, [[√{3}|2]] ≈ 0.87 and [[π|2]] ≈ 1.57.
- skill: Subtracting a negative
  text: 'Subtracting a negative is adding the positive: 5 − (−2) = 5 + 2 = 7, and [[3π|4]] − (−[[π|4]]) = [[3π|4]] + [[π|4]].'
- skill: Fractions over a common bottom
  text: 'With matching bottoms, add the tops: [[3π|4]] + [[π|4]] = [[4π|4]] = π. If the bottoms differ, multiply top and bottom to match first: [[2π|3]] = [[4π|6]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the right end, arccos 1'
  q: 'Evaluate arccos 1. In words: the input is 1; find the angle from 0 to π whose cosine is 1.'
  steps:
  - do: 'Check the input: 1 is in [−1, 1].'
    because: The square bracket at 1 means 1 itself is included.
  - do: Find the point on the top half whose x-coordinate is 1.
    because: Cosine is the x-coordinate of the point on the unit circle.
  - do: 'The only such point is (1, 0), at the far right, where you have not turned at all: the angle is 0.'
    because: The circle has radius 1, so it reaches x = 1 at one point only, the starting point of every angle.
  a: arccos 1 = 0
  check: cos 0 = 1, and 0 is the left end of the range [0, π], which the square bracket includes. 2π also has cosine 1, but it is past π, so it is not the answer.
  visual:
    kind: unit_circle
    params:
      deg: 0
      coords: true
      label: "0"
    caption: With no turn at all the point sits at (1, 0), so arccos 1 = 0.
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-1-almost-trivial-arccos-1
- title: 'rung 2: a positive input, arccos [[√{3}|2]]'
  q: 'Evaluate arccos [[√{3}|2]]. In words: the input is [[√{3}|2]]; find the angle from 0 to π whose cosine is [[√{3}|2]].'
  steps:
  - do: 'Check the input: [[√{3}|2]] ≈ 0.87 (rounded), which is between −1 and 1.'
    because: √{3} ≈ 1.73, and half of that is about 0.87.
  - do: The input is positive, so look on the top-right quarter, from 0 up to [[π|2]].
    because: Right of the vertical axis every x-coordinate is positive.
  - do: The special point there with x-coordinate [[√{3}|2]] is the 30° point, ([[√{3}|2]], [[1|2]]).
    because: 'Small angle, big x: a small turn leaves the point far to the right, so 30° has the bigger x-coordinate [[√{3}|2]], while 60° has [[1|2]].'
  - do: 'Convert to radians: 30° × [[π|180°]] = [[30π|180]] = [[π|6]].'
    because: "30 over 180 reduces to 1 over 6 when you divide top and bottom by 30."
  a: arccos [[√{3}|2]] = [[π|6]]
  check: 'cos [[π|6]] = [[√{3}|2]], and [[π|6]] lies from 0 to π. The tempting [[π|3]] fails: cos [[π|3]] = [[1|2]], not [[√{3}|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 30
      coords: true
      label: π/6
    caption: The 30° point sits [[√{3}|2]] to the right of center, so arccos [[√{3}|2]] = [[π|6]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-2-a-positive-input-arccos-3-2
- title: 'rung 3: the middle, arccos 0'
  q: 'Evaluate arccos 0. In words: the input is 0; find the angle from 0 to π whose cosine is 0.'
  steps:
  - do: 'Check the input: 0 is between −1 and 1.'
    because: "0 is the middle of the domain [−1, 1]."
  - do: 'Find the point on the top half whose x-coordinate is 0: it is (0, 1), straight up.'
    because: An x-coordinate of 0 means neither left nor right of center, and on the top half that is the very top.
  - do: 'Straight up is a quarter turn: 90°, which is [[π|2]].'
    because: A full turn is 2π, and a quarter of 2π is [[2π|4]] = [[π|2]].
  a: arccos 0 = [[π|2]]
  check: 'cos [[π|2]] = 0, the x-coordinate of (0, 1), and [[π|2]] lies from 0 to π. The tempting answer 0 fails: cos 0 = 1, not 0. The inverse sine does give arcsin 0 = 0, which is why the two get mixed up.'
  visual:
    kind: unit_circle
    params:
      deg: 90
      coords: true
      label: π/2
    caption: Straight up, the point (0, 1) is neither left nor right, so arccos 0 = [[π|2]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-3-the-middle-arccos-0
- title: 'rung 4: the left end, arccos(−1)'
  q: 'Evaluate arccos(−1). In words: the input is −1; find the angle from 0 to π whose cosine is −1.'
  steps:
  - do: 'Check the input: −1 is in [−1, 1].'
    because: The square bracket at −1 means −1 itself is included.
  - do: 'Find the point on the top half whose x-coordinate is −1: it is (−1, 0), at the far left.'
    because: The circle has radius 1, so it reaches x = −1 at one point only, the far left.
  - do: 'Reaching the far left takes a half turn: 180°, which is π.'
    because: A half turn is half of 2π.
  a: arccos(−1) = π
  check: 'cos π = −1, and π is the right end of [0, π], included by the square bracket. Two tempting answers fail: −π also has cosine −1 but is negative, outside the range; −[[π|2]] is the inverse sine''s answer for −1, and cos(−[[π|2]]) = 0.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      coords: true
      label: π
    caption: A half turn reaches the far left point (−1, 0), so arccos(−1) = π.
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-4-the-left-end-arccos-1
- title: 'rung 5: a negative input, arccos(−[[√{2}|2]])'
  q: 'Evaluate arccos(−[[√{2}|2]]). In words: the input is −[[√{2}|2]]; find the angle from 0 to π whose cosine is −[[√{2}|2]].'
  steps:
  - do: 'Check the input: −[[√{2}|2]] ≈ −0.71 (rounded), which is between −1 and 1.'
    because: √{2} ≈ 1.41, and half of that is about 0.71.
  - do: The input is negative, so look on the top-left quarter, past [[π|2]].
    because: Left of the vertical axis every x-coordinate is negative.
  - do: 'Start from the positive twin: the 45° point is ([[√{2}|2]], [[√{2}|2]]).'
    because: "45° is the special angle whose x-coordinate is [[√{2}|2]]."
  - do: 'Mirror it across the vertical axis: (−[[√{2}|2]], [[√{2}|2]]), at 180° − 45° = 135°.'
    because: The mirror keeps the height, flips the sign of the x-coordinate, and lands in the top-left quarter.
  - do: 'Convert to radians: 135° × [[π|180°]] = [[135π|180]] = [[3π|4]].'
    because: "135 over 180 reduces to 3 over 4 when you divide top and bottom by 45."
  a: arccos(−[[√{2}|2]]) = [[3π|4]]
  check: 'cos [[3π|4]] = −[[√{2}|2]], the x-coordinate of the 135° point, and [[3π|4]] lies from 0 to π. The tempting −[[π|4]] fails twice: it is negative, and cos(−[[π|4]]) = +[[√{2}|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 135
      coords: true
      label: "3π/4"
    caption: The 135° point is the mirror image of the 45° point, with x-coordinate −[[√{2}|2]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-5-a-negative-input-arccos-2-2
- title: 'rung 6: the look-alike, arccos(−[[√{3}|2]])'
  q: 'Evaluate arccos(−[[√{3}|2]]). In words: the input is −[[√{3}|2]]; find the angle from 0 to π whose cosine is −[[√{3}|2]].'
  steps:
  - do: 'Check the input: −[[√{3}|2]] ≈ −0.87 (rounded), which is between −1 and 1.'
    because: √{3} ≈ 1.73, and half of that is about 0.87.
  - do: The input is negative, so look on the top-left quarter, past [[π|2]].
    because: Left of the vertical axis every x-coordinate is negative.
  - do: 'Start from the positive twin: the 30° point is ([[√{3}|2]], [[1|2]]).'
    because: 'Small angle, big x: of 30° and 60°, the smaller angle has the bigger x-coordinate, [[√{3}|2]].'
  - do: 'Mirror it across the vertical axis: (−[[√{3}|2]], [[1|2]]), at 180° − 30° = 150°.'
    because: The mirror keeps the height, flips the sign of the x-coordinate, and lands in the top-left quarter.
  - do: 'Convert to radians: 150° × [[π|180°]] = [[150π|180]] = [[5π|6]].'
    because: "150 over 180 reduces to 5 over 6 when you divide top and bottom by 30."
  a: arccos(−[[√{3}|2]]) = [[5π|6]]
  check: 'cos [[5π|6]] = −[[√{3}|2]], the x-coordinate of the 150° point, and [[5π|6]] lies from 0 to π. Two look-alikes fail: [[2π|3]] has cosine −[[1|2]], not −[[√{3}|2]]; [[7π|6]] has the right cosine but sits on the bottom half, past π.'
  visual:
    kind: unit_circle
    params:
      deg: 150
      coords: true
      label: "5π/6"
    caption: The 150° point, the mirror of the 30° point, sits [[√{3}|2]] to the left of center.
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-6-the-look-alike-arccos-3-2
- title: 'rung 7: an input that looks like an angle, arccos([[π|2]])'
  q: 'Evaluate arccos([[π|2]]). In words: the input is the number [[π|2]]; find the angle from 0 to π whose cosine is [[π|2]].'
  steps:
  - do: 'Remember what the input is: a cosine value, a left-right position, even though [[π|2]] looks like an angle.'
    because: The inverse cosine takes a position in and gives an angle out.
  - do: 'Check the input: [[π|2]] ≈ 1.57 (rounded), which is more than 1.'
    because: π ≈ 3.14, and half of that is about 1.57.
  - do: 'Stop: arccos([[π|2]]) is undefined.'
    because: Every point on the unit circle has its x-coordinate from −1 to 1, so no angle has cosine 1.57.
  a: 'Undefined: [[π|2]] ≈ 1.57 is outside the domain [−1, 1].'
  check: 'The tempting answer 0 comes from cos [[π|2]] = 0, which runs the other way: the angle [[π|2]] goes in and 0 comes out. Try 0 here: cos 0 = 1, not [[π|2]], so 0 fails.'
  visual:
    kind: number_line
    params:
      lo: -1
      hi: 1
      lo_closed: true
      hi_closed: true
      marks:
      - - -1
        - −1
      - - 0
        - "0"
      - - 1
        - "1"
      - - 1.5708
        - '[[π|2]]'
      notation: true
    caption: The domain [−1, 1] is shaded; [[π|2]] ≈ 1.57 sits to the right of it, so it has no inverse cosine.
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-7-an-input-that-looks-like-an-angle-arccos-2
- title: 'rung 8: both inverses at once, arccos(−[[√{2}|2]]) − arcsin(−[[√{2}|2]])'
  q: 'Evaluate arccos(−[[√{2}|2]]) − arcsin(−[[√{2}|2]]). In words: find each angle, then subtract the second from the first.'
  steps:
  - do: 'Find arccos(−[[√{2}|2]]): the input is negative, so the point is on the top-left quarter, at 135°, which is [[3π|4]].'
    because: The inverse cosine answers on the top half, and the 135° point is (−[[√{2}|2]], [[√{2}|2]]).
  - do: 'Find arcsin(−[[√{2}|2]]): the input is negative, so the point is on the lower part of the right half, at −45°, which is −[[π|4]].'
    because: The inverse sine answers on the right half, from −[[π|2]] to [[π|2]], and the −45° point is ([[√{2}|2]], −[[√{2}|2]]), whose height, the sine, is −[[√{2}|2]].
  - do: Notice that one input gave two different angles, [[3π|4]] and −[[π|4]].
    because: 'The two functions answer on different halves: the inverse sine on the right side, the inverse cosine on the cap.'
  - do: 'Rewrite the subtraction: [[3π|4]] − (−[[π|4]]) = [[3π|4]] + [[π|4]].'
    because: Subtracting a negative is adding the positive.
  - do: 'Add: [[3π|4]] + [[π|4]] = [[4π|4]] = π.'
    because: 'The bottoms match, so add the tops: 3π + π = 4π, and 4π over 4 is π.'
  a: π
  check: 'Redo it in degrees: 135° − (−45°) = 135° + 45° = 180°, which is π. Each piece checks on its own: cos [[3π|4]] = −[[√{2}|2]] and sin(−[[π|4]]) = −[[√{2}|2]].'
  visual:
    kind: note
    params:
      lines:
      - arccos(−[[√{2}|2]]) = [[3π|4]], on the top half
      - arcsin(−[[√{2}|2]]) = −[[π|4]], on the right half
      - '[[3π|4]] − (−[[π|4]]) = [[3π|4]] + [[π|4]] = π'
    caption: One input, two halves, two different angles.
  id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/ladder/rung-8-both-inverses-at-once-arccos-2-2-arcsin-2-2
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/flash/in-plain-words-what-does-arccos
  q: In plain words, what does arccos x ask for?
  a: |-
    The one angle from 0 to π whose cosine is x.
    Picture a protractor whose straight edge reads −1 at the left end and 1 at the right end: find x on the edge, look straight up to the rim and read the angle there.
- id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/flash/what-are-the-domain-and-range
  q: What are the domain and range of arccos?
  a: |-
    Domain: [−1, 1], the inputs it accepts.
    Range: [0, π], the angles it gives back.
- id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/flash/what-is-arccos-2-2
  q: What is arccos(−[[√{2}|2]])?
  a: |-
    [[3π|4]]
    The twin without the minus sign is arccos([[√{2}|2]]) = [[π|4]]. A negative input lands on the top-left quarter, so mirror it across the vertical axis: π − [[π|4]] = [[4π|4]] − [[π|4]] = [[3π|4]].
    Not −[[π|4]]: arccos never answers below 0.
- id: trigonometry/inverse-trigonometric-functions/the-inverse-cosine/flash/why-does-arccos-answer-from-0
  q: Why does arccos answer from 0 to π instead of from −[[π|2]] to [[π|2]]?
  a: |-
    From 0 to π, the left-right position on the unit circle slides from 1 down to −1 without turning back, so each input from −1 to 1 gets exactly one angle.
    From −[[π|2]] to [[π|2]], the position is never negative, and it repeats: [[π|6]] and −[[π|6]] both sit at [[√{3}|2]].
```
