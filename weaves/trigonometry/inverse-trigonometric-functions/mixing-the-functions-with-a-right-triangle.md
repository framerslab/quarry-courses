---
id: afb45c4c-d6e6-5b31-9c1d-993bc23b6fd3
slug: mixing-the-functions-with-a-right-triangle
title: Mixing the functions with a right triangle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Mixing the functions with a right triangle

## In plain words

Picture a ladder 5 feet long leaning on a wall, its top 3 feet up. How far is its foot from the wall? You never need to measure the angle at the floor. Ladder, wall and floor make a right triangle, and the Pythagorean theorem gives the floor side: 4 feet. The expression cos(arcsin([[3|5]])) is the same question written in symbols. The inside, arcsin([[3|5]]), is an angle with no special name, but it describes its triangle: the side opposite it is 3 (the wall) and the slanted side is 5 (the ladder). The outside, cos, asks for a different ratio of that same triangle: floor over ladder, [[4|5]]. One more thing: a negative input moves the triangle into another quadrant, where one of its legs counts as negative.

## Picture

```quarry-visual
kind: triangle
params:
  hi:
  - opp
  - hyp
  labels:
    opp: "3"
    adj: '?'
    hyp: "5"
caption: The inside, arcsin([[3|5]]), gives opposite 3 and hypotenuse 5; the Pythagorean theorem fills in the ? as 4, and the outside, cos, reads adjacent over hypotenuse, [[4|5]].
```

![A right triangle with the angle θ, its opposite side 3, its adjacent side ? and its hypotenuse 5, with the opposite side and hypotenuse highlighted.](./assets/diagrams/mixing-the-functions-with-a-right-triangle-picture-1.svg)

## Why it works

An angle fixes the shape of its right triangle: right triangles with the same angle are copies at different sizes, so their side ratios agree. Saying sin θ = [[3|5]] fixes the shape (3, 4, 5, or 6, 8, 10, with the same ratios), and the range of the inverse sine, together with the sign of [[3|5]], fixes the quadrant. Every other trig value of θ is a ratio of sides of that shape, so it is already decided. The triangle lets you read it without finding θ, which matters: arcsin([[3|5]]) is not a special angle, and in degrees it is about 36.87°, with no neat exact form.

## The rule

For an expression such as cos(arcsin a): let θ = arcsin a, the principal value; draw θ in the quadrant that its range and the sign of a allow; label two sides from a, with a minus sign on a leg that points left or down; find the third side from adj² + opp² = hyp²; then read sin θ = [[opp|hyp]], cos θ = [[adj|hyp]] or tan θ = [[opp|adj]]. When θ lands on an axis (a = 0, or a = 1 or −1 for arcsin and arccos) there is no triangle: read the value from the point on the unit circle, for example cos(arcsin 1) = cos [[π|2]] = 0. For a letter: cos(arcsin x) = √{1 − x²}, for −1 ≤ x ≤ 1.

## How to do it

1. Say it in words and name the inside angle: cos(arcsin([[3|5]])) is the cosine of θ, where θ = arcsin([[3|5]]), so sin θ = [[3|5]].
2. Pick θ's quadrant from the table: a positive input gives Quadrant I; a negative input gives Quadrant IV for the inverse sine and the inverse tangent, and Quadrant II for the inverse cosine. An input of 0, 1 or −1 to the inverse sine or inverse cosine, or 0 to the inverse tangent, puts the angle on an axis: read those from the unit circle.
3. Draw θ from the positive x-axis into that quadrant, and drop a line from the end of its slanted side to the x-axis. The right triangle this makes has the reference angle at the origin; giving its legs signs turns its ratios into the values for θ itself.
4. Label the two sides the input gives: a sine gives [[opp|hyp]], a cosine gives [[adj|hyp]], a tangent gives [[opp|adj]]. A leg that points left or down is negative; the hypotenuse is always positive.
5. Find the third side with adj² + opp² = hyp²: take the positive square root, then give a leg the sign of the direction it points.
6. Read the outside function as a ratio of the signed sides with SOH-CAH-TOA, then check the sign with All Silver Tea Cups.

## Table

```quarry-table
head:
- Inside function
- Its range
- The input gives
- Input > 0
- Input < 0
rows:
- - arcsin x
  - '[−[[π|2]], [[π|2]]]'
  - opposite and hypotenuse, [[opp|hyp]]
  - Quadrant I (x = 1 gives [[π|2]], on the axis)
  - 'Quadrant IV: opposite leg negative (x = −1 gives −[[π|2]], on the axis)'
- - arccos x
  - '[0, π]'
  - adjacent and hypotenuse, [[adj|hyp]]
  - Quadrant I (x = 1 gives 0, on the axis)
  - 'Quadrant II: adjacent leg negative (x = −1 gives π, on the axis)'
- - arctan x
  - (−[[π|2]], [[π|2]])
  - opposite and adjacent, [[opp|adj]]
  - Quadrant I
  - 'Quadrant IV: opposite leg negative'
```

## Worked example

```quarry-example
title: The cosine of the angle whose sine is three fifths
q: Find the exact value of cos(arcsin([[3|5]])).
steps:
- do: 'Say what it asks: the cosine of the angle whose sine is [[3|5]]. Name that angle θ = arcsin([[3|5]]), so sin θ = [[3|5]] and −[[π|2]] ≤ θ ≤ [[π|2]].'
  because: 'This is the definition of the inverse sine: arcsin([[3|5]]) is the one angle in [−[[π|2]], [[π|2]]] whose sine is [[3|5]], its principal value. Naming it splits one tangled question into two small ones: what does θ look like, and what is cos θ.'
- do: 'Pick the quadrant: the input [[3|5]] is positive, so θ is between 0 and [[π|2]], in Quadrant I.'
  because: The inverse sine answers only in the right half of the circle, and there the sine is positive only above the x-axis. Quadrant II also has positive sines, but arcsin never answers past [[π|2]].
- do: 'Label two sides: sin θ = [[opp|hyp]] = [[3|5]], so the opposite leg is 3 and the hypotenuse is 5.'
  because: 'SOH: sine is opposite over hypotenuse, so the input hands you those two sides directly.'
- do: 'Find the adjacent leg: adj² + 3² = 5², so adj² + 9 = 25, adj² = 16, and adj = 4. Plug back: 4² + 3² = 16 + 9 = 25 = 5².'
  because: This finds the one missing side. The Pythagorean theorem says the legs squared add to the hypotenuse squared; subtracting 9 from both sides leaves adj² alone; 4 × 4 = 16. Take the positive root because in Quadrant I the adjacent leg points right.
- do: 'Read the outside function: cos θ = [[adj|hyp]] = [[4|5]].'
  because: 'CAH: cosine is adjacent over hypotenuse.'
- do: 'Check the sign: θ is in Quadrant I, where all three functions are positive, so [[4|5]] keeps its plus sign.'
  because: 'All Silver Tea Cups: in Quadrant I, All are positive.'
a: cos(arcsin([[3|5]])) = [[4|5]]
check: 'A second way, with no triangle: every angle has sin²θ + cos²θ = 1, because the point (cos θ, sin θ) sits on the unit circle x² + y² = 1. So cos²θ = 1 − ([[3|5]])² = 1 − [[9|25]] = [[16|25]], and cos θ is [[4|5]] or −[[4|5]]. θ is in Quadrant I, where cosine is positive, so cos θ = [[4|5]], the same answer. Going back, the triangle 3, 4, 5 gives sin θ = [[3|5]], the input.'
visual:
  kind: point_r
  params:
    x: 4
    "y": 3
  caption: 'θ = arcsin([[3|5]]) drawn in Quadrant I: up 3, slanted side 5, so the across leg is 4 and cos θ = [[4|5]].'
id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/example
```

## The trap

Drawing every triangle in Quadrant I. A negative input moves the inside angle: to Quadrant IV for the inverse sine and the inverse tangent, to Quadrant II for the inverse cosine, and one leg turns negative. An input of −1 to the inverse sine or cosine puts the angle on an axis instead, where no triangle forms; read that answer from the unit circle. Skip this and you get the right size with the wrong sign: [[12|5]] instead of −[[12|5]] for tan(arccos(−[[5|13]])). Decide the quadrant before you draw anything.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Put θ = arcsin([[3|5]]) on the unit circle. It is the point in the right half at height [[3|5]] = 0.6, because sine is the height. The radius to that point is 1, so the Pythagorean theorem gives the across distance: 0.6² + ?² = 1, so ?² = 1 − 0.36 = 0.64 and ? = 0.8 = [[4|5]]. On the unit circle the across distance is the cosine, so cos(arcsin([[3|5]])) = [[4|5]].'
  visual:
    kind: unit_circle
    params:
      deg: 36.86989764584402
      coords: true
      label: θ = arcsin(3/5)
    caption: The point for arcsin([[3|5]]) sits at height 0.6, and its across distance, 0.8 = [[4|5]], is the cosine.
- label: As two machines
  text: 'Two machines stand in a row. The first, arcsin, takes the number [[3|5]] and gives back an angle θ. The second, cos, takes that angle and gives back a number. You never have to read θ in degrees: the cos machine only needs the shape of θ''s triangle, and the label on θ, ''my sine is [[3|5]]'', already fixes that shape.'
- label: With numbers you already know
  text: 'Try cos(arcsin([[√{3}|2]])). From the special angles, arcsin([[√{3}|2]]) = [[π|3]] and cos [[π|3]] = [[1|2]]. Now the triangle way: opposite √{3}, hypotenuse 2, so the adjacent leg is √{4 − 3} = √{1} = 1, and the cosine is [[1|2]]. The triangle reproduces an answer you can verify on the unit circle, which is why you can trust it when the angle has no special name.'
- label: Why it must be true, without a triangle
  text: 'Every angle obeys sin²θ + cos²θ = 1, because the point (cos θ, sin θ) sits on the unit circle. If sin θ = [[3|5]], then cos²θ = 1 − [[9|25]] = [[16|25]], so cos θ is [[4|5]] or −[[4|5]]. Only the sign is still open, and the quadrant settles it: arcsin([[3|5]]) lies in Quadrant I, where cosine is positive. The triangle is a drawing of this same calculation.'
```

## Ways to say and write it

```quarry-forms
words: Say 'cosine of arc sine of three fifths', and think 'the cosine of the angle whose sine is three fifths'.
sentence: Find the angle whose sine is [[3|5]], then take the cosine of that angle.
math:
- cos(arcsin([[3|5]]))
- cos(sin^{−1}([[3|5]]))
- cos θ, where θ = arcsin([[3|5]])
- cos θ, where sin θ = [[3|5]] and −[[π|2]] ≤ θ ≤ [[π|2]]
analogy: 'A 5-foot ladder reaches 3 feet up a wall: how far out is its foot? The Pythagorean theorem answers 4 feet, and nobody measures the angle.'
visual:
  kind: compose
  params:
    x: '[[3|5]]'
    inner: arcsin
    mid: θ, an angle
    outer: cos
    out: '[[4|5]]'
  caption: The number [[3|5]] goes into the arcsin machine and comes out as an angle; that angle goes into the cos machine and comes out as the number [[4|5]].
```

## Strategy

```quarry-strategy
title: Evaluating a trig function of an inverse trig function
steps:
- 'Write ''Let θ = (the inside)'' and say what θ is: θ = arccos(−[[5|13]]) is the angle in [0, π] whose cosine is −[[5|13]].'
- Choose the quadrant from the range of the inside function and the sign of the input.
- Draw the triangle in that quadrant and label the two sides the input gives, with the minus sign on a leg that points left or down, never on the hypotenuse.
- Find the third side with the Pythagorean theorem and give it the sign of its direction.
- Read the outside function as a ratio of the signed sides.
- 'Check: the sign agrees with All Silver Tea Cups, and the inside function of your triangle gives back the input.'
flow:
- ask: Are the two functions partners, like sin(arcsin(0.3)) or tan(arctan(7))?
  "yes": 'They undo each other, so the answer is the input: 0.3 and 7. For arcsin and arccos the input must be between −1 and 1. No triangle is needed.'
  "no": 'Go on, after one check: an inside arcsin or arccos takes only numbers from −1 to 1, so cos(arcsin 2) has no value and you stop there. Otherwise different functions need a triangle.'
- ask: Is the input 0, 1 or −1 inside arcsin or arccos, or 0 inside arctan?
  "yes": 'The inside angle lies on an axis, so no triangle exists. Find the angle on the unit circle and evaluate the outside function there: cos(arcsin(1)) = cos [[π|2]] = 0.'
  "no": 'Go on: draw a triangle.'
- ask: Is the inside function arccos?
  "yes": 'Top half of the circle: Quadrant I for a positive input, Quadrant II for a negative one, where the adjacent leg is negative.'
  "no": 'It is arcsin or arctan, right half of the circle: Quadrant I for a positive input, Quadrant IV for a negative one, where the opposite leg is negative.'
- ask: Does the input give one leg and the hypotenuse (arcsin or arccos)?
  "yes": Missing leg = √{hyp² − leg²}; then give it the sign of the direction it points.
  "no": 'It gives both legs (arctan): hyp = √{adj² + opp²}, always positive.'
```

## Common mistakes

```quarry-counter
- wrong: cos(arcsin([[3|5]])) = [[3|5]], because cosine and arcsine cancel.
  why: 'Only partners cancel: sin with arcsin, cos with arccos, tan with arctan. Here the outside is cos and the inside is arcsin, so nothing cancels. The inside angle has sine [[3|5]]; its cosine is a different side over the hypotenuse.'
  right: 'Triangle with opposite 3 and hypotenuse 5, so adjacent 4: cos(arcsin([[3|5]])) = [[4|5]].'
- wrong: tan(arccos(−[[5|13]])) = [[12|5]], read off a 5, 12, 13 triangle drawn in Quadrant I.
  why: A negative input to the inverse cosine puts the angle in Quadrant II, where the adjacent leg points left and is −5. Tangent is negative in Quadrant II.
  right: tan(arccos(−[[5|13]])) = [[12|−5]] = −[[12|5]].
- wrong: cos(arctan(−[[4|3]])) = −[[3|5]], drawing the angle in Quadrant II because tangent is negative there.
  why: Tangent is negative in Quadrants II and IV, but the inverse tangent answers only between −[[π|2]] and [[π|2]], the right half, so the angle is in Quadrant IV, where cosine is positive.
  right: 'Opposite −4, adjacent 3, hypotenuse 5: cos(arctan(−[[4|3]])) = [[3|5]].'
- wrong: cos(arcsin x) = ±√{1 − x²}, keeping both signs to be safe.
  why: A function gives one output, and the inverse sine always lands in the right half of the circle, where cosine is never negative. The minus version is wrong for every x except 1 and −1.
  right: cos(arcsin x) = √{1 − x²}.
- wrong: √{1 − x²} = 1 − x.
  why: 'A square root does not split across a minus sign. Try x = 0.6: √{1 − 0.36} = √{0.64} = 0.8, but 1 − 0.6 = 0.4.'
  right: Leave it as √{1 − x²}.
- wrong: cos(arcsin(2)) = √{1 − 4}, using the formula.
  why: 'The rule does not apply here: no angle has sine 2, because sine never leaves [−1, 1]. A triangle with opposite 2 and hypotenuse 1 would have a leg longer than its slanted side, and √{−3} has no real value, because no real number squares to −3.'
  right: cos(arcsin(2)) is undefined, because arcsin(2) does not exist. The formula holds only for −1 ≤ x ≤ 1.
```

## Tips

- Say it in words before you touch it: cos(arcsin([[3|5]])) is 'the cosine of the angle whose sine is [[3|5]]'. In written work, make your first line 'Let θ = arcsin([[3|5]]), so sin θ = [[3|5]] and θ is in Quadrant I.'
- Memory chain: inside gives two sides, Pythagoras gives the third, outside reads a ratio, the quadrant gives the sign.
- The answer is a number, never an angle: the outside function has the last word. With an inverse on the outside, as in arcsin(sin [[5π|6]]), the answer is an angle instead.
- A positive input lands in Quadrant I (an input of exactly 1 to arcsin or arccos lands on an axis), where every answer is positive. Only a negative input needs sign work.
- Sign shortcuts: cos(arcsin of anything) and cos(arctan of anything) are never negative, because those angles live in the right half; sin(arccos of anything) is never negative, because the inverse cosine lives in the top half.
- Check by going back: your finished triangle must give the original input. For cos(arcsin([[3|5]])), the triangle 3, 4, 5 gives sin θ = [[3|5]], as it should.
- You do not need to memorize Pythagorean triples: the theorem rebuilds the third side in seconds. Recognizing 3, 4, 5 and 5, 12, 13 only saves time.

## Reminders

```quarry-remind
- skill: The Pythagorean theorem
  text: 'In a right triangle, leg² + leg² = hypotenuse². Missing leg: legs ? and 3, hypotenuse 5, so ?² = 25 − 9 = 16 and ? = 4. Missing hypotenuse: legs 3 and 4, so 9 + 16 = 25 and the hypotenuse is 5.'
- skill: Getting a squared letter alone
  text: 'In a² + 9 = 25, subtract 9 from both sides: a² = 16. Then a = 4, the positive root, because a length is positive.'
- skill: Squaring a square root
  text: 'Squaring a square root gives back what is inside: (√{5})² = 5, because √{5} is the positive number whose square is 5.'
- skill: SOH-CAH-TOA
  text: 'Sine = [[opposite|hypotenuse]], cosine = [[adjacent|hypotenuse]], tangent = [[opposite|adjacent]]. With opposite 3, adjacent 4, hypotenuse 5: sin = [[3|5]], cos = [[4|5]], tan = [[3|4]].'
- skill: Special angles on the unit circle
  text: 'The point at [[π|6]] is ([[√{3}|2]], [[1|2]]), at [[π|3]] it is ([[1|2]], [[√{3}|2]]), and at −[[π|6]] it is ([[√{3}|2]], −[[1|2]]). The across coordinate is the cosine and the height is the sine: cos [[π|3]] = [[1|2]].'
- skill: Signed legs in any quadrant
  text: 'For an angle drawn from the positive x-axis, drop a line from the end of its slanted side to the x-axis. The across leg is negative if it points left, the up-down leg is negative if it points down, and the slanted side is always positive. Example: the point (−3, 4) gives legs −3 and 4 and slanted side 5, so cos θ = −[[3|5]] and sin θ = [[4|5]].'
- skill: 'Signs by quadrant: All Silver Tea Cups'
  text: 'Quadrant I: All three positive. II: only Sine. III: only Tangent. IV: only Cosine. Example: an angle in Quadrant II has a negative cosine and a negative tangent.'
- skill: Where each inverse answers
  text: 'The inverse sine and the inverse tangent answer in the right half of the circle, from −[[π|2]] to [[π|2]] (the inverse tangent never reaches the ends). The inverse cosine answers in the top half, from 0 to π. Example: arccos(−[[1|2]]) = [[2π|3]], in Quadrant II.'
- skill: Interval brackets
  text: 'A square bracket includes the end, a round one leaves it out: [0, π] contains 0 and π; (−[[π|2]], [[π|2]]) contains neither end.'
- skill: Squaring a negative
  text: 'A negative times a negative is positive: (−5)² = (−5) × (−5) = 25. So a squared leg is never negative.'
- skill: Square root of a fraction
  text: 'Take the root of the top and of the bottom: √{[[16|25]]} = [[√{16}|√{25}]] = [[4|5]]. A number that is not a perfect square keeps its root: √{[[3|4]]} = [[√{3}|2]].'
- skill: Dividing fractions
  text: 'Flip the second fraction and multiply: [[12|13]] ÷ [[5|13]] = [[12|13]] × [[13|5]] = [[12|5]], because the 13s cancel.'
- skill: Tangent from sine and cosine
  text: 'tan θ = [[sin θ|cos θ]]: dividing [[opp|hyp]] by [[adj|hyp]] cancels the hypotenuse and leaves [[opp|adj]]. Example: [[3|5]] ÷ [[4|5]] = [[3|4]].'
- skill: Sine squared plus cosine squared
  text: 'The point (cos θ, sin θ) sits on the unit circle x² + y² = 1, so sin²θ + cos²θ = 1. Example, θ = [[π|6]]: ([[1|2]])² + ([[√{3}|2]])² = [[1|4]] + [[3|4]] = 1.'
- skill: Partners undo each other
  text: 'sin(arcsin x) = x and cos(arccos x) = x when −1 ≤ x ≤ 1; tan(arctan x) = x for every x. Example: cos(arccos(−0.4)) = −0.4.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: a warm-up with a special angle, done two ways'
  q: Find the exact value of cos(arcsin([[1|2]])).
  steps:
  - do: 'Say what it asks: the cosine of the angle whose sine is [[1|2]]. The answer will be a number.'
    because: The inside, arcsin([[1|2]]), is an angle; the outside, cos, turns that angle into a number.
  - do: 'Find the inside angle exactly: arcsin([[1|2]]) = [[π|6]].'
    because: '[[π|6]] lies in [−[[π|2]], [[π|2]]] and sin [[π|6]] = [[1|2]]: the point at [[π|6]] on the unit circle is ([[√{3}|2]], [[1|2]]), and sine is its height.'
  - do: 'Evaluate the outside: cos [[π|6]] = [[√{3}|2]].'
    because: Cosine is the across coordinate of that same point.
  - do: 'Now the triangle way: sin θ = [[1|2]] = [[opp|hyp]], so the opposite leg is 1 and the hypotenuse is 2, in Quadrant I.'
    because: SOH, and a positive input to the inverse sine lands in Quadrant I.
  - do: 'Find the adjacent leg: adj² + 1² = 2², so adj² = 4 − 1 = 3 and adj = √{3}. Plug back: (√{3})² + 1² = 3 + 1 = 4 = 2².'
    because: The Pythagorean theorem finds the missing leg; 3 is not a perfect square, so the root stays as √{3}; it is positive because the leg points right.
  - do: 'Read the outside: cos θ = [[adj|hyp]] = [[√{3}|2]].'
    because: CAH. It matches the unit-circle answer, which is why the triangle can be trusted when the angle has no special name.
  a: '[[√{3}|2]]'
  check: The two routes agree. Also ([[1|2]])² + ([[√{3}|2]])² = [[1|4]] + [[3|4]] = 1, as the sine and cosine of one angle must.
  visuals:
  - kind: unit_circle
    params:
      deg: 30
      coords: true
      label: θ = arcsin(1/2) = π/6
    caption: 'The point at [[π|6]] is ([[√{3}|2]], [[1|2]]): its height [[1|2]] is the sine and its across distance [[√{3}|2]] is the cosine.'
  - kind: special_triangles
    params: {}
    caption: The 30-60-90 triangle has sides 1, √{3} and 2, the same triangle the method builds for arcsin([[1|2]]).
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-1-a-warm-up-with-a-special-angle-done-two-ways
- title: 'rung 2: a new triangle, still in Quadrant I'
  q: Find the exact value of sin(arccos([[8|17]])).
  steps:
  - do: 'Say what it asks: the sine of the angle whose cosine is [[8|17]]. Name it θ = arccos([[8|17]]), so cos θ = [[8|17]] and 0 ≤ θ ≤ π.'
    because: 'Definition of the inverse cosine: the one angle in [0, π] with that cosine.'
  - do: 'Pick the quadrant: [[8|17]] > 0, so θ is between 0 and [[π|2]], in Quadrant I.'
    because: In the top half of the circle, the cosine is positive only to the right of the y-axis.
  - do: 'Label: cos θ = [[adj|hyp]] = [[8|17]], so the adjacent leg is 8 and the hypotenuse is 17.'
    because: 'CAH: cosine is adjacent over hypotenuse.'
  - do: 'Find the opposite leg: 8² + opp² = 17², so 64 + opp² = 289, opp² = 289 − 64 = 225, and opp = 15. Plug back: 64 + 225 = 289 = 17².'
    because: This finds the missing side. Subtract 64 from both sides; 15 × 15 = 225; positive because in Quadrant I the opposite leg points up.
  - do: 'Read the outside: sin θ = [[opp|hyp]] = [[15|17]].'
    because: 'SOH: sine is opposite over hypotenuse.'
  a: '[[15|17]]'
  check: 'Without the triangle: sin²θ = 1 − cos²θ = 1 − [[64|289]] = [[225|289]], so sin θ = [[15|17]] or −[[15|17]]; θ is in Quadrant I, where sine is positive, so sin θ = [[15|17]].'
  visual:
    kind: triangle
    params:
      hi:
      - adj
      - hyp
      labels:
        opp: "15"
        adj: "8"
        hyp: "17"
    caption: The input [[8|17]] gives the adjacent side 8 and the hypotenuse 17, and the theorem supplies the opposite side 15.
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-2-a-new-triangle-still-in-quadrant-i
- title: 'rung 3: a negative input to the inverse sine'
  q: Find the exact value of tan(arcsin(−[[7|25]])).
  steps:
  - do: 'Say what it asks: the tangent of the angle whose sine is −[[7|25]]. Name it θ = arcsin(−[[7|25]]), so sin θ = −[[7|25]] and −[[π|2]] ≤ θ ≤ [[π|2]].'
    because: Definition of the inverse sine.
  - do: 'Pick the quadrant: the input is negative, so θ is between −[[π|2]] and 0, in Quadrant IV.'
    because: The inverse sine answers in the right half of the circle; a negative sine there means below the x-axis. Quadrant III also has negative sines, but arcsin never answers there.
  - do: 'Label with signs: sin θ = [[opp|hyp]] = [[−7|25]], so the opposite leg is −7 and the hypotenuse is 25.'
    because: In Quadrant IV the opposite leg points down, so the minus sign belongs to it. The hypotenuse is a length and stays positive.
  - do: 'Find the adjacent leg: adj² + (−7)² = 25², so adj² + 49 = 625, adj² = 576, and adj = 24. Plug back: 576 + 49 = 625 = 25².'
    because: (−7)² = 49 because a negative times a negative is positive; 625 − 49 = 576 and 24 × 24 = 576. Positive because in Quadrant IV the adjacent leg points right.
  - do: 'Read the outside: tan θ = [[opp|adj]] = [[−7|24]] = −[[7|24]].'
    because: TOA, with the signed legs.
  a: −[[7|24]]
  check: 'Through sine and cosine: cos²θ = 1 − [[49|625]] = [[576|625]], so cos θ = [[24|25]], positive in Quadrant IV. Then tan θ = [[sin θ|cos θ]] = (−[[7|25]]) ÷ [[24|25]] = −[[7|25]] × [[25|24]] = −[[7|24]]. Sign: in Quadrant IV only cosine is positive, so the tangent must be negative.'
  visual:
    kind: unit_circle
    params:
      deg: -16.26
      coords: true
      label: θ = arcsin(−7/25)
    caption: 'A negative input sends the inverse sine below the x-axis: the point is (0.96, −0.28), which is ([[24|25]], −[[7|25]]), right and down.'
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-3-a-negative-input-to-the-inverse-sine
- title: 'rung 4: a negative input to the inverse cosine'
  q: Find the exact value of tan(arccos(−[[5|13]])).
  steps:
  - do: 'Say what it asks: the tangent of the angle whose cosine is −[[5|13]]. Name it θ = arccos(−[[5|13]]), so cos θ = −[[5|13]] and 0 ≤ θ ≤ π.'
    because: Definition of the inverse cosine.
  - do: 'Pick the quadrant: the input is negative, so θ is between [[π|2]] and π, in Quadrant II.'
    because: The inverse cosine answers in the top half of the circle; a negative cosine there means left of the y-axis. It can never be Quadrant III or IV, because arccos never answers past π or below 0.
  - do: 'Label with signs: cos θ = [[adj|hyp]] = [[−5|13]], so the adjacent leg is −5 and the hypotenuse is 13.'
    because: In Quadrant II the adjacent leg points left, so it carries the minus sign; the hypotenuse stays positive.
  - do: 'Find the opposite leg: (−5)² + opp² = 13², so 25 + opp² = 169, opp² = 144, and opp = 12. Plug back: 25 + 144 = 169 = 13².'
    because: Subtract 25 from both sides; 12 × 12 = 144. Positive because in Quadrant II the opposite leg points up.
  - do: 'Read the outside: tan θ = [[opp|adj]] = [[12|−5]] = −[[12|5]].'
    because: TOA; a positive divided by a negative is negative. Dropping the minus sign would give [[12|5]], which answers a different question, tan(arccos([[5|13]])).
  a: −[[12|5]]
  check: 'Find the sine first, then divide: sin θ = [[opp|hyp]] = [[12|13]], so tan θ = [[sin θ|cos θ]] = [[12|13]] ÷ (−[[5|13]]) = [[12|13]] × (−[[13|5]]) = −[[12|5]]. Sign: in Quadrant II only sine is positive, so the tangent is negative.'
  visual:
    kind: unit_circle
    params:
      deg: 112.62
      coords: true
      label: θ = arccos(−5/13)
    caption: The inverse cosine of a negative number lands in Quadrant II, across negative and up positive; scaled up by 13, the legs are −5 and 12 and the slanted side is 13.
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-4-a-negative-input-to-the-inverse-cosine
- title: 'rung 5: the inverse tangent, where you find the hypotenuse'
  q: Find the exact value of cos(arctan(−[[4|3]])).
  steps:
  - do: 'Say what it asks: the cosine of the angle whose tangent is −[[4|3]]. Name it θ = arctan(−[[4|3]]), so tan θ = −[[4|3]] and −[[π|2]] < θ < [[π|2]].'
    because: Definition of the inverse tangent; its range leaves out both ends.
  - do: 'Pick the quadrant: the input is negative, so θ is between −[[π|2]] and 0, in Quadrant IV.'
    because: Tangent is negative in Quadrants II and IV, but the inverse tangent answers only in the right half of the circle, so Quadrant II is not allowed.
  - do: 'Label with signs: tan θ = [[opp|adj]] = [[−4|3]], so the opposite leg is −4 and the adjacent leg is 3.'
    because: TOA. In Quadrant IV the opposite leg points down, so the minus sign goes on it, not on the adjacent leg.
  - do: 'Find the hypotenuse: hyp² = 3² + (−4)² = 9 + 16 = 25, so hyp = 5. Plug back: 9 + 16 = 25 = 5².'
    because: This time both legs are known, so add their squares. The hypotenuse is a length, so take the positive root.
  - do: 'Read the outside: cos θ = [[adj|hyp]] = [[3|5]].'
    because: 'CAH: cosine is adjacent over hypotenuse.'
  a: '[[3|5]]'
  check: 'Going back: the triangle gives tan θ = [[opp|adj]] = [[−4|3]], the input, and sin θ = −[[4|5]] with cos θ = [[3|5]] gives [[16|25]] + [[9|25]] = 1. Sign: in Quadrant IV cosine is positive; drawing the angle in Quadrant II would have given the wrong −[[3|5]].'
  visual:
    kind: point_r
    params:
      x: 3
      "y": -4
      signed: true
    caption: 'arctan(−[[4|3]]) turns clockwise from the positive x-axis into Quadrant IV: across 3, down 4, slanted side 5.'
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-5-the-inverse-tangent-where-you-find-the-hypotenuse
- title: 'rung 6: A negative inverse tangent with a root for the hypotenuse'
  q: Find the exact value of cos(arctan(−[[5|2]])), and write it with no root in the denominator. The figure shows the line y = −[[5|2]]x through the origin, with the point (2, −5) on it.
  steps:
  - do: 'Say it in words and name the inside angle: cos(arctan(−[[5|2]])) is the cosine of θ, where θ = arctan(−[[5|2]]), so tan θ = −[[5|2]].'
    because: The inverse tangent gives back an angle. Naming it θ turns the question into one about a single angle whose tangent is known and whose cosine is wanted.
  - do: 'Pick θ''s quadrant: the input −[[5|2]] is negative, and a negative input to the inverse tangent gives Quadrant IV, so −[[π|2]] < θ < 0.'
    because: The inverse tangent only returns angles strictly between −[[π|2]] and [[π|2]], which means Quadrant I or IV. Of those two, only Quadrant IV has a negative tangent. Quadrant II has negative tangents too, but its angles are outside that range. The input is not 0, so θ is not on an axis.
  - do: Draw θ from the positive x-axis, turning clockwise into Quadrant IV, with its slanted side running from the origin through (2, −5). Then draw a line from (2, −5) straight up to the x-axis, meeting it at (2, 0).
    because: The point (2, −5) is 2 right of the origin and 5 down, and [[−5|2]] = −[[5|2]] = tan θ, so this half of the line y = −[[5|2]]x is θ's terminal side. The other half, through (−2, 5) in Quadrant II, has the same tangent, but θ does not end there. The vertical line makes a right triangle with the reference angle at the origin.
  - do: 'Label the two sides the input gives. A tangent gives [[opp|adj]], so write −[[5|2]] as [[−5|2]]: opp = −5 and adj = 2.'
    because: The vertical leg, from (2, 0) to (2, −5), points down, so it carries the minus sign. The horizontal leg, from the origin to (2, 0), points right, so it is positive. Putting the minus sign on the bottom instead, [[5|−2]], would describe the point (−2, 5) in Quadrant II, which is the wrong quadrant.
  - do: 'Find the third side, the hypotenuse, with adj² + opp² = hyp²: 2² + (−5)² = 4 + 25 = 29, so hyp = √{29}.'
    because: Squaring removes the minus sign. The hypotenuse is a length, so take the positive square root. 29 is not a perfect square and has no square factor, so √{29} is already in simplest form.
  - do: 'Read the outside function with SOH-CAH-TOA: cos θ = [[adj|hyp]] = [[2|√{29}]]. Check the sign with All Silver Tea Cups: θ is in Quadrant IV, where the cosine is positive, and [[2|√{29}]] is positive.'
    because: 'CAH: the cosine is adjacent over hypotenuse, and both of those sides are positive. The minus sign from the input sits on the opposite side, which the cosine does not use. So a negative input to the inverse tangent still gives a positive cosine.'
  - do: 'Clear the root from the denominator: [[2|√{29}]] · [[√{29}|√{29}]] = [[2√{29}|29]].'
    because: '[[√{29}|√{29}]] equals 1, so multiplying by it does not change the value. Since √{29} · √{29} = 29, the bottom becomes a whole number, which is the form the question asks for.'
  a: cos(arctan(−[[5|2]])) = [[2√{29}|29]]
  check: The same triangle gives sin θ = [[opp|hyp]] = [[−5|√{29}]]. Then sin²θ + cos²θ = [[25|29]] + [[4|29]] = 1, and [[sin θ|cos θ]] = [[−5|2]] = −[[5|2]], which is the tangent we started from.
  write:
  - θ = arctan(−[[5|2]]), so tan θ = −[[5|2]]
  - 'Quadrant IV: −[[π|2]] < θ < 0'
  - opp = −5, adj = 2
  - hyp = √{2² + (−5)²} = √{29}
  - cos θ = [[adj|hyp]] = [[2|√{29}]], positive in Quadrant IV
  - '[[2|√{29}]] · [[√{29}|√{29}]] = [[2√{29}|29]]'
  - cos(arctan(−[[5|2]])) = [[2√{29}|29]]
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-6-a-square-root-in-the-answer-and-a-sign-that-surprises
  visual:
    kind: graph
    params:
      fn: line
      m: -2.5
      c: 0
      points:
      - - 2
        - -5
        - (2, −5)
      xr:
      - -6
      - 6
      yr:
      - -6
      - 6
    caption: The line y = −[[5|2]]x through the origin, running through Quadrants II and IV, with the point (2, −5) marked in Quadrant IV.
- title: 'rung 7: a letter instead of a number'
  q: Write cos(arcsin x) with no trig functions in it, for −1 ≤ x ≤ 1.
  steps:
  - do: 'Say what it asks: a formula in x for the cosine of the angle whose sine is x. Name it θ = arcsin x, so sin θ = x and −[[π|2]] ≤ θ ≤ [[π|2]].'
    because: Definition of the inverse sine. x must be between −1 and 1, because no angle has a sine outside that range.
  - do: 'Label, for an x with 0 < |x| < 1: sin θ = x = [[x|1]], so the opposite leg is x and the hypotenuse is 1.'
    because: 'SOH. Any number equals itself over 1, so a hypotenuse of 1 works for every x. Careful: here the letter x is the input, and it becomes the height of the triangle. At x = 0, 1 or −1 the triangle flattens, and the unit circle covers those inputs in the sign step.'
  - do: 'Find the adjacent leg: adj² + x² = 1², so adj² = 1 − x², and the leg''s length is √{1 − x²}. Plug back: (√{1 − x²})² + x² = 1 − x² + x² = 1.'
    because: The Pythagorean theorem; subtract x² from both sides, then take the square root. The square root of a difference does not split, so it stays √{1 − x²}.
  - do: 'Choose the sign: take the root that is not negative, √{1 − x²}; it is 0 when x is 1 or −1.'
    because: The inverse sine always answers in the right half of the circle (Quadrant I, Quadrant IV, or on an axis at 0, [[π|2]] or −[[π|2]]), where the adjacent leg points right or has length 0. For a negative x the triangle flips below the x-axis, but its adjacent leg still points right. Every input from −1 to 1, the flat cases too, matches the point (√{1 − x²}, x) on the unit circle, whose left-right coordinate is the cosine.
  - do: 'Read the outside: cos(arcsin x) = [[adj|hyp]] = [[√{1 − x²}|1]] = √{1 − x²}.'
    because: CAH; dividing by 1 changes nothing.
  a: cos(arcsin x) = √{1 − x²}, for −1 ≤ x ≤ 1
  check: 'Try special angles. x = [[1|2]]: arcsin([[1|2]]) = [[π|6]] and cos [[π|6]] = [[√{3}|2]]; the formula gives √{1 − [[1|4]]} = √{[[3|4]]} = [[√{3}|2]]. x = −[[1|2]]: arcsin(−[[1|2]]) = −[[π|6]] and cos(−[[π|6]]) = [[√{3}|2]]; the formula gives the same √{[[3|4]]} = [[√{3}|2]]. And x = [[3|5]] gives √{1 − [[9|25]]} = √{[[16|25]]} = [[4|5]], the worked example.'
  visuals:
  - kind: triangle
    params:
      hi:
      - adj
      labels:
        opp: x
        adj: √(1 − x²)
        hyp: "1"
    caption: 'arcsin x as a triangle, drawn for an x between 0 and 1: height x, slanted side 1, and the across side √{1 − x²}, which is the cosine.'
  - kind: unit_circle
    params:
      deg: 40
      coords: false
      label: (√(1 − x²), x)
    caption: Whatever x is, arcsin x lands in the right half of the circle, so the across distance √{1 − x²} is never negative.
  id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/ladder/rung-7-a-letter-instead-of-a-number
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/flash/a-ladder-13-feet-long-leans
  q: A ladder 13 feet long leans on a wall, its top 12 feet up. Find cos(arcsin([[12|13]])) without finding any angle.
  a: |-
    [[5|13]]
    θ = arcsin([[12|13]]) is the angle at the floor: the side opposite it is the wall, 12, and the hypotenuse is the ladder, 13. The Pythagorean theorem gives the floor side, √{13² − 12²} = √{169 − 144} = √{25} = 5, so cos θ = [[adj|hyp]] = [[5|13]].
    No angle is needed: two known sides already fix the triangle's shape, so they fix every ratio of its sides too.
- id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/flash/the-input-to-an-inverse-trig
  q: The input to an inverse trig function is negative. In which quadrant do you draw the angle?
  a: |-
    Inverse sine: Quadrant IV.
    Inverse tangent: Quadrant IV.
    Inverse cosine: Quadrant II.
    Why: the inverse sine and inverse tangent give only angles in the right half of the unit circle (Quadrants I and IV), the inverse cosine only angles in the top half (Quadrants I and II), and a negative input rules out Quadrant I, where every trig value is positive.
    An input of −1 to the inverse sine or inverse cosine lands on an axis instead.
- id: trigonometry/inverse-trigonometric-functions/mixing-the-functions-with-a-right-triangle/flash/find-sin-arccos-8-17-and-tan-arccos-8-17
  q: Find sin(arccos(−[[8|17]])) and tan(arccos(−[[8|17]])).
  a: |-
    sin(arccos(−[[8|17]])) = [[15|17]]
    tan(arccos(−[[8|17]])) = −[[15|8]]
    Why: a negative input puts θ = arccos(−[[8|17]]) in Quadrant II, with adjacent side −8 (it points left) and hypotenuse 17. The Pythagorean theorem gives the opposite side, √{17² − 8²} = √{289 − 64} = √{225} = 15 (it points up), so sin θ = [[opp|hyp]] = [[15|17]] and tan θ = [[opp|adj]] = [[15|−8]].
    Check: All Silver Tea Cups says only sine is positive in Quadrant II, which matches a positive sine and a negative tangent.
```
