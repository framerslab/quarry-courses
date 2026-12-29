---
id: d4b3cb8e-3f1c-5586-be67-8945820ff79c
slug: inverses-of-other-polynomials
title: Inverses of other polynomials
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverses of other polynomials

## In plain words

A polynomial is a sum of terms such as 2x³ or −5, where x carries whole-number powers. A cubic is a polynomial whose highest power is x³, and x³ means x · x · x. Picture a coat check. Squaring is a careless coat check: 3 and −3 both get ticket 9, so the ticket cannot say whose coat it is. Cubing is a careful one: 3 gets ticket 27 and −3 gets ticket −27. Every ticket points back to one person. So a cubic such as x³ + 4 has an inverse function on its whole domain, and nothing has to be cut. Reading a ticket back is the cube root: ∛27 = 3 because 3 · 3 · 3 = 27.

## Picture

```quarry-visual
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
  - 1
  - -8
  points:
  - - 2
    - 8
    - (2, 8)
  - - 1
    - 1
    - (1, 1)
  - - -2
    - -8
    - (−2, −8)
caption: Each horizontal line meets the graph of y = x³ at one point, so every output comes from one input.
```

![The graph of y = x³ for x from −2.5 to 2.5.](./assets/diagrams/inverses-of-other-polynomials-picture-1.svg)

## Why it works

Cubing keeps the sign of a number: a positive cubed is positive, and a negative cubed is negative. Cubing also keeps the order: a larger number always has a larger cube. So two different inputs can never share an output, and every horizontal line meets the graph of y = x³ exactly once. Shifting, stretching or flipping that graph does not add a second meeting point. Each output has one input, so the cube root gives one answer and no ± choice is needed. Squaring throws the sign away, and that is the only reason a quadratic needed a restricted domain.

## The rule

A cubic of the form f(x) = a(x − h)³ + k, with a ≠ 0, is a one-to-one function on all real numbers, so it has an inverse function with no restricted domain. To find it: write y = f(x), swap x and y, and solve for y, using a cube root to undo the cube. A cube root has one value and takes no ± sign. The result is f^{−1}(x) = ∛([[x − k|a]]) + h, with domain (−∞, ∞) and range (−∞, ∞).

## How to do it

1. Look at the shape. If x appears once, inside a single cube, the function is x³ shifted, stretched or flipped. It is one-to-one and needs no cut.
2. Write y in place of f(x).
3. Swap x and y. The equation now describes the inverse.
4. Undo whatever sits outside the cube, last thing done first: move an added or subtracted number to the other side, then divide or multiply away the number in front.
5. With the cube alone on its side, take the cube root of both sides. Write no ± sign.
6. If anything is still attached to y, such as y − 2, undo it. That number lands outside the root.
7. Rename y as f^{−1}(x). State the domain and the range: both are all real numbers.
8. Check with a number. Put an input into f, feed the output into f^{−1}, and confirm that the input comes back.

## Table

```quarry-table
head:
- Function
- Do two inputs share an output?
- Cut needed?
- Undo step
rows:
- - f(x) = x²
  - Yes. (−3)² = 9 and 3² = 9.
  - Yes, at the vertex.
  - Square root, with the sign chosen to match the cut.
- - f(x) = x³
  - No. (−3)³ = −27 and 3³ = 27.
  - No.
  - Cube root. One answer, no ±.
- - f(x) = 2(x + 1)³ − 3
  - No. It is x³ shifted and stretched.
  - No.
  - Add 3, divide by 2, cube root, subtract 1.
- - f(x) = x³ − x
  - Yes. The inputs −1, 0 and 1 all give 0.
  - It has no inverse on all real numbers.
  - The method of this lesson does not apply.
```

## Worked example

```quarry-example
title: The inverse of a stretched and raised cubic
q: Find the inverse function of f(x) = 2x³ + 6, and state its domain and range.
steps:
- do: 'Say what the question asks: build the rule that takes each output of f back to the one input it came from.'
  because: An inverse function runs the original function backward. If f turns 2 into 22, the inverse must turn 22 into 2.
- do: 'Check the shape: x appears once, inside one cube. This is x³ stretched by 2 and raised by 6.'
  because: A stretched and raised copy of x³ still meets every horizontal line once, so f is a one-to-one function and no restricted domain is needed.
- do: Write y = 2x³ + 6.
  because: y is the name of the output. Naming it makes the swap in the next step visible.
- do: 'Swap x and y: x = 2y³ + 6.'
  because: The inverse trades the roles of input and output, so the two letters trade places.
- do: 'Subtract 6 from both sides: x − 6 = 2y³.'
  because: f cubes first, then doubles, then adds 6. Adding 6 was done last, so it is undone first. This step clears everything from the right side except the term holding y.
- do: 'Divide both sides by 2: [[x − 6|2]] = y³.'
  because: Doubling is the next thing to undo. This step leaves the cube alone on its side, ready for the cube root.
- do: 'Take the cube root of both sides: y = ∛([[x − 6|2]]).'
  because: The cube root undoes the cube. Only one number has a given cube, so there is one answer and no ± sign.
- do: 'Rename y: f^{−1}(x) = ∛([[x − 6|2]]). Domain: (−∞, ∞). Range: (−∞, ∞).'
  because: f accepts every real number and its outputs cover every real number. The inverse's inputs are f's outputs, and the inverse's outputs are f's inputs, so both lists are all real numbers.
a: |-
  f^{−1}(x) = ∛([[x − 6|2]])
  Domain: (−∞, ∞)
  Range: (−∞, ∞)
check: 'A round trip with numbers. In the table, the column under 2 shows f(2) = 2 · 8 + 6 = 22. Then f^{−1}(22) = ∛([[22 − 6|2]]) = ∛([[16|2]]) = ∛8 = 2, the starting input. A negative input works too: f(−1) = 2 · (−1) + 6 = 4, and f^{−1}(4) = ∛([[4 − 6|2]]) = ∛(−1) = −1. A second way to the formula: f cubes, doubles, then adds 6, so the reverse is subtract 6, halve, then cube root, which is the same rule.'
visuals:
- kind: fntable
  params:
    in: x
    out: f(x) = 2x³ + 6
    x:
    - -2
    - -1
    - 0
    - 1
    - 2
    "y":
    - -10
    - 4
    - 6
    - 8
    - 22
    eval:
    - 2
  caption: Every output in the bottom row appears once, so each one can be traced back to a single input.
- kind: compose
  params:
    x: "2"
    inner: 'f: cube, double, add 6'
    mid: "22"
    outer: 'f inverse: subtract 6, halve, cube root'
    out: "2"
  caption: The second machine reverses the first, step by step, so the input 2 comes back out.
id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/example
```

## The trap

The most common mistake is carrying square root habits into cube roots: writing ± in front of the cube root, or cutting the domain as if the cubic were a parabola. A cube root has one value. ∛8 is 2 only, because (−2)³ is −8 and not 8. Before writing ±, ask whether the power being undone is even or odd. Only an even power loses the sign.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw y = x³ and, dashed behind it, y = x². Lay a ruler flat at height 4. The ruler meets the dashed parabola twice, at x = −2 and x = 2, so the output 4 has two inputs. The same ruler meets the cubic once, near x = 1.59. Slide the ruler to any height, even below the x-axis: the cubic is always met exactly once. One meeting point per height means the function can be run backward without cutting anything.'
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      b: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -9
      - 9
      compare:
        fn: square
        a: 1
        b: 1
        h: 0
        k: 0
      hlines:
      - 4
      points:
      - - -2
        - 4
        - (−2, 4)
      - - 2
        - 4
        - (2, 4)
      - - 1.587401052
        - 4
        - (∛4, 4)
    caption: The line at height 4 meets the dashed parabola twice and the solid cubic once.
- label: With small numbers
  text: 'Look at the table for x³. The inputs −2, −1, 0, 1, 2 give the outputs −8, −1, 0, 1, 8. Find 8 in the output row: it appears once, under the input 2. Find −8: it appears once, under −2. No output repeats. Now imagine the same table for x². The outputs would be 4, 1, 0, 1, 4, and both 4 and 1 would appear twice. A repeated output is what forces a cut. The cubic has none.'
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
      solve: 8
    caption: The output 8 sits in one cell only, under the input 2, so ∛8 has one answer.
- label: As a story
  text: 'Putting on socks and then shoes is undone by taking off shoes and then socks: last on, first off. The function f(x) = 2x³ + 6 does three things in order: cube, double, add 6. Its inverse takes them off in reverse order: subtract 6, halve, cube root. Because each of those three steps can be undone in one way only, the whole function can be undone in one way only.'
- label: Rule of thumb
  text: Odd keeps, even loses. An odd power such as x³ keeps the sign of the input, so nothing is lost and the function can be reversed everywhere. An even power such as x² loses the sign, so half of the inputs must be cut away before it can be reversed.
```

## Ways to say and write it

```quarry-forms
words: 'Say: f inverse of x equals the cube root of x. Say: the cube root of 8 is 2.'
sentence: 'The inverse function of the cubing function is the cube root function: it takes a number and returns the one number whose cube is that number.'
math:
- f(x) = x³ and f^{−1}(x) = ∛x
- y = x³ means the same as x = ∛y
- ∛8 = 2 because 2³ = 8
- ∛(−8) = −2 because (−2)³ = −8
- 'Domain of f^{−1}: (−∞, ∞). Range of f^{−1}: (−∞, ∞).'
analogy: A coat check that gives every coat its own ticket, so any ticket can be traded back for exactly one coat.
visual:
  kind: compose
  params:
    x: "3"
    inner: 'cube it: x³'
    mid: "27"
    outer: 'cube root: ∛x'
    out: "3"
  caption: The cube root machine reads the output 27 back to the single input 3.
```

## Strategy

```quarry-strategy
title: Finding the inverse of a cubic with one cube
steps:
- Check that x appears once, inside a single cube. If so, the function is one-to-one and needs no cut.
- Write y for f(x), then swap x and y.
- 'Clear the side holding y until the cube is alone: first move any added or subtracted number, then divide or multiply away the number attached to the cube.'
- Take the cube root of both sides. Write no ± sign.
- Undo anything still attached to y. That number goes outside the root.
- Rename y as f^{−1}(x) and state the domain and range, both (−∞, ∞).
- 'Check with a round trip: one positive input and one negative input should each come back.'
flow:
- ask: Does x appear once, inside a single cube, as in a(x − h)³ + k?
  "yes": The function is one-to-one. No cut is needed. Write y for f(x), swap x and y, and go on.
  "no": Test a few inputs for a repeated output, as with x³ − x at −1, 0 and 1. If an output repeats, there is no inverse on all real numbers and this method stops.
- ask: After the swap, is a number added to or subtracted from the cube term?
  "yes": Move it to the other side by doing the opposite to both sides.
  "no": Go on.
- ask: Is the cube multiplied or divided by a number?
  "yes": Divide or multiply both sides by that number, so the cube stands alone.
  "no": Go on.
- ask: Is the cube alone on its side?
  "yes": Take the cube root of both sides. One value, no ± sign.
  "no": Go back and finish clearing the outside of the cube.
- ask: Is anything still attached to y, such as y − 2 or y + 1?
  "yes": Undo it on both sides. The number ends up outside the root.
  "no": Rename y as f^{−1}(x), state the domain and range, and check with a number.
```

## Common mistakes

```quarry-counter
- wrong: Solving y³ = x − 4 as y = ±∛(x − 4), the way a square is undone.
  why: 'The ± belongs to squares, where two numbers share a square: 3² = 9 and (−3)² = 9. Cubes are not shared: 2³ = 8 but (−2)³ = −8. Only one number cubes to x − 4.'
  right: y = ∛(x − 4), one value, no ± sign.
- wrong: Cutting the domain of f(x) = x³ + 4 to x >= 0 before inverting, the way a parabola is cut at its vertex.
  why: 'The cut throws away half of a function that was already one-to-one. With the cut, f(−2) = −4 would be lost, yet the inverse handles it without trouble: ∛(−4 − 4) = ∛(−8) = −2.'
  right: Keep every real number. The domain of f and the domain of f^{−1} are both (−∞, ∞).
- wrong: Saying ∛(−8) is not a real number, because a root cannot hold a negative.
  why: 'That limit belongs to square roots, since no real number squared is negative. A negative number cubed is negative: (−2) · (−2) · (−2) = −8.'
  right: ∛(−8) = −2. A cube root accepts any real number.
- wrong: For f(x) = (x − 2)³, writing f^{−1}(x) = ∛(x + 2) with the 2 inside the root.
  why: Test it. f(5) = 27, but ∛(27 + 2) = ∛29, which is about 3.07 and not 5. The shift happened inside the cube, so it is undone after the cube root, outside it.
  right: f^{−1}(x) = ∛x + 2, and then ∛27 + 2 = 3 + 2 = 5.
- wrong: Believing every cubic is one-to-one, and trying to invert f(x) = x³ − x by swap and solve.
  why: f(−1), f(0) and f(1) are all 0, so the output 0 has three inputs. The rule covers a cubic where x sits inside one cube, such as a(x − h)³ + k.
  right: When x appears in more than one term, test for a repeated output first. If one is found, the function has no inverse on all real numbers.
```

## Tips

- Memory device: odd keeps, even loses. An odd power keeps the sign, so x³ needs no cut: (−2)³ = −8 and 2³ = 8. An even power loses it, so x² needs a cut: (−2)² = 4 and 2² = 4. The same holds for higher powers: (−2)^{5} = −32 and 2^{5} = 32 differ, while (−2)^{4} and 2^{4} are both 16.
- Do not memorize the formula f^{−1}(x) = ∛([[x − k|a]]) + h. Swap and solve rebuilds it in ten seconds, and the rebuild is harder to get wrong than a remembered formula.
- Undo in reverse order: last on, first off, like shoes and socks. List what f does to x in order, then reverse the list and reverse each step.
- Know the small cubes cold, since they make checking fast: 1³ = 1, 2³ = 8, 3³ = 27, 4³ = 64, 5³ = 125. Their negatives give −1, −8, −27, −64, −125.
- For the check, pick an input that makes the arithmetic clean, then test one negative input as well. A sign mistake often hides until a negative number is tried.
- A number that sat outside the cube in f ends up inside the root in f^{−1}. A number that sat inside the cube in f ends up outside the root in f^{−1}.

## Reminders

```quarry-remind
- skill: Cubing a number
  text: x³ means x · x · x. So 2³ = 2 · 2 · 2 = 8, and (−2)³ = (−2) · (−2) · (−2) = 4 · (−2) = −8. A negative cubed stays negative.
- skill: The horizontal line test
  text: If no horizontal line meets a graph twice, every output comes from one input, and the function is a one-to-one function. y = x² fails at height 4, where x = −2 and x = 2 both land.
- skill: Swap and solve
  text: 'To find an inverse, write y for f(x), swap x and y, then solve for y. For y = x + 5: swap to x = y + 5, then y = x − 5.'
- skill: Keeping an equation balanced
  text: Whatever is done to one side is done to the other. From x − 6 = 2y³, dividing both sides by 2 gives [[x − 6|2]] = y³. The whole left side is divided, not only the x.
- skill: A negative number in the bottom of a fraction
  text: 'Multiplying the top and the bottom by −1 keeps the value and moves the sign: [[x − 1|−2]] = [[1 − x|2]]. With x = 5, both sides are −2.'
- skill: Reading (−∞, ∞)
  text: The interval (−∞, ∞) means every real number, with no number left out.
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the plain cube'
  q: Find the inverse function of f(x) = x³.
  steps:
  - do: 'Say what the question asks: find the rule that takes each cube back to the number that was cubed.'
    because: The inverse must turn 27 back into 3 and −8 back into −2.
  - do: Write y = x³.
    because: y names the output.
  - do: 'Swap x and y: x = y³.'
    because: The inverse trades input and output.
  - do: 'Take the cube root of both sides: ∛x = y.'
    because: The cube root undoes the cube and has one value, so no ± sign appears.
  - do: 'Rename y: f^{−1}(x) = ∛x.'
    because: y now stands for the output of the inverse.
  a: |-
    f^{−1}(x) = ∛x
    Domain: (−∞, ∞)
    Range: (−∞, ∞)
  check: 'f(3) = 27 and f^{−1}(27) = ∛27 = 3. With a negative: f(−2) = −8 and f^{−1}(−8) = ∛(−8) = −2. Both inputs come back.'
  visual:
    kind: compose
    params:
      x: −2
      inner: 'cube it: x³'
      mid: −8
      outer: 'cube root: ∛x'
      out: −2
    caption: Cubing and then taking the cube root returns the starting number, negative sign included.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-1-the-plain-cube
- title: 'rung 2: a number added outside the cube'
  q: Find the inverse function of f(x) = x³ + 4.
  steps:
  - do: 'Write y = x³ + 4, then swap x and y: x = y³ + 4.'
    because: Swapping the letters turns the equation for f into the equation for its inverse.
  - do: 'Subtract 4 from both sides: x − 4 = y³.'
    because: Adding 4 was the last thing f did, so it is the first thing to undo. This leaves the cube alone.
  - do: 'Take the cube root of both sides: y = ∛(x − 4).'
    because: The cube is alone, so the cube root removes it. One value, no ±.
  - do: 'Rename y: f^{−1}(x) = ∛(x − 4).'
    because: This is the finished rule of the inverse.
  a: |-
    f^{−1}(x) = ∛(x − 4)
    Domain: (−∞, ∞)
    Range: (−∞, ∞)
  check: f(2) = 8 + 4 = 12, and f^{−1}(12) = ∛(12 − 4) = ∛8 = 2. Also f(−1) = −1 + 4 = 3, and f^{−1}(3) = ∛(3 − 4) = ∛(−1) = −1.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-2-a-number-added-outside-the-cube
- title: 'rung 3: a shift inside the cube'
  q: Find the inverse function of f(x) = (x − 2)³.
  steps:
  - do: 'Write y = (x − 2)³, then swap x and y: x = (y − 2)³.'
    because: The swap describes the inverse.
  - do: 'Take the cube root of both sides right away: ∛x = y − 2.'
    because: Nothing sits outside the cube, so the cube itself is the last thing done and the first thing undone.
  - do: 'Add 2 to both sides: y = ∛x + 2.'
    because: Subtracting 2 happened inside the cube, before cubing, so it is undone after the cube root. The + 2 lands outside the root.
  - do: 'Rename y: f^{−1}(x) = ∛x + 2.'
    because: Here ∛x + 2 means the cube root of x, and then 2 added to the result.
  a: |-
    f^{−1}(x) = ∛x + 2, with the 2 outside the root
    Domain: (−∞, ∞)
    Range: (−∞, ∞)
  check: f(5) = (5 − 2)³ = 3³ = 27, and f^{−1}(27) = ∛27 + 2 = 3 + 2 = 5. Also f(0) = (−2)³ = −8, and f^{−1}(−8) = ∛(−8) + 2 = −2 + 2 = 0.
  visual:
    kind: compose
    params:
      x: "5"
      inner: subtract 2, then cube
      mid: "27"
      outer: cube root, then add 2
      out: "5"
    caption: The inverse adds 2 after the cube root, because f subtracted 2 before the cube.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-3-a-shift-inside-the-cube
- title: 'rung 4: a negative number in front'
  q: Find the inverse function of f(x) = 1 − 2x³.
  steps:
  - do: 'Write y = 1 − 2x³, then swap x and y: x = 1 − 2y³.'
    because: The swap describes the inverse.
  - do: 'Subtract 1 from both sides: x − 1 = −2y³.'
    because: The 1 is not attached to the cube, so it moves first. The minus sign stays with the 2.
  - do: 'Divide both sides by −2: [[x − 1|−2]] = y³.'
    because: The cube is multiplied by −2, so dividing by −2 leaves the cube alone.
  - do: 'Tidy the sign: [[x − 1|−2]] = [[1 − x|2]], so [[1 − x|2]] = y³.'
    because: 'Multiplying the top and the bottom of a fraction by −1 does not change its value: the top x − 1 becomes 1 − x and the bottom −2 becomes 2.'
  - do: 'Take the cube root of both sides and rename: f^{−1}(x) = ∛([[1 − x|2]]).'
    because: The cube is alone, and the cube root has one value.
  a: |-
    f^{−1}(x) = ∛([[1 − x|2]])
    Domain: (−∞, ∞)
    Range: (−∞, ∞)
  check: f(2) = 1 − 2 · 8 = 1 − 16 = −15, and f^{−1}(−15) = ∛([[1 − (−15)|2]]) = ∛([[16|2]]) = ∛8 = 2. Also f(−1) = 1 − 2 · (−1) = 3, and f^{−1}(3) = ∛([[1 − 3|2]]) = ∛(−1) = −1.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-4-a-negative-number-in-front
- title: 'rung 5: a stretch, an inside shift and an outside shift together'
  q: Find the inverse function of f(x) = 2(x + 1)³ − 3.
  steps:
  - do: 'Write y = 2(x + 1)³ − 3, then swap x and y: x = 2(y + 1)³ − 3.'
    because: The swap describes the inverse.
  - do: 'Add 3 to both sides: x + 3 = 2(y + 1)³.'
    because: f adds 1, cubes, doubles, then subtracts 3. Subtracting 3 was last, so it is undone first.
  - do: 'Divide both sides by 2: [[x + 3|2]] = (y + 1)³.'
    because: Doubling is the next step to undo. Now the cube is alone.
  - do: 'Take the cube root of both sides: ∛([[x + 3|2]]) = y + 1.'
    because: The cube root removes the cube and gives one value.
  - do: 'Subtract 1 from both sides and rename: f^{−1}(x) = ∛([[x + 3|2]]) − 1.'
    because: Adding 1 was the first thing f did, so it is the last thing undone. The − 1 sits outside the root.
  a: |-
    f^{−1}(x) = ∛([[x + 3|2]]) − 1
    Domain: (−∞, ∞)
    Range: (−∞, ∞)
  check: f(1) = 2 · 2³ − 3 = 16 − 3 = 13, and f^{−1}(13) = ∛([[13 + 3|2]]) − 1 = ∛8 − 1 = 2 − 1 = 1. Also f(−2) = 2 · (−1)³ − 3 = −2 − 3 = −5, and f^{−1}(−5) = ∛([[−5 + 3|2]]) − 1 = ∛(−1) − 1 = −1 − 1 = −2.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-5-a-stretch-an-inside-shift-and-an-outside-shift-together
- title: 'rung 6: the cube divided by a number'
  q: Find the inverse function of f(x) = [[(x − 3)³|4]] + 2.
  steps:
  - do: 'Write y = [[(x − 3)³|4]] + 2, then swap x and y: x = [[(y − 3)³|4]] + 2.'
    because: The swap describes the inverse.
  - do: 'Subtract 2 from both sides: x − 2 = [[(y − 3)³|4]].'
    because: Adding 2 was the last thing f did, so it goes first.
  - do: 'Multiply both sides by 4: 4(x − 2) = (y − 3)³, which is 4x − 8 = (y − 3)³.'
    because: The cube is divided by 4, and multiplying by 4 undoes that. The 4 multiplies the whole left side, so both x and −2 are multiplied.
  - do: 'Take the cube root of both sides: ∛(4x − 8) = y − 3.'
    because: The cube is alone, and the cube root has one value.
  - do: 'Add 3 to both sides and rename: f^{−1}(x) = ∛(4x − 8) + 3.'
    because: Subtracting 3 was the first thing f did, so it is undone last. The + 3 sits outside the root.
  a: |-
    f^{−1}(x) = ∛(4x − 8) + 3
    Domain: (−∞, ∞)
    Range: (−∞, ∞)
  check: f(5) = [[2³|4]] + 2 = [[8|4]] + 2 = 2 + 2 = 4, and f^{−1}(4) = ∛(16 − 8) + 3 = ∛8 + 3 = 2 + 3 = 5. Also f(1) = [[(−2)³|4]] + 2 = [[−8|4]] + 2 = −2 + 2 = 0, and f^{−1}(0) = ∛(0 − 8) + 3 = −2 + 3 = 1.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-6-the-cube-divided-by-a-number
- title: 'rung 7: a cubic that this method cannot invert'
  q: Does f(x) = x³ − x have an inverse function on all real numbers?
  steps:
  - do: 'Say what the question asks: decide whether every output of f comes from one input only.'
    because: Only a one-to-one function has an inverse function.
  - do: 'Notice the shape: x appears in two places, in x³ and in −x.'
    because: The no-cut promise covers a cubic with x inside one cube. This one is not of that shape, so it must be tested.
  - do: Compute three outputs. f(−1) = (−1)³ − (−1) = −1 + 1 = 0. f(0) = 0 − 0 = 0. f(1) = 1 − 1 = 0.
    because: 'Small inputs are quick to test, and the table shows the result: the output 0 sits under three different inputs.'
  - do: 'Conclude: the horizontal line at height 0 meets the graph three times, so f is not a one-to-one function.'
    because: An inverse would have to send 0 back to −1, 0 and 1 at once, and a function gives one output per input.
  a: No. The inputs −1, 0 and 1 all give the output 0, so f has no inverse function on all real numbers.
  check: 'A second way, by factoring: x³ − x = x(x − 1)(x + 1). Multiplying back gives x(x² − 1) = x³ − x, so the factoring is right. A product is 0 when any one bracket is 0, which happens at x = 0, x = 1 and x = −1: the same three inputs.'
  visual:
    kind: fntable
    params:
      in: x
      out: x³ − x
      x:
      - -2
      - -1
      - 0
      - 1
      - 2
      "y":
      - -6
      - 0
      - 0
      - 0
      - 6
      solve: 0
    caption: The output 0 appears under three inputs, so this cubic fails the horizontal line test.
  id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/ladder/rung-7-a-cubic-that-this-method-cannot-invert
```

## Flash cards

```quarry-flash
- id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/flash/why-does-a-cubic-such-as
  q: Why does a cubic such as x³ + 4 need no cut in its domain before you find its inverse?
  a: 'Cubing keeps order: the larger of two numbers always has the larger cube, so two different inputs never share an output. It is a careful coat check: 3 gets ticket 27 and −3 gets ticket −27, so every ticket points back to one person.'
- id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/flash/when-you-undo-a-cube-with
  q: When you undo a cube with a cube root, do you write ± in front of the root?
  a: No. A cube root has one value. ∛8 is 2 only, because (−2)³ = −8 and not 8. Only an even power, such as a square, loses the sign.
- id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/flash/find-the-inverse-of-f-x
  q: Find the inverse of f(x) = 2(x − 1)³ + 5.
  a: |-
    Swap x and y: x = 2(y − 1)³ + 5.
    Subtract 5, then divide by 2: [[x − 5|2]] = (y − 1)³.
    Take the cube root, then add 1: f^{−1}(x) = ∛([[x − 5|2]]) + 1.
    Check: f(3) = 2 · 8 + 5 = 21, and f^{−1}(21) = ∛8 + 1 = 3.
- id: college-algebra/inverses-and-radical-functions/inverses-of-other-polynomials/flash/what-are-the-domain-and-the
  q: What are the domain and the range of the inverse of f(x) = a(x − h)³ + k, with a ≠ 0?
  a: |-
    Domain: all real numbers, (−∞, ∞).
    Range: all real numbers, (−∞, ∞).
    Nothing was cut from the cubic, so nothing is missing from its inverse.
```
