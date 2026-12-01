---
id: "310214f8-8745-530a-83d4-cbc8f03ebf35"
slug: simplifying-an-expression-step-by-step
title: Simplifying an expression step by step
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Simplifying an expression step by step

## In plain words

Picture a jar of coins from four countries. You cannot count it as it is. So you change every coin into dollars, add them up, and trade each stack of 100 pennies for one dollar bill. The amount never changes; the pile gets smaller. Simplifying a trig expression works the same way. Sine and cosine are the dollars: you change tan, cot, sec and csc into sine and cosine. You put fractions over one bottom and add. You trade sin²t + cos²t, a stack worth exactly 1, for the number 1. You cross out a piece that multiplies the whole top and the whole bottom. Beside each trade you write the exchange rate you used. In trig, that rate is an identity.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - Some Cats Prefer Cream
  - 'S, sine and cosine: rewrite tan, cot, sec and csc'
  - 'C, combine: one bottom, then add the tops'
  - 'P, Pythagorean swap: sin²t + cos²t = 1 and its forms'
  - 'C, cancel: factor first, then cross out shared factors'
  - Name the identity beside every line
  - 'Check: start and answer agree at 30° or 60°'
caption: The four moves in their usual order, with a memory device for the order.
```

## Why it works

Every step swaps a piece for something equal to it at every angle where both make sense. An identity promises exactly that, and the algebra moves, such as a common bottom or canceling a shared factor, keep the value too. So the last line equals the first wherever every line is defined. Rewriting in sine and cosine leaves out no angle: tan t and [[sin t|cos t]] have no value at exactly the same angles. Some swaps do leave one out: cot 90° = 0, but [[1|tan t]] has no value at 90°. Trade cot t for [[cos t|sin t]] instead, or check a lost angle on its own; then the last line equals the first wherever the first is defined. Why sine and cosine? The other four functions are built from them: tan t is [[sin t|cos t]] and sec t is [[1|cos t]]. In the same two pieces, parts that looked unrelated can be added, matched and canceled. Naming each identity lets anyone check each swap.

## The rule

Simplify by replacing an expression, one step at a time, with a shorter one that has the same value. Each step is a named identity (reciprocal identity, quotient identity, Pythagorean identity, or the even function and odd function rules for a negative angle) or an algebra move that keeps the value (common bottom, multiply across, flip and multiply, factor, cancel a shared factor). The result equals the original at every angle where the original is defined.

## How to do it

1. Say what the question asks: a shorter expression with the same value wherever the original is defined.
2. Rewrite every tan, cot, sec and csc in sine and cosine, and write quotient identity or reciprocal identity beside the line.
3. If an angle is negative, swap cos(−t) for cos t (cosine is an even function) and sin(−t) for −sin t (sine is an odd function).
4. Tidy the fractions: multiply straight across, flip and multiply to divide, and put added fractions over one bottom before adding the tops.
5. Look for a Pythagorean pattern, such as sin²t + cos²t, 1 − sin²t or 1 + tan²t, swap it for its partner, and name the Pythagorean identity.
6. Factor the top and the bottom, then cancel every factor they share.
7. If a quotient or reciprocal is left, such as [[sin t|cos t]] or [[1|sin t]], you may rename it tan t or csc t.
8. Check: work out the start and your answer at one angle, such as 30° or 60°. They must give the same number.

## Table

```quarry-table
head:
- You see
- Swap it for
- Name it
rows:
- - tan t
  - '[[sin t|cos t]]'
  - quotient identity
- - cot t
  - '[[cos t|sin t]]'
  - quotient identity (tan t flipped)
- - sec t
  - '[[1|cos t]]'
  - reciprocal identity
- - csc t
  - '[[1|sin t]]'
  - reciprocal identity
- - sin²t + cos²t
  - "1"
  - Pythagorean identity
- - "1 − sin²t"
  - cos²t
  - Pythagorean identity, sin²t subtracted from both sides
- - "1 − cos²t"
  - sin²t
  - Pythagorean identity, cos²t subtracted from both sides
- - "1 + tan²t"
  - sec²t
  - Pythagorean identity, divided by cos²t
- - "1 + cot²t"
  - csc²t
  - Pythagorean identity, divided by sin²t
- - sec²t − 1
  - tan²t
  - Pythagorean identity, 1 subtracted from both sides
- - csc²t − 1
  - cot²t
  - Pythagorean identity, 1 subtracted from both sides
- - cos(−t)
  - cos t
  - cosine is an even function
- - sin(−t)
  - −sin t
  - sine is an odd function
- - tan(−t)
  - −tan t
  - tangent is an odd function
```

## Worked example

```quarry-example
title: All four moves in one problem
q: Simplify [[2 csc t − 2 sin t|cot t]], naming the identity used at each step.
steps:
- do: 'Say what is asked: find the shortest expression with the same value as [[2 csc t − 2 sin t|cot t]] at every angle where it is defined.'
  because: 'Knowing the goal tells you when to stop: when nothing more can be rewritten, combined, swapped or canceled.'
- do: 'Rewrite csc t and cot t in sine and cosine, reading the big fraction bar as divided by: ([[2|sin t]] − 2 sin t) ÷ [[cos t|sin t]].'
  because: 'Reciprocal identity: csc t = [[1|sin t]], so 2 csc t = [[2|sin t]]. Quotient identity: cot t = [[cos t|sin t]]. A fraction bar means divide.'
- do: 'Give 2 sin t the bottom sin t: 2 sin t = [[2 sin²t|sin t]].'
  because: Fractions are subtracted over one bottom. Multiplying top and bottom by sin t multiplies by [[sin t|sin t]] = 1, and sin t · sin t = sin²t.
- do: 'Subtract the tops: [[2|sin t]] − [[2 sin²t|sin t]] = [[2 − 2 sin²t|sin t]].'
  because: With one bottom, the tops combine and the bottom stays.
- do: 'Factor 2 out of the top: [[2(1 − sin²t)|sin t]].'
  because: Both terms on top, 2 and 2 sin²t, share the factor 2, and pulling it out shows the pattern 1 − sin²t.
- do: 'Swap 1 − sin²t for cos²t: [[2 cos²t|sin t]].'
  because: 'Pythagorean identity: sin²t + cos²t = 1; subtracting sin²t from both sides gives 1 − sin²t = cos²t.'
- do: 'Divide by [[cos t|sin t]] by flipping it and multiplying: [[2 cos²t|sin t]] · [[sin t|cos t]] = [[2 cos²t · sin t|sin t · cos t]].'
  because: Dividing by a fraction is multiplying by its flip; then multiply tops together and bottoms together.
- do: 'Cancel sin t and one cos t: [[2 · cos t · cos t · sin t|sin t · cos t]] = 2 cos t.'
  because: cos²t is cos t · cos t. The factors sin t and cos t each multiply the whole top and the whole bottom, so each pair divides to 1.
- do: 'Say where the answer holds: wherever sin t ≠ 0 and cos t ≠ 0.'
  because: The original needs sin t ≠ 0 for csc t and cot t, and it needs cot t ≠ 0, that is cos t ≠ 0, because cot t is its bottom. At all those angles every swap kept the value.
a: "2 cos t, wherever sin t ≠ 0 and cos t ≠ 0"
check: 'At t = 30°: sin 30° = [[1|2]] and cos 30° = [[√{3}|2]], so csc 30° = 1 ÷ [[1|2]] = 2 and cot 30° = [[√{3}|2]] ÷ [[1|2]] = √{3}. The start''s top is 2 · 2 − 2 · [[1|2]] = 4 − 1 = 3, and 3 ÷ √{3} = √{3}, because √{3} · √{3} = 3. The answer: 2 cos 30° = 2 · [[√{3}|2]] = √{3}. Both give √{3}. One angle cannot prove the two always agree, but a mismatch would have exposed a mistake.'
visual:
  kind: special_triangles
  params: {}
  caption: The two special right triangles supply the check values, such as sin 30° = [[1|2]] and cos 30° = [[√{3}|2]].
id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/example
```

## The trap

Canceling a term instead of a factor. You may cross out only a piece that multiplies the entire top and the entire bottom. In [[cos t + sin t|cos t]] the cos t on top is added to sin t, so it does not cancel; the fraction splits into [[cos t|cos t]] + [[sin t|cos t]] = 1 + tan t. When the piece is in every term on top, factor first and then cancel: [[cos t + sin t · cos t|cos t]] = [[cos t(1 + sin t)|cos t]] = 1 + sin t.

## Other ways to see it

```quarry-ways
- label: As a story
  text: 'A recipe asks for 1 cup, 4 tablespoons and 6 teaspoons of sugar. To see how much that is, you turn everything into teaspoons with two kitchen facts, 1 cup = 48 teaspoons and 1 tablespoon = 3 teaspoons: 48 + 12 + 6 = 66 teaspoons. Then you write it in the biggest units you can: 1 cup and 6 tablespoons, since 48 + 18 = 66. Trig works the same way: teaspoons are sine and cosine, the kitchen facts are the identities, and the last regrouping is renaming, such as writing [[sin t|cos t]] as tan t.'
- label: As a picture
  text: 'Every trig function is made from the two coordinates of one point on the unit circle: cos t across and sin t up, each negative when the point is left of the center or below it. Tan t is up over across, sec t is 1 over across, and csc t is 1 over up, each wherever its bottom is not 0. Because everything is built from the same two numbers, writing it all in those two numbers lets pieces that looked unrelated meet, combine and cancel.'
  visual:
    kind: unit_circle
    params:
      deg: 60
    caption: The point at 60° has legs cos 60° = [[1|2]] across and sin 60° = [[√{3}|2]] up; every other trig value at 60° is a fraction made of these two.
- label: With small numbers
  text: 'Simplifying [[6|8]] to [[3|4]] drops the shared factor 2 and keeps the amount. Trig simplifying does the same. At t = 60°, the long form tan t · cos t is √{3} · [[1|2]] = [[√{3}|2]], and the short form sin t is sin 60° = [[√{3}|2]] too: one number, written two ways.'
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 6
        - 8
      - - 3
        - 4
    caption: '[[6|8]] and [[3|4]] fill the same length of bar: fewer pieces, same amount.'
- label: As a rule of thumb
  text: 'Stuck? Put everything in sine and cosine. Then hunt for a hidden 1: sin²t + cos²t, sin t · csc t, cos t · sec t and tan t · cot t all equal 1 wherever they are defined. Then factor and cancel. You are done when the expression is in the form the task asks for, or when none of these moves makes it shorter.'
- label: Why it must be true
  text: Each line equals the line before it, because the step used an identity, which holds at every angle where both sides make sense, or an algebra move that keeps the value, such as multiplying top and bottom by the same nonzero thing. A chain of equal links makes the last line equal to the first wherever every line is defined. That is why the short answer can stand in for the long expression at those angles; if a step leaves out an angle where the long expression is defined, that angle is checked on its own.
```

## Ways to say and write it

```quarry-forms
words: 'Say: tan t times cos t simplifies to sin t, meaning the short form has the same value as the long form at every angle where the long form makes sense. Read sin²t aloud as sine squared of t.'
sentence: Simplifying a trig expression means rewriting it, one named identity or algebra move at a time, as a shorter expression with the same value at every angle where the original is defined.
math:
- tan t · cos t = sin t, for cos t ≠ 0
- tan t · cos t = [[sin t|cos t]] · cos t (quotient identity) = sin t (cancel cos t)
- '[[1 − cos²t|sin t]] = [[sin²t|sin t]] (Pythagorean identity) = sin t (cancel sin t), for sin t ≠ 0'
analogy: 'Changing a jar of mixed coins into dollars and trading each 100 pennies for a dollar bill: the same amount of money in fewer pieces.'
visual:
  kind: balance
  params:
    left: tan t · cos t
    right: sin t
  caption: Both sides weigh the same at every angle where tan t is defined; simplifying swaps the long side for the short one.
```

## Strategy

```quarry-strategy
title: Simplifying a trig expression
steps:
- 'Sine and cosine (S): rewrite every tan, cot, sec and csc with a quotient identity or a reciprocal identity.'
- 'Combine (C): multiply, divide, add or subtract fractions until one fraction is left.'
- 'Pythagorean swap (P): trade any Pythagorean pattern for its partner.'
- 'Cancel (C): factor the top and the bottom, then cross out each factor they share.'
- 'Finish: rename a leftover quotient or reciprocal if that makes it shorter, then check at one angle.'
flow:
- ask: Is there a negative angle, such as sin(−t) or cos(−t)?
  "yes": 'Swap it: sin(−t) = −sin t because sine is an odd function, and cos(−t) = cos t because cosine is an even function.'
  "no": Go on.
- ask: Is there a tan, cot, sec or csc?
  "yes": Rewrite it in sine and cosine with a quotient identity or a reciprocal identity.
  "no": Go on.
- ask: Is a fraction multiplied or divided by something?
  "yes": Multiply tops and bottoms; to divide, flip the second fraction and multiply.
  "no": Go on.
- ask: Are fractions added or subtracted?
  "yes": Find a common bottom, rewrite each fraction over it, then combine the tops.
  "no": Go on.
- ask: Do you see sin²t + cos²t, 1 − sin²t, 1 − cos²t, 1 + tan²t or 1 + cot²t?
  "yes": Swap it for 1, cos²t, sin²t, sec²t or csc²t, and name the Pythagorean identity.
  "no": Go on.
- ask: After factoring, does some factor multiply both the whole top and the whole bottom?
  "yes": Cancel it.
  "no": Go on.
- ask: Did any answer above change the expression this round?
  "yes": Go through the questions again from the top.
  "no": Go on to the last question.
- ask: Is what is left a number times [[sin t|cos t]], [[cos t|sin t]], [[1|cos t]] or [[1|sin t]]?
  "yes": 'Rename it with tan t, cot t, sec t or csc t, and stop there: do not go back to the top. Check at one angle.'
  "no": 'Stop: you are done. Check at one angle.'
```

## Going further

```quarry-parts
- title: 'Move 1: everything in sine and cosine'
  plain: 'Think of a sentence that mixes four languages. Before you can shorten it, you translate every word into one language. Trig expressions mix six functions, but four of them are fractions made from the other two: tan t, cot t, sec t and csc t are all built from sin t and cos t. Translating them into sine and cosine puts every piece in the same language, so pieces that looked unrelated can be compared, combined and canceled.'
  facts:
  - 'Formulas: tan t = [[sin t|cos t]], cot t = [[cos t|sin t]], sec t = [[1|cos t]], csc t = [[1|sin t]]'
  - 'Names: the first two each use a quotient identity; the last two each use a reciprocal identity'
  - 'Memory cue: in each reciprocal pair exactly one full name starts with co: sine and cosecant, cosine and secant, tangent and cotangent'
  - 'Use it when: the expression has a tan, cot, sec or csc and no faster swap is in sight'
  - 'Gotcha: sec t goes with cos t, even though sec starts with s'
  visual:
    kind: note
    params:
      lines:
      - tan t = [[sin t|cos t]]
      - cot t = [[cos t|sin t]]
      - sec t = [[1|cos t]]
      - csc t = [[1|sin t]]
      - sine and cosecant, cosine and secant, tangent and cotangent
      - exactly one name in each pair starts with co
    caption: 'The four rewrites, with the pairing cue: in every pair exactly one full name starts with co.'
  example:
    title: Translate, then cancel
    q: Simplify 4 cot t · sin t, that is, find a shorter expression with the same value wherever cot t is defined.
    steps:
    - do: 'Rewrite cot t as [[cos t|sin t]]: 4 · [[cos t|sin t]] · sin t.'
      because: 'Quotient identity: cot t = [[cos t|sin t]], the flip of tan t = [[sin t|cos t]].'
    - do: 'Multiply: [[4 cos t · sin t|sin t]].'
      because: "4 and sin t count as [[4|1]] and [[sin t|1]]; multiplying fractions multiplies the tops and multiplies the bottoms."
    - do: 'Cancel sin t: 4 cos t.'
      because: sin t multiplies the whole top and is the whole bottom, so [[sin t|sin t]] = 1.
    a: "4 cos t, wherever sin t ≠ 0"
    check: 'At t = 60°: cot 60° = cos 60° ÷ sin 60° = [[1|2]] ÷ [[√{3}|2]] = [[1|√{3}]], so 4 cot 60° · sin 60° = 4 · [[1|√{3}]] · [[√{3}|2]] = [[4√{3}|2√{3}]] = 2. The answer: 4 cos 60° = 4 · [[1|2]] = 2. Both give 2.'
    id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/parts/move-1-everything-in-sine-and-cosine/example
  counter:
  - wrong: sec t = [[1|sin t]], because sec and sin both start with s.
    why: sec t is the reciprocal of cos t. At t = 0°, sec 0° = [[1|cos 0°]] = [[1|1]] = 1, while [[1|sin 0°]] = [[1|0]] has no value at all.
    right: 'sec t = [[1|cos t]] and csc t = [[1|sin t]]: in each pair exactly one full name starts with co.'
  tips:
  - 'A function times its reciprocal is 1 wherever both are defined: sin t · csc t = 1 and cos t · sec t = 1.'
- title: 'Move 2: one bottom for fractions'
  plain: 'To add [[1|2]] and [[1|3]], you cut both into sixths first, because pieces of different sizes cannot be counted together. Trig fractions work the same way. If the bottoms are sin t and cos t, the shared bottom is their product, sin t · cos t. Rewrite each fraction over it, then add or subtract the tops. Multiplying and dividing need no shared bottom: multiply straight across, and to divide, flip the second fraction and multiply.'
  facts:
  - 'Same bottom: [[a|c]] + [[b|c]] = [[a + b|c]]; the bottom stays'
  - 'Different bottoms: use their product as the shared bottom, such as sin t · cos t'
  - 'Multiply: tops times tops, bottoms times bottoms'
  - 'Divide: flip the second fraction and multiply'
  - 'Name it: these are algebra moves, so write common bottom, multiply across, or flip and multiply as the reason'
  - 'Gotcha: never add the bottoms'
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 1
        - 2
      - - 1
        - 3
      - - 3
        - 6
      - - 2
        - 6
    caption: '[[1|2]] is [[3|6]] and [[1|3]] is [[2|6]]: once the bottoms match, the tops add to [[5|6]]. With bottoms sin t and cos t, the product sin t · cos t plays the part of 6.'
  example:
    title: Two bottoms become one
    q: Write [[2|sin t]] + [[1|cos t]] as a single fraction, that is, as one top over one bottom with the same value wherever both fractions are defined.
    steps:
    - do: Choose the shared bottom sin t · cos t.
      because: 'Each bottom fits into it: sin t · cos t is sin t times cos t, the way 6 is 2 times 3.'
    - do: 'Rewrite the first fraction: [[2|sin t]] = [[2 cos t|sin t · cos t]].'
      because: Multiply its top and bottom by the missing factor cos t; that is multiplying by [[cos t|cos t]] = 1, so the value stays.
    - do: 'Rewrite the second fraction: [[1|cos t]] = [[sin t|sin t · cos t]].'
      because: Multiply its top and bottom by the missing factor sin t, which again multiplies by 1.
    - do: 'Add the tops: [[2 cos t + sin t|sin t · cos t]].'
      because: The bottoms now match, so the tops add and the bottom stays.
    - do: 'Look for a factor to cancel: there is none.'
      because: The top is a sum, and neither sin t nor cos t multiplies the whole top, so nothing on top matches a factor of the bottom.
    a: '[[2 cos t + sin t|sin t·cos t]], wherever sin t ≠ 0 and cos t ≠ 0'
    check: 'At t = 45°, where sin 45° = cos 45° = [[√{2}|2]]: the start is 2 ÷ [[√{2}|2]] + 1 ÷ [[√{2}|2]] = [[4|√{2}]] + [[2|√{2}]] = [[6|√{2}]], which is 3√{2} because 3√{2} · √{2} = 3 · 2 = 6. The answer: its top is 2 · [[√{2}|2]] + [[√{2}|2]] = [[3√{2}|2]] and its bottom is [[√{2}|2]] · [[√{2}|2]] = [[2|4]] = [[1|2]], so it equals [[3√{2}|2]] ÷ [[1|2]] = 3√{2}. Both give 3√{2}.'
    id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/parts/move-2-one-bottom-for-fractions/example
  counter:
  - wrong: '[[1|sin t]] + [[1|cos t]] = [[2|sin t + cos t]], adding the tops and adding the bottoms.'
    why: 'Fractions do not add that way. With numbers: [[1|2]] + [[1|2]] = 1, but adding tops and bottoms gives [[2|4]] = [[1|2]].'
    right: 'Use the shared bottom: [[1|sin t]] + [[1|cos t]] = [[cos t|sin t · cos t]] + [[sin t|sin t · cos t]] = [[cos t + sin t|sin t · cos t]].'
  - wrong: '[[1|sin t + cos t]] = [[1|sin t]] + [[1|cos t]].'
    why: 'A sum in the bottom cannot be split. With numbers: [[1|2 + 2]] = [[1|4]], but [[1|2]] + [[1|2]] = 1.'
    right: 'A fraction splits only when the sum is on top: [[a + b|c]] = [[a|c]] + [[b|c]]. Leave [[1|sin t + cos t]] whole.'
  tips:
  - The shared bottom of two different bottoms is their product; check that each old bottom fits into it.
- title: 'Move 3: swap a Pythagorean pattern'
  plain: 'You met sin²t + cos²t = 1 on the unit circle. In simplifying it works like trading 100 pennies for one dollar bill: wherever you see the two pieces sin²t + cos²t, you may trade them for the single number 1, and you may trade back when that helps. Its rearranged forms are trades too: 1 − sin²t for cos²t, 1 − cos²t for sin²t, and 1 + tan²t for sec²t. The cues: a 1 next to a trig square, or sin²t and cos²t added together.'
  facts:
  - 'Formula: sin²t + cos²t = 1'
  - 'Rearranged: 1 − sin²t = cos²t and 1 − cos²t = sin²t'
  - 'Divided by cos²t: 1 + tan²t = sec²t, so sec²t − 1 = tan²t'
  - 'Divided by sin²t: 1 + cot²t = csc²t, so csc²t − 1 = cot²t'
  - 'Name it: Pythagorean identity'
  - 'Gotcha: it is about squares; sin t + cos t = 1 is not an identity (at 45° the sum is √{2}, about 1.41)'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: sin t
        adj: cos t
        hyp: "1"
    caption: 'Legs sin t and cos t with hypotenuse 1, drawn for an angle in quadrant I: the Pythagorean theorem gives sin²t + cos²t = 1² = 1.'
  example:
    title: Two swaps in a row
    q: Simplify sin²t + cos²t + tan²t, that is, find a shorter expression with the same value wherever tan t is defined.
    steps:
    - do: 'Group the first two terms: (sin²t + cos²t) + tan²t.'
      because: Grouping an addition differently does not change the total, and this grouping shows the Pythagorean pattern.
    - do: 'Swap sin²t + cos²t for 1: 1 + tan²t.'
      because: 'Pythagorean identity: sin²t + cos²t = 1.'
    - do: Swap 1 + tan²t for sec²t.
      because: 'Pythagorean identity divided by cos²t: 1 + tan²t = sec²t.'
    a: sec²t, wherever cos t ≠ 0
    check: 'At t = 60°: sin²60° = [[3|4]], cos²60° = [[1|4]] and tan²60° = (√{3})² = 3, so the start is [[3|4]] + [[1|4]] + 3 = 4. The answer: sec 60° = 1 ÷ [[1|2]] = 2, so sec²60° = 4. Both give 4.'
    id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/parts/move-3-swap-a-pythagorean-pattern/example
  counter:
  - wrong: "1 − sin²t = (1 − sin t)²."
    why: 'Squaring the whole difference is not the same as subtracting a square. At t = 30°: 1 − sin²30° = 1 − [[1|4]] = [[3|4]], but (1 − [[1|2]])² = ([[1|2]])² = [[1|4]].'
    right: "1 − sin²t = cos²t by the Pythagorean identity; as a difference of squares it factors as (1 − sin t)(1 + sin t)."
  tips:
  - 'Every Pythagorean swap works in both directions: cos²t may become 1 − sin²t when that sets up a cancel.'
- title: 'Move 4: factor, then cancel'
  plain: '[[6|10]] shrinks to [[3|5]] because 2 multiplies both the top and the bottom: [[2 · 3|2 · 5]]. You may cross out a piece only when it multiplies the entire top and the entire bottom. In trig fractions the shared piece often hides inside a sum or a difference of squares, so you factor first to bring it into the open, then cancel. A piece that is only added on top, as in [[sin t + 1|sin t]], cannot be crossed out.'
  facts:
  - 'Rule: [[a · b|a · c]] = [[b|c]] when a ≠ 0 and c ≠ 0'
  - 'Common factor: sin²t − sin t = sin t(sin t − 1)'
  - 'Difference of squares: sin²t − 1 = (sin t − 1)(sin t + 1)'
  - 'Powers: [[cos²t|cos t]] = [[cos t · cos t|cos t]] = cos t, where cos t ≠ 0'
  - 'Name it: write factor, then cancel the common factor, as the reasons'
  - 'Gotcha: a term that is added cannot be canceled'
  visual:
    kind: area
    params:
      rows:
      - sin t
      - "1"
      cols:
      - sin t
      - −1
      cells:
      - - sin²t
        - −sin t
      - - sin t
        - −1
    caption: (sin t + 1)(sin t − 1) fills four boxes; the middle two, −sin t and sin t, cancel, so the product is sin²t − 1.
  example:
    title: Factor to find the shared piece
    q: Simplify [[sin²t − 1|sin t − 1]], that is, find a shorter expression with the same value wherever the bottom is not 0.
    steps:
    - do: 'Factor the top as a difference of squares: sin²t − 1 = (sin t − 1)(sin t + 1).'
      because: a² − b² = (a − b)(a + b) with a = sin t and b = 1, since 1 = 1².
    - do: 'Rewrite the fraction: [[(sin t − 1)(sin t + 1)|sin t − 1]].'
      because: Replacing the top with an equal product keeps the value, and now the shared piece is in the open.
    - do: 'Cancel the factor sin t − 1: sin t + 1.'
      because: sin t − 1 multiplies the whole top and is the whole bottom, so it divides to 1. Where the original is defined, sin t − 1 is not 0, since it is the original bottom.
    a: sin t + 1, wherever sin t ≠ 1
    check: 'At t = 30°: the top is [[1|4]] − 1 = −[[3|4]] and the bottom is [[1|2]] − 1 = −[[1|2]], so the start is −[[3|4]] ÷ (−[[1|2]]) = [[3|4]] · 2 = [[3|2]], positive because a negative divided by a negative is positive. The answer: sin 30° + 1 = [[1|2]] + 1 = [[3|2]]. Both give [[3|2]].'
    id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/parts/move-4-factor-then-cancel/example
  counter:
  - wrong: '[[cos²t|cos t]] = 1, crossing out the whole square.'
    why: 'cos²t is cos t · cos t, two factors; the single cos t on the bottom cancels only one of them. At t = 60°: [[1|4]] ÷ [[1|2]] = [[1|2]], not 1.'
    right: '[[cos²t|cos t]] = cos t.'
  tips:
  - 'Test any cancel with small numbers first: [[2 · 5|2]] is 5, but [[2 + 5|2]] is [[7|2]], not 5.'
```

## Common mistakes

```quarry-counter
- wrong: '[[sin²t + cos t|sin t]] = sin t + cos t, crossing out the sin t on the bottom against one sin t on top.'
  why: Only the first term on top contains sin t as a factor; cos t is added beside it, so sin t does not multiply the whole top. At t = 30°, the start is ([[1|4]] + [[√{3}|2]]) ÷ [[1|2]] = [[1|2]] + √{3}, about 2.23 (rounded), but sin 30° + cos 30° = [[1|2]] + [[√{3}|2]], about 1.37 (rounded).
  right: 'Split the fraction first: [[sin²t|sin t]] + [[cos t|sin t]] = sin t + cot t, which at 30° is [[1|2]] + √{3}, matching the start.'
- wrong: sin t + cos t = 1, because sin²t + cos²t = 1.
  why: 'The Pythagorean identity is about the squares. At t = 30°: sin t + cos t = [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]], about 1.37 (rounded), not 1.'
  right: 'Swap only the sum of the squares: sin²t + cos²t = 1, which at 30° is [[1|4]] + [[3|4]] = 1.'
- wrong: tan t · cos t = sin t at every angle, even at t = 90°.
  why: At 90°, cos t = 0, so tan t = [[sin t|cos t]] has a zero bottom and no value; the start does not exist there, even though sin 90° = 1.
  right: tan t · cos t = sin t wherever cos t ≠ 0. A simplified answer equals the original at every angle where the original is defined.
```

## Tips

- Write one step per line with the identity's name beside it, like a receipt that lists every item. If you cannot name the reason for a step, the step is probably a mistake.
- Memory device for the usual order: Some Cats Prefer Cream. Sine and cosine, Combine fractions, Pythagorean swap, Cancel. It is the usual order, not a law: use any move that applies.
- Check at t = 30°, 45° or 60°: work out the start and your answer as numbers. Different numbers mean a mistake somewhere; equal numbers are a good sign.
- Every row of the swap table works in both directions: cos²t may become 1 − sin²t, and 1 may become sin²t + cos²t, when that helps.
- Before canceling, ask: does this piece multiply everything on top and everything on the bottom? If something is added beside it, factor first or split the fraction.
- Shortcut: when a Pythagorean pattern in tan, cot, sec or csc is already in front of you, such as sec²t − 1, swap it directly for tan²t. Rewriting in sine and cosine also works; it takes longer.
- Two right answers can look different: [[3|sin t]] and 3 csc t are the same. Test both at one angle to see that they agree.
- You are done when nothing more can be rewritten, combined, swapped or canceled: one fraction at most, no factor shared by top and bottom, and no Pythagorean pattern left.

## Reminders

```quarry-remind
- skill: A fraction bar means divide
  text: '[[6|3]] = 6 ÷ 3 = 2, so a big fraction is its top divided by its bottom.'
- skill: Multiplying fractions
  text: 'Multiply the tops and multiply the bottoms: [[2|3]] · [[5|7]] = [[10|21]]. Anything without a bottom counts as over 1: cos t = [[cos t|1]].'
- skill: Dividing fractions
  text: 'Flip the second fraction and multiply: [[3|4]] ÷ [[1|2]] = [[3|4]] · [[2|1]] = [[6|4]] = [[3|2]]. Dividing by sin t is multiplying by [[1|sin t]].'
- skill: Adding fractions
  text: 'Give them one bottom, then add the tops: [[1|2]] + [[1|3]] = [[3|6]] + [[2|6]] = [[5|6]].'
- skill: Canceling
  text: 'Cancel only a factor of the whole top and the whole bottom: [[6|10]] = [[2 · 3|2 · 5]] = [[3|5]]. But [[2 + 3|2]] = [[5|2]], not 3.'
- skill: Powers of sine and cosine
  text: sin²t means (sin t)² = sin t · sin t, and sin³t means sin t · sin t · sin t. So [[sin²t|sin t]] = sin t, because one sin t cancels.
- skill: Factoring
  text: 'Pull out a common factor: 2 − 2 sin²t = 2(1 − sin²t). Difference of squares: a² − b² = (a − b)(a + b), so 1 − cos²t = (1 − cos t)(1 + cos t).'
- skill: Distributing
  text: 'A number in front of parentheses multiplies each term inside: 3(1 + sin t) = 3 + 3 sin t, the way 3(1 + 4) = 3 + 12 = 15.'
- skill: A negative squared
  text: 'A negative times a negative is positive: (−3)² = 9, so (−sin t)² = sin²t.'
- skill: Special angle values
  text: sin 30° = [[1|2]] and cos 30° = [[√{3}|2]]; sin 45° = cos 45° = [[√{2}|2]]; sin 60° = [[√{3}|2]] and cos 60° = [[1|2]].
- skill: What one test angle can do
  text: 'A test angle can catch a mistake but cannot prove an answer: different numbers mean an error; equal numbers are only a good sign.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: one swap, one cancel'
  q: Simplify 6 sin t · csc t, that is, find a shorter expression with the same value wherever csc t is defined.
  steps:
  - do: 'Rewrite csc t as [[1|sin t]]: 6 sin t · [[1|sin t]].'
    because: 'Reciprocal identity: csc t = [[1|sin t]].'
  - do: 'Multiply: [[6 sin t|sin t]].'
    because: "6 sin t counts as [[6 sin t|1]]; multiplying fractions multiplies the tops and multiplies the bottoms."
  - do: 'Cancel sin t: 6.'
    because: sin t multiplies the whole top and is the whole bottom, so [[sin t|sin t]] = 1.
  a: "6, wherever sin t ≠ 0"
  check: 'At t = 30°: sin 30° = [[1|2]] and csc 30° = 1 ÷ [[1|2]] = 2, so 6 sin 30° · csc 30° = 6 · [[1|2]] · 2 = 6, the answer.'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-1-one-swap-one-cancel
- title: 'rung 2: factor, swap, cancel'
  q: Simplify [[5 − 5 cos²t|sin t]], that is, find a shorter expression with the same value wherever sin t ≠ 0.
  steps:
  - do: 'Factor 5 out of the top: [[5(1 − cos²t)|sin t]].'
    because: Both terms on top, 5 and 5 cos²t, share the factor 5.
  - do: 'Swap 1 − cos²t for sin²t: [[5 sin²t|sin t]].'
    because: 'Pythagorean identity: sin²t + cos²t = 1; subtracting cos²t from both sides gives 1 − cos²t = sin²t.'
  - do: 'Cancel one sin t: 5 sin t.'
    because: sin²t is sin t · sin t; one of those factors cancels with the sin t on the bottom.
  a: "5 sin t, wherever sin t ≠ 0"
  check: 'At t = 30°: cos²30° = [[3|4]], so the top is 5 − 5 · [[3|4]] = [[20|4]] − [[15|4]] = [[5|4]], and [[5|4]] ÷ [[1|2]] = [[5|4]] · 2 = [[5|2]]. The answer: 5 sin 30° = 5 · [[1|2]] = [[5|2]]. Both give [[5|2]].'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-2-factor-swap-cancel
- title: 'rung 3: a negative angle'
  q: Simplify [[1 − sin²(−t)|cos(−t)]], that is, find a shorter expression in t with the same value wherever the bottom is not 0.
  steps:
  - do: 'Read sin²(−t) as (sin(−t))², then swap sin(−t) for −sin t: (−sin t)².'
    because: 'The small 2 squares the whole value sin(−t). Sine is an odd function: sin(−t) = −sin t.'
  - do: 'Square: (−sin t)² = sin²t.'
    because: A negative times a negative is positive, the way (−3)² = 9.
  - do: Swap cos(−t) for cos t. The expression is now [[1 − sin²t|cos t]].
    because: 'Cosine is an even function: cos(−t) = cos t.'
  - do: 'Swap 1 − sin²t for cos²t: [[cos²t|cos t]].'
    because: Pythagorean identity, with sin²t subtracted from both sides.
  - do: 'Cancel one cos t: cos t.'
    because: cos²t is cos t · cos t; one of those factors cancels with the bottom.
  a: cos t, wherever cos t ≠ 0
  check: 'At t = 60°, the angle −60° ends at the point ([[1|2]], −[[√{3}|2]]), so cos(−60°) = [[1|2]] and sin(−60°) = −[[√{3}|2]]. Then sin²(−60°) = [[3|4]], the top is 1 − [[3|4]] = [[1|4]], and the start is [[1|4]] ÷ [[1|2]] = [[1|4]] · 2 = [[1|2]]. The answer: cos 60° = [[1|2]]. Both give [[1|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 300
      coords: false
      label: (cos t, −sin t)
    caption: 'With t = 60°, the angle −t ends where 300° ends: the mirror image of the 60° point across the horizontal axis, with the same across value and the opposite up value.'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-3-a-negative-angle
- title: 'rung 4: rewrite, combine, swap'
  q: Simplify 3 cot t · cos t + 3 sin t, that is, find a shorter expression with the same value wherever cot t is defined.
  steps:
  - do: 'Rewrite cot t as [[cos t|sin t]] and multiply: 3 · [[cos t|sin t]] · cos t = [[3 cos²t|sin t]].'
    because: 'Quotient identity: cot t = [[cos t|sin t]]. Multiplying the fraction by 3 and by cos t multiplies its top, and cos t · cos t = cos²t.'
  - do: 'Give 3 sin t the bottom sin t: 3 sin t = [[3 sin²t|sin t]].'
    because: Fractions are added over one bottom; multiplying top and bottom by sin t multiplies by 1.
  - do: 'Add the tops: [[3 cos²t + 3 sin²t|sin t]].'
    because: With one bottom, the tops add and the bottom stays.
  - do: 'Factor 3 out of the top: [[3(cos²t + sin²t)|sin t]].'
    because: Both terms on top share the factor 3.
  - do: 'Swap cos²t + sin²t for 1: [[3|sin t]].'
    because: 'Pythagorean identity: sin²t + cos²t = 1, and the order of adding does not matter.'
  - do: 'Rename: [[3|sin t]] = 3 · [[1|sin t]] = 3 csc t.'
    because: 'Reciprocal identity read backwards: [[1|sin t]] = csc t.'
  a: "3 csc t, wherever sin t ≠ 0 (the same answer can be written [[3|sin t]])"
  check: 'At t = 30°: cot 30° = [[√{3}|2]] ÷ [[1|2]] = √{3} and cos 30° = [[√{3}|2]], so 3 · √{3} · [[√{3}|2]] = [[9|2]], and 3 sin 30° = [[3|2]]. The start is [[9|2]] + [[3|2]] = 6. The answer: 3 csc 30° = 3 · 2 = 6. Both give 6.'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-4-rewrite-combine-swap
- title: 'rung 5: two bottoms that hide a Pythagorean pattern'
  q: Simplify [[3|1 − sin t]] + [[3|1 + sin t]], that is, find a shorter expression with the same value wherever neither bottom is 0.
  steps:
  - do: Choose the shared bottom (1 − sin t)(1 + sin t).
    because: Each bottom fits into it, the way 6 is 2 times 3.
  - do: 'Rewrite each fraction: [[3(1 + sin t)|(1 − sin t)(1 + sin t)]] + [[3(1 − sin t)|(1 − sin t)(1 + sin t)]].'
    because: Multiply each top and bottom by the factor its bottom is missing; that multiplies by 1.
  - do: 'Add the tops: 3(1 + sin t) + 3(1 − sin t) = 3 + 3 sin t + 3 − 3 sin t = 6.'
    because: Distribute each 3, then 3 sin t and −3 sin t add to 0.
  - do: 'Multiply out the bottom: (1 − sin t)(1 + sin t) = 1 − sin²t.'
    because: 'Difference of squares read backwards: (a − b)(a + b) = a² − b² with a = 1 and b = sin t.'
  - do: 'Swap 1 − sin²t for cos²t: [[6|cos²t]].'
    because: Pythagorean identity, with sin²t subtracted from both sides.
  - do: 'Rename: [[6|cos²t]] = 6 · [[1|cos t]] · [[1|cos t]] = 6 sec²t.'
    because: 'Reciprocal identity read backwards: [[1|cos t]] = sec t, used twice.'
  a: "6 sec²t, wherever sin t ≠ 1 and sin t ≠ −1 (the same answer can be written [[6|cos²t]])"
  check: 'At t = 30°: 1 − sin 30° = [[1|2]] and 1 + sin 30° = [[3|2]], so the start is 3 ÷ [[1|2]] + 3 ÷ [[3|2]] = 6 + 2 = 8. The answer: sec 30° = 1 ÷ [[√{3}|2]] = [[2|√{3}]], so sec²30° = [[4|3]] and 6 · [[4|3]] = 8. Both give 8.'
  visual:
    kind: area
    params:
      rows:
      - "1"
      - −sin t
      cols:
      - "1"
      - sin t
      cells:
      - - "1"
        - sin t
      - - −sin t
        - −sin²t
    caption: '(1 − sin t)(1 + sin t): the middle pieces sin t and −sin t cancel, leaving 1 − sin²t.'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-5-two-bottoms-that-hide-a-pythagorean-pattern
- title: 'rung 6: a fraction inside a fraction'
  q: Simplify [[tan t − sin t · cos t|sin²t]], that is, find a shorter expression with the same value wherever tan t is defined and sin t ≠ 0.
  steps:
  - do: 'Work on the top first. Rewrite tan t: the top is [[sin t|cos t]] − sin t · cos t.'
    because: 'Quotient identity: tan t = [[sin t|cos t]].'
  - do: 'Give sin t · cos t the bottom cos t: sin t · cos t = [[sin t · cos²t|cos t]], so the top is [[sin t − sin t · cos²t|cos t]].'
    because: Fractions are subtracted over one bottom; multiplying top and bottom by cos t multiplies by 1, and cos t · cos t = cos²t.
  - do: 'Factor sin t out of that top: [[sin t(1 − cos²t)|cos t]].'
    because: Both terms, sin t and sin t · cos²t, share the factor sin t.
  - do: 'Swap 1 − cos²t for sin²t: [[sin t · sin²t|cos t]] = [[sin³t|cos t]].'
    because: Pythagorean identity, with cos²t subtracted from both sides; sin t · sin²t is three sines multiplied, sin³t.
  - do: 'Now divide by the bottom, sin²t: [[sin³t|cos t]] · [[1|sin²t]] = [[sin³t|cos t · sin²t]].'
    because: Dividing by sin²t is multiplying by its flip, [[1|sin²t]].
  - do: 'Cancel sin²t: [[sin t|cos t]].'
    because: sin³t is sin t · sin t · sin t; two of those factors cancel with sin²t = sin t · sin t on the bottom.
  - do: 'Rename: [[sin t|cos t]] = tan t.'
    because: Quotient identity read backwards.
  a: tan t, wherever sin t ≠ 0 and cos t ≠ 0
  check: 'At t = 60°: tan 60° = [[√{3}|2]] ÷ [[1|2]] = √{3} and sin 60° · cos 60° = [[√{3}|2]] · [[1|2]] = [[√{3}|4]], so the top is √{3} − [[√{3}|4]] = [[4√{3}|4]] − [[√{3}|4]] = [[3√{3}|4]]. The bottom is sin²60° = [[3|4]]. The start is [[3√{3}|4]] ÷ [[3|4]] = [[3√{3}|4]] · [[4|3]] = √{3}. The answer: tan 60° = √{3}. Both give √{3}.'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-6-a-fraction-inside-a-fraction
- title: 'rung 7: split, then swap twice'
  q: Simplify [[csc t − sin t|csc t]] + [[sec t − cos t|sec t]], that is, find a shorter expression with the same value wherever csc t and sec t are defined.
  steps:
  - do: 'Split the first fraction: [[csc t|csc t]] − [[sin t|csc t]] = 1 − [[sin t|csc t]].'
    because: 'A difference on top splits over the same bottom, the reverse of combining tops: [[a − b|c]] = [[a|c]] − [[b|c]]. Anything nonzero over itself is 1.'
  - do: 'Divide: [[sin t|csc t]] = sin t ÷ [[1|sin t]] = sin t · sin t = sin²t, so the first fraction is 1 − sin²t.'
    because: 'Reciprocal identity: csc t = [[1|sin t]]. Dividing by a fraction is multiplying by its flip, and the flip of [[1|sin t]] is sin t.'
  - do: 'Do the same to the second fraction: [[sec t|sec t]] − [[cos t|sec t]] = 1 − cos t · cos t = 1 − cos²t.'
    because: 'Reciprocal identity: sec t = [[1|cos t]], so dividing by sec t is multiplying by cos t.'
  - do: 'Swap each Pythagorean pattern: 1 − sin²t = cos²t and 1 − cos²t = sin²t. The sum is now cos²t + sin²t.'
    because: Pythagorean identity, rearranged two ways.
  - do: Swap cos²t + sin²t for 1.
    because: 'Pythagorean identity: sin²t + cos²t = 1.'
  a: "1, wherever sin t ≠ 0 and cos t ≠ 0"
  check: 'At t = 30°: csc 30° = 2 and sin 30° = [[1|2]], so the first fraction is (2 − [[1|2]]) ÷ 2 = [[3|2]] ÷ 2 = [[3|4]]. For the second, sec 30° = 1 ÷ [[√{3}|2]] = [[2|√{3}]] and cos 30° = [[√{3}|2]], so it splits into 1 − cos 30° ÷ sec 30° = 1 − [[√{3}|2]] ÷ [[2|√{3}]] = 1 − [[√{3}|2]] · [[√{3}|2]] = 1 − [[3|4]] = [[1|4]]. The start is [[3|4]] + [[1|4]] = 1, the answer.'
  id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/ladder/rung-7-split-then-swap-twice
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/flash/when-you-simplify-a-trig-expression
  q: When you simplify a trig expression, why does the last line have the same value as the first?
  a: 'Every step is an equal trade: a named identity, or an algebra move that keeps the value, such as canceling a shared factor. Swapping 100 pennies for one dollar bill shrinks the pile but not the amount; in the same way, the last line equals the first at every angle where every line is defined. Pick trades that leave out no angle the first line allows: cot t = [[cos t|sin t]] keeps 90°, but cot t = [[1|tan t]] loses it.'
- id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/flash/why-do-you-rewrite-tan-cot
  q: Why do you rewrite tan, cot, sec and csc in sine and cosine first?
  a: |-
    All four are built from sine and cosine, for example tan t = [[sin t|cos t]] and sec t = [[1|cos t]]. Once every piece is in sine and cosine, parts that looked unrelated can be matched and canceled.
    Example: tan t · cos t = [[sin t|cos t]] · cos t = sin t (quotient identity, then cancel the shared factor cos t).
- id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/flash/can-you-cross-out-sin-t
  q: Can you cross out sin t in [[sin t + 1|sin t]]?
  a: |-
    No. On top, sin t is added to 1; it does not multiply the whole top. You may cross out only a piece that multiplies the entire top and the entire bottom.
    Split the fraction instead: [[sin t|sin t]] + [[1|sin t]] = 1 + csc t (reciprocal identity).
- id: trigonometry/trigonometric-identities/simplifying-an-expression-step-by-step/flash/what-does-1-cos2t-sin-t-simplify
  q: What does [[1 − cos²t|sin(−t)]] simplify to? Name each step, then check at 30°.
  a: |-
    [[1 − cos²t|sin(−t)]] = [[1 − cos²t|−sin t]] (sine is an odd function)
    = [[sin²t|−sin t]] (Pythagorean identity)
    = −sin t (cancel the shared factor sin t; the minus sign stays)
    Check at 30°: cos²30° = [[3|4]] and sin(−30°) = −[[1|2]], so the start is (1 − [[3|4]]) ÷ (−[[1|2]]) = [[1|4]] · (−2) = −[[1|2]], the same as −sin 30°.
```
