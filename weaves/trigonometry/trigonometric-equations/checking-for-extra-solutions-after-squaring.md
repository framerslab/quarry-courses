---
id: "9b0eb76f-ceef-504c-aa18-c23cada96c20"
slug: checking-for-extra-solutions-after-squaring
title: Checking for extra solutions after squaring
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Checking for extra solutions after squaring

## In plain words

Some trigonometric equations mix sine and cosine in a way none of the earlier methods can untangle, so you square both sides. Squaring is like fishing with a wide net: you catch every fish you wanted, plus a few you did not. After squaring, then, each answer you find is only a **candidate**, an answer that still has to pass a test. The test is the original equation, the one you started with. Put each candidate back into it. Keep the ones that make it true and throw the others back. A candidate that fails is an **extraneous solution**: extra, not real. Squaring sin t + cos t = 1, for example, hands you four candidates on one turn, and only two pass.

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
  - -2
  - 2
  hlines:
  - 1
  - -1
  points:
  - - 0
    - 1
    - keep
  - - 1.5707963267948966
    - 1
    - keep
  - - 3.141592653589793
    - -1
    - throw out
  - - 4.71238898038469
    - -1
    - throw out
caption: On one turn, [0, 2π), the wave y = sin t + cos t meets the line y = 1 at t = 0 and t = [[π|2]] and the line y = −1 at t = π and t = [[3π|2]]; squaring counts all four meetings, and the check keeps only the first two. The right edge, 2π, starts the next turn.
```

![The graph of y = 1.4142 sin(x + π/4) for x from 0 to 2π.](./assets/diagrams/checking-for-extra-solutions-after-squaring-picture-1.svg)

## Why it works

Squaring works in one direction only. If two numbers are equal, their squares are equal, so no true answer is lost. Going back fails: 1² = 1 and (−1)² = 1, so a squared equation cannot tell 1 from −1. Squaring sin t + cos t = 1 gives (sin t + cos t)² = 1, which is true when the sum is 1 and also when the sum is −1. Every later step solves that wider equation, so the candidates include angles where the sum is −1, such as t = π. Only the original equation can tell the two kinds apart.

## The rule

If a = b, then a² = b², but a² = b² only tells you that a = b or a = −b. So squaring both sides never loses a solution and can add extraneous solutions: keep a candidate only if it makes the original equation true.

## How to do it

1. Write the original equation where you will see it at the end. It is the judge.
2. Square both sides, the whole of each side at once, keeping the middle term: (a + b)² = a² + 2ab + b².
3. Use sin² t + cos² t = 1, get 0 alone on one side, factor, and set each factor equal to 0.
4. Solve each small equation on one turn, [0, 2π). Every answer you get is a candidate.
5. Put each candidate into the original equation, not the squared one. Keep it only if the two sides match, sign included.
6. Each kept solution on one turn, a, gives the general solution t = a + 2kπ, k any integer.

## Table

```quarry-table
head:
- candidate t
- sin t
- cos t
- sin t + cos t
- keep it?
rows:
- - "0"
  - "0"
  - "1"
  - "1"
  - "yes"
- - '[[π|2]]'
  - "1"
  - "0"
  - "1"
  - "yes"
- - π
  - "0"
  - −1
  - −1
  - no, extraneous
- - '[[3π|2]]'
  - −1
  - "0"
  - −1
  - no, extraneous
```

## Worked example

```quarry-example
title: Squaring a difference, then checking
q: 'Solve cos t − sin t = 1 on one turn, [0, 2π), then write the general solution. In plain words: find every angle where the cosine minus the sine comes out to exactly 1, then describe all such angles on every turn.'
steps:
- do: 'Keep the original equation in view: cos t − sin t = 1.'
  because: It is the judge at the end. Every candidate goes back into this line, not into a later one.
- do: 'Square both sides: (cos t − sin t)² = 1² = 1.'
  because: Two different functions sit on the left, and none of the earlier methods joins them. Squaring will make cos² t + sin² t appear, which the identity turns into 1. Doing the same thing to both sides keeps them equal.
- do: 'Expand the left side: cos² t − 2 cos t sin t + sin² t = 1.'
  because: (a − b)² = a² − 2ab + b² with a = cos t and b = sin t. The middle term −2 cos t sin t must stay.
- do: 'Replace cos² t + sin² t with 1: 1 − 2 cos t sin t = 1.'
  because: sin² t + cos² t = 1 for every angle, so the two squares together are worth 1.
- do: 'Subtract 1 from both sides, then divide both sides by −2: cos t sin t = 0.'
  because: This puts 0 alone on one side, which the zero-product rule needs. Subtracting 1 leaves −2 cos t sin t = 0, and 0 ÷ (−2) = 0.
- do: 'Use the zero-product rule: cos t = 0 or sin t = 0.'
  because: A product is 0 only when one of its factors is 0, so this step finds every angle that could make the product 0.
- do: Solve each on one turn. cos t = 0 at t = [[π|2]] and t = [[3π|2]]; sin t = 0 at t = 0 and t = π. The candidates are 0, [[π|2]], π and [[3π|2]].
  because: 'cos t is the x-coordinate on the unit circle, 0 at the top (0, 1) and the bottom (0, −1); sin t is the y-coordinate, 0 at (1, 0) and (−1, 0). Plug one back in: at t = [[π|2]], cos t · sin t = 0 · 1 = 0.'
- do: 'Check t = 0 in the original: cos 0 − sin 0 = 1 − 0 = 1. Keep it.'
  because: The left side matches the right side, 1. In the table picture, this is the first 1 in the output row.
- do: 'Check t = [[π|2]]: cos [[π|2]] − sin [[π|2]] = 0 − 1 = −1, not 1. Throw it out.'
  because: The left side is −1. It passed the squared equation only because (−1)² = 1, so it is an extraneous solution.
- do: 'Check t = π: cos π − sin π = −1 − 0 = −1, not 1. Throw it out.'
  because: Again the left side is −1, the sign that squaring hid.
- do: 'Check t = [[3π|2]]: cos [[3π|2]] − sin [[3π|2]] = 0 − (−1) = 1. Keep it.'
  because: Subtracting −1 is the same as adding 1, so the left side is 1 and matches.
- do: 'Write the general solution: t = 2kπ or t = [[3π|2]] + 2kπ, k any integer.'
  because: The period of cosine and sine is 2π, so each kept answer comes back every full turn; 0 + 2kπ is written 2kπ.
a: |-
  On one turn: t = 0 and t = [[3π|2]]
  General solution: t = 2kπ or t = [[3π|2]] + 2kπ, k any integer
  Extraneous: [[π|2]] and π
check: 'Second way: move sin t across first, cos t = 1 + sin t, and square: cos² t = 1 + 2 sin t + sin² t. Replace cos² t with 1 − sin² t and subtract 1 − sin² t from both sides: 0 = 2 sin² t + 2 sin t = 2 sin t (sin t + 1). So sin t = 0 (t = 0 or π) or sin t = −1 (t = [[3π|2]]), only three candidates this time. In cos t − sin t = 1: at 0, 1 − 0 = 1; at π, −1 − 0 = −1, out; at [[3π|2]], 0 − (−1) = 1. The same two answers survive: 0 and [[3π|2]].'
visual:
  kind: fntable
  params:
    in: t
    out: cos t − sin t
    x:
    - "0"
    - '[[π|2]]'
    - π
    - '[[3π|2]]'
    "y":
    - "1"
    - −1
    - −1
    - "1"
    solve: "1"
  caption: The two 1s in the output row point up to 0 and [[3π|2]], the kept answers; the −1s mark the fakes that squaring let in.
id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/example
```

## The trap

Writing the candidates as the answer. After squaring sin t + cos t = 1, the list 0, [[π|2]], π, [[3π|2]] looks finished, but at t = π the left side is sin π + cos π = 0 + (−1) = −1, not 1, and [[3π|2]] fails the same way. Put every candidate back into the original equation, never the squared one, before you write the answer.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'Start with x = 3. It has one answer, 3. Square both sides: x² = 9. Now two numbers work, 3 and −3, because (−3)² = 9 as well. Put each one back into x = 3: 3 = 3 is true, −3 = 3 is false. Squaring turned one answer into two candidates, and the original equation threw one back. Trig equations do the same thing, with angles in place of 3 and −3.'
  visual:
    kind: note
    params:
      lines:
      - 'x = 3: one answer'
      - 'x² = 9: candidates 3 and −3'
      - 'back into x = 3: 3 passes, −3 fails'
    caption: Squaring doubled the list, and the first equation cut it back to one.
- label: As a picture
  text: 'On the unit circle, cos t is the x-coordinate and sin t is the y-coordinate, so sin t + cos t = 1 asks for a point whose two coordinates add to 1. Squaring gives four candidates, the points where the circle crosses the axes: (1, 0) at t = 0, (0, 1) at t = [[π|2]], (−1, 0) at t = π and (0, −1) at t = [[3π|2]]. Adding coordinates gives 1 + 0 = 1, 0 + 1 = 1, −1 + 0 = −1 and 0 + (−1) = −1. The last two sums have the right size and the wrong sign, and size is all that squaring can see.'
  visual:
    kind: unit_circle
    params:
      deg: 180
      label: (−1, 0)
    caption: At t = π the point is (−1, 0), whose coordinates add to −1, so π passes the squared equation and fails sin t + cos t = 1.
- label: As a story
  text: 'A friend tells you their apartment is one floor away from yours. That could be the floor above or the floor below: the message keeps the distance and loses the direction. Squaring does the same to a number. The square depends only on how far the number is from 0, not on which side of 0 it is on, so 1 and −1 both square to 1. You knock on both doors, the candidates, and only the original equation tells you which door is your friend''s.'
- label: Why it must be true
  text: 'Equal numbers have equal squares, so every true answer survives squaring. The reverse fails: a² = b² says only that a and b are the same distance from 0, so a = b or a = −b. Once you square sin t + cos t = 1, you are solving two equations at once, sin t + cos t = 1 or sin t + cos t = −1, and no algebra step on the squared equation can tell them apart; only a check in the original can. The card shows the whole chain: every line after the squaring accepts all four candidates, and only the last line, the check, sorts them.'
  visual:
    kind: note
    params:
      lines:
      - (sin t + cos t)² = 1
      - sin² t + 2 sin t cos t + cos² t = 1
      - "1 + 2 sin t cos t = 1"
      - sin t cos t = 0
      - sin t = 0 or cos t = 0
      - 'candidates on [0, 2π): 0, [[π|2]], π, [[3π|2]]'
      - 'check in sin t + cos t = 1: keep 0 and [[π|2]]'
    caption: The squaring chain for sin t + cos t = 1 on one turn, [0, 2π), ending in the check that keeps 0 and [[π|2]].
- label: Rule of thumb
  text: Square it, then check it. Each time you square both sides, write CHECK in the margin, and do not write the answer until every candidate has gone back into the very first line of your work.
```

## Ways to say and write it

```quarry-forms
words: Say “π is an extraneous solution” (ek-STRAY-nee-us). It means π came out of the work but does not solve the original equation.
sentence: An extraneous solution is a candidate that the squared equation accepts and the original equation rejects.
math:
- '(sin π + cos π)² = (−1)² = 1: the squared equation accepts π'
- 'sin π + cos π = −1 ≠ 1: the original equation rejects π'
- 'on [0, 2π): candidates {0, [[π|2]], π, [[3π|2]]}; solutions {0, [[π|2]]}; extraneous {π, [[3π|2]]}'
- a² = b² means a = b or a = −b
- 'graph words: y = sin t + cos t meets the line y = −1 at t = π, not the line y = 1'
analogy: 'A fish that came up in your net but is the wrong kind: it was caught along with the rest, and you throw it back.'
visual:
  kind: graph
  params:
    fn: square
    a: 1
    b: 1
    h: 0
    k: 0
    xr:
    - -2.5
    - 2.5
    yr:
    - -0.5
    - 4
    hlines:
    - 1
    points:
    - - -1
      - 1
      - −1
    - - 1
      - 1
      - "1"
  caption: 'The line at height 1 meets y = x² twice, at x = −1 and at x = 1: squaring sends both numbers to 1, so it cannot tell them apart.'
```

## Strategy

```quarry-strategy
title: Solving by squaring, then checking
steps:
- 'Write the original equation where you will see it at the end: it is the judge.'
- 'Pick a shape: square both sides as they stand, or first move one term across so each side holds a single function.'
- 'Square the whole of each side, keeping the middle term: (a − b)² = a² − 2ab + b².'
- Use sin² t + cos² t = 1 to cancel the squares or to rewrite everything in one function.
- Get 0 alone on one side, factor, and set each factor equal to 0.
- 'Solve each small equation on one turn, [0, 2π): these are the candidates.'
- Put each candidate into the original equation and keep it only if both sides match, sign included.
- For the general solution, add 2kπ to each kept answer.
flow:
- ask: Can an earlier method finish the equation without squaring (one function after an identity, a quadratic that factors, or tan t = c)?
  "yes": 'Use that method: it adds no fake answers. Check the answers anyway.'
  "no": Square both sides and go on.
- ask: Did you square both sides anywhere in your work?
  "yes": Treat every answer as a candidate and check each one in the original equation.
  "no": Your answers are solutions; a quick check still catches slips.
- ask: At this candidate, do the two sides of the original equation match, sign included?
  "yes": Keep it.
  "no": 'Throw it out: it is an extraneous solution.'
- ask: Does the question ask for every solution?
  "yes": Write the general solution t = a + 2kπ for each kept answer a.
  "no": List each kept solution on one turn.
```

## Common mistakes

```quarry-counter
- wrong: 'Checking the candidates in the squared equation: at t = π, (sin π + cos π)² = (0 + (−1))² = 1 is true, so π looks like an answer.'
  why: The squared equation is the one that produced the candidates, so every candidate passes it. It cannot tell a sum of 1 from a sum of −1.
  right: 'Check in the original equation: sin π + cos π = 0 + (−1) = −1 ≠ 1, so π is an extraneous solution.'
- wrong: 'Squaring each term on its own: sin t + cos t = 1 becomes sin² t + cos² t = 1.'
  why: '(a + b)² is not a² + b²: the middle term 2ab goes missing. Worse, sin² t + cos² t = 1 is true for every angle, so it would say every t is a solution, yet t = π gives 0 + (−1) = −1.'
  right: 'Square the whole side: (sin t + cos t)² = sin² t + 2 sin t cos t + cos² t = 1 + 2 sin t cos t.'
- wrong: Assuming squaring always adds fakes and throwing out some candidates without checking them.
  why: 'Sometimes every candidate passes. √{1 + sin t} = 1 squares to 1 + sin t = 1, so sin t = 0 and t = 0 or π, and both pass: √{1 + 0} = 1.'
  right: Check every candidate, one at a time, and keep exactly the ones that pass, whether that is all, some or none.
- wrong: Adding 2kπ to all four candidates of sin t + cos t = 1 and calling that the general solution.
  why: 'The fakes repeat every turn too: at t = π + 2π = 3π the sum is still 0 + (−1) = −1.'
  right: 'Check on one turn first, then add 2kπ only to the survivors: t = 2kπ or t = [[π|2]] + 2kπ.'
```

## Tips

- Memory device: “Square it, then check it.” Squaring opens the door to fakes, and the original equation is the bouncer who checks every ticket.
- Check the sign before the size. At each candidate, ask whether the left side of the original equation is positive or negative; if the right side is 1 and the left side is negative, throw the candidate out at once.
- The fakes follow a pattern: the fakes of sin t + cos t = 1, π and [[3π|2]], are exactly the answers of sin t + cos t = −1, because both equations square to the same equation.
- Two routes make a good second check. Squaring cos t − sin t = 1 as it stands gives four candidates, and moving sin t across first gives three, yet both end at 0 and [[3π|2]].
- Squaring can add answers, while dividing both sides by something that can be 0, such as cos t, can lose them. After either move, look back at the original equation.
- When both sides can never be negative, as with a square root equal to a positive number, squaring adds no fakes: two numbers that are 0 or more with the same square are equal. Check anyway; it takes a minute.

## Reminders

```quarry-remind
- skill: Squaring a sum or a difference
  text: '(a + b)² = a² + 2ab + b² and (a − b)² = a² − 2ab + b²: (x + 3)² = x² + 6x + 9, not x² + 9.'
- skill: The Pythagorean identity
  text: 'sin² t + cos² t = 1 for every angle, so sin² t = 1 − cos² t: at t = [[π|6]], [[1|4]] + [[3|4]] = 1.'
- skill: Moving a term across
  text: 'Adding the same thing to both sides keeps an equation true: add cos t to both sides of sin t − cos t = 1 to get sin t = 1 + cos t.'
- skill: Distributing
  text: 'A number in front multiplies every piece in the brackets: 3(1 − c²) = 3 − 3c².'
- skill: The zero-product rule
  text: 'If A · B = 0, then A = 0 or B = 0, and it works only with 0 alone on one side: 2 sin t cos t = 0 gives sin t = 0 or cos t = 0.'
- skill: Factoring
  text: Pull out a common factor, 2s² + 2s = 2s(s + 1), or find two brackets, 2c² + c − 1 = (2c − 1)(c + 1). Multiply back to check.
- skill: Sine and cosine where the circle meets the axes
  text: 'cos t is the x-coordinate and sin t the y-coordinate: (1, 0) at t = 0, (0, 1) at [[π|2]], (−1, 0) at π, (0, −1) at [[3π|2]].'
- skill: The reference angle and quadrant method
  text: 'sin t = [[√{2}|2]]: reference angle [[π|4]], sine positive in quadrants I and II, so t = [[π|4]] and t = π − [[π|4]] = [[3π|4]].'
- skill: Fractions of π
  text: 'Write both over the same bottom before adding: π + [[π|3]] = [[3π|3]] + [[π|3]] = [[4π|3]].'
- skill: Sign rules
  text: A negative times a negative is positive, (−1)² = (−1)(−1) = 1; subtracting a negative adds, 0 − (−1) = 0 + 1 = 1.
- skill: The square-root sign
  text: '√{x} means the root that is not negative: √{9} = 3, never −3.'
- skill: The general solution
  text: 'The period of sine and cosine is 2π, so a kept answer a gives t = a + 2kπ, k any integer (…, −1, 0, 1, …): t = [[π|2]] + 2kπ.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: watch squaring add answers'
  q: 'Solve cos t = −[[√{3}|2]] on one turn by squaring both sides on purpose, then check. You could solve it directly; squaring here lets you watch what squaring does. In plain words: find the angles on one turn whose cosine is −[[√{3}|2]].'
  steps:
  - do: 'Square both sides: cos² t = [[3|4]].'
    because: (−[[√{3}|2]])² = (−[[√{3}|2]]) · (−[[√{3}|2]]) = [[3|4]], since a negative times a negative is positive and √{3} · √{3} = 3.
  - do: 'List every value of cos t whose square is [[3|4]]: cos t = [[√{3}|2]] or cos t = −[[√{3}|2]].'
    because: Both [[√{3}|2]] and −[[√{3}|2]] square to [[3|4]]. This is the moment the minus sign gets lost.
  - do: 'Solve cos t = [[√{3}|2]]: t = [[π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
    because: cos [[π|6]] = [[√{3}|2]], so the reference angle is [[π|6]]; cosine is positive in quadrants I and IV.
  - do: 'Solve cos t = −[[√{3}|2]]: t = π − [[π|6]] = [[5π|6]] and t = π + [[π|6]] = [[7π|6]].'
    because: The same reference angle, placed in quadrants II and III, where cosine is negative.
  - do: 'Check the four candidates in cos t = −[[√{3}|2]]: cos [[π|6]] = [[√{3}|2]], throw out; cos [[5π|6]] = −[[√{3}|2]], keep; cos [[7π|6]] = −[[√{3}|2]], keep; cos [[11π|6]] = [[√{3}|2]], throw out.'
    because: Only the original equation still knows the cosine must be negative. In the table picture, only the columns holding −[[√{3}|2]] are lit.
  a: |-
    t = [[5π|6]] and t = [[7π|6]]
    Extraneous: [[π|6]] and [[11π|6]]
  check: 'Second way: solve cos t = −[[√{3}|2]] directly, without squaring. The reference angle is [[π|6]] and cosine is negative in quadrants II and III, so t = [[5π|6]] and t = [[7π|6]], the same pair. Squaring doubled the list from 2 to 4, and the check cut it back to 2.'
  visual:
    kind: fntable
    params:
      in: t
      out: cos t
      x:
      - '[[π|6]]'
      - '[[5π|6]]'
      - '[[7π|6]]'
      - '[[11π|6]]'
      "y":
      - '[[√{3}|2]]'
      - −[[√{3}|2]]
      - −[[√{3}|2]]
      - '[[√{3}|2]]'
      solve: −[[√{3}|2]]
    caption: The two cells holding −[[√{3}|2]] point up to [[5π|6]] and [[7π|6]], the answers that survive the check.
  id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/ladder/rung-1-watch-squaring-add-answers
- title: 'rung 2: square a whole sum'
  q: 'Solve sin t + cos t = −1 on one turn, then write the general solution. In plain words: find the angles where the sine plus the cosine comes out to exactly −1.'
  steps:
  - do: 'Square both sides: (sin t + cos t)² = (−1)² = 1.'
    because: Doing the same thing to both sides keeps them equal, and squaring will make sin² t + cos² t appear.
  - do: 'Expand the left side: sin² t + 2 sin t cos t + cos² t = 1.'
    because: (a + b)² = a² + 2ab + b² with a = sin t and b = cos t; the middle term is 2 sin t cos t.
  - do: 'Replace sin² t + cos² t with 1, then subtract 1 from both sides: 2 sin t cos t = 0.'
    because: The identity sin² t + cos² t = 1 gives 1 + 2 sin t cos t = 1, and subtracting 1 leaves 0 alone on the right.
  - do: 'Use the zero-product rule: sin t = 0 or cos t = 0. The candidates are 0 and π (where sin t = 0) and [[π|2]] and [[3π|2]] (where cos t = 0).'
    because: "2 is not 0, so one of sin t and cos t must be 0. Read both off the points where the unit circle meets the axes."
  - do: 'Check in sin t + cos t = −1. At 0: 0 + 1 = 1, throw out. At [[π|2]]: 1 + 0 = 1, throw out. At π: 0 + (−1) = −1, keep. At [[3π|2]]: −1 + 0 = −1, keep.'
    because: The squared equation cannot see the sign and the original can. The two fakes are the angles where the sum is 1.
  - do: 'Write the general solution: t = π + 2kπ or t = [[3π|2]] + 2kπ, k any integer.'
    because: The period of sine and cosine is 2π, so each kept answer comes back every full turn.
  a: |-
    On one turn: t = π and t = [[3π|2]]
    General solution: t = π + 2kπ or t = [[3π|2]] + 2kπ, k any integer
    Extraneous: 0 and [[π|2]]
  check: 'Second way: move cos t across first, sin t = −1 − cos t, and square: sin² t = 1 + 2 cos t + cos² t. Replace sin² t with 1 − cos² t and subtract 1 − cos² t from both sides: 0 = 2 cos² t + 2 cos t = 2 cos t (cos t + 1). So cos t = 0 (t = [[π|2]] or [[3π|2]]) or cos t = −1 (t = π). In sin t + cos t = −1: at [[π|2]], 1 + 0 = 1, out; at π, 0 + (−1) = −1; at [[3π|2]], −1 + 0 = −1. The same pair survives: π and [[3π|2]].'
  visual:
    kind: unit_circle
    params:
      deg: 270
      label: (0, −1)
    caption: At t = [[3π|2]] the point is (0, −1), and 0 + (−1) = −1, so [[3π|2]] is a real answer of sin t + cos t = −1.
  id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/ladder/rung-2-square-a-whole-sum
- title: 'rung 3: move a term first, then square'
  q: 'Solve sin t − cos t = 1 on one turn by first moving cos t to the right side. In plain words: find the angles where the sine minus the cosine is exactly 1.'
  steps:
  - do: 'Add cos t to both sides: sin t = 1 + cos t.'
    because: With one function alone on the left, its square is the single term sin² t, which the identity can replace.
  - do: 'Square both sides: sin² t = 1 + 2 cos t + cos² t.'
    because: (1 + cos t)² = 1² + 2 · 1 · cos t + cos² t, and squaring both sides keeps them equal.
  - do: 'Replace sin² t with 1 − cos² t: 1 − cos² t = 1 + 2 cos t + cos² t.'
    because: From sin² t + cos² t = 1. Now cos t is the only function left.
  - do: 'Subtract 1 − cos² t from both sides: 0 = 2 cos² t + 2 cos t.'
    because: 'This gets 0 alone on one side: 1 − 1 = 0, and cos² t − (−cos² t) = 2 cos² t.'
  - do: 'Factor and use the zero-product rule: 0 = 2 cos t (cos t + 1), so cos t = 0 or cos t = −1.'
    because: "2 cos t divides both terms. Plug one back in to see it work: with cos t = −1, 2(−1)(−1 + 1) = 2(−1)(0) = 0."
  - do: 'List the candidates: cos t = 0 at [[π|2]] and [[3π|2]]; cos t = −1 at π.'
    because: On the unit circle x = 0 at the top and the bottom, and x = −1 at the far left. This route gives only three candidates.
  - do: 'Check in sin t − cos t = 1. At [[π|2]]: 1 − 0 = 1, keep. At π: 0 − (−1) = 1, keep. At [[3π|2]]: −1 − 0 = −1, throw out.'
    because: 'Subtracting −1 adds 1. At [[3π|2]] the moved equation sin t = 1 + cos t reads −1 = 1: equal size, opposite sign, which squaring cannot see. In the table picture, the −1 under [[3π|2]] is the fake.'
  a: |-
    On one turn: t = [[π|2]] and t = π
    General solution: t = [[π|2]] + 2kπ or t = π + 2kπ, k any integer
    Extraneous: [[3π|2]]
  check: 'Second way: square without moving anything. (sin t − cos t)² = 1 becomes sin² t − 2 sin t cos t + cos² t = 1, so 1 − 2 sin t cos t = 1 and sin t cos t = 0. The candidates are now 0, [[π|2]], π and [[3π|2]]. In sin t − cos t = 1: at 0, 0 − 1 = −1; at [[π|2]], 1 − 0 = 1; at π, 0 − (−1) = 1; at [[3π|2]], −1 − 0 = −1. The survivors are again [[π|2]] and π, though the candidate list was different.'
  visual:
    kind: fntable
    params:
      in: t
      out: sin t − cos t
      x:
      - '[[π|2]]'
      - π
      - '[[3π|2]]'
      "y":
      - "1"
      - "1"
      - −1
      solve: "1"
    caption: The two 1s in the output row point up to [[π|2]] and π, the kept answers; the −1 under [[3π|2]] is the fake.
  id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/ladder/rung-3-move-a-term-first-then-square
- title: 'rung 4: a square root on one side'
  q: 'Solve √{1 − sin t} = cos t on one turn. In plain words: find the angles where the square root of 1 − sin t equals the cosine. The square-root sign always means the root that is not negative.'
  steps:
  - do: 'Square both sides: 1 − sin t = cos² t.'
    because: 'Squaring undoes the root: (√{1 − sin t})² = 1 − sin t. The inside is never negative, since sin t is at most 1, so the root always exists.'
  - do: 'Replace cos² t with 1 − sin² t: 1 − sin t = 1 − sin² t.'
    because: From sin² t + cos² t = 1. Now sin t is the only function left.
  - do: 'Subtract 1 from both sides, then add sin² t to both sides: sin² t − sin t = 0.'
    because: 'This gets 0 alone on one side: −sin t = −sin² t becomes sin² t − sin t = 0.'
  - do: 'Factor: sin t (sin t − 1) = 0, so sin t = 0 or sin t = 1.'
    because: 'sin t divides both terms, then the zero-product rule. Plug back: with sin t = 1, 1 · (1 − 1) = 0.'
  - do: 'List the candidates: sin t = 0 at 0 and π; sin t = 1 at [[π|2]].'
    because: On the unit circle y = 0 at (1, 0) and (−1, 0), and y = 1 at the top, (0, 1).
  - do: 'Check in √{1 − sin t} = cos t. At 0: √{1 − 0} = 1 and cos 0 = 1, keep. At [[π|2]]: √{1 − 1} = 0 and cos [[π|2]] = 0, keep. At π: √{1 − 0} = 1 but cos π = −1, throw out.'
    because: A square root is never negative, so it can never equal −1. Squaring hid that, because 1² and (−1)² are both 1.
  a: |-
    On one turn: t = 0 and t = [[π|2]]
    General solution: t = 2kπ or t = [[π|2]] + 2kπ, k any integer
    Extraneous: π
  check: 'Second way, by signs: the left side is a square root, so it is never negative, and any answer needs cos t ≥ 0. Where both sides are 0 or more, equal squares do mean equal numbers, so there squaring adds no fakes. Of the candidates 0, [[π|2]] and π, the ones with cos t ≥ 0 are 0 (cos 0 = 1) and [[π|2]] (cos [[π|2]] = 0), while cos π = −1. The same pair: 0 and [[π|2]].'
  visual:
    kind: note
    params:
      lines:
      - √{1 − sin t} is never negative
      - cos π = −1 is negative
      - so t = π cannot be an answer
      - 'kept: t = 0 and t = [[π|2]]'
    caption: A square root can never equal a negative number, which is why π fails.
  id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/ladder/rung-4-a-square-root-on-one-side
- title: 'rung 5: a number in front and two brackets to find'
  q: 'Solve √{3} sin t + cos t = 1 on one turn. In plain words: find the angles where √{3} times the sine, plus the cosine, is exactly 1.'
  steps:
  - do: 'Subtract cos t from both sides: √{3} sin t = 1 − cos t.'
    because: One function on each side keeps the squares short.
  - do: 'Square both sides: 3 sin² t = 1 − 2 cos t + cos² t.'
    because: (√{3} sin t)² = (√{3})² · sin² t = 3 sin² t, and (1 − cos t)² = 1 − 2 cos t + cos² t.
  - do: 'Replace sin² t with 1 − cos² t: 3 − 3 cos² t = 1 − 2 cos t + cos² t.'
    because: From sin² t + cos² t = 1; the 3 multiplies both pieces, 3(1 − cos² t) = 3 − 3 cos² t.
  - do: 'Subtract 3 and add 3 cos² t on both sides: 0 = 4 cos² t − 2 cos t − 2.'
    because: 'This gets 0 alone on one side: 1 − 3 = −2 and cos² t + 3 cos² t = 4 cos² t.'
  - do: 'Divide both sides by 2: 0 = 2 cos² t − cos t − 1.'
    because: Smaller numbers factor with less work, and 0 ÷ 2 = 0.
  - do: 'Factor: 0 = (2 cos t + 1)(cos t − 1).'
    because: 'Multiply back to check: 2 cos² t − 2 cos t + cos t − 1 = 2 cos² t − cos t − 1.'
  - do: 'Set each bracket equal to 0: cos t = −[[1|2]] or cos t = 1.'
    because: 'The zero-product rule finds the cosines that make the product 0. Plug back: with cos t = −[[1|2]], 2(−[[1|2]]) + 1 = −1 + 1 = 0.'
  - do: 'List the candidates: cos t = 1 at t = 0; cos t = −[[1|2]] at t = [[2π|3]] and t = [[4π|3]].'
    because: 'Reference angle [[π|3]], with cosine negative in quadrants II and III: π − [[π|3]] = [[2π|3]] and π + [[π|3]] = [[4π|3]].'
  - do: 'Check t = 0: √{3} · 0 + 1 = 1. Keep it.'
    because: sin 0 = 0 and cos 0 = 1.
  - do: 'Check t = [[2π|3]]: √{3} · [[√{3}|2]] + (−[[1|2]]) = [[3|2]] − [[1|2]] = 1. Keep it.'
    because: sin [[2π|3]] = [[√{3}|2]] and cos [[2π|3]] = −[[1|2]], and √{3} · √{3} = 3.
  - do: 'Check t = [[4π|3]]: √{3} · (−[[√{3}|2]]) + (−[[1|2]]) = −[[3|2]] − [[1|2]] = −2, not 1. Throw it out.'
    because: 'In the moved equation √{3} sin t = 1 − cos t, the two sides were −[[3|2]] and [[3|2]]: equal size, opposite sign, exactly what squaring cannot see. In the table picture, the −2 under [[4π|3]] is the fake.'
  a: |-
    On one turn: t = 0 and t = [[2π|3]]
    General solution: t = 2kπ or t = [[2π|3]] + 2kπ, k any integer
    Extraneous: [[4π|3]]
  check: 'Second way: square the whole left side without moving anything. (√{3} sin t + cos t)² = 1 gives 3 sin² t + 2√{3} sin t cos t + cos² t = 1. Write 3 sin² t as 2 sin² t + sin² t and use sin² t + cos² t = 1: 2 sin² t + 2√{3} sin t cos t = 0, so 2 sin t (sin t + √{3} cos t) = 0. Either sin t = 0, giving t = 0 or π, or sin t = −√{3} cos t, which means tan t = −√{3} (cos t = 0 would force sin t = 0 too, and they are never 0 together), giving t = [[2π|3]] or [[5π|3]]. In the original: at 0 and at [[2π|3]] the left side is 1; at π it is 0 + (−1) = −1; at [[5π|3]] it is −[[3|2]] + [[1|2]] = −1. The same pair survives: 0 and [[2π|3]].'
  visual:
    kind: fntable
    params:
      in: t
      out: √{3} sin t + cos t
      x:
      - "0"
      - '[[2π|3]]'
      - '[[4π|3]]'
      "y":
      - "1"
      - "1"
      - −2
      solve: "1"
    caption: Only the columns holding 1 survive, 0 and [[2π|3]]; at [[4π|3]] the left side is −2.
  id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/ladder/rung-5-a-number-in-front-and-two-brackets-to-find
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/flash/what-is-an-extraneous-solution
  q: What is an extraneous solution?
  a: 'A candidate you get after squaring that does not make the original equation true. It is like an unwanted fish in a wide net: throw it back.'
- id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/flash/what-does-squaring-both-sides-do
  q: What does squaring both sides do to the answers of an equation, and why?
  a: |-
    It keeps every true answer, because if a = b, then a² = b².
    It can add answers that fail the original equation, because a² = b² is also true when a = −b: 1² and (−1)² are both 1.
- id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/flash/after-squaring-sin-t-cos
  q: After squaring sin t + cos t = 1, should you test the candidate t = π in the squared equation or in the original one?
  a: |-
    In the original one.
    The squared equation passes every candidate, π included: (sin π + cos π)² = (−1)² = 1.
    The original catches it: sin π + cos π = 0 + (−1) = −1, not 1, so t = π is extraneous.
- id: trigonometry/trigonometric-equations/checking-for-extra-solutions-after-squaring/flash/squaring-sin-t-cos-t
  q: 'Squaring sin t − cos t = 1 and solving leads to four candidates on one turn: 0, [[π|2]], π and [[3π|2]]. Which ones make the original equation true?'
  a: |-
    [[π|2]] and π.
    sin [[π|2]] − cos [[π|2]] = 1 − 0 = 1, and sin π − cos π = 0 − (−1) = 0 + 1 = 1.
    At 0 and at [[3π|2]] the left side is −1, not 1, so those two are extraneous.
```
