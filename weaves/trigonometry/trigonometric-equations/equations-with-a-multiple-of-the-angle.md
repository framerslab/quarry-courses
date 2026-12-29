---
id: "239d62d4-bb6d-5922-8210-afd73da484cb"
slug: equations-with-a-multiple-of-the-angle
title: Equations with a multiple of the angle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Equations with a multiple of the angle

## In plain words

Picture two runners on a round track, starting side by side. While the slow runner does one lap, the fast runner, going twice as fast, does two. In sin 2t, the sine of 2 times t, the angle t is the slow runner and the doubled angle 2t is the fast one: while t goes once around the circle, from 0 to 2π, 2t goes around twice, from 0 to 4π. The fast runner passes each spot twice as often, so sin 2t = [[1|2]] has twice as many answers on one turn as sin t = [[1|2]]: four instead of two. The method follows the fast runner: find every value of 2t that works, on both laps, then divide each by 2.

## Picture

```quarry-visual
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
  - -1.5
  - 1.5
  compare:
    fn: sin
    A: 1
    w: 1
    phi: 0
    B: 0
  hlines:
  - 0.5
  points:
  - - 0.2617993877991494
    - 0.5
    - '[[π|12]]'
  - - 1.3089969389957472
    - 0.5
    - '[[5π|12]]'
  - - 3.4033920413889427
    - 0.5
    - '[[13π|12]]'
  - - 4.4505895925855405
    - 0.5
    - '[[17π|12]]'
caption: On one turn the dashed y = sin t meets the line y = [[1|2]] twice, while the solid y = sin 2t fits two waves into the same stretch and meets it four times, at the four answers.
```

![The graph of y = sin 2x for x from 0 to 2π, solid, beside y = sin x, dashed.](./assets/diagrams/equations-with-a-multiple-of-the-angle-picture-1.svg)

## Why it works

Take one turn, 0 <= t < 2π, and multiply every part by 2. Multiplying by a positive number keeps the inequality signs, so 0 <= 2t < 4π: the angle inside the sine covers two full turns. Sine repeats every full turn, so each solution on the first turn has a partner on the second, 2π later. Two turns, twice as many solutions; with 3t, three turns and three times as many. If you searched 2t only from 0 to 2π, dividing by 2 would give only values of t from 0 to π, losing every answer in the second half of the turn.

## The rule

To solve a trigonometric equation such as sin(nt) = c, cos(nt) = c or tan(nt) = c for 0 <= t < 2π: the inside angle u = nt runs over 0 <= u < 2nπ, which is n full turns. Find every u on that stretch, then divide each one by n. For a positive whole number n, that gives n times as many solutions as the plain equation, such as sin t = c, has on one turn.

## How to do it

1. Say what is asked: every solution on one turn, that is, every angle t with 0 <= t < 2π that makes the equation true.
2. Get the sine, cosine or tangent alone on one side, the way you would solve for x.
3. Give the inside angle, the angle the function acts on, a nickname: u = 2t (or u = 3t, and so on).
4. Stretch the interval: multiply both ends of 0 <= t < 2π by the number in front of t. For 2t that gives 0 <= u < 4π, two turns.
5. Solve for u on the first turn with the reference angle and the quadrant signs.
6. Add 2π to each of those answers, again and again, keeping every result that is below the new end.
7. Divide each u by the number in front of t, and simplify the fraction.
8. Check: the count should be the number of turns times the count on one turn; then put each t back into the original equation.

## Table

```quarry-table
head:
- Equation
- The inside angle runs over
- Turns of the inside angle
- Solutions on one turn of t, when the plain equation has 2
rows:
- - sin t = c
  - '[0, 2π)'
  - "1"
  - "2"
- - sin 2t = c
  - '[0, 4π)'
  - "2"
  - "4"
- - sin 3t = c
  - '[0, 6π)'
  - "3"
  - "6"
- - sin 4t = c
  - '[0, 8π)'
  - "4"
  - "8"
- - sin([[t|2]]) = c
  - '[0, π)'
  - half of one
  - "0, 1 or 2: list them and check each"
```

## Worked example

```quarry-example
title: 'sin 2t = [[1|2]] on one turn: four answers'
q: Solve sin 2t = [[1|2]] for 0 <= t < 2π.
steps:
- do: 'Say what the question asks: find every angle t on one turn whose double, 2t, has sine [[1|2]].'
  because: Naming the target reminds you that the answer is a list of every such t, not a single angle.
- do: 'Call the inside angle u, so u = 2t and the equation reads sin u = [[1|2]]. Multiply each part of 0 <= t < 2π by 2: 0 <= u < 4π.'
  because: u is a nickname for 2t, which turns the problem into the basic kind you already solve. Multiplying by the positive number 2 keeps the inequality signs, and the stretch from 0 to 4π is two full turns, so both must be searched.
- do: Solve sin u = [[1|2]] on the first turn. The reference angle is [[π|6]], because sin [[π|6]] = [[1|2]]. Sine is positive in quadrants I and II, so u = [[π|6]] and u = π − [[π|6]] = [[5π|6]].
  because: 'This is the method for one turn: the special value gives the reference angle, and the sign of [[1|2]] picks the quadrants.'
- do: 'Add one full turn, 2π = [[12π|6]], to each: u = [[π|6]] + [[12π|6]] = [[13π|6]] and u = [[5π|6]] + [[12π|6]] = [[17π|6]].'
  because: 'On the second lap the angle passes the same two spots again: adding 2π brings the point back to where it was. Both values are less than 4π = [[24π|6]], so both stay.'
- do: 'Try one more turn: [[13π|6]] + [[12π|6]] = [[25π|6]] and [[17π|6]] + [[12π|6]] = [[29π|6]].'
  because: 'Both are more than [[24π|6]] = 4π, past the end of the stretch, so the search stops with four values of u: [[π|6]], [[5π|6]], [[13π|6]], [[17π|6]].'
- do: 'Divide each u by 2: t = [[π|12]], [[5π|12]], [[13π|12]], [[17π|12]].'
  because: 'u = 2t, so t is half of u. Halving a fraction doubles its bottom: [[13π|6]] ÷ 2 = [[13π|12]].'
- do: 'Put each one back. 2 · [[π|12]] = [[π|6]] and 2 · [[5π|12]] = [[5π|6]]: both have sine [[1|2]]. 2 · [[13π|12]] = [[13π|6]], which is [[π|6]] plus a full turn, and 2 · [[17π|12]] = [[17π|6]], which is [[5π|6]] plus a full turn: sine [[1|2]] again.'
  because: Every answer must make the original equation true, and adding a full turn never changes a sine.
a: |-
  t = [[π|12]]
  t = [[5π|12]]
  t = [[13π|12]]
  t = [[17π|12]]
check: 'Second way, with the general solution: every solution of sin u = [[1|2]] is u = [[π|6]] + 2kπ or u = [[5π|6]] + 2kπ. Halve them: t = [[π|12]] + kπ or t = [[5π|12]] + kπ. k = 0 gives [[π|12]] and [[5π|12]]; k = 1 gives [[13π|12]] and [[17π|12]]; k = 2 gives [[25π|12]] and [[29π|12]], both past 2π = [[24π|12]]. The same four answers, and the count matches: two per turn times two turns.'
visual:
  kind: coterminal
  params:
    a: 30
    b: 390
  caption: '[[π|6]] (30°) and [[13π|6]] (390°) end on the same side, so both have sine [[1|2]].'
id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/example
```

## The trap

Solving for 2t only on the usual one turn, 0 <= 2t < 2π, and then dividing by 2. That finds only the answers with t less than π and quietly loses the rest: for sin 2t = [[1|2]] it gives t = [[π|12]] and [[5π|12]] and misses [[13π|12]] and [[17π|12]]. Stretch the interval before you solve, 0 <= 2t < 4π, and do all the adding of 2π on 2t before you divide.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Picture the arrow that draws an angle from the center of the unit circle. While the arrow for t sweeps one full turn, the arrow for 2t sweeps two, ending at 4π, which is 720°. The spots where sine is [[1|2]] sit at [[π|6]] and [[5π|6]], and the 2t arrow passes each spot once on every lap: two spots, two laps, four passes, four solutions.'
  visual:
    kind: angle
    params:
      deg: 720
      hi: term
      label: "2t: two turns"
    caption: 'When t makes one full turn, 2t makes two: 720°, which is 4π.'
- label: As a story
  text: In twelve hours the hour hand of a clock goes around once, while the minute hand, twelve times as fast, goes around twelve times. How often does the minute hand point straight up in those twelve hours? Twelve times, once per lap. A faster hand meets every spot more often. In sin 2t the angle 2t moves twice as fast as t, so during one turn of t it meets each solution spot twice.
- label: With small numbers
  text: 'In the table, the top row holds the four answers t and the bottom row holds their doubles 2t. Look at the last two columns: [[13π|12]] is more than π, in the second half of the turn, and its double [[13π|6]] is more than 2π. Take away one full turn: [[13π|6]] − [[12π|6]] = [[π|6]], so sin 2t = sin [[π|6]] = [[1|2]]: a real solution. A search of 2t that stopped at 2π would reach only the first two columns.'
  visual:
    kind: fntable
    params:
      in: t
      out: "2t"
      x:
      - '[[π|12]]'
      - '[[5π|12]]'
      - '[[13π|12]]'
      - '[[17π|12]]'
      "y":
      - '[[π|6]]'
      - '[[5π|6]]'
      - '[[13π|6]]'
      - '[[17π|6]]'
    caption: 'Each answer t on top, its double 2t below: the last two doubles are past 2π, on the second lap.'
- label: Why it must be true
  text: 'Two facts settle it. First, multiplying 0 <= t < 2π by 2 gives 0 <= 2t < 4π, so the inside angle covers two turns. Second, adding π to t adds 2π to 2t, because 2(t + π) = 2t + 2π, and a full turn lands on the same spot: sin(2t + 2π) = sin 2t. So every answer t between 0 and π has a twin t + π between π and 2π, and the count doubles.'
  visual:
    kind: note
    params:
      lines:
      - "0 <= t < 2π"
      - 'times 2: 0 <= 2t < 4π'
      - "2(t + π) = 2t + 2π"
      - sin(2t + 2π) = sin 2t
      - every answer t below π has a twin t + π
    caption: Doubling the interval and the twin rule, on one card.
```

## Ways to say and write it

```quarry-forms
words: 'Say it out loud as: sine of two t equals c. The 2 belongs to the angle: double t first, then take the sine.'
sentence: The sine of twice the angle t equals c, and the job is to find every angle t on one turn that makes it true.
math:
- sin 2t = c
- sin(2t) = c
- u = 2t, so sin u = c
- "0 <= t < 2π gives 0 <= 2t < 4π"
- t in [0, 2π) gives 2t in [0, 4π)
analogy: 'Two runners on one track: while the slow one runs one lap, the fast one runs two and passes every flag twice.'
visual:
  kind: number_line
  params:
    lo: 0
    hi: 12.5664
    lo_closed: true
    hi_closed: false
    lo_label: "0"
    hi_label: "4π"
    marks:
    - - 3.1416
      - lap 1
    - - 6.2832
      - "2π"
    - - 9.4248
      - lap 2
  caption: 'The doubled angle 2t runs from 0 up to 4π, with 4π left out: two laps of the circle, each 2π long.'
```

## Strategy

```quarry-strategy
title: Solving an equation with a multiple of the angle
steps:
- 'Get it alone: put sin, cos or tan of the multiple angle by itself on one side.'
- 'Rename: call the inside angle u, so sin 2t = c becomes sin u = c.'
- 'Stretch: multiply both ends of 0 <= t < 2π by the number in front of t. That is the stretch u covers.'
- 'Solve: find u on the first turn with the reference angle and the quadrant signs.'
- 'Add turns: add 2π to each of those answers, again and again, keeping only values below the end of the stretch.'
- 'Shrink: divide every u by the number in front of t.'
- 'Check: count the answers, check the spacing between partners, and put each t back in.'
flow:
- ask: Is the sine, cosine or tangent alone on one side?
  "yes": Go on.
  "no": 'Get it alone first: undo the adding, then the multiplying, as you would for 2x + 1 = 0.'
- ask: Is the angle inside a multiple of t, such as 2t, 3t or [[t|2]]?
  "yes": Call that angle u and go on.
  "no": 'It is a basic equation: solve it on one turn with the reference angle and the quadrants.'
- ask: Is the number n in front of t a whole number?
  "yes": 'u runs over 0 <= u < 2nπ, n full turns: find the answers on the first turn, then add 2π to each, n − 1 times.'
  "no": Multiply the ends by it anyway and keep only the values of u inside that stretch. For [[t|2]], u runs over 0 <= u < π, half a turn, and t = 2u at the end.
- ask: Did a value of u land exactly on the end of the stretch, such as 4π?
  "yes": 'Drop it: the end of the stretch is left out, because it comes from t = 2π, which is not in the turn.'
  "no": Keep every value below the end.
- ask: For a whole number n, is the count n times the count for one turn?
  "yes": Divide every u by n and put each t back in.
  "no": Look for a lap you skipped or a value past the end, then count again.
```

## Common mistakes

```quarry-counter
- wrong: For sin 2t = [[1|2]], find 2t = [[π|6]] and [[5π|6]] on one turn, divide by 2, and stop at t = [[π|12]] and [[5π|12]].
  why: "2t runs from 0 to 4π, two turns, and this searched only the first, so every answer with t from π to 2π is missing. t = [[13π|12]] works: 2 · [[13π|12]] = [[13π|6]], a full turn past [[π|6]], and its sine is [[1|2]]."
  right: 'Search 0 <= 2t < 4π: 2t = [[π|6]], [[5π|6]], [[13π|6]], [[17π|6]], so t = [[π|12]], [[5π|12]], [[13π|12]], [[17π|12]].'
- wrong: 'Divide the 2 away as if it multiplied the sine: sin 2t = 1, so sin t = [[1|2]], so t = [[π|6]] or [[5π|6]].'
  why: 'The 2 sits inside the sine, on the angle, so sin 2t is not 2 sin t. At t = [[π|4]]: sin 2t = sin [[π|2]] = 1, but 2 sin [[π|4]] = 2 · [[√{2}|2]] = √{2} ≈ 1.41 (rounded). And t = [[π|6]] fails the original: sin(2 · [[π|6]]) = sin [[π|3]] = [[√{3}|2]], not 1.'
  right: 'Solve for the whole angle first: 2t = [[π|2]] or [[5π|2]] on the two turns, then divide: t = [[π|4]] or [[5π|4]].'
- wrong: 'Divide first, then add the full turn to t: from t = [[π|12]] add 2π to get [[25π|12]], which is past 2π, and decide there is nothing more.'
  why: 'Adding 2π to t adds 4π to 2t: two laps at once, which jumps over the answer in between. One full turn of 2t is only half a turn of t.'
  right: 'Add 2π to 2t before dividing, or add π to t afterward: [[π|12]] + π = [[π|12]] + [[12π|12]] = [[13π|12]], a solution.'
- wrong: For sin 2t = 0, count 2t = 4π as an answer, giving t = 2π.
  why: One turn, 0 <= t < 2π, leaves out 2π because it is the same spot as 0, which is already counted. So the stretch 0 <= 2t < 4π leaves out 4π.
  right: "2t = 0, π, 2π, 3π, so t = 0, [[π|2]], π, [[3π|2]]: four answers."
- wrong: Expect two answers for cos([[t|2]]) = −[[1|2]] and keep both u = [[2π|3]] and u = [[4π|3]].
  why: 'The number in front of t is [[1|2]], so the inside angle covers 0 <= [[t|2]] < π, only half a turn. u = [[4π|3]] is past π: it would need t = [[8π|3]], more than 2π.'
  right: 'Keep u = [[2π|3]] only, so t = 2 · [[2π|3]] = [[4π|3]]: one answer.'
```

## Tips

- Count before you solve: the number in front of t tells how many turns the inside angle makes. For sin 2t = [[1|2]] expect 2 turns × 2 answers = 4. Any other count means a lap was skipped or a value past the end slipped in.
- Twin check: for sin 2t and cos 2t the answers come in pairs exactly π apart, like [[π|12]] and [[13π|12]], because adding π to t adds a full turn to 2t. For 3t the step between partners is [[2π|3]]; for tan 2t it is [[π|2]].
- Memory cue: **stretch, solve, shrink**. Stretch the interval by the number in front of t, solve on the long stretch, then shrink every answer by dividing by that number.
- Do all the adding of 2π on the inside angle, and divide only at the very end.
- Answers like [[3π|8]] or [[π|12]] are fine. Only the inside angle has to be a special angle; t itself can be any fraction of π.
- When the number in front of t is between 0 and 1, as in [[t|2]], the inside angle covers less than one turn, so expect the same number of answers or fewer, never more. Check each candidate against the end of the stretch.

## Reminders

```quarry-remind
- skill: Multiplying an inequality by a positive number
  text: 'The signs stay as they are: multiply each part of 0 <= t < 2π by 2 to get 0 <= 2t < 4π. Only a negative number would flip them.'
- skill: Adding a full turn to a fraction of π
  text: 'Write 2π with the same bottom first, then add the tops: [[π|6]] + 2π = [[π|6]] + [[12π|6]] = [[13π|6]].'
- skill: Dividing a fraction by a whole number
  text: 'Multiply the bottom by that number: [[13π|6]] ÷ 2 = [[13π|12]]. Then simplify if top and bottom share a factor: [[4π|6]] = [[2π|3]].'
- skill: Comparing with the end of the stretch
  text: 'Give both the same bottom: is [[17π|6]] less than 4π? 4π = [[24π|6]], and 17 < 24, so yes.'
- skill: The method for one turn
  text: 'sin u = [[1|2]]: the reference angle is [[π|6]]; sine is positive in quadrants I and II, so u = [[π|6]] and π − [[π|6]] = [[5π|6]].'
- skill: Getting one unknown alone
  text: 'Undo the adding, then the multiplying: 2x + √{2} = 0 gives 2x = −√{2}, then x = −[[√{2}|2]]. The same moves free cos 2t.'
- skill: The general solution
  text: 'Every solution of sin u = c or cos u = c repeats each full turn: u = a + 2kπ for any whole number k, positive, negative or zero. For tangent the step is π: u = a + kπ.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: sin 2t = 1'
  q: Solve sin 2t = 1 for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn whose double, 2t, has sine 1.'
    because: The answer is a list of every such t; naming it keeps you from stopping at the first.
  - do: 'Let u = 2t. Multiply each part of 0 <= t < 2π by 2: 0 <= u < 4π.'
    because: The inside angle covers two full turns, so both must be searched.
  - do: 'On the first turn, sin u = 1 only at the top of the unit circle: u = [[π|2]].'
    because: Sine is the height of the point on the unit circle, and only the very top point has height 1. So each turn holds one answer here, not two.
  - do: 'Add one full turn, 2π = [[4π|2]]: u = [[π|2]] + [[4π|2]] = [[5π|2]]. One more turn would give [[9π|2]].'
    because: '[[5π|2]] is less than 4π = [[8π|2]], so it stays; [[9π|2]] is more, so the search stops.'
  - do: 'Divide each u by 2: t = [[π|4]] and t = [[5π|4]].'
    because: t is half of u, and halving a fraction doubles its bottom.
  a: |-
    t = [[π|4]]
    t = [[5π|4]]
  check: 'Put back: 2 · [[π|4]] = [[π|2]], and sin [[π|2]] = 1; 2 · [[5π|4]] = [[5π|2]], which is [[π|2]] plus a full turn, so its sine is 1 too. Second way: adding π to t adds a full turn to 2t, so the answers should sit π apart, and [[5π|4]] − [[π|4]] = [[4π|4]] = π. One answer per turn, two turns, two answers.'
  visual:
    kind: unit_circle
    params:
      deg: 90
      coords: false
      label: '[[π|2]]'
    caption: 'Sine is 1 only at the top of the circle, at [[π|2]]: one spot per lap.'
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-1-almost-trivial-sin-2t-1
- title: 'Rung 2: the usual four, cos 2t = [[1|2]]'
  q: Solve cos 2t = [[1|2]] for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn whose double, 2t, has cosine [[1|2]].'
    because: The same kind of question as the worked example, with cosine in place of sine.
  - do: Let u = 2t, so 0 <= u < 4π.
    because: Doubling every part of one turn gives two turns.
  - do: 'First turn: the reference angle is [[π|3]], because cos [[π|3]] = [[1|2]]. Cosine is positive in quadrants I and IV, so u = [[π|3]] and u = 2π − [[π|3]] = [[5π|3]].'
    because: 'Cosine is the x coordinate, and it is positive on the right half of the circle: quadrants I and IV. Gotcha: these are not the sine quadrants, I and II.'
  - do: 'Add 2π = [[6π|3]] to each: u = [[7π|3]] and u = [[11π|3]].'
    because: Both are less than 4π = [[12π|3]], so both stay. One more 2π gives [[13π|3]] and [[17π|3]], past the end.
  - do: 'Divide each u by 2: t = [[π|6]], [[5π|6]], [[7π|6]], [[11π|6]].'
    because: t is half of u, and halving doubles the bottom.
  a: |-
    t = [[π|6]]
    t = [[5π|6]]
    t = [[7π|6]]
    t = [[11π|6]]
  check: 'Second way, with the general solution: u = [[π|3]] + 2kπ or u = [[5π|3]] + 2kπ, so t = [[π|6]] + kπ or t = [[5π|6]] + kπ. k = 0 gives [[π|6]] and [[5π|6]]; k = 1 gives [[7π|6]] and [[11π|6]]; k = 2 gives [[13π|6]] and [[17π|6]], past 2π = [[12π|6]]. The same four. Put one back: 2 · [[11π|6]] = [[11π|3]], which is [[5π|3]] plus a full turn, and cos [[5π|3]] = [[1|2]].'
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-2-the-usual-four-cos-2t-1-2
- title: 'Rung 3: the open end, sin 2t = 0'
  q: Solve sin 2t = 0 for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn whose double, 2t, has sine 0.'
    because: The answer is the full list of such t.
  - do: Let u = 2t, so 0 <= u < 4π.
    because: 'Two turns for the doubled angle. Notice the end: 4π is left out, in the same way that 2π is left out of one turn.'
  - do: 'First turn: sin u = 0 where the height is 0, at the two points on the horizontal axis: u = 0 and u = π.'
    because: Sine is the height of the point on the unit circle, and the height is 0 at the right end (angle 0) and the left end (angle π).
  - do: 'Add 2π: u = 2π and u = 3π. One more turn: u = 4π and u = 5π.'
    because: "2π and 3π are less than 4π, so they stay. Gotcha: 4π is the end itself, which is left out, and 5π is past it."
  - do: 'Divide each u by 2: t = 0, [[π|2]], π, [[3π|2]].'
    because: 't is half of u: 0 ÷ 2 = 0, π ÷ 2 = [[π|2]], 2π ÷ 2 = π and 3π ÷ 2 = [[3π|2]].'
  a: |-
    t = 0
    t = [[π|2]]
    t = π
    t = [[3π|2]]
  check: 'Put back: the doubles are 0, π, 2π and 3π, all points on the horizontal axis, so each has sine 0. Second way: adding π to t adds a full turn to 2t, so the answers pair up π apart, and they do: 0 with π, [[π|2]] with [[3π|2]]. The dropped u = 4π would give t = 2π, the same spot as t = 0, which is already on the list.'
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 12.5664
      lo_closed: true
      hi_closed: false
      lo_label: "0"
      hi_label: "4π"
      marks:
      - - 3.1416
        - π
      - - 6.2832
        - "2π"
      - - 9.4248
        - "3π"
    caption: u = 0, π, 2π and 3π lie inside [0, 4π); 4π is the open end, so it is not an answer.
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-3-the-open-end-sin-2t-0
- title: 'Rung 4: get it alone first, 2 cos 2t + √{2} = 0'
  q: Solve 2 cos 2t + √{2} = 0 for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn that makes 2 cos 2t + √{2} equal to 0.'
    because: The cosine is not alone yet, so the first job is to free it.
  - do: 'Subtract √{2} from both sides: 2 cos 2t = −√{2}. Divide both sides by 2: cos 2t = −[[√{2}|2]].'
    because: 'This finds the one value the cosine must have, the same way 2x + √{2} = 0 gives x = −[[√{2}|2]]. Plug it back to see: 2 · (−[[√{2}|2]]) + √{2} = −√{2} + √{2} = 0.'
  - do: Let u = 2t, so 0 <= u < 4π.
    because: Two turns for the doubled angle.
  - do: 'First turn: the reference angle is [[π|4]], because cos [[π|4]] = [[√{2}|2]]. Cosine is negative in quadrants II and III, so u = π − [[π|4]] = [[3π|4]] and u = π + [[π|4]] = [[5π|4]].'
    because: 'Cosine is the x coordinate, negative on the left half of the circle: quadrants II and III.'
  - do: 'Add 2π = [[8π|4]] to each: u = [[11π|4]] and u = [[13π|4]].'
    because: Both are less than 4π = [[16π|4]], so both stay; one more 2π gives [[19π|4]] and [[21π|4]], past the end.
  - do: 'Divide each u by 2: t = [[3π|8]], [[5π|8]], [[11π|8]], [[13π|8]].'
    because: 'Halving doubles the bottom. Gotcha: these are not special angles, and that is fine; only the inside angle 2t has to be one.'
  a: |-
    t = [[3π|8]]
    t = [[5π|8]]
    t = [[11π|8]]
    t = [[13π|8]]
  check: 'Second way, with the general solution: u = [[3π|4]] + 2kπ or u = [[5π|4]] + 2kπ, so t = [[3π|8]] + kπ or t = [[5π|8]] + kπ. k = 0 gives [[3π|8]] and [[5π|8]]; k = 1 gives [[3π|8]] + [[8π|8]] = [[11π|8]] and [[5π|8]] + [[8π|8]] = [[13π|8]]; k = 2 is past 2π. Put one back: 2 · [[11π|8]] = [[11π|4]], which is [[3π|4]] plus a full turn, so 2 cos 2t + √{2} = 2 · (−[[√{2}|2]]) + √{2} = 0.'
  visual:
    kind: quadrants
    params: {}
    caption: Cosine is negative in quadrants II and III, so cos u = −[[√{2}|2]] has one answer in each on every turn.
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-4-get-it-alone-first-2-cos-2t-2-0
- title: 'Rung 5: tangent, tan 2t = √{3}'
  q: Solve tan 2t = √{3} for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn whose double, 2t, has tangent √{3}.'
    because: Same method; only the function and its quadrants change.
  - do: Let u = 2t, so 0 <= u < 4π.
    because: Two turns for the doubled angle.
  - do: 'First turn: the reference angle is [[π|3]], because tan [[π|3]] = [[√{3}|2]] ÷ [[1|2]] = √{3} (dividing by [[1|2]] is the same as multiplying by 2). Tangent is positive in quadrants I and III, so u = [[π|3]] and u = π + [[π|3]] = [[4π|3]].'
    because: 'Tangent is sine divided by cosine, so it is positive where the two share a sign: quadrant I (both positive) and quadrant III (both negative). Gotcha: quadrant III means π + [[π|3]], not π − [[π|3]].'
  - do: 'Add 2π = [[6π|3]] to each: u = [[7π|3]] and u = [[10π|3]].'
    because: Both are less than 4π = [[12π|3]], so both stay; one more 2π gives [[13π|3]] and [[16π|3]], past the end.
  - do: 'Divide each u by 2: t = [[π|6]], [[4π|6]] = [[2π|3]], [[7π|6]], [[10π|6]] = [[5π|3]].'
    because: Halving doubles the bottom; then [[4π|6]] and [[10π|6]] simplify by dividing top and bottom by 2.
  a: |-
    t = [[π|6]]
    t = [[2π|3]]
    t = [[7π|6]]
    t = [[5π|3]]
  check: 'Second way, with the period of tangent, π: every solution is u = [[π|3]] + kπ, so t = [[π|6]] + k · [[π|2]]. k = 0, 1, 2, 3 give [[π|6]], [[4π|6]] = [[2π|3]], [[7π|6]], [[10π|6]] = [[5π|3]]; k = 4 gives [[13π|6]], past 2π. The same four, each [[π|2]] after the one before.'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -4
      - 4
      hlines:
      - 1.7320508075688772
      points:
      - - 0.5235987755982988
        - 1.7320508075688772
        - '[[π|6]]'
      - - 2.0943951023931953
        - 1.7320508075688772
        - '[[2π|3]]'
      - - 3.665191429188092
        - 1.7320508075688772
        - '[[7π|6]]'
      - - 5.235987755982989
        - 1.7320508075688772
        - '[[5π|3]]'
      marks:
      - asymptotes
    caption: y = tan 2t repeats every [[π|2]], so the line y = √{3} meets it four times on one turn, [[π|2]] apart.
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-5-tangent-tan-2t-3
- title: 'Rung 6: three turns, sin 3t = [[√{2}|2]]'
  q: Solve sin 3t = [[√{2}|2]] for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn whose triple, 3t, has sine [[√{2}|2]].'
    because: The number in front of t is now 3, not 2.
  - do: 'Let u = 3t. Multiply each part of 0 <= t < 2π by 3: 0 <= u < 6π.'
    because: 'Three full turns, so expect three times as many answers: 2 × 3 = 6.'
  - do: 'First turn: the reference angle is [[π|4]], because sin [[π|4]] = [[√{2}|2]]. Sine is positive in quadrants I and II, so u = [[π|4]] and u = π − [[π|4]] = [[3π|4]].'
    because: 'The method for one turn: reference angle, then the quadrants where sine is positive.'
  - do: 'Add 2π = [[8π|4]] twice: first u = [[9π|4]] and [[11π|4]], then u = [[17π|4]] and [[19π|4]].'
    because: The second and third laps pass the same two spots. All are less than 6π = [[24π|4]]; one more 2π gives [[25π|4]], past the end.
  - do: 'Divide each u by 3: t = [[π|12]], [[3π|12]] = [[π|4]], [[9π|12]] = [[3π|4]], [[11π|12]], [[17π|12]], [[19π|12]].'
    because: 't is a third of u, and dividing a fraction by 3 multiplies its bottom by 3. Gotcha: divide by 3 here, not by 2. Then simplify where top and bottom share a 3.'
  a: |-
    t = [[π|12]]
    t = [[π|4]]
    t = [[3π|4]]
    t = [[11π|12]]
    t = [[17π|12]]
    t = [[19π|12]]
  check: 'Count: 2 per turn times 3 turns is 6. Spacing: adding [[2π|3]] = [[8π|12]] to t adds 2π to 3t, so partners sit [[8π|12]] apart, and they do: [[π|12]], [[9π|12]], [[17π|12]] and [[3π|12]], [[11π|12]], [[19π|12]]. Put one back: 3 · [[19π|12]] = [[19π|4]], which is [[3π|4]] plus 4π, two full turns, so its sine is [[√{2}|2]].'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 3
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      hlines:
      - 0.7071067811865476
      points:
      - - 0.2617993877991494
        - 0.7071067811865476
        - '[[π|12]]'
      - - 0.7853981633974483
        - 0.7071067811865476
        - '[[π|4]]'
      - - 2.356194490192345
        - 0.7071067811865476
        - '[[3π|4]]'
      - - 2.8797932657906435
        - 0.7071067811865476
        - '[[11π|12]]'
      - - 4.4505895925855405
        - 0.7071067811865476
        - '[[17π|12]]'
      - - 4.974188368183839
        - 0.7071067811865476
        - '[[19π|12]]'
    caption: 'y = sin 3t makes three waves on one turn, and each wave crosses the line y = [[√{2}|2]] twice: six solutions.'
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-6-three-turns-sin-3t-2-2
- title: 'Rung 7: genuinely hard, half the angle, cos([[t|2]]) = −[[1|2]]'
  q: Solve cos([[t|2]]) = −[[1|2]] for 0 <= t < 2π.
  steps:
  - do: 'Say what it asks: every t on one turn whose half, [[t|2]], has cosine −[[1|2]].'
    because: This time the number in front of t is [[1|2]], so the inside angle moves slower than t.
  - do: 'Let u = [[t|2]]. Divide each part of 0 <= t < 2π by 2: 0 <= u < π.'
    because: 'Dividing by the positive number 2 keeps the inequality signs. Gotcha: the stretch shrinks; the inside angle covers only half a turn, the top half of the circle.'
  - do: 'Solve cos u = −[[1|2]] on a full first turn: the reference angle is [[π|3]], and cosine is negative in quadrants II and III, so u = π − [[π|3]] = [[2π|3]] or u = π + [[π|3]] = [[4π|3]].'
    because: The method for one turn lists every candidate; the next step keeps only the ones inside the stretch.
  - do: 'Keep only u less than π: [[2π|3]] is less than [[3π|3]] = π, so it stays; [[4π|3]] is more, so it goes. No turns are added.'
    because: u never reaches π, so it never gets to quadrant III, let alone a second lap.
  - do: 'Undo the halving: t = 2u = 2 · [[2π|3]] = [[4π|3]].'
    because: u = [[t|2]], so t is twice u.
  a: t = [[4π|3]]
  check: 'Put it back: [[4π|3]] ÷ 2 = [[4π|6]] = [[2π|3]], and cos [[2π|3]] = −[[1|2]]. The dropped value u = [[4π|3]] would need t = [[8π|3]], more than 2π = [[6π|3]], so it really is outside. Second way, the picture: as t goes from 0 to 2π, y = cos([[t|2]]) falls steadily from 1 toward −1, half a wave, so it crosses the height −[[1|2]] exactly once.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 0.5
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      hlines:
      - -0.5
      points:
      - - 4.1887902047863905
        - -0.5
        - '[[4π|3]]'
    caption: On one turn of t, y = cos([[t|2]]) makes only half a wave, so it meets the line y = −[[1|2]] once.
  id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/ladder/rung-7-genuinely-hard-half-the-angle-cos-t-2-1-2
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/flash/picture-two-runners-on-a-round
  q: Picture two runners on a round track. In sin 2t, which angle is the fast runner, and how many laps does it run while t runs one?
  a: |-
    The doubled angle 2t.
    Two laps: while t goes from 0 to 2π, 2t goes from 0 to 4π.
- id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/flash/on-one-turn-sin-t
  q: On one turn, cos t = −[[√{2}|2]] has two solutions. How many does cos 3t = −[[√{2}|2]] have for 0 <= t < 2π?
  a: |-
    Six.
    Multiply both ends of 0 <= t < 2π by 3: the inside angle covers 0 <= 3t < 6π, three full turns.
    Each turn gives two solutions, and 3 × 2 = 6.
- id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/flash/one-solution-of-sin-2t
  q: One solution of sin 2t = [[1|2]] is t = [[π|12]]. Why is adding 2π to t the wrong way to look for more?
  a: |-
    It lands on [[25π|12]], past the end of the turn 0 <= t < 2π.
    Sine repeats when its inside angle grows by 2π, and the inside angle is 2t = [[π|6]]. Add 2π there, then divide by 2: [[π|6]] + 2π = [[13π|6]], so t = [[13π|12]].
- id: trigonometry/trigonometric-equations/equations-with-a-multiple-of-the-angle/flash/you-solve-cos-4t-c
  q: You solve cos 4t = c with 4t only on one turn, 0 <= 4t < 2π, and then divide by 4. Which part of the turn do your values of t come from?
  a: |-
    Only 0 <= t < [[π|2]], the first quarter of the turn.
    Every solution with t from [[π|2]] up to 2π is lost. Stretch first: 0 <= 4t < 8π, four full turns.
```
