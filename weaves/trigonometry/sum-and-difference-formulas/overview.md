---
id: "5077a99c-dd16-5427-80f2-98807000bd95"
slug: overview
title: Sum and difference formulas
version: "1.0.0"
contentType: reference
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
  lessons:
  - why-cos-a-b-is-not-cos-a-cos-b
  - the-cosine-of-a-difference-from-a-distance-on-the-circle
  - the-cosine-of-a-sum-and-the-sine-formulas
  - exact-values-of-angles-such-as-15-degrees-and-75-degrees
  - the-tangent-of-a-sum-or-a-difference
  - using-the-formulas-from-one-value-of-each-angle
  - reading-a-formula-backwards
---

# Sum and difference formulas

## The story

This unit opens with a warning you can check with numbers: a trig function does not split over a plus sign, and cos(a + b) is not the same as cos a + cos b. You then find the true rule for cos(a − b) by measuring one chord of the unit circle in two ways, and build every other formula from it: the cosine of a sum, the sine of a sum and of a difference through cofunctions, and the tangent formulas by dividing sine by cosine. Finally the formulas go to work: exact values for angles such as 15° and 75°, the sine, cosine and tangent of a sum or difference when you know only one value of each angle and its quadrant, and long expressions that fold back into a single value when you read a formula backwards.

## In picture-book words

```quarry-eli5
text: |-
  Picture a Ferris wheel whose seats sit 1 unit from the center, with your seat starting at 3 o'clock. The cosine of a turn is how far right of the center your seat ends up, and the sine is how high. Turn 45° upward and then 45° more: you reach the very top, 0 to the right. Adding the two cosines instead, about 0.7 + 0.7, says 1.4, farther out than any seat can go. So the cosine of two turns in a row is not the two cosines added, and sines do not add either.

  The true rule comes from a rope tied tight between two seats, a **chord**: a straight line joining two points of a circle. As the wheel turns, the rope keeps its length, since only the gap between the seats matters. Measure it where the seats are and again after one seat reaches 3 o'clock: the two lengths must match, and writing that down gives the **difference formula** for cos(a − b). Every other **sum formula** and difference formula grows from it. The tangent is the steepness of the spoke out to your seat, height divided by distance right, so its formulas come from dividing sine by cosine.

  Then the formulas go to work. A 75° turn has no row in the special-angle table, but it is a 45° turn and then 30° more, so a sum formula gives its **exact value**, with square roots instead of a rounded decimal. If you know only a seat's height and which quarter of the wheel it is in, its **quadrant**, you can find how far right or left it sits: a right triangle gives the distance, and the quarter picks the side. Last, reading a formula backwards packs a long expression into one turn: 83° forward and then 23° back is one 60° turn, whose sine you know.
visual:
  kind: unit_circle
  params:
    deg: 75
    coords: true
    label: your seat
  caption: 'Your seat on a wheel of radius 1 after a 45° turn and then a 30° turn, θ = 75° in all: the flat leg, x = cos θ, is how far right of the center you sit, and the upright leg, y = sin θ, is how high.'
```

## The plan

```quarry-plan
know:
- 'A trig function does not split over a plus or a minus sign: cos(a + b) ≠ cos a + cos b, sin(a + b) ≠ sin a + sin b and tan(a + b) ≠ tan a + tan b in general. To break one apart, use a sum formula or a difference formula.'
- 'The cosine of a difference and of a sum: cos(a − b) = cos a cos b + sin a sin b and cos(a + b) = cos a cos b − sin a sin b.'
- 'The sine of a sum and of a difference: sin(a + b) = sin a cos b + cos a sin b and sin(a − b) = sin a cos b − cos a sin b.'
rebuild:
- 'Why cos(a − b) = cos a cos b + sin a sin b: a rope between two seats, a chord, keeps its length as the wheel turns, so measuring it in two places must give one length, and writing that down gives the formula. Understand the idea; there is no need to memorize the algebra.'
- 'cos(a + b) from cos(a − b) in ten seconds: put −b where b goes, since a − (−b) = a + b. A turn back by b ends at the mirror image of a turn forward by b, the same distance right and the opposite height, so cos(−b) = cos b and sin(−b) = −sin b, and the plus in the middle becomes a minus.'
- 'The sine formulas from the cosine ones: the sine of an angle is the cosine of what is left of a right angle, sin θ = cos(90° − θ), and cos θ = sin(90° − θ). Write sin(a + b) = cos((90° − a) − b), use the difference formula, then put −b where b goes to get sin(a − b). Understand the steps; do not memorize them.'
- 'Splitting an angle the table lacks: find two angles from the special-angle table that add or subtract to it, such as 75° = 45° + 30° and 15° = 45° − 30°. In radians, write each angle in twelfths of π first: [[π|6]] = [[2π|12]], [[π|4]] = [[3π|12]] and [[π|3]] = [[4π|12]], so [[5π|12]] = [[π|4]] + [[π|6]].'
- 'The tangent formulas: the tangent is the sine divided by the cosine, so divide the sine formula by the cosine formula, then divide every term on the top and the bottom by cos a cos b. Understand the steps; keep the results on the cheat sheet.'
- 'The sign from the quadrant: on the wheel, the cosine (how far right) is positive on the right half, the sine (how high) is positive on the top half, and the tangent is positive where those two signs agree, in quadrants I and III. This rebuilds in seconds, so there is no chart to memorize.'
- 'The size of a missing value: draw the right triangle. If sin a = [[8|17]], the upright side is 8 and the slant side is 17, so the flat side is √{17² − 8²} = √{289 − 64} = √{225} = 15, and cos a is [[15|17]] or −[[15|17]]: the quadrant decides which.'
- 'Reading a formula backwards: note which functions come in which order and which sign sits in the middle, find the formula with that shape, and pack the four pieces into one. For example, sin 83° cos 23° − cos 83° sin 23° = sin(83° − 23°) = sin 60° = [[√{3}|2]].'
sheet:
- 'The special-angle table: the sine, cosine and tangent of 0°, 30°, 45°, 60° and 90°, the pieces every split is built from.'
- 'Exact values to check your work against: sin 15° = cos 75° = [[√{6} − √{2}|4]] ≈ 0.2588 and cos 15° = sin 75° = [[√{6} + √{2}|4]] ≈ 0.9659, the decimals rounded; tan 15° = 2 − √{3} and tan 75° = 2 + √{3}.'
- 'tan(a + b) = [[tan a + tan b|1 − tan a tan b]] and tan(a − b) = [[tan a − tan b|1 + tan a tan b]]: the top keeps the sign inside, the bottom flips it. Both need tan a and tan b to exist, and when the bottom is 0 the result is undefined. Look these up rather than memorize them.'
- 'The other value of the same angle, from sin²θ + cos²θ = 1: cos θ = ±√{1 − sin²θ} and sin θ = ±√{1 − cos²θ}, with the sign picked by the quadrant.'
devices:
- 'No splitting: **turn first, then read**. Two 45° turns put your Ferris wheel seat at the very top, 0 to the right of the center, while the split says about 0.7 + 0.7 = 1.4, farther out than the wheel reaches.'
- 'Cosine: say **cos cos, sin sin, switch sign**. The two cosines pair up, the two sines pair up, and the sign in the middle is the opposite of the sign inside. To check a sign, set b = a: cos(a − a) = cos 0 = 1, and the plus gives cos a cos a + sin a sin a = cos²a + sin²a = 1, while a minus would not.'
- 'Sine: say **sin cos, cos sin, same sign**. Each product mixes a sine with a cosine, with a written before b, and the sign in the middle matches the sign inside. To check a sign, set b = a: sin(a − a) = sin 0 = 0, and the minus gives sin a cos a − cos a sin a = 0, while a plus would not.'
```

## Refreshers

```quarry-refresh
title: The distance between two points
plain: 'Picture a city map with streets in a square grid. To get from a coffee shop to a library you walk 6 blocks east, then 8 blocks north. A pigeon flies straight there instead. Your two walks are the legs of a right triangle, and the pigeon''s path is its long slanted side, the hypotenuse. The Pythagorean theorem gives that side: √{6² + 8²} = √{100} = 10 blocks. The distance formula is the same move written with coordinates: subtract the x''s to get the across walk, subtract the y''s to get the up walk, square both, add them, and take the square root.'
steps:
- 'Problem 1: find the distance from A = (−2, 1) to B = (4, 9), that is, the length of the straight segment between them. Name the numbers first: x_{1} = −2 and y_{1} = 1 come from A, and x_{2} = 4 and y_{2} = 9 come from B, because the formula needs each number in its own slot.'
- 'Across walk: x_{2} − x_{1} = 4 − (−2) = 4 + 2 = 6, because the across leg is how much x changes, and subtracting a negative number adds it.'
- 'Up walk: y_{2} − y_{1} = 9 − 1 = 8, because the up leg is how much y changes.'
- 'Square, add, take the root: d = √{6² + 8²} = √{36 + 64} = √{100} = 10, because the distance is the hypotenuse of a right triangle with legs 6 and 8, and the Pythagorean theorem says leg² + leg² = hypotenuse². Written with letters, the rule is d = √{(x_{2} − x_{1})² + (y_{2} − y_{1})²}.'
- 'Problem 2: find the distance between the points of the unit circle at 0° and at 60°. Write the points: Q = (1, 0) first and P = ([[1|2]], [[√{3}|2]]) second, because the point of the unit circle at angle θ is (cos θ, sin θ), with cos 0° = 1, sin 0° = 0, cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].'
- 'Across walk: [[1|2]] − 1 = −[[1|2]]. Up walk: [[√{3}|2]] − 0 = [[√{3}|2]], because, as in Problem 1, we subtract the first point''s numbers from the second point''s, x from x and y from y.'
- 'Square each walk: (−[[1|2]])² = [[1|4]] and ([[√{3}|2]])² = [[3|4]], because a negative times a negative is positive, and squaring a fraction squares its top and its bottom, with (√{3})² = 3.'
- 'Add and take the root: d = √{[[1|4]] + [[3|4]]} = √{1} = 1, because [[1|4]] + [[3|4]] = [[4|4]] = 1. A straight segment like this one, joining two points of a circle, is called a chord.'
- 'Problem 3: the same steps for any point P = (cos t, sin t) and Q = (1, 0). The walks are cos t − 1 across and sin t − 0 up, so d² = (cos t − 1)² + (sin t − 0)² = cos² t − 2 cos t + 1 + sin² t, because (u − 1)² = u² − 2u + 1, here with u = cos t.'
- 'Group the two squares: cos² t + sin² t = 1, so d² = 1 − 2 cos t + 1 = 2 − 2 cos t, because the Pythagorean identity says those two squares always add to 1. Test it at t = 60°: d² = 2 − 2 · [[1|2]] = 1, so d = 1, the same as Problem 2.'
why: 'Put the two points together with the corner where the across walk meets the up walk, and you have a right triangle: the across leg is the change in x, the up leg is the change in y, and the straight segment between the points is the hypotenuse. The Pythagorean theorem, leg² + leg² = hypotenuse², does the rest. Squaring also wipes out any minus sign, so it does not matter which point you call first: (−6)² and 6² are both 36. On the unit circle the same formula fills up with cosines, and that is how this unit finds its first formula.'
tryit:
- q: Find the distance from (−1, −3) to (2, 1).
  a: "5\nAcross: 2 − (−1) = 3. Up: 1 − (−3) = 4.\nd = √{3² + 4²} = √{25} = 5."
  id: trigonometry/sum-and-difference-formulas/refresh/the-distance-between-two-points/try/find-the-distance-from-1-3
- q: Find the distance between the points of the unit circle at 90° and at 180°.
  a: |-
    √{2}, about 1.414 (rounded)
    The points are (0, 1) and (−1, 0): across −1 − 0 = −1, up 0 − 1 = −1.
    d = √{1 + 1} = √{2}, the same as from 0° to 90°, since both pairs are a quarter turn apart.
  id: trigonometry/sum-and-difference-formulas/refresh/the-distance-between-two-points/try/find-the-distance-between-the-points
- q: Use d² = 2 − 2 cos t to find the distance from (1, 0) to the point of the unit circle at 180°.
  a: "2\nd² = 2 − 2 cos 180° = 2 − 2 · (−1) = 4, so d = 2.\nThat is the diameter: (1, 0) and (−1, 0) sit at opposite ends of the circle."
  id: trigonometry/sum-and-difference-formulas/refresh/the-distance-between-two-points/try/use-d2-2-2
visual:
  kind: triangle
  params:
    hi:
    - hyp
    labels:
      opp: "8"
      adj: "6"
      hyp: "10"
  caption: The across walk 6 and the up walk 8 are the legs; the straight-line distance 10 is the long side, the hypotenuse.
counter:
- wrong: d = √{6² + 8²} = 6 + 8 = 14
  why: 'A square root does not split over a plus sign: √{36 + 64} is not √{36} + √{64}. It is the same kind of slip as cos(a + b) = cos a + cos b, which this unit warns against.'
  right: 'Add the squares first, then take one root: √{36 + 64} = √{100} = 10.'
- wrong: 'Across walk: 4 − (−2) = 2'
  why: Subtracting a negative number adds it. On a number line, going from −2 up to 4 takes 6 steps, not 2.
  right: "4 − (−2) = 4 + 2 = 6."
tips:
- 'Check the size: the distance is at least as long as the longer walk and no longer than the two walks added. For walks of 6 and 8, the answer 10 sits between 8 and 14.'
- On the unit circle no two points are more than 2 apart, because 2 is the diameter. An answer above 2 means an arithmetic slip.
- 'It does not matter which point you call first: squaring erases the sign, so (−6)² = 6² = 36.'
remind:
- skill: Subtracting a negative
  text: "4 − (−2) = 4 + 2 = 6: taking away a debt of 2 dollars leaves you 2 dollars better off."
- skill: Squaring a fraction
  text: '([[√{3}|2]])² = [[(√{3})²|2²]] = [[3|4]]: square the top and square the bottom.'
- skill: Expanding a square
  text: '(u − 1)² = (u − 1)(u − 1) = u² − 2u + 1. Test with u = 5: (5 − 1)² = 16, and 25 − 10 + 1 = 16.'
- skill: What cos² t means
  text: cos² t is (cos t)², the cosine squared. At t = 60° it is ([[1|2]])² = [[1|4]].
- skill: The Pythagorean identity
  text: 'sin² t + cos² t = 1 for every angle t. At t = 60°: [[3|4]] + [[1|4]] = 1.'
id: trigonometry/sum-and-difference-formulas/refresh/the-distance-between-two-points
```

```quarry-refresh
title: Finding the other trig values from one value and a quadrant
plain: 'Suppose a friend texts you from a large open park: ''I walked 13 meters in a straight line from the gate, I am now 5 meters east of the gate, and I am south of it.'' You can work out how far south. The 5 meters east, the unknown distance south and the 13 meter straight line make a right triangle, so the distance south is √{13² − 5²} = √{144} = 12 meters. The triangle gave the size, 12. The word south gave the direction, and on a graph south means a minus sign. Finding the other trig values works the same way: one value gives two sides of a triangle (any two lengths in that ratio will do), the Pythagorean theorem gives the third side, and the quadrant gives each sign.'
steps:
- 'The problem: cos θ = [[5|13]] and θ is in quadrant IV; find sin θ and tan θ. In plain words: we know one value and where the angle ends, and we want the other two values.'
- 'Read two sides from the value: cos θ = [[x|r]] = [[5|13]], so take x = 5 and r = 13, because cosine is x over r for a point (x, y) on the terminal side at distance r from the origin, and every point on that side gives the same ratio, so we may use the one that is 13 from the origin.'
- 'Draw the reference triangle: from the point, draw a straight line to the x-axis that meets it in a square corner. Its legs have the sizes of x and y, and its slanted side is r, because the square corner and the origin make a right triangle.'
- 'Find the third side. Call the missing leg L: 5² + L² = 13², so L² = 169 − 25 = 144 and L = √{144} = 12, because the Pythagorean theorem ties the three sides together and a length is positive. This step finds the one missing length; plug it back to be sure: 5² + 12² = 25 + 144 = 169 = 13².'
- 'Give the signs from the quadrant: quadrant IV is right of the y-axis and below the x-axis, so x is positive and y is negative, y = −12. The point is (5, −12), and r stays 13, because r is a distance, and a distance is never negative.'
- sin θ = [[y|r]] = [[−12|13]] = −[[12|13]], because sine is y over r.
- tan θ = [[y|x]] = [[−12|5]] = −[[12|5]], because tangent is y over x.
- 'Check: sin² θ + cos² θ = [[144|169]] + [[25|169]] = [[169|169]] = 1, as the Pythagorean identity demands, and only cosine came out positive, which is the quadrant IV pattern in All Students Take Calculus.'
why: 'Every trig value of θ is a ratio built from a point (x, y) on the terminal side and its distance r from the origin. One value fixes the ratio of two of those three numbers, so you may choose the two numbers themselves, as x = 5 and r = 13 for cos θ = [[5|13]]; then x² + y² = r², the Pythagorean theorem for the reference triangle, fixes the size of the third. But one triangle fits in two quadrants: cos θ = [[5|13]] is true at (5, 12) in quadrant I and at (5, −12) in quadrant IV. That is why a problem must tell you the quadrant, and why every sign comes from the quadrant, never from the triangle.'
tryit:
- q: sin θ = [[8|17]] and θ is in quadrant II. Find cos θ and tan θ.
  a: |-
    cos θ = −[[15|17]]
    tan θ = −[[8|15]]
    The third side is √{17² − 8²} = √{289 − 64} = √{225} = 15, and x is negative in quadrant II.
  id: trigonometry/sum-and-difference-formulas/refresh/finding-the-other-trig-values-from-one-value-and-a-quadrant/try/sin-8-17-and
- q: cos θ = −[[1|3]] and θ is in quadrant III. Find sin θ and tan θ.
  a: |-
    sin θ = −[[2√{2}|3]]
    tan θ = 2√{2}
    The third side is √{3² − 1²} = √{8} = 2√{2}; in quadrant III both x and y are negative, so tan θ = [[−2√{2}|−1]] = 2√{2}.
  id: trigonometry/sum-and-difference-formulas/refresh/finding-the-other-trig-values-from-one-value-and-a-quadrant/try/cos-1-3-and
visual:
  kind: point_r
  params:
    x: 5
    "y": -12
  caption: 'The point (5, −12) is 13 from the origin: the triangle gives the sizes 5, 12 and 13, and quadrant IV puts the minus sign on y.'
counter:
- wrong: sin θ = [[3|5]] with θ in quadrant II, so cos θ = [[4|5]].
  why: The triangle gives the size 4, not the sign. In quadrant II the point is left of the y-axis, so x is negative.
  right: cos θ = −[[4|5]].
- wrong: cos θ = [[5|13]], so sin θ = 1 − [[5|13]] = [[8|13]].
  why: 'The identity adds squares, not plain values. Test it: ([[8|13]])² + ([[5|13]])² = [[64|169]] + [[25|169]] = [[89|169]], which is not 1.'
  right: sin² θ = 1 − [[25|169]] = [[144|169]], so sin θ is [[12|13]] in size, and the quadrant decides its sign.
- wrong: θ is in quadrant III, so r = −13.
  why: r is the distance from the origin to the point, and a distance is never negative. Only x and y carry signs.
  right: r = 13, with x < 0 and y < 0.
tips:
- 'All Students Take Calculus: in quadrant I all are positive, in quadrant II sine, in quadrant III tangent, in quadrant IV cosine.'
- 'Check every answer two ways: sin² θ + cos² θ = 1, and tan θ = [[sin θ|cos θ]].'
- 'Watch for the whole-number triangles 3, 4, 5 and 5, 12, 13 and 8, 15, 17: they save a square root.'
remind:
- skill: Signs by position
  text: Right of the y-axis x > 0 and left of it x < 0; above the x-axis y > 0 and below it y < 0. So (5, −12), right and below, is in quadrant IV.
- skill: Simplifying a square root
  text: '√{8} = √{4 · 2} = √{4} · √{2} = 2√{2}: pull out the perfect square.'
- skill: Dividing fractions
  text: '[[−12|13]] ÷ [[5|13]] = [[−12|13]] × [[13|5]] = −[[12|5]]: flip the second fraction and multiply, and the 13s cancel.'
id: trigonometry/sum-and-difference-formulas/refresh/finding-the-other-trig-values-from-one-value-and-a-quadrant
```

```quarry-refresh
title: Cofunctions
plain: 'Lean a ladder against a wall. The ladder makes one angle with the ground and another with the wall, and because the wall meets the ground in a square corner, the two angles add up to 90°. They share the same three sides and only trade roles: the leg across from the ground angle is the leg touching the wall angle. So the sine of the ground angle, across over ladder, equals the cosine of the wall angle, touching over ladder. That trade is the cofunction idea: the sine of an angle is the cosine of its complement, the angle that brings it up to 90°. The name says so: cosine is short for complement''s sine.'
steps:
- Take a right triangle with legs 3 and 4 and hypotenuse 5. Call the acute angle at the left end of the leg 4 angle A, and the acute angle at the top of the leg 3 angle B. A + B = 90°, because the three angles of any triangle add to 180° and the square corner uses 90° of it.
- 'Standing at A: the leg across from A is 3 and the leg touching A is 4, so sin A = [[3|5]] and cos A = [[4|5]], by SOH-CAH-TOA: sine is opposite over hypotenuse, cosine is adjacent over hypotenuse.'
- 'Standing at B: the leg across from B is 4 and the leg touching B is 3, so sin B = [[4|5]] and cos B = [[3|5]], because from B''s corner the two legs trade roles.'
- 'Compare: sin A = [[3|5]] = cos B and cos A = [[4|5]] = sin B, because the leg 3 is opposite A and adjacent to B, and the leg 4 is adjacent to A and opposite B.'
- 'Write it with one letter. B = 90° − A, so sin A = cos(90° − A) and cos A = sin(90° − A). In radians 90° is [[π|2]], so for an angle t: sin([[π|2]] − t) = cos t and cos([[π|2]] − t) = sin t.'
- 'Test it on special angles with t = [[π|6]], which is 30°: [[π|2]] − [[π|6]] = [[3π|6]] − [[π|6]] = [[2π|6]] = [[π|3]], and sin [[π|3]] = [[√{3}|2]] = cos [[π|6]]. They match, because 30° and 60° add up to 90°.'
why: 'The two acute angles of a right triangle use the same three sides, but each one sees the legs the other way round: the leg across from one is the leg touching the other. So every ratio for one angle shows up again, with co in front of its name, for the other angle. The rule holds for every angle, not only acute ones. On the unit circle, the point at [[π|2]] − t is the point at t flipped across the line y = x, and that flip swaps the two coordinates, which are cos t and sin t.'
tryit:
- q: Write sin 70° as the cosine of another angle.
  a: |-
    cos 20°
    The complement of 70° is 90° − 70° = 20°.
  id: trigonometry/sum-and-difference-formulas/refresh/cofunctions/try/write-sin-70-as-the-cosine
- q: Find cos([[π|2]] − [[π|3]]) two ways.
  a: |-
    [[√{3}|2]]
    With the cofunction rule: cos([[π|2]] − [[π|3]]) = sin [[π|3]] = [[√{3}|2]].
    Directly: [[π|2]] − [[π|3]] = [[3π|6]] − [[2π|6]] = [[π|6]], and cos [[π|6]] = [[√{3}|2]].
  id: trigonometry/sum-and-difference-formulas/refresh/cofunctions/try/find-cos-2-3-two-ways
visual:
  kind: triangle
  params:
    hi:
    - opp
    labels:
      opp: "3"
      adj: "4"
      hyp: "5"
  caption: The leg 3 is across from θ and touches the other acute angle, so sin θ and the cosine of the other angle are both [[3|5]].
counter:
- wrong: sin([[π|2]] − t) = sin [[π|2]] − sin t = 1 − sin t
  why: 'Sine does not split across a minus sign. Test t = [[π|6]]: 1 − [[1|2]] = [[1|2]], but sin([[π|2]] − [[π|6]]) = sin [[π|3]] = [[√{3}|2]].'
  right: sin([[π|2]] − t) = cos t, and cos [[π|6]] = [[√{3}|2]], which matches.
- wrong: sin 70° = cos 110°, using 180° in place of 90°.
  why: Cofunctions pair angles that add up to 90°, not 180°. cos 110° is negative, about −0.342, while sin 70° is positive, about 0.940 (both rounded).
  right: sin 70° = cos 20°, since 70° + 20° = 90°.
tips:
- 'Co means complement: cosine is the complement''s sine, and cotangent is the complement''s tangent.'
- Complementary goes with the Corner, 90°; supplementary goes with the Straight line, 180°. C comes before S, as 90 comes before 180.
- 'To check a cofunction fact, try 30° and 60°: sin 30° = cos 60° = [[1|2]].'
remind:
- skill: SOH-CAH-TOA
  text: 'The three ratios of a right triangle, in the order sine, cosine, tangent: the side across from the angle over the longest side, the side beside the angle over the longest side, and the side across over the side beside. In the 3, 4, 5 triangle, the angle across from 3 has sine [[3|5]].'
- skill: Subtracting fractions with π
  text: '[[π|2]] − [[π|6]] = [[3π|6]] − [[π|6]] = [[2π|6]] = [[π|3]]: give both the same bottom, subtract the tops, then reduce.'
- skill: Degrees to radians
  text: "180° = π, so 90° = [[π|2]] and 30° = [[π|6]]."
id: trigonometry/sum-and-difference-formulas/refresh/cofunctions
```

## Vocabulary

```quarry-vocab
- term: sum formula
  plain: A sum formula gives the sine, cosine or tangent of two angles added together, a + b, from the values of each angle on its own.
  like: 'Like a combo-meal price: it is built from the two items, but it is not their two prices added.'
  example: sin(45° + 30°) = sin 45° cos 30° + cos 45° sin 30° = [[√{6}|4]] + [[√{2}|4]] = [[√{6} + √{2}|4]], the exact value of sin 75°.
  visual:
    kind: angle
    params:
      deg: 75
      hi: term
      label: "45° + 30°"
    caption: 'A 45° turn followed by 30° more ends at 75°: the sum formula reads sin 75° from the two smaller turns.'
  id: trigonometry/sum-and-difference-formulas/term/sum-formula
- term: difference formula
  plain: A difference formula gives the sine, cosine or tangent of one angle minus another, a − b, from the values of each angle on its own.
  like: 'Like turning a dial forward 45° and then back 30°: the formula tells you where the pointer ends.'
  example: cos(45° − 30°) = cos 45° cos 30° + sin 45° sin 30° = [[√{6}|4]] + [[√{2}|4]] = [[√{6} + √{2}|4]], the exact value of cos 15°.
  visual:
    kind: note
    params:
      lines:
      - cos(a − b) = cos a cos b + sin a sin b
      - sin(a − b) = sin a cos b − cos a sin b
      - tan(a − b) = [[tan a − tan b|1 + tan a tan b]]
    caption: Each difference formula is its sum formula with the middle signs switched.
  id: trigonometry/sum-and-difference-formulas/term/difference-formula
- term: cofunction
  plain: Two trig functions are cofunctions when one's value at an angle equals the other's value at the complement, the angle that brings it up to 90°. Sine and cosine are cofunctions.
  like: 'Like a ladder''s two angles, at the ground and at the wall: they share the sides and add to 90°.'
  example: 'sin 20° = cos 70°, because 20° + 70° = 90°. In radians: sin([[π|2]] − t) = cos t.'
  visual:
    kind: split
    params:
      total: 90
      first: 20
    caption: "20° and 70° fill a right angle, so sin 20° = cos 70°."
  id: trigonometry/sum-and-difference-formulas/term/cofunction
- term: exact value
  plain: An exact value is a number written so that it is perfectly right, using whole numbers, fractions, square roots or π, such as [[√{3}|2]]. A decimal like 0.866 is only a rounded copy.
  like: Like a recipe that says one third of a cup, not 0.33 cup.
  example: sin 60° = [[√{3}|2]] is exact; 0.8660 is that value rounded to four decimal places.
  visual:
    kind: special_triangles
    params: {}
    caption: 'Exact values come from these two triangles: sin 45° = [[√{2}|2]] exactly, and 0.7071 is only that value rounded.'
  id: trigonometry/sum-and-difference-formulas/term/exact-value
- term: chord
  plain: A chord (say KORD) is a straight segment whose two ends both lie on a circle. It cuts straight across, so it is shorter than the curved arc between the same two ends.
  like: Like a straight shortcut across a round park instead of the curved path along its edge.
  example: On the unit circle, the chord from the point at 0° to the point at 90° is √{2} long, about 1.414, while the arc between them is [[π|2]], about 1.571.
  visual:
    kind: circle
    params:
      deg: 90
      show:
      - arc
      labels:
        r: "1"
        s: '[[π|2]]'
        theta: "90°"
    caption: 'Join the two ends of this arc with a straight line in your mind: that line is the chord, √{2} long, a little shorter than the arc''s [[π|2]].'
  id: trigonometry/sum-and-difference-formulas/term/chord
```
