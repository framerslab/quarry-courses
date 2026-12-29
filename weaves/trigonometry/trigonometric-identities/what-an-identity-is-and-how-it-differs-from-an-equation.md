---
id: "8f31598e-fafa-5cc2-98cb-ab65ca2bc846"
slug: what-an-identity-is-and-how-it-differs-from-an-equation
title: What an identity is and how it differs from an equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# What an identity is and how it differs from an equation

## In plain words

An equation is a question: for which angles do the two sides come out equal? Usually only some angles work. An identity is a different kind of claim. It says two calculations give the same number for every angle you put in, as long as both make sense at that angle. Think of clocks. A clock stopped at 3:00 matches the real time twice a day. That is like an equation. Two working clocks set to the same time match at every moment. That is like an identity. Now notice what one glance can tell you. If you glance once and the clocks disagree, they are not always the same. If you glance once and they agree, you may have caught the stopped clock at its lucky moment.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  A: 1.4142135623730951
  w: 1
  phi: -0.7853981633974483
  B: 0
  xr:
  - 0
  - 6.283185307179586
  yr:
  - -1.6
  - 1.6
  hlines:
  - 1
  points:
  - - 0
    - 1
    - "0°"
  - - 0.5235987755982988
    - 1.3660254037844386
    - "30°"
  - - 1.5707963267948966
    - 1
    - "90°"
caption: The curve y = sin t + cos t and the flat line y = 1 meet at 0° and at 90° (t = 0 and t = [[π|2]]) but are apart at 30°, where the curve is near 1.366, so sin t + cos t = 1 is an equation, not an identity.
```

![The graph of y = 1.4142 sin(x + π/4) for x from 0 to 2π.](./assets/diagrams/what-an-identity-is-and-how-it-differs-from-an-equation-picture-1.svg)

## Why it works

An identity is a promise about every angle. A promise about every case is broken by one case that fails: if a single angle makes the two sides different numbers, the claim is false. A case that works shows only that the promise held there. There are infinitely many angles, so you can never test them all one at a time. To show a claim is an identity you need a reason that covers every angle at once, such as an algebra rule that holds for all numbers. An angle where a side would divide by zero is left out: there is no number there to compare.

## The rule

An identity is an equation whose two sides are equal at every angle t where both sides are defined. One angle where both sides are defined and come out different, called a counterexample, proves a claim is not an identity; no number of angles where the sides agree proves that it is.

## How to do it

1. Say in plain words what the claim promises: the left side equals the right side at every angle where both are defined.
2. Find the angles to leave out: any angle where a side has no value. In this unit that happens where the bottom of a fraction is 0, or where a square root would hold a negative number. Those angles count neither for nor against the claim. Every other angle is allowed.
3. Pick an allowed test angle whose sine and cosine you know exactly, preferably 30° or 60°, where neither is 0 and the two are different.
4. Work out the left side and the right side separately, with exact values.
5. If the two numbers differ, stop: the claim is not an identity, and your angle is a counterexample, an example that breaks the claim.
6. If they agree, you have no verdict yet. Test another angle, or find a reason that works for every allowed angle at once; only such a reason shows the claim is an identity.

## Table

```quarry-table
head:
- Claim
- At 0°
- At 90°
- At 30°
- Verdict
rows:
- - sin t + cos t = 1
  - "1 = 1"
  - "1 = 1"
  - '[[1 + √{3}|2]] ≠ 1'
  - Not an identity
- - sin t · cos t = 0
  - "0 = 0"
  - "0 = 0"
  - '[[√{3}|4]] ≠ 0'
  - Not an identity
- - sin² t − cos² t = (sin t − cos t)(sin t + cos t)
  - −1 = −1
  - "1 = 1"
  - −[[1|2]] = −[[1|2]]
  - 'Identity: the difference of squares rule works for all numbers'
- - '[[cos t|cos t]] = 1'
  - "1 = 1"
  - '[[0|0]]: undefined, left out'
  - "1 = 1"
  - Identity where cos t ≠ 0
```

## Worked example

```quarry-example
title: Is sin t + cos t = 1 an identity?
q: Decide whether sin t + cos t = 1 is an identity. If it is not, give an angle that shows it.
steps:
- do: 'Say what the question asks: does the sine of an angle plus its cosine come to 1 at every angle, or only at some angles?'
  because: An identity has to hold at every angle where both sides are defined, so one angle where the sides differ settles the question.
- do: Look for angles to leave out. Neither side has a fraction, so no angle is left out.
  because: Here only a bottom equal to 0 could make a side undefined. Every angle lands on a point of the unit circle, so sin t and cos t always have values.
- do: 'Test t = 0°. Left side: sin 0° + cos 0° = 0 + 1 = 1. Right side: 1. They agree.'
  because: The point at 0° on the unit circle is (1, 0), so cos 0° = 1 and sin 0° = 0.
- do: 'Test t = 90°. Left side: sin 90° + cos 90° = 1 + 0 = 1. Right side: 1. They agree again.'
  because: 'The point at 90° is (0, 1), so cos 90° = 0 and sin 90° = 1. Two agreements still prove nothing: infinitely many angles are unchecked, and at both of these angles one of the two numbers being added was 0.'
- do: 'Test t = 30°, where neither sine nor cosine is 0. Left side: sin 30° + cos 30° = [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]].'
  because: sin 30° = [[1|2]] and cos 30° = [[√{3}|2]]. The two fractions have the same bottom, 2, so add the tops and keep the 2.
- do: 'Compare with the right side, 1. The fraction [[1 + √{3}|2]] equals 1 only if its top equals its bottom: 1 + √{3} = 2, that is, √{3} = 1. But √{3} is the number that times itself gives 3, and 1 · 1 = 1, so √{3} is not 1. The sides differ. In decimals, [[1 + √{3}|2]] ≈ 1.366, rounded.'
  because: A fraction equals 1 exactly when its top and bottom are the same number. Both sides are defined at 30° and give different numbers, so 30° is a counterexample.
- do: 'Conclude: sin t + cos t = 1 is not an identity. It is an equation that is true at some angles, such as 0° and 90°, and false at others, such as 30°.'
  because: One angle where both sides are defined and differ breaks a promise about every angle, however many angles agreed before it.
a: |-
  Not an identity.
  Counterexample: at t = 30°, the left side is [[1 + √{3}|2]] ≈ 1.366 and the right side is 1.
  It holds at some angles, such as 0° and 90°, so it is an equation, not an identity.
check: 'A second way, with a picture: at 45° the point on the unit circle has legs x = cos 45° and y = sin 45°, and the radius to it has length 1. Walking along both legs is a longer trip than walking straight along the radius, because a straight line is the shortest path, so sin 45° + cos 45° is more than 1. Exactly: [[√{2}|2]] + [[√{2}|2]] = [[2√{2}|2]] = √{2} ≈ 1.414 (rounded), not 1. A second angle breaks the claim too, so the verdict stands.'
visuals:
- kind: unit_circle
  params:
    deg: 30
  caption: 'At 30° the point is ([[√{3}|2]], [[1|2]]): its two legs add up to [[1 + √{3}|2]], which is more than the radius 1.'
- kind: unit_circle
  params:
    deg: 45
  caption: 'At 45° both legs are [[√{2}|2]]: going along both legs is longer than going straight along the radius of length 1.'
id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/example
```

## The trap

Testing one angle, seeing the two sides agree, and calling the claim an identity. Agreement proves nothing: sin t + cos t = 1 agrees at 0° and at 90° and is still false, since at 30° the left side is [[1 + √{3}|2]] ≈ 1.366, not 1. Use test angles only to disprove; to prove, give a reason that covers every allowed angle.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw each side as its own curve. For an identity the two curves lie exactly on top of each other: at every angle where both are defined they are at the same height. For an equation that is not an identity, the curves are apart at some angle where both are defined. They may still meet at other angles, and the angles where they meet are the ones that make the equation true. The curve y = sin t meets the flat line y = [[1|2]] only twice in one turn, at 30° and 150°, so sin t = [[1|2]] is an equation, not an identity.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      hlines:
      - 0.5
      points:
      - - 0.5235987755982988
        - 0.5
        - "30°"
      - - 2.6179938779914944
        - 0.5
        - "150°"
    caption: 'The curve y = sin t crosses the line y = [[1|2]] at only two angles in one turn, 30° and 150° (t = [[π|6]] and t = [[5π|6]]): an equation with a few answers, not an identity.'
- label: As a story
  text: 'A friend says a vending machine always gives the right change. You buy one snack and the change is right. Is your friend proved right? No: the next purchase could still go wrong. But if one purchase gives the wrong change, the claim that it **always** works is broken, however many purchases went fine before. A claimed trig identity is an **always** about every angle where both of its sides are defined. One angle where the sides differ breaks it. Each angle that works is like one purchase that went fine: good to see, but no guarantee.'
- label: With small numbers
  text: 'Look at x² = x. At x = 0: 0² = 0, and the right side is 0, so they agree. At x = 1: 1² = 1, and the right side is 1, so they agree again. At x = 2: 2² = 4, but the right side is 2, so they differ. Two yeses, then one no, and the no wins: x² = x is true at 0 and 1 but false at 2, so it is an equation, not an identity.'
  visual:
    kind: fntable
    params:
      in: x
      out: x²
      x:
      - 0
      - 1
      - 2
      "y":
      - 0
      - 1
      - 4
    caption: 'The claim x² = x says each output equals its input: under 0 and under 1 they match, but under 2 the output is 4, so the claim fails there.'
- label: Why it must be true
  text: 'The claim says: at every allowed angle (every angle where both sides have a value), the left side equals the right side. The opposite of **every angle works** is **at least one angle fails**. So a single failing angle is exactly what it takes to make the claim false. To make it true by testing, you would have to check every angle, and there are infinitely many: 1°, 1.5°, 1.25°, and endlessly more between any two. No list of tests can finish, so a proof has to be a reason that covers all angles at once, like an algebra rule that works for every number.'
- label: A rule of thumb
  text: One no is enough; a hundred yeses are not. Test angles are the tool for breaking a false claim. A reason that covers every angle is the tool for confirming a true one.
  visual:
    kind: note
    params:
      lines:
      - One no is enough.
      - A hundred yeses are not.
      - A test angle can break a claim.
      - Only a reason can confirm it.
    caption: 'The memory device for this lesson: test angles break claims, and reasons confirm them.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: this is an identity, so the two sides are equal at every angle where both make sense. When the three-bar sign ≡ is used, read A ≡ B as A is identically equal to B.'
sentence: An identity is an equation that is true at every angle where both of its sides are defined. An equation that is true at only some angles, also called a conditional equation, is not an identity.
math:
- Left side = right side at every t where both sides are defined
- 'A ≡ B: some writers use three bars in place of = to mean equal for every value'
- sin² t − cos² t = (sin t − cos t)(sin t + cos t), for every t
- '[[cos t|cos t]] = 1 for every t in {t | cos t ≠ 0}'
- 'Graph words: the graphs of the two sides lie exactly on top of each other'
analogy: Two working clocks set to the same time agree at every moment, like an identity. A stopped clock agrees with them only twice a day, like an equation that is true at only some angles.
visual:
  kind: graph
  params:
    fn: cos
    A: -1
    w: 2
    phi: 0
    B: 0
    xr:
    - 0
    - 6.283185307179586
    yr:
    - -1.5
    - 1.5
    compare:
      fn: cos
      A: -1
      w: 2
      phi: 0
      B: 0
  caption: 'The left side sin² t − cos² t (solid) and the right side (sin t − cos t)(sin t + cos t) (dashed) drawn together: the dashed curve hides exactly under the solid one, which is what an identity looks like.'
```

## Strategy

```quarry-strategy
title: Testing a claimed identity
steps:
- Write the left side and the right side apart, so you work on each on its own.
- 'List the angles to leave out: those that make some bottom 0.'
- Choose an allowed test angle with exact values; 30° and 60° are the safest.
- Work out each side exactly and compare the two numbers.
- 'Different numbers: the claim is not an identity, and you have a counterexample. Same numbers: no verdict; test again or look for a reason that covers every allowed angle.'
flow:
- ask: Is every bottom nonzero at your test angle?
  "yes": Work out both sides exactly.
  "no": That angle is left out and decides nothing. Pick another.
- ask: Do the two sides give different numbers?
  "yes": Stop. The claim is not an identity, and that angle is a counterexample.
  "no": No verdict yet. If you used 0°, 90°, 180° or 270°, try 30° or 60°, since a 0 can hide a difference.
- ask: Do you have a reason that works for every allowed angle at once, such as an algebra rule that holds for all numbers?
  "yes": The claim is an identity at every angle where both sides are defined.
  "no": Still unknown. Keep testing; the later lessons of this unit build such reasons.
```

## Common mistakes

```quarry-counter
- wrong: At t = 0°, sin(t + 30°) is sin 30° = [[1|2]], and sin t + sin 30° is 0 + [[1|2]] = [[1|2]]. They agree, so sin(t + 30°) = sin t + sin 30° is an identity.
  why: One angle that agrees shows only that the claim held at that angle. At 0° the piece sin t is 0 and the left side becomes sin 30°, so both sides shrink to the same thing; that is luck, not a reason. At t = 60° the left side is sin 90° = 1, but the right side is [[√{3}|2]] + [[1|2]] = [[1 + √{3}|2]] ≈ 1.366.
  right: 'Not an identity: 60° is a counterexample. Use a test angle only to disprove; to prove, give a reason that works for every allowed angle.'
- wrong: At t = 90°, [[cos t|cos t]] = 1 gives [[0|0]] on the left, which is not 1, so the claim is false.
  why: '[[0|0]] is not a number at all: every number times 0 is 0, so no single answer exists. At 90° the left side is undefined, there is nothing to compare, and the angle neither supports nor breaks the claim.'
  right: Leave out the angles where a side is undefined, here 90°, 270° and the angles that land on the same points after full turns. At every other angle a number that is not 0 is divided by itself, which gives 1, so [[cos t|cos t]] = 1 is an identity.
- wrong: sin t = [[1|2]] is true at t = 30°, so it is an identity.
  why: Being true at some angle is what any equation with an answer does. At t = 0° the left side is 0, not [[1|2]].
  right: 'sin t = [[1|2]] is an equation: in one turn it holds at 30° and 150° and fails at every other angle. An identity has to hold at every allowed angle.'
```

## Tips

- Memory device: **one no is enough; a hundred yeses are not.** A test angle can break a claim. Only a reason that covers every allowed angle can confirm one.
- Pick 30° or 60° as test angles: there sine and cosine are different, and neither is 0 or 1. At 0°, 90°, 180° and 270° one of them is 0, and a 0 can hide a difference: sin t · cos t = 0 agrees at all four and is still false.
- Be careful with 45°: sine and cosine are equal there, so a false claim that trades one for the other, such as sin t = cos t, passes the test. At 30° it fails, since [[1|2]] is not [[√{3}|2]].
- Before you compare, make sure both sides are defined at your test angle. If a bottom is 0 there, the angle is left out; pick another.
- If two decimals differ only in the last digit, suspect rounding, not a counterexample. For example, 2 · [[√{3}|2]] = √{3} is true, yet with rounded decimals 2 · 0.8660 = 1.7320 while √{3} ≈ 1.7321. Redo the test with exact values before you call a claim false.
- A graph that shows the two sides on top of each other is strong evidence, not proof: it shows many angles, never every angle.
- Why identities matter: the two sides are equal at every allowed angle, so you may swap one for the other anywhere. The rest of this unit uses that swap to rewrite things in simpler forms and to prove that two sides are the same.

## Reminders

```quarry-remind
- skill: Sine and cosine on the unit circle
  text: 'The point at angle t on the unit circle is (cos t, sin t): cosine is the x coordinate and sine is the y coordinate. At 90° the point is (0, 1), so cos 90° = 0 and sin 90° = 1.'
- skill: Special angle values
  text: sin 0° = 0 and cos 0° = 1; sin 30° = [[1|2]] and cos 30° = [[√{3}|2]]; sin 45° = cos 45° = [[√{2}|2]]; sin 60° = [[√{3}|2]] and cos 60° = [[1|2]]. The point at 180° is (−1, 0), at 225° it is (−[[√{2}|2]], −[[√{2}|2]]), and at 270° it is (0, −1).
- skill: Full turns
  text: 'Adding or taking away 360° lands on the same point of the unit circle: 450° = 90° + 360° lands where 90° does, and −90° = 270° − 360° lands where 270° does.'
- skill: Dividing by zero
  text: A fraction whose bottom is 0 has no value. [[6|0]] has no answer because no number times 0 is 6; [[0|0]] has no single answer because every number times 0 is 0.
- skill: Adding fractions with the same bottom
  text: 'Add the tops and keep the bottom: [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]], and [[√{2}|2]] + [[√{2}|2]] = [[2√{2}|2]] = √{2}.'
- skill: Multiplying fractions
  text: 'Multiply the tops and multiply the bottoms: [[1|2]] · [[√{3}|2]] = [[√{3}|4]], and [[√{2}|2]] · [[√{2}|2]] = [[2|4]] = [[1|2]], because √{2} · √{2} = 2.'
- skill: What sin² t means
  text: 'sin² t means (sin t)²: find sin t, then square it. At 30°, sin² 30° = ([[1|2]])² = [[1|4]] and cos² 30° = ([[√{3}|2]])² = [[3|4]]. It does not mean the sine of t².'
- skill: Difference of squares and dividing out
  text: 'a² − b² = (a − b)(a + b) for any two numbers: 5² − 3² = 25 − 9 = 16 and (5 − 3)(5 + 3) = 2 · 8 = 16. A piece on both the top and the bottom divides out only when it is not 0: [[(5 − 3)(5 + 3)|5 − 3]] = 5 + 3 = 8.'
- skill: Solving a one-step equation
  text: 'Do the same thing to both sides: in x + 3 = 7, take 3 from each side to get x = 4. Check by plugging in: 4 + 3 = 7.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: an identity and an equation with plain numbers'
  q: 'Which of these claims is an identity: that 4x − x always equals 3x, or that 2x + 7 always equals 1?'
  steps:
  - do: 'Say what the question asks: for each claim, is it true for every number x, or only for some numbers?'
    because: That is exactly the difference between an identity and an equation.
  - do: 'Test 4x − x = 3x at x = 5: left 20 − 5 = 15, right 3 · 5 = 15. Test it at x = −2: left −8 − (−2) = −6, right 3 · (−2) = −6. Both tests agree.'
    because: Agreements are encouraging, but they cover two numbers out of infinitely many, so they prove nothing yet.
  - do: 'Give a reason that covers every x: 4x means four copies of x, and taking one copy away leaves three copies, which is 3x. So 4x − x = 3x is an identity.'
    because: The reason never uses which number x is, so it works for all of them at once.
  - do: 'Test 2x + 7 = 1 at x = 0: left 2 · 0 + 7 = 7, right 1. They differ.'
    because: One number where the sides differ shows the claim is not true for every x, so 2x + 7 = 1 is not an identity.
  - do: 'Find where 2x + 7 = 1 is true: take 7 from both sides, 2x = −6, then divide both sides by 2, x = −3. Plug it back in: 2 · (−3) + 7 = −6 + 7 = 1.'
    because: Taking the same amount from both sides, and dividing both sides by the same number, keeps them equal. This step finds the one number that makes the equation true, and plugging it back in shows that it works.
  a: "4x − x = 3x is an identity.\n2x + 7 = 1 is an equation, true only at x = −3."
  check: 'A second way, with a new number, x = 10: 40 − 10 = 30 and 3 · 10 = 30, so the first claim holds again, while 2 · 10 + 7 = 27, not 1, so the second claim fails again.'
  visual:
    kind: balance
    params:
      left: "2x + 7"
      right: "1"
    caption: 'The scale balances only when x is −3: an equation is a question with particular answers.'
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/ladder/rung-1-an-identity-and-an-equation-with-plain-numbers
- title: 'rung 2: an identity with angles left out'
  q: Is [[cos t|cos t]] = 1 an identity? Which angles are left out?
  steps:
  - do: 'Say what the question asks: at every angle where the fraction has a value, does the cosine divided by itself come out to 1?'
    because: An identity only has to hold where both sides are defined.
  - do: 'Find the angles where the bottom is 0, that is, where cos t = 0. Cosine is the x coordinate on the unit circle, and x is 0 on the vertical axis: in one turn, at 90° and at 270°.'
    because: This finds the angles where the left side would divide by zero, so we can leave them out.
  - do: 'Plug them back in: cos 90° = 0 and cos 270° = 0, so at both angles the left side is [[0|0]], which has no value.'
    because: 'The points there are (0, 1) and (0, −1). So 90°, 270°, and every angle that lands on the same points after full turns, such as 450° and −90°, are left out. Gotcha: they are not counterexamples, because there is nothing there to compare.'
  - do: At every other angle, cos t is a number that is not 0, and such a number divided by itself is 1.
    because: "1 times the number gives the number back, so the number divided by itself is 1. This reason works for every allowed angle at once."
  - do: 'Conclude: [[cos t|cos t]] = 1 is an identity, with 90°, 270°, and the angles a full turn from them left out.'
    because: It holds at every angle where both sides are defined, which is what identity means.
  a: |-
    Yes, it is an identity.
    Left out: 90°, 270°, and every angle that lands on the same point after full turns, such as 450° and −90°.
  check: 'A second way: a division is right when the answer times the bottom gives the top, and 1 · cos t = cos t, so the answer 1 is right wherever cos t is not 0. With numbers: at 60°, cos 60° = [[1|2]] and [[1|2]] ÷ [[1|2]] = 1; at 180°, cos 180° = −1 and [[−1|−1]] = 1.'
  visual:
    kind: unit_circle
    params:
      deg: 90
    caption: 'At 90° the point is (0, 1): its x leg is 0, so cos 90° = 0 and the fraction [[cos t|cos t]] has a zero bottom there.'
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/ladder/rung-2-an-identity-with-angles-left-out
- title: 'rung 3: one test angle breaks a claim'
  q: Is sin(2t) = 2 sin t an identity?
  steps:
  - do: 'Say what the question asks: is the sine of a doubled angle always twice the sine of the angle?'
    because: If one angle gives different values on the two sides, the answer is no.
  - do: 'Look for angles to leave out: there are no fractions, so none.'
    because: Sine has a value at every angle, since every angle lands on a point of the unit circle.
  - do: 'Test t = 0°. Left: sin(2 · 0°) = sin 0° = 0. Right: 2 sin 0° = 2 · 0 = 0. They agree.'
    because: 'This settles nothing: one agreement never proves a promise about every angle.'
  - do: 'Test t = 30°. Left: sin(2 · 30°) = sin 60° = [[√{3}|2]]. Right: 2 sin 30° = 2 · [[1|2]] = 1.'
    because: 'On the left, double the angle first, inside the parentheses, then take the sine. On the right, take the sine first, then double. Gotcha: sin is not a number multiplying 2t, so the 2 cannot be moved out front.'
  - do: 'Compare: [[√{3}|2]] ≈ 0.866 (rounded) and 1 are different numbers.'
    because: Both sides are defined at 30° and differ, so 30° is a counterexample.
  a: |-
    Not an identity.
    Counterexample: at t = 30°, the left side is [[√{3}|2]] and the right side is 1.
  check: 'A second way: test t = 90°. Left: sin(2 · 90°) = sin 180° = 0. Right: 2 sin 90° = 2 · 1 = 2. You can see the clash without working out the left side: a sine is the height of a point on a circle of radius 1, so it is never more than 1, yet the right side reaches 2 here.'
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
      - -2.2
      - 2.2
      compare:
        fn: sin
        A: 2
        w: 1
        phi: 0
        B: 0
    caption: y = sin(2t) (solid) and y = 2 sin t (dashed) meet only at t = 0, π and 2π (0°, 180° and 360°), so a test at 0° happens to land on a meeting point.
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/ladder/rung-3-one-test-angle-breaks-a-claim
- title: 'rung 4: four agreements, still false'
  q: Is sin t · cos t = 0 an identity?
  steps:
  - do: 'Say what the question asks: is the sine of an angle times its cosine always 0?'
    because: One angle where the product is not 0 will settle it.
  - do: 'Test the four angles on the axes. At 0°: 0 · 1 = 0. At 90°: 1 · 0 = 0. At 180°: 0 · (−1) = 0. At 270°: (−1) · 0 = 0. All four agree with the right side, 0.'
    because: At these angles the point sits on an axis, at (1, 0), (0, 1), (−1, 0) and (0, −1), so one coordinate is 0, and anything times 0 is 0.
  - do: 'Notice why they agreed: at each of those angles one of the two numbers being multiplied was 0. That comes from the angles we picked, not from a reason that covers every angle.'
    because: 'Gotcha: an agreement caused by a zero says nothing about the angles where neither sine nor cosine is 0.'
  - do: 'Test t = 30°: sin 30° · cos 30° = [[1|2]] · [[√{3}|2]] = [[√{3}|4]].'
    because: 'Multiply tops and multiply bottoms: 1 · √{3} = √{3} and 2 · 2 = 4.'
  - do: 'Compare: [[√{3}|4]] ≈ 0.433 (rounded), which is not 0.'
    because: A fraction is 0 only when its top is 0, and √{3} is not 0. Both sides are defined at 30°, so 30° is a counterexample.
  a: |-
    Not an identity.
    Counterexample: at t = 30°, the left side is [[√{3}|4]] and the right side is 0.
  check: 'A second way, with a picture: at 45° the point on the unit circle has two positive legs, x = y = [[√{2}|2]]. Two positive numbers multiply to a positive number, never 0: [[√{2}|2]] · [[√{2}|2]] = [[2|4]] = [[1|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 45
    caption: At 45° both legs are [[√{2}|2]] and neither is 0, so the product sin t · cos t cannot be 0 there.
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/ladder/rung-4-four-agreements-still-false
- title: 'rung 5: a true identity and its reason'
  q: Is (sin t + cos t)² = 1 + 2 sin t cos t an identity?
  steps:
  - do: 'Say what the question asks: is the square of sin t + cos t always the same number as 1 plus twice the product sin t cos t?'
    because: An identity must hold at every allowed angle; there are no fractions here, so every angle is allowed.
  - do: 'Test t = 0°: left (0 + 1)² = 1² = 1; right 1 + 2 · 0 · 1 = 1 + 0 = 1. They agree.'
    because: sin 0° = 0 and cos 0° = 1; add first, then square, since the square sits outside the parentheses.
  - do: 'Test t = 30°, left side: ([[1|2]] + [[√{3}|2]])² = ([[1 + √{3}|2]])² = [[(1 + √{3})²|4]] = [[1 + 2√{3} + 3|4]] = [[4 + 2√{3}|4]] = 1 + [[√{3}|2]].'
    because: Add the two fractions over the bottom 2, square top and bottom, and expand (1 + √{3})² as 1² + 2 · 1 · √{3} + (√{3})². Then split [[4 + 2√{3}|4]] into [[4|4]] + [[2√{3}|4]].
  - do: 'Right side at 30°: 1 + 2 · [[1|2]] · [[√{3}|2]] = 1 + [[2√{3}|4]] = 1 + [[√{3}|2]]. The two sides agree.'
    because: Multiply the tops, 2 · 1 · √{3} = 2√{3}, and the bottoms, 2 · 2 = 4, then reduce by 2.
  - do: Agreement still proves nothing, so look for a reason. Write a for sin t and b for cos t. The left side is (a + b)² = a² + 2ab + b² = (a² + b²) + 2ab, and the refresher's x² + y² = 1 says a² + b² = 1 at every angle. So the left side is 1 + 2ab, the right side.
    because: 'The expansion of a square is true for any two numbers a and b, and the point (cos t, sin t) sits on the unit circle at every angle, so both facts hold at every angle at once: it is an identity.'
  a: Yes, it is an identity, true at every angle.
  check: 'A second way: multiply the left side out, each piece of the first pair of parentheses times each piece of the second: sin t · sin t + sin t · cos t + cos t · sin t + cos t · cos t. The two middle pieces are the same product, so they add to 2 sin t cos t, and the outer two are sin² t + cos² t = 1, which leaves 1 + 2 sin t cos t, the right side.'
  visual:
    kind: area
    params:
      rows:
      - sin t
      - cos t
      cols:
      - sin t
      - cos t
      cells:
      - - sin² t
        - sin t cos t
      - - sin t cos t
        - cos² t
    caption: 'The square of sin t + cos t cut into four pieces: the two corner cells add to 1 and the two middle cells add to 2 sin t cos t.'
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/ladder/rung-5-a-true-identity-and-its-reason
- title: 'rung 6: a true identity with angles left out'
  q: Is [[sin² t − cos² t|sin t − cos t]] = sin t + cos t an identity? Which angles are left out?
  steps:
  - do: 'Say what the question asks: wherever the fraction on the left has a value, does it always equal sin t + cos t?'
    because: An identity only has to hold where both sides are defined.
  - do: 'Find the angles where the bottom is 0: sin t − cos t = 0 means sin t = cos t, a point of the unit circle whose x and y are equal. In one turn that happens at 45° and at 225°.'
    because: This finds the angles where the left side would divide by zero, so we can leave them out. At 45° both coordinates are [[√{2}|2]]; at 225°, halfway around the circle from 45°, both are −[[√{2}|2]].
  - do: 'Plug them back in: at 45°, [[√{2}|2]] − [[√{2}|2]] = 0; at 225°, −[[√{2}|2]] − (−[[√{2}|2]]) = 0.'
    because: 'Both bottoms are 0, so 45°, 225°, and every angle that lands on those points after full turns are left out. Gotcha: they are not counterexamples, even though the right side has a value there; a counterexample needs both sides defined.'
  - do: 'Test an allowed angle, 180°: left [[0² − (−1)²|0 − (−1)]] = [[0 − 1|1]] = −1; right 0 + (−1) = −1. They agree.'
    because: The point at 180° is (−1, 0), so sin 180° = 0 and cos 180° = −1. Agreement is good news, but still not a proof.
  - do: Find a reason. The difference of squares rule, a² − b² = (a − b)(a + b), is true for any two numbers a and b, and at every angle sin t and cos t are two numbers. So the top, sin² t − cos² t, equals (sin t − cos t)(sin t + cos t) at every angle, and the left side is [[(sin t − cos t)(sin t + cos t)|sin t − cos t]].
    because: Two things that are equal at every angle can be swapped for each other, so the top can be replaced by the product.
  - do: 'Divide out the piece sin t − cos t, which sits on both the top and the bottom: [[(sin t − cos t)(sin t + cos t)|sin t − cos t]] = sin t + cos t, the right side.'
    because: At every allowed angle that piece is a number that is not 0, and such a number divided by itself is 1, as with [[cos t|cos t]] = 1 in rung 2. This reason covers every allowed angle at once, so the claim is an identity.
  a: |-
    Yes, it is an identity.
    Left out: 45°, 225°, and every angle that lands on the same point after full turns.
  check: 'A second way: a division is right when the answer times the bottom gives the top, and (sin t + cos t) times (sin t − cos t) multiplies out to sin² t + sin t cos t − sin t cos t − cos² t, whose two middle pieces cancel, which leaves sin² t − cos² t, the top. With numbers at 90°, where the point is (0, 1): the left side is [[1² − 0²|1 − 0]] = [[1|1]] = 1, and the right side is 1 + 0 = 1.'
  visual:
    kind: unit_circle
    params:
      deg: 225
    caption: At 225° both legs are −[[√{2}|2]], so sin t equals cos t, the bottom sin t − cos t is 0, and the angle is left out.
  id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/ladder/rung-6-a-true-identity-with-angles-left-out
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/flash/what-does-an-identity-claim-that
  q: What does an identity claim that an ordinary equation does not?
  a: |-
    It claims the two sides are equal at every angle where both are defined, like two working clocks set to the same time.
    An ordinary equation usually holds only at some angles, like a stopped clock that is right twice a day.
- id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/flash/when-you-check-a-claim-with
  q: When you check a claim with cos t in the bottom of a fraction, why do you leave out 90°?
  a: At 90°, cos t is 0, so that side would divide by zero and has no value. With no number there to compare, 90° counts neither for nor against the claim.
- id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/flash/the-claim-sin-t-cos
  q: The claim sin t = cos t is true at 45°. Is it an identity?
  a: |-
    No. The sides match at 45° only because sine and cosine are both [[√{2}|2]] there.
    At 30° the left side is [[1|2]] but the right side is [[√{3}|2]] ≈ 0.866, so 30° is a counterexample.
- id: trigonometry/trigonometric-identities/what-an-identity-is-and-how-it-differs-from-an-equation/flash/a-claim-comes-out-true-at
  q: A claim comes out true at ten different angles. Does that prove it is an identity?
  a: No. There are infinitely many angles, and the claim could still fail at one you did not try. Only a reason that covers every allowed angle at once, such as an algebra rule that holds for all numbers, shows it is an identity.
```
