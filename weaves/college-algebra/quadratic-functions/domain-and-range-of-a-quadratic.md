---
id: "08eaf3b5-7bed-5d6e-92a2-fb6ee13e878f"
slug: domain-and-range-of-a-quadratic
title: Domain and range of a quadratic
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Domain and range of a quadratic

## In plain words

**The big picture:** You will find every allowed input and every possible output. The vertex height and opening determine the outputs of an unrestricted quadratic. Use the vertex methods from the last lessons. Next, apply these limits to problems about largest and smallest amounts.

The **domain** is every input you may use. The **range** is every output you can reach. An unrestricted quadratic lets you move left or right without an endpoint. Its heights stop at the vertex: a bowl has a floor, and an upside-down bowl has a ceiling.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 2
  k: -3
  xr:
  - -3
  - 7
  yr:
  - -5
  - 10
  marks:
  - vertex
  - domain
  - range
caption: The shadow of the graph on the x-axis covers the whole axis, and its shadow on the y-axis starts at −3, the vertex's y-value, and goes up.
```

![The graph of y = (x − 2)² − 3 for x from −3 to 7, with the vertex, the domain and the range marked.](./assets/diagrams/domain-and-range-of-a-quadratic-picture-1.svg)

## Why it works

The domain is everything because the rule only multiplies and adds. It never divides by x or takes a root of x, so no input breaks it. For the range, use the vertex form f(x) = a(x − h)² + k. The square (x − h)² is never negative and equals 0 only at x = h. With a positive, a(x − h)² is 0 or more, so every output is k or more. With a negative, a(x − h)² is 0 or less, so every output is k or less. The square grows without limit, so the outputs never stop on the open side.

## The rule

For a quadratic function with vertex (h, k), written as f(x) = a(x − h)² + k or as f(x) = ax² + bx + c, with a ≠ 0:
Domain: (−∞, ∞), every real number.
If a > 0 (the parabola opens up): the range is [k, ∞), and k is the **minimum value**.
If a < 0 (the parabola opens down): the range is (−∞, k], and k is the **maximum value**.

## How to do it

1. Apply the unrestricted-domain rule to f(x) = −2x² + 12x − 5. No input restriction is given, and squaring, multiplying and adding allow every real input, so the domain is (−∞, ∞).
2. Use the earlier vertex shortcut h = [[−b|2a]]. Here a = −2 and b = 12, so h = [[−12|2 × (−2)]] = 3. This locates the input where the graph turns.
3. Use k = f(h) to find the turning height: k = f(3) = −2(3)² + 12(3) − 5 = 13. The vertex is (3, 13).
4. Apply the range rule for a < 0. Since a = −2, the graph opens down and every output is at most 13. Write y ≤ 13, or (−∞, 13], and name the maximum value as 13 at x = 3. If a were positive, the graph would open up, the range would be [k, ∞), and k would be the minimum value.
5. Check with vertex form: f(x) = −2(x − 3)² + 13. A square is never negative, so −2(x − 3)² is 0 or less, and the formula never exceeds 13. At x = 3 the square is 0, so 13 is reached. That verifies the bound and explains the closed bracket at 13.

## Table

```quarry-table
head:
- Sign of a
- Opens
- The vertex is
- Range
- Named value
rows:
- - a > 0
  - up
  - the lowest point
  - '[k, ∞)'
  - minimum value k
- - a < 0
  - down
  - the highest point
  - (−∞, k]
  - maximum value k
```

## Worked example

```quarry-example
title: Domain and range from the general form
q: Find the domain and the range of f(x) = −2x² + 12x − 5, and name its maximum value or minimum value.
steps:
- do: 'Write the domain: (−∞, ∞).'
  because: The rule squares x, multiplies and adds. Nothing divides by x and nothing takes a root of x, so every real number can go in.
- do: 'Name a, b and c: a = −2, b = 12, c = −5.'
  because: The function is in general form ax² + bx + c, so the three numbers are read off in order, with their signs.
- do: 'Find the x-value of the vertex: h = −[[b|2a]] = −[[12|2 · (−2)]] = −[[12|−4]] = 3.'
  because: This finds the one input where the parabola turns around. 12 ÷ (−4) = −3, and the minus sign in front turns −3 into 3.
- do: 'Plug 3 back in to get the y-value of the vertex: k = f(3) = −2(3)² + 12(3) − 5 = −2(9) + 36 − 5 = −18 + 36 − 5 = 13.'
  because: The vertex's y-value is the output at x = 3. Square first, 3² = 9, then multiply by −2. The vertex is (3, 13).
- do: 'Read the sign of a: a = −2 is negative, so the parabola opens down.'
  because: A negative a turns the parabola into a hill, so the vertex is the highest point on the graph.
- do: 'Write the range: (−∞, 13].'
  because: On a hill, every output is at the top or below it. The square bracket at 13 says 13 is reached, at x = 3. Infinity always gets a round bracket.
- do: 'Name the value: the maximum value is 13, and it happens at x = 3.'
  because: The maximum value is the largest output, which is the vertex's y-value when the parabola opens down. There is no minimum value, because the outputs fall forever.
a: |-
  Domain: (−∞, ∞)
  Range: (−∞, 13]
  Maximum value: 13, at x = 3
check: 'A second way: complete the square. −2x² + 12x − 5 = −2(x² − 6x) − 5 = −2((x − 3)² − 9) − 5 = −2(x − 3)² + 18 − 5 = −2(x − 3)² + 13. The vertex form shows k = 13 and a = −2, so the range is (−∞, 13] again. Spot check: f(2) = −8 + 24 − 5 = 11 and f(4) = −32 + 48 − 5 = 11, both below 13.'
visual:
  kind: graph
  params:
    fn: square
    a: -2
    h: 3
    k: 13
    xr:
    - -1
    - 7
    yr:
    - -8
    - 15
    marks:
    - vertex
    - range
    points:
    - - 3
      - 13
      - (3, 13)
    - - 2
      - 11
      - (2, 11)
    - - 4
      - 11
      - (4, 11)
    hlines:
    - 13
  caption: The graph touches the line y = 13 once, at the vertex, and every other point sits below that line.
id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/example
asks: Give every allowed input and output, and name the maximum or minimum value.
plan: Find the vertex from the coefficients. Use its height and the opening for the range; the unrestricted domain is all real numbers.
```

## The trap

Wrong: start the range at h. Right: use the vertex height k and include it.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Shine a light straight down onto the x-axis. The shadow of the parabola covers the whole axis, because its two arms keep spreading left and right forever. That shadow is the domain. Now shine the light sideways onto the y-axis. For this hill, the shadow starts at the height of the vertex, 4, and covers everything below it, and nothing above. That shadow is the range, (−∞, 4].
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 1
      k: 4
      xr:
      - -3
      - 5
      yr:
      - -6
      - 6
      marks:
      - vertex
      - domain
      - range
    caption: For a parabola that opens down, the shadow on the y-axis stops at the vertex's height and covers everything below it.
- label: As a story
  text: A skateboard ramp shaped like a U has a lowest point at the bottom. Your wheels can be at the bottom or at any height above it, but never below it, because no ramp is there. A quadratic function that opens up is a U-shaped ramp that never ends, so the heights it reaches are the bottom height and everything above. Turn the U over and it becomes an arch. The top of the arch is the highest point, and every height below the top is reached.
- label: With small numbers
  text: Look at the output row of the table for f(x) = x² + 1. The smallest output is 1, in the column under 0, and it shows up once. Every other output is bigger than 1 and shows up twice, once on each side of 0. No input gives an output below 1, because x² is never negative. So the range is [1, ∞). The inputs in the table are only a sample. Any other number, such as 100 or −2.5, could go in the input row too, which is why the domain is (−∞, ∞).
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - 10
      - 5
      - 2
      - 1
      - 2
      - 5
      - 10
      solve: 1
    caption: The output 1 appears once, under the input 0, and no output in the row is smaller.
- label: A rule of thumb
  text: 'Domain: always everything, with no work. Range: find k, then go the way the parabola opens. Opens up means k and up, written [k, ∞). Opens down means k and down, written (−∞, k]. The number h never appears in the range.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 2
      xr:
      - -4
      - 4
      yr:
      - -8
      - 8
      compare:
        fn: square
        a: -1
        h: 0
        k: -2
      marks:
      - vertex
    caption: The solid parabola opens up from height 2, so its range is [2, ∞), and the dashed one opens down from height −2, so its range is (−∞, −2].
- label: Why it must be true, with numbers
  text: 'Take f(x) = 2(x − 3)² + 5. Whatever x you choose, (x − 3)² is 0 or positive. Doubling it keeps it 0 or positive. Adding 5 lifts it to 5 or more. The output equals 5 only when the square is 0, which happens at x = 3. Can it reach a big height such as 55? That needs 2(x − 3)² = 50, so (x − 3)² = 25, and x = 8 works: f(8) = 2(25) + 5 = 55. Every height above 5 can be reached the same way, so the range is [5, ∞).'
```

## Ways to say and write it

```quarry-forms
words: 'For f(x) = (x − 2)² − 3, say: the domain is all real numbers, and the range is negative 3 or more.'
sentence: Every real number can be an input, and every output is greater than or equal to −3, the y-value of the vertex.
math:
- 'Domain: (−∞, ∞)'
- 'Domain: {x | x is a real number}'
- 'Range: y ≥ −3'
- 'Range: [−3, ∞)'
- 'Range: {y | y ≥ −3}'
- 'Minimum value: −3, at x = 2'
analogy: 'A valley whose floor is 3 feet below sea level: the ground is never lower than that, and it climbs forever on both sides.'
visual:
  kind: number_line
  params:
    lo: -3
    hi: null
    lo_closed: true
    hi_closed: false
    notation: true
  caption: 'The range drawn on a number line of y-values: a filled dot at −3, shaded to the right without end.'
```

## Going further

```quarry-parts
- title: A formula is given
  plain: 'What it asks: Find the range from vertex form or general form.'
  strategy:
    title: The plan
    steps:
    - In vertex form, read k outside the square.
    - In general form, find h as negative b divided by twice a, then evaluate f(h) for k.
    - Read the sign of a to choose a floor or ceiling.
    - Write the range including k.
    - State every real number as the domain unless inputs are restricted.
  tips:
  - 'Wrong: use c as the highest or lowest height. Right: c is the height at x = 0; k is the vertex height.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: -3
      xr:
      - -3
      - 7
      yr:
      - -5
      - 10
      marks:
      - vertex
      - domain
      - range
    caption: The shadow of the graph on the x-axis covers the whole axis, and its shadow on the y-axis starts at −3, the vertex's y-value, and goes up.
- title: A vertex and opening are given
  plain: 'What it asks: State the domain and range without a formula.'
  strategy:
    title: The plan
    steps:
    - Read k as the second vertex coordinate.
    - Opening up gives every height at least k; opening down gives every height at most k.
    - Include k, since the curve reaches its vertex.
    - For an unrestricted quadratic, allow every real input.
  tips:
  - 'Wrong: invent a formula before answering. Right: k and the opening already determine the range.'
  - 'Trick: the first vertex coordinate does not change the range.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: -4
      k: 8
      xr:
      - -9
      - 1
      yr:
      - -8
      - 18
      marks:
      - vertex
      points:
      - - -4
        - 8
        - (−4, 8)
    caption: The vertex sets the boundary height. The curve reaches every height at or below it.
- title: Is a height possible?
  plain: 'What it asks: Decide whether a proposed output belongs to the range.'
  strategy:
    title: The plan
    steps:
    - Find the vertex height and opening.
    - Write the allowed heights as an inequality.
    - Compare each proposed output with the endpoint, including equality.
  tips:
  - 'Wrong: compare the proposed output with h. Right: compare it with k.'
  visual:
    kind: number_line
    params:
      lo: 2
      hi: null
      lo_closed: true
      hi_closed: false
      notation: true
      marks:
      - - 1
        - not reached
      - - 3
        - reached at x = 0
    caption: For s(x) = 4x² + 4x + 3 the range is [2, ∞). On the line of outputs, 1 sits to the left of the filled dot at 2 and is outside the range, while 3 sits inside the shaded part.
```

## Common mistakes

```quarry-counter
- wrong: The range of f(x) = (x − 4)² + 6 is [4, ∞), because the vertex is at 4.
  why: "4 is h, the x-value of the vertex. It says where the parabola turns, left or right. The range is about heights, and the lowest height is the y-value, 6. An output of 4 would need (x − 4)² = −2, and a square is never negative."
  right: The vertex is (4, 6) and a = 1 is positive, so the range is [6, ∞).
- wrong: The range of f(x) = −(x − 1)² + 5 is [5, ∞), because the range starts at k.
  why: 'The minus sign in front makes a = −1, so the parabola opens down and 5 is the highest output, not the lowest. Test it: f(2) = −(1)² + 5 = 4, which is below 5.'
  right: The range is (−∞, 5], and 5 is the maximum value.
- wrong: The domain of f(x) = x² − 9 leaves out the inputs between −3 and 3, because the outputs there are negative.
  why: 'The domain is about which inputs can go in, not about whether the output is positive. A negative output is an output: f(1) = 1 − 9 = −8 is a fine answer.'
  right: The domain is (−∞, ∞). The negative outputs show up in the range, which is [−9, ∞).
- wrong: The range of f(x) = x² + 2 is (2, ∞), with a round bracket at 2.
  why: 'A round bracket says 2 is left out, but the vertex is a point on the graph: f(0) = 2. The output 2 is reached.'
  right: The range is [2, ∞). The square bracket goes at the vertex's y-value, and the round bracket goes at the infinity.
```

## Tips

- The range uses the vertical coordinate k. Include that endpoint.
- A parenthesis belongs at infinity because infinity is not a reachable endpoint.
- A restricted input interval needs its own endpoint check; the rule for all real inputs is not enough.

## Reminders

```quarry-remind
- skill: Domain and range
  text: The domain is the set of inputs you are allowed to put in. The range is the set of outputs that come out. For f(x) = x², the input 3 gives the output 9, and no input gives the output −9.
- skill: Interval notation
  text: A square bracket means the end number is included, and a round bracket means it is not. Infinity always gets a round bracket. [2, ∞) means 2 and every number larger than 2.
- skill: Which way a parabola opens
  text: The sign of a decides. y = 2x² opens up because 2 is positive. y = −2x² opens down because −2 is negative.
- skill: Finding the vertex from general form
  text: 'h = −[[b|2a]], then k = f(h). For x² − 6x + 1: h = −[[−6|2]] = 3, and k = 9 − 18 + 1 = −8, so the vertex is (3, −8).'
- skill: A square is never negative
  text: 'Squaring any real number gives 0 or a positive number: (−4)² = 16, 0² = 0, 4² = 16.'
- skill: Order of operations with a negative in front
  text: Square first, then multiply. In −2(3)², first 3² = 9, then −2 · 9 = −18. It is not (−6)² = 36.
- skill: Multiplying an inequality by a negative
  text: 'Multiplying both sides by a negative number flips the sign: 4 ≥ 0 becomes −8 ≤ 0 after multiplying by −2. That is why a negative a turns k or more into k or less.'
- skill: Squaring a negative fraction
  text: 'Square the top and the bottom, and the sign becomes positive: (−[[1|2]])² = [[1|4]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a parabola lifted straight up'
  q: Find the domain and range of f(x) = x² + 4.
  steps:
  - do: 'Write the domain: (−∞, ∞).'
    because: Any real number can be squared and have 4 added to it.
  - do: Read the vertex. f(x) = 1(x − 0)² + 4, so the vertex is (0, 4) and a = 1.
    because: x² + 4 is the graph of y = x² lifted 4 units. Nothing moved it sideways, so h = 0, and k = 4.
  - do: a = 1 is positive, so the parabola opens up. The range is [4, ∞).
    because: The vertex is the lowest point. x² is never below 0, so x² + 4 is never below 4.
  a: |-
    Domain: (−∞, ∞)
    Range: [4, ∞)
    Minimum value: 4, at x = 0
  check: 'Try some inputs: f(0) = 4, f(1) = 5, f(−1) = 5, f(3) = 13. No output is below 4, and 4 itself is reached.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 4
      xr:
      - -4
      - 4
      yr:
      - -1
      - 14
      marks:
      - vertex
      - range
    caption: The lowest point of the graph is at height 4, and the graph covers every height above it.
  id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/rung-1-a-parabola-lifted-straight-up
  asks: Find the allowed inputs and outputs.
  plan: Read or compute the vertex. Use the opening to decide which heights extend from its included endpoint.
- title: 'Rung 2: vertex form with a negative k'
  q: Find the domain and range of g(x) = (x − 2)² − 7.
  steps:
  - do: 'Write the domain: (−∞, ∞).'
    because: It is a quadratic function, so every real number can go in.
  - do: 'Read the vertex from the vertex form: h = 2 and k = −7, so the vertex is (2, −7).'
    because: In a(x − h)² + k, the number subtracted inside is h and the number added outside is k. Here −7 is added outside.
  - do: 'Read a: no number is written in front of the square, so a = 1. Positive, so the parabola opens up.'
    because: An unwritten number in front of a square is 1.
  - do: 'Write the range: [−7, ∞).'
    because: 'Opens up means k and up. The gotcha: the 2 from the vertex plays no part in the range.'
  a: |-
    Domain: (−∞, ∞)
    Range: [−7, ∞)
    Minimum value: −7, at x = 2
  check: g(2) = 0² − 7 = −7. g(0) = (−2)² − 7 = 4 − 7 = −3. g(5) = 3² − 7 = 2. Every output is −7 or more.
  id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/rung-2-vertex-form-with-a-negative-k
  asks: Find the allowed inputs and outputs.
  plan: Read or compute the vertex. Use the opening to decide which heights extend from its included endpoint.
- title: 'Rung 3: vertex form that opens down'
  q: Find the domain and range of p(x) = −3(x + 1)² + 5, and name its maximum value or minimum value.
  steps:
  - do: 'Write the domain: (−∞, ∞).'
    because: It is a quadratic function, so every real number can go in.
  - do: Rewrite x + 1 as x − (−1). Then h = −1 and k = 5, so the vertex is (−1, 5).
    because: Vertex form subtracts h inside the square, so a plus sign inside means h is negative. k is the 5 added outside.
  - do: Read a = −3. It is negative, so the parabola opens down.
    because: A negative number in front of the square flips the parabola into a hill.
  - do: 'Write the range: (−∞, 5].'
    because: Opens down means k and down. The square bracket goes at 5 because the vertex is on the graph.
  a: |-
    Domain: (−∞, ∞)
    Range: (−∞, 5]
    Maximum value: 5, at x = −1
  check: p(−1) = −3(0)² + 5 = 5. p(0) = −3(1)² + 5 = 2. p(−3) = −3(−2)² + 5 = −12 + 5 = −7. Every output is 5 or less.
  visual:
    kind: graph
    params:
      fn: square
      a: -3
      h: -1
      k: 5
      xr:
      - -4
      - 2
      yr:
      - -8
      - 7
      marks:
      - vertex
      - range
      points:
      - - -1
        - 5
        - (−1, 5)
      - - 0
        - 2
        - (0, 2)
    caption: The hill tops out at height 5, and every other point on it is lower.
  id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/rung-3-vertex-form-that-opens-down
  asks: Find the allowed inputs and outputs.
  plan: Read or compute the vertex. Use the opening to decide which heights extend from its included endpoint.
- title: 'Rung 4: general form, find the vertex first'
  q: Find the domain and range of q(x) = x² − 8x + 3, and name its maximum value or minimum value.
  steps:
  - do: 'Write the domain: (−∞, ∞).'
    because: It is a quadratic function, so every real number can go in.
  - do: Name a = 1, b = −8, c = 3.
    because: General form is ax² + bx + c. The sign in front of 8x belongs to b.
  - do: 'Find the x-value of the vertex: h = −[[b|2a]] = −[[−8|2 · 1]] = −[[−8|2]] = −(−4) = 4.'
    because: This finds the input where the parabola turns. −8 ÷ 2 = −4, and the minus sign in front turns −4 into 4.
  - do: 'Plug 4 back in: k = q(4) = 4² − 8(4) + 3 = 16 − 32 + 3 = −13.'
    because: The output at the turning input is the vertex's y-value. The vertex is (4, −13).
  - do: a = 1 is positive, so the parabola opens up. The range is [−13, ∞).
    because: Opens up means k and up, and the vertex is the lowest point.
  a: |-
    Domain: (−∞, ∞)
    Range: [−13, ∞)
    Minimum value: −13, at x = 4
  check: 'A second way: complete the square. x² − 8x + 3 = (x − 4)² − 16 + 3 = (x − 4)² − 13, which shows k = −13 again. Spot check: q(3) = 9 − 24 + 3 = −12 and q(5) = 25 − 40 + 3 = −12, both above −13.'
  id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/rung-4-general-form-find-the-vertex-first
  asks: Find the allowed inputs and outputs.
  plan: Read or compute the vertex. Use the opening to decide which heights extend from its included endpoint.
- title: 'Rung 5: a fraction for h, and asking whether a number is in the range'
  q: Find the domain and range of s(x) = 4x² + 4x + 3. Then decide whether 1 is in the range and whether 3 is in the range.
  steps:
  - do: 'Write the domain: (−∞, ∞).'
    because: It is a quadratic function, so every real number can go in.
  - do: Name a = 4, b = 4, c = 3, and find h = −[[b|2a]] = −[[4|2 · 4]] = −[[4|8]] = −[[1|2]].
    because: This finds the input where the parabola turns. [[4|8]] reduces to [[1|2]] when the top and bottom are both divided by 4.
  - do: 'Plug −[[1|2]] back in: k = 4(−[[1|2]])² + 4(−[[1|2]]) + 3 = 4 · [[1|4]] − 2 + 3 = 1 − 2 + 3 = 2.'
    because: Squaring −[[1|2]] gives [[1|4]], because a negative times a negative is positive. Then 4 · [[1|4]] = 1 and 4 · (−[[1|2]]) = −2. The vertex is (−[[1|2]], 2).
  - do: a = 4 is positive, so the parabola opens up. The range is [2, ∞).
    because: Opens up means k and up. The fraction in h does not appear in the range.
  - do: Is 1 in the range? No. 1 is less than 2, so it lies outside [2, ∞).
    because: The minimum value is 2, so no input can give an output as small as 1.
  - do: 'Is 3 in the range? Yes. 3 is greater than 2, so it lies inside [2, ∞). One input that gives it: s(0) = 0 + 0 + 3 = 3.'
    because: A parabola that opens up reaches every height at or above its vertex.
  a: |-
    Domain: (−∞, ∞)
    Range: [2, ∞)
    Minimum value: 2, at x = −[[1|2]]
    1 is not in the range
    3 is in the range
  check: 'A second way: complete the square. 4x² + 4x + 3 = 4(x² + x) + 3 = 4((x + [[1|2]])² − [[1|4]]) + 3 = 4(x + [[1|2]])² − 1 + 3 = 4(x + [[1|2]])² + 2, so k = 2 again. An output of 1 would need 4(x + [[1|2]])² = −1, and a square times 4 is never negative.'
  visual:
    kind: number_line
    params:
      lo: 2
      hi: null
      lo_closed: true
      hi_closed: false
      notation: true
      marks:
      - - 1
        - not reached
      - - 3
        - reached at x = 0
    caption: On the line of outputs, 1 sits to the left of the filled dot at 2 and is outside the range, while 3 sits inside the shaded part.
  id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/rung-5-a-fraction-for-h-and-asking-whether-a-number-is-in-the-range
  asks: Find the domain and range, then decide which given heights are possible.
  plan: Find the vertex and opening. Write the range as an inequality and compare each proposed height with its endpoint.
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/vertex-only-range-1
  title: 'Worked example: range without a formula'
  q: An unrestricted quadratic has vertex (−4, 8) and opens down. Find its domain and range.
  steps:
  - do: 'Domain: (−∞, ∞).'
    because: An unrestricted quadratic allows every real input. A drawing window does not cut off the function.
  - do: The boundary height is 8.
    because: Range describes outputs, so use the second coordinate of the vertex. Think of the highest or lowest floor reached.
  - do: 'Range: (−∞, 8].'
    because: Opening down puts outputs at or below the vertex; opening up puts them at or above it. Include the vertex with a square bracket.
  a: |-
    Domain: (−∞, ∞)
    Range: (−∞, 8]
  check: One function like this is f(x) = −(x + 4)² + 8. A square is never negative, so −(x + 4)² is at most 0 and f(x) is at most 8. It equals 8 at x = −4, the vertex. So 8 is in the range, and so is every height below it.
  hints:
  - Use the vertex height for the range boundary. Include that height and extend toward the opening.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: -4
      k: 8
      xr:
      - -9
      - 1
      yr:
      - -8
      - 18
      marks:
      - vertex
      points:
      - - -4
        - 8
        - (−4, 8)
    caption: The vertex sets the boundary height. The curve reaches every height at or below it.
  asks: State the domain and range from the vertex and opening.
  plan: Use every real input for the domain. Use the vertex height as the included floor or ceiling of the range.
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/vertex-only-range-2
  title: 'Practice 1: range without a formula'
  q: An unrestricted quadratic has vertex (6, −9) and opens up. Find its domain and range.
  steps:
  - do: 'Domain: (−∞, ∞).'
    because: An unrestricted quadratic allows every real input. A drawing window does not cut off the function.
  - do: The boundary height is −9.
    because: Range describes outputs, so use the second coordinate of the vertex. Think of the highest or lowest floor reached.
  - do: 'Range: [−9, ∞).'
    because: Opening down puts outputs at or below the vertex; opening up puts them at or above it. Include the vertex with a square bracket.
  a: |-
    Domain: (−∞, ∞)
    Range: [−9, ∞)
  check: One function like this is f(x) = (x − 6)² − 9. A square is never negative, so f(x) is at least −9. It equals −9 at x = 6, the vertex. So −9 is in the range, and so is every height above it.
  hints:
  - Use the vertex height for the range boundary. Include that height and extend toward the opening.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 6
      k: -9
      xr:
      - 1
      - 11
      yr:
      - -17
      - 10
      marks:
      - vertex
      points:
      - - 6
        - -9
        - (6, −9)
    caption: The vertex sets the boundary height. The curve reaches every height at or above it.
  asks: State the domain and range from the vertex and opening.
  plan: Use every real input for the domain. Use the vertex height as the included floor or ceiling of the range.
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/ladder/vertex-only-range-3
  title: 'Practice 2: range without a formula'
  q: An unrestricted quadratic has vertex (−7, −6) and opens down. Find its domain and range.
  steps:
  - do: 'Domain: (−∞, ∞).'
    because: An unrestricted quadratic allows every real input. A drawing window does not cut off the function.
  - do: The boundary height is −6.
    because: Range describes outputs, so use the second coordinate of the vertex. Think of the highest or lowest floor reached.
  - do: 'Range: (−∞, −6].'
    because: Opening down puts outputs at or below the vertex; opening up puts them at or above it. Include the vertex with a square bracket.
  a: |-
    Domain: (−∞, ∞)
    Range: (−∞, −6]
  check: One function like this is f(x) = −(x + 7)² − 6. A square is never negative, so −(x + 7)² is at most 0 and f(x) is at most −6. It equals −6 at x = −7, the vertex. So −6 is in the range, and so is every height below it.
  hints:
  - Use the vertex height for the range boundary. Include that height and extend toward the opening.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: -7
      k: -6
      xr:
      - -12
      - -2
      yr:
      - -14
      - 10
      marks:
      - vertex
      points:
      - - -7
        - -6
        - (−7, −6)
    caption: The vertex sets the boundary height. The curve reaches every height at or below it.
  asks: State the domain and range from the vertex and opening.
  plan: Use every real input for the domain. Use the vertex height as the included floor or ceiling of the range.
```

## Flash cards

```quarry-flash
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/flash/what-is-the-domain-of-every
  q: What is the domain of every quadratic function, and why?
  a: |-
    (−∞, ∞), every real number.
    The rule only multiplies and adds. It never divides by x or takes a root of x, so no input breaks it. Like a valley on a map: there is ground under you at every spot, east or west.
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/flash/f-x-x-1-2
  q: f(x) = −(x + 1)² + 8. What is the range, and is 8 a minimum value or a maximum value?
  a: |-
    Range: (−∞, 8].
    8 is the **maximum value**.
    The number in front of the square is −1, which is negative, so the parabola opens down like a hill. The hilltop is at height 8 and every other output is lower. Check: f(0) = −1 + 8 = 7, which is below 8.
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/flash/f-x-x2-6x
  q: f(x) = x² − 6x + 11. Find the range.
  a: |-
    Range: [2, ∞).
    h = −[[b|2a]] = −[[−6|2]] = 3.
    k = f(3) = 9 − 18 + 11 = 2.
    a = 1 is positive, so the parabola opens up like a valley and 2 is the **minimum value**.
- id: college-algebra/quadratic-functions/domain-and-range-of-a-quadratic/flash/a-parabola-opens-up-and-its
  q: A parabola opens up and its vertex is (7, −2). Is the range [7, ∞) or [−2, ∞)?
  a: |-
    [−2, ∞).
    The range is about heights, so it uses k, the second number of the vertex. The first number, 7, only says where the valley floor sits east to west. It says nothing about how low the ground gets.
```
