---
id: "55e24bd8-28f2-53ec-abc6-55b92fbd3acc"
slug: exact-values-of-angles-such-as-15-degrees-and-75-degrees
title: Exact values of angles such as 15 degrees and 75 degrees
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exact values of angles such as 15 degrees and 75 degrees

## In plain words

Your calculator says sin 15° is about 0.2588. That decimal is rounded: its digits never end. An **exact value** is the true number, written with fractions and square roots, like [[√{3}|2]]. The special-angle table has exact values at 0°, 30°, 45°, 60°, 90° and their partners around the circle, but no row for 15°. So you build the angle from angles you know, the way you pay with the coins in your pocket. To pay 75 cents, you hand over a half dollar and a quarter: 50 + 25. To pay 15 cents with a quarter, you hand it over and get a dime back: 25 − 10. Angles work the same way: 75° = 45° + 30°, and 15° = 45° − 30°.

## Picture

```quarry-visual
kind: split
params:
  total: 75
  first: 45
  labels:
  - "45°"
  - "30°"
caption: A 75° angle is a 45° wedge and a 30° wedge side by side, so sin 75° is sin(45° + 30°).
```

![An angle of 75° split into 45° and 30°.](./assets/diagrams/exact-values-of-angles-such-as-15-degrees-and-75-degrees-picture-1.svg)

## Why it works

The sum formula and the difference formula build the sine or cosine of a + b or a − b out of four numbers: sin a, cos a, sin b and cos b. When a and b are special angles, all four are known exactly, such as [[1|2]] and [[√{2}|2]]. The formula only multiplies them in pairs and adds or subtracts the products, and none of that rounds anything, so the answer is exact too. A rounded decimal would carry a small error into every later step; [[√{6} − √{2}|4]] is the true number. The decimal still has a job: it is the quickest check.

## The rule

If θ = a + b or θ = a − b, where a and b are special angles, the sum formula or the difference formula gives sin θ and cos θ exactly:
sin(a + b) = sin a cos b + cos a sin b and sin(a − b) = sin a cos b − cos a sin b
cos(a + b) = cos a cos b − sin a sin b and cos(a − b) = cos a cos b + sin a sin b

## How to do it

1. Write the angle as a sum or a difference of two special angles, in the order that gives the angle itself (75° = 45° + 30°, 15° = 45° − 30°, −15° = 30° − 45°).
2. Pick the formula that matches the question: sine or cosine, sum or difference.
3. Write down sin a, cos a, sin b and cos b from the special-angle triangles, each with the sign of its quadrant.
4. Substitute the four values into the formula, keeping the sign in the middle.
5. Multiply each pair: tops times tops, bottoms times bottoms, and two roots join under one root.
6. Combine the two products over their common bottom 4, leaving different roots apart.
7. Check: compare the decimal of your answer with a calculator in the right mode, and ask whether the size and sign fit the picture.

## Table

```quarry-table
head:
- Angle
- Radians
- Built from
- sin
- cos
rows:
- - "15°"
  - '[[π|12]]'
  - "45° − 30°"
  - '[[√{6} − √{2}|4]]'
  - '[[√{6} + √{2}|4]]'
- - "75°"
  - '[[5π|12]]'
  - "45° + 30°"
  - '[[√{6} + √{2}|4]]'
  - '[[√{6} − √{2}|4]]'
- - "105°"
  - '[[7π|12]]'
  - "60° + 45°"
  - '[[√{6} + √{2}|4]]'
  - '[[√{2} − √{6}|4]]'
- - "165°"
  - '[[11π|12]]'
  - "120° + 45°"
  - '[[√{6} − √{2}|4]]'
  - −[[√{6} + √{2}|4]]
```

## Worked example

```quarry-example
title: The exact value of sin 15°
q: 'Find the exact value of sin 15°, then check it with a decimal. In plain words: write sin 15° as a number made of fractions and square roots, with nothing rounded, then make sure it agrees with the calculator''s rounded value.'
steps:
- do: Write 15° = 45° − 30°.
  because: "15° is not in the special-angle table, but 45° and 30° are, and 45 − 30 = 15. The larger angle goes first, so the difference is 15° and not −15°."
- do: 'Choose sin(a − b) = sin a cos b − cos a sin b, with a = 45° and b = 30°: sin 15° = sin 45° cos 30° − cos 45° sin 30°.'
  because: The question asks for a sine, and the angle is a difference. Sine mixes the pairs (a sine with a cosine) and keeps the minus sign that sits between the angles.
- do: 'Write the four values: sin 45° = [[√{2}|2]], cos 30° = [[√{3}|2]], cos 45° = [[√{2}|2]], sin 30° = [[1|2]].'
  because: They come from the 45-45-90 and 30-60-90 triangles in the first picture. Both angles are in quadrant I, so all four values are positive.
- do: 'Substitute: sin 15° = [[√{2}|2]] · [[√{3}|2]] − [[√{2}|2]] · [[1|2]].'
  because: Each name in the formula is replaced by its number, and the minus sign between the two products stays.
- do: 'Multiply each pair: [[√{2}|2]] · [[√{3}|2]] = [[√{6}|4]] and [[√{2}|2]] · [[1|2]] = [[√{2}|4]].'
  because: 'To multiply fractions, multiply the tops and multiply the bottoms. Two square roots multiply under one root: √{2} · √{3} = √{6}. Each bottom is 2 · 2 = 4.'
- do: 'Subtract: [[√{6}|4]] − [[√{2}|4]] = [[√{6} − √{2}|4]].'
  because: Both fractions have the bottom 4, so subtract the tops and keep the 4. √{6} and √{2} are different roots, so √{6} − √{2} stays as it is.
a: |-
  sin 15° = [[√{6} − √{2}|4]] (exact)
  sin 15° ≈ 0.2588 (rounded)
check: |-
  Decimal: √{6} ≈ 2.4495 and √{2} ≈ 1.4142, so the top is about 1.0353, and 1.0353 ÷ 4 ≈ 0.2588. A calculator in degree mode gives sin 15° ≈ 0.2588, so the two agree.
  Second build: 15° is also 60° − 45°, and sin 60° cos 45° − cos 60° sin 45° = [[√{3}|2]] · [[√{2}|2]] − [[1|2]] · [[√{2}|2]] = [[√{6}|4]] − [[√{2}|4]], the same exact value.
visuals:
- kind: special_triangles
  params: {}
  caption: 'Every value used here comes from these two triangles: 30° and 60° from the first, 45° from the second.'
- kind: unit_circle
  params:
    deg: 15
  caption: The point at 15° sits low on the circle, so its height, sin 15°, is a small number, about 0.26.
id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/example
```

## The trap

Getting the sign wrong in the cosine formula. cos 15° = cos(45° − 30°) has a plus in the middle: cos 30° cos 45° + sin 30° sin 45° = [[√{6} + √{2}|4]] ≈ 0.9659. Copying the minus from the angles gives [[√{6} − √{2}|4]] ≈ 0.2588, which is cos 75°, not cos 15°. Catch it with a size check: a small angle such as 15° has a cosine close to 1, so its cosine must be the larger of the two numbers.

## Other ways to see it

```quarry-ways
- label: As a story
  text: A door swings open 45°, then the wind pushes it back 30°. It now stands 15° open. You know exactly where a door at 45° points and exactly where a door at 30° points. The difference formula uses those two known positions to find exactly where the 15° door points, without ever measuring it.
- label: As a picture
  text: Draw a 45° wedge. Lay a 30° wedge inside it, along the same starting side. The sliver left over is 15°. For 75°, put the two wedges side by side instead. Every angle in this lesson is two familiar wedges, either side by side (a sum) or one inside the other (a difference).
  visual:
    kind: split
    params:
      total: 45
      first: 30
      labels:
      - "30°"
      - "15°"
    caption: Take a 30° wedge out of 45° and a 15° sliver is left, so 15° = 45° − 30°.
- label: As a rule of thumb
  text: 'For a multiple of 15° between 0° and 360° that is not special, take 45° away. What is left is a multiple of 30°, and those are all special: 75° − 45° = 30°, 105° − 45° = 60°, 165° − 45° = 120°. So 75° = 45° + 30°, 105° = 60° + 45° and 165° = 120° + 45°. The one exception is 15° itself, where taking 45° away drops below 0°; write it the other way round, 15° = 45° − 30°.'
- label: Why the answer stays exact
  text: Each special value is an exact number such as [[1|2]] or [[√{3}|2]]. The formula multiplies two pairs of them and adds or subtracts the products. Multiplying and adding exact numbers keeps them exact, the way [[1|2]] + [[1|3]] is exactly [[5|6]] with nothing rounded. Rounding enters only when an exact value is swapped for a decimal, as a calculator does, which is why the calculator is the check and not the method.
```

## Ways to say and write it

```quarry-forms
words: 'Say: the sine of fifteen degrees is root six minus root two, all over four, because fifteen degrees is forty-five degrees minus thirty degrees.'
sentence: The exact value of sin 15° comes from writing 15° as the difference of the special angles 45° and 30° and using the difference formula for sine.
math:
- "15° = 45° − 30° = 60° − 45°"
- sin 15° = sin(45° − 30°) = [[√{6} − √{2}|4]]
- '[[π|12]] = [[π|3]] − [[π|4]], so sin [[π|12]] = [[√{6} − √{2}|4]]'
- "75° = 45° + 30°, so cos 75° = [[√{6} − √{2}|4]]"
- sin 15° ≈ 0.2588 (a rounded decimal, not the exact value)
analogy: 'Paying 15 cents with a quarter: you hand over 25 cents and get a dime back, so 25 − 10 = 15. You never needed a 15-cent coin.'
visual:
  kind: angle
  params:
    deg: 15
    hi: term
    label: "45° − 30°"
  caption: 'A 15° turn, labeled with its build: a 45° turn with 30° taken back.'
```

## Strategy

```quarry-strategy
title: Finding an exact value at a multiple of 15°
steps:
- 'Add or subtract 360° until the angle lies from 0° to 360°; a full turn changes no sine or cosine. Then look it up: if it is special (0°, 30°, 45°, 60°, 90° or a partner such as 120°, 135° or 210°), read its value with the quadrant sign and stop.'
- 'Otherwise split it into two special angles. Take 45° away: if a special angle above 0° is left, the angle is that angle plus 45°. For 15°, use the difference 45° − 30°, larger angle first.'
- 'Choose the formula: sine or cosine, sum or difference.'
- List sin a, cos a, sin b and cos b, each with the sign of its quadrant.
- Substitute, multiply each pair, and combine the two products over the bottom 4.
- Check the size and sign against the picture, then the decimal against a calculator in the right mode.
flow:
- ask: Is the angle already special, or a partner of one around the circle (such as 120°, 135° or 210°)?
  "yes": Read it from the table with its quadrant sign. No formula is needed.
  "no": Go on.
- ask: Is the angle a multiple of 15° (in radians, a whole number times [[π|12]])?
  "yes": Go on, after adding or subtracting 360° until the angle lies from 0° to 360°; a full turn changes no sine or cosine.
  "no": No two special angles add or subtract to it, so this method cannot reach it. Use a calculator decimal.
- ask: Does taking 45° away leave a special angle above 0°?
  "yes": Write the angle as that special angle plus 45° and use a sum formula, for example 75° = 45° + 30°.
  "no": Write it as a difference with the larger angle first, for example 15° = 45° − 30°, and use a difference formula.
- ask: Does the question ask for a sine?
  "yes": 'Sine mixes and keeps: sin a cos b, then the same sign as between the angles, then cos a sin b.'
  "no": 'Cosine matches and flips: cos a cos b, then the opposite sign, then sin a sin b.'
- ask: Is either special angle below 0° or past 90°?
  "yes": Give its sine and cosine their quadrant signs before you substitute, for example cos 120° = −[[1|2]] and sin(−30°) = −[[1|2]].
  "no": Both angles lie from 0° to 90°, so none of the four values is negative.
- ask: Does the decimal of your answer match the calculator?
  "yes": Done.
  "no": Look for a flipped sign in the cosine formula, a missing quadrant sign, or a calculator in the wrong mode.
```

## Common mistakes

```quarry-counter
- wrong: sin 15° = sin 45° − sin 30° = [[√{2}|2]] − [[1|2]] = [[√{2} − 1|2]] ≈ 0.2071
  why: 'Sine does not split across a minus sign, the same way the first lesson of this unit showed that cosine does not split across a plus. The decimal check exposes it: a calculator gives sin 15° ≈ 0.2588, not 0.2071.'
  right: 'Use the difference formula: sin 15° = sin 45° cos 30° − cos 45° sin 30° = [[√{6} − √{2}|4]] ≈ 0.2588.'
- wrong: "15° is half of 30°, so sin 15° is half of sin 30°: [[1|2]] · [[1|2]] = [[1|4]] = 0.25."
  why: Halving an angle does not halve its sine. The guess lands close (0.25 against 0.2588), which is what makes it tempting; the decimal check at the third decimal place shows it is off.
  right: 'Build 15° by subtraction, not by halving: 15° = 45° − 30°, so sin 15° = [[√{6} − √{2}|4]] ≈ 0.2588.'
- wrong: "15° = 30° − 45°, so sin 15° = sin 30° cos 45° − cos 30° sin 45° = [[√{2} − √{6}|4]]."
  why: "30° − 45° is −15°, not 15°, so this computes sin(−15°). The answer comes out negative, about −0.2588, but a 15° angle ends in quadrant I, where sine is positive."
  right: 'Put the larger angle first: 15° = 45° − 30°, which gives [[√{6} − √{2}|4]] ≈ 0.2588.'
- wrong: "10° = 40° − 30°, so the difference formula gives sin 10° exactly."
  why: 'The method needs both pieces to be special, and 40° is not: sin 40° and cos 40° are not in the table, so one unknown has become two. No other pair works either: every special angle is a multiple of 15°, so every sum or difference of special angles is too, and 10° is not.'
  right: 'These formulas reach the multiples of 15° that are not already special, such as 15°, 75°, 105° and 165°. For 10°, use a calculator decimal: sin 10° ≈ 0.1736 (rounded).'
- wrong: '[[√{6} − √{2}|4]] = [[√{4}|4]] = [[2|4]] = [[1|2]]'
  why: 'Square roots do not subtract under one root sign: √{6} − √{2} ≈ 2.4495 − 1.4142 = 1.0353, while √{4} = 2. The result [[1|2]] is sin 30°, and 15° cannot have the same sine as 30°, because its point sits lower on the circle.'
  right: Leave the top as √{6} − √{2}. The value [[√{6} − √{2}|4]] is already in simplest form.
```

## Tips

- Memory cue for the four formulas: sine mixes and keeps, cosine matches and flips. Sine pairs a sine with a cosine and keeps the sign between the angles; cosine pairs cosine with cosine and sine with sine, and flips the sign.
- Size check before any calculator: a small angle such as 15° has a small sine and a cosine close to 1. Of the two numbers [[√{6} − √{2}|4]] ≈ 0.2588 and [[√{6} + √{2}|4]] ≈ 0.9659, the one with the minus sign is the small one.
- Cofunction check: 15° and 75° add up to 90°, so sin 75° = cos 15° and cos 75° = sin 15°. The same two numbers trade places, which checks a pair of answers at once.
- Calculator check: use degree mode for 15°. If sin 15 shows 0.6503, the calculator is reading 15 as radians; in radian mode, type sin(π ÷ 12) to get 0.2588.
- Two builds, one answer: 15° = 45° − 30° and 15° = 60° − 45° give the same exact value. If two builds disagree, a slip is hiding in one of them.
- Do not memorize the table of 15° values; each entry rebuilds in about a minute. Remember the pattern instead: every answer is [[√{6} + √{2}|4]] or [[√{6} − √{2}|4]], with a sign from the quadrant.

## Reminders

```quarry-remind
- skill: The special-angle values
  text: 'From the 30-60-90 and 45-45-90 triangles: sin 30° = [[1|2]], cos 30° = [[√{3}|2]], sin 45° = cos 45° = [[√{2}|2]], sin 60° = [[√{3}|2]], cos 60° = [[1|2]].'
- skill: The four formulas
  text: 'From the last lesson: sin(a + b) = sin a cos b + cos a sin b, sin(a − b) = sin a cos b − cos a sin b, cos(a + b) = cos a cos b − sin a sin b, cos(a − b) = cos a cos b + sin a sin b.'
- skill: Multiplying fractions with square roots
  text: 'Tops times tops, bottoms times bottoms, and two roots join under one root: [[√{2}|2]] · [[√{3}|2]] = [[√{6}|4]]. A root times itself gives back the number inside: √{3} · √{3} = 3.'
- skill: Adding fractions with the same bottom
  text: 'Add the tops and keep the bottom: [[√{6}|4]] + [[√{2}|4]] = [[√{6} + √{2}|4]]. Different roots do not merge, the way 3 apples and 2 pears are not 5 apples.'
- skill: Multiplying signed numbers
  text: 'A negative times a positive is negative: (−[[1|2]]) · [[√{2}|2]] = −[[√{2}|4]]. Keep a negative value in parentheses while you substitute.'
- skill: Signs from the quadrant
  text: 'Past 90°, take the value at the reference angle and give it the sign of its quadrant: 120° is in quadrant II, where x is negative, so cos 120° = −cos 60° = −[[1|2]], while sin 120° = sin 60° = [[√{3}|2]].'
- skill: Subtracting fractions with π
  text: 'Put both over a common bottom, then subtract the tops: [[π|3]] − [[π|4]] = [[4π|12]] − [[3π|12]] = [[π|12]].'
- skill: Degrees to radians
  text: 'Multiply by [[π|180]] and reduce: 15° = [[15π|180]] = [[π|12]], and 75° = [[75π|180]] = [[5π|12]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the formula on a sum you already know'
  q: 'Use the sum formula for sine on 60° + 30° and compare the result with sin 90°. In plain words: 60° + 30° is 90°, whose sine you already know is 1; the question asks whether the formula also gives 1.'
  steps:
  - do: 'Write the formula with a = 60° and b = 30°: sin(60° + 30°) = sin 60° cos 30° + cos 60° sin 30°.'
    because: It is the sine of a sum, so the pairs are mixed (a sine with a cosine) and the plus sign stays.
  - do: 'Put in the values: [[√{3}|2]] · [[√{3}|2]] + [[1|2]] · [[1|2]].'
    because: From the 30-60-90 triangle, sin 60° = cos 30° = [[√{3}|2]] and cos 60° = sin 30° = [[1|2]].
  - do: 'Multiply: [[√{3}|2]] · [[√{3}|2]] = [[3|4]] and [[1|2]] · [[1|2]] = [[1|4]].'
    because: 'A square root times itself gives back the number inside: √{3} · √{3} = 3. The bottoms multiply to 2 · 2 = 4.'
  - do: 'Add: [[3|4]] + [[1|4]] = [[4|4]] = 1.'
    because: 'The bottoms match, so add the tops: 3 + 1 = 4, and four quarters make one whole.'
  a: sin(60° + 30°) = 1, the known value of sin 90°
  check: On the unit circle, 90° points straight up to the point (0, 1), and sine is the height of that point, so sin 90° = 1. The formula and the picture agree, which is a reason to trust the formula at 75°, where no picture gives the value directly.
  visual:
    kind: unit_circle
    params:
      deg: 90
      label: (0, 1)
    caption: At 90° the point is at the top of the circle, so its height, sin 90°, is 1.
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-1-almost-trivial-the-formula-on-a-sum-you-already-know
- title: 'rung 2: a sum, for sine: sin 75°'
  q: 'Find the exact value of sin 75°. In plain words: write sin 75° with fractions and square roots, no rounding.'
  steps:
  - do: Write 75° = 45° + 30°.
    because: Take 45° away from 75° and 30° is left; 45° and 30° are both special.
  - do: 'Use sin(a + b) = sin a cos b + cos a sin b with a = 45° and b = 30°: sin 75° = sin 45° cos 30° + cos 45° sin 30°.'
    because: 'It is the sine of a sum: sine mixes the pairs and keeps the plus sign.'
  - do: 'Put in the values: [[√{2}|2]] · [[√{3}|2]] + [[√{2}|2]] · [[1|2]].'
    because: sin 45° = cos 45° = [[√{2}|2]], cos 30° = [[√{3}|2]] and sin 30° = [[1|2]]; both angles are in quadrant I, so all four are positive.
  - do: 'Multiply: [[√{6}|4]] + [[√{2}|4]].'
    because: 'Tops times tops and bottoms times bottoms: √{2} · √{3} = √{6}, √{2} · 1 = √{2}, and 2 · 2 = 4.'
  - do: 'Add: [[√{6} + √{2}|4]].'
    because: The bottoms are both 4, so add the tops and keep the 4. The roots are different, so the top stays as two terms.
  a: |-
    sin 75° = [[√{6} + √{2}|4]] (exact)
    sin 75° ≈ 0.9659 (rounded)
  check: 'Decimal: (2.4495 + 1.4142) ÷ 4 = 3.8637 ÷ 4 ≈ 0.9659, and a calculator in degree mode gives sin 75° ≈ 0.9659. Size check: 75° is close to 90°, so its sine should be close to 1, and it is.'
  visual:
    kind: unit_circle
    params:
      deg: 75
    caption: The point at 75° sits high on the circle, so its height, sin 75°, is close to 1.
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-2-a-sum-for-sine-sin-75
- title: 'rung 3: a sum, for cosine, where the sign flips: cos 75°'
  q: 'Find the exact value of cos 75°. In plain words: the same angle as in rung 2, but now its cosine, written exactly.'
  steps:
  - do: Write 75° = 45° + 30°.
    because: 'The same build as for sin 75°: the build depends on the angle, not on which function you want.'
  - do: 'Use cos(a + b) = cos a cos b − sin a sin b: cos 75° = cos 45° cos 30° − sin 45° sin 30°.'
    because: 'Cosine matches the pairs (cosine with cosine, sine with sine) and flips the sign: the angles are added, so the formula subtracts.'
  - do: 'Put in the values: [[√{2}|2]] · [[√{3}|2]] − [[√{2}|2]] · [[1|2]].'
    because: The same four special values as in rung 2, all positive.
  - do: 'Multiply: [[√{6}|4]] − [[√{2}|4]].'
    because: √{2} · √{3} = √{6} and √{2} · 1 = √{2} on top; 2 · 2 = 4 on the bottom.
  - do: 'Subtract: [[√{6} − √{2}|4]].'
    because: Same bottom, so subtract the tops; different roots stay apart.
  a: |-
    cos 75° = [[√{6} − √{2}|4]] (exact)
    cos 75° ≈ 0.2588 (rounded)
  check: 'Decimal: (2.4495 − 1.4142) ÷ 4 = 1.0353 ÷ 4 ≈ 0.2588, and a calculator in degree mode gives cos 75° ≈ 0.2588. Cofunction check: 75° and 15° add up to 90°, so cos 75° = sin 15°, and the worked example found sin 15° = [[√{6} − √{2}|4]]: the same number.'
  visuals:
  - kind: split
    params:
      total: 90
      first: 75
      labels:
      - "75°"
      - "15°"
    caption: "75° and 15° fill a right angle, so the cosine of one is the sine of the other."
  - kind: note
    params:
      lines:
      - 'Sine mixes and keeps:'
      - sin(a + b) = sin a cos b + cos a sin b
      - sin(a − b) = sin a cos b − cos a sin b
      - 'Cosine matches and flips:'
      - cos(a + b) = cos a cos b − sin a sin b
      - cos(a − b) = cos a cos b + sin a sin b
    caption: Sine keeps the sign between the angles and cosine flips it, which is why cos 75° has a minus.
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-3-a-sum-for-cosine-where-the-sign-flips-cos-75
- title: 'rung 4: the same idea in radians: cos [[π|12]]'
  q: 'Find the exact value of cos [[π|12]]. In plain words: the angle is given in radians; write its cosine with fractions and square roots.'
  steps:
  - do: 'Write [[π|12]] as a difference of special angles: [[π|3]] − [[π|4]] = [[4π|12]] − [[3π|12]] = [[π|12]].'
    because: '[[π|3]] (60°) and [[π|4]] (45°) are special. To subtract the fractions, put both over the common bottom 12: [[π|3]] = [[4π|12]] and [[π|4]] = [[3π|12]], and 4 − 3 = 1.'
  - do: 'Use cos(a − b) = cos a cos b + sin a sin b with a = [[π|3]] and b = [[π|4]]: cos [[π|12]] = cos [[π|3]] cos [[π|4]] + sin [[π|3]] sin [[π|4]].'
    because: 'It is the cosine of a difference: matched pairs, and the minus between the angles flips to a plus.'
  - do: 'Put in the values: [[1|2]] · [[√{2}|2]] + [[√{3}|2]] · [[√{2}|2]].'
    because: cos [[π|3]] = [[1|2]] and sin [[π|3]] = [[√{3}|2]] (the 60° values); cos [[π|4]] = sin [[π|4]] = [[√{2}|2]] (the 45° values).
  - do: 'Multiply: [[√{2}|4]] + [[√{6}|4]].'
    because: "1 · √{2} = √{2} and √{3} · √{2} = √{6} on top; 2 · 2 = 4 on the bottom."
  - do: 'Add: [[√{2} + √{6}|4]], the same as [[√{6} + √{2}|4]].'
    because: Same bottom, so add the tops; the order of the two terms in a sum does not matter.
  a: |-
    cos [[π|12]] = [[√{6} + √{2}|4]] (exact)
    cos [[π|12]] ≈ 0.9659 (rounded)
  check: |-
    A calculator in radian mode gives cos(π ÷ 12) ≈ 0.9659, and (2.4495 + 1.4142) ÷ 4 ≈ 0.9659.
    A second build: [[π|12]] is [[180°|12]] = 15°, and 15° = 45° − 30° gives cos 45° cos 30° + sin 45° sin 30° = [[√{6}|4]] + [[√{2}|4]], the same exact value.
  visual:
    kind: note
    params:
      lines:
      - '[[π|3]] = [[4π|12]] (60°)'
      - '[[π|4]] = [[3π|12]] (45°)'
      - '[[4π|12]] − [[3π|12]] = [[π|12]] (15°)'
    caption: Over the common bottom 12, [[π|3]] minus [[π|4]] leaves [[π|12]].
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-4-the-same-idea-in-radians-cos-12
- title: 'rung 5: positive pieces, negative answer: cos 105°'
  q: 'Find the exact value of cos 105°. In plain words: write the cosine of 105° exactly, and watch its sign.'
  steps:
  - do: Write 105° = 60° + 45°.
    because: Take 45° away from 105° and 60° is left, which is special.
  - do: 'Use cos(a + b) = cos a cos b − sin a sin b: cos 105° = cos 60° cos 45° − sin 60° sin 45°.'
    because: 'The cosine of a sum: matched pairs, and the sign flips to minus.'
  - do: 'Put in the values: [[1|2]] · [[√{2}|2]] − [[√{3}|2]] · [[√{2}|2]].'
    because: cos 60° = [[1|2]], sin 60° = [[√{3}|2]] and cos 45° = sin 45° = [[√{2}|2]]; all positive, since 60° and 45° are in quadrant I.
  - do: 'Multiply: [[√{2}|4]] − [[√{6}|4]].'
    because: "1 · √{2} = √{2} and √{3} · √{2} = √{6} on top; 2 · 2 = 4 on the bottom."
  - do: 'Subtract: [[√{2} − √{6}|4]].'
    because: Same bottom, so subtract the tops. √{6} is bigger than √{2}, so the top is below zero and the answer is negative, even though all four values were positive.
  a: |-
    cos 105° = [[√{2} − √{6}|4]] (exact)
    cos 105° ≈ −0.2588 (rounded)
  check: |-
    Sign check: 105° is past 90°, in quadrant II, where cosine (the x coordinate) is negative, so a negative answer is right.
    Decimal: (1.4142 − 2.4495) ÷ 4 = −1.0353 ÷ 4 ≈ −0.2588, and a calculator in degree mode gives cos 105° ≈ −0.2588.
  visual:
    kind: unit_circle
    params:
      deg: 105
    caption: The point at 105° is a little left of the vertical axis, so its x coordinate, cos 105°, is a small negative number.
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-5-positive-pieces-negative-answer-cos-105
- title: 'rung 6: a piece past 90°: cos 165°'
  q: 'Find the exact value of cos 165°. In plain words: write the cosine of 165° exactly; one of the two special angles it needs lies past 90°.'
  steps:
  - do: Write 165° = 120° + 45°.
    because: 'Take 45° away from 165° and 120° is left. 120° is special: it is in quadrant II with reference angle 60°.'
  - do: 'Find the values at 120°: cos 120° = −[[1|2]] and sin 120° = [[√{3}|2]].'
    because: The reference angle 60° gives the sizes [[1|2]] and [[√{3}|2]]. In quadrant II, x is negative and y is positive, so the cosine takes a minus sign and the sine stays positive.
  - do: 'Use cos(a + b) = cos a cos b − sin a sin b: cos 165° = cos 120° cos 45° − sin 120° sin 45°.'
    because: 'The cosine of a sum: matched pairs, and the sign flips to minus.'
  - do: 'Put in the values: (−[[1|2]]) · [[√{2}|2]] − [[√{3}|2]] · [[√{2}|2]].'
    because: The negative value goes in parentheses so its sign is not lost.
  - do: 'Multiply: −[[√{2}|4]] − [[√{6}|4]].'
    because: A negative times a positive is negative, so the first product is −[[√{2}|4]]. The second product is [[√{6}|4]], and the minus sign in front of it stays.
  - do: 'Combine: −[[√{2}|4]] − [[√{6}|4]] = −[[√{6} + √{2}|4]].'
    because: Both parts are negative with bottom 4, so their sizes add, √{2} + √{6}, and the minus sign goes in front of the whole fraction.
  a: |-
    cos 165° = −[[√{6} + √{2}|4]] (exact)
    cos 165° ≈ −0.9659 (rounded)
  check: |-
    Picture check: 165° is close to 180°, where the point on the unit circle is near (−1, 0), so the cosine should be close to −1.
    Reference-angle check: 165° is in quadrant II with reference angle 15°, so cos 165° = −cos 15° = −[[√{6} + √{2}|4]] (rung 4 found cos 15°), matching the answer. A calculator in degree mode gives cos 165° ≈ −0.9659.
  visual:
    kind: explorer
    name: exact-chain
    params:
      fn: cos
      deg: 120
    caption: 'The chain for cos 120°: quadrant II, reference angle 60°, table value [[1|2]], and a minus sign because x is negative there.'
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-6-a-piece-past-90-cos-165
- title: 'rung 7: genuinely hard: radians and quadrant IV together: sin [[23π|12]]'
  q: 'Find the exact value of sin [[23π|12]]. In plain words: the angle is in radians and is nearly a full turn; write its sine exactly.'
  steps:
  - do: 'Take [[π|4]] away: [[23π|12]] − [[3π|12]] = [[20π|12]] = [[5π|3]], so [[23π|12]] = [[5π|3]] + [[π|4]].'
    because: '[[π|4]] is [[3π|12]] over the bottom 12. What is left, [[5π|3]], is 300°, a special angle, so the build uses two special angles.'
  - do: 'Find the values at [[5π|3]]: sin [[5π|3]] = −[[√{3}|2]] and cos [[5π|3]] = [[1|2]].'
    because: "300° is in quadrant IV with reference angle 60°. There x is positive and y is negative, so the sine takes a minus sign and the cosine stays positive."
  - do: 'Use sin(a + b) = sin a cos b + cos a sin b: sin [[23π|12]] = sin [[5π|3]] cos [[π|4]] + cos [[5π|3]] sin [[π|4]].'
    because: 'The sine of a sum: mixed pairs, and the plus sign stays.'
  - do: 'Put in the values: (−[[√{3}|2]]) · [[√{2}|2]] + [[1|2]] · [[√{2}|2]].'
    because: cos [[π|4]] = sin [[π|4]] = [[√{2}|2]]; the negative value goes in parentheses.
  - do: 'Multiply: −[[√{6}|4]] + [[√{2}|4]].'
    because: A negative times a positive is negative, and √{3} · √{2} = √{6}; the second product is [[√{2}|4]].
  - do: 'Combine: [[√{2} − √{6}|4]].'
    because: 'Same bottom 4: the tops give −√{6} + √{2}, which is √{2} − √{6} written with the positive term first.'
  a: |-
    sin [[23π|12]] = [[√{2} − √{6}|4]] (exact)
    sin [[23π|12]] ≈ −0.2588 (rounded)
  check: |-
    In degrees, [[23π|12]] is [[23 · 180°|12]] = 345°, in quadrant IV with reference angle 15°. Sine is negative there, so sin 345° = −sin 15° = −[[√{6} − √{2}|4]] = [[√{2} − √{6}|4]], the same answer.
    A calculator in radian mode gives sin(23π ÷ 12) ≈ −0.2588.
  visual:
    kind: explorer
    name: exact-chain
    params:
      fn: sin
      deg: 300
    caption: 'The chain for sin 300°: quadrant IV, reference angle 60°, table value [[√{3}|2]], and a minus sign because y is negative there.'
  id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/ladder/rung-7-genuinely-hard-radians-and-quadrant-iv-together-sin-23-12
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/flash/why-is-6-2-4-the
  q: Why is [[√{6} − √{2}|4]] the exact value of sin 15°, while 0.2588 is not?
  a: "0.2588 is rounded: the digits of sin 15° never end, so a decimal can only come close.\n[[√{6} − √{2}|4]] is the true number. It comes from the difference formula with 15° = 45° − 30°, which only multiplies and subtracts exact values such as [[√{2}|2]] and [[1|2]]. None of those steps rounds anything."
- id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/flash/the-special-angle-table-has-no-row
  q: The special-angle table has no row for 15° or 75°. How do you build them from special angles?
  a: "75° = 45° + 30°\n15° = 45° − 30°. Put the larger angle first: 30° − 45° is −15°, a different angle.\nIt works like paying with coins: a half dollar and a quarter make 75 cents, and handing over a quarter and getting a dime back pays 15 cents."
- id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/flash/what-is-the-exact-value-of
  q: What is the exact value of sin 75°?
  a: "75° = 45° + 30°, so use the sum formula:\nsin 75° = sin 45° cos 30° + cos 45° sin 30°\n= [[√{2}|2]] · [[√{3}|2]] + [[√{2}|2]] · [[1|2]] = [[√{6}|4]] + [[√{2}|4]]\n= [[√{6} + √{2}|4]]\nCheck: [[√{6} + √{2}|4]] ≈ 0.9659 (rounded), the same decimal a calculator set to degrees gives for sin 75°."
- id: trigonometry/sum-and-difference-formulas/exact-values-of-angles-such-as-15-degrees-and-75-degrees/flash/for-cos-15-cos-45
  q: For cos 15° = cos(45° − 30°), is the sign in the middle of the formula a plus or a minus?
  a: |-
    A **plus**: cos(a − b) = cos a cos b + sin a sin b. Sine keeps the sign between the angles; cosine flips it.
    So cos 15° = cos 45° cos 30° + sin 45° sin 30° = [[√{6} + √{2}|4]] ≈ 0.9659 (rounded).
    Size check: 15° is close to 0°, where the cosine is 1, so cos 15° must be close to 1. The minus version, [[√{6} − √{2}|4]] ≈ 0.2588 (rounded), is far too small: it is cos 75°.
```
