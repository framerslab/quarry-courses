---
id: "06bde76b-ce45-525d-950f-c484a39d51a4"
slug: practice
title: 'Double-angle and half-angle formulas: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Double-angle and half-angle formulas: practice

## Worked examples

```quarry-examples
- title: Both doubles from one sine and a quadrant
  q: sin t = −[[8|17]] and t is in quadrant IV. Find sin 2t, cos 2t and tan 2t, and say which quadrant 2t ends in.
  steps:
  - do: 'Say what it asks: you know one value of t and its quadrant, and you want the sine, cosine and tangent of the doubled angle 2t.'
    because: sin 2t = 2 sin t cos t needs both sin t and cos t, and tan 2t follows from sin 2t and cos 2t, so the first job is to find cos t.
  - do: Build the reference triangle. Sine is opposite over hypotenuse, so take opposite 8 and hypotenuse 17. The third side is √{17² − 8²} = √{289 − 64} = √{225} = 15.
    because: The Pythagorean theorem gives the missing side. The triangle gives sizes only, not signs.
  - do: 'Attach the signs: cos t = [[15|17]] and sin t = −[[8|17]].'
    because: In quadrant IV, x is positive and y is negative; cosine follows x and sine follows y.
  - do: sin 2t = 2 sin t cos t = 2 · (−[[8|17]]) · [[15|17]] = −[[240|289]].
    because: 'That is the double-angle formula for sine: 2 · 8 · 15 = 240 and 17 · 17 = 289, and one negative factor makes the product negative.'
  - do: cos 2t = 1 − 2 sin² t = 1 − 2 · [[64|289]] = [[289|289]] − [[128|289]] = [[161|289]].
    because: This form fits because sin t was given. (−[[8|17]])² = [[64|289]], since a negative times a negative is positive, and 1 is written as [[289|289]] to subtract.
  - do: tan 2t = sin 2t ÷ cos 2t = −[[240|289]] ÷ [[161|289]] = −[[240|161]].
    because: Tangent is sine divided by cosine. Dividing by [[161|289]] means multiplying by [[289|161]], and the 289s cancel.
  - do: 'Find where 2t ends. Quadrant IV means 270° < t < 360°, give or take full turns, and a full turn on t is two full turns on 2t, so the choice does not change where 2t ends. Doubling 270° < t < 360° gives 540° < 2t < 720°, which is 180° to 360° after one full turn: quadrant III or IV. Since sin 2t is negative and cos 2t is positive, 2t ends in quadrant IV.'
    because: Doubling every part of the bounds keeps them true, and only quadrant IV has a negative sine with a positive cosine.
  a: |-
    sin 2t = −[[240|289]]
    cos 2t = [[161|289]]
    tan 2t = −[[240|161]]
    2t ends in quadrant IV
  check: 'Second way for cos 2t: cos² t − sin² t = [[225|289]] − [[64|289]] = [[161|289]], the same. Second way for tan 2t: tan t = −[[8|15]], and [[2 tan t|1 − tan² t]] = (−[[16|15]]) ÷ [[161|225]] = −[[240|161]], the same. The pair also lands on the unit circle: 240² + 161² = 57600 + 25921 = 83521 = 289², so sin² 2t + cos² 2t = 1.'
  visual:
    kind: point_r
    params:
      x: 15
      "y": -8
    caption: The point (15, −8) lies on the ending side of t in quadrant IV, at distance r = 17 from the origin, so sin t = −[[8|17]] and cos t = [[15|17]].
  id: trigonometry/double-angle-and-half-angle-formulas/example/both-doubles-from-one-sine-and-a-quadrant
- title: Clearing the squares with the power-reducing formulas
  q: Rewrite 2 cos² t − 6 sin² t so that no sine or cosine is squared.
  steps:
  - do: 'Say what it asks: the same expression, written so no sine or cosine carries a square. The answer will use cos 2t.'
    because: Each power-reducing formula trades a square for a cosine of the double angle.
  - do: 'Replace cos² t with [[1 + cos 2t|2]]: 2 · [[1 + cos 2t|2]] = 1 + cos 2t.'
    because: That is the power-reducing formula for cosine, and the 2 in front cancels the 2 in the bottom.
  - do: 'Replace sin² t with [[1 − cos 2t|2]]: 6 · [[1 − cos 2t|2]] = 3(1 − cos 2t) = 3 − 3 cos 2t.'
    because: That is the power-reducing formula for sine. 6 ÷ 2 = 3, and then the 3 multiplies both terms in the parentheses.
  - do: 'Subtract: (1 + cos 2t) − (3 − 3 cos 2t) = 1 + cos 2t − 3 + 3 cos 2t.'
    because: A minus sign in front of parentheses changes the sign of every term inside, so −3 cos 2t becomes +3 cos 2t.
  - do: 'Combine like terms: cos 2t + 3 cos 2t = 4 cos 2t, and 1 − 3 = −2, so the result is 4 cos 2t − 2.'
    because: Terms with cos 2t add like 1 apple plus 3 apples, and the plain numbers add separately.
  a: "2 cos² t − 6 sin² t = 4 cos 2t − 2"
  check: 'Another route: split −6 sin² t into −2 sin² t − 4 sin² t. Then 2 cos² t − 2 sin² t = 2(cos² t − sin² t) = 2 cos 2t, and −4 sin² t = −4 · [[1 − cos 2t|2]] = −2 + 2 cos 2t, so the total is 4 cos 2t − 2 again. With numbers, t = 60°: 2 · [[1|4]] − 6 · [[3|4]] = [[2|4]] − [[18|4]] = −4, and 4 cos 120° − 2 = 4 · (−[[1|2]]) − 2 = −4.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 4
      w: 2
      phi: 0
      B: -2
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -6.5
      - 2.5
      marks:
      - midline
      points:
      - - 1.0471975511965976
        - -4
        - t = [[π|3]]
    caption: "4 cos 2t − 2 is a plain cosine wave around the midline y = −2, running between −6 and 2; at t = [[π|3]], which is 60°, it is −4, as the check finds."
  id: trigonometry/double-angle-and-half-angle-formulas/example/clearing-the-squares-with-the-power-reducing-formulas
- title: Half of an angle given by its tangent
  q: tan t = [[12|5]] and π < t < [[3π|2]]. Find sin [[t|2]], cos [[t|2]] and tan [[t|2]].
  steps:
  - do: 'Say what it asks: you know tan t and a range for t, and you want the sine, cosine and tangent of the half angle [[t|2]].'
    because: The half-angle formulas need cos t, and their signs come from the quadrant of [[t|2]], so you find those two things first.
  - do: Build the reference triangle. Tangent is opposite over adjacent, so take opposite 12 and adjacent 5. The hypotenuse is √{12² + 5²} = √{144 + 25} = √{169} = 13.
    because: The Pythagorean theorem gives the third side.
  - do: 'Attach the signs: π < t < [[3π|2]] is quadrant III, so cos t = −[[5|13]] and sin t = −[[12|13]].'
    because: In quadrant III both x and y are negative. The tangent [[−12|−5]] = [[12|5]] comes out positive, which agrees with what was given.
  - do: 'Place the half angle: halving every part gives [[π|2]] < [[t|2]] < [[3π|4]], that is, between 90° and 135°, so [[t|2]] is in quadrant II. There sin [[t|2]] is positive and cos [[t|2]] is negative.'
    because: The sign comes from where [[t|2]] lands, not from where t lands, and in quadrant II only sine is positive.
  - do: 'sin [[t|2]] = +√{[[1 − cos t|2]]}. Inside: 1 − (−[[5|13]]) = [[18|13]], and [[18|13]] ÷ 2 = [[9|13]]. Root: √{[[9|13]]} = [[3|√{13}]] = [[3√{13}|13]].'
    because: Subtracting a negative adds. Dividing by 2 doubles the bottom, and [[18|26]] reduces to [[9|13]]. The root splits over the fraction, and multiplying top and bottom by √{13} clears the root from the bottom.
  - do: 'cos [[t|2]] = −√{[[1 + cos t|2]]}. Inside: 1 + (−[[5|13]]) = [[8|13]], and [[8|13]] ÷ 2 = [[4|13]]. Root: √{[[4|13]]} = [[2|√{13}]] = [[2√{13}|13]], so cos [[t|2]] = −[[2√{13}|13]].'
    because: This is the cosine half-angle formula with the minus root, chosen because cosine is negative in quadrant II.
  - do: tan [[t|2]] = [[1 − cos t|sin t]] = [[18|13]] ÷ (−[[12|13]]) = −[[18|12]] = −[[3|2]].
    because: This tangent form has no ±, because sin t carries the sign for you. The 13s cancel, and [[18|12]] reduces to [[3|2]].
  a: |-
    sin [[t|2]] = [[3√{13}|13]] ≈ 0.832 (rounded)
    cos [[t|2]] = −[[2√{13}|13]] ≈ −0.555 (rounded)
    tan [[t|2]] = −[[3|2]]
  check: 'Rebuild sin t from the two halves with the double-angle formula: 2 sin [[t|2]] cos [[t|2]] = 2 · [[3|√{13}]] · (−[[2|√{13}]]) = −[[12|13]], which is sin t. Also sin² [[t|2]] + cos² [[t|2]] = [[9|13]] + [[4|13]] = 1, and sin [[t|2]] ÷ cos [[t|2]] = [[3|√{13}]] ÷ (−[[2|√{13}]]) = −[[3|2]], which matches tan [[t|2]].'
  visual:
    kind: point_r
    params:
      x: -5
      "y": -12
    caption: The point (−5, −12) lies on the ending side of t in quadrant III, at distance r = 13, so cos t = −[[5|13]] and sin t = −[[12|13]].
  id: trigonometry/double-angle-and-half-angle-formulas/example/half-of-an-angle-given-by-its-tangent
- title: An exact value as half of a known angle
  q: Find the exact value of cos 165°.
  steps:
  - do: 'Say what it asks: find cos 165° exactly. 165° is not one of the special angles, so look for a special angle it is half of.'
    because: The half-angle formula turns a known cos t into cos [[t|2]].
  - do: Write 165° = [[330°|2]], and find cos 330° = [[√{3}|2]].
    because: "330° is in quadrant IV with reference angle 30°, and cosine is positive in quadrant IV."
  - do: 'Choose the sign: 165° is between 90° and 180°, quadrant II, where cosine is negative, so keep the − root.'
    because: The sign follows the quadrant of the half angle, 165°, not the quadrant of 330°.
  - do: 'Apply the formula: cos 165° = −√{[[1 + cos 330°|2]]} = −√{(1 + [[√{3}|2]]) ÷ 2}.'
    because: That is the cosine half-angle formula with t = 330°, so [[t|2]] = 165°.
  - do: 'Simplify the inside: 1 + [[√{3}|2]] = [[2 + √{3}|2]], and dividing by 2 gives [[2 + √{3}|4]].'
    because: Writing 1 as [[2|2]] lets the two parts share a bottom, and dividing by 2 doubles the bottom.
  - do: 'Take the root: −√{[[2 + √{3}|4]]} = −[[√{2 + √{3}}|2]].'
    because: The root of the bottom 4 is 2, and the top is a nested radical, which stays whole.
  a: cos 165° = −[[√{2 + √{3}}|2]] ≈ −0.966 (rounded)
  check: 'Second way, the sum formula with 165° = 120° + 45°: cos 120° cos 45° − sin 120° sin 45° = (−[[1|2]]) · [[√{2}|2]] − [[√{3}|2]] · [[√{2}|2]] = −[[√{2} + √{6}|4]] ≈ −[[1.414 + 2.449|4]] ≈ −0.966 (rounded). The half-angle answer gives −[[√{3.732}|2]] ≈ −[[1.932|2]] ≈ −0.966. The same number, written two ways.'
  visual:
    kind: unit_circle
    params:
      deg: 165
      coords: true
      label: P
    caption: 'The point at 165° sits left of the y-axis, so its x-coordinate, cos 165°, is negative: keep the − root.'
  id: trigonometry/double-angle-and-half-angle-formulas/example/an-exact-value-as-half-of-a-known-angle
- title: 'A double-angle equation: choose the form, then factor'
  q: Solve cos 2t + cos t + 1 = 0 for 0 ≤ t < 2π.
  steps:
  - do: 'Say what it asks: find every angle t from 0 up to, but not including, 2π that makes the left side equal 0.'
    because: That is what solving an equation on one full turn means.
  - do: Pick the form cos 2t = 2 cos² t − 1.
    because: The rest of the equation has only cos t, and this form also has only cosine, so the whole equation will be about one function.
  - do: 'Substitute and tidy: 2 cos² t − 1 + cos t + 1 = 0 becomes 2 cos² t + cos t = 0.'
    because: −1 + 1 = 0, so the plain numbers drop out.
  - do: 'Factor out cos t: cos t (2 cos t + 1) = 0.'
    because: Both terms contain cos t, so it comes out front. Dividing both sides by cos t instead would throw away every angle where cos t = 0, and two of the answers are such angles.
  - do: 'Set each factor equal to 0: cos t = 0, or 2 cos t + 1 = 0, which gives cos t = −[[1|2]].'
    because: A product is 0 only when one of its factors is 0. This step finds the two cosine values that can make the product zero; subtract 1 and divide by 2 to solve the second.
  - do: cos t = 0 at t = [[π|2]] and t = [[3π|2]].
    because: Those are the top and the bottom of the unit circle, where the x-coordinate is 0.
  - do: cos t = −[[1|2]] at t = [[2π|3]] and t = [[4π|3]].
    because: 'The reference angle with cosine [[1|2]] is [[π|3]], and cosine is negative in quadrants II and III: π − [[π|3]] = [[2π|3]] and π + [[π|3]] = [[4π|3]].'
  a: |-
    t = [[π|2]]
    t = [[2π|3]]
    t = [[4π|3]]
    t = [[3π|2]]
  check: 'Put each answer back into cos 2t + cos t + 1. t = [[π|2]]: cos π + cos [[π|2]] + 1 = −1 + 0 + 1 = 0. t = [[2π|3]]: cos [[4π|3]] + cos [[2π|3]] + 1 = −[[1|2]] − [[1|2]] + 1 = 0. t = [[4π|3]]: cos [[8π|3]] + cos [[4π|3]] + 1 = −[[1|2]] − [[1|2]] + 1 = 0, since [[8π|3]] is one full turn plus [[2π|3]]. t = [[3π|2]]: cos 3π + cos [[3π|2]] + 1 = −1 + 0 + 1 = 0. All four give 0.'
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
      - -1.3
      - 1.3
      hlines:
      - 0
      - -0.5
      points:
      - - 1.5707963267948966
        - 0
        - '[[π|2]]'
      - - 2.0943951023931953
        - -0.5
        - '[[2π|3]]'
      - - 4.1887902047863905
        - -0.5
        - '[[4π|3]]'
      - - 4.71238898038469
        - 0
        - '[[3π|2]]'
    caption: 'The curve y = cos t meets the line y = 0 at [[π|2]] and [[3π|2]], and the line y = −[[1|2]] at [[2π|3]] and [[4π|3]]: these four angles are the solutions.'
  id: trigonometry/double-angle-and-half-angle-formulas/example/a-double-angle-equation-choose-the-form-then-factor
```

## Traps

```quarry-traps
- 'Pulling the 2 out of the angle: sin 2t is not 2 sin t. With t = 30°, sin 60° = [[√{3}|2]], about 0.87, but 2 sin 30° = 1. Use sin 2t = 2 sin t cos t.'
- 'Mixing up the forms of cos 2t, for example writing 2 sin² t − 1. The sine form is 1 − 2 sin² t; try t = 0 to catch the slip: cos 0 = 1 and 1 − 2 · 0 = 1, but 2 · 0 − 1 = −1.'
- 'Dropping the signs that come from the quadrant. The reference triangle gives sizes only: in quadrant IV, sin t = −[[8|17]] and cos t = +[[15|17]]. A squared value is never negative: (−[[8|17]])² = [[64|289]].'
- 'Putting the wrong angle inside a power-reducing or half-angle formula. The cosine inside always holds twice the angle you want: sin² 3t = [[1 − cos 6t|2]], and sin 15° uses cos 30°.'
- 'Taking the half-angle sign from the quadrant of t. The sign belongs to [[t|2]]: for t = 300°, cos 300° = [[1|2]] is positive, but 150° is in quadrant II, so cos 150° = −√{[[1 + cos 300°|2]]} = −[[√{3}|2]].'
- Splitting a nested radical or taking the root of the top only. √{2 − √{3}} is not √{2} − √{√{3}}, and √{[[2 − √{3}|4]]} is [[√{2 − √{3}}|2]], not [[√{2 − √{3}}|4]].
- Dividing an equation by sin t or cos t. In sin 2t = sin t, dividing by sin t loses t = 0 and t = π; move everything to one side and factor out sin t instead.
```

## Quick checks

```quarry-quick
- q: cos t = 0.8 and t is in quadrant IV. Find sin t, then sin 2t.
  a: |-
    sin t = −0.6, because √{1 − 0.64} = √{0.36} = 0.6 and sine is negative in quadrant IV.
    sin 2t = 2 · (−0.6) · 0.8 = −0.96.
  id: trigonometry/double-angle-and-half-angle-formulas/quick/sin-t-0-6-and-t
- q: tan t = [[1|2]]. Find tan 2t.
  a: |-
    [[4|3]]
    [[2 tan t|1 − tan² t]] = 1 ÷ (1 − [[1|4]]) = 1 ÷ [[3|4]] = [[4|3]], since 2 tan t = 1 and tan² t = [[1|4]].
  id: trigonometry/double-angle-and-half-angle-formulas/quick/tan-t-1-2-find-tan
- q: You know only cos t = [[1|3]]. Which form of cos 2t needs nothing else, and what is cos 2t?
  a: "2 cos² t − 1, because it uses only cos t.\ncos 2t = 2 · [[1|9]] − 1 = [[2|9]] − [[9|9]] = −[[7|9]]."
  id: trigonometry/double-angle-and-half-angle-formulas/quick/you-know-only-cos-t
- q: Write cos² 4t with no square.
  a: '[[1 + cos 8t|2]], because the power-reducing formula doubles the angle being squared: 2·4t = 8t.'
  id: trigonometry/double-angle-and-half-angle-formulas/quick/write-cos2-4t-with-no-square
- q: 'True or false: cos 30° = [[1|2]] cos 60°.'
  a: 'False: [[1|2]] cos 60° = [[1|4]], but cos 30° = [[√{3}|2]], about 0.866; halving an angle does not halve its cosine.'
  id: trigonometry/double-angle-and-half-angle-formulas/quick/true-or-false-cos-30
- q: "270° < t < 360°. In cos [[t|2]] = ±√{[[1 + cos t|2]]}, which sign do you keep?"
  a: 'The minus sign: 135° < [[t|2]] < 180° puts [[t|2]] in quadrant II, where cosine is negative.'
  id: trigonometry/double-angle-and-half-angle-formulas/quick/270-t-360-in
- q: Simplify √{[[2 + √{2}|4]]}.
  a: '[[√{2 + √{2}}|2]], about 0.924 (rounded): the root of the bottom 4 is 2, and the nested radical on top stays whole.'
  id: trigonometry/double-angle-and-half-angle-formulas/quick/simplify-2-2-4
- q: Solve sin 2t = 2 cos t for 0 ≤ t < 2π. Which solution disappears if you divide both sides by cos t?
  a: |-
    t = [[π|2]] and t = [[3π|2]], from 2 cos t (sin t − 1) = 0.
    Dividing by cos t leaves sin t = 1, which keeps only [[π|2]]; [[3π|2]], where cos t = 0, is lost.
  id: trigonometry/double-angle-and-half-angle-formulas/quick/solve-sin-2t-2-cos
```
