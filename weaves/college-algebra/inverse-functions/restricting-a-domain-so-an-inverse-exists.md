---
id: "7d0749d0-bb58-536a-86bd-8946a44f42a5"
slug: restricting-a-domain-so-an-inverse-exists
title: Restricting a domain so an inverse exists
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Restricting a domain so an inverse exists

## In plain words

Picture a town on a long straight road. A sign tells you how far you are from town, but not which side you are on. "Five miles" could mean five miles east or five miles west, so you cannot work back from the sign to one spot. Now agree to use only the road east of town, with the town itself included. On that half, "five miles" names exactly one spot, and you can always work back. Restricting a domain is the same move. When a function gives the same output to two different inputs, you keep only a piece of its inputs, a piece where every output comes from one input. On that piece the function can be undone.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  xr:
  - 0
  - 3
  yr:
  - 0
  - 9
  hlines:
  - 4
  points:
  - - 0
    - 0
    - (0, 0)
  - - 2
    - 4
    - (2, 4)
  marks:
  - domain
  - range
caption: 'The right half of y = x², starting at (0, 0): the horizontal line at height 4 meets it once, at (2, 4).'
```

![The graph of y = x² for x from 0 to 3, with the domain and the range marked.](./assets/diagrams/restricting-a-domain-so-an-inverse-exists-picture-1.svg)

## Why it works

An inverse must send each output back to one input. The function y = x² sends both −3 and 3 to 9, so undoing 9 would need two answers, and a function may give only one. Nothing repairs that while both inputs stay. So you remove one input from every such pair by keeping only x ≥ 0. On that half a bigger input always gives a bigger square, so no output repeats. Every output is still reached, since each one from a negative input also comes from its positive partner. Keeping the right half is a convention: the left half works as well.

## The rule

A **restricted domain** is a smaller set of inputs than the full domain of a function. If f fails the horizontal line test, choose a restricted domain on which f is one-to-one. On that piece f has an inverse function. The usual choice also keeps every output of f, so the inverse accepts all of them. For f(x) = x² the usual restricted domain is x ≥ 0, written [0, ∞). The domain of f^{−1} is then the range of f, and the range of f^{−1} is the restricted domain.

## How to do it

1. Run the horizontal line test on the whole graph. If no horizontal line meets it twice, stop: the function already has an inverse and needs no restriction.
2. If the test fails and the graph turns around once, as a parabola or an absolute value graph does, find that turn. For a squared expression, the turn is where the part being squared equals 0. For x² that is x = 0. For (x − 2)² it is x = 2.
3. For a graph with that one turn, keep the turning point and everything on one side of it. Unless the problem names a side, keep the right side: x ≥ the turning value.
4. Run the horizontal line test again on the kept piece only. Every horizontal line must now meet it at most once.
5. Check whether any output was lost. The usual choice keeps the range of the whole function; a piece with a smaller range still has an inverse, but that inverse accepts fewer numbers.
6. Write the restricted domain next to the formula, for example f(x) = x², x ≥ 0. It is now part of the function.
7. Trade places: the domain of f^{−1} is the range of f, and the range of f^{−1} is the restricted domain. Every answer the inverse gives must lie in the restricted domain.

## Table

```quarry-table
head:
- Piece of y = x² kept
- Passes the horizontal line test?
- Still reaches every output y ≥ 0?
- Verdict
rows:
- - all x
  - 'No: −2 and 2 both give 4'
  - "Yes"
  - No inverse
- - x ≥ 0
  - "Yes"
  - "Yes"
  - Works. The usual choice
- - x ≤ 0
  - "Yes"
  - "Yes"
  - Works. Use it when the problem names the left side
- - x > 0
  - "Yes"
  - 'No: the output 0 is lost'
  - Has an inverse, but loses the output 0. The usual choice keeps the turning point
- - x ≥ 1
  - "Yes"
  - 'No: the outputs below 1 are lost'
  - Has an inverse, but loses the outputs below 1
- - x ≥ −1
  - 'No: −1 and 1 both give 1'
  - "Yes"
  - Too big. Still no inverse
```

## Worked example

```quarry-example
title: Restricting y = x² and undoing an output
q: The function f(x) = x² fails the horizontal line test. Choose a restricted domain so that f has an inverse, give the domain and range of f^{−1}, and find f^{−1}(25).
steps:
- do: 'Say what the question asks in plain words: pick a piece of the inputs on which no two inputs share an output. Then, for the output 25, find the one kept input that gives it.'
  because: An inverse sends each output back to one input, so shared outputs have to go before anything can be undone.
- do: 'Show the problem with numbers: f(−5) = (−5)² = 25 and f(5) = 5² = 25. In the first picture, the horizontal line at height 25 meets the graph at (−5, 25) and at (5, 25).'
  because: Two inputs share the output 25, so f is not a one-to-one function on all x. Undoing 25 would have two answers.
- do: Find where the graph turns around. x² is smallest when x = 0, where it equals 0. Left of 0 the graph falls. Right of 0 it climbs.
  because: A square is never negative, so 0 is the lowest output. The repeats happen because the climb on the right retraces the heights of the fall on the left.
- do: 'Keep the turning point and the right side: x ≥ 0, written [0, ∞).'
  because: No side is named in the problem, so use the convention. This removes one input from every pair that shared an output.
- do: Test the kept piece. For inputs 0 or more, a bigger input always gives a bigger square, so the graph only climbs and every horizontal line meets it at most once.
  because: A graph that only climbs can never come back to a height it has already passed.
- do: Check the range. The kept piece starts at height 0 and climbs without end, so its range is y ≥ 0, written [0, ∞). The whole parabola had the same range.
  because: Each output that came from a negative input also comes from its positive partner, so nothing was lost.
- do: 'Trade places. Domain of f^{−1}: [0, ∞), the range of f. Range of f^{−1}: [0, ∞), the restricted domain.'
  because: The inputs of the inverse are the outputs of f, and the outputs of the inverse are the kept inputs of f.
- do: Find f^{−1}(25). The output is 25. The kept input that gives it is 5, since 5² = 25 and 5 ≥ 0. So f^{−1}(25) = 5.
  because: The input −5 also squares to 25, but −5 is not in the restricted domain, so it cannot be an answer.
a: |-
  Restricted domain: x ≥ 0, or [0, ∞).
  Domain of f^{−1}: [0, ∞).
  Range of f^{−1}: [0, ∞).
  f^{−1}(25) = 5.
check: 'A second way: look at the table of the kept piece. In the output row no number appears twice, and 25 sits in one column only, the column under the input 5. So the point (5, 25) is on the kept graph, and flipping it gives (25, 5) on the graph of the inverse, which says f^{−1}(25) = 5.'
visuals:
- kind: graph
  params:
    fn: square
    xr:
    - -6
    - 6
    yr:
    - 0
    - 30
    hlines:
    - 25
    points:
    - - -5
      - 25
      - (−5, 25)
    - - 5
      - 25
      - (5, 25)
  caption: On the whole parabola the line at height 25 meets the graph twice, once on each side of 0.
- kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    - 5
    "y":
    - 0
    - 1
    - 4
    - 9
    - 16
    - 25
    solve: 25
  caption: On the kept piece each output appears once, and 25 points back to the single input 5.
id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/example
```

## The trap

The most common mistake is to restrict the domain on paper and then forget it. Once you keep x ≥ 0 for f(x) = x², the inputs −1, −2, −3 and the rest are gone. So f^{−1}(9) is 3 only. It is not "3 or −3", and it is not −3. To avoid the mistake, write the restricted domain beside the formula every time you write the function, and check that each answer from the inverse lies inside the restricted domain.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Look at the whole parabola y = x². The horizontal line at height 4 meets it twice, at (−2, 4) and at (2, 4). Now lay your hand over everything left of the y-axis. The same line meets what is still showing only once, at (2, 4). Slide the line to any other height of 0 or more: one meeting point each time. Covering the left half is the restriction x ≥ 0.'
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - -3
      - 3
      yr:
      - 0
      - 9
      hlines:
      - 4
      points:
      - - -2
        - 4
        - (−2, 4)
      - - 2
        - 4
        - (2, 4)
    caption: Cover the left half and the line at height 4 meets the graph once in place of twice.
- label: As a story
  text: 'A building has floors above the lobby and basement levels below it. A note says: meet me 3 levels from the lobby. That could be 3 up or 3 down, so the note cannot be traced back to one place. If the basement is closed, the same note has one meaning: floor 3. Closing the basement did not change how levels are counted. It only removed the second place a note could point to.'
- label: With small numbers
  text: In the table, the output row reads 9, 4, 1, 0, 1, 4, 9. Every output except 0 appears twice, once under a negative input and once under its positive partner. Cross out the columns under −3, −2 and −1. What is left is 0, 1, 2, 3 on top and 0, 1, 4, 9 underneath. No output repeats, and no output is missing.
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
    caption: The output 9 points back to two inputs, −3 and 3, until the negative columns are crossed out.
- label: Why it must be true
  text: Flip every point (a, b) of the whole parabola to (b, a), the way an inverse graph is made. The point (2, 4) becomes (4, 2), and (−2, 4) becomes (4, −2). Now the input 4 has two outputs, 2 and −2, so the flipped graph fails the vertical line test and is not a function. Flip only the kept half and (4, −2) never appears. Each input has one output, so the flipped graph is a function.
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - 0
      - 4
      yr:
      - 0
      - 4
      compare:
        fn: sqrt
      points:
      - - 1
        - 1
        - (1, 1)
      - - 2
        - 4
        - (2, 4)
      - - 4
        - 2
        - (4, 2)
    caption: The kept half (solid) and its flipped copy (dashed) mirror each other in the line y = x, and each passes the vertical line test.
- label: As a rule of thumb
  text: 'For a graph with a single turn, such as a parabola: cut at the turn, keep one side. Find the point where the graph stops falling and starts climbing, or stops climbing and starts falling. Keep that point and everything on one side of it. Either side gives an inverse; this unit keeps the right side when nobody says which.'
```

## Ways to say and write it

```quarry-forms
words: 'f of x equals x squared, for x greater than or equal to zero. Or: x squared, restricted to x at least zero.'
sentence: The function f squares its input, and the only inputs allowed are the numbers that are zero or more.
math:
- f(x) = x², x ≥ 0
- f(x) = x² on [0, ∞)
- 'domain: {x | x ≥ 0}'
- 'graph words: the right half of the parabola, starting at (0, 0) and climbing'
analogy: 'A road with the west half closed: every distance sign now points to exactly one spot.'
visual:
  kind: number_line
  params:
    lo: 0
    hi: null
    lo_closed: true
    notation: true
  caption: 'The restricted domain x ≥ 0: a filled dot at 0, because 0 is kept, and shading to the right without end.'
```

## Strategy

```quarry-strategy
title: Restricting a domain so an inverse exists
steps:
- Run the horizontal line test on the whole graph.
- 'If it fails and the graph turns around once, find the turning point: for a squared expression, set the part being squared equal to 0 and solve.'
- For a graph with one turn, keep the turning point and one side of it. Use the side the problem names, or the right side if none is named.
- Run the horizontal line test again on the kept piece.
- Check whether the kept piece still has the range of the whole function, as the usual choice does.
- Write the restricted domain beside the formula, then trade domain and range to describe the inverse.
flow:
- ask: Does any horizontal line meet the graph more than once?
  "yes": The function is not a one-to-one function yet. Go on to restrict it.
  "no": Stop. It already has an inverse, and no restriction is needed.
- ask: Does the graph turn around at one lowest or highest point?
  "yes": Cut there. Keep that point and everything on one side of it.
  "no": Keep a stretch of inputs on which the graph only climbs or only falls, so no height repeats. Then work out the range of that stretch.
- ask: Does the problem say which side to keep?
  "yes": Keep the side it names.
  "no": 'Keep the right side: x ≥ the turning value. This unit uses that convention.'
- ask: Does the kept piece pass the horizontal line test?
  "yes": It has an inverse. If it also reaches every output of the whole function, it is the usual choice. Write the restricted domain beside the formula.
  "no": An output still repeats, so the piece is too big. Make it smaller and test again.
```

## Common mistakes

```quarry-counter
- wrong: After restricting f(x) = x² to x ≥ 0, writing f^{−1}(9) = 3 or −3.
  why: −3 is not in the restricted domain, so the inverse can never hand it back. An inverse function gives one answer, and that answer must be a kept input.
  right: f^{−1}(9) = 3, because 3² = 9 and 3 ≥ 0.
- wrong: Giving x > 0 as the usual restriction of f(x) = x², leaving out 0.
  why: The piece passes the horizontal line test and has an inverse, but the output 0 is lost, because only the input 0 gives it. The range shrinks from y ≥ 0 to y > 0.
  right: 'The usual restriction keeps the turning point: x ≥ 0, and the range stays y ≥ 0.'
- wrong: Restricting every function before finding an inverse, for example cutting f(x) = 2x + 1 down to x ≥ 0.
  why: 'A line that is not flat already passes the horizontal line test. Cutting it throws away outputs for no reason: with x ≥ 0 the outputs below 1 are gone.'
  right: Test first. Restrict only when some horizontal line meets the graph more than once.
- wrong: Trying to repair y = x² by cutting the outputs, for example "keep only y ≥ 0".
  why: The range of x² is already y ≥ 0, so this changes nothing. The trouble is two inputs sharing one output, and that lives on the input side.
  right: 'Cut the inputs: keep x ≥ 0.'
```

## Tips

- Memory cue: cut at the turn, keep one side.
- The cover check: lay your hand over the part of the graph you threw out, then run the horizontal line test on what is still showing.
- The restricted domain is part of the function. f(x) = x² with x ≥ 0 and f(x) = x² with x ≤ 0 share a formula, but they are different functions with different inverses. Write the restriction beside the formula every time.
- Keeping the right side is a convention, not a law. Nothing in the mathematics breaks if you keep the left side, but your inverse would hand back the inputs on the other side of the turn, and your answers would not match anyone who followed the convention. If a problem names a side, use the side it names.
- A fast check on any answer from the inverse: it must lie in the restricted domain. If it does not, you picked the partner that was thrown out.
- The kept piece and its inverse still mirror each other in the line y = x, as every function and its inverse do.

## Reminders

```quarry-remind
- skill: The horizontal line test
  text: 'A function is a one-to-one function when no horizontal line meets its graph more than once. y = x² fails: the line at height 4 meets it at x = −2 and at x = 2.'
- skill: Squaring a negative number
  text: 'A negative times a negative is positive: (−3)² = (−3) × (−3) = 9. That is why −3 and 3 share the output 9.'
- skill: Where a squared expression is smallest
  text: A square is never negative, so it is smallest when the part being squared is 0. (x − 2)² is smallest when x − 2 = 0, which is x = 2, and there it equals 0.
- skill: Domain and range trade places
  text: The domain of f^{−1} is the range of f, and the range of f^{−1} is the domain of f. If f has domain [2, ∞) and range [1, ∞), then f^{−1} has domain [1, ∞) and range [2, ∞).
- skill: Interval notation
  text: '[0, ∞) means every number from 0 up, with 0 included. A square bracket includes the end, a round one leaves it out, and ∞ always gets a round one.'
- skill: Absolute value
  text: '|x| is the distance from x to 0 on the number line, so it is never negative: |−6| = 6 and |6| = 6.'
- skill: Order of operations
  text: 'Work inside the parentheses first, then the power, then add or subtract: (5 − 2)² + 1 = 3² + 1 = 9 + 1 = 10.'
- skill: Solving a one-step equation
  text: 'Undo what was done to x on both sides: x + 4 = 0 becomes x = −4 after subtracting 4 from both sides.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a table with repeated outputs'
  q: The table shows a function p. Two of its outputs appear twice. Which inputs should you keep so that p has an inverse, without losing any output? Then find p^{−1}(7).
  steps:
  - do: 'Say what the question asks in plain words: choose a set of inputs on which no output repeats. Then, for the output 7, find the one kept input that gives it.'
    because: An inverse sends each output back to one input, so the repeats must go first.
  - do: Look along the output row of the first table. The two 7s sit under the inputs −2 and 2. The two 4s sit under −1 and 1. The 3 sits under 0 alone.
    because: Each repeated output marks a pair of inputs that share it, so p is not a one-to-one function yet.
  - do: Find where the outputs turn around. Reading left to right they fall 7, 4, 3 and then climb 4, 7. The turn is at the input 0.
    because: The repeats come from the climb retracing the fall, so the cut belongs at the turn.
  - do: Keep the inputs 0, 1 and 2. Their outputs are 3, 4 and 7.
    because: This keeps the turn and the right side, the usual choice. The three outputs are all different, and 3, 4 and 7 are every output the full table had. Keeping −2, −1 and 0 would also work.
  - do: Find p^{−1}(7). In the kept columns, the output 7 sits under the input 2. So p^{−1}(7) = 2.
    because: The input −2 also gave 7, but it was thrown out, so only 2 remains.
  a: |-
    Keep the inputs 0, 1 and 2.
    p^{−1}(7) = 2.
  check: 'Swap the two rows of the kept table, as you do to read an inverse from a table. The second table shows the result: the new inputs 3, 4 and 7 each have one output, 0, 1 and 2. That is a function, and it sends 7 to 2.'
  visuals:
  - kind: fntable
    params:
      in: x
      out: p(x)
      x:
      - -2
      - -1
      - 0
      - 1
      - 2
      "y":
      - 7
      - 4
      - 3
      - 4
      - 7
      solve: 7
    caption: The output 7 appears twice, under −2 and under 2, so 7 cannot be sent back to one input yet.
  - kind: fntable
    params:
      in: x
      out: p^{−1}(x)
      x:
      - 3
      - 4
      - 7
      "y":
      - 0
      - 1
      - 2
      eval:
      - 7
    caption: 'The kept columns with the rows swapped: each input has one output, and 7 goes to 2.'
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/ladder/rung-1-a-table-with-repeated-outputs
- title: 'Rung 2: the problem names the left side'
  q: Restrict g(x) = |x| to x ≤ 0. Does g have an inverse on that piece? Give the domain and range of g^{−1}, then find g^{−1}(6).
  steps:
  - do: 'Say what the question asks in plain words: the side to keep is given, the left half x ≤ 0. Test that half, trade domain and range, and then, for the output 6, find the kept input that gives it.'
    because: When a problem names the side, you use that side, not the usual right side.
  - do: See why a restriction is needed. On the whole V-shaped graph, g(−6) = |−6| = 6 and g(6) = |6| = 6.
    because: Absolute value is distance from 0, and distance ignores direction, so −6 and 6 share the output 6.
  - do: 'Keep x ≤ 0: the left arm of the V, with its corner at (0, 0). On that arm, moving left always raises the graph.'
    because: A graph that only rises as you move one way never reaches the same height twice, so g is a one-to-one function on this piece.
  - do: 'Find the range of the kept piece: y ≥ 0, written [0, ∞).'
    because: Distances are 0 or more, and the left arm reaches every one of them. The height 6, for example, is reached at x = −6.
  - do: 'Trade places. Domain of g^{−1}: [0, ∞). Range of g^{−1}: (−∞, 0].'
    because: The inverse takes the outputs of g as its inputs and hands back the kept inputs of g, which are 0 or less.
  - do: Find g^{−1}(6). Of the two numbers at distance 6 from 0, only −6 satisfies x ≤ 0. So g^{−1}(6) = −6.
    because: The answer of the inverse must lie in the restricted domain.
  a: |-
    Yes. On x ≤ 0, g is a one-to-one function.
    Domain of g^{−1}: [0, ∞).
    Range of g^{−1}: (−∞, 0].
    g^{−1}(6) = −6.
  check: 'Feed the answer back in: g(−6) = |−6| = 6, the output we started from. Also −6 lies in (−∞, 0], the range of g^{−1}, so it is an allowed answer. The number 6 does not.'
  visual:
    kind: graph
    params:
      fn: abs
      xr:
      - -7
      - 0
      yr:
      - 0
      - 7
      hlines:
      - 6
      points:
      - - -6
        - 6
        - (−6, 6)
      - - 0
        - 0
        - (0, 0)
    caption: 'The left arm of y = |x|: the line at height 6 meets it once, at (−6, 6).'
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/ladder/rung-2-the-problem-names-the-left-side
- title: 'Rung 3: a piece that is too big'
  q: Someone restricts f(x) = x² to −1 ≤ x ≤ 3 and says it now has an inverse. Is that right? If not, repair the restricted domain and give the domain and range of the inverse.
  steps:
  - do: 'Say what the question asks in plain words: do any two inputs between −1 and 3 share an output? If they do, cut the piece down until none do.'
    because: A restricted domain works only if the function is a one-to-one function on all of it.
  - do: 'Try a pair on opposite sides of 0: f(−1) = (−1)² = 1 and f(1) = 1² = 1. Both −1 and 1 lie between −1 and 3.'
    because: The piece reaches past the turning point at 0, so part of the left side is still there to share outputs. The horizontal line at height 1 meets this piece twice, so it fails.
  - do: 'Cut at the turn: keep 0 ≤ x ≤ 3, written [0, 3].'
    because: x² is smallest at x = 0. From 0 to 3 the graph only climbs, so no height is reached twice.
  - do: Find the range of the repaired piece. The lowest output is f(0) = 0 and the highest is f(3) = 9, so the range is 0 ≤ y ≤ 9, written [0, 9].
    because: The piece climbs from (0, 0) to (3, 9) and passes every height in between.
  - do: Compare with the range before the repair. On −1 ≤ x ≤ 3 the lowest output was also 0 and the highest was also 9.
    because: The inputs that were removed, from −1 up to 0, gave outputs between 0 and 1. The inputs from 0 to 1 still give those outputs, so nothing was lost.
  - do: 'Trade places. Domain of f^{−1}: [0, 9]. Range of f^{−1}: [0, 3].'
    because: The domain of the inverse is the range of f, and the range of the inverse is the restricted domain.
  a: |-
    No. The inputs −1 and 1 both give 1.
    Repaired restricted domain: 0 ≤ x ≤ 3, or [0, 3].
    Domain of f^{−1}: [0, 9].
    Range of f^{−1}: [0, 3].
  check: Test one of the removed inputs. f(−[[1|2]]) = (−[[1|2]]) × (−[[1|2]]) = [[1|4]], since the tops multiply to 1 and the bottoms multiply to 4. The kept input [[1|2]] also gives [[1|4]]. So the output [[1|4]] is still reached, and now by one input only.
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - -1
      - 3
      yr:
      - 0
      - 9
      hlines:
      - 1
      points:
      - - -1
        - 1
        - (−1, 1)
      - - 1
        - 1
        - (1, 1)
    caption: On −1 ≤ x ≤ 3 the line at height 1 still meets the graph twice, so this piece is too big.
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/ladder/rung-3-a-piece-that-is-too-big
- title: 'Rung 4: the turn is not at 0'
  q: Let h(x) = (x − 2)² + 1. Find the usual restricted domain, give the domain and range of h^{−1}, and find h^{−1}(10).
  steps:
  - do: 'Say what the question asks in plain words: find where this graph turns, keep the right side, trade domain and range, and then, for the output 10, find the one kept input that gives it.'
    because: The method is the same as for x². Only the place of the turn has moved.
  - do: 'Show that a restriction is needed: h(1) = (1 − 2)² + 1 = (−1)² + 1 = 2, and h(3) = (3 − 2)² + 1 = 1² + 1 = 2.'
    because: The inputs 1 and 3 share the output 2, so h is not a one-to-one function on all x.
  - do: 'Find the turn. Set x − 2 = 0 and add 2 to both sides: x = 2. This finds the one input where the squared part is as small as it can be. Plug it in: h(2) = (2 − 2)² + 1 = 0 + 1 = 1.'
    because: A square is never negative, so its smallest value is 0. That makes (2, 1) the lowest point of the graph, the place where it stops falling and starts climbing.
  - do: Keep x ≥ 2, written [2, ∞).
    because: No side is named, so keep the turn and the right side. From x = 2 on, the graph only climbs.
  - do: 'Find the range of the kept piece: y ≥ 1, written [1, ∞).'
    because: The lowest output is 1, at the turn, and the graph climbs without end from there. The whole graph had the same range.
  - do: 'Trade places. Domain of h^{−1}: [1, ∞). Range of h^{−1}: [2, ∞).'
    because: The inverse takes outputs of h, which are 1 or more, and hands back kept inputs, which are 2 or more.
  - do: Find h^{−1}(10). Look at the table of the kept piece. The output 10 sits under the input 5, so h^{−1}(10) = 5.
    because: h(5) = (5 − 2)² + 1 = 3² + 1 = 9 + 1 = 10, and 5 ≥ 2, so 5 is a kept input.
  a: |-
    Restricted domain: x ≥ 2, or [2, ∞).
    Domain of h^{−1}: [1, ∞).
    Range of h^{−1}: [2, ∞).
    h^{−1}(10) = 5.
  check: On the whole graph, the other input that gives 10 is −1, since h(−1) = (−1 − 2)² + 1 = (−3)² + 1 = 9 + 1 = 10. But −1 is less than 2, so it was thrown out. That leaves 5 as the only kept input with output 10, which agrees with the table.
  visuals:
  - kind: graph
    params:
      fn: square
      h: 2
      k: 1
      xr:
      - -2
      - 6
      yr:
      - 0
      - 12
      hlines:
      - 10
      points:
      - - -1
        - 10
        - (−1, 10)
      - - 2
        - 1
        - (2, 1)
      - - 5
        - 10
        - (5, 10)
    caption: The whole graph turns at (2, 1), and the line at height 10 meets it at x = −1 and at x = 5.
  - kind: fntable
    params:
      in: x
      out: h(x)
      x:
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 1
      - 2
      - 5
      - 10
      - 17
      solve: 10
    caption: On the kept piece the outputs only climb, and 10 points back to the single input 5.
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/ladder/rung-4-the-turn-is-not-at-0
- title: 'Rung 5: a shifted graph, left side kept'
  q: Restrict k(x) = (x − 1)² to x ≤ 1, the left side this time. Give the domain and range of k^{−1} and find k^{−1}(16).
  steps:
  - do: 'Say what the question asks in plain words: the problem names the piece, x ≤ 1. Confirm that it works, trade domain and range, and then, for the output 16, find the kept input that gives it.'
    because: The side is given, so do not switch to the right side out of habit.
  - do: 'Find the turn. Set x − 1 = 0 and add 1 to both sides: x = 1. This finds the input where the squared part is 0, its smallest value. Plug it in: k(1) = (1 − 1)² = 0.'
    because: The named piece ends exactly at the turn, (1, 0). Moving left from there, the graph only climbs, so no output repeats on x ≤ 1.
  - do: 'Find the range of the kept piece: y ≥ 0, written [0, ∞).'
    because: The lowest output is 0, at the turn, and the piece climbs without end as you move left.
  - do: 'Trade places. Domain of k^{−1}: [0, ∞). Range of k^{−1}: (−∞, 1].'
    because: The inverse hands back kept inputs of k, and every kept input is 1 or less.
  - do: Find k^{−1}(16). In the table of the kept piece, the output 16 sits under the input −3. So k^{−1}(16) = −3.
    because: k(−3) = (−3 − 1)² = (−4)² = 16, and −3 ≤ 1, so −3 is a kept input.
  a: |-
    Domain of k^{−1}: [0, ∞).
    Range of k^{−1}: (−∞, 1].
    k^{−1}(16) = −3.
  check: The whole graph also reaches 16 at x = 5, since k(5) = (5 − 1)² = 4² = 16. But 5 > 1, so 5 is outside the restricted domain. The answer has to lie in (−∞, 1], the range of k^{−1}, and −3 does.
  visual:
    kind: fntable
    params:
      in: x
      out: k(x)
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      "y":
      - 16
      - 9
      - 4
      - 1
      - 0
      solve: 16
    caption: 'The kept piece x ≤ 1: no output repeats, and 16 points back to the single input −3.'
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/ladder/rung-5-a-shifted-graph-left-side-kept
- title: 'Rung 6: decide whether a restriction is needed at all'
  q: 'Two functions: a(x) = x³ and b(x) = (x + 4)² − 5. Decide for each whether it needs a restricted domain. For any that does, give the usual one and the domain and range of the inverse.'
  steps:
  - do: 'Say what the question asks in plain words: for each function, find out whether two inputs can share an output. Restrict only the one where they can.'
    because: A restriction repairs a failed horizontal line test. A function that passes needs no repair.
  - do: 'Test a. Try a pair of opposites: a(−2) = (−2) × (−2) × (−2) = −8 and a(2) = 2 × 2 × 2 = 8. The outputs differ. The graph of x³ climbs the whole way from left to right.'
    because: A negative number cubed stays negative and a positive one stays positive, and a bigger input always gives a bigger cube. So a passes the horizontal line test and needs no restriction.
  - do: Test b. b(−5) = (−5 + 4)² − 5 = (−1)² − 5 = −4, and b(−3) = (−3 + 4)² − 5 = 1² − 5 = −4.
    because: The inputs −5 and −3 share the output −4, so b fails the horizontal line test and needs a restricted domain.
  - do: 'Find the turn of b. Set x + 4 = 0 and subtract 4 from both sides: x = −4. This finds the input where the squared part is 0, its smallest value. Plug it in: b(−4) = (−4 + 4)² − 5 = 0 − 5 = −5.'
    because: The lowest point of the graph is (−4, −5). The shared outputs come from the two sides of that point.
  - do: Keep x ≥ −4, written [−4, ∞).
    because: No side is named, so keep the turn and the right side, where the graph only climbs.
  - do: 'Find the range of the kept piece: y ≥ −5, written [−5, ∞).'
    because: The lowest output is −5, at the turn, and the graph climbs without end from there.
  - do: 'Trade places. Domain of b^{−1}: [−5, ∞). Range of b^{−1}: [−4, ∞).'
    because: The domain of the inverse is the range of b, and the range of the inverse is the restricted domain.
  a: |-
    a(x) = x³ needs no restriction. It is already a one-to-one function.
    b needs one. Usual restricted domain: x ≥ −4, or [−4, ∞).
    Domain of b^{−1}: [−5, ∞).
    Range of b^{−1}: [−4, ∞).
  check: Look at the table of the kept piece of b. The output row reads −5, −4, −1, 4, 11. It only climbs, so no output appears twice. The output −4 now comes from −3 alone, because −5 lies left of −4 and was thrown out.
  visuals:
  - kind: graph
    params:
      fn: square
      h: -4
      k: -5
      xr:
      - -8
      - 0
      yr:
      - -6
      - 6
      hlines:
      - -4
      points:
      - - -5
        - -4
        - (−5, −4)
      - - -4
        - -5
        - (−4, −5)
      - - -3
        - -4
        - (−3, −4)
    caption: The whole graph of b turns at (−4, −5), and the line at height −4 meets it on both sides of the turn.
  - kind: fntable
    params:
      in: x
      out: b(x)
      x:
      - -4
      - -3
      - -2
      - -1
      - 0
      "y":
      - -5
      - -4
      - -1
      - 4
      - 11
    caption: On the kept piece x ≥ −4 the outputs only climb, so none repeats.
  id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/ladder/rung-6-decide-whether-a-restriction-is-needed-at-all
```

## Flash cards

```quarry-flash
- id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/flash/why-can-f-x-x2-not
  q: Why can f(x) = x² not be undone while it keeps all of its inputs?
  a: 'Two different inputs share one output: −3 and 3 both give 9. An inverse may send 9 back to only one input. It is like a road sign that says "five miles from town" without saying which side.'
- id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/flash/for-f-x-x-2-2
  q: For f(x) = (x − 2)², where does the graph turn around, and which restricted domain do you usually keep?
  a: |-
    The turn is where the part being squared equals 0, so x = 2.
    Keep the turning point and the right side: x ≥ 2.
- id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/flash/with-f-x-x2-x
  q: With f(x) = x², x ≥ 0, what is f^{−1}(9)?
  a: "3 only. The input −3 was removed by the restricted domain, so the answer is not \"3 or −3\"."
- id: college-algebra/inverse-functions/restricting-a-domain-so-an-inverse-exists/flash/after-you-restrict-the-domain-of
  q: After you restrict the domain of f, what are the domain and the range of f^{−1}?
  a: |-
    They trade places.
    The domain of f^{−1} is the range of f.
    The range of f^{−1} is the restricted domain.
```
