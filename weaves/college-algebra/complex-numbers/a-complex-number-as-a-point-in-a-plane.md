---
id: f8d7d061-6fd0-5035-bfcb-6d2371ef2c2c
slug: a-complex-number-as-a-point-in-a-plane
title: A complex number as a point in a plane
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane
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
    section: "3.1 Complex Numbers"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-1-complex-numbers
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: A complex number in standard form is a + bi, and the complex plane plots it as the point (a, b), with the real part on the horizontal axis and the imaginary part on the vertical axis.
---

# A complex number as a point in a plane

## In plain words

**The big picture**
A complex number has a real part and an imaginary part. Plot those two parts across and up or down. This gives the numbers from the last lesson a place in a plane. Next, you will add and subtract their parts.

A real number is one spot on a straight road, the number line. A **complex number** is more like a city address, with two numbers in it: 3 blocks east and 2 blocks north. You write that address as 3 + 2i. The plain number, 3, is the **real part**. It says how far to go right or left. The number in front of i, here 2, is the **imaginary part**. It says how far to go up or down. The letter i is the imaginary unit from the last lesson, and here it also works as a tag that marks the up or down number. The flat sheet where these addresses live is the **complex plane**. Every complex number is one dot on it.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 0
  c: 0
  xr:
  - -5
  - 5
  yr:
  - -5
  - 5
  points:
  - - 3
    - 2
    - "3 + 2i"
  - - 3
    - 0
    - "3"
  - - 0
    - 2
    - "2i"
caption: The horizontal line through 0 is the real axis, and the dot for 3 + 2i sits 3 units to the right of 0 and 2 units up.
```

![The graph of y = 0 for x from −5 to 5.](./assets/diagrams/a-complex-number-as-a-point-in-a-plane-picture-1.svg)

## Why it works

The sum 3 + 2i cannot be squeezed into one real number. The piece 2i is not on the number line: its square is (2i)² = 4i² = −4, and no real number has a negative square. So 3 and 2i are unlike things, like 3 dollars and 2 hours, and you must keep both. Two separate amounts need two directions, which is a flat plane. Putting the real part on the horizontal line is a convention. It is chosen so the real numbers stay where they always were, on the old number line, while the new numbers fill the space above and below it.

## The rule

Standard form: a + bi, where a and b are real numbers and i is the imaginary unit (i² = −1). [src:openstax] Real part: a. Imaginary part: b, the number without the i. In the complex plane, a + bi is the point (a, b): a along the horizontal real axis, b along the vertical imaginary axis. [src:openstax] Two complex numbers are equal only when their real parts are equal and their imaginary parts are equal.

## How to do it

1. Write 3 − 4i = 3 + (−4)i. The standard-form rule is a + bi, so the minus sign belongs to the coefficient of i.
2. Match the parts: a = 3 and b = −4. The rule defines the imaginary part as the coefficient b, so it is −4 without the i.
3. Use a + bi ↔ (a, b) to write the point (3, −4). The first coordinate is horizontal and the second is vertical, which keeps the real and imaginary parts separate.
4. Start at the origin, where the axes cross, and move 3 units right. A positive real part goes right on the horizontal real axis.
5. Move 4 units down and draw the dot. The imaginary part is negative, so the vertical move is down. Label the dot 3 − 4i.
6. Check by reading the point back: its horizontal coordinate is 3 and its vertical coordinate is −4. The standard-form rule rebuilds 3 + (−4)i = 3 − 4i. Both parts match the given number, which is the rule for equality.

## Table

```quarry-table
head:
- Number
- Written as a + bi
- Real part a
- Imaginary part b
- Where the dot goes
rows:
- - "3 + 2i"
  - "3 + 2i"
  - "3"
  - "2"
  - '(3, 2): 3 right, 2 up'
- - "5 − 2i"
  - "5 + (−2)i"
  - "5"
  - −2
  - '(5, −2): 5 right, 2 down'
- - −4 + i
  - −4 + 1i
  - −4
  - "1"
  - '(−4, 1): 4 left, 1 up'
- - "7"
  - "7 + 0i"
  - "7"
  - "0"
  - '(7, 0): on the real axis'
- - −3i
  - "0 + (−3)i"
  - "0"
  - −3
  - '(0, −3): on the imaginary axis'
- - "0"
  - "0 + 0i"
  - "0"
  - "0"
  - '(0, 0): the origin'
```

## Worked example

```quarry-example
title: Naming the parts of 3 − 4i and plotting it
q: 'Name the real part and the imaginary part of 3 − 4i, then plot it in the complex plane. In plain words: find the two numbers in the address, then put a dot at that address.'
steps:
- do: 'Rewrite the subtraction as adding a negative: 3 − 4i = 3 + (−4)i.'
  because: The pattern a + bi has a plus sign in the middle, so the minus sign has to travel with the 4.
- do: Match against a + bi and read a = 3.
  because: The real part is the plain number, the piece with no i on it.
- do: Read b = −4.
  because: The imaginary part is the number multiplying i, with its sign and without the i.
- do: Write the address as the point (3, −4).
  because: The real part goes first (across) and the imaginary part goes second (up or down).
- do: Start at the origin and move 3 units to the right along the real axis.
  because: The real part is 3, and a positive real part means right.
- do: From there move 4 units straight down and draw the dot. Label it 3 − 4i.
  because: The imaginary part is −4, and a negative imaginary part means down.
a: |-
  Real part: 3
  Imaginary part: −4
  Point: (3, −4), which is 3 units right and 4 units down from the origin
check: Read the dot backward. Straight above it on the real axis is the mark 3, so the real part is 3. Level with it on the imaginary axis is the mark −4i, so the imaginary part is −4. Rebuilding gives 3 + (−4)i = 3 − 4i, the number we started with.
visual:
  kind: graph
  params:
    fn: line
    m: 0
    c: 0
    xr:
    - -6
    - 6
    yr:
    - -6
    - 6
    points:
    - - 3
      - -4
      - "3 − 4i"
    - - 3
      - 0
      - "3"
    - - 0
      - -4
      - −4i
  caption: The dot for 3 − 4i is straight below 3 on the horizontal axis and level with −4i on the vertical axis.
id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/example
```

## The trap

Calling the imaginary part bi instead of b. The imaginary part of 3 − 4i is −4, a plain real number with its sign. It is not −4i and it is not 4. Leave the i off and keep the minus sign.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Lay the old number line flat. That is the real axis, and every real number keeps its usual place on it. Now draw a second number line straight up through 0. Its marks are i, 2i, 3i going up and −i, −2i, −3i going down. That is the imaginary axis. To find 3 + 2i, walk to 3 on the flat line, then climb 2. The whole sheet is the complex plane.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -5
      - 5
      yr:
      - -5
      - 5
      points:
      - - 0
        - 0
        - "0"
      - - 4
        - 0
        - "4"
      - - -2
        - 0
        - −2
      - - 0
        - 3
        - "3i"
      - - 0
        - -1
        - −i
    caption: Real numbers such as 4 and −2 sit on the horizontal line, and multiples of i such as 3i and −i sit on the vertical line.
- label: As a story
  text: 'A taxi driver in a grid city hears the fare: 3 east, 2 north. The driver goes 3 blocks along the main street, turns, and goes 2 blocks up. A fare of 2 east, 3 north ends at a different corner, and in the same way 3 + 2i and 2 + 3i are different numbers. A fare of 3 east, 0 north never leaves the main street: that is the real number 3, which is 3 + 0i.'
- label: With small numbers
  text: "1 + i means 1 right and 1 up. 2 is the same as 2 + 0i: 2 right and no climb, so it stays on the old number line. 2i is the same as 0 + 2i: no walk, then climb 2, so it sits on the vertical line. 0 is 0 + 0i: you never leave the origin. −1 − i means 1 left and 1 down."
- label: A rule of thumb
  text: 'Real is the road, i is the elevator. The plain number drives you along the flat road, right or left. The number on i rides the elevator, up or down. Drive first, then ride: 3 − 4i is drive 3 to the right, then ride 4 down.'
```

## Ways to say and write it

```quarry-forms
words: 'Say 3 + 2i out loud as: three plus two i. Say a + bi as: a plus b i.'
sentence: The complex number 3 + 2i has real part 3 and imaginary part 2.
math:
- "3 + 2i"
- a + bi with a = 3 and b = 2
- the point (3, 2) in the complex plane
- Re(3 + 2i) = 3 and Im(3 + 2i) = 2
analogy: 'An address on a city grid: 3 blocks east, then 2 blocks north.'
visual:
  kind: graph
  params:
    fn: line
    m: 0
    c: 0
    xr:
    - -5
    - 5
    yr:
    - -5
    - 5
    points:
    - - 3
      - 2
      - "3 + 2i"
  caption: The dot for 3 + 2i sits 3 units to the right of the origin and 2 units up.
```

## Strategy

```quarry-strategy
title: Naming the parts of a complex number and plotting it
steps:
- 'Put the number in the order a + bi: plain number first, i term second.'
- 'Fill any missing piece with 0: no plain number means a = 0, no i term means b = 0.'
- Read a (the plain number, with its sign) and b (the number on i, with its sign, a bare i counting as 1).
- 'From the origin go across by the size of a: right for positive, left for negative.'
- 'Then go up or down by the size of b: up for positive, down for negative. Draw the dot.'
- Check by reading the dot back into a + bi.
flow:
- ask: Is there a plain number with no i on it?
  "yes": That number, with its sign, is the real part a.
  "no": The real part is 0. The dot will sit on the imaginary axis.
- ask: Is there a term with i?
  "yes": The number multiplying i, with its sign, is the imaginary part b. A bare i means 1, and −i means −1.
  "no": The imaginary part is 0. The dot will sit on the real axis.
- ask: Is a negative?
  "yes": 'Move left from the origin by the size of a: for a = −3, that is 3 units.'
  "no": Move right by a units, or stay put when a is 0.
- ask: Is b negative?
  "yes": 'Move down by the size of b: for b = −2, that is 2 units. Draw the dot.'
  "no": Move up by b units, or stay put when b is 0, and draw the dot.
```

## Going further

```quarry-parts
- title: The real part
  plain: 'The real part is the piece of the complex number with no i on it. It is an ordinary number, the kind you have always used. On the city map it is the east or west distance: a positive real part puts the dot to the right of 0, and a negative real part puts it to the left.'
  facts:
  - 'Symbol: a in a + bi'
  - 'It can be any real number: positive, negative, zero, a fraction or a root'
  - 'When no plain number is written, the real part is 0: 4i = 0 + 4i'
  - 'In the complex plane: how far right (positive) or left (negative) the dot is'
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -8
      - 8
      yr:
      - -8
      - 8
      points:
      - - -6
        - 2
        - −6 + 2i
      - - -6
        - 0
        - −6
    caption: The dot for −6 + 2i is straight above −6 on the horizontal axis, so its real part is −6.
  example:
    title: Reading a real part
    q: 'Find the real part of −6 + 2i. In plain words: which number says how far left or right the dot is?'
    steps:
    - do: Compare −6 + 2i with the pattern a + bi.
      because: 'The number is already in order: the plain number first, the i term second.'
    - do: Read a = −6.
      because: −6 is the piece with no i on it, and its minus sign belongs to it.
    a: The real part is −6.
    check: 'Plot the number: the dot is 6 units to the left of the origin, and left matches a negative real part of −6.'
    id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/parts/the-real-part/example
- title: The imaginary part
  plain: 'The imaginary part is the number sitting in front of i. It is also an ordinary real number. The name is misleading: the imaginary part of 3 + 2i is 2, and there is nothing strange about 2. On the city map it is the north or south distance: positive puts the dot above the real axis, negative puts it below.'
  facts:
  - 'Symbol: b in a + bi'
  - It is the number multiplying i, not the whole piece bi
  - 'It carries its sign: in 5 − 2i the imaginary part is −2'
  - 'A bare i hides a 1: the imaginary part of 6 + i is 1, and the imaginary part of 6 − i is −1'
  - 'When no i term is written, the imaginary part is 0: 7 = 7 + 0i'
  - 'In the complex plane: how far up (positive) or down (negative) the dot is'
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -6
      - 6
      yr:
      - -6
      - 6
      points:
      - - 5
        - -2
        - "5 − 2i"
      - - 0
        - -2
        - −2i
    caption: The dot for 5 − 2i is level with −2i on the vertical axis, so its imaginary part is −2.
  example:
    title: Reading an imaginary part that is a negative fraction
    q: 'Find the imaginary part of 2 − [[3|4]]i. In plain words: which number says how far up or down the dot is?'
    steps:
    - do: 'Rewrite the subtraction as adding a negative: 2 − [[3|4]]i = 2 + (−[[3|4]])i.'
      because: The pattern a + bi has a plus sign in the middle, so the minus sign must travel with the [[3|4]].
    - do: Read b = −[[3|4]].
      because: The imaginary part is the number multiplying i, with its sign and without the i.
    a: The imaginary part is −[[3|4]].
    check: 'Put the two parts back into the pattern: 2 + (−[[3|4]])i = 2 − [[3|4]]i, which is the number we started with. On the plane the dot is three quarters of a unit below the real axis, and below matches a negative imaginary part.'
    id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/parts/the-imaginary-part/example
- title: The complex plane and its two axes
  plain: 'The complex plane is the flat sheet where every complex number has its own dot. It has two number lines that cross at 0. The flat one is called the real axis: it is the number line you already know. The upright one is called the imaginary axis: its marks are i, 2i, 3i going up and −i, −2i, −3i going down.'
  facts:
  - 'Horizontal line: the real axis, which holds every real number (imaginary part 0)'
  - 'Vertical line: the imaginary axis, which holds 0 and every number of the form bi (real part 0)'
  - 'Crossing point: the origin, which is the number 0 = 0 + 0i'
  - The number a + bi is the point (a, b)
  - Different complex numbers land on different points, and every point is some complex number
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -6
      - 6
      yr:
      - -6
      - 6
      points:
      - - 0
        - -5
        - −5i
      - - 0
        - 0
        - "0"
    caption: The dot for −5i sits on the vertical axis, 5 units below the origin, because its real part is 0.
  example:
    title: A number with no real part
    q: 'Where in the complex plane is −5i? In plain words: find the two numbers of its address, then say where that address is.'
    steps:
    - do: 'Write −5i in standard form: 0 + (−5)i.'
      because: No plain number is written, so the real part is 0, and the minus sign stays with the 5.
    - do: Read a = 0 and b = −5.
      because: a is the plain number and b is the number multiplying i.
    - do: From the origin move 0 units right or left, then 5 units down.
      because: A real part of 0 means no sideways move, and a negative imaginary part means down.
    a: 'On the imaginary axis, 5 units below the origin: the point (0, −5).'
    check: 'Read the dot back: it is 0 units to the side and 5 units down, which rebuilds 0 + (−5)i = −5i.'
    id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/parts/the-complex-plane-and-its-two-axes/example
```

## Common mistakes

```quarry-counter
- wrong: The imaginary part of 5 − 2i is −2i.
  why: The imaginary part is a distance to move up or down, so it is a real number. The i is only the tag that says which number it is.
  right: The imaginary part of 5 − 2i is −2.
- wrong: The imaginary part of 5 − 2i is 2.
  why: The minus sign was dropped. That would put the dot 2 units above the real axis, which is the different number 5 + 2i.
  right: "5 − 2i = 5 + (−2)i, so the imaginary part is −2 and the dot is 2 units below the real axis."
- wrong: To plot 3 + 2i, go 2 to the right and 3 up.
  why: The two parts were swapped. 2 right and 3 up is the address of 2 + 3i, a different complex number.
  right: 'The real part goes across and the imaginary part goes up: 3 + 2i is 3 to the right and 2 up, the point (3, 2).'
- wrong: "7 is not a complex number, because it has no i."
  why: A missing i term means the imaginary part is 0. It does not mean the number is outside the complex numbers.
  right: "7 = 7 + 0i is a complex number with real part 7 and imaginary part 0. Every real number is a complex number, and its dot sits on the real axis."
- wrong: The real part of 4i + 1 is 4, because 4 comes first.
  why: 'Position does not decide which part is which. The i decides: the number attached to i is the imaginary part wherever it is written.'
  right: Reorder to 1 + 4i. The real part is 1 and the imaginary part is 4.
- wrong: The imaginary part of 6 + i is 0, because no number is written in front of i.
  why: A bare i means 1·i, the same way x means 1·x. The 1 is hidden, not missing.
  right: "6 + i = 6 + 1i, so the imaginary part is 1. For 6 − i the imaginary part is −1."
```

## Tips

- Memory cue: real is the road, i is the elevator. The plain number moves you sideways, and the number on i moves you up or down.
- To read the imaginary part, cover the i with a finger. The number left showing beside your finger, with its sign, is the imaginary part.
- Check any plotted dot by reading it back: look straight down or up to the real axis for a, look straight across to the imaginary axis for b, and rebuild a + bi.
- An ordinary graph grid works as a complex plane. Read its x axis as the real axis and its y axis as the imaginary axis.
- Both parts are ordinary real numbers. The words real and imaginary are old names for the two directions, nothing more.
- Some books write Re(3 + 2i) = 3 for the real part and Im(3 + 2i) = 2 for the imaginary part, and use the letter z as the name of a complex number, as in z = 3 + 2i.
- When the imaginary part is a root, many people write the i in front, as in 2 + i√{3}, so the i cannot be mistaken for something under the root sign. The imaginary part is still the number multiplying i, here √{3}.

## Reminders

```quarry-remind
- skill: The imaginary unit
  text: i is the number whose square is −1, so i² = −1 and √{−16} = 4i.
- skill: Plotting a point (x, y)
  text: 'Start where the axes cross. Go x across (right for positive, left for negative), then y up or down: (2, −3) is 2 right, then 3 down.'
- skill: Subtracting is adding a negative
  text: "5 − 2 is the same as 5 + (−2), so 5 − 2i is the same as 5 + (−2)i."
- skill: A hidden 1
  text: x means 1·x, so i means 1·i and −i means (−1)·i.
- skill: Adding zero changes nothing
  text: "7 + 0 = 7, and 0 times anything is 0, so 7 + 0i = 7."
- skill: Dividing both sides of an equation
  text: 'Doing the same thing to both sides keeps an equation true: 2x = 8 becomes x = 4 after dividing both sides by 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: both parts positive'
  q: 'Name the real part and the imaginary part of 4 + 7i. In plain words: which number is the plain one, and which number is on the i?'
  steps:
  - do: Compare 4 + 7i with a + bi.
    because: 'The number is already in standard form: plain number first, i term second.'
  - do: Read a = 4.
    because: "4 is the piece with no i on it."
  - do: Read b = 7.
    because: "7 is the number multiplying i, and the imaginary part leaves the i off."
  a: |-
    Real part: 4
    Imaginary part: 7
  check: 'Put the parts back into the pattern: 4 + 7i. It matches the original number.'
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-1-both-parts-positive
- title: 'Rung 2: two minus signs'
  q: 'Name the real part and the imaginary part of −2 − 6i. In plain words: read the two numbers of the address, and keep each sign with its number.'
  steps:
  - do: 'Rewrite the subtraction as adding a negative: −2 − 6i = −2 + (−6)i.'
    because: The pattern a + bi has a plus sign in the middle, so the second minus sign goes with the 6.
  - do: Read a = −2.
    because: −2 is the plain number, and the first minus sign belongs to it.
  - do: Read b = −6.
    because: −6 is the number multiplying i.
  a: |-
    Real part: −2
    Imaginary part: −6
  check: 'Put the parts back: −2 + (−6)i = −2 − 6i, the original number. On the plane this is 2 left and 6 down, and both moves go in the negative directions, which agrees with two negative parts.'
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-2-two-minus-signs
- title: 'Rung 3: a missing piece'
  q: 'Write 9i and −5 in the form a + bi, and name the parts of each. In plain words: one piece of each address is not written, so find out what it is.'
  steps:
  - do: Write 9i as 0 + 9i.
    because: No plain number is written, and adding 0 changes nothing.
  - do: 'Read the parts of 9i: a = 0 and b = 9.'
    because: The plain number is 0 and the number on i is 9.
  - do: Write −5 as −5 + 0i.
    because: No i term is written, and 0 times i is 0, so adding 0i changes nothing.
  - do: 'Read the parts of −5: a = −5 and b = 0.'
    because: The plain number is −5 and the number on i is 0.
  a: "9i = 0 + 9i: real part 0, imaginary part 9\n−5 = −5 + 0i: real part −5, imaginary part 0"
  check: Look at the picture. The dot for 9i is on the vertical axis, where every real part is 0. The dot for −5 is on the horizontal axis, where every imaginary part is 0.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -10
      - 10
      yr:
      - -10
      - 10
      points:
      - - 0
        - 9
        - "9i"
      - - -5
        - 0
        - −5
    caption: The dot for 9i lies on the vertical axis and the dot for −5 lies on the horizontal axis.
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-3-a-missing-piece
- title: 'Rung 4: a root of a negative number first'
  q: 'Write 8 + √{−25} in the form a + bi, then name its parts. In plain words: turn the root into a number with i, then read the address.'
  steps:
  - do: 'Rewrite the root: √{−25} = √{25}·i = 5i.'
    because: The last lesson showed that the square root of a negative number is i times the square root of the positive number.
  - do: Write the number as 8 + 5i.
    because: Replacing √{−25} with 5i puts the number in standard form.
  - do: Read a = 8 and b = 5.
    because: "8 is the plain number and 5 is the number multiplying i."
  a: "8 + √{−25} = 8 + 5i\nReal part: 8\nImaginary part: 5"
  check: 'Square 5i to test the root: (5i)² = 25·i² = 25·(−1) = −25. So 5i is a square root of −25, and 8 + 5i is the same number as 8 + √{−25}.'
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-4-a-root-of-a-negative-number-first
- title: 'Rung 5: plotting in the upper left'
  q: 'Plot −4 + 3i in the complex plane. In plain words: find the address, then walk to it from the origin.'
  steps:
  - do: Read a = −4 and b = 3.
    because: −4 is the plain number and 3 is the number multiplying i.
  - do: Start at the origin and move 4 units to the left along the real axis.
    because: The real part is −4, and a negative real part means left.
  - do: From there move 3 units straight up and draw the dot.
    because: The imaginary part is 3, and a positive imaginary part means up.
  a: 'The dot is at the point (−4, 3): 4 units left of the origin and 3 units up.'
  check: Read the dot back. It is straight above −4 on the real axis and level with 3i on the imaginary axis, which rebuilds −4 + 3i.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -6
      - 6
      yr:
      - -6
      - 6
      points:
      - - -4
        - 3
        - −4 + 3i
      - - -4
        - 0
        - −4
      - - 0
        - 3
        - "3i"
    caption: The dot for −4 + 3i is straight above −4 on the horizontal axis and level with 3i on the vertical axis.
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-5-plotting-in-the-upper-left
- title: 'Rung 6: from a dot back to a number'
  q: 'The dot in the picture is 2 units to the left of the imaginary axis and 5 units below the real axis. Which complex number is it? In plain words: you have the address on the map, so write it as a + bi.'
  steps:
  - do: 'Read the sideways distance: 2 units left, so a = −2.'
    because: Left of the origin means a negative real part.
  - do: 'Read the up or down distance: 5 units down, so b = −5.'
    because: Below the real axis means a negative imaginary part.
  - do: 'Write the number: −2 + (−5)i = −2 − 5i.'
    because: Adding a negative is the same as subtracting, and the shorter form is the usual way to write it.
  a: −2 − 5i
  check: 'Plot −2 − 5i from scratch: from the origin go 2 left, then 5 down. You land on the same dot.'
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -6
      - 6
      yr:
      - -6
      - 6
      points:
      - - -2
        - -5
        - '?'
    caption: The unnamed dot sits 2 units left of the vertical axis and 5 units below the horizontal axis.
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-6-from-a-dot-back-to-a-number
- title: 'Rung 7: two numbers that are the same point'
  q: 'The letters x and y stand for real numbers, and 2x + 10i = 8 + 5yi. Find x and y. In plain words: the two sides are the same dot in the complex plane, so find the x and y that make both addresses agree.'
  steps:
  - do: 'Name the parts of the left side, 2x + 10i: real part 2x, imaginary part 10.'
    because: "2x has no i on it, and 10 is the number multiplying i."
  - do: 'Name the parts of the right side, 8 + 5yi: real part 8, imaginary part 5y.'
    because: "8 has no i on it, and 5y is what multiplies i."
  - do: 'Set the real parts equal: 2x = 8.'
    because: The same dot is the same distance across, so equal complex numbers have equal real parts.
  - do: 'Divide both sides by 2: x = 4. This finds the one value of x that puts both dots the same distance to the right.'
    because: Dividing both sides of an equation by the same nonzero number keeps it true.
  - do: 'Set the imaginary parts equal: 10 = 5y.'
    because: The same dot is the same height, so equal complex numbers have equal imaginary parts.
  - do: 'Divide both sides by 5: y = 2. This finds the one value of y that puts both dots at the same height.'
    because: Dividing both sides by the same nonzero number keeps the equation true.
  a: |-
    x = 4
    y = 2
  check: 'Plug both values back in. Left side: 2(4) + 10i = 8 + 10i. Right side: 8 + 5(2)i = 8 + 10i. Both sides are the point (8, 10).'
  id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/ladder/rung-7-two-numbers-that-are-the-same-point
```

## Flash cards

```quarry-flash
- id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/flash/what-is-the-imaginary-part-of
  q: What is the imaginary part of 6 − 5i?
  a: |-
    −5.
    It is the number multiplying i, with its sign and without the i.
    It is not −5i and it is not 5.
- id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/flash/where-is-the-dot-for-2
  q: Where is the dot for −2 + 3i in the complex plane?
  a: |-
    Start at the origin, like a street corner in a city.
    Go 2 units left along the real axis, because a = −2.
    Then go 3 units straight up, because b = 3.
    The dot is the point (−2, 3).
- id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/flash/the-number-4i-has-no-plain
  q: The number 4i has no plain number in it. What are its real part and its imaginary part?
  a: |-
    Fill the missing piece with 0: 4i is 0 + 4i.
    Real part: 0.
    Imaginary part: 4.
    The dot sits 4 units straight up from the origin.
- id: college-algebra/complex-numbers/a-complex-number-as-a-point-in-a-plane/flash/when-are-two-complex-numbers-equal
  q: When are two complex numbers equal?
  a: |-
    Only when both pieces match: the real parts are equal and the imaginary parts are equal.
    Two addresses name the same corner only when both numbers agree.
    So 3 + 2i and 2 + 3i are different numbers, at the points (3, 2) and (2, 3).
```

## What to keep

- What a test asks from this lesson: name the real part and the imaginary part, plot a + bi as the point (a, b), and read a number from a dot.
- The imaginary part is the number in front of i, without the i: for 6 − i it is −1.
- A lone i term such as 3i sits on the vertical axis, at the point (0, 3).
