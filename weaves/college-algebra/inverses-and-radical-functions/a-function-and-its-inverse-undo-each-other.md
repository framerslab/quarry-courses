---
id: "15690b9d-2f75-5e68-b70e-b4793d918c33"
slug: a-function-and-its-inverse-undo-each-other
title: A function and its inverse undo each other
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# A function and its inverse undo each other

## In plain words

Think of a coat check. You hand over your coat and get a numbered ticket. Later you hand over the ticket and get your coat back. The two trades undo each other: coat to ticket and back to the same coat, or ticket to coat and back to the same ticket. A function and its inverse function behave the same way. Put a number into one, feed the result into the other, and you are holding the number you started with. This lesson shows how to test that with algebra, in both orders, and how it looks on a graph: the two curves are mirror images of each other across the slanted line y = x.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  b: 1
  h: 0
  k: 3
  xr:
  - 0
  - 8
  yr:
  - 0
  - 8
  compare:
    fn: sqrt
    a: 1
    b: 1
    h: 3
    k: 0
  points:
  - - 0
    - 3
    - (0, 3)
  - - 3
    - 0
    - (3, 0)
  - - 1
    - 4
    - (1, 4)
  - - 4
    - 1
    - (4, 1)
  - - 2
    - 7
    - (2, 7)
  - - 7
    - 2
    - (7, 2)
caption: 'Each labeled point on the solid curve f(x) = x² + 3, x ≥ 0, has a partner on the dashed inverse √{x − 3} with its two numbers swapped, across the line y = x. That line is not drawn here: it joins the lower-left and upper-right corners, since both axes run from 0 to 8.'
```

![The graph of y = x² + 3 for x from 0 to 8, solid, beside y = √(x − 3), dashed.](./assets/diagrams/a-function-and-its-inverse-undo-each-other-picture-1.svg)

![The graph of y = x² + 3 for x from 0 to 8, solid, beside y = √(x − 3), dashed.](./assets/diagrams/a-function-and-its-inverse-undo-each-other-picture-2.svg)

## Why it works

The inverse function was built by swapping input and output. So if f sends a to b, the inverse must send b back to a. Run one after the other and a returns as a, which is the algebra test. On a graph, f owns the point (a, b) and the inverse owns (b, a). Swapping the two numbers of a point flips it across the line y = x, because that line holds exactly the points whose two numbers are equal, and those points stay put. Both orders are tested because one order can work while the other fails when a domain was never cut.

## The rule

Two functions f and g are inverses of each other exactly when g(f(x)) = x for every x in the domain of f, and f(g(x)) = x for every x in the domain of g. Then g = f⁻¹, the domain of g is the range of f, the range of g is the domain of f, and the point (a, b) is on the graph of f exactly when (b, a) is on the graph of g. The two graphs are mirror images across the line y = x.

## How to do it

1. Write the domain beside each function, including any cut. The domains decide the last step of the check.
2. Build f(g(x)): copy the rule of f, and wherever f has x, write the whole rule of g in parentheses.
3. Tidy up. Squaring undoes a square root, cubing undoes a cube root, and opposite steps such as + 3 and − 3 cancel. The result must be exactly x, with nothing left over.
4. Build g(f(x)) the same way, with the whole rule of f inside g, and tidy up.
5. If a square root of a square appears, such as √{x²}, write it as |x| first. Then use the domain to decide whether |x| is x or −x.
6. If both orders give x, the two functions are inverses. Say where each result holds: f(g(x)) = x on the domain of g, and g(f(x)) = x on the domain of f.
7. Check with a number. Pick an allowed input a, compute b = f(a), and confirm that g(b) = a. The points (a, b) and (b, a) are mirror images across y = x.

## Table

```quarry-table
head:
- What to compare
- f(x) = x² + 3, x ≥ 0
- g(x) = √{x − 3}
rows:
- - Steps, in order
  - square, then add 3
  - subtract 3, then take the square root
- - Domain (allowed inputs)
  - '[0, ∞)'
  - '[3, ∞)'
- - Range (outputs)
  - '[3, ∞)'
  - '[0, ∞)'
- - Where the graph starts
  - (0, 3)
  - (3, 0)
- - Another point
  - (2, 7)
  - (7, 2)
```

## Worked example

```quarry-example
title: Checking both orders for a cut parabola and its square root function
q: Let f(x) = x² + 3 on the restricted domain x ≥ 0, and let g(x) = √{x − 3}. Show that g is the inverse function of f by checking both orders, and name a pair of mirrored points.
steps:
- do: Say what the question asks. Feed the output of g into f, then feed the output of f into g. Each time the result must be the x you started with.
  because: Inverses must undo each other in both orders. One order alone can pass by accident.
- do: 'Write the domains. f accepts x ≥ 0, which is the cut. For g, the inside of the root must be 0 or more: x − 3 ≥ 0, so x ≥ 3.'
  because: Solving x − 3 ≥ 0 finds the inputs the root accepts. At x = 3 the inside is 0, which is allowed. At x = 2 the inside is −1, which is not.
- do: 'Build the first order: f(g(x)) = (√{x − 3})² + 3.'
  because: f(g(x)) means g works first. The whole rule of g goes where f has x.
- do: 'Square the root: (√{x − 3})² = x − 3.'
  because: Squaring undoes a square root when the inside is 0 or more, and x ≥ 3 makes x − 3 at least 0.
- do: 'Finish: x − 3 + 3 = x. So f(g(x)) = x for every x ≥ 3.'
  because: −3 and + 3 add to 0. The result holds on the domain of g, the function that worked first.
- do: 'Build the second order: g(f(x)) = √{(x² + 3) − 3} = √{x²}.'
  because: Now f works first, so the whole rule of f goes where g has x, and + 3 − 3 cancels under the root.
- do: 'Write the root of a square with bars: √{x²} = |x|.'
  because: The root sign always gives the answer that is 0 or more. For example √{(−5)²} = √{25} = 5, not −5.
- do: Use the domain of f. Since x ≥ 0, |x| = x. So g(f(x)) = x for every x ≥ 0.
  because: The bars change nothing on a number that is already 0 or more. This is the step the cut domain was made for.
- do: 'Name mirrored points. f(2) = 2² + 3 = 7, so (2, 7) is on the graph of f. Swap the numbers: (7, 2) is on the graph of g, and g(7) = √{7 − 3} = √{4} = 2 agrees.'
  because: If f sends a to b, the inverse sends b to a, so every point (a, b) on f has the partner (b, a) on the inverse.
a: |-
  f(g(x)) = x for every x ≥ 3
  g(f(x)) = x for every x ≥ 0
  So g = f⁻¹ on these domains. The point (2, 7) on f mirrors to (7, 2) on g.
check: 'Use numbers in both orders. Start with 4: f(4) = 16 + 3 = 19, then g(19) = √{16} = 4. Start with 12: g(12) = √{9} = 3, then f(3) = 9 + 3 = 12. Both numbers came back. The domains also match: the smallest output of f is f(0) = 3, so the range of f is [3, ∞), which is exactly the domain of g.'
visual:
  kind: compose
  params:
    x: "2"
    inner: 'f: square, then add 3'
    mid: "7"
    outer: 'g: subtract 3, then take the square root'
    out: "2"
  caption: The input 2 goes through f and becomes 7, then goes through g and comes out as 2 again.
id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/example
```

## The trap

Checking one order only, or dropping the domain. With f(x) = x² on all real numbers and g(x) = √{x}, the order f(g(x)) = (√{x})² = x works, yet g(f(−3)) = √{9} = 3, not −3. Always work both orders, write √{x²} as |x|, and write the domain beside each result.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the slanted line y = x through (0, 0), (1, 1), (2, 2). Take any point of f, such as (2, 7), and swap its two numbers: (7, 2). The two points sit the same distance from the line, on opposite sides, like an object and its reflection. Do this to every point of f and you have drawn the mirror image of f. When f is one-to-one, that mirror image is the graph of the inverse function. If you folded the paper along y = x, the two curves would land on top of each other.'
  visual:
    kind: graph
    params:
      fn: identity
      xr:
      - -1
      - 8
      yr:
      - -1
      - 8
      points:
      - - 2
        - 7
        - (2, 7)
      - - 7
        - 2
        - (7, 2)
      - - 1
        - 4
        - (1, 4)
      - - 4
        - 1
        - (4, 1)
      - - 0
        - 3
        - (0, 3)
      - - 3
        - 0
        - (3, 0)
    caption: The line is y = x, and each point above it has a partner below it with the same two numbers in the other order.
- label: As a story
  text: 'You and a friend use a number code. To hide a number, triple it. To read a hidden number, divide it by 3. Hide 5 and you send 15. Your friend divides by 3 and reads 5. It works the other way round too: take 12, divide by 3 to get 4, triple it, and 12 is back. Hiding is f(x) = 3x and reading is f⁻¹(x) = [[x|3]]. Each one cancels the other, whichever goes first.'
  visual:
    kind: compose
    params:
      x: "5"
      inner: 'f: multiply by 3'
      mid: "15"
      outer: 'f⁻¹: divide by 3'
      out: "5"
    caption: Hiding turns 5 into 15, and reading turns 15 back into 5.
- label: With small numbers
  text: 'Let f double a number and add 1. The picture is its table. To find f(3), go down the column under 3: the output is 7. The inverse function asks the opposite question: the output is 7, so which input made it? Find 7 in the bottom row and go up: the input is 3. So f⁻¹(7) = 3, and f⁻¹(f(3)) = 3. The rule for this inverse is f⁻¹(x) = [[x − 1|2]], and (7 − 1) ÷ 2 = 3 agrees with the table.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 1
      - 3
      - 5
      - 7
      solve: 7
    caption: Reading up from the 7 in the bottom row to the 3 above it is what the inverse function does.
- label: Why it must be true
  text: Say f sends a to b. The inverse function was made to send b back to a. So the inverse of f(a) is a, for every a that f accepts. And f of the inverse of b is f(a), which is b, for every b that f can produce. For the mirror, take (2, 7) and (7, 2). The point halfway between them has x = (2 + 7) ÷ 2 = 4.5 and y = (7 + 2) ÷ 2 = 4.5. Its two numbers are equal, so it sits on y = x. For any pair (a, b) and (b, a) the halfway point is ([[a + b|2]], [[a + b|2]]), always on the line. The line is always exactly in the middle, which is what a mirror does.
- label: As a rule of thumb
  text: 'Three short checks. One: inside first, and you must come back with x, in both orders. Two: swap the numbers, mirror the point, so (a, b) on f means (b, a) on f⁻¹. Three: domain and range trade places. If any one of the three fails, the pair is not a function and its inverse.'
  visual:
    kind: note
    params:
      lines:
      - f(f⁻¹(x)) = x
      - f⁻¹(f(x)) = x
      - (a, b) on f, so (b, a) on f⁻¹
      - domain of f⁻¹ = range of f
      - range of f⁻¹ = domain of f
      - 'mirror line: y = x'
    caption: 'The three checks on one card: both orders give x, points swap, and domain and range trade places.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of g of x equals x, and g of f of x equals x. When g is the inverse, say: f inverse of f of x is x.'
sentence: Doing a function and then its inverse function, in either order, returns every allowed input unchanged, and their graphs are mirror images across the line y = x.
math:
- f(f⁻¹(x)) = x for every x in the domain of f⁻¹
- f⁻¹(f(x)) = x for every x in the domain of f
- (a, b) is on the graph of f exactly when (b, a) is on the graph of f⁻¹
- domain of f⁻¹ = range of f
- range of f⁻¹ = domain of f
analogy: 'A coat check: coat to ticket to the same coat, or ticket to coat to the same ticket.'
visual:
  kind: compose
  params:
    x: a
    inner: f
    mid: b
    outer: f⁻¹
    out: a
  caption: Whatever a goes in, f turns it into b and the inverse turns b back into the same a.
```

## Strategy

```quarry-strategy
title: Checking that two functions are inverses
steps:
- Write each function with its domain beside it.
- Compute f(g(x)) by putting the whole rule of g, in parentheses, where f has x. Tidy up.
- Compute g(f(x)) by putting the whole rule of f, in parentheses, where g has x. Tidy up.
- Replace any square root of a square, √{(something)²}, with |something|, and use the domain to remove the bars.
- If both orders give exactly x, state that they are inverses and on which inputs each result holds.
- 'Confirm with one number and its mirrored point: f(a) = b should come with g(b) = a.'
flow:
- ask: Does f(g(x)) tidy up to exactly x for every x in the domain of g?
  "yes": Go on to the other order.
  "no": Stop. They are not inverses. One number that fails to come back is enough to show it.
- ask: While working out g(f(x)), did a square root of a square show up, such as √{x²}?
  "yes": Write it as |x|. If the domain says x ≥ 0, then |x| = x. If the domain says x ≤ 0, then |x| = −x.
  "no": Go on.
- ask: Does g(f(x)) tidy up to exactly x for every x in the domain of f?
  "yes": They are inverses on these domains. Finish with a number check and a mirrored pair of points.
  "no": They are not inverses as written. Look for a missing cut in the domain or a wrong sign on the root.
```

## Common mistakes

```quarry-counter
- wrong: f(x) = x² and g(x) = √{x} are inverses, because (√{x})² = x.
  why: 'Only one order was checked. The other order gives g(f(x)) = √{x²} = |x|, and at x = −3 that is 3, not −3. On all real numbers f is not a one-to-one function: 3 and −3 both give 9, so nothing can send 9 back to both.'
  right: 'Use the restricted domain x ≥ 0 for f. Then |x| = x, and both orders return x: f(x) = x² for x ≥ 0 and g(x) = √{x} are inverses.'
- wrong: f⁻¹(x) means 1 over f(x). For f(x) = 2x the inverse is [[1|2x]].
  why: Test it. f(3) = 6, and putting 6 into [[1|2x]] gives [[1|12]], not 3. The small −1 on a function name is a label that means inverse function. It is not an exponent.
  right: The inverse of f(x) = 2x is f⁻¹(x) = [[x|2]]. Then f⁻¹(6) = 3, and 3 comes back.
- wrong: The inverse of f(x) = 2x + 3 is g(x) = [[x|2]] − 3, since dividing undoes multiplying and subtracting undoes adding.
  why: 'The steps were undone in the same order instead of in reverse. The check shows it: f(g(x)) = 2([[x|2]] − 3) + 3 = x − 6 + 3 = x − 3, which is not x.'
  right: 'Undo the last step first: subtract 3, then divide by 2. g(x) = [[x − 3|2]]. Then f(g(x)) = (x − 3) + 3 = x and g(f(x)) = [[2x|2]] = x.'
- wrong: To draw the inverse, flip the graph of f over the x-axis.
  why: Flipping over the x-axis sends (2, 7) to (2, −7). That changes the sign of the output and draws −f(x), a different function. Flipping over the y-axis sends (2, 7) to (−2, 7), also wrong.
  right: 'Swap the two numbers of every point: (2, 7) becomes (7, 2). The mirror for that swap is the slanted line y = x.'
- wrong: With f(x) = x³ and g(x) = x, the inputs 0, 1 and −1 all come back, so f and g are inverses.
  why: 'Those three numbers happen to equal their own cubes. Try 2: f(2) = 8 and g(8) = 8, not 2. A few passing numbers never prove that a pair is inverses.'
  right: 'Do the algebra: g(f(x)) = x³, which is not x. The inverse of f(x) = x³ is the cube root function f⁻¹(x) = ∛x, because ∛(x³) = x for every real x.'
```

## Tips

- Socks and shoes: you put on socks, then shoes. To undo, the shoes come off first. The inverse undoes the steps of f in reverse order.
- Swap the numbers, mirror the point: (a, b) on f means (b, a) on f⁻¹.
- A number test can show that a pair is not inverses with one failure. It can never prove that they are. Use the algebra to prove it and a number to catch slips.
- Whenever √{(something)²} appears, stop and write bars: |something|. Then let the domain decide the sign.
- Each result belongs to the function that works first: f(g(x)) = x holds on the domain of g, and g(f(x)) = x holds on the domain of f.
- Fast domain check: the domain of f⁻¹ must be the range of f. If the smallest output of f is 3, the inverse must start at x = 3.
- A point on the mirror line, such as (4, 4), is its own mirror image. When you sketch by hand, use the same scale on both axes or the mirror will look crooked.

## Reminders

```quarry-remind
- skill: Reading f(g(x))
  text: 'Work from the inside out: g goes first, and f acts on what g gives. With f(x) = x + 1 and g(x) = 2x, f(g(3)) = f(6) = 7.'
- skill: The inverse notation
  text: f⁻¹(x) names the inverse function of f. It does not mean 1 ÷ f(x). For f(x) = x + 4, f⁻¹(x) = x − 4.
- skill: Root of a square
  text: '√{x²} = |x|, because the root sign gives the answer that is 0 or more: √{(−5)²} = √{25} = 5.'
- skill: Absolute value
  text: '|x| = x when x ≥ 0, and |x| = −x when x < 0. For example |4| = 4 and |−4| = 4 = −(−4).'
- skill: Square of a root
  text: '(√{a})² = a whenever a ≥ 0: (√{7})² = 7.'
- skill: Cube and cube root
  text: 'These undo each other for every real number, with no bars: ∛((−2)³) = ∛(−8) = −2.'
- skill: The domain of a square root
  text: 'The inside of a square root must be 0 or more: √{x − 3} needs x − 3 ≥ 0, so x ≥ 3.'
- skill: Clearing small fractions
  text: 'Multiply the top part and the bottom part by the small bottom: ([[1|2]] + 3) ÷ ([[1|2]] + 1) becomes (1 + 6) ÷ (1 + 2) = [[7|3]] after multiplying both by 2.'
- skill: Distributing a negative
  text: 'A negative number in front multiplies every term inside: −2(x − 1) = −2x + 2.'
- skill: Domain and range trade places
  text: The outputs of f are the inputs of f⁻¹. If f has domain [0, ∞) and range [3, ∞), then f⁻¹ has domain [3, ∞) and range [0, ∞).
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: add 4, subtract 4'
  q: Show that f(x) = x + 4 and g(x) = x − 4 are inverses of each other.
  steps:
  - do: 'Say what is asked: put the result of g into f, then the result of f into g. Each time the answer must be the x you started with. Both functions accept every real number.'
    because: Inverses must undo each other in both orders, on every allowed input.
  - do: f(g(x)) = f(x − 4) = (x − 4) + 4.
    because: g works first, so the whole rule of g, x − 4, goes where f has x.
  - do: (x − 4) + 4 = x.
    because: −4 and + 4 add to 0.
  - do: g(f(x)) = g(x + 4) = (x + 4) − 4 = x.
    because: Now f works first, so x + 4 goes where g has x, and + 4 and −4 cancel again.
  a: f(g(x)) = x and g(f(x)) = x for every real x, so f and g are inverses.
  check: Use numbers. f(6) = 10 and g(10) = 6. In the other order, g(1) = −3 and f(−3) = 1. Each number came back.
  visual:
    kind: compose
    params:
      x: "6"
      inner: 'f: add 4'
      mid: "10"
      outer: 'g: subtract 4'
      out: "6"
    caption: Adding 4 and then subtracting 4 returns the 6 that went in.
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-1-add-4-subtract-4
- title: 'Rung 2: an inverse read from a table and from points'
  q: The table shows a one-to-one function f. Find f⁻¹(7), find f⁻¹(f(4)), and name the points on the graph of f⁻¹ that mirror (0, 3) and (3, 9).
  steps:
  - do: 'f⁻¹(7) asks: the output of f is 7, so which input gave it? Find 7 in the bottom row and look up. The input above it is 2, so f⁻¹(7) = 2.'
    because: The inverse function runs the table from the bottom row to the top row.
  - do: For f⁻¹(f(4)), work inside first. The column under 4 shows f(4) = 11. Then f⁻¹(11) asks which input gives 11, and that input is 4.
    because: f carries 4 to 11 and the inverse carries 11 back to 4, so you return to the start.
  - do: 'Swap the two numbers of each point: (0, 3) becomes (3, 0), and (3, 9) becomes (9, 3).'
    because: If f sends a to b, the inverse sends b to a, so (a, b) on f gives (b, a) on f⁻¹.
  a: |-
    f⁻¹(7) = 2
    f⁻¹(f(4)) = 4
    (3, 0) and (9, 3) are on the graph of f⁻¹
  check: Go through the table the forward way. f(2) = 7 agrees with f⁻¹(7) = 2, f(0) = 3 agrees with the point (3, 0), and f(3) = 9 agrees with the point (9, 3).
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 3
      - 5
      - 7
      - 9
      - 11
      eval:
      - 4
      solve: 7
    caption: Go down a column to use f, and go up from the bottom row to use the inverse.
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-2-an-inverse-read-from-a-table-and-from-points
- title: 'Rung 3: a line with two steps'
  q: Show that f(x) = 3x − 6 and g(x) = [[x|3]] + 2 are inverses.
  steps:
  - do: 'Say what is asked: both orders must return x. Both functions accept every real number, so there is no domain to watch.'
    because: A line that is not flat is a one-to-one function on all real numbers.
  - do: f(g(x)) = 3([[x|3]] + 2) − 6.
    because: The whole rule of g goes in parentheses where f has x.
  - do: 'Multiply through: 3 · [[x|3]] + 3 · 2 − 6 = x + 6 − 6.'
    because: The 3 multiplies both terms inside the parentheses, and 3 times a third of x is x.
  - do: x + 6 − 6 = x.
    because: + 6 and −6 add to 0.
  - do: g(f(x)) = [[3x − 6|3]] + 2.
    because: The whole rule of f goes on top of the fraction, where g has x.
  - do: 'Divide each term by 3: x − 2 + 2 = x.'
    because: "3x ÷ 3 = x and 6 ÷ 3 = 2, then −2 and + 2 cancel."
  a: f(g(x)) = x and g(f(x)) = x for every real x, so f and g are inverses.
  check: Use numbers. f(4) = 12 − 6 = 6 and g(6) = 2 + 2 = 4. In the other order, g(9) = 3 + 2 = 5 and f(5) = 15 − 6 = 9. The points (4, 6) on f and (6, 4) on g are a mirrored pair.
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-3-a-line-with-two-steps
- title: 'Rung 4: a cubic and a cube root function'
  q: Show that f(x) = 2x³ + 1 and g(x) = ∛([[x − 1|2]]) are inverses. Does either one need a restricted domain?
  steps:
  - do: Write the domains. Both accept every real number.
    because: A cube root function takes negative numbers too, and this cubic is a one-to-one function without any cut.
  - do: f(g(x)) = 2(∛([[x − 1|2]]))³ + 1.
    because: The whole rule of g goes where f has x.
  - do: 'Cube the cube root: 2 · [[x − 1|2]] + 1.'
    because: Cubing undoes a cube root for every real number.
  - do: "2 · [[x − 1|2]] = x − 1, so the result is (x − 1) + 1 = x."
    because: Twice a half of something is the something, and −1 and + 1 cancel.
  - do: g(f(x)) = ∛([[(2x³ + 1) − 1|2]]) = ∛([[2x³|2]]) = ∛(x³).
    because: The whole rule of f goes where g has x. Then + 1 − 1 cancels and 2 ÷ 2 = 1.
  - do: ∛(x³) = x for every real x, with no absolute value bars.
    because: 'A cube keeps the sign of its number: (−2)³ = −8 and ∛(−8) = −2. So the cube root hands back the original number, negative or not.'
  a: |-
    f(g(x)) = x and g(f(x)) = x for every real x
    They are inverses, and no restricted domain is needed.
  check: Try a positive and a negative number. f(2) = 2 · 8 + 1 = 17, and g(17) = ∛([[16|2]]) = ∛8 = 2. f(−1) = −2 + 1 = −1, and g(−1) = ∛([[−2|2]]) = ∛(−1) = −1. Both came back.
  visual:
    kind: graph
    params:
      fn: cube
      a: 2
      b: 1
      h: 0
      k: 1
      xr:
      - -4
      - 4
      yr:
      - -4
      - 4
      compare:
        fn: cbrt
        a: 1
        b: 0.5
        h: 1
        k: 0
      points:
      - - 0
        - 1
        - (0, 1)
      - - 1
        - 0
        - (1, 0)
      - - 1
        - 3
        - (1, 3)
      - - 3
        - 1
        - (3, 1)
      - - -1
        - -1
        - (−1, −1)
    caption: The solid cubic and the dashed cube root trade the numbers of each point, and they meet at (−1, −1), a point on the mirror line y = x.
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-4-a-cubic-and-a-cube-root-function
- title: 'Rung 5: the left half of a parabola'
  q: Let f(x) = x² − 4 on the restricted domain x ≤ 0, and let g(x) = −√{x + 4}. Show that they are inverses.
  steps:
  - do: 'Write the domains. f accepts x ≤ 0, the left half of the parabola, cut at its vertex (0, −4). For g, the inside of the root must be 0 or more: x + 4 ≥ 0, so x ≥ −4.'
    because: Solving x + 4 ≥ 0 finds the inputs the root accepts. The domain of f will decide what the absolute value becomes.
  - do: f(g(x)) = (−√{x + 4})² − 4.
    because: The whole rule of g, minus sign included, goes where f has x.
  - do: (−√{x + 4})² = x + 4.
    because: A negative times a negative is positive, as in (−3)² = 9, and squaring a square root returns the inside.
  - do: x + 4 − 4 = x. So f(g(x)) = x for every x ≥ −4.
    because: + 4 and −4 cancel. The result holds on the domain of g.
  - do: g(f(x)) = −√{(x² − 4) + 4} = −√{x²}.
    because: The whole rule of f goes under the root where g has x, and −4 + 4 cancels.
  - do: √{x²} = |x|, so g(f(x)) = −|x|.
    because: The root sign gives the answer that is 0 or more, which is what the bars say.
  - do: On the domain of f, x ≤ 0, so |x| = −x. Then −|x| = −(−x) = x.
    because: 'For a negative number the bars flip the sign: |−3| = 3, which is −(−3). The minus sign in front of the root flips it back.'
  a: |-
    f(g(x)) = x for every x ≥ −4
    g(f(x)) = x for every x ≤ 0
    They are inverses on these domains.
  check: Use a number from the left half. f(−3) = 9 − 4 = 5, and g(5) = −√{9} = −3, so −3 came back. With a plus sign on the root the trip would end at 3 instead of −3, which shows why the minus sign belongs to the left half.
  visual:
    kind: graph
    params:
      fn: identity
      xr:
      - -5
      - 6
      yr:
      - -5
      - 6
      points:
      - - -3
        - 5
        - (−3, 5)
      - - 5
        - -3
        - (5, −3)
      - - -2
        - 0
        - (−2, 0)
      - - 0
        - -2
        - (0, −2)
      - - 0
        - -4
        - (0, −4)
      - - -4
        - 0
        - (−4, 0)
    caption: Each point of f has a partner on g with its two numbers in the other order, and the two points of each pair sit on opposite sides of the line y = x.
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-5-the-left-half-of-a-parabola
- title: 'Rung 6: a rational function'
  q: Show that f(x) = [[x + 1|x − 2]] and g(x) = [[2x + 1|x − 1]] are inverses, and state where each check holds.
  steps:
  - do: Write the domains. For f, x − 2 = 0 at x = 2, so f accepts every x ≠ 2. For g, x − 1 = 0 at x = 1, so g accepts every x ≠ 1.
    because: Setting each bottom equal to 0 finds the one input that would mean dividing by zero, so it can be thrown out. At x = 2 the bottom of f is 2 − 2 = 0.
  - do: f(g(x)) = ([[2x + 1|x − 1]] + 1) ÷ ([[2x + 1|x − 1]] − 2).
    because: The whole rule of g replaces x in the top of f and in the bottom of f.
  - do: Multiply the top part and the bottom part by (x − 1).
    because: Multiplying top and bottom by the same nonzero number does not change a fraction, and it clears the small fractions. Since x ≠ 1, x − 1 is not zero.
  - do: 'Top: (2x + 1) + 1 · (x − 1) = 2x + 1 + x − 1 = 3x.'
    because: The small fraction times (x − 1) leaves 2x + 1, and the 1 becomes x − 1.
  - do: 'Bottom: (2x + 1) − 2(x − 1) = 2x + 1 − 2x + 2 = 3.'
    because: The −2 multiplies both x and −1, and −2 times −1 is + 2.
  - do: f(g(x)) = [[3x|3]] = x, for every x ≠ 1.
    because: "3 divided by 3 is 1."
  - do: g(f(x)) = (2 · [[x + 1|x − 2]] + 1) ÷ ([[x + 1|x − 2]] − 1). Multiply the top part and the bottom part by (x − 2).
    because: Same move with the other small bottom. Since x ≠ 2, x − 2 is not zero.
  - do: 'Top: 2(x + 1) + (x − 2) = 2x + 2 + x − 2 = 3x. Bottom: (x + 1) − (x − 2) = x + 1 − x + 2 = 3.'
    because: 'Subtracting (x − 2) changes both of its signs: −x and + 2.'
  - do: g(f(x)) = [[3x|3]] = x, for every x ≠ 2.
    because: The result holds on the domain of f, the function that worked first.
  a: |-
    f(g(x)) = x for every x ≠ 1
    g(f(x)) = x for every x ≠ 2
    They are inverses. The domain of f, x ≠ 2, is the range of g, and the domain of g, x ≠ 1, is the range of f.
  check: Use numbers. f(5) = [[6|3]] = 2, and g(2) = [[5|1]] = 5. In the other order, g(4) = [[9|3]] = 3, and f(3) = [[4|1]] = 4. Both came back, and (5, 2) on f mirrors (2, 5) on g.
  visual:
    kind: compose
    params:
      x: "5"
      inner: f(x) = (x + 1) ÷ (x − 2)
      mid: "2"
      outer: g(x) = (2x + 1) ÷ (x − 1)
      out: "5"
    caption: The input 5 becomes 2 in the first machine and comes back as 5 from the second.
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-6-a-rational-function
- title: 'Rung 7: catching a wrong inverse and fixing it'
  q: A friend says the inverse of f(x) = (x − 1)² on the restricted domain x ≥ 1 is g(x) = √{x} − 1. Test the claim. If it fails, fix it and verify the fix.
  steps:
  - do: Try a number first. Take 4, which is allowed because 4 ≥ 1. f(4) = (4 − 1)² = 9. Then g(9) = √{9} − 1 = 3 − 1 = 2.
    because: If g were the inverse, 4 would come back. One number that fails is enough to show a pair is not inverses.
  - do: "2 is not 4, so g is not the inverse of f."
    because: The trip did not return to its start.
  - do: 'See the same failure in algebra: f(g(x)) = (√{x} − 1 − 1)² = (√{x} − 2)², which is not x. At x = 9 it gives (3 − 2)² = 1, not 9.'
    because: 'The rule did not reduce to x: at x = 9 it gives 1, so this g does not undo f.'
  - do: 'Fix it. f subtracts 1 and then squares. Undo in reverse order: take the square root first, then add 1. The corrected rule is g(x) = √{x} + 1 for x ≥ 0.'
    because: The last step done is the first step undone. The plus root is used because the domain x ≥ 1 is the right half of the parabola.
  - do: f(g(x)) = (√{x} + 1 − 1)² = (√{x})² = x, for every x ≥ 0.
    because: + 1 and −1 cancel, and squaring undoes the root when x is 0 or more.
  - do: g(f(x)) = √{(x − 1)²} + 1 = |x − 1| + 1.
    because: The root of a square is the absolute value of what was squared.
  - do: Since x ≥ 1, x − 1 ≥ 0, so |x − 1| = x − 1. Then g(f(x)) = x − 1 + 1 = x, for every x ≥ 1.
    because: The bars change nothing on a number that is already 0 or more.
  a: |-
    The claim fails: the friend's g sends f(4) = 9 to 2, not back to 4.
    The correct inverse is f⁻¹(x) = √{x} + 1 for x ≥ 0.
    f(f⁻¹(x)) = x for every x ≥ 0, and f⁻¹(f(x)) = x for every x ≥ 1.
  check: 'Use numbers with the corrected rule. f(4) = 9 and √{9} + 1 = 4, so 4 came back. In the other order, √{25} + 1 = 6 and f(6) = 5² = 25. The domains match as well: the smallest output of f is f(1) = 0, so the range of f is [0, ∞), the domain of the inverse.'
  id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/ladder/rung-7-catching-a-wrong-inverse-and-fixing-it
```

## Flash cards

```quarry-flash
- id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/flash/which-two-checks-must-both-come
  q: Which two checks must both come out to x before you can call f and g inverses of each other?
  a: |-
    f(g(x)) = x for every x in the domain of g.
    g(f(x)) = x for every x in the domain of f.
    It is the coat check both ways: coat to ticket and back to the same coat, and ticket to coat and back to the same ticket.
- id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/flash/the-point-2-7-is-on
  q: The point (2, 7) is on the graph of f. Which point must be on the graph of f⁻¹, and why?
  a: |-
    The point (7, 2).
    The inverse function swaps input and output, so if f sends 2 to 7, the inverse sends 7 back to 2. Swapping the two numbers of a point flips it across the line y = x.
- id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/flash/let-f-x-x2-on-all
  q: Let f(x) = x² on all real numbers and g(x) = √{x}. The order f(g(x)) gives x. Why are they still not inverses?
  a: |-
    The other order fails. g(f(−5)) = √{25} = 5, not −5.
    √{x²} is |x|, and |x| equals x only when x >= 0. One order can work while the other fails when a domain was never cut, so always test both orders.
- id: college-algebra/inverses-and-radical-functions/a-function-and-its-inverse-undo-each-other/flash/if-g-is-the-inverse-function
  q: If g is the inverse function of f, how do the domain and range of g compare with those of f?
  a: |-
    They trade places.
    The domain of g is the range of f.
    The range of g is the domain of f.
    What f hands out, g takes in, like the tickets a coat check hands out being the same tickets it takes back.
```
