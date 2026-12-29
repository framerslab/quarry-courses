---
id: d3eabd10-5d26-5422-9dd3-b89ab7c81ce3
slug: adding-and-subtracting-complex-numbers
title: Adding and subtracting complex numbers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Adding and subtracting complex numbers

## In plain words

**The big picture**
Add or subtract complex numbers by combining matching parts. Keep real terms together and i terms together. This uses the two parts you learned to plot. Next, you will use the same grouping after multiplication.

Think of a complex number as walking directions on a city grid. The real part says how many blocks to walk east. The imaginary part says how many blocks to walk north. To add two complex numbers, follow the first directions and then the second. If one says 3 east and 2 north, and the other says 5 east and 4 north, you finish 8 east and 6 north. East blocks add to east blocks. North blocks add to north blocks. The two kinds never mix. To subtract, walk the second directions backward: west in place of east, south in place of north. In symbols: (3 + 2i) + (5 + 4i) = 8 + 6i.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 0.8
  c: -0.4
  xr:
  - -1
  - 10
  yr:
  - -1
  - 8
  points:
  - - 3
    - 2
    - "3 + 2i"
  - - 8
    - 2
    - "8 + 2i"
  - - 8
    - 6
    - "8 + 6i"
caption: 'Start at the point 3 + 2i, go 5 to the right to the corner 8 + 2i, then 4 up, and you land on 8 + 6i: the real part grew by 5 and the imaginary part grew by 4. The straight line joins the start to the end.'
```

![The graph of y = 0.8x − 0.4 for x from −1 to 10.](./assets/diagrams/adding-and-subtracting-complex-numbers-picture-1.svg)

## Why it works

The imaginary unit i is one fixed number, and it follows the ordinary rules of arithmetic. So 2i + 4i means 2 of something plus 4 of the same thing, which is 6 of it: 2i + 4i = (2 + 4)i = 6i. This is the same move as 2x + 4x = 6x. A real number and an i term cannot merge into one term, the same way 3 + 2x cannot. And since addition works in any order, you may group the real numbers together and the i terms together before combining.

## The rule

(a + bi) + (c + di) = (a + c) + (b + d)i
(a + bi) − (c + di) = (a − c) + (b − d)i

## How to do it

1. For (8 − 3i) − (2 − 7i), use the subtraction rule (a − c) + (b − d)i. Match a = 8, b = −3, c = 2 and d = −7, keeping each sign with its part.
2. Subtract both terms of the second number: (8 − 3i) − (2 − 7i) = 8 − 3i − 2 + 7i. Distributing the minus sign changes both signs, because subtracting a number means adding its opposite.
3. Group matching terms: 8 − 3i − 2 + 7i = (8 − 2) + (−3 + 7)i. The addition and grouping rules let you bring real terms together and i terms together.
4. Combine each group: (8 − 2) + (−3 + 7)i = 6 + 4i. The rule keeps the real result 6 and the imaginary coefficient 4 separate in a + bi form.
5. Check by undoing the subtraction: (6 + 4i) + (2 − 7i) = (6 + 2) + (4 − 7)i = 8 − 3i. Adding back the number you subtracted returns the starting number.

## Table

```quarry-table
head:
- Problem
- Real parts
- Imaginary parts
- Answer
rows:
- - (3 + 2i) + (5 + 4i)
  - "3 + 5 = 8"
  - "2 + 4 = 6"
  - "8 + 6i"
- - (3 + 2i) − (5 + 4i)
  - "3 − 5 = −2"
  - "2 − 4 = −2"
  - −2 − 2i
- - (6 − i) + (−2 + 3i)
  - "6 + (−2) = 4"
  - −1 + 3 = 2
  - "4 + 2i"
- - (6 − i) − (−2 + 3i)
  - "6 − (−2) = 8"
  - −1 − 3 = −4
  - "8 − 4i"
- - (4 + 5i) + (1 − 5i)
  - "4 + 1 = 5"
  - "5 + (−5) = 0"
  - "5"
```

## Worked example

```quarry-example
title: Subtracting when the second number has a minus sign inside
q: 'Subtract: (8 − 3i) − (2 − 7i). In plain words: start with the complex number 8 − 3i and take away the complex number 2 − 7i. The answer is one complex number written as a + bi.'
steps:
- do: Name the parts. In 8 − 3i the real part is 8 and the imaginary part is −3. In 2 − 7i the real part is 2 and the imaginary part is −7.
  because: The sign in front of a term belongs to that term, so the imaginary parts are −3 and −7, not 3 and 7.
- do: 'Change both signs of the second number and drop the parentheses: (8 − 3i) − (2 − 7i) = 8 − 3i − 2 + 7i.'
  because: The minus sign in front of the parentheses takes away everything inside. Taking away 2 gives −2. Taking away −7i gives +7i, because subtracting a negative is the same as adding.
- do: 'Put the like terms side by side: (8 − 2) + (−3i + 7i).'
  because: Addition works in any order, so the real numbers can sit together and the i terms can sit together.
- do: 'Combine the real parts: 8 − 2 = 6.'
  because: Terms with no i are the same kind of thing, so they combine with each other.
- do: 'Combine the i terms: −3i + 7i = (−3 + 7)i = 4i.'
  because: '−3 of something plus 7 of the same thing is 4 of it. On a number line: start at −3, move 7 to the right, land on 4.'
- do: 'Write the answer with the real part first: 6 + 4i.'
  because: The standard form of a complex number is a + bi.
a: "6 + 4i"
check: 'Undo the subtraction by adding back what was taken away: (6 + 4i) + (2 − 7i) = (6 + 2) + (4 − 7)i = 8 − 3i. That is the number we started with, so 6 + 4i is right. The grid agrees: from 8 east and 3 south, walk 2 west and 7 north, and you stand 6 east and 4 north.'
visuals:
- kind: walk
  params:
    lo: 0
    hi: 9
    start: 8
    moves:
    - -2
  caption: 'The real parts: start at 8 and move 2 to the left, landing on 6.'
- kind: walk
  params:
    lo: -4
    hi: 5
    start: -3
    moves:
    - 7
  caption: 'The imaginary parts: start at −3 and move 7 to the right, because taking away −7 adds 7, landing on 4.'
- kind: graph
  params:
    fn: line
    m: -3.5
    c: 25
    xr:
    - 0
    - 10
    yr:
    - -5
    - 6
    points:
    - - 8
      - -3
      - "8 − 3i"
    - - 6
      - -3
      - "6 − 3i"
    - - 6
      - 4
      - "6 + 4i"
  caption: In the complex plane, taking away 2 − 7i slides the point 8 − 3i a distance of 2 to the left, to the corner 6 − 3i, and then 7 up, ending on 6 + 4i. The straight line joins the start to the end.
id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/example
```

## The trap

Changing only the first sign when you subtract. In (8 − 3i) − (2 − 7i), the minus sign outside reaches both terms inside: it makes −2 and it makes +7i. Writing 8 − 3i − 2 − 7i gives 6 − 10i, which is wrong. Before you combine anything, rewrite the line with both signs of the second number changed.

## Other ways to see it

```quarry-ways
- label: 'As a picture: two number lines'
  text: 'Give the real parts their own number line and the imaginary parts their own number line. For (3 + 2i) + (5 + 4i), the real line starts at 3 and moves 5 to the right, landing on 8. The imaginary line starts at 2 and moves 4 to the right, landing on 6. Two short walks, one answer: 8 + 6i. A subtraction turns the second move around: a move to the right becomes a move to the left, and a move to the left becomes a move to the right.'
  visual:
    kind: walk
    params:
      lo: 0
      hi: 10
      start: 3
      moves:
      - 5
    caption: 'The real parts take their own walk: start at 3, move 5 to the right, land on 8.'
- label: As a story
  text: 'Your wallet holds 3 dollars and 2 euros. A friend hands you 5 dollars and 4 euros. You now hold 8 dollars and 6 euros. You would never say you hold 14 of anything, because a dollar is not a euro. The real part is the dollars. The imaginary part is the euros. Subtracting is paying: hand back 5 dollars and 4 euros, and you are at 3 dollars and 2 euros again.'
- label: With small numbers, stacked
  text: 'Stack the two numbers the way you stack a column addition, real part over real part and i term over i term. Add down each column. The left column gives 3 + 5 = 8. The right column gives 2i + 4i = 6i. Read the bottom line across: 8 + 6i.'
  visual:
    kind: note
    params:
      lines:
      - "3 + 2i"
      - + 5 + 4i
      - = 8 + 6i
    caption: 'Each column adds on its own: 3 and 5 make 8 on the left, 2i and 4i make 6i on the right.'
- label: Why it must be true
  text: Trade i for the letter x for a moment. Then (3 + 2x) + (5 + 4x) = 8 + 6x is plain collecting of like terms. Trade x back for i and you have (3 + 2i) + (5 + 4i) = 8 + 6i. Nothing special about i gets used, because adding only counts how many i terms there are.
- label: As a rule of thumb
  text: Like with like. Plain numbers with plain numbers, i terms with i terms. For a subtraction, flip both signs of the second number first, then add.
```

## Ways to say and write it

```quarry-forms
words: 'Say: three plus two i, plus five plus four i, equals eight plus six i.'
sentence: To add two complex numbers, add the real parts to get the new real part and add the imaginary parts to get the new imaginary part. To subtract, do the same with subtraction.
math:
- (a + bi) + (c + di) = (a + c) + (b + d)i
- (a + bi) − (c + di) = (a − c) + (b − d)i
- (3 + 2i) + (5 + 4i) = 8 + 6i
- (3 + 2i) − (5 + 4i) = −2 − 2i
analogy: 'Walking directions on a city grid: east blocks add to east blocks, north blocks add to north blocks, and the two are never added to each other.'
visual:
  kind: note
  params:
    lines:
    - (3 + 2i) + (5 + 4i)
    - 'real parts: 3 + 5 = 8'
    - 'imaginary parts: 2 + 4 = 6'
    - 'answer: 8 + 6i'
  caption: The real parts and the imaginary parts are added on separate lines and only meet again in the answer.
```

## Strategy

```quarry-strategy
title: Adding or subtracting complex numbers
steps:
- Rewrite any square root of a negative number with i, so every number looks like a + bi.
- 'Deal with the parentheses: a plus sign in front changes nothing, a minus sign in front changes the sign of every term inside.'
- Write all the terms on one line with no parentheses.
- Combine the terms with no i. This is the real part of the answer.
- Combine the terms with i by adding the numbers in front of i. That sum is the imaginary part of the answer; with its i it is the i term.
- Write the answer as a + bi and leave out a part that is 0. If both parts are 0, write 0.
- 'Check by undoing the operation: you should get back the number you started with.'
flow:
- ask: Is there a square root of a negative number?
  "yes": Rewrite it with i first, for example √{−16} = 4i.
  "no": Go on.
- ask: Is there a minus sign in front of a set of parentheses?
  "yes": Change the sign of every term inside those parentheses, then drop them.
  "no": Drop the parentheses. No sign changes.
- ask: After combining, is the number in front of i equal to 0?
  "yes": Leave the i term out. The answer is a real number, such as 5.
  "no": Go on.
- ask: After combining, is the real part equal to 0?
  "yes": Leave the 0 out. The answer is an i term alone, such as −5i, or 0 when the i part is 0 as well.
  "no": Write the answer as a + bi, real part first.
```

## Common mistakes

```quarry-counter
- wrong: (8 − 3i) − (2 − 7i) = 8 − 3i − 2 − 7i = 6 − 10i
  why: The minus sign in front of the parentheses was applied to the 2 but not to the −7i. Taking away −7i adds 7i.
  right: (8 − 3i) − (2 − 7i) = 8 − 3i − 2 + 7i = 6 + 4i
- wrong: "3 + 2i = 5i"
  why: "3 is a real number and 2i is an i term. They are different kinds, like 3 blocks east and 2 blocks north. In the complex plane 3 + 2i sits 3 across and 2 up, while 5i sits 0 across and 5 up. Those are different points."
  right: "3 + 2i is already finished. It cannot be made shorter, the same way 3 + 2x cannot."
- wrong: "2i + 4i = 6i²"
  why: Adding counts how many i terms you have. It does not change what an i term is. Two apples plus four apples is six apples, not six squared apples.
  right: "2i + 4i = (2 + 4)i = 6i"
- wrong: (4 + 3i) + (2 − 3i) must still show an i, so the answer is 6i.
  why: The imaginary parts are 3 and −3. They add to 0, and 0i is 0, so no i term is left. The 6 came from the real parts, so it stays a plain 6.
  right: (4 + 3i) + (2 − 3i) = 6. A real number is a complex number whose imaginary part is 0.
```

## Tips

- Memory cue: **like with like**. Plain numbers go with plain numbers. Terms with i go with terms with i.
- Before combining, underline the real terms once and the i terms twice. Then combine each group on its own.
- For a subtraction, always write the middle line with both signs of the second number changed. Doing that step in your head is where most wrong answers come from.
- Check a subtraction by adding the answer to the number you took away. You should get the first number back.
- Adding and subtracting never change the i itself. If an i² shows up in your work on one of these problems, go back and look for the slip.
- You do not need to memorize the formula with a, b, c and d. If you remember like with like, you can rebuild it in a few seconds.

## Reminders

```quarry-remind
- skill: Collecting like terms
  text: 'Terms with the same letter combine by adding the numbers in front: 2x + 4x = 6x. A plain number and a letter term stay separate: 3 + 2x is finished.'
- skill: A minus sign in front of parentheses
  text: 'It changes the sign of every term inside: −(2 − 7x) = −2 + 7x.'
- skill: Subtracting a negative
  text: 'Taking away a negative number is the same as adding its positive: 5 − (−2) = 5 + 2 = 7.'
- skill: Adding signed numbers
  text: 'Start at the first number on a number line. Move right for a positive, left for a negative: −3 + 7 = 4 and 2 + (−6) = −4.'
- skill: The hidden 1
  text: A lone i means 1i, and −i means −1i. The imaginary part of 6 − i is −1.
- skill: Square root of a negative number
  text: 'Take the root of the positive number and attach i: √{−9} = 3i, because √{9} = 3.'
- skill: Adding fractions
  text: 'The bottoms must match before the tops are added: [[1|2]] + [[1|4]] = [[2|4]] + [[1|4]] = [[3|4]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: add two numbers, every sign positive'
  q: 'Add: (2 + 3i) + (4 + 5i). In plain words: put the two complex numbers together and write the total as one complex number a + bi.'
  steps:
  - do: 'Drop the parentheses: 2 + 3i + 4 + 5i.'
    because: There is a plus sign between the two sets of parentheses, and adding does not change any sign inside.
  - do: 'Add the real parts: 2 + 4 = 6.'
    because: Terms with no i are the same kind, so they combine.
  - do: 'Add the i terms: 3i + 5i = 8i.'
    because: "3 of i plus 5 of i is 8 of i, the same as 3x + 5x = 8x."
  - do: 'Write the answer: 6 + 8i.'
    because: The real part goes first, then the imaginary part with its i.
  a: "6 + 8i"
  check: 'Subtract back: (6 + 8i) − (4 + 5i) = (6 − 4) + (8 − 5)i = 2 + 3i, which is the first number.'
  visual:
    kind: walk
    params:
      lo: 0
      hi: 8
      start: 2
      moves:
      - 4
    caption: 'The real parts: start at 2, move 4 to the right, land on 6.'
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-1-add-two-numbers-every-sign-positive
- title: 'rung 2: add when the second number has negative parts'
  q: 'Add: (5 + 2i) + (−3 − 6i). In plain words: find the one complex number that equals this total.'
  steps:
  - do: Name the parts. The first number has real part 5 and imaginary part 2. The second has real part −3 and imaginary part −6.
    because: The sign in front of a term belongs to it.
  - do: 'Add the real parts: 5 + (−3) = 2.'
    because: 'Adding a negative moves left on the number line: start at 5, move 3 left, land on 2.'
  - do: 'Add the imaginary parts: 2 + (−6) = −4, so 2i − 6i = −4i.'
    because: Start at 2, move 6 left. You pass 0 and land on −4.
  - do: 'Write the answer: 2 + (−4)i = 2 − 4i.'
    because: Adding a negative term is written as a subtraction.
  a: "2 − 4i"
  check: 'Subtract back: (2 − 4i) − (−3 − 6i) = 2 − 4i + 3 + 6i = 5 + 2i, which is the first number.'
  visual:
    kind: walk
    params:
      lo: -5
      hi: 3
      start: 2
      moves:
      - -6
    caption: 'The imaginary parts: start at 2, move 6 to the left, pass 0 and land on −4.'
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-2-add-when-the-second-number-has-negative-parts
- title: 'rung 3: subtract, with a lone i'
  q: 'Subtract: (2 + 4i) − (6 − i). In plain words: start at 2 + 4i and take away 6 − i.'
  steps:
  - do: 'Read the lone i: −i means −1i, so the imaginary part of 6 − i is −1.'
    because: A letter with no number in front has a hidden 1.
  - do: 'Change both signs of the second number and drop the parentheses: 2 + 4i − 6 + i.'
    because: 'The minus sign in front reaches every term inside: 6 becomes −6 and −i becomes +i.'
  - do: 'Combine the real parts: 2 − 6 = −4.'
    because: Start at 2, move 6 left, land on −4.
  - do: 'Combine the i terms: 4i + i = 4i + 1i = 5i.'
    because: "4 of i plus 1 of i is 5 of i."
  - do: 'Write the answer: −4 + 5i.'
    because: Real part first, then the i term.
  a: −4 + 5i
  check: 'Add back: (−4 + 5i) + (6 − i) = (−4 + 6) + (5 − 1)i = 2 + 4i, which is the first number.'
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-3-subtract-with-a-lone-i
- title: 'rung 4: a part that cancels to zero'
  q: 'Subtract: (7 − 2i) − (7 + 3i). In plain words: start at 7 − 2i and take away 7 + 3i.'
  steps:
  - do: 'Change both signs of the second number and drop the parentheses: 7 − 2i − 7 − 3i.'
    because: Taking away 7 gives −7, and taking away +3i gives −3i.
  - do: 'Combine the real parts: 7 − 7 = 0.'
    because: The two real parts are equal, so nothing is left.
  - do: 'Combine the i terms: −2i − 3i = −5i.'
    because: '−2 − 3 = −5: start at −2 and move 3 more to the left.'
  - do: 'Write the answer: 0 − 5i = −5i.'
    because: A real part of 0 adds nothing, so it is left out. The answer is still a complex number, with real part 0.
  a: −5i
  check: 'Add back: −5i + (7 + 3i) = 7 + (−5 + 3)i = 7 − 2i, which is the first number.'
  visual:
    kind: note
    params:
      lines:
      - "7 − 2i − 7 − 3i"
      - 'real parts: 7 − 7 = 0'
      - 'imaginary parts: −2 − 3 = −5'
      - 'answer: −5i'
    caption: The real parts cancel to 0, so only the i term is written in the answer.
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-4-a-part-that-cancels-to-zero
- title: 'rung 5: square roots of negative numbers first'
  q: 'Simplify: (3 + √{−16}) − (5 − √{−9}). In plain words: turn each root into an i term, then subtract the second complex number from the first.'
  steps:
  - do: 'Rewrite each root with i: √{−16} = 4i and √{−9} = 3i.'
    because: √{16} = 4 and √{9} = 3, and the square root of a negative number is the root of the positive number times i.
  - do: 'Rewrite the problem: (3 + 4i) − (5 − 3i).'
    because: Now each number is in the form a + bi.
  - do: 'Change both signs of the second number and drop the parentheses: 3 + 4i − 5 + 3i.'
    because: Taking away 5 gives −5, and taking away −3i gives +3i.
  - do: 'Combine the real parts: 3 − 5 = −2.'
    because: Start at 3, move 5 left, land on −2.
  - do: 'Combine the i terms: 4i + 3i = 7i.'
    because: "4 of i plus 3 of i is 7 of i."
  - do: 'Write the answer: −2 + 7i.'
    because: Real part first, then the i term.
  a: −2 + 7i
  check: 'Add back: (−2 + 7i) + (5 − 3i) = (−2 + 5) + (7 − 3)i = 3 + 4i, and 3 + 4i is 3 + √{−16}, the first number.'
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-5-square-roots-of-negative-numbers-first
- title: 'rung 6: three numbers at once'
  q: 'Simplify: (4 − 2i) − (−3 + 5i) + (1 − 2i). In plain words: start at 4 − 2i, take away −3 + 5i, then add 1 − 2i, and write one complex number.'
  steps:
  - do: 'Handle each set of parentheses by the sign in front of it. The first has no sign in front: 4 − 2i. The second has a minus: −(−3 + 5i) = +3 − 5i. The third has a plus: +1 − 2i.'
    because: A minus sign in front changes every sign inside. A plus sign in front changes nothing.
  - do: 'Write everything on one line: 4 − 2i + 3 − 5i + 1 − 2i.'
    because: With the parentheses gone, the like terms can be gathered.
  - do: 'Combine the real parts: 4 + 3 + 1 = 8.'
    because: These are the terms with no i.
  - do: 'Combine the i terms: −2i − 5i − 2i = −9i.'
    because: −2 − 5 = −7, and −7 − 2 = −9.
  - do: 'Write the answer: 8 − 9i.'
    because: Real part first, then the i term.
  a: "8 − 9i"
  check: Work in two stages. First (4 − 2i) − (−3 + 5i) = 4 − 2i + 3 − 5i = 7 − 7i. Then (7 − 7i) + (1 − 2i) = 8 − 9i. Both routes give the same answer.
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-6-three-numbers-at-once
- title: 'rung 7: fractions in both parts'
  q: 'Add: ([[1|2]] + [[2|3]]i) + ([[1|4]] − [[1|6]]i). In plain words: put the two complex numbers together, keeping exact fractions.'
  steps:
  - do: 'Drop the parentheses: [[1|2]] + [[2|3]]i + [[1|4]] − [[1|6]]i.'
    because: There is a plus sign between the two sets of parentheses, so no sign changes.
  - do: 'Add the real parts: [[1|2]] + [[1|4]]. Rewrite [[1|2]] as [[2|4]], so both bottoms are 4. Then [[2|4]] + [[1|4]] = [[3|4]].'
    because: Fractions can be added only when the bottoms match. Multiplying the top and bottom of [[1|2]] by 2 does not change its value.
  - do: 'Combine the imaginary parts: [[2|3]] − [[1|6]]. Rewrite [[2|3]] as [[4|6]], so both bottoms are 6. Then [[4|6]] − [[1|6]] = [[3|6]].'
    because: Multiplying the top and bottom of [[2|3]] by 2 gives matching bottoms without changing the value.
  - do: Reduce [[3|6]] to [[1|2]].
    because: "3 goes into the top once and into the bottom twice: 3 ÷ 3 = 1 and 6 ÷ 3 = 2."
  - do: 'Write the answer: [[3|4]] + [[1|2]]i.'
    because: Real part first, then the imaginary part with its i.
  a: '[[3|4]] + [[1|2]]i'
  check: 'Use decimals, with the thirds and sixths rounded to three places. Real parts: 0.5 + 0.25 = 0.75, which is [[3|4]]. Imaginary parts: 0.667 − 0.167 = 0.5, which is [[1|2]].'
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 1
        - 2
      - - 1
        - 4
      - - 3
        - 4
    caption: One half is the same as two quarters, so one half plus one quarter fills three quarters of the bar.
  id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/ladder/rung-7-fractions-in-both-parts
```

## Flash cards

```quarry-flash
- id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/flash/in-the-city-grid-picture-what
  q: 'Picture a + bi as walking directions on a city grid: a blocks east, then b blocks north. In that picture, what does adding two complex numbers mean?'
  a: |-
    Follow the first directions, then the second. East blocks add to east blocks, and north blocks add to north blocks.
    So (a + bi) + (c + di) = (a + c) + (b + d)i. A negative count means walking west or south.
- id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/flash/add-4-7i-2
  q: Add (4 + 7i) + (2 − 3i).
  a: "6 + 4i\nReal parts: 4 + 2 = 6.\nImaginary parts: 7 − 3 = 4, so the i term is 4i.\nThe sign between the parentheses is a plus, so nothing changes when you drop them."
- id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/flash/subtract-5-2i-3
  q: Subtract (5 + 2i) − (3 − 6i). What must you do to the second number before you combine anything?
  a: |-
    Change the sign of **both** of its terms. The 3 becomes −3 and the −6i becomes +6i.
    5 + 2i − 3 + 6i = 2 + 8i
    Check by adding back: (2 + 8i) + (3 − 6i) = 5 + 2i, the first number.
- id: college-algebra/complex-numbers/adding-and-subtracting-complex-numbers/flash/why-can-2i-4i-be
  q: Why can 2i + 4i be combined into 6i, while 3 + 2i has to stay as two terms?
  a: "2i and 4i are the same kind of thing: 2 of something plus 4 of it is 6 of it, the same move as 2x + 4x = 6x.\nA real number and an i term are different kinds, like east blocks and north blocks. They never mix, the same way 3 + 2x cannot merge."
```

## What to keep

- What a test asks from this lesson: add and subtract complex numbers, with signs inside brackets and roots of negatives, and say in words how adding is done.
- In words: add the real parts, add the imaginary parts, and write the result as a + bi.
- A minus sign in front of a bracket changes the sign of both parts inside it.
