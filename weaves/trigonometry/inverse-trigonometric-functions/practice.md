---
id: "4483858c-99a2-5457-ad0d-cf765e6bc214"
slug: practice
title: 'Inverse trigonometric functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverse trigonometric functions: practice

## Worked examples

```quarry-examples
- title: 'An inverse cosine of a sine: arccos(sin([[4π|3]]))'
  q: Evaluate arccos(sin([[4π|3]])) exactly.
  steps:
  - do: 'Say what is asked: work from the inside out. First find the number sin([[4π|3]]); then find the angle in [0, π] whose cosine is that number.'
    because: The inverse cosine takes a number as its input, and the inside of the parentheses produces that number.
  - do: 'Place [[4π|3]] on the unit circle: [[4π|3]] = π + [[π|3]], so it lies [[π|3]] past the half turn, in quadrant III.'
    because: π = [[3π|3]], and [[3π|3]] + [[π|3]] = [[4π|3]].
  - do: 'Read the sine: the point at [[π|3]] is ([[1|2]], [[√{3}|2]]), and in quadrant III both coordinates are negative, so sin([[4π|3]]) = −[[√{3}|2]].'
    because: Sine is the height, and quadrant III lies below the x-axis.
  - do: 'The problem is now arccos(−[[√{3}|2]]). Name the reference angle: the special angle whose cosine is [[√{3}|2]] is [[π|6]].'
    because: The point at [[π|6]] is ([[√{3}|2]], [[1|2]]), so its left-right position is [[√{3}|2]].
  - do: 'Read the sign and pick the quadrant: the input is negative, and the inverse cosine answers only in [0, π], so the angle lies in quadrant II.'
    because: Between 0 and π, cosine is negative only to the left of the y-axis, which is quadrant II.
  - do: 'Write the angle: π − [[π|6]] = [[6π|6]] − [[π|6]] = [[5π|6]].'
    because: An angle in quadrant II with reference angle [[π|6]] stops [[π|6]] short of π.
  a: arccos(sin([[4π|3]])) = [[5π|6]]
  check: 'Evaluate the cosine of the answer: [[5π|6]] is in quadrant II with reference angle [[π|6]], so cos([[5π|6]]) = −[[√{3}|2]], which is exactly sin([[4π|3]]). And [[5π|6]] lies in [0, π], so it is the one angle the inverse cosine is allowed to give.'
  visuals:
  - kind: unit_circle
    params:
      deg: 150
      coords: true
      label: "5π/6"
    caption: The answer [[5π|6]] is the one angle in [0, π] whose left-right position is −[[√{3}|2]].
  - kind: quadrants
    params: {}
    caption: Cosine is negative in quadrants II and III; of those, only quadrant II lies in [0, π].
  id: trigonometry/inverse-trigonometric-functions/example/an-inverse-cosine-of-a-sine-arccos-sin-4-3
- title: 'A composition that does not cancel: arctan(tan([[3π|4]]))'
  q: Evaluate arctan(tan([[3π|4]])) exactly.
  steps:
  - do: 'Say what is asked: find the number tan([[3π|4]]), then the angle strictly between −[[π|2]] and [[π|2]] whose tangent is that number.'
    because: The inverse tangent answers only with angles in (−[[π|2]], [[π|2]]), and [[3π|4]] is larger than [[π|2]], so the answer cannot be [[3π|4]].
  - do: 'Place [[3π|4]]: [[3π|4]] = π − [[π|4]], in quadrant II, with reference angle [[π|4]]. Its point is (−[[√{2}|2]], [[√{2}|2]]).'
    because: In quadrant II the left-right position is negative and the height is positive.
  - do: 'Divide: tan([[3π|4]]) = [[√{2}|2]] ÷ (−[[√{2}|2]]) = −1.'
    because: Tangent is height divided by left-right position, and a number divided by its own negative is −1.
  - do: 'The problem is now arctan(−1). Name the reference angle: the special angle whose tangent is 1 is [[π|4]].'
    because: At [[π|4]] the height and the left-right position are both [[√{2}|2]], and a number divided by itself is 1.
  - do: 'Read the sign and pick the quadrant: the input is negative, so the angle lies between −[[π|2]] and 0, in quadrant IV.'
    because: Inside (−[[π|2]], [[π|2]]), tangent is negative only below the x-axis, where the height is negative and the left-right position positive.
  - do: 'Write the angle: −[[π|4]].'
    because: Turning [[π|4]] clockwise lands in quadrant IV with reference angle [[π|4]].
  a: arctan(tan([[3π|4]])) = −[[π|4]]
  check: 'Evaluate the tangent of the answer: the point at −[[π|4]] is ([[√{2}|2]], −[[√{2}|2]]), so tan(−[[π|4]]) = −1, the same number as tan([[3π|4]]). In the picture the two points sit at opposite ends of one line through the center: both coordinates flip sign, so the height divided by the left-right position stays −1.'
  visuals:
  - kind: unit_circle
    params:
      deg: 135
      coords: true
      label: "3π/4"
    caption: The starting angle [[3π|4]] lies outside (−[[π|2]], [[π|2]]), so it cannot be the answer.
  - kind: unit_circle
    params:
      deg: -45
      coords: true
      label: −π/4
    caption: The answer −[[π|4]] lies inside the range and has the same tangent, −1.
  id: trigonometry/inverse-trigonometric-functions/example/a-composition-that-does-not-cancel-arctan-tan-3-4
- title: 'A triangle in quadrant IV: cos(arctan(−[[3|4]]))'
  q: Evaluate cos(arctan(−[[3|4]])) exactly.
  steps:
  - do: 'Say what is asked: call the inner angle θ = arctan(−[[3|4]]), the angle in (−[[π|2]], [[π|2]]) whose tangent is −[[3|4]]. The question asks for cos θ.'
    because: Naming the inner angle turns a nested expression into one angle and one ratio.
  - do: 'Place θ: the input is negative, so θ is between −[[π|2]] and 0, in quadrant IV.'
    because: The inverse tangent answers a negative input with a negative angle.
  - do: 'Label two sides: tan θ = [[y|x]] = −[[3|4]], and in quadrant IV the height is negative and the left-right position positive, so take y = −3 and x = 4.'
    because: The minus sign has to sit on the side that points down, below the x-axis.
  - do: 'Find the third side with the Pythagorean theorem: r² = 4² + (−3)² = 16 + 9 = 25, so r = 5.'
    because: r is the distance from the center to the point (4, −3), and a distance is never negative.
  - do: 'Read the ratio: cos θ = [[x|r]] = [[4|5]].'
    because: Cosine is adjacent over hypotenuse, the left-right leg over the distance.
  a: cos(arctan(−[[3|4]])) = [[4|5]]
  check: 'Work back to the start: with x = 4, y = −3 and r = 5, tan θ = [[−3|4]] = −[[3|4]], the number inside the problem. A second check: sin θ = −[[3|5]], and cos²θ + sin²θ = [[16|25]] + [[9|25]] = [[25|25]] = 1, as every angle requires. Cosine is positive in quadrant IV, which matches the positive answer.'
  visual:
    kind: point_r
    params:
      x: 4
      "y": -3
      signed: true
    caption: θ turns clockwise from the positive x-axis to the ray through (4, −3), a negative angle in quadrant IV; the point is 5 from the center, so cos θ = [[4|5]].
  id: trigonometry/inverse-trigonometric-functions/example/a-triangle-in-quadrant-iv-cos-arctan-3-4
- title: 'A variable inside: tan(arcsin x)'
  q: Write tan(arcsin x) without any trig functions, for −1 < x < 1.
  steps:
  - do: 'Say what is asked: call the inner angle θ = arcsin x, the angle in [−[[π|2]], [[π|2]]] whose sine is x. The question asks for tan θ, written with x alone.'
    because: Naming the inner angle lets you draw it.
  - do: 'Label a right triangle: sin θ = x = [[x|1]], so the side opposite θ is x and the hypotenuse is 1.'
    because: Sine is opposite over hypotenuse, and any number x can be written as x over 1. When x is negative, that side points down, and the sign rides along in the formula. At x = 0 the triangle flattens; the point (√{1 − x²}, x) on the unit circle gives the same sides there.
  - do: 'Find the third side: (adjacent)² + x² = 1², so (adjacent)² = 1 − x² and adjacent = √{1 − x²}.'
    because: The Pythagorean theorem, then a square root to undo the square.
  - do: 'Choose the sign of the root: θ lies in quadrant I or IV, or at 0 when x = 0, to the right of the y-axis, so the left-right leg is positive and the positive root is the right one.'
    because: The range of the inverse sine, [−[[π|2]], [[π|2]]], never reaches the left half of the circle.
  - do: 'Read the ratio: tan θ = [[opposite|adjacent]] = [[x|√{1 − x²}]].'
    because: Tangent is opposite over adjacent.
  - do: 'See why the ends are left out: at x = 1 or x = −1 the bottom is √{0} = 0, and dividing by zero has no answer.'
    because: There θ is [[π|2]] or −[[π|2]], where the left-right position is 0 and tangent has no value; that is why the question asks for −1 < x < 1.
  a: tan(arcsin x) = [[x|√{1 − x²}]]
  check: 'Try a number, x = [[3|5]]. The formula: 1 − [[9|25]] = [[16|25]], whose square root is [[4|5]], so it gives [[3|5]] ÷ [[4|5]] = [[3|4]]. Directly: arcsin([[3|5]]) is the angle with opposite 3 and hypotenuse 5, so the adjacent side is 4, from the 3, 4, 5 triangle, and its tangent is [[3|4]]. The two ways agree.'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - hyp
      labels:
        opp: x
        hyp: "1"
    caption: 'Drawn for an x between 0 and 1: opposite x and hypotenuse 1 make sin θ = x; the Pythagorean theorem gives the missing side, √{1 − x²}.'
  id: trigonometry/inverse-trigonometric-functions/example/a-variable-inside-tan-arcsin-x
- title: 'One principal value, two answers in a turn: sin θ = −[[√{2}|2]]'
  q: Find arcsin(−[[√{2}|2]]). Then find every angle θ in [0, 2π) with sin θ = −[[√{2}|2]].
  steps:
  - do: 'Say what is asked: these are two different questions. arcsin(−[[√{2}|2]]) asks for the one angle in [−[[π|2]], [[π|2]]] with that sine. The equation asks for every angle in one full turn, from 0 up to but not including 2π, with that sine.'
    because: The inverse sine gives one principal value, while an equation on [0, 2π) can have more than one solution.
  - do: 'Name the reference angle: the special angle whose sine is [[√{2}|2]] is [[π|4]].'
    because: The point at [[π|4]] is ([[√{2}|2]], [[√{2}|2]]).
  - do: 'Find the principal value: the input is negative, so the inverse sine answers with a negative angle in quadrant IV: arcsin(−[[√{2}|2]]) = −[[π|4]].'
    because: Inside [−[[π|2]], [[π|2]]] the height is negative only below the x-axis, between −[[π|2]] and 0.
  - do: 'Find the quadrants for the equation: sine is negative below the x-axis, in quadrants III and IV, so there are two angles in [0, 2π) with reference angle [[π|4]].'
    because: Each quadrant holds exactly one angle in [0, 2π) with a given reference angle.
  - do: 'Write them: in quadrant III, π + [[π|4]] = [[4π|4]] + [[π|4]] = [[5π|4]]; in quadrant IV, 2π − [[π|4]] = [[8π|4]] − [[π|4]] = [[7π|4]].'
    because: A quadrant III angle goes past π by the reference angle, and a quadrant IV angle stops short of 2π by it.
  - do: 'Compare the two questions: −[[π|4]] is not in [0, 2π), but −[[π|4]] + 2π = [[7π|4]], the same point on the circle.'
    because: Adding 2π makes one more full turn and ends where it started, so the principal value and [[7π|4]] are two names for one point.
  a: |-
    arcsin(−[[√{2}|2]]) = −[[π|4]]
    In [0, 2π): θ = [[5π|4]] and θ = [[7π|4]]
  check: 'Evaluate the sine of each answer: sin(−[[π|4]]) = −[[√{2}|2]] because −[[π|4]] is in quadrant IV with reference angle [[π|4]]; sin([[5π|4]]) = −[[√{2}|2]] because [[5π|4]] is in quadrant III with reference angle [[π|4]]; sin([[7π|4]]) = −[[√{2}|2]] because [[7π|4]] is in quadrant IV with reference angle [[π|4]]. All three match.'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -1.5708
      - 6.2832
      yr:
      - -1.5
      - 1.5
      compare:
        fn: line
        m: 0
        c: -0.7071
      points:
      - - -0.7854
        - -0.7071
        - −π/4
      - - 3.927
        - -0.7071
        - "5π/4"
      - - 5.4978
        - -0.7071
        - "7π/4"
    caption: The dashed line y = −[[√{2}|2]] meets the sine wave at the principal value −[[π|4]] and, inside one turn from 0, at [[5π|4]] and [[7π|4]].
  id: trigonometry/inverse-trigonometric-functions/example/one-principal-value-two-answers-in-a-turn-sin-2-2
- title: 'The calculator''s one answer and the one it hides: cos t = −0.3'
  q: Solve cos t = −0.3 for t in [0, 2π). Give the answers in radians, rounded to four decimal places.
  steps:
  - do: 'Say what is asked: find every angle in one full turn whose left-right position on the unit circle is −0.3.'
    because: Cosine is the x-coordinate of the point on the unit circle.
  - do: Set the calculator to radian mode.
    because: The interval [0, 2π) is measured in radians. In degree mode the same key would show about 107.4576, a number of degrees that does not belong in [0, 2π).
  - do: Press cos^{−1}(−0.3). The screen shows 1.8754889..., so t ≈ 1.8755.
    because: 'The cos^{−1} key gives the principal value, the one angle in [0, π]. To round to four places, look at the fifth digit, 8: it is 5 or more, so the fourth digit, 4, goes up to 5.'
  - do: 'Find where the other answer lives: cosine is negative to the left of the y-axis, in quadrants II and III. The calculator''s answer is in quadrant II, so the hidden one is in quadrant III.'
    because: The inverse cosine answers only in [0, π], which covers quadrant II but never quadrant III.
  - do: 'Reflect across the x-axis: the quadrant III point is the mirror image of the quadrant II point, so t = 2π − 1.8754889... ≈ 6.2831853 − 1.8754890 = 4.4076963, and t ≈ 4.4077.'
    because: Reflecting across the x-axis keeps the left-right position and turns an angle t into 2π − t, the same way [[π|4]] and [[7π|4]] = 2π − [[π|4]] are mirror images.
  a: |-
    t ≈ 1.8755
    t ≈ 4.4077
    (both rounded to four decimal places)
  check: 'Put each answer back into the calculator in radian mode: cos(1.8755) ≈ −0.3000 and cos(4.4077) ≈ −0.3000. A second way to reach the quadrant III answer: its reference angle is cos^{−1}(0.3) ≈ 1.2661, and π + 1.2661 ≈ 3.1416 + 1.2661 = 4.4077, the same number.'
  visual:
    kind: graph
    params:
      fn: cos
      xr:
      - 0
      - 6.2832
      yr:
      - -1.5
      - 1.5
      compare:
        fn: line
        m: 0
        c: -0.3
      points:
      - - 1.8755
        - -0.3
        - "1.8755"
      - - 4.4077
        - -0.3
        - "4.4077"
    caption: The dashed line y = −0.3 crosses the cosine wave twice in one turn; the calculator reports only the first crossing.
  id: trigonometry/inverse-trigonometric-functions/example/the-calculator-s-one-answer-and-the-one-it-hides-cos-t-0-3
```

## Traps

```quarry-traps
- Reading sin^{−1} x as 1 ÷ sin x. The −1 is a label meaning run sine backward, not a power. sin^{−1}([[1|2]]) = [[π|6]], an angle; 1 ÷ sin([[π|6]]) = 1 ÷ [[1|2]] = 2, which is csc([[π|6]]), a different thing.
- 'Giving an angle outside the range. arcsin(−[[1|2]]) is −[[π|6]], not [[11π|6]], and arccos(−[[√{3}|2]]) is [[5π|6]], not −[[π|6]] or [[7π|6]]. Before you write an answer, check it against the range: [−[[π|2]], [[π|2]]] for the inverse sine, [0, π] for the inverse cosine, (−[[π|2]], [[π|2]]) for the inverse tangent.'
- 'Assuming arcsin(sin x) = x for every x. It holds only when x already lies in [−[[π|2]], [[π|2]]]: arcsin(sin([[2π|3]])) = arcsin([[√{3}|2]]) = [[π|3]], not [[2π|3]]. Work the inside first, then find the angle in the range.'
- 'Feeding the inverse sine or the inverse cosine a number outside [−1, 1]. arcsin(1.5) and arccos(−2) have no value, because no point on a circle of radius 1 is higher than 1 or farther left than −1. The inverse tangent is different: it accepts every real number.'
- 'Losing the sign of a side in a triangle problem. cos(arcsin(−[[4|5]])) is [[3|5]], not −[[3|5]]: the inverse sine''s angles lie on the right half of the circle, from straight down to straight up, where cosine is never negative. Place the angle in its quadrant before you read any ratio.'
- 'The mode pitfall. In degree mode sin^{−1}(0.5) shows 30; in radian mode it shows 0.5235987..., which is [[π|6]]. Both are right, in different units. Set the mode before you press the key: radians when the answer belongs in an interval written with π, degrees when the question uses °.'
- The one-answer pitfall. The cos^{−1} key shows one angle, the principal value, even when an equation has more. cos t = 0.8 on [0, 2π) has the calculator's t ≈ 0.6435 and also t ≈ 2π − 0.6435 ≈ 5.6397, its mirror image across the x-axis. After every calculator answer, ask which other quadrant gives the same sign.
```

## Quick checks

```quarry-quick
- q: Evaluate arcsin([[√{2}|2]]) exactly.
  a: |-
    [[π|4]]
    Why: sin([[π|4]]) = [[√{2}|2]], and [[π|4]] lies in [−[[π|2]], [[π|2]]].
  id: trigonometry/inverse-trigonometric-functions/quick/evaluate-arcsin-2-2-exactly
- q: Evaluate arccos(−[[√{2}|2]]) exactly.
  a: |-
    [[3π|4]]
    Why: the reference angle is [[π|4]], a negative input sends the inverse cosine into quadrant II, and π − [[π|4]] = [[3π|4]]; cos([[3π|4]]) = −[[√{2}|2]].
  id: trigonometry/inverse-trigonometric-functions/quick/evaluate-arccos-2-2-exactly
- q: Evaluate arctan(−[[√{3}|3]]) exactly.
  a: |-
    −[[π|6]]
    Why: tan([[π|6]]) = [[√{3}|3]], and a negative input gives a negative angle in (−[[π|2]], [[π|2]]); tan(−[[π|6]]) = −[[√{3}|3]].
  id: trigonometry/inverse-trigonometric-functions/quick/evaluate-arctan-3-3-exactly
- q: 'Give the value of each, if it has one: sin(arcsin(0.8)) and sin(arcsin(1.8)).'
  a: |-
    sin(arcsin(0.8)) = 0.8
    sin(arcsin(1.8)) has no value
    Why: 0.8 is in [−1, 1], so the inverse sine finds an angle and the sine undoes it; no angle has a sine of 1.8.
  id: trigonometry/inverse-trigonometric-functions/quick/give-the-value-of-each-if
- q: Evaluate sin(arctan([[5|12]])) exactly.
  a: |-
    [[5|13]]
    Why: the angle is in quadrant I with opposite 5 and adjacent 12, so the hypotenuse is √{25 + 144} = √{169} = 13, and sine is opposite over hypotenuse.
  id: trigonometry/inverse-trigonometric-functions/quick/evaluate-sin-arctan-5-12-exactly
- q: Evaluate cos(arcsin(−[[12|13]])) exactly.
  a: |-
    [[5|13]]
    Why: the angle is in quadrant IV with opposite −12 and hypotenuse 13, so the adjacent side is √{169 − 144} = √{25} = 5, positive because it points right.
  id: trigonometry/inverse-trigonometric-functions/quick/evaluate-cos-arcsin-12-13-exactly
- q: In radian mode a calculator shows sin^{−1}(0.25) ≈ 0.2527. Find the other solution of sin t = 0.25 in [0, 2π), to four decimal places.
  a: |-
    t ≈ 2.8889
    Why: sine is positive in quadrants I and II, and the quadrant II angle with the same reference angle is π − 0.2527 ≈ 3.1416 − 0.2527 = 2.8889.
  id: trigonometry/inverse-trigonometric-functions/quick/in-radian-mode-a-calculator-shows
```
