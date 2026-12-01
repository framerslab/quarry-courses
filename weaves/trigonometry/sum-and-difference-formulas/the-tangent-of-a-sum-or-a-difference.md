---
id: a5b77510-f832-58ea-8e98-dba194d382bf
slug: the-tangent-of-a-sum-or-a-difference
title: The tangent of a sum or a difference
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The tangent of a sum or a difference

## In plain words

The tangent of an angle measures steepness. Picture a ramp leaning at that angle: its tangent is how far the ramp rises for each step across. A ramp at 45° rises 1 for every 1, so tan 45° = 1. Now you tilt the ramp further by a second angle. The new steepness is not the two steepnesses added together. The closer a ramp gets to straight up, the faster its steepness grows, and a ramp standing straight up has no steepness number at all. The sum formula for tangent gives the new steepness: add the two tangents on top; on the bottom, take 1 minus the two tangents multiplied together. When that bottom reaches 0, the ramp is standing straight up.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - tan(a + b) = [[tan a + tan b|1 − tan a tan b]]
  - tan(a − b) = [[tan a − tan b|1 + tan a tan b]]
  - 'Top: the same sign as between the angles'
  - 'Bottom: 1, then the other sign'
  - 'Bottom = 0: undefined, the angle is on the y-axis'
  - 'No tan a or tan b: split another way, or use sin ÷ cos'
caption: 'The memory card: same sign on top, the other sign on the bottom, and a zero bottom means no tangent.'
```

## Why it works

Tangent is sine over cosine, so tan(a + b) = [[sin(a + b)|cos(a + b)]]. Expand both by the sine and cosine sum formulas, then divide top and bottom by cos a cos b, allowed when neither cosine is 0. On top, each term becomes a sine over its own cosine: tan a + tan b. On the bottom, cos a cos b becomes 1 and sin a sin b becomes tan a tan b. That bottom is cos(a + b) ÷ (cos a cos b), so it is 0 exactly when tan(a + b) does not exist. For a − b, both middle signs flip.

## The rule

tan(a + b) = [[tan a + tan b|1 − tan a tan b]] and tan(a − b) = [[tan a − tan b|1 + tan a tan b]]
Both need tan a and tan b to exist. When the bottom is 0, the tangent of the sum or difference is undefined.

## How to do it

1. Say what is asked: the tangent of a sum or difference of two angles, either an exact value for one angle or a value from two tangents you are given.
2. If you start from one angle, write it as a sum or difference of two angles whose tangents you know. Leave out 90° and 270°, which have no tangent.
3. Choose by the sign between the angles: the sum formula for a + b, the difference formula for a − b.
4. Put each tangent in its place, and wrap a negative one in parentheses.
5. Work out the bottom first. If it is 0, stop: the tangent of the sum or difference is undefined.
6. Work out the top, divide the top by the bottom, and clear any square root from the bottom.
7. Check: the sign must match the quadrant where the angle lands, and a calculator decimal must match your answer.

## Table

```quarry-table
head:
- Piece
- Sum formula, a + b
- Difference formula, a − b
rows:
- - Top
  - tan a + tan b
  - tan a − tan b
- - Bottom
  - "1 − tan a tan b"
  - "1 + tan a tan b"
- - Bottom is 0 when
  - tan a tan b = 1
  - tan a tan b = −1
- - An angle pair where that happens
  - "60° + 30° = 90°"
  - "135° − 45° = 90°"
- - Cannot start when
  - a or b is on the y-axis (90°, 270°)
  - a or b is on the y-axis (90°, 270°)
```

## Worked example

```quarry-example
title: The exact value of tan 75°
q: Find the exact value of tan 75°.
visuals:
- kind: split
  params:
    total: 75
    first: 45
    labels:
    - "45°"
    - "30°"
  caption: "75° is a turn of 45° and then 30° more, two angles from the table."
- kind: fntable
  params:
    in: θ
    out: tan θ
    x:
    - "0°"
    - "30°"
    - "45°"
    - "60°"
    "y":
    - "0"
    - '[[√{3}|3]]'
    - "1"
    - √{3}
    eval:
    - "30°"
    - "45°"
  caption: 'The special tangents: the highlighted columns under 30° and 45° hold the two values this example needs.'
steps:
- do: 'Say what it asks: tan 75° written with whole numbers and square roots, not a rounded decimal. 75° is not on the table of special angles, so build it from two angles that are.'
  because: An exact value keeps every digit, and the sum formula needs angles whose tangents we already know exactly.
- do: Write 75° = 45° + 30°.
  because: "45° and 30° are both on the table, they add to 75°, and neither is 90°, so both tangents exist."
- do: 'Read the two tangents from the table: the column under 45° holds 1, and the column under 30° holds [[√{3}|3]].'
  because: These are the special values, highlighted in the picture.
- do: 'Use the sum formula: tan 75° = [[tan 45° + tan 30°|1 − tan 45° tan 30°]].'
  because: The angles are added, so the top gets a plus and the bottom gets 1 minus the product.
- do: 'Work out the bottom first: 1 − 1 · [[√{3}|3]] = [[3|3]] − [[√{3}|3]] = [[3 − √{3}|3]], about 0.42, so not 0.'
  because: Multiplying by 1 changes nothing, and writing 1 as [[3|3]] lets us subtract over the same bottom. A bottom of 0 would mean 75° points straight up, and it does not.
- do: 'Work out the top: 1 + [[√{3}|3]] = [[3|3]] + [[√{3}|3]] = [[3 + √{3}|3]].'
  because: 'The same move: write 1 with bottom 3, then add the tops.'
- do: 'Divide the top by the bottom: [[3 + √{3}|3]] ÷ [[3 − √{3}|3]] = [[3 + √{3}|3]] × [[3|3 − √{3}]] = [[3 + √{3}|3 − √{3}]].'
  because: To divide by a fraction, multiply by its flip; the 3 on the bottom of the first fraction cancels the 3 on top of the second.
- do: 'Clear the square root from the bottom: multiply top and bottom by 3 + √{3}. The bottom becomes (3 − √{3})(3 + √{3}) = 9 − 3 = 6.'
  because: (p − q)(p + q) = p² − q², and (√{3})² = 3, so the root disappears. Multiplying top and bottom by the same number keeps the value.
- do: The top becomes (3 + √{3})² = 9 + 6√{3} + 3 = 12 + 6√{3}.
  because: '(p + q)² = p² + 2pq + q²: here p² = 9, 2pq = 2 · 3 · √{3} = 6√{3}, and q² = 3.'
- do: 'Divide each part of the top by 6: [[12 + 6√{3}|6]] = [[12|6]] + [[6√{3}|6]] = 2 + √{3}.'
  because: A top made of added parts splits into one fraction per part, all over the same bottom.
a: tan 75° = 2 + √{3} (exact), about 3.732 (rounded)
check: 'Second way, with a calculator in degree mode: tan 75° ≈ 3.7321, and 2 + √{3} ≈ 2 + 1.7321 = 3.7321. They match. Third way, as sine over cosine: sin 75° ≈ 0.9659 and cos 75° ≈ 0.2588, and 0.9659 ÷ 0.2588 ≈ 3.732.'
id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/example
```

## The trap

Putting the same sign on the bottom as on top, for example 1 + tan a tan b in the sum formula. The bottom always takes the other sign. Test it with 45° + 45° = 90°, where tangent does not exist: the bottom must come out 0, and only 1 − 1 · 1 does.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'On the unit circle, the tangent of an angle is y ÷ x at its point: how high the point is compared with how far right. At 75° the point is about (0.259, 0.966): tall and close to the y-axis, so tan 75° ≈ 0.966 ÷ 0.259 ≈ 3.73. Adding the tangents of 45° and 30° gives only 1 + 0.577 ≈ 1.58. As an angle climbs toward 90° from below, x shrinks toward 0 and y ÷ x grows without end; at 90°, x is 0, and so is the bottom of the formula.'
  visual:
    kind: unit_circle
    params:
      deg: 75
    caption: 'At 75° the x leg is short and the y leg is long, so y ÷ x is large: about 3.73.'
- label: As a story
  text: 'A drawbridge opens in two pushes. After the first push its deck climbs 1 foot for every 4 feet across: a steepness of [[1|4]]. The second push turns it further by the angle whose steepness is [[3|5]]. Adding the two says [[17|20]], but the formula gives ([[1|4]] + [[3|5]]) ÷ (1 − [[1|4]] · [[3|5]]) = [[17|20]] ÷ [[17|20]] = 1: the deck now climbs 1 foot for every foot across. Had the two steepnesses been 2 and [[1|2]], whose product is 1, the bottom would be 0, and the deck would stand straight up, with no steepness number.'
- label: Why it must look like this
  text: 'Test the formula on turns you can see. With b = 0°: [[tan a + 0|1 − tan a · 0]] = tan a, and turning by 0° changes nothing. With b = 180°: tan 180° = 0, so you get tan a again, and a half turn leaves the side on the same line, as steep as before. With a = b = 45°: [[1 + 1|1 − 1 · 1]] = [[2|0]], undefined, and 45° + 45° = 90° points straight up. A bottom of 1 + tan a tan b would give 1 there, so the minus is forced.'
- label: As a rule of thumb
  text: 'Same sign on top, the other sign on the bottom, and the bottom always starts with 1. Sum: plus on top, minus on the bottom. Difference: minus on top, plus on the bottom. The bottom is the warning light: when it comes out 0, stop, because the tangent is undefined.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: the tangent of a plus b is tan a plus tan b, over 1 minus tan a times tan b. For a minus b: tan a minus tan b, over 1 plus tan a times tan b.'
sentence: The tangent of a sum is the sum of the two tangents divided by 1 minus their product; the tangent of a difference is the difference of the two tangents divided by 1 plus their product; when that bottom is 0, the tangent is undefined.
math:
- tan(a + b) = [[tan a + tan b|1 − tan a tan b]]
- tan(a − b) = [[tan a − tan b|1 + tan a tan b]]
- 'Both at once: tan(a ± b) = [[tan a ± tan b|1 ∓ tan a tan b]], reading the upper signs together and the lower signs together'
- 'Undefined: 1 − tan a tan b = 0 for a sum, 1 + tan a tan b = 0 for a difference'
- 'In radians, the same: tan([[π|3]] + [[π|4]]) = [[√{3} + 1|1 − √{3}]]'
- 'The route that works even when tan a or tan b is missing: tan(a + b) = [[sin(a + b)|cos(a + b)]]'
analogy: 'Like tilting a ramp twice: the second tilt adds more steepness the steeper the ramp already is, and a ramp standing straight up has no steepness number.'
visual:
  kind: graph
  params:
    fn: tan
    marks:
    - asymptotes
  caption: Tangent rises across each piece of its graph, without bound as x nears a dashed line from the left, and has no value on the dashed lines, such as [[π|2]] (90°) and −[[π|2]] (−90°); a zero bottom in the formula means the angle landed on one of them.
```

## Strategy

```quarry-strategy
title: Finding the tangent of a sum or a difference
steps:
- Say what is asked, and change radians to degrees if that helps you see where the angle lands.
- Choose a split into angles whose tangents you know, leaving out 90° and 270°.
- Choose the sum formula or the difference formula by the sign between the two angles.
- Work out the bottom first; a 0 there means the answer is undefined.
- Work out the top, divide, and clear any square root from the bottom.
- Check the sign with the quadrant and the size with a calculator.
flow:
- ask: Is the angle itself on the table of special angles, or in another quadrant with a table angle as its reference angle (such as 120° or 225°)?
  "yes": Read the value for the reference angle and give it the quadrant's sign; no formula is needed.
  "no": Go on.
- ask: Can you write it as a sum or difference of two angles whose tangents you know, neither of them 90° or 270°?
  "yes": Use the sum formula or the difference formula with that split.
  "no": Use tan = sin ÷ cos with the sum formulas for sine and cosine.
- ask: Is the bottom (1 − tan a tan b for a sum, 1 + tan a tan b for a difference) equal to 0?
  "yes": 'Stop: the tangent is undefined, because the angle lies on the y-axis.'
  "no": Divide the top by the bottom.
- ask: Is a square root left in the bottom?
  "yes": Multiply top and bottom by the bottom with its middle sign flipped, then simplify.
  "no": Simplify, then check the sign with the quadrant.
```

## Common mistakes

```quarry-counter
- wrong: tan 75° = tan 45° + tan 30° = 1 + [[√{3}|3]] ≈ 1.577
  why: 'Tangents do not add, for the same reason cosines do not: a calculator gives tan 75° ≈ 3.732, more than twice as much.'
  right: 'Use the sum formula: tan 75° = [[tan 45° + tan 30°|1 − tan 45° tan 30°]] = 2 + √{3} ≈ 3.732 (rounded).'
- wrong: 'A plus on the bottom of the sum formula: tan(45° + 45°) = [[1 + 1|1 + 1 · 1]] = 1'
  why: "45° + 45° = 90° points straight up, where tangent does not exist, so an answer of 1 cannot be right."
  right: 'The sum formula has 1 minus the product: [[1 + 1|1 − 1 · 1]] = [[2|0]], undefined, which matches tan 90°.'
- wrong: The bottom came out 0, so the answer is 0.
  why: 'A zero bottom does not make a zero answer: [[0|2]] = 0, but [[2|0]] has no answer, because no number times 0 gives 2.'
  right: 'The formula gives [[2|0]], which is not a number: write undefined, matching tan 90°.'
- wrong: tan 135° = tan(90° + 45°) = [[tan 90° + 1|1 − tan 90° · 1]]
  why: tan 90° is not a number, so nothing can go in its place; the formula was built by dividing by cos 90° = 0.
  right: 'Split another way: tan 135° = tan(180° − 45°) = [[0 − 1|1 + 0 · 1]] = −1.'
- wrong: '[[3 + √{3}|3 − √{3}]]: cross out the 3s to get [[√{3}|−√{3}]] = −1'
  why: You may cancel only a number that multiplies the whole top and the whole bottom. Here 3 is added, not multiplied, and the true value is about 3.73, not −1.
  right: 'Multiply top and bottom by 3 + √{3}: [[12 + 6√{3}|6]] = 2 + √{3}.'
```

## Tips

- Memory cue: **same on top, opposite on the bottom**. The sign between the angles goes on top; the bottom starts with 1 and takes the other sign.
- Sign test: run 45° + 45° through your formula. The bottom must come out 0, because 90° has no tangent; a bottom of 2 means the sign is wrong.
- Work out the bottom before the top. If it is 0, write undefined and stop, with no more arithmetic to do.
- Decide the sign before you simplify, from the quadrant where the angle lands: 165° is in quadrant II, so its tangent must be negative.
- Decimal check: compare your exact answer with the calculator's tangent of the whole angle, in degree mode for degrees and radian mode for radians.
- Never use 90° or 270° ([[π|2]] or [[3π|2]]) as a piece of a split. 0° and 180° are safe pieces, with tangent 0.
- Cofunction check: 75° = 90° − 15°, so sin 75° = cos 15° and cos 75° = sin 15°, which makes tan 75° = 1 ÷ tan 15°. Indeed (2 + √{3})(2 − √{3}) = 4 − 3 = 1.

## Reminders

```quarry-remind
- skill: Tangent on the unit circle
  text: tan θ = [[sin θ|cos θ]] = y ÷ x at the angle's point. At 90° the point is (0, 1), so tan 90° = [[1|0]] does not exist.
- skill: Special tangents
  text: 'From the table: tan 30° = [[√{3}|3]], tan 45° = 1, tan 60° = √{3}. Also tan 0° = 0 and tan 180° = 0.'
- skill: Reference angle and quadrant sign
  text: Tangent is positive in quadrants I and III and negative in II and IV; the reference angle gives its size. 135° has reference angle 45°, so tan 135° = −1.
- skill: Sum formulas for sine and cosine
  text: sin(a + b) = sin a cos b + cos a sin b and cos(a + b) = cos a cos b − sin a sin b; for a − b, flip the middle sign of each.
- skill: Adding a whole number to a fraction
  text: 'Write the whole number over the same bottom: 1 + [[√{3}|3]] = [[3|3]] + [[√{3}|3]] = [[3 + √{3}|3]].'
- skill: Dividing two fractions
  text: 'Multiply by the flip of the second: [[3|4]] ÷ [[7|8]] = [[3|4]] × [[8|7]] = [[24|28]] = [[6|7]]. When the bottoms are equal, they cancel.'
- skill: Subtracting a negative
  text: 'Multiply before you subtract, and subtracting a negative adds: 1 − (−1) · 4 = 1 − (−4) = 5.'
- skill: Clearing a root from a bottom with two terms
  text: 'Multiply top and bottom by the bottom with its middle sign flipped: (3 − √{3})(3 + √{3}) = 9 − 3 = 6, because (p − q)(p + q) = p² − q².'
- skill: Squaring a sum or a difference
  text: '(p + q)² = p² + 2pq + q², not p² + q²: (3 + √{3})² = 9 + 6√{3} + 3 = 12 + 6√{3}. With a minus, the middle term is −2pq.'
- skill: Dividing by zero
  text: '[[0|2]] = 0, but [[2|0]] has no answer, because no number times 0 gives 2.'
- skill: Radians to degrees
  text: π radians is 180°, so [[π|12]] = 15° and [[11π|12]] = 11 × 15° = 165°.
- skill: Solving for one unknown
  text: 'Undo what was done to it: in 1 − tan x = 0, add tan x to both sides to get 1 = tan x.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a half turn changes nothing'
  q: Use the sum formula to find tan 225°, writing 225° = 180° + 45°.
  visual:
    kind: unit_circle
    params:
      deg: 225
    caption: 'At 225° the point is down and to the left with legs of equal length, so y ÷ x is a negative divided by the same negative: 1.'
  steps:
  - do: 'Say what it asks: find tan 225° with the sum formula, as a half turn of 180° and then 45° more. The unit circle can also give this answer, which makes it a good first test of the formula.'
    because: The sum formula needs two angles whose tangents we know.
  - do: 'Find the two tangents: tan 180° = 0 and tan 45° = 1.'
    because: At 180° the unit circle point is (−1, 0), so tan 180° = y ÷ x = 0 ÷ (−1) = 0; tan 45° = 1 is on the table.
  - do: 'Bottom first: 1 − tan 180° · tan 45° = 1 − 0 · 1 = 1.'
    because: Anything times 0 is 0. The bottom is 1, not 0, so the answer exists.
  - do: 'Top: tan 180° + tan 45° = 0 + 1 = 1.'
    because: The sum formula adds the two tangents on top.
  - do: 'Divide: [[1|1]] = 1.'
    because: The tangent of the sum is the top divided by the bottom.
  a: tan 225° = 1
  check: 'Second way, on the unit circle: 225° lands at (−[[√{2}|2]], −[[√{2}|2]]), so tan 225° = y ÷ x = 1, since a number divided by itself is 1. The same steps with any angle θ in place of 45° give [[tan θ + 0|1 − tan θ · 0]] = tan θ: adding 180° never changes a tangent.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-1-almost-trivial-a-half-turn-changes-nothing
- title: Rung 2, two tangents as small fractions
  q: Two angles a and b have tan a = [[1|2]] and tan b = [[1|4]]. Find tan(a + b).
  visual:
    kind: point_r
    params:
      x: 2
      "y": 1
    caption: 'An angle whose tangent is [[1|2]]: its side climbs 1 for every 2 across, because tan θ = y ÷ x.'
  steps:
  - do: 'Say what it asks: we know the two tangents, not the angles, and want the tangent of the two angles added together.'
    because: The sum formula is written only in tan a and tan b, so we never need a or b themselves.
  - do: 'Bottom first: 1 − [[1|2]] · [[1|4]] = 1 − [[1|8]] = [[8|8]] − [[1|8]] = [[7|8]].'
    because: Multiply fractions top times top and bottom times bottom; then write 1 as [[8|8]] to subtract. The bottom is not 0.
  - do: 'Top: [[1|2]] + [[1|4]] = [[2|4]] + [[1|4]] = [[3|4]].'
    because: To add fractions, rewrite both over a common bottom, here 4.
  - do: 'Divide: [[3|4]] ÷ [[7|8]] = [[3|4]] × [[8|7]] = [[24|28]] = [[6|7]].'
    because: To divide by a fraction, multiply by its flip; then divide the top and bottom of [[24|28]] by 4.
  a: tan(a + b) = [[6|7]]
  check: 'Second way, going back with the difference formula: a = (a + b) − b, so the difference formula with tan(a + b) = [[6|7]] and tan b = [[1|4]] must give tan a. Bottom: 1 + [[6|7]] · [[1|4]] = 1 + [[6|28]] = [[34|28]]. Top: [[6|7]] − [[1|4]] = [[24|28]] − [[7|28]] = [[17|28]]. Then [[17|28]] ÷ [[34|28]] = [[17|34]] = [[1|2]], which is tan a. Adding the tangents would have given [[3|4]], a different and wrong answer.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-2-two-tangents-as-small-fractions
- title: Rung 3, the difference formula with special angles
  q: Find the exact value of tan 15°.
  visual:
    kind: split
    params:
      total: 45
      first: 15
      labels:
      - "15°"
      - "30°"
    caption: "45° cut into 15° and 30°, so 15° = 45° − 30°."
  steps:
  - do: 'Say what it asks: tan 15° with square roots, not decimals. 15° is not on the table.'
    because: We will build it from table angles.
  - do: Write 15° = 45° − 30°.
    because: Both are table angles, neither is 90°, and 45° − 30° = 15°.
  - do: 'Use the difference formula: tan 15° = [[tan 45° − tan 30°|1 + tan 45° tan 30°]].'
    because: The angles are subtracted, so the top gets a minus and the bottom gets 1 plus the product.
  - do: 'Bottom first: 1 + 1 · [[√{3}|3]] = [[3 + √{3}|3]], not 0. Top: 1 − [[√{3}|3]] = [[3 − √{3}|3]].'
    because: tan 45° = 1 and tan 30° = [[√{3}|3]]; writing 1 as [[3|3]] puts everything over the same bottom.
  - do: 'Divide: [[3 − √{3}|3]] ÷ [[3 + √{3}|3]] = [[3 − √{3}|3 + √{3}]].'
    because: Multiply by the flip; the two 3s cancel.
  - do: 'Multiply top and bottom by 3 − √{3}. Bottom: (3 + √{3})(3 − √{3}) = 9 − 3 = 6. Top: (3 − √{3})² = 9 − 6√{3} + 3 = 12 − 6√{3}.'
    because: Flipping the middle sign of the bottom clears its root, and (p − q)² = p² − 2pq + q².
  - do: 'Simplify: [[12 − 6√{3}|6]] = 2 − √{3}.'
    because: Divide each part of the top by 6.
  a: tan 15° = 2 − √{3} (exact), about 0.268 (rounded)
  check: 'Second way, with a calculator in degree mode: tan 15° ≈ 0.2679, and 2 − √{3} ≈ 2 − 1.7321 = 0.2679. They match. The answer is positive, as it must be for an angle in quadrant I.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-3-the-difference-formula-with-special-angles
- title: 'Rung 4, a negative tangent goes in: radians and a double negative'
  q: Find the exact value of tan [[11π|12]].
  visual:
    kind: unit_circle
    params:
      deg: 165
      coords: false
    caption: '[[11π|12]] is 165°: the point sits left of the y-axis and a little above the x-axis, so tan = y ÷ x is negative and small.'
  steps:
  - do: 'Say what it asks: an exact tangent for the angle [[11π|12]] radians. Since π radians is 180°, [[π|12]] is 15°, and [[11π|12]] is 11 × 15° = 165°, which is not on the table.'
    because: Changing to degrees shows where the angle lands and which pieces can build it.
  - do: 'Split it: [[3π|4]] = [[9π|12]] and [[π|6]] = [[2π|12]], so [[3π|4]] + [[π|6]] = [[11π|12]].'
    because: 'To add fractions of π, give them the same bottom: 9 twelfths plus 2 twelfths is 11 twelfths. In degrees, 135° + 30° = 165°.'
  - do: 'The tangents: tan [[3π|4]] = −1 and tan [[π|6]] = [[√{3}|3]].'
    because: '[[3π|4]] is 135°, in quadrant II with reference angle 45°, so its tangent is −1; [[π|6]] is 30°.'
  - do: 'Bottom first, with the negative in parentheses: 1 − (−1) · [[√{3}|3]] = 1 + [[√{3}|3]] = [[3 + √{3}|3]].'
    because: (−1) times [[√{3}|3]] is −[[√{3}|3]], and subtracting a negative adds it. The bottom is not 0.
  - do: 'Top: −1 + [[√{3}|3]] = [[−3 + √{3}|3]].'
    because: Write −1 as [[−3|3]] to add over the same bottom.
  - do: 'Divide: [[−3 + √{3}|3]] ÷ [[3 + √{3}|3]] = [[−3 + √{3}|3 + √{3}]].'
    because: Multiply by the flip; the two 3s cancel.
  - do: 'Multiply top and bottom by 3 − √{3}. Bottom: (3 + √{3})(3 − √{3}) = 9 − 3 = 6.'
    because: Flipping the middle sign of the bottom clears its root.
  - do: 'Top: −3 + √{3} is −(3 − √{3}), so the top is −(3 − √{3})² = −(9 − 6√{3} + 3) = −12 + 6√{3}.'
    because: Pulling out the minus sign turns the top into a square, and (p − q)² = p² − 2pq + q².
  - do: 'Simplify: [[−12 + 6√{3}|6]] = −2 + √{3}, which is √{3} − 2.'
    because: Divide each part of the top by 6.
  a: tan [[11π|12]] = √{3} − 2 (exact), about −0.268 (rounded)
  check: 'Second way, from rung 3: 165° = 180° − 15°, so its reference angle is 15°, and in quadrant II the tangent is negative: tan 165° = −tan 15° = −(2 − √{3}) = √{3} − 2. It matches. A calculator in radian mode gives tan(11π ÷ 12) ≈ −0.2679, and 1.7321 − 2 = −0.2679.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-4-a-negative-tangent-goes-in-radians-and-a-double-negative
- title: Rung 5, the bottom comes out 0
  q: Use the sum formula on tan(60° + 30°). What does it give, and why?
  visual:
    kind: unit_circle
    params:
      deg: 90
    caption: 'At 90° the point is (0, 1): its x is 0, so tan = y ÷ x has a zero bottom, the same zero the formula finds.'
  steps:
  - do: 'Say what it asks: put tan 60° and tan 30° into the sum formula and read what comes out.'
    because: This shows how the formula warns you that a tangent does not exist.
  - do: 'The tangents: tan 60° = √{3} and tan 30° = [[√{3}|3]].'
    because: Both are on the table.
  - do: 'Bottom first: 1 − √{3} · [[√{3}|3]] = 1 − [[3|3]] = 1 − 1 = 0.'
    because: √{3} · √{3} = 3, so the two tangents multiply to exactly 1. Working out the bottom first tells us whether a division is possible at all.
  - do: 'Top: √{3} + [[√{3}|3]] = [[3√{3}|3]] + [[√{3}|3]] = [[4√{3}|3]], about 2.31.'
    because: Write √{3} as [[3√{3}|3]] to add over the same bottom.
  - do: The formula asks for [[4√{3}|3]] ÷ 0, which has no answer.
    because: No number times 0 gives [[4√{3}|3]], so dividing by 0 is impossible.
  - do: 'Plug the angle back in to see why: 60° + 30° = 90°, and the unit circle point at 90° is (0, 1), so tan 90° = [[1|0]].'
    because: The zero bottom of the formula is the zero x of the point straight up.
  a: 'tan(60° + 30°) is undefined: the bottom of the formula is 0, because 60° + 30° = 90° points straight up.'
  check: 'Second way: tan 90° = [[sin 90°|cos 90°]] = [[1|0]], which has no answer. The formula and the unit circle agree.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-5-the-bottom-comes-out-0
- title: Rung 6, a split that breaks the formula
  q: Use a tangent formula to find tan 120°. A first try writes 120° = 90° + 30°.
  visual:
    kind: split
    params:
      total: 180
      first: 120
      labels:
      - "120°"
      - "60°"
    caption: "120° and 60° make 180°, so 120° = 180° − 60°: a split with no 90° in it."
  steps:
  - do: 'Say what it asks: the tangent of 120° by a formula, which means choosing a split the formula can use. The reference angle can also give the answer, which will be our check.'
    because: Some splits feed the formula a tangent that does not exist.
  - do: 'Try 120° = 90° + 30°: the sum formula needs tan 90°, which is undefined. Stop: this split cannot be used.'
    because: The formula was built by dividing by cos a cos b, and cos 90° = 0, so it never worked with a = 90°.
  - do: 'Split again: 120° = 180° − 60°, and use the difference formula: tan 120° = [[tan 180° − tan 60°|1 + tan 180° tan 60°]].'
    because: "180° and 60° both have tangents, 0 and √{3}, and 180° − 60° = 120°."
  - do: 'Bottom: 1 + 0 · √{3} = 1. Top: 0 − √{3} = −√{3}.'
    because: Anything times 0 is 0, so the bottom is 1, not 0.
  - do: 'Divide: [[−√{3}|1]] = −√{3}.'
    because: Dividing by 1 changes nothing.
  a: tan 120° = −√{3}, about −1.732 (rounded)
  check: 'Second way, keeping the 90° + 30° split but going through sine and cosine: sin(90° + 30°) = sin 90° cos 30° + cos 90° sin 30° = 1 · [[√{3}|2]] + 0 · [[1|2]] = [[√{3}|2]], and cos(90° + 30°) = cos 90° cos 30° − sin 90° sin 30° = 0 − [[1|2]] = −[[1|2]]. Their quotient is [[√{3}|2]] ÷ (−[[1|2]]) = −√{3}. It matches, and 120° is in quadrant II, where tangent is negative.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-6-a-split-that-breaks-the-formula
- title: 'Rung 7, genuinely hard: the formula with a letter'
  q: Write tan(x + 45°) using only tan x. Then say where the new form fails for x in one full turn, from 0° up to but not including 360°, and what the true tangent is there.
  visual:
    kind: note
    params:
      lines:
      - tan(x + 45°) = [[tan x + 1|1 − tan x]]
      - 'Bottom 0 at x = 45° and 225°: truly undefined'
      - 'No tan x at x = 90° and 270°: the true value is −1'
    caption: The new form and its two kinds of failure.
  steps:
  - do: 'Say what it asks: rewrite the tangent of a sum that contains a letter, then find the inputs where the rewritten form breaks.'
    because: A form with a letter is a rule for many angles at once, so we must know where it stops working.
  - do: 'Use the sum formula with a = x and b = 45°: tan(x + 45°) = [[tan x + tan 45°|1 − tan x · tan 45°]] = [[tan x + 1|1 − tan x]].'
    because: tan 45° = 1, and tan x times 1 is tan x.
  - do: 'Set the bottom equal to 0: 1 − tan x = 0, so tan x = 1. This finds the inputs that would make the bottom zero, so we can name them.'
    because: Adding tan x to both sides of 1 − tan x = 0 gives 1 = tan x.
  - do: 'tan x = 1 at x = 45° and at x = 225°. Plug x = 45° back in: [[1 + 1|1 − 1]] = [[2|0]], no answer, and 45° + 45° = 90° has no tangent. At x = 225° the angle is 270°, which has no tangent either.'
    because: tan 45° = 1 is on the table, and rung 1 showed tan 225° = 1. Here the form is right to fail.
  - do: 'Find where the form cannot start: tan x itself does not exist at x = 90° and x = 270°.'
    because: Tangent is undefined where cos x = 0, on the y-axis.
  - do: 'Look at those angles directly: x + 45° is 135° or 315°, and tan 135° = −1 and tan 315° = −1. The tangent exists there, but the new form cannot show it.'
    because: "135° is in quadrant II and 315° is in quadrant IV; both have reference angle 45°, and tangent is negative in both quadrants."
  a: |-
    tan(x + 45°) = [[tan x + 1|1 − tan x]]
    It gives no answer at x = 45° and x = 225°, where tan(x + 45°) itself is undefined.
    It cannot start at x = 90° and x = 270°, where tan(x + 45°) = −1 exists anyway.
  check: 'Test the new form at angles you know. At x = 0°: [[0 + 1|1 − 0]] = 1, and tan 45° = 1. At x = 30°: it becomes ([[√{3}|3]] + 1) ÷ (1 − [[√{3}|3]]), the main example, which gave tan 75° = 2 + √{3}. Both match.'
  id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/ladder/rung-7-genuinely-hard-the-formula-with-a-letter
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/flash/what-are-the-sum-formula-and
  q: What are the sum formula and the difference formula for tangent, and how do you place the signs?
  a: |-
    tan(a + b) = [[tan a + tan b|1 − tan a tan b]]
    tan(a − b) = [[tan a − tan b|1 + tan a tan b]]
    The top copies the sign between the angles. The bottom starts with 1 and takes the other sign.
- id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/flash/in-the-sum-formula-for-tangent
  q: In the sum formula for tangent, what does it mean when the bottom, 1 − tan a tan b, comes out 0?
  a: |-
    tan(a + b) is undefined. The formula would divide by 0.
    The bottom is 0 exactly when tan a · tan b = 1. Then the ramp at angle a + b stands straight up and has no steepness number.
    Example: tan 45° · tan 45° = 1 · 1 = 1, and 45° + 45° = 90°, which has no tangent.
- id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/flash/a-ramp-leans-at-angle-a
  q: A ramp leans at angle a with tan a = 4, and you tilt it further by angle b with tan b = [[1|2]]. What is tan(a + b)?
  a: |-
    tan(a + b) = (4 + [[1|2]]) ÷ (1 − 4 · [[1|2]]) = [[9|2]] ÷ (−1) = −[[9|2]]
    Check the sign: the product tan a tan b = 2 is more than 1, and for two angles between 0° and 90° that happens only when they add up to more than 90°. The ramp has tipped past straight up and leans back the other way, where the tangent is negative.
- id: trigonometry/sum-and-difference-formulas/the-tangent-of-a-sum-or-a-difference/flash/find-tan-15-exactly
  q: Find tan 15° exactly.
  a: "15° = 60° − 45°, so use the difference formula with tan 60° = √{3} and tan 45° = 1.\ntan 15° = [[√{3} − 1|1 + √{3} · 1]] = [[√{3} − 1|1 + √{3}]]\nClear the square root from the bottom: multiply top and bottom by √{3} − 1. Top: (√{3} − 1)² = 4 − 2√{3}. Bottom: (1 + √{3})(√{3} − 1) = 3 − 1 = 2.\ntan 15° = [[4 − 2√{3}|2]] = 2 − √{3} ≈ 0.268 (rounded), the same as a calculator gives."
```
