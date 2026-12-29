---
id: "621bbb62-2ac7-5678-9d54-10d509b3c191"
slug: the-inverse-sine
title: The inverse sine
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The inverse sine

## In plain words

Sine takes an angle and gives back a height. Picture a Ferris wheel with radius 1. Your seat starts level with the hub, on the right. Turn the wheel through an angle, and sine tells you your height: above the hub is positive, below is negative. The inverse sine asks the reverse question: your seat is at height [[1|2]], so how far did the wheel turn? The catch: every lap passes that height twice, once rising and once falling. So everyone agrees to use only the right side, from straight down to straight up, counting a downward turn as negative. There, each height from −1 to 1 shows up exactly once. That one angle is the answer, called the principal value.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 30
  coords: true
  label: π/6
caption: 'arcsin([[1|2]]) = [[π|6]]: on the right half of the circle, the point at height [[1|2]] sits at the angle [[π|6]].'
```

![The unit circle with the point π/6 at 30° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/the-inverse-sine-picture-1.svg)

## Why it works

An inverse must give one answer, and sine repeats, so we use sine only on its restricted domain [−[[π|2]], [[π|2]]]. There sine climbs from −1 to 1 and passes the horizontal line test: each height comes from exactly one angle, so the reverse is a function. This piece is a convention, chosen because it holds the first-quadrant angles and is centered at 0, so the answer for −[[1|2]] is the answer for [[1|2]] with a minus sign. If everyone picked a different piece, answers would disagree. The domain is [−1, 1] because no point on the unit circle sits above 1 or below −1.

## The rule

y = arcsin x, also written y = sin^{−1} x, means sin y = x and −[[π|2]] ≤ y ≤ [[π|2]].
Domain: [−1, 1]. Range: [−[[π|2]], [[π|2]]], which is −90° to 90°.

## How to do it

1. Turn the question into a sine question: y = arcsin x asks for the angle y from −[[π|2]] to [[π|2]] with sin y = x. The input x is a height; the answer y is an angle.
2. Check the input: if x is below −1 or above 1, stop. arcsin x is undefined.
3. Find the point on the right half of the unit circle whose height is x. Its angle is the answer: positive above the x-axis, negative below, 0 on it. The strategy below does this for the special heights.
4. Check the answer: it lies between −[[π|2]] and [[π|2]], and its sine gives back x.

## Table

```quarry-table
head:
- x, a height
- arcsin x
- in degrees
- the turn from the right end
rows:
- - −1
  - −[[π|2]]
  - −90°
  - a quarter turn clockwise
- - −[[√{3}|2]]
  - −[[π|3]]
  - −60°
  - "60° clockwise"
- - −[[√{2}|2]]
  - −[[π|4]]
  - −45°
  - "45° clockwise"
- - −[[1|2]]
  - −[[π|6]]
  - −30°
  - "30° clockwise"
- - "0"
  - "0"
  - "0°"
  - no turn
- - '[[1|2]]'
  - '[[π|6]]'
  - "30°"
  - "30° counterclockwise"
- - '[[√{2}|2]]'
  - '[[π|4]]'
  - "45°"
  - "45° counterclockwise"
- - '[[√{3}|2]]'
  - '[[π|3]]'
  - "60°"
  - "60° counterclockwise"
- - "1"
  - '[[π|2]]'
  - "90°"
  - a quarter turn counterclockwise
```

## Worked example

```quarry-example
title: An exact value with a negative input
q: Evaluate arcsin(−[[√{3}|2]]) exactly.
steps:
- do: 'Say what it asks: the input −[[√{3}|2]] is a height. Find the one angle from −[[π|2]] to [[π|2]] whose sine is −[[√{3}|2]].'
  because: 'That is the definition of arcsin: the angle on the right half of the unit circle at the given height.'
- do: 'Check the input: √{3} ≈ 1.732, so −[[√{3}|2]] ≈ −0.866, which is between −1 and 1.'
  because: Heights on the unit circle run from −1 to 1, so this check tells you an answer exists.
- do: Drop the minus sign for a moment. The angle from 0 to [[π|2]] with sine [[√{3}|2]] is [[π|3]], which is 60°.
  because: The point at [[π|3]] is ([[1|2]], [[√{3}|2]]), so its height is [[√{3}|2]].
- do: 'Put the sign back. The height is negative, so the point is below the x-axis on the right half: make the same turn clockwise, −[[π|3]].'
  because: 'The point at −[[π|3]] is the mirror image of the point at [[π|3]] across the x-axis: same distance across, opposite height.'
- do: 'Confirm the range: −90° < −60° < 90°, so −[[π|3]] is between −[[π|2]] and [[π|2]].'
  because: arcsin answers only with angles in that stretch, and on a number line −90 sits to the left of −60.
- do: Set aside [[4π|3]] (240°) and [[5π|3]] (300°). Both have sine −[[√{3}|2]], but both are bigger than [[π|2]].
  because: '[[4π|3]] is on the left half; [[5π|3]] is the same point as −[[π|3]], reached the long way around, so it is outside the range.'
a: arcsin(−[[√{3}|2]]) = −[[π|3]], which is −60°
check: 'Take the sine of the answer: the point at −[[π|3]] is ([[1|2]], −[[√{3}|2]]), so sin(−[[π|3]]) = −[[√{3}|2]], the input. Second way, with the 30-60-90 triangle of hypotenuse 1: the side across from the 60° angle is [[√{3}|2]], and at −60° the triangle hangs below the x-axis, so the height is −[[√{3}|2]].'
visuals:
- kind: unit_circle
  params:
    deg: -60
    coords: true
    label: −π/3
  caption: 'At −[[π|3]], a 60° turn clockwise, the point is ([[1|2]], −[[√{3}|2]]): its height is the input.'
- kind: coterminal
  params:
    a: -60
    b: 300
  caption: −60° and 300° end at the same point, but only −60°, which is −[[π|3]], lies in the range of arcsin.
id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/example
```

## The trap

Answering with an angle outside the range. For arcsin(−[[1|2]]) it is tempting to write [[7π|6]] or [[11π|6]]: both have sine −[[1|2]], but neither lies between −[[π|2]] and [[π|2]]. The inverse sine answers only with angles from −90° to 90°, so a negative input always gets a negative angle, here −[[π|6]]. Before you write any arcsin answer, check that it lies in that stretch.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the unit circle and cover its left half. What remains runs from the bottom, at −[[π|2]], through the right end, at 0, up to the top, at [[π|2]]. Climbing this half, the height rises from −1 to 1 and passes each value once. To find arcsin x, slide along the half to the point at height x and read its angle: positive above the x-axis, negative below.'
  visual:
    kind: unit_circle
    params:
      deg: -30
      coords: true
      label: −π/6
    caption: On the right half, the height −[[1|2]] belongs to −[[π|6]], a 30° turn clockwise.
- label: As a story
  text: 'The hour hand of a clock points at 3 at three in the morning, at three in the afternoon, and again every day after. Told only that the hand points at 3, you cannot know which time it was, so people agree on a rule: give this morning''s time. The inverse sine works the same way. Many angles have sine [[1|2]]: [[π|6]], [[5π|6]], [[13π|6]] and more. The rule “give the angle from −[[π|2]] to [[π|2]]” picks [[π|6]]. That chosen answer is the principal value.'
  visual:
    kind: coterminal
    params:
      a: 30
      b: 390
    caption: "30° and 390° end at the same point, so they share the sine [[1|2]]; the inverse sine names only 30°, which is [[π|6]]."
- label: With small numbers
  text: 'Read sine facts backward, keeping only angles from −[[π|2]] to [[π|2]]. In the table, the top row holds heights and the bottom row holds angles. The highlighted column under [[1|2]] says arcsin([[1|2]]) = [[π|6]], because sin [[π|6]] = [[1|2]]. The column under −[[1|2]] holds −[[π|6]]: same size, opposite sign. The two end columns are the bottom and the top of the circle.'
  visual:
    kind: fntable
    params:
      in: x
      out: arcsin x
      x:
      - −1
      - −1/2
      - "0"
      - "1/2"
      - "1"
      "y":
      - −π/2
      - −π/6
      - "0"
      - π/6
      - π/2
      eval:
      - "1/2"
    caption: Each column pairs a height with the one angle in the range that has it.
- label: As a rule of thumb
  text: 'Input between 0 and 1: the angle is in the first quadrant. Input between −1 and 0: the angle is in the fourth quadrant, written as a negative angle such as −[[π|6]], never as [[11π|6]]. Zero in, zero out; 1 in, [[π|2]] out, straight up; −1 in, −[[π|2]] out, straight down. The answer is never in the second or third quadrant, because those make up the left half of the circle. An input above 1 or below −1 has no answer at all.'
  visual:
    kind: quadrants
    params: {}
    caption: 'Sine is positive in quadrants I and II and negative in III and IV; the inverse sine answers only on the right half: inside quadrant I or IV, or at one of the three axis points on that half, 0 pointing right, [[π|2]] straight up and −[[π|2]] straight down.'
- label: Why it must be true
  text: 'A machine can be run backward only if each output came from exactly one input; otherwise, handed an output, you could not say which input made it. Sine on all angles fails this: [[π|6]] and [[5π|6]] both give [[1|2]]. On the restricted domain from −[[π|2]] to [[π|2]], sine is a one-to-one function: its heights only go up, so no height repeats. Turn every arrow around and you get a function, the inverse sine. Its inputs are the old outputs, heights from −1 to 1, and its outputs are the old inputs, angles from −[[π|2]] to [[π|2]].'
  visual:
    kind: mapping
    params:
      pairs:
      - - −π/2
        - −1
      - - −π/6
        - −1/2
      - - "0"
        - "0"
      - - π/6
        - "1/2"
      - - π/2
        - "1"
      ok: true
    caption: On the restricted domain each angle sends its arrow to a different height, so every arrow can be turned around.
```

## Ways to say and write it

```quarry-forms
words: Say “y is the inverse sine of x” or “y is the arcsine of x” (ARK-sine). Read sin^{−1} x aloud as “inverse sine of x”, not “sine to the minus one”.
sentence: y is the angle from −[[π|2]] to [[π|2]], ends included, whose sine is x.
math:
- y = arcsin x
- y = sin^{−1} x, the same thing; the −1 is a label, not a power
- sin y = x and −[[π|2]] ≤ y ≤ [[π|2]]
- 'domain: −1 ≤ x ≤ 1, that is [−1, 1], that is {x | −1 ≤ x ≤ 1}'
- 'range: −[[π|2]] ≤ y ≤ [[π|2]], that is [−[[π|2]], [[π|2]]], or −90° ≤ y ≤ 90° in degrees'
- 'graph: the piece of y = sin x from (−[[π|2]], −1) to ([[π|2]], 1), mirrored across the line y = x; it rises from (−1, −[[π|2]]) through (0, 0) to (1, [[π|2]])'
analogy: 'A Ferris wheel of radius 1: from your seat''s height, say how far the wheel turned, counting only the right side, from straight down to straight up.'
visual:
  kind: machine
  params:
    input: "1/2"
    rule: 'arcsin: which angle from −π/2 to π/2 has this sine?'
    output: π/6
  caption: 'A height goes in and an angle comes out: the sine machine run backward.'
```

## Strategy

```quarry-strategy
title: Exact values of arcsin x
steps:
- Check that −1 ≤ x ≤ 1. If not, write undefined and stop.
- 'Drop the sign of x for now. If the positive version looks unfamiliar, rewrite it: 0.5 = [[1|2]], [[1|√{2}]] = [[√{2}|2]].'
- 'Name the angle from 0 to [[π|2]] with that sine: sin 0 = 0, sin [[π|6]] = [[1|2]], sin [[π|4]] = [[√{2}|2]], sin [[π|3]] = [[√{3}|2]], sin [[π|2]] = 1.'
- 'Put the sign back. If x is positive or 0, the angle from the last step is the answer. If x is negative, the answer is that angle with a minus sign: the same turn made clockwise, which lands below the x-axis where heights are negative.'
- 'Check: the answer lies between −[[π|2]] and [[π|2]], and its sine equals x.'
flow:
- ask: Is x between −1 and 1, ends included?
  "yes": Go on.
  "no": 'Stop: arcsin x is undefined, because no point on the unit circle is that high or that low.'
- ask: 'Ignoring its sign, is x a special height: 0, [[1|2]], [[√{2}|2]], [[√{3}|2]] or 1, perhaps in disguise, such as 0.5 or [[1|√{2}]]?'
  "yes": Name the angle from 0 to [[π|2]] with that sine, and go on.
  "no": The angle exists but is not a special angle. Leave the exact answer as arcsin x.
- ask: Is x negative?
  "yes": 'Answer with the negative of that angle: a clockwise turn into the lower right quarter.'
  "no": 'Answer with the angle itself: it is in the upper right quarter, or it is 0.'
```

## Common mistakes

```quarry-counter
- wrong: Reading sin^{−1} x as [[1|sin x]], one over sine.
  why: 'Here the −1 is the label for an inverse function, the same label as in f^{−1}. It is not a power. Watch the difference: sin² x does mean (sin x)², but sin^{−1} x does not mean (sin x)^{−1}.'
  right: 'sin^{−1} x is arcsin x, an angle: sin^{−1}([[1|2]]) = [[π|6]]. One over sine is written [[1|sin x]], (sin x)^{−1} or csc x.'
- wrong: arcsin([[π|6]]) = [[1|2]].
  why: This runs the machine the wrong way. arcsin takes a height and gives back an angle; sine is the one that takes the angle [[π|6]] and gives the height [[1|2]].
  right: 'sin [[π|6]] = [[1|2]], so arcsin([[1|2]]) = [[π|6]]: one fact read in two directions.'
- wrong: arcsin(−1) = [[3π|2]].
  why: 'sin [[3π|2]] = −1 is true: [[3π|2]] names the bottom of the circle. But [[3π|2]] is bigger than [[π|2]], so it is outside the range.'
  right: 'arcsin(−1) = −[[π|2]]: the same bottom point, reached by a quarter turn clockwise.'
- wrong: arcsin(0) = π.
  why: sin π = 0 is true, but π points to the left end of the circle, outside the right half.
  right: 'arcsin(0) = 0: the right end of the circle, at height 0, with no turn at all.'
- wrong: Writing an angle for arcsin(2), such as one near 90°.
  why: No point on the unit circle has height 2; the highest point has height 1. The input is outside the domain [−1, 1].
  right: arcsin(2) is undefined. Write the word undefined, not an angle.
```

## Tips

- **Memory device:** sine climbs the right side. Every arcsin answer sits on the right half of the unit circle, from −90° at the bottom to 90° at the top.
- Check every answer twice: the sine of your angle must give back the input, and the angle must lie between −[[π|2]] and [[π|2]]. If either check fails, the answer is wrong.
- Sign shortcut: a positive input gives a positive angle; a negative input gives the negative of the same angle. arcsin(−[[√{2}|2]]) = −arcsin([[√{2}|2]]) = −[[π|4]].
- Do not memorize the table of nine values. Rebuild it in ten seconds from the five special sines and the sign shortcut.
- Write exact answers such as −[[π|3]], not decimals such as −1.047, and use radians unless the problem uses degrees.
- Say sin^{−1} x out loud as “inverse sine of x” or “arcsine of x”, never “sine to the minus one”. Saying it right keeps you from reading it as one over sine.

## Reminders

```quarry-remind
- skill: Sine is a height
  text: 'On the unit circle, sin θ is the y-coordinate, the height, of the point at angle θ. Example: the point at [[π|2]] is (0, 1), so sin [[π|2]] = 1.'
- skill: The five special sines
  text: 'sin 0 = 0, sin [[π|6]] = [[1|2]], sin [[π|4]] = [[√{2}|2]], sin [[π|3]] = [[√{3}|2]], sin [[π|2]] = 1. Memory device: the tops count √{0}, √{1}, √{2}, √{3}, √{4}, always over 2.'
- skill: Negative angles turn clockwise
  text: '−[[π|6]] is a 30° turn clockwise from the positive x-axis. It lands at the mirror image of the [[π|6]] point across the x-axis: same distance across, opposite height, so sin(−[[π|6]]) = −[[1|2]].'
- skill: Coterminal angles
  text: 'Angles that differ by a full turn, 360° or 2π, end at the same point and have the same sine. Example: −60° + 360° = 300°, so −[[π|3]] and [[5π|3]] name one point.'
- skill: Radians to degrees
  text: 'π = 180°, so divide 180° by the bottom: [[π|6]] = 30°, [[π|4]] = 45°, [[π|3]] = 60°, [[π|2]] = 90°.'
- skill: Square brackets include the end
  text: '[−1, 1] means every number from −1 to 1, both ends included. Example: 1 is in it, 1.5 is not.'
- skill: Sizing up a root
  text: '√{2} ≈ 1.414 and √{3} ≈ 1.732, so [[√{2}|2]] ≈ 0.707 and [[√{3}|2]] ≈ 0.866: both between 0 and 1.'
- skill: Rationalizing
  text: '[[1|√{2}]] = [[1|√{2}]] · [[√{2}|√{2}]] = [[√{2}|2]]. Multiplying by [[√{2}|√{2}]], which is 1, changes the look, not the value.'
- skill: Adding fractions of π
  text: 'Give both the same bottom first: −[[π|3]] + [[π|6]] = −[[2π|6]] + [[π|6]] = −[[π|6]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the top of the circle'
  q: Evaluate arcsin(1).
  steps:
  - do: 'Say what it asks: the input 1 is a height. Find the angle from −[[π|2]] to [[π|2]] whose sine is 1.'
    because: arcsin x always means the angle in that stretch whose sine is x.
  - do: 'Check the input: 1 is in [−1, 1].'
    because: The square bracket at 1 means the end itself is allowed.
  - do: 'Find the point at height 1: the top of the circle, (0, 1), a quarter turn counterclockwise, at the angle [[π|2]].'
    because: A circle of radius 1 reaches 1 unit above its center only at the very top.
  - do: 'Confirm the angle is in the range: [[π|2]] is the top end of [−[[π|2]], [[π|2]]], and that end is included.'
    because: The range is written with square brackets too.
  a: arcsin(1) = [[π|2]], which is 90°
  check: 'sin [[π|2]] is the height of the point (0, 1), which is 1: the input comes back.'
  visual:
    kind: unit_circle
    params:
      deg: 90
      coords: true
      label: π/2
    caption: The only point at height 1 is the top of the circle, at [[π|2]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-1-the-top-of-the-circle
- title: 'rung 2: a special height above the axis'
  q: Evaluate arcsin([[1|2]]).
  steps:
  - do: 'Say what it asks: find the angle from −[[π|2]] to [[π|2]] whose sine is [[1|2]].'
    because: The input [[1|2]] is a height, and arcsin returns the angle on the right half at that height.
  - do: 'Check the input: [[1|2]] = 0.5, which is between −1 and 1.'
    because: Heights on the unit circle never go above 1 or below −1, so an answer exists.
  - do: The input is positive, so look in the upper right quarter. The point at [[π|6]] (30°) is ([[√{3}|2]], [[1|2]]), so its height is [[1|2]].
    because: In the 30-60-90 triangle with hypotenuse 1, the side across from the 30° angle is [[1|2]].
  - do: Set aside [[5π|6]] (150°). Its sine is also [[1|2]], but it is bigger than [[π|2]].
    because: '[[5π|6]] is on the left half of the circle, outside the range, and arcsin gives only the one answer in its range.'
  a: arcsin([[1|2]]) = [[π|6]], which is 30°
  check: sin [[π|6]] = [[1|2]], the input, and 30° is between −90° and 90°.
  visual:
    kind: special_triangles
    params: {}
    caption: In the 30-60-90 triangle the side across from 30° is half the hypotenuse, which is why sin 30° = [[1|2]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-2-a-special-height-above-the-axis
- title: 'rung 3: the answer in degrees'
  q: Evaluate arcsin([[√{2}|2]]) and give the answer in degrees.
  steps:
  - do: 'Say what it asks: find the angle from −90° to 90° whose sine is [[√{2}|2]], written in degrees.'
    because: The range from −[[π|2]] to [[π|2]] is the same stretch as −90° to 90°, since π = 180°.
  - do: 'Check the input: √{2} ≈ 1.414, so [[√{2}|2]] ≈ 0.707, which is between −1 and 1.'
    because: An answer exists only for heights from −1 to 1.
  - do: The input is positive, so look in the upper right quarter. The point at 45° is ([[√{2}|2]], [[√{2}|2]]), so its height is [[√{2}|2]].
    because: In the 45-45-90 triangle with hypotenuse 1, each leg is [[√{2}|2]].
  - do: 'Write the angle in degrees: 45°.'
    because: The question asks for degrees; in radians the same angle is [[π|4]], since 180° ÷ 4 = 45°.
  a: arcsin([[√{2}|2]]) = 45°, which is [[π|4]] in radians
  check: sin 45° = [[√{2}|2]], the input, and 45° is between −90° and 90°.
  visual:
    kind: unit_circle
    params:
      deg: 45
      coords: true
      label: "45°"
    caption: At 45° the height and the distance across are equal, both [[√{2}|2]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-3-the-answer-in-degrees
- title: 'rung 4: the first negative input'
  q: Evaluate arcsin(−[[1|2]]).
  steps:
  - do: 'Say what it asks: find the angle from −[[π|2]] to [[π|2]] whose sine is −[[1|2]].'
    because: That is what arcsin means.
  - do: 'Check the input: −[[1|2]] = −0.5, which is between −1 and 1.'
    because: So an answer exists.
  - do: 'Drop the sign for a moment: the angle from 0 to [[π|2]] with sine [[1|2]] is [[π|6]].'
    because: The point at [[π|6]] is ([[√{3}|2]], [[1|2]]).
  - do: 'Put the sign back: the height is negative, so the point is below the x-axis on the right half. Make the same turn clockwise: −[[π|6]].'
    because: The point at −[[π|6]] is the mirror image of the point at [[π|6]] across the x-axis, so its height is −[[1|2]].
  - do: Set aside [[7π|6]] and [[11π|6]]. Both have sine −[[1|2]], but both are bigger than [[π|2]].
    because: '[[7π|6]] is on the left half; [[11π|6]] is the same point as −[[π|6]], reached the long way around, and the range allows only the short clockwise name.'
  a: arcsin(−[[1|2]]) = −[[π|6]], which is −30°
  check: The point at −[[π|6]] is ([[√{3}|2]], −[[1|2]]), so sin(−[[π|6]]) = −[[1|2]], the input; and −30° is between −90° and 90°.
  visual:
    kind: angle
    params:
      deg: -30
      hi: term
      label: −π/6
      square: false
      axes: true
    caption: 'A negative angle is a clockwise turn: −[[π|6]] dips 30° below the positive x-axis.'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-4-the-first-negative-input
- title: 'rung 5: the inverse notation and a root in the bottom'
  q: Evaluate sin^{−1}(−[[1|√{2}]]).
  steps:
  - do: 'Read the notation: sin^{−1} is the inverse sine, arcsin. The question is: which angle from −[[π|2]] to [[π|2]] has sine −[[1|√{2}]]?'
    because: The −1 on sin is the inverse label, not a power, so this is not one over sine.
  - do: 'Rewrite the input: [[1|√{2}]] = [[1|√{2}]] · [[√{2}|√{2}]] = [[√{2}|2]], so the input is −[[√{2}|2]].'
    because: Multiplying by [[√{2}|√{2}]], which equals 1, changes the look, not the value, and √{2} · √{2} = 2. Now the input matches a special height.
  - do: 'Check the input: −[[√{2}|2]] ≈ −0.707, which is between −1 and 1.'
    because: So an answer exists.
  - do: 'Drop the sign: the angle from 0 to [[π|2]] with sine [[√{2}|2]] is [[π|4]].'
    because: The point at [[π|4]] is ([[√{2}|2]], [[√{2}|2]]).
  - do: 'Put the sign back: −[[π|4]].'
    because: 'A negative height puts the point below the x-axis on the right half: the same turn, made clockwise.'
  a: sin^{−1}(−[[1|√{2}]]) = −[[π|4]], which is −45°
  check: The point at −[[π|4]] is ([[√{2}|2]], −[[√{2}|2]]), so sin(−[[π|4]]) = −[[√{2}|2]], which equals −[[1|√{2}]], the input; and −45° is in the range.
  visual:
    kind: unit_circle
    params:
      deg: -45
      coords: true
      label: −π/4
    caption: 'At −[[π|4]] the point sits as far below the axis as it sits to the right: height −[[√{2}|2]].'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-5-the-inverse-notation-and-a-root-in-the-bottom
- title: 'rung 6: a look-alike input that is not allowed'
  q: Evaluate arcsin([[3|2]]).
  steps:
  - do: 'Say what it asks: find the angle from −[[π|2]] to [[π|2]] whose sine is [[3|2]].'
    because: That is what arcsin means.
  - do: 'Check the input: [[3|2]] = 1.5, and 1.5 > 1.'
    because: The domain is [−1, 1], so 1.5 is outside it.
  - do: Stop and write undefined.
    because: No point on the unit circle has height 1.5; the highest point is at height 1, so no angle has sine [[3|2]].
  - do: Do not confuse it with [[√{3}|2]] ≈ 0.866, whose arcsin is [[π|3]].
    because: The root sign makes the top about 1.732 instead of 3, which keeps the number below 1.
  a: arcsin([[3|2]]) is undefined.
  check: The largest sine any angle has is sin [[π|2]] = 1, and 1 < 1.5, so no angle can give back the input.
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
      - - 0.866
        - √3/2
      - - 1
        - "1"
      - - 1.5
        - "3/2"
    caption: 'The domain of arcsin stops at 1: [[√{3}|2]] ≈ 0.866 is inside it and [[3|2]] = 1.5 is outside.'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-6-a-look-alike-input-that-is-not-allowed
- title: 'rung 7: two values in one expression'
  q: Evaluate arcsin(−[[√{3}|2]]) + arcsin([[1|2]]) exactly.
  steps:
  - do: 'Say what it asks: find each inverse sine on its own, then add the two angles.'
    because: 'Each arcsin is a number, an angle. Add the angles, not the inputs: −[[√{3}|2]] + [[1|2]] ≈ −0.366 is a height between −[[1|2]] and 0, so its angle lies between −30° and 0°, a different number.'
  - do: 'First value: arcsin(−[[√{3}|2]]) = −[[π|3]].'
    because: sin [[π|3]] = [[√{3}|2]], and a negative input gives the same turn made clockwise.
  - do: 'Second value: arcsin([[1|2]]) = [[π|6]].'
    because: sin [[π|6]] = [[1|2]], and [[π|6]] is in the range.
  - do: 'Add: −[[π|3]] + [[π|6]] = −[[2π|6]] + [[π|6]] = −[[π|6]].'
    because: 'Fractions add once they share a bottom: [[π|3]] = [[2π|6]], and −2 sixths of π plus 1 sixth of π is −1 sixth of π.'
  a: arcsin(−[[√{3}|2]]) + arcsin([[1|2]]) = −[[π|6]]
  check: 'In degrees: −60° + 30° = −30°, and −30° is −[[π|6]]. Same answer.'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/ladder/rung-7-two-values-in-one-expression
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/flash/in-y-arcsin-x-which
  q: In y = arcsin x, which letter is the height and which is the angle?
  a: |-
    x, the input, is the height: how far your Ferris wheel seat sits above or below the hub.
    y, the answer, is the angle: how far the wheel turned to put your seat there, always from −[[π|2]] to [[π|2]].
    In symbols: sin y = x.
- id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/flash/why-is-arcsin-2-undefined
  q: Why is arcsin 2 undefined?
  a: It asks for an angle whose sine is 2, and there is none. On a Ferris wheel of radius 1, your seat is never more than 1 above or below the hub, so a sine is never above 1 or below −1. That is why the domain of arcsin is [−1, 1].
- id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/flash/why-does-the-inverse-sine-answer
  q: Why does the inverse sine answer only with angles from −[[π|2]] to [[π|2]]?
  a: 'Sine repeats: each lap of the Ferris wheel passes most heights twice, so many angles have the same sine. On the right side of the wheel, from straight down to straight up, each height from −1 to 1 shows up exactly once, so there is one answer, the principal value. This stretch is a convention everyone shares, so all answers agree.'
- id: trigonometry/inverse-trigonometric-functions/the-inverse-sine/flash/what-is-arcsin-3-2
  q: What is arcsin(−[[√{3}|2]])?
  a: |-
    −[[π|3]], which is −60°. A negative height puts your seat below the hub, so the wheel turned down: a negative angle.
    Check: sin(−[[π|3]]) = −[[√{3}|2]], and −[[π|3]] lies between −[[π|2]] and [[π|2]].
    Not [[4π|3]] or [[5π|3]]: they have the same sine but lie outside that stretch.
```
