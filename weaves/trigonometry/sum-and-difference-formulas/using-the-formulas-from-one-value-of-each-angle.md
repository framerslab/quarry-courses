---
id: b49c6222-32f5-5802-890d-c4e957920070
slug: using-the-formulas-from-one-value-of-each-angle
title: Using the formulas from one value of each angle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Using the formulas from one value of each angle

## In plain words

Every sine or cosine sum formula and difference formula is a recipe with four ingredients: the sine and the cosine of the first angle, and the sine and the cosine of the second. A problem often hands you only one of each pair, plus the quadrant each angle points into. That is enough to rebuild the rest. Picture a friend on a round path 17 steps from a fountain who says they are 8 steps north of it. That leaves two spots: 15 steps east of the fountain or 15 steps west. When they add that they are on the west side, you know exactly where they stand. Here the right triangle gives the size of the missing value, and the quadrant gives its sign, plus or minus.

## Picture

```quarry-visual
kind: quadrants
params: {}
caption: 'Read the sign of a missing value here: cosine is negative left of the y-axis (II and III), and sine is negative below the x-axis (III and IV).'
```

![Read the sign of a missing value here: cosine is negative left of the y-axis (II and III), and sine is negative below the x-axis (III and IV).](./assets/diagrams/using-the-formulas-from-one-value-of-each-angle-picture-1.svg)

## Why it works

Between 0° and 360°, two angles have sine [[8|17]]: one in Quadrant I and its mirror image across the y-axis in Quadrant II. Their points sit at the same height but on opposite sides of the y-axis, so their cosines are [[15|17]] and −[[15|17]]. The Pythagorean theorem, x² + y² = r², can only report the size 15, because 15² and (−15)² are both 225. The quadrant is the extra fact that picks one of the two mirror images. Once all four values are known, the sum formula and difference formula work exactly as before.

## The rule

One value and the quadrant fix the other value of the same angle: cos a = ±√{1 − sin²a} and sin b = ±√{1 − cos²b}, each sign chosen by that angle's quadrant. Then sin(a + b) = sin a cos b + cos a sin b and cos(a − b) = cos a cos b + sin a sin b.

## How to do it

1. Say in plain words what is given (one value of each angle and its quadrant) and what is asked (for example sin(a + b) and cos(a − b)).
2. Write the four-slot list sin a, cos a, sin b, cos b, and copy in the two given values.
3. Turn each given value into a right triangle: sine is [[y|r]] and cosine is [[x|r]], with any minus sign on x or y and r always positive.
4. Find the missing leg with x² + y² = r², then give it the sign its quadrant demands.
5. Write each missing value as that leg over r, so all four slots are full.
6. Substitute the four values, each in parentheses, into the sum formula or difference formula, multiply, and combine over the common bottom.
7. Check that each answer lies between −1 and 1 and that estimates of the angles give the same sign and size.

## Table

```quarry-table
head:
- Quadrant
- Where the angle points
- x and cos
- y and sin
rows:
- - I
  - between 0° and 90°
  - +
  - +
- - II
  - between 90° and 180°
  - −
  - +
- - III
  - between 180° and 270°
  - −
  - −
- - IV
  - between 270° and 360°
  - +
  - −
```

## Worked example

```quarry-example
title: sin a in Quadrant II and cos b in Quadrant IV
q: sin a = [[8|17]] with a in Quadrant II, and cos b = [[4|5]] with b in Quadrant IV. Find the exact values of sin(a + b) and cos(a − b).
steps:
- do: 'Say what the question asks. It gives one value of each angle and the quadrant each angle points into, and it wants two exact values: the sine of the angle a + b and the cosine of the angle a − b.'
  because: Naming the targets picks the formulas, sin(a + b) = sin a cos b + cos a sin b and cos(a − b) = cos a cos b + sin a sin b, and both use all four of sin a, cos a, sin b and cos b.
- do: 'Fill the four-slot list with what is given: sin a = [[8|17]], cos a = ?, sin b = ?, cos b = [[4|5]].'
  because: Two slots are empty, cos a and sin b, so those are the two values to rebuild.
- do: 'Turn sin a = [[8|17]] into a point: sine is [[y|r]], so take y = 8 and r = 17, a point 8 above the x-axis and 17 from the center.'
  because: Every point on the angle's side gives the same sine, and this choice keeps the numbers whole.
- do: 'Find the left-right leg: x² + 8² = 17², so x² = 289 − 64 = 225, and x is 15 or −15.'
  because: The legs x and y and the slanted side r form a right triangle, so the Pythagorean theorem holds. Both 15 and −15 square to 225, so the root gives the size but not the sign.
- do: 'Choose the sign: a is in Quadrant II, left of the y-axis, so x = −15. Plug back in: (−15)² + 8² = 225 + 64 = 289 = 17².'
  because: Every point left of the y-axis has a negative x. The plug-back shows the point really is 17 from the center.
- do: So cos a = [[x|r]] = [[−15|17]] = −[[15|17]].
  because: Cosine is x over r, and r is a distance, always positive.
- do: 'Do the same for b: cos b = [[4|5]] = [[x|r]], so x = 4 and r = 5. Then y² = 5² − 4² = 25 − 16 = 9, and y is 3 or −3.'
  because: The same right triangle, but now the missing leg is the up-down one.
- do: 'b is in Quadrant IV, below the x-axis, so y = −3 and sin b = [[y|r]] = −[[3|5]]. Plug back in: 4² + (−3)² = 16 + 9 = 25 = 5².'
  because: Every point below the x-axis has a negative y.
- do: 'The full list: sin a = [[8|17]], cos a = −[[15|17]], sin b = −[[3|5]], cos b = [[4|5]].'
  because: With every slot filled and signed, the formulas become copying.
- do: sin(a + b) = sin a cos b + cos a sin b = ([[8|17]])([[4|5]]) + (−[[15|17]])(−[[3|5]]).
  because: 'This is the sine sum formula: the sine of one angle times the cosine of the other, done both ways and added. Parentheses keep each sign attached to its value.'
- do: = [[32|85]] + [[45|85]] = [[77|85]].
  because: 'Tops times tops (8 · 4 = 32 and 15 · 3 = 45), bottoms times bottoms (17 · 5 = 85), and a negative times a negative is positive. The bottoms match, so add the tops: 32 + 45 = 77.'
- do: cos(a − b) = cos a cos b + sin a sin b = (−[[15|17]])([[4|5]]) + ([[8|17]])(−[[3|5]]).
  because: 'This is the cosine difference formula: cosine times cosine plus sine times sine. For a difference the middle sign is plus.'
- do: = −[[60|85]] − [[24|85]] = −[[84|85]].
  because: "15 · 4 = 60 and 8 · 3 = 24. Each product has exactly one negative factor, so each is negative. Over the shared bottom 85: −60 − 24 = −84."
- do: 'Make sure both answers are finished: 77 = 7 · 11, 84 = 2 · 2 · 3 · 7 and 85 = 5 · 17 share no factor, and both fractions lie between −1 and 1.'
  because: A fraction is finished when its top and bottom share no factor. A sine or cosine is a coordinate on the unit circle, so it is never below −1 or above 1.
a: |-
  sin(a + b) = [[77|85]]
  cos(a − b) = −[[84|85]]
check: 'Second way, by estimating the angles on a calculator in degree mode. Trying angles shows sin 28° ≈ 0.469, close to [[8|17]] ≈ 0.471, so a''s reference angle is about 28° and a ≈ 180° − 28° = 152°. Trying again shows cos 37° ≈ 0.799, close to [[4|5]] = 0.8, so b is about 37° below the positive x-axis: b ≈ −37°, the same direction as 323°. Then a + b ≈ 152° − 37° = 115°, and sin 115° ≈ 0.906, matching [[77|85]] ≈ 0.906. And a − b ≈ 152° + 37° = 189°, and cos 189° ≈ −0.988, matching −[[84|85]] ≈ −0.988. Had cos a lost its minus sign, sin(a + b) would have come out −[[13|85]] ≈ −0.153, which does not match: the estimate catches the sign slip.'
visuals:
- kind: point_r
  params:
    x: -15
    "y": 8
  caption: 'a''s point: 8 up and 15 to the left, 17 from the center, so cos a = −[[15|17]].'
- kind: point_r
  params:
    x: 4
    "y": -3
  caption: 'b''s point: 4 to the right and 3 down, 5 from the center, so sin b = −[[3|5]].'
id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/example
```

## The trap

Dropping the sign of the missing value. The square root gives only the size, as in √{225} = 15. Writing cos a = [[15|17]] for an angle in Quadrant II turns the main example's sin(a + b) = [[77|85]] into −[[13|85]]. Choose the sign from the quadrant in the same step where you take the root, before the value goes anywhere near a formula.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Put a's point on the unit circle. sin a = [[8|17]] puts the point a little under halfway up, and Quadrant II puts it in the upper left. Its left-right reach, which is cos a, lies to the left of the center, so cos a is negative. The triangle under the point supplies the size, 15 out of 17, and the picture supplies the minus.
  visual:
    kind: unit_circle
    params:
      deg: 151.93
      label: a
    caption: 'a''s point sits in the upper left: its height, sin a, is positive, and its reach, cos a, is negative.'
- label: As a story
  text: A friend walking a round path 17 steps from a fountain calls to say they are 8 steps north of it. The path passes that height at two spots, 15 steps east of the fountain and 15 steps west, since 8² + 15² = 17². When they add that they are on the west side, only one spot is left. The sine is the north clue, the quadrant is the side clue, and you need both to find your friend.
- label: As a rule of thumb
  text: Size from the triangle, sign from the quadrant. Never write a missing value until you have both halves. Left of the y-axis, in Quadrants II and III, every cosine is negative; below the x-axis, in Quadrants III and IV, every sine is negative.
- label: With algebra
  text: 'The same step without a drawing: sin²a + cos²a = 1, so cos²a = 1 − ([[8|17]])² = 1 − [[64|289]] = [[225|289]]. Two numbers have that square, [[15|17]] and −[[15|17]], so cos a = ±[[15|17]]. The equation cannot choose between them; the quadrant does. a is in Quadrant II, so cos a = −[[15|17]].'
  visual:
    kind: note
    params:
      lines:
      - sin²a + cos²a = 1
      - cos²a = 1 − [[64|289]] = [[225|289]]
      - cos a = ±[[15|17]]
      - 'Quadrant II: cos a = −[[15|17]]'
    caption: The identity gives two candidates; the quadrant keeps one.
```

## Ways to say and write it

```quarry-forms
words: 'Say it: from the sine of a and its quadrant, and the cosine of b and its quadrant, find all four values, then the sine of a plus b and the cosine of a minus b.'
sentence: When a problem gives one trigonometric value of each angle and the quadrant it points into, rebuild each missing value, its size from the Pythagorean theorem and its sign from the quadrant, then put all four values into the sum formula or difference formula.
math:
- sin a = [[8|17]] with [[π|2]] < a < π (Quadrant II), so cos a = −√{1 − sin²a} = −[[15|17]]
- cos b = [[4|5]] with [[3π|2]] < b < 2π (Quadrant IV), so sin b = −√{1 − cos²b} = −[[3|5]]
- sin(a + b) = sin a cos b + cos a sin b = [[77|85]]
- cos(a − b) = cos a cos b + sin a sin b = −[[84|85]]
analogy: 'Like finding a friend on a round path 17 steps from a fountain who says they are 8 steps north of it: two spots fit, 15 steps east or 15 steps west, and hearing that they are on the west side picks one.'
visual:
  kind: point_r
  params:
    x: -15
    "y": 8
  caption: a's point is 8 up and 17 from the center; the triangle gives the leg 15, and the upper left quadrant makes it −15.
```

## Strategy

```quarry-strategy
title: From one value of each angle to a sum or difference
steps:
- Say in plain words which value of each angle is given, which quadrant each angle is in, and which combination the question asks for.
- Draw the four-slot list sin a, cos a, sin b, cos b, and copy in the two given values with their signs.
- 'For each empty slot, read the given value as a fraction of r: a sine is [[y|r]], a cosine is [[x|r]]. Any minus sign goes on x or y, never on r.'
- Find the missing leg from x² + y² = r²; the square root gives its size.
- Give the leg its sign from the quadrant (x is negative in II and III, y is negative in III and IV), and plug back in to see x² + y² = r².
- Write the missing value as that leg over r and fill the slot.
- Pick the formula that matches the question and substitute every value inside parentheses.
- Multiply tops and bottoms, combine over the common bottom, and simplify.
- Check that the answer lies between −1 and 1, and that estimates of the angles give the same sign and about the same size.
flow:
- ask: Does the given value carry a minus sign?
  "yes": Put the minus on the leg (y for a sine, x for a cosine), keep r positive, and confirm the sign fits the quadrant.
  "no": Go on.
- ask: Is the missing value a cosine, an x?
  "yes": x² = r² − y². x is negative in Quadrants II and III, positive in I and IV.
  "no": 'It is a sine, a y: y² = r² − x². y is negative in Quadrants III and IV, positive in I and II.'
- ask: Does the question ask for a sine?
  "yes": 'sin(a + b) = sin a cos b + cos a sin b and sin(a − b) = sin a cos b − cos a sin b: the middle sign matches the question.'
  "no": 'It asks for a cosine: cos(a + b) = cos a cos b − sin a sin b and cos(a − b) = cos a cos b + sin a sin b: the middle sign is the opposite of the question''s.'
- ask: Is the answer between −1 and 1?
  "yes": Estimate the angles to confirm the sign, then stop.
  "no": A missing value or a product went wrong. Recheck the four-slot list and each multiplication.
```

## Common mistakes

```quarry-counter
- wrong: sin a = [[8|17]] with a in Quadrant II, so cos a = [[15|17]].
  why: The Pythagorean theorem gives only the length 15, because 15² and (−15)² are both 225. In Quadrant II the point is left of the y-axis, where x is negative. With the wrong sign the main example's sin(a + b) comes out −[[13|85]] instead of [[77|85]].
  right: cos a = [[−15|17]] = −[[15|17]].
- wrong: cos a = 1 − sin a = 1 − [[8|17]] = [[9|17]].
  why: 'The identity is about squares: sin²a + cos²a = 1. Testing the wrong value: ([[8|17]])² + ([[9|17]])² = [[64 + 81|289]] = [[145|289]], which is not 1.'
  right: cos²a = 1 − [[64|289]] = [[225|289]], so cos a = −[[15|17]] in Quadrant II.
- wrong: sin(a + b) = sin a + sin b = [[8|17]] + (−[[3|5]]) = −[[11|85]].
  why: 'Sine does not spread over a sum, any more than cosine does. This shortcut does not even get the sign right: the true value is positive.'
  right: sin(a + b) = sin a cos b + cos a sin b = [[77|85]].
- wrong: sin a = −[[7|25]], so y = −7 and r = −25.
  why: 'r is the distance from the center to the point, and a distance is never negative. A minus on both would cancel: [[−7|−25]] = [[7|25]], a positive sine.'
  right: y = −7 and r = 25. Then x² = 625 − 49 = 576, so x is 24 or −24, and the quadrant picks.
- wrong: cos(a − b) = cos a cos b − sin a sin b.
  why: That minus belongs to cos(a + b). With the main example's values it gives −[[60|85]] + [[24|85]] = −[[36|85]], which is the cosine of a + b, not of a − b.
  right: cos(a − b) = cos a cos b + sin a sin b = −[[84|85]].
```

## Tips

- Fill the four-slot list, signs included, before you touch a formula. After that, the formula is copying.
- Say it each time you take a square root: size from the triangle, sign from the quadrant.
- Wrap every value in parentheses when you substitute, as in (−[[15|17]])(−[[3|5]]). The parentheses keep minus signs from falling off.
- Fast size check: a sine or cosine always lies between −1 and 1, so an answer such as [[117|85]] is wrong before you look further.
- Best sign check: estimate each angle by trying values on a calculator, add or subtract the estimates, and compare the sine or cosine of that angle with your answer.
- When the slanted sides are 17 and 5, every product has bottom 17 · 5 = 85, so the bottoms always match and only the tops need adding.
- Keep the shared bottom while adding: [[2|12]] + [[√{75}|12]] stays over 12 until the end, even though [[2|12]] alone would reduce to [[1|6]].

## Reminders

```quarry-remind
- skill: Sine and cosine from a point
  text: 'For a point (x, y) on the angle''s side at distance r from the center, sin θ = [[y|r]] and cos θ = [[x|r]]. Example: the point (−3, 4) has r = 5, so cos θ = −[[3|5]] and sin θ = [[4|5]].'
- skill: The Pythagorean theorem
  text: 'x² + y² = r². Example: y = 8 and r = 17 give x² = 289 − 64 = 225, so x is 15 or −15.'
- skill: Signs by quadrant (All Students Take Calculus)
  text: 'Quadrant I: All three positive; II: only Sine; III: only Tangent; IV: only Cosine. Example: a in Quadrant II means sin a > 0 and cos a < 0.'
- skill: Multiplying fractions
  text: 'Tops times tops, bottoms times bottoms: ([[8|17]])([[4|5]]) = [[32|85]].'
- skill: Signs in a product
  text: 'Two negatives make a positive, one negative makes a negative: (−[[15|17]])(−[[3|5]]) = [[45|85]] but (−[[15|17]])([[4|5]]) = −[[60|85]].'
- skill: Adding fractions with the same bottom
  text: 'Add the tops and keep the bottom: [[32|85]] + [[45|85]] = [[77|85]].'
- skill: Taking away a negative
  text: 'Subtracting a negative is adding: [[120|205]] − (−[[36|205]]) = [[156|205]].'
- skill: Multiplying and simplifying square roots
  text: √{5} · √{15} = √{75}, and √{75} = √{25 · 3} = 5√{3} because 25 is a perfect square.
- skill: The sum and difference formulas
  text: sin(a + b) = sin a cos b + cos a sin b; sin(a − b) = sin a cos b − cos a sin b; cos(a + b) = cos a cos b − sin a sin b; cos(a − b) = cos a cos b + sin a sin b.
- skill: Degree mode on a calculator
  text: 'Set the calculator to degrees before typing sin 28°: it shows about 0.469. In radian mode the same keys give about 0.271, the sine of 28 radians.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: all four values are given'
  q: 'All four values are given: sin a = [[8|17]], cos a = [[15|17]], sin b = [[15|17]] and cos b = [[8|17]]. Find sin(a + b).'
  steps:
  - do: 'Say what it asks: every value the formula needs is already here, so the job is to substitute and add.'
    because: With no slot empty there are no square roots to take and no signs to choose.
  - do: Write sin(a + b) = sin a cos b + cos a sin b.
    because: That is the sine sum formula.
  - do: 'Substitute: ([[8|17]])([[8|17]]) + ([[15|17]])([[15|17]]).'
    because: sin a = [[8|17]] pairs with cos b = [[8|17]], and cos a = [[15|17]] pairs with sin b = [[15|17]].
  - do: = [[64|289]] + [[225|289]] = [[289|289]] = 1.
    because: "8 · 8 = 64, 15 · 15 = 225 and 17 · 17 = 289; the bottoms match, so add the tops: 64 + 225 = 289."
  a: sin(a + b) = 1
  check: Second way, with a picture. Both values of each angle are positive, so each angle is in Quadrant I and can be drawn as a sharp corner of a right triangle. a has opposite side 8 and adjacent side 15; b has opposite side 15 and adjacent side 8. So a and b are the two sharp corners of one 8-15-17 right triangle. The square corner takes 90° of the triangle's 180°, so a + b = 90° for that choice (and a whole number of turns past 90° for any other), which is also why sin b equals cos a (the cofunction fact). sin 90° = 1, the same answer.
  visual:
    kind: triangle
    params:
      labels:
        opp: "8"
        adj: "15"
        hyp: "17"
    caption: The corner marked θ is a, with opposite side 8 and adjacent side 15; the other sharp corner, opposite the side 15, is b.
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/ladder/rung-1-all-four-values-are-given
- title: 'Rung 2: one value each, both angles in Quadrant I'
  q: sin a = [[9|41]] and cos b = [[15|17]], with a and b both in Quadrant I. Find sin(a + b).
  steps:
  - do: 'Say what it asks: one value of each angle is given; find the sine of the angle a + b.'
    because: The sine sum formula needs sin a, cos a, sin b and cos b, so cos a and sin b must be rebuilt first.
  - do: 'For a: sin a = [[9|41]] = [[y|r]], so y = 9 and r = 41. Then x² = 41² − 9² = 1681 − 81 = 1600, so x = 40.'
    because: x, y and r form a right triangle, and 40 · 40 = 1600. In Quadrant I x is positive, so this rung has no sign to decide.
  - do: 'cos a = [[x|r]] = [[40|41]]. Plug back in: 40² + 9² = 1600 + 81 = 1681 = 41².'
    because: Cosine is x over r, and the plug-back confirms the triangle.
  - do: 'For b: cos b = [[15|17]] = [[x|r]], so x = 15 and r = 17. Then y² = 289 − 225 = 64, so y = 8 and sin b = [[8|17]].'
    because: Same triangle with the up-down leg missing; Quadrant I keeps y positive.
  - do: sin(a + b) = sin a cos b + cos a sin b = ([[9|41]])([[15|17]]) + ([[40|41]])([[8|17]]).
    because: The sine sum formula, each value in parentheses.
  - do: = [[135|697]] + [[320|697]] = [[455|697]].
    because: "9 · 15 = 135, 40 · 8 = 320 and 41 · 17 = 697. The bottoms match, so add the tops: 135 + 320 = 455. Since 455 = 5 · 7 · 13 and 697 = 17 · 41 share no factor, the fraction is finished."
  a: sin(a + b) = [[455|697]]
  check: 'Second way: find the partner value cos(a + b) = cos a cos b − sin a sin b = ([[40|41]])([[15|17]]) − ([[9|41]])([[8|17]]) = [[600|697]] − [[72|697]] = [[528|697]]. The sine and the cosine of one angle always have squares that add to 1, and here 455² + 528² = 207025 + 278784 = 485809 = 697², so ([[455|697]])² + ([[528|697]])² = 1. A slip in any product would almost never land exactly on 1.'
  visual:
    kind: point_r
    params:
      x: 40
      "y": 9
    caption: a's point is 40 across and 9 up, 41 from the center, so cos a = [[40|41]].
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/ladder/rung-2-one-value-each-both-angles-in-quadrant-i
- title: 'Rung 3: one angle in Quadrant II'
  q: sin a = [[21|29]] with a in Quadrant II, and cos b = [[4|5]] with b in Quadrant I. Find cos(a − b).
  steps:
  - do: 'Say what it asks: one value of each angle is given; find the cosine of the angle a − b.'
    because: The cosine difference formula, cos(a − b) = cos a cos b + sin a sin b, needs cos a and sin b, and both are missing.
  - do: 'For a: y = 21 and r = 29, so x² = 29² − 21² = 841 − 441 = 400, and x is 20 or −20.'
    because: The right triangle with legs x and y and slanted side r; both 20 and −20 square to 400.
  - do: 'a is in Quadrant II, left of the y-axis, so x = −20 and cos a = −[[20|29]]. Plug back in: (−20)² + 21² = 400 + 441 = 841 = 29².'
    because: In Quadrant II every x is negative, so cosine is negative there. This sign is the gotcha of this rung.
  - do: 'For b: x = 4 and r = 5, so y² = 25 − 16 = 9, y = 3, and sin b = [[3|5]].'
    because: Quadrant I keeps y positive.
  - do: cos(a − b) = cos a cos b + sin a sin b = (−[[20|29]])([[4|5]]) + ([[21|29]])([[3|5]]).
    because: The cosine difference formula, with plus in the middle.
  - do: = −[[80|145]] + [[63|145]] = −[[17|145]].
    because: "20 · 4 = 80, made negative by the one negative factor; 21 · 3 = 63; 29 · 5 = 145. Then −80 + 63 = −17. 17 does not divide 145 = 5 · 29, so the fraction is finished."
  a: cos(a − b) = −[[17|145]]
  check: 'Second way, by estimating the angles. sin 46° ≈ 0.719 is close to [[21|29]] ≈ 0.724, so a ≈ 180° − 46° = 134°. cos 37° ≈ 0.799 is close to [[4|5]] = 0.8, so b ≈ 37°. Then a − b ≈ 97°, a little past 90°, where cosine is slightly negative: cos 97° ≈ −0.122, close to −[[17|145]] ≈ −0.117 (the small gap comes from rounding the angles to whole degrees). Had cos a lost its minus sign, the answer would have been [[143|145]] ≈ 0.986, nowhere near.'
  visual:
    kind: point_r
    params:
      x: -20
      "y": 21
    caption: a's point is left of the y-axis, so its x is −20 and cos a = −[[20|29]].
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/ladder/rung-3-one-angle-in-quadrant-ii
- title: 'Rung 4: negative given values, Quadrants III and II'
  q: sin a = −[[20|29]] with a in Quadrant III, and cos b = −[[8|17]] with b in Quadrant II. Find sin(a + b) and cos(a − b).
  steps:
  - do: 'Say what it asks: two exact values, sin(a + b) and cos(a − b). First see that the given signs fit: sine is negative in Quadrant III, and cosine is negative in Quadrant II.'
    because: A given sign that clashed with its quadrant would mean a misread problem, so this check catches trouble before any work.
  - do: 'For a: sin a = [[−20|29]] = [[y|r]], so y = −20 and r = 29. Then x² = 841 − 400 = 441, and x is 21 or −21.'
    because: The minus belongs to y, since r is a distance and always positive. Putting the minus on r is the gotcha of this rung.
  - do: 'Quadrant III is left of the y-axis, so x = −21 and cos a = −[[21|29]]. Plug back in: (−21)² + (−20)² = 441 + 400 = 841 = 29².'
    because: In Quadrant III both x and y are negative.
  - do: 'For b: cos b = [[−8|17]] = [[x|r]], so x = −8 and r = 17. Then y² = 289 − 64 = 225, and y is 15 or −15. Quadrant II is above the x-axis, so y = 15 and sin b = [[15|17]].'
    because: 'In Quadrant II y is positive. Plug back in: (−8)² + 15² = 64 + 225 = 289 = 17².'
  - do: 'Full list: sin a = −[[20|29]], cos a = −[[21|29]], sin b = [[15|17]], cos b = −[[8|17]].'
    because: Three of the four values are negative, so having them all in one place matters most on this rung.
  - do: sin(a + b) = sin a cos b + cos a sin b = (−[[20|29]])(−[[8|17]]) + (−[[21|29]])([[15|17]]) = [[160|493]] − [[315|493]] = −[[155|493]].
    because: "20 · 8 = 160, positive from two negatives; 21 · 15 = 315, negative from one negative; 29 · 17 = 493; and 160 − 315 = −155."
  - do: cos(a − b) = cos a cos b + sin a sin b = (−[[21|29]])(−[[8|17]]) + (−[[20|29]])([[15|17]]) = [[168|493]] − [[300|493]] = −[[132|493]].
    because: "21 · 8 = 168, positive from two negatives; 20 · 15 = 300, negative from one negative; and 168 − 300 = −132."
  - do: 'Neither fraction simplifies: 155 = 5 · 31 and 132 = 2 · 2 · 3 · 11 share no factor with 493 = 17 · 29.'
    because: A fraction is finished when its top and bottom share no factor.
  a: |-
    sin(a + b) = −[[155|493]]
    cos(a − b) = −[[132|493]]
  check: Second way, by estimating the angles. sin 43.6° ≈ 0.690 is close to [[20|29]] ≈ 0.690, so a ≈ 180° + 43.6° = 223.6°. cos 61.9° ≈ 0.471 is close to [[8|17]] ≈ 0.471, so b ≈ 180° − 61.9° = 118.1°. Then a + b ≈ 341.7°, a little short of a full turn and below the x-axis, and sin 341.7° ≈ −0.314, close to −[[155|493]] ≈ −0.314. And a − b ≈ 105.5°, with cos 105.5° ≈ −0.267, close to −[[132|493]] ≈ −0.268. The signs agree, and the sizes agree up to the rounding of the angles.
  visuals:
  - kind: point_r
    params:
      x: -21
      "y": -20
    caption: 'a''s point in Quadrant III: both legs point the negative way, so sin a and cos a are both negative.'
  - kind: point_r
    params:
      x: -8
      "y": 15
    caption: 'b''s point in Quadrant II: left, so cos b is negative, and up, so sin b = [[15|17]].'
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/ladder/rung-4-negative-given-values-quadrants-iii-and-ii
- title: 'Rung 5: square roots that stay in the answer'
  q: sin a = [[2|3]] with a in Quadrant II, and cos b = [[1|4]] with b in Quadrant IV. Find sin(a + b) and cos(a − b).
  steps:
  - do: 'Say what it asks: the same two exact values as before, but these triangles do not have whole-number sides, so square roots will stay in the answers.'
    because: The method does not change; only the arithmetic gets longer.
  - do: 'For a: y = 2 and r = 3, so x² = 9 − 4 = 5, and x is √{5} or −√{5}.'
    because: No whole number squares to 5, so the leg stays as a square root.
  - do: 'Quadrant II is left of the y-axis, so x = −√{5} and cos a = −[[√{5}|3]]. Plug back in: (−√{5})² + 2² = 5 + 4 = 9 = 3².'
    because: x is negative in Quadrant II, and squaring a square root gives back the number inside.
  - do: 'For b: x = 1 and r = 4, so y² = 16 − 1 = 15, and y is √{15} or −√{15}. Quadrant IV is below the x-axis, so y = −√{15} and sin b = −[[√{15}|4]].'
    because: 'y is negative in Quadrant IV. Plug back in: 1² + (−√{15})² = 1 + 15 = 16 = 4².'
  - do: sin(a + b) = sin a cos b + cos a sin b = ([[2|3]])([[1|4]]) + (−[[√{5}|3]])(−[[√{15}|4]]).
    because: The sine sum formula, each value in parentheses.
  - do: = [[2|12]] + [[√{75}|12]].
    because: 'Tops: 2 · 1 = 2 and √{5} · √{15} = √{75}, since two square roots multiply under one root. Bottoms: 3 · 4 = 12. Two negatives give a positive. The gotcha: keep [[2|12]] as it is rather than reducing it to [[1|6]], so the two bottoms still match.'
  - do: √{75} = √{25 · 3} = 5√{3}, so sin(a + b) = [[2 + 5√{3}|12]].
    because: "25 is a perfect square inside 75, and √{25} = 5 comes out of the root. The bottoms match, so the tops join over 12; 2 and 5√{3} are not like terms, so they stay as a sum."
  - do: cos(a − b) = cos a cos b + sin a sin b = (−[[√{5}|3]])([[1|4]]) + ([[2|3]])(−[[√{15}|4]]) = −[[√{5}|12]] − [[2√{15}|12]] = −[[√{5} + 2√{15}|12]].
    because: Each product has one negative factor, so both are negative. √{5} and √{15} are different roots and cannot be combined, and neither has a perfect square factor to pull out.
  a: |-
    sin(a + b) = [[2 + 5√{3}|12]]
    cos(a − b) = −[[√{5} + 2√{15}|12]]
  check: 'Decimals first, rounded: [[2 + 5√{3}|12]] ≈ [[2 + 8.660|12]] ≈ 0.888 and −[[√{5} + 2√{15}|12]] ≈ −[[2.236 + 7.746|12]] ≈ −0.832. Second way, by estimating the angles: sin 42° ≈ 0.669 is close to [[2|3]] ≈ 0.667, so a ≈ 180° − 42° = 138°; cos 76° ≈ 0.242 is close to [[1|4]] = 0.25, so b is about 76° below the positive x-axis, b ≈ −76°. Then a + b ≈ 62°, and sin 62° ≈ 0.883; a − b ≈ 214°, and cos 214° ≈ −0.829. Both agree with the exact answers in sign and nearly in size; the small gaps come from rounding the angles to whole degrees.'
  visuals:
  - kind: unit_circle
    params:
      deg: 138.19
      label: a
    caption: 'a ends in the upper left: sin a = [[2|3]] is the height, and cos a = −[[√{5}|3]] reaches left.'
  - kind: unit_circle
    params:
      deg: 284.48
      label: b
    caption: 'b ends in the lower right: cos b = [[1|4]] reaches a little right, and sin b = −[[√{15}|4]] drops well below the axis.'
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/ladder/rung-5-square-roots-that-stay-in-the-answer
- title: 'Rung 6: the givens swapped, and where a + b ends'
  q: cos a = −[[20|29]] with a in Quadrant III, and sin b = [[12|37]] with b in Quadrant II. Find sin(a + b) and cos(a + b), then name the quadrant where a + b points.
  steps:
  - do: 'Say what it asks: here the given values are the other way around, a cosine for a and a sine for b. Find two exact values, sin(a + b) and cos(a + b), and then use their signs to say which quadrant the angle a + b points into.'
    because: 'The method does not care which value is given: whichever one is missing is the one to rebuild.'
  - do: 'For a: cos a = [[−20|29]] = [[x|r]], so x = −20 and r = 29. Then y² = 841 − 400 = 441, and y is 21 or −21. Quadrant III is below the x-axis, so y = −21 and sin a = −[[21|29]].'
    because: 'In Quadrant III both x and y are negative. Plug back in: (−20)² + (−21)² = 400 + 441 = 841 = 29².'
  - do: 'For b: sin b = [[12|37]] = [[y|r]], so y = 12 and r = 37. Then x² = 37² − 12² = 1369 − 144 = 1225, and x is 35 or −35. Quadrant II is left of the y-axis, so x = −35 and cos b = −[[35|37]].'
    because: "37 · 37 = 1369 and 35 · 35 = 1225. In Quadrant II x is negative. Plug back in: (−35)² + 12² = 1225 + 144 = 1369 = 37²."
  - do: sin(a + b) = sin a cos b + cos a sin b = (−[[21|29]])(−[[35|37]]) + (−[[20|29]])([[12|37]]) = [[735|1073]] − [[240|1073]] = [[495|1073]].
    because: "21 · 35 = 735, positive from two negatives; 20 · 12 = 240, negative from one negative; 29 · 37 = 1073; and 735 − 240 = 495."
  - do: cos(a + b) = cos a cos b − sin a sin b = (−[[20|29]])(−[[35|37]]) − (−[[21|29]])([[12|37]]) = [[700|1073]] − (−[[252|1073]]) = [[700|1073]] + [[252|1073]] = [[952|1073]].
    because: 'The cosine sum formula has a minus in the middle. The gotcha here is the double minus: taking away a negative is adding, so 700 + 252 = 952.'
  - do: Both answers are positive, so a + b points into Quadrant I.
    because: sin(a + b) is the y and cos(a + b) is the x of the point for a + b on the unit circle, and only in Quadrant I are both positive.
  - do: 'Neither fraction simplifies: 495 = 3 · 3 · 5 · 11 and 952 = 2 · 2 · 2 · 7 · 17 share no factor with 1073 = 29 · 37.'
    because: A fraction is finished when its top and bottom share no factor.
  a: |-
    sin(a + b) = [[495|1073]]
    cos(a + b) = [[952|1073]]
    a + b points into Quadrant I
  check: 'Second way, with the angles. cos 46.4° ≈ 0.690 is close to [[20|29]] ≈ 0.690, so a ≈ 180° + 46.4° = 226.4°. sin 18.9° ≈ 0.324 is close to [[12|37]] ≈ 0.324, so b ≈ 180° − 18.9° = 161.1°. Then a + b ≈ 226.4° + 161.1° = 387.5°: one full turn (360°) plus 27.5°, so it points the same way as 27.5°, in Quadrant I. A calculator gives sin 27.5° ≈ 0.462 and cos 27.5° ≈ 0.887, close to [[495|1073]] ≈ 0.461 and [[952|1073]] ≈ 0.887. As an exact test, 495² + 952² = 245025 + 906304 = 1151329 = 1073², so the two answers square and add to 1, as the sine and cosine of one angle must.'
  visuals:
  - kind: point_r
    params:
      x: -20
      "y": -21
    caption: 'a''s point in Quadrant III: 20 left and 21 down, so sin a = −[[21|29]].'
  - kind: coterminal
    params:
      a: 27
      b: 387
    caption: a + b is about 387°, one full turn past 27°, so it ends where 27° ends, in Quadrant I.
  id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/ladder/rung-6-the-givens-swapped-and-where-a-b-ends
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/flash/what-must-you-know-before-you
  q: What must you know before you can use a sine or cosine sum formula or difference formula?
  a: |-
    All four values: sin a, cos a, sin b and cos b.
    If the problem gives only one value of each angle, rebuild each missing value from a right triangle and that angle's quadrant before you substitute anything.
    The tangent formulas are different: they need only tan a and tan b.
- id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/flash/cos-b-7-25-and-b
  q: cos b = −[[7|25]] and b is in Quadrant III. What is sin b?
  a: |-
    sin b = −[[24|25]]
    The minus goes on x, so x = −7 and r = 25, because r is never negative.
    y² = 25² − (−7)² = 625 − 49 = 576, so y is 24 in size.
    In Quadrant III the point sits below the x-axis, so y = −24.
- id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/flash/why-does-the-pythagorean-theorem-give
  q: Why does the Pythagorean theorem give only the size of a missing value, never its sign?
  a: |-
    It works with squares, and squaring erases a sign: 4² and (−4)² are both 16, so √{16} reports only 4.
    It is like hearing the address 400 Main Street in a town where Main runs both east and west of the center: the number says how far, not which side. The quadrant names the side, and so the sign.
- id: trigonometry/sum-and-difference-formulas/using-the-formulas-from-one-value-of-each-angle/flash/the-slots-are-full-sin-a
  q: 'The slots are full: sin a = [[7|25]], cos a = −[[24|25]], sin b = −[[8|17]], cos b = [[15|17]]. What is cos(a − b)?'
  a: |-
    cos(a − b) = −[[416|425]]
    The difference formula for cosine has a plus in the middle: cos a cos b + sin a sin b.
    Substitute: (−[[24|25]])([[15|17]]) + ([[7|25]])(−[[8|17]]) = −[[360|425]] − [[56|425]] = −[[416|425]]
    Check: −[[416|425]] lies between −1 and 1, as every cosine must.
```
