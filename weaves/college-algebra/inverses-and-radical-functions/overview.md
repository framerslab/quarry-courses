---
id: cf4e8b4a-a9ce-59b7-8240-db271fc38457
slug: overview
title: Inverses and radical functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - why-a-quadratic-needs-its-domain-cut-to-have-an-inverse
  - finding-the-inverse-of-a-quadratic-on-a-cut-domain
  - inverses-of-other-polynomials
  - radical-functions-and-their-domains
  - inverses-of-rational-functions
  - a-function-and-its-inverse-undo-each-other
---

# Inverses and radical functions

## The story

An inverse function runs a function backward: it takes an output and hands back the input that produced it. That works only for a one-to-one function, where every output comes from one input, and the horizontal line test tells you whether a graph qualifies. A parabola fails the test, so you give it a restricted domain by cutting at the vertex, and the inverse of the half you keep is a square root function. You also find the inverse of a cubic a(x − h)³ + k, which needs no cut, the inverse of a fraction with x on the top and the bottom, and the domain of a radical function. The unit ends by checking that a function and its inverse undo each other in both orders and that their graphs are mirror images across the line y = x.

## In picture-book words

```quarry-eli5
text: |-
  Picture a coat check. You hand over a coat and get a numbered ticket. Later you hand over the ticket and get your coat back. A function is the first trade: a number goes in and a number comes out. An inverse function is the second trade: it takes the output and hands back the input that produced it.

  The trade back works only when every ticket belongs to one coat. A function like that is called a one-to-one function. Squaring is a careless coat check: 3 and −3 both get ticket 9, so ticket 9 cannot say whose coat it is. The fix is to serve only half of the customers, for example 0 and up. That half is the restricted domain, and on a parabola you cut at the vertex. Reading a ticket back is then a square root. Cubing is a careful coat check: 3 gets ticket 27 and −3 gets ticket −27, so nothing has to be cut.

  The rest of the unit is the same counter with different coats. A fraction such as (2x + 1) ÷ (x − 3), with x on the top and the bottom and nothing that cancels, has one number it cannot take in and one number it never gives out, and its inverse function trades those two. A radical function has x under a root sign, and a square root accepts a number only when the inside comes out 0 or more. Last, you test the round trip: coat to ticket and back to the same coat, then ticket to coat and back to the same ticket. On a graph, the two curves are mirror images across the line y = x.
visual:
  kind: mapping
  params:
    pairs:
    - - 3
      - 9
    - - -3
      - 9
    - - 2
      - 4
    - - -2
      - 4
    ok: true
  caption: Squaring is still a function, but 3 and −3 share the ticket 9, so ticket 9 cannot be traded back for one coat.
```

## The plan

```quarry-plan
know:
- 'What an inverse function does: it runs a function backward. It takes an output and hands back the one input that produced it.'
- 'Only a one-to-one function has an inverse function. One-to-one means every output comes from one input. Squaring fails: 3 and −3 both give 9. The horizontal line test is the check on a graph. A whole parabola fails it.'
- 'The method for every inverse in this unit: write y = f(x), swap x and y, then solve for y.'
- 'Domain and range trade places: the domain of f⁻¹ is the range of f, and the range of f⁻¹ is the domain of f.'
- 'A parabola f(x) = a(x − h)² + k has its vertex at (h, k). Cut there to get a restricted domain: keep x >= h (the right half) or x <= h (the left half).'
- 'Undoing a square gives two candidates, one plus and one minus, which are the same only when the square is 0. The restricted domain picks the sign: plus for the right half, minus for the left half. Undoing a cube gives one value and takes no ± sign.'
- A square root (and every even root) needs its inside to be 0 or more. A cube root (and every odd root) takes every real number.
- 'The test for inverses: f⁻¹(f(x)) = x and f(f⁻¹(x)) = x, in both orders. On a graph the two curves are mirror images across the line y = x, and the point (a, b) on one means (b, a) is on the other.'
rebuild:
- The inverse of a quadratic on a restricted domain, f⁻¹(x) = h ± √{(x − k) ÷ a}. Do not memorize it. Swap x and y, subtract k, divide by a, take the square root, add h. Then let the restricted domain pick the sign.
- The inverse of a cubic f(x) = a(x − h)³ + k with a ≠ 0, f⁻¹(x) = ∛([[x − k|a]]) + h. Do not memorize it. Swap x and y, subtract k, divide by a, take the cube root, add h. No cut and no ± sign.
- The inverse of f(x) = [[ax + b|cx + d]] with c ≠ 0 and ad − bc ≠ 0, f⁻¹(x) = [[−dx + b|cx − a]]. Do not memorize it. Swap x and y, multiply both sides by the bottom, move every term with y to one side, pull y out as a common factor, then divide.
- The range of a quadratic. Do not memorize it. (x − h)² is never negative, so a(x − h)² + k is at least k when a > 0 and at most k when a < 0. Cutting the domain at the vertex does not change the range.
- The domain of a square root function such as √{ax + b}. There is no formula to memorize. Write inside >= 0, which is ax + b >= 0, and solve that inequality each time.
- 'The one number such a fraction [[ax + b|cx + d]] cannot take in and the one number it never gives out. Rebuild both: the input that makes the bottom 0 is left out of the domain, and the number left out of the range is the number the inverse function cannot take in.'
sheet:
- 'Quadratic f(x) = a(x − h)² + k, vertex (h, k). On x >= h: f⁻¹(x) = h + √{(x − k) ÷ a}. On x <= h: f⁻¹(x) = h − √{(x − k) ÷ a}.'
- 'Range of f(x) = a(x − h)² + k: y >= k when a > 0, y <= k when a < 0.'
- 'Cubic f(x) = a(x − h)³ + k: f⁻¹(x) = ∛([[x − k|a]]) + h. Domain (−∞, ∞), range (−∞, ∞), no restricted domain.'
- 'Rational f(x) = [[ax + b|cx + d]] with c ≠ 0 and ad − bc ≠ 0: f⁻¹(x) = [[−dx + b|cx − a]]. Domain of f: x ≠ −[[d|c]]. Range of f: y ≠ [[a|c]].'
- 'Domain of √{ax + b}: solve ax + b >= 0. Domain of ∛(ax + b): (−∞, ∞).'
- 'Inverse test: g(f(x)) = x for every x in the domain of f, and f(g(x)) = x for every x in the domain of g. Then g = f⁻¹.'
devices:
- 'What an inverse function does: the coat check. Coat in, ticket out. Ticket in, same coat out.'
- 'One-to-one function: the careless coat check. 3 and −3 both get ticket 9, so ticket 9 cannot say whose coat it is. One ticket, one coat, or no trade back.'
- 'Swap, then solve: socks, then shoes. To undo, take off the shoes first, then the socks. Same steps, backward order, each one reversed.'
- 'Domain and range trade places: the swap of x and y swaps their lists too. What f gives out is what f⁻¹ takes in.'
- 'Cutting a parabola: cut at the turn. The vertex (h, k) is where the U turns around, so h is where the kept half starts or ends.'
- 'The ± sign: a friend says, I am 2 blocks from your home. East or west? Undoing a square has the same problem, and the restricted domain is the missing direction.'
- 'Root domains: the guard at the gate. The square root guard turns away every negative inside. The cube root gate stands open.'
- 'The inverse test: a round trip, both ways. Coat to ticket to coat, then ticket to coat to ticket. On the graph, (a, b) flips to (b, a) across the mirror y = x.'
```

## Refreshers

```quarry-refresh
title: The horizontal line test and one-to-one functions
plain: 'A one-to-one function never gives the same output twice. Think of a coat check: each ticket goes with one coat, and each coat goes with one ticket, so the clerk can always work backward from the coat to the ticket. To test a graph, hold a ruler flat, side to side, and slide it up the page. If the ruler never touches the graph in two places at once, the function is one-to-one, and it has an inverse function. If the ruler touches the graph twice at any height, two inputs share that output, and the function cannot be run backward.'
steps:
- 'The question: is f(x) = x² a one-to-one function? In plain words: can two different inputs give the same output? If they can, the function is not one-to-one.'
- Picture the graph of y = x². It is a U-shaped curve with its lowest point at (0, 0), because squaring a number never gives a negative result.
- Lay a horizontal line across the curve at height 4, the line y = 4. Every point on that line has the output 4, so the line finds every input whose output is 4.
- Count the places where the line meets the curve. It meets at x = −2 and at x = 2, because (−2)² = 4 and 2² = 4.
- Two meeting points means two inputs share the output 4. So f(x) = x² fails the horizontal line test. It is not one-to-one, and it has no inverse on its whole domain.
- Compare with y = x³. The line at height 8 meets that graph only at x = 2, because 2³ = 8 while (−2)³ = −8. Every horizontal line meets that graph once, so y = x³ is one-to-one.
why: An inverse has to send each output back to the input it came from. If the output 4 came from both −2 and 2, the inverse would need two answers for 4, and a function is allowed only one answer per input. A horizontal line is the set of all points with one fixed output. So a horizontal line that meets the graph twice is a picture of two inputs sharing an output, which is the one thing an inverse cannot handle.
tryit:
- q: Does the line y = 3x − 1 pass the horizontal line test?
  a: |-
    Yes.
    A slanted straight line crosses every horizontal line once, so it is a one-to-one function and it has an inverse.
  id: college-algebra/inverses-and-radical-functions/refresh/the-horizontal-line-test-and-one-to-one-functions/try/does-the-line-y-3x
- q: Is f(x) = x² + 1 a one-to-one function? Give two inputs that prove your answer.
  a: |-
    No.
    f(−1) = 2 and f(1) = 2, so the horizontal line at height 2 meets the graph twice.
  id: college-algebra/inverses-and-radical-functions/refresh/the-horizontal-line-test-and-one-to-one-functions/try/is-f-x-x2-1
counter:
- wrong: Using a vertical line to decide whether a function has an inverse.
  why: 'The vertical line test answers a different question: is this graph a function at all. The parabola y = x² passes the vertical line test and still has no inverse on its whole domain.'
  right: Vertical lines test for a function. Horizontal lines test for a one-to-one function, the kind that has an inverse.
tips:
- 'Memory cue: vertical line, is it a function. Horizontal line, does it have an inverse.'
- One failing line is enough. Once you find a horizontal line that meets the graph twice, you can stop testing.
visual:
  kind: graph
  params:
    fn: square
    xr:
    - -4
    - 4
    yr:
    - -1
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
  caption: The horizontal line at height 4 meets the parabola twice, so the inputs −2 and 2 share the output 4.
id: college-algebra/inverses-and-radical-functions/refresh/the-horizontal-line-test-and-one-to-one-functions
```

```quarry-refresh
title: Solving for x
plain: 'Solving for x means getting x alone on one side of the equals sign. Think of x as a gift wrapped in layers: first it was squared, then multiplied by 2, then 3 was added. To get the gift out you unwrap in the opposite order, last layer first: take away the 3, divide by 2, then undo the square with a square root. Each time, you do the same thing to both sides, so the equation stays level like a balanced scale. The square root step has one catch: when x² equals a number above 0, x can be that number''s root or the negative of it, and the problem tells you which one to keep. The symbol √ alone names only the root that is 0 or more. When x² equals 0, x is 0, and when it equals a number below 0, no real x works.'
steps:
- 'The problem: solve y = 2x² + 3 for x, where x ≥ 0. In plain words: rewrite the equation so it starts with x = and has only y and numbers on the other side.'
- 'List what was done to x, in order: it was squared, then multiplied by 2, then 3 was added. You will undo these with the last one first.'
- 'Subtract 3 from both sides: y − 3 = 2x². Subtracting 3 undoes adding 3, and doing it to both sides keeps the two sides equal.'
- 'Divide both sides by 2: [[y − 3|2]] = x². Dividing by 2 undoes multiplying by 2. The whole left side, y − 3, goes over the 2.'
- 'Take the square root of both sides: x = ±√{[[y − 3|2]]}. The square root undoes the square. The sign ± is read plus or minus, and it is there because a positive number and its negative have the same square.'
- 'Choose the sign. The problem says x ≥ 0, so keep the plus: x = √{[[y − 3|2]]}. If it had said x ≤ 0, you would keep the minus.'
- 'Test with a number. Put x = 2 in the original: y = 2 · 2² + 3 = 2 · 4 + 3 = 11. Now put y = 11 in the answer: [[11 − 3|2]] = [[8|2]] = 4, and √{4} = 2. The 2 comes back, so the formula passes this check.'
why: 'Two different numbers can have the same square: 3² = 9 and (−3)² = 9. So when you know only that x² = 9, x could be 3 or −3, and the full answer is x = ±3. The square root symbol by itself means the root that is 0 or more, so you must write the ± yourself. A side condition such as x ≥ 0 is what lets you drop one of the two and end with a single formula.'
tryit:
- q: Solve y = x² − 5 for x, where x ≥ 0.
  a: |-
    x = √{y + 5}
    Add 5 to both sides to get y + 5 = x², take the square root, and keep the plus sign because x ≥ 0.
  id: college-algebra/inverses-and-radical-functions/refresh/solving-for-x/try/solve-y-x2-5
- q: Solve y = 3x² + 1 for x, where x ≤ 0.
  a: |-
    x = −√{[[y − 1|3]]}
    Subtract 1, divide by 3, take the square root, and keep the minus sign because x ≤ 0.
  id: college-algebra/inverses-and-radical-functions/refresh/solving-for-x/try/solve-y-3x2-1
counter:
- wrong: From x² = 9, writing only x = 3.
  why: (−3)² is also 9, so one of the two answers was lost before the problem had a chance to choose between them.
  right: Write x = ±3 first, then use the condition on x to pick one.
- wrong: Dividing only the y by 2 and writing [[y|2]] − 3 = x².
  why: Dividing a side by 2 divides everything on that side. With y = 11 this gives 5.5 − 3 = 2.5, but the true value of x² is 4.
  right: 'Subtract 3 first, then put the whole y − 3 over the 2: [[y − 3|2]] = x².'
tips:
- Undo in reverse order, the way you take off shoes before socks.
- 'Always test your formula with one number: pick an x, find y, then feed that y back in and see whether your x returns.'
remind:
- skill: Order of operations
  text: 'In 2x² + 3 the square happens first, then the times 2, then the plus 3: with x = 2 you get 2 · 4 + 3 = 11.'
visual:
  kind: balance
  params:
    left: y − 3
    right: "2x²"
  caption: Taking 3 off both pans keeps the scale level, which is how y = 2x² + 3 becomes y − 3 = 2x².
id: college-algebra/inverses-and-radical-functions/refresh/solving-for-x
```

```quarry-refresh
title: The domain of a square root
plain: 'The domain of a function is the set of inputs it can accept. A square root asks: what number, 0 or more, times itself, gives this? For 9 the answer is 3. For 0 the answer is 0. For −9 there is no answer among the real numbers, because any number times itself comes out 0 or more. So a square root is like a vending machine that refuses one kind of coin: it takes anything that makes the inside 0 or positive, and it refuses anything that makes the inside negative. Finding the domain means finding which x keep the inside from going negative. The same holds for any even root, such as a fourth root.'
steps:
- 'The problem: find the domain of f(x) = √{2x − 6}. In plain words: which numbers can you put in for x and still get a real number out?'
- 'Look at the inside of the root, 2x − 6. The root works only when the inside is 0 or more, so write that as an inequality: 2x − 6 ≥ 0.'
- 'Add 6 to both sides: 2x ≥ 6. This moves the plain number away from the x term.'
- 'Divide both sides by 2: x ≥ 3. The 2 is positive, so the inequality sign keeps its direction.'
- Test 3 itself and one number on each side of it. x = 5 gives √{2 · 5 − 6} = √{4} = 2, which works. x = 3 gives √{0} = 0, which works. x = 1 gives √{−4}, which is not a real number.
- 'Write the domain: x ≥ 3. In interval notation that is [3, ∞). The square bracket says that 3 is included.'
why: 'Squaring can never produce a negative number: 3 · 3 = 9 and (−3) · (−3) = 9, because a negative times a negative is positive. So no real number squares to −9, and √{−9} has nothing to point to. Zero is allowed, because 0 · 0 = 0. That is why the condition is inside ≥ 0 and not inside > 0. Fourth roots and sixth roots behave the same way, since an even number of equal factors always multiplies to 0 or more.'
tryit:
- q: Find the domain of f(x) = √{x + 4}.
  a: |-
    x ≥ −4, or [−4, ∞)
    Set x + 4 ≥ 0 and subtract 4 from both sides.
  id: college-algebra/inverses-and-radical-functions/refresh/the-domain-of-a-square-root/try/find-the-domain-of-f-x
- q: Find the domain of g(x) = √{10 − 2x}.
  a: |-
    x ≤ 5, or (−∞, 5]
    Set 10 − 2x ≥ 0. Add 2x to both sides to get 10 ≥ 2x, then divide by 2 to get 5 ≥ x, which says the same thing as x ≤ 5.
  id: college-algebra/inverses-and-radical-functions/refresh/the-domain-of-a-square-root/try/find-the-domain-of-g-x
counter:
- wrong: Solving 2x − 6 > 0 and writing the domain as (3, ∞).
  why: That throws out x = 3, but √{0} = 0 is a real output.
  right: Use ≥. The domain is [3, ∞), with 3 included.
- wrong: Saying the domain of √{2x − 6} is x ≥ 0 because roots need positive numbers.
  why: The condition is on the whole inside, not on x alone. x = 1 is positive and still gives √{−4}.
  right: 'Set the whole inside to 0 or more: 2x − 6 ≥ 0, so x ≥ 3.'
tips:
- Finish every domain problem by testing one number inside your answer and, when the domain leaves any number out, one number outside it.
- 'Even root: the inside must be 0 or more. Odd root, such as a cube root: no condition at all.'
remind:
- skill: Flipping an inequality
  text: 'Multiplying or dividing both sides by a negative number flips the sign: −2x ≥ −10 becomes x ≤ 5.'
visual:
  kind: number_line
  params:
    lo: 3
    hi: null
    lo_closed: true
    hi_closed: false
    notation: true
  caption: The filled dot at 3 and the shading to the right show every input that √{2x − 6} accepts.
id: college-algebra/inverses-and-radical-functions/refresh/the-domain-of-a-square-root
```

## Vocabulary

```quarry-vocab
- term: inverse function
  plain: The function that undoes another function. If f turns 3 into 7, then the inverse, written f^{−1}, turns 7 back into 3.
  like: 'An undo button: whatever the function did, the inverse takes back.'
  example: f(x) = x + 4 has the inverse f^{−1}(x) = x − 4. f(3) = 7 and f^{−1}(7) = 3.
  visual:
    kind: compose
    params:
      x: "3"
      inner: add 4
      mid: "7"
      outer: subtract 4
      out: "3"
    caption: The second machine undoes the first, so the 3 that went in comes back out.
  id: college-algebra/inverses-and-radical-functions/term/inverse-function
- term: one-to-one function
  plain: A function in which every output comes from only one input. No two inputs share an output, so no horizontal line meets its graph twice.
  like: 'A coat check: each ticket matches one coat, and each coat matches one ticket.'
  example: f(x) = 2x + 1 is one-to-one. f(x) = x² is not, because f(−2) = 4 and f(2) = 4.
  visual:
    kind: mapping
    params:
      pairs:
      - - 1
        - 3
      - - 2
        - 5
      - - 3
        - 7
      ok: true
    caption: Each output has one arrow arriving, so every arrow can be reversed without confusion.
  id: college-algebra/inverses-and-radical-functions/term/one-to-one-function
- term: restricted domain
  plain: A domain made smaller on purpose. You keep only part of the inputs, such as x ≥ 0, so that the function becomes one-to-one and can have an inverse.
  like: Folding a paper U down the middle and keeping one side.
  example: f(x) = x² with x ≥ 0 keeps the right half of the parabola. Now the output 4 comes only from x = 2.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: null
      lo_closed: true
      hi_closed: false
      notation: true
    caption: Only the inputs from 0 to the right are kept, so each output of x² has one input left.
  id: college-algebra/inverses-and-radical-functions/term/restricted-domain
- term: radical function
  plain: A function whose rule has the input x under a root sign, such as a square root or a cube root.
  like: A machine whose key step undoes a power. A square root asks which number, 0 or more, squared gives this; a cube root asks which number, cubed, gives this.
  example: f(x) = √{x − 2} is a radical function. f(11) = √{9} = 3.
  visual:
    kind: machine
    params:
      input: "11"
      rule: subtract 2, then take the square root
      output: "3"
    caption: The input 11 becomes 9 inside the root, and the root of 9 is 3.
  id: college-algebra/inverses-and-radical-functions/term/radical-function
- term: square root function
  plain: The function f(x) = √{x}, or a shifted or stretched copy of it. It accepts only inputs that keep the inside 0 or more. Its graph is half of a sideways parabola.
  like: A hill that starts steep and keeps getting flatter as you walk right.
  example: 'f(x) = √{x}: f(9) = 3, f(0) = 0, and f(−9) is not a real number.'
  visual:
    kind: graph
    params:
      fn: sqrt
      xr:
      - -2
      - 10
      yr:
      - -1
      - 4
      marks:
      - domain
      - range
      points:
      - - 0
        - 0
        - (0, 0)
      - - 4
        - 2
        - (4, 2)
      - - 9
        - 3
        - (9, 3)
    caption: The graph starts at (0, 0) and exists only to the right, because negative inputs are refused.
  id: college-algebra/inverses-and-radical-functions/term/square-root-function
- term: cube root function
  plain: The function f(x) = ∛x, or a shifted or stretched copy of it. It asks what number, used as a factor three times, gives x. It accepts every real number, negatives included.
  like: A lazy S lying on its side that runs forever left and right.
  example: ∛8 = 2 because 2 · 2 · 2 = 8. ∛(−8) = −2 because (−2) · (−2) · (−2) = −8.
  visual:
    kind: graph
    params:
      fn: cbrt
      xr:
      - -9
      - 9
      yr:
      - -3
      - 3
      points:
      - - -8
        - -2
        - (−8, −2)
      - - 0
        - 0
        - (0, 0)
      - - 8
        - 2
        - (8, 2)
    caption: The graph continues to the left of 0 as well as to the right, because a cube root accepts negative inputs.
  id: college-algebra/inverses-and-radical-functions/term/cube-root-function
```
