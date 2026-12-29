---
id: c58a2443-018d-51ee-8354-6e36baa9a212
slug: a-function-and-its-inverse-undo-each-other-with-conditions
title: A function and its inverse undo each other, with conditions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# A function and its inverse undo each other, with conditions

## In plain words

Picture a Ferris wheel of radius 1 turning counterclockwise. Your seat's height above the center is the sine of your angle. A helper hears only your height and must name your seat. Most heights belong to two seats, one on the rising right half and one on the falling left half, so the helper has a fixed rule: always name the seat on the right half. Turn by an angle from −[[π|2]] to [[π|2]], which puts you on the right half, and the helper names your seat by that very angle, so you get your angle back. Ride an extra lap first, as with [[13π|6]], and the helper still names your seat, but by its first-lap angle, [[π|6]]. Sit on the left half and the helper names a different seat at the same height. Starting from a height always works, as long as the wheel reaches it: the seat the helper names sits at that very height.

## Picture

```quarry-visual
kind: compose
params:
  x: "5π/6"
  inner: sin
  mid: "1/2"
  outer: arcsin
  out: π/6
caption: '[[5π|6]] goes in, sine turns it into [[1|2]], and arcsin turns [[1|2]] into [[π|6]], not back into [[5π|6]]: this round trip does not return the starting angle.'
```

![Two machines in a row: 5π/6 goes into sin, 1/2 comes out and goes into arcsin, and π/6 comes out.](./assets/diagrams/a-function-and-its-inverse-undo-each-other-with-conditions-picture-1.svg)

## Why it works

arcsin x is, by definition, an angle whose sine is x. Take the sine of that angle and you must get x back: that is what the angle was chosen for. The only condition is that arcsin x exists, which needs x in [−1, 1], since every height on the unit circle is between −1 and 1. The other order loses information. Sine gives the same number for many angles, such as [[π|6]] and [[5π|6]], and arcsin answers with only one of them, the principal value in [−[[π|2]], [[π|2]]]. So arcsin(sin x) equals x only when x already lies in that interval.

## The rule

sin(arcsin x) = x for x in [−1, 1] (undefined for other x); arcsin(sin x) = x for x in [−[[π|2]], [[π|2]]], and for any other x it is the angle in [−[[π|2]], [[π|2]]] with the same sine.
cos(arccos x) = x for x in [−1, 1] (undefined for other x); arccos(cos x) = x for x in [0, π], and for any other x it is the angle in [0, π] with the same cosine.

## How to do it

1. Say what the problem asks, reading from the inside out: arcsin(sin θ) means 'take the sine of θ, then find the angle in [−[[π|2]], [[π|2]]] with that sine'.
2. Name the outside function; it decides the test. A trig function outside needs the number inside to be one its inverse accepts: from −1 to 1 for sin and cos, any number for tan. An inverse outside needs the angle inside to lie in its range: [−[[π|2]], [[π|2]]] for arcsin, [0, π] for arccos, (−[[π|2]], [[π|2]]) for arctan.
3. If the test passes, the two undo each other, and the answer is the number or angle you started with.
4. If a trig function is outside and the test fails, the inverse does not exist there: write undefined.
5. If an inverse is outside and the test fails, do not cancel. First make sure the inside value exists: tan([[π|2]]) does not, so arctan(tan([[π|2]])) is undefined. Then find the inside value exactly from the unit circle, then find the angle in the range with that value by the four-step method of the last lesson.
6. Check: with an inverse outside, the answer lies in that inverse's range, and its sine, cosine or tangent equals the inside value; with sin, cos or tan outside, the answer is the number inside the inverse, which that inverse had to accept.

## Table

```quarry-table
head:
- Pair
- Trig on the outside
- True for
- Inverse on the outside
- True for
rows:
- - sine and inverse sine
  - sin(arcsin x) = x
  - x in [−1, 1]
  - arcsin(sin x) = x
  - x in [−[[π|2]], [[π|2]]]
- - cosine and inverse cosine
  - cos(arccos x) = x
  - x in [−1, 1]
  - arccos(cos x) = x
  - x in [0, π]
- - tangent and inverse tangent
  - tan(arctan x) = x
  - every real x
  - arctan(tan x) = x
  - x in (−[[π|2]], [[π|2]])
```

## Worked example

```quarry-example
title: 'An angle outside the range: arcsin(sin([[5π|6]]))'
q: Find the exact value of arcsin(sin([[5π|6]])).
steps:
- do: 'Say what it asks: take the sine of [[5π|6]], then find the angle in [−[[π|2]], [[π|2]]] whose sine is that number.'
  because: The inner function acts first. The outside function is arcsin, and arcsin answers only with angles from −[[π|2]] to [[π|2]].
- do: 'Test the angle against the range. Give [[π|2]] a bottom of 6: [[π|2]] = [[3π|6]]. Since [[5π|6]] > [[3π|6]], the angle [[5π|6]] is outside [−[[π|2]], [[π|2]]].'
  because: With the same bottom, comparing fractions means comparing tops, and 5 > 3. Had the angle passed, the answer would be [[5π|6]] itself; it failed, so arcsin and sine may not be canceled.
- do: Find the inside value. [[5π|6]] is in Quadrant II, its reference angle is π − [[5π|6]] = [[6π|6]] − [[5π|6]] = [[π|6]], and sine is positive there, so sin([[5π|6]]) = sin([[π|6]]) = [[1|2]].
  because: '[[5π|6]] lies between [[π|2]] = [[3π|6]] and π = [[6π|6]], which is Quadrant II. There the point on the unit circle is above the x-axis, so its height, the sine, is positive.'
- do: 'Replace the inside by its value: arcsin(sin([[5π|6]])) = arcsin([[1|2]]).'
  because: What remains is a plain inverse sine of a special value, the kind of problem the last lesson solved.
- do: 'Find arcsin([[1|2]]) with the four-step method: the reference angle is [[π|6]], because sin([[π|6]]) = [[1|2]]; the input is positive; so the answer is in Quadrant I, the part of the range from 0 to [[π|2]]; the angle is [[π|6]].'
  because: arcsin answers a positive input with an angle between 0 and [[π|2]], and [[π|6]] is that angle.
a: '[[π|6]]'
check: 'Second way, by the mirror: the points for [[5π|6]] and [[π|6]] are mirror images across the y-axis, so they have the same height, [[1|2]], and [[π|6]] is the one on the right half, where arcsin answers. Evaluating the answer confirms it: sin([[π|6]]) = [[1|2]] = sin([[5π|6]]), and −[[π|2]] <= [[π|6]] <= [[π|2]].'
visuals:
- kind: unit_circle
  params:
    deg: 150
    coords: true
    label: "5π/6"
  caption: 'The point for [[5π|6]] is (−[[√{3}|2]], [[1|2]]): height [[1|2]], on the left half, where arcsin never answers.'
- kind: unit_circle
  params:
    deg: 30
    coords: true
    label: π/6
  caption: 'The point for [[π|6]] is ([[√{3}|2]], [[1|2]]): the same height [[1|2]], on the right half, so this is the angle arcsin names.'
id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/example
```

## The trap

Canceling on sight. arcsin and sine look as if they cross out, so it is tempting to write arcsin(sin([[5π|6]])) = [[5π|6]]. Before you cancel, test the angle against the range of the outside inverse. [[5π|6]] is past [[π|2]] = [[3π|6]], so it fails; work from the inside instead: sin([[5π|6]]) = [[1|2]], then arcsin([[1|2]]) = [[π|6]].

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the unit circle. arcsin answers only on its right half: from the bottom point, −[[π|2]], up through the rightmost point, 0, to the top point, [[π|2]]. Every height from −1 to 1 appears exactly once on that half. An angle from −[[π|2]] to [[π|2]] survives the round trip arcsin(sin x). An angle on the left half, such as [[5π|6]], comes back as the angle of its mirror point across the y-axis, [[π|6]]: the point on the right half at the same height. For arccos the allowed half is the top half, from 0 to π, and the mirror is across the x-axis.'
  visual:
    kind: angle
    params:
      deg: 180
      start: -90
      axes: true
      label: arcsin answers here
      hi: ""
      square: false
    caption: The sweep from −[[π|2]] at the bottom to [[π|2]] at the top covers the right half of the circle, the only place arcsin ever answers.
- label: As a story
  text: 'Translate the English word ''large'' into Spanish and you get ''grande''. Translate ''grande'' back and the dictionary gives its first entry, ''big''. Several English words share that one Spanish word, so the trip back cannot know which one you meant and hands back the standard one. Sine works the same way: [[π|6]], [[5π|6]] and [[13π|6]] all have sine [[1|2]], and arcsin hands back the standard angle, the principal value [[π|6]]. Start on the Spanish side and the trip always works: ''grande'' becomes ''big'' and comes back as ''grande'', the way sin(arcsin([[1|2]])) = [[1|2]].'
- label: With small numbers
  text: 'The table sends four angles whose sine is [[1|2]] through sine and then arcsin. Every column ends at [[π|6]], so only the column that started at [[π|6]] came back to where it began: [[π|6]] is the only one of the four inside [−[[π|2]], [[π|2]]]. Now start from numbers instead: sin(arcsin 0.3) = 0.3 and sin(arcsin(−1)) = sin(−[[π|2]]) = −1. Every number from −1 to 1 comes back unchanged.'
  visual:
    kind: fntable
    params:
      in: θ
      out: arcsin(sin θ)
      x:
      - π/6
      - "5π/6"
      - "13π/6"
      - −7π/6
      "y":
      - π/6
      - π/6
      - π/6
      - π/6
      solve: π/6
    caption: 'Four different angles, one output: every angle whose sine is [[1|2]] comes out of arcsin as [[π|6]].'
- label: Why it must be true
  text: 'arcsin was built as the inverse function of sine on the restricted domain [−[[π|2]], [[π|2]]]. There sine is a one-to-one function: it passes the horizontal line test, so each height comes from exactly one angle. An inverse function undoes its function on exactly those inputs, so arcsin(sin x) = x for every x in [−[[π|2]], [[π|2]]]. For any other x, the output still has to lie in the range [−[[π|2]], [[π|2]]], so it cannot be x. In the other order, every number in [−1, 1] is a legal input to arcsin, and arcsin x is by definition an angle with sine x, so sin(arcsin x) = x for all of them.'
- label: Rule of thumb
  text: '**Outside trig, trust; outside inverse, test.** When sin, cos or tan is on the outside, trust the cancel, as long as the number inside is one the inverse accepts. When arcsin, arccos or arctan is on the outside, first test the angle against that inverse''s range. Pass, and the answer is the angle. Fail, and the answer is the angle in the range with the same sine, cosine or tangent, provided the inside has a value at all: tan x has none when x is an odd multiple of [[π|2]].'
  visual:
    kind: note
    params:
      lines:
      - 'Outside trig, trust: sin(arcsin x) = x for x in [−1, 1]'
      - 'Outside inverse, test: arcsin(sin x) = x for x in [−π/2, π/2]'
      - 'Test failed: if the inside value exists, the angle in the range with that value'
    caption: 'The memory device on one card: trust the trig function outside, test the inverse outside.'
```

## Ways to say and write it

```quarry-forms
words: The sine of the arcsine of x is x, for x from negative 1 to 1. The arcsine of the sine of x is x only when x is from negative pi over 2 to pi over 2.
sentence: Sine undoes its inverse function, arcsin, for every number arcsin accepts, but arcsin undoes sine only for angles in its own range; for any other angle it returns the angle in that range with the same sine.
math:
- sin(arcsin x) = x when −1 <= x <= 1
- arcsin(sin x) = x when −[[π|2]] <= x <= [[π|2]]
- 'Interval: arcsin(sin x) = x for x in [−[[π|2]], [[π|2]]]'
- 'Set-builder: arcsin(sin x) = x on {x | −[[π|2]] <= x <= [[π|2]]}'
- 'Other notation: sin(sin⁻¹ x) = x on [−1, 1] and sin⁻¹(sin x) = x on [−[[π|2]], [[π|2]]]'
- 'Cosine: cos(arccos x) = x on [−1, 1]; arccos(cos x) = x on [0, π]'
analogy: 'A round trip through a translator: Spanish to English and back always returns your word, but English to Spanish and back can turn ''large'' into ''big''.'
visual:
  kind: compose
  params:
    x: "1/2"
    inner: arcsin
    mid: π/6
    outer: sin
    out: "1/2"
  caption: 'Starting from a number works: [[1|2]] goes to [[π|6]] and comes back as [[1|2]].'
```

## Strategy

```quarry-strategy
title: Evaluating a trig function and its inverse stacked together
steps:
- 'Say what it asks, reading from the inside out: the inner function acts first.'
- Name the outside function and run its test.
- If the test passes, the answer is the value you started with.
- If the test fails, a trig function outside means undefined; an inverse outside means you first check that the inside value exists (tan has none at [[π|2]]), then find it exactly, then the angle in the range with that value.
- 'Check: with an inverse outside, the answer lies in its range and has the inside value as its sine, cosine or tangent; with sin, cos or tan outside, the answer equals the number you started with.'
flow:
- ask: Is sin, cos or tan on the outside, as in sin(arcsin x)?
  "yes": 'Is x in [−1, 1]? (For tan(arctan x), every x passes.) If yes, the answer is x. If no, the inverse does not exist there: write undefined.'
  "no": An inverse is on the outside, as in arcsin(sin θ). Go to the next question.
- ask: 'Is θ in the range of the outside inverse: [−[[π|2]], [[π|2]]] for arcsin, [0, π] for arccos, (−[[π|2]], [[π|2]]) for arctan?'
  "yes": 'The two undo each other: the answer is θ.'
  "no": Do not cancel. Go to the next question.
- ask: Does the inside value sin θ, cos θ or tan θ exist?
  "yes": 'Find it exactly from the unit circle: the reference angle gives its size, the quadrant of θ gives its sign. Go to the next question.'
  "no": Only tan θ can fail, when the point is at the top or bottom of the circle, such as θ = [[π|2]], because there x = 0. The whole expression is undefined.
- ask: Is the inside value negative?
  "yes": arcsin and arctan answer with the negative of the reference angle; arccos answers with π minus the reference angle.
  "no": 'A positive value gives the reference angle itself: in Quadrant I, except the value 1, which lands on an axis for arcsin ([[π|2]]) and arccos (0). A value of 0 gives 0 for arcsin and arctan, and [[π|2]] for arccos.'
- ask: Does the answer lie in the range, with the right sine, cosine or tangent?
  "yes": Done.
  "no": Recheck the inside value and its sign, then redo the last step.
```

## Going further

```quarry-parts
- title: Sine and the inverse sine (arcsin)
  plain: 'Sine on the outside: arcsin x is an angle whose sine is x, so the sine of that angle is x again. That works for every x from −1 to 1; past them no such angle exists, and sin(arcsin x) is undefined. Inverse sine on the outside: arcsin answers only on the right half of the unit circle, with angles from −[[π|2]] at the bottom to [[π|2]] at the top. If your angle ends at a point on the right half, arcsin gives the angle in that range that ends at the same point, which is your angle itself when it was already in the range. If your angle ends on the left half, arcsin gives the angle of the mirror point across the y-axis, at the same height.'
  facts:
  - sin(arcsin x) = x for every x in [−1, 1]
  - sin(arcsin x) is undefined when x < −1 or x > 1
  - arcsin(sin x) = x for every x in [−[[π|2]], [[π|2]]]
  - 'Any other x: arcsin(sin x) is the angle in [−[[π|2]], [[π|2]]] with the same sine as x'
  - 'Mirror: the points for θ and π − θ are mirror images across the y-axis, so sin(π − θ) = sin θ'
  visual:
    kind: unit_circle
    params:
      deg: -45
      coords: true
      label: −π/4
    caption: arcsin(−[[√{2}|2]]) names this point, −[[π|4]], on the right half; its height is −[[√{2}|2]], the number you started with.
  example:
    title: 'Sine on the outside: sin(arcsin(−[[√{2}|2]]))'
    q: Find sin(arcsin(−[[√{2}|2]])).
    steps:
    - do: 'Say what it asks: find the angle whose sine is −[[√{2}|2]], then take the sine of that angle.'
      because: arcsin is inside, so it acts first, and sine acts on its answer.
    - do: 'Test the number: √{2} < 2, so [[√{2}|2]] is less than 1, and −[[√{2}|2]] lies between −1 and 0, inside [−1, 1].'
      because: Sine on the outside gives back the number whenever arcsin of it exists, and arcsin accepts exactly the numbers from −1 to 1.
    - do: 'Cancel: sin(arcsin(−[[√{2}|2]])) = −[[√{2}|2]].'
      because: arcsin(−[[√{2}|2]]) is an angle whose sine is −[[√{2}|2]], so its sine is −[[√{2}|2]].
    a: −[[√{2}|2]]
    check: 'Work from the inside: arcsin(−[[√{2}|2]]) has reference angle [[π|4]] and a negative input, so it is −[[π|4]]. The point for −[[π|4]] is ([[√{2}|2]], −[[√{2}|2]]), so sin(−[[π|4]]) = −[[√{2}|2]], the same answer.'
    id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/parts/sine-and-the-inverse-sine-arcsin/example
  counter:
  - wrong: arcsin(sin([[13π|6]])) = [[13π|6]], because arcsin and sine cancel.
    why: '[[13π|6]] is more than a full turn, far past [[π|2]], so it is outside the range, and arcsin never answers outside [−[[π|2]], [[π|2]]].'
    right: '[[13π|6]] − 2π = [[13π|6]] − [[12π|6]] = [[π|6]] ends at the same point, and [[π|6]] is in the range, so arcsin(sin([[13π|6]])) = [[π|6]].'
  tips:
  - 'The number inside sin(arcsin x) does not have to be a special value: sin(arcsin 0.37) = 0.37, and you never need the angle.'
- title: Cosine and the inverse cosine (arccos)
  plain: 'Cosine is the left-right position of the point on the unit circle, its x. Cosine on the outside: arccos x is an angle whose cosine is x, so cos(arccos x) = x for every x from −1 to 1, and it is undefined past them. Inverse cosine on the outside: arccos answers only on the top half of the circle, from 0 at the right end, over the top, to π at the left end. Every x from −1 to 1 appears exactly once on that half. If your angle ends on the top half, arccos gives the angle in [0, π] that ends at that same point, your angle itself when it was already in [0, π]. If it ends on the bottom half, such as [[7π|4]], arccos gives the angle of the mirror point across the x-axis, which has the same x.'
  facts:
  - cos(arccos x) = x for every x in [−1, 1]; undefined for other x
  - arccos(cos x) = x for every x in [0, π]
  - 'Any other x: arccos(cos x) is the angle in [0, π] with the same cosine as x'
  - 'Mirror: the points for θ and −θ are mirror images across the x-axis, so cos(−θ) = cos θ'
  - A negative angle never comes out of arccos, because arccos never answers below 0
  visual:
    kind: angle
    params:
      deg: 180
      start: 0
      axes: true
      label: arccos answers here
      hi: ""
      square: false
    caption: The sweep from 0 at the right end to π at the left end covers the top half, the only place arccos ever answers, a different half from arcsin's.
  example:
    title: 'An angle on the bottom half: arccos(cos([[7π|4]]))'
    q: Find the exact value of arccos(cos([[7π|4]])).
    steps:
    - do: 'Say what it asks: take the cosine of [[7π|4]], then find the angle in [0, π] whose cosine is that number.'
      because: The outside function is arccos, and arccos answers only with angles from 0 to π.
    - do: 'Test the angle: π = [[4π|4]], and [[7π|4]] > [[4π|4]], so [[7π|4]] is outside [0, π].'
      because: 'With the same bottom, compare the tops: 7 > 4. The test fails, so arccos and cosine may not be canceled.'
    - do: Find the inside value. [[7π|4]] is in Quadrant IV, its reference angle is 2π − [[7π|4]] = [[8π|4]] − [[7π|4]] = [[π|4]], and cosine is positive there, so cos([[7π|4]]) = cos([[π|4]]) = [[√{2}|2]].
      because: '[[7π|4]] lies between [[3π|2]] = [[6π|4]] and 2π = [[8π|4]], which is Quadrant IV. There the point is right of the y-axis, so its x, the cosine, is positive.'
    - do: 'Replace the inside by its value: arccos(cos([[7π|4]])) = arccos([[√{2}|2]]).'
      because: What remains is an inverse cosine of a special value.
    - do: 'Find arccos([[√{2}|2]]): the reference angle is [[π|4]], because cos([[π|4]]) = [[√{2}|2]]; the input is positive, so the answer is in Quadrant I; the angle is [[π|4]].'
      because: arccos answers a positive input with an angle between 0 and [[π|2]].
    a: '[[π|4]]'
    check: 'Second way, by the mirror: [[7π|4]] − 2π = [[7π|4]] − [[8π|4]] = −[[π|4]] ends at the same point, and the mirror of that point across the x-axis is the point for [[π|4]], with the same x, on the top half. Evaluating the answer confirms it: cos([[π|4]]) = [[√{2}|2]] = cos([[7π|4]]), and 0 <= [[π|4]] <= π.'
    visuals:
    - kind: unit_circle
      params:
        deg: 315
        coords: true
        label: "7π/4"
      caption: 'The point for [[7π|4]] is ([[√{2}|2]], −[[√{2}|2]]): x = [[√{2}|2]], on the bottom half, where arccos never answers.'
    - kind: unit_circle
      params:
        deg: 45
        coords: true
        label: π/4
      caption: 'The point for [[π|4]] is ([[√{2}|2]], [[√{2}|2]]): the same x on the top half, so this is the angle arccos names.'
    id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/parts/cosine-and-the-inverse-cosine-arccos/example
  counter:
  - wrong: arccos(cos([[7π|4]])) = −[[π|4]], because [[7π|4]] and −[[π|4]] end at the same point.
    why: They do end at the same point, a full turn apart, but −[[π|4]] is negative, and arccos answers only from 0 to π.
    right: The angle in [0, π] with the same cosine is the mirror angle across the x-axis, [[π|4]].
  tips:
  - 'Think ''arccos lives on the top half'': an answer from arccos that is negative or larger than π is always a mistake.'
- title: Tangent and the inverse tangent (arctan)
  plain: 'Tangent is the height divided by the left-right position, y ÷ x, for the point on the unit circle. Tangent on the outside: arctan accepts every real number, so tan(arctan x) = x for every x, with no condition at all. Inverse tangent on the outside: arctan answers only with angles strictly between −[[π|2]] and [[π|2]], the right half without its top and bottom points. If your angle ends on the right half, arctan gives the angle in the range that ends at that same point. If it ends on the left half, arctan gives the angle of the opposite point, half a turn away: a half turn flips the sign of both x and y, so y ÷ x stays the same.'
  facts:
  - tan(arctan x) = x for every real number x
  - arctan(tan x) = x for every x in (−[[π|2]], [[π|2]])
  - 'Any other x where tan x exists: arctan(tan x) is the angle in (−[[π|2]], [[π|2]]) with the same tangent as x'
  - 'Half turn: the points for θ and θ − π are opposite each other, so tan(θ − π) = tan θ'
  - tan([[π|2]]) does not exist, because x = 0 at the top of the circle, so arctan(tan([[π|2]])) is undefined
  visual:
    kind: unit_circle
    params:
      deg: 135
      coords: true
      label: "3π/4"
    caption: 'The point for [[3π|4]] is (−[[√{2}|2]], [[√{2}|2]]): equal lengths with opposite signs, so its tangent is −1.'
  example:
    title: 'An angle on the left half: arctan(tan([[3π|4]]))'
    q: Find the exact value of arctan(tan([[3π|4]])).
    steps:
    - do: 'Say what it asks: take the tangent of [[3π|4]], then find the angle in (−[[π|2]], [[π|2]]) whose tangent is that number.'
      because: The outside function is arctan, and arctan answers only with angles strictly between −[[π|2]] and [[π|2]].
    - do: 'Test the angle: [[π|2]] = [[2π|4]], and [[3π|4]] > [[2π|4]], so [[3π|4]] is outside the range.'
      because: 'With the same bottom, compare the tops: 3 > 2. The test fails, so arctan and tangent may not be canceled.'
    - do: 'Find the inside value: the point for [[3π|4]] is (−[[√{2}|2]], [[√{2}|2]]), so tan([[3π|4]]) = [[√{2}|2]] ÷ (−[[√{2}|2]]) = −1.'
      because: Tangent is y ÷ x, and a number divided by its own negative is −1.
    - do: 'Replace the inside by its value: arctan(tan([[3π|4]])) = arctan(−1).'
      because: What remains is an inverse tangent of a special value.
    - do: 'Find arctan(−1): the reference angle is [[π|4]], because tan([[π|4]]) = 1; the input is negative, so the answer is in the part of the range below 0; the angle is −[[π|4]].'
      because: arctan answers a negative input with a negative angle, between −[[π|2]] and 0.
    a: −[[π|4]]
    check: 'Second way, by the half turn: [[3π|4]] − π = [[3π|4]] − [[4π|4]] = −[[π|4]], the opposite point, so its tangent is the same. Evaluating the answer confirms it: the point for −[[π|4]] is ([[√{2}|2]], −[[√{2}|2]]), so tan(−[[π|4]]) = (−[[√{2}|2]]) ÷ [[√{2}|2]] = −1.'
    visual:
      kind: unit_circle
      params:
        deg: -45
        coords: true
        label: −π/4
      caption: 'The point for −[[π|4]] is directly opposite the point for [[3π|4]]: both signs flip, so the tangent is still −1.'
    id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/parts/tangent-and-the-inverse-tangent-arctan/example
  counter:
  - wrong: arctan(tan([[3π|4]])) = [[3π|4]], because arctan and tangent cancel.
    why: '[[3π|4]] is past [[π|2]] = [[2π|4]], outside (−[[π|2]], [[π|2]]), and arctan never answers outside that interval.'
    right: tan([[3π|4]]) = −1, and arctan(−1) = −[[π|4]].
  tips:
  - 'tan(arctan x) never fails, whatever the number: tan(arctan 50) = 50.'
```

## Common mistakes

```quarry-counter
- wrong: arcsin(sin([[5π|6]])) = [[5π|6]], because arcsin and sine cancel.
  why: arcsin answers only with angles from −[[π|2]] to [[π|2]], and [[5π|6]] is past [[π|2]] = [[3π|6]]. No output of arcsin can ever be [[5π|6]].
  right: 'Work from the inside: sin([[5π|6]]) = [[1|2]], and arcsin([[1|2]]) = [[π|6]]. The answer is [[π|6]].'
- wrong: sin(arcsin 2) = 2, because sine undoes arcsin.
  why: 'No angle has sine 2: every point of the unit circle has a height from −1 to 1. So arcsin 2 does not exist, and there is no angle for sine to act on.'
  right: sin(arcsin 2) is undefined. Sine on the outside gives back x only for x in [−1, 1], for example sin(arcsin 0.8) = 0.8.
- wrong: arcsin(sin([[5π|6]])) is undefined, because [[5π|6]] is outside the range of arcsin.
  why: 'The range test decides only whether you may cancel. The expression itself is fine: sin([[5π|6]]) = [[1|2]] is a number from −1 to 1, which arcsin accepts.'
  right: 'A failed test means a different angle, not undefined: arcsin(sin([[5π|6]])) = [[π|6]]. In fact arcsin(sin x) has a value for every angle x, because sin x is always a number from −1 to 1.'
- wrong: arccos(cos(−[[π|4]])) = −[[π|4]], because −[[π|4]] is between −[[π|2]] and [[π|2]].
  why: That interval is the range of arcsin. The test always uses the range of the outside function, and arccos answers only from 0 to π, so a negative angle never comes out of it.
  right: cos(−[[π|4]]) = [[√{2}|2]], and arccos([[√{2}|2]]) = [[π|4]]. The answer is [[π|4]].
```

## Tips

- Memory device: **outside trig, trust; outside inverse, test.** sin(arcsin x) gives back x whenever x is in [−1, 1]; arcsin(sin x) gives back x only after x passes the range test.
- The outside function owns the test. In arccos(cos x), compare x with [0, π], the range of arccos, even if x would pass for arcsin.
- Write the middle step every time: arcsin(sin([[5π|6]])) = arcsin([[1|2]]) = [[π|6]]. It shows a reader why you did not cancel, and it lets you catch a slip in the last step.
- With an inverse on the outside, check the answer twice: it must lie in that inverse's range, and its sine, cosine or tangent must equal the inside value. With sin, cos or tan on the outside, the answer is the number you started with, once the inverse has accepted it.
- Picture the halves: the right half of the unit circle for arcsin and arctan, the top half for arccos. An answer on the wrong half is wrong.
- Same angle, different answers: arcsin(sin([[5π|4]])) = −[[π|4]], but arccos(cos([[5π|4]])) = [[3π|4]]. Always look at which inverse is outside.

## Reminders

```quarry-remind
- skill: Sine and cosine on the unit circle
  text: The point for an angle has x = cosine and y = sine. The point for [[5π|6]] is (−[[√{3}|2]], [[1|2]]), so cos([[5π|6]]) = −[[√{3}|2]] and sin([[5π|6]]) = [[1|2]].
- skill: Tangent on the unit circle
  text: 'Tangent is y ÷ x for the point: for [[π|4]], [[√{2}|2]] ÷ [[√{2}|2]] = 1.'
- skill: Comparing fractions of π
  text: 'Give them the same bottom, then compare the tops: [[π|2]] = [[3π|6]], and 5 > 3, so [[5π|6]] > [[π|2]].'
- skill: Subtracting from π
  text: 'Write π with the same bottom first: π − [[5π|6]] = [[6π|6]] − [[5π|6]] = [[π|6]].'
- skill: Full turns
  text: 'Adding or subtracting 2π, one full turn, lands on the same point, so sine and cosine do not change: [[13π|6]] − 2π = [[13π|6]] − [[12π|6]] = [[π|6]].'
- skill: Reference angles
  text: 'The angle back to the nearest side of the x-axis. First swap θ for β, the angle from 0 up to 2π that ends at the same point. The reference angle is then β in Quadrant I, π − β in Quadrant II, β − π in Quadrant III and 2π − β in Quadrant IV, and 0 or [[π|2]] when β lies on an axis. For [[7π|4]]: 2π − [[7π|4]] = [[π|4]]. For −[[π|6]]: β = [[11π|6]], so the reference angle is 2π − [[11π|6]] = [[π|6]].'
- skill: Signs by quadrant
  text: '**All Silver Tea Cups**: all three are positive in Quadrant I, only sine in II, only tangent in III, only cosine in IV. So sin([[4π|3]]), in Quadrant III, is negative.'
- skill: The three ranges
  text: arcsin answers in [−[[π|2]], [[π|2]]], arccos in [0, π], arctan in (−[[π|2]], [[π|2]]). For example arccos(−1) = π is allowed, because the bracket at π is square.
- skill: The four-step method
  text: 'Reference angle, sign of the input, the quadrant the range allows, write the angle. arcsin(−[[1|2]]): reference angle [[π|6]], negative input, the part of the range below 0, so −[[π|6]].'
- skill: Square and round brackets
  text: 'A square bracket includes the end and a round one leaves it out: 1 is in [−1, 1], but [[π|2]] is not in (−[[π|2]], [[π|2]]).'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: trig outside, an allowed number inside'
  q: Find sin(arcsin([[2|5]])).
  steps:
  - do: 'Say what it asks: find the angle whose sine is [[2|5]], then take the sine of that angle.'
    because: arcsin is inside, so it acts first, and sine acts on its answer.
  - do: 'Test the number: −1 <= [[2|5]] <= 1, so [[2|5]] is in [−1, 1].'
    because: With sine on the outside, the test is whether arcsin accepts the number, and arcsin accepts exactly the numbers from −1 to 1.
  - do: 'Cancel: sin(arcsin([[2|5]])) = [[2|5]].'
    because: arcsin([[2|5]]) is an angle whose sine is [[2|5]], so its sine is [[2|5]]. You never need to know which angle it is.
  a: '[[2|5]]'
  check: 'Second way, by the picture: arcsin([[2|5]]) names the point on the right half of the unit circle at height [[2|5]]. The sine of an angle is the height of its point, so the answer is that height, [[2|5]].'
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-1-trig-outside-an-allowed-number-inside
- title: 'Rung 2: trig outside, a number that is not allowed'
  q: Find cos(arccos 3).
  steps:
  - do: 'Say what it asks: find the angle whose cosine is 3, then take the cosine of that angle.'
    because: arccos is inside, so it acts first.
  - do: 'Test the number: 3 > 1, so 3 is not in [−1, 1].'
    because: arccos accepts only numbers from −1 to 1.
  - do: 'Stop and write undefined: arccos 3 does not exist, so cosine has nothing to act on.'
    because: Cosine is the x of a point on the unit circle, and no point of a circle of radius 1 lies 3 units right of the center.
  a: Undefined
  check: 'Look for the angle anyway: the x values on the unit circle run from −1, at angle π, to 1, at angle 0. 3 is past the right end, so no angle has cosine 3, and the expression has no value.'
  visual:
    kind: unit_circle
    params:
      deg: 0
      coords: true
      label: "0"
    caption: The point for angle 0 is (1, 0), the farthest right the unit circle reaches; no point has x = 3.
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-2-trig-outside-a-number-that-is-not-allowed
- title: 'Rung 3: inverse outside, an angle already in the range'
  q: Find arcsin(sin(−[[π|6]])).
  steps:
  - do: 'Say what it asks: take the sine of −[[π|6]], then find the angle in [−[[π|2]], [[π|2]]] with that sine.'
    because: arcsin is on the outside, and arcsin answers only from −[[π|2]] to [[π|2]].
  - do: 'Test the angle: with a bottom of 6, the range runs from −[[3π|6]] to [[3π|6]], and −[[π|6]] lies between them.'
    because: 'With equal bottoms, compare the tops: −3 <= −1 <= 3.'
  - do: 'Cancel: arcsin(sin(−[[π|6]])) = −[[π|6]].'
    because: On the restricted domain each sine value belongs to exactly one angle, so arcsin returns the angle you started with.
  a: −[[π|6]]
  check: 'Work from the inside: −[[π|6]] is in Quadrant IV with reference angle [[π|6]], and sine is negative there, so sin(−[[π|6]]) = −[[1|2]]. Then arcsin(−[[1|2]]) has reference angle [[π|6]] and a negative input, so it is −[[π|6]]. Same answer.'
  visual:
    kind: unit_circle
    params:
      deg: -30
      coords: true
      label: −π/6
    caption: The point for −[[π|6]] is on the right half, where arcsin answers, so the round trip brings it back.
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-3-inverse-outside-an-angle-already-in-the-range
- title: 'Rung 4: inverse outside, an angle in Quadrant II'
  q: Find arcsin(sin([[2π|3]])).
  steps:
  - do: 'Say what it asks: take the sine of [[2π|3]], then find the angle in [−[[π|2]], [[π|2]]] with that sine.'
    because: arcsin is on the outside, and arcsin answers only from −[[π|2]] to [[π|2]].
  - do: 'Test the angle: with a bottom of 6, [[2π|3]] = [[4π|6]] and [[π|2]] = [[3π|6]]. Since [[4π|6]] > [[3π|6]], the angle is outside the range.'
    because: The test fails, so arcsin and sine may not be canceled.
  - do: 'Find the inside value: [[2π|3]] is in Quadrant II, its reference angle is π − [[2π|3]] = [[3π|3]] − [[2π|3]] = [[π|3]], and sine is positive there, so sin([[2π|3]]) = [[√{3}|2]].'
    because: '[[2π|3]] = [[4π|6]] lies between [[π|2]] = [[3π|6]] and π = [[6π|6]]. In Quadrant II the point is above the x-axis, so its height, the sine, is positive.'
  - do: 'Finish: arcsin([[√{3}|2]]) has reference angle [[π|3]] and a positive input, so it is the Quadrant I angle [[π|3]].'
    because: 'This is the four-step method: a positive input puts the answer between 0 and [[π|2]].'
  a: '[[π|3]]'
  check: 'Second way, by the mirror: the point for [[2π|3]] reflected across the y-axis is the point for π − [[2π|3]] = [[π|3]], at the same height, on the right half. And sin([[π|3]]) = [[√{3}|2]], with [[π|3]] inside [−[[π|2]], [[π|2]]].'
  visual:
    kind: unit_circle
    params:
      deg: 120
      coords: true
      label: "2π/3"
    caption: The point for [[2π|3]] is at height [[√{3}|2]] on the left half; its mirror on the right half is the point for [[π|3]].
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-4-inverse-outside-an-angle-in-quadrant-ii
- title: 'Rung 5: a negative angle inside arccos'
  q: Find arccos(cos(−[[2π|3]])).
  steps:
  - do: 'Say what it asks: take the cosine of −[[2π|3]], then find the angle in [0, π] with that cosine.'
    because: arccos is on the outside, and arccos answers only from 0 to π.
  - do: 'Test the angle: −[[2π|3]] is negative, and the range starts at 0, so it fails.'
    because: arccos never answers with a negative angle.
  - do: 'Find the inside value: add a full turn, −[[2π|3]] + 2π = −[[2π|3]] + [[6π|3]] = [[4π|3]]. That angle is in Quadrant III, its reference angle is [[4π|3]] − π = [[4π|3]] − [[3π|3]] = [[π|3]], and cosine is negative there, so cos(−[[2π|3]]) = −[[1|2]].'
    because: Adding 2π, one full turn, lands on the same point, so the cosine is unchanged. [[4π|3]] = [[8π|6]] lies between π = [[6π|6]] and [[3π|2]] = [[9π|6]], which is Quadrant III, where the point is left of the y-axis, so its x, the cosine, is negative.
  - do: 'Finish: arccos(−[[1|2]]) has reference angle [[π|3]] and a negative input, so it is in Quadrant II: π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]].'
    because: arccos answers a negative input with an angle past [[π|2]], in Quadrant II, where cosine is negative.
  a: '[[2π|3]]'
  check: 'Second way, by the mirror: the point for −[[2π|3]] reflected across the x-axis is the point for [[2π|3]], with the same x, on the top half. And cos([[2π|3]]) = −[[1|2]], with 0 <= [[2π|3]] <= π.'
  visual:
    kind: unit_circle
    params:
      deg: -120
      coords: true
      label: −2π/3
    caption: The point for −[[2π|3]] is on the bottom half; its mirror across the x-axis, [[2π|3]], has the same x and is on the top half.
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-5-a-negative-angle-inside-arccos
- title: 'Rung 6: arcsin outside, an angle in Quadrant III'
  q: Find arcsin(sin([[4π|3]])).
  steps:
  - do: 'Say what it asks: take the sine of [[4π|3]], then find the angle in [−[[π|2]], [[π|2]]] with that sine.'
    because: arcsin is on the outside, and arcsin answers only from −[[π|2]] to [[π|2]].
  - do: 'Test the angle: with a bottom of 6, [[4π|3]] = [[8π|6]] and [[π|2]] = [[3π|6]]. Since [[8π|6]] > [[3π|6]], the angle is outside the range.'
    because: The test fails, so arcsin and sine may not be canceled.
  - do: 'Find the inside value: [[4π|3]] is in Quadrant III, its reference angle is [[4π|3]] − π = [[4π|3]] − [[3π|3]] = [[π|3]], and sine is negative there, so sin([[4π|3]]) = −[[√{3}|2]].'
    because: '[[8π|6]] lies between π = [[6π|6]] and [[3π|2]] = [[9π|6]], which is Quadrant III. There the point is below the x-axis, so its height, the sine, is negative.'
  - do: 'Finish: arcsin(−[[√{3}|2]]) has reference angle [[π|3]] and a negative input, so it is the angle below 0 in the range: −[[π|3]].'
    because: arcsin answers a negative input with a negative angle, between −[[π|2]] and 0.
  a: −[[π|3]]
  check: 'Second way, by the mirror: the point for [[4π|3]] reflected across the y-axis is the point for π − [[4π|3]] = [[3π|3]] − [[4π|3]] = −[[π|3]], at the same height, on the right half. And sin(−[[π|3]]) = −[[√{3}|2]], with −[[π|2]] <= −[[π|3]] <= [[π|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 240
      coords: true
      label: "4π/3"
    caption: The point for [[4π|3]] is at height −[[√{3}|2]] on the left half; its mirror on the right half is the point for −[[π|3]].
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-6-arcsin-outside-an-angle-in-quadrant-iii
- title: 'Rung 7: arccos outside, an angle in Quadrant III'
  q: Find arccos(cos([[5π|4]])).
  steps:
  - do: 'Say what it asks: take the cosine of [[5π|4]], then find the angle in [0, π] with that cosine.'
    because: arccos is on the outside, and arccos answers only from 0 to π.
  - do: 'Test the angle: π = [[4π|4]], and [[5π|4]] > [[4π|4]], so the angle is outside [0, π].'
    because: The test fails, so arccos and cosine may not be canceled.
  - do: 'Find the inside value: [[5π|4]] is in Quadrant III, its reference angle is [[5π|4]] − π = [[5π|4]] − [[4π|4]] = [[π|4]], and cosine is negative there, so cos([[5π|4]]) = −[[√{2}|2]].'
    because: '[[5π|4]] lies between π = [[4π|4]] and [[3π|2]] = [[6π|4]], which is Quadrant III. There the point is left of the y-axis, so its x, the cosine, is negative.'
  - do: 'Finish: arccos(−[[√{2}|2]]) has reference angle [[π|4]] and a negative input, so it is in Quadrant II: π − [[π|4]] = [[4π|4]] − [[π|4]] = [[3π|4]].'
    because: arccos answers a negative input with an angle past [[π|2]], in Quadrant II, where cosine is negative.
  a: '[[3π|4]]'
  check: 'Second way, by the mirror: [[5π|4]] − 2π = [[5π|4]] − [[8π|4]] = −[[3π|4]] ends at the same point, and its mirror across the x-axis is the point for [[3π|4]], with the same x, on the top half. And cos([[3π|4]]) = −[[√{2}|2]], with 0 <= [[3π|4]] <= π.'
  visual:
    kind: unit_circle
    params:
      deg: 225
      coords: true
      label: "5π/4"
    caption: The point for [[5π|4]] is on the bottom half at x = −[[√{2}|2]]; arccos answers with the top-half point at the same x, [[3π|4]].
  id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/ladder/rung-7-arccos-outside-an-angle-in-quadrant-iii
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/flash/why-can-arcsin-sin-x-give-an
  q: Why can arcsin(sin x) give an angle different from x?
  a: Sine gives the same number for many angles, such as [[π|4]] and [[3π|4]]. arcsin names only one of them, the principal value in [−[[π|2]], [[π|2]]], so you get x back only when x already lies in that interval.
- id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/flash/what-is-cos-arccos-2
  q: What is cos(arccos 2)?
  a: |-
    Undefined.
    arccos accepts only numbers from −1 to 1, so arccos 2 does not exist.
- id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/flash/what-is-arcsin-sin-5
  q: What is arcsin(sin(−[[π|5]]))?
  a: |-
    −[[π|5]]
    The angle −[[π|5]] lies in [−[[π|2]], [[π|2]]], the range of arcsin, so the two undo each other. You do not need to find sin(−[[π|5]]).
- id: trigonometry/inverse-trigonometric-functions/a-function-and-its-inverse-undo-each-other-with-conditions/flash/what-is-arccos-cos-4-3
  q: What is arccos(cos([[4π|3]]))?
  a: |-
    [[2π|3]]
    The angle [[4π|3]] is past π, outside [0, π], so do not cancel. cos([[4π|3]]) = −[[1|2]], and the angle in [0, π] with cosine −[[1|2]] is [[2π|3]].
```
