---
id: "2f56909e-1b35-59ef-990e-5ed0a5f14991"
slug: equations-that-factor-like-a-quadratic
title: Equations that factor like a quadratic
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Equations that factor like a quadratic

## In plain words

A trigonometric equation such as 2 sin² t − 7 sin t − 4 = 0 looks crowded. (sin² t means sin t times itself.) The trick: cover every sin t with a sticky note marked u. What is left, 2u² − 7u − 4 = 0, is a quadratic you already know how to factor. So you solve in two stages, like finding a seat on a Ferris wheel of radius 1: first the height (the value of sin t), then the spots on the wheel at that height (the angles). No seat is ever more than 1 above or below the center, so if the algebra hands you a height of 4, nothing matches. You cross it out.

## Picture

```quarry-visual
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
  - 4.5
  hlines:
  - 4
  - -0.5
  points:
  - - 3.665191429188092
    - -0.5
    - '[[7π|6]]'
  - - 5.759586531581287
    - -0.5
    - '[[11π|6]]'
caption: 'In the worked example, 2 sin² t − 7 sin t = 4, the quadratic gives sin t = 4 or sin t = −[[1|2]]. Each answer is a flat line: y = 4 never meets the graph of y = sin t, so it is thrown out, while y = −[[1|2]] crosses it twice on one turn, at [[7π|6]] and [[11π|6]].'
```

![The graph of y = sin x for x from 0 to 2π.](./assets/diagrams/equations-that-factor-like-a-quadratic-picture-1.svg)

## Why it works

The equation looks at t only through sin t. So if an angle t makes it true, the number sin t, put in for u, makes 2u² − 7u − 4 = 0 true: sin t must be one of the quadratic's answers, −[[1|2]] or 4. And any angle whose sine is one of those answers makes the equation true. So the solutions are exactly those angles. The throw-out step comes from the unit circle: its radius is 1, and sin t is the height of a point on it, so sin t is never below −1 or above 1. The algebra cannot know that; the circle does.

## The rule

An equation a·sin² t + b·sin t + c = 0, with a ≠ 0, is a quadratic in sin t: writing u = sin t gives au² + bu + c = 0. Its solutions are the angles t with sin t = u, for each answer u of the quadratic with −1 <= u <= 1; an answer outside [−1, 1] gives no angle. Cosine works the same way. For tangent, keep every real answer, since tangent takes every real value.

## How to do it

1. Get 0 on one side: add or subtract on both sides until every term sits on the left and the right side is 0.
2. Make sure only one trig function appears (all sin t, or all cos t, or all tan t), with its square in one term.
3. Write u for that function, so sin² t becomes u² and sin t becomes u.
4. Factor the quadratic in u: pull out a common factor when there is no plain number term; otherwise split the middle term and group. Multiply back to check. An equation that comes already factored, such as (sin t − 1)(sin t + 2) = 0, skips this step.
5. Set each factor equal to 0 and solve for u (the zero-product rule). Plug each u back into the factored form to see the product is 0.
6. Put the function back: each value of u becomes a basic equation such as sin t = −[[1|2]].
7. Throw out any value of sine or cosine below −1 or above 1: no angle has it. Keep every value of tangent.
8. Solve each remaining basic equation on [0, 2π) with the reference angle and the quadrants. For sine or cosine, the values 1 and −1 give one angle each; the other values give two.
9. List all the angles in order and put each one back into the original equation.

## Table

```quarry-table
head:
- value from the factoring
- 'sin t = value: angles in [0, 2π)'
- 'cos t = value: angles in [0, 2π)'
rows:
- - "1"
  - '[[π|2]] (one angle)'
  - "0 (one angle)"
- - '[[1|2]]'
  - '[[π|6]], [[5π|6]]'
  - '[[π|3]], [[5π|3]]'
- - "0"
  - "0, π"
  - '[[π|2]], [[3π|2]]'
- - −[[1|2]]
  - '[[7π|6]], [[11π|6]]'
  - '[[2π|3]], [[4π|3]]'
- - −1
  - '[[3π|2]] (one angle)'
  - π (one angle)
- - below −1 or above 1, such as 4, −3 or −[[3|2]]
  - 'none: throw it out'
  - 'none: throw it out'
```

## Worked example

```quarry-example
title: Two values of sine, one thrown out
q: 'Solve 2 sin² t − 7 sin t = 4 for every t in [0, 2π). In plain words: find every angle on one turn that makes the left side equal 4.'
steps:
- do: 'Subtract 4 from both sides: 2 sin² t − 7 sin t − 4 = 0.'
  because: The zero-product rule, used in a moment, needs a 0 on one side. Subtracting the same number from both sides keeps them equal.
- do: 'Write u for sin t: 2u² − 7u − 4 = 0.'
  because: sin² t means (sin t)², which is u². Every t in the equation sits inside a sin t, so with this one letter the trigonometric equation becomes a plain quadratic.
- do: Find two numbers that multiply to a·c = 2·(−4) = −8 and add to b = −7. They are −8 and 1.
  because: (−8)·1 = −8 and −8 + 1 = −7. These two numbers show how to split the middle term so the four pieces group in pairs.
- do: 'Split and group: 2u² − 8u + u − 4 = 2u(u − 4) + 1(u − 4) = (2u + 1)(u − 4). So (2u + 1)(u − 4) = 0.'
  because: 'Both pairs contain (u − 4), so it comes out as a common factor. Multiply back to check: 2u² − 8u + u − 4 = 2u² − 7u − 4, the quadratic you started with.'
- do: 'Set each factor equal to 0: 2u + 1 = 0 gives u = −[[1|2]]; u − 4 = 0 gives u = 4.'
  because: 'This finds the values of u that make the product 0 (the zero-product rule). For 2u + 1 = 0, subtract 1, then divide by 2. Plug back in: u = −[[1|2]] gives (0)(−[[9|2]]) = 0, and u = 4 gives (9)(0) = 0.'
- do: 'Put sine back: sin t = −[[1|2]] or sin t = 4.'
  because: u was only a stand-in for sin t. These are values of sine, not angles yet.
- do: Throw out sin t = 4.
  because: 'sin t is the height of a point on the unit circle, whose radius is 1, so −1 <= sin t <= 1. Height 4 is far above the whole circle: no angle has sine 4.'
- do: Solve sin t = −[[1|2]]. The reference angle is [[π|6]], since sin [[π|6]] = [[1|2]]. Sine is negative in quadrants III and IV.
  because: 'This is a basic equation, solved by the reference angle and quadrant method: the reference angle gives the size, and the sign of sine picks the quadrants.'
- do: 'Quadrant III: t = π + [[π|6]] = [[7π|6]]. Quadrant IV: t = 2π − [[π|6]] = [[11π|6]].'
  because: 'In quadrant III you go half a turn, then the reference angle more; in quadrant IV you stop the reference angle short of a full turn. In sixths: [[6π|6]] + [[π|6]] = [[7π|6]] and [[12π|6]] − [[π|6]] = [[11π|6]].'
a: |-
  t = [[7π|6]]
  t = [[11π|6]]
check: 'Put each angle into the original equation 2 sin² t − 7 sin t = 4. At t = [[7π|6]], sin t = −[[1|2]], so the left side is 2·[[1|4]] − 7·(−[[1|2]]) = [[1|2]] + [[7|2]] = [[8|2]] = 4, the right side. At t = [[11π|6]], sin t is also −[[1|2]], so the same arithmetic gives 4. A second way, by picture: on the unit circle the only points at height −[[1|2]] are the two at [[7π|6]] (quadrant III) and [[11π|6]] (quadrant IV), and no point is at height 4.'
visuals:
- kind: area
  params:
    rows:
    - "2u"
    - "+1"
    cols:
    - u
    - −4
    cells:
    - - "2u²"
      - −8u
    - - u
      - −4
  caption: The four parts add to 2u² − 8u + u − 4 = 2u² − 7u − 4, so (2u + 1)(u − 4) is the right factoring.
- kind: unit_circle
  params:
    deg: 210
    label: '[[7π|6]]'
  caption: 'At [[7π|6]], in quadrant III, the point sits half a unit below the center: sin t = −[[1|2]].'
- kind: unit_circle
  params:
    deg: 330
    label: '[[11π|6]]'
  caption: 'At [[11π|6]], in quadrant IV, the point is again half a unit below the center: the second angle with sin t = −[[1|2]].'
id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/example
```

## The trap

Stopping at the values of sin t. Factoring hands you numbers such as sin t = −[[1|2]] and sin t = 4, not angles. Each number still needs two more steps: throw it out if it is below −1 or above 1, and otherwise turn it into every angle on one turn with that sine (one angle for 1 and −1, two for the others). Only those angles are the answers.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Picture the graph of y = sin t over one turn: a wave that rises to 1 and falls to −1. Each answer the quadratic gives for sin t is a flat line across that picture, and each place where the wave crosses the line is an angle. A line at 1 touches the top of the wave once. A line at [[1|2]] crosses it twice. A line at −2 passes below the whole wave and crosses nothing: that miss is the throw-out step.'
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
      - -2.5
      - 1.5
      hlines:
      - 1
      - 0.5
      - -2
      points:
      - - 1.5707963267948966
        - 1
        - '[[π|2]]'
      - - 0.5235987755982988
        - 0.5
        - '[[π|6]]'
      - - 2.6179938779914944
        - 0.5
        - '[[5π|6]]'
    caption: 'Three flat lines, three outcomes: y = 1 touches the wave once, y = [[1|2]] crosses it twice, and y = −2 never meets it.'
- label: As a story
  text: 'A Ferris wheel has radius 1, and heights are measured from its center. A friend works out on paper that your seat must be at height 4 or at height −[[1|2]]. You look up: the top seat is at height 1, so height 4 is empty sky far above the wheel. Cross it out. Height −[[1|2]] is below the center, and a seat passes it twice on every turn, once on the way down and once on the way back up. Those two moments are the two angles.'
  visual:
    kind: unit_circle
    params:
      deg: 210
      label: seat
    caption: A seat at angle [[7π|6]] is half a unit below the center of a wheel of radius 1.
- label: With small numbers
  text: 'Take cos² t − cos t − 2 = 0. Write u for cos t: u² − u − 2 = 0. Two numbers that multiply to −2 and add to −1 are −2 and 1, so (u − 2)(u + 1) = 0, and u = 2 or u = −1. Put cosine back: cos t = 2 has no angle, since cosine never goes above 1; cos t = −1 is the leftmost point of the circle: t = π on one turn, and t = π + 2kπ for every integer k in general. Check: (−1)² − (−1) − 2 = 1 + 1 − 2 = 0.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      label: π
    caption: cos t = −1 happens only at the leftmost point of the circle, once per turn, at π.
- label: Why it must be true
  text: 'The equation looks at t only through the number sin t. Two angles with the same sine, like [[π|6]] and [[5π|6]], look identical to it. So the question splits in two: which numbers u make 2u² − 7u − 4 = 0, a plain algebra question, and which angles have those numbers as their sine, a unit circle question. Splitting it this way loses nothing and adds nothing.'
  visual:
    kind: unit_circle
    params:
      deg: 150
      label: '[[5π|6]]'
    caption: '[[5π|6]] sits at the same height, [[1|2]], as [[π|6]]: an equation that sees only sin t cannot tell them apart.'
- label: Rule of thumb
  text: Algebra first, circle second, check last. The algebra does not know that sine and cosine stop at 1, so every number it hands you must pass the circle's test, from −1 to 1, before it turns into angles.
  visual:
    kind: note
    params:
      lines:
      - "1. algebra: find the values of sin t"
      - "2. filter: keep −1 <= value <= 1"
      - "3. circle: turn each kept value into angles"
      - "4. check each angle in the original"
    caption: 'Four stages in order: algebra, filter, circle, check.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: a quadratic in sine t. It means sine t plays the part that x plays in an ordinary quadratic. Read sin² t aloud as sine squared of t.'
sentence: An equation is a quadratic in sin t when, after you write one letter u for sin t, it has the form au² + bu + c = 0 with a not equal to 0.
math:
- a·sin² t + b·sin t + c = 0, with a ≠ 0
- u = sin t turns it into au² + bu + c = 0
- "2 sin² t − sin t − 1 = 0 is 2u² − u − 1 = 0"
- keep an answer u only when −1 <= u <= 1 (sine and cosine)
analogy: 'Like a box with a label: put sin t in a box marked u, do the algebra with the box, and open it only at the end to find the angles.'
visual:
  kind: note
  params:
    lines:
    - "2 sin² t − sin t − 1 = 0"
    - write u for sin t
    - "2u² − u − 1 = 0"
    - a quadratic in u
  caption: Cover each sin t with the letter u and the quadratic underneath appears.
```

## Strategy

```quarry-strategy
title: Solving a trig equation that factors like a quadratic
steps:
- 'Zero: move every term to one side so the other side is 0.'
- 'Rename: write u for the one trig function in the equation.'
- Factor the quadratic in u and multiply back to check. An equation that comes already factored skips this step.
- 'Zero-product: set each factor equal to 0 and solve for u.'
- 'Return: turn each u into a basic equation, such as sin t = −[[1|2]].'
- 'Filter: throw out any value of sine or cosine below −1 or above 1.'
- 'Angles: solve each kept equation on [0, 2π) with the reference angle and the quadrants.'
- 'Check: put every angle back into the original equation.'
flow:
- ask: Is the right side something other than 0?
  "yes": Add or subtract on both sides until one side is 0.
  "no": Go on.
- ask: Does the equation come already factored, as in (sin t − 1)(sin t + 2) = 0?
  "yes": 'Skip the factoring: set each factor equal to 0, solve for the value of the function, and go to the question about values below −1 or above 1.'
  "no": Go on.
- ask: Does only one trig function appear (sin t, or cos t, or tan t), with its square in one term?
  "yes": Write u for it and go on.
  "no": This method does not fit the equation as it stands. Equations that mix sin t and cos t are first rewritten into one function, a step taught later in this unit.
- ask: Is the plain number term missing, as in 2u² + u = 0?
  "yes": 'Pull out the common factor u. Do not divide by u: that deletes the answers where u = 0.'
  "no": Look for two whole numbers, positive or negative, that multiply to a·c and add to b.
- ask: Did you find two such numbers?
  "yes": Split the middle term with them, group, and multiply back to check.
  "no": Recheck the signs and that every term moved to one side. Every equation in this lesson that does not come already factored factors this way.
- ask: Is an answer for sin t or cos t below −1 or above 1?
  "yes": 'Throw that answer out: it gives no angle.'
  "no": Keep it. Answers for tan t are always kept.
- ask: Is a kept value of sin t or cos t equal to 1 or −1?
  "yes": 'It gives one angle on one turn: the top, bottom, right or left point of the unit circle.'
  "no": It gives two angles on one turn. Every kept value of tan t also gives two.
```

## Common mistakes

```quarry-counter
- wrong: Keeping sin t = 4 from 2 sin² t − 7 sin t − 4 = 0 and looking for an angle whose sine is 4.
  why: u = 4 does make the quadratic 0 (2·16 − 7·4 − 4 = 32 − 28 − 4 = 0), but sin t is the height of a point on a circle of radius 1. No point on that circle is at height 4, so no angle has sine 4.
  right: Write 'no angle' beside sin t = 4 and solve only sin t = −[[1|2]], which gives t = [[7π|6]] and t = [[11π|6]].
- wrong: Factoring 2 sin² t − 7 sin t = 4 as sin t (2 sin t − 7) = 4 and setting each factor equal to 4.
  why: 'The zero-product rule works only for 0. Two numbers can multiply to 4 without either one being 4: 8 × [[1|2]] = 4. Here the wrong move gives sin t = 4 or sin t = [[11|2]], both impossible, and the false verdict that nothing solves the equation.'
  right: 'Subtract 4 first: 2 sin² t − 7 sin t − 4 = 0, which factors as (2 sin t + 1)(sin t − 4) = 0 and gives the real answers [[7π|6]] and [[11π|6]].'
- wrong: Solving 2 sin² t = sin t by dividing both sides by sin t, which leaves 2 sin t = 1, so sin t = [[1|2]] and t = [[π|6]] or [[5π|6]].
  why: 'Dividing by sin t is not allowed when sin t = 0, and those are exactly angles that work: at t = 0 and t = π, sin t = 0, so the left side is 2·0² = 0 and the right side is 0. Dividing throws them away without a trace.'
  right: 'Move everything to one side and pull out the common factor: 2 sin² t − sin t = 0, so sin t (2 sin t − 1) = 0. Then sin t = 0 gives 0 and π, and sin t = [[1|2]] gives [[π|6]] and [[5π|6]]: four answers, 0, [[π|6]], [[5π|6]] and π.'
- wrong: Throwing out tan t = √{3} because √{3} ≈ 1.73 is bigger than 1.
  why: 'The limit from −1 to 1 comes from the unit circle and belongs to sine and cosine only. Tangent is sin t ÷ cos t, and a quotient can be any number: at [[π|3]] it is [[√{3}|2]] ÷ [[1|2]] = √{3}.'
  right: Keep every value of tan t. tan t = √{3} gives t = [[π|3]] and t = [[4π|3]] on one turn.
- wrong: Keeping cos t = −[[3|2]] because a fraction looks small.
  why: −[[3|2]] is −1.5, and −1.5 < −1. No point of the unit circle is farther left than −1, so no angle has cosine −[[3|2]].
  right: 'Compare each value with −1 and 1, as a decimal if that helps: −[[3|2]] = −1.5 is out, [[1|2]] = 0.5 is in. In 4 cos² t + 4 cos t − 3 = 0 only cos t = [[1|2]] survives, giving [[π|3]] and [[5π|3]].'
- wrong: Reading sin² t as sin(t²), the sine of the angle squared.
  why: The small 2 after sin squares the sine's output, not the angle. sin²([[π|6]]) = ([[1|2]])² = [[1|4]], which is not the sine of the angle ([[π|6]])².
  right: Read sin² t as (sin t)². That is exactly why writing u for sin t turns sin² t into u².
```

## Tips

- Write u = sin t at the top of your work. The letter u is a nickname: when the algebra ends, put sin t back, because the answers must be angles.
- Check the factoring before you go on: multiply the brackets back out and compare with the quadratic term by term.
- Draw a box around each value of sine or cosine that lies from −1 to 1. Only boxed values go on to the unit circle. Turn a fraction into a decimal if that helps: −[[3|2]] = −1.5 is out.
- Count before you finish: on one turn each kept value of sine or cosine gives two angles, except 1 and −1, which give one each. Every kept value of tangent gives two.
- Memory cue: find the sine, then the angle. The quadratic answers the first question; the unit circle answers the second.
- Do not divide both sides by sin t, cos t or tan t to make an equation smaller: the division drops every angle where that function is 0. Pull it out as a common factor instead, so those answers stay in.
- For the general solution of an equation in sin t, cos t or tan t, find each solution on one turn first, then add 2kπ to each one for sine and cosine (k any integer, such as −1, 0 or 2). For tangent, whose period is π, add kπ to each solution between 0 and π.

## Reminders

```quarry-remind
- skill: The zero-product rule
  text: 'If a product is 0, one of its factors is 0: (u − 3)(u + 4) = 0 means u = 3 or u = −4. It works only when the other side is 0.'
- skill: Factoring by splitting the middle term
  text: 'For au² + bu + c, find two numbers that multiply to a·c and add to b, split the middle term with them, and group. For 2u² + 5u + 3: a·c = 6, and 2 + 3 = 5, so 2u² + 2u + 3u + 3 = 2u(u + 1) + 3(u + 1) = (2u + 3)(u + 1).'
- skill: Pulling out a common factor
  text: 'When every term has a u, take it out front: 2u² + u = u(2u + 1). Multiply back to check: u·2u + u·1 = 2u² + u.'
- skill: Moving a term across the equals sign
  text: 'Do the same thing to both sides: from u² = 4u − 3, subtract 4u and add 3 to get u² − 4u + 3 = 0.'
- skill: Solving 2u + 1 = 0
  text: 'Undo the steps in reverse order: subtract 1 to get 2u = −1, then divide by 2 to get u = −[[1|2]].'
- skill: What sin² t means
  text: 'sin² t is (sin t)²: find the sine first, then square it. sin²([[π|6]]) = ([[1|2]])² = [[1|4]], and (−[[1|2]])² = [[1|4]] as well, because a negative times a negative is positive.'
- skill: Sine and cosine stay from −1 to 1
  text: On the unit circle, cos t is the x and sin t is the y of a point on a circle of radius 1, so −1 <= sin t <= 1 and −1 <= cos t <= 1. Tangent has no such limit.
- skill: A basic equation on one turn
  text: 'For sin t = −[[1|2]]: the reference angle is [[π|6]], and sine is negative in quadrants III and IV, so t = π + [[π|6]] = [[7π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
- skill: Adding and subtracting fractions of π
  text: 'Rewrite π and 2π with the same bottom first: π + [[π|6]] = [[6π|6]] + [[π|6]] = [[7π|6]], and 2π − [[π|3]] = [[6π|3]] − [[π|3]] = [[5π|3]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: already factored'
  q: 'Solve (sin t − 1)(sin t + 2) = 0 for every t in [0, 2π). In plain words: find every angle on one turn that makes the product on the left equal 0.'
  steps:
  - do: 'Set each factor equal to 0: sin t − 1 = 0 or sin t + 2 = 0.'
    because: This finds what sin t must be for the product to be 0. A product is 0 only when one of its factors is 0 (the zero-product rule), and the right side here is already 0.
  - do: 'Solve each one for sin t: sin t = 1 or sin t = −2.'
    because: 'Add 1 to both sides of the first; subtract 2 from both sides of the second. Plug back in: with sin t = 1 the product is (0)(3) = 0, and with sin t = −2 it is (−3)(0) = 0.'
  - do: Throw out sin t = −2.
    because: sin t is the height of a point on the unit circle, so it is never below −1. No angle has sine −2.
  - do: 'Solve sin t = 1: height 1 is the top of the unit circle, the point (0, 1), a quarter turn from the start, so t = [[π|2]].'
    because: Only one point of the circle sits at height 1, so this value gives one angle on one turn, not two.
  a: t = [[π|2]]
  check: 'Put t = [[π|2]] back in: sin [[π|2]] = 1, so the left side is (1 − 1)(1 + 2) = 0·3 = 0. A second way: on the unit circle the only point at height 1 is the top, at [[π|2]], and no point is as low as −2, so no other angle can work.'
  visual:
    kind: unit_circle
    params:
      deg: 90
      label: '[[π|2]]'
    caption: Height 1 is the top of the circle, reached once per turn, at [[π|2]].
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-1-already-factored
- title: 'Rung 2: a plain trinomial, one value thrown out'
  q: 'Solve cos² t + 2 cos t − 3 = 0 for every t in [0, 2π). In plain words: find every angle on one turn that makes the left side 0.'
  steps:
  - do: 'Write u for cos t: u² + 2u − 3 = 0.'
    because: cos² t means (cos t)², which is u². The right side is already 0, so nothing has to move.
  - do: 'Find two numbers that multiply to −3 and add to 2: they are 3 and −1. So u² + 2u − 3 = (u + 3)(u − 1).'
    because: "3·(−1) = −3 and 3 + (−1) = 2. When u² has no number in front, those two numbers go straight into the brackets. Multiply back to check: u² − u + 3u − 3 = u² + 2u − 3."
  - do: 'Set each factor equal to 0: u + 3 = 0 gives u = −3; u − 1 = 0 gives u = 1.'
    because: 'This finds the values of u that make the product 0. Plug back in: (−3 + 3)(−3 − 1) = 0·(−4) = 0 and (1 + 3)(1 − 1) = 4·0 = 0.'
  - do: 'Put cosine back: cos t = −3 or cos t = 1. Throw out cos t = −3.'
    because: cos t is the x-coordinate of a point on the unit circle, and no point of that circle lies left of −1.
  - do: 'Solve cos t = 1: x-coordinate 1 belongs to the rightmost point of the circle, (1, 0), so t = 0.'
    because: Only one point is that far right. A full turn, 2π, lands on the same point, but [0, 2π) leaves 2π out, so 0 is the only answer on this turn.
  a: t = 0
  check: 'Put t = 0 back in: cos 0 = 1, so the left side is 1² + 2·1 − 3 = 1 + 2 − 3 = 0. A second way: on the unit circle only the rightmost point, (1, 0), has x-coordinate 1, and no point has x-coordinate −3, so t = 0 is the only angle. The thrown-out value does solve the quadratic, (−3)² + 2·(−3) − 3 = 9 − 6 − 3 = 0; it is out only because of the circle.'
  visual:
    kind: unit_circle
    params:
      deg: 0
      label: "0"
    caption: The rightmost point, (1, 0), is the only point with x-coordinate 1, so cos t = 1 once per turn, at t = 0.
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-2-a-plain-trinomial-one-value-thrown-out
- title: 'Rung 3: no number term, so pull out a common factor'
  q: 'Solve 2 cos² t + cos t = 0 for every t in [0, 2π). In plain words: find every angle on one turn that makes the left side 0.'
  steps:
  - do: 'Write u for cos t: 2u² + u = 0.'
    because: Renaming shows the quadratic. There is no plain number term, so both terms contain u.
  - do: 'Pull out the common factor u: u(2u + 1) = 0.'
    because: 'Multiply back to check: u·2u + u·1 = 2u² + u. Do not divide both sides by u instead: dividing by a number that might be 0 deletes the answers where it is 0.'
  - do: 'Set each factor equal to 0: u = 0 or 2u + 1 = 0, so u = 0 or u = −[[1|2]].'
    because: 'This finds the values of u that make the product 0. For 2u + 1 = 0, subtract 1 and divide by 2. Plug back in: u = 0 gives 0·(2·0 + 1) = 0·1 = 0, and u = −[[1|2]] gives 2u + 1 = −1 + 1 = 0, so the product is 0.'
  - do: 'Put cosine back: cos t = 0 or cos t = −[[1|2]]. Both lie from −1 to 1, so both stay.'
    because: Neither value is below −1 or above 1.
  - do: 'Solve cos t = 0: x-coordinate 0 means the top or the bottom of the circle, so t = [[π|2]] and t = [[3π|2]].'
    because: The two points of the unit circle on the vertical axis are (0, 1) and (0, −1).
  - do: 'Solve cos t = −[[1|2]]: the reference angle is [[π|3]], since cos [[π|3]] = [[1|2]]. Cosine is negative in quadrants II and III, so t = π − [[π|3]] = [[2π|3]] and t = π + [[π|3]] = [[4π|3]].'
    because: 'The reference angle gives the size; the sign of cosine picks the quadrants. In thirds: [[3π|3]] − [[π|3]] = [[2π|3]] and [[3π|3]] + [[π|3]] = [[4π|3]].'
  - do: 'List the angles in order: [[π|2]], [[2π|3]], [[4π|3]], [[3π|2]].'
    because: Both factors give angles, and the answer is all of them.
  a: |-
    t = [[π|2]]
    t = [[2π|3]]
    t = [[4π|3]]
    t = [[3π|2]]
  check: 'At t = [[2π|3]] and t = [[4π|3]], cos t = −[[1|2]], so 2·[[1|4]] + (−[[1|2]]) = [[1|2]] − [[1|2]] = 0. At t = [[π|2]] and t = [[3π|2]], cos t = 0, so 2·0 + 0 = 0. A second way, by picture: the line y = 0 and the line y = −[[1|2]] each cross the graph of y = cos t twice on one turn, so four answers is the right count. Dividing by cos t at the start would have found only [[2π|3]] and [[4π|3]].'
  visual:
    kind: graph
    params:
      fn: cos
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
      - 0
      - -0.5
      points:
      - - 1.5707963267948966
        - 0
        - '[[π|2]]'
      - - 2.0943951023931953
        - -0.5
        - '[[2π|3]]'
      - - 4.1887902047863905
        - -0.5
        - '[[4π|3]]'
      - - 4.71238898038469
        - 0
        - '[[3π|2]]'
    caption: 'The lines y = 0 and y = −[[1|2]] each cross the graph of y = cos t twice on one turn: four answers in all.'
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-3-no-number-term-so-pull-out-a-common-factor
- title: 'Rung 4: move the terms first, with a 2 in front'
  q: 'Solve 2 sin² t + 1 = 3 sin t for every t in [0, 2π). In plain words: find every angle on one turn that makes both sides equal.'
  steps:
  - do: 'Subtract 3 sin t from both sides: 2 sin² t − 3 sin t + 1 = 0.'
    because: The zero-product rule needs 0 on one side. Write the terms from the square down, the way a quadratic is written.
  - do: 'Write u for sin t: 2u² − 3u + 1 = 0.'
    because: Renaming shows the quadratic.
  - do: 'Find two numbers that multiply to a·c = 2·1 = 2 and add to −3: they are −2 and −1. Split the middle term: 2u² − 2u − u + 1.'
    because: (−2)·(−1) = 2 and −2 + (−1) = −3. Splitting makes two pairs that share a factor.
  - do: 'Group: 2u(u − 1) − 1(u − 1) = (2u − 1)(u − 1).'
    because: 'Both pairs contain (u − 1). Multiply back to check: 2u² − 2u − u + 1 = 2u² − 3u + 1.'
  - do: 'Set each factor equal to 0: 2u − 1 = 0 gives u = [[1|2]]; u − 1 = 0 gives u = 1.'
    because: 'This finds the values of u that make the product 0. For 2u − 1 = 0, add 1 and divide by 2. Plug back in: u = [[1|2]] gives (2·[[1|2]] − 1)([[1|2]] − 1) = 0·(−[[1|2]]) = 0, and u = 1 gives (2 − 1)(1 − 1) = 1·0 = 0.'
  - do: 'Put sine back: sin t = [[1|2]] or sin t = 1. Both lie from −1 to 1, so both stay.'
    because: Nothing to throw out this time.
  - do: 'Solve sin t = [[1|2]]: the reference angle is [[π|6]]; sine is positive in quadrants I and II, so t = [[π|6]] and t = π − [[π|6]] = [[5π|6]].'
    because: 'Two quadrants share a positive sine. In sixths: [[6π|6]] − [[π|6]] = [[5π|6]].'
  - do: 'Solve sin t = 1: only the top of the circle, t = [[π|2]].'
    because: Height 1 is a single point of the circle.
  - do: 'List in order: [[π|6]], [[π|2]], [[5π|6]].'
    because: The answer is every angle from both factors.
  a: |-
    t = [[π|6]]
    t = [[π|2]]
    t = [[5π|6]]
  check: 'Use the original equation, before anything moved. At t = [[π|6]], sin t = [[1|2]]: left 2·[[1|4]] + 1 = [[3|2]], right 3·[[1|2]] = [[3|2]]. At t = [[5π|6]], sin t is also [[1|2]], so the sides match again. At t = [[π|2]], sin t = 1: left 2·1 + 1 = 3, right 3·1 = 3.'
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
      - 1
      - 0.5
      points:
      - - 0.5235987755982988
        - 0.5
        - '[[π|6]]'
      - - 1.5707963267948966
        - 1
        - '[[π|2]]'
      - - 2.6179938779914944
        - 0.5
        - '[[5π|6]]'
    caption: 'The line y = [[1|2]] crosses the graph of y = sin t twice and the line y = 1 touches it once: three answers.'
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-4-move-the-terms-first-with-a-2-in-front
- title: 'Rung 5: tangent, where nothing is thrown out'
  q: 'Solve (tan t − √{3})(tan t + 1) = 0 for every t in [0, 2π). In plain words: find every angle on one turn that makes the product on the left equal 0.'
  steps:
  - do: 'Set each factor equal to 0: tan t − √{3} = 0 or tan t + 1 = 0, so tan t = √{3} or tan t = −1.'
    because: 'This finds what tan t must be for the product to be 0 (the zero-product rule). Plug back in: (√{3} − √{3})(√{3} + 1) = 0 and (−1 − √{3})(−1 + 1) = 0.'
  - do: Keep both values, even though √{3} ≈ 1.73 is bigger than 1.
    because: The limit from −1 to 1 belongs to sine and cosine, the coordinates of a point on a circle of radius 1. Tangent is sin t ÷ cos t, and a quotient can be any number.
  - do: 'Solve tan t = √{3}: the reference angle is [[π|3]], since tan [[π|3]] = [[√{3}|2]] ÷ [[1|2]] = √{3}. Tangent is positive in quadrants I and III, so t = [[π|3]] and t = π + [[π|3]] = [[4π|3]].'
    because: Dividing by [[1|2]] is the same as multiplying by 2. Tangent is positive where sine and cosine have the same sign.
  - do: 'Solve tan t = −1: the reference angle is [[π|4]], since tan [[π|4]] = 1. Tangent is negative in quadrants II and IV, so t = π − [[π|4]] = [[3π|4]] and t = 2π − [[π|4]] = [[7π|4]].'
    because: 'Tangent is negative where sine and cosine have opposite signs. In fourths: [[4π|4]] − [[π|4]] = [[3π|4]] and [[8π|4]] − [[π|4]] = [[7π|4]].'
  - do: 'List in order: [[π|3]], [[3π|4]], [[4π|3]], [[7π|4]].'
    because: The answer is every angle from both factors.
  a: |-
    t = [[π|3]]
    t = [[3π|4]]
    t = [[4π|3]]
    t = [[7π|4]]
  check: 'At [[4π|3]] the point is (−[[1|2]], −[[√{3}|2]]), so tan t = (−[[√{3}|2]]) ÷ (−[[1|2]]) = √{3} and the first factor is 0. At [[7π|4]] the point is ([[√{2}|2]], −[[√{2}|2]]), so tan t = −1 and the second factor is 0. A second way: the two answers for each value are exactly π apart, [[4π|3]] − [[π|3]] = π and [[7π|4]] − [[3π|4]] = π, as tangent''s period of π says they must be.'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -3
      - 3
      marks:
      - asymptotes
      hlines:
      - 1.7320508075688772
      - -1
      points:
      - - 1.0471975511965976
        - 1.7320508075688772
        - '[[π|3]]'
      - - 2.356194490192345
        - -1
        - '[[3π|4]]'
      - - 4.1887902047863905
        - 1.7320508075688772
        - '[[4π|3]]'
      - - 5.497787143782138
        - -1
        - '[[7π|4]]'
    caption: The graph of y = tan t climbs to every height, so the line y = √{3}, above 1, is still crossed twice on one turn.
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-5-tangent-where-nothing-is-thrown-out
- title: 'Rung 6: a 4 in front, and a fraction out of range'
  q: 'Solve 4 cos² t + 4 cos t − 3 = 0 for every t in [0, 2π). In plain words: find every angle on one turn that makes the left side 0.'
  steps:
  - do: 'Write u for cos t: 4u² + 4u − 3 = 0.'
    because: Renaming shows the quadratic; the right side is already 0.
  - do: 'Find two numbers that multiply to a·c = 4·(−3) = −12 and add to 4: they are 6 and −2. Split the middle term: 4u² + 6u − 2u − 3.'
    because: The pairs that multiply to −12 are 1 and −12, 2 and −6, 3 and −4, 4 and −3, 6 and −2, 12 and −1. Only 6 and −2 add to 4.
  - do: 'Group: 2u(2u + 3) − 1(2u + 3) = (2u − 1)(2u + 3).'
    because: 'Both pairs contain (2u + 3). Multiply back to check: 4u² + 6u − 2u − 3 = 4u² + 4u − 3.'
  - do: 'Set each factor equal to 0: 2u − 1 = 0 gives u = [[1|2]]; 2u + 3 = 0 gives u = −[[3|2]].'
    because: 'This finds the values of u that make the product 0. For 2u + 3 = 0, subtract 3, then divide by 2. Plug back in: when u = [[1|2]], 2u = 1 and the product is (1 − 1)(1 + 3) = 0; when u = −[[3|2]], 2u = −3 and it is (−3 − 1)(−3 + 3) = 0.'
  - do: 'Put cosine back: cos t = [[1|2]] or cos t = −[[3|2]]. Throw out cos t = −[[3|2]].'
    because: '−[[3|2]] is −1.5, and −1.5 < −1. A fraction can still be out of range: no point of the unit circle is that far left.'
  - do: 'Solve cos t = [[1|2]]: the reference angle is [[π|3]]; cosine is positive in quadrants I and IV, so t = [[π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
    because: 'Two quadrants share a positive cosine. In thirds: [[6π|3]] − [[π|3]] = [[5π|3]].'
  a: |-
    t = [[π|3]]
    t = [[5π|3]]
  check: 'At t = [[π|3]], cos t = [[1|2]]: 4·[[1|4]] + 4·[[1|2]] − 3 = 1 + 2 − 3 = 0. At t = [[5π|3]], cos t is also [[1|2]], so the same arithmetic gives 0. A second way, by picture: the line y = [[1|2]] crosses the graph of y = cos t exactly twice on one turn, and the line y = −[[3|2]] runs below the whole graph. The thrown-out value does solve the quadratic, 4·[[9|4]] + 4·(−[[3|2]]) − 3 = 9 − 6 − 3 = 0; it is out only because no angle has cosine −1.5.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -2
      - 1.5
      hlines:
      - 0.5
      - -1.5
      points:
      - - 1.0471975511965976
        - 0.5
        - '[[π|3]]'
      - - 5.235987755982989
        - 0.5
        - '[[5π|3]]'
    caption: The line y = −[[3|2]] runs below the whole graph of y = cos t, so only y = [[1|2]] gives angles.
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-6-a-4-in-front-and-a-fraction-out-of-range
- title: 'Rung 7: a doubled angle inside the quadratic'
  q: 'Solve 2 cos² 2t − 5 cos 2t + 2 = 0 for every t in [0, 2π). In plain words: find every angle t on one turn that makes the left side 0, where each cosine is taken of the doubled angle 2t.'
  steps:
  - do: 'Write u for cos 2t: 2u² − 5u + 2 = 0.'
    because: The same cos 2t appears in both places, so one letter can stand for it. cos² 2t means (cos 2t)².
  - do: 'Find two numbers that multiply to a·c = 2·2 = 4 and add to −5: they are −4 and −1. Split and group: 2u² − 4u − u + 2 = 2u(u − 2) − 1(u − 2) = (2u − 1)(u − 2).'
    because: '(−4)·(−1) = 4 and −4 + (−1) = −5. Multiply back to check: 2u² − 4u − u + 2 = 2u² − 5u + 2.'
  - do: 'Set each factor equal to 0: 2u − 1 = 0 gives u = [[1|2]]; u − 2 = 0 gives u = 2.'
    because: 'This finds the values of u that make the product 0. Plug back in: u = [[1|2]] gives (2·[[1|2]] − 1)([[1|2]] − 2) = 0·(−[[3|2]]) = 0, and u = 2 gives (4 − 1)(2 − 2) = 3·0 = 0.'
  - do: 'Put cosine back: cos 2t = [[1|2]] or cos 2t = 2. Throw out cos 2t = 2.'
    because: A cosine is never above 1, whatever angle sits inside it.
  - do: 'Widen the interval: as t runs over [0, 2π), 2t runs over [0, 4π), two full turns.'
    because: Doubling every t doubles both ends of the interval, as in the lesson on multiple angles.
  - do: 'Solve cos 2t = [[1|2]] for 2t on [0, 4π): the first turn gives 2t = [[π|3]] and 2t = [[5π|3]]; adding a full turn, 2π = [[6π|3]], gives 2t = [[7π|3]] and 2t = [[11π|3]].'
    because: The reference angle is [[π|3]], cosine is positive in quadrants I and IV, and cosine repeats every full turn.
  - do: 'Divide each by 2: t = [[π|6]], [[5π|6]], [[7π|6]], [[11π|6]].'
    because: 'Dividing a fraction by 2 doubles its bottom: [[7π|3]] ÷ 2 = [[7π|6]]. All four are less than 2π = [[12π|6]], so all four lie on one turn.'
  a: |-
    t = [[π|6]]
    t = [[5π|6]]
    t = [[7π|6]]
    t = [[11π|6]]
  check: 'At t = [[7π|6]], 2t = [[7π|3]], one full turn plus [[π|3]], so cos 2t = [[1|2]] and 2·[[1|4]] − 5·[[1|2]] + 2 = [[1|2]] − [[5|2]] + 2 = 0. A second way, by counting: one kept value gives two angles per turn, and 2t makes two turns, so there must be 2·2 = 4 answers, which matches the list.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 2.5
      hlines:
      - 0.5
      - 2
      points:
      - - 0.5235987755982988
        - 0.5
        - '[[π|6]]'
      - - 2.6179938779914944
        - 0.5
        - '[[5π|6]]'
      - - 3.665191429188092
        - 0.5
        - '[[7π|6]]'
      - - 5.759586531581287
        - 0.5
        - '[[11π|6]]'
    caption: y = cos 2t makes two full waves while t makes one turn, so the line y = [[1|2]] is crossed four times and y = 2 is never reached.
  id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/ladder/rung-7-a-doubled-angle-inside-the-quadratic
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/flash/factoring-2-cos2-t-cos
  q: Factoring 2 cos² t + cos t − 1 = 0 gives cos t = [[1|2]] or cos t = −1. Are you done?
  a: |-
    No. Those are values of cos t, not angles. Both lie between −1 and 1, so each one still has to become angles on [0, 2π).
    cos t = [[1|2]]: reference angle [[π|3]], and cosine is positive in quadrants I and IV, so t = [[π|3]] and t = [[5π|3]].
    cos t = −1: the lowest value cosine reaches, so only one angle has it, t = π.
- id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/flash/solving-the-quadratic-in-u-gives
  q: Solving the quadratic in u gives u = 3 or u = −1. What do you keep if u stands for sin t? If u stands for tan t?
  a: |-
    For sin t: keep only sin t = −1, which gives t = [[3π|2]]. Throw out sin t = 3: sin t is the height of a seat on a Ferris wheel of radius 1, and no seat is ever more than 1 above the center.
    For tan t: keep both. tan t = [[sin t|cos t]], and when cos t is close to 0 that fraction can be as large as you like, positive or negative. Only sine and cosine are stuck between −1 and 1.
- id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/flash/why-does-sin-t-1-2
  q: Why does sin t = −[[1|2]] give two angles on [0, 2π), but sin t = 1 only one?
  a: |-
    sin t is the height of a seat on a Ferris wheel of radius 1. In one turn the seat passes every height between the bottom and the top twice, once on the left half and once on the right: height −[[1|2]] comes at t = [[7π|6]] and t = [[11π|6]].
    Height 1 is the very top seat, where the right and left halves meet, so it comes only once, at t = [[π|2]].
- id: trigonometry/trigonometric-equations/equations-that-factor-like-a-quadratic/flash/solve-2-sin2-t-sin
  q: Solve 2 sin² t = −sin t on [0, 2π).
  a: |-
    Get 0 on one side, which the zero-product rule needs: 2 sin² t + sin t = 0. Writing u for sin t gives 2u² + u = 0.
    There is no plain number term, so pull out the common factor: u(2u + 1) = 0. That gives sin t = 0 or sin t = −[[1|2]].
    sin t = 0 gives t = 0 and t = π; sin t = −[[1|2]] gives t = [[7π|6]] and t = [[11π|6]].
```
