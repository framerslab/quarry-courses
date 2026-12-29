---
id: "3fef8c9b-8a8f-5507-a65b-f2f125eed630"
slug: finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant
title: Finding sin 2t and cos 2t from one value and a quadrant
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Finding sin 2t and cos 2t from one value and a quadrant

## In plain words

Picture a ladder 13 feet long leaning on a wall, its top 5 feet up. Those two lengths are enough to find the third: the foot of the ladder stands 12 feet from the wall. But on which side of the wall? The lengths cannot tell you. Someone has to say left or right. Problems in this lesson work the same way. You get one value, such as sin t = [[5|13]], which fixes the lengths of a right triangle. You also get a quadrant, which says which way each short side points. From the two together you rebuild sin t and cos t with their signs, and the double-angle formulas do the rest.

## Picture

```quarry-visual
kind: point_r
params:
  x: -12
  "y": 5
caption: The point (−12, 5) on the terminal side of t sits 5 up and 12 to the left, at r = 13 from the center, so sin t = [[5|13]] and cos t = −[[12|13]].
```

![The point P(−12, 5), the ray from the origin through it and the right triangle it makes with the x axis.](./assets/diagrams/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant-picture-1.svg)

## Why it works

Both double-angle formulas need sin t and cos t: sin 2t = 2 sin t cos t multiplies them, and cos 2t = cos² t − sin² t squares both. One value fixes the size of the other: divide x² + y² = r² by r² and you get cos² t + sin² t = 1. The right triangle is that identity drawn as a picture. But squaring hides a sign: 12² and (−12)² are both 144. The quadrant gives the sign back, because it says whether the point sits left or right of the y-axis, above or below the x-axis.

## The rule

The reference triangle joins the center, a point (x, y) on the terminal side of t and the point (x, 0) on the x-axis: its legs, the two sides at the square corner, are |x| and |y| long, its long side is r, x² + y² = r² and r > 0. The given value is a ratio, so take the two of x, y and r it names from its top and bottom (sin t = [[5|13]]: y = 5, r = 13); x² + y² = r² gives the size of the third, and the quadrant the signs of x and y; then sin t = [[y|r]] and cos t = [[x|r]] go into sin 2t = 2 sin t cos t and cos 2t = cos² t − sin² t (or 2cos² t − 1, or 1 − 2 sin² t).

## How to do it

1. Say what is given (one value of t and where t ends) and what is asked (sin 2t, cos 2t, or both).
2. Turn the given value into two sides of the reference triangle with sin t = [[y|r]], cos t = [[x|r]] or tan t = [[y|x]]. Put any minus sign on x or y, never on r.
3. Find the third side from x² + y² = r². For r keep the positive root; for a leg keep both roots for a moment.
4. Let the quadrant choose the leg's sign: x is negative left of the y-axis (Quadrants II and III), and y is negative below the x-axis (Quadrants III and IV). Plug the leg back into x² + y² = r² to confirm it.
5. Write sin t and cos t as signed fractions.
6. Substitute into sin 2t = 2 sin t cos t and a form of cos 2t, then simplify.
7. Check with a second form of cos 2t, with (sin 2t)² + (cos 2t)² = 1, and with the sign of sin 2t.

## Table

```quarry-table
head:
- Quadrant
- Where t ends
- x
- "y"
- r
- sin t
- cos t
- tan t
- sin 2t
rows:
- - I
  - up and right
  - +
  - +
  - +
  - +
  - +
  - +
  - +
- - II
  - up and left
  - −
  - +
  - +
  - +
  - −
  - −
  - −
- - III
  - down and left
  - −
  - −
  - +
  - −
  - −
  - +
  - +
- - IV
  - down and right
  - +
  - −
  - +
  - −
  - +
  - −
  - −
```

## Worked example

```quarry-example
title: Sine given, angle in Quadrant II
q: sin t = [[5|13]], and t ends in Quadrant II. Find sin 2t and cos 2t.
steps:
- do: Say what the question asks. It gives one value, sin t = [[5|13]], and says t ends in Quadrant II, up and to the left of the center. It asks for sin 2t and cos 2t, the sine and cosine of the angle twice as big as t.
  because: Naming the goal first keeps you from stopping at cos t, which is only a stepping stone.
- do: 'Write the two formulas you will fill in: sin 2t = 2 sin t cos t and cos 2t = cos² t − sin² t.'
  because: Both need sin t and cos t. You have sin t, so the missing piece is cos t.
- do: 'Read two sides from sin t = [[y|r]] = [[5|13]]: the height y = 5 and the distance r = 13.'
  because: Sine is the height over the distance from the center. A positive height fits Quadrant II, which lies above the x-axis.
- do: 'Find x: x² + 5² = 13², so x² + 25 = 169, so x² = 144, and x = 12 or x = −12.'
  because: This step finds x, the sideways distance, which is the side cosine needs. The Pythagorean theorem ties the three sides together, and two numbers square to 144, so keep both for a moment.
- do: 'Keep x = −12. Plug it back: (−12)² + 5² = 144 + 25 = 169 = 13².'
  because: Quadrant II lies left of the y-axis, where every x is negative. The plug-in shows that −12 fits the triangle.
- do: cos t = [[x|r]] = −[[12|13]].
  because: Cosine is the sideways distance over r, and the minus sign came from the quadrant.
- do: sin 2t = 2 · [[5|13]] · (−[[12|13]]) = −[[120|169]].
  because: Multiply the tops, 2 · 5 · 12 = 120, and the bottoms, 13 · 13 = 169. One negative factor makes the product negative.
- do: cos 2t = (−[[12|13]])² − ([[5|13]])² = [[144|169]] − [[25|169]] = [[119|169]].
  because: 'Squaring −[[12|13]] gives the positive [[144|169]]; then subtract the tops over the same bottom: 144 − 25 = 119.'
a: |-
  sin 2t = −[[120|169]]
  cos 2t = [[119|169]]
check: 'Second way for cos 2t: the form 1 − 2 sin² t uses only the given value, and 1 − 2 · [[25|169]] = [[169|169]] − [[50|169]] = [[119|169]], the same. For sin 2t: the answers must satisfy (sin 2t)² + (cos 2t)² = 1, and 120² + 119² = 14400 + 14161 = 28561 = 169², so they do. The sign fits as well: take t between 90° and 180° (a full turn on t is two full turns on 2t, so the choice does not move 2t), and 2t is between 180° and 360°, below the x-axis, where sine is negative.'
visual:
  kind: note
  params:
    lines:
    - sin t = [[5|13]], Quadrant II
    - y = 5, r = 13, x = −12
    - cos t = −[[12|13]]
    - sin 2t = 2 · [[5|13]] · (−[[12|13]]) = −[[120|169]]
    - cos 2t = [[144|169]] − [[25|169]] = [[119|169]]
  caption: 'The whole example on one card: two sides read off, the third found and signed, then the two substitutions.'
id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/example
```

## The trap

The most common mistake is giving the new leg the wrong sign, nearly always by keeping the positive root without looking at the quadrant. x² = 144 gives 12 and −12, and only the quadrant chooses between them. The wrong sign is hard to spot: cos 2t comes out the same, because it uses only squares, and (sin 2t)² + (cos 2t)² = 1 still holds, yet sin 2t has the wrong sign. Sketch the point before you compute, and test sin 2t against the pattern: positive for t in Quadrant I or III, negative for t in Quadrant II or IV.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw where t ends, then draw a line straight up or down from that point to the x-axis. The center, the point and the foot of that line make a right triangle, the reference triangle. Build it in two passes. First the lengths alone: for sin t = [[5|13]] the sides are 5, 12 and 13. Then the quadrant hands out the signs: in Quadrant II the triangle leans left, so x = −12 (the side along the x-axis is still 12 long), while y stays 5 because the point is above the x-axis.'
  visual:
    kind: triangle
    params:
      hi:
      - adj
      labels:
        opp: "5"
        adj: "12"
        hyp: "13"
    caption: 'First pass, lengths only: the side along the x-axis is 12 long, and the quadrant decides whether x is 12 or −12.'
- label: As a story
  text: 'A friend texts you: “I am 13 blocks from the fountain in a straight line, and 5 blocks north of it.” You can work out that they are 12 blocks east or west of the fountain, because 5² + 12² = 25 + 144 = 169 = 13². Which one? The numbers cannot say. Then a second text arrives: “I am on the west side.” Now you know: 12 blocks west, which on a map with east as positive is −12. A trigonometric value is the first text; the quadrant is the second.'
- label: Tested on an angle you know
  text: 'Try the method where you already know the answer. Take t = 120°, in Quadrant II, where sin t = [[√{3}|2]] and cos t = −[[1|2]]. The formulas give sin 2t = 2 · [[√{3}|2]] · (−[[1|2]]) = −[[√{3}|2]] and cos 2t = [[1|4]] − [[3|4]] = −[[2|4]] = −[[1|2]]. Now look up 2t = 240° on the unit circle: sin 240° = −[[√{3}|2]] and cos 240° = −[[1|2]], the same. Had you taken cos t as +[[1|2]], sin 2t would have come out +[[√{3}|2]], but 240° is below the x-axis, where sine is negative.'
  visual:
    kind: explorer
    name: unit-circle
    params:
      deg: 120
    caption: Start at 120°, read sin t and cos t, then pick 240° and compare its values with what the formulas gave.
- label: As a rule of thumb
  text: 'Sizes come from the triangle; signs come from the quadrant. The answers follow a pattern too. cos 2t uses only squares, and squares are never negative, so the quadrant cannot change cos 2t. sin 2t multiplies sin t by cos t, so it is positive when they share a sign (t in Quadrant I or III) and negative when they differ (t in Quadrant II or IV). See it with numbers: at P = (3, 4), where r = 5, sin 2t = 2 · [[4|5]] · [[3|5]] = [[24|25]] and cos 2t = [[9|25]] − [[16|25]] = −[[7|25]]. Move P down to (3, −4): sin 2t becomes −[[24|25]], and cos 2t stays −[[7|25]].'
  visual:
    kind: explorer
    name: point-p
    params:
      x: 3
      "y": 4
    caption: 'Type P = (3, 4), then P = (3, −4): sin t changes sign while cos t does not, so sin 2t flips and cos 2t stays the same.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: “sine of t is five thirteenths, t in Quadrant two; find sine of two t and cosine of two t.” Read cos² t as “cosine squared of t.”'
sentence: One trigonometric value of t fixes the shape of the reference triangle, the right triangle made by the center, a point (x, y) on the terminal side of t and the point (x, 0) straight below or above it on the x-axis; the quadrant fixes the signs of x and y, whose sizes are the lengths of its legs (the two sides that meet at the square corner); together they give sin t and cos t for the double-angle formulas.
math:
- x² + y² = r², with r > 0
- sin t = [[y|r]], cos t = [[x|r]], tan t = [[y|x]]
- sin 2t = 2 sin t cos t
- cos 2t = cos² t − sin² t = 2cos² t − 1 = 1 − 2 sin² t
analogy: 'Like the shadow of a flagpole: the pole''s height and the slant of the sunlight fix how long the shadow is, but only the time of day tells you whether it falls to the east or to the west.'
visual:
  kind: quadrants
  params: {}
  caption: Find the quadrant of t here and read which of sine, cosine and tangent are positive there before you substitute.
```

## Strategy

```quarry-strategy
title: From one value and a quadrant to sin 2t and cos 2t
steps:
- 'Read the problem: which value of t is given, where t ends, and which answers are asked.'
- If the place of t is given as bounds or sign clues, turn it into a quadrant first.
- Turn the given value into two signed sides of the reference triangle.
- Find the third side from x² + y² = r², sign it by the quadrant, and plug it back in.
- Write sin t and cos t, then substitute into the double-angle formulas and simplify.
- Check with a second form of cos 2t, with (sin 2t)² + (cos 2t)² = 1, and with the sign pattern for sin 2t.
flow:
- ask: Is the given value sec t, csc t or cot t?
  "yes": 'Flip it first: sec t = [[13|5]] means cos t = [[5|13]], and csc t and cot t flip to sin t and tan t the same way.'
  "no": Go on.
- ask: Are sin t and cos t both given?
  "yes": Substitute them into sin 2t = 2 sin t cos t and cos 2t = cos² t − sin² t; there is no triangle to build.
  "no": Go on.
- ask: Is cos 2t the only answer asked, with sin t or cos t given?
  "yes": 'Skip the triangle: use 1 − 2 sin² t when sin t is given, 2cos² t − 1 when cos t is given.'
  "no": 'Go on: sin 2t needs both sin t and cos t.'
- ask: Is the place of t given as bounds or sign clues instead of a quadrant's name?
  "yes": 'Name the quadrant first: π < t < [[3π|2]] is Quadrant III, and tan t < 0 with sin t > 0 is Quadrant II.'
  "no": Go on.
- ask: Is sin t given?
  "yes": y is its top, with its sign, and r is its bottom; find x from x² + y² = r².
  "no": Go on.
- ask: Is cos t given?
  "yes": x is its top, with its sign, and r is its bottom; find y from x² + y² = r².
  "no": 'tan t is given: write it as [[y|x]], give x and y the signs of the quadrant, and find r = √{x² + y²}. Both legs are signed already, so skip the next question.'
- ask: Does the leg you found point left (x in Quadrant II or III) or down (y in Quadrant III or IV)?
  "yes": Give it a minus sign, then plug it back into x² + y² = r².
  "no": Keep it positive, then plug it back into x² + y² = r².
```

## Common mistakes

```quarry-counter
- wrong: sin t = [[5|13]] with t in Quadrant II; x² = 144, so x = 12 and cos t = [[12|13]].
  why: x² = 144 has two answers, 12 and −12, and the square root alone gives only the positive one. Quadrant II lies left of the y-axis, where x is negative. With +12, sin 2t would come out +[[120|169]], the wrong sign.
  right: x = −12, so cos t = −[[12|13]] and sin 2t = −[[120|169]].
- wrong: tan t = [[4|3]] with t in Quadrant III, so y = 4, x = 3 and sin t = [[4|5]].
  why: 'A positive fraction can be a negative over a negative: [[−4|−3]] = [[4|3]]. In Quadrant III the point is left of the y-axis and below the x-axis, so both legs are negative.'
  right: y = −4, x = −3 and r = 5, so sin t = −[[4|5]] and cos t = −[[3|5]].
- wrong: sin t = −[[2|3]], so y = 2 and r = −3.
  why: 'r is the distance from the center to the point, and a distance is never negative. A minus on r gives the right sin t but drags cos t = [[x|r]] to the wrong sign: in Quadrant IV it would come out [[√{5}|−3]], a negative cosine where cosine is positive.'
  right: y = −2 and r = 3, so cos t = [[√{5}|3]]. The minus sign always rides on a leg.
- wrong: t is in Quadrant I, so sin 2t and cos 2t must both be positive.
  why: 'The quadrant of t gives the signs of sin t and cos t, not of the doubled angle. Doubling can carry the angle into a new quadrant: t = 60° is in Quadrant I, but 2t = 120° is in Quadrant II, where cosine is negative.'
  right: 'Let the formulas set the signs: cos 120° = cos² 60° − sin² 60° = [[1|4]] − [[3|4]] = −[[1|2]].'
```

## Tips

- Memory cue: **sizes from the triangle, signs from the quadrant**. Say it as you work: “the length is 12; the quadrant makes it −12.”
- The minus sign always rides on a leg, x or y. r is a distance from the center and is never negative.
- Sign pattern for the answer: sin 2t is positive when t is in Quadrant I or III, where sin t and cos t share a sign, and negative when t is in Quadrant II or IV. Test every sin 2t against it.
- Asked for cos 2t alone? Skip the triangle: 1 − 2 sin² t needs only sin t, and 2cos² t − 1 needs only cos t. Both use squares, so the quadrant cannot change cos 2t.
- The check (sin 2t)² + (cos 2t)² = 1 confirms the sizes but cannot catch a wrong sign, because squaring hides signs. Check the sign of sin 2t on its own.
- Fast arithmetic check: when sin 2t and cos 2t share a bottom, the two tops squared add up to the bottom squared, as in 120² + 119² = 169².
- Sketch first: a dot in the right quadrant, drawn in a few seconds, prevents most sign mistakes.

## Reminders

```quarry-remind
- skill: The double-angle formulas
  text: 'sin 2t = 2 sin t cos t and cos 2t = cos² t − sin² t = 2cos² t − 1 = 1 − 2 sin² t. At t = 45°: 2 · [[√{2}|2]] · [[√{2}|2]] = 2 · [[2|4]] = 1, which is sin 90°.'
- skill: Sine, cosine and tangent at a point
  text: 'For a point (x, y) on the terminal side of t, at distance r from the center: sin t = [[y|r]], cos t = [[x|r]], tan t = [[y|x]]. At (5, −12), r = 13, so sin t = −[[12|13]], cos t = [[5|13]] and tan t = −[[12|5]].'
- skill: The Pythagorean theorem
  text: 'In a right triangle, leg² + leg² = long side²: 6² + 8² = 36 + 64 = 100 = 10².'
- skill: Signs by quadrant
  text: 'All Students Take Calculus: in Quadrant I all three are positive, in II only sine, in III only tangent, in IV only cosine. At 150°, in Quadrant II, sine is positive and cosine is negative.'
- skill: Reading bounds written with π
  text: π is a half turn (180°) and [[3π|2]] is three quarters of a turn (270°), so π < t < [[3π|2]] puts t in Quadrant III.
- skill: Doubling a chain of inequalities
  text: 'Multiplying every part by 2, a positive number, keeps every sign pointing the same way: 90° < t < 180° becomes 180° < 2t < 360°.'
- skill: What cos² t means
  text: 'cos² t means (cos t)²: square the top and the bottom, and a minus sign disappears. If cos t = −[[2|5]], then cos² t = [[4|25]].'
- skill: Multiplying signed fractions
  text: 'Multiply the tops and the bottoms; one minus sign makes the result negative, two make it positive: (−[[1|2]]) · (−[[3|5]]) = [[3|10]].'
- skill: Subtracting fractions with the same bottom
  text: 'Subtract the tops, keep the bottom, then reduce: [[4|9]] − [[7|9]] = −[[3|9]] = −[[1|3]].'
- skill: A square root times itself
  text: √{7} · √{7} = 7, so ([[√{7}|4]])² = [[7|16]].
- skill: Dividing fractions
  text: 'Multiply by the flip of the second fraction: [[2|3]] ÷ [[5|7]] = [[2|3]] · [[7|5]] = [[14|15]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: both values given, so only substitute'
  q: sin t = −[[1|2]] and cos t = −[[√{3}|2]]. Find sin 2t and cos 2t.
  steps:
  - do: 'Say what the question asks: both values of t are given, and you want the sine and cosine of the angle twice as big.'
    because: With sin t and cos t already in hand there is no triangle to build, so this rung is the substitution alone.
  - do: sin 2t = 2 · (−[[1|2]]) · (−[[√{3}|2]]) = [[2√{3}|4]] = [[√{3}|2]].
    because: Two negatives multiply to a positive. Multiply the tops, 2 · 1 · √{3} = 2√{3}, and the bottoms, 2 · 2 = 4, then divide top and bottom by 2.
  - do: cos 2t = (−[[√{3}|2]])² − (−[[1|2]])² = [[3|4]] − [[1|4]] = [[2|4]] = [[1|2]].
    because: 'A negative squared is positive: (√{3})² = 3 and 2² = 4; then subtract the tops over the same bottom and reduce.'
  a: |-
    sin 2t = [[√{3}|2]]
    cos 2t = [[1|2]]
  check: These are the values of t = 210°, since sin 210° = −[[1|2]] and cos 210° = −[[√{3}|2]]. So 2t = 420°, one full turn plus 60°, and the unit circle gives sin 60° = [[√{3}|2]] and cos 60° = [[1|2]], the same answers. The form 1 − 2 sin² t = 1 − 2 · [[1|4]] = 1 − [[1|2]] = [[1|2]] agrees too.
  visual:
    kind: unit_circle
    params:
      deg: 60
    caption: 'At 60°, where the doubled angle 420° ends, the point is ([[1|2]], [[√{3}|2]]): its height is sin 2t and its sideways distance is cos 2t.'
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/ladder/rung-1-both-values-given-so-only-substitute
- title: 'rung 2: one value in Quadrant I, and a minus sign that is right'
  q: cos t = [[8|17]], and t is in Quadrant I. Find sin 2t and cos 2t.
  steps:
  - do: 'Say what the question asks: you have cos t, t ends up and to the right, and you want sin 2t and cos 2t.'
    because: sin 2t = 2 sin t cos t needs sin t too, so finding sin t comes first.
  - do: From cos t = [[x|r]] = [[8|17]], read x = 8 and r = 17.
    because: Cosine is the sideways distance x over the distance r.
  - do: 'Find y: 8² + y² = 17², so 64 + y² = 289, so y² = 225, and y = 15 or y = −15.'
    because: This finds the height of the point, the side sine needs. Two numbers square to 225, so keep both for a moment.
  - do: 'Keep y = 15. Plug it back: 8² + 15² = 64 + 225 = 289 = 17².'
    because: Quadrant I lies above the x-axis, so y is positive, and the plug-in shows 15 fits.
  - do: sin t = [[y|r]] = [[15|17]].
    because: Sine is the height over r.
  - do: sin 2t = 2 · [[15|17]] · [[8|17]] = [[240|289]].
    because: 'Tops: 2 · 15 · 8 = 240. Bottoms: 17 · 17 = 289.'
  - do: cos 2t = ([[8|17]])² − ([[15|17]])² = [[64|289]] − [[225|289]] = −[[161|289]].
    because: 'Square each fraction, then subtract the tops: 64 − 225 = −161.'
  a: |-
    sin 2t = [[240|289]]
    cos 2t = −[[161|289]]
  check: 'Second form: 2cos² t − 1 = 2 · [[64|289]] − 1 = [[128|289]] − [[289|289]] = −[[161|289]], the same. The minus sign is not a slip. Take t between 0° and 90°; a full turn on t is two full turns on 2t, so the choice does not move 2t. sin t = [[15|17]] is bigger than cos t = [[8|17]], so the triangle is taller than it is wide and t is more than 45°. Then 2t is more than 90°, past the top of the circle, where cosine is negative. And t is less than 90°, so 2t is less than 180°, above the x-axis, where sine is positive, which fits [[240|289]].'
  visual:
    kind: point_r
    params:
      x: 8
      "y": 15
    caption: The point (8, 15) is higher up than it is far to the side, so t is steeper than 45° and 2t goes past 90°.
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/ladder/rung-2-one-value-in-quadrant-i-and-a-minus-sign-that-is-right
- title: 'rung 3: tangent given, and both legs negative'
  q: tan t = [[4|3]], and t is in Quadrant III. Find sin 2t and cos 2t.
  steps:
  - do: 'Say what the question asks: you have tan t, t ends down and to the left, and you want sin 2t and cos 2t.'
    because: Neither sin t nor cos t is given, so the triangle must supply both.
  - do: Write tan t = [[y|x]] = [[−4|−3]], so y = −4 and x = −3.
    because: In Quadrant III the point is left of the y-axis and below the x-axis, so both legs are negative, and a negative over a negative is the positive [[4|3]].
  - do: 'Find r: r² = (−3)² + (−4)² = 9 + 16 = 25, so r = 5.'
    because: This finds the distance from the center to the point. A distance is positive, so only the root 5 counts, and 5² = 25 confirms it.
  - do: sin t = [[y|r]] = −[[4|5]] and cos t = [[x|r]] = −[[3|5]].
    because: Each leg keeps its own minus sign, and r stays positive.
  - do: sin 2t = 2 · (−[[4|5]]) · (−[[3|5]]) = [[24|25]].
    because: 'Two negative factors make a positive product: 2 · 4 · 3 = 24 over 5 · 5 = 25.'
  - do: cos 2t = (−[[3|5]])² − (−[[4|5]])² = [[9|25]] − [[16|25]] = −[[7|25]].
    because: Both squares are positive; then 9 − 16 = −7.
  a: |-
    sin 2t = [[24|25]]
    cos 2t = −[[7|25]]
  check: 'Second form: 1 − 2 sin² t = 1 − 2 · [[16|25]] = [[25|25]] − [[32|25]] = −[[7|25]], the same. Sign of sin 2t: take t between 180° and 270°, since a full turn on t is two full turns on 2t and does not move it; then 2t is between 360° and 540°, one full turn plus 0° to 180°, above the x-axis, where sine is positive. Sizes: 24² + 7² = 576 + 49 = 625 = 25².'
  visual:
    kind: point_r
    params:
      x: -3
      "y": -4
    caption: Both legs of the point (−3, −4) point the negative way, yet r = 5 is a positive length.
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/ladder/rung-3-tangent-given-and-both-legs-negative
- title: 'rung 4: the missing leg is a square root'
  q: sin t = −[[2|3]], and t is in Quadrant IV. Find sin 2t and cos 2t.
  steps:
  - do: 'Say what the question asks: you have sin t, t ends down and to the right, and you want sin 2t and cos 2t.'
    because: sin 2t needs cos t as well, so cos t comes first.
  - do: From sin t = [[y|r]] = −[[2|3]], read y = −2 and r = 3.
    because: The minus sign goes on the leg y, never on r, which is a distance. A negative y fits Quadrant IV, below the x-axis.
  - do: 'Find x: x² + (−2)² = 3², so x² + 4 = 9, so x² = 5, and x = √{5} or x = −√{5}.'
    because: This finds the sideways distance, the side cosine needs. 5 is not a perfect square, so this leg is a square root.
  - do: 'Keep x = √{5}. Plug it back: (√{5})² + (−2)² = 5 + 4 = 9 = 3².'
    because: Quadrant IV lies right of the y-axis, so x is positive, and a square root times itself gives the number inside.
  - do: cos t = [[x|r]] = [[√{5}|3]].
    because: Cosine is the sideways distance over r.
  - do: sin 2t = 2 · (−[[2|3]]) · [[√{5}|3]] = −[[4√{5}|9]].
    because: 'Tops: 2 · 2 · √{5} = 4√{5}. Bottoms: 3 · 3 = 9. One negative factor makes the product negative.'
  - do: cos 2t = ([[√{5}|3]])² − (−[[2|3]])² = [[5|9]] − [[4|9]] = [[1|9]].
    because: Squaring removes the root, (√{5})² = 5, and the minus sign, (−2)² = 4.
  a: |-
    sin 2t = −[[4√{5}|9]]
    cos 2t = [[1|9]]
  check: 'Second form: 1 − 2 sin² t = 1 − 2 · [[4|9]] = [[9|9]] − [[8|9]] = [[1|9]], the same. Sizes: (−[[4√{5}|9]])² = [[16 · 5|81]] = [[80|81]], and [[80|81]] + [[1|81]] = [[81|81]] = 1. Sign: in Quadrant IV, sin t is negative and cos t is positive, so their product, and sin 2t with it, is negative.'
  visual:
    kind: triangle
    params:
      hi:
      - adj
      labels:
        opp: "2"
        adj: √{5}
        hyp: "3"
    caption: Lengths first, the legs 2 and √{5} and the long side 3; the quadrant then puts the minus sign on the 2.
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/ladder/rung-4-the-missing-leg-is-a-square-root
- title: 'rung 5: bounds in place of a quadrant name'
  q: cos t = −[[1|4]] and π < t < [[3π|2]]. Find sin 2t and cos 2t, and name the quadrant where 2t ends.
  steps:
  - do: 'Say what the question asks: you have cos t and two bounds on t, and you want sin 2t, cos 2t and the quadrant where the doubled angle ends.'
    because: 'There are three answers: two values and a place.'
  - do: 'Read the bounds: π is a half turn (180°) and [[3π|2]] is three quarters of a turn (270°), so t ends in Quadrant III, down and to the left.'
    because: Angles between a half turn and three quarters of a turn land in the lower left quarter.
  - do: From cos t = [[x|r]] = −[[1|4]], read x = −1 and r = 4.
    because: The minus sign rides on x, and a negative x fits Quadrant III.
  - do: 'Find y: (−1)² + y² = 4², so 1 + y² = 16, so y² = 15, and y = √{15} or y = −√{15}.'
    because: This finds the height of the point, the side sine needs. 15 is not a perfect square, so this leg is a square root.
  - do: 'Keep y = −√{15}. Plug it back: (−1)² + (−√{15})² = 1 + 15 = 16 = 4².'
    because: Quadrant III lies below the x-axis, so y is negative.
  - do: sin t = [[y|r]] = −[[√{15}|4]].
    because: Sine is the height over r.
  - do: sin 2t = 2 · (−[[√{15}|4]]) · (−[[1|4]]) = [[2√{15}|16]] = [[√{15}|8]].
    because: 'Two negative factors make a positive. Tops: 2 · √{15} · 1 = 2√{15}; bottoms: 4 · 4 = 16; then divide top and bottom by 2.'
  - do: cos 2t = 2cos² t − 1 = 2 · [[1|16]] − 1 = [[1|8]] − [[8|8]] = −[[7|8]].
    because: cos t is given, so the form 2cos² t − 1 needs nothing else, and 2 · [[1|16]] = [[2|16]] = [[1|8]].
  - do: 'Name the quadrant of 2t: sin 2t is positive and cos 2t is negative, so 2t ends in Quadrant II.'
    because: Quadrant II is the only quadrant where sine is positive and cosine is negative.
  a: |-
    sin 2t = [[√{15}|8]]
    cos 2t = −[[7|8]]
    2t ends in Quadrant II
  check: 'Second form: cos² t − sin² t = [[1|16]] − [[15|16]] = −[[14|16]] = −[[7|8]], the same. The quadrant a second way: doubling every part of π < t < [[3π|2]] gives 2π < 2t < 3π, one full turn plus less than a half turn, so 2t ends above the x-axis, in Quadrant I or II, and the negative cosine picks Quadrant II. Sizes: [[15|64]] + [[49|64]] = [[64|64]] = 1.'
  visual:
    kind: quadrants
    params: {}
    caption: Sine positive with cosine negative happens in one quadrant only, Quadrant II, which is where 2t ends.
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/ladder/rung-5-bounds-in-place-of-a-quadrant-name
- title: 'rung 6: a tangent, a sign clue, and roots that cancel'
  q: tan t = −2 and sin t > 0. Find sin 2t and cos 2t.
  steps:
  - do: 'Say what the question asks: you have tan t and one sign, and you want sin 2t and cos 2t.'
    because: The sign clue stands in for the quadrant, so the quadrant comes first.
  - do: 'Find the quadrant: tan t < 0 in Quadrants II and IV, and sin t > 0 in Quadrants I and II. Only Quadrant II is on both lists.'
    because: 'All Students Take Calculus: all three are positive in I, only sine in II, only tangent in III, only cosine in IV. So tangent is negative in II and IV, and sine is positive in I and II.'
  - do: Write tan t = [[y|x]] = [[2|−1]], so y = 2 and x = −1.
    because: 'A whole number is itself over 1, so −2 = [[−2|1]]. In Quadrant II the height is positive and the sideways distance negative, so the minus sign moves to the bottom: [[2|−1]] is still −2.'
  - do: 'Find r: r² = (−1)² + 2² = 1 + 4 = 5, so r = √{5}.'
    because: This finds the distance from the center to the point. A distance takes the positive root, and (√{5})² = 5 confirms it.
  - do: sin t = [[y|r]] = [[2|√{5}]] and cos t = [[x|r]] = −[[1|√{5}]].
    because: You may leave the roots in the bottoms here, because they multiply away in the next step.
  - do: sin 2t = 2 · [[2|√{5}]] · (−[[1|√{5}]]) = −[[4|5]].
    because: 'Tops: 2 · 2 · 1 = 4. Bottoms: √{5} · √{5} = 5. One negative factor makes the product negative.'
  - do: cos 2t = (−[[1|√{5}]])² − ([[2|√{5}]])² = [[1|5]] − [[4|5]] = −[[3|5]].
    because: Each square turns the root in the bottom into 5 and removes the minus sign.
  a: |-
    sin 2t = −[[4|5]]
    cos 2t = −[[3|5]]
  check: 'A second way, with the double-angle formula for tangent: tan 2t = [[2 tan t|1 − tan² t]] = [[2 · (−2)|1 − 4]] = [[−4|−3]] = [[4|3]]. The answers give the same tangent: tan 2t = [[sin 2t|cos 2t]] = (−[[4|5]]) ÷ (−[[3|5]]) = [[4|5]] · [[5|3]] = [[20|15]] = [[4|3]]. Sizes: [[16|25]] + [[9|25]] = 1.'
  visuals:
  - kind: point_r
    params:
      x: -1
      "y": 2
    caption: The point (−1, 2) sits up and to the left, in Quadrant II, at distance r = √{5} from the center.
  - kind: explorer
    name: quadrant-picker
    params: {}
    caption: 'Practice the first move of this rung: two sign clues, one quadrant.'
  id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/ladder/rung-6-a-tangent-a-sign-clue-and-roots-that-cancel
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/flash/given-sin-t-7-25-why
  q: Given sin t = [[7|25]], why do you need the quadrant before you can find sin 2t?
  a: |-
    The value fixes only the lengths of the reference triangle, like a ladder 25 feet long with its top 7 feet up: the foot stands 24 feet from the wall, but on which side?
    x² = 25² − 7² = 576 allows x = 24 or x = −24, and the quadrant picks the side. So sin 2t = 2 · [[7|25]] · [[24|25]] = [[336|625]] in Quadrant I, but −[[336|625]] in Quadrant II.
- id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/flash/if-sin-t-3-5-and
  q: If sin t = [[20|29]] and t is in Quadrant II, what are sin 2t and cos 2t?
  a: |-
    x² = 29² − 20² = 841 − 400 = 441, so x = 21 or x = −21. Quadrant II is left of the y-axis, so x = −21 and cos t = −[[21|29]].
    sin 2t = 2 · [[20|29]] · (−[[21|29]]) = −[[840|841]]
    cos 2t = [[441|841]] − [[400|841]] = [[41|841]]
- id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/flash/if-cos-t-8-17-and
  q: If cos t = −[[8|17]] and t is in Quadrant III, what are sin 2t and cos 2t?
  a: |-
    The minus goes on x, never on r: x = −8 and r = 17. y² = 17² − 8² = 225, so y = 15 or y = −15. Quadrant III is below the x-axis, so y = −15 and sin t = −[[15|17]].
    sin 2t = 2 · (−[[15|17]]) · (−[[8|17]]) = [[240|289]]
    cos 2t = [[64|289]] − [[225|289]] = −[[161|289]]
- id: trigonometry/double-angle-and-half-angle-formulas/finding-sin-2t-and-cos-2t-from-one-value-and-a-quadrant/flash/you-gave-the-new-leg-the
  q: You gave the new leg the wrong sign. Which answer comes out wrong, and which check catches it?
  a: |-
    Only sin 2t, whose sign flips. cos 2t uses only squares, so it stays right.
    The sign of sin 2t catches it: sin 2t is positive for t in Quadrant I or III, where sin t and cos t share a sign, and negative in Quadrant II or IV. The check (sin 2t)² + (cos 2t)² = 1 uses squares too, so it misses the mistake.
```
