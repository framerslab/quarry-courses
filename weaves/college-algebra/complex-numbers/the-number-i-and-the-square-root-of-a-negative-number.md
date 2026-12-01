---
id: e8dbaf93-ca02-59ea-8439-01c17f9d1abe
slug: the-number-i-and-the-square-root-of-a-negative-number
title: The number i and the square root of a negative number
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.1 Complex Numbers"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-1-complex-numbers
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: The imaginary number i is defined as the square root of −1, so i² = −1; the square root of a negative number is a multiple of i.
---

# The number i and the square root of a negative number

## In plain words

**The big picture**
Use i to simplify square roots of negative numbers. The key fact is i² = −1. This extends the square roots you know from real numbers. Next, you will combine real numbers and i in one number.

Every number you have met so far sits somewhere on the number line. Multiply any of them by itself and the answer is zero or positive: 3 × 3 = 9, and (−3) × (−3) = 9 as well. So no number on that line, multiplied by itself, gives −1. This kind of gap has shown up before. A thermometer that stopped at zero could not show a freezing night, so people added marks below zero. Here the fix is one new number, called i. Its full name is the imaginary unit. It is built for one job: i times i equals −1. Once i exists, the square root of any negative number has an answer. For example, √{−16} = 4i, because 4i times 4i gives −16.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - i² = −1
  - i = √{−1}
  - √{−a} = i√{a} when a > 0
  - √{−16} = 4i
  - √{−4} · √{−9} = 2i · 3i = −6, not 6
caption: 'Notice the last line: two square roots of negative numbers multiply to a negative number.'
```

## Why it works

The number i is a definition, not a discovery: people chose to add a number whose square is −1, the same way they once added negative numbers and fractions. It earns its place because every ordinary rule of adding and multiplying keeps working with it. That is why √{−16} = 4i: (4i)² = 4 · 4 · i · i = 16 · (−1) = −16. The number −4i also squares to −16. By convention the square root symbol picks 4i, with the positive 4 in front, the same way √{16} means 4 and not −4. Without that convention, one symbol would stand for two numbers.

## The rule

The imaginary unit i is the number with i² = −1, so i = √{−1}. [src:openstax] For any positive number a: √{−a} = i√{a}. Example: √{−16} = i√{16} = 4i. Warning: √{a} · √{b} = √{ab} is safe only when a and b are not both negative. When both are negative, write each root with i first, then multiply.

## How to do it

1. For √{−75}, use the negative-root rule √{−a} = i√{a}: √{−75} = i√{75}. Here a = 75 is positive, so this rule handles the negative sign before you simplify the real root.
2. Factor 75 = 25 · 3. Use the largest square factor, 25, because its square root is a whole number and 3 has no square factor greater than 1.
3. Use the product rule for nonnegative roots: √{75} = √{25} · √{3} = 5√{3}. Both factors under the roots are positive, so this split is valid.
4. Put the i back with the simplified root: i · 5√{3} = 5i√{3}. The order of multiplication can change. Write i before the root so it is clearly outside.
5. Check by squaring with i² = −1: (5i√{3})² = 25 · (−1) · 3 = −75. Also check the sign: the square root symbol chooses the positive imaginary coefficient, 5√{3}. Squaring alone would also accept the negative of this answer.

## Table

```quarry-table
head:
- Square root
- Written with i
- Check by squaring
rows:
- - √{−1}
  - i
  - i² = −1
- - √{−4}
  - "2i"
  - (2i)² = 4 · (−1) = −4
- - √{−9}
  - "3i"
  - (3i)² = 9 · (−1) = −9
- - √{−16}
  - "4i"
  - (4i)² = 16 · (−1) = −16
- - √{−2}
  - i√{2}
  - (i√{2})² = (−1) · 2 = −2
- - √{−50}
  - "5i√{2}"
  - (5i√{2})² = 25 · (−1) · 2 = −50
```

## Worked example

```quarry-example
title: Simplifying √{−75}
q: 'Simplify √{−75}. In plain words: find the number this root stands for, written with i and with the leftover root made as small as possible.'
steps:
- do: 'Look under the root: −75 is negative.'
  because: No real number squares to a negative, so the answer will contain i.
- do: 'Split off the negative: √{−75} = √{(−1) · 75} = √{−1} · √{75}.'
  because: −75 is the same as (−1) · 75, and a root may be split across a product when at most one of the two numbers is negative.
- do: Replace √{−1} with i. This gives i · √{75}.
  because: i is defined as the number whose square is −1, so i is √{−1}.
- do: 'Find the largest perfect square that divides 75. Trying 4, 9, 16, 25, 36, 49 and 64 in turn, only 25 divides 75 evenly: 75 ÷ 25 = 3.'
  because: Perfect squares are the only numbers that leave a root as whole numbers, and the largest one finishes the job in one move.
- do: 'Simplify the ordinary root: √{75} = √{25 · 3} = √{25} · √{3} = 5√{3}.'
  because: "25 and 3 are both positive, so the root splits safely, and √{25} = 5."
- do: 'Put the pieces together: i · 5√{3} = 5i√{3}.'
  because: Multiplying in a different order does not change the answer, and writing i in front of the root keeps it from looking as if i were under the root.
a: √{−75} = 5i√{3}
check: 'Square the answer: (5i√{3})² = 5² · i² · (√{3})² = 25 · (−1) · 3 = −75, the number under the original root. As a second look at the size, a calculator gives √{75} ≈ 8.660 and 5 · √{3} ≈ 5 · 1.732 = 8.660 (both rounded to three decimals).'
visual:
  kind: note
  params:
    lines:
    - √{−75} = √{−1} · √{75}
    - = i · √{25 · 3}
    - = i · 5√{3}
    - = 5i√{3}
  caption: 'Notice the order of the moves: the i comes out first, and only then is the ordinary root simplified.'
id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/example
```

## The trap

Multiplying under the roots before taking out i. √{−4} · √{−9} is not √{36} = 6. Each root of a negative hides one i, so the product is 2i · 3i = 6i² = −6. Whenever a negative sits under a square root, take the i out first, and only then multiply.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Look at the graph of y = x². Every point of the curve sits on or above the horizontal axis, because a number times itself is never negative. The height −1 is below the axis, so the curve never reaches it. That gap is the reason i was invented: no number on the number line can be squared to give −1, so a new number was added that can.'
  visual:
    kind: squares
    params: {}
    caption: Notice that the curve never dips below the horizontal axis, so no real number has a square of −1.
- label: As a story
  text: 'Sharing 1 loaf between 2 people had no answer among the whole numbers, so people added fractions. Taking 5 away from 3 had no answer either, so people added negative numbers to record debts and cold nights, and 3 − 5 became −2. The question of which number squares to −1 is the same kind of gap. The number i is the same kind of fix: one new number, added so that the question has an answer.'
  visual:
    kind: walk
    params:
      lo: -4
      hi: 4
      start: 3
      moves:
      - -5
    caption: Starting at 3 and moving 5 to the left lands on −2, a number that had to be added to the line before 3 − 5 had an answer.
- label: As a turn
  text: 'Stand on the number line at 3, facing right. Multiplying by −1 sends you to −3, which is a half turn around zero. Now ask which single move, done twice, makes a half turn. The answer is a quarter turn. Multiplying by i is that quarter turn: do it twice and you have multiplied by i · i = −1. A quarter turn from 3 points straight up, off the number line. That is why i cannot be found anywhere on the line.'
  visual:
    kind: angle
    params:
      deg: 90
      label: × i
      square: true
    caption: One quarter turn stands for multiplying by i, and two of them make the half turn that multiplies by −1.
- label: With small numbers
  text: 'In the table, the top row holds numbers and the bottom row holds their squares. Look along the bottom row: no entry is below zero. Now use the new number. (2i)² = 2 · 2 · i · i = 4 · (−1) = −4. (3i)² = 3 · 3 · i · i = 9 · (−1) = −9. (4i)² = 4 · 4 · i · i = 16 · (−1) = −16. So √{−4} = 2i, √{−9} = 3i and √{−16} = 4i.'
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
    caption: 'Look along the bottom row: every square is zero or positive, so −1 never appears.'
- label: As a rule of thumb
  text: 'Every square root of a negative number hides exactly one i. Take it out and what remains is an ordinary square root: √{−16} is i times √{16}, which is 4i. One root, one i. Two such roots multiplied together bring two i factors, and i · i = −1. That is why √{−4} · √{−9} comes out negative: 2i · 3i = 6i² = −6.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: i squared equals negative one. Say √{−16} = 4i as: the square root of negative sixteen is four i.'
sentence: The imaginary unit i is the number that gives −1 when it is multiplied by itself, and the square root of a negative number is i times the square root of the matching positive number.
math:
- i² = −1
- i = √{−1}
- √{−16} = 4i
- √{−a} = i√{a} when a > 0
analogy: A quarter turn done twice makes a half turn. Multiplying by i twice makes a multiplication by −1.
visual:
  kind: machine
  params:
    input: √{−16}
    rule: 'take out one i, then take the ordinary root: i · √{16}'
    output: "4i"
  caption: Notice that the negative sign leaves the root as a single i, and the ordinary root of 16 does the rest.
```

## Strategy

```quarry-strategy
title: Simplifying the square root of a negative number
steps:
- Look at the sign of the number under the root. If it is zero or positive, no i is needed.
- 'If it is negative, take out one i: √{−a} = i√{a}. From here on you work with the positive number a.'
- 'Simplify √{a} the ordinary way: take the root if a is a perfect square, or pull out the largest perfect square that divides a.'
- Write the answer in the order plain number, then i, then any leftover root, such as 6i√{2}.
- Check by squaring the answer. Replace i² with −1. You should land on the negative number you started with.
- If two square roots of negatives are multiplied, do steps 1 to 4 on each root before multiplying, then replace i² with −1.
flow:
- ask: Is the number under the square root negative?
  "yes": 'Take out one i: √{−a} = i√{a}. Go on with the positive number a.'
  "no": No i is needed. Simplify it as an ordinary root and stop.
- ask: Is the positive number that is left a perfect square (1, 4, 9, 16, 25, 36, ...)?
  "yes": Take its root. The answer is a plain number times i, such as 4i.
  "no": Go on.
- ask: Does a perfect square larger than 1 divide it evenly?
  "yes": 'Pull out the largest one: √{72} = √{36 · 2} = 6√{2}, so the answer is 6i√{2}.'
  "no": 'Leave the root as it is: √{−7} = i√{7}.'
- ask: Are two square roots of negative numbers being multiplied?
  "yes": Change each one to its i form first, multiply, then replace i² with −1.
  "no": Check by squaring your answer. You should get the negative number you started with.
```

## Going further

```quarry-parts
- title: Counting real and nonreal solutions from a graph
  plain: 'A quadratic equation with real coefficients (the number in front of x², the number in front of x and the number on its own are all real), such as x² − 4x + 6 = 0, has exactly two solutions once complex numbers count. The graph of y = x² − 4x + 6 shows how many of the two are real. A real solution is an x where the curve meets the x-axis, because on that axis the output is 0. Think of the x-axis as a floor. A parabola that passes through the floor in two places has two real solutions. One that only touches the floor with its tip has one real solution, which counts twice. One that never reaches the floor has no real solutions, so both of its solutions are nonreal: complex numbers with an i part. Nonreal solutions of a quadratic with real coefficients always come as a pair of conjugates, a + bi and a − bi.'
  facts:
  - A quadratic with real coefficients has exactly two solutions when complex numbers count, and a repeated solution counts twice.
  - A real solution is an x where the graph meets the x-axis, since the output there is 0.
  - 'Two crossings: 2 real solutions and 0 nonreal.'
  - 'One touch at the tip, with the vertex on the x-axis: 1 real solution that counts twice, and 0 nonreal.'
  - 'No crossing: 0 real solutions and 2 nonreal, a pair of conjugates a + bi and a − bi.'
  - 'A check with the formula: the number under the root of the quadratic formula, b² − 4ac, is positive for two crossings, 0 for a touch and negative for no crossing.'
  visual:
    kind: note
    params:
      lines:
      - 'Two crossings: 2 real, 0 nonreal'
      - 'A touch at the tip: 1 real (counted twice), 0 nonreal'
      - 'No crossing: 0 real, 2 nonreal (a conjugate pair)'
      - 'Real and nonreal together: always 2'
    caption: Count where the curve meets the x-axis; the rest of the two solutions are nonreal.
  example:
    id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/parts/counting-real-and-nonreal-solutions-from-a-graph/example
    title: A parabola that never reaches the x-axis
    q: 'The graph of y = x² − 4x + 6 is a parabola that opens up, with its lowest point at (2, 2). How many real solutions and how many nonreal solutions does x² − 4x + 6 = 0 have? Find them. In plain words: count where the curve meets the x-axis, then find the two solutions with the quadratic formula.'
    hints:
    - A solution of x² − 4x + 6 = 0 is an x whose output is 0, which is where the graph meets the x-axis.
    - The lowest point is 2 units above the x-axis and the curve opens up, so it never comes down to the axis.
    steps:
    - do: 'Say what a real solution looks like on the graph: an x where the curve meets the x-axis.'
      because: On the x-axis the output y is 0, and x² − 4x + 6 = 0 asks for the inputs whose output is 0.
    - do: 'Read the graph: the curve opens up, and its lowest point, (2, 2), is 2 units above the x-axis.'
      because: A parabola that opens up is lowest at its vertex, so every other point is higher.
    - do: 'Count the crossings: 0. So there are 0 real solutions.'
      because: Each place the curve meets the x-axis is one real solution, and this curve meets it nowhere.
    - do: 'A quadratic has two solutions in all, so both are nonreal: 2 nonreal solutions.'
      because: Counting complex numbers, a quadratic always has exactly two solutions.
    - do: 'Find them with the quadratic formula, with a = 1, b = −4 and c = 6: x = [[4 ± √{(−4)² − 4 · 1 · 6}|2]] = [[4 ± √{−8}|2]].'
      because: The formula is x = [[−b ± √{b² − 4ac}|2a]]. Here −b = 4, 2a = 2 and b² − 4ac = 16 − 24 = −8.
    - do: 'Write the root with i: √{−8} = i√{8} = 2i√{2}. So x = [[4 ± 2i√{2}|2]].'
      because: "8 = 4 · 2 and √{4} = 2, so √{8} = 2√{2}."
    - do: 'Divide each part by 2: x = 2 + i√{2} or x = 2 − i√{2}.'
      because: 'Dividing a sum by 2 divides each of its parts by 2: [[4|2]] = 2 and [[2i√{2}|2]] = i√{2}.'
    a: "0 real solutions\n2 nonreal solutions: x = 2 + i√{2} and x = 2 − i√{2}"
    check: Put x = 2 + i√{2} back in. x² = 4 + 4i√{2} + 2i² = 2 + 4i√{2}, and −4x = −8 − 4i√{2}. So x² − 4x + 6 = (2 + 4i√{2}) + (−8 − 4i√{2}) + 6 = 0. The two answers are conjugates, as a nonreal pair always is.
    visual:
      kind: graph
      params:
        fn: square
        a: 1
        h: 2
        k: 2
        xr:
        - -2
        - 6
        yr:
        - -2
        - 10
        marks:
        - vertex
      caption: The lowest point, (2, 2), sits above the x-axis, so the curve never meets it.
  counter:
  - wrong: The curve never meets the x-axis, so x² − 4x + 6 = 0 has no solutions.
    why: It has no real solutions. Among the complex numbers it has two, 2 + i√{2} and 2 − i√{2}, and a question about nonreal solutions asks for those.
    right: "0 real solutions and 2 nonreal solutions."
  - wrong: A parabola that touches the x-axis at its tip has 1 real solution and 1 nonreal solution.
    why: Nonreal solutions come in conjugate pairs, so a quadratic never has only one. The touch is one real solution that counts twice, as in (x + 2)² = 0, whose two solutions are both −2.
    right: A touch gives 1 real solution, counted twice, and 0 nonreal.
```

## Common mistakes

```quarry-counter
- wrong: √{−4} · √{−9} = √{(−4)(−9)} = √{36} = 6
  why: The shortcut √{a} · √{b} = √{ab} was built for numbers that are zero or positive. Each root of a negative hides one i, and two i factors multiply to −1. The shortcut multiplies (−4)(−9) = 36 first, so the two negatives cancel before the i factors are ever counted, and the −1 is lost.
  right: 'Take the i out of each root first: √{−4} · √{−9} = 2i · 3i = 6i² = 6 · (−1) = −6.'
- wrong: √{−16} = −4
  why: Squaring −4 gives (−4) · (−4) = 16, not −16. The minus sign under the root cannot hop outside the root.
  right: √{−16} = 4i, because (4i)² = 16 · i² = 16 · (−1) = −16.
- wrong: Since i² = −1, the number i must be −1.
  why: (−1)² = (−1) · (−1) = 1, not −1. No number on the number line has a square of −1.
  right: i is a new number, off the number line. It is not −1, not 1 and not 0. All that defines it is i² = −1.
- wrong: Reading √{−16} and −√{16} as the same thing.
  why: 'In −√{16} the minus sits outside the root: take √{16} = 4 first, then make it negative, which gives the real number −4. In √{−16} the minus sits under the root, and that calls for i.'
  right: '−√{16} = −4 and √{−16} = 4i. Check: (−4)² = 16, but (4i)² = −16.'
- wrong: Putting an i into every root of a negative number, for example writing the cube root of −8 as 2i.
  why: 'The need for i comes from squaring a real number, which never gives a negative. Cubing a real number can: (−2) · (−2) · (−2) = −8. So a cube root of a negative number already has a real answer.'
  right: The cube root of −8 is −2, with no i. The rule √{−a} = i√{a} is for square roots only.
```

## Tips

- Memory cue: one negative under a square root, one i out front. Take the i out before you do anything else.
- To check a simplified root such as √{−16} = 4i, square your answer. Each i² becomes −1, and you should land on the negative number that was under the root.
- Write i in front of a leftover root: 5i√{3}. Written the other way round, the i can look as if it sits under the root.
- The shortcut √{a} · √{b} = √{ab} still works when only one of the numbers is negative: √{−9} · √{4} = 3i · 2 = 6i, and √{−36} = 6i as well. It breaks only when both are negative.
- Whenever i² appears, replace it with −1 at once. A final answer never keeps an i².
- A basic calculator shows an error for √{−16}. Read that as: no real answer. The answer 4i exists. It is off the number line.
- The word imaginary is a name left over from history. It does not mean pretend: i follows fixed rules and gives definite answers, as every other number does.

## Reminders

```quarry-remind
- skill: Real numbers
  text: 'The real numbers are all the numbers on the number line: whole numbers, fractions, decimals and roots such as √{2}, whether positive, negative or zero. Examples: 3, −7, [[1|2]], 0.'
- skill: What a square root asks
  text: '√{9} asks: which number, zero or positive, times itself gives 9? The answer is 3, because 3 · 3 = 9.'
- skill: Squaring a negative number
  text: 'A negative times a negative is positive: (−4)² = (−4) · (−4) = 16.'
- skill: Perfect squares
  text: These are the numbers made by squaring a whole number. After 0, the first ten are 1, 4, 9, 16, 25, 36, 49, 64, 81, 100, and the list goes on. For example, 36 = 6 · 6.
- skill: Pulling a perfect square out of a root
  text: 'Split the number into a perfect square times what is left: √{50} = √{25 · 2} = √{25} · √{2} = 5√{2}.'
- skill: Squaring a product
  text: 'Square each factor: (3 · 5)² = 3² · 5² = 9 · 25 = 225, and 15² = 225.'
- skill: Squaring a square root
  text: 'Squaring undoes a square root: (√{3})² = 3.'
- skill: Multiplying in any order
  text: "2 · 7 · 5 = 2 · 5 · 7 = 70. The same holds with i: 2i · 3i = 2 · 3 · i · i."
- skill: The quadratic formula
  text: 'The solutions of ax² + bx + c = 0 are x = [[−b ± √{b² − 4ac}|2a]]. Example: x² − 5x + 6 = 0 has b² − 4ac = 25 − 24 = 1, so x = [[5 ± 1|2]], which gives x = 3 or x = 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a perfect square under the root'
  q: 'Simplify √{−49}. In plain words: write the number this root stands for, using i.'
  steps:
  - do: Notice that −49 is negative, and write √{−49} = √{−1} · √{49}.
    because: −49 = (−1) · 49, and a negative under a square root always gives one factor of √{−1}.
  - do: Replace √{−1} with i. This gives i · √{49}.
    because: That is the definition of i.
  - do: 'Take the ordinary root: √{49} = 7, so the answer is 7i.'
    because: "7 · 7 = 49, and the plain number is written in front of i."
  a: √{−49} = 7i
  check: (7i)² = 7 · 7 · i · i = 49 · (−1) = −49, the number under the root.
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-1-a-perfect-square-under-the-root
- title: 'Rung 2: no perfect square to pull out'
  q: 'Simplify √{−7}. In plain words: write this root with i, and make the leftover root as small as it can be.'
  steps:
  - do: 'Take out the i: √{−7} = √{−1} · √{7} = i√{7}.'
    because: The negative under the root comes out as one i.
  - do: Look for a perfect square larger than 1 that divides 7. The only positive perfect squares up to 7 are 1 and 4, and 4 does not divide 7 evenly.
    because: Only a perfect square factor can leave a root as a whole number.
  - do: Leave the answer as i√{7}.
    because: An exact answer keeps the root. A decimal would only be a rounded value.
  a: |-
    √{−7} = i√{7}
    Rounded to three decimals, this is about 2.646i.
  check: (i√{7})² = i² · (√{7})² = (−1) · 7 = −7, the number under the root.
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-2-no-perfect-square-to-pull-out
- title: 'Rung 3: pull out the largest perfect square'
  q: 'Simplify √{−72}. In plain words: write this root with i, with the smallest possible number left under the root.'
  steps:
  - do: 'Take out the i: √{−72} = √{−1} · √{72} = i√{72}.'
    because: One negative under the root gives one i.
  - do: 'Find the largest perfect square that divides 72. Among 4, 9, 16, 25 and 36, three work: 72 ÷ 4 = 18, 72 ÷ 9 = 8 and 72 ÷ 36 = 2. The largest is 36.'
    because: Using the largest perfect square finishes the root in one move.
  - do: 'Simplify: √{72} = √{36 · 2} = √{36} · √{2} = 6√{2}.'
    because: "36 and 2 are both positive, so the root splits safely, and √{36} = 6."
  - do: 'Put it together: i · 6√{2} = 6i√{2}.'
    because: The order of multiplying does not matter, and i is written in front of the leftover root.
  - do: 'Gotcha: pulling out 4 instead gives 2i√{18}, which is not finished. Since 18 = 9 · 2, √{18} = 3√{2}, and 2i · 3√{2} = 6i√{2}.'
    because: A smaller perfect square still works, but it leaves another one hiding under the root.
  a: √{−72} = 6i√{2}
  check: '(6i√{2})² = 36 · i² · 2 = 36 · (−1) · 2 = −72. For the size: √{72} ≈ 8.485 and 6 · √{2} ≈ 6 · 1.4142 = 8.485 (rounded to three decimals).'
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-3-pull-out-the-largest-perfect-square
- title: 'Rung 4: both numbers whose square is negative'
  q: 'Find every number whose square is −25. In plain words: the result of squaring is −25. Find each number that gives it.'
  steps:
  - do: 'Start with the square root: √{−25} = i√{25} = 5i.'
    because: Take out one i, then take the ordinary root of 25.
  - do: 'Test it: (5i)² = 5 · 5 · i · i = 25 · (−1) = −25.'
    because: A number whose square is −25 is exactly what the question asks for.
  - do: 'Try its opposite, −5i: (−5i)² = (−5) · (−5) · i · i = 25 · (−1) = −25.'
    because: A negative times a negative is positive, so the sign in front disappears when you square, the same way both 5 and −5 square to 25.
  - do: 'List both numbers: 5i and −5i.'
    because: The question asks for every number, not only the one the square root symbol names.
  a: "5i\n−5i"
  check: Both squares were worked out in full and both equal −25. The pair matches the pattern for 25, whose two square roots are 5 and −5. No real number joins the list, because the square of a real number is never negative.
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-4-both-numbers-whose-square-is-negative
- title: 'Rung 5: multiplying two roots of negatives'
  q: 'Multiply √{−25} · √{−4}. In plain words: find the single number this product equals.'
  steps:
  - do: Stop before multiplying under the roots. Both numbers under the roots are negative.
    because: The shortcut √{a} · √{b} = √{ab} fails when both numbers are negative.
  - do: 'Change each root to its i form: √{−25} = 5i and √{−4} = 2i.'
    because: Each square root of a negative hides one i.
  - do: 'Multiply: 5i · 2i = 5 · 2 · i · i = 10i².'
    because: Numbers may be multiplied in any order, so gather the plain numbers together and the i factors together.
  - do: 'Replace i² with −1: 10 · (−1) = −10.'
    because: i² = −1 is the definition of i.
  a: √{−25} · √{−4} = −10
  check: 'The tempting shortcut gives √{(−25)(−4)} = √{100} = 10, which has the right size but the wrong sign. To confirm the sign, count the i factors: two roots of negatives bring two i factors, and i · i = −1, so the product must be negative. Multiplying in the other order agrees: 2i · 5i = 10i² = −10.'
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-5-multiplying-two-roots-of-negatives
- title: 'Rung 6: two roots of negatives that are not perfect squares'
  q: 'Multiply √{−6} · √{−15} and simplify. In plain words: find the single number this product equals, with the smallest possible number left under any root.'
  steps:
  - do: 'Change each root to its i form: √{−6} = i√{6} and √{−15} = i√{15}.'
    because: Both numbers under the roots are negative, so the i must come out of each one before anything is multiplied.
  - do: 'Multiply and regroup: i√{6} · i√{15} = i · i · √{6} · √{15} = i² · √{6} · √{15}.'
    because: Multiplying in a different order does not change the answer.
  - do: 'Now use the shortcut: √{6} · √{15} = √{90}.'
    because: "6 and 15 are both positive, so the shortcut is safe here."
  - do: Replace i² with −1. The product is −√{90}.
    because: i² = −1 is the definition of i.
  - do: Simplify √{90}. The largest perfect square that divides 90 is 9, and 90 = 9 · 10, so √{90} = √{9} · √{10} = 3√{10}.
    because: Among 4, 9, 16, 25, 36, 49, 64 and 81, only 9 divides 90 evenly.
  - do: 'Write the answer: −3√{10}.'
    because: No i is left, because the two i factors turned into −1.
  a: |-
    √{−6} · √{−15} = −3√{10}
    Rounded to three decimals, this is about −9.487.
  check: By calculator, √{6} ≈ 2.4495 and √{15} ≈ 3.8730, and their product is about 9.487. Also 3 · √{10} ≈ 3 · 3.1623 = 9.487. The sizes agree, and the sign is negative because two i factors multiply to −1 (decimals rounded).
  id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-6-two-roots-of-negatives-that-are-not-perfect-squares
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-7-two-crossings-from-a-graph
  title: 'Rung 7: two crossings from a graph'
  q: 'The graph of y = −x² + 5 is a parabola that opens down, with its highest point at (0, 5). How many real solutions and how many nonreal solutions does −x² + 5 = 0 have? In plain words: count where the curve meets the x-axis; the rest of the two solutions are nonreal.'
  hints:
  - The curve starts above the x-axis at its top point and falls on both sides. Does it have to pass through the axis?
  - Each crossing is one real solution, and a quadratic has two solutions in all.
  steps:
  - do: The highest point, (0, 5), is above the x-axis, and the curve opens down, so it falls on both sides.
    because: Opening down means the outputs get smaller as x moves away from 0 to the left or to the right.
  - do: 'The curve passes down through the x-axis once on the left of 0 and once on the right: 2 crossings.'
    because: It starts above the axis and keeps falling on each side, so it must cross on each side.
  - do: "2 crossings give 2 real solutions, which uses up both solutions: 0 nonreal."
    because: A quadratic has two solutions in all.
  a: "2 real solutions\n0 nonreal solutions"
  check: 'Solve it: −x² + 5 = 0 gives x² = 5, so x = √{5} or x = −√{5}, about 2.236 and −2.236. Both are real, one on each side of 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 0
      k: 5
      xr:
      - -4
      - 4
      yr:
      - -4
      - 6
      marks:
      - vertex
    caption: The top point, (0, 5), is above the x-axis and the curve falls on both sides.
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-8-a-touch-at-the-tip
  title: 'Rung 8: a touch at the tip'
  q: 'The graph of y = x² + 4x + 4 is a parabola that opens up, with its lowest point at (−2, 0), on the x-axis. How many real solutions and how many nonreal solutions does x² + 4x + 4 = 0 have? In plain words: count where the curve meets the x-axis, and say how many times that solution counts.'
  hints:
  - The lowest point is on the x-axis itself. Every other point of the curve is above it.
  - 'A touch is one real solution that counts twice: x² + 4x + 4 = (x + 2)(x + 2).'
  steps:
  - do: The lowest point, (−2, 0), is on the x-axis, and every other point of the curve is above the axis.
    because: A parabola that opens up is lowest at its vertex.
  - do: So the curve meets the x-axis only at x = −2, where it touches and turns back up.
    because: A curve that stays on or above the axis can meet it only at its lowest point.
  - do: x² + 4x + 4 = (x + 2)(x + 2), and each factor gives x = −2. So there is 1 real solution, counted twice.
    because: 'Multiply back: x² + 2x + 2x + 4 = x² + 4x + 4. Both factors give the same solution.'
  - do: Both solutions are used up by −2, so there are 0 nonreal solutions.
    because: A quadratic has two solutions in all, and the repeated −2 counts as both.
  a: "1 real solution, x = −2, counted twice\n0 nonreal solutions"
  check: 'Put x = −2 in: (−2)² + 4(−2) + 4 = 4 − 8 + 4 = 0. The number under the root of the quadratic formula is 4² − 4 · 1 · 4 = 0, which means one repeated solution.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -2
      k: 0
      xr:
      - -6
      - 2
      yr:
      - -2
      - 6
      marks:
      - vertex
    caption: 'The lowest point, (−2, 0), sits on the x-axis: the curve touches it and turns back up.'
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/ladder/rung-9-no-crossing-then-the-two-nonreal-solutions
  title: 'Rung 9: no crossing, then the two nonreal solutions'
  q: 'The graph of y = −x² + 4x − 5 is a parabola that opens down, with its highest point at (2, −1), below the x-axis. How many real solutions and how many nonreal solutions does −x² + 4x − 5 = 0 have? Find the nonreal ones. In plain words: count the crossings, then use the quadratic formula.'
  hints:
  - The highest point is already below the x-axis, and the curve only goes down from there.
  - In the quadratic formula a = −1, b = 4 and c = −5, so 2a = −2. Divide each part of the top by −2.
  steps:
  - do: The highest point, (2, −1), is below the x-axis, and the curve opens down, so every point is at or below −1.
    because: A parabola that opens down is highest at its vertex.
  - do: 'The curve never meets the x-axis: 0 real solutions, so 2 nonreal solutions.'
    because: Real and nonreal solutions of a quadratic add up to 2.
  - do: 'Quadratic formula with a = −1, b = 4, c = −5: b² − 4ac = 16 − 4(−1)(−5) = 16 − 20 = −4. So x = [[−4 ± √{−4}|−2]] = [[−4 ± 2i|−2]].'
    because: x = [[−b ± √{b² − 4ac}|2a]], with −b = −4 and 2a = −2. √{−4} = 2i.
  - do: 'Divide each part by −2: [[−4 + 2i|−2]] = 2 − i and [[−4 − 2i|−2]] = 2 + i.'
    because: 'Dividing by a negative number changes the sign of both parts: [[−4|−2]] = 2 and [[2i|−2]] = −i.'
  a: "0 real solutions\n2 nonreal solutions: x = 2 + i and x = 2 − i"
  check: 'Put x = 2 + i back in: x² = 4 + 4i + i² = 3 + 4i, so −x² + 4x − 5 = (−3 − 4i) + (8 + 4i) − 5 = 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 2
      k: -1
      xr:
      - -1
      - 5
      yr:
      - -6
      - 2
      marks:
      - vertex
    caption: 'The top point, (2, −1), is below the x-axis and the curve opens down: no crossing.'
```

## Flash cards

```quarry-flash
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/flash/no-number-on-the-number-line
  q: No number on the number line, multiplied by itself, gives −1. What fills that gap?
  a: |-
    One new number, i, called the imaginary unit. It is added the way marks below zero were added to a thermometer.
    Its one job: i · i = −1.
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/flash/simplify-18
  q: Simplify √{−18}.
  a: "3i√{2}\nSplit off the negative: √{−1} · √{18} = i · 3√{2}. Write the plain number first, then i, then the root.\nCheck: (3i√{2})² = 9 · 2 · i² = 18 · (−1) = −18."
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/flash/what-is-9-16
  q: What is √{−9} · √{−16}?
  a: |-
    −12
    Take out i first: 3i · 4i = 12i² = 12 · (−1) = −12.
    It is not √{144} = 12. Each root of a negative hides one i.
- id: college-algebra/complex-numbers/the-number-i-and-the-square-root-of-a-negative-number/flash/flash/which-root-does-the-symbol-pick
  q: The symbol √{−81} names a single number. Which one is it, 9i or −9i, and why only one?
  a: "9i\nBoth 9i and −9i square to −81, so the symbol needs a rule: it takes the one with a positive number in front of i, just as √{81} is 9 and not −9. One symbol, one value."
```

## What to keep

- What a test asks from this lesson: write the square root of a negative number with i, add or multiply such roots, and count the real and nonreal solutions of a quadratic from its graph.
- Take the i out of every root of a negative before you multiply: √{−4} · √{−9} = 2i · 3i = −6.
- Real and nonreal solutions of a quadratic make 2: two crossings give 2 real; a touch gives 1 real, counted twice; no crossing gives 2 nonreal.
