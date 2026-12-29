---
id: fcdf86e1-b069-5904-a438-7f116ad663e0
slug: why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse
title: Why a trig function needs its domain cut before it can have an inverse
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Why a trig function needs its domain cut before it can have an inverse

## In plain words

A function is a machine: one input goes in, one output comes out. An inverse function runs the machine backward: you hand it an output and it hands back the input. That can only work if no two inputs share an output. Picture a seat on a Ferris wheel. Its height above the hub works like the sine of the angle the wheel has turned. On every lap the seat passes most heights twice, once going up and once coming down, and the laps repeat forever. Hearing only that the seat is level with the hub, you cannot tell where it is. So everyone agrees to watch one stretch: the climb from the bottom to the top. On that climb, each height happens exactly once.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  xr:
  - 0
  - 12.566370614359172
  yr:
  - -1.5
  - 1.5
  compare:
    fn: line
    m: 0
    c: 0.5
    xr:
    - 0
    - 12.566370614359172
    yr:
    - -1.5
    - 1.5
  points:
  - - 0.5235987755982988
    - 0.5
    - π/6
  - - 2.6179938779914944
    - 0.5
    - "5π/6"
  - - 6.806784082777885
    - 0.5
    - "13π/6"
  - - 8.901179185171081
    - 0.5
    - "17π/6"
caption: 'In two laps alone, the dashed line at height [[1|2]] crosses the sine wave four times, at [[π|6]], [[5π|6]], [[13π|6]] and [[17π|6]]: sine fails the horizontal line test.'
```

![The graph of y = sin x for x from 0 to 4π, solid, beside y = 0.5, dashed.](./assets/diagrams/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse-picture-1.svg)

## Why it works

An inverse sends each output back to the one input that made it. Sine breaks this: sin([[π|6]]) and sin([[5π|6]]) are both [[1|2]], and adding 2π to either angle gives [[1|2]] again. So [[1|2]] would have to go back to infinitely many angles, and a machine with many answers to one question is not a function. The mirror shows it: flip the sine graph over the line y = x and a vertical line hits it again and again. We cannot change what sine does, so we change where we look: keep one stretch where sine never repeats yet still reaches every height from −1 to 1.

## The rule

**Horizontal line test:** a function has an inverse function exactly when no horizontal line crosses its graph more than once. A function that passes is called a **one-to-one function**. Every trig function repeats, so each one fails the test and must be cut first. Sine is cut to the **restricted domain** [−[[π|2]], [[π|2]]], where sin θ takes every value in [−1, 1] exactly once.

## How to do it

1. Say in plain words what is asked: can the function be run backward, that is, does each output come from only one input?
2. Picture the graph with inputs across and outputs up. For sine it is the wave that rises to 1 at [[π|2]], falls to −1 at [[3π|2]] and repeats every 2π.
3. Slide a horizontal line from the bottom of the graph to the top and watch for any height where it touches two or more points.
4. If it ever does, write the proof as a pair: two inputs with one shared output, such as sin([[π|6]]) = sin([[5π|6]]) = [[1|2]]. The function is not a one-to-one function, so on that domain it has no inverse function.
5. To repair a smooth wave like sine, keep a stretch of inputs with no turn inside it that still reaches every output. For sine that stretch is the restricted domain [−[[π|2]], [[π|2]]].
6. Check the stretch: evaluate sine at its ends and its middle, sin(−[[π|2]]) = −1, sin 0 = 0 and sin([[π|2]]) = 1, then slide the horizontal line again; each height from −1 to 1 should touch once.

## Table

```quarry-table
head:
- Angles kept
- Does a height repeat?
- Heights reached
- Can sine be run backward on all of [−1, 1]?
rows:
- - '[0, 2π], one full lap'
  - 'Yes: sin([[π|6]]) = sin([[5π|6]]) = [[1|2]]'
  - '[−1, 1]'
  - 'No: heights repeat'
- - '[0, π], the top half'
  - 'Yes: sin([[π|6]]) = sin([[5π|6]]) = [[1|2]]'
  - '[0, 1]'
  - 'No: heights repeat, and no negative heights'
- - '[0, [[π|2]]], a quarter lap'
  - "No"
  - '[0, 1]'
  - 'No: no negative heights'
- - (−[[π|2]], [[π|2]]), ends left out
  - "No"
  - (−1, 1)
  - 'No: −1 and 1 are missing'
- - from [[π|2]] to [[3π|2]], ends kept
  - "No"
  - '[−1, 1]'
  - It would work, but it is not the agreed piece
- - '[−[[π|2]], [[π|2]]], the right half'
  - "No"
  - '[−1, 1]'
  - 'Yes: the agreed restricted domain'
```

## Worked example

```quarry-example
title: Sine fails the test, and the kept piece passes
q: |-
  (a) Find two angles with the same sine, and use them to show that sine fails the horizontal line test.
  (b) Show that on the angles −[[π|2]] ≤ θ ≤ [[π|2]], sine takes every value in [−1, 1] exactly once.
steps:
- do: 'Say what part (a) asks: find one height that two different angles share. Say what part (b) asks: on the kept angles, show that no height repeats and that no height from −1 to 1 is missing.'
  because: A horizontal line at height h touches the sine graph at every angle whose sine is h, so a shared height is a horizontal line that touches twice.
- do: Start with the special angle [[π|6]]. Its point on the unit circle is ([[√{3}|2]], [[1|2]]), so sin([[π|6]]) = [[1|2]].
  because: Sine is the height, the y-coordinate, of the point on the unit circle, and [[π|6]] is the 30° special angle.
- do: 'Mirror that point across the vertical axis: ([[√{3}|2]], [[1|2]]) becomes (−[[√{3}|2]], [[1|2]]). This new point stops [[π|6]] short of the half turn π, so its angle is π − [[π|6]] = [[6π|6]] − [[π|6]] = [[5π|6]].'
  because: A mirror across the vertical axis keeps the height and swaps right for left. To subtract, write π as [[6π|6]] so both fractions have the bottom 6.
- do: 'So sin([[5π|6]]) = [[1|2]] as well: the horizontal line y = [[1|2]] touches the sine graph at θ = [[π|6]] and at θ = [[5π|6]].'
  because: Both points have the same height, [[1|2]].
- do: 'Answer (a): two different angles share the output [[1|2]], so sine fails the horizontal line test and is not a one-to-one function.'
  because: The test fails as soon as one horizontal line touches twice, so one pair is a complete proof.
- do: 'It is worse than two: [[π|6]] + 2π = [[π|6]] + [[12π|6]] = [[13π|6]] lands on the same point, so sin([[13π|6]]) = [[1|2]] too, and every further full turn adds another angle.'
  because: "2π is one full turn, and a full turn ends where it started."
- do: 'For (b), place the kept angles on the circle: θ = −[[π|2]] is the bottom, (0, −1); θ = 0 is the right end, (1, 0); θ = [[π|2]] is the top, (0, 1).'
  because: −[[π|2]] is a quarter turn clockwise from (1, 0), and [[π|2]] is a quarter turn counterclockwise.
- do: As θ grows from −[[π|2]] to [[π|2]], the point travels up the right half of the circle, from the bottom to the top. Its height climbs the whole way.
  because: On the right half each counterclockwise step lifts the point; the height starts to fall only after the top, and the top is where the piece ends.
- do: 'No repeats: a height that only climbs never returns to a value it already had, so every horizontal line touches the kept piece at most once.'
  because: That is what passing the horizontal line test means.
- do: 'Nothing missing: the height moves smoothly from −1 up to 1, so it passes through every value in between, and the square brackets keep both ends, where the heights are −1 and 1.'
  because: 'Like an elevator riding from the lowest floor to the highest: it passes every level on the way, and both end floors are part of the ride.'
- do: 'Look back at the pair from (a): [[π|6]] is in the kept piece, but [[5π|6]] is not, because [[π|2]] = [[3π|6]] and [[5π|6]] is bigger than [[3π|6]]. The cut threw the duplicate away.'
  because: 'To compare fractions of π, give them the same bottom and compare the tops: 5 > 3.'
a: |-
  (a) sin([[π|6]]) = sin([[5π|6]]) = [[1|2]], so the line y = [[1|2]] crosses the sine graph twice: sine fails the horizontal line test.
  (b) On [−[[π|2]], [[π|2]]] the height climbs from −1 to 1 without turning back, so each value in [−1, 1] is taken exactly once.
check: 'Second way, from the graph. (a) The sine wave rises to its top at θ = [[π|2]] and comes down the same way it went up, so two angles the same distance before and after [[π|2]] have the same height. [[π|6]] sits [[π|3]] before the top, since [[π|2]] − [[π|6]] = [[3π|6]] − [[π|6]] = [[2π|6]] = [[π|3]], and [[5π|6]] sits [[π|3]] after it, since [[5π|6]] − [[π|2]] = [[5π|6]] − [[3π|6]] = [[2π|6]] = [[π|3]], so their heights match. (b) Evaluate the ends and the middle: sin(−[[π|2]]) = −1, sin 0 = 0, sin([[π|2]]) = 1. That is bottom, middle, top in order, with no top or bottom strictly between, so the piece never turns around.'
visuals:
- kind: unit_circle
  params:
    deg: 30
    coords: true
    label: π/6
  caption: 'The point at [[π|6]] is ([[√{3}|2]], [[1|2]]): its height is [[1|2]].'
- kind: unit_circle
  params:
    deg: 150
    coords: true
    label: "5π/6"
  caption: 'Its mirror image across the vertical axis, at [[5π|6]], is (−[[√{3}|2]], [[1|2]]): the same height, [[1|2]].'
- kind: graph
  params:
    fn: sin
    xr:
    - -1.5708
    - 1.5708
    yr:
    - -1.5
    - 1.5
    marks:
    - domain
    - range
    points:
    - - -1.5708
      - -1
      - (−π/2, −1)
    - - 1.5708
      - 1
      - (π/2, 1)
  caption: The kept piece climbs from height −1 to height 1 and never turns back.
id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/example
```

## The trap

Cutting sine to [0, π], the top half of the circle, because it looks like a natural half. On [0, π] sine climbs and then falls, so sin([[π|6]]) = sin([[5π|6]]) = [[1|2]] still repeats, and it never reaches a negative height. Sine's piece is the right half of the circle, from the bottom to the top: [−[[π|2]], [[π|2]]]. Say it to yourself: sine climbs the right side.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the sine wave and slide a ruler, held flat, from the bottom of the wave to the top. At height [[1|2]] it touches the wave at [[π|6]], [[5π|6]], [[13π|6]], [[17π|6]] and on forever: sine fails the horizontal line test. Now erase everything except the rising arc from (−[[π|2]], −1) to ([[π|2]], 1). Slide the ruler again: at every height from −1 to 1 it touches the arc exactly once.'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -1.5707963267948966
      - 1.5707963267948966
      yr:
      - -1.5
      - 1.5
      marks:
      - domain
      - range
      points:
      - - -1.5707963267948966
        - -1
        - (−π/2, −1)
      - - 1.5707963267948966
        - 1
        - (π/2, 1)
    caption: 'The arc that is kept: its shadow on the horizontal axis is [−[[π|2]], [[π|2]]], and its shadow on the vertical axis is all of [−1, 1].'
- label: As a story
  text: 'You ride a Ferris wheel whose hub is at height 0 and whose seat is 1 unit from the hub, so your height is the sine of the angle the wheel has turned. On each lap you reach the height [[1|2]] twice: once on the right side going up, at [[π|6]], and once on the left side coming down, at [[5π|6]]. A photo that shows only your height cannot tell those two moments apart. If everyone agrees to talk only about the climb up the right side, from the bottom to the top, each height names exactly one moment of the ride.'
  visual:
    kind: unit_circle
    params:
      deg: 150
      coords: true
      label: "5π/6"
    caption: 'At [[5π|6]] the seat is on the left side, coming down, at height [[1|2]]: the same height it had at [[π|6]] on the way up.'
- label: With small numbers
  text: 'Look at the table of sine values: the output row holds three 0s, under the inputs 0, π and 2π. Three inputs, one output. A backward machine handed the number 0 would have three angles to choose from and no rule for choosing, so it could not be a function. On the kept piece [−[[π|2]], [[π|2]]], only θ = 0 still has height 0, because π and 2π are both bigger than [[π|2]].'
  visual:
    kind: fntable
    params:
      in: θ
      out: sin θ
      x:
      - "0"
      - π/2
      - π
      - "3π/2"
      - "2π"
      "y":
      - "0"
      - "1"
      - "0"
      - −1
      - "0"
      solve: "0"
    caption: 'The three 0s in the output row point up to three different inputs: 0, π and 2π.'
- label: Why it must be true
  text: 'Running a function backward is the same as reflecting its graph over the line y = x: each point (θ, height) becomes (height, θ). The points ([[π|6]], [[1|2]]) and ([[5π|6]], [[1|2]]) become ([[1|2]], [[π|6]]) and ([[1|2]], [[5π|6]]): one input, [[1|2]], with two outputs. The vertical line x = [[1|2]] crosses the reflected graph more than once, so the reflection is not a function. The only way out is to keep fewer points: a piece of the graph where no two points share a height.'
  visual:
    kind: vline
    params:
      ok: false
    caption: A vertical line that crosses a graph more than once means the graph is not a function; the mirror image of the whole sine wave fails in exactly this way.
- label: As a rule of thumb
  text: 'For a smooth wave like sine: if the graph turns around, going up and then down or down and then up, it fails the horizontal line test, because the heights near the turn are visited once on each side of it. So keep a stretch that runs from one turn to the next with no turn inside. For sine, the bottom at −[[π|2]] and the next top at [[π|2]] mark that stretch.'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - 0
      - 6.2832
      yr:
      - -1.5
      - 1.5
      marks:
      - keypoints
    caption: The top at [[π|2]] and the bottom at [[3π|2]] are turns, and heights repeat on the two sides of each one.
```

## Ways to say and write it

```quarry-forms
words: 'On the angles from minus pi over two to pi over two, sine is one-to-one: it hits every height from minus one to one exactly once.'
sentence: The sine function, restricted to the angles θ with −[[π|2]] ≤ θ ≤ [[π|2]], is a one-to-one function whose outputs are all the numbers from −1 to 1.
math:
- −[[π|2]] ≤ θ ≤ [[π|2]]
- '[−[[π|2]], [[π|2]]]'
- '{θ | −[[π|2]] ≤ θ ≤ [[π|2]]}'
- sin a = sin b only when a = b, for a and b in [−[[π|2]], [[π|2]]]
- 'outputs: −1 ≤ sin θ ≤ 1, that is [−1, 1]'
- 'graph words: the rising arc from (−[[π|2]], −1) to ([[π|2]], 1)'
analogy: 'Like agreeing to describe a Ferris wheel seat only on its climb up the right side, from the bottom to the top: then its height alone tells you exactly where it is.'
visual:
  kind: number_line
  params:
    lo: -1.5707963267948966
    hi: 1.5707963267948966
    lo_closed: true
    hi_closed: true
    marks:
    - - -1.5707963267948966
      - −π/2
    - - 0
      - "0"
    - - 1.5707963267948966
      - π/2
  caption: 'Filled dots at both ends: the restricted domain keeps −[[π|2]] and [[π|2]].'
```

## Strategy

```quarry-strategy
title: Checking whether a piece of a graph can be run backward
steps:
- Write the piece as an interval of inputs, for example [0, π].
- 'Repeat check: look for a top or a bottom strictly inside the piece, or for two inputs with the same output. Either one means some horizontal line crosses twice.'
- 'Coverage check: find the outputs at the two ends and at any top or bottom, then list every height the piece reaches. Compare that with every height the full function reaches; for sine that is [−1, 1].'
- 'Ends check: if a needed height appears only at an end of the piece, that end must be kept, with a square bracket.'
- 'Agreement check: among the pieces that pass, use the agreed one, so your answers match everyone else''s. For sine it is [−[[π|2]], [[π|2]]].'
flow:
- ask: Does some horizontal line cross the piece two or more times?
  "yes": Heights repeat, so the piece fails. Shorten it so no top or bottom sits inside it.
  "no": No repeats. Go on.
- ask: Does the piece reach every height the full function reaches (for sine, every number from −1 to 1, ends included)?
  "yes": Nothing is missing. Go on.
  "no": Some heights would have no input to go back to. Widen the piece, or change a round bracket to a square one if an end is missing.
- ask: Is it the agreed piece (for sine, [−[[π|2]], [[π|2]]])?
  "yes": 'Use it: this is the restricted domain.'
  "no": It may work, but answers would not match anyone else's. Use the agreed piece.
```

## Common mistakes

```quarry-counter
- wrong: 'Using a vertical line: every vertical line crosses the sine wave once, so sine must have an inverse function.'
  why: The vertical line test only shows that sine is a function, one height for each angle. Running sine backward starts from a height, and all the angles with that height lie on one horizontal line.
  right: Slide a horizontal line instead. The line y = [[1|2]] crosses the wave at [[π|6]] and at [[5π|6]], so sine fails the horizontal line test.
- wrong: Keeping one full lap, [0, 2π], and expecting the repeats to be gone.
  why: 'One lap still rises and falls: sin([[π|6]]) = sin([[5π|6]]) = [[1|2]], and sin 0 = sin π = sin 2π = 0, all inside [0, 2π].'
  right: Keep only the climb from the bottom to the top, [−[[π|2]], [[π|2]]], where no height repeats.
- wrong: Keeping [0, [[π|2]]] because nothing repeats there.
  why: No repeats is only half the job. Every angle from 0 to [[π|2]] has a height of 0 or more, so a negative height such as −[[1|2]] would have no angle to go back to.
  right: 'The piece must also reach every height from −1 to 1. [−[[π|2]], [[π|2]]] does: it runs from sin(−[[π|2]]) = −1 up to sin([[π|2]]) = 1.'
- wrong: Writing the restricted domain with round brackets, (−[[π|2]], [[π|2]]).
  why: Round brackets drop the ends, and the ends are the only angles in the piece with heights −1 and 1.
  right: 'Use square brackets: [−[[π|2]], [[π|2]]].'
- wrong: Thinking the cut changes sine, so that sin([[5π|6]]) is no longer [[1|2]].
  why: 'The cut does not change a single value of sine: sin([[5π|6]]) is still [[1|2]]. It only decides which angles a backward machine is allowed to hand back.'
  right: Sine still works on every angle. The restricted domain [−[[π|2]], [[π|2]]] matters only when sine is run backward.
- wrong: Believing every function must be cut before it can have an inverse function.
  why: 'Only a function that fails the horizontal line test needs a cut. y = x³ only climbs: (−2)³ = −8, 1³ = 1, 2³ = 8, and no two inputs ever share an output.'
  right: Run the horizontal line test first, and cut only when it fails, as it does for sine.
```

## Tips

- Memory device: a vertical line asks whether it is a function (each x has one y); a horizontal line asks whether it can run backward (each y has one x).
- Memory cue for the piece: **sine climbs the right side**. Picture the right half of the unit circle, from the bottom at −[[π|2]] to the top at [[π|2]].
- Check any piece in ten seconds: find sine at its two ends and its middle. For [−[[π|2]], [[π|2]]] you get −1, 0, 1, climbing in order with no top or bottom in between.
- To show on paper that a function fails the horizontal line test, write one pair of inputs with the same output, such as sin([[π|6]]) = sin([[5π|6]]) = [[1|2]]. One pair is a complete proof.
- Rebuild, do not memorize: draw the unit circle, trace the right half from the bottom to the top, and you have the piece [−[[π|2]], [[π|2]]] and the heights [−1, 1].
- Cosine and tangent repeat too, so each needs its own cut, chosen by the same two checks: no repeats, nothing missing.

## Reminders

```quarry-remind
- skill: What a function is
  text: 'Each input gets exactly one output: the angle [[π|6]] goes in, and sin([[π|6]]) = [[1|2]] is the one height that comes out.'
- skill: The vertical line test
  text: 'A graph is a function when no vertical line crosses it twice. A circle is not one: the vertical line through its center crosses it at the top and at the bottom.'
- skill: Sine on the unit circle
  text: 'sin θ is the height, the y-coordinate, of the point at angle θ: at θ = [[π|2]] the point is the top, (0, 1), so sin([[π|2]]) = 1.'
- skill: The graph of sine
  text: 'Angle across, height up: (0, 0), up to ([[π|2]], 1), down through (π, 0) to ([[3π|2]], −1), back to (2π, 0), then the same wave again.'
- skill: Reflecting over the line y = x
  text: 'Swap the two coordinates of each point: ([[π|6]], [[1|2]]) on the sine graph becomes ([[1|2]], [[π|6]]) on its mirror image.'
- skill: Square and round brackets
  text: 'A square bracket keeps the end, a round one leaves it out: [−1, 1] contains −1 and 1, and (−1, 1) does not.'
- skill: Full turns and negative angles
  text: 'Adding 2π is one more full turn and lands on the same point: [[π|6]] + 2π = [[13π|6]]. A negative angle turns clockwise: −[[π|2]] lands at the bottom, (0, −1).'
- skill: Comparing fractions of π
  text: 'Give both the same bottom first: [[π|2]] = [[3π|6]], so [[5π|6]] is bigger than [[π|2]] because 5 > 3.'
- skill: Squaring a negative number
  text: 'A negative times a negative is positive: (−2)² = (−2) · (−2) = 4, the same as 2² = 4.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: A hill that fails the horizontal line test, and where to cut it'
  q: The figure shows the graph of f(x) = −(x − 1)² + 3, a hill whose top is the point (1, 3). Does f pass the horizontal line test? If not, give two inputs with the same output to prove it. Then choose which inputs to keep so that f passes the test and still reaches every height it reached before.
  steps:
  - do: 'Say in plain words what is asked: can f be run backward? For that, each output must come from only one input.'
    because: An inverse function takes each output back to the input it came from. If one output comes from two inputs, there is no single input to go back to, so there is no inverse function.
  - do: 'Picture the graph with inputs across and outputs up. Write f(x) = 3 − (x − 1)². The square (x − 1)² is never negative and is 0 only at x = 1. So f(x) is never above 3 and equals 3 only at x = 1. The graph is a hill: it climbs to its top (1, 3), turns, and falls. Far out on either side it drops below any height you name. So the heights f reaches are all y ≤ 3.'
    because: 'Inputs the same distance left and right of 1, such as 0 and 2, give the same square. So the two sides of the hill are mirror images. Sine''s wave does the same: it climbs to 1 at [[π|2]] and then comes back down through the same heights.'
  - do: Slide a horizontal line from the bottom of the picture to the top. Every height below 3 meets the hill twice, once on the climb and once on the fall. The height 3 meets it once, at the top. Heights above 3 miss it.
    because: The horizontal line test fails as soon as a single height is touched at two or more points.
  - do: 'Write the proof as a pair, using the height 2: f(0) = −(0 − 1)² + 3 = −1 + 3 = 2 and f(2) = −(2 − 1)² + 3 = −1 + 3 = 2, so f(0) = f(2) = 2.'
    because: Two inputs with one shared output are a complete proof. The line y = 2 crosses the graph at (0, 2) and at (2, 2), so f is not a one-to-one function. On all real numbers it has no inverse function.
  - do: 'Cut the domain the way sine is cut: keep a stretch of inputs with no turn inside it that still reaches every output. The only turn is the top at x = 1. So keep the climb up to and including the top: x ≤ 1, the interval (−∞, 1].'
    because: With no turn inside, the graph only rises, so it never comes back to a height it already had. Keeping x = 1 keeps the top height 3. The climb has no bottom, so no height below 3 is lost. The fall, x ≥ 1, works equally well. The climb is chosen to match sine's piece [−[[π|2]], [[π|2]]], which also climbs up to its top.
  - do: 'Check the stretch. Evaluate at its end and at points to its left: f(1) = 3, f(0) = 2, f(−1) = −(−2)² + 3 = −1 and f(−2) = −(−3)² + 3 = −6. Moving right, the outputs −6, −1, 2, 3 only go up. Slide the horizontal line again over this half of the hill: every height y ≤ 3 now touches it exactly once.'
    because: For x ≤ 1, moving right brings x closer to 1. So (x − 1)² shrinks and f(x) = 3 − (x − 1)² grows, and no height repeats. The graph rises from below any height you name up to 3, so every height y ≤ 3 is reached. Both checks pass, so f on (−∞, 1] is a one-to-one function and has an inverse function.
  a: No. f(0) = f(2) = 2, so the horizontal line y = 2 crosses the graph twice and f is not one-to-one. Keep only x ≤ 1, the interval (−∞, 1]. There f rises all the way to its top f(1) = 3 and takes every height y ≤ 3 exactly once, so it has an inverse function. (The other half, x ≥ 1, the interval [1, ∞), works equally well.)
  check: 'Run the cut function backward. From y = 3 − (x − 1)² we get (x − 1)² = 3 − y. With x ≤ 1, x − 1 is zero or negative, so x − 1 = −√{3 − y} and x = 1 − √{3 − y}. That is one input for each y ≤ 3. Test it: y = 2 gives x = 1 − √{1} = 0, and f(0) = 2 (the other input, 2, has been cut away). y = −6 gives x = 1 − √{9} = −2, and f(−2) = −6. y = 3 gives x = 1 − √{0} = 1, and f(1) = 3. For y above 3, 3 − y is negative and has no square root, which matches the hill never going above 3.'
  write:
  - f(0) = −(0 − 1)² + 3 = 2 and f(2) = −(2 − 1)² + 3 = 2, so f(0) = f(2) = 2
  - 'One output comes from two inputs, so the line y = 2 crosses the graph twice: f fails the horizontal line test, is not one-to-one, and has no inverse function on all real numbers'
  - The only turn is the top (1, 3), so keep x ≤ 1, the interval (−∞, 1] (keeping x ≥ 1, the interval [1, ∞), is also correct)
  - 'Check: f(−2) = −6, f(−1) = −1, f(0) = 2, f(1) = 3, rising all the way up to the top (for x ≥ 1: f(1) = 3, f(2) = 2, f(3) = −1, f(4) = −6, falling all the way)'
  - On the kept piece each height y ≤ 3 is reached exactly once, so f is one-to-one there and has an inverse function
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-1-a-familiar-function-that-fails-and-its-cut
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 1
      k: 3
      points:
      - - 0
        - 2
        - (0, 2)
      - - 2
        - 2
        - (2, 2)
      - - 1
        - 3
        - (1, 3)
      xr:
      - -3
      - 5
      yr:
      - -7
      - 5
    caption: The hill y = −(x − 1)² + 3 with its top marked at (1, 3). The marked points (0, 2) and (2, 2) sit at the same height, so the horizontal line y = 2 meets the graph twice. The climb left of x = 1, top included, is the piece that is kept.
- title: 'rung 2: one height, three angles'
  q: Find every angle θ from 0 to 2π, ends included, with sin θ = 0. What does the answer say about sine and the horizontal line test?
  steps:
  - do: 'Say what it asks: the output is 0; find every input that gives it. This finds every place where the line y = 0 touches the sine graph, so you can count them.'
    because: Solving sin θ = 0 reads the graph backward, from a height to the angles.
  - do: 'On the unit circle, height 0 means the point lies on the horizontal axis: at (1, 0) or at (−1, 0).'
    because: Sine is the y-coordinate, and y = 0 only on the horizontal axis.
  - do: (1, 0) is the point for θ = 0 and, after a full turn, for θ = 2π. (−1, 0) is the point for θ = π.
    because: "0 is the starting point, π is a half turn, and 2π is a full turn back to the start."
  - do: 'Plug each one back in: sin 0 = 0, sin π = 0, sin 2π = 0.'
    because: Each of those points has y-coordinate 0.
  - do: 'Three angles share one height, so the line y = 0 touches the sine graph three times: sine fails the horizontal line test.'
    because: Passing allows at most one touch for every horizontal line.
  a: |-
    θ = 0, π, 2π
    Sine fails the horizontal line test.
  check: 'Read the graph: the sine wave crosses the horizontal axis at 0, at π and at 2π, the three places where its height is 0.'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - 0
      - 6.2832
      yr:
      - -1.5
      - 1.5
      points:
      - - 0
        - 0
        - "0"
      - - 3.1416
        - 0
        - π
      - - 6.2832
        - 0
        - "2π"
    caption: 'The sine wave meets height 0 at θ = 0, π and 2π: three angles, one height.'
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-2-one-height-three-angles
- title: 'rung 3: half a lap, the top half of the circle'
  q: Suppose you keep only the angles in [0, π], the top half of the unit circle. On that piece, does any height repeat? Is every height from −1 to 1 reached?
  steps:
  - do: 'Say what it asks: on the angles from 0 to π only, check for repeated heights, then for missing heights.'
    because: A piece can be the domain of an inverse sine that answers every height from −1 to 1 only if no height repeats and none of those heights is missing.
  - do: 'Check one height: sin([[π|6]]) = [[1|2]] and sin([[5π|6]]) = [[1|2]], and both angles lie in [0, π].'
    because: '[[π|6]] is positive, and [[5π|6]] is less than [[6π|6]], which is π.'
  - do: 'So the line y = [[1|2]] still touches the piece twice: heights repeat.'
    because: Two angles in the piece share one height.
  - do: 'Now the heights reached: from 0 to π the point stays on the top half of the circle, rising from (1, 0) to the top, (0, 1), and coming back down to (−1, 0). Every height is between 0 and 1, so the piece reaches [0, 1].'
    because: Every point on the top half has a y-coordinate of 0 or more, and the highest one is the top, at height 1.
  - do: A negative height such as −[[1|2]] is never reached.
    because: No point on the top half lies below the horizontal axis.
  a: |-
    Heights repeat: sin([[π|6]]) = sin([[5π|6]]) = [[1|2]].
    Only the heights in [0, 1] are reached.
    The piece [0, π] does not work for sine.
  check: 'On the graph, sine on [0, π] is one hump: up to 1 at [[π|2]] and back down to 0, never below the axis. A hump repeats the heights on its two sides and has nothing below 0.'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - 0
      - 3.1416
      yr:
      - -1.5
      - 1.5
      marks:
      - range
      compare:
        fn: line
        m: 0
        c: 0.5
        xr:
        - 0
        - 3.1416
        yr:
        - -1.5
        - 1.5
      points:
      - - 0.5236
        - 0.5
        - π/6
      - - 2.618
        - 0.5
        - "5π/6"
    caption: 'On [0, π] the line at height [[1|2]] still crosses twice, and the shaded heights stop at 0: nothing below the axis.'
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-3-half-a-lap-the-top-half-of-the-circle
- title: 'rung 4: a quarter lap, nothing repeated, something missing'
  q: On the angles in [0, [[π|2]]], does any height repeat? Is every height from −1 to 1 reached?
  steps:
  - do: 'Say what it asks: run the same two checks, repeats and missing heights, on the quarter lap from 0 to [[π|2]].'
    because: A usable piece must pass both.
  - do: From 0 to [[π|2]] the point moves from (1, 0) up to the top, (0, 1), through the first quadrant, rising the whole way.
    because: In the first quadrant each counterclockwise step lifts the point.
  - do: The height climbs from sin 0 = 0 to sin([[π|2]]) = 1 and never comes back down, so no height repeats.
    because: A height that only climbs cannot return to an earlier value.
  - do: But every height on this piece is between 0 and 1. The height −[[1|2]], for example, is never reached.
    because: Points in the first quadrant have a y-coordinate of 0 or more.
  - do: 'So a backward machine built on this piece would have no angle to hand back for −[[1|2]]: the piece has no repeats but is too short.'
    because: An inverse sine that answers every height from −1 to 1 needs an angle for each of them.
  a: |-
    No height repeats.
    Only the heights in [0, 1] are reached, so every negative height is missing.
    Sine on [0, [[π|2]]] can be run backward, but only for heights from 0 to 1, so it cannot be the piece for an inverse sine that answers every height from −1 to 1.
  check: On the graph, the quarter lap from (0, 0) to ([[π|2]], 1) stays on or above the horizontal axis, so the dashed line at height −[[1|2]] never meets it.
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - 0
      - 1.5708
      yr:
      - -1.5
      - 1.5
      marks:
      - domain
      - range
      compare:
        fn: line
        m: 0
        c: -0.5
        xr:
        - 0
        - 1.5708
        yr:
        - -1.5
        - 1.5
    caption: 'The quarter lap only climbs, but the dashed line at −[[1|2]] never meets it: negative heights are missing.'
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-4-a-quarter-lap-nothing-repeated-something-missing
- title: 'rung 5: the right climb with its ends left out'
  q: On the angles in (−[[π|2]], [[π|2]]), with round brackets, is every height from −1 to 1 reached?
  steps:
  - do: 'Say what it asks: the round brackets leave out both ends. Does leaving them out lose any height?'
    because: A round bracket means that end is not in the piece.
  - do: Height 1 belongs only to the top of the circle, (0, 1), which is the point for θ = [[π|2]].
    because: The top is the only point on the unit circle with y-coordinate 1.
  - do: '[[π|2]] is an end, and the round bracket leaves it out. Any other angle at the top is a full turn away, such as [[π|2]] − 2π = [[π|2]] − [[4π|2]] = −[[3π|2]], which is below −[[π|2]] and so outside the piece.'
    because: Taking away a full turn, 2π, lands on the same point; to subtract, write 2π as [[4π|2]].
  - do: In the same way, height −1 belongs only to the bottom, (0, −1), the point for θ = −[[π|2]], and that end is left out too.
    because: The bottom is the only point with y-coordinate −1, and every other angle that lands there is a full turn away from −[[π|2]], outside the piece.
  - do: So the heights reached are all the numbers strictly between −1 and 1, that is (−1, 1). The heights −1 and 1 are missing.
    because: The climb never arrives at its own ends.
  - do: 'Fix it by closing the brackets: [−[[π|2]], [[π|2]]].'
    because: Square brackets keep the ends, and with them the heights −1 and 1.
  a: |-
    No: the heights reached are (−1, 1), so −1 and 1 are missing.
    Closing the brackets, [−[[π|2]], [[π|2]]], fixes it.
  check: 'Evaluate sine at the two dropped ends: sin(−[[π|2]]) = −1 and sin([[π|2]]) = 1. Those are exactly the two missing heights.'
  visual:
    kind: number_line
    params:
      lo: -1.5708
      hi: 1.5708
      lo_closed: false
      hi_closed: false
      marks:
      - - -1.5708
        - −π/2
      - - 0
        - "0"
      - - 1.5708
        - π/2
    caption: 'Open dots at −[[π|2]] and [[π|2]]: the ends are left out, and with them the heights −1 and 1.'
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-5-the-right-climb-with-its-ends-left-out
- title: 'rung 6: the agreed piece passes both checks'
  q: Show that on [−[[π|2]], [[π|2]]] sine repeats no height and reaches every height from −1 to 1.
  steps:
  - do: 'Say what it asks: run the same two checks on the closed piece from −[[π|2]] to [[π|2]].'
    because: This is the piece that will be used, so it must pass both.
  - do: 'Evaluate the ends and the middle: sin(−[[π|2]]) = −1, sin 0 = 0, sin([[π|2]]) = 1.'
    because: The points are the bottom, (0, −1), the right end, (1, 0), and the top, (0, 1).
  - do: Between them the point climbs the right half of the circle, through the fourth quadrant and then the first, rising the whole time.
    because: On the right half each counterclockwise step lifts the point.
  - do: 'No repeats: the height only climbs.'
    because: A climbing height never returns to an earlier value.
  - do: 'Nothing missing: the height moves smoothly from −1 to 1, and the square brackets keep both ends, so every height in [−1, 1] is reached, each exactly once.'
    because: A smooth climb from −1 to 1 passes through every value in between, and the two ends supply −1 and 1.
  a: |-
    No height repeats, and every height in [−1, 1] is reached exactly once.
    This is the restricted domain for sine: [−[[π|2]], [[π|2]]].
  check: On the graph, the arc from (−[[π|2]], −1) to ([[π|2]], 1) rises the whole way with no top or bottom inside it, and its shadow on the vertical axis covers all of [−1, 1].
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -1.5708
      - 1.5708
      yr:
      - -1.5
      - 1.5
      marks:
      - domain
      - range
      points:
      - - -1.5708
        - -1
        - (−π/2, −1)
      - - 0
        - 0
        - (0, 0)
      - - 1.5708
        - 1
        - (π/2, 1)
    caption: The kept arc climbs from (−[[π|2]], −1) to ([[π|2]], 1), and its shadow on the vertical axis is all of [−1, 1].
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-6-the-agreed-piece-passes-both-checks
- title: 'rung 7: another piece that works, and why it is not the one used'
  q: 'Check the angles from [[π|2]] to [[3π|2]], ends included: the left half of the circle. Do they pass both checks? Then explain why [−[[π|2]], [[π|2]]] is the piece everyone uses instead.'
  steps:
  - do: 'Say what it asks: run the two checks on a second piece, then explain a choice between two pieces that both pass.'
    because: More than one piece can work, so the question is why one of them is chosen.
  - do: 'Ends and middle: sin([[π|2]]) = 1 at the top, sin π = 0 at the left end, (−1, 0), and sin([[3π|2]]) = −1 at the bottom, (0, −1).'
    because: Sine is the y-coordinate of each of those points.
  - do: Between them the point moves down the left half of the circle, from the top to the bottom, and its height falls the whole time.
    because: On the left half each counterclockwise step lowers the point.
  - do: 'So no height repeats, and every height from 1 down to −1 is reached once: this piece passes both checks.'
    because: A height that only falls cannot repeat, and a smooth fall from 1 to −1 passes every value between, with both ends kept.
  - do: Compare the two pieces. [−[[π|2]], [[π|2]]] contains 0 and the first-quadrant special angles [[π|6]], [[π|4]] and [[π|3]]. The left piece contains none of them, not even 0.
    because: Every angle in the left piece is at least [[π|2]], and 0, [[π|6]], [[π|4]] and [[π|3]] are all smaller than [[π|2]].
  - do: For those reasons mathematicians agreed on [−[[π|2]], [[π|2]]]. The choice is a convention, and what matters most is that everyone uses the same piece.
    because: If two people used different pieces, running sine backward would give them different angles for the same height, and both would think they were right.
  a: |-
    Yes: from [[π|2]] to [[3π|2]] sine falls from 1 to −1 with no repeats, so this piece would work.
    The agreed piece is [−[[π|2]], [[π|2]]], because it contains 0 and the small positive special angles, and one agreed piece means one answer for everyone.
  check: On the graph, sine from [[π|2]] to [[3π|2]] runs downhill the whole way, from 1 at the top to −1 at the bottom, with no turn inside, so each horizontal line between −1 and 1 crosses it once.
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - 1.5708
      - 4.7124
      yr:
      - -1.5
      - 1.5
      marks:
      - domain
      - range
      points:
      - - 1.5708
        - 1
        - π/2
      - - 4.7124
        - -1
        - "3π/2"
    caption: From [[π|2]] to [[3π|2]] the wave runs downhill from 1 to −1, so this piece passes too; it is not the one chosen.
  id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/ladder/rung-7-another-piece-that-works-and-why-it-is-not-the-one-used
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/flash/why-must-a-trig-function-have
  q: Why must a trig function have its domain cut before it can have an inverse function?
  a: Every trig function repeats. Sine, for example, gives [[1|2]] at [[π|6]] and again each time you add 2π to that angle. Run backward, [[1|2]] would point to infinitely many angles instead of one, so we keep a piece where no output repeats.
- id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/flash/what-does-the-horizontal-line-test
  q: What does the horizontal line test tell you about a function?
  a: |-
    Whether it has an inverse function.
    Pass: no horizontal line crosses the graph more than once, so it is a one-to-one function and has an inverse.
    Fail: some line crosses two or more times, so two inputs share an output and, on that domain, there is no inverse.
- id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/flash/what-restricted-domain-does-sine-get
  q: What restricted domain does sine get, and why does that stretch work?
  a: |-
    [−[[π|2]], [[π|2]]]
    Like a Ferris wheel seat climbing from the bottom to the top, sine rises there without turning back, from sin(−[[π|2]]) = −1 to sin([[π|2]]) = 1, so each height from −1 to 1 happens exactly once.
- id: trigonometry/inverse-trigonometric-functions/why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse/flash/why-is-0-the-wrong
  q: Why is [0, π] the wrong piece of sine to keep?
  a: |-
    On [0, π] sine climbs and then falls, so heights repeat: [[π|6]] and [[5π|6]] both give [[1|2]].
    It also never goes below 0, so negative outputs such as −1 are never reached.
```
