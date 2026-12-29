---
id: d9c4a395-a2d7-51a5-935c-f9403fe6100c
slug: even-and-odd-what-a-negative-angle-does
title: 'Even and odd: what a negative angle does'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Even and odd: what a negative angle does

## In plain words

Picture a tree at the edge of a still lake. Its reflection sits right under it: the same spot along the shore, but where the tree points up, the reflection points down. The unit circle has a lake too: the x-axis. Turn by an angle t, say 40°, from the positive x-axis and you reach a point above the axis. Turn by the same amount the other way, which is the negative angle −t, and you reach that point's reflection below the axis. A reflection keeps the left-right place and swaps up for down. Cosine is the left-right place (the x) and sine is the height (the y), so cosine stays the same and sine changes sign.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 320
  label: (cos t, −sin t)
  coords: false
caption: 'Here t = 40°, so −t is a turn of 40° clockwise: it ends where 320° ends, straight below the point for 40°, at (cos t, −sin t).'
```

![The unit circle with the point (cos t, −sin t) at 320° and its two legs to the axes.](./assets/diagrams/even-and-odd-what-a-negative-angle-does-picture-1.svg)

## Why it works

The point for t is (cos t, sin t). Put a mirror on the x-axis. The starting side of every angle lies on the mirror, so it stays put, and the mirror turns counterclockwise into clockwise. So it carries the end of t onto the end of −t. It sends any point (x, y) to (x, −y), so the point for −t is (cos t, −sin t). By definition that same point is (cos(−t), sin(−t)). One point has one x and one y: cos(−t) = cos t and sin(−t) = −sin t. Tangent is sine over cosine, so only its top flips: tan(−t) = −tan t.

## The rule

cos(−t) = cos t and sin(−t) = −sin t for every angle t, and so tan(−t) = −tan t wherever cos t ≠ 0. These are identities. A function f is an even function when f(−t) = f(t), and an odd function when f(−t) = −f(t), for every t where f has a value: cosine is even; sine and tangent are odd.

## How to do it

1. Look at the angle: a minus sign in front of it means the same size of turn in the other direction.
2. Name the function in front of the angle.
3. Cosine or secant: drop the minus, because they are even. cos(−t) becomes cos t.
4. Sine, cosecant, tangent or cotangent: move the minus out in front of the function, because they are odd. sin(−t) becomes −sin t.
5. If the function is squared or cubed, rewrite inside the parentheses first and apply the power after.
6. Finish the work at the positive angle, then combine the signs: a minus times a minus is a plus.
7. Check: add 360° to the negative angle (as many times as needed) and read the point at the new angle.

## Table

```quarry-table
head:
- Function
- At −t
- Even or odd
- Why
rows:
- - cos
  - cos(−t) = cos t
  - even
  - the mirror keeps the x
- - sin
  - sin(−t) = −sin t
  - odd
  - the mirror flips the y
- - tan
  - tan(−t) = −tan t
  - odd
  - '[[−sin t|cos t]]: one minus'
- - sec
  - sec(−t) = sec t
  - even
  - '[[1|cos t]]: no minus'
- - csc
  - csc(−t) = −csc t
  - odd
  - '[[1|−sin t]]: one minus'
- - cot
  - cot(−t) = −cot t
  - odd
  - '[[cos t|−sin t]]: one minus'
```

## Worked example

```quarry-example
title: Cosine, sine and tangent at −60°
q: Find the exact values of cos(−60°), sin(−60°) and tan(−60°).
steps:
- do: 'Say what it asks: the input is −60°, a turn of 60° clockwise. Find three outputs there as exact numbers (fractions and roots, no decimals): the cosine (the x of the point), the sine (the y) and the tangent.'
  because: Naming the input and the outputs first keeps you answering the question that was asked.
- do: cos(−60°) = cos 60° = [[1|2]].
  because: 'Cosine is an even function: the mirror across the x-axis keeps the x. The special-angle value is cos 60° = [[1|2]].'
- do: sin(−60°) = −sin 60° = −[[√{3}|2]].
  because: 'Sine is an odd function: the mirror flips the sign of the y. The special-angle value is sin 60° = [[√{3}|2]].'
- do: tan(−60°) = [[sin(−60°)|cos(−60°)]] = (−[[√{3}|2]]) ÷ [[1|2]] = −[[√{3}|2]] · 2 = −√{3}.
  because: The quotient identity says tangent is sine over cosine. Dividing by [[1|2]] is multiplying by 2, and one minus sign makes the result negative.
- do: 'Compare with the odd rule for tangent: −tan 60° = −√{3}, the same value.'
  because: tan 60° = √{3}, and tangent is odd, so tan(−60°) must be −√{3}. Two routes agreeing is a good sign.
a: |-
  cos(−60°) = [[1|2]]
  sin(−60°) = −[[√{3}|2]]
  tan(−60°) = −√{3}
check: 'A second way, without the even and odd rules: −60° + 360° = 300°, so −60° ends where 300° ends, in Quadrant IV, 60° below the positive x-axis, at ([[1|2]], −[[√{3}|2]]). Its x, [[1|2]], is cos(−60°). Its y, −[[√{3}|2]], is sin(−60°). And y ÷ x = −[[√{3}|2]] · 2 = −√{3} is tan(−60°). All three match.'
visuals:
- kind: unit_circle
  params:
    deg: 60
    label: P
  caption: P, the point for 60°, sits above the x-axis at ([[1|2]], [[√{3}|2]]).
- kind: unit_circle
  params:
    deg: 300
    label: Q
  caption: Q, the point for −60° (the same spot as 300°), sits straight below P at ([[1|2]], −[[√{3}|2]]).
id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/example
```

## The trap

The most common slip is pulling the minus out of cosine: writing cos(−t) = −cos t. Only the odd functions (sine, cosecant, tangent, cotangent) carry the minus out in front. Cosine and secant are even and drop it, because the mirror across the x-axis never moves the x. Say **cos keeps, sin flips** before you write the next line.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw the unit circle and mark the point for t, here 40°, above the x-axis. Fold the paper along the x-axis. The point lands on the point for −t, below the axis. A fold along the x-axis moves points straight up or down, never sideways, so the x (the cosine) is unchanged. The point ends up as far below the axis as it was above it, so the y (the sine) keeps its size and changes its sign.
  visual:
    kind: unit_circle
    params:
      deg: 40
      label: (cos t, sin t)
      coords: false
    caption: The point for t = 40° sits above the x-axis, and folding along the axis lands it on (cos t, −sin t), the point for −t.
- label: As a story
  text: 'Two runners leave the easternmost point of a round track at the same moment and at the same speed, one counterclockwise and one clockwise. At every moment they are at the same east-west position (the same x, so the same cosine). They are also the same distance from the east-west line through the center, on opposite sides of it: while one is north of the line the other is south, and they cross it at the same moments (opposite y, so opposite sines). The first runner is at angle t, the second at −t.'
- label: With numbers
  text: 'The point ([[3|5]], [[4|5]]) is on the unit circle, because [[9|25]] + [[16|25]] = [[25|25]] = 1. Call its angle t. Then cos t = [[3|5]], sin t = [[4|5]] and tan t = [[4|5]] ÷ [[3|5]] = [[4|3]]. Its mirror image below the x-axis is ([[3|5]], −[[4|5]]), the point for −t. Read it off: cos(−t) = [[3|5]], the same; sin(−t) = −[[4|5]], the opposite; tan(−t) = (−[[4|5]]) ÷ [[3|5]] = −[[4|3]], the opposite.'
- label: On the graphs
  text: Plot y = cos x. The height of the graph at the input −t equals its height at t, so the left half of the graph is the mirror image of the right half across the y-axis. Plot y = sin x. The height at −t is the opposite of the height at t, so turning the graph half a turn about the origin puts it back on itself. That is what an even function and an odd function look like.
- label: Rule of thumb
  text: '**Cos keeps, sin flips.** Of the six functions, only cosine and its reciprocal, secant, are even: they drop the minus. The other four (sine, cosecant, tangent, cotangent) are odd: the minus moves out in front. A second device: **Even = Echo, Odd = Opposite**. An even function echoes the same value back at −t; an odd function hands back the opposite value.'
```

## Ways to say and write it

```quarry-forms
words: Cosine of negative t equals cosine of t. Sine of negative t equals negative sine of t. Tangent of negative t equals negative tangent of t.
sentence: Changing the sign of the angle leaves its cosine unchanged and changes the sign of its sine and of its tangent, so cosine is an even function and sine and tangent are odd functions.
math:
- cos(−t) = cos t
- sin(−t) = −sin t
- tan(−t) = −tan t
- 'even function: f(−t) = f(t) for every t where f has a value'
- 'odd function: f(−t) = −f(t) for every t where f has a value'
- 'graph words: the graph of an even function is its own mirror image across the y-axis; the graph of an odd function lands on itself after a half turn about the origin'
analogy: 'A tree at the edge of a still lake and its reflection: the same spot along the shore, but up becomes down. The shore is the x-axis, the spot along the shore is the cosine, and the height is the sine.'
visual:
  kind: quadrants
  params: {}
  caption: 'Fold along the x-axis: Quadrant I lands on IV and II lands on III, and in each pair cosine keeps its sign while sine and tangent switch theirs.'
```

## Strategy

```quarry-strategy
title: Getting rid of a negative angle
steps:
- Find every angle with a minus sign in front of it, such as −t or −60°.
- For each one, name the function that holds it.
- 'Even (cosine, secant): erase the minus inside.'
- 'Odd (sine, cosecant, tangent, cotangent): erase the minus inside and write it in front of the function, in parentheses when something multiplies it.'
- If a power sits on the function, rewrite inside the parentheses first, then apply the power.
- 'Clean up the signs: a minus times a minus is a plus.'
- To decide whether a whole expression f(t) is even or odd, do the steps above on f(−t) and compare the result with f(t).
- Check with a test angle such as 30° or 60°, or by adding 360° as many times as needed and reading the point there.
flow:
- ask: Is there a minus sign in front of the angle inside cos, sin, tan, sec, csc or cot?
  "yes": Go on to the next question.
  "no": 'Nothing to undo: work the problem as usual.'
- ask: Is the function cosine or secant?
  "yes": 'Even: drop the minus. cos(−t) = cos t and sec(−t) = sec t.'
  "no": 'Odd (sine, cosecant, tangent, cotangent): move the minus out in front. tan(−t) = −tan t.'
- ask: Is the function raised to a power, as in sin²(−t)?
  "yes": 'Rewrite inside first, then apply the power: an even power erases the minus, (−sin t)² = sin² t, and an odd power keeps it, (−sin t)³ = −sin³ t.'
  "no": Go on.
- ask: Do two minus signs now meet, as in −(−[[1|2]]) or (−tan t)(−sin t)?
  "yes": 'They make a plus: −(−[[1|2]]) = [[1|2]].'
  "no": Keep the single minus.
- ask: Were you asked whether a whole expression f(t) is even, odd or neither?
  "yes": 'Compare the rewritten f(−t) with f(t): the same means even, exactly the opposite means odd. If it looks like neither, confirm with test angles: one that breaks f(−t) = f(t) and one that breaks f(−t) = −f(t).'
  "no": 'Done: finish with the value or the expression at the positive angle.'
```

## Going further

```quarry-parts
- title: Cosine is even
  plain: 'Cosine is the x of the point: how far right or left of the center it sits. The mirror across the x-axis moves a point straight up or straight down, never sideways, so the x does not change. That makes cos(−t) = cos t for every angle t. A function that gives the same output at t and at −t is called an **even function**, so cosine is an even function. You can see it on the graph of y = cos x: fold the picture along the y-axis and the two halves match.'
  facts:
  - 'Identity: cos(−t) = cos t'
  - 'Kind: even function, because its output at −t equals its output at t'
  - 'Graph: y = cos x is its own mirror image across the y-axis'
  - 'Holds for: every angle t, since cosine has a value at every angle'
  visual:
    kind: graph
    params:
      fn: cos
      xr:
      - -6.3
      - 6.3
      yr:
      - -1.5
      - 1.5
      points:
      - - 1.0471975511965976
        - 0.5
        - t
      - - -1.0471975511965976
        - 0.5
        - −t
    caption: The inputs t and −t sit the same distance from the y-axis on opposite sides and reach the same height, so the left half of the curve mirrors the right half.
  example:
    title: cos(−45°)
    q: Find cos(−45°).
    steps:
    - do: 'Say what it asks: the input is −45°, a turn of 45° clockwise. The output is the cosine, the x of the point.'
      because: Naming the input and the output first tells you what to look for.
    - do: cos(−45°) = cos 45°.
      because: 'Cosine is an even function: the mirror keeps the x.'
    - do: cos 45° = [[√{2}|2]], so cos(−45°) = [[√{2}|2]].
      because: That is the special-angle value for 45°, and an even function keeps it as it is.
    a: cos(−45°) = [[√{2}|2]]
    check: '−45° + 360° = 315°, so −45° ends where 315° ends: in Quadrant IV, at ([[√{2}|2]], −[[√{2}|2]]). Its x is [[√{2}|2]].'
    id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/parts/cosine-is-even/example
  counter:
  - wrong: cos(−45°) = −[[√{2}|2]]
    why: The minus was pulled out as if cosine were odd. The point for −45° is right of the y-axis, so its x is positive.
    right: cos(−45°) = cos 45° = [[√{2}|2]].
  tips:
  - 'The x-leg of the point lies along the x-axis, right on the mirror, so the mirror leaves it alone: that is the whole reason cosine is even.'
- title: Sine is odd
  plain: 'Sine is the y of the point: how far above or below the x-axis it sits. The mirror keeps that distance but swaps above for below, so the y keeps its size and changes its sign. That makes sin(−t) = −sin t for every angle t. A function whose output at −t is the opposite of its output at t is called an **odd function**, so sine is an odd function. On the graph of y = sin x, the height at −t is the height at t turned upside down.'
  facts:
  - 'Identity: sin(−t) = −sin t'
  - 'Kind: odd function, because its output at −t is the opposite of its output at t'
  - 'Graph: y = sin x lands on itself after a half turn about the origin'
  - 'Holds for: every angle t, since sine has a value at every angle'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -6.3
      - 6.3
      yr:
      - -1.5
      - 1.5
      points:
      - - 0.5235987755982988
        - 0.5
        - t
      - - -0.5235987755982988
        - -0.5
        - −t
    caption: 'At t the curve is [[1|2]] above the axis and at −t it is [[1|2]] below: the same size, the opposite sign.'
  example:
    title: sin(−30°)
    q: Find sin(−30°).
    steps:
    - do: 'Say what it asks: the input is −30°, a turn of 30° clockwise. The output is the sine, the y of the point.'
      because: Naming the input and the output first tells you what to look for.
    - do: sin(−30°) = −sin 30°.
      because: 'Sine is an odd function: the mirror flips the sign of the y.'
    - do: sin 30° = [[1|2]], so sin(−30°) = −[[1|2]].
      because: That is the special-angle value for 30°, with its sign flipped.
    a: sin(−30°) = −[[1|2]]
    check: '−30° + 360° = 330°, so −30° ends where 330° ends: in Quadrant IV, at ([[√{3}|2]], −[[1|2]]). Its y is −[[1|2]].'
    id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/parts/sine-is-odd/example
  counter:
  - wrong: sin(−30°) = sin 30° = [[1|2]], because the turn is the same size.
    why: 'Same size of turn, opposite direction: the point for −30° is below the x-axis, so its y is negative.'
    right: sin(−30°) = −sin 30° = −[[1|2]].
  tips:
  - 'An odd function that has a value at 0 must give 0 there, because f(0) = −f(0) leaves only 0. Sine passes: sin 0 = 0. Cosine gives cos 0 = 1, so it cannot be odd.'
- title: Tangent is odd, because it is sine over cosine
  plain: 'Tangent needs no mirror argument of its own. It is sine divided by cosine, so it follows what those two do. At −t the top of the fraction, the sine, has changed sign, and the bottom, the cosine, has not. Changing the sign of the top alone changes the sign of the whole fraction, so tan(−t) = −tan t: the opposite of tan t, whatever sign tan t has. Tangent is an odd function, like sine. It has a value only where cos t ≠ 0, and since cos(−t) = cos t, an angle and its negative are always both allowed or both left out.'
  facts:
  - 'Identity: tan(−t) = −tan t'
  - 'Reason: tan(−t) = [[sin(−t)|cos(−t)]] = [[−sin t|cos t]] = −tan t'
  - 'Kind: odd function'
  - 'Holds for: every t with cos t ≠ 0, so not at 90°, −90°, 270° and so on (cos 90° = 0)'
  visual:
    kind: graph
    params:
      fn: tan
      xr:
      - -4.5
      - 4.5
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      points:
      - - 0.7853981633974483
        - 1
        - t
      - - -0.7853981633974483
        - -1
        - −t
    caption: 'Height 1 at t and height −1 at −t: like the sine curve, the tangent curve lands on itself after a half turn about the origin.'
  example:
    title: tan(−45°)
    q: Find tan(−45°).
    steps:
    - do: 'Say what it asks: the input is −45°. The output is the tangent, the sine divided by the cosine.'
      because: Naming the input and the output first tells you what to look for.
    - do: tan(−45°) = −tan 45°.
      because: Tangent is an odd function.
    - do: tan 45° = [[√{2}|2]] ÷ [[√{2}|2]] = 1, so tan(−45°) = −1.
      because: At 45° the sine and the cosine are equal, and a number divided by itself is 1.
    a: tan(−45°) = −1
    check: The point for −45° is the same spot as 315°, ([[√{2}|2]], −[[√{2}|2]]). Its y divided by its x is −[[√{2}|2]] ÷ [[√{2}|2]] = −1.
    id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/parts/tangent-is-odd-because-it-is-sine-over-cosine/example
  counter:
  - wrong: tan(−90°) = −tan 90°, so both sides have a value.
    why: tan 90° = [[sin 90°|cos 90°]] = [[1|0]], and nothing can be divided by 0, so it has no value; tan(−90°) has none either. The odd rule only speaks where tangent has a value.
    right: Neither tan 90° nor tan(−90°) exists. tan(−t) = −tan t is claimed only for t with cos t ≠ 0.
  tips:
  - 'Read the fraction [[−sin t|cos t]]: the minus sign on top moves out in front, so it is −[[sin t|cos t]] = −tan t, the opposite of tan t. At 150°, where tan t is negative, −tan t is positive.'
- title: Secant, cosecant and cotangent copy their partners
  plain: 'The last three functions are flips of the first three: secant is 1 over cosine, cosecant is 1 over sine, and cotangent is cosine over sine. Flipping a number never changes its sign: 1 over a positive number is positive, and 1 over a negative number is negative. So each one behaves like its partner. Secant is even, like cosine. Cosecant is odd, like sine. Cotangent is odd, like tangent, because its top stays and its bottom flips.'
  facts:
  - sec(−t) = [[1|cos(−t)]] = [[1|cos t]] = sec t, so secant is even
  - csc(−t) = [[1|sin(−t)]] = [[1|−sin t]] = −csc t, so cosecant is odd
  - cot(−t) = [[cos(−t)|sin(−t)]] = [[cos t|−sin t]] = −cot t, so cotangent is odd
  - 'Each holds wherever the function has a value: secant needs cos t ≠ 0; cosecant and cotangent need sin t ≠ 0'
  visual:
    kind: note
    params:
      lines:
      - 'Even (cos keeps): cos(−t) = cos t, sec(−t) = sec t'
      - 'Odd (sin flips): sin(−t) = −sin t, csc(−t) = −csc t'
      - 'Odd: tan(−t) = −tan t, cot(−t) = −cot t'
    caption: 'Two even, four odd: each reciprocal follows its partner.'
  example:
    title: csc(−30°)
    q: Find csc(−30°).
    steps:
    - do: 'Say what it asks: the input is −30°. The output is the cosecant, 1 over the sine.'
      because: Naming the input and the output first tells you what to look for.
    - do: csc(−30°) = −csc 30°.
      because: Cosecant is an odd function, like sine.
    - do: csc 30° = 1 ÷ [[1|2]] = 2, so csc(−30°) = −2.
      because: The reciprocal identity gives csc 30° = [[1|sin 30°]], and dividing by [[1|2]] is the same as multiplying by 2.
    a: csc(−30°) = −2
    check: The point for −30° is the same spot as 330°, ([[√{3}|2]], −[[1|2]]), so sin(−30°) = −[[1|2]] and csc(−30°) = 1 ÷ (−[[1|2]]) = −2.
    id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/parts/secant-cosecant-and-cotangent-copy-their-partners/example
  counter:
  - wrong: sec(−t) = −sec t, because secant is a reciprocal and reciprocals flip.
    why: A reciprocal turns a number upside down; it never changes its sign. 1 ÷ [[1|2]] = 2 is still positive.
    right: sec(−t) = [[1|cos(−t)]] = [[1|cos t]] = sec t.
  tips:
  - 'Flipping keeps the sign: 1 ÷ (−2) = −[[1|2]] and 1 ÷ 2 = [[1|2]]. So a reciprocal is even or odd exactly when its partner is.'
```

## Common mistakes

```quarry-counter
- wrong: cos(−60°) = −cos 60° = −[[1|2]]
  why: That moves the minus out the way sine does. Cosine is the x of the point, and the mirror across the x-axis never moves the x.
  right: cos(−60°) = cos 60° = [[1|2]].
- wrong: Cosine is even, so cos(−120°) must be positive.
  why: Even only promises that −t and t give the same value. The value at 120° is already negative, because 120° ends left of the y-axis.
  right: cos(−120°) = cos 120° = −[[1|2]].
- wrong: tan(−t) = tan t, because the sine flips and the cosine flips, so the two flips cancel.
  why: The cosine does not flip. Only the top of [[sin t|cos t]] changes sign, and changing the sign of the top alone changes the sign of the whole fraction.
  right: tan(−t) = [[−sin t|cos t]] = −tan t.
- wrong: sin²(−t) = −sin² t
  why: sin²(−t) means (sin(−t))². The minus sits inside the square, and a negative number squared is positive.
  right: 'sin²(−t) = (−sin t)² = sin² t. At 30°: (−[[1|2]])² = [[1|4]], the same as ([[1|2]])² = [[1|4]].'
- wrong: A negative angle always ends in Quadrant IV.
  why: A clockwise turn of less than 90° stops in Quadrant IV, but a turn of 120° clockwise goes past the bottom of the circle into Quadrant III.
  right: '−t ends in the mirror of the quadrant of t: I and IV swap, II and III swap. 120° is in Quadrant II, so −120° is in Quadrant III.'
- wrong: Every function is either even or odd.
  why: 'Try g(t) = sin t + cos t at 45°: g(45°) = [[√{2}|2]] + [[√{2}|2]] = √{2}, but g(−45°) = −[[√{2}|2]] + [[√{2}|2]] = 0. Zero is neither √{2} nor −√{2}, so 45° breaks both rules.'
  right: A function can be even, odd or neither, and g is neither. To show neither, find an angle that breaks f(−t) = f(t) and an angle that breaks f(−t) = −f(t); here 45° does both.
```

## Tips

- Memory device: **cos keeps, sin flips**. Tangent is sine over cosine, so it flips too.
- Memory device: **Even = Echo, Odd = Opposite**. An even function echoes the same value back at −t; an odd function hands back the opposite.
- Check any negative angle a second way: add 360° as many times as needed to land on the same spot with a positive angle (−450° needs two: −450° + 720° = 270°), then read the x and the y of the point there.
- The quadrant chart agrees (All Students Take Calculus): the mirror swaps Quadrant I with IV and Quadrant II with III, and in each swap cosine keeps its sign while sine and tangent switch.
- There are two different mirrors. On the unit circle the mirror is the x-axis, because it carries the point for t to the point for −t. On the graph of y = cos x the mirror is the y-axis, because it carries the input t to the input −t.
- When you test a rewrite with one angle, use 30° or 60°, not 45°: at 45° sine and cosine are equal, so a swap of the two would slip through.
- Squares erase the minus and cubes keep it: sin²(−t) = sin² t, but sin³(−t) = −sin³ t.
- The Pythagorean identity still holds at −t: sin²(−t) + cos²(−t) = (−sin t)² + cos² t = sin² t + cos² t = 1.
- The rules do not care about units: in radians, cos(−[[π|3]]) = cos [[π|3]] = [[1|2]], the same as cos(−60°).
- The gaps are mirrored too: tan t has no value at 90° and none at −90°, so t and −t are always both allowed or both left out, and tan(−t) = −tan t never has a value on one side and none on the other.

## Reminders

```quarry-remind
- skill: Negative angles
  text: 'A minus sign on an angle turns the same amount the other way: 30° turns counterclockwise, −30° turns 30° clockwise.'
- skill: The point on the unit circle
  text: 'The point at angle t is (cos t, sin t): the x is the cosine and the y is the sine. At 60° it is ([[1|2]], [[√{3}|2]]).'
- skill: Special-angle values
  text: sin 30° = [[1|2]] and cos 30° = [[√{3}|2]]; sin 45° = cos 45° = [[√{2}|2]]; sin 60° = [[√{3}|2]] and cos 60° = [[1|2]]; sin 90° = 1 and cos 90° = 0.
- skill: Quadrant and reference angle
  text: "120° is in Quadrant II, 60° short of 180°, where x is negative, so cos 120° = −cos 60° = −[[1|2]]. Likewise 210° is 30° past 180°, below the x-axis, so sin 210° = −sin 30° = −[[1|2]]."
- skill: Adding 360°
  text: 'Adding a full turn ends on the same side: −60° + 360° = 300°, so −60° and 300° share one point on the circle.'
- skill: The quotient identity
  text: 'tan t = [[sin t|cos t]], defined where cos t ≠ 0: tan 60° = [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] · 2 = √{3}.'
- skill: The reciprocal identities
  text: 'sec t = [[1|cos t]], csc t = [[1|sin t]], cot t = [[1|tan t]] = [[cos t|sin t]]: csc 30° = 1 ÷ [[1|2]] = 2.'
- skill: Signs in products and fractions
  text: 'A minus times a plus is a minus and a minus times a minus is a plus: (−2)(3) = −6 and (−2)(−3) = 6. One minus in a fraction makes it negative: [[−6|3]] = −2.'
- skill: The opposite of a negative
  text: '−(−a) = a: −(−[[1|2]]) = [[1|2]].'
- skill: Powers of a negative
  text: '(−a)² = a² and (−a)³ = −a³: (−3)² = 9, the same as 3², but (−2)³ = −8.'
- skill: Dividing by a fraction
  text: 'Dividing by a fraction is multiplying by its flip: 1 ÷ [[1|2]] = 1 · 2 = 2, and [[3|5]] ÷ [[4|5]] = [[3|5]] · [[5|4]] = [[3|4]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a quarter turn backwards'
  q: Find sin(−90°).
  steps:
  - do: 'Say what it asks: the input is −90°, a quarter turn clockwise. The output is the sine, the y of the point where the turn ends.'
    because: Naming the input and the output first tells you what to look for.
  - do: sin(−90°) = −sin 90°.
    because: 'Sine is an odd function: the mirror across the x-axis flips the sign of the y.'
  - do: sin 90° = 1, so sin(−90°) = −1.
    because: A quarter turn counterclockwise ends at the top of the circle, (0, 1), whose y is 1.
  a: sin(−90°) = −1
  check: 'Look at the turn itself: a quarter turn clockwise ends at the bottom of the circle, (0, −1), whose y is −1.'
  visual:
    kind: angle
    params:
      deg: -90
      hi: term
      label: −90°
    caption: A quarter turn clockwise ends pointing straight down, at the bottom of the circle.
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-1-a-quarter-turn-backwards
- title: 'Rung 2: even does not mean positive'
  q: Find cos(−120°).
  steps:
  - do: 'Say what it asks: the input is −120°, a turn of 120° clockwise. The output is the cosine, the x of the point.'
    because: Naming the input and the output first tells you what to look for.
  - do: cos(−120°) = cos 120°.
    because: 'Cosine is an even function: the mirror keeps the x.'
  - do: cos 120° = −[[1|2]].
    because: "120° ends in Quadrant II, 60° short of 180°, where x is negative, so its x is the x for 60° with a minus sign."
  - do: So cos(−120°) = −[[1|2]].
    because: An even function keeps the value exactly as it is, and this value was already negative. The minus comes from the quadrant, not from the rule.
  a: cos(−120°) = −[[1|2]]
  check: '−120° + 360° = 240°, so −120° ends where 240° ends: in Quadrant III, at (−[[1|2]], −[[√{3}|2]]). Its x is −[[1|2]].'
  visual:
    kind: coterminal
    params:
      a: -120
      b: 240
    caption: A turn of 120° clockwise and a turn of 240° counterclockwise end on the same side, in Quadrant III, left of the y-axis.
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-2-even-does-not-mean-positive
- title: 'Rung 3: two minus signs meet'
  q: Find sin(−210°).
  steps:
  - do: 'Say what it asks: the input is −210°, a turn of 210° clockwise. The output is the sine, the y of the point.'
    because: Naming the input and the output first tells you what to look for.
  - do: sin(−210°) = −sin 210°.
    because: Sine is an odd function.
  - do: sin 210° = −[[1|2]].
    because: "210° is 30° past 180°, in Quadrant III below the x-axis, so its y is the y for 30° with a minus sign."
  - do: sin(−210°) = −(−[[1|2]]) = [[1|2]].
    because: The opposite of a negative number is positive.
  a: sin(−210°) = [[1|2]]
  check: '−210° + 360° = 150°, so −210° ends where 150° ends: in Quadrant II, above the x-axis, at (−[[√{3}|2]], [[1|2]]). Its y is [[1|2]], positive, as found.'
  visual:
    kind: coterminal
    params:
      a: -210
      b: 150
    caption: A turn of 210° clockwise goes past the bottom and the left side of the circle and ends above the x-axis, where 150° ends.
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-3-two-minus-signs-meet
- title: 'Rung 4: values given, angle unknown'
  q: An angle t has sin t = [[12|37]] and cos t = [[35|37]]. Find sin(−t), cos(−t), tan(−t) and csc(−t).
  steps:
  - do: 'Say what it asks: you do not know t itself, only its sine and cosine. Find four outputs at the input −t.'
    because: The even and odd rules need only the values at t, not the angle.
  - do: sin(−t) = −sin t = −[[12|37]].
    because: Sine is an odd function.
  - do: cos(−t) = cos t = [[35|37]].
    because: Cosine is an even function.
  - do: tan(−t) = [[sin(−t)|cos(−t)]] = (−[[12|37]]) ÷ [[35|37]] = −[[12|37]] · [[37|35]] = −[[12|35]].
    because: The quotient identity, then dividing by [[35|37]] is multiplying by its flip, [[37|35]]; the 37 on top and the 37 on the bottom cancel.
  - do: csc(−t) = [[1|sin(−t)]] = 1 ÷ (−[[12|37]]) = −[[37|12]].
    because: The reciprocal identity; 1 divided by a fraction is its flip, and the sign stays.
  a: |-
    sin(−t) = −[[12|37]]
    cos(−t) = [[35|37]]
    tan(−t) = −[[12|35]]
    csc(−t) = −[[37|12]]
  check: 'Another route: work at t first, then use the odd rules. tan t = [[12|37]] ÷ [[35|37]] = [[12|35]], so tan(−t) = −[[12|35]]. csc t = 1 ÷ [[12|37]] = [[37|12]], so csc(−t) = −[[37|12]]. Both match. Also, ([[35|37]], −[[12|37]]) is on the unit circle, since [[1225|1369]] + [[144|1369]] = [[1369|1369]] = 1, as the point for −t must be.'
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-4-values-given-angle-unknown
- title: 'Rung 5: a negative angle inside a square'
  q: Rewrite sin²(−t) + cos(−t) so that no negative angle is left.
  steps:
  - do: 'Say what it asks: write an expression equal to this one for every t, with only t (never −t) inside sin and cos.'
    because: Knowing the goal tells you when to stop.
  - do: Read sin²(−t) as (sin(−t))².
    because: The little 2 squares the value of the sine; it is shorthand, not a new function.
  - do: (sin(−t))² = (−sin t)².
    because: Sine is an odd function, so replace sin(−t) by −sin t inside the parentheses.
  - do: (−sin t)² = sin² t.
    because: A negative times a negative is positive, so the square erases the minus.
  - do: cos(−t) = cos t.
    because: Cosine is an even function.
  - do: 'Put the pieces together: sin² t + cos t.'
    because: Each piece was replaced by something equal to it.
  a: sin² t + cos t
  check: 'Try t = 60°. The original: sin²(−60°) + cos(−60°) = (−[[√{3}|2]])² + [[1|2]] = [[3|4]] + [[2|4]] = [[5|4]]. The rewrite: sin² 60° + cos 60° = [[3|4]] + [[2|4]] = [[5|4]]. They agree. One angle cannot prove the rewrite (the steps above do that), but it catches a slip.'
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-5-a-negative-angle-inside-a-square
- title: 'Rung 6: even, odd or neither: a product'
  q: Is f(t) = sin t · cos t an even function, an odd function, or neither?
  steps:
  - do: 'Say what it asks: work out f(−t) and compare it with f(t). The same for every t means even; the opposite, −f(t), for every t means odd; anything else means neither.'
    because: Those are the definitions of an even function and an odd function.
  - do: f(−t) = sin(−t) · cos(−t).
    because: f(−t) means the same rule with −t put in wherever t was.
  - do: = (−sin t) · cos t = −(sin t · cos t).
    because: Sine is odd and cosine is even; a minus times a plus is a minus, and that minus can stand in front of the whole product.
  - do: = −f(t), so f is an odd function.
    because: sin t · cos t is f(t) itself, and this holds for every t.
  a: 'Odd: f(−t) = −f(t) for every t.'
  check: 'At t = 30°: f(30°) = [[1|2]] · [[√{3}|2]] = [[√{3}|4]], and f(−30°) = (−[[1|2]]) · [[√{3}|2]] = −[[√{3}|4]], the opposite, as an odd function must give.'
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-6-even-odd-or-neither-a-product
- title: 'Rung 7: two odd functions multiplied'
  q: Is g(t) = tan t · sin t an even function, an odd function, or neither?
  steps:
  - do: 'Say what it asks: work out g(−t) and compare it with g(t), as in rung 6.'
    because: The test is the same for any function.
  - do: g(−t) = tan(−t) · sin(−t).
    because: Put −t in wherever t was.
  - do: = (−tan t) · (−sin t).
    because: Tangent and sine are both odd functions.
  - do: = tan t · sin t = g(t).
    because: 'A minus times a minus is a plus: two odd functions multiplied give an even one.'
  - do: So g is an even function, wherever cos t ≠ 0.
    because: g(−t) came out equal to g(t); where cos t = 0, for example at 90° (cos 90° = 0), tan t has no value, and then it has none at −t either.
  a: 'Even: g(−t) = g(t) wherever cos t ≠ 0.'
  check: 'At t = 60°: g(60°) = √{3} · [[√{3}|2]] = [[3|2]], and g(−60°) = (−√{3}) · (−[[√{3}|2]]) = [[3|2]], the same value, as an even function must give.'
  id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/ladder/rung-7-two-odd-functions-multiplied
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/flash/why-is-cos-t-cos-t
  q: Why is cos(−t) = cos t and not −cos t?
  a: The point for −t is the point for t reflected across the x-axis, like a tree and its reflection in a still lake. The reflection keeps the x, which is cosine, and flips the sign of the y, which is sine. **Cos keeps, sin flips.**
- id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/flash/which-of-the-six-trig-functions
  q: Which of the six trig functions are even, and which are odd?
  a: |-
    Even functions: cosine and secant. The minus drops: cos(−t) = cos t.
    Odd functions: sine, cosecant, tangent and cotangent. The minus moves out in front: sin(−t) = −sin t.
- id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/flash/why-is-tan-t-tan-t
  q: Why is tan(−t) = −tan t?
  a: 'Tangent is sine over cosine: tan(−t) = [[sin(−t)|cos(−t)]] = [[−sin t|cos t]] = −tan t. Only the top changes sign, and a minus on top puts a minus on the whole fraction. This holds wherever cos t ≠ 0.'
- id: trigonometry/trigonometric-identities/even-and-odd-what-a-negative-angle-does/flash/rewrite-sin2-t-and-sin3-t-in-terms
  q: Rewrite sin²(−t) and sin³(−t) in terms of sin t.
  a: |-
    sin²(−t) = (sin(−t))² = (−sin t)² = sin² t
    sin³(−t) = (sin(−t))³ = (−sin t)³ = −sin³ t
    Rewrite sin(−t) as −sin t first, then apply the power: two minuses multiply to a plus, three leave a minus.
```
