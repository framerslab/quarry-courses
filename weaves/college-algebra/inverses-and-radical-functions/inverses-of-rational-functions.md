---
id: dda7194c-c57b-5c6e-9285-edcf97eb0b2c
slug: inverses-of-rational-functions
title: Inverses of rational functions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverses of rational functions

## In plain words

A rational function is a fraction whose top and bottom are polynomials. This lesson works with the kind [[ax + b|cx + d]] that has x in the bottom and does not cancel down to a constant, such as [[2x + 1|x − 3]]. Picture a machine that uses your number twice, once upstairs and once downstairs, then divides. To run it backward you swap x and y and solve for y, as you did before. The new problem: after the swap, y sits in two places. It is like one pair of socks left in two drawers. Bring them into one drawer first. Here that means: move every term with y to one side, pull y out as a common factor, then divide. The machine has one number it cannot take in and one number it never gives out. The inverse function trades those two numbers.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: 7
  h: 3
  k: 2
  xr:
  - -7
  - 13
  yr:
  - -8
  - 12
  marks:
  - asymptotes
  points:
  - - 4
    - 9
    - (4, 9)
  - - 10
    - 3
    - (10, 3)
caption: The graph of f(x) = [[2x + 1|x − 3]] never touches the dashed line x = 3 (the input it cannot take) or the dashed line y = 2 (the output it never gives).
```

![The graph of y = 7/(x − 3) + 2 for x from −7 to 13, with the asymptotes marked.](./assets/diagrams/inverses-of-rational-functions-picture-1.svg)

## Why it works

The inverse function answers one question: which input produced this output. Swapping x and y writes that question down, and solving for y answers it. Factoring is needed because xy − 2y holds y twice, and no single division can free a letter that appears twice. Written as y(x − 2), y appears once, times a bracket, and division undoes that. Domain and range trade because every pair (input, output) of f, read backward, is a pair of the inverse. So the inputs f accepts are the outputs its inverse returns, and the other way around.

## The rule

For f(x) = [[ax + b|cx + d]] with c ≠ 0 and ad − bc ≠ 0, swap and solve gives f⁻¹(x) = [[−dx + b|cx − a]]. Domain of f: x ≠ −[[d|c]]. Range of f: y ≠ [[a|c]]. Domain of f⁻¹ = range of f. Range of f⁻¹ = domain of f.

## How to do it

1. Find the input f cannot take: set the bottom of f equal to 0 and solve. Leave that number out of the domain of f.
2. Write y in place of f(x).
3. Swap x and y everywhere.
4. Multiply both sides by the whole bottom, written in brackets, so the fraction disappears.
5. Distribute to remove the brackets.
6. Gather: move every term that contains y to one side and every term without y to the other side.
7. Factor y out of the side that holds it, so y appears once, times a bracket.
8. Divide both sides by that bracket. Rename y as f⁻¹(x).
9. Find the input f⁻¹ cannot take: set the bottom of f⁻¹ equal to 0 and solve. That number is left out of the domain of f⁻¹ and out of the range of f.
10. Trade: the range of f⁻¹ is the domain of f from step 1.
11. Check with one number: pick an input, run f, feed the output to f⁻¹, and confirm you get the input back.

## Table

```quarry-table
head:
- Function
- Input it cannot take
- Output it never gives
rows:
- - f(x) = [[2x + 1|x − 3]]
  - "3"
  - "2"
- - f⁻¹(x) = [[3x + 1|x − 2]]
  - "2"
  - "3"
```

## Worked example

```quarry-example
title: Inverse of a line over a line, with domain and range
q: Find the inverse function of f(x) = [[2x + 1|x − 3]]. Then give the domain and range of f and of f⁻¹.
steps:
- do: Say what the question asks. f takes an input x and gives an output. The inverse function takes that output and hands back the input. Find its formula, then list which numbers each function takes in (domain) and gives out (range).
  because: 'Knowing the goal in plain words tells you when you are finished: one formula and four sets of numbers.'
- do: 'Find the input f cannot take. Set the bottom equal to 0: x − 3 = 0, so x = 3. Domain of f: x ≠ 3.'
  because: 'This step finds the one input that would put 0 in the bottom, so we can throw it out. Plug it in to see: [[2(3) + 1|3 − 3]] = [[7|0]], which has no value.'
- do: 'Write y for f(x): y = [[2x + 1|x − 3]].'
  because: y is a shorter name for the output, and it makes the swap possible to write.
- do: 'Swap x and y: x = [[2y + 1|y − 3]].'
  because: The inverse function trades the jobs of input and output. After the swap, x is the old output and y is the old input we want back.
- do: 'Multiply both sides by (y − 3): x(y − 3) = 2y + 1.'
  because: y is trapped in a bottom. Multiplying a fraction by its own bottom leaves only the top, so the fraction disappears. The brackets make x multiply the whole bottom.
- do: 'Distribute on the left: xy − 3x = 2y + 1.'
  because: 'x multiplies both things inside the brackets: x · y and x · (−3).'
- do: 'Gather the y terms. Subtract 2y from both sides, then add 3x to both sides: xy − 2y = 3x + 1.'
  because: y sits in two terms, xy and 2y. Put both on the left and everything without y on the right, so y can be pulled out.
- do: 'Factor y out of the left side: y(x − 2) = 3x + 1.'
  because: 'Both left terms contain y: xy = y · x and 2y = y · 2. Check by distributing back: y(x − 2) = xy − 2y.'
- do: 'Divide both sides by (x − 2): y = [[3x + 1|x − 2]].'
  because: y is now multiplied by one bracket, and division undoes multiplication. The division is allowed only when x − 2 is not 0, which is where the next restriction comes from.
- do: 'Rename y: f⁻¹(x) = [[3x + 1|x − 2]].'
  because: The y we solved for is the old input written in terms of the old output. That is the inverse function.
- do: 'Find the input f⁻¹ cannot take. Set its bottom equal to 0: x − 2 = 0, so x = 2. Domain of f⁻¹: x ≠ 2.'
  because: 'This finds the one input that would put 0 in the bottom of the inverse. Plug it in to see: [[3(2) + 1|2 − 2]] = [[7|0]], which has no value.'
- do: 'Trade the sets. Range of f = domain of f⁻¹: y ≠ 2. Range of f⁻¹ = domain of f: y ≠ 3.'
  because: The outputs of f are exactly the inputs of f⁻¹, and the outputs of f⁻¹ are exactly the inputs of f.
a: |-
  f⁻¹(x) = [[3x + 1|x − 2]]
  Domain of f: x ≠ 3, or (−∞, 3) ∪ (3, ∞)
  Range of f: y ≠ 2, or (−∞, 2) ∪ (2, ∞)
  Domain of f⁻¹: x ≠ 2, or (−∞, 2) ∪ (2, ∞)
  Range of f⁻¹: y ≠ 3, or (−∞, 3) ∪ (3, ∞)
check: 'Run a number through both machines. f(4) = [[2(4) + 1|4 − 3]] = [[9|1]] = 9. Then f⁻¹(9) = [[3(9) + 1|9 − 2]] = [[28|7]] = 4, the input we started with. A second pair: f(10) = [[21|7]] = 3 and f⁻¹(3) = [[10|1]] = 10. For the range, ask f for the output 2 directly: [[2x + 1|x − 3]] = 2 means 2x + 1 = 2x − 6, so 1 = −6, which is false. No input gives 2, as claimed.'
visuals:
- kind: balance
  params:
    left: x(y − 3)
    right: "2y + 1"
  caption: After multiplying by the bottom, the fraction is gone and y sits on both pans, so the next job is to gather it on one side.
- kind: number_line
  params:
    pieces:
    - - null
      - 3
      - false
      - false
    - - 3
      - null
      - false
      - false
  caption: The domain of f is every number except 3, shown as an open dot at 3.
- kind: number_line
  params:
    pieces:
    - - null
      - 2
      - false
      - false
    - - 2
      - null
      - false
      - false
  caption: The domain of f⁻¹ is every number except 2, which is also the range of f.
id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/example
```

## The trap

After the fraction is cleared, y sits in two terms on opposite sides, as in xy − 3x = 2y + 1. The common mistake is to divide right away and write y = [[2y + 3x + 1|x]]. That is not solved, because y is still on the right. Gather every y term on one side first, factor y out, and only then divide.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'The graph of f(x) = [[2x + 1|x − 3]] has two dashed guide lines it never touches: an up-and-down line at x = 3, the input f cannot take, and a level line at y = 2, the output f never gives. The graph shown here is the inverse function f⁻¹(x) = [[3x + 1|x − 2]]. It has the same two numbers with their jobs traded: the up-and-down line is at x = 2 and the level line is at y = 3. The points trade too: (4, 9) on f becomes (9, 4) here.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 7
      h: 2
      k: 3
      xr:
      - -8
      - 12
      yr:
      - -7
      - 13
      marks:
      - asymptotes
      points:
      - - 9
        - 4
        - (9, 4)
      - - 3
        - 10
        - (3, 10)
    caption: The inverse function never touches x = 2 or y = 3, the two left-out numbers of f with their jobs traded.
- label: With small numbers
  text: 'The table lists four inputs of f(x) = [[2x + 1|x − 3]] and their outputs. Read a column from top to bottom and you are running f: 4 goes in, 9 comes out. Read the same column from bottom to top and you are running the inverse function: 9 goes in, 4 comes out. The formula agrees: f⁻¹(9) = [[3(9) + 1|9 − 2]] = [[28|7]] = 4. However long you make this table, 3 can never appear in the input row and 2 can never appear in the output row. The 3 you see in the output row is allowed: 3 is a fine output, only a forbidden input.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -4
      - 2
      - 4
      - 10
      "y":
      - 1
      - -5
      - 9
      - 3
      eval:
      - 4
    caption: 'Top to bottom is f, bottom to top is the inverse function: the column under 4 says f(4) = 9 and f⁻¹(9) = 4.'
- label: Why it must be true
  text: 'Ask f to produce the output 2: [[2x + 1|x − 3]] = 2. Multiply both sides by (x − 3): 2x + 1 = 2x − 6. Subtract 2x from both sides: 1 = −6. That is false, so no input gives 2. The inverse function takes outputs of f as its inputs, so it has nothing to hand back for 2. Its formula agrees: the bottom x − 2 is zero at x = 2.'
- label: As a rule of thumb
  text: Swap, clear, gather, factor, divide. Swap x and y. Clear the fraction by multiplying by the bottom. Gather the y terms on one side. Factor y out. Divide by the bracket. Then read each function's forbidden input from its own bottom, and hand that number to the other function as its missing output.
  visual:
    kind: note
    params:
      lines:
      - 'Swap: x = [[2y + 1|y − 3]]'
      - 'Clear: x(y − 3) = 2y + 1'
      - 'Gather: xy − 2y = 3x + 1'
      - 'Factor: y(x − 2) = 3x + 1'
      - 'Divide: y = [[3x + 1|x − 2]]'
    caption: Five verbs, one line each, take you from the swapped equation to the inverse function.
```

## Ways to say and write it

```quarry-forms
words: f inverse of x equals three x plus one, over x minus two.
sentence: The inverse function of f(x) = [[2x + 1|x − 3]] is f⁻¹(x) = [[3x + 1|x − 2]], and the number each one cannot take in is the number the other never gives out.
math:
- f(x) = [[2x + 1|x − 3]]
- f⁻¹(x) = [[3x + 1|x − 2]]
- 'Domain of f = range of f⁻¹: x ≠ 3, (−∞, 3) ∪ (3, ∞), {x | x ≠ 3}'
- 'Range of f = domain of f⁻¹: y ≠ 2, (−∞, 2) ∪ (2, ∞), {y | y ≠ 2}'
analogy: A one-way street with one closed entrance and one closed exit. Drive it in reverse and the closed entrance becomes the closed exit.
visual:
  kind: note
  params:
    lines:
    - f(x) = [[2x + 1|x − 3]]
    - f⁻¹(x) = [[3x + 1|x − 2]]
    - 'f: in ≠ 3, out ≠ 2'
    - 'f⁻¹: in ≠ 2, out ≠ 3'
  caption: The two left-out numbers, 3 and 2, trade jobs when you pass from f to its inverse function.
```

## Strategy

```quarry-strategy
title: Inverting a rational function and matching domain and range
steps:
- Set the bottom of f equal to 0 and solve. Leave that input out of the domain of f.
- Write y for f(x), then swap x and y.
- 'Clear the fraction: multiply both sides by the bottom, in brackets, and distribute.'
- Gather every y term on one side and everything else on the other.
- Factor y out, then divide by the bracket. Name the result f⁻¹(x).
- Set the bottom of f⁻¹ equal to 0 and solve. Leave that input out of the domain of f⁻¹.
- 'Trade: range of f = domain of f⁻¹, and range of f⁻¹ = domain of f.'
- Check one number through f and back through f⁻¹.
flow:
- ask: After the swap, is y in the bottom of a fraction?
  "yes": Multiply both sides by the whole bottom, in brackets, then distribute.
  "no": Go on.
- ask: Is y in more than one term?
  "yes": Move every y term to one side and everything else to the other, then factor y out.
  "no": Move the terms without y to the other side.
- ask: Is y multiplied by a bracket or a number?
  "yes": Divide both sides by it. The result is f⁻¹(x).
  "no": y is alone. The solving is done.
- ask: Does your f⁻¹ have x in a bottom?
  "yes": Set that bottom = 0 and solve. Leave that x out of the domain of f⁻¹. The same number is left out of the range of f.
  "no": Recheck the algebra. When f has x in its bottom, its inverse has x in a bottom too.
```

## Common mistakes

```quarry-counter
- wrong: 'Flipping the fraction: f⁻¹(x) = [[x − 3|2x + 1]].'
  why: 'Turning a fraction upside down gives 1 divided by f(x), which is a different thing from undoing f. Test it: f(4) = 9, but [[9 − 3|2(9) + 1]] = [[6|19]], which is not 4.'
  right: 'Swap x and y and solve: f⁻¹(x) = [[3x + 1|x − 2]]. Then f⁻¹(9) = [[28|7]] = 4.'
- wrong: Saying the domain of f⁻¹ is x ≠ 3 because the domain of f is x ≠ 3.
  why: 'Each function has its own bottom. The inverse accepts 3 without trouble: f⁻¹(3) = [[3(3) + 1|3 − 2]] = [[10|1]] = 10. Its bottom is x − 2, which is zero at 2.'
  right: 'Domain of f⁻¹: x ≠ 2. The number 3 moves to the range of f⁻¹: y ≠ 3.'
- wrong: Factoring xy − y as y(x) or as y(x − 0), dropping the second term.
  why: 'The lone y is y · 1. Pulling y out leaves a 1 behind. Distribute to test: y(x) = xy, which has lost the − y.'
  right: 'xy − y = y(x − 1). Distribute back: y · x − y · 1 = xy − y.'
- wrong: Looking for the inverse of f(x) = [[2x + 4|x + 2]] by swap and solve.
  why: The rule does not apply. The top is 2 times the bottom, since 2(x + 2) = 2x + 4, so the fraction equals 2 for every allowed x. Many inputs share one output, so this is not a one-to-one function. Here ad − bc = 2 · 2 − 4 · 1 = 0, the case the rule excludes.
  right: This function has no inverse function. Before inverting, glance at whether the top is a multiple of the bottom.
```

## Tips

- Five verbs carry the whole method: swap, clear, gather, factor, divide.
- A ten-second check, not something to memorize: compare f(x) = [[ax + b|cx + d]] with your answer. The two corner numbers a and d should have traded places and changed sign, while b and c stayed put. For [[2x + 1|x − 3]]: 2 and −3 trade and flip sign, giving [[3x + 1|x − 2]].
- Do not memorize the formula in the rule. Swap and solve rebuilds it every time, and the steps are the skill.
- Shortcut for the output f never gives: divide the number in front of x on top by the number in front of x on the bottom. For [[2x + 1|x − 3]] that is [[2|1]] = 2. If the top has no x, the missing output is 0.
- For a check with whole numbers, pick the input that makes the bottom equal 1. For x − 3 that is x = 4.
- No cut is needed here. Swap and solve gives exactly one y for each x, so each output comes from one input. Unlike a parabola, there is no sign to choose.
- Always write the bottom in brackets when you multiply by it: x(y − 3), never xy − 3.

## Reminders

```quarry-remind
- skill: The name f⁻¹
  text: 'f⁻¹ is the name of the inverse function. The small −1 is not a power: f⁻¹(x) does not mean [[1|f(x)]].'
- skill: Zero in the bottom
  text: 'A fraction with 0 in the bottom has no value, so any input that makes the bottom 0 is left out of the domain: for [[5|x − 4]], leave out x = 4.'
- skill: Clearing a fraction
  text: 'Multiplying a fraction by its own bottom leaves only the top: [[6|2]] · 2 = 6, and [[6|y − 1]] · (y − 1) = 6.'
- skill: Distributing
  text: 'The number or letter outside multiplies every term inside: x(y − 3) = xy − 3x.'
- skill: Moving a term
  text: 'Do the same thing to both sides. To move 2y off the right of xy = 2y + 1, subtract 2y from both sides: xy − 2y = 1.'
- skill: Factoring out a common letter
  text: 'If every term on a side contains y, write y once outside brackets: xy − 2y = y(x − 2). Distribute back to check.'
- skill: Writing every number except one
  text: 'x ≠ 3 in interval notation is (−∞, 3) ∪ (3, ∞): everything left of 3, joined with everything right of 3.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: x only in the bottom'
  q: Find the inverse function of f(x) = [[6|x − 1]], with the domain and range of both functions.
  steps:
  - do: 'Say what the question asks: a formula that turns each output of f back into its input, plus the numbers each function leaves out.'
    because: The goal in plain words tells you what a finished answer contains.
  - do: 'Set the bottom equal to 0: x − 1 = 0, so x = 1. Domain of f: x ≠ 1.'
    because: 'This finds the one input that would put 0 in the bottom. Plug it in: [[6|1 − 1]] = [[6|0]], which has no value.'
  - do: 'Write y = [[6|x − 1]], then swap: x = [[6|y − 1]].'
    because: Swapping makes x the old output and y the old input we want to recover.
  - do: 'Multiply both sides by (y − 1): x(y − 1) = 6.'
    because: Multiplying by the bottom removes the fraction and frees y.
  - do: 'Distribute: xy − x = 6.'
    because: x multiplies both y and −1.
  - do: 'Add x to both sides: xy = x + 6.'
    because: y is in only one term, so there is nothing to gather. Move the term without y away from it.
  - do: 'Divide both sides by x: y = [[x + 6|x]]. So f⁻¹(x) = [[x + 6|x]].'
    because: y was multiplied by x, and division undoes that.
  - do: 'Set the bottom of f⁻¹ equal to 0: x = 0. Domain of f⁻¹: x ≠ 0. Trade: range of f is y ≠ 0, and range of f⁻¹ is y ≠ 1.'
    because: 'This finds the one input the inverse cannot take: [[0 + 6|0]] = [[6|0]] has no value. It makes sense that f never gives 0, since a fraction with 6 on top is never 0.'
  a: |-
    f⁻¹(x) = [[x + 6|x]]
    f: domain x ≠ 1, range y ≠ 0
    f⁻¹: domain x ≠ 0, range y ≠ 1
  check: f(4) = [[6|4 − 1]] = [[6|3]] = 2. Then f⁻¹(2) = [[2 + 6|2]] = [[8|2]] = 4, the input we started with.
  visual:
    kind: graph
    params:
      fn: recip
      a: 6
      h: 1
      k: 0
      xr:
      - -7
      - 9
      yr:
      - -8
      - 8
      marks:
      - asymptotes
      points:
      - - 4
        - 2
        - (4, 2)
    caption: The graph of f(x) = [[6|x − 1]] never touches x = 1 or y = 0, the input and output it leaves out.
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/ladder/rung-1-x-only-in-the-bottom
- title: 'Rung 2: x on top and bottom, so y must be gathered'
  q: Find the inverse function of f(x) = [[x + 5|x − 2]], with the domain and range of both functions.
  steps:
  - do: 'Say what the question asks: the function that undoes f, and the numbers each one leaves out.'
    because: Same goal as before. The new feature is x in two places.
  - do: 'Set the bottom equal to 0: x − 2 = 0, so x = 2. Domain of f: x ≠ 2.'
    because: 'This finds the input that would put 0 in the bottom: [[2 + 5|2 − 2]] = [[7|0]], which has no value.'
  - do: 'Write y = [[x + 5|x − 2]], then swap: x = [[y + 5|y − 2]].'
    because: The swap trades input and output.
  - do: 'Multiply both sides by (y − 2): x(y − 2) = y + 5.'
    because: This clears the fraction.
  - do: 'Distribute: xy − 2x = y + 5.'
    because: x multiplies both y and −2.
  - do: 'Subtract y from both sides, then add 2x to both sides: xy − y = 2x + 5.'
    because: y is in two terms, xy and y. Gather them on the left and send everything else to the right.
  - do: 'Factor y out: y(x − 1) = 2x + 5.'
    because: 'xy = y · x and y = y · 1, so a 1 stays in the bracket. Distribute back to check: y · x − y · 1 = xy − y.'
  - do: 'Divide by (x − 1): y = [[2x + 5|x − 1]]. So f⁻¹(x) = [[2x + 5|x − 1]].'
    because: Division undoes the multiplication by the bracket.
  - do: 'Set the bottom of f⁻¹ equal to 0: x − 1 = 0, so x = 1. Domain of f⁻¹: x ≠ 1. Trade: range of f is y ≠ 1, and range of f⁻¹ is y ≠ 2.'
    because: 'This finds the input the inverse cannot take: [[2(1) + 5|1 − 1]] = [[7|0]] has no value. Each function''s left-out input is the other''s left-out output.'
  a: |-
    f⁻¹(x) = [[2x + 5|x − 1]]
    f: domain x ≠ 2, range y ≠ 1
    f⁻¹: domain x ≠ 1, range y ≠ 2
  check: f(3) = [[3 + 5|3 − 2]] = [[8|1]] = 8. Then f⁻¹(8) = [[2(8) + 5|8 − 1]] = [[21|7]] = 3, the input we started with.
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/ladder/rung-2-x-on-top-and-bottom-so-y-must-be-gathered
- title: 'Rung 3: a number in front of x in the bottom'
  q: Find the inverse function of f(x) = [[3x − 2|2x + 1]], with the domain and range of both functions.
  steps:
  - do: 'Say what the question asks: the function that undoes f, and the numbers each one leaves out. Expect fractions among those numbers.'
    because: The 2 in front of x in the bottom means the forbidden input will not be a whole number.
  - do: 'Set the bottom equal to 0: 2x + 1 = 0, so 2x = −1 and x = −[[1|2]]. Domain of f: x ≠ −[[1|2]].'
    because: 'This finds the input that makes the bottom 0. Plug it in: 2(−[[1|2]]) + 1 = −1 + 1 = 0.'
  - do: 'Write y = [[3x − 2|2x + 1]], then swap: x = [[3y − 2|2y + 1]].'
    because: The swap trades input and output.
  - do: 'Multiply both sides by (2y + 1): x(2y + 1) = 3y − 2.'
    because: This clears the fraction.
  - do: 'Distribute: 2xy + x = 3y − 2.'
    because: x multiplies both 2y and 1.
  - do: 'Subtract 3y from both sides, then subtract x from both sides: 2xy − 3y = −x − 2.'
    because: The y terms are 2xy and 3y. Gather them on the left. The x that has no y moves to the right.
  - do: 'Factor y out: y(2x − 3) = −x − 2.'
    because: "2xy = y · 2x and 3y = y · 3. Distribute back to check: y · 2x − y · 3 = 2xy − 3y."
  - do: 'Divide by (2x − 3): y = [[−x − 2|2x − 3]]. So f⁻¹(x) = [[−x − 2|2x − 3]].'
    because: Division undoes the multiplication by the bracket.
  - do: 'Set the bottom of f⁻¹ equal to 0: 2x − 3 = 0, so 2x = 3 and x = [[3|2]]. Domain of f⁻¹: x ≠ [[3|2]]. Trade: range of f is y ≠ [[3|2]], and range of f⁻¹ is y ≠ −[[1|2]].'
    because: 'This finds the input the inverse cannot take. Plug it in: 2([[3|2]]) − 3 = 3 − 3 = 0 in the bottom.'
  a: |-
    f⁻¹(x) = [[−x − 2|2x − 3]], which can also be written [[x + 2|3 − 2x]] by multiplying top and bottom by −1
    f: domain x ≠ −[[1|2]], range y ≠ [[3|2]]
    f⁻¹: domain x ≠ [[3|2]], range y ≠ −[[1|2]]
  check: 'f(−1) = [[3(−1) − 2|2(−1) + 1]] = [[−5|−1]] = 5. Then f⁻¹(5) = [[−5 − 2|2(5) − 3]] = [[−7|7]] = −1, the input we started with. The shortcut agrees on the range: the numbers in front of x are 3 on top and 2 on the bottom, and [[3|2]] is the missing output.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -0.5
        - false
        - false
      - - -0.5
        - null
        - false
        - false
    caption: The domain of f is every number except −[[1|2]], the one input that makes 2x + 1 equal 0.
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/ladder/rung-3-a-number-in-front-of-x-in-the-bottom
- title: 'Rung 4: a negative x term on top'
  q: Find the inverse function of f(x) = [[5 − 2x|x + 4]], with the domain and range of both functions.
  steps:
  - do: 'Say what the question asks: the function that undoes f, and the numbers each one leaves out. Watch the signs when gathering.'
    because: The −2x on top turns into −2y after the swap, and it will change sign when it crosses the equals sign.
  - do: 'Set the bottom equal to 0: x + 4 = 0, so x = −4. Domain of f: x ≠ −4.'
    because: 'This finds the input that would put 0 in the bottom: [[5 − 2(−4)|−4 + 4]] = [[13|0]], which has no value.'
  - do: 'Write y = [[5 − 2x|x + 4]], then swap: x = [[5 − 2y|y + 4]].'
    because: The swap trades input and output.
  - do: 'Multiply both sides by (y + 4): x(y + 4) = 5 − 2y.'
    because: This clears the fraction.
  - do: 'Distribute: xy + 4x = 5 − 2y.'
    because: x multiplies both y and 4.
  - do: 'Add 2y to both sides, then subtract 4x from both sides: xy + 2y = 5 − 4x.'
    because: The y terms are xy and −2y. Adding 2y to both sides brings it to the left as + 2y.
  - do: 'Factor y out: y(x + 2) = 5 − 4x.'
    because: 'xy = y · x and 2y = y · 2. Distribute back to check: y · x + y · 2 = xy + 2y.'
  - do: 'Divide by (x + 2): y = [[5 − 4x|x + 2]]. So f⁻¹(x) = [[5 − 4x|x + 2]].'
    because: Division undoes the multiplication by the bracket.
  - do: 'Set the bottom of f⁻¹ equal to 0: x + 2 = 0, so x = −2. Domain of f⁻¹: x ≠ −2. Trade: range of f is y ≠ −2, and range of f⁻¹ is y ≠ −4.'
    because: 'This finds the input the inverse cannot take: [[5 − 4(−2)|−2 + 2]] = [[13|0]] has no value.'
  a: |-
    f⁻¹(x) = [[5 − 4x|x + 2]]
    f: domain x ≠ −4, range y ≠ −2
    f⁻¹: domain x ≠ −2, range y ≠ −4
  check: f(−3) = [[5 − 2(−3)|−3 + 4]] = [[11|1]] = 11. Then f⁻¹(11) = [[5 − 4(11)|11 + 2]] = [[−39|13]] = −3, the input we started with.
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/ladder/rung-4-a-negative-x-term-on-top
- title: 'Rung 5: using the inverse to find a range'
  q: Find the range of g(x) = [[4x − 1|2x + 6]].
  steps:
  - do: Say what the question asks. The range is the set of all outputs of g. Outputs are hard to read from a formula, but the outputs of g are the inputs of its inverse function, and inputs can be read from a bottom. So find the inverse and take its domain.
    because: Range of g = domain of g⁻¹. A domain question is one you already know how to answer.
  - do: 'Write y = [[4x − 1|2x + 6]], then swap: x = [[4y − 1|2y + 6]].'
    because: The swap trades input and output.
  - do: 'Multiply both sides by (2y + 6): x(2y + 6) = 4y − 1.'
    because: This clears the fraction.
  - do: 'Distribute: 2xy + 6x = 4y − 1.'
    because: x multiplies both 2y and 6.
  - do: 'Subtract 4y from both sides, then subtract 6x from both sides: 2xy − 4y = −6x − 1.'
    because: The y terms are 2xy and 4y. Gather them on the left and send the rest to the right.
  - do: 'Factor y out: y(2x − 4) = −6x − 1.'
    because: "2xy = y · 2x and 4y = y · 4. Distribute back to check: y · 2x − y · 4 = 2xy − 4y."
  - do: 'Divide by (2x − 4): y = [[−6x − 1|2x − 4]]. So g⁻¹(x) = [[−6x − 1|2x − 4]].'
    because: Division undoes the multiplication by the bracket.
  - do: 'Set the bottom of g⁻¹ equal to 0: 2x − 4 = 0, so 2x = 4 and x = 2. Domain of g⁻¹: x ≠ 2. So the range of g is y ≠ 2.'
    because: 'This finds the one input the inverse cannot take. Plug it in: 2(2) − 4 = 0 in the bottom. That input of g⁻¹ is the one output g never gives.'
  a: |-
    Range of g: every real number except 2
    In interval notation: (−∞, 2) ∪ (2, ∞)
  check: 'Ask g for the output 2 directly: [[4x − 1|2x + 6]] = 2 means 4x − 1 = 2(2x + 6) = 4x + 12, so −1 = 12, which is false. No input gives 2. Another output, such as 1, can be reached: 4x − 1 = 2x + 6 gives 2x = 7, so x = [[7|2]], and g([[7|2]]) = [[14 − 1|7 + 6]] = [[13|13]] = 1. The shortcut agrees: [[4|2]] = 2.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
    caption: The range of g is every number except 2, shown as an open dot at 2.
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/ladder/rung-5-using-the-inverse-to-find-a-range
- title: 'Rung 6: the gotcha, a function that is its own inverse'
  q: Find the inverse function of f(x) = [[x + 5|x − 1]], with the domain and range of both functions.
  steps:
  - do: 'Say what the question asks: the function that undoes f, and the numbers each one leaves out.'
    because: Same goal. The surprise comes at the end.
  - do: 'Set the bottom equal to 0: x − 1 = 0, so x = 1. Domain of f: x ≠ 1.'
    because: 'This finds the input that would put 0 in the bottom: [[1 + 5|1 − 1]] = [[6|0]], which has no value.'
  - do: 'Write y = [[x + 5|x − 1]], then swap: x = [[y + 5|y − 1]].'
    because: The swap trades input and output.
  - do: 'Multiply both sides by (y − 1) and distribute: xy − x = y + 5.'
    because: Clearing the fraction gives x(y − 1) = y + 5, and x multiplies both y and −1.
  - do: 'Subtract y from both sides, then add x to both sides: xy − y = x + 5.'
    because: Gather the y terms, xy and y, on the left.
  - do: 'Factor y out: y(x − 1) = x + 5.'
    because: 'xy = y · x and y = y · 1. Distribute back to check: xy − y.'
  - do: 'Divide by (x − 1): y = [[x + 5|x − 1]]. So f⁻¹(x) = [[x + 5|x − 1]].'
    because: Division undoes the multiplication by the bracket.
  - do: 'Notice that f⁻¹ has the same formula as f. Nothing went wrong. Domain of f⁻¹: x ≠ 1. Range of f: y ≠ 1. Range of f⁻¹: y ≠ 1.'
    because: 'Some functions undo themselves. Here the forbidden input and the missing output are both 1, so trading them changes nothing. The corner check agrees: 1 and −1 trade places and change sign, which gives 1 and −1 again.'
  a: |-
    f⁻¹(x) = [[x + 5|x − 1]], the same formula as f
    f: domain x ≠ 1, range y ≠ 1
    f⁻¹: domain x ≠ 1, range y ≠ 1
  check: 'f(2) = [[2 + 5|2 − 1]] = [[7|1]] = 7. Then f⁻¹(7) = [[7 + 5|7 − 1]] = [[12|6]] = 2, the input we started with. A second pair: f(3) = [[8|2]] = 4 and f⁻¹(4) = [[9|3]] = 3. Running the same formula twice returns the starting number.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 6
      h: 1
      k: 1
      xr:
      - -7
      - 9
      yr:
      - -7
      - 9
      marks:
      - asymptotes
      points:
      - - 2
        - 7
        - (2, 7)
      - - 7
        - 2
        - (7, 2)
    caption: Both (2, 7) and (7, 2) lie on the same curve, which is what it looks like when a function is its own inverse function.
  id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/ladder/rung-6-the-gotcha-a-function-that-is-its-own-inverse
```

## Flash cards

```quarry-flash
- id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/flash/after-you-swap-x-and-y
  q: After you swap x and y in a rational function and clear the fraction, y sits in two terms. What three moves free it?
  a: |-
    Gather every term with y on one side.
    Factor y out, so y appears once, times a bracket.
    Divide both sides by that bracket.
    It is like one pair of socks left in two drawers: bring them into one drawer first.
- id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/flash/from-xy-3x-2y
  q: From xy − 3x = 2y + 1, someone writes y = [[2y + 3x + 1|x]]. Why is that not a finished answer, and what is the fix?
  a: |-
    y is still on the right side, so nothing is solved. No single division can free a letter that appears twice.
    Gather: xy − 2y = 3x + 1.
    Factor: y(x − 2) = 3x + 1.
    Divide: y = [[3x + 1|x − 2]].
- id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/flash/for-f-x-2x-1-x
  q: For f(x) = [[2x + 1|x − 3]], the inverse function is f⁻¹(x) = [[3x + 1|x − 2]]. Which number is left out of the domain of each, and how do those two numbers trade?
  a: |-
    Domain of f: x ≠ 3, because 3 makes the bottom x − 3 equal 0.
    Domain of f⁻¹: x ≠ 2, because 2 makes the bottom x − 2 equal 0.
    The trade: 2 is the one number f never gives out, so the range of f is y ≠ 2. And 3 is the one number f⁻¹ never gives out, so the range of f⁻¹ is y ≠ 3.
- id: college-algebra/inverses-and-radical-functions/inverses-of-rational-functions/flash/how-do-you-check-an-inverse
  q: How do you check an inverse function with one number? Try it on f(x) = [[2x + 1|x − 3]] and f⁻¹(x) = [[3x + 1|x − 2]] with the input 4.
  a: |-
    Pick an input, run f, feed the output to f⁻¹, and confirm the input comes back.
    f(4) = [[2 · 4 + 1|4 − 3]] = [[9|1]] = 9.
    f⁻¹(9) = [[3 · 9 + 1|9 − 2]] = [[28|7]] = 4.
    The 4 came back, so the inverse passes the check.
```
