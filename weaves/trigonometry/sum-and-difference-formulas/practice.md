---
id: "73259ebc-3ee6-5fa8-95a3-1fbb01e396cb"
slug: practice
title: 'Sum and difference formulas: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Sum and difference formulas: practice

## Worked examples

```quarry-examples
- title: 'An exact value in radians: sin [[7π|12]]'
  q: Find the exact value of sin [[7π|12]].
  steps:
  - do: 'Say what is asked: the sine of [[7π|12]] as an exact number, with fractions and roots, not a decimal.'
    because: '[[7π|12]] is not a special angle, so its sine is not in the table; we need to reach it from angles that are.'
  - do: 'Write the special angles in twelfths: [[π|3]] = [[4π|12]] and [[π|4]] = [[3π|12]].'
    because: Multiplying the top and bottom of [[π|3]] by 4, and of [[π|4]] by 3, gives both the bottom 12, and fractions with π add only when they share a bottom.
  - do: 'Split the angle: [[7π|12]] = [[4π|12]] + [[3π|12]] = [[π|3]] + [[π|4]].'
    because: "4 + 3 = 7, and both pieces are special angles."
  - do: 'Choose the formula: sin(a + b) = sin a cos b + cos a sin b, with a = [[π|3]] and b = [[π|4]].'
    because: The angle is a sum, and we want a sine.
  - do: 'Fill in: sin [[π|3]] = [[√{3}|2]], cos [[π|4]] = [[√{2}|2]], cos [[π|3]] = [[1|2]], sin [[π|4]] = [[√{2}|2]].'
    because: These are the special-angle values from the special triangles.
  - do: 'Multiply: [[√{3}|2]] · [[√{2}|2]] = [[√{6}|4]] and [[1|2]] · [[√{2}|2]] = [[√{2}|4]].'
    because: Multiply top by top and bottom by bottom, and √{3} · √{2} = √{6}.
  - do: 'Add: [[√{6}|4]] + [[√{2}|4]] = [[√{6} + √{2}|4]].'
    because: The bottoms match, so add the tops. √{6} and √{2} are different roots, so they cannot be combined into one.
  a: sin [[7π|12]] = [[√{6} + √{2}|4]], about 0.9659 (rounded)
  check: 'Split a second way: [[7π|12]] = [[9π|12]] − [[2π|12]] = [[3π|4]] − [[π|6]]. Then sin [[3π|4]] cos [[π|6]] − cos [[3π|4]] sin [[π|6]] = [[√{2}|2]] · [[√{3}|2]] − (−[[√{2}|2]]) · [[1|2]] = [[√{6}|4]] + [[√{2}|4]], the same answer. As a decimal, [[7π|12]] is 105°, sin 105° ≈ 0.9659, and [[2.4495 + 1.4142|4]] ≈ 0.9659 (rounded).'
  visual:
    kind: angle
    params:
      deg: 105
      hi: term
      label: '[[π|3]] + [[π|4]]'
    caption: A turn of [[π|3]] followed by [[π|4]] more ends at [[7π|12]], which is 105°, in quadrant II, where sine is positive.
  id: trigonometry/sum-and-difference-formulas/example/an-exact-value-in-radians-sin-7-12
- title: Reading a formula backwards when the angles are sums
  q: Simplify cos(x + y) cos y + sin(x + y) sin y to a single trig function of one angle.
  steps:
  - do: 'Say what is asked: rewrite the two products as one sine or one cosine.'
    because: Simplify here means fold the four factors back into a single trig value.
  - do: 'Read the shape: a cosine times a cosine, plus a sine times a sine, with the same two angles in both products: x + y first, y second.'
    because: That is the right side of the difference formula, cos(a − b) = cos a cos b + sin a sin b.
  - do: 'Match the letters: a = x + y and b = y.'
    because: In the formula, a is the angle in the first cosine and in the first sine; b is the angle in the second cosine and in the second sine.
  - do: 'Fold it: cos(x + y) cos y + sin(x + y) sin y = cos((x + y) − y).'
    because: A plus between the products belongs to the cosine of a difference, since the cosine formulas flip the sign.
  - do: 'Tidy the angle: (x + y) − y = x.'
    because: Adding y and then taking y away leaves x.
  a: cos x
  check: 'Try numbers, x = 30° and y = 60°, so x + y = 90°: cos 90° cos 60° + sin 90° sin 60° = 0 · [[1|2]] + 1 · [[√{3}|2]] = [[√{3}|2]], and cos 30° = [[√{3}|2]]. They match.'
  visual:
    kind: note
    params:
      lines:
      - cos a cos b + sin a sin b = cos(a − b)
      - a = x + y, b = y
      - cos((x + y) − y) = cos x
    caption: Spot the pattern, name a and b, then fold the four factors into one cosine.
  id: trigonometry/sum-and-difference-formulas/example/reading-a-formula-backwards-when-the-angles-are-sums
- title: Exact value of tan 105°
  q: Find the exact value of tan 105°.
  steps:
  - do: 'Say what is asked: tan 105° as an exact number.'
    because: "105° is not a special angle, so we build it from two that are."
  - do: 'Split: 105° = 60° + 45°.'
    because: 'Both are special angles: tan 60° = √{3} and tan 45° = 1.'
  - do: 'Use the tangent sum formula: tan(60° + 45°) = [[tan 60° + tan 45°|1 − tan 60° tan 45°]] = [[√{3} + 1|1 − √{3}]].'
    because: For a sum, the top has a plus and the bottom has 1 minus the product.
  - do: 'Clear the root from the bottom: multiply the top and the bottom by 1 + √{3}.'
    because: (1 − √{3})(1 + √{3}) = 1 + √{3} − √{3} − 3 = −2, a number with no root, and multiplying the top and the bottom by the same number does not change the value.
  - do: 'Multiply out the top: (√{3} + 1)(1 + √{3}) = √{3} + 3 + 1 + √{3} = 4 + 2√{3}.'
    because: 'Multiply each term by each term: √{3} · 1 = √{3}, √{3} · √{3} = 3, 1 · 1 = 1 and 1 · √{3} = √{3}.'
  - do: 'Divide: [[4 + 2√{3}|−2]] = −2 − √{3}.'
    because: 'Divide each term of the top by −2: 4 ÷ (−2) = −2 and 2√{3} ÷ (−2) = −√{3}.'
  a: tan 105° = −2 − √{3}, about −3.732 (rounded)
  check: 'Sign: 105° is in quadrant II, where tangent is negative, and −2 − √{3} is negative. The tempting tan 60° + tan 45° = √{3} + 1 is positive, so it fails this test. Size: −2 − 1.7321 = −3.7321, and dividing sine by cosine agrees: sin 105° = sin(60° + 45°) = [[√{6} + √{2}|4]] ≈ 0.9659 and cos 105° = cos(60° + 45°) = [[√{2} − √{6}|4]] ≈ −0.2588, and 0.9659 ÷ (−0.2588) ≈ −3.732 (rounded).'
  visual:
    kind: quadrants
    params: {}
    caption: "105° sits in quadrant II, where only sine is positive, so tan 105° must come out negative."
  id: trigonometry/sum-and-difference-formulas/example/exact-value-of-tan-105
- title: The tangent of a sum from one value of each angle
  q: sin a = [[20|29]] with a in quadrant II, and cos b = [[8|17]] with b in quadrant I. Find tan(a + b), and say which quadrant a + b ends in.
  steps:
  - do: 'Say what is asked: from one value of each angle and its quadrant, find the tangent of the sum, and where the sum ends.'
    because: The tangent formula needs tan a and tan b, so those come first.
  - do: 'Angle a: the third side is √{29² − 20²} = √{841 − 400} = √{441} = 21. In quadrant II, x is negative, so cos a = −[[21|29]] and tan a = [[20|−21]] = −[[20|21]].'
    because: The Pythagorean theorem gives the size, and the quadrant gives the sign.
  - do: 'Angle b: the third side is √{17² − 8²} = √{289 − 64} = √{225} = 15. In quadrant I nothing is negative, so sin b = [[15|17]] and tan b = [[15|8]].'
    because: Same method; quadrant I has no minus signs.
  - do: 'Write the formula: tan(a + b) = [[tan a + tan b|1 − tan a tan b]].'
    because: 'This is the tangent sum formula: plus on top, minus on the bottom.'
  - do: 'Top: −[[20|21]] + [[15|8]] = −[[160|168]] + [[315|168]] = [[155|168]].'
    because: 'Give both fractions the bottom 168, which is 21 · 8, then add the tops: −160 + 315 = 155.'
  - do: 'Bottom: tan a tan b = −[[20|21]] · [[15|8]] = −[[300|168]], so 1 − (−[[300|168]]) = [[168|168]] + [[300|168]] = [[468|168]].'
    because: Multiply top by top and bottom by bottom, and subtracting a negative adds.
  - do: 'Divide: [[155|168]] ÷ [[468|168]] = [[155|468]].'
    because: Two fractions with the same bottom divide top by top. Since 155 = 5 · 31 and 468 = 2 · 2 · 3 · 3 · 13 share no factor, the fraction is finished.
  - do: 'Find the quadrant: sin(a + b) = sin a cos b + cos a sin b = [[20|29]] · [[8|17]] + (−[[21|29]]) · [[15|17]] = [[160|493]] − [[315|493]] = −[[155|493]], which is negative.'
    because: The sine of the sum is negative and its tangent is positive, so its cosine must be negative too, and a negative sine with a negative cosine happens only in quadrant III.
  a: |-
    tan(a + b) = [[155|468]]
    a + b ends in quadrant III
  check: 'Find cos(a + b) as well: cos a cos b − sin a sin b = (−[[21|29]]) · [[8|17]] − [[20|29]] · [[15|17]] = −[[168|493]] − [[300|493]] = −[[468|493]]. Then tan(a + b) = sin(a + b) ÷ cos(a + b) = (−[[155|493]]) ÷ (−[[468|493]]) = [[155|468]], the same. The pair also passes the identity: [[155²|493²]] + [[468²|493²]] = [[24025 + 219024|243049]] = [[243049|243049]] = 1.'
  visuals:
  - kind: point_r
    params:
      x: -21
      "y": 20
    caption: 'Angle a ends through (−21, 20), 29 from the origin, in quadrant II: sin a = [[20|29]] and cos a = −[[21|29]].'
  - kind: point_r
    params:
      x: 8
      "y": 15
    caption: 'Angle b ends through (8, 15), 17 from the origin, in quadrant I: cos b = [[8|17]] and sin b = [[15|17]].'
  id: trigonometry/sum-and-difference-formulas/example/the-tangent-of-a-sum-from-one-value-of-each-angle
- title: A chord's length, found two ways
  q: P and Q are points of the unit circle at angles a and b. sin a = [[20|29]] with a in quadrant I, and cos b = −[[7|25]] with b in quadrant II. Find the length of the chord PQ.
  steps:
  - do: 'Say what is asked: the straight-line distance between two points of the unit circle.'
    because: A chord is the straight segment joining two points of a circle.
  - do: 'Angle a: the third side is √{29² − 20²} = √{841 − 400} = √{441} = 21, and quadrant I has no minus signs, so cos a = [[21|29]].'
    because: Triangle for the size, quadrant for the sign.
  - do: 'Angle b: the third side is √{25² − 7²} = √{625 − 49} = √{576} = 24, and in quadrant II y is positive, so sin b = [[24|25]].'
    because: Same method; in quadrant II only x is negative.
  - do: 'Use the chord rule: PQ² = 2 − 2 cos(a − b).'
    because: Turning the whole circle back by b moves Q to (1, 0) and P to the point at angle a − b without changing the distance between them, and the refresher on distance showed that from the point at angle t to (1, 0) the distance squared is 2 − 2 cos t.
  - do: cos(a − b) = cos a cos b + sin a sin b = [[21|29]] · (−[[7|25]]) + [[20|29]] · [[24|25]] = −[[147|725]] + [[480|725]] = [[333|725]].
    because: The cosine of a difference has a plus in the middle; 21 · 7 = 147, 20 · 24 = 480 and 29 · 25 = 725.
  - do: PQ² = 2 − 2 · [[333|725]] = [[1450|725]] − [[666|725]] = [[784|725]].
    because: Writing 2 as [[1450|725]] gives both numbers the same bottom, and 1450 − 666 = 784.
  - do: PQ = √{[[784|725]]} = [[√{784}|√{725}]] = [[28|√{725}]].
    because: The square root of a fraction is the root of the top over the root of the bottom, √{784} = 28 since 28 · 28 = 784, and a length is positive, so we keep the positive root.
  - do: 'If you prefer no root in the bottom: 725 = 25 · 29, so √{725} = 5√{29}, and [[28|5√{29}]] · [[√{29}|√{29}]] = [[28√{29}|145]].'
    because: √{29} · √{29} = 29 and 5 · 29 = 145; multiplying the top and the bottom by the same number keeps the value.
  a: PQ = [[28|√{725}]], the same number as [[28√{29}|145]], about 1.040 (rounded)
  check: 'Use the distance formula on the points themselves: P = (cos a, sin a) = ([[21|29]], [[20|29]]) and Q = (cos b, sin b) = (−[[7|25]], [[24|25]]). Across: −[[7|25]] − [[21|29]] = −[[203|725]] − [[525|725]] = −[[728|725]]. Up: [[24|25]] − [[20|29]] = [[696|725]] − [[500|725]] = [[196|725]]. PQ² = [[728²|725²]] + [[196²|725²]] = [[529984 + 38416|525625]] = [[568400|525625]], and since 568400 = 784 · 725 and 525625 = 725 · 725, that is [[784|725]], the same. It also makes sense in size: cos(a − b) = [[333|725]] is a little less than cos 60° = [[1|2]], so the gap is a little over 60°, and a 60° gap gives a chord of exactly 1.'
  visuals:
  - kind: point_r
    params:
      x: 21
      "y": 20
    caption: Angle a ends on the ray through (21, 20), which is 29 from the origin; on the unit circle that ray meets P = ([[21|29]], [[20|29]]).
  - kind: point_r
    params:
      x: -7
      "y": 24
    caption: Angle b ends on the ray through (−7, 24), which is 25 from the origin; on the unit circle that ray meets Q = (−[[7|25]], [[24|25]]).
  id: trigonometry/sum-and-difference-formulas/example/a-chord-s-length-found-two-ways
```

## Traps

```quarry-traps
- Splitting a trig function over a plus sign. sin(30° + 60°) is sin 90° = 1, but sin 30° + sin 60° = [[1 + √{3}|2]] ≈ 1.366 (rounded). No trig function splits like that; use the sum formula.
- 'Getting the cosine sign backwards. The cosine formulas flip the sign: cos(a + b) has a minus in the middle and cos(a − b) has a plus. Test with a = b: cos 0 = 1 needs cos² a + sin² a, which has the plus.'
- Swapping the order in the sine difference formula. sin(a − b) = sin a cos b − cos a sin b, with the sin a term first. Writing cos a sin b − sin a cos b gives sin(b − a), the negative of the right answer.
- Forgetting the quadrant when you find a missing value. From sin a = [[3|5]] the third side is 4, but if a is in quadrant II then cos a = −[[4|5]]. Settle every sign from the quadrant before you put anything into a formula.
- 'Mixing up the tangent signs. tan(a + b) has 1 − tan a tan b on the bottom and tan(a − b) has 1 + tan a tan b: the top keeps the sign between the angles and the bottom takes the opposite one. When the bottom is 0 the tangent does not exist, as for tan(45° + 45°) = tan 90°.'
- 'Adding fractions with π by adding tops and bottoms. [[π|3]] + [[π|4]] is not [[2π|7]]. Give both a bottom of 12 first: [[4π|12]] + [[3π|12]] = [[7π|12]].'
- 'Rounding too early. Keep √{2}, √{3} and fractions until the last line, and use decimals only to check. Rounded pieces drift: for sin 75°, 0.71 · 0.87 + 0.71 · 0.5 = 0.9727, while the exact [[√{6} + √{2}|4]] is about 0.9659.'
```

## Quick checks

```quarry-quick
- q: Is cos(30° + 60°) equal to cos 30° + cos 60°?
  a: |-
    No.
    cos 90° = 0, but cos 30° + cos 60° = [[√{3} + 1|2]] ≈ 1.366 (rounded), so cosine does not split over a plus sign.
  id: trigonometry/sum-and-difference-formulas/quick/is-cos-30-60-equal-to
- q: 'Which sign fills the blank: cos(a − b) = cos a cos b ___ sin a sin b?'
  a: |-
    +
    Test with a = b: cos 0 = 1, and only cos² a + sin² a always equals 1.
  id: trigonometry/sum-and-difference-formulas/quick/which-sign-fills-the-blank-cos-a
- q: Use sin(a + b) = sin a cos b + cos a sin b with a = 30° and b = 60°. What do you get, and does it match sin 90°?
  a: "1, which matches sin 90° = 1.\n[[1|2]] · [[1|2]] + [[√{3}|2]] · [[√{3}|2]] = [[1|4]] + [[3|4]] = 1."
  id: trigonometry/sum-and-difference-formulas/quick/use-sin-a-b-sin
- q: Find cos 105° exactly.
  a: |-
    [[√{2} − √{6}|4]]
    cos(60° + 45°) = [[1|2]] · [[√{2}|2]] − [[√{3}|2]] · [[√{2}|2]] = [[√{2}|4]] − [[√{6}|4]]; it is negative, about −0.2588 (rounded), as a cosine in quadrant II must be.
  id: trigonometry/sum-and-difference-formulas/quick/find-cos-105-exactly
- q: tan a = [[1|2]] and tan b = [[1|3]]. Find tan(a + b).
  a: "1\nTop: [[1|2]] + [[1|3]] = [[5|6]]. Bottom: 1 − [[1|2]] · [[1|3]] = 1 − [[1|6]] = [[5|6]].\n[[5|6]] ÷ [[5|6]] = 1."
  id: trigonometry/sum-and-difference-formulas/quick/tan-a-1-2-and-tan
- q: Why can't the tangent sum formula give tan(30° + 60°)?
  a: |-
    Its bottom is 0.
    1 − tan 30° · tan 60° = 1 − [[√{3}|3]] · √{3} = 1 − [[3|3]] = 1 − 1 = 0, and tan 90° does not exist either.
  id: trigonometry/sum-and-difference-formulas/quick/why-can-t-the-tangent-sum-formula
- q: cos b = −[[8|17]] with b in quadrant III. Find sin b.
  a: |-
    −[[15|17]]
    The third side is √{17² − 8²} = √{289 − 64} = √{225} = 15, and y is negative in quadrant III.
  id: trigonometry/sum-and-difference-formulas/quick/cos-b-3-5-with-b
- q: Evaluate sin 80° cos 20° − cos 80° sin 20°.
  a: |-
    [[√{3}|2]]
    The shape is sin a cos b − cos a sin b = sin(a − b) with a = 80° and b = 20°, so it equals sin 60°.
  id: trigonometry/sum-and-difference-formulas/quick/evaluate-sin-80-cos-20
```
