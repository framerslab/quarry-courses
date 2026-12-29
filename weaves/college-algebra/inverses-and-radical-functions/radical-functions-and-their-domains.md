---
id: "00873ab8-ae27-5eb3-af1a-c2623438ef0e"
slug: radical-functions-and-their-domains
title: Radical functions and their domains
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Radical functions and their domains

## In plain words

A radical function is a rule with x under a root sign, such as √{2x + 6} or ∛x. Picture the root sign as a gate with a guard. The square root guard turns away every negative number, because no real number times itself gives a negative. So the expression under the root, called the inside, must come out 0 or more. The domain is the set of x values that get past the guard. A square root function always has this guard. A cube root function has an open gate: it takes negatives, zero and positives alike, so its domain is every real number.

## Picture

```quarry-visual
kind: graph
params:
  fn: sqrt
  a: 1
  b: 2
  h: -3
  k: 0
  xr:
  - -6
  - 8
  yr:
  - -2
  - 5
  marks:
  - domain
  - range
  points:
  - - -3
    - 0
    - (−3, 0)
  - - -1
    - 2
    - (−1, 2)
  - - 5
    - 4
    - (5, 4)
caption: The graph of y = √{2x + 6} starts at (−3, 0) and runs right, so its shadow on the x-axis, the domain, is [−3, ∞).
```

![The graph of y = √(2(x + 3)) for x from −6 to 8, with the domain and the range marked.](./assets/diagrams/radical-functions-and-their-domains-picture-1.svg)

![The graph of y = √(2(x + 3)) for x from −6 to 8, with the domain and the range marked.](./assets/diagrams/radical-functions-and-their-domains-picture-2.svg)

## Why it works

Squaring never gives a negative: 3² = 9, (−3)² = 9 and 0² = 0. So no real number squares to −9, and √{−9} is not a real number. That is the whole reason the inside of a square root must be 0 or more. Cubing is different because it keeps the sign: 2³ = 8 and (−2)³ = −8. So ∛(−8) = −2 is a real answer. Every real number, negative or not, is the cube of exactly one real number, which is why a cube root never turns an input away.

## The rule

Square root (and every even root): f(x) = √{ax + b} gives a real number only when ax + b ≥ 0. Solve that inequality. Its solution is the domain.
Cube root (and every odd root): g(x) = ∛(ax + b) gives a real number for every x. Its domain is (−∞, ∞).

## How to do it

1. Find the root sign and name it: square root (even) or cube root (odd). These steps are for an inside of the form ax + b with a ≠ 0.
2. If it is a cube root, stop: a cube root accepts every real number, so the domain is every real number, (−∞, ∞).
3. If it is a square root, copy everything under the root sign and write: inside ≥ 0.
4. Solve the inequality for x the way you solve an equation: undo the adding or subtracting first, then undo the multiplying. If you multiply or divide both sides by a negative number, flip the sign.
5. Write the domain as an inequality and as an interval. When the root is not the bottom of a fraction, the endpoint gets a square bracket, because an inside of 0 is allowed: √{0} = 0.
6. Check with three numbers: the endpoint (the inside should be 0), one number in the domain (the inside should be positive), and one number outside it (the inside should be negative).

## Table

```quarry-table
head:
- Function
- Kind of root
- Condition on the inside
- Domain
- Interval
rows:
- - √x
  - square (even)
  - x ≥ 0
  - x ≥ 0
  - '[0, ∞)'
- - √{x − 4}
  - square (even)
  - x − 4 ≥ 0
  - x ≥ 4
  - '[4, ∞)'
- - √{2x + 6}
  - square (even)
  - "2x + 6 ≥ 0"
  - x ≥ −3
  - '[−3, ∞)'
- - √{10 − 2x}
  - square (even)
  - "10 − 2x ≥ 0"
  - x ≤ 5
  - (−∞, 5]
- - ∛x
  - cube (odd)
  - none
  - every real number
  - (−∞, ∞)
- - ∛(4x − 7)
  - cube (odd)
  - none
  - every real number
  - (−∞, ∞)
```

## Worked example

```quarry-example
title: The domain of a square root function
q: Find the domain of f(x) = √{2x + 6}.
steps:
- do: 'Say what the question asks. Find the domain means: find every x you can put into f and get a real number out.'
  because: The domain is the set of inputs the function accepts.
- do: Name the root. It is a square root, and the inside is 2x + 6.
  because: A square root is an even root, so its inside may not be negative. A cube root would have no condition at all.
- do: 'Write the condition: 2x + 6 ≥ 0.'
  because: This sentence says the inside is 0 or more, which is exactly what the square root needs.
- do: 'Subtract 6 from both sides: 2x ≥ −6.'
  because: Subtracting the same number from both sides keeps an inequality true, and it leaves the x term alone on the left.
- do: 'Divide both sides by 2: x ≥ −3.'
  because: "2 is positive, so the sign does not flip. This step finds the edge of the domain: −3 is the one input that makes the inside exactly 0, and every x to its right makes the inside positive."
- do: 'Plug the edge back in: 2 · (−3) + 6 = −6 + 6 = 0, and √{0} = 0.'
  because: The edge gives a real output, so −3 belongs to the domain and gets a square bracket.
- do: 'Write the domain as an interval: [−3, ∞).'
  because: The square bracket at −3 says −3 is included. Infinity always gets a round bracket because it is never reached.
a: |-
  Domain: x ≥ −3
  Interval notation: [−3, ∞)
check: 'Test a number on each side of −3. In the domain, x = 5: 2 · 5 + 6 = 16 and √{16} = 4, a real number. Outside it, x = −4: 2 · (−4) + 6 = −2, and √{−2} is not a real number. The graph agrees: the curve starts at (−3, 0) and nothing is drawn to its left.'
visual:
  kind: number_line
  params:
    lo: -3
    hi: null
    lo_closed: true
    notation: true
    marks:
    - - -4
      - fails
    - - 5
      - works
  caption: The test input 5 sits in the shaded domain of √{2x + 6} and the test input −4 sits outside it, left of the filled dot at −3.
id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/example
```

## The trap

Writing x ≥ 0 out of habit. The condition belongs to the whole inside, not to x alone. For f(x) = √{2x + 6}, the answer x ≥ 0 throws away every input from −3 up to, but not including, 0, and those inputs work: x = −1 gives √{4} = 2. To avoid it, copy everything under the root sign first, write ≥ 0 after it, and only then solve.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Look at the graph of y = x². It sits on or above the x-axis everywhere. Asking for √{−9} is asking where that curve reaches the height −9. It never does. Asking for √{9} is asking where it reaches the height 9. It does, at x = −3 and at x = 3, and the root symbol takes the one that is 0 or more, so √{9} = 3. A square root can only be asked about heights the curve reaches: 0 and up.'
  visual:
    kind: squares
    params: {}
    caption: The curve y = x² never goes below the x-axis, so no real number has a negative square.
- label: As a story
  text: 'You are laying a square patio. If the area is 25 square feet, each side is √{25} = 5 feet. If the area is 0, the side is 0: no patio, but still an answer. An area of −9 square feet makes no sense, so there is no side length to report. In f(x) = √{2x + 6}, the inside 2x + 6 plays the part of the area. You may only choose x values that make that area 0 or more.'
- label: With small numbers
  text: 'Read the table for the inside, 2x + 6. Under x = −5 and x = −4 the inside is negative, so the square root has nothing to give. Under x = −3 the inside is exactly 0, and √{0} = 0. From that column on, the inside is 0 or more and the root works: under x = −1 the inside is 4 and √{4} = 2, and under x = 5 the inside is 16 and √{16} = 4. The domain starts at the column where the inside reaches 0.'
  visual:
    kind: fntable
    params:
      in: x
      out: "2x + 6"
      x:
      - -5
      - -4
      - -3
      - -2
      - -1
      - 5
      "y":
      - -4
      - -2
      - 0
      - 2
      - 4
      - 16
      eval:
      - -3
    caption: The inside 2x + 6 turns from negative to 0 in the column under x = −3, and that column is where the domain begins.
- label: Why the cube root is different
  text: 'The square root answers one question: what number, 0 or more, squares to this? Squares are never negative, so the question has no answer for a negative inside. The cube root answers: what number cubes to this? Cubes come in every size and sign: 2³ = 8, 0³ = 0, (−2)³ = −8. So that question always has an answer. Earlier in this unit the square root appeared when you undid a quadratic on a cut domain, and the cube root appeared when you undid a cubic with no cut. The same difference shows up here: one domain has an edge, the other has none.'
- label: By moving it yourself
  text: 'The figure starts on y = √{x − 4}. The curve begins at x = 4, where the inside is 0, and nothing is drawn to the left of 4. Slide h to another whole number and the starting point moves there. The domain always begins at the starting point: for y = √{x − h} it is x ≥ h.'
  visual:
    kind: explorer
    name: transformations
    params:
      fn: sqrt
      a: 1
      b: 1
      h: 4
      k: 0
    caption: Slide h and watch the starting point of the square root curve, which is the left edge of its domain, move with it.
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of x equals the square root of 2x plus 6, and its domain is x at least negative 3. For a cube root say: the domain is all real numbers.'
sentence: A radical function is a function with the variable under a root sign. A square root function needs its inside to be greater than or equal to 0. A cube root function accepts every real number.
math:
- f(x) = √{ax + b} needs ax + b ≥ 0
- f(x) = √{2x + 6} has domain x ≥ −3
- '[−3, ∞)'
- '{x | x ≥ −3}'
- g(x) = ∛(ax + b) has domain (−∞, ∞)
- 'Graph words: the square root curve starts at x = −3 and runs to the right; the cube root curve runs left and right forever'
analogy: A square root is a gate with a guard who turns away anything below 0. A cube root is the same gate with no guard.
visual:
  kind: number_line
  params:
    lo: -3
    hi: null
    lo_closed: true
    notation: true
  caption: The filled dot at −3 says −3 is allowed, and the shading to the right is every other allowed input of √{2x + 6}.
```

## Strategy

```quarry-strategy
title: Finding the domain of a radical function
steps:
- 'Name the root: square root (even) or cube root (odd). The inside is ax + b with a ≠ 0.'
- 'Cube root: write (−∞, ∞) and stop.'
- 'Square root: copy the whole inside and write inside ≥ 0.'
- Solve for x. Undo adding or subtracting first, then undo the multiplying. Flip the sign if you divide or multiply by a negative number.
- 'Write the domain two ways: as an inequality and as an interval with a square bracket at the endpoint (a round one when the root is the whole bottom of a fraction).'
- 'Test three numbers: the endpoint, one number in the domain, and one number outside it.'
flow:
- ask: Is x under a root sign?
  "yes": Go on to the next question.
  "no": The root does not restrict x. A root of a plain number, such as √{5}, is a fixed number.
- ask: Is it a cube root, or any other odd root?
  "yes": Stop. An odd root accepts every real number, so when nothing else limits x, as in ∛(ax + b), the domain is (−∞, ∞).
  "no": It is a square root or another even root. Go on.
- ask: Is the root the whole bottom of a fraction?
  "yes": Write inside > 0, because an inside of 0 would mean dividing by zero.
  "no": Write inside ≥ 0.
- ask: While solving, did you multiply or divide both sides by a negative number?
  "yes": Flip the inequality sign at that step.
  "no": Keep the sign as it is.
```

## Going further

```quarry-parts
- title: The square root function
  plain: 'A square root function has x under a square root sign. The plainest one is f(x) = √x. It asks: what number, 0 or more, squares to x? It can answer for 0 (the answer is 0) and for any positive number, but not for a negative one. So its graph has a starting point and runs off in one direction only. For √{ax + b} with a ≠ 0, the starting point is the x that makes the inside equal 0.'
  facts:
  - 'Formula: f(x) = √x, and more generally f(x) = √{ax + b}'
  - 'Domain of √x: x ≥ 0, written [0, ∞)'
  - 'Range of √x: outputs of 0 or more, written [0, ∞)'
  - 'Domain of √{ax + b}: solve ax + b ≥ 0'
  - 'Graph: starts at one point and curves away to one side, rising more slowly as it goes'
  - 'Points on y = √x: (0, 0), (1, 1), (4, 2), (9, 3)'
  visual:
    kind: graph
    params:
      fn: sqrt
      xr:
      - -3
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
      - - 1
        - 1
        - (1, 1)
      - - 4
        - 2
        - (4, 2)
      - - 9
        - 3
        - (9, 3)
    caption: The graph of y = √x starts at (0, 0) and exists only for x ≥ 0; nothing is drawn to the left of 0.
  example:
    title: Domain first, then one output
    q: For f(x) = √{x + 9}, find the domain. Then find f(7).
    steps:
    - do: 'Say what the question asks. First: find every x that f accepts. Second: the input is 7, find the output.'
      because: The domain is the set of allowed inputs, and f(7) means put 7 where x is.
    - do: 'Name the root: a square root with inside x + 9. Write x + 9 ≥ 0.'
      because: The inside of a square root must be 0 or more.
    - do: 'Subtract 9 from both sides: x ≥ −9.'
      because: 'Subtracting the same number from both sides keeps an inequality true. This finds the edge: −9 is the one input that makes the inside exactly 0.'
    - do: 'Plug the edge back in: −9 + 9 = 0, and √{0} = 0.'
      because: 'The edge gives a real output, so it is included: [−9, ∞).'
    - do: 'Check that 7 is allowed: 7 ≥ −9 is true.'
      because: You may only evaluate a function at inputs in its domain.
    - do: 'Find f(7): √{7 + 9} = √{16} = 4.'
      because: "7 + 9 = 16, and 4 is the number, 0 or more, whose square is 16."
    a: |-
      Domain: x ≥ −9, or [−9, ∞)
      f(7) = 4
    check: 'Square the output: 4² = 16, and 16 is the inside 7 + 9. For the domain, test a number outside it: x = −10 gives −10 + 9 = −1, and √{−1} is not a real number, so −10 is correctly left out.'
    visual:
      kind: number_line
      params:
        lo: -9
        hi: null
        lo_closed: true
        notation: true
        marks:
        - - -10
          - fails
        - - 7
          - works
      caption: The domain of √{x + 9} begins at the filled dot at −9; the input 7 lies in the shaded part and −10 does not.
    id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/parts/the-square-root-function/example
  tips:
  - 'For √{ax + b} with a ≠ 0, the starting point of the graph and the endpoint of the domain are the same x: the one that makes the inside 0.'
  - The outputs of a square root are never negative. √{16} is 4, not −4 and not both.
- title: The cube root function
  plain: 'A cube root function has x under a cube root sign. The plainest one is g(x) = ∛x. It asks: what number, cubed, gives x? That question always has exactly one answer. For 8 the answer is 2. For −8 the answer is −2, because (−2) · (−2) · (−2) = −8. For 0 the answer is 0. Since no input is ever turned away, the graph has no starting point. It is one unbroken curve that runs left and right forever.'
  facts:
  - 'Formula: g(x) = ∛x, and more generally g(x) = ∛(ax + b) with a ≠ 0'
  - 'Domain: every real number, written (−∞, ∞)'
  - 'Range: every real number, written (−∞, ∞)'
  - 'Graph of ∛x: one unbroken S-shaped curve through (0, 0)'
  - 'Points on y = ∛x: (−8, −2), (−1, −1), (0, 0), (1, 1), (8, 2)'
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
      marks:
      - domain
      points:
      - - -8
        - -2
        - (−8, −2)
      - - -1
        - -1
        - (−1, −1)
      - - 0
        - 0
        - (0, 0)
      - - 1
        - 1
        - (1, 1)
      - - 8
        - 2
        - (8, 2)
    caption: The graph of y = ∛x continues on both sides of 0, so every x, negative ones included, has an output.
  example:
    title: A cube root takes a negative inside
    q: For g(x) = ∛(x − 2), find the domain. Then find g(10) and g(−6).
    steps:
    - do: 'Say what the question asks. First: find every x that g accepts. Then: the input is 10, find the output, and the input is −6, find the output.'
      because: The domain is the set of allowed inputs, and g(10) means put 10 where x is.
    - do: 'Name the root: it is a cube root.'
      because: A cube root is an odd root, and an odd root accepts negative, zero and positive insides.
    - do: 'Write the domain: every real number, (−∞, ∞). No inequality is needed.'
      because: Whatever x you choose, x − 2 is some real number, and every real number has a cube root.
    - do: 'Find g(10): ∛(10 − 2) = ∛8 = 2.'
      because: "2 · 2 · 2 = 8."
    - do: 'Find g(−6): ∛(−6 − 2) = ∛(−8) = −2.'
      because: (−2) · (−2) · (−2) = −8. The first two negatives multiply to 4, and 4 · (−2) = −8.
    a: |-
      Domain: every real number, or (−∞, ∞)
      g(10) = 2
      g(−6) = −2
    check: Cube each output and compare with the inside. 2³ = 8, and 10 − 2 = 8. (−2)³ = −8, and −6 − 2 = −8. Both match, and the second one shows a negative inside causing no trouble.
    visual:
      kind: graph
      params:
        fn: cbrt
        h: 2
        xr:
        - -8
        - 12
        yr:
        - -3
        - 3
        marks:
        - domain
        points:
        - - -6
          - -2
          - (−6, −2)
        - - 2
          - 0
          - (2, 0)
        - - 10
          - 2
          - (10, 2)
      caption: The graph of y = ∛(x − 2) passes through (−6, −2), (2, 0) and (10, 2) with no starting point and no gap.
    id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/parts/the-cube-root-function/example
  tips:
  - A cube root of a negative number is negative. A cube root of a positive number is positive. The sign passes straight through.
  - If you catch yourself writing inside ≥ 0 for a cube root, stop and test a negative inside such as ∛(−8) = −2.
```

## Common mistakes

```quarry-counter
- wrong: For f(x) = √{x − 5}, the domain is x ≥ 0.
  why: The condition is on the inside, not on x. The input 2 is 0 or more, yet 2 − 5 = −3 and √{−3} is not a real number.
  right: 'Write x − 5 ≥ 0, so x ≥ 5. The domain is [5, ∞). Test x = 9: √{4} = 2.'
- wrong: 'For f(x) = √{12 − 3x}: 12 − 3x ≥ 0, so −3x ≥ −12, so x ≥ 4.'
  why: 'The last step divided by −3 without flipping the sign. Test x = 6, which the wrong answer allows: 12 − 18 = −6, and √{−6} is not a real number.'
  right: 'Dividing by −3 flips the sign: x ≤ 4. The domain is (−∞, 4]. Test x = 1: 12 − 3 = 9 and √{9} = 3.'
- wrong: For g(x) = ∛(x − 2), the inside must be 0 or more, so the domain is x ≥ 2.
  why: The rule inside ≥ 0 belongs to square roots and other even roots. It does not apply to a cube root. The input −6 gives ∛(−8) = −2, a real number.
  right: A cube root takes every real number. The domain is (−∞, ∞).
- wrong: For k(x) = [[1|√{x − 5}]], the domain is x ≥ 5, the same as for √{x − 5}.
  why: This is a case where the usual ≥ does not apply. At x = 5 the root is √{0} = 0, and then the fraction asks for 1 ÷ 0, which has no answer.
  right: 'When the root is the whole bottom of a fraction, write inside > 0. Here x − 5 > 0, so x > 5 and the domain is (5, ∞). Test x = 9: [[1|√{4}]] = [[1|2]].'
```

## Tips

- Memory cue: even roots are picky, odd roots are open. A square root is an even root. A cube root is an odd root.
- Copy the whole inside before you write ≥ 0. The condition is never about x alone unless the inside is x alone.
- For a square root (or any even root) of ax + b with a ≠ 0, the endpoint of the domain is the x that makes the inside 0, and it is where the graph starts.
- For a square root, if the x term in the inside is negative, as in 10 − 2x, expect the domain to run left: x ≤ a number.
- Check every square-root answer with three numbers: the endpoint, one number in the domain, and one outside it. A cube root has no endpoint and no number outside its domain: every x works. It takes less time than redoing the algebra.
- On paper, stretch the root bar over the whole inside. √{7 − x} and √{7} − x are different: the second is the root of 7, then minus x.
- You have met both roots already in this unit: the square root as the inverse function of a quadratic on a restricted domain, and the cube root as the inverse function of a cubic.

## Reminders

```quarry-remind
- skill: What a domain is
  text: The domain is the set of inputs a function accepts. For √x the input 9 is in the domain (√{9} = 3) and the input −9 is not.
- skill: Solving a linear inequality
  text: 'Solve it like an equation, one undo at a time: 2x + 6 ≥ 0 becomes 2x ≥ −6, then x ≥ −3.'
- skill: Flipping an inequality
  text: 'Multiplying or dividing both sides by a negative flips the sign: −2x ≥ −10 becomes x ≤ 5.'
- skill: Interval notation
  text: A square bracket includes the endpoint and a round bracket leaves it out. x ≥ −3 is [−3, ∞) and x ≤ 5 is (−∞, 5]. Infinity always gets a round bracket.
- skill: Signs of squares and cubes
  text: 'Two negatives multiply to a positive: (−3)² = 9. Three negatives multiply to a negative: (−2)³ = −8.'
- skill: Dividing signed numbers
  text: 'A negative divided by a negative is positive: −10 ÷ (−2) = 5. A negative divided by a positive is negative: −6 ÷ 2 = −3.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: x minus a number'
  q: Find the domain of f(x) = √{x − 4}.
  steps:
  - do: 'Say what the question asks: find every x that can go into f and give a real number out.'
    because: The domain is the set of allowed inputs.
  - do: 'Name the root: it is a square root with inside x − 4.'
    because: A square root is an even root, so its inside may not be negative.
  - do: 'Write the condition: x − 4 ≥ 0.'
    because: The inside must be 0 or more.
  - do: 'Add 4 to both sides: x ≥ 4.'
    because: 'Adding the same number to both sides keeps an inequality true. This finds the edge of the domain: 4 is the one input that makes the inside exactly 0.'
  - do: 'Plug the edge back in: 4 − 4 = 0, and √{0} = 0.'
    because: The edge works, so it gets a square bracket.
  a: |-
    Domain: x ≥ 4
    Interval notation: [4, ∞)
  check: 'Test x = 13: 13 − 4 = 9 and √{9} = 3, a real number. Test x = 3: 3 − 4 = −1, and √{−1} is not a real number. Inputs from 4 up work and inputs below 4 fail, which matches [4, ∞).'
  visual:
    kind: number_line
    params:
      lo: 4
      hi: null
      lo_closed: true
      notation: true
    caption: The domain of √{x − 4} starts at the filled dot at 4 and runs right forever.
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/ladder/rung-1-x-minus-a-number
- title: 'Rung 2: a number multiplying x'
  q: Find the domain of f(x) = √{3x + 12}.
  steps:
  - do: 'Say what the question asks: find every x that f accepts.'
    because: The domain is the set of allowed inputs.
  - do: 'Name the root: a square root with inside 3x + 12. Write 3x + 12 ≥ 0.'
    because: The inside of a square root must be 0 or more.
  - do: 'Subtract 12 from both sides: 3x ≥ −12.'
    because: Undo the adding first, so the x term stands alone.
  - do: 'Divide both sides by 3: x ≥ −4.'
    because: "3 is positive, so the sign stays as it is. This finds the edge: −4 is the one input that makes the inside exactly 0."
  - do: 'Plug the edge back in: 3 · (−4) + 12 = −12 + 12 = 0, and √{0} = 0.'
    because: The edge gives a real output, so it is included.
  a: |-
    Domain: x ≥ −4
    Interval notation: [−4, ∞)
  check: 'Test x = 8: 3 · 8 + 12 = 36 and √{36} = 6, a real number. Test x = −5: 3 · (−5) + 12 = −3, and √{−3} is not a real number. That matches [−4, ∞).'
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/ladder/rung-2-a-number-multiplying-x
- title: 'Rung 3: a negative number multiplying x'
  q: Find the domain of f(x) = √{10 − 2x}.
  steps:
  - do: 'Say what the question asks: find every x that f accepts.'
    because: The domain is the set of allowed inputs.
  - do: 'Name the root: a square root with inside 10 − 2x. Write 10 − 2x ≥ 0.'
    because: The inside of a square root must be 0 or more.
  - do: 'Subtract 10 from both sides: −2x ≥ −10.'
    because: Undo the adding first. The x term keeps its negative sign.
  - do: 'Divide both sides by −2 and flip the sign: x ≤ 5.'
    because: 'Dividing by a negative number reverses the order of numbers, so ≥ becomes ≤. And −10 ÷ (−2) = 5, since a negative divided by a negative is positive. This finds the edge: 5 is the one input that makes the inside exactly 0.'
  - do: 'Plug the edge back in: 10 − 2 · 5 = 0, and √{0} = 0.'
    because: The edge gives a real output, so it is included.
  - do: 'Write the interval: (−∞, 5].'
    because: x ≤ 5 means everything to the left of 5, with 5 included. The domain runs left this time.
  a: |-
    Domain: x ≤ 5
    Interval notation: (−∞, 5]
  check: 'Solve a second way that needs no flip: add 2x to both sides of 10 − 2x ≥ 0 to get 10 ≥ 2x, then divide by 2 to get 5 ≥ x, which is the same as x ≤ 5. Test x = 3: 10 − 6 = 4 and √{4} = 2. Test x = 6: 10 − 12 = −2, and √{−2} is not a real number.'
  visuals:
  - kind: number_line
    params:
      lo: null
      hi: 5
      hi_closed: true
      notation: true
    caption: The domain of √{10 − 2x} ends at the filled dot at 5 and runs left forever.
  - kind: mirror
    params:
      a: 2
      b: 5
    caption: "2 is less than 5, but −2 is greater than −5: a negative multiplier reverses the order, which is why the sign flips."
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/ladder/rung-3-a-negative-number-multiplying-x
- title: 'Rung 4: a cube root'
  q: Find the domain of g(x) = ∛(4x − 7).
  steps:
  - do: 'Say what the question asks: find every x that g accepts.'
    because: The domain is the set of allowed inputs.
  - do: 'Name the root: it is a cube root.'
    because: The kind of root decides whether there is any condition at all.
  - do: Write no inequality. The domain is every real number.
    because: A cube root accepts negative, zero and positive insides, and 4x − 7 is a real number for every x.
  - do: 'Show it on a negative inside. At x = −5: 4 · (−5) − 7 = −27, and ∛(−27) = −3.'
    because: (−3) · (−3) · (−3) = −27, so even this negative inside has a cube root.
  a: |-
    Domain: every real number
    Interval notation: (−∞, ∞)
  check: 'Try insides of all three kinds. Positive: x = 2 gives 4 · 2 − 7 = 1 and ∛1 = 1. Zero: x = [[7|4]] gives 7 − 7 = 0 and ∛0 = 0. Negative: x = 0 gives −7 and ∛(−7) ≈ −1.91 (rounded), a real number. No input fails.'
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/ladder/rung-4-a-cube-root
- title: 'Rung 5: an endpoint that is a fraction'
  q: Find the domain of f(x) = √{5 − 4x}.
  steps:
  - do: 'Say what the question asks: find every x that f accepts.'
    because: The domain is the set of allowed inputs.
  - do: 'Name the root: a square root with inside 5 − 4x. Write 5 − 4x ≥ 0.'
    because: The inside of a square root must be 0 or more.
  - do: 'Subtract 5 from both sides: −4x ≥ −5.'
    because: Undo the adding first.
  - do: 'Divide both sides by −4 and flip the sign: x ≤ [[5|4]].'
    because: Dividing by a negative flips ≥ to ≤. And −5 ÷ (−4) = [[5|4]], positive because a negative divided by a negative is positive. This finds the edge of the domain.
  - do: 'Plug the edge back in: 4 · [[5|4]] = 5, so 5 − 5 = 0, and √{0} = 0.'
    because: Four copies of five fourths make 5. The edge gives a real output, so it is included.
  - do: Write the interval. [[5|4]] is exactly 1.25, so the domain is (−∞, 1.25].
    because: An endpoint does not have to be a whole number. It is whatever x makes the inside 0.
  a: |-
    Domain: x ≤ [[5|4]] (exactly 1.25)
    Interval notation: (−∞, 1.25]
  check: 'Test x = 1, which is less than 1.25: 5 − 4 = 1 and √{1} = 1. Test x = −1: 5 + 4 = 9 and √{9} = 3. Test x = 2, which is more than 1.25: 5 − 8 = −3, and √{−3} is not a real number. That matches x ≤ [[5|4]].'
  visual:
    kind: number_line
    params:
      lo: null
      hi: 1.25
      hi_closed: true
      notation: true
    caption: The domain of √{5 − 4x} ends at the filled dot at 1.25, which is [[5|4]], and runs left.
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/ladder/rung-5-an-endpoint-that-is-a-fraction
- title: 'Rung 6: numbers outside the root'
  q: Find the domain of h(x) = 3√{2x − 9} + 1.
  steps:
  - do: 'Say what the question asks: find every x that h accepts.'
    because: The domain is the set of allowed inputs.
  - do: 'Find the root and mark its inside: only 2x − 9 is under the root sign. The 3 in front and the + 1 at the end are outside.'
    because: Only what sits under the root sign has to be 0 or more.
  - do: Ignore the 3 and the + 1 for the domain.
    because: Multiplying by 3 and adding 1 work on every real number, so they turn no input away.
  - do: 'Write the condition: 2x − 9 ≥ 0.'
    because: The inside of a square root must be 0 or more.
  - do: 'Add 9 to both sides: 2x ≥ 9. Then divide both sides by 2: x ≥ [[9|2]].'
    because: "2 is positive, so there is no flip. This finds the edge: [[9|2]], which is exactly 4.5, is the one input that makes the inside 0."
  - do: 'Plug the edge back in: 2 · 4.5 − 9 = 0, so h(4.5) = 3 · √{0} + 1 = 3 · 0 + 1 = 1.'
    because: The edge gives a real output, so it is included.
  a: |-
    Domain: x ≥ [[9|2]] (exactly 4.5)
    Interval notation: [4.5, ∞)
  check: 'Test x = 9: 2 · 9 − 9 = 9, √{9} = 3, and h(9) = 3 · 3 + 1 = 10, a real number. Test x = 4: 2 · 4 − 9 = −1, and √{−1} is not a real number, so 4 is correctly left out.'
  id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/ladder/rung-6-numbers-outside-the-root
```

## Flash cards

```quarry-flash
- id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/flash/why-does-the-square-root-guard
  q: Why does the square root guard turn away every negative inside?
  a: |-
    Squaring never gives a negative: 3² = 9, (−3)² = 9 and 0² = 0.
    So no real number squares to a negative, and the inside must be 0 or more.
- id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/flash/for-f-x-2x-6
  q: For f(x) = √{2x + 6}, what do you write first, and what domain does it give?
  a: |-
    Copy the whole inside and write 2x + 6 ≥ 0.
    Solve: 2x ≥ −6, so x ≥ −3.
    Domain: [−3, ∞).
    Not x ≥ 0: x = −1 gets past the guard, because √{4} = 2.
- id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/flash/what-is-the-domain-of-a
  q: What is the domain of a cube root function, and why is its gate open?
  a: |-
    Every real number, (−∞, ∞).
    Cubing keeps the sign: 2³ = 8 and (−2)³ = −8, so ∛(−8) = −2 is a real answer.
- id: college-algebra/inverses-and-radical-functions/radical-functions-and-their-domains/flash/in-the-domain-of-a-square
  q: In the domain of a square root function, why does the endpoint get a square bracket?
  a: |-
    Because an inside of exactly 0 is allowed: √{0} = 0.
    The guard turns away only negatives, so the endpoint is in the domain.
```
