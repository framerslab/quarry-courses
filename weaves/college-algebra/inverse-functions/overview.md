---
id: "8a8582cd-9dcc-5817-9270-7c0a9be8c3c0"
slug: overview
title: Inverse functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - undoing-a-function-and-what-f-1-means
  - checking-that-two-functions-are-inverses
  - one-to-one-functions-and-the-horizontal-line-test
  - domain-and-range-trade-places
  - reading-an-inverse-from-a-table-and-from-a-graph
  - restricting-a-domain-so-an-inverse-exists
  - finding-the-inverse-of-a-formula-by-swapping-and-solving
---

# Inverse functions

## The story

A function takes an input to an output, and its inverse runs the other way, taking each output back to the input it came from. This unit starts with what that undoing means and what the notation f^{−1} says, then shows how to check that two functions undo each other by composing them in both orders. Next it sorts out which functions can be undone at all, using one-to-one functions and the horizontal line test, and shows why the domain and the range trade places. It ends with three ways to find an inverse: from a table by swapping the two rows, from a graph by mirroring it in the line y = x, and from a formula by swapping and solving, including what to do when a domain must be restricted first.

## In picture-book words

```quarry-eli5
text: |-
  Think of a coat check. You hand over a coat and get a numbered ticket. That is a function: coat in, ticket number out. At the end of the night the counter runs backward: ticket in, coat out. The backward counter is the **inverse function**. It is written f^{−1} and read as f inverse. The small −1 is a name tag that says: this is f, run backward. It is not a power, and it does not mean 1 divided by f.

  The backward counter works only if no two coats share a ticket number. If two coats both carry ticket 7, the clerk holding a 7 cannot know which coat to bring. A function in which every output belongs to only one input is a **one-to-one function**, and those are the only functions that can be undone. On a graph, the **horizontal line test** checks this: a flat line must never touch the graph in two places. If a function fails, keep only a piece of its inputs on which no ticket repeats. That piece is a **restricted domain**. To check that two counters undo each other, make the round trip in both orders. Each trip must end where it began.

  Running backward trades the two lists. Coats were the inputs and tickets were the outputs. For the backward counter, tickets are the inputs and coats are the outputs. So the **domain** and the **range** trade places. Every way of finding an inverse is that same trade. In a table, swap the two rows. On a graph, swap the two numbers in every point, which flips the graph across the line y = x. In a formula, swap x and y, then solve for y.
visual:
  kind: mapping
  params:
    pairs:
    - - red coat
      - "7"
    - - blue coat
      - "12"
    - - green coat
      - "15"
    ok: true
  caption: Each coat has its own ticket number, so following every arrow backward takes each ticket to exactly one coat, and that backward trip is the inverse function.
```

## The plan

```quarry-plan
know:
- 'What an inverse function does: if f(a) = b, then f^{−1}(b) = a. It takes each output back to the input it came from.'
- 'The −1 in f^{−1} is part of the name, not a power: f^{−1}(x) does not mean [[1|f(x)]].'
- 'A function has an inverse function exactly when it is a one-to-one function: different inputs always give different outputs.'
- 'The horizontal line test: a function is a one-to-one function exactly when no horizontal line meets its graph at more than one point.'
- 'The swap and solve method for a formula: write y = f(x), swap x and y, solve for y, and name the result f^{−1}(x).'
rebuild:
- 'The check that two functions are inverses. Do not memorize it as a formula. Rebuild it from the round trip: f(g(x)) = x and g(f(x)) = x must both be true, because undoing has to work from either end.'
- 'Domain and range trade places: the domain of f^{−1} is the range of f, and the range of f^{−1} is the domain of f. Do not memorize which goes where. Rebuild it from the coat check: the backward counter takes in tickets and hands out coats.'
- 'The inverse from a table: trade the two rows. This is f(a) = b turning into f^{−1}(b) = a, one column at a time.'
- 'The inverse from a graph: the point (a, b) on f becomes the point (b, a) on f^{−1}, and trading the numbers in every point flips the graph across the line y = x. Rebuild it from one point: (1, 5) becomes (5, 1).'
- 'Why a restricted domain is needed: f(x) = x² gives 9 for both 3 and −3, so it fails the horizontal line test. Keep only x ≥ 0 and every output comes from one input.'
- 'Which sign to keep when solving gives ±√{ }: the outputs of f^{−1} are the inputs of f, so the domain of f picks the sign. There is no need to memorize a sign rule.'
- 'Undoing a formula in your head: opposite moves in the opposite order. f(x) = 2x + 3 doubles and then adds 3, so its inverse subtracts 3 and then halves: f^{−1}(x) = [[x − 3|2]].'
sheet:
- 'f(a) = b means f^{−1}(b) = a. The −1 is not a power: f^{−1}(x) does not mean [[1|f(x)]].'
- 'Inverse check, both orders: f(g(x)) = x and g(f(x)) = x.'
- 'An inverse function exists exactly when f is a one-to-one function. Horizontal line test: no horizontal line meets the graph more than once.'
- Domain of f^{−1} = range of f. Range of f^{−1} = domain of f.
- 'Table: trade the two rows. Graph: (a, b) becomes (b, a), a flip across the line y = x.'
- 'Formula: write y = f(x), swap x and y, solve for y, name it f^{−1}(x).'
- 'Usual restricted domain for f(x) = x²: x ≥ 0, written [0, ∞). On it, f^{−1}(x) = √{x}.'
- If solving gives ±√{ }, the domain of f picks the sign.
devices:
- 'What f^{−1} does: coat in, ticket out. Ticket in, coat out.'
- 'The −1 in the name: f^{−1} is f run backward, not f turned upside down.'
- 'One-to-one function: two coats on one ticket, no way back.'
- 'Horizontal line test: slide a flat ruler up the page. Two touches, no inverse.'
- 'Swap and solve, in four words: write, swap, solve, name.'
```

## Refreshers

```quarry-refresh
title: What a function is
plain: 'A function is a rule that takes each input and gives back exactly one output. Think of a vending machine: you press one button, and one particular snack drops. Press the same button tomorrow and you get the same snack. The name f(3) is read f of 3. It means the input is 3, and you want the output. The f is the name of the rule, the 3 is what goes in, and f(3) is what comes out. A function can be shown as a formula, as a table, or as a graph, and you can read f(3) from each one.'
steps:
- 'The problem: find f(3) for the function f(x) = 2x + 1, three ways. First say what is asked. f(3) means the input is 3 and you want the output.'
- 'From the formula f(x) = 2x + 1: put 3 wherever x stands, because x is a placeholder for the input. f(3) = 2·3 + 1 = 6 + 1 = 7.'
- 'From the table in the picture: find 3 in the input row, then read the cell under it, because each column pairs one input with its output. The column under 3 holds 7, so f(3) = 7.'
- 'From a graph: every point on a graph is (input, output). Start at 3 on the horizontal axis, move straight up to the graph, then read the height on the vertical axis. The graph of y = 2x + 1 passes through the point (3, 7), so f(3) = 7.'
- All three readings give 7, because the formula, the table and the graph are three pictures of the same rule.
- 'Check that the table shows a function: each input in the top row appears once and has one output beneath it, so each input gets exactly one output.'
why: 'The rule of exactly one output is what makes a function useful. When you ask for f(3) there is one answer, not a choice. A vending machine that gave chips one day and gum the next for the same button would be broken. Two different inputs may share an output, though: two buttons can drop the same snack. That detail matters in this unit, because shared outputs are what make a function impossible to undo.'
tryit:
- q: 'For f(x) = 4x − 5, find f(3). In plain words: the input is 3; find the output.'
  a: f(3) = 4·3 − 5 = 12 − 5 = 7.
  id: college-algebra/inverse-functions/refresh/what-a-function-is/try/for-f-x-4x-5
- q: A rule sends the input 2 to 9 and also sends the input 2 to 11. Is the rule a function?
  a: No. The input 2 has two outputs, and a function gives each input exactly one.
  id: college-algebra/inverse-functions/refresh/what-a-function-is/try/a-rule-sends-the-input-2
- q: The graph of g passes through the point (3, −2). What is g(3)?
  a: g(3) = −2, because a point on a graph is (input, output), and the input 3 is paired with the output −2.
  id: college-algebra/inverse-functions/refresh/what-a-function-is/try/the-graph-of-g-passes-through
counter:
- wrong: Reading f(3) as f times 3.
  why: f is the name of a rule, not a number, so these parentheses do not mean multiplication.
  right: f(3) is the output that the rule f gives when the input is 3. For f(x) = 2x + 1, f(3) = 7.
- wrong: Deciding a rule is not a function because two inputs give the same output, such as f(1) = 4 and f(2) = 4.
  why: The function rule limits each input to one output. It does not stop two inputs from sharing an output.
  right: It is a function. It fails only if one input has two different outputs.
tips:
- 'Read f(3) out loud as f of 3, then say: the input is 3, find the output.'
- In a point (a, b) on a graph, the first number is always the input and the second is always the output.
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
    - 3
    - 5
    - 7
    - 9
    eval:
    - 3
  caption: The column under the input 3 holds the output 7, so f(3) = 7.
id: college-algebra/inverse-functions/refresh/what-a-function-is
```

```quarry-refresh
title: Composing two functions
plain: 'Composing two functions means running them one after the other, like a washer followed by a dryer. The clothes go into the washer first, and whatever comes out of the washer goes into the dryer. In f(g(x)), the function g is the washer and f is the dryer. Start with the innermost parentheses: find the output of g, then feed that number into f. The order matters. Drying first and washing second gives a different result, and f(g(x)) is usually different from g(f(x)).'
steps:
- 'The problem: with f(x) = 2x + 3 and g(x) = x − 4, find f(g(6)), then find the formula f(g(x)). First say what is asked. f(g(6)) means: put 6 into g, then put the result into f.'
- Work the inside first, because the 6 sits inside the parentheses of g. g(6) = 6 − 4 = 2.
- Feed that output into f, because the output of g is the input of f. f(2) = 2·2 + 3 = 4 + 3 = 7. So f(g(6)) = 7. The picture shows the 6 going in, the 2 in the middle and the 7 coming out.
- 'Now with formulas. g(x) is x − 4, so f(g(x)) means f(x − 4). Put the whole expression x − 4 wherever x stands in f, inside parentheses so it stays together: f(x − 4) = 2(x − 4) + 3.'
- 'Distribute the 2, because a number in front of parentheses multiplies every term inside: 2(x − 4) = 2x − 8. So f(g(x)) = 2x − 8 + 3.'
- 'Combine the plain numbers, because −8 + 3 = −5: f(g(x)) = 2x − 5.'
- Check the formula against the number answer. At x = 6, 2·6 − 5 = 12 − 5 = 7, the same 7 found with numbers.
why: 'The parentheses set the order. In f(g(x)), the x sits inside g, so g touches it first, and what g hands out becomes the input of f. This skill matters in this unit because an inverse is tested by composing: send a number through a function, then through its inverse, and the starting number should come back.'
tryit:
- q: 'With f(x) = 3x + 1 and g(x) = x + 2, find f(g(4)). In plain words: put 4 into g, then put the result into f.'
  a: g(4) = 4 + 2 = 6, then f(6) = 3·6 + 1 = 19. So f(g(4)) = 19.
  id: college-algebra/inverse-functions/refresh/composing-two-functions/try/with-f-x-3x-1
- q: With f(x) = 3x + 1 and g(x) = x + 2, find the formula f(g(x)).
  a: |-
    f(g(x)) = f(x + 2) = 3(x + 2) + 1 = 3x + 6 + 1 = 3x + 7.
    Check at x = 4: 3·4 + 7 = 19, and f(g(4)) = f(6) = 3·6 + 1 = 19.
  id: college-algebra/inverse-functions/refresh/composing-two-functions/try/with-the-same-f-and-g
- q: With f(x) = 3x + 1 and g(x) = x + 2, find g(f(4)). Is it the same as f(g(4))?
  a: |-
    f(4) = 3·4 + 1 = 13, then g(13) = 13 + 2 = 15.
    g(4) = 6, then f(6) = 3·6 + 1 = 19.
    No: g(f(4)) = 15 and f(g(4)) = 19. The order matters.
  id: college-algebra/inverse-functions/refresh/composing-two-functions/try/with-the-same-f-and-g-2
counter:
- wrong: Working f first in f(g(6)) because f is written first.
  why: The 6 sits inside g, so g is the first machine to touch it. Working f first gives f(6) = 15 and then g(15) = 11, which is g(f(6)), a different question.
  right: 'Work from the inside out: g(6) = 2, then f(2) = 7.'
- wrong: Writing f(x − 4) as 2x − 4 + 3.
  why: The 2 must multiply the whole input x − 4, not only the x.
  right: 'Keep the input in parentheses: 2(x − 4) + 3 = 2x − 8 + 3 = 2x − 5.'
tips:
- 'Read f(g(x)) from the inside out: the innermost machine runs first.'
- After finding a formula for f(g(x)), test it with one number. The formula and the two-machine route must agree.
visual:
  kind: compose
  params:
    x: "6"
    inner: 'g: subtract 4'
    mid: "2"
    outer: 'f: double, then add 3'
    out: "7"
  caption: The output of the first machine, 2, is the input of the second machine.
id: college-algebra/inverse-functions/refresh/composing-two-functions
```

```quarry-refresh
title: Solving a linear equation for one variable
plain: 'Solving for x means getting x alone on one side of the equals sign. Think of socks and shoes. In the morning, socks go on first and shoes second. At night you undo that in reverse: shoes come off first, then socks. In y = 2x + 3, two things happen to x: it is multiplied by 2, then 3 is added. The simplest way to free x is to undo the last thing first: subtract 3, then divide by 2. Whatever you do to one side you also do to the other, like keeping a scale level.'
steps:
- 'The problem: solve y = 2x + 3 for x. First say what is asked: get x alone on one side, with everything else on the other side.'
- 'List what happens to x, in order: first it is multiplied by 2, then 3 is added. Multiplication comes before addition in the order of operations.'
- 'Undo the last step first. Subtract 3 from both sides, because subtracting 3 undoes adding 3, and doing it to both sides keeps the scale level: y − 3 = 2x.'
- 'Undo the first step. Divide both sides by 2, because dividing by 2 undoes multiplying by 2: [[y − 3|2]] = x.'
- 'Write it with x on the left: x = [[y − 3|2]]. The whole y − 3 sits on top of the fraction, because the whole left side was divided by 2.'
- 'Check with a number. Pick x = 4. Then y = 2·4 + 3 = 11. Put y = 11 into the answer: x = [[11 − 3|2]] = [[8|2]] = 4. The 4 you started with comes back.'
why: An equation is a balance. The two sides are equal, and they stay equal as long as you do the same thing to both. Other orders can work too, but the last operation is the outer layer, like the shoe over the sock, and taking it off first keeps each step short. This skill drives the whole unit. Finding the inverse of a formula is solving for the input in terms of the output.
tryit:
- q: Solve y = 5x − 2 for x.
  a: |-
    Add 2 to both sides: y + 2 = 5x. Divide both sides by 5: x = [[y + 2|5]].
    Check: x = 2 gives y = 8, and [[8 + 2|5]] = [[10|5]] = 2.
  id: college-algebra/inverse-functions/refresh/solving-a-linear-equation-for-one-variable/try/solve-y-5x-2
- q: Solve y = [[x|3]] + 4 for x.
  a: |-
    Subtract 4 from both sides: y − 4 = [[x|3]]. Multiply both sides by 3: x = 3(y − 4) = 3y − 12.
    Check: x = 9 gives y = 3 + 4 = 7, and 3·7 − 12 = 9.
  id: college-algebra/inverse-functions/refresh/solving-a-linear-equation-for-one-variable/try/solve-y-x-3-4
- q: Solve 2x + 3 = 15 for x.
  a: |-
    Subtract 3 from both sides: 2x = 12. Divide both sides by 2: x = 6.
    Check: 2·6 + 3 = 15.
  id: college-algebra/inverse-functions/refresh/solving-a-linear-equation-for-one-variable/try/solve-2x-3-15
counter:
- wrong: Dividing by 2 first and writing x = [[y|2]] − 3.
  why: Dividing a side by 2 divides every term on it, including the 3. With x = 4 and y = 11, this wrong formula gives [[11|2]] − 3 = [[5|2]], not 4.
  right: 'Subtract 3 first, then divide the whole side by 2: x = [[y − 3|2]], which gives [[8|2]] = 4.'
tips:
- 'Socks and shoes: the last thing done to x is the first thing you undo.'
- After solving, pick a small number for x, compute y, and put that y into your answer. You should get your starting x back.
visual:
  kind: balance
  params:
    left: y − 3
    right: "2x"
  caption: After 3 is subtracted from both sides of y = 2x + 3, the scale is still level and 2x stands alone on the right.
id: college-algebra/inverse-functions/refresh/solving-a-linear-equation-for-one-variable
```

## Vocabulary

```quarry-vocab
- term: inverse function
  plain: A function that undoes another one. It takes each output of the first function back to the input it came from.
  like: Walking home by the same road you took to the store.
  example: If f(x) = x + 5, its inverse function is f^{−1}(x) = x − 5. f sends 2 to 7, and f^{−1} sends 7 back to 2.
  visual:
    kind: compose
    params:
      x: "2"
      inner: 'f: add 5'
      mid: "7"
      outer: 'f^{−1}: subtract 5'
      out: "2"
    caption: The second machine undoes the first, so the number that comes out is the number that went in.
  id: college-algebra/inverse-functions/term/inverse-function
- term: the notation f^-1
  plain: The name of the inverse of f, read as f inverse. The small −1 is a label meaning undo f. It is not a power, so it never means 1 over f.
  like: 'The rewind button on a player: the same tape, run backward.'
  example: For f(x) = 2x, f^{−1}(x) = [[x|2]], so f^{−1}(8) = 4. The reciprocal [[1|f(8)]] = [[1|16]] is a different thing.
  visual:
    kind: note
    params:
      lines:
      - 'f^{−1} is read: f inverse'
      - f(a) = b gives f^{−1}(b) = a
      - f^{−1}(x) does not mean [[1|f(x)]]
    caption: The −1 names the undoing function and is never a power.
  id: college-algebra/inverse-functions/term/the-notation-f-1
- term: one-to-one function
  plain: A function in which no two different inputs share an output. Every output comes from exactly one input, so the function can be undone.
  like: A coat check where every ticket matches exactly one coat.
  example: f(x) = x + 5 is a one-to-one function. g(x) = x² is not, because g(3) = 9 and g(−3) = 9.
  visual:
    kind: mapping
    params:
      pairs:
      - - 1
        - 6
      - - 2
        - 7
      - - 3
        - 8
      ok: true
    caption: Each output has one arrow coming in, so every arrow can be turned around.
  id: college-algebra/inverse-functions/term/one-to-one-function
- term: horizontal line test
  plain: A check done on a graph. If no horizontal line crosses the graph more than once, the function is a one-to-one function and has an inverse function.
  like: Sliding a ruler held flat up the page and counting the crossings.
  example: The horizontal line y = 4 crosses y = x² at x = −2 and at x = 2, so x² fails the horizontal line test.
  visual:
    kind: graph
    params:
      fn: square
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
    caption: The flat line at height 4 meets the graph twice, so two inputs share the output 4.
  id: college-algebra/inverse-functions/term/horizontal-line-test
- term: domain
  plain: The set of all inputs a function accepts. For an inverse function, the domain is the range of the original function.
  like: The buttons on a vending machine that work.
  example: f(x) = √{x} + 1 has domain x >= 0, because a negative number has no real square root.
  visual:
    kind: graph
    params:
      fn: sqrt
      k: 1
      xr:
      - -1
      - 9
      yr:
      - -1
      - 5
      marks:
      - domain
      points:
      - - 0
        - 1
        - (0, 1)
    caption: 'The shadow of the graph on the horizontal axis starts at 0 and runs right: that shadow is the domain.'
  id: college-algebra/inverse-functions/term/domain
- term: range
  plain: The set of all outputs a function actually produces. For an inverse function, the range is the domain of the original function.
  like: The snacks that can actually drop out of the vending machine.
  example: f(x) = √{x} + 1 has range y >= 1, because √{x} is never below 0, so the output is never below 1.
  visual:
    kind: graph
    params:
      fn: sqrt
      k: 1
      xr:
      - -1
      - 9
      yr:
      - -1
      - 5
      marks:
      - range
      points:
      - - 0
        - 1
        - (0, 1)
    caption: 'The shadow of the graph on the vertical axis starts at 1 and runs up: that shadow is the range.'
  id: college-algebra/inverse-functions/term/range
- term: the line y = x
  plain: The diagonal line through the origin where both coordinates are equal, such as (2, 2). The graph of a function and the graph of its inverse function are mirror images across it.
  like: 'The fold in a sheet of paper: fold along it and the two graphs land on each other.'
  example: The point (1, 4) on the graph of f becomes (4, 1) on the graph of f^{−1}. The two points sit on opposite sides of the line y = x, the same distance from it.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 0
      xr:
      - -1
      - 6
      yr:
      - -1
      - 6
      points:
      - - 1
        - 4
        - (1, 4)
      - - 4
        - 1
        - (4, 1)
      - - 2
        - 2
        - (2, 2)
    caption: 'The diagonal is the mirror: (1, 4) and (4, 1) face each other across it, and (2, 2) sits on it.'
  id: college-algebra/inverse-functions/term/the-line-y-x
- term: restricted domain
  plain: A domain made smaller on purpose. When the inputs kept are picked so that no two of them give the same output, the function becomes one-to-one on them and gains an inverse function.
  like: Covering the left half of the U with your hand, so each height appears only once.
  example: f(x) = x² with the restricted domain x >= 0 keeps the right half of the U. Now 9 comes only from 3, and f^{−1}(x) = √{x}.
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
      - - 2
        - 4
        - (2, 4)
      - - 4
        - 2
        - (4, 2)
    caption: Only the right half of y = x² is kept, and its mirror image y = √{x} shows dashed.
  id: college-algebra/inverse-functions/term/restricted-domain
```
