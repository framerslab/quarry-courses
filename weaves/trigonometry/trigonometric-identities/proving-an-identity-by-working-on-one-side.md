---
id: e5db3cd8-65c6-56a5-8707-c6b2274da344
slug: proving-an-identity-by-working-on-one-side
title: Proving an identity by working on one side
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Proving an identity by working on one side

## In plain words

Someone hands you a handful of coins, three quarters and five nickels, and says it is one dollar. To prove it, you do not argue. You trade: five nickels for one quarter, then four quarters for a dollar bill. Each trade keeps the value the same, so when you hold one dollar bill, you have shown the handful was a dollar all along. Proving an identity works the same way. The messy side is the handful of coins. Each trade is a fact you already know, such as tan t = [[sin t|cos t]]. You keep trading on that one side until it reads exactly like the other side. You never reach across and change the other side to make them match.

## Picture

```quarry-visual
kind: machine
params:
  input: (csc t − sin t)·tan t
  rule: only identities you already know and fraction rules, one step at a time
  output: cos t
caption: The messy side goes in, only facts you can name act on it, and the other side comes out; nothing is ever moved across the equals sign.
```

![A function machine: (csc t − sin t)·tan t goes in, the rule is only identities you already know and fraction rules, one step at a time, and cos t comes out.](./assets/diagrams/proving-an-identity-by-working-on-one-side-picture-1.svg)

## Why it works

An identity claims two expressions are equal at every angle where both are defined. A chain of steps, each one a fact you already know, carries the value along unchanged: if A = B and B = C, then A = C. That chain is the proof. Moving a term across the equals sign of the claim is different: it starts from the claim itself and shows only where the claim leads. That is a proof only when every step can be run backwards, and one step that cannot, such as squaring both sides, lets a false claim reach a true line. Start on the more complicated side because its pieces tell you what to do next; a one-term side gives no hint of what to build.

## The rule

To prove an identity in this course, work on one side. Start with the more complicated side and rewrite it one step at a time, using only facts already known: the reciprocal, quotient and Pythagorean identities, the negative-angle facts, and fraction rules that keep the value (a common denominator, factoring, canceling a common factor, multiplying the top and the bottom by the same expression where it is not 0). Stop when the line reads exactly as the other side: the chain of equal lines proves the identity at every angle where every line is defined, and an angle a step leaves out, where both sides of the claim are defined, is checked on its own.
An argument that instead starts from the claim and does the same thing to both of its sides, such as moving a term (a piece joined to the rest by + or −) across the equals sign, shows only where the claim leads. It becomes a proof once every step is shown to run backwards, with any angle where a step cannot run backwards checked on its own. Working on one side needs no such check, which is why it is the method used here.

## How to do it

1. Read the claim and decide which side is more complicated: more functions, more fractions, more terms or higher powers.
2. Copy that side alone. The other side is the target: do not write on it, and do not move anything across the equals sign.
3. Rewrite the side one step at a time. Each step is a new line that begins with =, made with the strategies in this lesson: sine and cosine, Pythagorean substitution, factoring, or multiplying by a conjugate.
4. Beside each step, name the identity or fraction rule that makes it true.
5. Stop when the line reads exactly as the target, and say that the identity holds.
6. Check at a test angle such as 30° or 60°: both sides of the claim must give the same number. This catches slips; it does not replace the proof.

## Table

```quarry-table
head:
- What you see
- What to try
- The fact that makes it legal
rows:
- - tan t, cot t, sec t or csc t
  - Rewrite in sine and cosine
  - tan t = [[sin t|cos t]], cot t = [[cos t|sin t]], sec t = [[1|cos t]], csc t = [[1|sin t]]
- - Two fractions added or subtracted
  - Combine over a common denominator
  - '[[a|c]] + [[b|c]] = [[a + b|c]]'
- - A 1 beside a square, such as 1 − sin²t or sec²t − 1
  - Swap the pair for one square
  - 'Pythagorean identity: 1 − sin²t = cos²t, sec²t − 1 = tan²t'
- - A factor in every term
  - Pull it out, then look inside
  - a·b + a·c = a(b + c)
- - A square minus a square
  - Factor into two parentheses
  - a² − b² = (a − b)(a + b)
- - A bottom such as 1 + cos t or sec t − 1
  - Multiply top and bottom by the conjugate
  - Multiplying by [[1 − cos t|1 − cos t]] is multiplying by 1 wherever 1 − cos t is not 0
- - A negative angle, such as sin(−t)
  - Use the even and odd facts
  - cos(−t) = cos t, sin(−t) = −sin t, tan(−t) = −tan t
```

## Worked example

```quarry-example
title: From (csc t − sin t)·tan t to cos t
q: 'Prove that (csc t − sin t)·tan t = cos t is an identity. In plain words: start with one side and rewrite it, using only facts you already know, until it reads exactly as the other side.'
steps:
- do: Choose the left side, (csc t − sin t)·tan t, and leave cos t alone as the target.
  because: The left side has three functions, a subtraction and a product; the right side is one function. The more complicated side gives you moves to make.
- do: (csc t − sin t)·tan t = ([[1|sin t]] − sin t)·[[sin t|cos t]]
  because: 'Sine and cosine: the reciprocal identity csc t = [[1|sin t]] and the quotient identity tan t = [[sin t|cos t]].'
- do: = ([[1|sin t]] − [[sin²t|sin t]])·[[sin t|cos t]]
  because: 'To subtract, sin t needs the bottom sin t: multiply it by [[sin t|sin t]], which is 1, to get [[sin²t|sin t]].'
- do: = [[1 − sin²t|sin t]]·[[sin t|cos t]]
  because: The two fractions now share the bottom sin t, so subtract the tops.
- do: = [[cos²t|sin t]]·[[sin t|cos t]]
  because: 'Pythagorean identity: sin²t + cos²t = 1 rearranged gives 1 − sin²t = cos²t.'
- do: = [[cos²t · sin t|sin t · cos t]]
  because: 'Multiply fractions: top times top, bottom times bottom.'
- do: = [[cos t · cos t · sin t|sin t · cos t]] = cos t
  because: cos²t is cos t · cos t. The factors sin t and cos t each sit on the whole top and the whole bottom, so they cancel, and one cos t is left.
- do: The last line, cos t, is exactly the right side, so the proof is done.
  because: Every line equals the line before it by a fact you can name, so the first line equals the last.
a: (csc t − sin t)·tan t = ([[1|sin t]] − sin t)·[[sin t|cos t]] = [[1 − sin²t|sin t]]·[[sin t|cos t]] = [[cos²t|sin t]]·[[sin t|cos t]] = cos t, so the identity holds.
check: Test t = 30°, where csc 30° = 2, sin 30° = [[1|2]], tan 30° = [[√{3}|3]] and cos 30° = [[√{3}|2]]. The left side is (2 − [[1|2]]) · [[√{3}|3]] = [[3|2]] · [[√{3}|3]] = [[3√{3}|6]] = [[√{3}|2]], which matches cos 30°. One angle cannot prove an identity, but a wrong step would most likely have shown up here.
visual:
  kind: note
  params:
    lines:
    - (csc t − sin t)·tan t
    - = ([[1|sin t]] − sin t)·[[sin t|cos t]]   sine and cosine
    - = [[1 − sin²t|sin t]]·[[sin t|cos t]]   common bottom
    - = [[cos²t|sin t]]·[[sin t|cos t]]   Pythagorean
    - = cos t   cancel sin t and one cos t
  caption: Each line is the line above rewritten by one named fact, and the last line is the other side.
id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/example
```

## The trap

The most common mistake is treating the claim like an equation to solve by moving a term across its equals sign, as in turning sec²t − tan²t = 1 into sec²t = 1 + tan²t. That starts from the claim before it is proved, so it shows only where the claim leads, and it is a proof only if every step can be run backwards. Copy one side alone, write = and the next form of that same side, and keep going until it reads exactly as the other side.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Picture a chain of links. The first link is the side you start with, the last link is the other side, and each link in between is one line of your work, joined to the one before by an equals sign you can defend with a known identity or a fraction rule. If every link holds, the first equals the last.
  visual:
    kind: note
    params:
      lines:
      - left side   (copy it alone)
      - = next form   (name the identity)
      - = next form   (name the fraction rule)
      - = …
      - = right side   (stop here)
    caption: 'A proof is one column of equals signs: each line is the line above, rewritten by a fact you can name.'
- label: As a story
  text: 'You are asked to make a messy room match a photo in a catalog. You work inside the room only: fold, stack, put away. You never edit the photo to look like the room. When the room looks exactly like the photo, you are done. The messy side of an identity is the room, the other side is the photo, and each known identity is one tidying move.'
- label: Why it must be true
  text: 'Equals passes along a chain: if A = B and B = C, then A = C. Each line of a proof equals the line before it because of a fact already known, so the first line equals the last. Moving a term across the equals sign of the claim starts from the claim itself, which is not known yet. Such an argument shows only where the claim leads, and it proves the claim only if every step can be run backwards.'
- label: With numbers
  text: 'Prove that [[1|2]] + [[1|6]] = [[2|3]] the same way. Work on the left side only: [[1|2]] + [[1|6]] = [[3|6]] + [[1|6]] = [[4|6]] = [[2|3]]. Each step is a fraction fact, and the last line is the right side, so the claim is proved. A trig proof has the same shape; only the facts change.'
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 1
        - 2
      - - 1
        - 6
      - - 4
        - 6
      - - 2
        - 3
    caption: 'The bars for [[4|6]] and [[2|3]] are the same length: the left side was rewritten until it matched the right side.'
- label: Rule of thumb
  text: 'Rewrite, combine, swap, factor, cancel. Say the five verbs in that order as you work: rewrite in sine and cosine, combine fractions, swap with a Pythagorean identity, factor, cancel. If none of them helps and a bottom reads 1 + sin t, 1 − cos t or a pair like them, multiply the top and the bottom by the conjugate, which keeps the value wherever the conjugate is not 0.'
```

## Ways to say and write it

```quarry-forms
words: 'Prove it on one side: start with the messier side and turn it into the other side, one known step at a time.'
sentence: 'One way to prove an identity, and the way used in this course: rewrite one side, usually the more complicated one, with facts already known, until it reads exactly as the other side; nothing is moved across the equals sign of the claim.'
math:
- left side = form 1 = form 2 = … = right side
- If A = B, B = C and C = D, then A = D.
- tan t · csc t = [[sin t|cos t]] · [[1|sin t]] = [[1|cos t]] = sec t
analogy: Trading a handful of coins, fair trade by fair trade, until it becomes the one dollar bill that was claimed.
visual:
  kind: compose
  params:
    x: cos t · tan t
    inner: swap tan t for sin t ÷ cos t
    mid: cos t · sin t ÷ cos t
    outer: cancel the factor cos t
    out: sin t
  caption: 'Each machine is one known move: the side you start with goes in, and the other side must come out.'
```

## Strategy

```quarry-strategy
title: Proving an identity on one side
steps:
- Choose the more complicated side and copy it alone; the other side is the target.
- 'Clear negative angles: cosine is an even function, so cos(−t) = cos t; sine and tangent are odd functions, so sin(−t) = −sin t and tan(−t) = −tan t.'
- Rewrite tan t, cot t, sec t and csc t in sine and cosine.
- Combine fractions over a common denominator, or split one fraction into two when the target is a sum.
- Swap with a Pythagorean identity wherever a 1 stands beside a square.
- Factor (a common factor, or a difference of squares), then cancel any factor of the whole top and the whole bottom.
- If a bottom is 1 plus or minus sin t or cos t, or sec t or csc t plus or minus 1, multiply the top and the bottom by its conjugate.
- Compare with the target after every line, and stop when they match exactly.
flow:
- ask: Is one side clearly more complicated (more functions, fractions, terms or powers)?
  "yes": Work on that side and leave the other side alone.
  "no": Pick either side; if you get stuck, start over from the other one.
- ask: Is there a negative angle, such as sin(−t)?
  "yes": Use cos(−t) = cos t, sin(−t) = −sin t and tan(−t) = −tan t.
  "no": Go on.
- ask: Does the side contain tan, cot, sec or csc?
  "yes": Rewrite each one in sine and cosine.
  "no": Go on.
- ask: Are two or more fractions added or subtracted?
  "yes": Combine them over a common denominator.
  "no": Go on.
- ask: Is there a 1 beside a square (1 − sin²t, sec²t − 1, 1 + cot²t), or sin²t beside cos²t?
  "yes": Swap with a Pythagorean identity.
  "no": Go on.
- ask: Do all the terms share a factor, or is there a square minus a square?
  "yes": Factor, then cancel any factor of the whole top and the whole bottom.
  "no": Go on.
- ask: Is a bottom one of the pairs 1 + sin t, 1 − sin t, 1 + cos t, 1 − cos t, sec t + 1, sec t − 1, csc t + 1, csc t − 1?
  "yes": Multiply the top and the bottom by its conjugate.
  "no": Go on.
- ask: Does the line now read exactly as the other side?
  "yes": 'Stop: the identity is proved. Check it at 30° or 60°.'
  "no": Go back to the second question and run the list again on the new line.
```

## Going further

```quarry-parts
- title: 'Strategy 1: rewrite everything in sine and cosine'
  plain: 'A recipe that mixes cups, tablespoons and grams is hard to check until you convert everything to one unit. A side that mixes tangent, secant and cosecant is like that. Sine and cosine are the common unit: each of the other four functions is a fraction built from them. Once every piece is written in sine and cosine, you can see which factors match, which cancel and which fractions combine.'
  facts:
  - 'Swaps: tan t = [[sin t|cos t]], cot t = [[cos t|sin t]], sec t = [[1|cos t]], csc t = [[1|sin t]].'
  - 'When: the side mixes two or more of the six functions, or you do not know what else to do.'
  - 'Then: multiply or combine the fractions, and cancel factors that sit on the whole top and the whole bottom.'
  - 'Gotcha: the swap makes the line longer before it gets shorter. That is normal.'
  visual:
    kind: note
    params:
      lines:
      - tan t = [[sin t|cos t]]
      - cot t = [[cos t|sin t]]
      - sec t = [[1|cos t]]
      - csc t = [[1|sin t]]
    caption: Four swaps turn any side into sine and cosine; in each reciprocal pair, exactly one name starts with co.
  example:
    title: Proving tan t · csc t = sec t
    q: 'Prove that tan t · csc t = sec t. In plain words: rewrite the left side until it reads sec t.'
    steps:
    - do: Work on the left side, tan t · csc t.
      because: It has two functions; the right side has one.
    - do: tan t · csc t = [[sin t|cos t]] · [[1|sin t]]
      because: Quotient identity tan t = [[sin t|cos t]] and reciprocal identity csc t = [[1|sin t]].
    - do: = [[sin t|cos t · sin t]]
      because: 'Multiply fractions: top times top (sin t · 1 = sin t), bottom times bottom (cos t · sin t).'
    - do: = [[1|cos t]]
      because: sin t is a factor of the whole top and the whole bottom, so it cancels and leaves 1 on top.
    - do: = sec t
      because: 'Reciprocal identity read backward: [[1|cos t]] = sec t. This is the right side.'
    a: tan t·csc t = [[sin t|cos t]]·[[1|sin t]] = [[1|cos t]] = sec t, so the identity holds.
    check: 'At t = 60°: tan 60° = √{3} and csc 60° = [[2|√{3}]], so the left side is √{3} · [[2|√{3}]] = 2. The right side is sec 60° = 1 ÷ [[1|2]] = 2. They match.'
    id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/parts/strategy-1-rewrite-everything-in-sine-and-cosine/example
  counter:
  - wrong: sec t = [[1|sin t]]
    why: Secant pairs with cosine, not sine. At t = 60°, sec 60° = 2, but [[1|sin 60°]] = [[2|√{3}]] ≈ 1.15.
    right: sec t = [[1|cos t]] and csc t = [[1|sin t]].
  tips:
  - 'Memory device: each reciprocal pair has exactly one co. Cosine goes with secant, sine goes with cosecant, tangent goes with cotangent.'
  - When you are stuck anywhere in a proof, this strategy is the safe first move.
- title: 'Strategy 2: Pythagorean substitution'
  plain: A Pythagorean identity works like a currency exchange booth with a rate that never changes. 1 − sin²t is always worth exactly cos²t, so at any step you may hand over one and take the other. The signal is a 1 standing beside a square, or sin²t standing beside cos²t. Trade the pair for a single square, or trade a single square for the pair when the target needs it.
  facts:
  - 'Base: sin²t + cos²t = 1, so 1 − sin²t = cos²t and 1 − cos²t = sin²t.'
  - 'Tangent form: 1 + tan²t = sec²t, so sec²t − 1 = tan²t.'
  - 'Cotangent form: 1 + cot²t = csc²t, so csc²t − 1 = cot²t.'
  - 'Signal: a 1 beside a squared function, or sin²t beside cos²t.'
  - 'Allowed: these rearrangements are fine, because the Pythagorean identities are already proved, so every form of them is a known fact.'
  visual:
    kind: unit_circle
    params:
      deg: 30
      coords: true
    caption: 'The legs cos t and sin t and the radius 1 make a right triangle (the picture names the angle θ), so cos²t + sin²t = 1: the fact behind every Pythagorean swap.'
  example:
    title: Proving (sec²t − 1)·cos²t = sin²t
    q: 'Prove that (sec²t − 1)·cos²t = sin²t. In plain words: rewrite the left side until it reads sin²t.'
    steps:
    - do: Work on the left side, (sec²t − 1)·cos²t.
      because: It has a 1 beside a square and a product; the right side is one square.
    - do: = tan²t · cos²t
      because: 'Pythagorean identity: 1 + tan²t = sec²t rearranged gives sec²t − 1 = tan²t.'
    - do: = [[sin²t|cos²t]] · cos²t
      because: 'Quotient identity squared: tan²t = ([[sin t|cos t]])² = [[sin t|cos t]] · [[sin t|cos t]] = [[sin²t|cos²t]].'
    - do: = sin²t
      because: cos²t sits on the whole bottom and multiplies the whole top, so it cancels. This is the right side.
    a: (sec²t − 1)·cos²t = tan²t·cos²t = [[sin²t|cos²t]]·cos²t = sin²t, so the identity holds.
    check: 'At t = 60°: sec 60° = 2, so sec²60° − 1 = 4 − 1 = 3, and cos²60° = ([[1|2]])² = [[1|4]]. The left side is 3 · [[1|4]] = [[3|4]]. The right side is sin²60° = ([[√{3}|2]])² = [[3|4]]. They match.'
    id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/parts/strategy-2-pythagorean-substitution/example
  counter:
  - wrong: sin²t + cos²t = 1, so sin t + cos t = 1.
    why: The identity is about squares. At t = 30°, sin t + cos t = [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]] ≈ 1.37, not 1.
    right: 'Only the squares add to 1: ([[1|2]])² + ([[√{3}|2]])² = [[1|4]] + [[3|4]] = 1.'
  tips:
  - Look for the 1. Wherever a 1 stands beside a squared function, a Pythagorean swap is nearby.
  - If the target has only sine, trade cos²t for 1 − sin²t; if it has only cosine, trade sin²t for 1 − cos²t.
- title: 'Strategy 3: factoring'
  plain: Factoring is packing. If every item on a table carries the same sticker, you can put the sticker on the box once and list what is inside. In sin t·cos²t + sin³t, both terms carry a factor sin t, so you write sin t once in front of parentheses. Inside the parentheses a Pythagorean pattern often appears, and the whole group turns into 1. A square minus a square packs the same way, into two parentheses.
  facts:
  - 'Common factor: a·b + a·c = a(b + c). Example: sin t·cos²t + sin t·sin²t = sin t(cos²t + sin²t).'
  - 'Difference of squares: a² − b² = (a − b)(a + b). Example: 1 − sin²t = (1 − sin t)(1 + sin t).'
  - 'Hidden factors: sin³t = sin t · sin²t, and sin^{4}t = (sin²t)².'
  - 'Then: look inside the parentheses for a Pythagorean pattern, and cancel any factor of the whole top and the whole bottom.'
  visual:
    kind: area
    params:
      rows:
      - sin t
      cols:
      - cos²t
      - sin²t
      cells:
      - - sin t·cos²t
        - sin³t
    caption: 'A multiplication grid: the one row, sin t, times the two columns, cos²t and sin²t, gives the two cells. The columns add to cos²t + sin²t = 1, so the cells add to sin t · 1. Where sin t is positive you can read it as a rectangle of height sin t and width 1.'
  example:
    title: Proving sin t·cos²t + sin³t = sin t
    q: 'Prove that sin t·cos²t + sin³t = sin t. In plain words: rewrite the left side until it reads sin t.'
    steps:
    - do: Work on the left side, sin t·cos²t + sin³t.
      because: It has two terms and higher powers; the right side is one function.
    - do: = sin t·cos²t + sin t·sin²t
      because: sin³t means sin t · sin t · sin t, which is sin t · sin²t. Writing it this way shows the common factor.
    - do: = sin t(cos²t + sin²t)
      because: 'Both terms carry the factor sin t, so pull it out: a·b + a·c = a(b + c).'
    - do: = sin t · 1
      because: 'Pythagorean identity: cos²t + sin²t = 1.'
    - do: = sin t
      because: Multiplying by 1 changes nothing. This is the right side.
    a: sin t·cos²t + sin³t = sin t(cos²t + sin²t) = sin t·1 = sin t, so the identity holds.
    check: 'At t = 30°: sin 30° = [[1|2]] and cos²30° = [[3|4]], so the left side is [[1|2]] · [[3|4]] + ([[1|2]])³ = [[3|8]] + [[1|8]] = [[4|8]] = [[1|2]], which is sin 30°.'
    id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/parts/strategy-3-factoring/example
  counter:
  - wrong: sin t·cos²t + sin³t = sin t(cos²t + sin³t)
    why: 'Pulling sin t out of sin³t leaves sin²t, not sin³t. Multiply back to see it: sin t · sin³t is sin^{4}t, not the sin³t you started with.'
    right: 'sin t(cos²t + sin²t): multiply it back out and you get sin t·cos²t + sin³t again.'
  - wrong: cos^{4}t − sin^{4}t = (cos t − sin t)^{4}
    why: A power does not split over a minus sign. At t = 90°, the left side is 0 − 1 = −1, but (0 − 1)^{4} = 1.
    right: 'Treat it as a square minus a square: cos^{4}t − sin^{4}t = (cos²t − sin²t)(cos²t + sin²t).'
  tips:
  - Check a factoring by multiplying it back out; you must get the line you started with.
  - A fourth power is the square of a square, so cos^{4}t − sin^{4}t is a difference of squares in disguise.
- title: 'Strategy 4: multiplying by a conjugate'
  plain: Two expressions with the same two terms and the opposite sign between them, such as 1 + cos t and 1 − cos t, are called a conjugate pair. Think of a key and its lock. Apart, each one is awkward. Multiplied together, the middle pieces cancel and leave a square minus a square, 1 − cos²t, which the Pythagorean identity turns into one tidy term, sin²t. So when a bottom reads 1 + cos t, multiply the top and the bottom by its conjugate, 1 − cos t. Doing the same to the top and the bottom multiplies by 1, so the value does not change.
  facts:
  - 'Say it: the conjugate of 1 plus cos t is 1 minus cos t.'
  - 'Write it: the conjugate of a two-term expression is the same two terms with the sign between them flipped.'
  - 'Math: a + b and a − b are conjugates, and (a + b)(a − b) = a² − b².'
  - 'Like: a key and its lock; apart each is awkward, together they open into one tidy term.'
  - 'Useful pairs: (1 + cos t)(1 − cos t) = sin²t, (1 + sin t)(1 − sin t) = cos²t, (sec t + 1)(sec t − 1) = tan²t, (csc t + 1)(csc t − 1) = cot²t.'
  - 'Why it is allowed: multiplying the top and the bottom by the conjugate is multiplying by 1, at every angle where the conjugate is not 0.'
  visual:
    kind: area
    params:
      rows:
      - "1"
      - + cos t
      cols:
      - "1"
      - − cos t
      cells:
      - - "1"
        - − cos t
      - - + cos t
        - − cos²t
    caption: The two middle pieces, − cos t and + cos t, cancel, so (1 + cos t)(1 − cos t) = 1 − cos²t, which is sin²t.
  example:
    title: Clearing the bottom 1 + cos t
    q: 'Prove that [[1|1 + cos t]] = (1 − cos t)·csc²t. In plain words: rewrite the left side until it reads (1 − cos t)·csc²t.'
    steps:
    - do: Work on the left side, [[1|1 + cos t]].
      because: 'Its bottom, 1 + cos t, is a two-term sum: the signal for a conjugate. Starting from the right side also works; the check does that.'
    - do: = [[1|1 + cos t]] · [[1 − cos t|1 − cos t]]
      because: "1 − cos t is the conjugate of 1 + cos t. [[1 − cos t|1 − cos t]] is 1 wherever 1 − cos t is not 0, so the value does not change."
    - do: = [[1 − cos t|(1 + cos t)(1 − cos t)]]
      because: 'Multiply fractions: top times top, bottom times bottom.'
    - do: = [[1 − cos t|1 − cos²t]]
      because: 'Difference of squares: (1 + cos t)(1 − cos t) = 1² − cos²t = 1 − cos²t.'
    - do: = [[1 − cos t|sin²t]]
      because: 'Pythagorean identity: 1 − cos²t = sin²t.'
    - do: = (1 − cos t) · [[1|sin²t]] = (1 − cos t)·csc²t
      because: A fraction is its top times 1 over its bottom, and [[1|sin²t]] = ([[1|sin t]])² = csc²t by the reciprocal identity. This is the right side.
    a: '[[1|1 + cos t]] = [[1 − cos t|(1 + cos t)(1 − cos t)]] = [[1 − cos t|1 − cos²t]] = [[1 − cos t|sin²t]] = (1 − cos t)·csc²t, so the identity holds.'
    check: 'Second route, from the right side: (1 − cos t)·csc²t = [[1 − cos t|sin²t]] = [[1 − cos t|1 − cos²t]] = [[1 − cos t|(1 − cos t)(1 + cos t)]] = [[1|1 + cos t]], after the factor 1 − cos t cancels. With numbers at t = 60°: the left side is 1 ÷ (1 + [[1|2]]) = [[2|3]], and the right side is (1 − [[1|2]]) · ([[2|√{3}]])² = [[1|2]] · [[4|3]] = [[2|3]].'
    id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/parts/strategy-4-multiplying-by-a-conjugate/example
  counter:
  - wrong: Multiply only the bottom by the conjugate, so [[1|1 + cos t]] becomes [[1|1 − cos²t]].
    why: Changing only the bottom changes the value. At t = 60°, [[1|1 + cos 60°]] = [[2|3]], but [[1|1 − cos²60°]] = 1 ÷ [[3|4]] = [[4|3]].
    right: 'Multiply the top and the bottom: [[1 − cos t|1 − cos²t]]. At t = 60° this is [[1|2]] ÷ [[3|4]] = [[2|3]], the same value as before.'
  tips:
  - Put the conjugate on the bottom that has two terms; that is the bottom you want to turn into one term.
  - 'To write a conjugate, copy both terms and flip only the sign between them: the conjugate of sec t − 1 is sec t + 1.'
  - At t = 0°, 1 − cos t = 0, so multiplying by [[1 − cos t|1 − cos t]] does not work there. The right side contains csc 0°, which is undefined, so the identity makes no claim at 0° anyway.
  remind:
  - skill: Difference of squares
    text: 'a² − b² = (a − b)(a + b): 36 − 4 = (6 − 2)(6 + 2) = 4 · 8 = 32.'
```

## Common mistakes

```quarry-counter
- wrong: To prove sec²t − tan²t = 1, move tan²t across the equals sign to get sec²t = 1 + tan²t, then say this is a known identity, so the claim is proved.
  why: The argument starts from the claim and ends at a known fact, so it shows only where the claim leads. That proves the claim only if every step can be run backwards, and the argument never checks. This move can be run backwards, but the same habit with squaring carries the false claim sin t = √{1 − cos²t} to the true line sin²t = 1 − cos²t. Working on one side never starts from the claim, so nothing has to be run backwards.
  right: 'Work on the left side alone: sec²t − tan²t = (1 + tan²t) − tan²t = 1. The known Pythagorean identity 1 + tan²t = sec²t is used as a swap inside the one side.'
- wrong: Checking cos t = 1 − sin²t at t = 0° (1 = 1) and at t = 90° (0 = 0), then calling it an identity.
  why: Agreeing at a few angles proves nothing. At t = 30°, the left side is [[√{3}|2]] ≈ 0.87 and the right side is 1 − [[1|4]] = [[3|4]] = 0.75, so the claim is false.
  right: The identity is cos²t = 1 − sin²t. A claimed identity is proved by an argument that covers every angle, such as a chain of known steps on one side; test angles can only catch slips or show a claim false.
- wrong: '[[sin t + cos t|sin t]] = 1 + cos t, by crossing out sin t.'
  why: sin t is added on the top, not multiplied, so it is not a factor of the whole top. At t = 30°, the left side is ([[1|2]] + [[√{3}|2]]) ÷ [[1|2]] = 1 + √{3} ≈ 2.73, but 1 + cos 30° ≈ 1.87.
  right: 'Split the fraction first: [[sin t|sin t]] + [[cos t|sin t]] = 1 + cot t, which at 30° is 1 + √{3}.'
- wrong: Refusing to use 1 − sin²t = cos²t because writing it moves sin²t across an equals sign.
  why: The caution is about the claim you are proving, which is not known yet. sin²t + cos²t = 1 is already proved from the unit circle, so every rearrangement of it is a known fact.
  right: Use 1 − sin²t = cos²t freely as a swap; leave the equals sign of your own claim alone.
- wrong: Starting from cos t and trying to build (csc t − sin t)·tan t.
  why: It is legal, but cos t gives no hint of what to add or multiply; you would have to know the answer before you begin.
  right: 'Start on the side with more pieces. Its pieces tell you what to do: rewrite, combine, swap, cancel.'
```

## Tips

- Memory device: **mess to match**. Start with the mess, change only the mess, and stop when it matches the other side.
- Pick the side with more: more functions, more fractions, more terms or higher powers.
- Write each step on its own line beginning with =, and name the identity beside it. If you cannot name the reason for a step, the step is suspect.
- Keep the target in view. If it has only sine, trade cos²t for 1 − sin²t; if it has sec t, aim for [[1|cos t]].
- You are done only when the line reads exactly as the other side: [[1|cos t]] is not yet sec t until you write that last step.
- Check at 30° or 60°, not at 45°: at 45° sine and cosine are equal, so a mix-up between them goes unnoticed. Avoid 0° and 90° too, where some functions are 0 or undefined.
- Stuck? Rewrite everything in sine and cosine. Still stuck? Start over from the other side; a proof may start from either side, as long as you change only that side.

## Reminders

```quarry-remind
- skill: Reciprocal and quotient identities
  text: 'csc t = [[1|sin t]], sec t = [[1|cos t]], cot t = [[cos t|sin t]], tan t = [[sin t|cos t]]. Example: csc 30° = 1 ÷ [[1|2]] = 2.'
- skill: Pythagorean identities
  text: 'sin²t + cos²t = 1, 1 + tan²t = sec²t and 1 + cot²t = csc²t. Example: at 30°, [[1|4]] + [[3|4]] = 1.'
- skill: Even and odd
  text: 'Cosine is an even function and sine is an odd function: cos(−t) = cos t, sin(−t) = −sin t, tan(−t) = −tan t. Example: sin(−30°) = −[[1|2]].'
- skill: What sin²t means
  text: 'sin²t means (sin t)²: find the sine, then square it. Example: sin²30° = ([[1|2]])² = [[1|4]].'
- skill: Adding fractions
  text: 'Give both fractions the same bottom, then add the tops: [[1|2]] + [[1|3]] = [[3|6]] + [[2|6]] = [[5|6]].'
- skill: Multiplying fractions
  text: 'Top times top, bottom times bottom: [[2|3]] · [[3|4]] = [[6|12]] = [[1|2]].'
- skill: Dividing by a fraction
  text: 'Multiply by its flip: 5 ÷ [[1|3]] = 5 · 3 = 15, and in the same way sin t ÷ [[1|sin t]] = sin²t.'
- skill: Squaring a fraction
  text: 'Square the top and the bottom: ([[2|3]])² = [[4|9]]. So sec²t = [[1|cos²t]] and tan²t = [[sin²t|cos²t]].'
- skill: Canceling
  text: 'Cancel only a factor of the whole top and the whole bottom: [[4 · 7|4 · 9]] = [[7|9]], but [[4 + 7|4]] = [[11|4]], not 7.'
- skill: Difference of squares and common factor
  text: a² − b² = (a − b)(a + b), as in 25 − 9 = 2 · 8 = 16; and a·b + a·c = a(b + c), as in 3·5 + 3·2 = 3 · 7 = 21.
- skill: A negative squared
  text: '(−a)² = a², because a negative times a negative is positive: (−3)² = 9.'
- skill: Exact values at 30° and 60°
  text: 'sin 30° = [[1|2]], cos 30° = [[√{3}|2]], tan 30° = [[√{3}|3]]; sin 60° = [[√{3}|2]], cos 60° = [[1|2]], tan 60° = √{3}. Flip them for csc, sec and cot: csc 30° = 2, sec 60° = 2.'
- skill: One test angle
  text: Both sides agreeing at one angle does not prove an identity; disagreeing at one angle proves it false.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one swap, one cancel'
  q: 'Prove that cos t · tan t = sin t. In plain words: rewrite the left side until it reads sin t.'
  steps:
  - do: Work on the left side, cos t · tan t.
    because: It has two functions; the right side has one.
  - do: = cos t · [[sin t|cos t]]
    because: 'Quotient identity: tan t = [[sin t|cos t]].'
  - do: = [[cos t · sin t|cos t]]
    because: Multiplying a fraction by cos t multiplies its top by cos t.
  - do: = sin t
    because: cos t is a factor of the whole top and the whole bottom, so it cancels. This is the right side.
  a: cos t·tan t = cos t·[[sin t|cos t]] = sin t, so the identity holds.
  check: 'At t = 30°: cos 30° · tan 30° = [[√{3}|2]] · [[√{3}|3]] = [[3|6]] = [[1|2]], and sin 30° = [[1|2]].'
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-1-almost-trivial-one-swap-one-cancel
- title: 'Rung 2: one Pythagorean swap'
  q: 'Prove that (1 − cos²t)·csc t = sin t. In plain words: rewrite the left side until it reads sin t.'
  steps:
  - do: Work on the left side, (1 − cos²t)·csc t.
    because: It has a 1 beside a square and a second function; the right side is one function.
  - do: = sin²t · csc t
    because: 'Pythagorean identity: 1 − cos²t = sin²t.'
  - do: = sin²t · [[1|sin t]] = [[sin²t|sin t]]
    because: Reciprocal identity csc t = [[1|sin t]], then multiply the top by sin²t.
  - do: = [[sin t · sin t|sin t]] = sin t
    because: sin²t is sin t · sin t; one sin t cancels with the bottom. This is the right side.
  a: (1 − cos²t)·csc t = sin²t·[[1|sin t]] = sin t, so the identity holds.
  check: 'At t = 30°: 1 − cos²30° = 1 − [[3|4]] = [[1|4]] and csc 30° = 2, so the left side is [[1|4]] · 2 = [[1|2]], which is sin 30°.'
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-2-one-pythagorean-swap
- title: 'Rung 3: dividing by a reciprocal'
  q: 'Prove that [[sin t|csc t]] + [[cos t|sec t]] = 1. In plain words: rewrite the left side until it reads 1.'
  steps:
  - do: Work on the left side, [[sin t|csc t]] + [[cos t|sec t]].
    because: It has two fractions and four functions; the right side is the number 1.
  - do: = sin t ÷ [[1|sin t]] + cos t ÷ [[1|cos t]]
    because: A fraction bar means divide, and the reciprocal identities give csc t = [[1|sin t]] and sec t = [[1|cos t]].
  - do: = sin t · sin t + cos t · cos t
    because: 'Dividing by a fraction is multiplying by its flip: the flip of [[1|sin t]] is sin t, and the flip of [[1|cos t]] is cos t.'
  - do: = sin²t + cos²t
    because: sin t · sin t is written sin²t, and cos t · cos t is written cos²t.
  - do: = 1
    because: 'Pythagorean identity: sin²t + cos²t = 1. This is the right side.'
  a: '[[sin t|csc t]] + [[cos t|sec t]] = sin²t + cos²t = 1, so the identity holds.'
  check: 'At t = 30°: [[sin 30°|csc 30°]] = [[1|2]] ÷ 2 = [[1|4]], and [[cos 30°|sec 30°]] = [[√{3}|2]] ÷ [[2|√{3}]] = [[√{3}|2]] · [[√{3}|2]] = [[3|4]]. The sum is [[1|4]] + [[3|4]] = 1.'
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-3-dividing-by-a-reciprocal
- title: 'Rung 4: two fractions over a common denominator'
  q: 'Prove that [[1|1 − sin t]] + [[1|1 + sin t]] = 2sec²t. In plain words: rewrite the left side until it reads 2sec²t.'
  steps:
  - do: Work on the left side, [[1|1 − sin t]] + [[1|1 + sin t]].
    because: It has two fractions to combine; the right side is one term.
  - do: = [[1 + sin t|(1 − sin t)(1 + sin t)]] + [[1 − sin t|(1 − sin t)(1 + sin t)]]
    because: 'Common denominator: multiply the top and the bottom of each fraction by the other fraction''s bottom, which is multiplying by 1.'
  - do: = [[(1 + sin t) + (1 − sin t)|(1 − sin t)(1 + sin t)]]
    because: Same bottom, so add the tops.
  - do: = [[2|1 − sin²t]]
    because: 'Top: sin t − sin t = 0 and 1 + 1 = 2 (gotcha: the sines cancel, so the top is not 2 + 2sin t). Bottom: difference of squares, (1 − sin t)(1 + sin t) = 1 − sin²t.'
  - do: = [[2|cos²t]]
    because: 'Pythagorean identity: 1 − sin²t = cos²t.'
  - do: = 2 · [[1|cos²t]] = 2sec²t
    because: sec t = [[1|cos t]], so sec²t = ([[1|cos t]])² = [[1|cos²t]]. This is the right side.
  a: '[[1|1 − sin t]] + [[1|1 + sin t]] = [[2|1 − sin²t]] = [[2|cos²t]] = 2sec²t, so the identity holds.'
  check: 'At t = 30°: [[1|1 − sin 30°]] = 1 ÷ [[1|2]] = 2 and [[1|1 + sin 30°]] = 1 ÷ [[3|2]] = [[2|3]], so the left side is 2 + [[2|3]] = [[8|3]]. The right side is 2 · sec²30° = 2 · ([[2|√{3}]])² = 2 · [[4|3]] = [[8|3]].'
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-4-two-fractions-over-a-common-denominator
- title: 'Rung 5: negative angles first'
  q: 'Prove that (1 + tan²(−t))·cos(−t) = sec t. In plain words: rewrite the left side until it reads sec t.'
  steps:
  - do: Work on the left side, (1 + tan²(−t))·cos(−t).
    because: It has negative angles, a square and a product; the right side is one function.
  - do: = (1 + (−tan t)²)·cos t
    because: Tangent is an odd function, so tan(−t) = −tan t; cosine is an even function, so cos(−t) = cos t.
  - do: = (1 + tan²t)·cos t
    because: 'A negative squared is positive: (−tan t)² = tan²t. Gotcha: it is not −tan²t.'
  - do: = sec²t · cos t
    because: 'Pythagorean identity: 1 + tan²t = sec²t.'
  - do: = [[1|cos²t]] · cos t = [[cos t|cos²t]] = [[1|cos t]]
    because: 'Reciprocal identity squared: sec²t = [[1|cos²t]]. Then one factor cos t cancels from the top and the bottom.'
  - do: = sec t
    because: 'Reciprocal identity read backward: [[1|cos t]] = sec t. This is the right side.'
  a: (1 + tan²(−t))·cos(−t) = (1 + tan²t)·cos t = sec²t·cos t = sec t, so the identity holds.
  check: 'At t = 60°: tan(−60°) = −√{3}, so tan²(−60°) = 3 and 1 + 3 = 4; cos(−60°) = [[1|2]]. The left side is 4 · [[1|2]] = 2, and sec 60° = 2.'
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-5-negative-angles-first
- title: 'Rung 6: a difference of squares in disguise'
  q: 'Prove that cos^{4}t − sin^{4}t = 1 − 2sin²t. In plain words: rewrite the left side until it reads 1 − 2sin²t.'
  steps:
  - do: Work on the left side, cos^{4}t − sin^{4}t.
    because: Fourth powers are more complicated than the right side's single square.
  - do: = (cos²t)² − (sin²t)²
    because: 'A fourth power is the square of a square: cos^{4}t = cos²t · cos²t = (cos²t)², and the same for sine.'
  - do: = (cos²t − sin²t)(cos²t + sin²t)
    because: Difference of squares a² − b² = (a − b)(a + b), with a = cos²t and b = sin²t.
  - do: = (cos²t − sin²t) · 1 = cos²t − sin²t
    because: 'Pythagorean identity: cos²t + sin²t = 1.'
  - do: = (1 − sin²t) − sin²t
    because: The target has only sine, so trade cos²t for 1 − sin²t (Pythagorean identity).
  - do: = 1 − 2sin²t
    because: 'One sin²t taken away, then another: − sin²t − sin²t = −2sin²t. This is the right side.'
  a: cos^{4}t − sin^{4}t = (cos²t − sin²t)(cos²t + sin²t) = cos²t − sin²t = 1 − 2sin²t, so the identity holds.
  check: 'At t = 60°: cos^{4}60° = ([[1|2]])^{4} = [[1|16]] and sin^{4}60° = (sin²60°)² = ([[3|4]])² = [[9|16]], so the left side is [[1|16]] − [[9|16]] = −[[8|16]] = −[[1|2]]. The right side is 1 − 2 · [[3|4]] = 1 − [[3|2]] = −[[1|2]].'
  visual:
    kind: area
    params:
      rows:
      - cos²t
      - − sin²t
      cols:
      - cos²t
      - + sin²t
      cells:
      - - cos^{4}t
        - + cos²t·sin²t
      - - − sin²t·cos²t
        - − sin^{4}t
    caption: The two middle pieces cancel, which is why (cos²t − sin²t)(cos²t + sin²t) is cos^{4}t − sin^{4}t.
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-6-a-difference-of-squares-in-disguise
- title: 'Rung 7 (genuinely hard): a conjugate, then a square'
  q: 'Prove that [[1 + sin t|1 − sin t]] = (sec t + tan t)². In plain words: rewrite the left side until it reads (sec t + tan t)².'
  steps:
  - do: Work on the left side, [[1 + sin t|1 − sin t]].
    because: Its bottom, 1 − sin t, is one of the conjugate pairs. The right side would also work as a start; the check does it.
  - do: = [[1 + sin t|1 − sin t]] · [[1 + sin t|1 + sin t]]
    because: Multiply the top and the bottom by the conjugate 1 + sin t; that is multiplying by 1 wherever 1 + sin t is not 0.
  - do: = [[(1 + sin t)²|1 − sin²t]]
    because: 'Top: (1 + sin t)(1 + sin t) = (1 + sin t)². Bottom: difference of squares, (1 − sin t)(1 + sin t) = 1 − sin²t.'
  - do: = [[(1 + sin t)²|cos²t]]
    because: 'Pythagorean identity: 1 − sin²t = cos²t.'
  - do: = ([[1 + sin t|cos t]])²
    because: 'A square over a square is the square of the fraction: ([[a|b]])² = [[a|b]] · [[a|b]] = [[a²|b²]], read from right to left.'
  - do: = ([[1|cos t]] + [[sin t|cos t]])²
    because: 'Split the fraction: a sum on top over one bottom is two fractions with that bottom (adding fractions, read backward).'
  - do: = (sec t + tan t)²
    because: Reciprocal identity [[1|cos t]] = sec t and quotient identity [[sin t|cos t]] = tan t. This is the right side.
  a: '[[1 + sin t|1 − sin t]] = [[(1 + sin t)²|1 − sin²t]] = [[(1 + sin t)²|cos²t]] = ([[1 + sin t|cos t]])² = (sec t + tan t)², so the identity holds.'
  check: 'Second route, from the right side: (sec t + tan t)² = ([[1 + sin t|cos t]])² = [[(1 + sin t)²|cos²t]] = [[(1 + sin t)²|1 − sin²t]] = [[(1 + sin t)²|(1 − sin t)(1 + sin t)]] = [[1 + sin t|1 − sin t]], after one factor 1 + sin t cancels. With numbers at t = 30°: the left side is [[3|2]] ÷ [[1|2]] = 3, and sec 30° + tan 30° = [[2√{3}|3]] + [[√{3}|3]] = √{3}, whose square is 3.'
  id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/ladder/rung-7-genuinely-hard-a-conjugate-then-a-square
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/flash/to-prove-tan-t-cos
  q: To prove tan t · cos t = sin t, which side do you start on, and why?
  a: |-
    The left side, tan t · cos t: it has two functions, and the right side has one.
    Its pieces point to the next step: write tan t as [[sin t|cos t]], then cancel cos t to reach sin t, the target.
- id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/flash/when-you-prove-an-identity-why
  q: The proofs in this lesson never move a term across the equals sign of the claim. Why?
  a: |-
    Moving it starts from the claim, which is not known yet. That shows only where the claim leads, and it counts as a proof only if every step can be run backwards, which then has to be checked.
    Copying one side alone and rewriting it until it reads exactly as the other side needs no such check.
- id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/flash/when-do-you-stop-rewriting-and
  q: When do you stop rewriting, and why does that finish the proof?
  a: |-
    Stop when the line reads exactly as the other side.
    Every step used a fact you already know, so the value never changed, like trading five nickels for a quarter. If A = B and B = C, then A = C, so the side you began with equals the other side.
- id: trigonometry/trigonometric-identities/proving-an-identity-by-working-on-one-side/flash/you-plug-a-test-angle-into
  q: You plug a test angle into both sides of a claim and get the same number. Does that prove the identity?
  a: |-
    No. One angle is not every angle: sin t = cos t holds at 45° but fails at 0°, where sin 0° = 0 and cos 0° = 1.
    The test angle catches slips; a proof needs an argument that covers every angle, such as a chain of known steps on one side.
```
