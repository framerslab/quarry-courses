---
id: "6da2cdc0-80ea-5b28-ac8d-3fe103b2a281"
slug: one-to-one-functions-and-the-horizontal-line-test
title: One-to-one functions and the horizontal line test
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# One-to-one functions and the horizontal line test

## In plain words

Think of a coat check. You hand over a coat, the input, and get a ticket number, the output. Later you hand back the ticket and the clerk walks it to your coat. That return trip is the inverse. It works only if no two coats got the same number. If two coats both carry ticket 7, the clerk holding a 7 cannot know which coat to bring. A function in which every output belongs to only one input is called a **one-to-one function**. On a graph you can see this with a ruler held flat. Slide it up the page. If it never touches the graph in two places at once, the function is one-to-one. That is the **horizontal line test**.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  b: 1
  h: 0
  k: 0
  xr:
  - -3
  - 3
  yr:
  - -1
  - 6
  hlines:
  - 4
  points:
  - - -2
    - 4
    - (−2, 4)
  - - 2
    - 4
    - (2, 4)
caption: The flat line at height 4 meets y = x² twice, so the inputs −2 and 2 share the output 4 and squaring cannot be undone.
```

![The graph of y = x² for x from −3 to 3.](./assets/diagrams/one-to-one-functions-and-the-horizontal-line-test-picture-1.svg)

## Why it works

An inverse function must itself be a function, so it must send each of its inputs to exactly one place. Suppose f(a) = b and f(c) = b with a and c different. Then f^{−1}(b) would have to equal a and also c. That is two outputs for one input, which no function allows. So a shared output blocks the inverse. The picture test says the same thing. Every point on a horizontal line has the same height, which means the same output. If the line meets the graph at two points, those are two different inputs with one output.

## The rule

A function f is a **one-to-one function** when different inputs always give different outputs: f(a) = f(b) happens only when a = b. A function has an inverse function exactly when it is one-to-one. **Horizontal line test**: a function is one-to-one exactly when no horizontal line meets its graph at more than one point.

## How to do it

1. Say the question in plain words: do any two different inputs share an output?
2. From a table or a list of pairs: read along the outputs. A value that sits under two different inputs means the function is not one-to-one. No repeated output means it is one-to-one.
3. From a graph: hold a horizontal line at the bottom of the picture and slide it to the top. If at any height it meets the graph at two or more points, the function is not one-to-one. If it meets the graph at most once at every height, the function is one-to-one.
4. From a formula: look at its graph and use the horizontal line test, or write f(a) = f(b) and see whether that forces a = b.
5. To say a function is not one-to-one, write down the proof: two different inputs and the output they share, such as f(−2) = 4 and f(2) = 4.
6. State the conclusion about undoing: a one-to-one function has an inverse function, and a function that is not one-to-one does not.

## Table

```quarry-table
head:
- Test
- The line you slide
- The question it answers
- It fails when
rows:
- - Vertical line test
  - An up-and-down line, moved from left to right
  - Is this graph a function? Does each input have only one output?
  - 'Some vertical line meets the graph twice: one input, two outputs'
- - Horizontal line test
  - A flat line, moved from bottom to top
  - Is this function one-to-one? Does each output come from only one input?
  - 'Some horizontal line meets the graph twice: two inputs, one output'
```

## Worked example

```quarry-example
title: Can f(x) = x² − 3 be undone?
q: 'Decide whether f(x) = x² − 3 is a one-to-one function, and say whether it has an inverse function. In plain words: do any two different inputs give the same output?'
steps:
- do: 'Look at the graph of f: a U shape with its lowest point at (0, −3).'
  because: x² is never negative and equals 0 only when x = 0, so the smallest output is 0 − 3 = −3. On either side of 0 the outputs climb.
- do: Lay a horizontal line across the graph at height 1. This is the line y = 1.
  because: Every point on that line has output 1, so wherever it meets the graph, the function's output is 1. Height 1 is above the lowest point, so the line cuts through both arms of the U.
- do: 'Read the meeting points: (−2, 1) and (2, 1).'
  because: The line crosses the left arm above x = −2 and the right arm above x = 2.
- do: 'Confirm with the formula: f(−2) = (−2)² − 3 = 4 − 3 = 1, and f(2) = 2² − 3 = 4 − 3 = 1.'
  because: Reading a graph by eye can be slightly off, and the formula settles it. (−2)² = (−2) × (−2) = 4, because a negative times a negative is positive.
- do: Conclude that f is not a one-to-one function.
  because: Two different inputs, −2 and 2, share the output 1. One tied pair is enough.
- do: Conclude that f has no inverse function.
  because: f^{−1}(1) would have to be −2 and also 2, and a function gives only one output for each input.
a: |-
  f(x) = x² − 3 is not a one-to-one function, because f(−2) = 1 and f(2) = 1.
  It fails the horizontal line test, so it has no inverse function.
check: 'A second way, without the graph: build a table for x = −2, −1, 0, 1, 2. The outputs are 1, −2, −3, −2, 1. In the output row, 1 appears twice (under −2 and under 2) and −2 appears twice (under −1 and under 1). Repeated outputs under different inputs give the same verdict: not one-to-one.'
visuals:
- kind: graph
  params:
    fn: square
    a: 1
    b: 1
    h: 0
    k: -3
    xr:
    - -4
    - 4
    yr:
    - -4
    - 6
    hlines:
    - 1
    points:
    - - -2
      - 1
      - (−2, 1)
    - - 2
      - 1
      - (2, 1)
  caption: The flat line at height 1 meets the graph twice, above x = −2 and above x = 2.
- kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -2
    - -1
    - 0
    - 1
    - 2
    "y":
    - 1
    - -2
    - -3
    - -2
    - 1
    solve: 1
  caption: The output 1 sits under two different inputs, −2 and 2.
id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/example
```

## The trap

Using the wrong line. A vertical line tests whether a graph is a function at all. A horizontal line tests whether that function is one-to-one. The graph of y = x² passes the first test and fails the second. Say the question out loud before you draw the line: "does one input have two outputs?" calls for a vertical line, and "do two inputs share one output?" calls for a horizontal line.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Look at the graph of y = x². Lay a flat line across it at height 1 and it touches the graph twice, at x = −1 and x = 1. Lay it at height 4 and it touches twice again, at x = −2 and x = 2. Two touches at one height mean two inputs with the same output. One height with two touches is enough to say the function is not one-to-one.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 6
      hlines:
      - 1
      - 4
      points:
      - - -1
        - 1
        - (−1, 1)
      - - 1
        - 1
        - (1, 1)
      - - -2
        - 4
        - (−2, 4)
      - - 2
        - 4
        - (2, 4)
    caption: Each flat line meets y = x² at two points, so two different inputs share each of those outputs.
- label: As a story with arrows
  text: 'A list sends each person to the month of their birthday. Going forward is fine: each person has one birthday month, so this is a function. Going backward breaks. If someone tells you only "May", you cannot say whether they mean Ana or Cal. Two arrows landing on the same output is what stops you from running the arrows in reverse.'
  visual:
    kind: mapping
    params:
      pairs:
      - - Ana
        - May
      - - Ben
        - July
      - - Cal
        - May
      - - Dee
        - March
      ok: true
    caption: Every name has one arrow, so this is a function, but two arrows land on May, so it is not one-to-one.
- label: With small numbers
  text: 'Doubling: 3 goes to 6, and no other number doubles to 6. Ask "which number doubles to 6?" and there is one answer, 3. Doubling can be undone. Squaring: 3 goes to 9, and −3 also goes to 9, because (−3) × (−3) = 9. Ask "which number squares to 9?" and there are two answers. Squaring cannot be undone until you know more.'
  visual:
    kind: fntable
    params:
      in: x
      out: x²
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - 9
      - 4
      - 1
      - 0
      - 1
      - 4
      - 9
      solve: 9
    caption: The output 9 sits under both −3 and 3, so the question "which input gave 9?" has two answers.
- label: Why it must be true
  text: 'Undoing a function means answering one question for every output b: which input gave b? An inverse function needs that question to have exactly one answer every time. A one-to-one function is one where it always does. The horizontal line at height b is the picture of that question: it collects every point whose output is b. One meeting point is one answer. Two meeting points are two answers, and the undoing breaks.'
- label: A rule of thumb
  text: 'Vertical asks: is it a function? Horizontal asks: has it an inverse function? Remember it as H for horizontal, H for has an inverse. A graph must pass the vertical test to be a function at all, and then pass the horizontal test for the function to be undone.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: f is one to one. Every output comes from only one input.'
sentence: A function is one-to-one when no two different inputs give the same output.
math:
- f(a) = f(b) only when a = b
- a ≠ b gives f(a) ≠ f(b)
- every horizontal line y = c meets the graph at most once
analogy: A coat check where every coat gets its own ticket number, so every ticket leads back to exactly one coat.
visual:
  kind: graph
  params:
    fn: cube
    a: 1
    b: 1
    h: 0
    k: 0
    xr:
    - -2
    - 2
    yr:
    - -4
    - 4
    hlines:
    - 1
    - -1
    points:
    - - 1
      - 1
      - (1, 1)
    - - -1
      - -1
      - (−1, −1)
  caption: Each flat line meets the graph of y = x³ at one point only, which is what one-to-one looks like.
```

## Strategy

```quarry-strategy
title: Deciding whether a function is one-to-one
steps:
- 'Say what is being asked: do any two different inputs give the same output?'
- 'Pick the tool that fits how the function is given: the output row of a table, a sliding horizontal line on a graph, or the equation f(a) = f(b) for a formula.'
- 'Hunt for one tied pair: two different inputs with the same output. One pair settles it as not one-to-one.'
- 'If you find no tied pair, give the reason none can exist: no repeat in the table, at most one meeting point at every height, or f(a) = f(b) forcing a = b.'
- 'Finish with the conclusion about undoing: one-to-one means an inverse function exists, not one-to-one means it does not.'
flow:
- ask: Is the function given as a table or a list of pairs?
  "yes": Read along the outputs. A value under two different inputs means not one-to-one. No repeats means one-to-one.
  "no": Go on.
- ask: Is it given as a graph, or can you picture its graph?
  "yes": Slide a horizontal line from the bottom to the top. Two or more meeting points at any height means not one-to-one. At most one at every height means one-to-one.
  "no": Go on.
- ask: Is it a formula whose graph you cannot picture?
  "yes": Write f(a) = f(b) and solve. If the only way out is a = b, it is one-to-one. If two different inputs can tie, it is not.
  "no": Go on.
- ask: Did you find two different inputs with the same output?
  "yes": Not one-to-one. Write the pair as proof. There is no inverse function.
  "no": 'If the check covered every input (every output in the table, every height on the graph, or the algebra of f(a) = f(b)) and found no tie: one-to-one. An inverse function exists.'
```

## Common mistakes

```quarry-counter
- wrong: The graph of y = x² passes the vertical line test, so it has an inverse function.
  why: The vertical line test only shows that each input has one output. It says nothing about two inputs sharing an output, and that is what blocks an inverse.
  right: Use the horizontal line test. The line y = 4 meets the graph at x = −2 and x = 2, so y = x² is a function but not a one-to-one function, and it has no inverse function.
- wrong: For f(x) = x², f(1) = 1 and f(2) = 4 are different, so f is one-to-one.
  why: One-to-one is a claim about every pair of different inputs. One pair that differs proves nothing. One pair that ties is enough to fail.
  right: f(−2) = 4 and f(2) = 4 is a tied pair, so f is not one-to-one. To pass, a function needs a reason that covers every pair, such as at most one meeting point at every height.
- wrong: The table has the output 9 twice, so it is not a function.
  why: A function may repeat outputs. What a function may not do is give one input two different outputs.
  right: A table with a repeated output under two different inputs is still a function. It is a function that is not one-to-one.
- wrong: The graph of y = x³ bends and flattens near 0, so it fails the horizontal line test.
  why: The test is not about being straight. It is about whether the graph ever returns to a height it has already passed. The graph of y = x³ flattens but never turns back.
  right: Every horizontal line meets y = x³ exactly once, so it is a one-to-one function.
```

## Tips

- Memory device: vertical asks "is it a function?", horizontal asks "has it an inverse function?". H for horizontal, H for has an inverse.
- Use the edge of a sheet of paper as the horizontal line. Hold it flat and slide it up the graph, watching for a height where it touches twice.
- A horizontal line that misses the graph, or touches it once, is fine. Only two or more meeting points on one line is a fail.
- To show a function is not one-to-one you need only one tied pair. Write it down as proof, for example f(−2) = 4 and f(2) = 4.
- In a table, only the output row decides one-to-one. Scan it for a repeated value.
- A graph in one unbroken piece that only climbs as you read left to right, or only falls, always passes. One that turns around, down then up or up then down, always fails.
- Opposite inputs such as 2 and −2 are a good first pair to try, but they are not the only pair. For a U shape, try two inputs the same distance on either side of its lowest point.
- Failing the test is not the end of the story. A later lesson keeps one piece of such a graph so that an inverse function exists.

## Reminders

```quarry-remind
- skill: What a function is
  text: Each input gets exactly one output. For f(x) = x², the input 3 gives 9 and nothing else.
- skill: What f^{−1} means
  text: 'The inverse sends each output back to its input: f(a) = b gives f^{−1}(b) = a. If f(2) = 9, then f^{−1}(9) = 2.'
- skill: Horizontal and vertical
  text: Horizontal means flat, like the horizon. Vertical means straight up and down. Every point on the horizontal line y = 4 has height 4.
- skill: Squaring a negative number
  text: 'A negative times a negative is positive: (−2)² = (−2) × (−2) = 4, the same as 2².'
- skill: Order of operations
  text: 'Work inside the parentheses first, then the power, then the adding: (0 − 1)² + 2 = (−1)² + 2 = 1 + 2 = 3.'
- skill: Solving a linear equation
  text: 'Undo each step in reverse order, doing the same thing to both sides: 2a − 1 = 2b − 1, add 1 to get 2a = 2b, then divide by 2 to get a = b.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a table with no repeats'
  q: 'The table shows a function f. Is f a one-to-one function? In plain words: does any output appear under two different inputs?'
  steps:
  - do: 'Read the output row of the table: 5, 9, 2, 7.'
    because: One-to-one is a question about outputs, so the output row is the place to look.
  - do: Look for a value that appears twice. There is none.
    because: "5, 9, 2 and 7 are four different numbers."
  - do: Conclude that f is one-to-one.
    because: No two inputs share an output.
  a: Yes, f is a one-to-one function, so it has an inverse function.
  check: 'Try to undo it by reading the table from the bottom row up: 5 came from 1, 9 came from 2, 2 came from 3, and 7 came from 4. Each output leads back to exactly one input. For example, f^{−1}(9) = 2, with no second candidate.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1
      - 2
      - 3
      - 4
      "y":
      - 5
      - 9
      - 2
      - 7
    caption: The four outputs are all different, so each one points back to a single input.
  id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/ladder/rung-1-a-table-with-no-repeats
- title: 'Rung 2: a table with a repeat'
  q: 'The table shows a function h. Is h a one-to-one function? In plain words: does any output appear under two different inputs?'
  steps:
  - do: 'Read the output row of the table: 4, 9, 5, 9, 1.'
    because: A shared output can only show up as a repeat in this row.
  - do: Spot the two 9s. One sits under the input 1 and the other under the input 3.
    because: The table says h(1) = 9 and h(3) = 9.
  - do: Conclude that h is not one-to-one.
    because: Two different inputs, 1 and 3, share the output 9.
  - do: Notice that h is still a function.
    because: Each input in the top row has one output below it. Repeated outputs are allowed in a function. They only stop it from being one-to-one.
  a: |-
    No. h(1) = 9 and h(3) = 9, so h is not a one-to-one function.
    It has no inverse function.
  check: 'Try to undo it: ask which input gave the output 9. The table answers 1 and also 3. An inverse function would need h^{−1}(9) to be a single number, so the undoing breaks exactly at the repeat.'
  visual:
    kind: fntable
    params:
      in: t
      out: h(t)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 4
      - 9
      - 5
      - 9
      - 1
      solve: 9
    caption: The output 9 appears twice, under the inputs 1 and 3.
  id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/ladder/rung-2-a-table-with-a-repeat
- title: 'Rung 3: a slanted straight line'
  q: 'Is f(x) = 2x − 1 a one-to-one function? In plain words: can two different inputs ever give the same output?'
  steps:
  - do: 'Look at the graph: a straight line that climbs steadily from left to right.'
    because: 'Each step of 1 to the right adds 2 to the output: f(0) = −1, f(1) = 1, f(2) = 3.'
  - do: Lay the horizontal line y = 3 across it. It meets the graph once, at (2, 3).
    because: A climbing line passes through each height one time and never comes back to it.
  - do: Slide the horizontal line to any other height. There is still one meeting point.
    because: The line keeps climbing to the right and keeps falling to the left, so it reaches every height exactly once.
  - do: Conclude that f passes the horizontal line test.
    because: No horizontal line meets the graph at more than one point.
  a: Yes. f(x) = 2x − 1 is a one-to-one function, so it has an inverse function.
  check: 'With algebra: suppose two inputs a and b give the same output, so 2a − 1 = 2b − 1. Add 1 to both sides: 2a = 2b. Divide both sides by 2: a = b. The two inputs were the same number all along, so different inputs cannot share an output.'
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: -1
      xr:
      - -3
      - 4
      yr:
      - -5
      - 7
      hlines:
      - 3
      points:
      - - 2
        - 3
        - (2, 3)
    caption: The flat line at height 3 meets the slanted line at one point only, (2, 3).
  id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/ladder/rung-3-a-slanted-straight-line
- title: 'Rung 4: a curve that still passes'
  q: 'Is f(x) = x³ a one-to-one function? In plain words: do any two different inputs give the same cube? The gotcha: a graph does not have to be straight to pass.'
  steps:
  - do: 'Test the tempting pair, 2 and −2: f(2) = 2 × 2 × 2 = 8 and f(−2) = (−2) × (−2) × (−2) = −8.'
    because: 'With squaring, opposite inputs tied. Cubing uses three factors: (−2) × (−2) = 4, then 4 × (−2) = −8, so the negative sign survives. The outputs 8 and −8 are different.'
  - do: Lay the horizontal line y = 8 across the graph. It meets the graph only at (2, 8).
    because: The point for x = −2 is far below, at height −8, not at height 8.
  - do: Slide the line to other heights. There is one meeting point each time.
    because: The graph climbs the whole way from left to right. It flattens near x = 0 but never turns back down, so it never returns to a height it has already passed.
  - do: Conclude that f passes the horizontal line test.
    because: No horizontal line meets the graph at more than one point.
  a: Yes. f(x) = x³ is a one-to-one function, so it has an inverse function.
  check: 'A table agrees: for x = −2, −1, 0, 1, 2 the outputs are −8, −1, 0, 1, 8. Five different inputs give five different outputs, with no repeat in the output row.'
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      b: 1
      h: 0
      k: 0
      xr:
      - -2.5
      - 2.5
      yr:
      - -10
      - 10
      hlines:
      - 8
      points:
      - - 2
        - 8
        - (2, 8)
      - - -2
        - -8
        - (−2, −8)
    caption: The flat line at height 8 meets the curve only at (2, 8), because the point for x = −2 sits down at height −8.
  id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/ladder/rung-4-a-curve-that-still-passes
- title: 'Rung 5: opposite inputs are not the only pair to try'
  q: 'Is f(x) = (x − 1)² + 2 a one-to-one function? In plain words: do any two different inputs give the same output? The gotcha: the tied pair is not 2 and −2 this time.'
  steps:
  - do: 'Try 2 and −2: f(2) = (2 − 1)² + 2 = 1² + 2 = 3, and f(−2) = (−2 − 1)² + 2 = (−3)² + 2 = 9 + 2 = 11.'
    because: 'This is the pair that tied for x². Here the outputs are 3 and 11, which differ. That does not show the function is one-to-one: one pair that differs proves nothing.'
  - do: 'Look at the graph: a U shape with its lowest point at (1, 2).'
    because: (x − 1)² is 0 when x = 1 and positive for every other x, so the smallest output is 0 + 2 = 2, at x = 1. The U is centered on x = 1, not on x = 0.
  - do: Lay the horizontal line y = 3 across it. It meets the graph at (0, 3) and (2, 3).
    because: 'Any height above the lowest point cuts both arms of a U. The meeting points sit the same distance on either side of x = 1: one unit to the left and one unit to the right.'
  - do: 'Confirm with the formula: f(0) = (0 − 1)² + 2 = (−1)² + 2 = 1 + 2 = 3, and f(2) = 3 from the first step.'
    because: The formula settles what the eye read from the graph.
  - do: Conclude that f is not one-to-one and has no inverse function.
    because: Two different inputs, 0 and 2, share the output 3, so f^{−1}(3) would need to be two numbers.
  a: |-
    No. f(0) = 3 and f(2) = 3, so f(x) = (x − 1)² + 2 is not a one-to-one function.
    It has no inverse function.
  check: 'Another height shows the same thing. The inputs −1 and 3 are each two units from 1: f(−1) = (−1 − 1)² + 2 = (−2)² + 2 = 6, and f(3) = (3 − 1)² + 2 = 2² + 2 = 6. That is a second tied pair, so the horizontal line y = 6 also meets the graph twice.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 1
      k: 2
      xr:
      - -3
      - 5
      yr:
      - 0
      - 12
      hlines:
      - 3
      points:
      - - 0
        - 3
        - (0, 3)
      - - 2
        - 3
        - (2, 3)
    caption: The flat line at height 3 meets the U at (0, 3) and (2, 3), one unit on either side of its center at x = 1.
  id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/ladder/rung-5-opposite-inputs-are-not-the-only-pair-to-try
```

## Flash cards

```quarry-flash
- id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/flash/what-makes-a-function-a-one-to-one
  q: What makes a function a **one-to-one function**?
  a: Different inputs always give different outputs. No output is shared by two inputs, like a coat check where no two coats get the same ticket number.
- id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/flash/a-horizontal-line-meets-a-graph
  q: A horizontal line meets a graph at two points. What does that tell you?
  a: Both points sit at the same height, so two different inputs share one output. The function is not one-to-one, and it has no inverse function.
- id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/flash/vertical-line-or-horizontal-line-which
  q: 'Vertical line or horizontal line: which one answers which question?'
  a: |-
    Vertical line: does one input have two outputs? It tests whether the graph is a function at all.
    Horizontal line: do two inputs share one output? It tests whether the function is one-to-one.
- id: college-algebra/inverse-functions/one-to-one-functions-and-the-horizontal-line-test/flash/how-do-you-prove-that-f-x
  q: How do you prove that f(x) = x² is not a one-to-one function?
  a: 'Write down two different inputs and the output they share: f(−2) = 4 and f(2) = 4. One shared output is enough, like two coats both carrying ticket 7.'
```
