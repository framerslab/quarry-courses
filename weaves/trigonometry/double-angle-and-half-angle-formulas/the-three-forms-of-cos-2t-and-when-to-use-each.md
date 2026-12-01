---
id: "0bb24edc-220d-535e-bf64-e8ea1b3f5f59"
slug: the-three-forms-of-cos-2t-and-when-to-use-each
title: The three forms of cos 2t and when to use each
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The three forms of cos 2t and when to use each

## In plain words

Picture a parking meter that takes coins, a card, or a phone. The fee is the same whichever you use, so you pay with what is in your pocket. cos 2t, the cosine of an angle twice as big as t, works the same way. The last lesson wrote it as cos²t − sin²t, where cos²t means cos t times itself. That way needs both cos t and sin t. But the two squares always add up to 1, so knowing one square tells you the other. Trading one for the other gives two more ways to write the same cos 2t: one needs only cos t, and one needs only sin t. You use the way that fits what you know.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'Know cos t and sin t: cos 2t = cos²t − sin²t'
  - 'Know cos t only: cos 2t = 2cos²t − 1'
  - 'Know sin t only: cos 2t = 1 − 2sin²t'
  - 'Trade rule: sin²t + cos²t = 1'
  - Sine Subtracts; at t = 0 every form gives 1
caption: 'Three ways to write one number: pick the line whose letters you know.'
```

## Why it works

The point for angle t on the unit circle is (cos t, sin t), and its distance from the center is 1, so the Pythagorean theorem gives cos²t + sin²t = 1. Subtract cos²t from both sides: sin²t = 1 − cos²t. Put that, in parentheses, where sin²t sits in cos²t − sin²t: cos²t − (1 − cos²t) = cos²t − 1 + cos²t = 2cos²t − 1. Trade the other way, cos²t = 1 − sin²t: (1 − sin²t) − sin²t = 1 − 2sin²t. Each step swaps a thing for something equal to it, so all three forms give the same number for every angle.

## The rule

For every angle t, cos 2t = cos²t − sin²t = 2cos²t − 1 = 1 − 2sin²t. Know cos t only: use 2cos²t − 1. Know sin t only: use 1 − 2sin²t. Know both: use cos²t − sin²t.

## How to do it

1. Say what you have and what you want: the problem gives cos t, sin t, or both, and wants cos 2t, the cosine of the angle twice as big.
2. Pick the form that uses only what you have: cos t alone, the cosine form 2cos²t − 1; sin t alone, the sine form 1 − 2sin²t; both, the first form cos²t − sin²t.
3. Put the known value in parentheses and square it: square the top and the bottom, and a minus sign disappears.
4. Double, then subtract, in the order the form shows. Write 1 as a fraction with the same bottom before you subtract.
5. Check: the answer must be between −1 and 1. Then find the missing square from sin²t + cos²t = 1, work a second form, and compare.

## Table

```quarry-table
head:
- What you know
- Form to use
- Why this one
rows:
- - cos t and sin t
  - cos 2t = cos²t − sin²t
  - it uses both values as given; the other two forms also work
- - cos t only
  - cos 2t = 2cos²t − 1
  - cos t is the only trig value in it
- - sin t only
  - cos 2t = 1 − 2sin²t
  - sin t is the only trig value in it
- - an expression shaped like a form, such as 2cos²(20°) − 1
  - read it backwards
  - 'it equals cos of twice the angle: cos 40°'
```

## Worked example

```quarry-example
title: cos 2t from the sine alone
q: You know sin t = −[[2|3]]. Find cos 2t exactly.
steps:
- do: 'Say what the question asks: we have the sine of an angle t and want the cosine of the angle twice as big, 2t.'
  because: Naming what we have and what we want tells us which form fits.
- do: Pick the sine form, cos 2t = 1 − 2sin²t.
  because: sin t is the only trig value in it, and sin t is what we know. We never need cos t, so we never need to know where t is.
- do: 'Square the sine, keeping the minus sign inside parentheses: sin²t = (−[[2|3]])² = [[4|9]].'
  because: 'Square the top and the bottom: (−2) · (−2) = 4 and 3 · 3 = 9. A negative times a negative is positive.'
- do: 'Double it: 2 · [[4|9]] = [[8|9]].'
  because: 'Multiplying a fraction by a whole number multiplies its top: 2 · 4 = 8.'
- do: 'Take it from 1: 1 − [[8|9]] = [[9|9]] − [[8|9]] = [[1|9]].'
  because: Writing 1 as [[9|9]] gives both fractions the same bottom; then subtract the tops, 9 − 8 = 1.
a: cos 2t = [[1|9]]
check: 'Second way: sin²t + cos²t = 1 gives cos²t = 1 − [[4|9]] = [[5|9]] (and [[5|9]] + [[4|9]] = [[9|9]] = 1, as it must). The first form gives cos²t − sin²t = [[5|9]] − [[4|9]] = [[1|9]]. Same answer, with no sign of cos t needed, and [[1|9]] is between −1 and 1, as a cosine must be.'
visual:
  kind: fraction_bars
  params:
    fractions:
    - - 4
      - 9
    - - 5
      - 9
  caption: sin²t = [[4|9]] and cos²t = [[5|9]] fill one whole between them, so knowing one square gives the other.
id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/example
```

## The trap

Putting the value into the wrong form. With sin t = [[1|3]], writing 2 · ([[1|3]])² − 1 = −[[7|9]] uses the cosine form for a sine value; the sine form gives 1 − 2 · [[1|9]] = [[7|9]]. The two answers differ only in sign, so the slip is hard to spot. Before you substitute, check that the letter in the form, sin or cos, matches the letter of the value you know, and try the form at t = 0: a true form gives 1.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Put the angle t on the unit circle, the circle of radius 1 around the origin. The point where it lands is (cos t, sin t): cos t says how far across and sin t how far up, where a negative means left or down. The legs and the radius make a right triangle, and squaring removes any minus sign, so the Pythagorean theorem gives cos²t + sin²t = 1. The two squares share the 1 between them: know one, and the other is what is left. That leftover is the trade that turns cos²t − sin²t into a form with only cosine or only sine.'
  visual:
    kind: unit_circle
    params:
      deg: 30
    caption: The legs are cos θ and sin θ and the radius is 1, so cos²θ + sin²θ = 1 for every angle; θ and t are two names for the same angle.
- label: As a story
  text: 'Three doors open into the same room, and the room is the number cos 2t. The first door needs two keys, cos t and sin t. The second door needs only the cos t key. The third door needs only the sin t key. Whichever door you take, you end up in the same room. So you never go hunting for a key you do not have: you use the door your key fits.'
- label: Why it must be true
  text: 'Start from the double-angle formula of the last lesson, cos 2t = cos²t − sin²t, and the fact cos²t + sin²t = 1. Take cos²t off both sides of the fact: sin²t = 1 − cos²t. Put that in place of sin²t, keeping the parentheses: cos²t − (1 − cos²t). The minus sign flips both signs inside, giving cos²t − 1 + cos²t, which is 2cos²t − 1. Trade the other way, cos²t = 1 − sin²t, and you get (1 − sin²t) − sin²t = 1 − 2sin²t. Each swap trades a thing for something equal to it, so the value of cos 2t never changes.'
  visual:
    kind: note
    params:
      lines:
      - cos 2t = cos²t − sin²t
      - = cos²t − (1 − cos²t)
      - = cos²t − 1 + cos²t
      - = 2cos²t − 1
    caption: Swap sin²t for 1 − cos²t, keep the parentheses, and the sine is gone.
- label: With small numbers
  text: 'Try t = 30°. The 30-60-90 triangle gives cos 30° = [[√{3}|2]] and sin 30° = [[1|2]], so cos²t = [[3|4]] and sin²t = [[1|4]]. First form: [[3|4]] − [[1|4]] = [[2|4]] = [[1|2]]. Cosine form: 2 · [[3|4]] − 1 = [[6|4]] − [[4|4]] = [[2|4]] = [[1|2]]. Sine form: 1 − 2 · [[1|4]] = 1 − [[1|2]] = [[1|2]]. All three give [[1|2]], and cos 60° = [[1|2]]. Three roads, one town.'
  visual:
    kind: special_triangles
    params: {}
    caption: The 30-60-90 triangle has sides 1, √{3} and 2, which give cos 30° = [[√{3}|2]] and sin 30° = [[1|2]].
- label: A rule of thumb
  text: '**Sine Subtracts.** Wherever a sine square appears in the three forms, it comes after a minus sign, and the cosine square never does: cos²t − sin²t, 2cos²t − 1, 1 − 2sin²t. If you catch yourself writing 2sin²t − 1, the sine is not being subtracted, so the form is backwards. A second check: put t = 0 in. cos 0 = 1 and sin 0 = 0, so every true form gives 1 there, while 2sin²t − 1 gives −1.'
  visual:
    kind: note
    params:
      lines:
      - 'cos²t − sin²t: a minus before the sine'
      - "2cos²t − 1: no minus before the cosine"
      - "1 − 2sin²t: a minus before the sine"
      - Sine Subtracts
    caption: Wherever a true form has a sine part, a minus sign sits in front of it; no minus sign ever sits in front of the cosine part.
```

## Ways to say and write it

```quarry-forms
words: Cosine of two t equals cosine squared t minus sine squared t, equals two cosine squared t minus one, equals one minus two sine squared t.
sentence: 'The cosine of a doubled angle can be written three equal ways: the cosine squared minus the sine squared, twice the cosine squared minus one, or one minus twice the sine squared.'
math:
- cos 2t = cos²t − sin²t
- cos 2t = 2cos²t − 1
- cos 2t = 1 − 2sin²t
- cos²t = (cos t)² and sin²t = (sin t)²
- 'with θ as the angle: cos 2θ = 2cos²θ − 1 = 1 − 2sin²θ'
analogy: 'A parking meter that takes coins, a card, or a phone: the fee is the same whichever you use. cos 2t is the fee, and cos t, sin t, or both are the ways to pay.'
visual:
  kind: machine
  params:
    input: cos t, or sin t, or both
    rule: the form of cos 2t that uses what you have
    output: cos 2t, the same number each way
  caption: Whatever you feed in, the matching form gives the same cos 2t.
```

## Strategy

```quarry-strategy
title: Picking the form of cos 2t
steps:
- Write down what you know about t, and write the target, cos 2t, beside it.
- Walk the questions below from the top to choose a form.
- 'Substitute with parentheses around the value, then work in order: the square, the doubling, the subtraction.'
- Reduce the fraction and make sure it lies between −1 and 1.
- 'Confirm with a second form: the two answers must match.'
flow:
- ask: Does the problem hand you an expression already shaped like a form, with one angle in every spot, such as 1 − 2sin²(15°)?
  "yes": 'Read it backwards: it equals cos of twice that angle, here cos 30°.'
  "no": Go on.
- ask: Do you know both cos t and sin t?
  "yes": Use the first form, cos²t − sin²t. The other two also work.
  "no": Go on.
- ask: Do you know cos t only?
  "yes": Use the cosine form, 2cos²t − 1. You never need sin t.
  "no": Go on.
- ask: Do you know sin t only?
  "yes": Use the sine form, 1 − 2sin²t. You never need cos t.
  "no": Find cos t or sin t first; the next lesson shows how to get them from another value and a quadrant.
```

## Going further

```quarry-parts
- title: 'The first form, cos²t − sin²t: you know both'
  plain: 'This is the form the sum formula hands you: the cosine squared minus the sine squared. Think of a recipe that calls for two ingredients; you can follow it only when both are on the counter. So use it when the problem gives you cos t and sin t. Each value gets squared on its own, so a minus sign on either one is gone before you subtract.'
  facts:
  - 'Formula: cos 2t = cos²t − sin²t'
  - 'Comes from: cos(a + b) = cos a cos b − sin a sin b with a = b = t'
  - 'Needs: cos t and sin t'
  - 'Order: square each value, then subtract the sine square'
  - 'Check at t = 0: 1² − 0² = 1 = cos 0'
  visual:
    kind: machine
    params:
      input: cos t and sin t
      rule: square each, then subtract the sine square
      output: cos 2t
    caption: 'Two values go in: this form needs both.'
  example:
    title: Both values known
    q: You know cos t = [[15|17]] and sin t = [[8|17]]. Find cos 2t.
    steps:
    - do: 'Say what it asks: we have both values and want cos 2t.'
      because: With both in hand, the first form needs no trading.
    - do: 'Square each: cos²t = [[225|289]] and sin²t = [[64|289]].'
      because: 'Square the tops and the bottoms: 15² = 225, 8² = 64 and 17² = 289.'
    - do: 'Subtract: [[225|289]] − [[64|289]] = [[161|289]].'
      because: 'The bottoms match, so subtract the tops: 225 − 64 = 161.'
    a: cos 2t = [[161|289]]
    check: 'With the cosine form: 2 · [[225|289]] − 1 = [[450|289]] − [[289|289]] = [[161|289]]. Same answer.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/parts/the-first-form-cos2t-sin2t-you-know-both/example
  counter:
  - wrong: 'With cos t = [[4|5]] and sin t = [[3|5]], squaring the difference: (cos t − sin t)² = ([[4|5]] − [[3|5]])² = ([[1|5]])² = [[1|25]].'
    why: 'The form squares each value on its own and then subtracts. Squaring the difference is a different calculation, and the numbers show it: [[1|25]] is not [[7|25]].'
    right: 'Square first, subtract second: [[16|25]] − [[9|25]] = [[7|25]].'
  tips:
  - When both values are handed to you, this form has the fewest steps.
- title: 'The cosine form, 2cos²t − 1: you know cos t'
  plain: 'Swap the sine square for what is left of 1, which is 1 − cos²t, and the sine is gone. What remains is a recipe with one ingredient, cos t: square it, double it, take away 1. Use it whenever the problem tells you the cosine and nothing else. You never have to find the sine, so you never have to worry about its sign.'
  facts:
  - 'Formula: cos 2t = 2cos²t − 1'
  - 'Comes from: cos²t − (1 − cos²t) = 2cos²t − 1'
  - 'Needs: cos t only'
  - 'Order: square, then double, then subtract 1'
  - 'Check at t = 0: 2 · 1² − 1 = 1 = cos 0'
  visual:
    kind: machine
    params:
      input: cos t
      rule: square, double, subtract 1
      output: cos 2t
    caption: Only the cosine goes in; no sine is needed.
  example:
    title: Rebuild the cosine form
    q: Starting from cos 2t = cos²t − sin²t and sin²t + cos²t = 1, write cos 2t with cosine only.
    steps:
    - do: 'Say what it asks: we want a version of cos 2t with no sine in it.'
      because: Then knowing cos t alone will be enough.
    - do: 'Solve the fact for sin²t: subtract cos²t from both sides of sin²t + cos²t = 1, which leaves sin²t = 1 − cos²t.'
      because: 'This finds what sin²t is worth in cosine terms, so we can swap it out. Plug it back in: (1 − cos²t) + cos²t = 1, so it holds.'
    - do: 'Swap it in, with parentheses: cos 2t = cos²t − (1 − cos²t).'
      because: The minus sign in front of sin²t must act on the whole replacement.
    - do: 'Clear the parentheses: cos 2t = cos²t − 1 + cos²t.'
      because: 'A minus sign in front of parentheses flips the sign of every term inside: the 1 becomes −1 and the −cos²t becomes +cos²t.'
    - do: 'Combine like terms: cos²t + cos²t = 2cos²t, so cos 2t = 2cos²t − 1.'
      because: One cos²t plus another is two of them, as a + a = 2a.
    a: cos 2t = 2cos²t − 1
    check: 'Try t = 60°, where cos 60° = [[1|2]] and sin 60° = [[√{3}|2]], so cos²t = [[1|4]] and sin²t = [[3|4]]. New form: 2 · [[1|4]] − 1 = [[1|2]] − 1 = −[[1|2]]. First form: [[1|4]] − [[3|4]] = −[[2|4]] = −[[1|2]]. They agree.'
    visual:
      kind: balance
      params:
        left: sin²t + cos²t
        right: "1"
      caption: 'Take cos²t off both pans and the scale still balances: sin²t = 1 − cos²t.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/parts/the-cosine-form-2cos2t-1-you-know-cos-t/example
  counter:
  - wrong: 'Swapping without parentheses: cos²t − 1 − cos²t, which collapses to −1.'
    why: The minus sign has to reach all of 1 − cos²t. Without parentheses it reaches only the 1, and the result claims cos 2t is always −1, which fails at t = 0, where cos 0 = 1.
    right: cos²t − (1 − cos²t) = cos²t − 1 + cos²t = 2cos²t − 1.
  - wrong: 'Reading 2cos²t as (2cos t)²: with cos t = [[1|4]], (2 · [[1|4]])² − 1 = ([[1|2]])² − 1 = −[[3|4]].'
    why: The 2 sits outside the square. Only cos t is squared; the 2 multiplies afterward.
    right: "2 · ([[1|4]])² − 1 = 2 · [[1|16]] − 1 = [[1|8]] − [[8|8]] = −[[7|8]]."
  tips:
  - 'Say the order aloud: square, double, minus one.'
- title: 'The sine form, 1 − 2sin²t: you know sin t'
  plain: 'Swap the cosine square for 1 − sin²t instead, and the cosine is gone. Now the recipe has one ingredient, sin t: square it, double it, and take the result away from 1. Use it whenever the problem tells you the sine and nothing else. As with the cosine form, you never need the missing value or its sign.'
  facts:
  - 'Formula: cos 2t = 1 − 2sin²t'
  - 'Comes from: (1 − sin²t) − sin²t = 1 − 2sin²t'
  - 'Needs: sin t only'
  - 'Order: square, then double, then take the result from 1'
  - 'Check at t = 0: 1 − 2 · 0² = 1 = cos 0'
  visual:
    kind: machine
    params:
      input: sin t
      rule: square, double, take the result from 1
      output: cos 2t
    caption: Only the sine goes in; no cosine is needed.
  example:
    title: Rebuild the sine form
    q: Starting from cos 2t = cos²t − sin²t and sin²t + cos²t = 1, write cos 2t with sine only.
    steps:
    - do: 'Say what it asks: we want a version of cos 2t with no cosine in it.'
      because: Then knowing sin t alone will be enough.
    - do: 'Solve the fact for cos²t: subtract sin²t from both sides, which leaves cos²t = 1 − sin²t.'
      because: 'This finds what cos²t is worth in sine terms, so we can swap it out. Plug it back in: sin²t + (1 − sin²t) = 1, so it holds.'
    - do: 'Swap it in: cos 2t = (1 − sin²t) − sin²t.'
      because: cos²t comes first with no minus in front, so the parentheses change nothing here; writing them anyway is a safe habit.
    - do: 'Combine like terms: −sin²t − sin²t = −2sin²t, so cos 2t = 1 − 2sin²t.'
      because: Taking away one sin²t and then another takes away two of them, as −a − a = −2a.
    a: cos 2t = 1 − 2sin²t
    check: 'Try t = 45°, where sin 45° = cos 45° = [[√{2}|2]], so each square is [[2|4]] = [[1|2]]. New form: 1 − 2 · [[1|2]] = 1 − 1 = 0. First form: [[1|2]] − [[1|2]] = 0. They agree, and cos 90° = 0.'
    visual:
      kind: balance
      params:
        left: cos²t
        right: "1 − sin²t"
      caption: 'The same scale with sin²t taken off both pans: cos²t = 1 − sin²t.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/parts/the-sine-form-1-2sin2t-you-know-sin-t/example
  counter:
  - wrong: 'Combining by multiplying: (1 − sin²t) − sin²t = 1 − sin^{4}t.'
    why: Two copies of sin²t being taken away add up to 2sin²t; nothing is multiplied. Losing 3 dollars and then 3 more is losing 6, not 9.
    right: "1 − sin²t − sin²t = 1 − 2sin²t."
  - wrong: 'Doing the subtraction first: reading 1 − 2sin²t as (1 − 2)sin²t = −sin²t, so sin t = [[1|5]] would give −[[1|25]].'
    why: Multiplication comes before subtraction. The 2 belongs to sin²t; the 1 stands alone.
    right: "1 − 2 · [[1|25]] = [[25|25]] − [[2|25]] = [[23|25]]."
  tips:
  - 'Say the order aloud: square, double, then take it from one.'
```

## Common mistakes

```quarry-counter
- wrong: With cos t = [[2|5]], writing cos 2t = 2 · [[2|5]] − 1 = −[[1|5]].
  why: The form says 2cos²t, twice the square of cos t. Skipping the square puts cos t where cos²t belongs.
  right: 'Square first: cos²t = [[4|25]], then 2 · [[4|25]] − 1 = [[8|25]] − [[25|25]] = −[[17|25]].'
- wrong: Remembering the sine form as 2sin²t − 1, or the cosine form as 1 − 2cos²t.
  why: 'Right pieces, wrong order: each of these equals −cos 2t, the opposite of the right answer. At t = 0 they give −1, but cos 0 = 1.'
  right: cos 2t = 1 − 2sin²t and cos 2t = 2cos²t − 1. Sine Subtracts.
- wrong: Thinking you must know the quadrant of t before you can find cos 2t from sin t.
  why: "1 − 2sin²t uses only sin²t, and squaring hides the sign. t = 30° and t = 150° both have sin t = [[1|2]], and both give cos 2t = 1 − 2 · [[1|4]] = [[1|2]]; indeed cos 60° = [[1|2]] and cos 300° = [[1|2]]."
  right: 'For cos 2t you can skip the quadrant. sin 2t = 2 sin t cos t has no squares, so there the sign does matter: 2 · [[1|2]] · [[√{3}|2]] = [[√{3}|2]] at 30°, but 2 · [[1|2]] · (−[[√{3}|2]]) = −[[√{3}|2]] at 150°.'
- wrong: With sin t = −[[1|3]], writing sin²t = −[[1|9]], so cos 2t = 1 + [[2|9]] = [[11|9]].
  why: 'A square is never negative: (−1) · (−1) = 1 and 3 · 3 = 9, so (−[[1|3]])² = [[1|9]]. The answer [[11|9]] is bigger than 1, and no cosine is.'
  right: sin²t = [[1|9]], so cos 2t = 1 − [[2|9]] = [[7|9]], the same as for sin t = [[1|3]].
```

## Tips

- **Sine Subtracts**: in every form of cos 2t the sine square follows a minus sign and the cosine square does not. 2sin²t − 1 breaks the pattern, so it is wrong.
- Check any form you remember at t = 0. cos 0 = 1 and sin 0 = 0, so a true form gives 1; a form that gives −1 is backwards.
- A cosine always lies between −1 and 1. An answer outside that range means a lost square or a dropped minus sign.
- To check an answer, get the missing square from sin²t + cos²t = 1 and work a second form. This needs no square root and no sign, so the check is quick.
- The shortcut belongs to cos 2t alone. sin 2t = 2 sin t cos t needs both values with their signs; the next lesson shows how to get the missing one.

## Reminders

```quarry-remind
- skill: The double-angle formula for cosine
  text: 'The sum formula with both angles equal to t gives cos 2t = cos t cos t − sin t sin t = cos²t − sin²t. At t = 45°: [[1|2]] − [[1|2]] = 0 = cos 90°.'
- skill: The Pythagorean identity
  text: 'For every angle, sin²t + cos²t = 1, so either square is 1 minus the other: if sin²t = [[9|25]], then cos²t = 1 − [[9|25]] = [[16|25]].'
- skill: What cos²t means
  text: cos²t means (cos t)², the cosine times itself, not the cosine of t². If cos t = [[1|3]], then cos²t = [[1|9]].
- skill: Squaring a fraction or a negative
  text: 'Square the top and the bottom, and a negative turns positive: (−[[2|5]])² = [[4|25]].'
- skill: Squaring a square root
  text: 'Squaring undoes the root: (√{3})² = 3, so ([[√{3}|4]])² = [[3|16]].'
- skill: Order of operations
  text: 'Powers first, then multiplying, then subtracting: 2 · 3² − 1 = 2 · 9 − 1 = 18 − 1 = 17.'
- skill: Writing 1 as a fraction
  text: 'To subtract a fraction from 1, give 1 the same bottom: 1 − [[3|8]] = [[8|8]] − [[3|8]] = [[5|8]].'
- skill: Reducing a fraction
  text: 'Divide the top and the bottom by a number that goes into both: [[10|16]] = [[5|8]] after dividing both by 2.'
- skill: Moving a term to the other side
  text: 'Subtract the same amount from both sides and the equation stays true: from a + b = 1, subtracting b gives a = 1 − b.'
- skill: A minus sign in front of parentheses
  text: 'It flips the sign of every term inside: 5 − (2 − x) = 5 − 2 + x = 3 + x.'
- skill: Combining like terms
  text: 'Count copies of the same thing: a + a = 2a and −a − a = −2a, so cos²t + cos²t = 2cos²t.'
- skill: Special angle values
  text: cos 30° = [[√{3}|2]] and sin 30° = [[1|2]]; cos 45° = sin 45° = [[√{2}|2]]; cos 60° = [[1|2]] and sin 60° = [[√{3}|2]]; cos 90° = 0.
- skill: Values past 90°
  text: 'Use the reference angle and the sign of the quadrant: cos 150° = −cos 30° = −[[√{3}|2]] in quadrant II, cos 300° = cos 60° = [[1|2]] in quadrant IV, and cos 180° = −1, the point straight left.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the cosine is 0'
  q: You know cos t = 0. Find cos 2t.
  steps:
  - do: 'Say what it asks: we have cos t and want cos 2t.'
    because: The cosine is the only value we know.
  - do: Pick the cosine form, cos 2t = 2cos²t − 1.
    because: cos t is the only trig value in it.
  - do: 'Put in 0: 2 · 0² − 1 = 2 · 0 − 1 = −1.'
    because: "0² = 0, twice 0 is 0, and 0 − 1 = −1."
  a: cos 2t = −1
  check: One angle with cos t = 0 is t = 90°, the point straight up on the unit circle. Then 2t = 180°, the point straight left, and cos 180° = −1. Same answer.
  visuals:
  - kind: unit_circle
    params:
      deg: 90
      coords: false
      label: (0, 1)
    caption: At t = 90° the point is straight up, so cos t = 0.
  - kind: unit_circle
    params:
      deg: 180
      coords: false
      label: (−1, 0)
    caption: At 2t = 180° the point is straight left, so cos 2t = −1.
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-1-almost-trivial-the-cosine-is-0
- title: 'Rung 2, small numbers: the sine is two fifths'
  q: You know sin t = [[2|5]]. Find cos 2t.
  steps:
  - do: 'Say what it asks: we have sin t and want cos 2t.'
    because: The sine is the only value we know.
  - do: Pick the sine form, cos 2t = 1 − 2sin²t.
    because: sin t is the only trig value in it.
  - do: 'Square: ([[2|5]])² = [[4|25]].'
    because: "2 · 2 = 4 on top and 5 · 5 = 25 on the bottom."
  - do: 'Double, then take from 1: 2 · [[4|25]] = [[8|25]], and 1 − [[8|25]] = [[25|25]] − [[8|25]] = [[17|25]].'
    because: Twice 4 is 8; write 1 as [[25|25]] so the bottoms match, and 25 − 8 = 17.
  a: cos 2t = [[17|25]]
  check: 'Second way, through the cosine form: cos²t = 1 − sin²t = 1 − [[4|25]] = [[21|25]], so 2cos²t − 1 = [[42|25]] − [[25|25]] = [[17|25]]. Same answer, and it lies between −1 and 1. It did not matter whether t is in quadrant I or II: both angles with sine [[2|5]] give the same cos 2t, because only sin²t entered.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-2-small-numbers-the-sine-is-one-half
- title: 'Rung 3, gotcha: a negative cosine'
  q: You know cos t = −[[2|3]]. Find cos 2t.
  steps:
  - do: 'Say what it asks: we have cos t, a negative number, and want cos 2t.'
    because: The cosine is the only value we know.
  - do: 'Pick the cosine form and put the value in parentheses: 2(−[[2|3]])² − 1.'
    because: The parentheses make the square act on the whole value, minus sign included.
  - do: 'Square: (−[[2|3]])² = [[4|9]].'
    because: '(−2) · (−2) = 4 and 3 · 3 = 9. The gotcha: writing −[[4|9]] here leads to 2 · (−[[4|9]]) − 1 = −[[17|9]], which is below −1, and no cosine is.'
  - do: 'Double: 2 · [[4|9]] = [[8|9]].'
    because: Twice 4 is 8; the bottom stays 9.
  - do: 'Subtract 1: [[8|9]] − [[9|9]] = −[[1|9]].'
    because: "1 = [[9|9]] gives a common bottom, and 8 − 9 = −1."
  a: cos 2t = −[[1|9]]
  check: 'Second way: sin²t = 1 − [[4|9]] = [[5|9]] (and [[4|9]] + [[5|9]] = 1). The first form gives cos²t − sin²t = [[4|9]] − [[5|9]] = −[[1|9]]. Same answer, and it lies between −1 and 1.'
  visual:
    kind: squares
    params: {}
    caption: Every square sits on or above zero, so (−[[2|3]])² is positive.
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-3-gotcha-a-negative-cosine
- title: 'Rung 4, a root inside: the sine has a square root'
  q: You know sin t = [[√{3}|4]]. Find cos 2t.
  steps:
  - do: 'Say what it asks: we have sin t and want cos 2t.'
    because: The sine is the only value we know.
  - do: Pick the sine form, cos 2t = 1 − 2sin²t.
    because: sin t is the only trig value in it.
  - do: 'Square: ([[√{3}|4]])² = [[3|16]].'
    because: Squaring undoes a square root, so (√{3})² = 3, and 4² = 16.
  - do: 'Double and reduce: 2 · [[3|16]] = [[6|16]] = [[3|8]].'
    because: Twice 3 is 6; then divide the top and the bottom by 2.
  - do: 'Take from 1: [[8|8]] − [[3|8]] = [[5|8]].'
    because: "1 = [[8|8]], and 8 − 3 = 5."
  a: cos 2t = [[5|8]]
  check: 'Second way: cos²t = 1 − [[3|16]] = [[13|16]] (and [[13|16]] + [[3|16]] = 1). The first form gives [[13|16]] − [[3|16]] = [[10|16]] = [[5|8]]. Same answer. As a decimal, [[5|8]] = 0.625, between −1 and 1.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-4-a-root-inside-the-sine-has-a-square-root
- title: 'Rung 5, you know both: bigger numbers'
  q: You know cos t = [[5|13]] and sin t = −[[12|13]]. Find cos 2t.
  steps:
  - do: 'Say what it asks: we have both values and want cos 2t.'
    because: With both known, any form works.
  - do: Pick the first form, cos 2t = cos²t − sin²t.
    because: It uses the two values as given, with no trading.
  - do: 'Square each: cos²t = [[25|169]] and sin²t = (−[[12|13]])² = [[144|169]].'
    because: "5² = 25, 12² = 144, 13² = 169, and the minus sign squares away."
  - do: 'Subtract: [[25|169]] − [[144|169]] = −[[119|169]].'
    because: 'The bottoms match, so subtract the tops: 25 − 144 = −119.'
  - do: 'Try to reduce: 119 = 7 · 17 and 169 = 13 · 13 share no factor greater than 1, so the fraction stays.'
    because: A fraction is in lowest terms when the top and the bottom share no factor greater than 1.
  a: cos 2t = −[[119|169]]
  check: 'With cos t only: 2 · [[25|169]] − 1 = [[50|169]] − [[169|169]] = −[[119|169]]. With sin t only: 1 − 2 · [[144|169]] = [[169|169]] − [[288|169]] = −[[119|169]]. All three forms agree.'
  visual:
    kind: point_r
    params:
      x: 5
      "y": -12
    caption: P(5, −12) is 13 from the origin, so cos t = [[5|13]] and sin t = −[[12|13]], and the squares [[25|169]] and [[144|169]] add to 1.
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-5-you-know-both-bigger-numbers
- title: Rung 6, read a form backwards
  q: Find the exact value of 1 − 2sin²(15°).
  steps:
  - do: 'Say what it asks: turn the expression into one exact number.'
    because: No value of t is given, and you do not know sin 15° by heart; the expression's shape will do the work.
  - do: 'Match the shape: it is 1 − 2sin²t with t = 15°.'
    because: 'One, minus two times the sine squared of one angle: that is the sine form of cos 2t, with 15° in the angle''s only spot.'
  - do: 'Swap it for cos 2t: 1 − 2sin²(15°) = cos(2 · 15°) = cos 30°.'
    because: 'The sine form and cos 2t are equal for every angle, so one can stand in for the other. The gotcha: the angle doubles, so this is cos 30°, not cos 15°.'
  - do: 'Use the special value: cos 30° = [[√{3}|2]].'
    because: In the 30-60-90 triangle the side next to 30° is √{3} and the slanted side is 2.
  a: "1 − 2sin²(15°) = [[√{3}|2]]"
  check: 'With a calculator set to degrees: sin 15° ≈ 0.2588190, its square ≈ 0.0669873, double that ≈ 0.1339746, and 1 − 0.1339746 = 0.8660254. Also [[√{3}|2]] ≈ 0.8660254. All are rounded to seven places, and they match.'
  visual:
    kind: note
    params:
      lines:
      - "1 − 2sin²(15°)"
      - = cos(2 · 15°)
      - = cos 30°
      - = [[√{3}|2]]
    caption: Spot the shape, double the angle, then use the special value.
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-6-read-a-form-backwards
- title: 'Rung 7, genuinely hard: use a form twice'
  q: You know cos t = [[1|3]]. Find cos 4t.
  steps:
  - do: 'Say what it asks: we have cos t and want the cosine of an angle four times as big.'
    because: Four times t is twice 2t, so cos 4t is the doubled angle of the doubled angle.
  - do: 'First double: cos 2t = 2cos²t − 1 = 2 · [[1|9]] − 1 = [[2|9]] − [[9|9]] = −[[7|9]].'
    because: 'We know only cos t, so the cosine form fits: ([[1|3]])² = [[1|9]], twice that is [[2|9]], and 1 = [[9|9]].'
  - do: 'Treat 2t as the new angle: cos 4t = cos(2 · 2t) = 2cos²(2t) − 1.'
    because: The form holds for any angle. With 2t in place of t, the doubled angle is 4t, and we now know cos 2t, so the cosine form again needs nothing else.
  - do: 'Square: cos²(2t) = (−[[7|9]])² = [[49|81]].'
    because: "7 · 7 = 49, 9 · 9 = 81, and the minus sign squares away."
  - do: 'Double and subtract 1: 2 · [[49|81]] − 1 = [[98|81]] − [[81|81]] = [[17|81]].'
    because: Twice 49 is 98, 1 = [[81|81]], and 98 − 81 = 17.
  a: cos 4t = [[17|81]]
  check: 'Second way for the last step: sin²(2t) = 1 − [[49|81]] = [[32|81]] (and [[49|81]] + [[32|81]] = 1), so cos²(2t) − sin²(2t) = [[49|81]] − [[32|81]] = [[17|81]]. Same answer.'
  visual:
    kind: compose
    params:
      x: cos t = [[1|3]]
      inner: square, double, subtract 1
      mid: cos 2t = −[[7|9]]
      outer: square, double, subtract 1
      out: cos 4t = [[17|81]]
    caption: 'The cosine form run twice: from t to 2t, then from 2t to 4t.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/ladder/rung-7-genuinely-hard-use-a-form-twice
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/flash/which-form-of-cos-2t-do
  q: Which form of cos 2t do you use when you know only cos t? Only sin t? Both?
  a: |-
    Only cos t: 2cos²t − 1
    Only sin t: 1 − 2sin²t
    Both: cos²t − sin²t
    Think of a parking meter that takes coins, a card, or a phone: the fee is the same, so you pay with what you have.
- id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/flash/you-know-sin-t-2-3
  q: You know sin t = −[[2|3]] and nothing else. Find cos 2t.
  a: |-
    [[1|9]]
    Only sin t is known, so use 1 − 2sin²t.
    (−[[2|3]])² = [[4|9]]: square the top and the bottom, and the minus sign disappears.
    1 − 2 · [[4|9]] = 1 − [[8|9]] = [[9|9]] − [[8|9]] = [[1|9]]
    Check: cos²t = 1 − [[4|9]] = [[5|9]], and cos²t − sin²t = [[5|9]] − [[4|9]] = [[1|9]].
- id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/flash/why-does-cos2t-sin2t-equal
  q: Why does cos²t − sin²t equal 2cos²t − 1?
  a: |-
    The two squares add to 1: sin²t + cos²t = 1, so sin²t = 1 − cos²t.
    Put 1 − cos²t, in parentheses, in place of sin²t: cos²t − (1 − cos²t).
    The minus in front flips both signs inside: cos²t − 1 + cos²t = 2cos²t − 1.
- id: trigonometry/double-angle-and-half-angle-formulas/the-three-forms-of-cos-2t-and-when-to-use-each/flash/is-cos-2t-1
  q: Is cos 2t = 1 − 2cos²t true for every angle t? How can you tell?
  a: |-
    No.
    Try t = 0. Its point on the unit circle is (1, 0), so cos 0 = 1 and sin 0 = 0. Since 2t = 0, cos 2t = cos 0 = 1.
    This form gives 1 − 2 · 1² = −1, not 1.
    The true sine form, 1 − 2sin²t, gives 1 − 2 · 0² = 1.
```
