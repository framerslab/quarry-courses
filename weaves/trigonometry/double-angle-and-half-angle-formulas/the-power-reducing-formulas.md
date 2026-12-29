---
id: d836fe79-cf5c-5b4e-b46c-a8c6fc028595
slug: the-power-reducing-formulas
title: The power-reducing formulas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The power-reducing formulas

## In plain words

A square such as sin² t means sin t times itself. The little raised 2 is its power. Squares are awkward: you know how to graph and handle a plain cosine wave, but not a squared one. A **power-reducing formula** trades the square for a plain cosine of the doubled angle. Picture a seesaw whose pivot sits at height one half. On one end rides cos² t, on the other sin² t. Their heights always add to 1, so whatever one end gains above one half, the other loses below it. The cos² t end sits half of cos 2t above the pivot. So cos² t is one half plus half of cos 2t, and sin² t is one half minus it.

## Picture

```quarry-visual
kind: graph
params:
  fn: cos
  A: -0.5
  w: 2
  phi: 0
  B: 0.5
  compare:
    fn: cos
    A: 0.5
    w: 2
    phi: 0
    B: 0.5
  marks:
  - midline
  hlines:
  - 1
caption: The solid wave sin² t = [[1 − cos 2t|2]] and the dashed wave cos² t = [[1 + cos 2t|2]] mirror each other across the midline y = [[1|2]], so at every t they add to 1.
```

![The graph of y = −0.5 cos 2x + 0.5, solid, beside y = 0.5 cos 2x + 0.5, dashed, with the midline marked.](./assets/diagrams/the-power-reducing-formulas-picture-1.svg)

## Why it works

These formulas are two forms of cos 2t read backward. Take the double-angle formula cos 2t = 1 − 2 sin² t and get sin² t alone: add 2 sin² t to both sides, subtract cos 2t, divide by 2. That leaves sin² t = [[1 − cos 2t|2]]. Take cos 2t = 2 cos² t − 1 instead: add 1, divide by 2, and cos² t = [[1 + cos 2t|2]]. The trade is worth making because a plain cosine wave shows its amplitude, midline and period at a glance, while sin² t hides them: written as [[1|2]] − [[1|2]] cos 2t, it shows amplitude [[1|2]], midline y = [[1|2]] and period π.

## The rule

sin² t = [[1 − cos 2t|2]] and cos² t = [[1 + cos 2t|2]], for every angle t.
Dividing the first by the second gives tan² t = [[1 − cos 2t|1 + cos 2t]], wherever cos 2t ≠ −1.

## How to do it

1. Find the square, sin² or cos² of some angle, and read the whole angle inside it: in cos² 3t the angle is 3t.
2. Choose the formula by the name: a sine squared takes the minus, sin² A = [[1 − cos 2A|2]]; a cosine squared takes the plus, cos² A = [[1 + cos 2A|2]].
3. Double the whole angle for the new cosine: 3t becomes 6t, and 75° becomes 150°.
4. Keep the bottom 2, and multiply any number in front through: 6 · [[1 − cos 2t|2]] = 3(1 − cos 2t) = 3 − 3 cos 2t.
5. If a new square shows up, such as cos² 2t, use the cosine formula again with the angle doubled again: cos² 2t = [[1 + cos 4t|2]].
6. Check: put a special angle such as t = 30° into the start and into the finish; the two numbers must match.

## Table

```quarry-table
head:
- t
- "2t"
- cos 2t
- sin² t
- '[[1 − cos 2t|2]]'
- cos² t
- '[[1 + cos 2t|2]]'
rows:
- - "0°"
  - "0°"
  - "1"
  - "0"
  - "0"
  - "1"
  - "1"
- - "30°"
  - "60°"
  - '[[1|2]]'
  - '[[1|4]]'
  - '[[1|4]]'
  - '[[3|4]]'
  - '[[3|4]]'
- - "45°"
  - "90°"
  - "0"
  - '[[1|2]]'
  - '[[1|2]]'
  - '[[1|2]]'
  - '[[1|2]]'
- - "60°"
  - "120°"
  - −[[1|2]]
  - '[[3|4]]'
  - '[[3|4]]'
  - '[[1|4]]'
  - '[[1|4]]'
- - "90°"
  - "180°"
  - −1
  - "1"
  - "1"
  - "0"
  - "0"
```

## Worked example

```quarry-example
title: Rewriting 6 sin² t as a plain wave
q: Write 6 sin² t with no square, then say how low and how high its graph goes.
steps:
- do: 'Say what is asked: find an expression equal to 6 sin² t at every angle, with no sine or cosine squared, and then read the lowest and highest values of its graph.'
  because: Trading a square for a plain cosine is what a power-reducing formula does, and a plain cosine wave is one you can read.
- do: 'Replace sin² t: 6 sin² t = 6 · [[1 − cos 2t|2]].'
  because: The square is a sine, so it takes the minus form (Sine Subtracts), and the angle t doubles to 2t.
- do: "6 · [[1 − cos 2t|2]] = 3(1 − cos 2t)."
  because: "6 divided by the bottom 2 is 3."
- do: "3(1 − cos 2t) = 3 − 3 cos 2t."
  because: The 3 multiplies each term inside the brackets.
- do: 'Read the wave: when cos 2t = 1 it is 3 − 3 = 0, and when cos 2t = −1 it is 3 + 3 = 6. Halfway between, the midline (middle height) is 3.'
  because: cos 2t never goes below −1 or above 1, so these are the lowest and highest values.
a: "6 sin² t = 3 − 3 cos 2t\nIts graph is a cosine wave flipped upside down, with midline 3, running from 0 up to 6."
check: 'Second way, plug in t = 30°: 6 sin² 30° = 6 · [[1|4]] = [[3|2]], and 3 − 3 cos 60° = 3 − [[3|2]] = [[3|2]]. Same number. The heights agree too: sin² t runs from 0 to 1, so 6 sin² t runs from 0 to 6.'
visual:
  kind: graph
  params:
    fn: cos
    A: -3
    w: 2
    phi: 0
    B: 3
    marks:
    - midline
    - amplitude
    hlines:
    - 6
  caption: The wave 3 − 3 cos 2t, which equals 6 sin² t, has midline 3 and swings 3 above and below it, from 0 up to 6.
id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/example
```

## The trap

Forgetting to double the angle. The cosine on the right always carries twice the angle of the square on the left: sin² t goes with cos 2t, cos² 3t with cos 6t, sin² 40° with cos 80°. Writing [[1 − cos t|2]] for sin² t gives [[1|2]] at t = 90°, where sin² 90° is 1. Before moving on, point at the angle in the square, double it, and make sure that double is what you wrote.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Start with the dashed wave, cos 2t. It begins at its top, 1, and repeats every 180°, which is π. Flip it upside down and squeeze it to half its height: that gives −[[1|2]] cos 2t, a wave running from −[[1|2]] to [[1|2]]. Lift it by [[1|2]]: now it runs from 0 to 1. The solid wave you get, [[1|2]] − [[1|2]] cos 2t, is 0 at t = 0 and 1 at t = 90°, which is [[π|2]], the same as sin² t, and the algebra under Why it must be true shows the two agree at every t. That is the point of the trade: a squared wave comes with no rules you know, but a flipped, squeezed, lifted cosine wave does.'
  visual:
    kind: graph
    params:
      fn: cos
      A: -0.5
      w: 2
      phi: 0
      B: 0.5
      compare:
        fn: cos
        A: 1
        w: 2
        phi: 0
        B: 0
      marks:
      - midline
    caption: The dashed wave is cos 2t, and flipping it, squeezing it to half height and lifting it by [[1|2]] gives the solid wave, which is sin² t.
- label: Why it must be true
  text: 'Begin with the form cos 2t = 1 − 2 sin² t. The goal is to get sin² t alone on one side, because then the other side hands you its value with no square in sight. Add 2 sin² t to both sides: 2 sin² t + cos 2t = 1. Subtract cos 2t from both sides: 2 sin² t = 1 − cos 2t. Divide both sides by 2: sin² t = [[1 − cos 2t|2]]. For cosine, begin with cos 2t = 2 cos² t − 1, add 1 to both sides and divide by 2: cos² t = [[1 + cos 2t|2]]. Plug in t = 30° to see both hold: (1 − cos 60°) ÷ 2 = [[1|2]] ÷ 2 = [[1|4]], which is sin² 30°, and (1 + cos 60°) ÷ 2 = [[3|2]] ÷ 2 = [[3|4]], which is cos² 30°.'
  visual:
    kind: note
    params:
      lines:
      - 'start: cos 2t = 1 − 2 sin² t'
      - 'add 2 sin² t: 2 sin² t + cos 2t = 1'
      - 'subtract cos 2t: 2 sin² t = 1 − cos 2t'
      - 'divide by 2: sin² t = [[1 − cos 2t|2]]'
      - 'start: cos 2t = 2 cos² t − 1'
      - 'add 1: cos 2t + 1 = 2 cos² t'
      - 'divide by 2: cos² t = [[1 + cos 2t|2]]'
    caption: Each formula is a form of cos 2t with the square moved alone to one side by balance moves, and nothing new.
- label: As a story
  text: 'Two friends share one pizza. Call their shares cos² t and sin² t: together they make the whole pizza, 1, because sin² t + cos² t = 1. The double-angle formula cos 2t = cos² t − sin² t gives the gap between the shares: the cos² t friend has cos 2t more. To split a whole with a set gap, start fair, half each, then slide half of the gap from one plate to the other. One plate gains it and the other loses it, so the difference between them becomes the whole gap. That leaves cos² t = [[1|2]] + [[1|2]] cos 2t and sin² t = [[1|2]] − [[1|2]] cos 2t.'
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 1
      lo_closed: true
      hi_closed: true
      notation: false
      marks:
      - - 0.25
        - sin² 30° = [[1|4]]
      - - 0.5
        - '[[1|2]]'
      - - 0.75
        - cos² 30° = [[3|4]]
    caption: 'At t = 30° the gap is cos 60° = [[1|2]], so the two shares sit [[1|4]] on either side of the fair share [[1|2]]: sin² 30° = [[1|4]] and cos² 30° = [[3|4]].'
- label: With numbers
  text: 'Try t = 60°. Directly: sin 60° = [[√{3}|2]], so sin² 60° = [[3|4]], and cos 60° = [[1|2]], so cos² 60° = [[1|4]]. With the formulas: the doubled angle is 120°, and cos 120° = −[[1|2]]. Then 1 − cos 120° = 1 + [[1|2]] = [[3|2]], and half of that is [[3|4]], matching sin² 60°. And 1 + cos 120° = 1 − [[1|2]] = [[1|2]], and half of that is [[1|4]], matching cos² 60°.'
  visual:
    kind: unit_circle
    params:
      deg: 120
    caption: At 120° the point sits left of the y-axis at x = −[[1|2]], so cos 120° = −[[1|2]].
- label: As a rule of thumb
  text: 'Three moves and a sign. The little 2 on the square leaves, the angle inside doubles, and a 2 goes underneath. Then choose the sign by the name: Sine Subtracts, cosine adds. Lost the sign? Test t = 0: sin² 0 = 0, so the top must be 1 − cos 0 = 0, and cos² 0 = 1, so the top must be 1 + cos 0 = 2, giving [[2|2]] = 1.'
```

## Ways to say and write it

```quarry-forms
words: Sine squared of t equals one minus cosine of two t, all over two. Cosine squared of t equals one plus cosine of two t, all over two.
sentence: The square of the sine of an angle is half of one minus the cosine of twice the angle, and the square of its cosine is half of one plus that same cosine.
math:
- sin² t = [[1 − cos 2t|2]]
- cos² t = [[1 + cos 2t|2]]
- sin² t = [[1|2]] − [[1|2]] cos 2t and cos² t = [[1|2]] + [[1|2]] cos 2t
- (sin t)² = [[1 − cos(2t)|2]], the same formula with every bracket written out
- sin² A = [[1 − cos 2A|2]] and cos² A = [[1 + cos 2A|2]] for any angle A, such as A = 3t or A = 75°
- tan² t = [[1 − cos 2t|1 + cos 2t]] where cos 2t ≠ −1
- 'graph words: y = sin² t is the wave y = −[[1|2]] cos 2t + [[1|2]], with amplitude [[1|2]], midline y = [[1|2]] and period 180°'
analogy: 'Like a tide chart that reads average level, plus or minus today''s swing: sin² t is the level [[1|2]] minus a swing of [[1|2]] cos 2t, and cos² t is the same level plus the same swing.'
visual:
  kind: note
  params:
    lines:
    - sin² t = [[1 − cos 2t|2]]
    - cos² t = [[1 + cos 2t|2]]
    - the 2 on the square leaves
    - the angle inside doubles
    - a 2 goes underneath
    - 'Sine Subtracts: sin² takes the minus'
  caption: Three moves turn a square into a plain cosine, and only the sign tells the two formulas apart.
```

## Strategy

```quarry-strategy
title: Rewriting a power of sine or cosine with no squares
steps:
- 'Say the goal in plain words: write an expression with the same value at every angle, in which no sine or cosine carries a power above 1.'
- 'If you see a fourth power, write it as a square of a square: sin^{4} t = (sin² t)².'
- 'Replace every square with its power-reducing formula, doubling the whole angle inside: sin² A = [[1 − cos 2A|2]] and cos² A = [[1 + cos 2A|2]].'
- 'Multiply out: hand any number in front to every term on top, and expand any bracket that is squared.'
- 'If a new square appeared, most often cos² 2t, replace it the same way with the angle doubled again: cos² 2t = [[1 + cos 4t|2]].'
- Put the pieces over one bottom and combine the like terms.
- 'Check at a special angle such as t = 30°, and at t = 90° for a second check: the start and the finish must give the same number.'
flow:
- ask: Is anything raised to the fourth power, such as sin^{4} t?
  "yes": Write it as (sin² t)², a square of a square, and go on.
  "no": Go on.
- ask: Is there a sin² A or a cos² A for some angle A?
  "yes": 'Replace it, doubling the whole angle: sin² A becomes [[1 − cos 2A|2]], and cos² A becomes [[1 + cos 2A|2]].'
  "no": 'Nothing to reduce: a first power such as sin t or cos 2t stays as it is.'
- ask: Is a whole bracket squared, such as (1 − cos 2t)²?
  "yes": Expand it with (a − b)² = a² − 2ab + b², then ask the question above again.
  "no": Go on.
- ask: Is any square left?
  "yes": Go back to the second question and reduce it.
  "no": Combine over one bottom, then check at t = 30°.
```

## Going further

```quarry-parts
- title: Sine squared
  plain: This formula turns the square of a sine into a plain cosine of the doubled angle. Read it as one half, minus a swing of half of cos 2t. At t = 0, cos 0 = 1, so the swing takes away the whole half, and sin² 0 = 0, as it must be. At t = 90°, cos 180° = −1, so taking away a negative swing adds a half, and sin² 90° = 1.
  facts:
  - 'Formula: sin² t = [[1 − cos 2t|2]], the same as [[1|2]] − [[1|2]] cos 2t'
  - 'Comes from: cos 2t = 1 − 2 sin² t, solved for sin² t'
  - 'Size: always from 0 up to 1, with midline (middle height) [[1|2]]'
  - 'Repeats: every 180°, twice as often as sin t'
  - 'Memory cue: Sine Subtracts'
  visual:
    kind: graph
    params:
      fn: cos
      A: -0.5
      w: 2
      phi: 0
      B: 0.5
      compare:
        fn: sin
        A: 1
        w: 1
        phi: 0
        B: 0
      marks:
      - midline
    caption: The solid wave sin² t = [[1 − cos 2t|2]] stays between 0 and 1 and repeats twice as often as the dashed sin t, because squaring turns every dip below 0 into a bump above it.
  example:
    title: sin² 135° two ways
    q: Use the power-reducing formula to find sin² 135°, then check by squaring sin 135°.
    steps:
    - do: 'Say what is asked: find the number sin² 135°, which is (sin 135°)².'
      because: The formula and plain squaring are two routes to the same number, so doing both tests the formula.
    - do: sin² 135° = [[1 − cos 270°|2]].
      because: A sine squared takes the minus form, and 135° doubles to 270°.
    - do: cos 270° = 0.
      because: At 270° the point on the unit circle is (0, −1), and cosine is its x.
    - do: '[[1 − 0|2]] = [[1|2]].'
      because: Subtracting 0 changes nothing.
    a: sin² 135° = [[1|2]]
    check: 'Directly: 135° lies in Quadrant II, where sine is positive, with reference angle 45°, so sin 135° = [[√{2}|2]], and ([[√{2}|2]])² = [[2|4]] = [[1|2]]. Same number.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/parts/sine-squared/example
  counter:
  - wrong: Reading sin² 135° as the sine of 135², a different angle.
    why: 'The little 2 squares the value of the sine, not the angle: 135² = 18225, an angle that has nothing to do with the question.'
    right: sin² 135° = (sin 135°)² = [[1|2]].
  tips:
  - 'The sine formula never gives a negative number: cos 2t is at most 1, so the top, 1 − cos 2t, is never below 0.'
- title: Cosine squared
  plain: 'This is the partner formula: one half, plus the same swing. At t = 0, cos 0 = 1, so the swing adds a whole half, and cos² 0 = 1. At t = 90°, cos 180° = −1, so the swing takes the half away, and cos² 90° = 0. The swing is the same one as in the sine formula with the opposite sign, so the two formulas always add to 1.'
  facts:
  - 'Formula: cos² t = [[1 + cos 2t|2]], the same as [[1|2]] + [[1|2]] cos 2t'
  - 'Comes from: cos 2t = 2 cos² t − 1, solved for cos² t'
  - 'Size: always from 0 up to 1, with midline [[1|2]]'
  - 'Repeats: every 180°, twice as often as cos t'
  - 'Memory cue: Sine Subtracts, so cosine adds'
  visual:
    kind: graph
    params:
      fn: cos
      A: 0.5
      w: 2
      phi: 0
      B: 0.5
      compare:
        fn: cos
        A: 1
        w: 1
        phi: 0
        B: 0
      marks:
      - midline
    caption: The solid wave cos² t = [[1 + cos 2t|2]] starts at its top, 1, like the dashed cos t, but it never drops below 0 and it repeats twice as often.
  example:
    title: cos² 150° two ways
    q: Use the power-reducing formula to find cos² 150°, then check by squaring cos 150°.
    steps:
    - do: 'Say what is asked: find the number cos² 150°, which is (cos 150°)².'
      because: The formula and plain squaring are two routes to the same number.
    - do: cos² 150° = [[1 + cos 300°|2]].
      because: A cosine squared takes the plus form, and 150° doubles to 300°.
    - do: cos 300° = [[1|2]].
      because: "300° lies in Quadrant IV, where cosine is positive, and its reference angle is 360° − 300° = 60°, with cos 60° = [[1|2]]."
    - do: "1 + [[1|2]] = [[3|2]], and [[3|2]] ÷ 2 = [[3|4]]."
      because: Write 1 as [[2|2]] to add, then dividing by 2 doubles the bottom.
    a: cos² 150° = [[3|4]]
    check: 'Directly: cos 150° = −[[√{3}|2]], and (−[[√{3}|2]])² = [[3|4]], because a negative times a negative is positive and (√{3})² = 3. Same number.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/parts/cosine-squared/example
  counter:
  - wrong: cos² 150° = −[[3|4]], keeping the minus of cos 150°.
    why: 'Squaring multiplies the negative by itself, and a negative times a negative is positive: no square is ever negative.'
    right: cos² 150° = [[3|4]], and the formula [[1 + cos 300°|2]] reaches [[3|4]] with no sign to watch.
  tips:
  - 'Squares erase signs: cos² of an angle in Quadrant II or III is still positive, so a negative answer means a slip.'
- title: Tangent squared
  plain: 'Tangent is sine over cosine, so tangent squared is sine squared over cosine squared. Put the two formulas in and divide: the bottom 2s cancel, which leaves a cosine of the doubled angle on top and on the bottom. To find where it breaks, set the bottom 1 + cos 2t equal to 0: that needs cos 2t = −1, so 2t = 180° and t = 90°, and again every 180° after that. Plug it back in: 1 + cos 180° = 1 − 1 = 0. At t = 90°, tan t has no value anyway, since cos 90° = 0.'
  facts:
  - 'Formula: tan² t = [[1 − cos 2t|1 + cos 2t]]'
  - 'Comes from: tan² t = [[sin² t|cos² t]] with both formulas put in; the bottom 2s cancel'
  - 'Breaks: where cos 2t = −1, such as t = 90°, the same places where tan t is undefined'
  - 'Size: never below 0, with no top limit'
  - 'Memory cue: the sine formula''s top over the cosine formula''s top, as tan is sin over cos'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: √{3}
        adj: "1"
        hyp: "2"
    caption: With θ = 60°, the opposite side is √{3} and the adjacent side is 1, so tan 60° = √{3} and tan² 60° = 3.
  example:
    title: tan² 60° two ways
    q: Use the tangent formula to find tan² 60°, then check by squaring tan 60°.
    steps:
    - do: 'Say what is asked: find the number tan² 60°, which is (tan 60°)².'
      because: The formula and plain squaring should land on one number.
    - do: tan² 60° = [[1 − cos 120°|1 + cos 120°]].
      because: The tangent formula puts the doubled angle, 120°, in both cosines.
    - do: cos 120° = −[[1|2]].
      because: "120° lies in Quadrant II, where cosine is negative, and its reference angle is 60°, with cos 60° = [[1|2]]."
    - do: 'Top: 1 − (−[[1|2]]) = [[3|2]]. Bottom: 1 + (−[[1|2]]) = [[1|2]].'
      because: Subtracting a negative adds; adding a negative subtracts.
    - do: '[[3|2]] ÷ [[1|2]] = 3.'
      because: The two fractions share the bottom 2, so the 2s cancel and 3 ÷ 1 = 3.
    a: tan² 60° = 3
    check: 'Directly: tan 60° = [[sin 60°|cos 60°]] = [[√{3}|2]] ÷ [[1|2]] = √{3}, and (√{3})² = 3. Same number.'
    id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/parts/tangent-squared/example
  counter:
  - wrong: Using the tangent formula at t = 90°.
    why: The bottom becomes 1 + cos 180° = 1 − 1 = 0, and dividing by zero has no answer. tan 90° has no value either, since cos 90° = 0.
    right: Use the tangent formula only where cos 2t ≠ −1, and say tan² 90° is undefined.
  tips:
  - 'To catch the formula written upside down, test t = 30°: the right one gives [[1|2]] ÷ [[3|2]] = [[1|3]], which matches tan² 30° = [[1|3]]; the upside-down one gives 3.'
```

## Common mistakes

```quarry-counter
- wrong: sin² t = [[1 − cos t|2]], keeping the angle t instead of doubling it.
  why: 'Try t = 90°: sin² 90° = 1, but [[1 − cos 90°|2]] = [[1 − 0|2]] = [[1|2]]. Without the doubled angle the two sides drift apart.'
  right: 'sin² t = [[1 − cos 2t|2]]: at t = 90°, [[1 − cos 180°|2]] = [[1 + 1|2]] = 1.'
- wrong: sin² t = 1 − cos 2t, dropping the bottom 2.
  why: At t = 90° this gives 1 − cos 180° = 1 + 1 = 2, but sin² 90° = 1, and no square of a sine is ever more than 1.
  right: 'Keep the 2 underneath: [[1 − cos 180°|2]] = [[2|2]] = 1.'
- wrong: sin² t = [[1 + cos 2t|2]], giving sine the plus sign.
  why: At t = 0 it gives [[1 + 1|2]] = 1, but sin 0 = 0, so sin² 0 = 0.
  right: 'Sine takes the minus: [[1 − cos 0|2]] = [[1 − 1|2]] = 0.'
- wrong: cos² 2t = [[1 + cos 2t|2]], forgetting that the angle inside is already 2t.
  why: 'At t = 45°: cos² 90° = 0, but [[1 + cos 90°|2]] = [[1|2]].'
  right: 'Double the whole angle 2t: cos² 2t = [[1 + cos 4t|2]], and at t = 45° that is [[1 + cos 180°|2]] = [[1 − 1|2]] = 0.'
- wrong: 'Using the formula on a first power: sin t = [[1 − cos 2t|2]].'
  why: The formula is for the square only. At t = 30°, sin 30° = [[1|2]], but [[1 − cos 60°|2]] = [[1|4]], which is sin² 30°.
  right: Only a square gets replaced; a lone sin t stays as it is.
```

## Tips

- Memory cue, Sine Subtracts: sine and subtract both start with S, so the sin² t formula is the one with the minus.
- Lost a sign? Test t = 0. sin² 0 = 0 needs 1 − 1 on top, and cos² 0 = 1 needs 1 + 1 on top.
- Check every rewrite at t = 30°: the start and the finish must give the same number. Try t = 90° too for a second check.
- Size check: sin² t and cos² t always lie from 0 up to 1. If your version can give 2 or −1 at some angle, a half or a sign has gone missing.
- The pair must add to 1: [[1 − cos 2t|2]] + [[1 + cos 2t|2]] = [[2|2]] = 1, which is sin² t + cos² t = 1. If your two formulas do not add to 1, one sign is wrong.
- No need to memorize these cold: rebuild them in ten seconds from cos 2t = 1 − 2 sin² t and cos 2t = 2 cos² t − 1 by moving one piece across and halving. Put them on the cheat sheet.

## Reminders

```quarry-remind
- skill: What sin² t means
  text: 'sin² t is short for (sin t)²: find sin t first, then square it. sin² 30° = ([[1|2]])² = [[1|4]]. It is not sin(t²). Likewise cos² 2t means (cos 2t)².'
- skill: The three forms of cos 2t
  text: 'cos 2t = cos² t − sin² t = 2 cos² t − 1 = 1 − 2 sin² t. At t = 30°: 1 − 2 · [[1|4]] = [[1|2]], which is cos 60°.'
- skill: The Pythagorean identity
  text: 'sin² t + cos² t = 1 at every angle, so sin² t = 1 − cos² t. At 30°: [[1|4]] + [[3|4]] = 1.'
- skill: Getting one piece alone
  text: 'Do the same thing to both sides until the piece stands alone: 1 − 2x = 0.4 becomes 1 = 0.4 + 2x (add 2x), then 0.6 = 2x (subtract 0.4), then x = 0.3 (divide by 2). Plug it back: 1 − 2 · 0.3 = 0.4.'
- skill: Halving a fraction
  text: 'Dividing a fraction by 2 doubles its bottom: [[3|2]] ÷ 2 = [[3|4]], and [[2 − √{3}|2]] ÷ 2 = [[2 − √{3}|4]].'
- skill: Writing 1 as a fraction
  text: 'To combine 1 with a fraction, give 1 the same bottom: 1 − [[√{3}|2]] = [[2|2]] − [[√{3}|2]] = [[2 − √{3}|2]].'
- skill: Squaring a fraction
  text: 'Square the top and the bottom: ([[√{3}|2]])² = [[3|4]], because (√{3})² = 3 and 2² = 4.'
- skill: Cosine on the axes
  text: 'Cosine is the x of the point on the unit circle: cos 90° = 0, cos 180° = −1, cos 270° = 0, cos 360° = 1.'
- skill: Cosine of an angle past 90°
  text: 'The reference angle gives the size and the quadrant gives the sign: 150° is in Quadrant II, where cosine is negative, so cos 150° = −cos 30° = −[[√{3}|2]].'
- skill: A minus in front of brackets
  text: 'The minus reaches every term inside: −(1 − cos 2t) = −1 + cos 2t. With numbers: −(5 − 2) = −3 and −5 + 2 = −3.'
- skill: Squaring a bracket
  text: '(a − b)² = a² − 2ab + b², because (a − b)(a − b) makes a², two copies of −ab, and b². Check: (5 − 2)² = 9 and 25 − 20 + 4 = 9.'
- skill: Dividing fractions with the same bottom
  text: 'The matching bottoms cancel: [[3|2]] ÷ [[1|2]] = 3 ÷ 1 = 3.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: 2 cos² t'
  q: Write 2 cos² t with no square.
  steps:
  - do: 'Say what is asked: find an expression equal to 2 cos² t at every angle, with no sine or cosine squared.'
    because: Trading a square for a plain cosine is the job of a power-reducing formula.
  - do: 'Replace cos² t: 2 cos² t = 2 · [[1 + cos 2t|2]].'
    because: A cosine squared takes the plus form, and the angle t doubles to 2t.
  - do: "2 · [[1 + cos 2t|2]] = 1 + cos 2t."
    because: Multiplying by 2 undoes dividing by 2, so the 2 in front cancels the bottom 2.
  a: "2 cos² t = 1 + cos 2t"
  check: 'Second way, plug in t = 60°: 2 cos² 60° = 2 · ([[1|2]])² = 2 · [[1|4]] = [[1|2]], and 1 + cos 120° = 1 − [[1|2]] = [[1|2]]. Same number.'
  visual:
    kind: special_triangles
    params: {}
    caption: The 30-60-90 triangle gives cos 60° = [[1|2]], the value the check needs.
  id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/ladder/rung-1-almost-trivial-2-cos2-t
- title: 'Rung 2: the angle inside is 4t'
  q: Write sin² 4t with no square.
  steps:
  - do: 'Say what is asked: find an expression equal to sin² 4t at every angle, with no square.'
    because: The square is the only thing to remove.
  - do: 'Read the whole angle inside the square: A = 4t.'
    because: The formula sin² A = [[1 − cos 2A|2]] works for any angle A, however it is written.
  - do: 'Double it: 2A = 2 · 4t = 8t.'
    because: The new cosine always carries twice the angle of the square. Writing cos 4t (no doubling) and writing cos 6t (adding 2) are the two tempting slips.
  - do: sin² 4t = [[1 − cos 8t|2]].
    because: A sine squared takes the minus form.
  a: sin² 4t = [[1 − cos 8t|2]]
  check: 'Second way, plug in t = 15°, so 4t = 60° and 8t = 120°: sin² 60° = ([[√{3}|2]])² = [[3|4]], and 1 − cos 120° = 1 + [[1|2]] = [[3|2]], then [[3|2]] ÷ 2 = [[3|4]]. Same number. The slip [[1 − cos 4t|2]] would give (1 − cos 60°) ÷ 2 = [[1|4]] instead.'
  visual:
    kind: note
    params:
      lines:
      - sin² A = [[1 − cos 2A|2]]
      - here A = 4t
      - so 2A = 8t
      - sin² 4t = [[1 − cos 8t|2]]
    caption: Name the whole angle A first, then double it.
  id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/ladder/rung-2-the-angle-inside-is-4t
- title: 'Rung 3: an exact value, cos² 75°'
  q: Find cos² 75° exactly.
  steps:
  - do: 'Say what is asked: find the exact number cos² 75°, with no decimals.'
    because: "75° is not a special angle, so there is no table value to square, but its double, 150°, has a known cosine."
  - do: cos² 75° = [[1 + cos 150°|2]].
    because: A cosine squared takes the plus form, and 75° doubles to 150°.
  - do: cos 150° = −[[√{3}|2]].
    because: "150° lies in Quadrant II, where cosine is negative, and its reference angle is 180° − 150° = 30°, with cos 30° = [[√{3}|2]]."
  - do: "1 + cos 150° = 1 − [[√{3}|2]] = [[2|2]] − [[√{3}|2]] = [[2 − √{3}|2]]."
    because: Adding a negative is subtracting, and writing 1 as [[2|2]] gives both pieces the same bottom.
  - do: 'Divide by 2: [[2 − √{3}|2]] ÷ 2 = [[2 − √{3}|4]].'
    because: Dividing a fraction by 2 doubles its bottom.
  a: cos² 75° = [[2 − √{3}|4]] (about 0.067, rounded)
  check: 'Second way, the partner formula: sin² 75° = [[1 − cos 150°|2]], and 1 − cos 150° = 1 + [[√{3}|2]] = [[2 + √{3}|2]], so sin² 75° = [[2 + √{3}|4]]. Then [[2 − √{3}|4]] + [[2 + √{3}|4]] = [[4|4]] = 1, as sin² 75° + cos² 75° must be. A calculator agrees: cos 75° ≈ 0.2588 and 0.2588² ≈ 0.0670, while (2 − 1.7321) ÷ 4 ≈ 0.0670 (both rounded).'
  visual:
    kind: unit_circle
    params:
      deg: 150
    caption: At 150° the point sits left of the y-axis at x = −[[√{3}|2]], so cos 150° is negative.
  id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/ladder/rung-3-an-exact-value-cos2-75
- title: 'Rung 4: two squares and a minus sign'
  q: Write 3 cos² t − sin² t with no squares.
  steps:
  - do: 'Say what is asked: find an expression equal to 3 cos² t − sin² t at every angle, with no squares.'
    because: There are two squares, so there will be two replacements.
  - do: "3 cos² t = 3 · [[1 + cos 2t|2]] = [[3 + 3 cos 2t|2]]."
    because: A cosine squared takes the plus form, and the 3 in front multiplies both terms on top.
  - do: sin² t = [[1 − cos 2t|2]].
    because: A sine squared takes the minus form.
  - do: "3 cos² t − sin² t = [[3 + 3 cos 2t|2]] − [[1 − cos 2t|2]] = [[3 + 3 cos 2t − 1 + cos 2t|2]]."
    because: Both fractions have the bottom 2, so subtract the tops. The minus in front reaches both terms of 1 − cos 2t, so − cos 2t turns into + cos 2t. Missing that flip is the gotcha here.
  - do: 'Combine the top: [[2 + 4 cos 2t|2]].'
    because: "3 − 1 = 2, and 3 cos 2t + cos 2t = 4 cos 2t."
  - do: 'Divide each term on top by 2: 1 + 2 cos 2t.'
    because: "2 ÷ 2 = 1 and 4 cos 2t ÷ 2 = 2 cos 2t."
  a: "3 cos² t − sin² t = 1 + 2 cos 2t"
  check: 'Second way, swap sin² t for 1 − cos² t first: 3 cos² t − (1 − cos² t) = 4 cos² t − 1 = 4 · [[1 + cos 2t|2]] − 1 = 2 + 2 cos 2t − 1 = 1 + 2 cos 2t. Same answer. Numbers agree as well: at t = 90°, 3 · 0 − 1 = −1, and 1 + 2 cos 180° = 1 − 2 = −1.'
  visual:
    kind: note
    params:
      lines:
      - "3 cos² t becomes [[3 + 3 cos 2t|2]]"
      - − sin² t becomes − [[1 − cos 2t|2]]
      - 'the minus reaches both: −1 + cos 2t'
      - 'top: 3 + 3 cos 2t − 1 + cos 2t = 2 + 4 cos 2t'
      - 'divide by 2: 1 + 2 cos 2t'
    caption: The minus in front of the second fraction flips both signs inside it, turning − cos 2t into + cos 2t.
  id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/ladder/rung-4-two-squares-and-a-minus-sign
- title: 'Rung 5 (genuinely hard): a fourth power, 8 sin^{4} t'
  q: Write 8 sin^{4} t with no power of sine or cosine above 1.
  steps:
  - do: 'Say what is asked: find an expression equal to 8 sin^{4} t at every angle, in which every sine and cosine appears to the first power only.'
    because: A fourth power is a square of a square, so the formula will be needed more than once.
  - do: Write sin^{4} t = (sin² t)².
    because: sin² t times sin² t is four copies of sin t multiplied together.
  - do: 'Replace the inner square: (sin² t)² = ([[1 − cos 2t|2]])² = [[(1 − cos 2t)²|4]].'
    because: 'A sine squared takes the minus form, and squaring a fraction squares the top and the bottom: 2² = 4.'
  - do: 'Expand the top: (1 − cos 2t)² = 1 − 2 cos 2t + cos² 2t.'
    because: (a − b)² = a² − 2ab + b² with a = 1 and b = cos 2t; the box picture shows the four products.
  - do: So sin^{4} t = [[1|4]] − [[1|2]] cos 2t + [[1|4]] cos² 2t.
    because: Each term on top is divided by 4, and [[2|4]] = [[1|2]].
  - do: 'A new square appeared, so replace it: cos² 2t = [[1 + cos 4t|2]].'
    because: It is a cosine squared whose angle is 2t, and doubling 2t gives 4t.
  - do: '[[1|4]] cos² 2t = [[1|4]] · [[1 + cos 4t|2]] = [[1 + cos 4t|8]] = [[1|8]] + [[1|8]] cos 4t.'
    because: Multiplying fractions multiplies the tops and the bottoms, and 4 · 2 = 8.
  - do: 'Collect: sin^{4} t = [[1|4]] + [[1|8]] − [[1|2]] cos 2t + [[1|8]] cos 4t = [[3|8]] − [[1|2]] cos 2t + [[1|8]] cos 4t.'
    because: '[[1|4]] = [[2|8]], and [[2|8]] + [[1|8]] = [[3|8]].'
  - do: 'Multiply by 8: 8 sin^{4} t = 3 − 4 cos 2t + cos 4t.'
    because: "8 · [[3|8]] = 3, 8 · [[1|2]] = 4 and 8 · [[1|8]] = 1."
  a: "8 sin^{4} t = 3 − 4 cos 2t + cos 4t"
  check: 'Second way, plug in t = 30°: 8 sin^{4} 30° = 8 · ([[1|2]])^{4} = 8 · [[1|16]] = [[1|2]], and 3 − 4 cos 60° + cos 120° = 3 − 2 − [[1|2]] = [[1|2]]. At t = 90° too: 8 · 1^{4} = 8, and 3 − 4 cos 180° + cos 360° = 3 + 4 + 1 = 8. Both agree.'
  visual:
    kind: area
    params:
      rows:
      - "1"
      - − cos 2t
      cols:
      - "1"
      - − cos 2t
      cells:
      - - "1"
        - − cos 2t
      - - − cos 2t
        - cos² 2t
    caption: 'Each box is its row times its column: 1, two boxes of − cos 2t, and (− cos 2t)(− cos 2t) = cos² 2t, which add to 1 − 2 cos 2t + cos² 2t.'
  id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/ladder/rung-5-genuinely-hard-a-fourth-power-8-sin-4-t
```

## Flash cards

```quarry-flash
- id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/flash/which-power-reducing-formula-takes-the-minus
  q: Which power-reducing formula takes the minus sign, and which takes the plus?
  a: |-
    A sine squared takes the minus: sin² t = [[1 − cos 2t|2]].
    A cosine squared takes the plus: cos² t = [[1 + cos 2t|2]].
    Memory cue: on a seesaw with its pivot at height one half, cos² t sits half of cos 2t above the pivot and sin² t sits the same amount below.
- id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/flash/rewrite-sin2-4t-with-no-square
  q: Rewrite sin² 4t with no square.
  a: |-
    [[1 − cos 8t|2]]
    A sine squared takes the minus, and the whole angle 4t doubles to 8t.
    Writing cos 4t forgets to double.
- id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/flash/rewrite-10-cos2-t-with-no
  q: Rewrite 10 cos² t with no square.
  a: "5 + 5 cos 2t\n10 · [[1 + cos 2t|2]] = 5(1 + cos 2t), because 10 ÷ 2 = 5.\nCheck at t = 90°: 10 cos² 90° = 0, and 5 + 5 cos 180° = 5 − 5 = 0."
- id: trigonometry/double-angle-and-half-angle-formulas/the-power-reducing-formulas/flash/which-formula-can-you-solve-to
  q: Which formula can you solve to rebuild cos² t = [[1 + cos 2t|2]] when you forget it?
  a: |-
    The double-angle formula cos 2t = 2 cos² t − 1.
    Add 1 to both sides to get 1 + cos 2t = 2 cos² t, then divide both sides by 2.
```
