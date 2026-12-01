---
id: eab5679c-fcfc-5500-9f6c-774faae67717
slug: finding-the-inverse-of-a-formula-by-swapping-and-solving
title: Finding the inverse of a formula by swapping and solving
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Finding the inverse of a formula by swapping and solving

## In plain words

Think of wrapping a gift. First the box, then the paper, then the ribbon. To unwrap it you make the opposite moves in the opposite order: ribbon off, paper off, box open. A formula is a wrapping recipe. f(x) = 2x + 3 says: take the input, double it, then add 3. The inverse function is the unwrapping recipe: subtract 3, then halve. This lesson gives one method that writes the unwrapping recipe for you, even when the formula is too tangled to unwrap in your head. Write y for the output, trade the letters x and y, then get y alone. What stands on the other side is the inverse function.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - "1. Write y = f(x)"
  - "2. Swap x and y"
  - "3. Solve for y"
  - "4. If ± appears, the domain of f picks the sign"
  - "5. Name the result f^{−1}(x)"
  - "6. Check: a number through f, then through f^{−1}, returns to the start"
caption: 'The whole method on one card: write, swap, solve, then check.'
```

## Why it works

The equation y = f(x) is a list of pairs: each input x with its output y. The inverse function holds the same pairs turned around, so each old output becomes an input. Trading the letters x and y in the equation turns every pair around at once. That swapped equation already is the inverse, but it is written backwards, with the new output y buried inside the formula. Solving for y digs it out, so the equation reads output = rule again. Calling the input x and the output y is a convention, and the swap keeps that convention for the inverse.

## The rule

For a one-to-one function f: write y = f(x), swap x and y to get x = f(y), solve for y, and name the result f^{−1}(x). If solving produces ±√{ }, the domain of f picks the sign, because the outputs of f^{−1} are the inputs of f. The domain of f^{−1} is the range of f.

## How to do it

1. Make sure f is a one-to-one function on its domain. Use the horizontal line test, or use the restricted domain you are given. If two inputs share an output, stop: there is no inverse function yet.
2. Write y in place of f(x). If the function comes with a domain condition such as x >= 0, write it beside the equation.
3. Swap the letters. Every x becomes y and every y becomes x, in the equation and in the domain condition. So x >= 0 becomes y >= 0.
4. Solve the swapped equation for y. One y: undo the steps in reverse order. Two y's in a fraction: clear the fraction, gather the y terms on one side, factor y out, divide. A squared y: take the square root of both sides and write ±.
5. If ± appeared, keep the one sign that fits the condition on y.
6. Write f^{−1}(x) = your result, and state its domain, which is the range of f.
7. Check. Send one number through f, then send the result through f^{−1}. You should land on the number you started with.

## Table

```quarry-table
head:
- Kind of formula
- After the swap
- Key move
- Inverse
rows:
- - f(x) = 2x + 3
  - x = 2y + 3
  - 'Undo in reverse order: subtract 3, then divide by 2'
  - f^{−1}(x) = [[x − 3|2]]
- - f(x) = [[2x + 1|x − 3]]
  - x = [[2y + 1|y − 3]]
  - Clear the fraction, gather the y terms, factor y out
  - f^{−1}(x) = [[3x + 1|x − 2]]
- - f(x) = x², x >= 0
  - x = y², y >= 0
  - Square root of both sides, keep the plus sign
  - f^{−1}(x) = √{x}
- - f(x) = x², x <= 0
  - x = y², y <= 0
  - Square root of both sides, keep the minus sign
  - f^{−1}(x) = −√{x}
```

## Worked example

```quarry-example
title: 'First full run: a linear function'
q: 'Find the inverse function of f(x) = 4x − 7. In plain words: f multiplies its input by 4, then subtracts 7. Find the formula that takes each output back to the input it came from.'
steps:
- do: Confirm an inverse function exists.
  because: The graph of f is a slanted straight line, and a horizontal line meets a slanted line once. So f is a one-to-one function.
- do: Write y = 4x − 7.
  because: y is a short name for the output f(x). It makes the swap possible to write.
- do: 'Swap the letters: x = 4y − 7.'
  because: The inverse function holds the same pairs turned around. From here on, x stands for an old output and y for the old input we are hunting.
- do: 'Add 7 to both sides: x + 7 = 4y.'
  because: Subtracting 7 was the last thing done to y, so it is undone first. This leaves the 4y term alone on its side.
- do: 'Divide both sides by 4: [[x + 7|4]] = y.'
  because: The 4 multiplies y, so dividing by 4 leaves y alone. The whole of x + 7 is divided, not only the 7.
- do: 'Rename y: f^{−1}(x) = [[x + 7|4]].'
  because: y alone on one side is the output of the inverse function, written as a rule in x.
a: f^{−1}(x) = [[x + 7|4]]
check: 'With a number: f(5) = 4 · 5 − 7 = 13, and f^{−1}(13) = [[13 + 7|4]] = [[20|4]] = 5, the number we started with. By composing both ways: f(f^{−1}(x)) = 4 · [[x + 7|4]] − 7 = (x + 7) − 7 = x, and f^{−1}(f(x)) = [[(4x − 7) + 7|4]] = [[4x|4]] = x.'
visual:
  kind: balance
  params:
    left: x
    right: "4y − 7"
  caption: After the swap the scale reads x on one side and 4y − 7 on the other, and adding 7 to both pans keeps it level.
id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/example
```

## The trap

The most common mistake comes with the square root. After x = y², people write y = √{x} out of habit, or leave y = ±√{x} as the answer. Neither is safe. Write ± first, then look at the condition on y that came from the domain of f, and keep the one sign that fits it. For x >= 0 that is √{x}. For x <= 0 it is −√{x}. Then test with a number from the domain of f: it must come back to itself.

## Other ways to see it

```quarry-ways
- label: As a story
  text: 'In the morning you put on socks, then shoes. At night you take off shoes, then socks: the opposite moves in the opposite order. f(x) = 2x + 3 doubles, then adds 3. Its inverse function subtracts 3, then halves, so f^{−1}(x) = [[x − 3|2]]. Swapping and solving does this reversing for you. When you solve x = 2y + 3 for y, your first move is to subtract 3 and your second is to divide by 2.'
- label: With small numbers
  text: 'f(x) = 2x + 3 sends 4 to 11, because 2 · 4 + 3 = 11. The inverse function must send 11 back to 4. Ask: which y gives 11 = 2y + 3? Subtract 3 to get 8, then halve to get 4. Now ask the same question for any output x in place of 11: x = 2y + 3, so y = [[x − 3|2]]. Swapping and solving is that one question, answered for every output at once.'
  visual:
    kind: compose
    params:
      x: "4"
      inner: "2x + 3"
      mid: "11"
      outer: (x − 3) ÷ 2
      out: "4"
    caption: The first machine turns 4 into 11 and the second machine, the inverse, turns 11 back into 4.
- label: As a picture
  text: An earlier lesson showed that the graph of an inverse function is the mirror image of the original graph in the line y = x, because each point (a, b) becomes (b, a). Swapping the letters x and y in the equation is that same flip, done in algebra. The point (1, 5) on y = 2x + 3 becomes the point (5, 1) on the inverse, y = [[x − 3|2]].
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 3
      xr:
      - -6
      - 8
      yr:
      - -6
      - 8
      compare:
        fn: line
        m: 0.5
        c: -1.5
      points:
      - - 1
        - 5
        - (1, 5)
      - - 5
        - 1
        - (5, 1)
    caption: The solid line is y = 2x + 3 and the dashed line is its inverse, and the points (1, 5) and (5, 1) are the same pair written in the two orders.
- label: Why it must be true
  text: 'The first lesson of this unit said that f^{−1}(b) = a exactly when f(a) = b. Put x in place of b and y in place of a: y = f^{−1}(x) exactly when x = f(y). So the swapped equation is the definition of the inverse function, written out for this formula. Solving for y changes how the equation looks, not which pairs satisfy it.'
- label: As a rule of thumb
  text: 'Write, swap, solve, check. One y after the swap: undo in reverse order. Two y''s: gather them and factor. A squared y: take the root, then let the domain of f pick the sign.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: when f is one-to-one, find f inverse by swapping x and y, then solving for y.'
sentence: The inverse function of a one-to-one f is found by writing y = f(x), exchanging the letters x and y, and solving the new equation for y.
math:
- y = f(x) becomes x = f(y)
- x = f(y), solved for y, reads y = f^{−1}(x)
- f(a) = b means f^{−1}(b) = a
- f(x) = x² with x >= 0 gives f^{−1}(x) = √{x}
analogy: 'Like turning driving directions around for the trip home: read the list from the bottom up, and turn every left into a right.'
visual:
  kind: balance
  params:
    left: x
    right: "2y + 3"
  caption: The swapped equation is a level scale, and every move you make to get y alone must be made on both sides.
```

## Strategy

```quarry-strategy
title: Finding an inverse by swapping and solving
steps:
- Confirm that f is a one-to-one function on its domain.
- Write y = f(x), with the domain condition beside it if there is one.
- Swap x and y everywhere, in the domain condition too.
- Solve for y, using the branch of the map below that fits the formula.
- If ± appeared, keep the sign that fits the condition on y.
- Write f^{−1}(x) = the result. Its domain is the range of f.
- 'Check with a number: through f, then through f^{−1}, back to the start. For full proof, compose both ways and get x each time.'
flow:
- ask: Does f pass the horizontal line test on its domain?
  "yes": Go on. An inverse function exists.
  "no": Stop. Restrict the domain to one piece first, then go on with that piece.
- ask: After the swap, does y appear in only one place, with no square on it?
  "yes": Undo the steps around y in reverse order, last step first.
  "no": Go on.
- ask: Does y appear on the top and the bottom of a fraction?
  "yes": Multiply both sides by the bottom, distribute, move every y term to one side and everything else to the other, factor y out, divide by the bracket.
  "no": Go on.
- ask: Is y squared?
  "yes": Get the squared piece alone, take the square root of both sides, write ±, then keep the sign that fits the condition on y.
  "no": Go back to the swap and look again at where y sits.
```

## Going further

```quarry-parts
- title: 'A linear function: f(x) = mx + b'
  plain: 'A linear function does two things to its input: it multiplies by a number, then adds a number. After the swap, y sits in one place only. So you undo the two steps in reverse order, the same way you solve any linear equation.'
  facts:
  - 'Shape: f(x) = mx + b, with m ≠ 0'
  - 'After the swap: x = my + b'
  - 'Inverse: f^{−1}(x) = [[x − b|m]]. Rebuild it each time, it takes ten seconds.'
  - 'Domain and range of f and of f^{−1}: all real numbers'
  - If m = 0 the function is constant. Every input shares one output, so there is no inverse function.
  visual:
    kind: graph
    params:
      fn: line
      m: 0.5
      c: 5
      xr:
      - -2
      - 14
      yr:
      - -2
      - 14
      compare:
        fn: line
        m: 2
        c: -10
      points:
      - - 6
        - 8
        - (6, 8)
      - - 8
        - 6
        - (8, 6)
    caption: The solid line is f(x) = x/2 + 5 and the dashed line is its inverse, with (6, 8) on one and (8, 6) on the other.
  example:
    title: A linear function with a fraction in it
    q: 'Find f^{−1}(x) for f(x) = [[x|2]] + 5. In plain words: f halves its input, then adds 5. Find the rule that takes each output back to its input.'
    steps:
    - do: Confirm an inverse function exists.
      because: The graph is a slanted straight line. A horizontal line meets a slanted line once, so f is a one-to-one function.
    - do: Write y = [[x|2]] + 5.
      because: y is a short name for the output f(x).
    - do: 'Swap the letters: x = [[y|2]] + 5.'
      because: The inverse function uses the same pairs turned around. Now x stands for an old output and y for the input it came from.
    - do: 'Subtract 5 from both sides: x − 5 = [[y|2]].'
      because: Adding 5 was the last thing done to y, so it is the first thing to undo.
    - do: 'Multiply both sides by 2: 2(x − 5) = y, which is y = 2x − 10.'
      because: Multiplying by 2 undoes the halving. Distributing gives 2 · x − 2 · 5 = 2x − 10.
    - do: 'Rename y: f^{−1}(x) = 2x − 10.'
      because: y alone on one side is the output of the inverse function.
    a: f^{−1}(x) = 2x − 10
    check: 'With a number: f(6) = [[6|2]] + 5 = 3 + 5 = 8, and f^{−1}(8) = 2 · 8 − 10 = 6, the number we started with. By composing: f(f^{−1}(x)) = [[2x − 10|2]] + 5 = (x − 5) + 5 = x.'
    id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/parts/a-linear-function-f-x-mx-b/example
- title: 'A fraction with x on the top and the bottom: f(x) = (ax + b) ÷ (cx + d)'
  plain: 'Here the input appears twice, once on the top and once on the bottom. After the swap, y appears twice, so you cannot peel the steps off one at a time. The plan has four moves: clear the fraction, bring every term that has y to one side, pull y out as a common factor, then divide by what is left in the bracket.'
  facts:
  - 'Shape: f(x) = [[ax + b|cx + d]], with c ≠ 0 and ad − bc ≠ 0. When ad − bc = 0, f is constant wherever it is defined and has no inverse.'
  - 'After the swap: x = [[ay + b|cy + d]]'
  - 'Clear the fraction: x(cy + d) = ay + b'
  - 'Gather and factor: y(cx − a) = b − dx'
  - 'Inverse: f^{−1}(x) = [[b − dx|cx − a]]. Do not memorize this. Rebuild it with the four moves each time.'
  - The bottom of f^{−1} is zero at x = [[a|c]]. That is the one output f never reaches, so it is the one input f^{−1} cannot take.
  visual:
    kind: graph
    params:
      fn: recip
      a: 7
      h: 5
      k: 1
      xr:
      - -10
      - 16
      yr:
      - -10
      - 16
      compare:
        fn: recip
        a: 7
        h: 1
        k: 5
      marks:
      - asymptotes
      points:
      - - 6
        - 8
        - (6, 8)
      - - 8
        - 6
        - (8, 6)
    caption: The solid curve is f(x) = (x + 2) ÷ (x − 5) and the dashed curve is its inverse, with (6, 8) on one and (8, 6) on the other.
  example:
    title: x on the top and on the bottom
    q: 'Find f^{−1}(x) for f(x) = [[x + 2|x − 5]]. In plain words: find the formula that takes each output of f back to the input it came from.'
    steps:
    - do: Confirm an inverse function exists.
      because: The graph of f is a shifted, stretched copy of y = [[1|x]], and no horizontal line meets that shape twice. So f is a one-to-one function.
    - do: 'Write y = [[x + 2|x − 5]], then swap: x = [[y + 2|y − 5]].'
      because: The swap turns every pair around. y is now the old input we want.
    - do: 'Multiply both sides by (y − 5): x(y − 5) = y + 2.'
      because: Multiplying by the bottom cancels it on the right, so no fraction is left.
    - do: 'Distribute on the left: xy − 5x = y + 2.'
      because: x multiplies each term inside the bracket.
    - do: 'Subtract y from both sides and add 5x to both sides: xy − y = 5x + 2.'
      because: This puts every term that has y on the left and every term without y on the right.
    - do: 'Factor y out on the left: y(x − 1) = 5x + 2.'
      because: 'Both left terms contain y. Distribute back to confirm: y · x − y · 1 = xy − y.'
    - do: 'Divide both sides by (x − 1): y = [[5x + 2|x − 1]].'
      because: The bracket is multiplying y, so dividing by it leaves y alone.
    - do: 'Rename and state the domain: f^{−1}(x) = [[5x + 2|x − 1]], with x ≠ 1.'
      because: x = 1 would make the bottom zero. This matches f, which never gives the output 1.
    a: |-
      f^{−1}(x) = [[5x + 2|x − 1]]
      Domain of f^{−1}: x ≠ 1
    check: 'f(6) = [[6 + 2|6 − 5]] = [[8|1]] = 8, and f^{−1}(8) = [[40 + 2|8 − 1]] = [[42|7]] = 6. A second number: f(4) = [[6|−1]] = −6, and f^{−1}(−6) = [[−30 + 2|−6 − 1]] = [[−28|−7]] = 4. Both return to the start.'
    id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/parts/a-fraction-with-x-on-the-top-and-the-bottom-f-x-ax-b-cx-d/example
- title: x² on the restricted domain x >= 0
  plain: The full squaring function cannot be undone, because 3 and −3 both square to 9. Keep only the inputs that are zero or more, and each output comes from one input. After the swap you solve x = y², which has two candidate answers, √{x} and −√{x}. The restricted domain tells you which sign to keep.
  facts:
  - 'Function: f(x) = x² with restricted domain x >= 0'
  - 'Range of f: y >= 0'
  - 'After the swap: x = y² with y >= 0'
  - 'Undo the square: y = √{x} or y = −√{x}'
  - 'The condition y >= 0 keeps the plus sign: f^{−1}(x) = √{x}'
  - 'Domain of f^{−1}: x >= 0. Range of f^{−1}: y >= 0.'
  - 'The same formula on x <= 0 keeps the other sign: f^{−1}(x) = −√{x}'
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - 0
      - 5
      yr:
      - 0
      - 5
      compare:
        fn: sqrt
      points:
      - - 2
        - 4
        - (2, 4)
      - - 4
        - 2
        - (4, 2)
    caption: The right half of y = x² is solid and its inverse y = √{x} is dashed, with (2, 4) on one and (4, 2) on the other.
  example:
    title: Squaring, right half only
    q: 'Find f^{−1}(x) for f(x) = x² with x >= 0. In plain words: f squares numbers that are zero or more. Find the rule that takes each square back to the number it came from.'
    steps:
    - do: Confirm an inverse function exists.
      because: On x >= 0 the graph is the right half of the bowl, which rises all the way. No horizontal line meets it twice, so on this restricted domain f is a one-to-one function.
    - do: Write y = x², with x >= 0 beside it.
      because: The domain condition is part of the function and must travel with the equation.
    - do: 'Swap the letters everywhere: x = y², with y >= 0.'
      because: After the swap, y stands for an old input, and old inputs were zero or more.
    - do: 'Take the square root of both sides: y = ±√{x}.'
      because: Both √{x} and −√{x} square to x. Write both until you have a reason to drop one.
    - do: 'Keep the plus sign: y = √{x}.'
      because: The condition y >= 0 rules out the minus sign, since −√{x} is below zero whenever x > 0.
    - do: 'Rename and state the domain: f^{−1}(x) = √{x}, with x >= 0.'
      because: The domain of f^{−1} is the range of f, and squares are never below zero.
    a: |-
      f^{−1}(x) = √{x}
      Domain of f^{−1}: x >= 0
    check: 'f(3) = 9 and f^{−1}(9) = √{9} = 3. By composing: f(f^{−1}(x)) = (√{x})² = x, and f^{−1}(f(x)) = √{x²} = x because x >= 0. With a negative number that last step would fail: √{(−3)²} = √{9} = 3, not −3. That is why the domain was restricted.'
    id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/parts/x2-on-the-restricted-domain-x-0/example
```

## Common mistakes

```quarry-counter
- wrong: f(x) = 4x − 7, so f^{−1}(x) = [[1|4x − 7]].
  why: 'The −1 in the notation f^{−1} is a name, not a power, as the first lesson of this unit said. Test it: f(5) = 13, but [[1|4 · 13 − 7]] = [[1|45]], which is not 5.'
  right: 'Swap and solve: x = 4y − 7 gives f^{−1}(x) = [[x + 7|4]], and [[13 + 7|4]] = 5.'
- wrong: 'f(x) = 4x − 7 multiplies by 4 and subtracts 7, so the inverse divides by 4 and adds 7: f^{−1}(x) = [[x|4]] + 7.'
  why: 'The opposite steps are right but the order is not reversed. Test it: f(5) = 13, but [[13|4]] + 7 = 10.25, not 5.'
  right: 'Undo the last step first: add 7, then divide by 4. f^{−1}(x) = [[x + 7|4]].'
- wrong: For f(x) = x² with x <= 0, the inverse is f^{−1}(x) = √{x}, because a square root undoes a square.
  why: f(−3) = 9, but √{9} = 3, which is not −3 and is not even in the domain of f. The outputs of f^{−1} must be the inputs of f, which are zero or negative.
  right: 'The condition y <= 0 keeps the minus sign: f^{−1}(x) = −√{x}, and −√{9} = −3.'
- wrong: 'For f(x) = [[2x + 1|x − 3]]: from x(y − 3) = 2y + 1, divide by x and add 3 to get y = [[2y + 1|x]] + 3, and stop there.'
  why: y is alone on the left but still appears on the right. You cannot compute y from x with this, so it is not solved.
  right: 'Distribute, gather the y terms, factor: xy − 2y = 3x + 1, so y(x − 2) = 3x + 1 and f^{−1}(x) = [[3x + 1|x − 2]].'
- wrong: 'f(x) = x² on all real numbers: swap to x = y², solve to y = ±√{x}, so f^{−1}(x) = ±√{x}.'
  why: 'This is a case where the method does not apply. ±√{x} gives two outputs for one input, so it is not a function. The cause is that f fails the horizontal line test: 3 and −3 share the output 9.'
  right: Restrict the domain first. On x >= 0 the inverse function is √{x}. On x <= 0 it is −√{x}.
```

## Tips

- Four words to carry: write, swap, solve, check.
- The ten-second check: send one number through f, then send the result through f^{−1}. If you do not land on your starting number, there is a slip. Pick a starting number that keeps the arithmetic clean, and avoid 0 and 1, which can hide mistakes.
- A number check catches errors but does not prove the answer. Composing both ways and getting x each time is the proof.
- For a linear function you can skip the swap: list the steps f does, reverse the order, and replace each step with its opposite. Use the swap method to confirm.
- With y on the top and the bottom, say the plan out loud: clear, gather, factor, divide.
- After any square root, look back at the domain of f. Inputs of f are outputs of f^{−1}, so keep the sign whose outputs lie in that domain. For x² itself, x >= 0 keeps +√ and x <= 0 keeps −√.
- The domain of f^{−1} is the range of f, not whatever the finished formula seems to allow. Example: f(x) = √{x} has outputs that are zero or more, so its inverse is x² with x >= 0 only, even though the formula x² accepts any number.
- Do not memorize a formula for the inverse of [[ax + b|cx + d]]. The four moves rebuild it in under a minute, and a memorized formula with one wrong sign is worse than none.

## Reminders

```quarry-remind
- skill: Undoing steps in reverse order
  text: 'To solve 2x + 3 = 11, undo the last step first: subtract 3 to get 2x = 8, then divide by 2 to get x = 4.'
- skill: Clearing a fraction
  text: 'Multiply both sides by the bottom and the bottom cancels: if 6 = [[12|n]], then 6n = 12, so n = 2.'
- skill: Distributing
  text: 'A number or letter outside a bracket multiplies every term inside: x(y − 3) = xy − 3x. With numbers: 2(5 − 3) = 2 · 5 − 2 · 3 = 4.'
- skill: Factoring out a common letter
  text: 'When every term has the same letter, pull it to the front: xy − 2y = y(x − 2). Check by distributing back: y · x − y · 2.'
- skill: Two square roots
  text: Both 3² = 9 and (−3)² = 9, so y² = 9 has two answers, y = 3 and y = −3, written y = ±3 and read plus or minus 3. The symbol √{9} alone means only 3, the one that is not negative.
- skill: A negative on the bottom of a fraction
  text: 'Multiply the top and the bottom by −1 to move the sign: [[x − 9|−2]] = [[9 − x|2]]. Every sign on top changes.'
- skill: Domain and range trade places
  text: The inputs of f^{−1} are the outputs of f, and the outputs of f^{−1} are the inputs of f. If f takes only x >= 0, then f^{−1} gives only y >= 0.
- skill: Checking that two functions are inverses
  text: 'Compose both ways and get x each time. For f(x) = x + 6 and g(x) = x − 6: f(g(x)) = (x − 6) + 6 = x and g(f(x)) = (x + 6) − 6 = x.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one step, adding'
  q: 'Find f^{−1}(x) for f(x) = x + 6. In plain words: f adds 6. Find the rule that takes each output back.'
  steps:
  - do: Write y = x + 6.
    because: y names the output. The graph is a slanted line, so f is a one-to-one function and an inverse function exists.
  - do: 'Swap the letters: x = y + 6.'
    because: The inverse function uses the pairs turned around.
  - do: 'Subtract 6 from both sides: x − 6 = y.'
    because: Subtracting 6 undoes adding 6 and leaves y alone.
  - do: 'Rename y: f^{−1}(x) = x − 6.'
    because: y alone is the output of the inverse function.
  a: f^{−1}(x) = x − 6
  check: 'f(10) = 16 and f^{−1}(16) = 16 − 6 = 10. By composing: f(f^{−1}(x)) = (x − 6) + 6 = x.'
  visual:
    kind: machine
    params:
      input: "10"
      rule: add 6
      output: "16"
    caption: f turns 10 into 16, so the inverse must turn 16 back into 10.
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-1-one-step-adding
- title: 'Rung 2: two steps, with a negative number in front of x'
  q: 'Find f^{−1}(x) for f(x) = 9 − 2x. In plain words: f multiplies its input by −2, then adds 9. Find the rule that runs this backwards.'
  steps:
  - do: 'Write y = 9 − 2x, then swap: x = 9 − 2y.'
    because: The graph is a slanted line, so f is a one-to-one function. The swap turns every pair around.
  - do: 'Subtract 9 from both sides: x − 9 = −2y.'
    because: This removes the 9 from the side that holds y. The minus sign stays with the 2.
  - do: 'Divide both sides by −2: y = [[x − 9|−2]].'
    because: The number multiplying y is −2, not 2, so that is what you divide by.
  - do: 'Tidy the signs: y = [[9 − x|2]].'
    because: 'Multiplying the top and the bottom by −1 keeps the value and changes every sign: −(x − 9) = 9 − x.'
  - do: 'Rename y: f^{−1}(x) = [[9 − x|2]].'
    because: y alone is the output of the inverse function.
  a: f^{−1}(x) = [[9 − x|2]]
  check: 'f(1) = 9 − 2 = 7 and f^{−1}(7) = [[9 − 7|2]] = [[2|2]] = 1. A second number: f(4) = 9 − 8 = 1 and f^{−1}(1) = [[9 − 1|2]] = [[8|2]] = 4. By composing: f(f^{−1}(x)) = 9 − 2 · [[9 − x|2]] = 9 − (9 − x) = x.'
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-2-two-steps-with-a-negative-number-in-front-of-x
- title: 'Rung 3: a linear formula written as one fraction'
  q: 'Find f^{−1}(x) for f(x) = [[2x + 5|3]]. In plain words: f doubles its input, adds 5, then divides by 3. Find the rule that undoes all three steps.'
  steps:
  - do: 'Write y = [[2x + 5|3]], then swap: x = [[2y + 5|3]].'
    because: The bottom is only a number, so this is still a slanted line and a one-to-one function.
  - do: 'Multiply both sides by 3: 3x = 2y + 5.'
    because: Dividing by 3 was the last step done, so it is undone first.
  - do: 'Subtract 5 from both sides: 3x − 5 = 2y.'
    because: Adding 5 was the step before that.
  - do: 'Divide both sides by 2: y = [[3x − 5|2]].'
    because: Doubling was the first step done, so it is undone last.
  - do: 'Rename y: f^{−1}(x) = [[3x − 5|2]].'
    because: y alone is the output of the inverse function.
  a: f^{−1}(x) = [[3x − 5|2]]
  check: 'f(2) = [[4 + 5|3]] = [[9|3]] = 3 and f^{−1}(3) = [[9 − 5|2]] = [[4|2]] = 2. By composing: f(f^{−1}(x)) = [[(3x − 5) + 5|3]] = [[3x|3]] = x, since 2 · [[3x − 5|2]] = 3x − 5.'
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-3-a-linear-formula-written-as-one-fraction
- title: 'Rung 4: x on the bottom only'
  q: 'Find f^{−1}(x) for f(x) = [[3|x − 2]]. In plain words: f subtracts 2 from its input, then divides 3 by the result. Find the rule that takes each output back.'
  steps:
  - do: 'Note the domain of f: x ≠ 2. Then write y = [[3|x − 2]] and swap: x = [[3|y − 2]].'
    because: x = 2 would make the bottom zero. The graph is y = [[1|x]] stretched and shifted, which no horizontal line meets twice, so f is a one-to-one function.
  - do: 'Multiply both sides by (y − 2): x(y − 2) = 3.'
    because: Multiplying by the bottom cancels it, so y is no longer trapped under a fraction bar.
  - do: 'Divide both sides by x: y − 2 = [[3|x]].'
    because: 'x multiplies the bracket, so dividing by x frees it. This is allowed because x is never 0 here: x stands for an output of f, and 3 divided by a number is never 0.'
  - do: 'Add 2 to both sides: y = [[3|x]] + 2.'
    because: This undoes the subtraction and leaves y alone.
  - do: 'Rename and state the domain: f^{−1}(x) = [[3|x]] + 2, with x ≠ 0.'
    because: The domain of f^{−1} is the range of f, and f never gives the output 0.
  a: |-
    f^{−1}(x) = [[3|x]] + 2
    Domain of f^{−1}: x ≠ 0
  check: 'f(5) = [[3|5 − 2]] = [[3|3]] = 1 and f^{−1}(1) = [[3|1]] + 2 = 5. A second number: f(3) = [[3|1]] = 3 and f^{−1}(3) = [[3|3]] + 2 = 1 + 2 = 3.'
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-4-x-on-the-bottom-only
- title: 'Rung 5: x on the top and the bottom'
  q: 'Find f^{−1}(x) for f(x) = [[2x + 1|x − 3]]. In plain words: find the formula that takes each output of f back to its input. After the swap, y will show up twice.'
  steps:
  - do: 'Note the domain of f: x ≠ 3. Write y = [[2x + 1|x − 3]] and swap: x = [[2y + 1|y − 3]].'
    because: The graph is a shifted, stretched copy of y = [[1|x]], so f is a one-to-one function and an inverse function exists.
  - do: 'Multiply both sides by (y − 3): x(y − 3) = 2y + 1.'
    because: This clears the fraction.
  - do: 'Distribute on the left: xy − 3x = 2y + 1.'
    because: x multiplies each term inside the bracket. Now you can see both y terms.
  - do: 'Subtract 2y from both sides and add 3x to both sides: xy − 2y = 3x + 1.'
    because: Every term with y is now on the left and every term without y is on the right.
  - do: 'Factor y out on the left: y(x − 2) = 3x + 1.'
    because: Both left terms contain y. Two y's have become one, which is the point of this move.
  - do: 'Divide both sides by (x − 2): y = [[3x + 1|x − 2]].'
    because: The bracket multiplies y, so dividing by it leaves y alone.
  - do: 'Rename and state the domain: f^{−1}(x) = [[3x + 1|x − 2]], with x ≠ 2.'
    because: x = 2 would make the bottom zero. It is also the one output f never reaches.
  a: |-
    f^{−1}(x) = [[3x + 1|x − 2]]
    Domain of f^{−1}: x ≠ 2
  check: 'f(4) = [[8 + 1|4 − 3]] = [[9|1]] = 9 and f^{−1}(9) = [[27 + 1|9 − 2]] = [[28|7]] = 4. A second number: f(2) = [[5|−1]] = −5 and f^{−1}(−5) = [[−15 + 1|−5 − 2]] = [[−14|−7]] = 2.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 7
      h: 3
      k: 2
      xr:
      - -8
      - 14
      yr:
      - -8
      - 14
      compare:
        fn: recip
        a: 7
        h: 2
        k: 3
      marks:
      - asymptotes
      points:
      - - 4
        - 9
        - (4, 9)
      - - 9
        - 4
        - (9, 4)
    caption: The solid curve is f and the dashed curve is its inverse, and the point (4, 9) on one matches (9, 4) on the other.
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-5-x-on-the-top-and-the-bottom
- title: 'Rung 6: top and bottom, with numbers in front of every x'
  q: 'Find f^{−1}(x) for f(x) = [[3x − 4|2x + 5]]. In plain words: the same job as rung 5, with more signs to watch.'
  steps:
  - do: 'Write y = [[3x − 4|2x + 5]] and swap: x = [[3y − 4|2y + 5]].'
    because: The graph is again a shifted, stretched copy of y = [[1|x]], so f is a one-to-one function.
  - do: 'Multiply both sides by (2y + 5): x(2y + 5) = 3y − 4.'
    because: This clears the fraction.
  - do: 'Distribute on the left: 2xy + 5x = 3y − 4.'
    because: x multiplies both terms in the bracket.
  - do: 'Subtract 3y from both sides and subtract 5x from both sides: 2xy − 3y = −5x − 4.'
    because: Terms with y go left, terms without y go right. Each term changes sign when it crosses over.
  - do: 'Factor y out: y(2x − 3) = −5x − 4.'
    because: 'Check by distributing back: y · 2x − y · 3 = 2xy − 3y.'
  - do: 'Divide both sides by (2x − 3): y = [[−5x − 4|2x − 3]].'
    because: This leaves y alone.
  - do: 'Tidy the signs: y = [[5x + 4|3 − 2x]].'
    because: Multiplying the top and the bottom by −1 changes every sign and keeps the value. Either form is correct.
  - do: 'Rename and state the domain: f^{−1}(x) = [[5x + 4|3 − 2x]], with x ≠ [[3|2]].'
    because: The bottom 3 − 2x is zero when x = [[3|2]], so that input is thrown out.
  a: |-
    f^{−1}(x) = [[5x + 4|3 − 2x]]
    Domain of f^{−1}: x ≠ [[3|2]]
  check: 'f(−2) = [[−6 − 4|−4 + 5]] = [[−10|1]] = −10 and f^{−1}(−10) = [[−50 + 4|3 + 20]] = [[−46|23]] = −2. A second number: f(−3) = [[−9 − 4|−6 + 5]] = [[−13|−1]] = 13 and f^{−1}(13) = [[65 + 4|3 − 26]] = [[69|−23]] = −3.'
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-6-top-and-bottom-with-numbers-in-front-of-every-x
- title: 'Rung 7: x² on the other half, x <= 0'
  q: 'Find f^{−1}(x) for f(x) = x² with x <= 0. In plain words: f squares numbers that are zero or negative. Find the rule that takes each square back to the number it came from.'
  steps:
  - do: Confirm an inverse function exists.
    because: On x <= 0 the graph is the left half of the bowl, which falls all the way. No horizontal line meets it twice, so on this restricted domain f is a one-to-one function.
  - do: 'Write y = x² with x <= 0, then swap everywhere: x = y² with y <= 0.'
    because: After the swap, y stands for an old input, and old inputs were zero or negative.
  - do: 'Take the square root of both sides: y = ±√{x}.'
    because: Both √{x} and −√{x} square to x. Write both, then choose.
  - do: 'Keep the minus sign: y = −√{x}.'
    because: The condition y <= 0 rules out the plus sign, since √{x} is above zero whenever x > 0.
  - do: 'Rename and state the domain: f^{−1}(x) = −√{x}, with x >= 0.'
    because: The domain of f^{−1} is the range of f, and squares are never below zero.
  a: |-
    f^{−1}(x) = −√{x}
    Domain of f^{−1}: x >= 0
  check: f(−4) = (−4)² = 16 and f^{−1}(16) = −√{16} = −4, the number we started with. The plus sign would have returned 4, which is not in the domain of f.
  visual:
    kind: number_line
    params:
      lo: null
      hi: 0
      hi_closed: true
      notation: true
    caption: The inputs of f are zero and everything to its left, so the outputs of the inverse must land there too.
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-7-x2-on-the-other-half-x-0
- title: 'Rung 8: a shifted square on a restricted domain'
  q: 'Find f^{−1}(x) for f(x) = (x − 1)² + 2 with x >= 1. In plain words: f subtracts 1, squares, then adds 2, and only inputs of 1 or more are allowed. Find the rule that runs this backwards, and its domain.'
  steps:
  - do: Confirm an inverse function exists.
    because: For x >= 1 the bracket x − 1 is zero or more, and two different numbers that are zero or more never have the same square. So no two inputs share an output.
  - do: 'Find the range of f: outputs are 2 or more.'
    because: (x − 1)² is never below zero, and it equals zero at x = 1. Adding 2 makes the smallest output 2.
  - do: 'Write y = (x − 1)² + 2 with x >= 1, then swap everywhere: x = (y − 1)² + 2 with y >= 1.'
    because: The domain condition travels with the swap.
  - do: 'Subtract 2 from both sides: x − 2 = (y − 1)².'
    because: Adding 2 was the last step done, so it is undone first. The squared piece is now alone.
  - do: 'Take the square root of both sides: y − 1 = ±√{x − 2}.'
    because: Both √{x − 2} and −√{x − 2} square to x − 2. The whole of x − 2 sits inside the root.
  - do: 'Keep the plus sign: y − 1 = √{x − 2}.'
    because: y >= 1 means y − 1 is zero or more, so it cannot equal a negative number.
  - do: 'Add 1 to both sides: y = 1 + √{x − 2}.'
    because: This undoes the subtraction inside the bracket and leaves y alone.
  - do: 'Rename and state the domain: f^{−1}(x) = 1 + √{x − 2}, with x >= 2.'
    because: The domain of f^{−1} is the range of f, which is 2 or more. It also keeps the inside of the root from going below zero.
  a: |-
    f^{−1}(x) = 1 + √{x − 2}
    Domain of f^{−1}: x >= 2
  check: 'f(4) = (4 − 1)² + 2 = 9 + 2 = 11 and f^{−1}(11) = 1 + √{11 − 2} = 1 + √{9} = 1 + 3 = 4. At the edge: f(1) = 0 + 2 = 2 and f^{−1}(2) = 1 + √{0} = 1.'
  visual:
    kind: graph
    params:
      fn: square
      h: 1
      k: 2
      xr:
      - 1
      - 5
      yr:
      - 0
      - 12
      marks:
      - vertex
      points:
      - - 4
        - 11
        - (4, 11)
    caption: Only the right half of the bowl is kept, starting at its lowest point (1, 2), so every height from 2 up is reached once.
  id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/ladder/rung-8-a-shifted-square-on-a-restricted-domain
```

## Flash cards

```quarry-flash
- id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/flash/what-are-the-three-main-moves
  q: What are the three main moves for finding the inverse function of a one-to-one formula?
  a: |-
    Write y in place of f(x).
    Swap the letters x and y.
    Solve for y, then name the result f^{−1}(x).
- id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/flash/why-does-trading-the-letters-x
  q: Why does trading the letters x and y produce the inverse function?
  a: The equation y = f(x) is a list of pairs, each input with its output. Trading the letters turns every pair around at once. Solving for y then makes the equation read output = rule again.
- id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/flash/f-x-x2-with-x
  q: f(x) = x² with x <= 0. After the swap you have x = y² with y <= 0. What is f^{−1}(x)?
  a: |-
    f^{−1}(x) = −√{x}.
    Write y = ±√{x} first, then keep the sign that fits y <= 0.
    Check: f(−3) = 9, and −√{9} = −3, the number you started with.
- id: college-algebra/inverse-functions/finding-the-inverse-of-a-formula-by-swapping-and-solving/flash/f-x-2x-3-wraps
  q: 'f(x) = 2x + 3 wraps the input: double it, then add 3. What is the unwrapping recipe, and how do you check it?'
  a: |-
    Opposite moves in the opposite order, like taking the ribbon off before the paper: subtract 3, then halve.
    f^{−1}(x) = [[x − 3|2]].
    Check: f(1) = 5, and f^{−1}(5) = [[5 − 3|2]] = 1.
```
