---
id: "180b3967-c057-5041-9b78-abcc436309ba"
slug: why-cos-a-b-is-not-cos-a-cos-b
title: Why cos(a + b) is not cos a + cos b
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Why cos(a + b) is not cos a + cos b

## In plain words

Picture a Ferris wheel whose seats sit 1 unit from the center, with your seat starting at the far right. The cosine of a turn tells how far right of the center your seat ends up. Turn 45° upward: your seat is about 0.7 to the right. Turn 45° more: you are at the very top, 0 to the right. Now try the tempting shortcut and add the two single-turn answers: 0.7 + 0.7 = 1.4. That would put your seat 1.4 to the right, farther out than any seat on the wheel can go. Two turns in a row do not add their cosines, because the wheel is round. Turn first, then read the cosine of the whole turn.

## Picture

```quarry-visual
kind: split
params:
  total: 90
  first: 45
  labels:
  - a = 45°
  - b = 45°
caption: 'Turn a = 45°, then b = 45° more from where you stopped: together they make one 90° turn, and cos(a + b) is the cosine of that whole turn.'
```

![An angle of 90° split into 45° and 45°.](./assets/diagrams/why-cos-a-b-is-not-cos-a-cos-b-picture-1.svg)

## Why it works

Every cosine is an x coordinate on the unit circle, so no cosine is bigger than 1. Yet cos a + cos b reaches 1 + 1 = 2 when a = b = 0, so the two sides cannot always agree. Sharper still, keep any a and put b = 0. Turning by 0 changes nothing, so the left side is cos a, while the right side is cos a + cos 0 = cos a + 1. No number equals itself plus 1. One failing case, called a counterexample, is enough to throw a rule out.

## The rule

cos(a + b) ≠ cos a + cos b in general: for example, cos([[π|4]] + [[π|4]]) = cos [[π|2]] = 0, while cos [[π|4]] + cos [[π|4]] = √{2}. Sine behaves the same way: sin(a + b) ≠ sin a + sin b in general.

## How to do it

1. Read the parentheses as an instruction: cos(a + b) means add the angles first, then take one cosine of the total.
2. To test a claim such as cos(a + b) = cos a + cos b, pick angles whose exact values you know from the unit circle: 0, [[π|6]], [[π|4]], [[π|3]], [[π|2]] or π.
3. Work the left side: add the angles, find where the total turn lands on the unit circle, and read the x of that point.
4. Work the right side: read the x for each angle on its own, then add the two numbers.
5. Compare the two sides. If they differ, the claim is false and your pair is a counterexample. If they agree, nothing is proved yet: try another pair.
6. Finish with a size check: one sine or one cosine always lies from −1 to 1, so a side outside that range cannot be a single cosine.

## Table

```quarry-table
head:
- a
- b
- a + b
- cos(a + b)
- cos a + cos b
- Equal?
rows:
- - "0"
  - "0"
  - "0"
  - "1"
  - "1 + 1 = 2"
  - "no"
- - '[[π|6]]'
  - '[[π|6]]'
  - '[[π|3]]'
  - '[[1|2]]'
  - '[[√{3}|2]] + [[√{3}|2]] = √{3} ≈ 1.732'
  - "no"
- - '[[π|4]]'
  - '[[π|4]]'
  - '[[π|2]]'
  - "0"
  - '[[√{2}|2]] + [[√{2}|2]] = √{2} ≈ 1.414'
  - "no"
- - '[[π|3]]'
  - '[[π|6]]'
  - '[[π|2]]'
  - "0"
  - '[[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]] ≈ 1.366'
  - "no"
- - '[[π|2]]'
  - '[[π|2]]'
  - π
  - −1
  - "0 + 0 = 0"
  - "no"
- - '[[π|3]]'
  - −[[π|3]]
  - "0"
  - "1"
  - '[[1|2]] + [[1|2]] = 1'
  - yes, by luck
```

## Worked example

```quarry-example
title: The counterexample a = b = [[π|4]]
q: Test the claim cos(a + b) = cos a + cos b with a = [[π|4]] and b = [[π|4]].
steps:
- do: 'Say what the question asks: work out the left side and the right side with a = [[π|4]] and b = [[π|4]], then see whether the two numbers match.'
  because: A rule has to give equal sides for every pair of angles, so one pair where the sides differ shows the claim is false.
- do: 'Left side, inside first: a + b = [[π|4]] + [[π|4]] = [[2π|4]] = [[π|2]].'
  because: The parentheses say to add the angles before taking any cosine. Both bottoms are 4, so add the tops, π + π = 2π, then divide the top and bottom of [[2π|4]] by 2.
- do: 'Picture the two turns one after the other: 45° from the positive x-axis, then 45° more from where the first turn stopped. Together they make 90°, which ends at the top of the unit circle, the point (0, 1).'
  because: π = 180°, so [[π|4]] = 45° and [[π|2]] = 90°, and a 90° turn from the positive x-axis points straight up.
- do: So cos(a + b) = cos [[π|2]] = 0.
  because: The cosine of an angle is the x of the point where the turn lands, and the point (0, 1) has x = 0.
- do: 'Right side: cos [[π|4]] = [[√{2}|2]], an exact value.'
  because: A 45° turn lands at ([[√{2}|2]], [[√{2}|2]]) on the unit circle, from the 45-45-90 triangle with hypotenuse 1, and the cosine is the x of that point.
- do: 'Add the two cosines: [[√{2}|2]] + [[√{2}|2]] = [[2√{2}|2]] = √{2}.'
  because: 'The bottoms match, so add the tops: one √{2} plus one √{2} is two √{2}. Then [[2|2]] = 1 leaves √{2}.'
- do: 'Compare: the left side is 0 and the right side is √{2} ≈ 1.414 (rounded). They are different numbers.'
  because: √{2} is a positive number, about 1.414, so it is not 0.
- do: 'Conclude: the claim is false, and the pair a = b = [[π|4]] is a counterexample.'
  because: A counterexample is one case where a claimed rule gives the wrong answer, and one is enough to throw the rule out.
a: |-
  cos([[π|4]] + [[π|4]]) = cos [[π|2]] = 0
  cos [[π|4]] + cos [[π|4]] = √{2} ≈ 1.414 (rounded)
  The sides differ, so cos(a + b) = cos a + cos b is false.
check: 'Second way, with decimals: [[√{2}|2]] ≈ 0.7071 (rounded), so the right side is about 0.7071 + 0.7071 = 1.4142, which matches √{2} ≈ 1.4142. No cosine can be more than 1, because it is the x of a point on a circle of radius 1, so √{2} cannot be the cosine of [[π|2]] or of any angle, while the left side, 0, is the x of the top point (0, 1).'
visuals:
- kind: angle
  params:
    deg: 45
    hi: term
    label: a = 45°
  caption: 'First turn: a = [[π|4]] = 45°, measured from the positive x-axis.'
- kind: angle
  params:
    deg: 45
    start: 45
    hi: term
    label: b = 45°
  caption: 'Second turn: b = 45° more, starting where the first turn stopped, so the two together end straight up at 90°.'
- kind: unit_circle
  params:
    deg: 90
    coords: false
    label: (0, 1)
  caption: The whole turn [[π|2]] ends at the top point (0, 1), so cos(a + b) is its x, 0.
- kind: unit_circle
  params:
    deg: 45
  caption: One 45° turn lands at ([[√{2}|2]], [[√{2}|2]]), so each leg is about 0.7071 and two of them add to more than the radius 1.
id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/example
```

## The trap

Splitting the cosine over the plus sign: writing cos(a + b) = cos a + cos b, or its twin cos(2a) = 2 cos a. Avoid it by adding the angles first and taking one cosine of the total, then checking that the answer lies from −1 to 1.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Start at (1, 0) on the unit circle. Turn a = 45°: the point lands at ([[√{2}|2]], [[√{2}|2]]), about (0.7071, 0.7071). Turn b = 45° more, starting where you stopped: the point lands at the top, (0, 1). The x, which is the cosine, went from 1 to about 0.7071 to 0. The first turn moved it left by about 0.29, the second by about 0.71, because the circle curves. Adding the two single-turn cosines, 0.7071 + 0.7071 = 1.4142, would put the point past the circle''s right edge at x = 1.'
  visual:
    kind: angle
    params:
      deg: 45
      start: 45
      hi: term
      label: b = 45°
    caption: The second turn b starts where the first turn a stopped, at 45°, and ends pointing straight up, at 90°.
- label: As a story
  text: 'A taxi charges a $3 flat fee plus $2 a mile. One 10-mile ride costs 3 + 2 × 10 = $23. Two 5-mile rides cost 3 + 2 × 5 = $13 each, so $26 in all, because the flat fee is paid twice. The fare for a whole trip is not the fare for its first half plus the fare for its second half. Cosine has a flat fee of its own: a turn of 0 still has cosine 1. Turning by a and then by 0 is the same as turning by a, yet the shortcut cos a + cos 0 adds that 1 on top.'
- label: A rule of thumb
  text: 'Most functions do not split over a plus sign, and you have met this before. (3 + 4)² = 7² = 49, but 3² + 4² = 9 + 16 = 25. √{9 + 16} = √{25} = 5, but √{9} + √{16} = 3 + 4 = 7. Cosine joins the list. One kind of splitting that does work is multiplying by a number: 3(2 + 5) = 3 · 7 = 21, and 3 · 2 + 3 · 5 = 6 + 15 = 21. The cos in cos(a + b) is not a number being multiplied; it is the name of a function. Work out the inside first, then apply the function once.'
  visual:
    kind: note
    params:
      lines:
      - (3 + 4)² = 49, but 3² + 4² = 25
      - √{9 + 16} = 5, but √{9} + √{16} = 7
      - cos([[π|4]] + [[π|4]]) = 0, but cos [[π|4]] + cos [[π|4]] = √{2}
      - Inside first, then the function once
    caption: Squares, square roots and cosines all refuse to split over a plus sign.
- label: Why it must be true
  text: 'Suppose cos(a + b) = cos a + cos b were true for every pair of angles, and put b = 0. Turning by a and then by 0 is the same as turning by a, so the left side is cos a. The right side is cos a + cos 0 = cos a + 1, because a turn of 0 leaves the point at (1, 0), whose x is 1. The rule would then say cos a = cos a + 1: a number equal to itself plus 1. No number is, so the rule breaks for every angle a as soon as b = 0.'
  visual:
    kind: unit_circle
    params:
      deg: 0
      coords: false
      label: (1, 0)
    caption: 'A turn of 0 leaves the point at (1, 0), so cos 0 = 1: the shortcut adds this 1 for nothing.'
- label: With small numbers
  text: 'Try three small pairs, each with a = b. With a = b = 0, the left side is cos 0 = 1 and the right side is 1 + 1 = 2. With a = b = [[π|2]], the left side is cos π = −1 and the right side is 0 + 0 = 0. With a = b = [[π|4]], the left side is cos [[π|2]] = 0 and the right side is √{2} ≈ 1.414 (rounded). Three pairs, three mismatches: the shortcut is wrong, not unlucky.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      coords: false
      label: (−1, 0)
    caption: Two quarter turns end at (−1, 0), so cos π = −1, while each quarter turn alone has cosine 0.
```

## Ways to say and write it

```quarry-forms
words: 'Say: the cosine of the quantity a plus b is, in general, not the cosine of a plus the cosine of b.'
sentence: Taking the cosine of the whole turn a + b usually gives a different number from taking the cosine of each turn and adding the two.
math:
- cos(a + b) ≠ cos a + cos b, in general
- cos([[π|4]] + [[π|4]]) = 0, but cos [[π|4]] + cos [[π|4]] = √{2}
- cos(2a) ≠ 2 cos a, in general (the case a = b)
- sin(a + b) ≠ sin a + sin b, in general
- 'Graph words: on the graph of y = cos x, the height at x = a + b is, in general, not the height at x = a plus the height at x = b'
analogy: A taxi charges a $3 flat fee plus $2 a mile. One 10-mile ride costs $23, but two 5-mile rides cost $26, because splitting the trip pays the flat fee twice.
visual:
  kind: unit_circle
  params:
    deg: 90
    coords: false
    label: (0, 1)
  caption: 'Turning [[π|4]] and then [[π|4]] more ends at the top point (0, 1), so the cosine of the whole turn is the x there: 0.'
```

## Strategy

```quarry-strategy
title: Testing a claimed rule with numbers
steps:
- 'Write the claim with its two sides apart: the left side cos(a + b) and the right side cos a + cos b.'
- Choose angles whose exact values you know from the unit circle. For a cosine claim, b = 0 is the fastest choice; for a sine claim, avoid 0 and use [[π|4]] or [[π|2]].
- Work out each side on its own, inside the parentheses first.
- 'Compare. Different numbers: the claim is false, and your pair is a counterexample. Equal numbers: try another pair, because one match proves nothing.'
flow:
- ask: Is the claim about cosine?
  "yes": Try b = 0 first. The left side is cos a and the right side is cos a + 1, so the claim fails at once.
  "no": 'Skip 0 for sine: sin 0 = 0 makes both sides match and hides the mistake. Use a = b = [[π|4]] instead.'
- ask: Do the two sides give different numbers for your pair?
  "yes": The claim is false. Write the pair down as your counterexample; you are done.
  "no": Nothing is proved. Pick a different pair, such as a = b = [[π|4]], and test again.
- ask: Does the right side come out bigger than 1 or smaller than −1?
  "yes": It cannot equal the left side, which is one cosine and always lies from −1 to 1, so the claim is false.
  "no": 'The size check passes, but compare the numbers anyway: −1 and 0 both pass it and are still different.'
```

## Common mistakes

```quarry-counter
- wrong: 'Distribute the cos the way you distribute a 3: since 3(a + b) = 3a + 3b, write cos(a + b) = cos a + cos b.'
  why: 'In 3(a + b) the 3 is a number being multiplied, and multiplying does distribute: 3(2 + 5) = 3 · 7 = 21, and 3 · 2 + 3 · 5 = 6 + 15 = 21. In cos(a + b) the cos is not a number at all; it is the name of a function, an instruction to turn by a + b and read the x.'
  right: 'Read cos(a + b) as an instruction: add the angles, then take one cosine of the total.'
- wrong: cos([[π|4]] + [[π|4]]) = cos [[π|4]] + cos [[π|4]] = √{2}
  why: √{2} ≈ 1.414 is more than 1, and a cosine, the x of a point on a circle of radius 1, is never more than 1.
  right: 'Add the angles first: cos([[π|4]] + [[π|4]]) = cos [[π|2]] = 0.'
- wrong: cos(2a) = 2 cos a, for example cos(2 · [[π|4]]) = 2 cos [[π|4]]
  why: 'cos(2a) is the cosine of the single angle a + a, so this is the same split in disguise. With a = [[π|4]]: cos(2 · [[π|4]]) = cos [[π|2]] = 0, but 2 cos [[π|4]] = 2 · [[√{2}|2]] = √{2}.'
  right: 'Double the angle first, then take one cosine: cos(2 · [[π|4]]) = cos [[π|2]] = 0.'
- wrong: sin(a + b) = sin a + sin b, since only cosine was shown to fail.
  why: 'Sine fails the same way: sin([[π|4]] + [[π|4]]) = sin [[π|2]] = 1, but sin [[π|4]] + sin [[π|4]] = √{2} ≈ 1.414 (rounded).'
  right: 'Add the angles first for sine too: sin([[π|4]] + [[π|4]]) = sin [[π|2]] = 1.'
- wrong: The sides matched for a = [[π|3]] and b = −[[π|3]], so cos(a + b) = cos a + cos b must be true.
  why: 'That match is luck: cos 0 = 1 and [[1|2]] + [[1|2]] = 1. A rule must work for every pair, and a = b = [[π|4]] gives 0 against √{2}.'
  right: One counterexample disproves a rule; one agreeing example proves nothing.
```

## Tips

- Memory device: **turn first, cosine last**. Add the angles inside the parentheses, then take one cosine of the whole turn.
- Size check: one sine or one cosine always lies from −1 to 1. If a cosine comes out as 2 or √{2} ≈ 1.414, something was split that should not have been.
- The size check does not catch every mistake: with a = b = [[π|2]] the two sides are −1 and 0, both inside the range and still different. Compare the numbers as well.
- Fastest test for a cosine claim: put b = 0. The left side stays cos a, but the right side becomes cos a + 1, one too big. For sine, 0 hides the mistake because sin 0 = 0, so test with a = b = [[π|4]] instead.
- Write the parentheses. cos a + b means find cos a, then add the angle b; only cos(a + b) is the cosine of the whole turn.
- The same warning holds for tangent: tan([[π|4]] + [[π|4]]) = tan [[π|2]] does not exist, since the top point (0, 1) would need 1 ÷ 0, while tan [[π|4]] + tan [[π|4]] = 1 + 1 = 2. The correct sum formula for each function is built in the lessons that follow.
- In this lesson's table, a decimal after ≈ is rounded to three places.

## Reminders

```quarry-remind
- skill: Sine and cosine on the unit circle
  text: 'A turn of θ from the positive x-axis lands at a point (x, y) on the circle of radius 1; cos θ = x and sin θ = y. Example: [[π|2]] lands at (0, 1), so cos [[π|2]] = 0 and sin [[π|2]] = 1.'
- skill: Radians and degrees
  text: π = 180°, so [[π|6]] = 30°, [[π|4]] = 45°, [[π|3]] = 60° and [[π|2]] = 90°.
- skill: Inside the parentheses first
  text: As in 2 × (3 + 4) = 2 × 7 = 14, the parentheses in cos(a + b) say to add the angles before taking the cosine.
- skill: Adding fractions with π
  text: 'Same bottoms: add the tops, then reduce, so [[π|4]] + [[π|4]] = [[2π|4]] = [[π|2]]. Different bottoms: rewrite first, so [[π|3]] + [[π|6]] = [[2π|6]] + [[π|6]] = [[3π|6]] = [[π|2]].'
- skill: Adding like radicals
  text: 'Count the roots like apples: [[√{2}|2]] + [[√{2}|2]] = [[2√{2}|2]] = √{2}, since one √{2} plus one √{2} is two √{2}, and [[2|2]] = 1.'
- skill: The special values
  text: cos 0 = 1, cos [[π|6]] = [[√{3}|2]] ≈ 0.866, cos [[π|4]] = sin [[π|4]] = [[√{2}|2]] ≈ 0.7071, cos [[π|3]] = [[1|2]], cos [[π|2]] = 0 and cos π = −1 (decimals rounded).
- skill: Negative angles
  text: A negative angle turns clockwise. −[[π|3]] = −60° lands at ([[1|2]], −[[√{3}|2]]), so cos(−[[π|3]]) = [[1|2]], the same x as for [[π|3]].
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: no turn at all'
  q: Test the claim cos(a + b) = cos a + cos b with a = 0 and b = 0.
  steps:
  - do: 'Say what it asks: work out each side with a = 0 and b = 0, then compare.'
    because: If the two sides differ for even one pair of angles, the claim is false.
  - do: 'Left side: a + b = 0 + 0 = 0, so cos(a + b) = cos 0 = 1.'
    because: Inside the parentheses first. A turn of 0 leaves the point at (1, 0), and the cosine is its x, 1.
  - do: 'Right side: cos 0 + cos 0 = 1 + 1 = 2.'
    because: Each cos 0 is 1, for the same reason as on the left.
  - do: 'Compare: 1 ≠ 2, so the claim fails.'
    because: The two sides give different numbers for this pair, so a = b = 0 is a counterexample.
  a: |-
    cos(0 + 0) = 1
    cos 0 + cos 0 = 2
    The claim fails.
  check: 'Second way, a size check: a cosine is the x of a point on a circle of radius 1, so it is never more than 1. The right side, 2, is too big to be the cosine of any angle, so it cannot equal cos(0 + 0).'
  visual:
    kind: unit_circle
    params:
      deg: 0
      coords: false
      label: (1, 0)
    caption: With no turn the point stays at (1, 0), so cos 0 = 1.
  id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/ladder/rung-1-no-turn-at-all
- title: 'Rung 2: two quarter turns'
  q: Test the claim cos(a + b) = cos a + cos b with a = [[π|2]] and b = [[π|2]].
  steps:
  - do: 'Say what it asks: work out each side with a = b = [[π|2]], then compare.'
    because: One pair where the sides differ is enough to show the claim is false.
  - do: 'Left side, inside first: [[π|2]] + [[π|2]] = [[2π|2]] = π.'
    because: The bottoms match, so add the tops, then divide the top and bottom of [[2π|2]] by 2.
  - do: cos π = −1.
    because: π = 180°, a half turn, which ends at the far left of the unit circle, (−1, 0), and the cosine is its x.
  - do: 'Right side: cos [[π|2]] + cos [[π|2]] = 0 + 0 = 0.'
    because: A quarter turn, 90°, ends at the top, (0, 1), whose x is 0.
  - do: 'Compare: −1 ≠ 0, so the claim fails again.'
    because: The two sides give different numbers.
  a: |-
    cos([[π|2]] + [[π|2]]) = −1
    cos [[π|2]] + cos [[π|2]] = 0
    The claim fails.
  check: 'Second way, with a calculator set to degrees: cos 180° = −1 for the left side, and cos 90° = 0 twice for the right side, so 0 + 0 = 0. Both sides lie from −1 to 1 here, so the size check alone would not catch this one; comparing the numbers does.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      coords: false
      label: (−1, 0)
    caption: Two quarter turns make a half turn that ends at (−1, 0), so cos π = −1.
  id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/ladder/rung-2-two-quarter-turns
- title: 'Rung 3: two different special angles'
  q: Test the claim cos(a + b) = cos a + cos b with a = [[π|3]] and b = [[π|6]].
  steps:
  - do: 'Say what it asks: work out each side with a = [[π|3]], which is 60°, and b = [[π|6]], which is 30°, then compare.'
    because: One pair where the sides differ is enough to show the claim is false.
  - do: 'Left side, inside first: [[π|3]] + [[π|6]] = [[2π|6]] + [[π|6]] = [[3π|6]] = [[π|2]].'
    because: The bottoms differ, so rewrite [[π|3]] with bottom 6 by multiplying its top and bottom by 2. Then add the tops, and divide the top and bottom of [[3π|6]] by 3.
  - do: cos [[π|2]] = 0.
    because: "60° + 30° = 90°, a quarter turn to the top point (0, 1), whose x is 0."
  - do: 'Right side: cos [[π|3]] + cos [[π|6]] = [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]].'
    because: "60° lands at ([[1|2]], [[√{3}|2]]) and 30° at ([[√{3}|2]], [[1|2]]), from the 30-60-90 triangle with hypotenuse 1, so the cosines are [[1|2]] and [[√{3}|2]]. The bottoms match, so the tops go over one bottom. 1 and √{3} are different kinds of number, so 1 + √{3} stays as it is; it is not √{4}."
  - do: 'Compare: [[1 + √{3}|2]] ≈ [[1 + 1.732|2]] = [[2.732|2]] = 1.366 (rounded), which is not 0. The claim fails.'
    because: √{3} ≈ 1.732 (rounded), and a positive number divided by 2 is still positive, so it cannot be 0.
  a: |-
    cos([[π|3]] + [[π|6]]) = 0
    cos [[π|3]] + cos [[π|6]] = [[1 + √{3}|2]] ≈ 1.366 (rounded)
    The claim fails.
  check: 'Second way, a size check: [[1 + √{3}|2]] ≈ 1.366 is more than 1, and no cosine is more than 1, so the right side cannot be cos [[π|2]] or the cosine of any angle.'
  visual:
    kind: split
    params:
      total: 90
      first: 60
      labels:
      - a = 60°
      - b = 30°
    caption: A 60° turn and then a 30° turn make one 90° turn, which ends at the top of the circle where the cosine is 0.
  id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/ladder/rung-3-two-different-special-angles
- title: 'Rung 4: sine has the same problem'
  q: Test the sine version, sin(a + b) = sin a + sin b, with a = [[π|4]] and b = [[π|4]].
  steps:
  - do: 'Say what it asks: this is the same test with sine in place of cosine, so work out each side and compare.'
    because: Sine is the y of the point where a turn lands, so it can fail for the same reason cosine does.
  - do: 'Left side: [[π|4]] + [[π|4]] = [[π|2]], so sin(a + b) = sin [[π|2]] = 1.'
    because: Two 45° turns end at the top point (0, 1), and the sine is its y, 1.
  - do: 'Right side: sin [[π|4]] + sin [[π|4]] = [[√{2}|2]] + [[√{2}|2]] = √{2}.'
    because: A 45° turn lands at ([[√{2}|2]], [[√{2}|2]]), so each sine is [[√{2}|2]], and two halves of √{2} make one √{2}.
  - do: 'Compare: 1 ≠ √{2} ≈ 1.414 (rounded), so the sine claim fails too.'
    because: The two sides give different numbers.
  - do: 'Gotcha: do not test sine with b = 0. Then sin(a + 0) = sin a and sin a + sin 0 = sin a + 0 = sin a, which match for every a.'
    because: sin 0 = 0, so adding it changes nothing; a test pair is useful only if it can show a difference.
  a: |-
    sin([[π|4]] + [[π|4]]) = 1
    sin [[π|4]] + sin [[π|4]] = √{2} ≈ 1.414 (rounded)
    The sine claim fails too.
  check: 'Second way, a size check: a sine is the y of a point on a circle of radius 1, so it is never more than 1. √{2} ≈ 1.414 is more than 1, so the right side cannot be sin [[π|2]] or the sine of any angle.'
  visual:
    kind: unit_circle
    params:
      deg: 45
    caption: At 45° the y leg, sin [[π|4]], is about 0.7071, and two of them make about 1.414, taller than the whole radius 1.
  id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/ladder/rung-4-sine-has-the-same-problem
- title: 'Rung 5: a lucky match proves nothing'
  q: Test the claim cos(a + b) = cos a + cos b with a = [[π|3]] and b = −[[π|3]]. Does the result rescue the claim?
  steps:
  - do: 'Say what it asks: work out each side with a = 60° and b = −60°, compare, then decide whether one match can make the claim true.'
    because: A rule must hold for every pair of angles, so one pair that agrees and one pair that disagrees carry very different weight.
  - do: 'Left side, inside first: [[π|3]] + (−[[π|3]]) = 0, so cos(a + b) = cos 0 = 1.'
    because: A number plus its negative is 0. Turning 60° one way and 60° back leaves the point where it started, at (1, 0).
  - do: 'Right side: cos [[π|3]] + cos(−[[π|3]]) = [[1|2]] + [[1|2]] = 1.'
    because: "60° lands at ([[1|2]], [[√{3}|2]]). A negative angle turns clockwise, so −60° lands at ([[1|2]], −[[√{3}|2]]), the mirror point below the x-axis with the same x, [[1|2]]."
  - do: 'Compare: 1 = 1. The two sides agree for this pair.'
    because: Both sides came out to the same number.
  - do: 'Decide: the claim is still false, because the pair a = b = [[π|4]] already breaks it, with 0 on the left and √{2} on the right.'
    because: A pair that disagrees disproves a claim; a pair that agrees shows only that the claim happens to work there.
  a: |-
    cos([[π|3]] + (−[[π|3]])) = 1
    cos [[π|3]] + cos(−[[π|3]]) = 1
    The sides agree here by luck; the claim is still false.
  check: 'Second way, with a calculator set to degrees: cos 0° = 1, and cos 60° = 0.5 and cos(−60°) = 0.5 add to 1, so the match is real. Now change b to −30°: the left side becomes cos 30° ≈ 0.866 while the right side is 0.5 + 0.866 = 1.366 (both rounded), so the match does not survive a small change.'
  visual:
    kind: angle
    params:
      deg: -60
      start: 60
      hi: term
      label: b = −60°
    caption: The second turn, b = −60°, swings clockwise back to where the first turn began, so the whole turn is 0.
  id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/ladder/rung-5-a-lucky-match-proves-nothing
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/flash/work-out-cos-a-b-and
  q: Work out cos(a + b) and cos a + cos b for a = [[π|6]] and b = [[π|3]]. Do they match?
  a: |-
    cos(a + b) = cos [[π|2]] = 0, since [[π|6]] + [[π|3]] = [[π|6]] + [[2π|6]] = [[3π|6]] = [[π|2]].
    cos a + cos b = [[√{3}|2]] + [[1|2]] = [[√{3} + 1|2]] ≈ 1.37 (rounded).
    They do not match. No seat on the Ferris wheel sits 1.37 to the right of the center, so 1.37 cannot be one cosine.
- id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/flash/someone-writes-sin-2-2
  q: Someone writes sin([[π|2]] + [[π|2]]) = sin [[π|2]] + sin [[π|2]] = 2. What went wrong?
  a: |-
    They split the sine over the plus sign.
    Angles first: [[π|2]] + [[π|2]] = π, a half turn that leaves your Ferris wheel seat at the far left, level with the center, so sin π = 0.
    Size check: sine is the seat's height above the center, never more than 1, so 2 cannot be one sine.
- id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/flash/does-cos-2a-equal-2-cos-a
  q: Does cos(2a) equal 2 cos a? Try a = [[π|3]].
  a: |-
    No.
    Angle doubled first: 2 · [[π|3]] = [[2π|3]], and cos [[2π|3]] = −[[1|2]].
    Cosine doubled: 2 · cos [[π|3]] = 2 · [[1|2]] = 1.
    Twice the turn puts your Ferris wheel seat [[1|2]] to the left of the center, not 1 to the right.
- id: trigonometry/sum-and-difference-formulas/why-cos-a-b-is-not-cos-a-cos-b/flash/for-a-3-and-b
  q: For a = [[π|3]] and b = π, cos(a + b) and cos a + cos b agree. Are they equal for every a and b?
  a: |-
    No.
    Angles first: [[π|3]] + π = [[π|3]] + [[3π|3]] = [[4π|3]], and cos [[4π|3]] = −[[1|2]].
    Cosines added: cos [[π|3]] + cos π = [[1|2]] + (−1) = −[[1|2]], so this pair agrees by chance.
    An agreeing pair proves nothing yet; one failing pair, a counterexample such as a = b = [[π|4]], throws the claim out.
```
