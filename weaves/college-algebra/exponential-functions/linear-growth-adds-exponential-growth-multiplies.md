---
id: "188bc4e5-0e24-54b7-a2c1-424551682345"
slug: linear-growth-adds-exponential-growth-multiplies
title: Linear growth adds, exponential growth multiplies
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Linear growth adds, exponential growth multiplies

## In plain words

Picture two jobs. The first pays $1 on day 1 and $1 more each day after, so you get $1, $2, $3, $4. The second pays 1 cent on day 1 and doubles it every day: 1, 2, 4, 8 cents. The first job **adds** the same amount at every step. The second **multiplies** by the same number at every step. Adding the same amount makes a straight line. Multiplying a positive starting amount by the same number greater than 1 makes a curve that starts slowly and then shoots up: by day 30 the doubling job pays more than five million dollars that single day. A positive quantity that is multiplied by the same number greater than 1 at every equal step grows **exponentially**; a factor between 0 and 1 makes it shrink, which is exponential decay.

## Picture

```quarry-visual
kind: graph
params:
  fn: exp
  base: 2
  xr:
  - -2
  - 5
  yr:
  - -1
  - 20
  compare:
    fn: line
    m: 2
    c: 1
caption: The line adds 2 at every step; the curve y = 2^{x} doubles at every step.
```

![The graph of y = 2^x for x from −2 to 5, solid, beside y = 2x + 1, dashed.](./assets/diagrams/linear-growth-adds-exponential-growth-multiplies-picture-1.svg)

## Why it works

Equal steps of adding give equal rises, which is what a straight line is: the slope stays the same. Equal steps of multiplying give equal ratios instead. After n steps of multiplying by b the starting amount has been multiplied by b, n times over, which is b^{n}. So the number of steps lands in the exponent, and the output changes by a bigger amount at each step when b is greater than 1.

## The rule

Equally spaced inputs: if the differences of the outputs are all the same, the listed points fit a linear function. If the outputs are not zero and their ratios (each one divided by the one before) are all the same positive number other than 1, the points fit an exponential function. For inputs 1 apart that ratio is the growth factor b; for inputs d apart it is b^{d}.

## How to do it

1. Check that the inputs go up in equal steps (0, 1, 2, 3 or 2, 4, 6, 8). Two points with different positive outputs fit both a line and an exponential function, so tell those apart with three or more points.
2. Subtract each output from the next one. If every difference is the same, the points fit a linear function.
3. If not, and no output is zero, divide each output by the one before it. If every ratio is the same positive number other than 1, the points fit an exponential function: for inputs 1 apart the ratio is b, and for inputs d apart it is b^{d}.
4. Otherwise (differences that change, and ratios that change, are negative or meet a zero output) the points fit neither kind.

## Worked example

```quarry-example
title: Which kind of table is it?
q: 'A table pairs x = 0, 1, 2, 3 with y = 6, 18, 54, 162. Do the listed points fit a linear function, an exponential function or neither? In plain words: does each step add the same amount, multiply by the same number, or neither?'
steps:
- do: 'Check the inputs: 0, 1, 2, 3 go up by 1 each time.'
  because: Differences and ratios only compare fairly when the inputs are equally spaced.
- do: 'Subtract: 18 − 6 = 12, 54 − 18 = 36, 162 − 54 = 108.'
  because: A linear function adds the same amount each step. 12, 36 and 108 are not the same, so it is not linear.
- do: 'Divide: 18 ÷ 6 = 3, 54 ÷ 18 = 3, 162 ÷ 54 = 3.'
  because: An exponential function multiplies by the same number each step. Every ratio is 3.
- do: 'Conclude: exponential, with growth factor b = 3.'
  because: The ratios are all equal, and the common ratio is the number each step multiplies by.
a: Exponential, with growth factor 3.
check: 'Start at 6 and multiply by 3 three times: 6 → 18 → 54 → 162. Every value of the table appears.'
id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/example
```

## The trap

Calling a table exponential because its outputs grow fast. Fast growth alone does not decide it: at x = 0, 1, 2, 3, 4 the outputs y = 1, 4, 9, 16, 25 grow fast but its ratios 4, 2.25, [[16|9]] ≈ 1.78 and [[25|16]] ≈ 1.56 change, so it is not exponential. Test the ratios.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'Linear: 5, 8, 11, 14, 17. Each output minus the one before is 3, every time. Exponential: 5, 10, 20, 40, 80. Each output divided by the one before is 2, every time. Subtract to test for linear; divide to test for exponential.'
  visual:
    kind: fntable
    params:
      in: x
      out: "y"
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 5
      - 10
      - 20
      - 40
      - 80
    caption: 'Down the row the outputs double: 10 ÷ 5 = 2, 20 ÷ 10 = 2, 40 ÷ 20 = 2.'
- label: As a story
  text: 'A rumor: you tell 2 friends, each of them tells 2 more, and each of those tells 2 more. The number who hear it at each round is 2, 4, 8, 16. Nobody adds a fixed crowd each round; each round multiplies the last one by 2. That is why rumors, savings with interest and populations can grow so fast.'
- label: As a picture
  text: Draw both on one grid. The line y = 2x + 1 climbs the same height for every step across. The curve y = 2^{x} climbs a little at first, then more, then much more, because each new height is twice the last one. However steep the line is, the doubling curve passes it in the end.
  visual:
    kind: graph
    params:
      fn: exp
      base: 2
      xr:
      - -2
      - 5
      yr:
      - -1
      - 20
      compare:
        fn: line
        m: 2
        c: 1
    caption: The line y = 2x + 1 (dashed) rises by 2 at every step; the curve y = 2^{x} (solid) doubles at every step and passes the line between x = 2 and x = 3.
- label: Why it must be true
  text: 'If every step adds d, then after n steps you have added d n times: start + n·d, a line with slope d. If every step multiplies by b, then after n steps you have multiplied by b n times: start · b · b ⋯ b = start · b^{n}. The count of steps sits in the exponent. That is where the name exponential comes from.'
```

## Common mistakes

```quarry-counter
- wrong: At x = 0, 1, 2, 3 the outputs y = 2, 4, 6, 8 double, so it is exponential.
  why: 'Only the first step doubles: 4 ÷ 2 = 2 but 6 ÷ 4 = 1.5. Each step adds 2, so the function is linear.'
  right: Linear, slope 2.
- wrong: Comparing ratios on a table whose inputs are 0, 1, 3, 4.
  why: The steps are 1, 2 and 1, so the ratios measure different amounts of change and cannot be compared.
  right: Use equally spaced inputs, or compare the ratio per step of 1.
```

## Tips

- Subtract for linear, divide for exponential.
- With a positive start, a ratio above 1 is growth and a ratio between 0 and 1 is decay.
- When the inputs jump by more than 1, the ratio belongs to the jump, not to a step of 1.

## Reminders

```quarry-remind
- skill: Dividing to compare
  text: 'a ÷ b asks how many times b fits into a: 54 ÷ 18 = 3 because 3 · 18 = 54.'
- skill: Repeated multiplication as a power
  text: "2 · 2 · 2 · 2 = 2⁴ = 16: the exponent counts how many 2s are multiplied."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a table that adds'
  q: x = 0, 1, 2, 3 and y = 4, 7, 10, 13. Linear, exponential or neither?
  steps:
  - do: 'Subtract: 7 − 4 = 3, 10 − 7 = 3, 13 − 10 = 3.'
    because: Every difference is 3, so each step adds 3.
  - do: 'Conclude: linear.'
    because: Equal differences over equal steps make a line, here with slope 3.
  a: Linear
  check: "4 + 3x gives 4, 7, 10 and 13 at x = 0, 1, 2 and 3: every value of the table."
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/ladder/rung-1-a-table-that-adds
- title: 'Rung 2: a table that halves'
  q: x = 0, 1, 2, 3 and y = 64, 32, 16, 8. Linear, exponential or neither?
  steps:
  - do: 'Subtract: 32 − 64 = −32, 16 − 32 = −16, 8 − 16 = −8.'
    because: The differences change, so the function is not linear.
  - do: 'Divide: 32 ÷ 64 = [[1|2]], 16 ÷ 32 = [[1|2]], 8 ÷ 16 = [[1|2]].'
    because: 'Every ratio is [[1|2]]: each step multiplies by one half.'
  - do: 'Conclude: exponential with b = [[1|2]].'
    because: 'With a positive start, a common ratio between 0 and 1 means the quantity shrinks: exponential decay.'
  a: Exponential
  check: 'Halve 64 three times: 64 → 32 → 16 → 8, every value of the table.'
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/ladder/rung-2-a-table-that-halves
- title: 'Rung 3: neither'
  q: x = 0, 1, 2, 3 and y = 1, 2, 5, 10. Linear, exponential or neither?
  steps:
  - do: 'Subtract: 2 − 1 = 1, 5 − 2 = 3, 10 − 5 = 5.'
    because: The differences are not equal, so not linear.
  - do: 'Divide: 2 ÷ 1 = 2, 5 ÷ 2 = 2.5, 10 ÷ 5 = 2.'
    because: The ratios are not equal either, so not exponential.
  - do: 'Conclude: neither.'
    because: Over equally spaced inputs, a table is linear or exponential only when its differences or its ratios stay the same at every step.
  a: Neither
  check: The line through the first two points, y = 1 + x, gives 3 at x = 2, and the exponential through them, y = 2^{x}, gives 4; the table gives 5, so neither fits all four points.
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/ladder/rung-3-neither
- title: 'Rung 4: inputs that jump by 2'
  q: x = 0, 2, 4, 6 and y = 3, 12, 48, 192. Exponential? What does the function multiply by when x goes up by 1?
  steps:
  - do: 'Divide: 12 ÷ 3 = 4, 48 ÷ 12 = 4, 192 ÷ 48 = 4.'
    because: The inputs go up by 2 each time, and every ratio over those equal steps is 4, so the table is exponential.
  - do: One step of 2 multiplies by 4, so one step of 1 multiplies by a number b with b · b = 4.
    because: Two steps of 1 make one step of 2, and multiplying by b twice is multiplying by b².
  - do: b² = 4 and b is positive, so b = 2.
    because: A growth factor is positive, so the root −2 is not used.
  a: |-
    Exponential
    b = 2
  check: "3 · 2^{x} gives 3, 12, 48 and 192 at x = 0, 2, 4 and 6: every value of the table."
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/ladder/rung-4-inputs-that-jump-by-2
```

## Flash cards

```quarry-flash
- q: How do you tell from a table whether a function is exponential?
  a: With equally spaced inputs, divide each output by the one before it. If the outputs are not zero and every ratio is the same positive number other than 1, the points fit an exponential function.
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/flash/how-do-you-tell-from-a
- q: Linear growth adds the same amount each step. What does exponential growth do each step?
  a: It multiplies by the same number each step.
  id: college-algebra/exponential-functions/linear-growth-adds-exponential-growth-multiplies/flash/linear-growth-adds-the-same-amount
```
