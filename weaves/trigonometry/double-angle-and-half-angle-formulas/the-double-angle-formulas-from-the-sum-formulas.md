---
id: "0d8a29c8-3ab9-58d0-906b-8c735d2e47f4"
slug: the-double-angle-formulas-from-the-sum-formulas
title: The double-angle formulas from the sum formulas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The double-angle formulas from the sum formulas

## In plain words

Picture a Ferris wheel whose radius is 1. Turn through an angle t, starting at the right side and going up: your height above the hub is sin t, and your distance to the right of the hub is cos t. Now turn twice as far, through 2t. Are you twice as high? No. A quarter turn takes you to the top, height 1, but twice that, a half turn, brings you back level with the hub, height 0. So you cannot double the old answer. A **double-angle formula** gives the sine, cosine or tangent of 2t from the values at t. You already have the tool to build one: the sum formulas handle a + b, and 2t is t + t.

## Picture

```quarry-visual
kind: split
params:
  total: 90
  first: 45
  labels:
  - t
  - t
caption: 'The doubled angle 2t is the angle t laid down twice in a row: here two 45° angles make 90°.'
```

![An angle of 90° split into 45° and 45°.](./assets/diagrams/the-double-angle-formulas-from-the-sum-formulas-picture-1.svg)

## Why it works

An angle of 2t is the angle t turned twice, one copy after the other: 2t = t + t. The sum formulas for sine and cosine hold for every pair of angles, including two equal angles; the tangent sum formula holds wherever tan a and tan b exist and 1 − tan a tan b ≠ 0. Put t in for both a and b. For sine, sin(t + t) = sin t cos t + cos t sin t: the same product twice, which is 2 sin t cos t. For cosine, cos(t + t) = cos² t − sin² t, since cos t cos t is cos² t and sin t sin t is sin² t.

## The rule

For every angle t: sin 2t = 2 sin t cos t and cos 2t = cos² t − sin² t.
For every angle t whose tangent exists, with tan t ≠ 1 and tan t ≠ −1: tan 2t = [[2 tan t|1 − tan² t]].

## How to do it

1. Say in plain words what is asked: "find sin 2t" means "find the sine of the angle twice as big as t", not "double the sine of t".
2. List what the formula needs, with signs: sin t and cos t for sin 2t and cos 2t; tan t for tan 2t, where tan t = [[sin t|cos t]].
3. Write the formula, then put each value in parentheses where its name was.
4. Work in order: squares first, then products, then the subtraction; for tan 2t, finish the top and the bottom before you divide.
5. Check a second way: (sin 2t)² + (cos 2t)² must be 1, and tan 2t must equal [[sin 2t|cos 2t]].

## Table

```quarry-table
head:
- t
- "2t"
- sin 2t, read off the circle
- "2 sin t cos t"
- "2 sin t, the wrong guess"
- cos 2t, read off the circle
- cos² t − sin² t
rows:
- - "30°"
  - "60°"
  - '[[√{3}|2]]'
  - '[[√{3}|2]]'
  - "1"
  - '[[1|2]]'
  - '[[1|2]]'
- - "45°"
  - "90°"
  - "1"
  - "1"
  - √{2} ≈ 1.41
  - "0"
  - "0"
- - "60°"
  - "120°"
  - '[[√{3}|2]]'
  - '[[√{3}|2]]'
  - √{3} ≈ 1.73
  - −[[1|2]]
  - −[[1|2]]
- - "90°"
  - "180°"
  - "0"
  - "0"
  - "2"
  - −1
  - −1
```

## Worked example

```quarry-example
title: All three formulas with a negative cosine
q: An angle t has sin t = [[20|29]] and cos t = −[[21|29]]. Find sin 2t, cos 2t and tan 2t, and say which quadrant 2t ends in.
steps:
- do: 'Say what is asked: the sine, cosine and tangent of the angle twice as big as t, from the two values given, and then where that doubled angle ends.'
  because: 'sin 2t means sin(2t): the 2 belongs to the angle, so we use the formulas, not 2 · sin t.'
- do: 'Note the signs: sin t is positive and cos t is negative, so t ends in quadrant II.'
  because: Quadrant II is the one where sine is positive and cosine is negative. Keeping each sign attached prevents slips later.
- do: sin 2t = 2 · [[20|29]] · (−[[21|29]]).
  because: sin 2t = 2 sin t cos t, with each value in parentheses so its sign comes along.
- do: 'Multiply: sin 2t = −[[2 · 20 · 21|29 · 29]] = −[[840|841]].'
  because: 'Multiply the tops and the bottoms: 2 · 20 · 21 = 840 and 29 · 29 = 841. One negative factor makes the product negative.'
- do: cos 2t = (−[[21|29]])² − ([[20|29]])² = [[441|841]] − [[400|841]].
  because: 'cos 2t = cos² t − sin² t, cosine first. A negative squared is positive: 21² = 441, 20² = 400, 29² = 841.'
- do: 'Subtract: cos 2t = [[41|841]].'
  because: 'The bottoms match, so subtract the tops: 441 − 400 = 41.'
- do: tan t = [[20|29]] ÷ (−[[21|29]]) = [[20|29]] · (−[[29|21]]) = −[[20|21]].
  because: tan t = [[sin t|cos t]]. Dividing by a fraction is multiplying by its flip, and the 29s cancel.
- do: 'Top of the tangent formula: 2 tan t = 2 · (−[[20|21]]) = −[[40|21]].'
  because: Doubling a fraction doubles its top.
- do: 'Bottom: 1 − tan² t = 1 − [[400|441]] = [[441|441]] − [[400|441]] = [[41|441]].'
  because: (−[[20|21]])² = [[400|441]], and writing 1 as [[441|441]] gives both fractions the same bottom.
- do: 'Divide: tan 2t = −[[40|21]] ÷ [[41|441]] = −[[40|21]] · [[441|41]] = −[[40 · 21|41]] = −[[840|41]].'
  because: Multiply by the flip. 441 ÷ 21 = 21, so the 21 on the bottom cancels into 441 and leaves 21 on top; 40 · 21 = 840.
- do: sin 2t is negative and cos 2t is positive, so 2t ends in quadrant IV.
  because: Quadrant IV is the one where sine is negative and cosine is positive.
a: |-
  sin 2t = −[[840|841]]
  cos 2t = [[41|841]]
  tan 2t = −[[840|41]]
  2t ends in quadrant IV
check: 'Two checks. First, tan 2t = [[sin 2t|cos 2t]] = −[[840|841]] ÷ [[41|841]] = −[[840|841]] · [[841|41]] = −[[840|41]], the same as the tangent formula gave. Second, every point on the unit circle is 1 from the center, so by the Pythagorean theorem (sin 2t)² + (cos 2t)² must be 1: (−[[840|841]])² + ([[41|841]])² = [[705600 + 1681|707281]] = [[707281|707281]] = 1, since 841² = 707281.'
visuals:
- kind: point_r
  params:
    x: -21
    "y": 20
  caption: 'P = (−21, 20) lies 29 from the origin, so this angle has sin = [[20|29]] and cos = −[[21|29]]: it ends in quadrant II.'
- kind: quadrants
  params: {}
  caption: Sine negative with cosine positive happens only in quadrant IV, so that is where 2t ends.
id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/example
```

## The trap

Reading sin 2t as 2 sin t. The 2 sits inside the sine, on the angle, so it doubles the turn, not the answer, and doubling the turn does not double the height: sin 30° = [[1|2]], but sin 60° = [[√{3}|2]] ≈ 0.87 (rounded), not 1. To avoid it, say "sine of two t" out loud and reach for 2 sin t cos t, which needs the cosine too. The same goes for cos 2t and tan 2t.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Lay the angle t down, then lay the same angle again, starting where the first one ended. Together they make 2t, the way two equal slices of pizza side by side make a wedge twice as wide. The sum formulas are made for "one angle, then another". Here the two angles are twins, so a and b both become t.
  visual:
    kind: wedges
    params:
      total: 12
      count: 2
      unit: t
    caption: Each wedge is one copy of t, here 30°; two wedges side by side make 2t, here 60°.
- label: As a story
  text: 'Think of the sine sum formula as a machine with two slots, one for a and one for b. It works for whatever you put in the slots. Put the same angle t in both. Out comes the sine of t + t, which is sin 2t, written with only sin t and cos t. Nothing new was invented: a double-angle formula is the old machine fed the same angle twice.'
  visual:
    kind: machine
    params:
      input: a = t and b = t
      rule: sin(a + b) = sin a cos b + cos a sin b
      output: sin 2t = 2 sin t cos t
    caption: Feed the sum formula the same angle in both slots, and the double-angle formula comes out.
- label: Why it must be true
  text: 'The sum formula is true for every pair of angles, so it is true for the pair t and t. Write it out: sin(t + t) = sin t · cos t + cos t · sin t. The two products hold the same numbers in a different order, and order does not change a product: 2 · 3 = 3 · 2. One of a thing plus one more of the same thing is two of it, so the right side is 2 sin t cos t. The same move on cos(a + b) gives cos t · cos t − sin t · sin t, and a number times itself is its square: cos² t − sin² t.'
- label: With numbers
  text: 'Take t = 90°, so 2t = 180°. You know sin 90° = 1 and cos 90° = 0, and also sin 180° = 0 and cos 180° = −1. The formulas agree: sin 2t = 2 · 1 · 0 = 0 and cos 2t = 0² − 1² = −1. The tempting guess 2 sin 90° = 2 cannot be right, because a point on a circle of radius 1 is never 2 units high.'
- label: As a picture of the mistake
  text: 'The picture plots two curves: for each angle x along the bottom, the solid curve''s height is sin 2x and the dashed curve''s height is 2 sin x. The solid curve repeats twice as often but never rises above 1. The dashed curve climbs to 2. They are different curves, so doubling the angle is not the same move as doubling the value. The double-angle formula says exactly what doubling the angle does.'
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
      - -2.5
      - 2.5
      compare:
        fn: sin
        A: 2
        w: 1
        phi: 0
        B: 0
      hlines:
      - 1
      - -1
    caption: 'Solid: sin 2x stays between −1 and 1. Dashed: 2 sin x reaches 2. Different curves, so sin 2t is not 2 sin t.'
```

## Ways to say and write it

```quarry-forms
words: Say "sine of two t equals two sine t cosine t", "cosine of two t equals cosine squared t minus sine squared t", and "tangent of two t equals two tangent t over one minus tangent squared t".
sentence: The sine of an angle twice as big as t equals two times the sine of t times the cosine of t, and the cosine of that doubled angle equals the square of the cosine of t minus the square of the sine of t.
math:
- sin 2t = sin(t + t) = 2 sin t cos t
- cos 2t = cos(t + t) = cos² t − sin² t
- tan 2t = tan(t + t) = [[2 tan t|1 − tan² t]]
- 'In degrees, with t = 30°: sin(2 · 30°) = 2 sin 30° cos 30°'
analogy: Riding a Ferris wheel twice as far around does not lift you twice as high. A double-angle formula tells you where you really end up, using where you were after the first stretch.
visual:
  kind: note
  params:
    lines:
    - sin 2t = 2 sin t cos t
    - cos 2t = cos² t − sin² t
    - tan 2t = [[2 tan t|1 − tan² t]]
    - sin 2t ≠ 2 sin t, in general
  caption: The three double-angle formulas on one card, with the mistake to avoid on the last line.
```

## Strategy

```quarry-strategy
title: Rebuilding a double-angle formula from a sum formula
steps:
- Write the sum formula for the function you need, with a and b.
- Put t in place of every a and every b. This is allowed because the sum formula holds for every pair of angles, including two equal ones.
- 'Rewrite the left side: sin(t + t) is sin 2t, cos(t + t) is cos 2t, and tan(t + t) is tan 2t.'
- 'On the right, write a value times itself as a square: cos t · cos t = cos² t.'
- 'Add terms that are the same product in a different order: sin t cos t + cos t sin t = 2 sin t cos t.'
- 'Test the result at t = 0°: sin 2t must give 0, cos 2t must give 1, and tan 2t must give 0.'
flow:
- ask: Is the function you need sine?
  "yes": Start from sin(a + b) = sin a cos b + cos a sin b. With a = b = t it becomes sin 2t = 2 sin t cos t.
  "no": Go on.
- ask: Is it cosine?
  "yes": Start from cos(a + b) = cos a cos b − sin a sin b. With a = b = t it becomes cos 2t = cos² t − sin² t.
  "no": 'It is tangent: go on.'
- ask: Does tan t have a value (cos t ≠ 0)?
  "yes": Start from tan(a + b) = [[tan a + tan b|1 − tan a · tan b]]. With a = b = t it becomes tan 2t = [[2 tan t|1 − tan² t]]. Go on.
  "no": Find sin 2t and cos 2t instead, then tan 2t = [[sin 2t|cos 2t]].
- ask: Is the bottom 1 − tan² t equal to 0? That happens when tan t = 1 or tan t = −1, since 1 − 1² = 0 and 1 − (−1)² = 0.
  "yes": 'Stop: tan 2t has no value, because 2t points straight up or straight down.'
  "no": Divide the top by the bottom.
```

## Going further

```quarry-parts
- title: The sine of a doubled angle
  plain: 'To find the sine of the doubled angle, take the sine of t and the cosine of t, multiply them, and double the result. You need both numbers, the way you need both the length and the width of a rug to find its area: the length alone is not enough. That is why sin t by itself does not settle sin 2t: it fixes the size of cos t but not its sign (except when sin t is 0, 1 or −1, where sin 2t is 0 either way).'
  facts:
  - 'Formula: sin 2t = 2 sin t cos t'
  - 'Comes from: sin(a + b) = sin a cos b + cos a sin b with a = t and b = t'
  - 'Needs: both sin t and cos t, each with its sign'
  - 'Sign: positive when sin t and cos t have the same sign, negative when their signs differ, and 0 when either one is 0'
  - 'Not: 2 sin t, which can reach 2, while a sine is never more than 1'
  visual:
    kind: unit_circle
    params:
      deg: 60
      label: "2t"
    caption: With t = 30°, the doubled angle is 60°; the height of this point is sin 60° = [[√{3}|2]], the number the formula must give.
  example:
    title: Building sin 2t from the sine sum formula
    q: Start from sin(a + b) = sin a cos b + cos a sin b and find a formula for sin 2t.
    steps:
    - do: 'Say what is asked: write sin 2t using only sin t and cos t. Since 2t = t + t, we want sin(t + t).'
      because: Doubling an angle means turning through it twice, one copy after the other.
    - do: 'Put t in place of a and in place of b: sin(t + t) = sin t cos t + cos t sin t.'
      because: The sum formula is true for every pair of angles, so it is true when the two angles are the same.
    - do: Notice that cos t sin t is the same product as sin t cos t.
      because: 'Order does not change a product: 2 · 3 = 3 · 2.'
    - do: 'Add the two equal terms: sin t cos t + sin t cos t = 2 sin t cos t.'
      because: One of something plus one more of the same is two of it, as x + x = 2x.
    - do: 'Write the left side as sin 2t: sin 2t = 2 sin t cos t.'
      because: t + t = 2t.
    a: sin 2t = 2 sin t cos t
    check: 'Test it at t = 30°: 2 · sin 30° · cos 30° = 2 · [[1|2]] · [[√{3}|2]] = [[√{3}|2]], and the 30-60-90 triangle gives sin 60° = [[√{3}|2]] directly. They agree.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/parts/the-sine-of-a-doubled-angle/example
- title: The cosine of a doubled angle
  plain: 'To find the cosine of the doubled angle, square the cosine of t, square the sine of t, and subtract, cosine''s square first. Picture a tug-of-war: the square of the cosine pulls the answer up, the square of the sine pulls it down. When t is between 0° and 45°, the cosine is bigger, so the answer is positive. When t is between 45° and 90°, the sine is bigger, so the answer is negative. At exactly 45° they tie, and the answer is 0.'
  facts:
  - 'Formula: cos 2t = cos² t − sin² t'
  - 'Comes from: cos(a + b) = cos a cos b − sin a sin b with a = t and b = t'
  - 'cos² t means (cos t)²: find the cosine first, then square it'
  - 'Order: the cosine''s square comes first; swapping the order flips the sign of the answer'
  - The signs of sin t and cos t do not matter here, because squaring removes any minus sign
  visual:
    kind: unit_circle
    params:
      deg: 120
      label: "2t"
    caption: 'With t = 60°, the doubled angle is 120°; the point sits left of center, so cos 120° is negative: −[[1|2]].'
  example:
    title: Building cos 2t from the cosine sum formula
    q: Start from cos(a + b) = cos a cos b − sin a sin b and find a formula for cos 2t.
    steps:
    - do: 'Say what is asked: write cos 2t using only sin t and cos t. Since 2t = t + t, we want cos(t + t).'
      because: Doubling an angle is adding it to itself.
    - do: 'Put t in place of a and in place of b: cos(t + t) = cos t cos t − sin t sin t.'
      because: The sum formula holds for every pair of angles, including two equal ones.
    - do: 'Write each value times itself as a square: cos t cos t = cos² t and sin t sin t = sin² t.'
      because: A number times itself is its square, as 5 · 5 = 5², and cos² t is the short way to write (cos t)².
    - do: So cos 2t = cos² t − sin² t.
      because: The left side is cos(t + t) = cos 2t, and the minus sign comes along from the sum formula.
    a: cos 2t = cos² t − sin² t
    check: 'Test it at t = 60°: cos² 60° − sin² 60° = ([[1|2]])² − ([[√{3}|2]])² = [[1|4]] − [[3|4]] = −[[2|4]] = −[[1|2]]. And 120° is in quadrant II with reference angle 180° − 120° = 60°, where cosine is negative, so cos 120° = −cos 60° = −[[1|2]]. They agree.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/parts/the-cosine-of-a-doubled-angle/example
- title: The tangent of a doubled angle
  plain: To find the tangent of the doubled angle from the tangent of t, double tan t for the top, take 1 minus the square of tan t for the bottom, and divide. It comes from the tangent sum formula, the same way the other two came from theirs. Like any fraction, it breaks when its bottom is 0. That happens when tan t is 1 or −1, and then the doubled angle points straight up or straight down, where the tangent has no value.
  facts:
  - 'Formula: tan 2t = [[2 tan t|1 − tan² t]]'
  - 'Comes from: tan(a + b) = [[tan a + tan b|1 − tan a · tan b]] with a = t and b = t'
  - 'No value when tan t = 1 or tan t = −1: the bottom is 1 − 1² = 0 or 1 − (−1)² = 0'
  - 'Cannot start when tan t has no value (t = 90° or t = 270° on one turn): use tan 2t = [[sin 2t|cos 2t]] instead'
  - 'Second way, whenever cos 2t ≠ 0: tan 2t = [[sin 2t|cos 2t]]'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: √{3}
        adj: "1"
        hyp: "2"
    caption: 'Seen from its 60° corner, the 30-60-90 triangle has opposite √{3} and adjacent 1, so tan 60° = √{3}: the number the formula must give when t = 30°.'
  example:
    title: Building tan 2t from the tangent sum formula
    q: Start from tan(a + b) = [[tan a + tan b|1 − tan a · tan b]] and find a formula for tan 2t.
    steps:
    - do: 'Say what is asked: write tan 2t using only tan t. Since 2t = t + t, we want tan(t + t).'
      because: Doubling an angle is adding it to itself.
    - do: 'Put t in place of a and in place of b: tan(t + t) = [[tan t + tan t|1 − tan t · tan t]].'
      because: The sum formula holds for any two angles whose tangents exist, as long as its bottom is not 0, so it holds for t and t.
    - do: 'Top: tan t + tan t = 2 tan t.'
      because: One of something plus one more of the same is two of it.
    - do: 'Bottom: tan t · tan t = tan² t, so the bottom is 1 − tan² t.'
      because: A value times itself is its square.
    - do: So tan 2t = [[2 tan t|1 − tan² t]].
      because: The new top goes over the new bottom.
    a: tan 2t = [[2 tan t|1 − tan² t]]
    check: 'Test it at t = 30°, where tan 30° = [[1|√{3}]]: the top is [[2|√{3}]], the bottom is 1 − [[1|3]] = [[2|3]], and [[2|√{3}]] ÷ [[2|3]] = [[2|√{3}]] · [[3|2]] = [[3|√{3}]] = √{3}, because 3 = √{3} · √{3}. That is tan 60°. They agree.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/parts/the-tangent-of-a-doubled-angle/example
```

## Common mistakes

```quarry-counter
- wrong: 'sin 2t = 2 sin t, so at t = 30°: sin 60° = 2 · [[1|2]] = 1.'
  why: 'The 2 in sin 2t sits inside the sine: it doubles the angle, not the answer. sin 60° is [[√{3}|2]] ≈ 0.87 (rounded), not 1. At t = 90° the wrong rule gives 2 sin 90° = 2, and no sine is ever more than 1.'
  right: 'sin 2t = 2 sin t cos t: at t = 30°, 2 · [[1|2]] · [[√{3}|2]] = [[√{3}|2]], which is sin 60°.'
- wrong: 'cos 2t = 2 cos t, so at t = 60°: cos 120° = 2 · [[1|2]] = 1.'
  why: Doubling the angle does not double the cosine. 120° is in quadrant II, where cosine is negative, so the answer cannot be 1.
  right: cos 2t = cos² t − sin² t = [[1|4]] − [[3|4]] = −[[1|2]], which is cos 120°.
- wrong: Reading cos² t − sin² t as (cos t − sin t)².
  why: 'cos² t − sin² t squares each value first and then subtracts; (cos t − sin t)² subtracts first and then squares, which gives a different number. At t = 90°: (cos 90° − sin 90°)² = (0 − 1)² = 1, but cos 180° = −1. A square is never negative, yet cos 2t often is.'
  right: cos² 90° − sin² 90° = 0² − 1² = −1, which is cos 180°.
- wrong: tan 2t = [[2 tan t|1 + tan² t]], with a plus in the bottom.
  why: 'The bottom comes from the tangent sum formula, whose bottom has a minus: 1 − tan a · tan b. At t = 30°, where tan 30° = [[1|√{3}]], the plus version gives [[2|√{3}]] ÷ [[4|3]] = [[√{3}|2]], but tan 60° = √{3}.'
  right: 'tan 2t = [[2 tan t|1 − tan² t]]: [[2|√{3}]] ÷ [[2|3]] = √{3}, which is tan 60°.'
- wrong: Using tan 2t = [[2 tan t|1 − tan² t]] at t = 90°.
  why: tan 90° has no value, because cos 90° = 0 would sit in the bottom of [[sin 90°|cos 90°]]. The formula has nothing to start from, yet tan 180° does have a value.
  right: 'Use tan 2t = [[sin 2t|cos 2t]]: sin 180° = 0 and cos 180° = −1, so tan 180° = [[0|−1]] = 0.'
```

## Tips

- Memory device: **sine mixes, cosine squares**. sin 2t mixes one sine with one cosine: 2 sin t cos t. cos 2t squares each and subtracts, cosine first: cos² t − sin² t.
- Test any version you write at t = 0°: the doubled angle is also 0°, so sin 2t must be 0, cos 2t must be 1 and tan 2t must be 0. The formulas give 2 · 0 · 1 = 0, 1² − 0² = 1 and [[2 · 0|1 − 0²]] = 0. The swapped order sin² t − cos² t gives 0 − 1 = −1, so that order is wrong.
- You do not need to memorize these cold: write the sum formula, put t in for both a and b, and tidy up. It takes about ten seconds. sin 2t = 2 sin t cos t comes up so often that you will soon know it from use.
- After finding sin 2t and cos 2t, square both and add. You must get 1, because the point for 2t is on the unit circle. If you do not, look for a lost minus sign or a missed square.
- Put a negative value in parentheses before squaring it: with cos t = −[[3|5]], cos² t = (−[[3|5]])² = [[9|25]], not −[[9|25]].

## Reminders

```quarry-remind
- skill: The sum formulas
  text: 'sin(a + b) = sin a cos b + cos a sin b and cos(a + b) = cos a cos b − sin a sin b. With a = 30° and b = 60°: sin 90° = [[1|2]] · [[1|2]] + [[√{3}|2]] · [[√{3}|2]] = [[1|4]] + [[3|4]] = 1, and cos 90° = [[√{3}|2]] · [[1|2]] − [[1|2]] · [[√{3}|2]] = 0.'
- skill: The tangent sum formula
  text: 'tan(a + b) = [[tan a + tan b|1 − tan a · tan b]]. With a = 45° and b = 135°: tan 45° = 1 and tan 135° = −1, so tan 180° = [[1 + (−1)|1 − (1)(−1)]] = [[0|2]] = 0.'
- skill: Tangent from sine and cosine
  text: 'tan t = [[sin t|cos t]]. With t = 120°: [[√{3}|2]] ÷ (−[[1|2]]) = [[√{3}|2]] · (−2) = −√{3}.'
- skill: Reading sin 2t and sin² t
  text: 'sin 2t is sin(2t): double the angle, then take the sine. sin² t is (sin t)²: take the sine, then square it. With t = 30°: sin 2t = sin 60° = [[√{3}|2]], but sin² t = ([[1|2]])² = [[1|4]].'
- skill: Adding like terms
  text: 'One of a thing plus one more of the same thing is two of it, and the order of a product does not matter: x + x = 2x, and 3 · 5 + 5 · 3 = 2 · 15 = 30.'
- skill: Special angle values
  text: 'From the 30-60-90 triangle: sin 30° = [[1|2]], cos 30° = [[√{3}|2]], sin 60° = [[√{3}|2]], cos 60° = [[1|2]], tan 30° = [[1|√{3}]], tan 60° = √{3}. From the 45-45-90 triangle: sin 45° = cos 45° = [[√{2}|2]] and tan 45° = 1.'
- skill: The quarter-turn points
  text: On the unit circle, 90° is (0, 1), 180° is (−1, 0) and 270° is (0, −1). The x coordinate is the cosine and the y coordinate is the sine, so cos 180° = −1 and sin 270° = −1.
- skill: Reference angle and sign
  text: 'In quadrant II the reference angle is 180° minus the angle; in quadrant III it is the angle minus 180°. The quadrant gives the sign: cosine is negative in both, so cos 150° = −cos 30° = −[[√{3}|2]] and cos 210° = −cos 30° = −[[√{3}|2]].'
- skill: Multiplying fractions and signs
  text: 'Multiply the tops and multiply the bottoms; one negative factor makes the product negative: 2 · [[3|5]] · (−[[4|5]]) = −[[24|25]].'
- skill: Squaring a fraction
  text: 'Square the top and the bottom; a negative squared is positive: (−[[4|5]])² = [[16|25]], and ([[√{3}|2]])² = [[3|4]] because √{3} · √{3} = 3.'
- skill: Subtracting fractions
  text: 'With the same bottom, keep it and subtract the tops: [[9|25]] − [[16|25]] = −[[7|25]]. To subtract from 1, write 1 with that bottom first: 1 − [[1|3]] = [[3|3]] − [[1|3]] = [[2|3]].'
- skill: Dividing fractions
  text: 'Multiply by the flip of the second fraction: [[2|3]] ÷ [[4|9]] = [[2|3]] · [[9|4]] = [[18|12]] = [[3|2]].'
- skill: Dividing by zero
  text: 'A fraction with 0 on the bottom has no value: [[5|0]] is undefined, because no number times 0 gives 5.'
- skill: Order of operations
  text: 'Powers first, then multiplying, then adding or subtracting: 1 − 2 · 3² = 1 − 2 · 9 = 1 − 18 = −17.'
- skill: A calculator check
  text: 'Set the calculator to degree mode when the angle is in degrees. Test it: sin 30° should show 0.5.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a special angle, t = 45°'
  q: Use the double-angle formulas with t = 45° to find sin 90° and cos 90°.
  steps:
  - do: 'Say what is asked: 90° is 2 · 45°, so sin 90° is sin 2t and cos 90° is cos 2t with t = 45°.'
    because: The formulas build the doubled angle's values from the values at t.
  - do: 'Read the values at t: sin 45° = [[√{2}|2]] and cos 45° = [[√{2}|2]].'
    because: Both come from the 45-45-90 triangle.
  - do: sin 90° = 2 · [[√{2}|2]] · [[√{2}|2]] = 2 · [[2|4]] = 1.
    because: sin 2t = 2 sin t cos t. Multiply the tops, √{2} · √{2} = 2, and the bottoms, 2 · 2 = 4; then 2 · [[2|4]] = [[4|4]] = 1.
  - do: cos 90° = ([[√{2}|2]])² − ([[√{2}|2]])² = [[2|4]] − [[2|4]] = 0.
    because: cos 2t = cos² t − sin² t, and the two squares are equal, so their difference is 0.
  a: |-
    sin 90° = 1
    cos 90° = 0
  check: "90° points straight up, to the top of the unit circle, (0, 1). The x coordinate is cos 90° = 0 and the y coordinate is sin 90° = 1. Same answers."
  visual:
    kind: unit_circle
    params:
      deg: 90
      label: "2t"
    caption: 'At 90° the point is the top of the circle, (0, 1): cosine 0, sine 1.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/ladder/rung-1-a-special-angle-t-45
- title: 'Rung 2: two given fractions'
  q: An angle t has sin t = [[20|29]] and cos t = [[21|29]]. Find sin 2t and cos 2t.
  steps:
  - do: 'Say what is asked: the sine and the cosine of the angle twice as big as t, built from the two values given.'
    because: sin 2t and cos 2t are values at the doubled angle; we are not asked to double sin t or cos t.
  - do: sin 2t = 2 · [[20|29]] · [[21|29]] = [[2 · 20 · 21|29 · 29]] = [[840|841]].
    because: sin 2t = 2 sin t cos t. Multiply the tops, 2 · 20 · 21 = 840, and the bottoms, 29 · 29 = 841.
  - do: cos 2t = ([[21|29]])² − ([[20|29]])² = [[441|841]] − [[400|841]].
    because: 'cos 2t = cos² t − sin² t, cosine first. Square the top and the bottom of each: 21² = 441, 20² = 400, 29² = 841.'
  - do: 'Subtract: cos 2t = [[41|841]].'
    because: 'The bottoms match, so subtract the tops: 441 − 400 = 41.'
  a: |-
    sin 2t = [[840|841]]
    cos 2t = [[41|841]]
  check: Every point on the unit circle is 1 from the center, so by the Pythagorean theorem (sin 2t)² + (cos 2t)² must be 1. Here ([[840|841]])² + ([[41|841]])² = [[705600 + 1681|707281]] = [[707281|707281]] = 1, since 841² = 707281.
  visual:
    kind: point_r
    params:
      x: 21
      "y": 20
    caption: P = (21, 20) lies 29 from the origin, so this angle has sin = [[20|29]] and cos = [[21|29]].
  id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/ladder/rung-2-two-given-fractions
- title: 'Rung 3: reading sin 2t from right to left'
  q: Find the exact value of 4 sin 15° cos 15°.
  steps:
  - do: 'Say what is asked: one exact number, with no rounding. 15° is not an angle of a special triangle, so we cannot plug in known values.'
    because: That tells us to look for a formula that turns the product into a value we know.
  - do: 'Split the 4 as 2 · 2: 4 sin 15° cos 15° = 2 · (2 sin 15° cos 15°).'
    because: "2 · 2 = 4, and the part in parentheses now has the exact shape 2 sin t cos t, with t = 15°."
  - do: 'Read sin 2t = 2 sin t cos t from right to left: 2 sin 15° cos 15° = sin(2 · 15°) = sin 30°.'
    because: An equation says both sides are the same number, so it can be read in either direction.
  - do: sin 30° = [[1|2]], so 4 sin 15° cos 15° = 2 · [[1|2]] = 1.
    because: sin 30° comes from the 30-60-90 triangle, and the leftover 2 from the split multiplies it.
  a: "4 sin 15° cos 15° = 1"
  check: With a calculator in degree mode, sin 15° ≈ 0.2588 and cos 15° ≈ 0.9659 (both rounded), and 4 · 0.2588 · 0.9659 ≈ 0.9999, which is 1 up to the rounding.
  visual:
    kind: note
    params:
      lines:
      - "2 sin t cos t = sin 2t"
      - "4 sin 15° cos 15° = 2 · (2 sin 15° cos 15°)"
      - = 2 · sin 30° = 2 · [[1|2]] = 1
    caption: Read the formula from right to left, and a product you cannot compute becomes a sine you know.
  id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/ladder/rung-3-reading-sin-2t-from-right-to-left
- title: 'Rung 4: reading cos 2t from right to left, with a sign'
  q: Find the exact value of cos² 105° − sin² 105°.
  steps:
  - do: 'Say what is asked: one exact number. 105° is not a special angle, so we look for a formula with this shape.'
    because: Known values are not available at 105°, but they may be at twice the angle.
  - do: 'Match the pattern: cos² t − sin² t with t = 105°.'
    because: It is the right side of cos 2t = cos² t − sin² t, with the cosine's square first, as in the formula.
  - do: 'Read the formula from right to left: cos² 105° − sin² 105° = cos(2 · 105°) = cos 210°.'
    because: Both sides of the formula are the same number, and 2 · 105° = 210°.
  - do: "210° is in quadrant III, and its reference angle is 210° − 180° = 30°."
    because: "210° is past the half turn of 180° but short of 270°; in quadrant III the reference angle is the angle minus 180°."
  - do: cos 210° = −cos 30° = −[[√{3}|2]].
    because: The reference angle gives the size, cos 30° = [[√{3}|2]], and cosine is negative in quadrant III, which gives the sign.
  a: cos² 105° − sin² 105° = −[[√{3}|2]]
  check: With a calculator in degree mode, cos 105° ≈ −0.2588 and sin 105° ≈ 0.9659 (rounded). Then (−0.2588)² − 0.9659² ≈ 0.0670 − 0.9330 = −0.8660, and −[[√{3}|2]] ≈ −0.8660. They agree. Notice that squaring −0.2588 gave a positive number.
  visual:
    kind: unit_circle
    params:
      deg: 210
      label: "2t"
    caption: At 210° the point is below and to the left of center, so its cosine, −[[√{3}|2]], is negative.
  id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/ladder/rung-4-reading-cos-2t-from-right-to-left-with-a-sign
- title: 'Rung 5: all three at t = 135°, where tan 2t has no value'
  q: Let t = 135°. Use the double-angle formulas to find sin 2t, cos 2t and tan 2t.
  steps:
  - do: 'Say what is asked: the sine, cosine and tangent of 2t = 270°, built from the values at 135°.'
    because: The formulas work from the values at t.
  - do: 'Values at 135°: sin 135° = [[√{2}|2]], cos 135° = −[[√{2}|2]] and tan 135° = −1.'
    because: "135° is in quadrant II with reference angle 180° − 135° = 45°; the 45-45-90 triangle gives the sizes, and in quadrant II sine is positive while cosine and tangent are negative."
  - do: sin 2t = 2 · [[√{2}|2]] · (−[[√{2}|2]]) = −2 · [[2|4]] = −1.
    because: sin 2t = 2 sin t cos t. √{2} · √{2} = 2 and 2 · 2 = 4; one negative factor makes the product negative; 2 · [[2|4]] = 1.
  - do: cos 2t = (−[[√{2}|2]])² − ([[√{2}|2]])² = [[2|4]] − [[2|4]] = 0.
    because: cos 2t = cos² t − sin² t. Squaring removes the minus sign, so the two squares are equal and their difference is 0.
  - do: 'tan 2t: the top is 2 · (−1) = −2 and the bottom is 1 − (−1)² = 1 − 1 = 0.'
    because: tan 2t = [[2 tan t|1 − tan² t]], and (−1)² = 1 because a negative times a negative is positive.
  - do: The bottom is 0, so tan 2t has no value.
    because: 'A fraction with 0 on the bottom has no value: no number times 0 gives −2.'
  a: |-
    sin 2t = −1
    cos 2t = 0
    tan 2t has no value (it is undefined)
  check: "2t = 270° points straight down, to (0, −1) on the unit circle, so sin 270° = −1 and cos 270° = 0, as the formulas gave. Then tan 270° = [[sin 270°|cos 270°]] = [[−1|0]], which has no value, as found."
  visual:
    kind: unit_circle
    params:
      deg: 270
      label: "2t"
    caption: 'At 270° the point is straight down, (0, −1): cosine 0, so the tangent has no value.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/ladder/rung-5-all-three-at-t-135-where-tan-2t-has-no-value
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/flash/is-sin-2t-the-same-as
  q: Is sin 2t the same as 2 sin t?
  a: 'No. The 2 doubles the turn, not the height. Let t be a quarter turn: sin t = 1, so 2 sin t = 2, higher than any seat on a wheel of radius 1. The true value, sin 2t, is your height after a half turn, level with the hub: 0.'
- id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/flash/where-do-the-double-angle-formulas-for
  q: Where do the double-angle formulas for sine and cosine come from?
  a: |-
    Write 2t as t + t and put t in for both angles of the sum formulas.
    sin(t + t) = sin t cos t + cos t sin t, two copies of one product: 2 sin t cos t.
    cos(t + t) = cos t cos t − sin t sin t, which is cos² t − sin² t.
- id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/flash/if-sin-t-3-5-and
  q: If sin t = [[12|13]] and cos t = [[5|13]], what are sin 2t and cos 2t?
  a: |-
    sin 2t = 2([[12|13]])([[5|13]]) = [[120|169]]
    cos 2t = ([[5|13]])² − ([[12|13]])² = [[25|169]] − [[144|169]] = −[[119|169]]
    cos 2t is negative although cos t is positive: both values are positive, so t ends in Quadrant I. Take t between 0° and 90°: a full turn on t is two full turns on 2t, so the choice does not move 2t. sin t > cos t puts t past 45°, so 2t lies between 90° and 180°, where cosine is negative.
    Check: ([[120|169]])² + (−[[119|169]])² = [[14400|28561]] + [[14161|28561]] = [[28561|28561]] = 1
- id: trigonometry/double-angle-and-half-angle-formulas/the-double-angle-formulas-from-the-sum-formulas/flash/when-can-you-not-use-tan
  q: When can you not use tan 2t = [[2 tan t|1 − tan² t]]?
  a: |-
    When tan t does not exist: there is no value to put in.
    When tan t = 1 or tan t = −1: then tan² t = 1, so the bottom, 1 − tan² t, is 0, and you cannot divide by 0. At t = 45°, tan t = 1, and the doubled turn, 90°, is the top of the wheel, where cos 2t = 0, so tan 2t does not exist either.
```
