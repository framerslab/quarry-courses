---
id: "13858f4f-2632-53b4-974c-a8b6536215de"
slug: power-functions
title: Power functions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions/power-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.3 Power Functions and Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-3-power-functions-and-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: A power function is a function of the form f(x) = k times x to the power p, where k and p are real numbers.
---

# Power functions

## In plain words

**The big picture.** Learn to recognize and graph a power function, f(x) = kx^{p}. The power p sets the basic shape, and the number in front, k, multiplies every height. This builds on evaluating functions and prepares you to predict where these graphs go at each end.

Picture a square floor tile. If each side is x feet long, the tile covers x · x = x² square feet. Double the sides and it covers four times as much floor. A cube-shaped box works the same way: it holds x · x · x = x³ cubic feet, so doubling the sides makes it hold eight times as much. A **power function** has the form f(x) = kx^{p}, with fixed numbers k and p. When p is a positive whole number, it multiplies p copies of x and then multiplies by k. The power p sets the basic shape. With no number in front, even powers from 2 up, such as x², bend into a U (the power 0 gives the flat line y = 1), and odd powers such as x³ climb from the lower left, through (0, 0), to the upper right.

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
  - -2
  - 2
  yr:
  - -4
  - 4
  compare:
    fn: cube
    a: 1
    b: 1
    h: 0
    k: 0
  points:
  - - -1
    - 1
    - (−1, 1)
  - - -1
    - -1
    - (−1, −1)
  - - 0
    - 0
    - (0, 0)
  - - 1
    - 1
    - (1, 1)
caption: 'The solid U is y = x², an even power, and the dashed curve is y = x³, an odd power: both pass through (0, 0) and (1, 1), but on the left the even one climbs back to (−1, 1) while the odd one drops to (−1, −1).'
```

![The graph of y = x² for x from −2 to 2, solid, beside y = x³, dashed.](./assets/diagrams/power-functions-picture-1.svg)

## Why it works

The two shapes differ because of one sign rule: a negative times a negative is positive. Raise −2 to a power and the minus signs pair off and cancel. With an even power every minus sign has a partner, so (−2)⁴ = 16, the same as 2⁴. A negative input lands at the same height as its positive twin, so the left side is a mirror copy of the right. With an odd power one minus sign is left over, so (−2)³ = −8, the opposite of 2³ = 8. The left side is that mirror copy flipped upside down, so the curve comes up from below.

## The rule

A **power function** is f(x) = kx^{p}, where k is a fixed number other than 0 and p is a fixed number. [src:openstax] The graph families below use whole-number powers p (0, 1, 2, 3, ...). Polynomial vocabulary later compares these with negative and fractional powers.
For a whole-number p: if p is even, f(−x) = f(x): the inputs x and −x give the same output, and the graph mirrors across the y-axis. If p is odd, f(−x) = −f(x): x and −x give opposite outputs, and the graph looks the same after a half turn around (0, 0).

## How to do it

1. For f(x) = 2x³, match the power-function form f(x) = kx^{p}: k = 2 is the number in front and p = 3 is the power. The 2 multiplies x³; it is not part of the power.
2. Use the odd-power rule: p = 3 is odd, so opposite inputs give opposite outputs. Start from the shape of y = x³, because cubing a negative input keeps its minus sign.
3. Use substitution and the order of operations to make the table. Cube each input before multiplying by 2: f(−2) = 2(−8) = −16, f(−1) = 2(−1) = −2, f(0) = 0, f(1) = 2 and f(2) = 16.
4. Plot (−2, −16), (−1, −2), (0, 0), (1, 2) and (2, 16) and join them smoothly in the shape of y = x³. Each output is 2 times the output of x³ at the same input, so the graph is y = x³ stretched to twice the height.
5. Check with the odd-power rule: the outputs at −2 and 2 are −16 and 16, and those at −1 and 1 are −2 and 2. Each pair is opposite. Also f(1) = 2 equals k, because 1 to any power is 1.

## Table

```quarry-table
head:
- With k = 1
- 'Even p: 2, 4, 6, ...'
- 'Odd p: 1, 3, 5, ...'
rows:
- - Simplest member
  - y = x²
  - y = x, a straight line, then y = x³
- - Checkpoints
  - (−1, 1), (0, 0), (1, 1)
  - (−1, −1), (0, 0), (1, 1)
- - A negative input gives
  - 'a positive output: (−2)² = 4'
  - 'a negative output: (−2)³ = −8'
- - x and −x give
  - the same output
  - opposite outputs
- - Picture rule
  - mirror across the y-axis
  - half turn around (0, 0)
- - Range
  - y >= 0, written [0, ∞)
  - every real number, (−∞, ∞)
- - Shape
  - a U resting on (0, 0)
  - low on the left, high on the right, flattening at (0, 0) once p >= 3
```

## Worked example

```quarry-example
title: Reading and plotting f(x) = 2x³
q: 'For f(x) = 2x³, name k and p, say whether p is even or odd, find f(−2), f(−1), f(0), f(1) and f(2), and describe the graph. (Each f(number) asks: the input is that number; find the output.)'
steps:
- do: k = 2 and p = 3.
  because: "2x³ is one fixed number, 2, times x raised to the fixed whole-number power 3, with nothing added, so it is a power function of the form kx^{p}."
- do: 'p = 3 is odd, so expect the x³ family: opposite inputs give opposite outputs.'
  because: "3 is one pair and one left over, and the lone minus sign survives."
- do: f(2) = 2 · 2³ = 2 · 8 = 16.
  because: The input 2 goes in place of x; the power comes first, 2 · 2 · 2 = 8, then multiply by k = 2.
- do: f(1) = 2 · 1³ = 2 · 1 = 2.
  because: Every power of 1 is 1, so the output at 1 is k itself.
- do: f(0) = 2 · 0³ = 0.
  because: Any number of zeros multiplied together is 0, and 2 · 0 = 0.
- do: f(−1) = 2 · (−1)³ = 2 · (−1) = −2.
  because: '(−1)(−1) = 1 and 1 · (−1) = −1: three minus signs leave one over.'
- do: f(−2) = 2 · (−2)³ = 2 · (−8) = −16.
  because: (−2)(−2) = 4 and 4 · (−2) = −8; then a positive times a negative is negative.
- do: 'Write each output under its input in the table, and plot each column as a point: (−2, −16), (−1, −2), (0, 0), (1, 2), (2, 16).'
  because: 'Each column of the table is one point: the input says how far across, the output how far up or down.'
- do: 'Describe the graph: the shape of y = x³ with every height doubled, low on the left, flattening as it crosses (0, 0), high on the right.'
  because: 'An odd p puts the curve in the x³ family, and k = 2 multiplies each output of x³ by 2: 8 becomes 16 and 1 becomes 2.'
a: |-
  k = 2 and p = 3, an odd power
  f(−2) = −16
  f(−1) = −2
  f(0) = 0
  f(1) = 2
  f(2) = 16
  The graph: the shape of y = x³, stretched to twice the height
check: 'Second way, by the half-turn rule for odd powers: opposite inputs must give opposite outputs. In the table the columns under 2 and −2 hold 16 and −16, and the columns under 1 and −1 hold 2 and −2. Also 2x³ = x³ + x³, and at x = 2 that is 8 + 8 = 16, as found.'
visuals:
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
    - -16
    - -2
    - 0
    - 2
    - 16
  caption: 'The columns under 2 and −2 hold 16 and −16: opposite inputs give opposite outputs, as an odd power must.'
- kind: graph
  params:
    fn: cube
    a: 2
    b: 1
    h: 0
    k: 0
    xr:
    - -2.5
    - 2.5
    yr:
    - -20
    - 20
    compare:
      fn: cube
      a: 1
      b: 1
      h: 0
      k: 0
    points:
    - - -2
      - -16
      - (−2, −16)
    - - -1
      - -2
      - (−1, −2)
    - - 0
      - 0
      - (0, 0)
    - - 1
      - 2
      - (1, 2)
    - - 2
      - 16
      - (2, 16)
  caption: The solid curve y = 2x³ runs through the five table points, and the dashed curve y = x³ has the same shape at half the height.
id: college-algebra/power-functions-and-polynomial-functions/power-functions/example
```

## The trap

Letting the power grab the number in front. In f(x) = −3x² the power 2 belongs to x alone. At x = 2, square first, 2² = 4, then multiply by −3 to get −12. Squaring −3 · 2 = −6 gives 36, which is the output of a different function, (−3x)². Put the input in, do the power, and only then multiply by k.

## Other ways to see it

```quarry-ways
- label: 'As a picture: fold and spin'
  text: 'On the graph of y = x³, every point on the right has a partner on the left: (2, 8) goes with (−2, −8), and (1, 1) goes with (−1, −1). Each pair sits the same distance from (0, 0) in exactly opposite directions, so spinning the picture half a turn around (0, 0) lands the curve on itself. An even power pairs its points differently: on y = x² the partner of (2, 4) is (−2, 4), straight across the y-axis, so folding the picture along the y-axis lands one half on the other.'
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
      points:
      - - -2
        - -8
        - (−2, −8)
      - - -1
        - -1
        - (−1, −1)
      - - 1
        - 1
        - (1, 1)
      - - 2
        - 8
        - (2, 8)
    caption: Each point on y = x³ has a partner the same distance from (0, 0) in the opposite direction, so a half turn around (0, 0) lands the curve on itself.
- label: 'As a story: the about-face'
  text: Start at 1 on a number line. Multiplying by −2 doubles your distance from 0 and does an about-face that sends you to the other side of 0. Do it four times and you visit −2, 4, −8 and 16. Four about-faces put you back on the positive side, so (−2)⁴ = 16; three leave you on the negative side, so (−2)³ = −8. Any even number of about-faces ends on the positive side, and any odd number ends on the negative side.
  visual:
    kind: mirror
    params:
      a: 1
      b: 8
    caption: 'Multiplying by −1 is an about-face across 0: 1 lands on −1 and 8 lands on −8, the same distance from 0 on the other side.'
- label: With small numbers
  text: 'The table shows y = x³ at five inputs. Look at the highlighted columns under −2 and 2: the outputs are −8 and 8, opposites. The columns under −1 and 1 hold −1 and 1, opposites again, and the column under 0 holds 0. Every pair of opposite inputs gives opposite outputs: that is the half-turn rule of an odd power. For the even power x², the inputs −2 and 2 would both give 4.'
  visual:
    kind: fntable
    params:
      in: x
      out: x³
      x:
      - -2
      - -1
      - 0
      - 1
      - 2
      "y":
      - -8
      - -1
      - 0
      - 1
      - 8
      eval:
      - -2
      - 2
    caption: 'The highlighted columns under −2 and 2 hold −8 and 8: opposite inputs, opposite outputs.'
- label: Why it must be true
  text: Write (−2)^{p} as p copies of −2 multiplied together and pair the copies off from the left. Each pair (−2)(−2) is 4, a positive number. If p is even, every copy has a partner, so the answer is positive and equals 2^{p}. If p is odd, one −2 is left over after the pairs, so the answer is negative and equals −(2^{p}). Nothing here depends on the 2, so for any number x, the inputs x and −x give the same output under an even power and opposite outputs under an odd power.
  visual:
    kind: note
    params:
      lines:
      - (−2)¹ = −2
      - (−2)² = 4
      - (−2)³ = −8
      - (−2)⁴ = 16
      - (−2)⁵ = −32
    caption: Each extra factor of −2 flips the sign, so the even powers land on positive numbers and the odd powers on negative ones.
- label: As a rule of thumb
  text: 'Even evens out; odd leaves one out. For a power p = 1, 2, 3, ...: an even power evens out the minus signs, so its graph looks like x², a U. An odd power leaves one minus sign out of the pairs, so its graph runs low on the left and high on the right, like x³ (and like the line y = x when p = 1). To sort a whole-number power you have not met before, put in x = −1: (−1)^{p} is 1 for an even p and −1 for an odd p.'
  visual:
    kind: note
    params:
      lines:
      - 'Even (2, 4, ...) evens out: looks like x²'
      - 'Odd (1, 3, ...) leaves one out: low left, high right'
      - (−1)^{p} = 1 means p is even
      - (−1)^{p} = −1 means p is odd
    caption: The card holds the rule of thumb and the x = −1 test that sorts any whole-number power into even or odd.
```

## Ways to say and write it

```quarry-forms
words: 'Say it as: f of x equals k times x to the p. A fixed number multiplies x raised to a fixed power.'
sentence: When the power p is a whole number, a power function multiplies p copies of the input together, then multiplies the result by one fixed number k.
math:
- f(x) = kx^{p}
- y = kx^{p}
- k ≠ 0; in this unit p is one of 0, 1, 2, 3, ... (p can also be negative or a fraction, as in x^{−1} = [[1|x]])
- 'power functions: 3x², −x⁵, [[1|2]]x³'
- 'not power functions: x² + 1, 2^{x}'
- 'graph words: passes through (1, k), and through (0, 0) when p >= 1'
analogy: 'A pizza''s area is a power function of its radius: A = πr², with k = π and p = 2. Double the radius and you get four times as much pizza.'
visual:
  kind: machine
  params:
    input: "3"
    rule: 'f(x) = 2x²: square the input, then multiply by 2'
    output: "18"
  caption: 'The power function f(x) = 2x² works like a machine: 3 goes in, 3² = 9, and 2 · 9 = 18 comes out.'
```

## Strategy

```quarry-strategy
title: Is it one of the whole-number power functions drawn here?
steps:
- 'Tidy the formula: multiply out parentheses, (2x)³ = 8x³; combine copies of x, 3x² · x³ = 3x⁵; and write dividing by a number as multiplying by a fraction, [[x³|5]] = [[1|5]]x³. Tidy only in ways that keep the function defined for every real x.'
- 'Check that it is a single piece: no plus or minus sign joins two pieces.'
- For the whole-number graph families here, x must be the base of a fixed whole-number power. A negative or fractional power can be a power function too; its graph needs a different rule.
- Read k, the number in front, and p, the power on x.
- 'Sort by p: an even p means the x² family and an odd p the x³ family, with p = 1 giving a straight line and p = 0 a flat line.'
- 'Check k by putting in x = 1: the output must be k.'
flow:
- ask: After tidying, does a plus or minus sign join two pieces, as in x³ + 1?
  "yes": 'Not a power function: a power function is a single piece.'
  "no": Go on. A minus sign in front of one piece, as in −x⁴, is part of k.
- ask: Is x up in the exponent, as in 2^{x}?
  "yes": 'Not a power function: x must be the base and the power a fixed number.'
  "no": Go on.
- ask: Is x in a bottom, as in [[3|x²]], or under a root, as in √{x}?
  "yes": 'Not one of this unit''s power functions: here the formula must be a number times a whole number of copies of x multiplied together.'
  "no": 'If what is left is k times x^{p}, with k not 0 and p a whole number, it is one of this unit''s power functions: read k and p, then go on.'
- ask: Is p even?
  "yes": 'The x² family: x and −x give the same output; the graph is a U when p >= 2 and a flat line when p = 0.'
  "no": 'The x³ family: x and −x give opposite outputs; the graph is a straight line when p = 1.'
```

## Going further

```quarry-parts
- title: 'Even powers: x², x⁴, x⁶, ...'
  plain: 'An even power is made of copies of x that come in pairs: x² is one pair, x⁴ is two pairs, x⁶ is three. Think of dancers who always arrive in couples. When the input is negative, every minus sign has a partner, the partners cancel, and the output comes out positive. So −3 and 3 land at the same height, and the left half of the graph is a mirror image of the right half, like the two wings of a butterfly. Every even power from x² on bends into a U resting on (0, 0). The bigger the power, the flatter the bottom of the U and the steeper its sides.'
  facts:
  - 'Formula: f(x) = x^{p} with p = 2, 4, 6, ...'
  - 'Checkpoints: (−1, 1), (0, 0) and (1, 1)'
  - 'Domain: every real number, (−∞, ∞)'
  - 'Range: y >= 0, written [0, ∞); the lowest point is (0, 0)'
  - 'Mirror rule: x and −x give the same output, for example (−2)² = 4 = 2²'
  - 'Bigger p: for x between −1 and 1, other than 0, the graph sits closer to the x-axis; at x = −1, 0 and 1 the graphs meet; beyond −1 and 1 it sits farther away. ([[1|2]])² = [[1|4]] but ([[1|2]])⁴ = [[1|16]]; 2² = 4 but 2⁴ = 16'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 0
      k: 0
      xr:
      - -2
      - 2
      yr:
      - -0.5
      - 4
      points:
      - - -1.3
        - 2.8561
        - ""
      - - -1
        - 1
        - (−1, 1)
      - - -0.5
        - 0.0625
        - ""
      - - 0
        - 0
        - (0, 0)
      - - 0.5
        - 0.0625
        - ""
      - - 1
        - 1
        - (1, 1)
      - - 1.3
        - 2.8561
        - y = x⁴
    caption: The curve is y = x² and the dots are points of y = x⁴, which stays closer to the x-axis for x between −1 and 1 other than 0, climbs higher beyond them, and meets x² at (−1, 1), (0, 0) and (1, 1).
  example:
    title: The same height on both sides
    q: For f(x) = x⁴, find f(−3) and f(3). (The inputs are −3 and 3; find each output.)
    steps:
    - do: f(−3) = (−3)⁴ = (−3)(−3)(−3)(−3).
      because: The input −3 goes in place of x inside parentheses, and the power 4 means four copies of −3 multiplied together.
    - do: 'Pair them: (−3)(−3) = 9 and (−3)(−3) = 9.'
      because: A negative times a negative is positive, and 3 · 3 = 9.
    - do: "9 · 9 = 81, so f(−3) = 81."
      because: Both pairs came out positive, so no minus sign is left.
    - do: f(3) = 3⁴ = 3 · 3 · 3 · 3 = 81.
      because: 'Four copies of 3, multiplied step by step: 3 · 3 = 9, 9 · 3 = 27, 27 · 3 = 81.'
    a: |-
      f(−3) = 81
      f(3) = 81
    check: 'Second way: split the four 3s into two pairs, 3⁴ = (3 · 3)(3 · 3) = 9 · 9 = 81. The mirror rule says an even power gives −3 and 3 the same output, and it does.'
    id: college-algebra/power-functions-and-polynomial-functions/power-functions/parts/even-powers-x2-x4-x6/example
  counter:
  - wrong: Thinking x⁴ draws the same curve as x², because both make a U.
    why: They meet only at x = −1, 0 and 1. At x = 2, x² = 4 but x⁴ = 16; at x = [[1|2]], x² = [[1|4]] but x⁴ = [[1|16]].
    right: Same family and the same three checkpoints, but x⁴ hugs the x-axis longer and then climbs faster.
  tips:
  - 'Memory device: **even evens out**. In an even power the minus signs pair off, so a negative input lands at the same height as its positive twin.'
- title: 'Odd powers: x, x³, x⁵, ...'
  plain: 'An odd power always has one copy of x left over after the pairs: x³ is one pair and one extra, x⁵ is two pairs and one extra. Think of friends lining up two by two: with an odd number, someone stands alone. That lone minus sign survives, so a negative input gives a negative output, and −2 and 2 land at opposite heights; for x³ those heights are −8 and 8. The graph runs low on the left, passes through (0, 0), and runs high on the right. Spin the picture half a turn around (0, 0) and it lands on itself. The power 1 gives a straight line; from x³ on, the curve flattens as it crosses (0, 0).'
  facts:
  - 'Formula: f(x) = x^{p} with p = 1, 3, 5, ...'
  - 'Checkpoints: (−1, −1), (0, 0) and (1, 1)'
  - 'Domain: every real number, (−∞, ∞)'
  - 'Range: every real number, (−∞, ∞)'
  - 'Half-turn rule: x and −x give opposite outputs, for example (−2)³ = −8 and 2³ = 8'
  - 'Shape: p = 1 is the straight line y = x; from p = 3 on, the curve flattens as it crosses (0, 0)'
  - 'Bigger p: for x between −1 and 1, other than 0, the graph sits closer to the x-axis; at x = −1, 0 and 1 the graphs meet; beyond −1 and 1 it sits farther away. ([[1|2]])³ = [[1|8]] but ([[1|2]])⁵ = [[1|32]]; 2³ = 8 but 2⁵ = 32'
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
      compare:
        fn: identity
        a: 1
        b: 1
        h: 0
        k: 0
      points:
      - - -1
        - -1
        - (−1, −1)
      - - 0
        - 0
        - (0, 0)
      - - 1
        - 1
        - (1, 1)
    caption: 'The solid curve is y = x³ and the dashed line is y = x: both are odd powers through (−1, −1), (0, 0) and (1, 1), and x³ stays closer to the x-axis for x between −1 and 1 other than 0 and climbs farther from it beyond them.'
  example:
    title: Opposite heights on the two sides
    q: For f(x) = x³, find f(−3) and f(3). (The inputs are −3 and 3; find each output.)
    steps:
    - do: f(3) = 3³ = 3 · 3 · 3 = 27.
      because: 'Three copies of 3: 3 · 3 = 9, then 9 · 3 = 27.'
    - do: f(−3) = (−3)³ = (−3)(−3)(−3).
      because: The input −3 goes in place of x inside parentheses, so all three copies carry the minus sign.
    - do: (−3)(−3) = 9, then 9 · (−3) = −27, so f(−3) = −27.
      because: The first pair cancels to a positive 9; the third minus sign has no partner, and a positive times a negative is negative.
    a: |-
      f(3) = 27
      f(−3) = −27
    check: 'Second way: an odd power keeps one minus sign, so (−3)³ = −(3³) = −27, the opposite of f(3) = 27, as the half-turn rule says.'
    id: college-algebra/power-functions-and-polynomial-functions/power-functions/parts/odd-powers-x-x3-x5/example
  counter:
  - wrong: Expecting every odd power to bend like x³.
    why: "1 is odd too, and x¹ = x draws the straight line y = x, with no flat spot at (0, 0)."
    right: All odd powers share the half-turn rule and the checkpoints (−1, −1), (0, 0) and (1, 1); the flattening at (0, 0) starts at p = 3.
  tips:
  - 'Memory device: **odd leaves one out**. After the minus signs pair off, one is left over, so a negative input gives a negative output.'
  - 'Quick test: an odd power sends −1 to −1, an even power sends −1 to 1.'
```

## Common mistakes

```quarry-counter
- wrong: Calling f(x) = 2^{x} a power function because it has a power in it.
  why: 'In 2^{x} the base 2 is fixed and the input x sits up in the exponent. In a power function it is the other way round: x is the base and the power is a fixed number. 2^{x} doubles every time x goes up by 1, a different kind of growth with a different graph.'
  right: x² is a power function (x is the base, 2 is the fixed power); 2^{x} is not.
- wrong: Calling f(x) = x³ + 1 a power function.
  why: A power function is one number times one power of x, with nothing added. The + 1 lifts every output by 1, so at x = 0 the output is 1, and the graph misses (0, 0), a point every power function with p >= 1 passes through.
  right: x³ is a power function; x³ + 1 is a sum of two pieces, a kind of function this unit names later.
- wrong: Reading k = 3 from f(x) = (3x)².
  why: 'The power reaches everything inside the parentheses: (3x)² = (3x)(3x) = 3 · 3 · x · x = 9x².'
  right: 'k = 9 and p = 2. Check at x = 1: (3 · 1)² = 9 and 9 · 1² = 9.'
- wrong: Treating −x⁴ and (−x)⁴ as the same function.
  why: 'In −x⁴ the power acts first and the minus sign after, so at x = 2 it gives −(2⁴) = −16. In (−x)⁴ the minus sign is inside the parentheses and gets raised to the power: (−2)⁴ = 16.'
  right: −x⁴ has k = −1; (−x)⁴ is the same as x⁴, with k = 1.
- wrong: Expecting every even power to bend into a U.
  why: "0 is even, and x⁰ counts as 1: each step down a power divides by x once more, so 2³ = 8, 2² = 4, 2¹ = 2 and 2⁰ = 1. Then kx⁰ is the flat line y = k. It still mirrors across the y-axis, as every even power does, but it never bends."
  right: The U starts at p = 2. p = 0 gives a flat line and p = 1 a slanted straight line through (0, 0).
```

## Tips

- Check k with x = 1: every power of 1 is 1, so f(1) = k and the graph passes through (1, k). If f(1) is not the k you read, look again.
- Check even or odd with x = −1: (−1)^{p} is 1 when p is even and −1 when p is odd.
- Every power function with p >= 1 passes through (0, 0), because any number of zeros multiplied together is 0.
- Memory device: **even evens out, odd leaves one out**. Even powers from 2 up pair off every minus sign, and y = x^{p} looks like x²; odd powers leave one minus sign over, and y = x^{p} runs like x³, low on the left and high on the right. A negative k turns either picture upside down.
- Do the power before multiplying by k: for 3x² at x = 4, square first, 4² = 16, then 3 · 16 = 48. Squaring 3 · 4 = 12 gives 144, the output of a different function, (3x)².
- k is never 0: 0 · x^{p} is 0 for every input, a flat line along the x-axis with no shape to read.
- Negative and fractional exponents also make power functions: [[1|x]] = x^{−1} and √{x} = x^{1/2}. The even/odd graph rules on this page use whole-number exponents.

## Reminders

```quarry-remind
- skill: A power is repeated multiplication
  text: 'x^{p} means p copies of x multiplied together: 2⁴ = 2 · 2 · 2 · 2 = 16.'
- skill: Signs when multiplying and dividing
  text: 'Negative times negative is positive, negative times positive is negative, and dividing follows the same rules: (−3)(−3) = 9, 9 · (−3) = −27 and −8 ÷ 4 = −2.'
- skill: Order of operations
  text: 'A power acts before a multiplication and before a minus sign in front: −2⁴ = −(2⁴) = −16, but (−2)⁴ = 16 because the parentheses put the minus sign inside.'
- skill: Multiplying in any order
  text: 'A product can be regrouped: 2x · 2x = (2 · 2)(x · x) = 4x².'
- skill: Multiplying fractions
  text: 'Multiply the tops and multiply the bottoms: [[1|2]] · [[1|2]] = [[1|4]], so ([[1|2]])⁴ = [[1|16]].'
- skill: Dividing is multiplying by a fraction
  text: 'Dividing by 5 is the same as multiplying by [[1|5]]: [[1|5]] · 10 = [[10|5]] = 2, and 10 ÷ 5 = 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: nothing written in front (almost trivial)'
  q: 'For f(x) = x⁵, find k and p, say whether p is even or odd, and find f(2). (Find k and p means: read the number in front and the power. f(2) asks: the input is 2; find the output.)'
  steps:
  - do: k = 1.
    because: No number is written in front, and x⁵ = 1 · x⁵, since multiplying by 1 changes nothing.
  - do: p = 5, which is odd.
    because: "5 is two pairs and one left over."
  - do: f(2) = 2⁵ = 2 · 2 · 2 · 2 · 2 = 32.
    because: 'The input 2 goes in place of x, and five copies of 2 multiply out step by step: 4, 8, 16, 32.'
  a: |-
    k = 1
    p = 5, odd
    f(2) = 32
  check: 'Group the five 2s another way: (2 · 2)(2 · 2) · 2 = 4 · 4 · 2 = 32. And f(1) = 1⁵ = 1, which matches k = 1.'
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-1-nothing-written-in-front-almost-trivial
- title: 'Rung 2: a negative number in front'
  q: 'For g(x) = −4x², find k and p, say whether p is even or odd, and find g(3). (g(3) asks: the input is 3; find the output.)'
  steps:
  - do: k = −4.
    because: The number multiplying x² is −4, and its minus sign belongs to it.
  - do: p = 2, which is even.
    because: "2 is one pair."
  - do: "3² = 9."
    because: 'The power comes first: 3 · 3 = 9.'
  - do: g(3) = −4 · 9 = −36.
    because: 'Then multiply by k: 4 · 9 = 36, and a negative times a positive is negative.'
  a: |-
    k = −4
    p = 2, even
    g(3) = −36
  check: 'Multiply −4 · 3 · 3 in another order: 3 · (−4) = −12, then −12 · 3 = −36. And g(1) = −4 · 1² = −4, which matches k.'
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-2-a-negative-number-in-front
- title: 'Rung 3: a division hiding the number in front'
  q: 'For h(x) = [[x³|5]], find k and p, say whether p is even or odd, and find h(5). (h(5) asks: the input is 5; find the output.)'
  steps:
  - do: '[[x³|5]] = [[1|5]] · x³.'
    because: Dividing by 5 is the same as multiplying by [[1|5]].
  - do: k = [[1|5]] and p = 3, which is odd.
    because: Now the formula is one number, [[1|5]], times x to the power 3, and 3 is one pair and one left over.
  - do: "5³ = 5 · 5 · 5 = 125."
    because: 'The power comes first: 5 · 5 = 25, and 25 · 5 = 125.'
  - do: h(5) = [[125|5]] = 25.
    because: 'Then divide by 5: 125 ÷ 5 = 25.'
  a: |-
    k = [[1|5]]
    p = 3, odd
    h(5) = 25
  check: 'Write the top as 5 · 5 · 5: dividing by 5 undoes one of the three multiplications by 5, leaving 5 · 5 = 25. And h(1) = [[1|5]], which matches k.'
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-3-a-division-hiding-the-number-in-front
- title: 'Rung 4: two powers of x multiplied (gotcha: the powers add)'
  q: 'For r(x) = 3x² · x³, find k and p, say whether p is even or odd, and find r(2). (r(2) asks: the input is 2; find the output.)'
  steps:
  - do: x² · x³ = (x · x)(x · x · x) = x⁵.
    because: Two copies of x times three copies of x is five copies multiplied together.
  - do: r(x) = 3x⁵, so k = 3 and p = 5, which is odd.
    because: The formula is now one number times one power of x, and 5 is two pairs and one left over.
  - do: "2⁵ = 32."
    because: 'The power comes first: 2 · 2 · 2 · 2 · 2 = 32.'
  - do: r(2) = 3 · 32 = 96.
    because: Then multiply by k = 3.
  a: |-
    k = 3
    p = 5, odd
    r(2) = 96
  check: 'Use the formula as first written: 3 · 2² · 2³ = 3 · 4 · 8 = 96, the same. The gotcha: p is 2 + 3 = 5, not 2 · 3 = 6.'
  visual:
    kind: note
    params:
      lines:
      - x² · x³ = (x · x)(x · x · x)
      - = x · x · x · x · x = x⁵
      - "3x² · x³ = 3x⁵"
    caption: 'Count the copies of x: two and three make five, so the powers add.'
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-4-two-powers-of-x-multiplied-gotcha-the-powers-add
- title: 'Rung 5: a number and x inside parentheses (gotcha: k is not 2)'
  q: 'For m(x) = (2x)³, find k and p, say whether p is even or odd, and find m(2). (m(2) asks: the input is 2; find the output.)'
  steps:
  - do: (2x)³ = (2x)(2x)(2x).
    because: The power 3 reaches everything inside the parentheses, the 2 as well as the x.
  - do: (2x)(2x)(2x) = (2 · 2 · 2)(x · x · x) = 8x³.
    because: 'A product can be regrouped: the three 2s make 8 and the three x''s make x³.'
  - do: k = 8 and p = 3, which is odd.
    because: "8x³ is one number times one power of x."
  - do: m(2) = 8 · 2³ = 8 · 8 = 64.
    because: The power first, 2³ = 8, then times k = 8.
  a: |-
    k = 8
    p = 3, odd
    m(2) = 64
  check: 'Use the formula as first written: (2 · 2)³ = 4³ = 4 · 4 · 4 = 64, the same. At x = 1, (2 · 1)³ = 8, which matches k = 8.'
  visual:
    kind: note
    params:
      lines:
      - (2x)³ = (2x)(2x)(2x)
      - = (2 · 2 · 2)(x · x · x)
      - = 8x³
    caption: The power reaches everything inside the parentheses, so the 2 is cubed too.
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-5-a-number-and-x-inside-parentheses-gotcha-k-is-not-2
- title: 'Rung 6: a lone minus sign and a negative input (gotcha: two different minus signs)'
  q: 'For n(x) = −x⁶, find k and p, say whether p is even or odd, and find n(−1). (n(−1) asks: the input is −1; find the output.)'
  steps:
  - do: k = −1.
    because: 'A lone minus sign in front means multiplying by −1: −x⁶ = −1 · x⁶.'
  - do: p = 6, which is even.
    because: "6 is three pairs."
  - do: n(−1) = −(−1)⁶.
    because: The input −1 goes in place of x inside parentheses, so the power acts on the whole −1; the minus sign in front waits until after the power.
  - do: (−1)⁶ = 1.
    because: Six minus signs make three pairs, and each pair cancels.
  - do: n(−1) = −(1) = −1.
    because: Now the minus sign in front is applied.
  a: |-
    k = −1
    p = 6, even
    n(−1) = −1
  check: 'p is even, so −1 and 1 must give the same output: n(1) = −(1⁶) = −1, the same.'
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-6-a-lone-minus-sign-and-a-negative-input-gotcha-two-different-minus-signs
- title: 'Rung 7: parentheses, a negative number and a division together (genuinely hard)'
  q: 'For q(x) = [[(−2x)³|4]], find k and p, say whether p is even or odd, and find q(2). (q(2) asks: the input is 2; find the output.)'
  steps:
  - do: (−2x)³ = (−2x)(−2x)(−2x).
    because: 'The power 3 reaches everything inside the parentheses: the −2 and the x.'
  - do: (−2x)(−2x)(−2x) = (−2)(−2)(−2) · x · x · x = −8x³.
    because: 'Regroup: (−2)(−2) = 4 and 4 · (−2) = −8, since three minus signs leave one over; the three x''s make x³.'
  - do: '[[−8x³|4]] = −2x³.'
    because: 'Dividing by 4 is multiplying by [[1|4]], which divides the number in front: −8 ÷ 4 = −2.'
  - do: k = −2 and p = 3, which is odd.
    because: −2x³ is one number times one power of x.
  - do: q(2) = −2 · 2³ = −2 · 8 = −16.
    because: The power first, 2³ = 8, then times k = −2.
  a: |-
    k = −2
    p = 3, odd
    q(2) = −16
  check: 'Use the formula as first written: (−2 · 2)³ = (−4)³ = (−4)(−4)(−4) = 16 · (−4) = −64, and [[−64|4]] = −16, the same.'
  visual:
    kind: note
    params:
      lines:
      - (−2x)³ = (−2)(−2)(−2) · x · x · x = −8x³
      - '[[−8x³|4]] = −2x³'
    caption: Cube everything inside the parentheses first, then divide the number in front by 4.
  id: college-algebra/power-functions-and-polynomial-functions/power-functions/ladder/rung-7-parentheses-a-negative-number-and-a-division-together-genuinely-hard
```

## Flash cards

```quarry-flash
- id: college-algebra/power-functions-and-polynomial-functions/power-functions/flash/in-a-power-function-f-x
  q: In a **power function** f(x) = kx^{p}, what job does p do and what job does k do?
  a: |-
    p is the power. It says how many copies of x are multiplied together, and it sets the basic shape.
    k is the fixed number in front. It multiplies every height: it stretches, squashes, or (when negative) flips the graph over the x-axis.
- id: college-algebra/power-functions-and-polynomial-functions/power-functions/flash/a-square-floor-tile-with-sides
  q: A square floor tile with sides x feet long covers x² square feet. If you double the sides, how much floor does it cover, and why?
  a: |-
    Four times as much.
    The new sides are 2x, so the tile covers 2x · 2x = 4x² square feet. For example, sides of 3 feet cover 9 square feet, and sides of 6 feet cover 36 square feet.
- id: college-algebra/power-functions-and-polynomial-functions/power-functions/flash/why-do-x-and-x-give
  q: Why do x and −x give the same output for an even power, but opposite outputs for an odd power?
  a: |-
    A negative times a negative is positive, so minus signs cancel in pairs.
    Even power: every minus sign has a partner. (−2)⁴ = 16, the same as 2⁴ = 16.
    Odd power: one minus sign is left over. (−2)³ = −8, the opposite of 2³ = 8.
- id: college-algebra/power-functions-and-polynomial-functions/power-functions/flash/for-f-x-3x2-what-is
  q: For f(x) = −3x², what is f(2), and what is the tempting wrong answer?
  a: |-
    f(2) = −12. Do the power first: 2² = 4. Then multiply by k: −3 · 4 = −12.
    The wrong answer is 36, which comes from squaring −3 · 2 = −6. The power 2 belongs to x alone, not to the −3.
```

## What to keep

- Exam skills: identify a power function after simplifying, read its coefficient and exponent, and evaluate negative inputs.
- Use even/odd symmetry only for whole-number powers. Negative and fractional powers are identified in Polynomial vocabulary.
