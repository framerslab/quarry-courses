---
id: "46d1cdd3-7d24-595a-8918-966409b4197e"
slug: vertical-asymptotes-and-holes
title: Vertical asymptotes and holes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Vertical asymptotes and holes

## In plain words

Picture a long sidewalk. In the last lesson you found the inputs where the bottom of a rational function is zero: places where the sidewalk has no pavement. This lesson sorts those places into two kinds. One kind is a wall. Near it the graph shoots straight up or straight down, hugging an invisible vertical line it never touches. That line is called a vertical asymptote. The other kind is a missing paving stone: one single point is gone, and the path carries on at the same height on the other side. That is called a hole. To tell which one you have, factor the top and the bottom. A factor (x − a) that cancels away, with no copy of it left in the bottom, leaves a hole at x = a. A factor (x − a) that stays in the bottom builds a wall at x = a.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: 1
  h: 2
  k: 0
  xr:
  - -2
  - 6
  yr:
  - -4
  - 4
  marks:
  - asymptotes
  holes:
  - - 4
    - 0.5
    - hole (4, 1/2)
caption: The graph of f(x) = [[x − 4|x² − 6x + 8]] has a wall at x = 2, where the curve runs off the page, and an open circle at (4, [[1|2]]), the one missing point, where the curve carries on at the same height.
```

![The graph of y = 1/(x − 2) for x from −2 to 6, with the asymptotes marked.](./assets/diagrams/vertical-asymptotes-and-holes-picture-1.svg)

## Why it works

Near a zero of the bottom that survives canceling, the top is close to some number that is not zero, while the bottom is close to zero. A fixed number divided by a tiny number is huge: 2 ÷ 0.1 = 20, 2 ÷ 0.01 = 200. So the outputs grow without limit. A factor that cancels with no copy of it left in the bottom acts differently. The fraction [[x − 3|x − 3]] equals exactly 1 for every x except 3, so removing it changes nothing anywhere else. Only at x = 3 does the original formula read 0 ÷ 0, which has no value. One point is missing.

## The rule

Factor the top and the bottom and cancel every common factor. If x = a still makes the bottom zero after canceling, the line x = a is a **vertical asymptote**. If x = a makes the original bottom zero but no longer makes the simplified bottom zero, the graph has a **hole** (a **removable discontinuity**) at x = a, and the height of the hole is the value of the simplified formula at a.

## How to do it

1. Factor the top and the bottom completely.
2. Set the original bottom equal to 0 and solve. These are the inputs the function cannot take. Every break in the graph sits at one of them.
3. Cancel every factor that appears in both the top and the bottom. Write the simplified formula, and keep a note of every input you excluded in step 2.
4. Test each excluded input in the simplified bottom. If the bottom is still zero there, the line x = a is a vertical asymptote.
5. If the simplified bottom is no longer zero there, the graph has a hole at x = a. Plug a into the simplified formula to get the height b, and write the hole as the point (a, b).
6. Count. The vertical asymptotes and the holes together must account for every excluded input from step 2.

## Table

```quarry-table
head:
- Question
- Vertical asymptote (wall)
- Hole (missing point)
rows:
- - What happened to the factor (x − a)?
  - At least one copy stays in the bottom after canceling
  - It cancels completely out of the bottom
- - What do outputs do near a?
  - They grow without limit, toward ∞ or toward −∞
  - They settle toward one number from both sides
- - What does the graph look like?
  - The curve climbs or dives beside a dashed vertical line
  - An unbroken curve with one open circle
- - How do you write it?
  - 'As a line: x = a'
  - 'As a point: (a, b)'
- - Formal name
  - vertical asymptote
  - removable discontinuity
```

## Worked example

```quarry-example
title: One wall and one hole in the same function
q: 'Find every vertical asymptote and every hole of f(x) = [[2x − 6|x² − 4x + 3]]. In plain words: find each input where the graph breaks, and say whether the break is a wall or a single missing point.'
steps:
- do: 'Factor the top: 2x − 6 = 2(x − 3).'
  because: Both terms share a 2. Pulling it out shows the factor (x − 3).
- do: 'Factor the bottom: x² − 4x + 3 = (x − 1)(x − 3).'
  because: You need two numbers that multiply to 3 and add to −4. Those are −1 and −3.
- do: 'Set the original bottom equal to 0: (x − 1)(x − 3) = 0, so x = 1 or x = 3.'
  because: 'This finds the inputs that make the bottom zero, the only places the graph can break. Plug back in: 1² − 4(1) + 3 = 0 and 3² − 4(3) + 3 = 9 − 12 + 3 = 0.'
- do: 'Cancel the common factor (x − 3): f(x) = [[2(x − 3)|(x − 1)(x − 3)]] = [[2|x − 1]], for x ≠ 3.'
  because: '[[x − 3|x − 3]] is 1 for every x except 3. The note x ≠ 3 keeps the record that 3 is still not allowed.'
- do: 'Test x = 1 in the simplified bottom: 1 − 1 = 0. Still zero, so x = 1 is a vertical asymptote.'
  because: The factor (x − 1) did not cancel. Near 1 the top is 2 and the bottom is tiny, so the outputs are huge.
- do: 'Test x = 3 in the simplified bottom: 3 − 1 = 2. Not zero, so there is a hole at x = 3.'
  because: The factor that made the bottom zero at 3 canceled away, so the simplified formula has an ordinary value there.
- do: 'Find the height of the hole: [[2|3 − 1]] = [[2|2]] = 1. The hole is at (3, 1).'
  because: The graph follows the simplified formula everywhere else, so the missing point sits where that formula would have put it.
- do: 'Describe the wall in arrow notation: as x → 1^{+}, f(x) → ∞, and as x → 1^{−}, f(x) → −∞.'
  because: A little right of 1 the bottom x − 1 is a small positive number, and 2 over a small positive number is large and positive. A little left of 1 the bottom is a small negative number, so the output is large and negative.
a: |-
  Vertical asymptote: x = 1
  Hole: (3, 1)
check: 'Use the original formula on a calculator. Near 1: f(1.01) = [[2(1.01) − 6|1.01² − 4(1.01) + 3]] = [[−3.98|−0.0199]] = 200 and f(0.99) = [[−4.02|0.0201]] = −200. Huge outputs with opposite signs: a wall, with the signs the arrows predicted. Near 3: f(2.9) = [[−0.2|−0.19]] ≈ 1.053 and f(3.1) = [[0.2|0.21]] ≈ 0.952. Both sit close to 1: a hole at height 1. Two excluded inputs, one wall and one hole, so every one is accounted for.'
visual:
  kind: graph
  params:
    fn: recip
    a: 2
    h: 1
    k: 0
    xr:
    - -3
    - 5
    yr:
    - -6
    - 6
    marks:
    - asymptotes
    holes:
    - - 3
      - 1
      - hole (3, 1)
  caption: 'The curve is y = [[2|x − 1]]: the dashed vertical line x = 1 is the wall, and the open circle at (3, 1) is the one point missing from the graph of f.'
id: college-algebra/rational-functions/vertical-asymptotes-and-holes/example
```

## The trap

The most common mistake is to stop at the domain: you find the zeros of the bottom and call every one of them a vertical asymptote. Some of them may be holes. Always factor and cancel first, then sort each excluded input by whether it still makes the simplified bottom zero. Still zero means a wall. No longer zero means a hole, with its height taken from the simplified formula.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Look at the graph of f(x) = [[x − 4|x² − 6x + 8]]. The bottom factors as (x − 2)(x − 4), so it is zero at 2 and at 4. At x = 2 the curve runs up on one side and down on the other beside a dashed vertical line: a wall. At x = 4 the curve passes straight through with one dot removed at height [[1|2]]: a hole. Two zeros of the bottom, two different pictures.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 1
      h: 2
      k: 0
      xr:
      - -2
      - 6
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      holes:
      - - 4
        - 0.5
        - hole (4, 1/2)
    caption: 'The wall stands at x = 2, where the curve runs off the page. The open circle at (4, [[1|2]]) marks the missing point: the curve goes on at the same height on both sides of it.'
- label: As a story
  text: You are walking a sidewalk, and the map says the pavement is missing at two addresses. At the first address a cliff face blocks the way. The path bends up the cliff and you cannot follow it across. At the second address one paving stone is gone. You step over the gap and keep walking at the same level. A vertical asymptote is the cliff. A hole is the missing stone.
- label: With small numbers, at the wall
  text: 'Take [[1|x − 2]] and feed it inputs closer and closer to 2. In the table, read the outputs from the outside columns toward the middle: 10, 100, 1000 on the right side and −10, −100, −1000 on the left side. Each step ten times closer to 2 makes the output ten times farther from 0. The outputs never settle on a number. That is what a vertical asymptote looks like in numbers.'
  visual:
    kind: fntable
    params:
      in: x
      out: "1/(x − 2)"
      x:
      - 1.9
      - 1.99
      - 1.999
      - 2.001
      - 2.01
      - 2.1
      "y":
      - -10
      - -100
      - -1000
      - 1000
      - 100
      - 10
    caption: 'Read from the outside columns toward the middle: the closer x gets to 2, the farther the output is from 0, negative on the left and positive on the right.'
- label: With small numbers, at the hole
  text: 'Now take f(x) = [[x − 4|x² − 6x + 8]] and feed it inputs near 4. In the table, the outputs on both sides settle toward 0.5. The column under 4 has no output at all, because the formula reads 0 ÷ 0 there. Outputs that settle toward one number, with one input left out: that is what a hole looks like in numbers.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - "3.9"
      - "3.99"
      - "4"
      - "4.01"
      - "4.1"
      "y":
      - "0.526"
      - "0.503"
      - none
      - "0.498"
      - "0.476"
    caption: The outputs, rounded to three decimal places, close in on 0.5 from both sides, and the column under 4 is empty.
- label: As a rule of thumb
  text: 'Cancels out: hole. Stays down: wall. If the factor that makes the bottom zero cancels completely out of the bottom, you get a hole. If any copy of it stays down in the bottom, you get a vertical asymptote.'
```

## Ways to say and write it

```quarry-forms
words: 'Say it: the line x equals 1 is a vertical asymptote. Say it: there is a hole at the point 3 comma 1. For the wall you can also say: as x approaches 1 from the right, f of x goes to infinity.'
sentence: Near a vertical asymptote the outputs grow without limit, positive or negative, and the graph never touches the line. At a hole the graph is missing exactly one point and is unbroken on both sides of it.
math:
- 'vertical asymptote: x = 1'
- as x → 1^{+}, f(x) → ∞
- as x → 1^{−}, f(x) → −∞
- hole at (3, 1)
- f(x) = [[2|x − 1]], x ≠ 3
analogy: A vertical asymptote is a cliff face the path climbs beside and never crosses. A hole is one missing paving stone in a sidewalk that otherwise carries on at the same level.
visual:
  kind: graph
  params:
    fn: recip
    a: 2
    h: 1
    k: 0
    xr:
    - -3
    - 5
    yr:
    - -6
    - 6
    marks:
    - asymptotes
    holes:
    - - 3
      - 1
      - hole (3, 1)
  caption: 'This is f(x) = [[2x − 6|x² − 4x + 3]]: the dashed vertical line x = 1 is the wall, and the open circle at (3, 1) is the one point missing from the curve.'
```

## Strategy

```quarry-strategy
title: Sorting each zero of the bottom into a wall or a hole
steps:
- Factor the top and the bottom completely.
- Set the original bottom equal to 0 and list every solution. These inputs are out of the domain.
- Cancel the factors shared by the top and the bottom, and write the simplified formula with a note of the excluded inputs.
- 'For each excluded input a, check the simplified bottom. Still zero: vertical asymptote x = a.'
- 'Not zero any more: hole at x = a. Plug a into the simplified formula for the height.'
- 'Count: walls plus holes must equal the number of excluded inputs.'
flow:
- ask: Does x = a make the original bottom zero?
  "yes": Then a is not in the domain and the graph breaks there. Go on.
  "no": Nothing breaks at a. The graph passes through as usual.
- ask: Does x = a also make the top zero?
  "yes": You have 0 ÷ 0. Factor the top and the bottom, cancel the common factor, and go on.
  "no": 'The factor that makes the bottom 0 here cannot cancel. Vertical asymptote: the line x = a.'
- ask: After canceling, does x = a still make the bottom zero?
  "yes": 'Vertical asymptote: the line x = a.'
  "no": Hole at x = a. Plug a into the simplified formula to get its height.
```

## Going further

```quarry-parts
- title: 'The vertical asymptote: a wall'
  plain: A vertical asymptote is an invisible up-and-down line that the graph runs beside and never touches. Think of a cliff face next to a trail. As you walk toward the cliff, the trail turns steeper and steeper until it is climbing almost straight up, or dropping almost straight down. The graph cannot touch the line, because the function has no output at that input.
  facts:
  - 'Where: at x = a when the factor (x − a) is still in the bottom after canceling.'
  - 'Written as: the equation x = a. It is a line, so it gets an equation, not a point.'
  - 'Outputs near a: grow without limit, toward ∞ or toward −∞.'
  - The two sides may go opposite ways, as in [[1|x − 2]], or the same way, as in [[1|(x − 2)²]].
  - 'Arrow notation: as x → a^{+} or x → a^{−}, f(x) → ∞ or f(x) → −∞.'
  - The graph never touches it, because a is not in the domain.
  - A rational function may have none, one or several.
  visual:
    kind: graph
    params:
      fn: recip
      a: 1
      h: 2
      k: 0
      xr:
      - -3
      - 7
      yr:
      - -5
      - 5
      marks:
      - asymptotes
    caption: The graph of [[1|x − 2]] climbs on the right of the dashed vertical line x = 2 and dives on the left of it, and never touches it.
  example:
    title: A wall with nothing to cancel
    q: 'Find the vertical asymptote of g(x) = [[x + 1|x − 4]] and describe each side of it in arrow notation. In plain words: find the input where the outputs run away without limit, then say which way they run on each side.'
    steps:
    - do: 'Set the bottom equal to 0: x − 4 = 0, so x = 4.'
      because: 'This finds the one input that makes the bottom zero, the only place the graph can break. Plug back in: 4 − 4 = 0.'
    - do: 'Evaluate the top at x = 4: 4 + 1 = 5.'
      because: The top is not zero at 4, so (x − 4) is not a factor of the top and nothing cancels.
    - do: 'State the vertical asymptote: x = 4.'
      because: The factor (x − 4) stays in the bottom. Near 4 the top is about 5 and the bottom is tiny, so the outputs are huge.
    - do: 'Right side: try x = 4.01. g(4.01) = [[5.01|0.01]] = 501. So as x → 4^{+}, g(x) → ∞.'
      because: A little right of 4 the bottom is a small positive number, and a positive top over a small positive bottom is large and positive.
    - do: 'Left side: try x = 3.99. g(3.99) = [[4.99|−0.01]] = −499. So as x → 4^{−}, g(x) → −∞.'
      because: A little left of 4 the bottom is a small negative number, and a positive divided by a negative is negative.
    a: |-
      Vertical asymptote: x = 4
      As x → 4^{+}, g(x) → ∞
      As x → 4^{−}, g(x) → −∞
    check: 'Look at the table. Reading toward the middle from the right, the outputs are 51, 501, 5001: growing and positive. Reading toward the middle from the left, they are −49, −499, −4999: growing and negative. Nothing settles, so x = 4 is a wall, and the signs match the arrows.'
    visual:
      kind: fntable
      params:
        in: x
        out: g(x)
        x:
        - 3.9
        - 3.99
        - 3.999
        - 4.001
        - 4.01
        - 4.1
        "y":
        - -49
        - -499
        - -4999
        - 5001
        - 501
        - 51
      caption: 'On both sides of 4 the outputs grow about ten times larger with each step closer: negative on the left, positive on the right.'
    id: college-algebra/rational-functions/vertical-asymptotes-and-holes/parts/the-vertical-asymptote-a-wall/example
  counter:
  - wrong: The asymptote of g(x) = [[x + 1|x − 4]] is at x = −1, because that is where the top is zero.
    why: 'A zero of the top gives the output 0, which is an ordinary value: g(−1) = [[0|−5]] = 0. Walls come from zeros of the bottom, not zeros of the top.'
    right: The bottom is zero at x = 4 and nothing cancels, so the vertical asymptote is x = 4.
  tips:
  - Draw a vertical asymptote as a dashed line, so nobody mistakes it for part of the graph.
  - To find which way each side goes, plug in one input to the right of a and one to the left, each closer to a than any other zero of the top or bottom, and read the sign of each output.
- title: 'The hole: one missing point'
  plain: 'A hole is a single point removed from an otherwise unbroken graph. Think of one paving stone lifted out of a sidewalk: the path on both sides is at the same level, and only that one spot is gone. Its formal name is removable discontinuity. A discontinuity is a break in a graph. This one is called removable because filling in that one point would repair the break completely.'
  facts:
  - 'Where: at x = a when the factor (x − a) cancels completely out of the bottom.'
  - 'Written as: the point (a, b), where b is the value of the simplified formula at a.'
  - 'Outputs near a: settle toward the single number b from both sides.'
  - 'At a itself: no output. The original formula reads 0 ÷ 0.'
  - 'On paper: a small open circle on the curve.'
  - 'Formal name: removable discontinuity.'
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: -3
      xr:
      - -8
      - 4
      yr:
      - -10
      - 2
      holes:
      - - -3
        - -6
        - hole (−3, −6)
    caption: The graph of [[x² − 9|x + 3]] is the line y = x − 3 with the single point (−3, −6) removed, shown by the open circle there.
  example:
    title: A line with one point missing
    q: 'Find the hole of h(x) = [[x² − 9|x + 3]] and say what the rest of the graph looks like. In plain words: find the one input where the formula reads 0 ÷ 0, and the height the graph would have had there.'
    steps:
    - do: 'Set the bottom equal to 0: x + 3 = 0, so x = −3.'
      because: 'This finds the one input the function cannot take. Plug back in: −3 + 3 = 0.'
    - do: 'Evaluate the top at x = −3: (−3)² − 9 = 9 − 9 = 0.'
      because: The top and the bottom are both zero, so the formula reads 0 ÷ 0. That signals a shared factor.
    - do: 'Factor the top: x² − 9 = (x − 3)(x + 3).'
      because: It is a difference of squares, x² − 3².
    - do: 'Cancel (x + 3): h(x) = [[(x − 3)(x + 3)|x + 3]] = x − 3, for x ≠ −3.'
      because: '[[x + 3|x + 3]] is 1 for every x except −3. The note x ≠ −3 records that −3 is still not allowed.'
    - do: Look at the simplified formula x − 3. Its bottom is 1, which is never zero. So x = −3 is a hole, not a wall.
      because: The factor that made the bottom zero left the bottom completely.
    - do: 'Find the height: −3 − 3 = −6. The hole is at (−3, −6).'
      because: The graph follows y = x − 3 everywhere else, so the missing point is where that line would be at x = −3.
    a: |-
      Hole: (−3, −6)
      The graph is the line y = x − 3 with that one point removed
      Vertical asymptotes: none
    check: Use the original formula on both sides of −3. h(−2.9) = [[8.41 − 9|0.1]] = [[−0.59|0.1]] = −5.9 and h(−3.1) = [[9.61 − 9|−0.1]] = [[0.61|−0.1]] = −6.1. The outputs close in on −6 from both sides and do not blow up. The table shows the same thing even closer in.
    visual:
      kind: fntable
      params:
        in: x
        out: h(x)
        x:
        - −3.1
        - −3.01
        - −3
        - −2.99
        - −2.9
        "y":
        - −6.1
        - −6.01
        - none
        - −5.99
        - −5.9
      caption: The outputs close in on −6 from both sides, and the column under −3 is empty.
    id: college-algebra/rational-functions/vertical-asymptotes-and-holes/parts/the-hole-one-missing-point/example
  counter:
  - wrong: h(−3) = −6, because the simplified formula x − 3 gives −6.
    why: 'The function h has no value at −3: the original formula reads 0 ÷ 0 there. The number −6 is the height where the point would have been.'
    right: h(−3) is undefined. The hole is at the point (−3, −6).
  tips:
  - The height of a hole always comes from the simplified formula. The original formula can only give you 0 ÷ 0.
  - Draw a hole as a small open circle sitting on the curve.
```

## Common mistakes

```quarry-counter
- wrong: The bottom of f(x) = [[x − 4|(x − 2)(x − 4)]] is zero at 2 and at 4, so there are vertical asymptotes at x = 2 and x = 4.
  why: 'The factor (x − 4) is also in the top and cancels. Near 4 the outputs do not blow up: f(3.9) ≈ 0.526 and f(4.1) ≈ 0.476, both close to [[1|2]].'
  right: There is a vertical asymptote at x = 2 only. At x = 4 there is a hole, at the point (4, [[1|2]]).
- wrong: '[[x² − 4|x − 2]] simplifies to x + 2, so the graph is the full line y = x + 2 and nothing happens at x = 2.'
  why: The original formula reads 0 ÷ 0 at x = 2, so 2 is not an input. Canceling changes the look of the formula, not the list of allowed inputs.
  right: f(x) = x + 2 for x ≠ 2. The graph is the line y = x + 2 with a hole at (2, 4).
- wrong: In f(x) = [[x − 3|(x − 3)²]] the factor (x − 3) cancels, so x = 3 is a hole.
  why: 'The bottom holds two copies of (x − 3) and the top holds one. After canceling, one copy is still in the bottom: f(x) = [[1|x − 3]]. At x = 3 the simplified bottom is still zero.'
  right: x = 3 is a vertical asymptote. A hole needs the factor to leave the bottom completely.
- wrong: 'To find the height of the hole of f(x) = [[2x − 6|x² − 4x + 3]] at x = 3, plug 3 into the original formula: [[0|0]], so the hole is at height 0.'
  why: "0 ÷ 0 is not 0. It has no value, which is the reason the point is missing in the first place."
  right: 'Plug 3 into the simplified formula [[2|x − 1]]: [[2|2]] = 1. The hole is at (3, 1).'
- wrong: The vertical asymptote of [[2|x − 1]] is y = 1.
  why: A vertical line is made of all the points that share one x value, so its equation starts with x. The equation y = 1 describes a flat line.
  right: The vertical asymptote is the line x = 1.
- wrong: In [[x + 2|x + 5]] the x on top cancels the x on the bottom, leaving [[2|5]], so the function has a hole.
  why: Only factors cancel, meaning pieces that are multiplied. Here x is added to 2 and added to 5, so nothing cancels.
  right: The bottom is zero at x = −5 and the top is −3 there, so x = −5 is a vertical asymptote and there is no hole.
```

## Tips

- Memory device for a factor (x − a): cancels out of the bottom completely, hole. Any copy stays down, wall.
- Fast pre-test: plug the excluded input into the top. If the top is not zero there, the bottom's factor for that input cannot cancel and you have a vertical asymptote for certain. If the top is zero too, you have 0 ÷ 0, so factor and cancel before you decide.
- Check the factoring with numbers. Put inputs closer and closer to a into the original formula, on each side. Outputs that keep growing in size point to a wall. Outputs that settle near one number point to a hole at that height. The factoring decides; the numbers confirm it.
- Write a vertical asymptote as an equation, x = a, because it is a line. Write a hole as a point, (a, b), because it is one missing dot.
- Count at the end. Every excluded input is either a wall or a hole. If you excluded three inputs, your walls and holes must add up to three.
- A graphing calculator often draws straight through a hole, because one missing dot is thinner than a pixel. Trust the algebra over the screen.
- On paper, draw a vertical asymptote as a dashed line and a hole as a small open circle.

## Reminders

```quarry-remind
- skill: Factoring a trinomial
  text: 'For x² + bx + c, find two numbers that multiply to c and add to b: x² − 4x + 3 = (x − 1)(x − 3), since (−1)(−3) = 3 and −1 + (−3) = −4.'
- skill: Difference of squares
  text: a² − b² = (a − b)(a + b), so x² − 9 = (x − 3)(x + 3).
- skill: A product equal to zero
  text: 'A product is zero only when one of its factors is zero: (x − 1)(x − 3) = 0 gives x = 1 or x = 3.'
- skill: Canceling
  text: 'Only factors cancel, meaning pieces joined by multiplication: [[2(x − 3)|(x − 1)(x − 3)]] = [[2|x − 1]]. Pieces joined by + or − do not cancel.'
- skill: The domain comes from the original bottom
  text: 'Find the excluded inputs before you cancel: [[x − 3|(x − 1)(x − 3)]] excludes both 1 and 3, even though it simplifies to [[1|x − 1]].'
- skill: Dividing by a small number
  text: 'With a positive top, the smaller a positive bottom, the bigger the result: 2 ÷ 0.1 = 20 and 2 ÷ 0.01 = 200.'
- skill: Signs when dividing
  text: 'A positive divided by a negative is negative: 2 ÷ (−0.01) = −200.'
- skill: Dividing by zero
  text: No number divided by 0 has a value, and 0 ÷ 0 has no value either.
- skill: Arrow notation
  text: x → 1^{+} means x moves toward 1 through numbers a little bigger, such as 1.1 and 1.01. x → 1^{−} means through numbers a little smaller, such as 0.9 and 0.99.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: nothing to cancel'
  q: 'Find the vertical asymptotes and holes of f(x) = [[3|x − 5]]. In plain words: where does the bottom hit zero, and is that spot a wall or a missing point?'
  steps:
  - do: 'Set the bottom equal to 0: x − 5 = 0, so x = 5.'
    because: 'This finds the only input that can break the graph. Plug back in: 5 − 5 = 0.'
  - do: Look for a common factor. The top is the number 3, which has no factor (x − 5).
    because: Nothing can cancel, so the factor (x − 5) stays in the bottom.
  - do: 'Conclude: x = 5 is a vertical asymptote, and there are no holes.'
    because: A zero of the bottom that survives canceling is a wall.
  a: |-
    Vertical asymptote: x = 5
    Holes: none
  check: 'f(5.1) = [[3|0.1]] = 30 and f(5.01) = [[3|0.01]] = 300. On the other side, f(4.9) = [[3|−0.1]] = −30. The outputs get huge as x closes in on 5: a wall.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 3
      h: 5
      k: 0
      xr:
      - 0
      - 10
      yr:
      - -10
      - 10
      marks:
      - asymptotes
    caption: The curve climbs on the right of the dashed vertical line x = 5 and dives on the left of it.
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes/ladder/rung-1-nothing-to-cancel
- title: 'Rung 2: only a hole'
  q: 'Find the vertical asymptotes and holes of f(x) = [[x² + 2x|x]]. In plain words: find where the bottom is zero, then decide whether the graph blows up there or only loses one point.'
  steps:
  - do: 'Set the bottom equal to 0: x = 0.'
    because: The bottom is x itself, so it is zero exactly when x is 0. That is the only excluded input.
  - do: 'Factor the top: x² + 2x = x(x + 2).'
    because: 'Both terms contain an x, so x comes out front. Multiply back to confirm: x · x + x · 2 = x² + 2x.'
  - do: 'Cancel the common factor x: f(x) = [[x(x + 2)|x]] = x + 2, for x ≠ 0.'
    because: '[[x|x]] is 1 for every x except 0.'
  - do: Look at the simplified formula x + 2. Its bottom is 1, not zero, so x = 0 is a hole.
    because: The factor that made the bottom zero left the bottom completely.
  - do: 'Find the height: 0 + 2 = 2. The hole is at (0, 2).'
    because: The hole sits where the simplified formula would have put the point.
  a: |-
    Vertical asymptotes: none
    Hole: (0, 2)
  check: 'From the original formula, f(0.1) = [[0.01 + 0.2|0.1]] = [[0.21|0.1]] = 2.1 and f(−0.1) = [[0.01 − 0.2|−0.1]] = [[−0.19|−0.1]] = 1.9. Both sides close in on 2 and nothing blows up: a hole at height 2.'
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 2
      xr:
      - -5
      - 5
      yr:
      - -3
      - 7
      holes:
      - - 0
        - 2
        - hole (0, 2)
    caption: The graph is the line y = x + 2 with the single point (0, 2) removed, shown by the open circle there.
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes/ladder/rung-2-only-a-hole
- title: 'Rung 3: one wall and one hole'
  q: 'Find the vertical asymptotes and holes of f(x) = [[x + 3|x² + x − 6]]. In plain words: find the two inputs that make the bottom zero and sort each one into wall or hole.'
  steps:
  - do: 'Factor the bottom: x² + x − 6 = (x + 3)(x − 2).'
    because: You need two numbers that multiply to −6 and add to 1. Those are 3 and −2.
  - do: 'Set the bottom equal to 0: (x + 3)(x − 2) = 0, so x = −3 or x = 2.'
    because: 'This finds the excluded inputs. Plug back in: (−3)² + (−3) − 6 = 9 − 3 − 6 = 0 and 2² + 2 − 6 = 0.'
  - do: 'Cancel (x + 3): f(x) = [[x + 3|(x + 3)(x − 2)]] = [[1|x − 2]], for x ≠ −3.'
    because: When the whole top cancels, a 1 is left on top, not a 0, because [[x + 3|x + 3]] is 1.
  - do: 'Test x = 2 in the simplified bottom: 2 − 2 = 0. Still zero, so x = 2 is a vertical asymptote.'
    because: The factor (x − 2) stayed in the bottom.
  - do: 'Test x = −3 in the simplified bottom: −3 − 2 = −5. Not zero, so there is a hole at x = −3.'
    because: The factor (x + 3) canceled completely.
  - do: 'Find the height: [[1|−3 − 2]] = [[1|−5]] = −[[1|5]]. The hole is at (−3, −[[1|5]]).'
    because: Plug the excluded input into the simplified formula, never into the original.
  a: |-
    Vertical asymptote: x = 2
    Hole: (−3, −[[1|5]])
  check: 'Original formula near −3: f(−2.9) = [[0.1|8.41 − 2.9 − 6]] = [[0.1|−0.49]] ≈ −0.204, close to −[[1|5]] = −0.2. Near 2: f(2.1) = [[5.1|4.41 + 2.1 − 6]] = [[5.1|0.51]] = 10 and f(2.01) = [[5.01|0.0501]] = 100. The outputs settle near −3 and blow up near 2.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 1
      h: 2
      k: 0
      xr:
      - -5
      - 6
      yr:
      - -5
      - 5
      marks:
      - asymptotes
      holes:
      - - -3
        - -0.2
        - hole
    caption: The wall stands at x = 2, and the open circle at (−3, −[[1|5]]), a little below the x-axis, marks the one point missing from the graph.
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes/ladder/rung-3-one-wall-and-one-hole
- title: 'Rung 4: factor both the top and the bottom'
  q: 'Find the vertical asymptotes and holes of f(x) = [[x² − 5x + 4|x² − 1]]. In plain words: factor both parts, find the inputs that make the bottom zero, and sort each one.'
  steps:
  - do: 'Factor the top: x² − 5x + 4 = (x − 1)(x − 4).'
    because: Two numbers that multiply to 4 and add to −5 are −1 and −4.
  - do: 'Factor the bottom: x² − 1 = (x − 1)(x + 1).'
    because: It is a difference of squares, x² − 1².
  - do: 'Set the bottom equal to 0: (x − 1)(x + 1) = 0, so x = 1 or x = −1.'
    because: 'This finds the excluded inputs. Plug back in: 1² − 1 = 0 and (−1)² − 1 = 0.'
  - do: 'Cancel (x − 1): f(x) = [[(x − 1)(x − 4)|(x − 1)(x + 1)]] = [[x − 4|x + 1]], for x ≠ 1.'
    because: '[[x − 1|x − 1]] is 1 for every x except 1.'
  - do: 'Test x = −1 in the simplified bottom: −1 + 1 = 0. Still zero, so x = −1 is a vertical asymptote.'
    because: The factor (x + 1) stayed in the bottom.
  - do: 'Test x = 1 in the simplified bottom: 1 + 1 = 2. Not zero, so there is a hole at x = 1.'
    because: The factor (x − 1) canceled completely.
  - do: 'Find the height: [[1 − 4|1 + 1]] = [[−3|2]] = −[[3|2]]. The hole is at (1, −[[3|2]]).'
    because: The simplified formula gives the height the graph would have had.
  a: |-
    Vertical asymptote: x = −1
    Hole: (1, −[[3|2]])
  check: 'Original formula near 1: f(1.01) = [[1.0201 − 5.05 + 4|1.0201 − 1]] = [[−0.0299|0.0201]] ≈ −1.488 and f(0.99) = [[0.9801 − 4.95 + 4|0.9801 − 1]] = [[0.0301|−0.0199]] ≈ −1.513. Both are close to −1.5 = −[[3|2]]. Near −1: f(−0.9) = [[0.81 + 4.5 + 4|0.81 − 1]] = [[9.31|−0.19]] = −49 and f(−1.1) = [[1.21 + 5.5 + 4|1.21 − 1]] = [[10.71|0.21]] = 51. Large outputs with opposite signs: a wall.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -1
        - false
        - false
      - - -1
        - 1
        - false
        - false
      - - 1
        - null
        - false
        - false
      marks:
      - - -1
        - wall
      - - 1
        - hole
    caption: 'Both −1 and 1 are left out of the domain, but for different reasons: a wall at −1 and a single missing point at 1.'
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes/ladder/rung-4-factor-both-the-top-and-the-bottom
- title: 'Rung 5: the gotcha, a factor that cancels only partly'
  q: 'Find the vertical asymptotes and holes of f(x) = [[x − 3|x² − 6x + 9]]. In plain words: a factor will cancel here, so decide carefully whether that makes a hole.'
  steps:
  - do: 'Factor the bottom: x² − 6x + 9 = (x − 3)(x − 3) = (x − 3)².'
    because: Two numbers that multiply to 9 and add to −6 are −3 and −3.
  - do: 'Set the bottom equal to 0: (x − 3)² = 0, so x = 3.'
    because: 'This finds the only excluded input. Plug back in: 3² − 6(3) + 9 = 9 − 18 + 9 = 0.'
  - do: 'Cancel one copy of (x − 3): f(x) = [[x − 3|(x − 3)(x − 3)]] = [[1|x − 3]].'
    because: One factor on top can cancel only one factor on the bottom. The second copy stays.
  - do: 'Test x = 3 in the simplified bottom: 3 − 3 = 0. Still zero, so x = 3 is a vertical asymptote and there is no hole.'
    because: A hole needs the factor to leave the bottom completely. Here one copy is still down there.
  a: |-
    Vertical asymptote: x = 3
    Holes: none
  check: 'Original formula: f(3.1) = [[0.1|9.61 − 18.6 + 9]] = [[0.1|0.01]] = 10 and f(3.01) = [[0.01|9.0601 − 18.06 + 9]] = [[0.01|0.0001]] = 100. On the left, f(2.9) = [[−0.1|8.41 − 17.4 + 9]] = [[−0.1|0.01]] = −10. The outputs blow up, so this is a wall even though a factor canceled.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 1
      h: 3
      k: 0
      xr:
      - -2
      - 8
      yr:
      - -5
      - 5
      marks:
      - asymptotes
    caption: After one copy of the factor cancels, the graph is still y = [[1|x − 3]], with a wall at x = 3 and no missing point.
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes/ladder/rung-5-the-gotcha-a-factor-that-cancels-only-partly
- title: 'Rung 6: three zeros of the bottom'
  q: 'Find the vertical asymptotes and holes of f(x) = [[2x² − 8|x³ − x² − 6x]]. In plain words: the bottom is zero at three inputs, so find all three and sort each one into wall or hole.'
  steps:
  - do: 'Factor the top: 2x² − 8 = 2(x² − 4) = 2(x − 2)(x + 2).'
    because: Both terms share a 2. What is left, x² − 4, is a difference of squares.
  - do: 'Factor the bottom: x³ − x² − 6x = x(x² − x − 6) = x(x − 3)(x + 2).'
    because: Every term contains an x, so x comes out front. Then two numbers that multiply to −6 and add to −1 are −3 and 2.
  - do: 'Set the bottom equal to 0: x(x − 3)(x + 2) = 0, so x = 0, x = 3 or x = −2.'
    because: 'This finds the three excluded inputs. Plug back in: 0 − 0 − 0 = 0, then 27 − 9 − 18 = 0, then −8 − 4 + 12 = 0.'
  - do: 'Cancel (x + 2): f(x) = [[2(x − 2)(x + 2)|x(x − 3)(x + 2)]] = [[2(x − 2)|x(x − 3)]], for x ≠ −2.'
    because: (x + 2) is the only factor in both the top and the bottom.
  - do: 'Test x = 0 in the simplified bottom: 0 · (0 − 3) = 0. Still zero, so x = 0 is a vertical asymptote.'
    because: The factor x stayed in the bottom.
  - do: 'Test x = 3 in the simplified bottom: 3 · (3 − 3) = 0. Still zero, so x = 3 is a vertical asymptote.'
    because: The factor (x − 3) stayed in the bottom.
  - do: 'Test x = −2 in the simplified bottom: (−2)(−2 − 3) = (−2)(−5) = 10. Not zero, so there is a hole at x = −2.'
    because: The factor (x + 2) canceled completely.
  - do: 'Find the height: [[2(−2 − 2)|10]] = [[−8|10]] = −[[4|5]]. The hole is at (−2, −[[4|5]]).'
    because: Plug −2 into the simplified formula. The bottom was already worked out as 10.
  - do: 'Count: three excluded inputs, two walls and one hole.'
    because: Every excluded input must be one or the other, so the count confirms nothing was missed.
  a: |-
    Vertical asymptotes: x = 0 and x = 3
    Hole: (−2, −[[4|5]])
  check: 'Use the original formula. Near −2: f(−2.1) = [[2(4.41) − 8|−9.261 − 4.41 + 12.6]] = [[0.82|−1.071]] ≈ −0.766 and f(−1.9) = [[2(3.61) − 8|−6.859 − 3.61 + 11.4]] = [[−0.78|0.931]] ≈ −0.838. The height −0.8 = −[[4|5]] lies between them, and nothing blows up. Near 0: f(0.1) = [[−7.98|−0.609]] ≈ 13.1 and f(0.01) = [[−7.9998|−0.060099]] ≈ 133.1. Near 3: f(3.1) = [[11.22|1.581]] ≈ 7.1 and f(3.01) = [[10.1202|0.150801]] ≈ 67.1. At both walls, ten times closer gives an output about ten times bigger.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -2
        - false
        - false
      - - -2
        - 0
        - false
        - false
      - - 0
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
      marks:
      - - -2
        - hole
      - - 0
        - wall
      - - 3
        - wall
    caption: 'Three inputs are left out of the domain: the one at −2 is a single missing point, and the ones at 0 and 3 are walls.'
  id: college-algebra/rational-functions/vertical-asymptotes-and-holes/ladder/rung-6-three-zeros-of-the-bottom
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/vertical-asymptotes-and-holes/flash/you-factored-and-canceled-how-do
  q: You factored and canceled. How do you tell whether an excluded input x = a is a wall or a missing paving stone?
  a: |-
    Test a in the simplified bottom.
    Still zero: a **vertical asymptote**, the wall.
    No longer zero: a **hole**, the missing paving stone.
- id: college-algebra/rational-functions/vertical-asymptotes-and-holes/flash/the-graph-has-a-hole-at
  q: The graph has a hole at x = a. How do you find the height of the hole?
  a: Plug a into the simplified formula, the one left after canceling. The result is the height b, and the hole is the point (a, b).
- id: college-algebra/rational-functions/vertical-asymptotes-and-holes/flash/why-does-the-graph-shoot-up
  q: Why does the graph shoot up or down near a vertical asymptote?
  a: 'Near that input the top, after every common factor is canceled, is close to a number that is not zero, and the bottom is close to zero. A fixed number divided by a tiny number is huge: 2 ÷ 0.1 = 20, 2 ÷ 0.01 = 200.'
- id: college-algebra/rational-functions/vertical-asymptotes-and-holes/flash/sort-the-breaks-in-f-x
  q: Sort the breaks in f(x) = [[(x − 3)(x + 1)|(x − 3)(x − 2)]].
  a: |-
    The bottom is zero at x = 3 and x = 2.
    The factor x − 3 cancels, leaving [[x + 1|x − 2]].
    x = 2 still makes the bottom zero: **vertical asymptote** at x = 2.
    x = 3 no longer does: **hole** at height [[3 + 1|3 − 2]] = 4, the point (3, 4).
```
