---
id: "9adabf75-e68d-5a5a-989b-eb5f01fb0fc8"
slug: finding-the-inverse-of-a-quadratic-on-a-cut-domain
title: Finding the inverse of a quadratic on a cut domain
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Finding the inverse of a quadratic on a cut domain

## In plain words

Think about putting on socks, then shoes. To undo that, you take off the shoes first, then the socks: the same steps, in backward order, each one reversed. Finding an inverse function works the same way. If f squares an input and then adds 3, the inverse subtracts 3 and then undoes the square. Undoing the square is the one step that needs care. Suppose a friend says: I am 2 blocks from your home. That does not say east or west. Undoing a square has the same problem: a square above 0 comes from two numbers, one plus and one minus. The restricted domain from the last lesson is the missing direction. It tells you which half of the parabola was kept, and that picks the sign.

## Picture

```quarry-visual
kind: graph
params:
  fn: sqrt
  a: 1
  b: 1
  h: 2
  k: 3
  xr:
  - 0
  - 12
  yr:
  - -1
  - 7
  compare:
    fn: sqrt
    a: -1
    b: 1
    h: 2
    k: 3
  points:
  - - 2
    - 3
    - (2, 3)
  - - 6
    - 5
    - (6, 5)
  - - 6
    - 1
    - (6, 1)
  hlines:
  - 3
caption: The solid curve is 3 + √{x − 2} and the dashed curve is 3 − √{x − 2}; the restricted domain x ≥ 3 of f becomes the range of the inverse, so the inverse's outputs sit at or above the line y = 3, and only the solid curve stays there.
```

![The graph of y = √(x − 2) + 3 for x from 0 to 12, solid, beside y = −√(x − 2) + 3, dashed.](./assets/diagrams/finding-the-inverse-of-a-quadratic-on-a-cut-domain-picture-1.svg)

![The graph of y = √(x − 2) + 3 for x from 0 to 12, solid, beside y = −√(x − 2) + 3, dashed.](./assets/diagrams/finding-the-inverse-of-a-quadratic-on-a-cut-domain-picture-2.svg)

![The graph of y = √(x − 2) + 3 for x from 0 to 12, solid, beside y = −√(x − 2) + 3, dashed.](./assets/diagrams/finding-the-inverse-of-a-quadratic-on-a-cut-domain-picture-3.svg)

## Why it works

A function sends an input x to an output y. The inverse function runs the other way: its input is the old output and its output is the old input. Swapping the letters x and y in the equation writes exactly that trade, and solving for y puts the new output alone. The square root step gives two candidates because two numbers share each square above 0: 3² = 9 and (−3)² = 9. Only the square 0 comes from one number. Only one candidate lies in the restricted domain, so only one sign returns the input you started with. The other sign is the inverse of the half that was cut away.

## The rule

For f(x) = a(x − h)² + k on the restricted domain x ≥ h, the inverse function is f⁻¹(x) = h + √{(x − k) ÷ a}. On the restricted domain x ≤ h it is f⁻¹(x) = h − √{(x − k) ÷ a}. The domain of f⁻¹ is the range of f, and the range of f⁻¹ is the restricted domain of f.

## How to do it

1. Write y in place of f(x), and write the restricted domain (the cut domain) beside it as a note, for example x ≥ 3.
2. Swap x and y everywhere: in the equation and in the note. The note x ≥ 3 becomes y ≥ 3, because y now stands for the old inputs.
3. Solve for y. Undo the outside steps first, in backward order: the number added or subtracted, then the number multiplying, until the squared part stands alone.
4. Take the square root of both sides and write ± in front of the root. Both signs are candidates at this point.
5. Choose the sign by reading the note. If the note says y ≥ h, keep the plus sign. If it says y ≤ h, keep the minus sign.
6. Finish getting y alone, then rename y as f⁻¹(x).
7. State the domain of f⁻¹. It is the range of f: the outputs of f are the inputs of f⁻¹.
8. Check with one number that is not the vertex. Put it through f, put the result through f⁻¹, and confirm you are back where you started.

## Table

```quarry-table
head:
- Half kept
- Note after the swap
- Sign of the root
- Example with (x − 3)² + 2
rows:
- - 'Right half: x ≥ h'
  - y ≥ h, so y − h is 0 or more
  - +
  - 'On x ≥ 3: f⁻¹(x) = 3 + √{x − 2}'
- - 'Left half: x ≤ h'
  - y ≤ h, so y − h is 0 or less
  - −
  - 'On x ≤ 3: f⁻¹(x) = 3 − √{x − 2}'
```

## Worked example

```quarry-example
title: A shifted parabola with the right half kept
q: Find the inverse function of f(x) = (x − 3)² + 2 on the restricted domain x ≥ 3, and state the domain of the inverse.
steps:
- do: Say what is asked. f takes an input that is 3 or more and gives an output. You want the rule that takes each output back to the input that made it.
  because: 'That is what an inverse function does: it runs f backward.'
- do: Write y = (x − 3)² + 2, with the note x ≥ 3.
  because: y is a shorter name for the output f(x), and the note keeps the restricted domain in view.
- do: 'Swap x and y: x = (y − 3)² + 2, with the note y ≥ 3.'
  because: The inverse trades the roles of input and output. The note swaps too, since y now stands for the old inputs.
- do: 'Subtract 2 from both sides: x − 2 = (y − 3)².'
  because: Adding 2 was the last thing f did, so it is the first thing to undo. This leaves the squared bracket alone.
- do: 'Take the square root of both sides: y − 3 = ±√{x − 2}.'
  because: Two numbers have the same square, so the root step must offer both signs for now.
- do: 'Choose the sign. The note says y ≥ 3, so y − 3 is 0 or more. Keep the plus sign: y − 3 = √{x − 2}.'
  because: The symbol √ never gives a negative number, so the plus root matches a quantity that is 0 or more. The minus root would make y − 3 negative for every x above 2, which the note forbids.
- do: 'Add 3 to both sides: y = 3 + √{x − 2}. Rename y: f⁻¹(x) = 3 + √{x − 2}.'
  because: y is now alone, and y is the output of the inverse.
- do: 'State the domain of the inverse: x ≥ 2.'
  because: 'The inverse takes the outputs of f as its inputs. A square is 0 or more, so (x − 3)² + 2 is 2 or more. The root agrees: x − 2 must not be negative.'
a: |-
  f⁻¹(x) = 3 + √{x − 2}
  Domain of f⁻¹: x ≥ 2, which is [2, ∞)
  Range of f⁻¹: y ≥ 3, the restricted domain of f
check: 'Send a number on a round trip. Start with 5, which is in the restricted domain. f(5) = (5 − 3)² + 2 = 4 + 2 = 6. Then f⁻¹(6) = 3 + √{6 − 2} = 3 + √4 = 3 + 2 = 5. You are back at 5. The other sign fails: 3 − √4 = 1, and 1 is not in x ≥ 3. A second trip: f(7) = 4² + 2 = 18, and f⁻¹(18) = 3 + √16 = 3 + 4 = 7.'
visual:
  kind: compose
  params:
    x: "5"
    inner: 'f: subtract 3, square, add 2'
    mid: "6"
    outer: 'f⁻¹: subtract 2, take the root, add 3'
    out: "5"
  caption: The number 5 goes through f and comes out as 6, then goes through f⁻¹ and comes back as 5.
id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/example
```

## The trap

Writing the plus root out of habit. The root step always produces ±, and the plus sign is right only when the right half of the parabola was kept. When the restricted domain is x ≤ h, the answer needs the minus sign. To avoid the mistake, carry the domain note through the swap, read it before you choose the sign, and test one number that is not the vertex.

## Other ways to see it

```quarry-ways
- label: As a story
  text: 'Your home is at 3 on a number line. Someone says: I am 2 blocks from your home. That could be 5 or it could be 1. The square in (y − 3)² does the same thing: its value depends only on how far y is from 3, not on which way. If you know the person only walks east of home, which is y ≥ 3, the answer is 3 + 2 = 5. If the person only walks west, which is y ≤ 3, the answer is 3 − 2 = 1. The restricted domain is the direction.'
  visual:
    kind: number_line
    params:
      lo: 3
      hi: null
      lo_closed: true
      notation: false
      marks:
      - - 1
        - "1"
      - - 3
        - home
      - - 5
        - "5"
    caption: Both 1 and 5 sit 2 steps from home at 3, but only 5 is on the shaded side that was kept.
- label: With small numbers
  text: 'Take f(x) = x². Both 3 and −3 square to 9, so the output 9 has two inputs and cannot be sent back to one place. Keep only x ≥ 0, and the input was 3: the inverse is √x, because √9 = 3. Keep only x ≤ 0, and the input was −3: the inverse is −√x, because −√9 = −3. The formula for f is the same both times, yet the inverses differ. The restricted domain is the only thing that tells them apart.'
  visual:
    kind: mapping
    params:
      pairs:
      - - −3
        - "9"
      - - "3"
        - "9"
      ok: true
    caption: Two inputs, −3 and 3, land on the same output 9, so the trip back must know which half was kept.
- label: As a table read backward
  text: 'The table shows f(x) = (x − 3)² + 2 on x ≥ 3. To read f, start in the top row and go down. To read the inverse, start in the bottom row and go up: find 6 in the output row, and the input above it is 5. So f⁻¹(6) = 5. The formula 3 + √{x − 2} does the same job without a table: 3 + √{6 − 2} = 3 + 2 = 5.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 3
      - 4
      - 5
      - 6
      "y":
      - 2
      - 3
      - 6
      - 11
      solve: 6
    caption: 'The up arrow from the output 6 to the input 5 is the inverse at work: f⁻¹(6) = 5.'
- label: Why it must be true
  text: After the swap you reach (y − 3)² = x − 2, so y − 3 is either √{x − 2} or −√{x − 2}. The symbol √ always gives 0 or more. If the note says y ≥ 3, then y − 3 is 0 or more, so +√{x − 2} fits for every x ≥ 2, where the root is defined; −√{x − 2} fits only at x = 2, where both signs give 0. If the note says y ≤ 3, then y − 3 is 0 or less, so −√{x − 2} fits for every x ≥ 2. One note allows one formula. Nothing is left to guess.
- label: As a rule of thumb
  text: 'Right half, plus root. Left half, minus root. The right half of a parabola holds the inputs at or to the right of the vertex''s x value h, so the inverse must add the root to reach them. The left half holds the inputs at or to the left of h, so the inverse must subtract the root. If you forget which is which, test one number: the wrong sign sends you to the half that was cut away.'
  visual:
    kind: note
    params:
      lines:
      - 'Right half kept (x ≥ h): h + √{...}'
      - 'Left half kept (x ≤ h): h − √{...}'
      - Unsure? Test a number that is not the vertex.
    caption: The sign in front of the root points to the half of the parabola that was kept.
```

## Ways to say and write it

```quarry-forms
words: 'Say f⁻¹(x) as: f inverse of x. Say the method as: swap, solve, choose the sign.'
sentence: The inverse function of a quadratic on its restricted domain is the rule that takes each output of the quadratic back to the one input, on the kept half, that made it.
math:
- f⁻¹(x)
- f(a) = b means f⁻¹(b) = a
- y = (x − h)² + k with x ≥ h becomes x = (y − h)² + k with y ≥ h
- f⁻¹(x) = h + √{x − k} on [k, ∞) when the right half was kept
- f⁻¹(x) = h − √{x − k} on [k, ∞) when the left half was kept
analogy: Socks, then shoes on the way out. Shoes, then socks on the way back. The same steps, backward, each one reversed.
visual:
  kind: note
  params:
    lines:
    - 'Start: y = (x − 3)² + 2, x ≥ 3'
    - 'Swap: x = (y − 3)² + 2, y ≥ 3'
    - 'Root: y − 3 = ±√{x − 2}'
    - Note says y ≥ 3, so keep +
    - f⁻¹(x) = 3 + √{x − 2}, x ≥ 2
  caption: 'The whole method on one card: the domain note travels through the swap and then decides the sign.'
```

## Strategy

```quarry-strategy
title: Finding the inverse of a quadratic on a restricted domain
steps:
- Write y = the formula, and beside it the restricted domain as a note.
- Swap x and y in the equation and in the note.
- Undo the outside steps in backward order until the squared part stands alone.
- Take the square root of both sides and write ±.
- 'Read the note to choose the sign: y ≥ h keeps +, y ≤ h keeps −.'
- Finish solving for y and rename it f⁻¹(x).
- 'State the domain of f⁻¹: it is the range of f.'
- 'Check with one number that is not the vertex: through f, then through f⁻¹, and back.'
flow:
- ask: Does the quadratic come with a restricted domain that makes it a one-to-one function?
  "yes": Go on.
  "no": Stop. Cut the domain at the vertex first, as in the last lesson.
- ask: After the swap, is a number added or subtracted outside the square?
  "yes": Undo it first, on both sides.
  "no": Go on.
- ask: Is a number multiplying the squared part?
  "yes": Divide both sides by it before taking the root.
  "no": Take the root now.
- ask: Does the note say y ≥ h, meaning the right half was kept?
  "yes": Keep the plus sign in front of the root.
  "no": The note says y ≤ h, the left half. Keep the minus sign.
- ask: Does your check number come back to itself?
  "yes": Done. Write the inverse with its domain.
  "no": Look at the sign of the root first, then at the order of the undo steps.
```

## Common mistakes

```quarry-counter
- wrong: For f(x) = x² − 4 on x ≤ 0, writing f⁻¹(x) = √{x + 4}.
  why: 'The symbol √ gives 0 or more, but every answer must land in x ≤ 0. Test it: f(−3) = 5, yet √{5 + 4} = 3, not −3.'
  right: 'The left half was kept, so take the minus sign: f⁻¹(x) = −√{x + 4}. Then f⁻¹(5) = −3.'
- wrong: 'Leaving both signs in the answer: f⁻¹(x) = 3 ± √{x − 2}.'
  why: That gives two outputs for one input, for example 5 and 1 when x = 6. A function gives one output for each input, so this is not a function.
  right: Use the restricted domain to keep one sign. For x ≥ 3 the answer is f⁻¹(x) = 3 + √{x − 2}.
- wrong: Swapping x and y in the equation but leaving the note as x ≥ 3.
  why: After the swap the old inputs are called y. A note that still says x ≥ 3 now describes the wrong letter, and it gives no help when the sign is chosen.
  right: 'Swap the note too: x ≥ 3 becomes y ≥ 3. Then y − 3 is 0 or more, and the plus sign follows.'
- wrong: 'Taking the root too early: from x = y² + 5, writing √x = y + √5.'
  why: A root cannot be split across a plus sign. √{9 + 16} = √25 = 5, but √9 + √16 = 3 + 4 = 7.
  right: 'Move the 5 first: x − 5 = y². Then take the root of each whole side: y = ±√{x − 5}.'
- wrong: Reading f⁻¹(x) as 1 ÷ f(x).
  why: The small −1 is part of the name, not a power. For f(x) = x² + 5 on x ≥ 0, f(2) = 9, so the inverse must send 9 back to 2. But 1 ÷ f(9) = [[1|86]].
  right: f⁻¹(x) = √{x − 5}, and f⁻¹(9) = √4 = 2.
- wrong: Looking for the inverse function of f(x) = x² − 4 on all real numbers, with no restricted domain.
  why: The method does not apply here. f(3) = 5 and f(−3) = 5, so the output 5 has two inputs and f is not a one-to-one function. No single sign can send 5 back to both.
  right: Cut the domain at the vertex first. On x ≥ 0 the inverse is √{x + 4}. On x ≤ 0 it is −√{x + 4}.
```

## Tips

- Memory device: right half, plus root. Left half, minus root.
- Check with a number that is not the vertex. At the vertex the root is 0, so both signs give the same value and a wrong sign slips through.
- Read f as a list of steps, then write the list backward with opposite steps. For (x − 3)² + 2: subtract 3, square, add 2. Backward: subtract 2, take the root, add 3. That is 3 + √{x − 2}.
- Domain and range trade places. Whatever comes out of f goes into f⁻¹, and whatever went into f comes out of f⁻¹.
- Do not memorize the general formula in the rule. The steps rebuild it in ten seconds, and they still work when the numbers are awkward.
- In the finished answer, the number standing outside the root is the x value of the vertex, the place where the domain was cut. If it is not, recheck the last step.

## Reminders

```quarry-remind
- skill: The square root step and its sign
  text: If a square equals 9, the thing squared is 3 or −3. Write this as ±√9, read plus or minus root 9.
- skill: The symbol √ is never negative
  text: √9 means 3 only. To get −3 you must write −√9.
- skill: Same move on both sides
  text: 'An equation stays true when both sides get the same change: x = y² + 5 becomes x − 5 = y² after subtracting 5 from both sides.'
- skill: Undo in backward order
  text: 'To undo times 2 then add 3, subtract 3 first, then divide by 2. From 2y + 3 = 11: 2y = 8, then y = 4.'
- skill: A square is never negative
  text: (x − 3)² is 0 or more for every x, so (x − 3)² + 2 is 2 or more. That gives the range of f.
- skill: The domain of a square root
  text: 'The inside of a square root must be 0 or more: √{x − 2} needs x − 2 ≥ 0, so x ≥ 2.'
- skill: Flipping an inequality
  text: 'Multiplying or dividing both sides by a negative number flips the sign: −x ≥ −8 becomes x ≤ 8.'
- skill: One-to-one function
  text: 'Each output comes from one input only. x² on x ≥ 0 is one: the output 9 comes from 3 and from nothing else.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the plain square, right half kept'
  q: Find the inverse function of f(x) = x² on the restricted domain x ≥ 0.
  steps:
  - do: 'Say what is asked: f squares a number that is 0 or more. Find the rule that takes the square back to that number.'
    because: The inverse function runs f backward.
  - do: Write y = x², with the note x ≥ 0.
    because: y names the output, and the note records which half of the parabola was kept.
  - do: 'Swap x and y: x = y², with the note y ≥ 0.'
    because: The inverse trades input and output, so the letters trade places, in the note too.
  - do: 'Take the square root of both sides: y = ±√x.'
    because: A number and its negative have the same square, so both signs are candidates.
  - do: 'Choose the sign. The note says y ≥ 0, so keep the plus sign: y = √x.'
    because: √x is 0 or more, which matches the note. −√x would be 0 or less.
  - do: Write f⁻¹(x) = √x, with domain x ≥ 0.
    because: The inverse takes the outputs of f as its inputs, and a square is never negative.
  a: |-
    f⁻¹(x) = √x
    Domain of f⁻¹: x ≥ 0
  check: 'Round trip with 4: f(4) = 16, then f⁻¹(16) = √16 = 4. Round trip with 7: f(7) = 49, then √49 = 7. Both come back.'
  visual:
    kind: machine
    params:
      input: "9"
      rule: 'f⁻¹: take the square root, plus sign because x ≥ 0 was kept'
      output: "3"
    caption: The inverse machine takes the output 9 back to 3, the input on the kept half.
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/ladder/rung-1-the-plain-square-right-half-kept
- title: 'Rung 2: one outside step to undo first'
  q: Find the inverse function of f(x) = x² + 5 on the restricted domain x ≥ 0, and state its domain.
  steps:
  - do: 'Say what is asked: f squares an input that is 0 or more, then adds 5. Find the rule that goes from the result back to the input.'
    because: The inverse must undo both steps, the last one first.
  - do: 'Write y = x² + 5, with the note x ≥ 0. Swap: x = y² + 5, with the note y ≥ 0.'
    because: Swapping the letters trades input and output, and the note follows the old inputs to their new letter.
  - do: 'Subtract 5 from both sides: x − 5 = y².'
    because: Adding 5 was the last step of f, so it is undone first. The square now stands alone.
  - do: 'Take the square root of both sides: y = ±√{x − 5}.'
    because: The root step always offers both signs before the note is read.
  - do: 'Choose the sign. The note says y ≥ 0, so y = √{x − 5}. Rename: f⁻¹(x) = √{x − 5}.'
    because: The plus root is 0 or more, which is what the note demands.
  - do: 'State the domain: x ≥ 5.'
    because: 'x² is 0 or more, so the outputs of f are 5 or more, and those are the inputs of the inverse. The root agrees: x − 5 must be 0 or more.'
  a: |-
    f⁻¹(x) = √{x − 5}
    Domain of f⁻¹: x ≥ 5, which is [5, ∞)
  check: 'f(2) = 4 + 5 = 9, then f⁻¹(9) = √{9 − 5} = √4 = 2. Again with 6: f(6) = 36 + 5 = 41, then f⁻¹(41) = √{41 − 5} = √36 = 6.'
  visual:
    kind: number_line
    params:
      lo: 5
      hi: null
      lo_closed: true
      notation: true
    caption: The inverse accepts only 5 and above, because 5 is the smallest output f can make.
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/ladder/rung-2-one-outside-step-to-undo-first
- title: 'Rung 3: the left half, so the minus sign'
  q: Find the inverse function of f(x) = x² − 4 on the restricted domain x ≤ 0, and state its domain.
  steps:
  - do: 'Say what is asked: f squares an input that is 0 or less, then subtracts 4. Find the rule that returns that input, which is 0 or negative.'
    because: The answers of the inverse must land back in x ≤ 0, the half that was kept.
  - do: 'Write y = x² − 4, with the note x ≤ 0. Swap: x = y² − 4, with the note y ≤ 0.'
    because: The letters trade places, and the note now speaks about y.
  - do: 'Add 4 to both sides: x + 4 = y².'
    because: Subtracting 4 was the last step of f, so adding 4 undoes it and leaves the square alone.
  - do: 'Take the square root of both sides: y = ±√{x + 4}.'
    because: Both signs are candidates until the note is read.
  - do: 'Choose the sign. The note says y ≤ 0, so keep the minus sign: y = −√{x + 4}. Rename: f⁻¹(x) = −√{x + 4}.'
    because: √{x + 4} is 0 or more, so its negative is 0 or less for every x in the domain. The plus root is above 0 for every x except −4.
  - do: 'State the domain: x ≥ −4.'
    because: 'x² is 0 or more, so the outputs of f are −4 or more. The root agrees: x + 4 must be 0 or more.'
  a: |-
    f⁻¹(x) = −√{x + 4}
    Domain of f⁻¹: x ≥ −4, which is [−4, ∞)
  check: 'f(−3) = 9 − 4 = 5, then f⁻¹(5) = −√{5 + 4} = −√9 = −3. The plus root would give 3, which is not in x ≤ 0. Again with −1: f(−1) = 1 − 4 = −3, then f⁻¹(−3) = −√{−3 + 4} = −√1 = −1.'
  visual:
    kind: graph
    params:
      fn: sqrt
      a: -1
      b: 1
      h: -4
      k: 0
      xr:
      - -6
      - 8
      yr:
      - -4
      - 2
      marks:
      - domain
      - range
      points:
      - - -4
        - 0
        - (−4, 0)
      - - -3
        - -1
        - (−3, −1)
      - - 5
        - -3
        - (5, −3)
    caption: The graph of −√{x + 4} starts at x = −4 and never rises above 0, so every output lands in the kept half x ≤ 0.
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/ladder/rung-3-the-left-half-so-the-minus-sign
- title: 'Rung 4: a shifted vertex and the left half'
  q: Find the inverse function of f(x) = (x + 1)² − 6 on the restricted domain x ≤ −1, and state its domain.
  steps:
  - do: 'Say what is asked: f takes an input that is −1 or less, adds 1, squares, and subtracts 6. Find the rule that goes back to that input.'
    because: The bracket x + 1 is zero at x = −1, so the vertex is there and the left half was kept.
  - do: 'Write y = (x + 1)² − 6, with the note x ≤ −1. Swap: x = (y + 1)² − 6, with the note y ≤ −1.'
    because: Input and output trade letters, and the note goes with the old inputs.
  - do: 'Add 6 to both sides: x + 6 = (y + 1)².'
    because: Subtracting 6 was the last step of f, so it is undone first.
  - do: 'Take the square root of both sides: y + 1 = ±√{x + 6}.'
    because: The whole bracket y + 1 was squared, so the root gives back the whole bracket, with both signs possible.
  - do: 'Choose the sign. The note says y ≤ −1, so y + 1 is 0 or less. Keep the minus sign: y + 1 = −√{x + 6}.'
    because: The minus root is 0 or less for every x ≥ −6. The plus root is above 0 for every x except −6.
  - do: 'Subtract 1 from both sides: y = −1 − √{x + 6}. Rename: f⁻¹(x) = −1 − √{x + 6}.'
    because: This undoes the add 1 inside the bracket, the first thing f did and the last thing to undo.
  - do: 'State the domain: x ≥ −6.'
    because: '(x + 1)² is 0 or more, so the outputs of f are −6 or more. The root agrees: x + 6 must be 0 or more.'
  a: |-
    f⁻¹(x) = −1 − √{x + 6}
    Domain of f⁻¹: x ≥ −6, which is [−6, ∞)
  check: 'f(−4) = (−4 + 1)² − 6 = (−3)² − 6 = 9 − 6 = 3, then f⁻¹(3) = −1 − √{3 + 6} = −1 − 3 = −4. Again with −2: f(−2) = (−1)² − 6 = −5, then f⁻¹(−5) = −1 − √{−5 + 6} = −1 − 1 = −2.'
  visual:
    kind: compose
    params:
      x: −4
      inner: 'f: add 1, square, subtract 6'
      mid: "3"
      outer: 'f⁻¹: add 6, take the root, make it negative, subtract 1'
      out: −4
    caption: The input −4 becomes 3 under f and returns to −4 under f⁻¹, with the minus sign doing the work of the left half.
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/ladder/rung-4-a-shifted-vertex-and-the-left-half
- title: 'Rung 5: a number multiplying the square'
  q: Find the inverse function of f(x) = 3x² − 2 on the restricted domain x ≥ 0, and state its domain.
  steps:
  - do: 'Say what is asked: f squares an input that is 0 or more, multiplies by 3, then subtracts 2. Find the rule that goes back.'
    because: Three steps were done, so three steps are undone, in backward order.
  - do: 'Write y = 3x² − 2, with the note x ≥ 0. Swap: x = 3y² − 2, with the note y ≥ 0.'
    because: Input and output trade letters, and the note follows.
  - do: 'Add 2 to both sides: x + 2 = 3y².'
    because: Subtracting 2 was the last step of f, so it is undone first.
  - do: 'Divide both sides by 3: [[x + 2|3]] = y².'
    because: Multiplying by 3 was the step before that. The whole left side is divided, not only the x. The square now stands alone.
  - do: 'Take the square root of both sides: y = ±√{(x + 2) ÷ 3}.'
    because: The root covers the whole fraction. (x + 2) ÷ 3 is the same fraction written on one line so that all of it sits under the root.
  - do: 'Choose the sign. The note says y ≥ 0, so y = √{(x + 2) ÷ 3}. Rename: f⁻¹(x) = √{(x + 2) ÷ 3}.'
    because: The plus root is 0 or more, as the note requires.
  - do: 'State the domain: x ≥ −2.'
    because: "3x² is 0 or more, so the outputs of f are −2 or more. The root agrees: x + 2 must be 0 or more."
  a: |-
    f⁻¹(x) = √{(x + 2) ÷ 3}
    Domain of f⁻¹: x ≥ −2, which is [−2, ∞)
  check: 'f(2) = 3 · 4 − 2 = 10, then f⁻¹(10) = √{(10 + 2) ÷ 3} = √{12 ÷ 3} = √4 = 2. Again with 4: f(4) = 3 · 16 − 2 = 46, then f⁻¹(46) = √{48 ÷ 3} = √16 = 4. Gotcha: dividing first and adding 2 afterward gives √{10 ÷ 3 + 2}, which is about 2.31 (rounded), not 2.'
  visual:
    kind: balance
    params:
      left: x + 2
      right: "3y²"
    caption: Both sides must be divided by 3 as whole sides, so the left side becomes the single fraction with x + 2 on top.
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/ladder/rung-5-a-number-multiplying-the-square
- title: 'Rung 6: a parabola that opens down, left half kept'
  q: Find the inverse function of f(x) = −2(x − 1)² + 8 on the restricted domain x ≤ 1, and state its domain.
  steps:
  - do: 'Say what is asked: f takes an input that is 1 or less, subtracts 1, squares, multiplies by −2, and adds 8. Find the rule that goes back to that input.'
    because: The bracket x − 1 is zero at x = 1, so the vertex is there and the left half was kept.
  - do: 'Write y = −2(x − 1)² + 8, with the note x ≤ 1. Swap: x = −2(y − 1)² + 8, with the note y ≤ 1.'
    because: Input and output trade letters, and the note goes with the old inputs.
  - do: 'Subtract 8 from both sides: x − 8 = −2(y − 1)².'
    because: Adding 8 was the last step of f, so it is undone first.
  - do: 'Divide both sides by −2: [[x − 8|−2]] = (y − 1)². Multiply the top and the bottom of the fraction by −1 to tidy it: [[8 − x|2]] = (y − 1)².'
    because: 'Dividing undoes the multiplying by −2 and leaves the squared bracket alone. Multiplying top and bottom by −1 does not change a fraction: with x = 0, both versions equal 4.'
  - do: 'Take the square root of both sides: y − 1 = ±√{(8 − x) ÷ 2}.'
    because: The root covers the whole fraction, and both signs are candidates for now.
  - do: 'Choose the sign. The note says y ≤ 1, so y − 1 is 0 or less. Keep the minus sign: y − 1 = −√{(8 − x) ÷ 2}.'
    because: The minus root is 0 or less for every x ≤ 8. The plus root is above 0 for every x except 8.
  - do: 'Add 1 to both sides: y = 1 − √{(8 − x) ÷ 2}. Rename: f⁻¹(x) = 1 − √{(8 − x) ÷ 2}.'
    because: This undoes the subtract 1 inside the bracket, the first step of f and the last to undo.
  - do: 'State the domain: x ≤ 8.'
    because: '(x − 1)² is 0 or more, so −2(x − 1)² is 0 or less, and the outputs of f are 8 or less. The root agrees: 8 − x ≥ 0 gives −x ≥ −8, and dividing by −1 flips the sign to x ≤ 8.'
  a: |-
    f⁻¹(x) = 1 − √{(8 − x) ÷ 2}
    Domain of f⁻¹: x ≤ 8, which is (−∞, 8]
  check: 'f(−1) = −2(−1 − 1)² + 8 = −2 · 4 + 8 = 0, then f⁻¹(0) = 1 − √{(8 − 0) ÷ 2} = 1 − √4 = −1. Again with −2: f(−2) = −2(−3)² + 8 = −18 + 8 = −10, then f⁻¹(−10) = 1 − √{(8 + 10) ÷ 2} = 1 − √9 = −2.'
  visual:
    kind: number_line
    params:
      lo: null
      hi: 8
      hi_closed: true
      notation: true
    caption: This parabola opens down with its top at 8, so the inverse accepts only inputs of 8 or less.
  id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/ladder/rung-6-a-parabola-that-opens-down-left-half-kept
```

## Flash cards

```quarry-flash
- id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/flash/the-square-root-step-leaves-you
  q: The square root step leaves you with ±. How do you choose the sign?
  a: |-
    Read the domain note after the swap.
    If it says y ≥ h, keep the plus sign.
    If it says y ≤ h, keep the minus sign.
- id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/flash/why-does-undoing-a-square-give
  q: Why does undoing a square give two candidates?
  a: |-
    Two numbers share each square above 0: 3² = 9 and (−3)² = 9. Only 0 comes from one number, 0.
    It is like a friend saying "I am 2 blocks from your home" without saying east or west.
    The restricted domain is the missing direction, so it picks the sign.
- id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/flash/find-the-inverse-function-of-f-x
  q: Find the inverse function of f(x) = (x − 2)² + 1 on the restricted domain x ≤ 2.
  a: |-
    f⁻¹(x) = 2 − √{x − 1}, with domain x ≥ 1.
    The sign is minus because the left half of the parabola was kept.
    Check with 0: f(0) = 5, and f⁻¹(5) = 2 − √{4} = 0.
- id: college-algebra/inverses-and-radical-functions/finding-the-inverse-of-a-quadratic-on-a-cut-domain/flash/once-you-have-f1-how-do
  q: Once you have f⁻¹, how do you find its domain without new work?
  a: |-
    It is the range of f.
    The outputs of f are the inputs of f⁻¹.
    In the same way, the range of f⁻¹ is the restricted domain of f.
```
