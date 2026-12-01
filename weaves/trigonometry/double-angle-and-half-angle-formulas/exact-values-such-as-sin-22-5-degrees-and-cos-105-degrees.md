---
id: d9cb9ca4-8a71-5db9-91b1-ab89a81bcccd
slug: exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees
title: Exact values such as sin 22.5 degrees and cos 105 degrees
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exact values such as sin 22.5 degrees and cos 105 degrees

## In plain words

Your table of special angles has 30°, 45°, 60° and their partners around the circle, like 135° and 210°, but it does not have 22.5° or 105°. Here is the move: double them. Doubling 22.5° gives 45°, and doubling 105° gives 210°, and both of those are in the table. The half-angle formula takes the cosine of the double and gives back the sine or cosine of the half. It works like a friend giving directions who tells you the store is two blocks away but forgets to say which way. You find the way yourself by looking at where the half angle points on the circle. Left of the vertical axis means the cosine is negative. Below the horizontal axis means the sine is negative.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'Double it: t = 2θ, an angle whose cosine you know'
  - 'Sign it: from the quadrant of θ, not of t'
  - 'Look it up: cos t, with the sign of t''s quadrant'
  - sin θ = ±√{[[1 − cos t|2]]}
  - cos θ = ±√{[[1 + cos t|2]]}
  - 'Tidy it: 1 = [[2|2]], ÷ 2 makes the bottom 4, √{4} = 2'
caption: 'The four moves on one card: double it, sign it, look it up, tidy it.'
```

## Why it works

The special angles are the ones whose cosines you know exactly, from the 30-60-90 and 45-45-90 triangles. The half-angle formula needs nothing but the cosine of the double, so it reaches every angle whose double is special. The answer comes out as a nested radical because that cosine, like [[√{2}|2]], already holds a root and the formula takes one more. The formula comes from sin²([[t|2]]) = [[1 − cos t|2]], and squaring erases signs: 0.26 and −0.26 both square to 0.0676. So the root gives only the size, and the quadrant of the half angle gives back the sign.

## The rule

For an angle θ whose double t = 2θ is a special angle:
sin θ = ±√{[[1 − cos t|2]]} and cos θ = ±√{[[1 + cos t|2]]}, with the sign that sin θ or cos θ has in the quadrant of θ itself, not of t.

## How to do it

1. Double the angle you want, θ, to get t = 2θ. Check that t is a special angle, a multiple of 30° or 45°. If t is more than 360°, take away 360° only to look up its cosine.
2. Choose the sign from the quadrant of **θ itself**, not of t, and write it down before any arithmetic.
3. Look up cos t exactly: find the reference angle, take the value from the special triangle, and give it the sign of t's quadrant.
4. Put cos t into the form: sin θ uses √{[[1 − cos t|2]]} and cos θ uses √{[[1 + cos t|2]]}.
5. Simplify: write 1 as [[2|2]] and combine, divide by 2 by doubling the bottom to 4, then take √{4} = 2 out of the bottom. The top keeps its root, so the answer is a nested radical, a root with another root inside, such as [[√{2 − √{2}}|2]]. Put the sign in front.
6. Check: compare decimals with a calculator, or run the answer back through a double-angle formula or a sum formula.

## Table

```quarry-table
head:
- Angle θ
- Double t = 2θ
- cos t
- θ is in
- sin θ
- cos θ
rows:
- - "15° = [[π|12]]"
  - "30°"
  - '[[√{3}|2]]'
  - quadrant I
  - '[[√{2 − √{3}}|2]]'
  - '[[√{2 + √{3}}|2]]'
- - "22.5° = [[π|8]]"
  - "45°"
  - '[[√{2}|2]]'
  - quadrant I
  - '[[√{2 − √{2}}|2]]'
  - '[[√{2 + √{2}}|2]]'
- - "67.5° = [[3π|8]]"
  - "135°"
  - −[[√{2}|2]]
  - quadrant I
  - '[[√{2 + √{2}}|2]]'
  - '[[√{2 − √{2}}|2]]'
- - "75° = [[5π|12]]"
  - "150°"
  - −[[√{3}|2]]
  - quadrant I
  - '[[√{2 + √{3}}|2]]'
  - '[[√{2 − √{3}}|2]]'
- - "105° = [[7π|12]]"
  - "210°"
  - −[[√{3}|2]]
  - quadrant II
  - '[[√{2 + √{3}}|2]]'
  - −[[√{2 − √{3}}|2]]
- - "112.5° = [[5π|8]]"
  - "225°"
  - −[[√{2}|2]]
  - quadrant II
  - '[[√{2 + √{2}}|2]]'
  - −[[√{2 − √{2}}|2]]
- - "157.5° = [[7π|8]]"
  - "315°"
  - '[[√{2}|2]]'
  - quadrant II
  - '[[√{2 − √{2}}|2]]'
  - −[[√{2 + √{2}}|2]]
- - "165° = [[11π|12]]"
  - "330°"
  - '[[√{3}|2]]'
  - quadrant II
  - '[[√{2 − √{3}}|2]]'
  - −[[√{2 + √{3}}|2]]
```

## Worked example

```quarry-example
title: sin 22.5° from its double, 45°
q: Find the exact value of sin 22.5°.
steps:
- do: 'Say what it asks: the height (y) of the point at 22.5° on the unit circle, written with roots instead of a rounded decimal.'
  because: Sine is the y of the point, and exact means no rounding.
- do: 'Double the angle: 2 × 22.5° = 45°. So 22.5° = [[45°|2]], and t = 45°.'
  because: "22.5° is not a special angle, but 45° is, and the half-angle formula needs only the cosine of the double."
- do: 'Choose the sign now: 0° < 22.5° < 90°, so the point is in quadrant I, above the horizontal axis. The sign is +.'
  because: The sign belongs to 22.5°, the angle we want, and in quadrant I every value is positive.
- do: Look up cos 45° = [[√{2}|2]].
  because: The 45-45-90 triangle has sides 1, 1 and √{2}, so cos 45° = [[1|√{2}]] = [[√{2}|2]], and 45° is in quadrant I, so the value is positive.
- do: 'Use the sine form and put the value in: sin 22.5° = +√{[[1 − cos 45°|2]]}, and its top is 1 − [[√{2}|2]].'
  because: We want a sine, and the sine form is the one with 1 − cos t.
- do: 'Write 1 as [[2|2]] and combine: [[2|2]] − [[√{2}|2]] = [[2 − √{2}|2]].'
  because: Fractions with the same bottom combine by combining their tops.
- do: 'Divide by 2: [[2 − √{2}|2]] ÷ 2 = [[2 − √{2}|4]].'
  because: Dividing a fraction by 2 doubles its bottom.
- do: 'Take the root of the top and of the bottom: √{[[2 − √{2}|4]]} = [[√{2 − √{2}}|√{4}]] = [[√{2 − √{2}}|2]].'
  because: The root of a fraction is the root of the top over the root of the bottom, and √{4} = 2. The top's root stays whole, because a root does not split across a minus.
- do: 'Put the sign chosen earlier in front: sin 22.5° = +[[√{2 − √{2}}|2]].'
  because: The root gave the size; the quadrant gave the direction, and here it is plus.
a: |-
  sin 22.5° = [[√{2 − √{2}}|2]] (exact)
  sin 22.5° ≈ 0.3827 (rounded to four places)
check: 'Run the answer back through the double-angle formula cos 2t = 1 − 2 sin² t with t = 22.5°. Squaring a root gives back what is inside, and 2² = 4, so sin² 22.5° = [[2 − √{2}|4]]. Then 1 − 2 × [[2 − √{2}|4]] = 1 − [[2 − √{2}|2]] = [[2 − (2 − √{2})|2]] = [[√{2}|2]], which is cos 45°, as it must be. A calculator agrees too: sin 22.5° ≈ 0.3827, and √{2 − 1.4142} ÷ 2 = √{0.5858} ÷ 2 ≈ 0.7654 ÷ 2 ≈ 0.3827.'
visual:
  kind: unit_circle
  params:
    deg: 22.5
    label: P
  caption: The point at 22.5° is in quadrant I, above the horizontal axis, so its height, sin 22.5°, is positive.
id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/example
```

## The trap

Taking the sign from the doubled angle instead of **the angle you want**. For cos 67.5°, the double, 135°, is in quadrant II, where cosine is negative, so a minus in front is tempting. But the question is about 67.5°, which is in quadrant I, where every value is positive: cos 67.5° = +[[√{2 − √{2}}|2]]. The negative cos 135° belongs inside the root, not in front. To avoid the mistake, sketch the angle you want before any arithmetic, decide its sign, and write that sign in front of the root right away.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Cut a full turn into 16 equal slices. Each slice is 22.5°, because 360° ÷ 16 = 22.5°. Two slices make 45°, a special angle, so one slice is half of a special angle. The point at the end of one slice sits low and to the right, in quadrant I, so its height, sin 22.5°, is positive and fairly small. The formula's answer, about 0.383, fits that picture.
  visual:
    kind: wedges
    params:
      total: 16
      count: 2
      unit: "22.5°"
    caption: Two of the 16 equal slices make 45°, so one slice, 22.5°, is half of a special angle.
- label: As a story
  text: 'A friend on the phone tells you the store is about 0.26 miles from the corner, but not which way. Your map shows it is to the west. The half-angle formula is the friend: for cos 105° it gives the size, [[√{2 − √{3}}|2]] ≈ 0.26. The unit circle is the map: the point at 105° is left of the vertical axis, on the west side, so the answer is negative, about −0.26.'
- label: With small numbers first
  text: Try the moves where you already know the answer. The angle 30° is half of 60°. Then 1 − cos 60° = 1 − [[1|2]] = [[1|2]], dividing by 2 gives [[1|4]], and √{[[1|4]]} = [[1|2]]. That is sin 30°, the value you know from the 30-60-90 triangle. The same moves on 22.5° give [[√{2 − √{2}}|2]]; the only new thing is a root left inside the top.
- label: As a rule of thumb
  text: 'Not on the list? Double it. If the double is on the list, the half-angle formula finishes the job, and the quadrant of the half picks the sign. If the double is not on the list either, double again: 7.5° doubles to 15° and then to 30°, so two half-angle steps reach it. An angle such as 20°, whose doubles 40°, 80°, 160° and on never land on the list, gets no exact value this way.'
```

## Ways to say and write it

```quarry-forms
words: 'Say it: the sine of twenty-two and a half degrees is the square root of two minus root two, all over two; the cosine of one hundred five degrees is minus the square root of two minus root three, all over two.'
sentence: The exact value of sin 22.5° is the square root of the number 2 − √{2}, divided by 2. It comes from the half-angle formula with the double, 45°, and it takes the plus sign because 22.5° is in quadrant I.
math:
- sin 22.5° = sin([[45°|2]]) = +√{[[1 − cos 45°|2]]}
- sin 22.5° = [[√{2 − √{2}}|2]]
- sin([[π|8]]) = [[√{2 − √{2}}|2]] (the same angle in radians)
- cos 105° = −√{[[1 + cos 210°|2]]} = −[[√{2 − √{3}}|2]]
- sin 22.5° ≈ 0.3827 and cos 105° ≈ −0.2588 (rounded)
analogy: 'Like directions from a friend who knows how far but not which way: the formula gives the size, and the picture of the half angle gives plus or minus.'
visual:
  kind: unit_circle
  params:
    deg: 105
    label: P
  caption: The point at 105° is left of the vertical axis, so cos 105°, its x, is negative, and the half-angle answer gets a minus sign.
```

## Strategy

```quarry-strategy
title: Exact value at half of a special angle
steps:
- 'Say what is asked: which function (sine, cosine or tangent) at which angle θ.'
- Double θ to get t. This turns an angle you cannot look up into one you can.
- Decide the sign from θ's own quadrant with All Students Take Calculus, and write it down. This puts back the sign that squaring erased.
- Look up cos t with its sign from t's quadrant. It is the only table value the sine and cosine forms need.
- 'Put cos t into the form for your function: 1 − cos t for sine, 1 + cos t for cosine, over 2, under a root.'
- Simplify the inside to one fraction over 4, then take √{4} = 2 out of the bottom and put the sign in front.
- Check with a decimal or a second route.
flow:
- ask: Is θ itself a special angle (a multiple of 30° or 45°)?
  "yes": Look it up; no formula needed.
  "no": Go on.
- ask: Is 2θ a special angle?
  "yes": Call it t and go on.
  "no": 'One step of this method gives no exact value. Double again: if 4θ is special, as for 7.5° (doubles 15° and 30°), find cos 2θ with one half-angle step, then take a second step for θ. If no double ever lands on a special angle, as for 20° (40°, 80°, 160° and on), stop: this method gives no exact value.'
- ask: Is t more than 360°?
  "yes": Take away 360° to look up cos t, but keep θ itself for the sign.
  "no": Go on.
- ask: Is your function positive in θ's quadrant (All Students Take Calculus)?
  "yes": The sign in front is +.
  "no": The sign in front is −.
- ask: Do you want the sine?
  "yes": Use √{[[1 − cos t|2]]} with that sign.
  "no": For cosine use √{[[1 + cos t|2]]} with that sign. For tangent use [[1 − cos t|sin t]], which brings its own sign.
```

## Common mistakes

```quarry-counter
- wrong: sin 22.5° = [[1|2]] × sin 45° = [[√{2}|4]] ≈ 0.354, because 22.5° is half of 45°.
  why: 'Halving the angle does not halve the value. The height of the point does not grow in step with the angle: sin 90° = 1, but sin 45°, at half of 90°, is about 0.707, not 0.5.'
  right: 'Use the formula: sin 22.5° = √{[[1 − cos 45°|2]]} = [[√{2 − √{2}}|2]] ≈ 0.383.'
- wrong: sin 112.5° = −[[√{2 + √{2}}|2]], because the double, 225°, is in quadrant III, where sine is negative.
  why: The sign belongs to the angle you want. 112.5° is in quadrant II, above the horizontal axis, where sine is positive.
  right: sin 112.5° = +[[√{2 + √{2}}|2]] ≈ 0.924.
- wrong: cos 105° = [[√{2 − √{3}}|2]] ≈ 0.259, with no sign chosen.
  why: A square root is never negative, so the root alone cannot describe a point left of the vertical axis. The ± in the formula is a choice you have to make.
  right: "105° is in quadrant II, where cosine is negative: cos 105° = −[[√{2 − √{3}}|2]] ≈ −0.259."
- wrong: "1 − [[√{2}|2]] = [[1 − √{2}|2]]"
  why: The 1 is a whole, not a half. [[1 − √{2}|2]] is about −0.207, but 1 − [[√{2}|2]] is about 0.293.
  right: 'Write 1 as [[2|2]] first: [[2|2]] − [[√{2}|2]] = [[2 − √{2}|2]].'
- wrong: √{[[2 − √{2}|4]]} = [[2 − √{2}|2]], with the root taken on the bottom only.
  why: The root covers the whole fraction, top and bottom. [[2 − √{2}|2]] is about 0.293, but the true value is about 0.383.
  right: 'Root both parts: [[√{2 − √{2}}|√{4}]] = [[√{2 − √{2}}|2]]. Keep the top''s root whole, since a root does not split across a minus: √{25 − 16} = 3, but √{25} − √{16} = 1.'
- wrong: sin 22.5° = √{[[1 − cos 22.5°|2]]}, with the angle you want inside the cosine.
  why: That gives the sine of half of 22.5°, which is 11.25°, and it needs cos 22.5°, which you do not know.
  right: 'Put the double inside: sin 22.5° = √{[[1 − cos 45°|2]]}.'
- wrong: Finding sin 20° exactly as half of 40°.
  why: The method needs the cosine of the double exactly, and cos 40° is not one of the special values, so the formula leaves you stuck at cos 40°.
  right: Use the method when the double is special. Halves of the multiples of 30° and 45° are the multiples of 15° and 22.5°, such as 15°, 22.5°, 67.5°, 105° and 165°.
```

## Tips

- Memory device, four moves said out loud: double it, sign it, look it up, tidy it.
- Two signs, two quadrants. The sign of cos t comes from t's quadrant and goes inside the root: cos 135° = −[[√{2}|2]] makes the inside 1 − [[√{2}|2]]. The sign in front comes from θ's quadrant: 67.5° is in quadrant I, so +.
- Forgot which form has the minus? Test t = 0°: sin 0° = 0 and √{[[1 − 1|2]]} = 0, so sine goes with 1 − cos t; cos 0° = 1 and √{[[1 + 1|2]]} = 1, so cosine goes with 1 + cos t.
- Write the sign in front of the root as soon as you decide it. The arithmetic is long, and the sign is what gets lost at the end.
- When the angle is not special itself but its double is, every sine or cosine one step of this method gives has the shape ±[[√{2 ± √{2}}|2]] (the double is 45°, 135°, 225° or 315°, give or take full turns) or ±[[√{2 ± √{3}}|2]] (the double is 30°, 150°, 210° or 330°, give or take full turns). A different shape after one step means a slip; a second step, as for 7.5°, nests one more root: sin 7.5° = [[√{2 − √{2 + √{3}}}|2]].
- Size check from the picture: the four sizes are [[√{2 − √{3}}|2]] ≈ 0.259, [[√{2 − √{2}}|2]] ≈ 0.383, [[√{2 + √{2}}|2]] ≈ 0.924 and [[√{2 + √{3}}|2]] ≈ 0.966. A point close to the horizontal axis has a sine near 0 and a cosine near 1 or −1.
- Check with a calculator in degree mode, or radian mode for angles written with π. A swapped plus and minus inside the root moves the answer from about 0.383 to about 0.924, so the decimals catch it.
- Do not memorize the table of half angles. Look it up, or rebuild any row with the four moves.

## Reminders

```quarry-remind
- skill: The half-angle formulas
  text: 'sin([[t|2]]) = ±√{[[1 − cos t|2]]} and cos([[t|2]]) = ±√{[[1 + cos t|2]]}, with the sign from where [[t|2]] points. Tiny example: sin 30° = √{[[1 − cos 60°|2]]} = √{[[1|4]]} = [[1|2]].'
- skill: The tangent half-angle form
  text: 'tan([[t|2]]) = [[1 − cos t|sin t]], with no sign to choose. Tiny example: t = 90° gives [[1 − 0|1]] = 1, and tan 45° = 1.'
- skill: Exact values at special angles
  text: 'Find the reference angle, take the triangle value, attach the quadrant''s sign: 210° has reference angle 30° and lies in quadrant III, so cos 210° = −[[√{3}|2]].'
- skill: Signs by quadrant
  text: 'All Students Take Calculus: in quadrant I all are positive, in II only sine, in III only tangent, in IV only cosine. So cos 105° < 0 and sin 105° > 0.'
- skill: Coterminal angles
  text: 'Adding or taking away 360° lands on the same point, so the values match: cos 390° = cos 30° = [[√{3}|2]].'
- skill: Radians and degrees
  text: π radians = 180°, so [[π|12]] = 15° and [[5π|12]] = 75°.
- skill: Writing 1 as a fraction
  text: 'To combine 1 with halves, write 1 = [[2|2]]: 1 − [[√{3}|2]] = [[2 − √{3}|2]].'
- skill: Signed numbers
  text: 'Adding a negative subtracts, and taking away a negative adds: 1 + (−[[√{2}|2]]) = 1 − [[√{2}|2]], and 1 − (−[[√{2}|2]]) = 1 + [[√{2}|2]].'
- skill: Dividing a fraction by 2
  text: 'Dividing by 2 doubles the bottom: [[3|2]] ÷ 2 = [[3|4]].'
- skill: Dividing by a fraction
  text: 'Multiply by its flip: [[3|2]] ÷ [[5|2]] = [[3|2]] × [[2|5]] = [[3|5]].'
- skill: Square root of a fraction
  text: 'Take the root of the top and of the bottom: √{[[3|4]]} = [[√{3}|√{4}]] = [[√{3}|2]].'
- skill: Rationalizing
  text: 'Multiply top and bottom by the root: [[1|√{2}]] = [[1 × √{2}|√{2} × √{2}]] = [[√{2}|2]].'
- skill: The sum formulas
  text: 'sin(a + b) = sin a cos b + cos a sin b and cos(a + b) = cos a cos b − sin a sin b. Tiny example: sin(30° + 60°) = [[1|2]] · [[1|2]] + [[√{3}|2]] · [[√{3}|2]] = [[1|4]] + [[3|4]] = 1 = sin 90°.'
- skill: The double-angle formula for cosine
  text: 'cos 2t = 1 − 2 sin² t. Tiny example: t = 30° gives 1 − 2 × [[1|4]] = [[1|2]], which is cos 60°.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: an angle you already know (cos 30°)'
  q: Use the half-angle formula to find cos 30°, and compare with the value you already know.
  steps:
  - do: 'Say what it asks: find the x of the point at 30° with the formula, then see whether it matches the special-triangle value.'
    because: Testing the formula where we know the answer shows that it works before we trust it on new angles.
  - do: 'Double: 2 × 30° = 60°, so t = 60°.'
    because: The formula needs the cosine of the double, and 60° is a special angle.
  - do: 'Sign first: 30° is in quadrant I. The sign is +.'
    because: Every value is positive in quadrant I.
  - do: Look up cos 60° = [[1|2]].
    because: In the 30-60-90 triangle the side next to 60° is 1 and the longest side is 2.
  - do: 'Cosine form: 1 + cos 60° = 1 + [[1|2]] = [[2|2]] + [[1|2]] = [[3|2]].'
    because: Cosine uses 1 + cos t, and writing 1 as [[2|2]] makes the bottoms match, so the tops add.
  - do: 'Divide by 2: [[3|2]] ÷ 2 = [[3|4]].'
    because: Dividing by 2 doubles the bottom.
  - do: 'Take the root and put + in front: √{[[3|4]]} = [[√{3}|√{4}]] = [[√{3}|2]].'
    because: Root of the top over root of the bottom, and √{4} = 2.
  a: cos 30° = [[√{3}|2]]
  check: 'The 30-60-90 triangle has sides 1, √{3} and 2, with √{3} next to the 30° angle, so cos 30° = [[√{3}|2]]: the same value. The formula passed a test where we knew the answer.'
  visual:
    kind: special_triangles
    params: {}
    caption: In the 30-60-90 triangle the side next to 30° is √{3} and the longest side is 2, so cos 30° = [[√{3}|2]].
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-1-almost-trivial-an-angle-you-already-know-cos-30
- title: 'rung 2: the double has a negative cosine (cos 67.5°)'
  q: Find the exact value of cos 67.5°.
  steps:
  - do: 'Say what it asks: the x of the point at 67.5°, written exactly.'
    because: Cosine is the x of the point on the unit circle.
  - do: 'Double: 2 × 67.5° = 135°, so t = 135°.'
    because: "135° is a special angle; 67.5° is not."
  - do: 'Sign first: 0° < 67.5° < 90°, so 67.5° is in quadrant I. The sign is +.'
    because: The sign comes from 67.5°, the angle we want, not from 135°.
  - do: Look up cos 135° = −[[√{2}|2]].
    because: "135° is in quadrant II with reference angle 180° − 135° = 45°, and x is negative in quadrant II."
  - do: 'Cosine form: 1 + cos 135° = 1 + (−[[√{2}|2]]) = 1 − [[√{2}|2]] = [[2 − √{2}|2]].'
    because: Adding a negative subtracts, and writing 1 as [[2|2]] lets the tops combine.
  - do: 'Divide by 2 to get [[2 − √{2}|4]], then take the root: [[√{2 − √{2}}|2]]. With the plus sign, cos 67.5° = [[√{2 − √{2}}|2]].'
    because: Dividing by 2 doubles the bottom, and √{4} = 2. The negative cos 135° made the inside small, but it did not make the answer negative.
  a: |-
    cos 67.5° = [[√{2 − √{2}}|2]]
    cos 67.5° ≈ 0.3827 (rounded)
  check: "67.5° and 22.5° add to 90°, so they are the two sharp angles of one right triangle, and the side next to the 67.5° angle is the side across from the 22.5° angle. So cos 67.5° = sin 22.5°, which the worked example found to be [[√{2 − √{2}}|2]]. A calculator also gives cos 67.5° ≈ 0.3827."
  visual:
    kind: split
    params:
      total: 90
      first: 22.5
      labels:
      - "22.5°"
      - "67.5°"
    caption: "22.5° and 67.5° fill a right angle together, so the cosine of one is the sine of the other."
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-2-the-double-has-a-negative-cosine-cos-67-5
- title: 'rung 3: the answer needs a minus sign (cos 105°)'
  q: Find the exact value of cos 105°.
  steps:
  - do: 'Say what it asks: the x of the point at 105°, written exactly.'
    because: Cosine is the x of the point on the unit circle.
  - do: 'Double: 2 × 105° = 210°, so t = 210°.'
    because: "210° is a special angle (reference angle 30°); 105° is not."
  - do: 'Sign first: 90° < 105° < 180°, so 105° is in quadrant II, left of the vertical axis. The sign is −.'
    because: In quadrant II only sine is positive, so cosine is negative.
  - do: Look up cos 210° = −[[√{3}|2]].
    because: "210° is in quadrant III with reference angle 210° − 180° = 30°, cos 30° = [[√{3}|2]], and x is negative in quadrant III."
  - do: 'Cosine form: 1 + cos 210° = 1 − [[√{3}|2]] = [[2|2]] − [[√{3}|2]] = [[2 − √{3}|2]].'
    because: Adding a negative subtracts, and 1 = [[2|2]].
  - do: 'Divide by 2: [[2 − √{3}|4]]. Take the root: √{[[2 − √{3}|4]]} = [[√{2 − √{3}}|2]].'
    because: Dividing by 2 doubles the bottom, and √{4} = 2.
  - do: 'Put the sign in front: cos 105° = −[[√{2 − √{3}}|2]].'
    because: The root gave only the size; the quadrant gave the direction.
  a: |-
    cos 105° = −[[√{2 − √{3}}|2]]
    cos 105° ≈ −0.2588 (rounded)
  check: 'A second route, the sum formula for cosine: 105° = 60° + 45°, so cos 105° = cos 60° cos 45° − sin 60° sin 45° = [[1|2]] · [[√{2}|2]] − [[√{3}|2]] · [[√{2}|2]] = [[√{2} − √{6}|4]] (since √{3} · √{2} = √{6}) ≈ [[1.4142 − 2.4495|4]] ≈ −0.2588. The half-angle answer: √{2 − 1.7321} = √{0.2679} ≈ 0.5176, and −0.5176 ÷ 2 = −0.2588. Same number, and both are negative.'
  visual:
    kind: explorer
    name: exact-chain
    params:
      fn: cos
      deg: 210
    caption: 'The chain for cos 210°: quadrant III, reference angle 30°, table value [[√{3}|2]], sign negative.'
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-3-the-answer-needs-a-minus-sign-cos-105
- title: 'rung 4: taking away a negative, and a misleading double (sin 112.5°)'
  q: Find the exact value of sin 112.5°.
  steps:
  - do: 'Say what it asks: the height (y) of the point at 112.5°, written exactly.'
    because: Sine is the y of the point on the unit circle.
  - do: 'Double: 2 × 112.5° = 225°, so t = 225°.'
    because: "225° is a special angle (reference angle 45°)."
  - do: 'Sign first: 90° < 112.5° < 180°, so 112.5° is in quadrant II, above the horizontal axis. The sign is +.'
    because: Sine is positive in quadrant II. The double, 225°, is in quadrant III, where sine is negative, but 225° is not the angle we want.
  - do: Look up cos 225° = −[[√{2}|2]].
    because: "225° is in quadrant III with reference angle 225° − 180° = 45°, and x is negative there."
  - do: 'Sine form: 1 − cos 225° = 1 − (−[[√{2}|2]]) = 1 + [[√{2}|2]] = [[2 + √{2}|2]].'
    because: Taking away a negative adds, and 1 = [[2|2]].
  - do: 'Divide by 2: [[2 + √{2}|4]]. Take the root and put + in front: sin 112.5° = [[√{2 + √{2}}|2]].'
    because: Dividing by 2 doubles the bottom, √{4} = 2, and the sign is the one chosen above.
  a: |-
    sin 112.5° = [[√{2 + √{2}}|2]]
    sin 112.5° ≈ 0.9239 (rounded)
  check: 'A second route, the sum formula for sine: 112.5° = 90° + 22.5°, so sin 112.5° = sin 90° cos 22.5° + cos 90° sin 22.5° = 1 · cos 22.5° + 0 · sin 22.5° = cos 22.5°. The cosine form gives cos 22.5° = √{[[1 + cos 45°|2]]} = √{[[2 + √{2}|4]]} = [[√{2 + √{2}}|2]], the same. A calculator gives sin 112.5° ≈ 0.9239.'
  visual:
    kind: unit_circle
    params:
      deg: 112.5
      label: P
    caption: The point at 112.5° is above the horizontal axis, so its height, sin 112.5°, is positive, whatever quadrant the double is in.
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-4-taking-away-a-negative-and-a-misleading-double-sin-112-5
- title: 'rung 5: the same moves in radians (cos [[5π|12]])'
  q: Find the exact value of cos([[5π|12]]).
  steps:
  - do: 'Say what it asks: the x of the point at [[5π|12]] radians, written exactly.'
    because: Radians measure the same turns as degrees, with π radians = 180°.
  - do: 'Double: 2 × [[5π|12]] = [[10π|12]] = [[5π|6]], so t = [[5π|6]].'
    because: Doubling multiplies the top by 2, and dividing the top and bottom of [[10π|12]] by 2 gives [[5π|6]], which is 150°, a special angle.
  - do: 'Sign first: [[π|2]] = [[6π|12]], and [[5π|12]] < [[6π|12]], so [[5π|12]] is in quadrant I. The sign is +.'
    because: 'Writing [[π|2]] with bottom 12 lets us compare tops: 5 < 6, so the angle stops short of a quarter turn.'
  - do: Look up cos([[5π|6]]) = −[[√{3}|2]].
    because: '[[5π|6]] is in quadrant II with reference angle π − [[5π|6]] = [[π|6]], which is 30°, and x is negative in quadrant II.'
  - do: 'Cosine form: 1 + cos([[5π|6]]) = 1 − [[√{3}|2]] = [[2 − √{3}|2]], and dividing by 2 gives [[2 − √{3}|4]].'
    because: Adding a negative subtracts, 1 = [[2|2]], and dividing by 2 doubles the bottom.
  - do: 'Take the root and put + in front: cos([[5π|12]]) = [[√{2 − √{3}}|2]].'
    because: √{4} = 2, and the sign chosen above is +.
  a: |-
    cos([[5π|12]]) = [[√{2 − √{3}}|2]]
    cos([[5π|12]]) ≈ 0.2588 (rounded)
  check: 'In degrees, [[5π|12]] = 5 × 15° = 75°. The points at 75° and 105° are mirror images across the vertical axis, because 75° + 105° = 180°, so their x''s are opposites: cos 75° = −cos 105° = −(−[[√{2 − √{3}}|2]]) = [[√{2 − √{3}}|2]], matching rung 3. A calculator in radian mode also gives about 0.2588.'
  visual:
    kind: wedges
    params:
      total: 24
      count: 5
      unit: '[[π|12]]'
    caption: Five slices of [[π|12]] make [[5π|12]], one slice short of the quarter turn [[6π|12]] = [[π|2]], so the angle is in quadrant I.
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-5-the-same-moves-in-radians-cos-5-12
- title: 'rung 6: the double passes a full turn (sin 195°)'
  q: Find the exact value of sin 195°.
  steps:
  - do: 'Say what it asks: the height (y) of the point at 195°, written exactly.'
    because: Sine is the y of the point on the unit circle.
  - do: 'Double: 2 × 195° = 390°, so t = 390°.'
    because: The formula works for any angle t, and 390° is one full turn (360°) plus 30°.
  - do: 'Sign first, from 195° itself: 180° < 195° < 270°, so 195° is in quadrant III, below the horizontal axis. The sign is −.'
    because: 'The sign belongs to the angle we want. Do not shrink first: 390° − 360° = 30°, and half of 30° is 15°, a different point, in quadrant I, which would give the wrong sign.'
  - do: Look up cos 390° = cos 30° = [[√{3}|2]].
    because: "390° and 30° end at the same point, so they share every value. Dropping a full turn is fine for looking up cos t."
  - do: 'Sine form: 1 − cos 390° = 1 − [[√{3}|2]] = [[2 − √{3}|2]], and dividing by 2 gives [[2 − √{3}|4]].'
    because: "1 = [[2|2]], and dividing by 2 doubles the bottom."
  - do: 'Take the root and put − in front: sin 195° = −[[√{2 − √{3}}|2]].'
    because: √{4} = 2, and the sign chosen above is −.
  a: |-
    sin 195° = −[[√{2 − √{3}}|2]]
    sin 195° ≈ −0.2588 (rounded)
  check: 'A second route: 195° = 180° + 15°, so 195° is in quadrant III with reference angle 15°, and sin 195° = −sin 15°. The sine form with t = 30° gives sin 15° = √{[[1 − cos 30°|2]]} = √{[[2 − √{3}|4]]} = [[√{2 − √{3}}|2]], so sin 195° = −[[√{2 − √{3}}|2]] again. A calculator gives sin 195° ≈ −0.2588.'
  visuals:
  - kind: coterminal
    params:
      a: 30
      b: 390
    caption: "390° and 30° end on the same side, so cos 390° = cos 30°."
  - kind: unit_circle
    params:
      deg: 195
      label: P
    caption: The point at 195° is below the horizontal axis, so sin 195° is negative.
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-6-the-double-passes-a-full-turn-sin-195
- title: 'rung 7: genuinely hard, a tangent with a fraction over a fraction (tan 22.5°)'
  q: Find the exact value of tan 22.5°.
  steps:
  - do: 'Say what it asks: sin 22.5° divided by cos 22.5°, written exactly, with no root left in the bottom.'
    because: Tangent is sine over cosine, and a tidy exact answer has no root in its bottom.
  - do: 'Double: t = 45°. Use the tangent form tan([[t|2]]) = [[1 − cos t|sin t]]: tan 22.5° = [[1 − cos 45°|sin 45°]].'
    because: 'This form has no outer root and no sign to choose, since sin t carries the sign. It comes from [[sin θ|cos θ]] with top and bottom multiplied by 2 sin θ: the top becomes 2 sin² θ = 1 − cos 2θ by the power-reducing formula, and the bottom becomes 2 sin θ cos θ = sin 2θ by the double-angle formula.'
  - do: 'Put in cos 45° = sin 45° = [[√{2}|2]]: the top is 1 − [[√{2}|2]] = [[2 − √{2}|2]] and the bottom is [[√{2}|2]].'
    because: The 45-45-90 triangle gives both values, and 1 = [[2|2]].
  - do: 'Divide: [[2 − √{2}|2]] ÷ [[√{2}|2]] = [[2 − √{2}|2]] × [[2|√{2}]] = [[2 − √{2}|√{2}]].'
    because: Dividing by a fraction is multiplying by its flip, and the 2 on the bottom cancels the 2 on the top.
  - do: 'Split over the single bottom: [[2 − √{2}|√{2}]] = [[2|√{2}]] − [[√{2}|√{2}]] = √{2} − 1.'
    because: A fraction with one bottom splits across a minus on top. [[2|√{2}]] = √{2} because √{2} × √{2} = 2, and [[√{2}|√{2}]] = 1.
  - do: 'Compare with the quadrant: 22.5° is in quadrant I, where tangent is positive, and √{2} − 1 ≈ 0.414 > 0.'
    because: This form chooses the sign by itself; checking it against the quadrant catches slips.
  a: |-
    tan 22.5° = √{2} − 1
    tan 22.5° ≈ 0.4142 (rounded)
  check: 'Divide the two values found earlier: sin 22.5° ≈ 0.3827 (the worked example) and cos 22.5° = [[√{2 + √{2}}|2]] ≈ 0.9239 (the check of rung 4). Then 0.3827 ÷ 0.9239 ≈ 0.4142, and √{2} − 1 ≈ 1.4142 − 1 = 0.4142. A calculator gives tan 22.5° ≈ 0.4142.'
  visual:
    kind: special_triangles
    params: {}
    caption: The 45-45-90 triangle has legs 1 and 1 and longest side √{2}, so sin 45° = cos 45° = [[1|√{2}]] = [[√{2}|2]].
  id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/ladder/rung-7-genuinely-hard-a-tangent-with-a-fraction-over-a-fraction-tan-22-5
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/flash/before-using-the-half-angle-formula-for
  q: Before using the half-angle formula for sin θ or cos θ to get an exact value, what do you check about the double, 2θ?
  a: |-
    Whether you know cos 2θ exactly. In this lesson that means 2θ is a special angle, a multiple of 30° or 45°.
    22.5° passes: 2 × 22.5° = 45°, and cos 45° = [[√{2}|2]].
    20° does not: the formula still holds, but 2 × 20° = 40° is not a special angle, so cos 40° is not a value you know, and the formula gives no simple exact answer.
- id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/flash/using-the-half-angle-formula-what-sign
  q: Using the half-angle formula, what sign goes in front of the root for sin 112.5°?
  a: Plus. 112.5° is in quadrant II, where sine is positive. Its double, 225°, is in quadrant III, where sine is negative, but the sign comes from **the angle you want**, not from its double.
- id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/flash/why-does-the-half-angle-formula-have
  q: Why does the half-angle formula have ± in front of the root?
  a: 'It comes from a square, such as sin²θ = [[1 − cos 2θ|2]], and squaring erases signs: 3 and −3 both square to 9. So the root gives only the size, like a friend who says the store is two blocks away but not which way. The quadrant of θ, the angle you want, gives the sign.'
- id: trigonometry/double-angle-and-half-angle-formulas/exact-values-such-as-sin-22-5-degrees-and-cos-105-degrees/flash/what-is-cos-105-exactly-using
  q: What is cos 105° exactly, using the half-angle formula?
  a: |-
    cos 105° = −[[√{2 − √{3}}|2]] ≈ −0.2588 (rounded)
    Double: 2 × 105° = 210°, and cos 210° = −[[√{3}|2]].
    Inside the root: [[1 + cos 210°|2]] = [[2 − √{3}|4]].
    Sign: minus, because 105° is in quadrant II, where cosine is negative. The minus from cos 210° is a separate one, and it stays inside the root.
```
