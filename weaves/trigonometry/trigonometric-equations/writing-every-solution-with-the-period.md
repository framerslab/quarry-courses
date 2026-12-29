---
id: "89ae9cf1-98e2-5560-8524-f8cd90ec9349"
slug: writing-every-solution-with-the-period
title: Writing every solution with the period
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Writing every solution with the period

## In plain words

Picture a Ferris wheel that takes 10 minutes to go around once. Your seat is at the top at minute 2. When else is it at the top? At minutes 12, 22 and 32, and also at minute −8, before you started watching. Nobody lists them all. You say: 2, plus or minus any whole number of 10s. A trigonometric equation works the same way. The point on the unit circle comes back to the same spot after every full turn, 2π. So once you know each solution on one turn, every other solution is one of them plus or minus a whole number of full turns. Writing them all that way is the **general solution**. Tangent is special: it repeats after only half a turn.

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
  - -6.5
  - 9.6
  yr:
  - -1.5
  - 1.5
  marks:
  - period
  hlines:
  - 0.5
  points:
  - - -5.759586531581287
    - 0.5
    - −[[11π|6]]
  - - -3.665191429188092
    - 0.5
    - −[[7π|6]]
  - - 0.5235987755982988
    - 0.5
    - '[[π|6]]'
  - - 2.6179938779914944
    - 0.5
    - '[[5π|6]]'
  - - 6.806784082777885
    - 0.5
    - '[[13π|6]]'
  - - 8.901179185171081
    - 0.5
    - '[[17π|6]]'
caption: The line y = [[1|2]] meets the sine wave twice in each full turn, a stretch of 2π that counts its start and not its end. The crossings form two rows, [[π|6]] + 2kπ and [[5π|6]] + 2kπ, each spaced one full turn apart.
```

![The graph of y = sin x for x from −6.5 to 9.6, with the period marked.](./assets/diagrams/writing-every-solution-with-the-period-picture-1.svg)

## Why it works

A full turn, 2π, brings the point back to the same spot, so x and y do not change: sine and cosine repeat. That is why each solution on one turn brings a whole family, a + 2kπ: the angle moved by any whole number of turns, either way. Half a turn, π, sends the point (x, y) through the center to the opposite point (−x, −y). Sine and cosine flip sign there, so they need the full turn. Tangent is [[y|x]], and [[−y|−x]] = [[y|x]] because the two minus signs cancel. So tangent's period, its shortest repeat, is π, and its family is a + kπ.

## The rule

If t = a solves sin t = c or cos t = c, so does t = a + 2kπ for every integer k; if t = a solves tan t = c, so does t = a + kπ. The general solution: each solution on one turn + 2kπ for sine and cosine, the one solution in [0, π) + kπ for tangent, where k is any integer.

## How to do it

1. Find every solution on one turn, [0, 2π), with the reference angle and quadrant method from the lesson before.
2. Sine or cosine: write each one-turn answer + 2kπ. Each such list is a family: one starting angle plus every whole number of full turns, forward or back.
3. Tangent: keep the one answer in [0, π) and write it + kπ. The other one-turn answer is that one + π, so the family already holds it.
4. Finish with the words: where k is any integer.
5. Check: put k = 1 and k = −1 into each family and confirm that each angle lands on a point with the right value.

## Table

```quarry-table
head:
- Equation
- Period
- Solutions on one turn
- General solution
rows:
- - sin t = c
  - "2π, a full turn"
  - "2 when −1 < c < 1; 1 when c = 1 or c = −1; none otherwise"
  - each one-turn answer + 2kπ
- - cos t = c
  - "2π, a full turn"
  - "2 when −1 < c < 1; 1 when c = 1 or c = −1; none otherwise"
  - each one-turn answer + 2kπ
- - tan t = c
  - π, half a turn
  - always 2, exactly π apart
  - the one answer in [0, π), + kπ
```

## Worked example

```quarry-example
title: Every solution of a cosine equation
q: Write every solution of cos t = −[[√{2}|2]].
steps:
- do: 'Say what it asks: find every angle t, on every turn and in both directions, whose point on the unit circle has x = −[[√{2}|2]].'
  because: cos t is the x coordinate of the point at angle t.
- do: 'Find the reference angle: [[π|4]].'
  because: The reference angle comes from the value without its sign, and the special-angle table gives cos [[π|4]] = [[√{2}|2]].
- do: 'Pick the quadrants: II and III.'
  because: x is negative on the left half of the circle, so cosine is negative in quadrants II and III.
- do: 'Build the one-turn answers: t = π − [[π|4]] = [[3π|4]] and t = π + [[π|4]] = [[5π|4]].'
  because: 'In quadrant II the angle is π minus the reference angle, in quadrant III it is π plus it. With π = [[4π|4]]: [[4π|4]] − [[π|4]] = [[3π|4]] and [[4π|4]] + [[π|4]] = [[5π|4]].'
- do: 'Add 2kπ to each: t = [[3π|4]] + 2kπ and t = [[5π|4]] + 2kπ.'
  because: Cosine repeats only after a full turn. The two answers are [[5π|4]] − [[3π|4]] = [[2π|4]] = [[π|2]] apart, not π, so they stay two families.
- do: 'Say what k may be: any integer.'
  because: k = 0 gives the one-turn answers, positive k adds full turns forward, negative k turns back.
a: |-
  t = [[3π|4]] + 2kπ
  t = [[5π|4]] + 2kπ
  where k is any integer
check: 'A second way, with degrees and a clockwise turn. k = 1 in the first family gives [[3π|4]] + [[8π|4]] = [[11π|4]], which is 495°. Drop the full turn: 495° − 360° = 135°, in quadrant II with reference angle 45°, so cos 495° = −[[√{2}|2]]. k = −1 in the second family gives [[5π|4]] − [[8π|4]] = −[[3π|4]], a 135° turn clockwise, which ends in quadrant III at (−[[√{2}|2]], −[[√{2}|2]]). Both land where x = −[[√{2}|2]].'
visual:
  kind: explorer
  name: exact-chain
  params:
    fn: cos
    deg: 495
  caption: 'cos 495°: drop the full turn to reach 135°, in quadrant II with reference angle 45°, so the value is −[[√{2}|2]], the same as at [[3π|4]].'
id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/example
```

## The trap

Mixing up the two steps. A family of sine or cosine solutions steps by a full turn, + 2kπ; a family of tangent solutions steps by a half turn, + kπ. For cos t = −[[√{2}|2]], writing [[3π|4]] + kπ would make [[7π|4]] (k = 1) a solution, but cos [[7π|4]] = [[√{2}|2]], the wrong sign. Before you write + kπ, ask: is this tangent? The one other case is sin t = 0 or cos t = 0, whose two families sit half a turn apart and may be joined into one with + kπ.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Picture the sine wave cut by the flat line y = [[1|2]]: the line crosses it twice in each full turn, so the crossings form two rows, each spaced a full turn apart. Two rows, two families. Now look at this picture, the tangent graph cut by the line y = 1: it crosses once on every branch, and a new branch starts every π. One row, spaced half a turn apart, one family. Count the rows to count the families; measure the spacing to find the step.'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -4.5
      - 7.5
      yr:
      - -4
      - 4
      marks:
      - period
      - asymptotes
      hlines:
      - 1
      points:
      - - -2.356194490192345
        - 1
        - −[[3π|4]]
      - - 0.7853981633974483
        - 1
        - '[[π|4]]'
      - - 3.926990816987241
        - 1
        - '[[5π|4]]'
      - - 7.0685834705770345
        - 1
        - '[[9π|4]]'
    caption: 'The line y = 1 meets the tangent graph once on every branch, and a new branch starts every π: one row of solutions, [[π|4]] + kπ.'
- label: As a story
  text: 'Your Ferris wheel seat is at the top once per ride, so its top times are one time plus any number of full rides. Sine and cosine behave like the seat: the point itself must come all the way around before x and y repeat. Now picture a seesaw plank laid through the axle. After half a turn the plank lies on exactly the same slant, with its ends swapped. Tangent measures only that slant, the steepness of the line through the center, so tangent repeats after half a ride.'
  visual:
    kind: wedges
    params:
      total: 2
      count: 1
      unit: π
    caption: 'A full turn is two half turns of π: tangent repeats after one of them, sine and cosine need both.'
- label: Why it must be true
  text: A full turn, 2π, brings the point back to where it started, so x and y are unchanged, and so is [[y|x]] wherever x is not 0. Half a turn, π, moves the point along a diameter to the far end. The center is the middle of that diameter, so the far point is (−x, −y). At [[π|6]] the point is ([[√{3}|2]], [[1|2]]); at [[7π|6]] it is (−[[√{3}|2]], −[[1|2]]). The height changed sign, so sine did not repeat, and neither did cosine. But [[−y|−x]] = [[y|x]], so tangent did.
  visual:
    kind: unit_circle
    params:
      deg: 210
    caption: 'Half a turn past [[π|6]], at [[7π|6]], the point is (−[[√{3}|2]], −[[1|2]]): x and y both flipped sign, so their ratio did not change, but the height did.'
- label: With numbers
  text: 'Look at the table. The columns under −[[11π|6]], [[π|6]] and [[13π|6]] all hold [[1|2]]: those inputs are whole turns apart. The column under [[7π|6]], only half a turn past [[π|6]], holds −[[1|2]]: half a turn is not enough for sine. For tangent it is enough: tan [[π|4]] = 1, and at [[5π|4]] the point is (−[[√{2}|2]], −[[√{2}|2]]), so tan [[5π|4]] = (−[[√{2}|2]]) ÷ (−[[√{2}|2]]) = 1.'
  visual:
    kind: fntable
    params:
      in: t
      out: sin t
      x:
      - −[[11π|6]]
      - '[[π|6]]'
      - '[[7π|6]]'
      - '[[13π|6]]'
      "y":
      - '[[1|2]]'
      - '[[1|2]]'
      - −[[1|2]]
      - '[[1|2]]'
      solve: '[[1|2]]'
    caption: Inputs a whole turn apart share the output [[1|2]]; the input half a turn away gives −[[1|2]].
- label: A rule of thumb
  text: 'Before you add anything, ask one question: is this tangent? Yes: the step is half a turn, kπ, and one family covers everything. No: the step is a full turn, 2kπ, and every solution on one turn gets its own family. Then end with: where k is any integer.'
  visual:
    kind: note
    params:
      lines:
      - 'sin t = c: each one-turn answer + 2kπ'
      - 'cos t = c: each one-turn answer + 2kπ'
      - 'tan t = c: the answer in [0, π) + kπ'
      - 'k is any integer: ..., −2, −1, 0, 1, 2, ...'
    caption: 'One question decides the step: tangent gets a half turn, sine and cosine a full turn.'
```

## Ways to say and write it

```quarry-forms
words: 'Say it: t equals pi over 6 plus 2 k pi, where k is any integer. In everyday words: pi over 6, plus or minus any whole number of full turns.'
sentence: The family t = [[π|6]] + 2kπ holds [[π|6]] and every angle you reach from it by adding or taking away whole turns. It is one of the two families that solve sin t = [[1|2]]; the other starts at [[5π|6]].
math:
- t = [[π|6]] + 2kπ, where k is any integer
- t = [[π|6]] + 2πk, k = ..., −2, −1, 0, 1, 2, ...
- '{t | t = [[π|6]] + 2kπ, k an integer}'
- t is one of ..., −[[11π|6]], [[π|6]], [[13π|6]], [[25π|6]], ...
- 'in degrees: t = 30° + 360°k'
- 'on a graph: every x where the line y = [[1|2]] meets the sine wave on its way up'
- 'the pattern: t = a + 2kπ for sine and cosine, t = a + kπ for tangent'
analogy: 'Trash pickup is every Tuesday: this Tuesday, plus or minus any whole number of weeks. Nobody lists every Tuesday of every year; one rule names them all, past and future.'
visual:
  kind: coterminal
  params:
    a: 30
    b: 390
  caption: '[[π|6]] (30°) and [[13π|6]] (390°) end on the same side: one full turn apart, the same point, the same sine.'
```

## Strategy

```quarry-strategy
title: Writing the general solution
steps:
- Solve on one turn, [0, 2π), with the reference angle and quadrant method, and list every solution on one turn.
- 'Sine or cosine: write each one-turn answer + 2kπ, one family per answer.'
- 'Tangent: take the one answer in [0, π) and write it + kπ; the second one-turn answer is that one + π, so it is already inside.'
- 'Finish with: where k is any integer.'
- 'Check k = 1 and k = −1 in each family: each must land on a point with the right value.'
flow:
- ask: Is the equation tan t = c?
  "yes": Find the one answer in [0, π) and write it + kπ. That one family is the whole answer.
  "no": It is sin t = c or cos t = c. Go on.
- ask: Is c greater than 1 or less than −1?
  "yes": 'No solution at all: the point''s x and y never leave the range from −1 to 1, so there is nothing to repeat.'
  "no": Go on.
- ask: Did one turn give only one answer? (This happens when c = 1 or c = −1.)
  "yes": Write that answer + 2kπ. That one family is the whole answer.
  "no": You have two answers. Go on.
- ask: Are the two answers exactly π apart? (This happens only when c = 0.)
  "yes": 'Write each + 2kπ, or join them into one family: the smaller answer + kπ.'
  "no": 'Write each + 2kπ: two families.'
```

## Going further

```quarry-parts
- title: 'Sine: each one-turn answer + 2kπ'
  plain: Sine is the height of the point on the unit circle, like the height of your seat on a Ferris wheel. In one ride around, your seat passes a given height twice, once on the way up and once on the way down; the very top and the very bottom it reaches only once. Those are the solutions on one turn. The next ride repeats them exactly. So each solution on one turn of sin t = c starts its own family, stepping by a full turn, 2π.
  facts:
  - 'Period: 2π, one full turn.'
  - 'Family: t = a + 2kπ for each solution on one turn, a.'
  - 'Two answers, with reference angle r: 0 < c < 1 gives r and π − r; −1 < c < 0 gives π + r and 2π − r.'
  - 'One answer: sin t = 1 gives t = [[π|2]] + 2kπ; sin t = −1 gives t = [[3π|2]] + 2kπ.'
  - 'Joining: sin t = 0 gives 0 + 2kπ and π + 2kπ, which join into t = kπ because 0 and π are half a turn apart.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -6.5
      - 9.5
      yr:
      - -1.5
      - 1.5
      marks:
      - period
      hlines:
      - 0.8660254037844386
      points:
      - - -5.235987755982989
        - 0.8660254037844386
        - −[[5π|3]]
      - - -4.1887902047863905
        - 0.8660254037844386
        - −[[4π|3]]
      - - 1.0471975511965976
        - 0.8660254037844386
        - '[[π|3]]'
      - - 2.0943951023931953
        - 0.8660254037844386
        - '[[2π|3]]'
      - - 7.330382858376184
        - 0.8660254037844386
        - '[[7π|3]]'
      - - 8.377580409572781
        - 0.8660254037844386
        - '[[8π|3]]'
    caption: The line y = [[√{3}|2]] meets the sine wave at [[π|3]] and [[2π|3]] on one turn, and again one full turn later or earlier.
  example:
    title: Every solution of sin t = [[√{3}|2]]
    q: Write every solution of sin t = [[√{3}|2]].
    steps:
    - do: 'Say what it asks: every angle t, on every turn and in both directions, whose point on the unit circle has height [[√{3}|2]].'
      because: sin t is the y coordinate, the height, of the point at angle t.
    - do: 'Find the reference angle: [[π|3]].'
      because: The special-angle table gives sin [[π|3]] = [[√{3}|2]].
    - do: 'Pick the quadrants and build the one-turn answers: t = [[π|3]] and t = π − [[π|3]] = [[2π|3]].'
      because: 'The height is positive above the x-axis, in quadrants I and II. In quadrant II the angle is π minus the reference angle, and with π = [[3π|3]]: [[3π|3]] − [[π|3]] = [[2π|3]].'
    - do: 'Add 2kπ to each: t = [[π|3]] + 2kπ and t = [[2π|3]] + 2kπ, where k is any integer.'
      because: Sine repeats only after a full turn. The two answers are [[2π|3]] − [[π|3]] = [[π|3]] apart, not π, so they stay two families.
    a: |-
      t = [[π|3]] + 2kπ
      t = [[2π|3]] + 2kπ
      where k is any integer
    check: k = −1 in the first family gives [[π|3]] − [[6π|3]] = −[[5π|3]], a 300° turn clockwise. Turning 300° clockwise ends where turning 60° counterclockwise ends, because 300° + 60° = 360°, a full turn. That is the point at [[π|3]], with height [[√{3}|2]]. k = 1 in the second family gives [[2π|3]] + [[6π|3]] = [[8π|3]], which is 480°; 480° − 360° = 120°, in quadrant II, where sin 120° = [[√{3}|2]].
    id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/parts/sine-each-one-turn-answer-2k/example
  tips:
  - 'The two one-turn answers of sin t = c are mirror images across the y-axis, so they add up to π when c > 0 and to 3π when c < 0: [[π|3]] + [[2π|3]] = π. Use that to check them.'
- title: 'Cosine: each one-turn answer + 2kπ'
  plain: 'Cosine is the point''s left-right position: positive to the right of the center, negative to the left. On the Ferris wheel, it is how far your seat is to the right or left of the axle. In one ride, the seat passes a given left-right position twice, once in the top half and once in the bottom half; the far right and the far left it reaches only once. Half a ride puts it on the other side, so cosine also needs the full turn, 2π. Each solution on one turn starts its own family.'
  facts:
  - 'Period: 2π, one full turn.'
  - 'Family: t = a + 2kπ for each solution on one turn, a.'
  - 'Two answers, with reference angle r: 0 < c < 1 gives r and 2π − r; −1 < c < 0 gives π − r and π + r.'
  - 'Short form: the two answers are mirror images across the x-axis, so they can also be written a + 2kπ and −a + 2kπ.'
  - 'One answer: cos t = 1 gives t = 2kπ; cos t = −1 gives t = π + 2kπ.'
  - 'Joining: cos t = 0 gives [[π|2]] + 2kπ and [[3π|2]] + 2kπ, which join into t = [[π|2]] + kπ.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -6.5
      - 7.5
      yr:
      - -1.5
      - 1.5
      marks:
      - period
      hlines:
      - 0.8660254037844386
      points:
      - - -5.759586531581287
        - 0.8660254037844386
        - −[[11π|6]]
      - - -0.5235987755982988
        - 0.8660254037844386
        - −[[π|6]]
      - - 0.5235987755982988
        - 0.8660254037844386
        - '[[π|6]]'
      - - 5.759586531581287
        - 0.8660254037844386
        - '[[11π|6]]'
      - - 6.806784082777885
        - 0.8660254037844386
        - '[[13π|6]]'
    caption: The line y = [[√{3}|2]] meets the cosine wave at [[π|6]] and [[11π|6]] on one turn; −[[π|6]] is [[11π|6]] one turn back, the mirror image of [[π|6]].
  example:
    title: Every solution of cos t = [[√{3}|2]]
    q: Write every solution of cos t = [[√{3}|2]].
    steps:
    - do: 'Say what it asks: every angle t whose point on the unit circle has x = [[√{3}|2]].'
      because: cos t is the x coordinate of the point at angle t.
    - do: 'Find the reference angle: [[π|6]].'
      because: The special-angle table gives cos [[π|6]] = [[√{3}|2]].
    - do: 'Pick the quadrants and build the one-turn answers: t = [[π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
      because: 'x is positive on the right half of the circle, in quadrants I and IV. In quadrant IV the angle is 2π minus the reference angle, and with 2π = [[12π|6]]: [[12π|6]] − [[π|6]] = [[11π|6]].'
    - do: 'Add 2kπ to each: t = [[π|6]] + 2kπ and t = [[11π|6]] + 2kπ, where k is any integer.'
      because: Cosine repeats only after a full turn, and the answers are [[11π|6]] − [[π|6]] = [[10π|6]] = [[5π|3]] apart, not π.
    a: |-
      t = [[π|6]] + 2kπ
      t = [[11π|6]] + 2kπ
      where k is any integer
    check: k = −1 in the second family gives [[11π|6]] − [[12π|6]] = −[[π|6]], a 30° turn clockwise. It ends at the mirror image, across the x-axis, of the point at [[π|6]], and a mirror across the x-axis keeps x the same, so cos(−[[π|6]]) = [[√{3}|2]]. This is also why the answer can be written t = [[π|6]] + 2kπ and t = −[[π|6]] + 2kπ.
    id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/parts/cosine-each-one-turn-answer-2k/example
  tips:
  - 'The two one-turn answers of cos t = c always add up to 2π: [[π|6]] + [[11π|6]] = [[12π|6]] = 2π. Use that to check them.'
- title: 'Tangent: one answer + kπ'
  plain: 'Tangent is the steepness of the line from the center of the circle out to the point: rise over run, [[y|x]]. Picture a seesaw plank laid through the center along that line. Turn the plank half a turn and it lies on exactly the same slant, only with its ends swapped. Tangent sees only the slant, so it repeats every half turn, π. That is why one family, a + kπ, catches both solutions on one turn.'
  facts:
  - 'Period: π, half a turn.'
  - 'Family: t = a + kπ, where a is the one solution in [0, π).'
  - The second solution on one turn is a + π, the family's k = 1 member, so no second family is needed.
  - 'Every number c has exactly one answer in [0, π): in quadrant I when c > 0, t = 0 when c = 0, in quadrant II when c < 0.'
  - 'Writing a + 2kπ and (a + π) + 2kπ is also correct, only longer: they are the even k and the odd k of a + kπ.'
  - 'Never a solution: [[π|2]] + kπ, where x = 0 and tangent is not defined.'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -4.5
      - 9.2
      yr:
      - -4
      - 4
      marks:
      - period
      - asymptotes
      hlines:
      - -1
      points:
      - - -3.926990816987241
        - -1
        - −[[5π|4]]
      - - -0.7853981633974483
        - -1
        - −[[π|4]]
      - - 2.356194490192345
        - -1
        - '[[3π|4]]'
      - - 5.497787143782138
        - -1
        - '[[7π|4]]'
      - - 8.639379797371932
        - -1
        - '[[11π|4]]'
    caption: 'The line y = −1 meets every branch of tangent once, π apart: [[3π|4]] and [[7π|4]] on one turn belong to the one family [[3π|4]] + kπ.'
  example:
    title: Every solution of tan t = −√{3}
    q: Write every solution of tan t = −√{3}.
    steps:
    - do: 'Say what it asks: every angle t whose point (x, y) on the unit circle has [[y|x]] = −√{3}.'
      because: tan t = [[y|x]] at the point of angle t.
    - do: 'Find the reference angle: [[π|3]].'
      because: At [[π|3]] the point is ([[1|2]], [[√{3}|2]]), and [[√{3}|2]] ÷ [[1|2]] = √{3}.
    - do: 'Pick the quadrants and build the one-turn answers: t = π − [[π|3]] = [[2π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
      because: '[[y|x]] is negative when x and y have opposite signs: in quadrant II (x negative) and quadrant IV (y negative).'
    - do: 'Measure the gap: [[5π|3]] − [[2π|3]] = [[3π|3]] = π.'
      because: 'The two one-turn answers are half a turn apart: the half-turn repeat of tangent showing up.'
    - do: Keep the answer in [0, π), which is [[2π|3]], and write t = [[2π|3]] + kπ, where k is any integer.
      because: k = 0 gives [[2π|3]] and k = 1 gives [[5π|3]], so this one family holds both one-turn answers and every turn after.
    a: t = [[2π|3]] + kπ, where k is any integer
    check: 'k = −1 gives [[2π|3]] − π = −[[π|3]], a 60° turn clockwise, ending at ([[1|2]], −[[√{3}|2]]). There [[y|x]] = −[[√{3}|2]] ÷ [[1|2]] = −√{3}, as required. Compare cos t = −[[1|2]]: its one-turn answers [[2π|3]] and [[4π|3]] are [[2π|3]] apart, not half a turn, so cosine keeps two families.'
    id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/parts/tangent-one-answer-k/example
  tips:
  - 'Check a tangent family: its k = 1 member must be your second one-turn answer. If it is not, one of the answers is wrong.'
```

## Common mistakes

```quarry-counter
- wrong: sin t = [[1|2]], so t = [[π|6]] + kπ.
  why: k = 1 gives [[7π|6]], half a turn past [[π|6]]. The point there is (−[[√{3}|2]], −[[1|2]]), so sin [[7π|6]] = −[[1|2]], not [[1|2]]. Half a turn flips the sign of sine.
  right: t = [[π|6]] + 2kπ and t = [[5π|6]] + 2kπ, where k is any integer.
- wrong: tan t = 1, so t = [[π|4]] + 2kπ.
  why: 'Every angle in this family ends at the point of [[π|4]], so the family never reaches [[5π|4]]. But at [[5π|4]] the point is (−[[√{2}|2]], −[[√{2}|2]]), and tan [[5π|4]] = 1 too: half the solutions are missing.'
  right: t = [[π|4]] + kπ, where k is any integer.
- wrong: sin t = [[√{2}|2]], so t = [[π|4]] + 2kπ.
  why: This family misses [[3π|4]] and every angle a full turn from it. Sine is positive in quadrants I and II, so one turn has two answers, and each needs its own family.
  right: t = [[π|4]] + 2kπ and t = [[3π|4]] + 2kπ, where k is any integer.
- wrong: 'For sin t = [[1|2]]: t = [[π|6]] + 2kπ and t = [[5π|6]] + 2kπ, for k = 1, 2, 3, ...'
  why: Leaving out k = 0 drops [[π|6]] and [[5π|6]] themselves, and leaving out negative k drops angles such as −[[11π|6]] (k = −1 in the first family), which is [[π|6]] turned back one full turn.
  right: 'The same two families, where k is any integer: ..., −2, −1, 0, 1, 2, ...'
```

## Tips

- Memory cue: sine and cosine go all the way around, + 2kπ; tangent needs only half the trip, + kπ. Picture a seesaw plank through the center: half a turn puts it back on the same slant, and the slant is all tangent measures.
- Fast check for any family: k = 0 must give your one-turn answer, and k = 1 and k = −1 must land on points with the same value. For tangent, k = 1 must give your second one-turn answer.
- Always finish with the words where k is any integer. Without them, the answer does not say which numbers k may be.
- Answers that look different can be the same list: [[2π|3]] + kπ and −[[π|3]] + kπ name the same angles, because −[[π|3]] + π = [[2π|3]]. To compare two answers, list a few members of each.
- In degrees the same rules read t = a + 360°k for sine and cosine and t = a + 180°k for tangent.

## Reminders

```quarry-remind
- skill: Turns in radians
  text: 'A full turn is 2π (360°) and half a turn is π (180°): half a turn past [[π|6]] is [[π|6]] + π = [[7π|6]].'
- skill: Adding whole π's to a fraction of π
  text: 'Write the whole π''s over the same bottom first: [[3π|4]] + 2π = [[3π|4]] + [[8π|4]] = [[11π|4]].'
- skill: Integers
  text: 'An integer is a whole number that is positive, negative or zero: ..., −2, −1, 0, 1, 2, ... So −5 is an integer and [[1|2]] is not.'
- skill: The trig values at a point
  text: 'At the point (x, y) of angle t on the unit circle, cos t = x, sin t = y and tan t = [[y|x]]: at [[π|4]] the point is ([[√{2}|2]], [[√{2}|2]]), so tan [[π|4]] = 1.'
- skill: Dividing by a fraction
  text: 'Dividing by [[1|2]] is multiplying by 2: [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] × 2 = √{3}.'
- skill: Dividing two negatives
  text: 'A negative divided by a negative is positive: (−6) ÷ (−3) = 2, the same as 6 ÷ 3.'
- skill: Negative angles
  text: 'A negative angle turns clockwise from the positive x-axis: −[[π|2]] is a quarter turn clockwise and ends at the bottom of the circle, (0, −1).'
- skill: Solving on one turn
  text: 'Reference angle first, then the quadrants with the right sign: sin t = [[1|2]] has reference angle [[π|6]] and sine is positive in quadrants I and II, so t = [[π|6]] or t = π − [[π|6]] = [[5π|6]].'
- skill: Slope
  text: 'Slope is rise over run: from (0, 0) to (2, 6) the rise is 6 and the run is 2, so the slope is 6 ÷ 2 = 3.'
- skill: Solving for one letter
  text: 'Undo the adding, then the multiplying: from [[5π|6]] + 2kπ = −[[13π|6]], take [[5π|6]] from both sides to get 2kπ = −3π, then divide both sides by 2π to get k = −[[3|2]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: sin t = 1'
  q: Write every solution of sin t = 1.
  steps:
  - do: 'Say what it asks: every angle t whose point on the unit circle has height 1.'
    because: sin t is the y coordinate, the height, of the point at angle t.
  - do: 'Find the solutions on one turn: only t = [[π|2]].'
    because: The circle has radius 1, so height 1 is reached at one point only, the very top, (0, 1), a quarter turn from the start.
  - do: 'Add full turns: t = [[π|2]] + 2kπ, where k is any integer.'
    because: Every full turn brings the point back to the top. There is no second answer on one turn, so there is no second family.
  a: t = [[π|2]] + 2kπ, where k is any integer
  check: 'k = 1 gives [[π|2]] + 2π = [[5π|2]], which is 450°; 450° − 360° = 90°, the top again, height 1. k = −1 gives [[π|2]] − 2π = −[[3π|2]], a 270° turn clockwise: a quarter turn clockwise reaches the bottom, half a turn the left side, three quarters the top. Height 1 again.'
  visual:
    kind: coterminal
    params:
      a: 90
      b: 450
    caption: "90° and 450° end on the same side, at the top of the circle: [[π|2]] and [[5π|2]] are one full turn apart."
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/ladder/rung-1-almost-trivial-sin-t-1
- title: 'Rung 2: two families, sin t = −[[1|2]]'
  q: Write every solution of sin t = −[[1|2]].
  steps:
  - do: 'Say what it asks: every angle t whose point has height −[[1|2]], a little below the x-axis.'
    because: sin t is the height of the point at angle t.
  - do: 'Find the reference angle: [[π|6]].'
    because: 'Drop the sign: sin [[π|6]] = [[1|2]] in the special-angle table.'
  - do: 'Pick the quadrants and build the one-turn answers: t = π + [[π|6]] = [[7π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
    because: 'The height is negative below the x-axis, in quadrants III and IV. With π = [[6π|6]] and 2π = [[12π|6]]: [[6π|6]] + [[π|6]] = [[7π|6]] and [[12π|6]] − [[π|6]] = [[11π|6]].'
  - do: 'Add 2kπ to each: t = [[7π|6]] + 2kπ and t = [[11π|6]] + 2kπ, where k is any integer.'
    because: Sine repeats only after a full turn, and the answers are [[11π|6]] − [[7π|6]] = [[4π|6]] = [[2π|3]] apart, not π.
  a: |-
    t = [[7π|6]] + 2kπ
    t = [[11π|6]] + 2kπ
    where k is any integer
  check: 'k = −1 in the second family gives [[11π|6]] − [[12π|6]] = −[[π|6]], a 30° turn clockwise, ending below the x-axis at ([[√{3}|2]], −[[1|2]]): height −[[1|2]]. k = −1 in the first family gives [[7π|6]] − [[12π|6]] = −[[5π|6]], a 150° turn clockwise, which ends in quadrant III at (−[[√{3}|2]], −[[1|2]]): height −[[1|2]] again.'
  visual:
    kind: unit_circle
    params:
      deg: 330
    caption: 'At 330°, the same point as −[[π|6]], the point is ([[√{3}|2]], −[[1|2]]): its height is −[[1|2]].'
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/ladder/rung-2-two-families-sin-t-1-2
- title: 'Rung 3: tangent steps by half a turn, tan t = 1'
  q: Write every solution of tan t = 1.
  steps:
  - do: 'Say what it asks: every angle t whose point (x, y) has [[y|x]] = 1, which means y and x are equal.'
    because: tan t = [[y|x]], and a number divided by itself is 1.
  - do: 'Find the reference angle: [[π|4]].'
    because: 'At [[π|4]] the point is ([[√{2}|2]], [[√{2}|2]]): x and y are equal.'
  - do: 'Pick the quadrants and build the one-turn answers: t = [[π|4]] and t = π + [[π|4]] = [[5π|4]].'
    because: '[[y|x]] is positive when x and y have the same sign: both positive in quadrant I, both negative in quadrant III.'
  - do: 'Measure the gap: [[5π|4]] − [[π|4]] = [[4π|4]] = π.'
    because: 'The answers are half a turn apart: tangent''s period showing up.'
  - do: Keep the answer in [0, π), [[π|4]], and write t = [[π|4]] + kπ, where k is any integer.
    because: k = 1 gives [[5π|4]], so one family holds both one-turn answers. A second family would list the same angles again.
  a: t = [[π|4]] + kπ, where k is any integer
  check: k = 1 gives [[5π|4]], the point (−[[√{2}|2]], −[[√{2}|2]]), and (−[[√{2}|2]]) ÷ (−[[√{2}|2]]) = 1. k = 2 gives [[π|4]] + 2π = [[9π|4]], one full turn past [[π|4]], the same point, so the tangent is 1 again.
  visual:
    kind: unit_circle
    params:
      deg: 225
    caption: 'At 225°, which is [[5π|4]], x and y are both −[[√{2}|2]]: equal, so their ratio is 1.'
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/ladder/rung-3-tangent-steps-by-half-a-turn-tan-t-1
- title: 'Rung 4: two families that join, cos t = 0'
  q: Write every solution of cos t = 0.
  steps:
  - do: 'Say what it asks: every angle t whose point has x = 0, so it sits on the y-axis.'
    because: cos t is the x coordinate of the point at angle t.
  - do: 'Find the solutions on one turn: t = [[π|2]] (the top, (0, 1)) and t = [[3π|2]] (the bottom, (0, −1)).'
    because: The circle meets the y-axis at only two points, its top and its bottom.
  - do: 'Write the two families: t = [[π|2]] + 2kπ and t = [[3π|2]] + 2kπ.'
    because: Cosine repeats every full turn. This answer is already correct and complete.
  - do: 'Notice the gap: [[3π|2]] − [[π|2]] = [[2π|2]] = π. In order, the solutions are ..., −[[π|2]], [[π|2]], [[3π|2]], [[5π|2]], ... each π after the last.'
    because: The top and the bottom are half a turn apart, and both have x = 0, so the two families take turns.
  - do: 'Join them into one family: t = [[π|2]] + kπ, where k is any integer.'
    because: Even k lands on the top and odd k on the bottom, so a step of π visits every solution. This join works only because the two one-turn answers are exactly π apart.
  a: |-
    t = [[π|2]] + kπ, where k is any integer
    (the same angles as t = [[π|2]] + 2kπ and t = [[3π|2]] + 2kπ)
  check: 'k = 2 gives [[π|2]] + 2π = [[5π|2]], a full turn past the top: x = 0. k = −1 gives [[π|2]] − π = −[[π|2]], a quarter turn clockwise, ending at the bottom, (0, −1): x = 0. k = 3 gives [[π|2]] + 3π = [[7π|2]], which is [[3π|2]] + 2π, the bottom again.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -5.5
      - 8.5
      yr:
      - -1.5
      - 1.5
      points:
      - - -4.71238898038469
        - 0
        - −[[3π|2]]
      - - -1.5707963267948966
        - 0
        - −[[π|2]]
      - - 1.5707963267948966
        - 0
        - '[[π|2]]'
      - - 4.71238898038469
        - 0
        - '[[3π|2]]'
      - - 7.853981633974482
        - 0
        - '[[5π|2]]'
    caption: The cosine wave crosses zero every half turn, π apart, so one family, [[π|2]] + kπ, holds every crossing.
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/ladder/rung-4-two-families-that-join-cos-t-0
- title: 'Rung 5: two ways to write the same answer, tan t = −√{3}'
  q: Write every solution of tan t = −√{3}. Then decide whether t = −[[π|3]] + kπ names the same angles.
  steps:
  - do: 'Say what it asks: first, every angle t whose point has [[y|x]] = −√{3}; second, whether a different-looking family is the same list.'
    because: tan t = [[y|x]] at the point of angle t.
  - do: 'Find the reference angle: [[π|3]].'
    because: At [[π|3]] the point is ([[1|2]], [[√{3}|2]]), and [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] × 2 = √{3}.
  - do: 'Pick the quadrants and build the one-turn answers: t = π − [[π|3]] = [[2π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
    because: '[[y|x]] is negative when x and y have opposite signs, in quadrants II and IV. [[3π|3]] − [[π|3]] = [[2π|3]] and [[6π|3]] − [[π|3]] = [[5π|3]].'
  - do: Measure the gap, [[5π|3]] − [[2π|3]] = [[3π|3]] = π, keep the answer in [0, π), and write t = [[2π|3]] + kπ.
    because: Tangent repeats every half turn, so k = 1 already gives [[5π|3]].
  - do: 'Test the other family: −[[π|3]] + kπ gives −[[π|3]] at k = 0, [[2π|3]] at k = 1 and [[5π|3]] at k = 2.'
    because: 'Adding π = [[3π|3]] each time: −[[π|3]] + [[3π|3]] = [[2π|3]], then [[2π|3]] + [[3π|3]] = [[5π|3]].'
  - do: 'Conclude: the two families are the same list, numbered differently.'
    because: Both step by π and both contain [[2π|3]], so from there they march together in both directions; the member called k = 1 in one is called k = 0 in the other.
  a: |-
    t = [[2π|3]] + kπ, where k is any integer
    Yes: −[[π|3]] + kπ names the same angles
  check: 'Put −[[π|3]] straight into the equation: a 60° turn clockwise ends at ([[1|2]], −[[√{3}|2]]), and −[[√{3}|2]] ÷ [[1|2]] = −√{3}. So −[[π|3]] is a solution, and our family reaches it at k = −1: [[2π|3]] − [[3π|3]] = −[[π|3]].'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -4.6
      - 7.5
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      hlines:
      - -1.7320508075688772
      points:
      - - -4.1887902047863905
        - -1.7320508075688772
        - −[[4π|3]]
      - - -1.0471975511965976
        - -1.7320508075688772
        - −[[π|3]]
      - - 2.0943951023931953
        - -1.7320508075688772
        - '[[2π|3]]'
      - - 5.235987755982989
        - -1.7320508075688772
        - '[[5π|3]]'
    caption: 'The line y = −√{3} meets tangent once per branch, every π: −[[π|3]] and [[2π|3]] are neighbors in the same row.'
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/ladder/rung-5-two-ways-to-write-the-same-answer-tan-t-3
- title: 'Rung 6 (hard): is a far-away angle a solution?'
  q: Is t = −[[21π|4]] a solution of sin t = −[[√{2}|2]]?
  steps:
  - do: 'Say what it asks: does the angle −[[21π|4]] belong to one of the families of sin t = −[[√{2}|2]]? Put another way: is the height of its point −[[√{2}|2]]?'
    because: Every solution of the equation lies in one of its families, and nothing else does.
  - do: 'Write the general solution: t = [[5π|4]] + 2kπ and t = [[7π|4]] + 2kπ.'
    because: Reference angle [[π|4]]; sine is negative in quadrants III and IV, giving π + [[π|4]] = [[5π|4]] and 2π − [[π|4]] = [[7π|4]]; sine repeats every 2π.
  - do: 'Bring −[[21π|4]] onto one turn by adding full turns of 2π = [[8π|4]]: −[[21π|4]] + [[8π|4]] = −[[13π|4]], still negative, so add another: −[[13π|4]] + [[8π|4]] = −[[5π|4]], still negative, so add a third: −[[5π|4]] + [[8π|4]] = [[3π|4]].'
    because: Adding a full turn ends on the same point, so the sine does not change. We stop once the angle lies in [0, 2π).
  - do: 'Compare: [[3π|4]] is neither [[5π|4]] nor [[7π|4]].'
    because: Every member of a family ends on the same point as its one-turn answer, and the point at [[3π|4]] is a different point.
  - do: 'Read the sine there: [[3π|4]] is in quadrant II with reference angle [[π|4]], so sin(−[[21π|4]]) = sin [[3π|4]] = [[√{2}|2]].'
    because: Quadrant II is above the x-axis, so the height is positive.
  a: 'No: sin(−[[21π|4]]) = [[√{2}|2]], not −[[√{2}|2]]'
  check: 'A second way: solve for k to see whether a whole number would reach −[[21π|4]]. First family: [[5π|4]] + 2kπ = −[[21π|4]] gives 2kπ = −[[26π|4]] = −[[13π|2]], so k = −[[13|4]]. Second family: [[7π|4]] + 2kπ = −[[21π|4]] gives 2kπ = −[[28π|4]] = −7π, so k = −[[7|2]]. Plug back to test the arithmetic: [[7π|4]] + 2 · (−[[7|2]]) · π = [[7π|4]] − [[28π|4]] = −[[21π|4]]. The arithmetic holds, but neither k is an integer, so −[[21π|4]] is in neither family.'
  id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/ladder/rung-6-hard-is-a-far-away-angle-a-solution
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/flash/why-does-adding-2k-to-a
  q: Why does adding 2kπ to a solution of sin t = c or cos t = c give another solution?
  a: A full turn, 2π, brings the point on the unit circle back to the same spot, so sine and cosine do not change. Adding 2kπ, with k any integer, moves the angle any whole number of full turns, forward or back.
- id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/flash/why-does-tangent-repeat-after-only
  q: Why does tangent repeat after only half a turn, π?
  a: Half a turn sends the point (x, y) to (−x, −y). Tangent is [[y|x]], and [[−y|−x]] = [[y|x]] because the two minus signs cancel. Sine and cosine flip sign there, so they need the full turn, 2π.
- id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/flash/the-solutions-of-sin-t
  q: The solutions of sin t = −[[√{2}|2]] on one turn are [[5π|4]] and [[7π|4]]. Write the general solution.
  a: |-
    t = [[5π|4]] + 2kπ
    t = [[7π|4]] + 2kπ
    where k is any integer
    Each needs its own family: whole turns from [[5π|4]] never land on [[7π|4]].
- id: trigonometry/trigonometric-equations/writing-every-solution-with-the-period/flash/the-solutions-of-tan-t
  q: The solutions of tan t = 1 on one turn are [[π|4]] and [[5π|4]]. Write the general solution.
  a: |-
    t = [[π|4]] + kπ, where k is any integer
    One family holds both: k = 1 gives [[π|4]] + π = [[5π|4]].
```
