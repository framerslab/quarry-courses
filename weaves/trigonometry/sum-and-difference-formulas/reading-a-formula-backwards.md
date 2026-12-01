---
id: d6178071-f56f-51f3-b579-6ed382c2643b
slug: reading-a-formula-backwards
title: Reading a formula backwards
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Reading a formula backwards

## In plain words

In the earlier lessons each sum formula and difference formula worked forwards: one thing, sin(x − y), came apart into four pieces. Reading a formula backwards is the reverse. Picture a suitcase. Unpacking it lays four things out on the bed in a set arrangement. If you walk in and see those four things in exactly that arrangement, you know which suitcase they came out of, and you can pack them back into one. This pays off when the pieces are hard to work with and the suitcase is not. You cannot find sin 83° from the special angles, yet sin 83° cos 23° − cos 83° sin 23° packs into sin(83° − 23°), which is sin 60° = [[√{3}|2]].

## Picture

```quarry-visual
kind: note
params:
  lines:
  - sin 83° cos 23° − cos 83° sin 23°
  - = sin(83° − 23°)
  - = sin 60° = [[√{3}|2]]
caption: Read backwards, the sine difference formula packs the four values into one sine, and its value is exact.
```

## Why it works

An equals sign works in both directions. The difference formula says sin(x − y) and sin x cos y − cos x sin y are the same number for every pair of angles, so wherever you meet the long side you may write the short side instead, the way 3 × 4 = 12 lets you write 12 wherever you see 3 × 4. People read it this way because the long side needs four values and the short side needs one. Problems are often built so that the four values are hard to find while the single angle left over is special.

## The rule

sin x cos y − cos x sin y = sin(x − y), for every pair of angles x and y. Every other sum formula and difference formula can be read from right to left in the same way, the tangent ones wherever they are defined; the table lists all six.

## How to do it

1. Name the two functions in each product. A sine times a cosine in both products points to a sine formula. A cosine times a cosine in one product and a sine times a sine in the other point to a cosine formula. A fraction of tangents points to a tangent formula.
2. Check that the same two angles appear in both products, that each angle switches function from one product to the other, and that no number multiplies only one product. If any check fails, stop: no formula packs it.
3. Choose between x + y and x − y with Sine Same, Cosine Changes: a sine pattern keeps the sign between the products as the sign between the angles, a cosine pattern switches it, and a tangent fraction keeps it on top and switches it on the bottom.
4. For a difference, put first the angle whose sine, or tangent, comes before the minus sign. With cosine the order does not matter.
5. Work out the one angle, giving fractions with π a common bottom, then evaluate its sine, cosine or tangent, or keep the shorter expression when the angle holds a letter.
6. Check the answer a second way: a calculator decimal of the whole long side, or a test angle put into both the start and the answer.

## Table

```quarry-table
head:
- The long side you see
- How to spot it
- Pack it into
rows:
- - sin x cos y − cos x sin y
  - each product a sine times a cosine, minus between
  - sin(x − y)
- - sin x cos y + cos x sin y
  - each product a sine times a cosine, plus between
  - sin(x + y)
- - cos x cos y + sin x sin y
  - cosines together, sines together, plus between
  - cos(x − y)
- - cos x cos y − sin x sin y
  - cosines together, sines together, minus between
  - cos(x + y)
- - '[[tan x − tan y|1 + tan x tan y]]'
  - tangents, minus on top, plus on the bottom
  - tan(x − y)
- - '[[tan x + tan y|1 − tan x tan y]]'
  - tangents, plus on top, minus on the bottom
  - tan(x + y)
```

## Worked example

```quarry-example
title: Packing sin 83° cos 23° − cos 83° sin 23°
q: Find the exact value of sin 83° cos 23° − cos 83° sin 23°.
steps:
- do: 'Say what the question asks: one number for the whole expression, written exactly with fractions and roots, not as a rounded decimal.'
  because: An exact value is the number itself, such as [[√{3}|2]]. A decimal such as 0.866 is only close to it.
- do: 'Name the functions in each product: sin 83° cos 23° is a sine times a cosine, and cos 83° sin 23° is a cosine times a sine.'
  because: When each product holds one sine and one cosine, only a sine formula can have produced it.
- do: 'Check the angles: both products use 83° and 23°, and no number stands in front of either product.'
  because: The formula packs only when the same two angles fill both products.
- do: The sign between the products is minus, so the pattern is sin x cos y − cos x sin y = sin(x − y).
  because: 'Sine Same: in a sine formula the sign between the products is the sign between the angles.'
- do: x = 83° and y = 23°.
  because: x is the angle whose sine sits in the product before the minus sign, and that product is sin 83° cos 23°.
- do: 'Pack it: sin 83° cos 23° − cos 83° sin 23° = sin(83° − 23°) = sin 60°.'
  because: The two sides of the difference formula are the same number, so the long side may be traded for the short one.
- do: sin 60° = [[√{3}|2]].
  because: "60° is a special angle: in the 30-60-90 triangle with hypotenuse 2, the side opposite 60° is √{3}, and opposite over hypotenuse is [[√{3}|2]]."
a: '[[√{3}|2]]'
check: 'Type the whole left side into a calculator in degree mode as one line: sin(83) × cos(23) − cos(83) × sin(23) gives 0.8660254 (rounded). Then √{3} ÷ 2 gives 0.8660254 as well. The two agree, and the calculator never used the formula.'
visuals:
- kind: note
  params:
    lines:
    - sin **83°** cos **23°** − cos **83°** sin **23°**
    - sin **x** cos **y** − cos **x** sin **y**
    - x = 83°, y = 23°
    - = sin(83° − 23°) = sin 60° = [[√{3}|2]]
  caption: 'Lay the expression over the pattern: 83° sits wherever x sits, and 23° wherever y sits.'
- kind: special_triangles
  params: {}
  caption: In the 30-60-90 triangle the side opposite 60° is √{3} and the hypotenuse is 2, so sin 60° = [[√{3}|2]].
id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/example
```

## The trap

Taking the angles in the order they are printed. In a sine difference, the first angle is the one whose sine sits in the product before the minus sign, wherever that sine is written. So cos 20° sin 65° − sin 20° cos 65° is sin(65° − 20°) = [[√{2}|2]], not sin(20° − 65°). The wrong order gives the negative of the right answer, because sin(−45°) = −sin 45°. Before you subtract, find the sine in the product before the minus sign and put its angle first.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Start pointing right and turn 83° counterclockwise, then turn back 23°. You stop at 60°. The long expression sin 83° cos 23° − cos 83° sin 23° is the sine of the place where you stop: one angle, one height on the unit circle, sin 60° = [[√{3}|2]].'
  visual:
    kind: angle
    params:
      start: 83
      deg: -23
      hi: term
      label: −23°
    caption: 'From 83°, turning back 23° stops at 60°: the packed angle is where the two turns end.'
- label: With small numbers
  text: 'You have done this with plain numbers. Nobody wants to work out 17 × 46 + 17 × 54 piece by piece. Spot the shared 17 and pack it: 17 × (46 + 54) = 17 × 100 = 1700. That is the distributive law read backwards. Reading a trig formula backwards is the same move: the pieces sin 83° and cos 23° are hard to find, and the packed angle, 60°, is special.'
- label: As a rule of thumb
  text: Sine Same, Cosine Changes. Look at the sign between the two products. In a sine pattern it is the same as the sign between the angles; in a cosine pattern it is the opposite. So sin x cos y − cos x sin y is sin(x − y), but cos x cos y − sin x sin y is cos(x + y).
  visual:
    kind: note
    params:
      lines:
      - sin x cos y **−** cos x sin y = sin(x **−** y)
      - sin x cos y **+** cos x sin y = sin(x **+** y)
      - cos x cos y **+** sin x sin y = cos(x **−** y)
      - cos x cos y **−** sin x sin y = cos(x **+** y)
    caption: Sine keeps the bold sign; cosine switches it.
- label: Why it must be true
  text: 'An equation says its two sides are the same number. The difference formula sin(x − y) = sin x cos y − cos x sin y was proved for every pair of angles, so read from right to left it is still true: sin x cos y − cos x sin y = sin(x − y). Nothing new needs proving. You are only choosing which of two names for one number to write, and the short name is usually the one you can evaluate.'
```

## Ways to say and write it

```quarry-forms
words: Sine x cosine y minus cosine x sine y is the sine of x minus y.
sentence: When you see the sine of one angle times the cosine of a second angle, minus the cosine of the first angle times the sine of the second, you may write the whole thing as the sine of the first angle minus the second.
math:
- sin x cos y − cos x sin y = sin(x − y)
- sin(x − y) = sin x cos y − cos x sin y, the same equation read forwards
- sin a cos b − cos a sin b = sin(a − b), the same pattern with other letters
- sin 83° cos 23° − cos 83° sin 23° = sin(83° − 23°) = sin 60°
- sin([[7π|12]]) cos([[π|4]]) − cos([[7π|12]]) sin([[π|4]]) = sin([[π|3]])
analogy: 'Like a cashier trading four quarters for one dollar bill: the same amount of money, carried as one piece instead of four.'
visual:
  kind: note
  params:
    lines:
    - sin x cos y − cos x sin y
    - = sin(x − y)
    - four values in, one value out
  caption: 'Read the difference formula from right to left: the long side packs into one sine.'
```

## Strategy

```quarry-strategy
title: Matching an expression to a formula and packing it
steps:
- 'Name the two functions in each product: a sine with a cosine, a cosine with a cosine and a sine with a sine, or tangents in a fraction.'
- Check that the same two angles are used throughout and that no number multiplies only one product; in two products, check too that each angle switches function from one product to the other.
- Find the matching row of the table, using Sine Same, Cosine Changes to choose between x + y and x − y.
- 'For a difference, decide which angle is x: the angle whose sine, or tangent, comes before the minus sign. With cosine either order gives the same answer.'
- Add or subtract the angles, giving fractions with π a common bottom, and reduce.
- Evaluate the one function from the special angles, or keep the shorter expression when the angle holds a letter.
- Check with a calculator decimal of the whole long side, or with a test angle.
flow:
- ask: Are the same two angles used throughout, with no number in front of only one product?
  "yes": Go on.
  "no": Stop. No sum or difference formula packs it as written.
- ask: Is it a fraction with two tangents on top and 1 with a product of the same two tangents on the bottom?
  "yes": A tangent formula. Plus on top with minus below packs into tan(x + y). Minus on top with plus below packs into tan(x − y), where x is the angle whose tangent comes first on top. Matching signs on top and below do not pack.
  "no": Go on.
- ask: Is each product a sine times a cosine, with the angle under the sine in one product under the cosine in the other?
  "yes": A sine formula, with the sign kept. Plus between the products packs into sin(x + y). Minus packs into sin(x − y), where x is the angle whose sine sits in the product before the minus sign.
  "no": Go on.
- ask: Is one product a cosine times a cosine and the other a sine times a sine?
  "yes": A cosine formula, with the sign switched. If the sine product comes first, swap the two products after a plus, or pull out a minus sign after a minus and keep it in front. Then plus between the products packs into cos(x − y), and minus packs into cos(x + y).
  "no": Stop. The expression does not have the shape of any sum or difference formula.
```

## Common mistakes

```quarry-counter
- wrong: sin 50° cos 20° − cos 40° sin 20° = sin(50° − 20°) = [[1|2]]
  why: 'The two products do not share the same two angles: the first pairs 50° with 20°, the second pairs 40° with 20°. The pattern needs cos 50° in the second product, so nothing packs.'
  right: No single formula fits. A calculator gives about 0.4578 (rounded), not 0.5. Only sin 50° cos 20° − cos 50° sin 20° packs, into sin 30° = [[1|2]].
- wrong: cos 74° cos 14° + sin 74° sin 14° = cos(74° + 14°) = cos 88°
  why: 'That copies the sine habit. In a cosine formula the sign changes: a plus between the products comes from a minus between the angles.'
  right: cos 74° cos 14° + sin 74° sin 14° = cos(74° − 14°) = cos 60° = [[1|2]]. A calculator gives 0.5 for the left side, while cos 88° is about 0.0349 (rounded).
- wrong: cos 10° sin 40° − sin 10° cos 40° = sin(10° − 40°) = sin(−30°) = −[[1|2]]
  why: The first angle of a sine difference is the angle whose sine sits in the product before the minus sign. That product is cos 10° sin 40°, so the first angle is 40°, even though 10° is printed first.
  right: 'Swap the factors in each product: sin 40° cos 10° − cos 40° sin 10° = sin(40° − 10°) = sin 30° = [[1|2]]. A calculator gives 0.5, a positive number.'
- wrong: sin 50° sin 10° − cos 50° cos 10° = cos(50° + 10°) = [[1|2]]
  why: 'In the cosine formula the cosine product comes before the minus sign: cos x cos y − sin x sin y. Here the sine product comes first, and that turns the whole expression into its negative.'
  right: 'Pull out a minus sign: −(cos 50° cos 10° − sin 50° sin 10°) = −cos(50° + 10°) = −cos 60° = −[[1|2]]. A calculator gives −0.5.'
```

## Tips

- Memory device: **Sine Same, Cosine Changes.** In a sine formula the sign between the products is the same as the sign between the angles. In a cosine formula it changes to the opposite. A tangent fraction does both: its top keeps the sign, as sine does, and its bottom changes it, as cosine does.
- Look at the shape before the signs. If every product pairs a sine with a cosine, think sine. If the cosines sit together and the sines sit together, think cosine.
- The giveaway in a problem: two angles that are not special but whose sum or difference is, such as 83° and 23°, which make 60°. That is a hint the expression is meant to be packed, and once the pattern is spotted the packing takes one step.
- Check by typing the whole long side into a calculator as one line, in degree mode for degrees and radian mode for angles with π. Rounding each piece first can change the last digit and make a right answer look wrong.
- To check a simplification with θ, put one test angle such as θ = 30° into the start and into your answer. A wrong answer almost always fails this test, though one match does not prove the step.
- A number that multiplies both products can wait outside: 2 sin x cos y − 2 cos x sin y = 2 sin(x − y).
- With cosine the order of the two angles does not matter, since cos(−θ) = cos θ: cos(80° − 35°) and cos(35° − 80°) are both cos 45°. With sine and tangent the order decides the sign of the answer.

## Reminders

```quarry-remind
- skill: The sine formulas, forwards
  text: 'sin(x − y) = sin x cos y − cos x sin y and sin(x + y) = sin x cos y + cos x sin y. With x = 90° and y = 30°: sin 60° = (1)([[√{3}|2]]) − (0)([[1|2]]) = [[√{3}|2]].'
- skill: The cosine formulas, forwards
  text: 'cos(x − y) = cos x cos y + sin x sin y and cos(x + y) = cos x cos y − sin x sin y. With x = y = 45°: cos 0° = [[1|2]] + [[1|2]] = 1.'
- skill: The tangent formulas, forwards
  text: 'tan(x + y) = [[tan x + tan y|1 − tan x tan y]] and tan(x − y) = [[tan x − tan y|1 + tan x tan y]]. With x = y = 45°: tan 0° = [[1 − 1|1 + 1]] = 0.'
- skill: Special angle values
  text: sin 0° = 0, sin 30° = [[1|2]], sin 45° = [[√{2}|2]], sin 60° = [[√{3}|2]], sin 90° = 1. Cosine is the same list from the other end, so cos 0° = 1 and cos 60° = [[1|2]]. And tan 45° = 1.
- skill: Order in a product
  text: 'Swapping two factors does not change a product: 3 × 5 = 5 × 3 = 15, and cos 10° sin 40° = sin 40° cos 10°.'
- skill: Sine and cosine of a negative angle
  text: 'sin(−θ) = −sin θ, but cos(−θ) = cos θ: sin(−30°) = −[[1|2]], while cos(−60°) = [[1|2]].'
- skill: Subtracting a negative
  text: 'Subtracting a negative number adds it: 5 − (−3) = 5 + 3 = 8.'
- skill: Multiplying square roots
  text: 'A square root times itself is the number inside: ([[√{2}|2]])([[√{2}|2]]) = [[2|4]] = [[1|2]], since √{2} · √{2} = 2.'
- skill: Fractions with π
  text: 'Give them the same bottom first, then reduce: [[π|2]] − [[π|6]] = [[3π|6]] − [[π|6]] = [[2π|6]] = [[π|3]].'
- skill: Exact values outside quadrant I
  text: 'Use the reference angle, then the quadrant''s sign: cos 120° has reference angle 60°, and cosine is negative in quadrant II, so cos 120° = −[[1|2]].'
- skill: Radians to degrees
  text: 'π radians is 180°, so put 180° in place of π: [[π|4]] = [[180°|4]] = 45°.'
- skill: Calculator mode
  text: Degree mode reads sin(30) as sin 30° = 0.5; radian mode reads it as 30 radians and gives about −0.988 (rounded). Match the mode to the angles.
- skill: Cofunctions
  text: 'sin(90° − t) = cos t and cos(90° − t) = sin t: cos 60° = sin 30° = [[1|2]], since 90° − 30° = 60°.'
- skill: sin²θ + cos²θ = 1
  text: 'It holds for every angle: at 30°, ([[1|2]])² + ([[√{3}|2]])² = [[1|4]] + [[3|4]] = 1.'
- skill: Combining like terms
  text: "7θ − 3θ = 4θ, as 7 apples minus 3 apples is 4 apples."
- skill: A minus sign in front of parentheses
  text: 'It flips every sign inside: 10 − (6 − 2) = 10 − 6 + 2 = 6.'
- skill: Pulling out a minus sign
  text: 'a − b = −(b − a): 3 − 8 = −5, and −(8 − 3) = −5.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a sine difference'
  q: Write sin 47° cos 17° − cos 47° sin 17° as one sine, then give its exact value.
  steps:
  - do: 'Say what it asks: trade the four values for a single sine, then name that sine''s exact value.'
    because: Packing comes first, and the value of the packed sine comes second.
  - do: Each product is a sine times a cosine, both use 47° and 17°, and a minus sits between them.
    because: That is the shape of sin x cos y − cos x sin y.
  - do: x = 47° and y = 17°.
    because: sin 47° sits in the product before the minus sign.
  - do: 'Pack it: sin(47° − 17°) = sin 30°.'
    because: The difference formula read from right to left.
  - do: sin 30° = [[1|2]].
    because: In the 30-60-90 triangle with hypotenuse 2, the side opposite 30° is 1.
  a: |-
    As one sine: sin 30°
    Exact value: [[1|2]]
  check: A calculator in degree mode gives sin 47° cos 17° − cos 47° sin 17° = 0.5000000 (rounded), which is [[1|2]].
  visual:
    kind: angle
    params:
      start: 47
      deg: -17
      hi: term
      label: −17°
    caption: From 47°, turning back 17° stops at 30°, the packed angle.
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-1-almost-trivial-a-sine-difference
- title: 'Rung 2: a plus sign, so a sine sum'
  q: Find the exact value of sin 52° cos 38° + cos 52° sin 38°.
  steps:
  - do: 'Say what it asks: one exact number for the whole expression.'
    because: Neither 52° nor 38° is a special angle, so their four values will not give an exact answer one at a time.
  - do: Each product is a sine times a cosine, both use 52° and 38°, and a plus sits between them.
    because: That is the shape of sin x cos y + cos x sin y.
  - do: 'Pack it: sin(52° + 38°) = sin 90°.'
    because: 'Sine Same: a plus between the products means a plus between the angles. With a plus the order does not matter, since 52° + 38° = 38° + 52°.'
  - do: sin 90° = 1.
    because: At 90° the point on the unit circle is (0, 1), and the sine is its height.
  a: "1"
  check: 'A second way, with no calculator: 38° = 90° − 52°, so the cofunction facts give cos 38° = sin 52° and sin 38° = cos 52°. Put those in: sin 52° · sin 52° + cos 52° · cos 52° = sin² 52° + cos² 52°, and sin²θ + cos²θ = 1 for every angle. The expression is 1.'
  visual:
    kind: split
    params:
      total: 90
      first: 52
      labels:
      - "52°"
      - "38°"
    caption: "52° and 38° fill a right angle exactly, which is why the packed angle is 90°."
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-2-a-plus-sign-so-a-sine-sum
- title: 'Rung 3: cosine switches the sign'
  q: Find the exact value of cos 80° cos 35° + sin 80° sin 35°.
  steps:
  - do: 'Say what it asks: one exact number for the whole expression.'
    because: "80° and 35° are not special angles, but the expression may pack into one angle that is."
  - do: One product is a cosine times a cosine and the other a sine times a sine, both with 80° and 35°.
    because: Cosines together and sines together is the shape of a cosine formula.
  - do: 'The sign between the products is plus, so the angles are subtracted: cos x cos y + sin x sin y = cos(x − y).'
    because: 'Cosine Changes: in a cosine formula the sign between the angles is the opposite of the sign between the products.'
  - do: 'Pack it with x = 80° and y = 35°: cos(80° − 35°) = cos 45°.'
    because: The other order, cos(35° − 80°) = cos(−45°), is the same number, because cos(−θ) = cos θ.
  - do: cos 45° = [[√{2}|2]].
    because: "45° is a special angle, and its cosine equals its sine, [[√{2}|2]]."
  a: '[[√{2}|2]]'
  check: A calculator in degree mode gives cos 80° cos 35° + sin 80° sin 35° = 0.7071068 (rounded), and √{2} ÷ 2 = 0.7071068. Adding the angles by mistake would give cos 115°, about −0.4226 (rounded), a negative number, so the switch matters.
  visual:
    kind: angle
    params:
      start: 80
      deg: -35
      hi: term
      label: −35°
    caption: 'From 80°, turning back 35° stops at 45°: the plus between the products stands for this turn back.'
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-3-cosine-switches-the-sign
- title: 'Rung 4: a tangent fraction'
  q: Find the exact value of [[tan 33° + tan 12°|1 − tan 33° tan 12°]].
  steps:
  - do: 'Say what it asks: one exact number for the whole fraction.'
    because: tan 33° and tan 12° are not special values, but the fraction may pack into one tangent that is.
  - do: Two tangents on top with a plus, and 1 minus the product of the same two tangents on the bottom.
    because: That is the shape of [[tan x + tan y|1 − tan x tan y]] = tan(x + y).
  - do: 'Check the signs: plus on top, minus on the bottom.'
    because: The top keeps the sign of the angles, as sine does, and the bottom switches it, as cosine does. Matching signs on top and bottom would not pack.
  - do: 'Pack it: tan(33° + 12°) = tan 45°.'
    because: The tangent sum formula read from right to left.
  - do: tan 45° = 1.
    because: In the 45-45-90 triangle the opposite and adjacent sides are equal, so opposite over adjacent is 1.
  a: "1"
  check: With a calculator in degree mode, the top is tan 33° + tan 12° ≈ 0.861964 and the bottom is 1 − tan 33° tan 12° ≈ 0.861964 (both rounded). Top and bottom are the same number, so the fraction is 1.
  visual:
    kind: note
    params:
      lines:
      - 'top: tan 33° **+** tan 12°, the same sign as the angles'
      - 'bottom: 1 **−** tan 33° tan 12°, the sign switched'
      - = tan(33° + 12°) = tan 45° = 1
    caption: 'Top same, bottom switched: the tangent fraction follows Sine Same, Cosine Changes.'
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-4-a-tangent-fraction
- title: 'Rung 5: the angles in a scrambled order'
  q: Find the exact value of cos 20° sin 65° − sin 20° cos 65°.
  steps:
  - do: 'Say what it asks: one exact number for the whole expression.'
    because: "20° and 65° are not special angles, but their difference, 45°, is."
  - do: Each product is a cosine times a sine, both use 20° and 65°, and a minus sits between them.
    because: One sine and one cosine in each product means a sine formula, whatever order the factors are written in.
  - do: 'Rewrite each product with the sine first: cos 20° sin 65° = sin 65° cos 20°, and sin 20° cos 65° = cos 65° sin 20°.'
    because: Swapping the two factors of a product does not change it, as 3 × 5 = 5 × 3.
  - do: It now reads sin 65° cos 20° − cos 65° sin 20°, so x = 65° and y = 20°.
    because: x is the angle whose sine sits in the product before the minus sign, and that sine is sin 65°, even though 20° was printed first.
  - do: 'Pack it: sin(65° − 20°) = sin 45° = [[√{2}|2]].'
    because: The difference formula read from right to left, then the special angle 45°.
  a: '[[√{2}|2]]'
  check: A calculator in degree mode gives cos 20° sin 65° − sin 20° cos 65° = 0.7071068 (rounded), a positive number equal to √{2} ÷ 2. Taking x = 20° by mistake would give sin(−45°) = −[[√{2}|2]], which is negative, so the calculator rules it out.
  visual:
    kind: note
    params:
      lines:
      - cos 20° **sin 65°** − sin 20° cos 65°
      - = **sin 65°** cos 20° − cos 65° sin 20°
      - x = 65°, y = 20°
      - = sin 45° = [[√{2}|2]]
    caption: 'Find the sine in the product before the minus sign: its angle goes first.'
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-5-the-angles-in-a-scrambled-order
- title: 'Rung 6: radians with different bottoms'
  q: Find the exact value of cos([[2π|3]]) cos([[π|12]]) − sin([[2π|3]]) sin([[π|12]]).
  steps:
  - do: 'Say what it asks: one exact number for the whole expression, with the angles in radians.'
    because: The formulas work the same way in radians as in degrees.
  - do: Cosines together, sines together, both with [[2π|3]] and [[π|12]], and a minus between them.
    because: That is the shape of cos x cos y − sin x sin y.
  - do: 'The minus between the products means the angles are added: cos(x + y), with x = [[2π|3]] and y = [[π|12]].'
    because: 'Cosine Changes: the sign between the angles is the opposite of the sign between the products.'
  - do: 'Give the fractions a common bottom: [[2π|3]] = [[8π|12]], so [[8π|12]] + [[π|12]] = [[9π|12]].'
    because: Fractions add only when their bottoms match, and multiplying the top and bottom of [[2π|3]] by 4 makes the bottom 12 without changing the value.
  - do: 'Reduce: [[9π|12]] = [[3π|4]], dividing the top and bottom by 3.'
    because: The reduced form is the one you can find on the unit circle.
  - do: cos([[3π|4]]) = −[[√{2}|2]].
    because: '[[3π|4]] lies in quadrant II with reference angle [[π|4]]. cos([[π|4]]) = [[√{2}|2]], and cosine is negative in quadrant II.'
  a: −[[√{2}|2]]
  check: In degrees, [[2π|3]] = 120° and [[π|12]] = 15°, and 120° + 15° = 135°, which is [[3π|4]]. A calculator in degree mode gives cos 120° cos 15° − sin 120° sin 15° = −0.7071068 (rounded), and −√{2} ÷ 2 = −0.7071068.
  visuals:
  - kind: unit_circle
    params:
      deg: 135
      coords: false
      label: "135°"
    caption: The point at [[3π|4]] sits left of the vertical axis, and cosine measures left and right, so cos([[3π|4]]) is negative.
  - kind: explorer
    name: exact-chain
    params:
      fn: cos
      deg: 135
    caption: 'Follow the chain for cos 135°: quadrant II, reference angle 45°, table value [[√{2}|2]], sign negative.'
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-6-radians-with-different-bottoms
- title: 'Rung 7: simplify, with a letter for the angle'
  q: Simplify sin(5θ) cos(2θ) − cos(5θ) sin(2θ).
  steps:
  - do: 'Say what it asks: rewrite the expression with as few trig values as possible. There is no single number to find, because θ can be any angle.'
    because: To simplify is to make an expression shorter while keeping its value the same for every θ.
  - do: Each product is a sine times a cosine, both use the angles 5θ and 2θ, and a minus sits between them.
    because: x and y can stand for any angles, including 5θ and 2θ.
  - do: x = 5θ and y = 2θ.
    because: sin(5θ) sits in the product before the minus sign.
  - do: 'Pack it: sin(5θ − 2θ) = sin(3θ).'
    because: The difference formula read from right to left, then 5θ − 2θ = 3θ, as 5 apples minus 2 apples is 3 apples.
  - do: Stop at sin(3θ). Do not rewrite it as 3 sin θ.
    because: 'The number inside does not come out in front: at θ = 30°, sin(3θ) = sin 90° = 1, but 3 sin 30° = [[3|2]].'
  a: sin(3θ)
  check: Test θ = 30°. The start becomes sin 150° cos 60° − cos 150° sin 60° = ([[1|2]])([[1|2]]) − (−[[√{3}|2]])([[√{3}|2]]) = [[1|4]] + [[3|4]] = 1. The answer becomes sin(3 · 30°) = sin 90° = 1. They match.
  visual:
    kind: note
    params:
      lines:
      - θ = 30°
      - 'start: sin 150° cos 60° − cos 150° sin 60° = 1'
      - 'answer: sin(3 · 30°) = sin 90° = 1'
      - "3 sin 30° = [[3|2]], a different number"
    caption: 'One test angle in the start and in the answer: the two match, and 3 sin θ does not.'
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-7-simplify-with-a-letter-for-the-angle
- title: 'Rung 8, genuinely hard: the letter cancels'
  q: Show that sin(θ + 40°) cos(θ − 20°) − cos(θ + 40°) sin(θ − 20°) has the same value for every angle θ, and find that value.
  steps:
  - do: 'Say what it asks: pack the expression and see whether θ survives. If θ cancels, the expression is one fixed number.'
    because: An expression has the same value for every θ when θ no longer appears in it.
  - do: Each product is a sine times a cosine, both use the angles θ + 40° and θ − 20°, and a minus sits between them.
    because: 'x and y can be whole expressions: here x = θ + 40° and y = θ − 20°.'
  - do: 'Check the order: sin(θ + 40°) sits in the product before the minus sign, so x = θ + 40°.'
    because: In a sine difference the order decides the sign of the answer.
  - do: 'Pack it: sin((θ + 40°) − (θ − 20°)).'
    because: The difference formula read from right to left, with parentheses kept around each angle so that the whole of y is subtracted.
  - do: 'Subtract with care: (θ + 40°) − (θ − 20°) = θ + 40° − θ + 20° = 60°.'
    because: The minus in front of (θ − 20°) flips both signs inside, so −20° becomes +20°, and θ − θ = 0.
  - do: sin 60° = [[√{3}|2]].
    because: "60° is a special angle: opposite over hypotenuse in the 30-60-90 triangle is [[√{3}|2]]."
  a: |-
    θ cancels, so the value is the same for every θ
    The value: sin 60° = [[√{3}|2]]
  check: 'Test two angles. With θ = 20°: sin 60° cos 0° − cos 60° sin 0° = ([[√{3}|2]])(1) − ([[1|2]])(0) = [[√{3}|2]]. With θ = 50°: sin 90° cos 30° − cos 90° sin 30° = (1)([[√{3}|2]]) − (0)([[1|2]]) = [[√{3}|2]]. Both give [[√{3}|2]]. The tempting slip θ + 40° − θ − 20° = 20° would give sin 20°, about 0.3420 (rounded), which neither test gives.'
  visual:
    kind: note
    params:
      lines:
      - (θ + 40°) − (θ − 20°)
      - = θ + 40° − θ + 20°
      - = 60°
    caption: The minus sign reaches inside the second parentheses and flips −20° to +20°, and the θ's cancel.
  id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/ladder/rung-8-genuinely-hard-the-letter-cancels
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/flash/pack-cos-10-sin-40
  q: Pack cos 10° sin 40° − sin 10° cos 40° into one sine. Which angle goes first, and what is the value?
  a: "40° goes first, because sin 40° is the sine in the product before the minus sign. Sine Same keeps the minus.\nsin(40° − 10°) = sin 30° = [[1|2]]\nThe printed order, sin(10° − 40°), gives −[[1|2]]: the right size with the wrong sign."
- id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/flash/pack-cos-5-12-cos-12
  q: Pack cos [[5π|12]] cos [[π|12]] + sin [[5π|12]] sin [[π|12]] into one cosine. What is its value?
  a: |-
    Cosine Changes, so the plus between the products becomes a minus between the angles: cos([[5π|12]] − [[π|12]]).
    The bottoms already match, so [[5π|12]] − [[π|12]] = [[4π|12]], and dividing top and bottom by 4 gives [[π|3]].
    cos [[π|3]] = [[1|2]]
- id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/flash/pack-tan-20-tan-40-1
  q: Pack [[tan 20° + tan 40°|1 − tan 20° tan 40°]] into one tangent. What is its value?
  a: |-
    tan(20° + 40°) = tan 60° = √{3}
    The plus on top is the sign between the angles, and the minus on the bottom is the switched sign, so the fraction matches the tangent sum formula.
- id: trigonometry/sum-and-difference-formulas/reading-a-formula-backwards/flash/which-two-checks-tell-you-that
  q: Which three checks tell you that four pieces came out of one suitcase, so a sum formula or difference formula can pack them?
  a: |-
    The same two angles appear in both products. sin 50° cos 20° + cos 50° sin 30° fails: one product has 20°, the other 30°.
    Each angle switches function between the products. sin 30° cos 60° + cos 60° sin 30° fails: 30° sits under a sine both times, and the sum is [[1|4]] + [[1|4]] = [[1|2]], not sin 90° = 1.
    No number multiplies only one product. 2 sin x cos y + cos x sin y fails: the 2 stands in front of the first product only.
```
