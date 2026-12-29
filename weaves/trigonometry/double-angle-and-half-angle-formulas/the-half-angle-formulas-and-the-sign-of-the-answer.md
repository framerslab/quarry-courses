---
id: fe40a2b8-908d-582b-920b-007fec44171b
slug: the-half-angle-formulas-and-the-sign-of-the-answer
title: The half-angle formulas and the sign of the answer
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The half-angle formulas and the sign of the answer

## In plain words

Picture a Ferris wheel. Your seat turns through an angle t, and you know cos t: how far left or right of the hub the seat ended up. Now ask a new question: where was the seat halfway through that ride, at the angle [[t|2]]? A **half-angle formula** answers it. It takes cos t and gives the sine, cosine or tangent of [[t|2]]. There is one catch. The formula ends in a square root, and a square root reports a size, never a direction. It tells you how far the halfway seat was from the hub's height, but not whether it was above or below. To settle that, look at where the halfway seat was: the quadrant of [[t|2]], not of t.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 150
  label: '[[t|2]] = 150°'
caption: 'For t = 300°, which ends in Quadrant IV, the half angle 150° ends here in Quadrant II: left of the y-axis, so cos 150° is negative although cos 300° is positive.'
```

![The unit circle with the point t/2 = 150° at 150° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/the-half-angle-formulas-and-the-sign-of-the-answer-picture-1.svg)

## Why it works

Each half-angle formula is a power-reducing formula read with a new letter. The power-reducing formula says cos² u = [[1 + cos 2u|2]] for every angle u. Put u = [[t|2]]; then 2u = t, so cos² [[t|2]] = [[1 + cos t|2]]. Undo the square with a square root: cos [[t|2]] = ±√{[[1 + cos t|2]]}. The same move on sin² u = [[1 − cos 2u|2]] gives the sine formula. The ± is there because squaring erases signs: ([[3|5]])² and (−[[3|5]])² are both [[9|25]]. The root can only report the size, so the sign must come from the angle being asked about, [[t|2]].

## The rule

sin [[t|2]] = ±√{[[1 − cos t|2]]}; cos [[t|2]] = ±√{[[1 + cos t|2]]}; tan [[t|2]] = ±√{[[1 − cos t|1 + cos t]]} = [[sin t|1 + cos t]] = [[1 − cos t|sin t]]
In each ± form, keep the one sign the function has in the quadrant where [[t|2]] lies, not where t lies. The two tangent fractions carry their own sign, and each holds where its bottom is not 0.

## How to do it

1. Get cos t. Every half-angle formula needs the cosine of the whole angle.
2. Divide the bounds on t by 2 to find where [[t|2]] lies, and read the sign there.
3. Put cos t into 1 − cos t (for sine) or 1 + cos t (for cosine), then divide by 2.
4. Take the square root of the top and the bottom, and rationalize if a root is left in the bottom.
5. Replace ± with the one sign from step 2.
6. For tangent, divide your sine by your cosine, or use [[sin t|1 + cos t]].
7. Check that sin² [[t|2]] + cos² [[t|2]] = 1.

## Table

```quarry-table
head:
- t is between
- '[[t|2]] is between'
- '[[t|2]] lands in'
- sin [[t|2]]
- cos [[t|2]]
- tan [[t|2]]
rows:
- - "0 and [[π|2]] (Quadrant I)"
  - "0 and [[π|4]]"
  - Quadrant I
  - +
  - +
  - +
- - '[[π|2]] and π (Quadrant II)'
  - '[[π|4]] and [[π|2]]'
  - Quadrant I
  - +
  - +
  - +
- - π and [[3π|2]] (Quadrant III)
  - '[[π|2]] and [[3π|4]]'
  - Quadrant II
  - +
  - −
  - −
- - '[[3π|2]] and 2π (Quadrant IV)'
  - '[[3π|4]] and π'
  - Quadrant II
  - +
  - −
  - −
- - "2π and [[5π|2]] (Quadrant I again)"
  - π and [[5π|4]]
  - Quadrant III
  - −
  - −
  - +
- - '[[5π|2]] and 3π (Quadrant II again)'
  - '[[5π|4]] and [[3π|2]]'
  - Quadrant III
  - −
  - −
  - +
```

## Worked example

```quarry-example
title: All three half-angle values from cos t = −[[7|25]]
q: cos t = −[[7|25]] and π < t < [[3π|2]]. Find the exact values of sin [[t|2]], cos [[t|2]] and tan [[t|2]].
steps:
- do: 'Say what it asks: you know the cosine of a whole angle t and the stretch where t lies. You want the sine, cosine and tangent of half of t.'
  because: The input is cos t, which is exactly what the half-angle formulas take.
- do: 'Halve the bounds: π < t < [[3π|2]] becomes [[π|2]] < [[t|2]] < [[3π|4]].'
  because: Dividing every part by 2 halves the angle, and 2 is positive, so the < signs stay. The sign depends on [[t|2]], so its bounds are the ones we need.
- do: 'Name the quadrant and the signs: [[π|2]] to [[3π|4]] is 90° to 135°, Quadrant II. There sine is positive, cosine is negative and tangent is negative.'
  because: 'All Students Take Calculus: in Quadrant II only sine is positive. t itself is in Quadrant III, where sine is negative, but that is t''s sign, not the half angle''s.'
- do: 'Sine, inside the root: 1 − cos t = 1 − (−[[7|25]]) = 1 + [[7|25]] = [[32|25]], and [[32|25]] ÷ 2 = [[16|25]].'
  because: 'The sine formula takes 1 − cos t and halves it. Subtracting a negative adds it, and dividing by 2 doubles the bottom: [[32|50]] reduces to [[16|25]].'
- do: 'Sine, root and sign: sin [[t|2]] = +√{[[16|25]]} = [[4|5]].'
  because: √{16} = 4 and √{25} = 5, and step 3 says sine is positive here.
- do: 'Cosine, inside the root: 1 + cos t = 1 + (−[[7|25]]) = [[18|25]], and [[18|25]] ÷ 2 = [[9|25]].'
  because: The cosine formula takes 1 + cos t and halves it. Adding a negative subtracts it, [[25|25]] − [[7|25]] = [[18|25]], and [[18|50]] reduces to [[9|25]].
- do: 'Cosine, root and sign: cos [[t|2]] = −√{[[9|25]]} = −[[3|5]].'
  because: √{9} = 3 and √{25} = 5, and step 3 says cosine is negative here.
- do: 'Tangent: tan [[t|2]] = [[4|5]] ÷ (−[[3|5]]) = [[4|5]] × (−[[5|3]]) = −[[4|3]].'
  because: Tangent is sine divided by cosine. Dividing by a fraction is multiplying by its flip, and a positive divided by a negative is negative, matching tangent's sign in Quadrant II.
a: |-
  sin [[t|2]] = [[4|5]]
  cos [[t|2]] = −[[3|5]]
  tan [[t|2]] = −[[4|3]]
check: 'Find sin t a second way, from the reference triangle: adjacent 7, hypotenuse 25, so the opposite side is √{625 − 49} = √{576} = 24, and sine is negative in Quadrant III, so sin t = −[[24|25]]. The sign-free tangent then gives tan [[t|2]] = [[sin t|1 + cos t]] = (−[[24|25]]) ÷ [[18|25]] = −[[24|18]] = −[[4|3]], a match. The double-angle formulas with [[t|2]] as the angle rebuild t''s values: cos² [[t|2]] − sin² [[t|2]] = [[9|25]] − [[16|25]] = −[[7|25]] = cos t, and 2 · [[4|5]] · (−[[3|5]]) = −[[24|25]] = sin t.'
visuals:
- kind: angle
  params:
    deg: 253.74
    hi: term
    label: t
  caption: t ends in Quadrant III, between 180° and 270°.
- kind: angle
  params:
    deg: 126.87
    hi: term
    label: '[[t|2]]'
  caption: Half of the turn ends in Quadrant II, between 90° and 135°.
- kind: unit_circle
  params:
    deg: 126.87
    label: (−[[3|5]], [[4|5]])
  caption: 'The halfway point: its x leg, cos [[t|2]] = −[[3|5]], points left, and its y leg, sin [[t|2]] = [[4|5]], points up.'
id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/example
```

## The trap

Taking the sign from the quadrant of t instead of [[t|2]]. With cos t = −[[7|25]] and π < t < [[3π|2]], t is in Quadrant III, where sine is negative, so it is tempting to write sin [[t|2]] = −[[4|5]]. But the formula gives the sine of [[t|2]], which lies between [[π|2]] and [[3π|4]], in Quadrant II, where sine is positive: sin [[t|2]] = [[4|5]]. Halve the bounds and name the quadrant of [[t|2]] before any arithmetic.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Turn t = 300° on the unit circle. The arrow sweeps almost all the way round and stops in Quadrant IV, below the x-axis on the right, where cosine is positive. Now stop the same sweep halfway, at 150°. That point is in Quadrant II, left of the y-axis, so its x coordinate, the cosine, is negative. A half-angle formula describes the halfway point, so the halfway point decides the sign: cos 150° = −[[√{3}|2]], although cos 300° = [[1|2]] is positive.'
  visual:
    kind: angle
    params:
      deg: 300
      hi: term
      label: t = 300°
    caption: The whole turn ends in Quadrant IV; half of it, 150°, ends in Quadrant II, on the other side of the y-axis.
- label: As a story
  text: 'You phone a friend and ask how far away the coffee shop is. Four fifths of a mile, they say. That answer is a size; it does not say north or south. The square root at the end of a half-angle formula answers the same way: it gives a size, [[4|5]] when cos t = −[[7|25]], with no direction attached. Your compass is the quadrant where [[t|2]] lands. Above the x-axis, the sine is +[[4|5]]; below it, the sine is −[[4|5]]. You need the distance and the compass together to arrive.'
- label: Why it must be true
  text: 'Write t as twice [[t|2]]. The form of cos 2u that uses only sine says cos t = 1 − 2 sin² [[t|2]]. Solve it for sin² [[t|2]], the piece we want: add 2 sin² [[t|2]] to both sides and subtract cos t, which gives 2 sin² [[t|2]] = 1 − cos t, then divide by 2: sin² [[t|2]] = [[1 − cos t|2]]. Now undo the square. Squaring erased the sign, since ([[4|5]])² and (−[[4|5]])² both give [[16|25]]. The square root gives only the size, √{[[1 − cos t|2]]}, so sin [[t|2]] = ±√{[[1 − cos t|2]]}, and only the angle [[t|2]] can choose the sign.'
- label: With small numbers
  text: 'Try the sine formula where you already know the answer. With t = 60°: cos 60° = [[1|2]], (1 − [[1|2]]) ÷ 2 = [[1|4]], and √{[[1|4]]} = [[1|2]], which is sin 30°. Now take t = 420°, one full turn of 360° past 60°. It ends in the same place, so cos 420° = [[1|2]] too, and the root is again [[1|2]]. But 420° ÷ 2 = 210°, in Quadrant III, below the x-axis, so sin 210° = −[[1|2]]. Same cos t, same root, opposite signs: only the half angle knows the sign.'
  visual:
    kind: unit_circle
    params:
      deg: 210
      label: "210°"
    caption: 'Half of 420° is 210°: the point sits below the x-axis, so its sine is negative.'
- label: A rule of thumb
  text: 'Halve first, sign second. Before any arithmetic, divide the bounds on t by 2, name the quadrant of [[t|2]], and write the sign there with All Students Take Calculus: Quadrant I all positive, II only sine, III only tangent, IV only cosine. To keep the two formulas apart, test them at t = 0, where [[t|2]] = 0: sin 0 = 0 needs √{[[1 − 1|2]]} = 0, so sine takes the minus; cos 0 = 1 needs √{[[1 + 1|2]]} = 1, so cosine takes the plus.'
  visual:
    kind: quadrants
    params: {}
    caption: Read the signs at the quadrant where [[t|2]] lands, never at the quadrant of t.
```

## Ways to say and write it

```quarry-forms
words: 'Say: sine of t over two equals plus or minus the square root of one minus cosine t, over two. For the cosine of t over two, say the same words with one plus cosine t. Books also call these the half-angle identities.'
sentence: To find the sine or cosine of half an angle, take the cosine of the whole angle, subtract it from 1 (for sine) or add it to 1 (for cosine), halve that, take the square root, and give the result the sign that sine or cosine has where the half angle lands.
math:
- sin [[t|2]] = ±√{[[1 − cos t|2]]}
- cos [[t|2]] = ±√{[[1 + cos t|2]]}
- tan [[t|2]] = ±√{[[1 − cos t|1 + cos t]]} = [[sin t|1 + cos t]] = [[1 − cos t|sin t]]
- 'Other letters, same facts: sin [[θ|2]] = ±√{[[1 − cos θ|2]]} and cos [[α|2]] = ±√{[[1 + cos α|2]]}'
- 'Before the root: sin² [[t|2]] = [[1 − cos t|2]] and cos² [[t|2]] = [[1 + cos t|2]]'
analogy: 'A tape measure and a compass: the square root is the tape measure, saying how far; the quadrant of [[t|2]] is the compass, saying which way.'
visual:
  kind: note
  params:
    lines:
    - sin [[t|2]] = ±√{[[1 − cos t|2]]}
    - cos [[t|2]] = ±√{[[1 + cos t|2]]}
    - tan [[t|2]] = [[sin t|1 + cos t]] = [[1 − cos t|sin t]]
    - 'the sign: from where [[t|2]] lands, not t'
  caption: 'The three half-angle formulas on one card: sine takes the minus, cosine takes the plus, and the sign comes from where [[t|2]] lands.'
```

## Strategy

```quarry-strategy
title: Finding a half-angle value from one value of t and its bounds
steps:
- Get cos t with its sign. If you are given sin t or tan t instead, build the reference triangle and use the quadrant of t.
- 'Write the bounds on t. A quadrant name alone is not enough: 60° and 420° both end in Quadrant I, yet their halves, 30° and 210°, land in Quadrants I and III. Every problem in this lesson gives bounds. If a problem names only a quadrant, [[t|2]] can land in two places half a turn apart. Its sine and cosine have opposite signs in the two places, so give both answers or ask for the bounds; its tangent is the same in both.'
- Divide every part of the bounds by 2 and name the quadrant of [[t|2]].
- Read the signs in that quadrant with All Students Take Calculus.
- 'Work the inside: (1 − cos t) ÷ 2 for sine, (1 + cos t) ÷ 2 for cosine.'
- Take the square root of top and bottom, rationalize, and attach the sign from step 4.
- For tangent, divide sin [[t|2]] by cos [[t|2]], or use [[sin t|1 + cos t]].
- 'Check: sin² [[t|2]] + cos² [[t|2]] = 1, and cos² [[t|2]] − sin² [[t|2]] = cos t.'
flow:
- ask: Do you know cos t, with its sign?
  "yes": Go on to the bounds.
  "no": Build the reference triangle from the value you have, give cos t its sign in t's quadrant, then go on.
- ask: Do the bounds pin t down, such as π < t < [[3π|2]] or 450° < t < 540°?
  "yes": Divide every part by 2.
  "no": A quadrant name alone leaves two places for [[t|2]], half a turn apart, where its sine and cosine have opposite signs and its tangent is the same. Give both sine and cosine answers, one for each place, or ask for the bounds.
- ask: Is [[t|2]] above the x-axis, in Quadrant I or II?
  "yes": sin [[t|2]] takes +.
  "no": sin [[t|2]] takes −.
- ask: Is [[t|2]] right of the y-axis, in Quadrant I or IV?
  "yes": cos [[t|2]] takes +.
  "no": cos [[t|2]] takes −.
- ask: Do you need tan [[t|2]]?
  "yes": Divide sin [[t|2]] by cos [[t|2]], or use [[sin t|1 + cos t]], which carries its own sign.
  "no": Finish with the check.
```

## Going further

```quarry-parts
- title: The sine of a half angle
  plain: This formula turns cos t into the height of the halfway point on the unit circle. Take cos t away from 1, halve what is left, and take the square root. That gives how far the halfway point is from the x-axis. Above the axis, in Quadrant I or II, the sine is positive; below it, in Quadrant III or IV, the sine is negative.
  facts:
  - 'Formula: sin [[t|2]] = ±√{[[1 − cos t|2]]}'
  - 'Comes from: the power-reducing formula sin² u = [[1 − cos 2u|2]] with u = [[t|2]]'
  - 'Sign: + when [[t|2]] is in Quadrant I or II, − when it is in Quadrant III or IV'
  - 'Memory test at t = 0: √{[[1 − 1|2]]} = 0 = sin 0, so sine is the one with the minus'
  visual:
    kind: unit_circle
    params:
      deg: 45
      label: "45°"
    caption: Half of 90° is 45°, above the x-axis in Quadrant I, so its height, sin 45°, is positive.
  example:
    title: Test the sine formula on sin 45°
    q: Use the half-angle formula with t = 90° to find sin 45°, then compare with the value you know.
    steps:
    - do: 'Say what it asks: t = 90°, so [[t|2]] = 45°. Use cos 90° = 0 to find sin 45°.'
      because: "45° is half of 90°, and the formula's input is the cosine of the whole angle."
    - do: 'Pick the sign first: 45° is in Quadrant I, so sin 45° is positive.'
      because: All three functions are positive in Quadrant I.
    - do: 'Work the inside: (1 − 0) ÷ 2 = [[1|2]].'
      because: The sine formula takes 1 − cos t and halves it.
    - do: 'Take the root: √{[[1|2]]} = [[√{1}|√{2}]] = [[1|√{2}]] = [[√{2}|2]].'
      because: Root the top and the bottom separately, then multiply top and bottom by √{2} so no root is left in the bottom.
    a: sin 45° = [[√{2}|2]]
    check: The 45-45-90 triangle with legs 1 and 1 has hypotenuse √{2}, so sin 45° = [[1|√{2}]] = [[√{2}|2]], the same value.
    id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/parts/the-sine-of-a-half-angle/example
  counter:
  - wrong: 'Halve only the cosine: sin [[t|2]] = √{1 − [[cos t|2]]}, so with t = 60° you get √{1 − [[1|4]]} = √{[[3|4]]} = [[√{3}|2]].'
    why: The 2 divides the whole top, 1 − cos t. Halving only cos t gives [[√{3}|2]], which is sin 60°, not sin 30°.
    right: 'Work the top first, then halve: (1 − [[1|2]]) ÷ 2 = [[1|4]], and √{[[1|4]]} = [[1|2]] = sin 30°.'
  tips:
  - When 0 < t < 2π, the half angle lies between 0 and π, above the x-axis, so sin [[t|2]] comes out positive every time.
- title: The cosine of a half angle
  plain: This formula turns cos t into the sideways position of the halfway point on the unit circle. Add cos t to 1, halve the sum, and take the square root. That gives how far the halfway point is from the y-axis. Right of the axis, in Quadrant I or IV, the cosine is positive; left of it, in Quadrant II or III, the cosine is negative.
  facts:
  - 'Formula: cos [[t|2]] = ±√{[[1 + cos t|2]]}'
  - 'Comes from: the power-reducing formula cos² u = [[1 + cos 2u|2]] with u = [[t|2]]'
  - 'Sign: + when [[t|2]] is in Quadrant I or IV, − when it is in Quadrant II or III'
  - 'Memory test at t = 0: √{[[1 + 1|2]]} = 1 = cos 0, so cosine is the one with the plus'
  visual:
    kind: unit_circle
    params:
      deg: 135
      label: "135°"
    caption: Half of 270° is 135°, left of the y-axis in Quadrant II, so its x leg, cos 135°, is negative.
  example:
    title: Test the cosine formula on cos 135°
    q: Use the half-angle formula with t = 270° to find cos 135°, and watch where the sign comes from.
    steps:
    - do: 'Say what it asks: t = 270°, so [[t|2]] = 135°. Use cos 270° = 0 to find cos 135°.'
      because: "135° is half of 270°, and the formula's input is the cosine of the whole angle."
    - do: 'Pick the sign first: 135° is in Quadrant II, so cos 135° is negative.'
      because: In Quadrant II only sine is positive. The angle t = 270° lies on an axis, in no quadrant at all, so it could not supply a sign anyway; the half angle does.
    - do: 'Work the inside: (1 + 0) ÷ 2 = [[1|2]].'
      because: The cosine formula takes 1 + cos t and halves it.
    - do: 'Take the root and attach the minus: −√{[[1|2]]} = −[[1|√{2}]] = −[[√{2}|2]].'
      because: Root the top and bottom separately, rationalize, then use the sign from step 2.
    a: cos 135° = −[[√{2}|2]]
    check: "135° is 45° short of 180°, so its point on the unit circle mirrors the 45° point across the y-axis: same height, x flipped to negative. So cos 135° = −cos 45° = −[[√{2}|2]]."
    id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/parts/the-cosine-of-a-half-angle/example
  counter:
  - wrong: The root sign √ always gives a positive number, so cos 135° = [[√{2}|2]].
    why: The root does give a positive size, [[√{2}|2]]. The ± in front of the root is a separate choice, and at 135°, left of the y-axis, the cosine is negative.
    right: cos 135° = −√{[[1|2]]} = −[[√{2}|2]].
  tips:
  - For t between 0 and 2π, cos [[t|2]] is negative exactly when t is between π and 2π, because then [[t|2]] is between [[π|2]] and π, left of the y-axis.
- title: The tangent of a half angle
  plain: 'Tangent is sine divided by cosine, so one way is to divide the two answers above. There is also a shortcut with no sign to choose: tan [[t|2]] = [[sin t|1 + cos t]]. Its bottom, 1 + cos t, is never negative, because cos t is never below −1. So the fraction always has the sign of sin t, and that is always the right sign for tan [[t|2]].'
  facts:
  - 'Formula: tan [[t|2]] = ±√{[[1 − cos t|1 + cos t]]} = [[sin t|1 + cos t]] = [[1 − cos t|sin t]]'
  - 'Why the shortcut holds: tan [[t|2]] = sin [[t|2]] ÷ cos [[t|2]]; multiply top and bottom by 2 cos [[t|2]]. The top becomes 2 sin [[t|2]] cos [[t|2]] = sin t, the double-angle formula; the bottom becomes 2 cos² [[t|2]] = 1 + cos t, from cos 2u = 2 cos² u − 1. Multiplying by 2 sin [[t|2]] instead gives 2 sin² [[t|2]] = 1 − cos t on top and sin t on the bottom.'
  - 'Sign: tan [[t|2]] always has the sign of sin t'
  - 'Where it breaks: setting the bottom 1 + cos t = 0 finds the angle that would make it zero: cos t = −1, so t = 180°, or any number of full turns from it. Plug it in: 1 + cos 180° = 1 + (−1) = 0. There the half angle is 90°, where tangent has no value anyway. At t = 0° or 360°, use [[sin t|1 + cos t]], because [[1 − cos t|sin t]] gives 0 ÷ 0 there.'
  visual:
    kind: unit_circle
    params:
      deg: 60
      label: "60°"
    caption: 'Half of 120° is 60°: tan 60° is the height [[√{3}|2]] divided by the x leg [[1|2]], which is √{3}.'
  example:
    title: Test the tangent shortcut on tan 60°
    q: Use t = 120°, with sin 120° = [[√{3}|2]] and cos 120° = −[[1|2]], to find tan 60° from the shortcut tan [[t|2]] = [[sin t|1 + cos t]].
    steps:
    - do: 'Say what it asks: t = 120°, so [[t|2]] = 60°. Put sin 120° and cos 120° into the shortcut.'
      because: "60° is half of 120°, and the shortcut needs both the sine and the cosine of the whole angle."
    - do: 'Work the bottom: 1 + cos 120° = 1 + (−[[1|2]]) = [[1|2]].'
      because: 'Adding a negative subtracts it: 1 − [[1|2]] = [[1|2]].'
    - do: 'Divide: [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] × 2 = √{3}.'
      because: Dividing by [[1|2]] is multiplying by its flip, 2.
    - do: 'Read the sign: the top, sin 120°, is positive, so the answer is positive.'
      because: 'The shortcut carries its own sign. It agrees with the quadrant: 60° is in Quadrant I, where tangent is positive.'
    a: tan 60° = √{3}
    check: The other sign-free form gives [[1 − cos 120°|sin 120°]] = (1 + [[1|2]]) ÷ [[√{3}|2]] = [[3|2]] × [[2|√{3}]] = [[3|√{3}]] = √{3}, since 3 = √{3} × √{3}. The 30-60-90 triangle also gives tan 60° = [[√{3}|1]] = √{3}.
    id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/parts/the-tangent-of-a-half-angle/example
  counter:
  - wrong: 'Halve the tangent: tan 60° = [[tan 120°|2]] = −[[√{3}|2]].'
    why: Halving an angle does not halve its tangent. tan 120° = −√{3}, so half of it is negative, but 60° is in Quadrant I, where tangent is positive.
    right: tan 60° = [[sin 120°|1 + cos 120°]] = [[√{3}|2]] ÷ [[1|2]] = √{3}.
  tips:
  - Use [[sin t|1 + cos t]] when you know sin t; if you have already found sin [[t|2]] and cos [[t|2]], divide them instead. Either way, the sign of tan [[t|2]] must match the sign of sin t.
```

## Common mistakes

```quarry-counter
- wrong: t = 300° ends in Quadrant IV, where cosine is positive, so cos 150° = +[[√{3}|2]].
  why: The formula's answer is the cosine of [[t|2]] = 150°, and 150° is in Quadrant II, where cosine is negative. Quadrant IV belongs to t, which is not the angle you were asked about.
  right: cos 150° = −√{(1 + [[1|2]]) ÷ 2} = −√{[[3|4]]} = −[[√{3}|2]].
- wrong: 'Halve the sine: sin 30° = [[sin 60°|2]] = [[√{3}|4]].'
  why: Halving an angle does not halve its sine. [[√{3}|4]] ≈ 0.433 (rounded), but sin 30° = [[1|2]] = 0.5.
  right: sin 30° = √{(1 − cos 60°) ÷ 2} = √{[[1|4]]} = [[1|2]].
- wrong: Stop at sin [[t|2]] = ±[[4|5]].
  why: One angle has one sine. The ± in the formula is a question; an answer that keeps it claims two different values at once.
  right: With [[π|2]] < [[t|2]] < [[3π|4]], Quadrant II, sine is positive, so sin [[t|2]] = [[4|5]].
- wrong: 'Forget the root: with t = 60°, sin 30° = (1 − [[1|2]]) ÷ 2 = [[1|4]].'
  why: (1 − cos t) ÷ 2 is sin² [[t|2]], the power-reducing formula. [[1|4]] is the square of sin 30°, not sin 30° itself.
  right: 'Take the root last: sin 30° = √{[[1|4]]} = [[1|2]].'
- wrong: 'Swap the signs inside: sin [[t|2]] = ±√{[[1 + cos t|2]]}.'
  why: 'Test at t = 0: this gives √{[[1 + 1|2]]} = 1, but sin 0 = 0.'
  right: 'Sine takes the minus: √{[[1 − cos 0|2]]} = √{0} = 0 = sin 0.'
```

## Tips

- Memory cue, **the half decides**: halve the bounds on t, circle the quadrant of [[t|2]], and write its sign before you do any arithmetic.
- Which formula gets the minus? Test at t = 0, where [[t|2]] = 0: sin 0 = 0 needs √{[[1 − 1|2]]} = 0, so sine takes 1 − cos t; cos 0 = 1 needs √{[[1 + 1|2]]} = 1, so cosine takes 1 + cos t.
- Check every answer pair: sin² [[t|2]] + cos² [[t|2]] must be 1, and cos² [[t|2]] − sin² [[t|2]] must give back cos t, by the double-angle formula with [[t|2]] as the angle.
- A quadrant name alone does not fix [[t|2]]: one more full turn on t moves [[t|2]] half a turn, which flips the signs of its sine and cosine. t = 60° gives sin 30° = [[1|2]], but t = 420° gives sin 210° = −[[1|2]]. So read the bounds the problem gives; if it names only a quadrant, give both sine and cosine answers, one for each place [[t|2]] can land, or ask for the bounds. The tangent is the same in both places.
- Keep the ± in your work until the last line, then replace it with the one sign the bounds give. When the bounds fix the quadrant of [[t|2]], the final answer carries one sign, never ±.

## Reminders

```quarry-remind
- skill: The power-reducing formulas
  text: 'sin² u = [[1 − cos 2u|2]] and cos² u = [[1 + cos 2u|2]]. With u = 30°: (1 − cos 60°) ÷ 2 = (1 − [[1|2]]) ÷ 2 = [[1|4]], and ([[1|2]])² = [[1|4]] = sin² 30°.'
- skill: Undoing a square gives two answers
  text: x² = 9 has two solutions, 3 and −3, written x = ±3, because 3 · 3 = 9 and (−3) · (−3) = 9.
- skill: Square root of a fraction
  text: 'Root the top and bottom separately: √{[[16|25]]} = [[√{16}|√{25}]] = [[4|5]]. If a root is left in the bottom, rationalize: [[1|√{5}]] = [[1 · √{5}|√{5} · √{5}]] = [[√{5}|5]].'
- skill: Halving the bounds on t
  text: 'Divide every part by 2; 2 is positive, so the < signs stay: π < t < [[3π|2]] becomes [[π|2]] < [[t|2]] < [[3π|4]], which is 90° to 135°, Quadrant II.'
- skill: Signs by quadrant
  text: 'All Students Take Calculus: Quadrant I all positive, II only sine, III only tangent, IV only cosine. Example: 150° is in II, so sin 150° > 0 and cos 150° < 0.'
- skill: Subtracting a negative, then halving a fraction
  text: "1 − (−[[7|25]]) = 1 + [[7|25]] = [[25|25]] + [[7|25]] = [[32|25]]. To divide by 2, double the bottom and reduce: [[32|25]] ÷ 2 = [[32|50]] = [[16|25]]."
- skill: Dividing by a fraction
  text: 'Multiply by its flip: [[4|5]] ÷ [[3|5]] = [[4|5]] × [[5|3]] = [[20|15]] = [[4|3]].'
- skill: The reference triangle
  text: 'cos t = −[[7|25]] with t in Quadrant III: adjacent 7, hypotenuse 25, opposite √{25² − 7²} = √{625 − 49} = √{576} = 24. Sine is negative in III, so sin t = −[[24|25]].'
- skill: The double-angle formulas
  text: 'With [[t|2]] as the angle, twice it is t: sin t = 2 sin [[t|2]] cos [[t|2]] and cos t = cos² [[t|2]] − sin² [[t|2]]. Example: 2 sin 30° cos 30° = 2 · [[1|2]] · [[√{3}|2]] = [[√{3}|2]] = sin 60°.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: everything positive, perfect squares'
  q: cos t = [[1|9]] and 0 < t < [[π|2]]. Find sin [[t|2]].
  steps:
  - do: 'Say what it asks: cos t is [[1|9]], t is in Quadrant I, and you want the sine of half of t.'
    because: The sine of a half angle from cos t calls for the sine half-angle formula.
  - do: 'Halve the bounds: 0 < [[t|2]] < [[π|4]], which is 0° to 45°, Quadrant I. Sine is positive.'
    because: Dividing every part by 2 halves the angle, and everything is positive in Quadrant I.
  - do: 'Inside the root: 1 − [[1|9]] = [[9|9]] − [[1|9]] = [[8|9]], and [[8|9]] ÷ 2 = [[8|18]] = [[4|9]].'
    because: The sine formula takes 1 − cos t and halves it; dividing by 2 doubles the bottom, then reduce.
  - do: 'Root with the + sign: sin [[t|2]] = √{[[4|9]]} = [[2|3]].'
    because: √{4} = 2 and √{9} = 3, and sine is positive here.
  a: sin [[t|2]] = [[2|3]]
  check: 'Rebuild cos t with the form cos 2u = 1 − 2 sin² u, using u = [[t|2]]: 1 − 2 · [[4|9]] = 1 − [[8|9]] = [[1|9]], the value we started with.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/ladder/rung-1-everything-positive-perfect-squares
- title: 'Rung 2: a root left in the bottom'
  q: cos t = [[1|5]] and 0 < t < [[π|2]]. Find cos [[t|2]].
  steps:
  - do: 'Say what it asks: cos t is [[1|5]], t is in Quadrant I, and you want the cosine of half of t.'
    because: That calls for the cosine half-angle formula, which has 1 + cos t inside.
  - do: 'Halve the bounds: 0 < [[t|2]] < [[π|4]], Quadrant I. Cosine is positive.'
    because: Everything is positive in Quadrant I.
  - do: 'Inside the root: 1 + [[1|5]] = [[6|5]], and [[6|5]] ÷ 2 = [[6|10]] = [[3|5]].'
    because: "1 = [[5|5]], so the sum is [[6|5]]; dividing by 2 doubles the bottom, then reduce."
  - do: 'Root: √{[[3|5]]} = [[√{3}|√{5}]].'
    because: Root the top and the bottom separately.
  - do: 'Rationalize: [[√{3}|√{5}]] × [[√{5}|√{5}]] = [[√{15}|5]].'
    because: Multiplying top and bottom by √{5} keeps the value and clears the root from the bottom, since √{5} · √{5} = 5 and √{3} · √{5} = √{15}.
  a: cos [[t|2]] = [[√{15}|5]]
  check: 'Square the answer: ([[√{15}|5]])² = [[15|25]] = [[3|5]], the inside we found. Then the form cos 2u = 2 cos² u − 1 with u = [[t|2]] gives 2 · [[3|5]] − 1 = [[6|5]] − [[5|5]] = [[1|5]] = cos t.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/ladder/rung-2-a-root-left-in-the-bottom
- title: 'Rung 3: t''s cosine is negative, the half angle''s is not'
  q: cos t = −[[7|25]] and [[π|2]] < t < π. Find sin [[t|2]] and cos [[t|2]].
  steps:
  - do: 'Say what it asks: cos t is −[[7|25]], t is in Quadrant II, and you want the sine and cosine of half of t.'
    because: Both half-angle formulas take cos t as their input.
  - do: 'Halve the bounds: [[π|4]] < [[t|2]] < [[π|2]], which is 45° to 90°, Quadrant I. Both answers are positive.'
    because: 'In Quadrant I everything is positive. Here is the gotcha: t is in Quadrant II, where cosine is negative, but the half angle is not, so cos [[t|2]] is positive.'
  - do: 'Sine inside: 1 − (−[[7|25]]) = [[32|25]], and [[32|25]] ÷ 2 = [[32|50]] = [[16|25]].'
    because: 'Subtracting a negative adds it: [[25|25]] + [[7|25]] = [[32|25]]; dividing by 2 doubles the bottom, then reduce.'
  - do: 'Sine root: sin [[t|2]] = √{[[16|25]]} = [[4|5]].'
    because: √{16} = 4 and √{25} = 5; no root is left in the bottom.
  - do: 'Cosine inside: 1 + (−[[7|25]]) = [[18|25]], and [[18|25]] ÷ 2 = [[18|50]] = [[9|25]].'
    because: 'Adding a negative subtracts it: [[25|25]] − [[7|25]] = [[18|25]]; then halve and reduce.'
  - do: 'Cosine root: cos [[t|2]] = √{[[9|25]]} = [[3|5]].'
    because: √{9} = 3 and √{25} = 5.
  a: |-
    sin [[t|2]] = [[4|5]]
    cos [[t|2]] = [[3|5]]
  check: 'Use the squares before the roots: sin² [[t|2]] = [[16|25]] and cos² [[t|2]] = [[9|25]]. They add to [[25|25]] = 1, and cos² [[t|2]] − sin² [[t|2]] = [[9|25]] − [[16|25]] = −[[7|25]] = cos t, as the double-angle formula requires.'
  visual:
    kind: angle
    params:
      deg: 53
      hi: term
      label: '[[t|2]]'
    caption: Half of t lands between 45° and 90°, in Quadrant I, where sine and cosine are both positive.
  id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/ladder/rung-3-t-s-cosine-is-negative-the-half-angle-s-is-not
- title: 'Rung 4: start from sine; the half angle changes quadrant'
  q: sin t = −[[15|17]] and [[3π|2]] < t < 2π. Find sin [[t|2]], cos [[t|2]] and tan [[t|2]].
  steps:
  - do: 'Say what it asks: you know sin t, not cos t; t is in Quadrant IV; you want all three values of [[t|2]].'
    because: The half-angle formulas need cos t, so finding it comes first.
  - do: 'Find cos t with the reference triangle: opposite 15, hypotenuse 17, adjacent √{17² − 15²} = √{289 − 225} = √{64} = 8. Cosine is positive in Quadrant IV, so cos t = [[8|17]].'
    because: The Pythagorean theorem gives the missing side, and All Students Take Calculus gives cosine's sign in Quadrant IV.
  - do: 'Halve the bounds: [[3π|4]] < [[t|2]] < π, which is 135° to 180°, Quadrant II. Sine +, cosine −, tangent −.'
    because: In Quadrant II only sine is positive. t was in Quadrant IV; its half moved to Quadrant II.
  - do: 'Sine: 1 − [[8|17]] = [[9|17]], and [[9|17]] ÷ 2 = [[9|34]]. So sin [[t|2]] = √{[[9|34]]} = [[3|√{34}]] = [[3√{34}|34]].'
    because: The sine formula halves 1 − cos t; √{9} = 3, sine is positive in Quadrant II, and multiplying top and bottom by √{34} clears the root from the bottom.
  - do: 'Cosine: 1 + [[8|17]] = [[25|17]], and [[25|17]] ÷ 2 = [[25|34]]. So cos [[t|2]] = −√{[[25|34]]} = −[[5|√{34}]] = −[[5√{34}|34]].'
    because: The cosine formula halves 1 + cos t; √{25} = 5, cosine is negative in Quadrant II, and rationalize the same way.
  - do: 'Tangent: [[3|√{34}]] ÷ (−[[5|√{34}]]) = −[[3|5]].'
    because: 'Divide before rationalizing: both have the bottom √{34}, which cancels, like [[3|7]] ÷ [[5|7]] = [[3|5]]. A positive divided by a negative is negative.'
  a: |-
    sin [[t|2]] = [[3√{34}|34]]
    cos [[t|2]] = −[[5√{34}|34]]
    tan [[t|2]] = −[[3|5]]
  check: 'The sign-free tangent: [[sin t|1 + cos t]] = (−[[15|17]]) ÷ [[25|17]] = −[[15|25]] = −[[3|5]], a match. And sin² [[t|2]] + cos² [[t|2]] = [[9|34]] + [[25|34]] = [[34|34]] = 1.'
  visual:
    kind: angle
    params:
      deg: 149
      hi: term
      label: '[[t|2]]'
    caption: 'Half of t lands between 135° and 180°, in Quadrant II: above the x-axis and left of the y-axis.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/ladder/rung-4-start-from-sine-the-half-angle-changes-quadrant
- title: 'Rung 5: more than a full turn'
  q: cos t = −[[1|8]] and 450° < t < 540°. Find sin [[t|2]], cos [[t|2]] and tan [[t|2]].
  steps:
  - do: 'Say what it asks: t is more than one full turn, cos t is −[[1|8]], and you want all three values of [[t|2]].'
    because: The formulas take cos t no matter how many turns t makes; only the sign needs the bounds.
  - do: 'Halve the bounds: 225° < [[t|2]] < 270°, Quadrant III. Sine −, cosine −, tangent +.'
    because: 'Dividing every part by 2 halves the angle, and in Quadrant III only tangent is positive. The gotcha: 90° < t − 360° < 180°, so t ends in Quadrant II, where sine is positive; that sign does not carry over to [[t|2]].'
  - do: 'Sine: 1 − (−[[1|8]]) = [[9|8]], and [[9|8]] ÷ 2 = [[9|16]]. So sin [[t|2]] = −√{[[9|16]]} = −[[3|4]].'
    because: Subtracting a negative adds it; halve, take the root, and use the minus from step 2.
  - do: 'Cosine: 1 + (−[[1|8]]) = [[7|8]], and [[7|8]] ÷ 2 = [[7|16]]. So cos [[t|2]] = −√{[[7|16]]} = −[[√{7}|4]].'
    because: Adding a negative subtracts it; √{16} = 4, while 7 is not a perfect square, so √{7} stays.
  - do: 'Tangent: (−[[3|4]]) ÷ (−[[√{7}|4]]) = [[3|√{7}]] = [[3√{7}|7]].'
    because: The 4s cancel, a negative divided by a negative is positive (tangent's sign in Quadrant III), and multiplying top and bottom by √{7} clears the bottom.
  a: |-
    sin [[t|2]] = −[[3|4]]
    cos [[t|2]] = −[[√{7}|4]]
    tan [[t|2]] = [[3√{7}|7]]
  check: 'Find sin t a second way: t ends in Quadrant II, where sine is positive; the reference triangle has adjacent 1 and hypotenuse 8, so the opposite side is √{64 − 1} = √{63} = 3√{7} (because 63 = 9 × 7 and √{9} = 3), and sin t = [[3√{7}|8]]. Then 2 sin [[t|2]] cos [[t|2]] = 2 · (−[[3|4]]) · (−[[√{7}|4]]) = [[6√{7}|16]] = [[3√{7}|8]], a match, and [[sin t|1 + cos t]] = [[3√{7}|8]] ÷ [[7|8]] = [[3√{7}|7]] = tan [[t|2]].'
  visual:
    kind: angle
    params:
      deg: 229
      hi: term
      label: '[[t|2]]'
    caption: Half of t lands between 225° and 270°, in Quadrant III, below and left of the center, where sine and cosine are both negative.
  id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/ladder/rung-5-more-than-a-full-turn
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/flash/what-goes-under-the-square-root
  q: What goes under the square root in the half-angle formulas for sine, cosine and tangent?
  a: |-
    Sine: [[1 − cos t|2]]
    Cosine: [[1 + cos t|2]]
    Tangent: [[1 − cos t|1 + cos t]], sine's top over cosine's top
    Check at t = 0, where cos t = 1 and [[t|2]] = 0: sine's gives √{[[0|2]]} = 0 = sin 0, and cosine's gives √{[[2|2]]} = 1 = cos 0. If you swap the two, sine gives 1 instead of 0, which is wrong.
- id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/flash/why-is-there-a-in
  q: Why is there a ± in front of the square root in a half-angle formula?
  a: 'Each formula starts from an equation for a square, such as cos² [[t|2]] = [[1 + cos t|2]], and then takes the square root of both sides. Squaring erases signs: ([[2|3]])² and (−[[2|3]])² are both [[4|9]]. So the root reports only the size, and the quadrant of [[t|2]] has to supply the sign.'
- id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/flash/to-choose-the-sign-do-you
  q: To choose the sign, do you look at the quadrant of t or the quadrant of [[t|2]]?
  a: 'The quadrant of [[t|2]]. On the Ferris wheel, the sign depends on where the seat was halfway through the ride, not where it ended up. Divide both bounds on t by 2: if [[π|2]] < t < π, then [[π|4]] < [[t|2]] < [[π|2]], which is Quadrant I, so cos [[t|2]] is positive even though cos t is negative.'
- id: trigonometry/double-angle-and-half-angle-formulas/the-half-angle-formulas-and-the-sign-of-the-answer/flash/if-cos-t-1-9-and
  q: If cos t = [[1|9]] and [[3π|2]] < t < 2π, what is cos [[t|2]]?
  a: |-
    cos [[t|2]] = −[[√{5}|3]]
    Sign: halving the bounds gives [[3π|4]] < [[t|2]] < π, Quadrant II, so the answer is negative even though cos t is positive.
    Size: 1 + [[1|9]] = [[10|9]], half of that is [[5|9]], and √{[[5|9]]} = [[√{5}|3]].
    Check: 1 − [[1|9]] = [[8|9]], half is [[4|9]], so sin² [[t|2]] = [[4|9]], and [[4|9]] + [[5|9]] = 1.
```
