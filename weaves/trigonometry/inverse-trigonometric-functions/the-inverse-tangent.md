---
id: b00a09e0-c672-58f6-93ce-ca1c34c250cc
slug: the-inverse-tangent
title: The inverse tangent
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The inverse tangent

## In plain words

Think of a ramp. Its steepness is one number: how far it rises for each foot it runs forward. Tangent turns an angle into that steepness, since tan θ is rise divided by run. The **inverse tangent**, written arctan, works backward: you hand it a steepness and it hands back the angle. Every steepness can happen: 0 for flat ground, 1 for a 45° ramp, 1000 for an almost vertical cliff, a negative number for a downhill ramp. So arctan takes any number. But no ramp is perfectly vertical: straight up has no run, and rise ÷ 0 has no value. So the angle you get back is always strictly between straight down and straight up, −[[π|2]] and [[π|2]], and never either one.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 45
  coords: true
  label: π/4
caption: At [[π|4]] the height and the across are both [[√{2}|2]], so tan [[π|4]] = 1 and arctan 1 = [[π|4]]; every arctan answer ends on the right half of the circle, never at its very top or bottom.
```

![The unit circle with the point π/4 at 45° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/the-inverse-tangent-picture-1.svg)

![The unit circle with the point π/4 at 45° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/the-inverse-tangent-picture-2.svg)

## Why it works

Tangent repeats every half turn, so one number is the tangent of many angles: tan [[π|4]] = tan [[5π|4]] = 1. To get one answer we keep one piece of the tangent graph that rises through every number exactly once. Choosing the piece from −[[π|2]] to [[π|2]] is a convention: it is unbroken, holds 0, and is the right half of the circle that arcsin uses. Without one agreed piece, arctan(−1) could be −[[π|4]] to one person and [[3π|4]] to another. The ends are left out because cos θ = 0 there, and tangent, sine ÷ cosine, would divide by zero.

## The rule

y = arctan x, also written y = tan⁻¹ x, means tan y = x and −[[π|2]] < y < [[π|2]].
Domain: all real numbers, (−∞, ∞). Range: (−[[π|2]], [[π|2]]), with both ends left out. Horizontal asymptotes: y = −[[π|2]] and y = [[π|2]].

## How to do it

1. Read arctan(a) as a question: which angle, strictly between −[[π|2]] and [[π|2]], has tangent a? The input a is a tangent value, a steepness. The answer is an angle.
2. If a has a square root in its bottom, rewrite it to match the table: [[1|√{3}]] = [[√{3}|3]].
3. Use the sign of a to pick where to look on the right half of the unit circle: above the x-axis if a > 0, below it if a < 0, and at angle 0 if a = 0.
4. Find a in the tan θ column of the table and read the angle at the start of its row.
5. Check: work out the tangent of your angle as sine ÷ cosine and confirm it gives a, then confirm the angle is strictly between −[[π|2]] and [[π|2]].

## Table

```quarry-table
head:
- angle θ
- point (cos θ, sin θ)
- tan θ = sin θ ÷ cos θ
- read backward by arctan
rows:
- - −[[π|2]] (−90°)
  - (0, −1)
  - 'no value: −1 ÷ 0'
  - never an answer
- - −[[π|3]] (−60°)
  - ([[1|2]], −[[√{3}|2]])
  - −√{3}
  - arctan(−√{3}) = −[[π|3]]
- - −[[π|4]] (−45°)
  - ([[√{2}|2]], −[[√{2}|2]])
  - −1
  - arctan(−1) = −[[π|4]]
- - −[[π|6]] (−30°)
  - ([[√{3}|2]], −[[1|2]])
  - −[[√{3}|3]]
  - arctan(−[[√{3}|3]]) = −[[π|6]]
- - "0 (0°)"
  - (1, 0)
  - "0"
  - arctan 0 = 0
- - '[[π|6]] (30°)'
  - ([[√{3}|2]], [[1|2]])
  - '[[√{3}|3]]'
  - arctan [[√{3}|3]] = [[π|6]]
- - '[[π|4]] (45°)'
  - ([[√{2}|2]], [[√{2}|2]])
  - "1"
  - arctan 1 = [[π|4]]
- - '[[π|3]] (60°)'
  - ([[1|2]], [[√{3}|2]])
  - √{3}
  - arctan √{3} = [[π|3]]
- - '[[π|2]] (90°)'
  - (0, 1)
  - 'no value: 1 ÷ 0'
  - never an answer
```

## Worked example

```quarry-example
title: 'An exact value with a negative input: arctan(−√{3})'
q: Find the exact value of arctan(−√{3}).
steps:
- do: 'Say what the question asks: find the one angle θ, with −[[π|2]] < θ < [[π|2]], whose tangent is −√{3}.'
  because: That is the definition of arctan. The input −√{3} is a tangent value, and the output must be an angle on the right half of the circle, not at its very top or bottom.
- do: 'Decide where to search: below the x-axis, between −[[π|2]] and 0.'
  because: Tangent is height ÷ across. On the right half the across is positive, so a negative tangent needs a negative height, which means a point below the x-axis.
- do: 'Find −√{3} in the tan θ row of the table and follow the arrow up: it sits under −[[π|3]].'
  because: The point at −[[π|3]] is ([[1|2]], −[[√{3}|2]]), and its height divided by its across is −√{3}. Reading the table from the bottom row up is exactly what arctan does.
- do: 'Make sure the angle is allowed: −[[π|3]] is −60°, and −90° < −60° < 90°.'
  because: Other angles also have tangent −√{3}, such as [[2π|3]] (120°) and [[5π|3]] (300°), but they are outside the range, so they cannot be the answer.
- do: 'Write the answer: arctan(−√{3}) = −[[π|3]].'
  because: '−[[π|3]] is the principal value: the only angle in the range whose tangent is −√{3}.'
a: arctan(−√{3}) = −[[π|3]], which is −60°
check: 'Work out tan(−[[π|3]]) from its point ([[1|2]], −[[√{3}|2]]): (−[[√{3}|2]]) ÷ [[1|2]] = (−[[√{3}|2]]) × [[2|1]] = −√{3}, the number we started with. And −[[π|3]] is strictly between −[[π|2]] and [[π|2]].'
visuals:
- kind: fntable
  params:
    in: θ
    out: tan θ
    x:
    - −π/3
    - −π/4
    - −π/6
    - "0"
    - π/6
    - π/4
    - π/3
    "y":
    - −√3
    - −1
    - −√3/3
    - "0"
    - √3/3
    - "1"
    - √3
    solve: −√3
  caption: 'Arctan reads this table upward: the cell holding −√{3} in the tan θ row points up to −[[π|3]].'
- kind: angle
  params:
    deg: -60
    hi: term
    label: −π/3
    axes: true
  caption: A 60° clockwise turn ends below the x-axis on the right half, where tangents are negative.
id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/example
```

## The trap

Answering with an angle outside the range. Tangent repeats every half turn, so −1 is the tangent of [[3π|4]], of [[7π|4]] and of −[[π|4]], and it is tempting to write the first one that comes to mind. Only the principal value, −[[π|4]], lies strictly between −[[π|2]] and [[π|2]], so arctan(−1) = −[[π|4]]. Before you write any inverse tangent, check that it is between −90° and 90°, with neither end allowed.

## Other ways to see it

```quarry-ways
- label: 'As a picture: the mirror'
  text: 'Take the piece of y = tan x between −[[π|2]] and [[π|2]], its restricted domain. It climbs from far below to far above and hugs two vertical walls, the asymptotes x = −[[π|2]] and x = [[π|2]]. It passes the horizontal line test, so it is a one-to-one function and has an inverse function. Flip it over the dashed line y = x by swapping the coordinates of every point: ([[π|4]], 1) becomes (1, [[π|4]]). The flipped curve is y = arctan x. Its walls turn into a floor y = −[[π|2]] and a ceiling y = [[π|2]], the two horizontal asymptotes, and it runs left and right forever, because every input works.'
  visual:
    kind: graph
    params:
      fn: tan
      xr:
      - -3.141592653589793
      - 3.141592653589793
      yr:
      - -3.141592653589793
      - 3.141592653589793
      marks:
      - asymptotes
      compare:
        fn: line
        m: 1
        c: 0
      points:
      - - 0.7853981633974483
        - 1
        - (π/4, 1)
      - - 1
        - 0.7853981633974483
        - (1, π/4)
    caption: 'Flip the middle branch of tan, between its walls at −[[π|2]] and [[π|2]], over the dashed line y = x: the point ([[π|4]], 1) lands on (1, [[π|4]]), and the walls become the floor and ceiling of arctan.'
- label: On the unit circle
  text: Keep only the right half of the unit circle and cut out its very top point (0, 1) and its very bottom point (0, −1). Every answer of arctan is an angle whose side ends on what is left. The tangent of that angle is the point's height divided by its across, which is the steepness of the side. Points above the x-axis give positive tangents, points below it give negative ones, and the point (1, 0) gives 0. At the two cut-out points the across is 0, so there is no tangent, and their angles, [[π|2]] and −[[π|2]], are never answers.
  visual:
    kind: unit_circle
    params:
      deg: 60
      coords: true
      label: π/3
    caption: At [[π|3]] the point is ([[1|2]], [[√{3}|2]]); its height divided by its across is √{3}, so arctan √{3} = [[π|3]].
- label: 'As a story: ramps'
  text: 'A skateboard ramp that rises 1 foot for every 1 foot it runs has steepness 1, and arctan 1 = [[π|4]], a 45° tilt. A ramp that rises √{3} feet, about 1.73, per foot is tilted [[π|3]], which is 60°. Build steeper and steeper ramps, rising 10, then 100, then 1000 feet per foot forward, and the tilt creeps toward 90° but never gets there, because a wall that goes straight up does not run forward at all. A downhill ramp has a negative steepness and a negative tilt: steepness −1 means a tilt of −[[π|4]].'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: rise 1
        adj: run 1
        hyp: √2
    caption: Rise 1 over run 1 is a steepness of 1, and the angle θ at the left is [[π|4]], so arctan 1 = [[π|4]].
- label: With numbers
  text: 'The table shows angles creeping up toward 90° and their tangents, rounded. Read the bottom row from left to right: the tangent climbs from 1 to about 572.96, and it shoots up fastest as the angle gets close to 90°. Now read the table upward, which is what arctan does: an input of about 572.96 gives back only about 89.9°. No input, however large, gives 90° itself. That ceiling is the horizontal asymptote y = [[π|2]], since [[π|2]] is 90°. Large negative inputs work the same way toward the floor y = −[[π|2]].'
  visual:
    kind: fntable
    params:
      in: θ
      out: tan θ
      x:
      - "45°"
      - "60°"
      - "80°"
      - "89°"
      - "89.9°"
      "y":
      - "1"
      - √3 ≈ 1.73
      - ≈ 5.67
      - ≈ 57.29
      - ≈ 572.96
    caption: Each step toward 90° makes the tangent far bigger, so arctan of a huge number is an angle close to 90° but less than it.
- label: Why it must be true
  text: 'Suppose some number x had arctan x = [[π|2]]. Then, by the definition, tan [[π|2]] = x. But the point at [[π|2]] is (0, 1), so tan [[π|2]] = [[1|0]], and dividing by zero has no answer: 12 cookies cannot be shared among 0 friends. So no x works, and [[π|2]] is not in the range. The same holds at −[[π|2]], where the point is (0, −1). Every angle strictly between them has an across bigger than 0, so its tangent exists, and those angles are exactly the outputs of arctan.'
  visual:
    kind: divzero
    params:
      "n": 12
    caption: "12 shared among 3, 2 and 1 groups works, but among 0 groups it has no answer, which is why tan [[π|2]] does not exist."
```

## Ways to say and write it

```quarry-forms
words: Say “arc tangent of x” (ark TAN-jent) or “tan inverse of x”. Both mean the angle whose tangent is x. Never read it as “one over tan x”.
sentence: The inverse tangent of a number is the one angle strictly between −[[π|2]] and [[π|2]] whose tangent is that number; that angle is called the principal value.
math:
- y = arctan x
- y = tan⁻¹ x
- tan y = x and −[[π|2]] < y < [[π|2]]
- 'domain: (−∞, ∞), all real numbers'
- 'range: (−[[π|2]], [[π|2]]), that is {y | −[[π|2]] < y < [[π|2]]}'
- 'graph: horizontal asymptotes y = −[[π|2]] and y = [[π|2]]'
analogy: 'A ramp tilt finder: tell it how many feet a ramp rises per foot forward and it tells you the tilt. It works for any steepness, but it never says straight up or straight down.'
visual:
  kind: number_line
  params:
    lo: -1.5707963267948966
    hi: 1.5707963267948966
    lo_closed: false
    hi_closed: false
    marks:
    - - -1.5707963267948966
      - −[[π|2]]
    - - 0
      - "0"
    - - 1.5707963267948966
      - '[[π|2]]'
  caption: The outputs of arctan fill the line strictly between −[[π|2]] and [[π|2]], with open dots because both ends are left out.
```

## Strategy

```quarry-strategy
title: Finding an exact inverse tangent
steps:
- 'Turn arctan(a) into a question: which angle θ, with −[[π|2]] < θ < [[π|2]], has tan θ = a?'
- 'Tidy the number so it can be matched: if it has a root in its bottom, multiply top and bottom by that root, so [[1|√{3}]] becomes [[√{3}|3]].'
- 'Pick where to search on the right half of the circle: above the x-axis (0 < θ < [[π|2]]) when a is positive, below it (−[[π|2]] < θ < 0) when a is negative, and θ = 0 when a = 0. On the right half the across is positive, so the tangent has the same sign as the height.'
- Find a in the tangent column of the special-angle table and read the angle in its row.
- 'Check: work out tan θ = [[sin θ|cos θ]] from the point on the circle and confirm it equals a, then confirm that θ is strictly between −[[π|2]] and [[π|2]].'
flow:
- ask: Does the number have a square root in its bottom, such as [[1|√{3}]]?
  "yes": 'Rationalize it first: [[1|√{3}]] = [[√{3}|3]]. Then go on.'
  "no": Go on.
- ask: Is the number 0?
  "yes": The answer is 0, because tan 0 = [[0|1]] = 0 and 0 is in the range. Stop.
  "no": Go on.
- ask: Is the number positive?
  "yes": 'Search above the x-axis: the answer is between 0 and [[π|2]].'
  "no": 'It is negative, so search below the x-axis: the answer is a negative angle between −[[π|2]] and 0.'
- ask: 'Is the number in the tangent column of the table: −√{3}, −1, −[[√{3}|3]], [[√{3}|3]], 1 or √{3}?'
  "yes": Read the angle in its row. It is your answer.
  "no": It is not one of the special values. The angle still exists, because arctan takes every real number. Leave it written as arctan of the number, which is already exact, and place it between two table angles whose tangents surround it. Past √{3} no table tangent is larger, so the angle lies between [[π|3]] and [[π|2]]; below −√{3} it lies between −[[π|2]] and −[[π|3]].
- ask: Did you get [[π|2]], −[[π|2]], or an angle outside them, such as [[3π|4]] or [[7π|4]]?
  "yes": That cannot be an inverse tangent. Search again on the right half of the circle, without its top and bottom points.
  "no": Write the answer and check it.
```

## Common mistakes

```quarry-counter
- wrong: arctan(−1) = [[3π|4]], because tan [[3π|4]] = −1.
  why: tan [[3π|4]] really is −1, but [[3π|4]] is 135°, on the left half of the circle. The inverse tangent answers only with an angle strictly between −[[π|2]] and [[π|2]].
  right: 'arctan(−1) = −[[π|4]]: it is in the range, and tan(−[[π|4]]) = (−[[√{2}|2]]) ÷ [[√{2}|2]] = −1.'
- wrong: arctan(−1) = [[7π|4]], because [[7π|4]] ends at the same point as −[[π|4]].
  why: It is the right point with the wrong name. [[7π|4]] is 315°, far past [[π|2]], so it is outside the range. For a point below the x-axis the range uses the clockwise name, a negative angle.
  right: arctan(−1) = −[[π|4]], a 45° turn clockwise.
- wrong: The range of arctan is [−[[π|2]], [[π|2]]], the same as arcsin, so arctan of a huge number is [[π|2]].
  why: At [[π|2]] the point is (0, 1), and tan [[π|2]] = [[1|0]] has no value, so no number has [[π|2]] as its inverse tangent. The same is true at −[[π|2]].
  right: The range is (−[[π|2]], [[π|2]]), with round brackets. A huge input gives an angle close to [[π|2]] but still less than it.
- wrong: arctan 2 has no answer, the same way arcsin 2 has none.
  why: arcsin takes only numbers from −1 to 1, because a sine is a height on a circle of radius 1. A tangent is a steepness, and a steepness can be any number, so arctan takes every real number.
  right: arctan 2 exists. It is not one of the special angles, but tan [[π|3]] = √{3} ≈ 1.73 is less than 2 and the tangent keeps rising toward [[π|2]], so arctan 2 lies between [[π|3]] and [[π|2]].
- wrong: tan⁻¹(√{3}) means [[1|tan √{3}]].
  why: On a function name the ⁻¹ means inverse, not one over. One over tangent is a different function, the cotangent. The reciprocal (tan [[π|3]])⁻¹ = [[1|√{3}]] = [[√{3}|3]] turns an angle into a number; the inverse tan⁻¹(√{3}) turns the number √{3} back into an angle.
  right: tan⁻¹(√{3}) = arctan √{3} = [[π|3]].
```

## Tips

- Memory cue: arctan lives on the right half of the circle, the same half as arcsin, with the top and bottom points punched out because the across is 0 there. Punched-out ends get round brackets: (−[[π|2]], [[π|2]]).
- Memory device for the table: the tangents of [[π|6]], [[π|4]] and [[π|3]] are [[√{3}|3]], 1 and √{3}, and each is √{3} times the one before: [[√{3}|3]] × √{3} = [[3|3]] = 1, then 1 × √{3} = √{3}. The negative angles have the same tangents with a minus sign.
- Check every answer two ways: is it strictly between −[[π|2]] and [[π|2]], that is between −90° and 90°? Does its tangent, worked out as sine ÷ cosine, give back the number you started with?
- When you write up a solution, put the definition line first: y = arctan x means tan y = x and −[[π|2]] < y < [[π|2]]. Seeing the range on the page keeps you from answering [[3π|4]] or [[7π|4]].
- In y = arctan x, x is a slope (a tangent value) and y is an angle. Do not read them as the horizontal and vertical positions of a unit-circle point.

## Reminders

```quarry-remind
- skill: Tangent on the unit circle
  text: tan θ = [[sin θ|cos θ]], the point's height divided by its across. At [[π|4]] the point is ([[√{2}|2]], [[√{2}|2]]), so tan [[π|4]] = 1.
- skill: Dividing fractions
  text: 'Flip the second fraction and multiply: [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] × [[2|1]] = √{3}.'
- skill: Dividing by zero
  text: 'A number divided by 0 has no value: [[1|0]] is undefined, so tan [[π|2]] does not exist.'
- skill: Rationalizing
  text: 'Multiply top and bottom by the root in the bottom: [[1|√{3}]] = [[1 · √{3}|√{3} · √{3}]] = [[√{3}|3]]. This multiplies by [[√{3}|√{3}]], which is 1, so the value does not change.'
- skill: Negative angles
  text: 'A negative angle turns clockwise from the positive x-axis: −[[π|3]] is a 60° turn clockwise, ending below the x-axis on the right.'
- skill: Radians to degrees
  text: 'Replace π with 180°: −[[π|3]] = −[[180°|3]] = −60°.'
- skill: Tangent repeats every half turn
  text: Half a turn away the point is (−across, −height), and (−height) ÷ (−across) = height ÷ across, so tan [[5π|4]] = tan [[π|4]] = 1.
- skill: Round and square brackets
  text: 'A round bracket leaves an end out and a square bracket keeps it: (−[[π|2]], [[π|2]]) leaves out both ends, [−[[π|2]], [[π|2]]] keeps both.'
- skill: Reflecting over y = x
  text: 'Swap the coordinates of every point: ([[π|4]], 1) on y = tan x becomes (1, [[π|4]]) on y = arctan x.'
- skill: The range of arcsin
  text: 'arcsin answers from −[[π|2]] to [[π|2]] with both ends included: arcsin 1 = [[π|2]].'
- skill: Subtracting a negative
  text: 'Subtracting a negative is adding: 5 − (−2) = 5 + 2 = 7.'
- skill: Adding fractions with π
  text: 'Rewrite with a common bottom, then add the tops: [[π|6]] + [[π|4]] = [[2π|12]] + [[3π|12]] = [[5π|12]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1, the middle: arctan(0)'
  q: Find arctan(0).
  steps:
  - do: 'Say what it asks: which angle θ, with −[[π|2]] < θ < [[π|2]], has tan θ = 0?'
    because: arctan takes a tangent value and returns the one allowed angle with that tangent.
  - do: 'A tangent is 0 when the point''s height is 0, so look for points on the x-axis: (1, 0) at angle 0 and (−1, 0) at angle π.'
    because: tan θ = height ÷ across, and a fraction is 0 exactly when its top is 0 and its bottom is not. This step finds every point where the tangent could be 0.
  - do: Keep (1, 0) and drop (−1, 0).
    because: (−1, 0) is on the left half, so its angle π is outside the range.
  - do: 'Answer: arctan(0) = 0.'
    because: "0 is the only allowed angle with tangent 0."
  a: arctan(0) = 0
  check: 'Plug the answer back in: tan 0 = 0 ÷ 1 = 0, the number we started with, and 0 is between −[[π|2]] and [[π|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 0
      coords: true
      label: "0"
    caption: 'At angle 0 the point is (1, 0): height 0, across 1, so the tangent is 0.'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-1-almost-trivial-arctan-0
- title: 'Rung 2, a first special angle: arctan(1)'
  q: Find arctan(1).
  steps:
  - do: 'Say what it asks: which angle θ, with −[[π|2]] < θ < [[π|2]], has tan θ = 1?'
    because: 'That is the definition of arctan: the input is a tangent, the output is an allowed angle.'
  - do: A tangent of 1 means height ÷ across = 1, so the height and the across are equal.
    because: A fraction equals 1 when its top equals its bottom.
  - do: On the right half, the height equals the across at [[π|4]], where the point is ([[√{2}|2]], [[√{2}|2]]).
    because: A 45° angle sits halfway between the two axes, so its point is as high as it is far across.
  - do: 'Answer: arctan(1) = [[π|4]].'
    because: The only other point with equal height and across is at [[5π|4]], on the left half, outside the range.
  a: arctan(1) = [[π|4]], which is 45°
  check: 'tan [[π|4]] = [[√{2}|2]] ÷ [[√{2}|2]] = 1. A second way: a ramp that rises 1 foot per foot of run has two equal legs, so its two sharp angles are equal, and since they add to 90°, each is 45°.'
  visuals:
  - kind: unit_circle
    params:
      deg: 45
      coords: true
      label: π/4
    caption: At [[π|4]] the height and the across are both [[√{2}|2]], so their quotient is 1.
  - kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: "1"
        adj: "1"
        hyp: √2
    caption: Two equal legs make two equal sharp angles, so θ = 45°, which is [[π|4]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-2-a-first-special-angle-arctan-1
- title: 'Rung 3, a bigger tangent: arctan(√{3})'
  q: Find arctan(√{3}).
  steps:
  - do: 'Say what it asks: which angle θ, with −[[π|2]] < θ < [[π|2]], has tan θ = √{3}?'
    because: That is the definition of arctan.
  - do: '√{3} is positive, so search above the x-axis: θ is between 0 and [[π|2]].'
    because: On the right half the across is positive, so a positive tangent needs a positive height.
  - do: 'Find √{3} in the tan θ column of the table: it sits in the row of [[π|3]].'
    because: The point at [[π|3]] is ([[1|2]], [[√{3}|2]]), and [[√{3}|2]] ÷ [[1|2]] = √{3}.
  - do: 'Answer: arctan(√{3}) = [[π|3]].'
    because: '[[π|3]] is in the range and has tangent √{3}.'
  - do: 'Watch the gotcha: √{3} is not [[√{3}|2]].'
    because: '[[√{3}|2]] is a height or an across on the circle, a sine or a cosine. √{3}, about 1.73, is too big to be a sine or a cosine, but it is a perfectly good tangent.'
  a: arctan(√{3}) = [[π|3]], which is 60°
  check: 'tan [[π|3]] = [[√{3}|2]] × [[2|1]] = √{3}. A second way, by the memory device: the tangents [[√{3}|3]], 1, √{3} grow with the angles [[π|6]], [[π|4]], [[π|3]], and √{3} is the largest, so it belongs to the largest angle, [[π|3]].'
  visual:
    kind: unit_circle
    params:
      deg: 60
      coords: true
      label: π/3
    caption: 'At [[π|3]] the point is ([[1|2]], [[√{3}|2]]): the height is √{3} times the across.'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-3-a-bigger-tangent-arctan-3
- title: 'Rung 4, a negative input: arctan(−1)'
  q: Find arctan(−1).
  steps:
  - do: 'Say what it asks: which angle θ, with −[[π|2]] < θ < [[π|2]], has tan θ = −1?'
    because: That is the definition of arctan.
  - do: '−1 is negative, so search below the x-axis: θ is between −[[π|2]] and 0.'
    because: On the right half the across is positive, so a negative tangent needs a negative height.
  - do: A tangent of −1 means the height is the across with its sign flipped. Below the x-axis that happens 45° down, at the point ([[√{2}|2]], −[[√{2}|2]]); in the tan θ row of the table, −1 sits under −[[π|4]].
    because: Height and across have the same size and opposite signs, so their quotient is −1.
  - do: 'Name the angle by turning clockwise: −[[π|4]].'
    because: The range runs from −[[π|2]] to [[π|2]], so a point below the x-axis gets a negative name. The same point is also called [[7π|4]], but [[7π|4]] is outside the range.
  - do: 'Answer: arctan(−1) = −[[π|4]].'
    because: It is the only allowed angle with tangent −1.
  - do: 'Watch the gotcha: do not answer [[3π|4]].'
    because: tan [[3π|4]] = [[√{2}|2]] ÷ (−[[√{2}|2]]) = −1 as well, but [[3π|4]] is 135°, on the left half, outside the range.
  a: arctan(−1) = −[[π|4]], which is −45°
  check: tan(−[[π|4]]) = (−[[√{2}|2]]) ÷ [[√{2}|2]] = −1, the number we started with, and −90° < −45° < 90°.
  visuals:
  - kind: angle
    params:
      deg: -45
      hi: term
      label: −π/4
      axes: true
    caption: A 45° clockwise turn ends below the x-axis, halfway down to the bottom of the circle.
  - kind: fntable
    params:
      in: θ
      out: tan θ
      x:
      - −π/3
      - −π/4
      - −π/6
      - "0"
      - π/6
      - π/4
      - π/3
      "y":
      - −√3
      - −1
      - −√3/3
      - "0"
      - √3/3
      - "1"
      - √3
      solve: −1
    caption: The cell holding −1 in the tan θ row points up to −[[π|4]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-4-a-negative-input-arctan-1
- title: 'Rung 5, a number in disguise: arctan(−[[1|√{3}]])'
  q: Find arctan(−[[1|√{3}]]).
  steps:
  - do: 'Say what it asks: which angle θ, with −[[π|2]] < θ < [[π|2]], has tan θ = −[[1|√{3}]]?'
    because: That is the definition of arctan.
  - do: 'Rewrite the number to match the table: −[[1|√{3}]] = −[[1 · √{3}|√{3} · √{3}]] = −[[√{3}|3]].'
    because: Multiplying top and bottom by √{3} multiplies by 1, so the value does not change, and √{3} · √{3} = 3.
  - do: 'The number is negative, so search below the x-axis: θ is between −[[π|2]] and 0.'
    because: On the right half the across is positive, so a negative tangent needs a negative height.
  - do: 'Find −[[√{3}|3]] in the tan θ row: it sits under −[[π|6]].'
    because: The point at −[[π|6]] is ([[√{3}|2]], −[[1|2]]), and (−[[1|2]]) ÷ [[√{3}|2]] = −[[1|√{3}]] = −[[√{3}|3]].
  - do: 'Answer: arctan(−[[1|√{3}]]) = −[[π|6]].'
    because: −[[π|6]] is in the range and has the right tangent.
  - do: 'Watch the gotcha: −[[1|√{3}]] and −[[√{3}|3]] are the same number written two ways.'
    because: If you search the table for −[[1|√{3}]] without rewriting it, you may think it is missing and give up.
  a: arctan(−[[1|√{3}]]) = −[[π|6]], which is −30°
  check: tan(−[[π|6]]) = (−[[1|2]]) ÷ [[√{3}|2]] = (−[[1|2]]) × [[2|√{3}]] = −[[1|√{3}]], the number we started with, and −90° < −30° < 90°.
  visual:
    kind: fntable
    params:
      in: θ
      out: tan θ
      x:
      - −π/3
      - −π/4
      - −π/6
      - "0"
      - π/6
      - π/4
      - π/3
      "y":
      - −√3
      - −1
      - −√3/3
      - "0"
      - √3/3
      - "1"
      - √3
      solve: −√3/3
    caption: After rewriting, −[[√{3}|3]] is in the tan θ row, and its arrow points up to −[[π|6]].
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-5-a-number-in-disguise-arctan-1-3
- title: Rung 6, what can go in and what can come out
  q: |-
    Answer each, with a reason.
    (a) Does arctan(1000) have an answer, and roughly where is it?
    (b) Can arctan x equal [[2π|3]] for some number x?
    (c) Can arctan x equal [[π|2]] for some number x?
  steps:
  - do: '(a) Ask whether 1000 is an allowed input: yes, the domain of arctan is all real numbers.'
    because: 'A tangent is a steepness, and any steepness can happen: a ramp rising 1000 feet per foot of run is very steep, but it is not straight up.'
  - do: '(a) Place the answer: tan [[π|3]] = √{3}, about 1.73, is far below 1000, and the tangent keeps rising as the angle climbs toward [[π|2]]. So arctan(1000) is between [[π|3]] and [[π|2]], very close to [[π|2]].'
    because: On the right half a bigger tangent means a bigger angle, and no input reaches [[π|2]].
  - do: '(b) Compare [[2π|3]] with the range: [[2π|3]] is 120°, more than 90°.'
    because: Every output of arctan is strictly between −90° and 90°, so 120° can never come out. tan [[2π|3]] = −√{3} is a real number, but arctan(−√{3}) is −[[π|3]], not [[2π|3]].
  - do: (c) Suppose arctan x = [[π|2]]. Then tan [[π|2]] would equal x.
    because: 'This is the definition read the other way: if y = arctan x, then tan y = x. The step tests whether any x could work.'
  - do: (c) The point at [[π|2]] is (0, 1), so tan [[π|2]] = [[1|0]], which has no value. No x works.
    because: Dividing by zero has no answer, so [[π|2]] is left out of the range. The graph of arctan approaches the line y = [[π|2]] but never touches it.
  a: |-
    (a) Yes. arctan(1000) exists, between [[π|3]] and [[π|2]] and very close to [[π|2]].
    (b) No. [[2π|3]] is outside the range (−[[π|2]], [[π|2]]).
    (c) No. tan [[π|2]] does not exist, so [[π|2]] is not in the range.
  check: 'Read the two number lines: the domain line is shaded everywhere, so 1000 is allowed; the range line stops at an open dot at [[π|2]], about 1.57, and never reaches [[2π|3]], about 2.09.'
  visuals:
  - kind: number_line
    params:
      lo: null
      hi: null
      lo_closed: false
      hi_closed: false
      marks:
      - - 0
        - "0"
    caption: 'Domain of arctan: the whole line is shaded, so every number, 1000 included, is an allowed input.'
  - kind: number_line
    params:
      lo: -1.5708
      hi: 1.5708
      lo_closed: false
      hi_closed: false
      marks:
      - - -1.5708
        - −[[π|2]]
      - - 0
        - "0"
      - - 1.5708
        - '[[π|2]]'
      - - 2.0944
        - '[[2π|3]]'
    caption: 'Range of arctan: open dots at −[[π|2]] and [[π|2]], and [[2π|3]] lies outside the shaded part.'
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-6-what-can-go-in-and-what-can-come-out
- title: 'Rung 7, the hardest: arctan(√{3}) − arctan(−1)'
  q: Find the exact value of arctan(√{3}) − arctan(−1).
  steps:
  - do: 'Say what it asks: find each inverse tangent, then subtract the second angle from the first.'
    because: Each arctan is one number, an angle in radians, so the whole expression is a subtraction of two numbers.
  - do: arctan(√{3}) = [[π|3]].
    because: tan [[π|3]] = √{3} and [[π|3]] is in the range, as in rung 3.
  - do: arctan(−1) = −[[π|4]].
    because: tan(−[[π|4]]) = −1 and −[[π|4]] is in the range, as in rung 4.
  - do: 'Subtract: [[π|3]] − (−[[π|4]]) = [[π|3]] + [[π|4]].'
    because: Subtracting a negative is adding.
  - do: 'Add with the common bottom 12: [[π|3]] = [[4π|12]] and [[π|4]] = [[3π|12]], so the sum is [[7π|12]].'
    because: Fractions add only when their bottoms match. 12 is the smallest number that both 3 and 4 go into evenly, so multiply the top and bottom of [[π|3]] by 4 and of [[π|4]] by 3.
  - do: 'Watch the gotcha: the answer [[7π|12]] is bigger than [[π|2]], and that is fine.'
    because: 'The range rule applies to each arctan, not to a number built from two of them. The rule mattered in step 3: answering [[3π|4]] there would give [[π|3]] − [[3π|4]] = [[4π|12]] − [[9π|12]] = −[[5π|12]], which is wrong.'
  a: '[[7π|12]]'
  check: 'Check the two pieces first: tan [[π|3]] = √{3} and tan(−[[π|4]]) = −1. Then a second way, in degrees: 60° − (−45°) = 105°, and [[7π|12]] = 7 × [[π|12]] = 7 × 15° = 105°, the same angle.'
  visual:
    kind: note
    params:
      lines:
      - arctan(√{3}) = [[π|3]]
      - arctan(−1) = −[[π|4]]
      - '[[π|3]] − (−[[π|4]]) = [[4π|12]] + [[3π|12]]'
      - = [[7π|12]]
    caption: Two arctans first, each from the range, then ordinary fraction arithmetic.
  id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/ladder/rung-7-the-hardest-arctan-3-arctan-1
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/flash/what-goes-into-the-inverse-tangent
  q: What goes into the inverse tangent, and what comes out?
  a: |-
    In: a steepness, which can be any real number. The domain is (−∞, ∞).
    Out: an angle strictly between −[[π|2]] and [[π|2]] (between −90° and 90°). The range is (−[[π|2]], [[π|2]]).
- id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/flash/why-are-2-and-2-left
  q: Why are −[[π|2]] and [[π|2]] left out of the range of arctan?
  a: |-
    At those angles cos θ = 0, so tangent, sine ÷ cosine, would divide by zero, like a vertical ramp with no run.
    The graph only creeps toward those heights, so y = −[[π|2]] and y = [[π|2]] are horizontal asymptotes.
- id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/flash/tan-5-4-1-is-arctan-1
  q: tan [[5π|4]] = 1. Is arctan(1) = [[5π|4]]?
  a: |-
    No, arctan(1) = [[π|4]], the principal value.
    [[5π|4]] also has tangent 1, but it is outside the range (−[[π|2]], [[π|2]]), so arctan never gives it.
- id: trigonometry/inverse-trigonometric-functions/the-inverse-tangent/flash/if-a-0-where-on
  q: If a < 0, where on the unit circle is the angle arctan(a)?
  a: |-
    On the right half, below the x-axis.
    The angle is negative, strictly between −[[π|2]] and 0, like a downhill ramp.
```
