---
id: d089f657-9b85-51fd-bbee-a6528b49ab2e
slug: the-cosine-of-a-sum-and-the-sine-formulas
title: The cosine of a sum and the sine formulas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The cosine of a sum and the sine formulas

## In plain words

The previous lesson built one formula, the one for cos(a − b). Think of it as a machine with two slots. Drop any two angles in, and it hands back the cosine of their difference. This lesson gets three more formulas out of that one machine. You change only what you drop in. Drop in −b where b goes: undoing a step backward is the same as taking a step forward, so out comes cos(a + b), the cosine of a sum. For the sine formulas, first trade the sine for a cosine: the sine of an angle is the cosine of what is left of a right angle. Then that cosine goes into the same machine.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - cos(a − b) = cos a cos b + sin a sin b
  - 'put −b in place of b:'
  - cos(a + b) = cos a cos b − sin a sin b
  - 'write sin t as cos([[π|2]] − t):'
  - sin(a + b) = sin a cos b + cos a sin b
  - 'put −b in place of b:'
  - sin(a − b) = sin a cos b − cos a sin b
caption: 'One formula at the top and three built from it, each by one move: cosine switches the sign you see inside, and sine keeps it.'
```

## Why it works

The formula for cos(a − b) holds for any two angles, so −b or [[π|2]] − a may go into its slots. Two facts finish the work. Turning by −b mirrors turning by b across the x-axis: the point keeps its x and flips its y, so cos(−b) = cos b and sin(−b) = −sin b. And sin t = cos([[π|2]] − t) holds for every angle, not only in a triangle: since the point at [[π|2]] is (0, 1), the same formula gives cos([[π|2]] − t) = 0 · cos t + 1 · sin t = sin t.

## The rule

For every pair of angles a and b:
cos(a + b) = cos a cos b − sin a sin b
sin(a + b) = sin a cos b + cos a sin b
sin(a − b) = sin a cos b − cos a sin b

## How to do it

1. Say what the question asks: is it a sine or a cosine, and are the two angles added or subtracted? Call the first angle a and the second b.
2. Write the matching formula in letters, sign included, before any number goes in. Cosine matches like with like and switches the sign; sine mixes and keeps it.
3. Find the four values cos a, sin a, cos b and sin b from the special triangles or the unit circle.
4. Put each value in its place and do the two multiplications: top times top, bottom times bottom.
5. Add or subtract the two results as the formula says, and simplify to an exact value: fractions and roots, no rounding.
6. Check: if the whole angle a + b or a − b is one whose value you already know, find that value directly and compare.

## Table

```quarry-table
head:
- Formula
- What is multiplied
- Sign in the middle
rows:
- - cos(a − b) = cos a cos b + sin a sin b
  - cos with cos, sin with sin
  - plus, the opposite of the minus inside
- - cos(a + b) = cos a cos b − sin a sin b
  - cos with cos, sin with sin
  - minus, the opposite of the plus inside
- - sin(a + b) = sin a cos b + cos a sin b
  - sin with cos, cos with sin
  - plus, the same as inside
- - sin(a − b) = sin a cos b − cos a sin b
  - sin with cos, cos with sin
  - minus, the same as inside
```

## Worked example

```quarry-example
title: The cosine of 60° + 60°
q: Find cos(60° + 60°) with the sum formula for cosine, and check the answer.
steps:
- do: 'Say what it asks: the angle is made of two pieces, a = 60° and b = 60°. Find the cosine of the whole angle from the sines and cosines of the pieces.'
  because: The formula is written in a and b, so name them first.
- do: 'Write the formula with its sign: cos(a + b) = cos a cos b − sin a sin b.'
  because: 'Cosine matches like with like, cos with cos and sin with sin, and switches the sign: a plus inside, a minus in the middle.'
- do: 'Read the values: cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].'
  because: In the 30-60-90 triangle with sides 1, √{3} and 2, the side next to 60° is 1 and the side across from it is √{3}, each over the hypotenuse 2.
- do: 'Multiply each pair: cos 60° · cos 60° = [[1|2]] · [[1|2]] = [[1|4]], and sin 60° · sin 60° = [[√{3}|2]] · [[√{3}|2]] = [[3|4]].'
  because: Top times top and bottom times bottom; √{3} · √{3} = 3.
- do: 'Subtract: [[1|4]] − [[3|4]] = [[1 − 3|4]] = [[−2|4]] = −[[1|2]].'
  because: The bottoms match, so subtract the tops; then divide top and bottom by 2.
a: cos(60° + 60°) = −[[1|2]]
check: "60° + 60° = 120°. On the unit circle, 120° is in the second quadrant (between 90° and 180°) and 60° short of 180°, so its point is the 60° point mirrored across the y-axis: the x turns negative, and cos 120° = −cos 60° = −[[1|2]]. Same answer. Adding the cosines instead gives [[1|2]] + [[1|2]] = 1, which is the cosine of 0°, not of 120°."
visuals:
- kind: special_triangles
  params: {}
  caption: 'In the 30-60-90 triangle the side next to 60° is 1 and the side across from it is √{3}, over the hypotenuse 2: cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].'
- kind: unit_circle
  params:
    deg: 120
    label: "120°"
  caption: 'The point at 120° sits left of the y-axis, so its x, which is cos 120°, is negative: −[[1|2]].'
id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/example
```

## The trap

The sign in the cosine formulas. The cosine of a sum has a minus in the middle, and the cosine of a difference has a plus: cosine switches the sign you see inside, while sine keeps it. With a plus, cos(90° + 90°) would come out 0 · 0 + 1 · 1 = 1, but the point at 180° is (−1, 0), so the true value is −1. Write the formula in letters, sign included, before any number goes in, and say **cosine switches, sine stays** as you write it.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Put the point for an angle b on the unit circle, then the point for −b. Turning backward by b lands on the mirror image across the x-axis: the same x, and the same height on the other side of the axis. So cos(−b) = cos b and sin(−b) = −sin b. That mirror is the whole reason the sum formula for cosine differs from the difference formula in one sign: trading b for −b leaves every cos b alone and flips every sin b, so only the sin a sin b part changes sign.'
  visual:
    kind: unit_circle
    params:
      deg: -40
      label: −b
    caption: 'With b = 40°, the point for −40° sits below the x-axis: its x leg is as long as at 40°, and its y leg points down instead of up.'
- label: As a story
  text: 'A traveler with one plug carries adapters instead of new plugs. Your plug is the difference formula for cosine. Adapter one is a + b = a − (−b): it lets a sum fit the difference slot. Adapter two is the cofunction fact (the sine of an angle is the cosine of what is left of a right angle): it lets a sine fit the cosine plug. Every formula in this lesson is the old plug with one or two adapters on it, and the mirror facts tidy up what comes out.'
- label: With small numbers
  text: 'Take a = 90° and b = 90°, where every value is 0 or 1: cos 90° = 0 and sin 90° = 1. The sum formula for cosine gives cos 180° = 0 · 0 − 1 · 1 = −1, and the point at 180° is (−1, 0), so it is right. With a plus you would get 0 · 0 + 1 · 1 = 1, which is cos 0°, the cosine of the difference 90° − 90°. The sine of a sum gives sin 180° = 1 · 0 + 0 · 1 = 0, the y of (−1, 0). The sine of a difference gives sin 0° = 1 · 0 − 0 · 1 = 0, also right.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      label: a + b
    caption: 'At 180° the point is (−1, 0): cos 180° = −1 and sin 180° = 0, the values the formulas give for 90° + 90°.'
- label: As a rule of thumb
  text: '**Sine mixes, cosine matches.** Sine mixes the two functions, sin cos then cos sin, and keeps the sign you see inside: a plus stays a plus. Cosine matches like with like, cos cos then sin sin, and switches the sign: a plus inside becomes a minus in the middle. In the sine formulas the first angle''s sine leads: sin a cos b, then cos a sin b.'
  visual:
    kind: note
    params:
      lines:
      - 'Sine mixes and keeps the sign:'
      - sin(a + b) = sin a cos b + cos a sin b
      - sin(a − b) = sin a cos b − cos a sin b
      - 'Cosine matches and switches the sign:'
      - cos(a + b) = cos a cos b − sin a sin b
      - cos(a − b) = cos a cos b + sin a sin b
    caption: Mixed pairs and the same sign for sine; matched pairs and the opposite sign for cosine.
- label: Why it must be true
  text: 'Each formula is the difference formula with a clever input, so none of them is a guess. cos(a + b) = cos(a − (−b)) = cos a cos(−b) + sin a sin(−b) = cos a cos b − sin a sin b. sin(a + b) = cos(([[π|2]] − a) − b) = cos([[π|2]] − a) cos b + sin([[π|2]] − a) sin b = sin a cos b + cos a sin b. sin(a − b) = sin(a + (−b)) = sin a cos(−b) + cos a sin(−b) = sin a cos b − cos a sin b. The cofunction facts used here hold for every angle: cos([[π|2]] − t) = 0 · cos t + 1 · sin t = sin t, and putting [[π|2]] − a in place of t gives cos a = sin([[π|2]] − a).'
```

## Ways to say and write it

```quarry-forms
words: 'Say: the cosine of a plus b is cos a cos b minus sin a sin b. The sine of a plus b is sin a cos b plus cos a sin b. The sine of a minus b is sin a cos b minus cos a sin b.'
sentence: The cosine of a sum of two angles equals their cosines multiplied together, minus their sines multiplied together. The sine of a sum equals the sine of the first angle times the cosine of the second, plus the cosine of the first times the sine of the second; for the sine of a difference, that plus becomes a minus.
math:
- cos(a + b) = cos a cos b − sin a sin b
- sin(a + b) = sin a cos b + cos a sin b
- sin(a − b) = sin a cos b − cos a sin b
- sin(a ± b) = sin a cos b ± cos a sin b, reading all the top signs together, then all the bottom signs together
- 'cos(a ± b) = cos a cos b ∓ sin a sin b, where ∓ is the opposite of the sign inside: a plus inside gives a minus'
analogy: 'Like a machine with two slots that only serves the cosine of a difference: drop −b into the second slot, or the leftover angle [[π|2]] − a into the first, and the same machine serves sums and sines.'
visual:
  kind: unit_circle
  params:
    deg: 80
    label: a + b
  caption: 'Turn a, then b more, and the point lands at the angle a + b: its x is cos(a + b) and its y is sin(a + b), and the formulas find both from the sines and cosines of a and b.'
```

## Strategy

```quarry-strategy
title: Rebuilding a sum or difference formula from cos(a − b)
steps:
- 'Write the one formula you trust: cos(a − b) = cos a cos b + sin a sin b. It holds for any two angles.'
- For the cosine of a sum, write a + b as a − (−b) and use the formula with −b in the second slot.
- 'Tidy up with the mirror facts cos(−b) = cos b and sin(−b) = −sin b: only the sine part changes sign.'
- For a sine, rewrite it as a cosine with sin t = cos([[π|2]] − t), then group the inside as ([[π|2]] − a) − b so it is a difference.
- Use the difference formula on ([[π|2]] − a) − b, then trade cos([[π|2]] − a) for sin a and sin([[π|2]] − a) for cos a.
- For the sine of a difference, write a − b as a + (−b), use the sine of a sum with −b, and tidy up with the mirror facts.
- 'Test what you built with b = 0°: cos(a + 0°) must come out cos a, and sin(a + 0°) must come out sin a.'
flow:
- ask: Is it the cosine of a difference, cos(a − b)?
  "yes": Use cos a cos b + sin a sin b as it stands.
  "no": Go on.
- ask: Is it the cosine of a sum, cos(a + b)?
  "yes": Write a + b as a − (−b), use the difference formula with −b, then cos(−b) = cos b and sin(−b) = −sin b. You get cos a cos b − sin a sin b.
  "no": 'Go on: it is a sine.'
- ask: Is it the sine of a sum, sin(a + b)?
  "yes": Write it as cos(([[π|2]] − a) − b), use the difference formula, then cos([[π|2]] − a) = sin a and sin([[π|2]] − a) = cos a. You get sin a cos b + cos a sin b.
  "no": Go on.
- ask: Is it the sine of a difference, sin(a − b)?
  "yes": Write a − b as a + (−b), use the sine of a sum with −b, then the mirror facts. You get sin a cos b − cos a sin b.
  "no": There is no sum or difference of two angles inside one sine or cosine, so these formulas do not apply.
```

## Going further

```quarry-parts
- title: The cosine of a sum
  plain: 'To get cos(a + b) you do not need a new picture or a new chord. Adding b is the same as taking away −b, the way walking 3 steps forward is the same as undoing 3 steps backward. So cos(a + b) is cos(a − (−b)), a cosine of a difference, and the formula you already have takes it with −b in the second slot. Then the mirror facts tidy up: cos b stays as it is, sin b flips its sign, and the plus in the middle turns into a minus.'
  facts:
  - 'Start: cos(a − b) = cos a cos b + sin a sin b, for any two angles.'
  - 'Rewrite: a + b = a − (−b).'
  - 'Mirror facts: cos(−b) = cos b and sin(−b) = −sin b.'
  - 'Result: cos(a + b) = cos a cos b − sin a sin b.'
  visual:
    kind: machine
    params:
      input: a, and −b in place of b
      rule: cos(first − second) = cos(first) cos(second) + sin(first) sin(second)
      output: cos a cos b − sin a sin b, which is cos(a + b)
    caption: The difference machine, fed −b, hands back the cosine of a sum once cos(−b) = cos b and sin(−b) = −sin b tidy the output.
  example:
    title: Building cos(a + b)
    q: Start from the difference formula cos(a − b) = cos a cos b + sin a sin b and build a formula for cos(a + b).
    steps:
    - do: 'Say what it asks: you have a formula for the cosine of a difference and want one for the cosine of a sum.'
      because: So the first move is to write the sum a + b as a difference.
    - do: Write a + b = a − (−b).
      because: 'Taking away a negative is adding: 5 − (−3) = 5 + 3 = 8.'
    - do: cos(a + b) = cos(a − (−b)) = cos a cos(−b) + sin a sin(−b).
      because: The difference formula holds for any two angles, so a goes in the first slot and −b in the second.
    - do: Replace cos(−b) with cos b and sin(−b) with −sin b.
      because: 'The point for −b is the mirror image of the point for b across the x-axis: the same x, the opposite y.'
    - do: cos a cos b + sin a · (−sin b) = cos a cos b − sin a sin b.
      because: Adding a negative amount is taking it away.
    a: cos(a + b) = cos a cos b − sin a sin b
    check: 'Test it with a = b = [[π|4]], which is 45°: cos [[π|4]] cos [[π|4]] − sin [[π|4]] sin [[π|4]] = [[√{2}|2]] · [[√{2}|2]] − [[√{2}|2]] · [[√{2}|2]] = [[2|4]] − [[2|4]] = 0. Directly, [[π|4]] + [[π|4]] = [[2π|4]] = [[π|2]], which is 90°, and the point at 90° on the unit circle is (0, 1), so cos [[π|2]] = 0. Same answer, and not the √{2} that adding the cosines gives.'
    id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/parts/the-cosine-of-a-sum/example
  counter:
  - wrong: 'Flipping both signs when b becomes −b: cos(a + b) = −cos a cos b − sin a sin b.'
    why: 'Only the sine flips; the cosine of −b is cos b. Test with a = b = 0°: the wrong formula gives −1 · 1 − 0 · 0 = −1, but cos(0° + 0°) = cos 0° = 1.'
    right: cos(a + b) = cos a cos b − sin a sin b, which gives 1 · 1 − 0 · 0 = 1 at a = b = 0°.
  tips:
  - Only the sin a sin b part feels the change from b to −b, so the cosine of a sum is the cosine of a difference with its middle sign switched and nothing else.
- title: The sine of a sum
  plain: There is no sine formula yet, so rename the sine as a cosine. In a right triangle the two small angles add up to a right angle, and the sine of one is the cosine of the other. So sin(a + b) is the cosine of what is left of a right angle after a + b, which is cos([[π|2]] − (a + b)). Group the inside as ([[π|2]] − a) − b and it is a difference, which the old formula takes. Two more trades between sine and cosine finish the job.
  facts:
  - 'Cofunction facts: sin t = cos([[π|2]] − t) and cos t = sin([[π|2]] − t), for every angle t, not only angles in a triangle.'
  - 'Rename: sin(a + b) = cos([[π|2]] − (a + b)) = cos(([[π|2]] − a) − b).'
  - 'Difference formula: cos(([[π|2]] − a) − b) = cos([[π|2]] − a) cos b + sin([[π|2]] − a) sin b.'
  - 'Trade back: cos([[π|2]] − a) = sin a and sin([[π|2]] − a) = cos a.'
  - 'Result: sin(a + b) = sin a cos b + cos a sin b.'
  visual:
    kind: split
    params:
      total: 90
      first: 55
      labels:
      - a + b
      - '[[π|2]] − (a + b)'
    caption: 'A right angle cut into a + b and what is left of it: the sine of one part is the cosine of the other, so sin(a + b) = cos([[π|2]] − (a + b)).'
  example:
    title: Building sin(a + b)
    q: Use the difference formula for cosine and the cofunction facts to build a formula for sin(a + b).
    steps:
    - do: 'Say what it asks: you have a formula for the cosine of a difference and want one for the sine of a sum.'
      because: So the first move is to rewrite the sine as a cosine.
    - do: sin(a + b) = cos([[π|2]] − (a + b)).
      because: The cofunction fact sin t = cos([[π|2]] − t) holds for every angle t; here t is a + b.
    - do: '[[π|2]] − (a + b) = [[π|2]] − a − b = ([[π|2]] − a) − b.'
      because: The minus in front of the brackets reaches both a and b, so −(a + b) is −a − b; grouping [[π|2]] with −a makes the inside a difference of the two angles [[π|2]] − a and b.
    - do: cos(([[π|2]] − a) − b) = cos([[π|2]] − a) cos b + sin([[π|2]] − a) sin b.
      because: This is the difference formula for cosine with [[π|2]] − a in the first slot and b in the second.
    - do: Replace cos([[π|2]] − a) with sin a and sin([[π|2]] − a) with cos a, so sin(a + b) = sin a cos b + cos a sin b.
      because: 'These are the two cofunction facts: the cosine of the leftover angle is the sine of the angle, and the sine of the leftover is the cosine.'
    a: sin(a + b) = sin a cos b + cos a sin b
    check: 'Test it with a = [[π|3]] and b = [[π|6]], which are 60° and 30°: sin [[π|3]] cos [[π|6]] + cos [[π|3]] sin [[π|6]] = [[√{3}|2]] · [[√{3}|2]] + [[1|2]] · [[1|2]] = [[3|4]] + [[1|4]] = 1. Directly, [[π|3]] + [[π|6]] = [[2π|6]] + [[π|6]] = [[3π|6]] = [[π|2]], which is 90°, and sin 90° = 1. Same answer.'
    id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/parts/the-sine-of-a-sum/example
  counter:
  - wrong: Rewriting [[π|2]] − (a + b) as [[π|2]] − a + b.
    why: 'The minus in front of the brackets reaches both a and b. With a = b = 30°: 90° − (30° + 30°) = 30°, but 90° − 30° + 30° = 90°.'
    right: '[[π|2]] − (a + b) = [[π|2]] − a − b = ([[π|2]] − a) − b, a difference the formula can take.'
  tips:
  - 'If the sine of a sum slips your mind, rebuild it in three moves: sine to the cosine of the leftover angle, the difference formula, then trade back.'
- title: The sine of a difference
  plain: 'With the sine of a sum in hand, the sine of a difference costs one more move. Taking away b is the same as adding −b, so sin(a − b) = sin(a + (−b)). Put −b into the sine of a sum and let the mirror facts tidy up: cos(−b) is cos b, sin(−b) is −sin b, and the plus in the middle becomes a minus. For sine, the sign you see inside is the sign you write in the middle. Keep the angles in order: a, the angle written first, gives the first sine.'
  facts:
  - 'Rewrite: a − b = a + (−b).'
  - 'Sine of a sum with −b: sin(a + (−b)) = sin a cos(−b) + cos a sin(−b).'
  - 'Mirror facts: cos(−b) = cos b and sin(−b) = −sin b.'
  - 'Result: sin(a − b) = sin a cos b − cos a sin b.'
  - 'Second route, through the cofunction fact: sin(a − b) = cos(([[π|2]] − a) + b) = cos([[π|2]] − a) cos b − sin([[π|2]] − a) sin b = sin a cos b − cos a sin b.'
  - 'Order matters: the first angle''s sine comes first.'
  visual:
    kind: angle
    params:
      deg: -40
      label: −b
      hi: term
    caption: 'Taking away b is turning by −b, clockwise: the turn ends below the x-axis, the mirror image of a turn by b.'
  example:
    title: Building sin(a − b)
    q: Use the sum formula for sine to build a formula for sin(a − b).
    steps:
    - do: 'Say what it asks: you have the sine of a sum and want the sine of a difference.'
      because: So the first move is to write a − b as a sum.
    - do: Write a − b = a + (−b).
      because: 'Taking away a number is adding its negative: 7 − 2 = 7 + (−2) = 5.'
    - do: sin(a − b) = sin(a + (−b)) = sin a cos(−b) + cos a sin(−b).
      because: The sum formula for sine holds for any two angles, so −b can go in the second slot.
    - do: Replace cos(−b) with cos b and sin(−b) with −sin b.
      because: The point for −b has the same x as the point for b and the opposite y.
    - do: sin a cos b + cos a · (−sin b) = sin a cos b − cos a sin b.
      because: Adding a negative amount is taking it away.
    a: sin(a − b) = sin a cos b − cos a sin b
    check: 'Test it with a = 60° and b = 30°: sin 60° cos 30° − cos 60° sin 30° = [[√{3}|2]] · [[√{3}|2]] − [[1|2]] · [[1|2]] = [[3|4]] − [[1|4]] = [[2|4]] = [[1|2]]. Directly, 60° − 30° = 30°, and sin 30° = [[1|2]]. Same answer.'
    id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/parts/the-sine-of-a-difference/example
  counter:
  - wrong: 'Swapping the order: sin(a − b) = sin b cos a − cos b sin a.'
    why: 'That is sin(b − a), the turn the other way, and it has the opposite sign. Test with a = 90° and b = 0°: it gives 0 · 0 − 1 · 1 = −1, but sin(90° − 0°) = sin 90° = 1.'
    right: sin(a − b) = sin a cos b − cos a sin b, which gives 1 · 1 − 0 · 0 = 1.
  tips:
  - 'To test the order, use a = 90° and b = 0°: the answer must be sin 90° = 1, and only the correct order gives it.'
```

## Common mistakes

```quarry-counter
- wrong: cos(a + b) = cos a cos b + sin a sin b, keeping the plus from the difference formula.
  why: That is the formula for cos(a − b). With a = 60° and b = 30° it gives [[1|2]] · [[√{3}|2]] + [[√{3}|2]] · [[1|2]] = [[√{3}|4]] + [[√{3}|4]] = [[√{3}|2]], which is cos 30°, the cosine of the difference. But 60° + 30° = 90°, and cos 90° = 0.
  right: cos(a + b) = cos a cos b − sin a sin b, which gives [[√{3}|4]] − [[√{3}|4]] = 0 = cos 90°.
- wrong: sin(a + b) = sin a + sin b.
  why: With a = 30° and b = 60° it gives [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]] ≈ 1.37 (rounded), and no sine is ever bigger than 1, because a sine is the height of a point on a circle of radius 1. The true value is sin 90° = 1.
  right: 'sin(a + b) = sin a cos b + cos a sin b: [[1|2]] · [[1|2]] + [[√{3}|2]] · [[√{3}|2]] = [[1|4]] + [[3|4]] = 1.'
- wrong: cos(−b) = −cos b, flipping the cosine as well as the sine.
  why: The point for −b is the mirror image of the point for b across the x-axis, so only its y flips. The point for −60° sits straight below the point for 60°, and its x is still [[1|2]].
  right: 'cos(−b) = cos b and sin(−b) = −sin b: cos(−60°) = [[1|2]] and sin(−60°) = −[[√{3}|2]].'
- wrong: sin(a + b) = sin a sin b + cos a cos b, matching like with like the way cosine does.
  why: 'Put b = 0°, where cos 0° = 1 and sin 0° = 0: this gives cos a, but sin(a + 0°) must be sin a. With a = 90° it gives 0, while sin 90° = 1.'
  right: 'Sine mixes: sin(a + b) = sin a cos b + cos a sin b. With a = 90° and b = 0°: 1 · 1 + 0 · 0 = 1.'
```

## Tips

- Memory device: **sine mixes, cosine matches**. Sine mixes the two functions (sin cos, then cos sin) and keeps the sign you see inside. Cosine matches like with like (cos cos, then sin sin) and switches the sign.
- Test any formula you rebuilt with b = 0°. Since cos 0° = 1 and sin 0° = 0, a correct formula collapses to cos(a + 0°) = cos a and sin(a + 0°) = sin a; a formula with the wrong pairs fails.
- Know cold: the difference formula for cosine and the memory device. Rebuild when needed: the other three, each one move away (−b in place of b, or a sine written as the cosine of the leftover angle). Put all four on the cheat sheet; there is no need to memorize them as four separate facts.
- In the sine of a difference the order matters: the first angle's sine comes first. sin(60° − 30°) = [[1|2]], but sin(30° − 60°) = −[[1|2]].
- A quick number check: 60° and 30° add to 90°, whose cosine is 0 and sine is 1. Any formula for a sum must give those for a = 60° and b = 30°.
- Write the formula in letters, sign included, before a single number goes in. Most wrong answers come from deciding the sign halfway through the arithmetic.

## Reminders

```quarry-remind
- skill: Taking away and adding negatives
  text: 'Taking away a negative is adding: 5 − (−3) = 5 + 3 = 8, so a − (−b) = a + b. Adding a negative is taking away: 7 + (−2) = 7 − 2 = 5, so a + (−b) = a − b.'
- skill: Turning by a negative angle
  text: 'A negative angle turns clockwise and lands at the mirror image across the x-axis: cos(−b) = cos b and sin(−b) = −sin b. For example cos(−30°) = [[√{3}|2]] and sin(−30°) = −[[1|2]].'
- skill: Cofunctions
  text: 'The sine of an angle is the cosine of what is left of a right angle, and the other way around: sin t = cos([[π|2]] − t) and cos t = sin([[π|2]] − t). For example sin 30° = cos 60° = [[1|2]].'
- skill: A minus sign in front of brackets
  text: 'A minus in front of brackets changes the sign of everything inside: 10 − (3 + 2) = 10 − 3 − 2 = 5.'
- skill: Radians to degrees
  text: π is 180°, so [[π|6]] = 30°, [[π|4]] = 45°, [[π|3]] = 60°, [[π|2]] = 90° and [[2π|3]] = 120°.
- skill: The special values
  text: sin 30° = [[1|2]], cos 30° = [[√{3}|2]], sin 45° = cos 45° = [[√{2}|2]], sin 60° = [[√{3}|2]] and cos 60° = [[1|2]]. At 0° the point on the unit circle is (1, 0) and at 90° it is (0, 1), so cos 0° = 1, sin 0° = 0, cos 90° = 0 and sin 90° = 1.
- skill: Multiplying fractions and roots
  text: 'Top times top, bottom times bottom: [[1|2]] · [[√{3}|2]] = [[√{3}|4]]. A square root times itself gives the number inside: √{3} · √{3} = 3 and √{2} · √{2} = 2.'
- skill: Signs when multiplying
  text: 'A negative times a positive is negative: (−[[1|2]]) · [[1|2]] = −[[1|4]]. A negative times a negative is positive: (−2) · (−3) = 6.'
- skill: Adding fractions with the same bottom
  text: 'Add or subtract the tops and keep the bottom: [[3|4]] − [[1|4]] = [[2|4]], and dividing top and bottom by 2 gives [[1|2]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: an angle plus 0°'
  q: Find sin(45° + 0°) with the sum formula for sine.
  steps:
  - do: 'Say what it asks: a = 45° and b = 0°; find the sine of the whole angle.'
    because: Naming a and b tells you which value goes where in the formula.
  - do: Write sin(a + b) = sin a cos b + cos a sin b.
    because: Sine mixes, sin cos then cos sin, and keeps the plus.
  - do: sin 45° = [[√{2}|2]], cos 45° = [[√{2}|2]], cos 0° = 1 and sin 0° = 0.
    because: The 45° values come from the 45-45-90 triangle; at 0° the point on the unit circle is (1, 0), so its x is 1 and its y is 0.
  - do: '[[√{2}|2]] · 1 + [[√{2}|2]] · 0 = [[√{2}|2]] + 0 = [[√{2}|2]].'
    because: Times 1 leaves a number as it is, and times 0 gives 0.
  a: sin(45° + 0°) = [[√{2}|2]]
  check: "45° + 0° = 45°, and sin 45° = [[√{2}|2]]. Adding no angle changes nothing, and the formula agrees."
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/ladder/rung-1-an-angle-plus-0
- title: 'rung 2: a difference that starts at 90°'
  q: Find sin(90° − 60°) with the difference formula for sine.
  steps:
  - do: 'Say what it asks: a = 90° comes first and b = 60° is taken away; find the sine of what is left.'
    because: In a difference the order matters, so a must be the angle written first.
  - do: Write sin(a − b) = sin a cos b − cos a sin b.
    because: Sine mixes and keeps the minus you see inside.
  - do: sin 90° = 1, cos 90° = 0, cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].
    because: At 90° the point on the unit circle is (0, 1); the 60° values come from the 30-60-90 triangle.
  - do: "1 · [[1|2]] − 0 · [[√{3}|2]] = [[1|2]] − 0 = [[1|2]]."
    because: Times 0 gives 0, so only the first multiplication is left.
  a: sin(90° − 60°) = [[1|2]]
  check: "90° − 60° = 30°, and sin 30° = [[1|2]]. The cofunction fact agrees too: sin(90° − 60°) = cos 60° = [[1|2]]."
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/ladder/rung-2-a-difference-that-starts-at-90
- title: 'rung 3: radians and two multiplications'
  q: Find cos([[π|6]] + [[π|6]]) with the sum formula for cosine.
  steps:
  - do: 'Say what it asks: a = b = [[π|6]], which is 30° because π is 180° and 180° ÷ 6 = 30°; find the cosine of the whole angle.'
    because: In degrees you can read the values from the 30-60-90 triangle.
  - do: Write cos(a + b) = cos a cos b − sin a sin b.
    because: Cosine matches like with like and switches the sign.
  - do: cos 30° = [[√{3}|2]] and sin 30° = [[1|2]].
    because: In the 30-60-90 triangle the side next to 30° is √{3} and the side across from it is 1, each over the hypotenuse 2.
  - do: cos a cos b = [[√{3}|2]] · [[√{3}|2]] = [[3|4]] and sin a sin b = [[1|2]] · [[1|2]] = [[1|4]].
    because: Top times top, bottom times bottom; √{3} · √{3} = 3.
  - do: '[[3|4]] − [[1|4]] = [[2|4]] = [[1|2]].'
    because: The bottoms match, so subtract the tops; then divide top and bottom by 2.
  a: cos([[π|6]] + [[π|6]]) = [[1|2]]
  check: '[[π|6]] + [[π|6]] = [[2π|6]] = [[π|3]], which is 60°, and cos 60° = [[1|2]]. Same answer. The gotcha: when adding [[π|6]] + [[π|6]], add only the tops; adding the bottoms too gives [[2π|12]] = [[π|6]], which is wrong.'
  visual:
    kind: special_triangles
    params: {}
    caption: The 30-60-90 triangle gives cos 30° = [[√{3}|2]], sin 30° = [[1|2]] and the check value cos 60° = [[1|2]].
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/ladder/rung-3-radians-and-two-multiplications
- title: 'rung 4: a difference in the other order'
  q: Find sin(30° − 60°) with the difference formula for sine.
  steps:
  - do: 'Say what it asks: a = 30° comes first and b = 60° is taken away; find the sine of the result.'
    because: The angle written first is a; swapping a and b would change the answer.
  - do: Write sin(a − b) = sin a cos b − cos a sin b.
    because: Sine mixes and keeps the minus you see inside.
  - do: sin 30° = [[1|2]], cos 60° = [[1|2]], cos 30° = [[√{3}|2]] and sin 60° = [[√{3}|2]].
    because: All four come from the 30-60-90 triangle.
  - do: sin a cos b = [[1|2]] · [[1|2]] = [[1|4]] and cos a sin b = [[√{3}|2]] · [[√{3}|2]] = [[3|4]].
    because: Top times top, bottom times bottom; √{3} · √{3} = 3.
  - do: '[[1|4]] − [[3|4]] = [[1 − 3|4]] = [[−2|4]] = −[[1|2]].'
    because: The bottoms match, so subtract the tops; then divide top and bottom by 2.
  a: sin(30° − 60°) = −[[1|2]]
  check: "30° − 60° = −30°, a turn of 30° clockwise. By the mirror facts, sin(−30°) = −sin 30° = −[[1|2]]. Same answer. The gotcha: starting with sin 60° cos 30° gives [[3|4]] − [[1|4]] = [[1|2]], the sine of 60° − 30°, the wrong order."
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/ladder/rung-4-a-difference-in-the-other-order
- title: 'rung 5: values from the second quadrant'
  q: Find cos([[2π|3]] + [[π|3]]) with the sum formula for cosine.
  steps:
  - do: 'Say what it asks: a = [[2π|3]] and b = [[π|3]]; find the cosine of the whole angle.'
    because: Naming a and b first keeps each value in its place.
  - do: In degrees, a = 120° and b = 60°.
    because: π is 180°, so [[π|3]] = 180° ÷ 3 = 60° and [[2π|3]] = 2 · 60° = 120°.
  - do: Write cos(a + b) = cos a cos b − sin a sin b.
    because: Cosine matches like with like and switches the sign.
  - do: cos 120° = −[[1|2]] and sin 120° = [[√{3}|2]].
    because: "120° is in the second quadrant, 60° short of 180°: its point is the 60° point mirrored across the y-axis, so the x turns negative and the y stays positive."
  - do: cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].
    because: These come from the 30-60-90 triangle.
  - do: cos a cos b = (−[[1|2]]) · [[1|2]] = −[[1|4]] and sin a sin b = [[√{3}|2]] · [[√{3}|2]] = [[3|4]].
    because: A negative times a positive is negative; √{3} · √{3} = 3.
  - do: −[[1|4]] − [[3|4]] = [[−1 − 3|4]] = [[−4|4]] = −1.
    because: 'The bottoms match, so combine the tops: starting at −1 and taking away 3 more goes down to −4; and 4 over 4 is 1.'
  a: cos([[2π|3]] + [[π|3]]) = −1
  check: '[[2π|3]] + [[π|3]] = [[3π|3]] = π, which is 180°. The point at 180° on the unit circle is (−1, 0), so cos π = −1. Same answer.'
  visual:
    kind: explorer
    name: exact-chain
    params:
      fn: cos
      deg: 120
    caption: 'Step through cos 120°: second quadrant, 60° from the x-axis, table value [[1|2]], sign negative, so −[[1|2]].'
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/ladder/rung-5-values-from-the-second-quadrant
- title: 'rung 6: taking away a negative'
  q: Find sin(150° − 30°) with the difference formula for sine.
  steps:
  - do: 'Say what it asks: a = 150° comes first and b = 30° is taken away; find the sine of the result.'
    because: Naming a and b in order keeps each value in its place.
  - do: Write sin(a − b) = sin a cos b − cos a sin b.
    because: Sine mixes and keeps the minus you see inside.
  - do: sin 150° = [[1|2]] and cos 150° = −[[√{3}|2]].
    because: "150° is in the second quadrant, 30° short of 180°: its point is the 30° point mirrored across the y-axis, so the x turns negative and the y stays positive."
  - do: cos 30° = [[√{3}|2]] and sin 30° = [[1|2]].
    because: These come from the 30-60-90 triangle.
  - do: sin a cos b = [[1|2]] · [[√{3}|2]] = [[√{3}|4]] and cos a sin b = (−[[√{3}|2]]) · [[1|2]] = −[[√{3}|4]].
    because: Top times top, bottom times bottom; a negative times a positive is negative.
  - do: '[[√{3}|4]] − (−[[√{3}|4]]) = [[√{3}|4]] + [[√{3}|4]] = [[2√{3}|4]] = [[√{3}|2]].'
    because: Taking away a negative is adding, the same move as a − (−b) = a + b; then add the tops over the shared bottom and divide top and bottom by 2.
  a: sin(150° − 30°) = [[√{3}|2]]
  check: "150° − 30° = 120°, in the second quadrant, where the y of a point is positive, and 60° short of 180°, so sin 120° = sin 60° = [[√{3}|2]]. Same answer. The gotcha: dropping the minus sign of cos 150° gives [[√{3}|4]] − [[√{3}|4]] = 0, which is wrong."
  visuals:
  - kind: explorer
    name: exact-chain
    params:
      fn: cos
      deg: 150
    caption: 'Step through cos 150°: second quadrant, 30° from the x-axis, table value [[√{3}|2]], sign negative.'
  - kind: explorer
    name: exact-chain
    params:
      fn: sin
      deg: 120
    caption: 'Step through sin 120° for the check: second quadrant, 60° from the x-axis, sign positive, so [[√{3}|2]].'
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/ladder/rung-6-taking-away-a-negative
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/flash/starting-from-cos-a-b
  q: Starting from cos(a − b) = cos a cos b + sin a sin b, how do you get the formula for cos(a + b)?
  a: |-
    Drop −b into the slot for b, because a − (−b) = a + b.
    Turning by −b instead of b keeps the cosine and flips the sign of the sine: cos(−b) = cos b and sin(−b) = −sin b.
    So the sin a sin b part changes sign:
    cos(a + b) = cos a cos b − sin a sin b
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/flash/why-is-sin-t-cos-2
  q: Why is cos(π + t) = −cos t true for every angle t?
  a: |-
    Put π in the a slot and t in the b slot of the cos(a + b) formula. The point at π is (−1, 0), so cos π = −1 and sin π = 0.
    cos(π + t) = (−1) · cos t − 0 · sin t = −cos t
    The cos(a + b) formula works for every pair of angles, so this works for every t.
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/flash/what-are-the-formulas-for-sin-a
  q: What are the formulas for sin(a + b) and sin(a − b)?
  a: |-
    sin(a + b) = sin a cos b + cos a sin b
    sin(a − b) = sin a cos b − cos a sin b
    Sine mixes (sine times cosine, then cosine times sine) and keeps the sign you see inside: **cosine switches, sine stays**.
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-sum-and-the-sine-formulas/flash/find-the-exact-value-of-cos
  q: Write 195° as 135° + 60° and use the sum formula to find cos 195° exactly.
  a: |-
    cos 195° = cos 135° cos 60° − sin 135° sin 60°
    = (−[[√{2}|2]]) · [[1|2]] − [[√{2}|2]] · [[√{3}|2]]
    = −[[√{2}|4]] − [[√{6}|4]]
    = −[[√{2} + √{6}|4]]
    The angles are added, so the cosine formula has a minus in the middle. The answer is negative, as it must be: 195° ends in quadrant III, where every cosine is negative.
```
