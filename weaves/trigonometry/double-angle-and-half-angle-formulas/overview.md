---
id: dbeb6ede-e722-5fc1-92a8-3f4e99394eed
slug: overview
title: Double-angle and half-angle formulas
version: "1.0.0"
contentType: reference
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
  lessons:
  - the-double-angle-formulas-from-the-sum-formulas
  - the-three-forms-of-cos-2t-and-when-to-use-each
  - finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant
  - the-power-reducing-formulas
  - the-half-angle-formulas-and-the-sign-of-the-answer
  - exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees
  - equations-with-a-double-angle
---

# Double-angle and half-angle formulas

## The story

This unit starts from the sum formulas: set both angles equal and they become the double-angle formulas for sin 2t, cos 2t and tan 2t. Because sin² t + cos² t = 1, cos 2t has three forms, and you will learn to pick the one that fits what you already know. Solving those forms for sin² t and cos² t gives the power-reducing formulas, which remove squares; putting [[t|2]] in place of t and taking a square root then gives the half-angle formulas, whose sign comes from the quadrant of [[t|2]]. With these you will find exact values such as sin 22.5° and cos 105°, often written as a nested radical, and you will solve equations such as sin 2t = sin t by factoring, never by dividing.

## In picture-book words

```quarry-eli5
text: |-
  Picture a Ferris wheel of radius 1. Your seat starts level with the hub, on the right, and turns up through an angle t. Your height above the hub is sin t, and your distance to the right of it is cos t. Turn twice as far and you are not twice as high: a quarter turn reaches the top, height 1, but a half turn is back level with the hub, height 0. The **double-angle formulas** give the sine, cosine and tangent of 2t from the values at t. You build them from the sum formulas, since 2t is t + t.

  Your seat always stays 1 from the hub, so height squared plus distance squared is 1: sin² t + cos² t = 1. That fact gives cos 2t three forms, and you use the one that needs only what you know. It also rebuilds a missing value: from your height and your quadrant, the quarter of the wheel you are in, you get your distance and its sign. Solve the forms of cos 2t for the squares and you get the **power-reducing formulas**, which swap a square such as sin² t, your height squared, for cos 2t, your distance to the right after twice the turn.

  Ask where your seat was halfway through the turn, at [[t|2]]. A **half-angle formula** answers from cos t, but it ends in a square root, and a square root gives a size, never a direction. To learn which side of the hub the halfway seat was on, look at the quadrant of [[t|2]], not of t. Halving 45° is how you reach 22.5°, which your table of special angles lacks. Last, a friend rides a second wheel, beside yours but turning twice as fast, so the friend's height is sin 2t. You are equally high when sin 2t = sin t. Solve that by factoring, never by dividing by sin t, which loses the moments you are both level with the hubs.
visual:
  kind: unit_circle
  params:
    deg: 60
    coords: false
    label: seat
  caption: The upright leg is the seat's height, sin t, and the flat leg is its distance to the right, cos t; at t = 60° they are [[√{3}|2]] and [[1|2]], and their squares add to 1 because the seat stays 1 from the hub.
```

## The plan

```quarry-plan
know:
- 'sin² t + cos² t = 1, for every angle t: the fact the rest of this unit is rebuilt from.'
- 'Doubling the angle does not double the value: in general sin 2t ≠ 2 sin t and cos 2t ≠ 2 cos t. At t = 90°, sin 2t = sin 180° = 0, but 2 sin t = 2.'
- sin 2t = 2 sin t cos t, for every angle t. Know it well enough to spot 2 sin t cos t inside a problem and read it as sin 2t.
- cos 2t = cos² t − sin² t, for every angle t. Its two other forms and the power-reducing formulas all grow from this line.
- 'The signs by quadrant: sine, cosine and tangent are all positive in quadrant I; only sine is positive in quadrant II, only tangent in quadrant III, and only cosine in quadrant IV.'
- A square root gives a size, never a sign. In a half-angle formula, keep the sign the function has in the quadrant of [[t|2]], not of t.
- 'In an equation, never divide both sides by sin t or cos t, which can be 0. Move every term to one side so the other side is 0, factor, and set each factor equal to 0, by the zero-product property: if A · B = 0, then A = 0 or B = 0.'
rebuild:
- 'The other two forms of cos 2t, 2cos² t − 1 and 1 − 2 sin² t. Do not memorize them; they rebuild in ten seconds: in cos² t − sin² t, replace sin² t with 1 − cos² t to get 2cos² t − 1, or replace cos² t with 1 − sin² t to get 1 − 2 sin² t. Then use the form that needs only the value you are given.'
- 'tan 2t = [[2 tan t|1 − tan² t]]. Do not memorize it: in most problems, find sin 2t and cos 2t and divide. For the formula itself, divide the top and the bottom of [[2 sin t cos t|cos² t − sin² t]] by cos² t, using tan t = [[sin t|cos t]]. It needs tan t to exist, and it fails when tan t = 1 or tan t = −1, because then the bottom is 0.'
- 'The power-reducing formulas sin² t = [[1 − cos 2t|2]] and cos² t = [[1 + cos 2t|2]]. Do not memorize them; they rebuild in ten seconds: solve cos 2t = 1 − 2 sin² t for sin² t, and cos 2t = 2cos² t − 1 for cos² t, by getting the squared term alone on one side and dividing by 2. Dividing the first result by the second gives tan² t = [[1 − cos 2t|1 + cos 2t]].'
- 'The half-angle formulas sin [[t|2]] = ±√{[[1 − cos t|2]]} and cos [[t|2]] = ±√{[[1 + cos t|2]]}. Do not memorize them: write the power-reducing formulas with [[t|2]] in place of t, so 2 · [[t|2]] becomes t, then take the square root of both sides and keep one sign.'
- 'The quadrant of [[t|2]]. Work it out each time: halve both ends of the range t lies in. If 180° < t < 270°, then 90° < [[t|2]] < 135°, so [[t|2]] is in quadrant II, where sine is positive and cosine is negative.'
- 'sin 2t and cos 2t from one value and a quadrant. Rebuild the method: sketch the reference triangle, label the two sides the given value supplies, find the third from x² + y² = r² with r > 0, give x and y the signs of the quadrant, read sin t = [[y|r]] and cos t = [[x|r]], then use the double-angle formulas.'
- 'Exact values such as sin 22.5° and cos 105°. Rebuild the method: double the angle to reach a special angle (45° and 210°), put that angle''s cosine into the half-angle formula, and take the sign from the quadrant of the angle you started with: quadrant I for 22.5°, quadrant II for 105°.'
- 'Equations with a double angle on 0 ≤ t < 2π. Rebuild the method: replace sin 2t with 2 sin t cos t, or cos 2t with the form that matches the other terms, move every term to one side, factor, solve each factor on the circle, list every answer in the interval, and check each one in the original equation.'
sheet:
- sin 2t = 2 sin t cos t
- cos 2t = cos² t − sin² t = 2cos² t − 1 = 1 − 2 sin² t
- tan 2t = [[2 tan t|1 − tan² t]], when tan t exists and tan t ≠ 1, tan t ≠ −1
- sin² t = [[1 − cos 2t|2]]; cos² t = [[1 + cos 2t|2]]; tan² t = [[1 − cos 2t|1 + cos 2t]] when cos 2t ≠ −1
- sin [[t|2]] = ±√{[[1 − cos t|2]]}; cos [[t|2]] = ±√{[[1 + cos t|2]]}
- tan [[t|2]] = ±√{[[1 − cos t|1 + cos t]]} = [[sin t|1 + cos t]] = [[1 − cos t|sin t]], each where its bottom is not 0; the two fractions carry their own sign
- 'Which sign for ±: the sign of that function in the quadrant of [[t|2]], not of t; find that quadrant by halving both ends of the range of t'
- 'Signs by quadrant (All Students Take Calculus): I all three positive, II sine, III tangent, IV cosine'
- 'Equations: rewrite so only t appears, move every term to one side, factor, set each factor equal to 0; never divide by sin t or cos t'
- 'Check values: sin 22.5° = [[√{2 − √{2}}|2]] ≈ 0.383; cos 105° = −[[√{2 − √{3}}|2]] ≈ −0.259 (decimals rounded)'
devices:
- '"The seat never leaves the wheel" for sin² t + cos² t = 1: height squared plus distance squared is always the radius squared, 1² = 1.'
- '"Twice as far is not twice as high" for doubling the angle: a quarter turn reaches height 1, but a half turn is back at height 0, not 2.'
- '"Two, sine, cosine" for sin 2t = 2 sin t cos t: one sine and one cosine after the 2. Check at t = 45°: sin 90° = 1, and 2 · [[√{2}|2]] · [[√{2}|2]] = 2 · [[2|4]] = 1.'
- '"Cosine first, sine takes the minus" for cos 2t = cos² t − sin² t. In the power-reducing formulas the sine one has the minus too: sin² t = [[1 − cos 2t|2]], while cos² t = [[1 + cos 2t|2]]. Check at t = 0: cos 0 = 1, and cos² 0 − sin² 0 = 1 − 0 = 1.'
- '"All Students Take Calculus" for the signs by quadrant: going counterclockwise from quadrant I, All three are positive, then only Sine, then only Tangent, then only Cosine.'
- '"Sign from the half, not the whole" for half-angle answers: find the quadrant of [[t|2]] first, then choose the sign.'
- '"If it can be 0, do not divide by it" for equations: dividing sin 2t = sin t by sin t loses t = 0 and t = π, where both sides are 0.'
```

## Refreshers

```quarry-refresh
title: The sum formulas for sine and cosine
plain: 'A sum formula gives the sine or cosine of two angles put together, a + b, from the sines and cosines of the two pieces. Picture a door that swings open by angle a, then by angle b more: it ends at a + b, and the sum formula is the recipe for where its edge lands. The tempting guess, adding the two sines, is wrong. The recipe multiplies and mixes the pieces instead: sin(a + b) = sin a cos b + cos a sin b, and cos(a + b) = cos a cos b − sin a sin b. This unit sets b equal to a in these two lines, so you will use them right away.'
steps:
- 'The problem: check both formulas with a = 30° and b = 60°. You already know the right answers, because 30° + 60° = 90°, sin 90° = 1 and cos 90° = 0. If the formulas give these, they pass this check. One pair of angles cannot prove a formula, but it catches a formula remembered wrong.'
- 'Collect the four ingredients from the special angles: sin 30° = [[1|2]], cos 30° = [[√{3}|2]], sin 60° = [[√{3}|2]] and cos 60° = [[1|2]]. The formulas use only the sine and cosine of each piece, so these four numbers are all you need.'
- 'Fill in the sine recipe, sin a cos b + cos a sin b: sin(30° + 60°) = sin 30° cos 60° + cos 30° sin 60° = [[1|2]] · [[1|2]] + [[√{3}|2]] · [[√{3}|2]]. Each value goes where its name stands in the recipe.'
- 'Multiply each pair: [[1|2]] · [[1|2]] = [[1|4]] and [[√{3}|2]] · [[√{3}|2]] = [[3|4]], because tops multiply with tops, bottoms with bottoms, and √{3} · √{3} = 3.'
- 'Add: [[1|4]] + [[3|4]] = [[4|4]] = 1. This matches sin 90° = 1, so the sine formula gives the right answer.'
- 'Fill in the cosine recipe, cos a cos b − sin a sin b: cos(30° + 60°) = [[√{3}|2]] · [[1|2]] − [[1|2]] · [[√{3}|2]] = [[√{3}|4]] − [[√{3}|4]] = 0. This matches cos 90° = 0: the two products are equal, so the minus sign cancels them.'
- 'Compare with the tempting guess: sin 30° + sin 60° = [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]] ≈ 1.37 (rounded). No sine is bigger than 1, so adding the sines cannot be right.'
why: 'Why the recipe has this shape: on the unit circle, the point for angle b is (cos b, sin b), reached by walking cos b to the right and then sin b up. Turn the whole picture by angle a and that point moves to angle a + b. The walk to the right now points along angle a, so it ends at (cos b cos a, cos b sin a). The walk up now points a quarter turn past a, so it adds (−sin b sin a, sin b cos a). Together they reach (cos a cos b − sin a sin b, sin a cos b + cos a sin b), and those coordinates are cos(a + b) and sin(a + b).'
tryit:
- q: Use the sum formula to find sin 75° exactly, writing 75° = 45° + 30°.
  a: sin 75° = sin 45° cos 30° + cos 45° sin 30° = [[√{2}|2]]·[[√{3}|2]] + [[√{2}|2]]·[[1|2]] = [[√{6}|4]] + [[√{2}|4]] = [[√{6} + √{2}|4]] ≈ 0.966 (rounded).
  id: trigonometry/double-angle-and-half-angle-formulas/refresh/the-sum-formulas-for-sine-and-cosine/try/use-the-sum-formula-to-find
- q: Find cos(45° + 45°) with the sum formula and compare it with cos 90°.
  a: cos 45° cos 45° − sin 45° sin 45° = [[√{2}|2]]·[[√{2}|2]] − [[√{2}|2]]·[[√{2}|2]] = [[2|4]] − [[2|4]] = 0, which is cos 90°. Setting both angles equal like this is where the double-angle formulas come from.
  id: trigonometry/double-angle-and-half-angle-formulas/refresh/the-sum-formulas-for-sine-and-cosine/try/find-cos-45-45-with-the
visual:
  kind: note
  params:
    lines:
    - sin(a + b) = sin a cos b + cos a sin b
    - cos(a + b) = cos a cos b − sin a sin b
    - 'Sine mixes: sin with cos, and keeps the +'
    - 'Cosine matches: cos with cos, sin with sin, and flips to −'
  caption: Sine mixes the pieces and keeps the plus; cosine matches them and flips to a minus.
counter:
- wrong: sin(30° + 60°) = sin 30° + sin 60° = [[1 + √{3}|2]]
  why: That is about 1.37, and no sine is bigger than 1. The angle sits inside the sine, so the sine does not spread over the plus the way multiplication does.
  right: sin(30° + 60°) = sin 30° cos 60° + cos 30° sin 60° = [[1|4]] + [[3|4]] = 1
- wrong: cos(a + b) = cos a cos b + sin a sin b
  why: With a = b = 45° this gives [[1|2]] + [[1|2]] = 1, but cos 90° = 0. That plus sign belongs to cos(a − b).
  right: 'cos(a + b) = cos a cos b − sin a sin b: a plus inside gives a minus outside.'
tips:
- 'Sine mixes, cosine matches: sin(a + b) pairs sin with cos and keeps the plus; cos(a + b) pairs cos with cos and sin with sin, and flips to a minus.'
- 'If you half remember a formula, try it on a = 30° and b = 60°: it must give sin 90° = 1 and cos 90° = 0.'
remind:
- skill: Multiplying fractions
  text: 'Tops times tops, bottoms times bottoms: [[1|2]] · [[√{3}|2]] = [[√{3}|4]].'
- skill: Multiplying square roots
  text: 'Multiply the insides: √{2} · √{3} = √{6}. A root times itself gives the inside: √{3} · √{3} = 3.'
- skill: Special angles
  text: sin 30° = cos 60° = [[1|2]], sin 60° = cos 30° = [[√{3}|2]], sin 45° = cos 45° = [[√{2}|2]].
id: trigonometry/double-angle-and-half-angle-formulas/refresh/the-sum-formulas-for-sine-and-cosine
```

```quarry-refresh
title: Square roots of fractions
plain: 'A square root is the side of a square with a given area. A square floor tile with area [[9|16]] of a square foot has sides [[3|4]] of a foot long, because [[3|4]] · [[3|4]] = [[9|16]]. So the root of a fraction works on each floor of the fraction separately: the root of the top over the root of the bottom. When the bottom does not come out whole, as in [[1|√{2}]], you multiply top and bottom by √{2} to move the root to the top. This is called rationalizing. Like trading a ten-dollar bill for two fives, it changes the form and keeps the value. A root with a root inside, such as √{2 − √{2}}, is a nested radical: you leave it whole and tidy the bottom.'
steps:
- 'The problem: simplify √{[[2 − √{2}|4]]}. It asks for the same number written with no fraction under the outer root, the way half-angle answers are usually written.'
- 'Split the root over the fraction: √{[[2 − √{2}|4]]} = [[√{2 − √{2}}|√{4}]]. This is allowed because the root of a fraction is the root of the top over the root of the bottom.'
- 'Take the root of the bottom: √{4} = 2, because 2 · 2 = 4. You now have [[√{2 − √{2}}|2]].'
- Look at the top, √{2 − √{2}}. It is a nested radical, a root with a root inside. Leave it whole, because a root does not split over a minus sign.
- Look for a root left in the bottom. Here the bottom is 2, a whole number, so the answer is finished. If a bottom still held a root, as in [[1|√{2}]], you would multiply top and bottom by √{2} to get [[√{2}|2]]; that rationalizing keeps the value because you multiplied by [[√{2}|√{2}]], which is 1.
- 'Check with decimals, a second way: √{2} ≈ 1.4142, so the inside is (2 − 1.4142) ÷ 4 ≈ 0.1464, and its root is about 0.3827. The answer gives √{0.5858} ≈ 0.7654, and 0.7654 ÷ 2 ≈ 0.3827 (rounded). They agree.'
why: 'Why the root splits: square [[√{a}|√{b}]] and you get [[√{a} · √{a}|√{b} · √{b}]] = [[a|b]]. A square root is the number, 0 or more, whose square is the inside, so [[√{a}|√{b}]] is exactly √{[[a|b]]}. Why rationalize: multiplying top and bottom by √{b} multiplies by [[√{b}|√{b}]], which is 1, so the value cannot change. Keeping roots out of the bottom is a convention, chosen so everyone writes the same number the same way and answers can be compared at a glance: [[1|√{2}]] and [[√{2}|2]] are the same number.'
tryit:
- q: Write √{[[1|3]]} with no root in the bottom.
  a: '√{[[1|3]]} = [[1|√{3}]]. Multiply top and bottom by √{3}: [[√{3}|3]] ≈ 0.577 (rounded).'
  id: trigonometry/double-angle-and-half-angle-formulas/refresh/square-roots-of-fractions/try/write-1-3-with-no-root-in
- q: Simplify √{[[2 + √{3}|4]]} and check it with decimals.
  a: |-
    [[√{2 + √{3}}|2]]
    Check: (2 + 1.7321) ÷ 4 ≈ 0.9330, whose root is about 0.9659; and √{3.7321} ≈ 1.9319, which divided by 2 is about 0.9659 (rounded).
  id: trigonometry/double-angle-and-half-angle-formulas/refresh/square-roots-of-fractions/try/simplify-2-3-4-and-check
visual:
  kind: area
  params:
    rows:
    - '[[3|4]]'
    cols:
    - '[[3|4]]'
    cells:
    - - '[[9|16]]'
  caption: 'A square of area [[9|16]] has side [[3|4]]: the root of a fraction is the root of the top over the root of the bottom.'
counter:
- wrong: √{2 − √{2}} = √{2} − √{√{2}}
  why: 'A root does not split over a plus or minus sign. Try it with whole numbers: √{25 − 16} = √{9} = 3, but √{25} − √{16} = 5 − 4 = 1.'
  right: 'Leave √{2 − √{2}} whole. Only a product or a fraction splits: √{[[2 − √{2}|4]]} = [[√{2 − √{2}}|2]].'
- wrong: √{[[2 − √{2}|4]]} = [[√{2 − √{2}}|4]]
  why: The root covers the whole fraction, bottom included. The wrong answer is about 0.19, but the true value is about 0.38.
  right: 'Take the root of the bottom too: √{4} = 2, so the answer is [[√{2 − √{2}}|2]].'
tips:
- 'Check any root simplification with decimals: work out the inside, take its root, and compare with your answer. They must agree in every digit you keep.'
- A bottom that is a perfect square (4, 9, 16, 25) comes out whole. Any other bottom leaves a root, so rationalize.
- The split works when the top is 0 or more and the bottom is more than 0. Every fraction under a root in this unit is like that.
remind:
- skill: Subtracting from 1
  text: 'Write 1 with the same bottom first: 1 − [[√{2}|2]] = [[2|2]] − [[√{2}|2]] = [[2 − √{2}|2]].'
- skill: Dividing a fraction by 2
  text: 'Dividing by 2 doubles the bottom: [[2 − √{2}|2]] ÷ 2 = [[2 − √{2}|4]].'
id: trigonometry/double-angle-and-half-angle-formulas/refresh/square-roots-of-fractions
```

```quarry-refresh
title: Which quadrant an angle lies in
plain: 'The two axes cut the plane into four quadrants, numbered I, II, III and IV counterclockwise starting at the upper right, like a pizza cut into four slices by two straight cuts. An angle in standard position has its vertex at the center and starts on the positive x-axis; a positive angle turns counterclockwise and a negative one clockwise; its quadrant is the slice where its ending side lands. Bounds such as π < t < [[3π|2]] tell you the slice: t is more than a half turn but less than three quarters of a turn, so it ends in quadrant III. To place half the angle, halve every part: [[π|2]] < [[t|2]] < [[3π|4]], which is quadrant II. Half an angle can land in a different quadrant from the angle itself.'
steps:
- 'The problem: π < t < [[3π|2]]. Name the quadrant of t and the quadrant of [[t|2]]. A quadrant question asks where the ending side of the angle lands.'
- 'Read the bounds as turns: π is a half turn (180°), ending on the negative x-axis, and [[3π|2]] is three quarters of a turn (270°), ending on the negative y-axis. So t ends between them, in quadrant III.'
- 'Halve every part of the chain: [[π|2]] < [[t|2]] < [[3π|4]]. Dividing all three parts by the same positive number, 2, keeps the chain true and the signs pointing the same way.'
- 'Change the new bounds to degrees: [[π|2]] = 90° and [[3π|4]] = [[3 · 180°|4]] = 135°, because π is 180°. So [[t|2]] ends between 90° and 135°.'
- Angles between 90° and 180° end in quadrant II, so [[t|2]] is in quadrant II, even though t is in quadrant III.
- 'Check with one sample: t = 200° lies between 180° and 270°, and half of it, 100°, lies between 90° and 180°, in quadrant II. The same answer.'
why: 'Why halve the bounds: if t sits between two numbers, half of t sits between their halves, the way halving every price on a shelf keeps the prices in order. Dividing every part by a positive number never flips the signs. Why it matters in this unit: sine and cosine have a fixed sign in each quadrant, and the half-angle formulas come with a ± in front. The quadrant of [[t|2]], not of t, tells you which sign is true, because the value you want is the sine or cosine of [[t|2]].'
tryit:
- q: '[[3π|2]] < t < 2π. Which quadrant is t in, and which quadrant is [[t|2]] in?'
  a: |-
    t is in quadrant IV, between 270° and 360°.
    [[3π|4]] < [[t|2]] < π, between 135° and 180°, so [[t|2]] is in quadrant II.
  id: trigonometry/double-angle-and-half-angle-formulas/refresh/which-quadrant-an-angle-lies-in/try/3-2-t-2-which
- q: "90° < t < 180°. Which quadrant is [[t|2]] in, and is cos [[t|2]] positive or negative?"
  a: "45° < [[t|2]] < 90°, so [[t|2]] is in quadrant I.\ncos [[t|2]] is positive, because sine, cosine and tangent are all positive in quadrant I."
  id: trigonometry/double-angle-and-half-angle-formulas/refresh/which-quadrant-an-angle-lies-in/try/90-t-180-which
visual:
  kind: quadrants
  params: {}
  caption: 'Quadrants I to IV run counterclockwise from the upper right, with the signs of sine, cosine and tangent in each: the quadrant of [[t|2]] picks the sign in a half-angle formula.'
counter:
- wrong: t is in quadrant III, so [[t|2]] is in quadrant III too.
  why: Halving the angle halves the turn. t = 200° is in quadrant III, but [[t|2]] = 100° is in quadrant II.
  right: 'Halve the bounds and read the new quadrant: [[π|2]] < [[t|2]] < [[3π|4]], quadrant II.'
- wrong: 'Halving one end only: π < t < [[3π|2]] becomes [[π|2]] < [[t|2]] < [[3π|2]].'
  why: That range runs from 90° to 270° and covers two quadrants, so it cannot settle a sign. Every part of the chain must be divided by 2.
  right: '[[π|2]] < [[t|2]] < [[3π|4]], with both ends halved.'
tips:
- When 0 < t < 2π, the half angle [[t|2]] is between 0 and π, in the top half of the circle, so sin [[t|2]] is positive. Only the sign of cos [[t|2]] needs thought.
- If radians are hard to picture, change them to degrees with π = 180°.
remind:
- skill: Radians to degrees
  text: 'Replace π with 180°: [[3π|4]] = [[3 · 180°|4]] = 135°.'
- skill: Signs by quadrant
  text: 'All Students Take Calculus: in quadrant I all three are positive, in II only sine, in III only tangent, in IV only cosine.'
- skill: Dividing an inequality
  text: 'Dividing every part by a positive number keeps the signs: 2 < 2x < 6 becomes 1 < x < 3.'
id: trigonometry/double-angle-and-half-angle-formulas/refresh/which-quadrant-an-angle-lies-in
```

## Vocabulary

```quarry-vocab
- term: double-angle formula
  plain: A formula for the sine, cosine or tangent of twice an angle, 2t, written with the sine and cosine of t itself.
  like: 'Like a double-batch recipe: the new amounts follow a rule, not plain doubling.'
  example: sin 60° = 2 sin 30° cos 30° = 2 · [[1|2]] · [[√{3}|2]] = [[√{3}|2]]
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -2.2
      - 2.2
      compare:
        fn: sin
        A: 2
        w: 1
        phi: 0
        B: 0
    caption: 'The solid curve is sin 2t and the dashed one is 2 sin t: they are different curves, so doubling the angle does not double the sine.'
  id: trigonometry/double-angle-and-half-angle-formulas/term/double-angle-formula
- term: power-reducing formula
  plain: A formula that trades a square, sin² t or cos² t, for a cosine of the double angle 2t, with no square left.
  like: 'Like unfolding a folded map: the fold disappears and the map gets twice as wide.'
  example: sin² 30° = [[1 − cos 60°|2]] = (1 − [[1|2]]) ÷ 2 = [[1|4]], and ([[1|2]])² = [[1|4]] agrees.
  visual:
    kind: graph
    params:
      fn: cos
      A: -0.5
      w: 2
      phi: 0
      B: 0.5
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.2
      - 1.2
      marks:
      - midline
      compare:
        fn: sin
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: 'The solid curve is sin² t drawn as [[1 − cos 2t|2]]: a plain cosine wave around the midline y = [[1|2]], twice as fast as the dashed sin t, with no square in its formula.'
  id: trigonometry/double-angle-and-half-angle-formulas/term/power-reducing-formula
- term: half-angle formula
  plain: A formula for the sine, cosine or tangent of half an angle, [[t|2]], from cos t. The sine and cosine forms carry a ±, and the quadrant of [[t|2]] picks the sign.
  like: 'Like folding a paper angle in half: the crease points along [[t|2]].'
  example: sin 15° = +√{[[1 − cos 30°|2]]} = √{[[2 − √{3}|4]]} = [[√{2 − √{3}}|2]] ≈ 0.259 (rounded), with + because 15° is in quadrant I.
  visual:
    kind: unit_circle
    params:
      deg: 15
      coords: true
      label: P
    caption: 'The point at 15°, half of 30°, sits above the x-axis in quadrant I, so sin 15° takes the + root: [[√{2 − √{3}}|2]], about 0.259.'
  id: trigonometry/double-angle-and-half-angle-formulas/term/half-angle-formula
- term: nested radical
  plain: A square root with another square root inside it, such as √{2 − √{3}}. You work it from the inside out, and you never split it over a plus or minus sign.
  like: 'Like a box inside a box: you open the inner one first.'
  example: √{2 − √{3}} ≈ √{2 − 1.732} = √{0.268} ≈ 0.518 (rounded); it appears in sin 15° = [[√{2 − √{3}}|2]].
  visual:
    kind: area
    params:
      rows:
      - √{2 − √{3}}
      cols:
      - √{2 − √{3}}
      cells:
      - - "2 − √{3}"
    caption: '√{2 − √{3}} is the side of a square whose area is 2 − √{3}, about 0.268: work out the inside first, then take its root, about 0.518.'
  id: trigonometry/double-angle-and-half-angle-formulas/term/nested-radical
```
