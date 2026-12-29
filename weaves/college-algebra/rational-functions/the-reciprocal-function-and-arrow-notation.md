---
id: "2c44ada9-a5c6-58e9-8d17-4b719a4ad050"
slug: the-reciprocal-function-and-arrow-notation
title: The reciprocal function and arrow notation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The reciprocal function and arrow notation

## In plain words

Picture a trip of 1 mile. Travel at x miles per hour and the trip takes 1 ÷ x hours. At 2 miles per hour it takes [[1|2]] hour. At 100 miles per hour it takes [[1|100]] hour: tiny, but never zero. Now slow down. At [[1|2]] mile per hour it takes 2 hours. At [[1|100]] mile per hour it takes 100 hours. At 0 miles per hour you never arrive, so there is no answer at all. The rule "give back 1 divided by the input" is the reciprocal function, f(x) = [[1|x]]. Arrow notation is shorthand for sentences such as "as the speed shrinks toward 0, the time grows without end."

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  xr:
  - -5
  - 5
  yr:
  - -5
  - 5
  marks:
  - asymptotes
  points:
  - - 1
    - 1
    - (1, 1)
  - - -1
    - -1
    - (−1, −1)
caption: 'Each branch runs alongside both axes without touching them: steep beside the y-axis, flat beside the x-axis.'
```

![The graph of y = 1/x for x from −5 to 5, with the asymptotes marked.](./assets/diagrams/the-reciprocal-function-and-arrow-notation-picture-1.svg)

## Why it works

Dividing 1 by a number asks how many pieces of that size fit into 1. One hundred pieces of size [[1|100]] fit, so 1 ÷ [[1|100]] = 100. Shrink the piece and more fit. Dividing 1 by a large number cuts 1 into many parts: each part is tiny, yet never nothing, because 0 times any count is 0, never 1. That same fact rules out x = 0: no number times 0 gives 1. A negative input gives the same size with a minus sign. These are trends, not single values, so they get their own shorthand: arrow notation.

## The rule

The reciprocal function is f(x) = [[1|x]]. Its domain and its range are both (−∞, 0) ∪ (0, ∞): every real number except 0. Near zero: as x → 0^{+}, f(x) → ∞, and as x → 0^{−}, f(x) → −∞. Far away: as x → ∞, f(x) → 0, and as x → −∞, f(x) → 0. In arrow notation the arrow reads "approaches" or "goes to", a raised + means from the right, and a raised − means from the left.

## How to do it

1. Cross out x = 0. The division 1 ÷ 0 has no value, so the graph has no point on the y-axis.
2. Plot three anchor points on the right: ([[1|2]], 2), (1, 1) and (2, [[1|2]]).
3. Plot the matching points on the left by switching both signs: (−[[1|2]], −2), (−1, −1) and (−2, −[[1|2]]). A negative input gives the same size of output with a minus sign.
4. Near zero, test inputs closer and closer to 0 from each side. From the right the outputs climb without bound. From the left they drop without bound.
5. Far away, test inputs of larger and larger size. The outputs close in on 0, from above on the right and from below on the left.
6. Draw two separate smooth branches, one in Quadrant I and one in Quadrant III. Do not join them across x = 0.
7. Write each trend in arrow notation: first where x heads, then where f(x) heads.

## Table

```quarry-table
head:
- Symbol
- Say it
- What it means
rows:
- - x → 0^{+}
  - x approaches 0 from the right
  - 'The inputs are positive and closing in on 0: 0.1, 0.01, 0.001.'
- - x → 0^{−}
  - x approaches 0 from the left
  - 'The inputs are negative and closing in on 0: −0.1, −0.01, −0.001.'
- - x → a^{+}
  - x approaches a from the right
  - The same idea at any number a. For a = 2 the inputs are 2.1, 2.01, 2.001.
- - x → a^{−}
  - x approaches a from the left
  - For a = 2 the inputs are 1.9, 1.99, 1.999.
- - x → ∞
  - x goes to infinity
  - 'The inputs grow without bound: 10, 100, 1000.'
- - x → −∞
  - x goes to negative infinity
  - 'The inputs fall without bound: −10, −100, −1000.'
- - f(x) → ∞
  - f of x goes to infinity
  - The outputs grow past every number. The graph climbs off the top of the picture.
- - f(x) → −∞
  - f of x goes to negative infinity
  - The outputs fall below every number. The graph drops off the bottom of the picture.
- - f(x) → 0
  - f of x approaches 0
  - The outputs close in on 0. The graph flattens toward the x-axis.
```

## Worked example

```quarry-example
title: From a table to a sketch to four arrow statements
q: 'Sketch the graph of f(x) = [[1|x]] and write, in arrow notation, what it does near zero and far away. In plain words: find enough points to draw the curve, then say where the outputs head as the inputs slide toward 0 from each side and as they run off to the right and to the left.'
visuals:
- kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -0.1
    - -0.01
    - -0.001
    - 0.001
    - 0.01
    - 0.1
    "y":
    - -10
    - -100
    - -1000
    - 1000
    - 100
    - 10
  caption: 'Near zero: the closer the input is to 0, the larger the size of the output, negative on the left and positive on the right.'
- kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -1000
    - -100
    - -10
    - 10
    - 100
    - 1000
    "y":
    - -0.001
    - -0.01
    - -0.1
    - 0.1
    - 0.01
    - 0.001
  caption: 'Far away: the farther the input is from 0, the closer the output is to 0.'
- kind: graph
  params:
    fn: recip
    xr:
    - -4
    - 4
    yr:
    - -4
    - 4
    marks:
    - asymptotes
    points:
    - - 0.5
      - 2
      - (0.5, 2)
    - - 1
      - 1
      - (1, 1)
    - - 2
      - 0.5
      - (2, 0.5)
    - - -0.5
      - -2
      - (−0.5, −2)
    - - -1
      - -1
      - (−1, −1)
    - - -2
      - -0.5
      - (−2, −0.5)
  caption: 'Six anchor points, three on each branch, with 0.5 standing for [[1|2]]: the two branches never meet.'
steps:
- do: 'Try the input 0: f(0) would be 1 ÷ 0, which has no value. Leave x = 0 out and put no point on the y-axis.'
  because: No number times 0 gives 1, so the division has no answer. This step finds the one input the function refuses, so we know where the graph breaks.
- do: 'Compute three points on the right: f([[1|2]]) = 2, f(1) = 1, f(2) = [[1|2]]. Plot ([[1|2]], 2), (1, 1) and (2, [[1|2]]).'
  because: Dividing 1 by [[1|2]] means multiplying 1 by the flip, 2. Dividing 1 by 1 gives 1. Dividing 1 by 2 gives [[1|2]].
- do: 'Compute three points on the left: f(−[[1|2]]) = −2, f(−1) = −1, f(−2) = −[[1|2]]. Plot (−[[1|2]], −2), (−1, −1) and (−2, −[[1|2]]).'
  because: A positive divided by a negative is negative, so each output keeps its size and takes a minus sign.
- do: 'Slide toward 0 from the right. In the first table, the columns under 0.1, 0.01 and 0.001 hold 10, 100 and 1000. Write: as x → 0^{+}, f(x) → ∞.'
  because: The outputs grow past every number, and the raised + records that the inputs came in from the right.
- do: 'Slide toward 0 from the left. In the first table, the columns under −0.1, −0.01 and −0.001 hold −10, −100 and −1000. Write: as x → 0^{−}, f(x) → −∞.'
  because: The outputs fall below every number, and the raised − records that the inputs came in from the left.
- do: 'Run far to the right. In the second table, the columns under 10, 100 and 1000 hold 0.1, 0.01 and 0.001. Write: as x → ∞, f(x) → 0.'
  because: The outputs close in on 0 and stay positive.
- do: 'Run far to the left. In the second table, the columns under −10, −100 and −1000 hold −0.1, −0.01 and −0.001. Write: as x → −∞, f(x) → 0.'
  because: The outputs close in on 0 and stay negative.
- do: Join the three right points with one smooth curve that climbs steeply beside the y-axis and flattens toward the x-axis. Draw a second, separate curve through the three left points. Do not connect the two curves across x = 0.
  because: There is no point at x = 0, and the outputs head in opposite directions on the two sides, so nothing joins the branches.
a: |-
  Two separate branches: one in Quadrant I through ([[1|2]], 2), (1, 1), (2, [[1|2]]) and one in Quadrant III through (−[[1|2]], −2), (−1, −1), (−2, −[[1|2]]).
  As x → 0^{+}, f(x) → ∞.
  As x → 0^{−}, f(x) → −∞.
  As x → ∞, f(x) → 0.
  As x → −∞, f(x) → 0.
check: 'A second way: every point on this graph must satisfy x × y = 1, because y is 1 divided by x. Test the six plotted points: [[1|2]] × 2 = 1, 1 × 1 = 1, 2 × [[1|2]] = 1, (−[[1|2]]) × (−2) = 1, (−1) × (−1) = 1, (−2) × (−[[1|2]]) = 1. All six pass. The same product explains the arrows: when x is tiny, y must be huge to keep the product at 1, and when x is huge, y must be tiny. The product is positive, so x and y share a sign, which puts the branches in Quadrants I and III.'
id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/example
```

## The trap

The most common mistake is running the two behaviors together: thinking a small input gives a small output, or writing "as x → 0, f(x) → 0". It is the reverse. Inputs near 0 give outputs far from 0, and inputs far from 0 give outputs near 0. Before you write any arrow statement, plug in one test number, such as 0.01 or 1000, and look at both the size and the sign of the answer.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'The graph has two separate curves, called branches. The right branch lives in Quadrant I: it comes down from the top of the picture beside the y-axis, passes through (1, 1), and flattens toward the x-axis. The left branch lives in Quadrant III and is the same curve after a half turn about the origin: far to the left it hugs the x-axis from underneath, and beside the y-axis it plunges downward. Neither branch touches either axis.'
  visual:
    kind: graph
    params:
      fn: recip
      xr:
      - -5
      - 5
      yr:
      - -5
      - 5
      marks:
      - asymptotes
      - domain
      - range
    caption: 'Two branches in opposite corners, and a gap at 0 in the shadow on each axis: no input is 0 and no output is 0.'
- label: As a story
  text: 'Share one pizza equally among x people. Each person gets [[1|x]] of it. With 2 people each gets [[1|2]]. With 4, each gets [[1|4]]. With 8, each gets [[1|8]]. With a thousand, each gets a crumb, yet never nothing. That is the far away behavior. Now turn the question around: how many slices of size x can you cut from one pizza? Slices of size [[1|8]] give 8 slices. Slices of size [[1|100]] give 100 slices. The smaller the slice, the larger the count, with no top. That is the behavior near zero.'
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 1
        - 2
      - - 1
        - 4
      - - 1
        - 8
    caption: As the bottom number doubles, one share of the bar gets smaller but never disappears.
- label: With small numbers
  text: 'Start at the middle column of the table, where the input 1 gives the output 1. Moving left, the inputs shrink toward 0 and the outputs grow. Moving right, the inputs grow and the outputs shrink toward 0. The two rows hold the same numbers in opposite order: the reciprocal trades small for large and large for small.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0.001
      - 0.01
      - 0.1
      - 1
      - 10
      - 100
      - 1000
      "y":
      - 1000
      - 100
      - 10
      - 1
      - 0.1
      - 0.01
      - 0.001
      eval:
      - 1
    caption: From the highlighted column outward, the input row and the output row run in opposite directions.
- label: Rule of thumb
  text: 'Small bottom, big answer. Big bottom, small answer. Zero bottom, no answer. And the sign tags along: a positive input gives a positive output, a negative input gives a negative output.'
- label: Why it must be true
  text: 'Multiply any input by its output and you get 1, because x × [[1|x]] = 1. Two numbers whose product is 1 are locked together. If one is tiny, the other must be huge: 0.001 × 1000 = 1. If one is huge, the other must be tiny: 1000 × 0.001 = 1. Neither can be 0, because 0 times anything is 0, not 1. That is why the graph has no point at x = 0 and no point at height 0. And since the product is positive, the two numbers always share a sign.'
  visual:
    kind: divzero
    params:
      "n": 6
    caption: Sharing among 3, 2 and 1 groups works, but sharing among 0 groups has no answer, which is why x = 0 gets no point.
```

## Ways to say and write it

```quarry-forms
words: As x approaches zero from the right, f of x goes to infinity.
sentence: When the inputs are positive numbers closer and closer to 0, the outputs of f grow larger than any number you can name.
math:
- f(x) = [[1|x]], x ≠ 0
- as x → 0^{+}, f(x) → ∞
- as x → 0^{−}, f(x) → −∞
- as x → ∞, f(x) → 0
- as x → −∞, f(x) → 0
analogy: 'A car creeping toward a stop: as its speed nears 0, the time to cover the next mile grows without end.'
visual:
  kind: graph
  params:
    fn: recip
    xr:
    - -4
    - 4
    yr:
    - -6
    - 6
    marks:
    - asymptotes
    points:
    - - 1
      - 1
      - (1, 1)
    - - 0.5
      - 2
      - (0.5, 2)
    - - 0.25
      - 4
      - (0.25, 4)
  caption: 'Follow the three marked points leftward toward the y-axis: each step closer to x = 0 lifts the curve higher.'
```

## Strategy

```quarry-strategy
title: Describing behavior in arrow notation
steps:
- 'Pick the place to study: beside a break in the graph (for [[1|x]], the break is at x = 0) or far out to the right or left.'
- Choose inputs that march toward that place from one side, such as 0.1, 0.01, 0.001 for the right side of 0, or 10, 100, 1000 for far to the right.
- Compute the output for each input and put the pairs in a table.
- 'Read the trend in the output row: growing without bound, falling without bound, or closing in on one number.'
- 'Write the sentence in two halves: as x → (where the inputs head), f(x) → (where the outputs head).'
- Repeat for the other side of the break and for the other far direction. Each one gets its own statement.
flow:
- ask: Are the inputs closing in on one number a?
  "yes": 'Name the side: x → a^{+} from the right, x → a^{−} from the left.'
  "no": 'The inputs are running off: write x → ∞ to the right or x → −∞ to the left.'
- ask: Do the outputs grow past every number?
  "yes": Write f(x) → ∞.
  "no": Go on.
- ask: Do the outputs fall below every number?
  "yes": Write f(x) → −∞.
  "no": Go on.
- ask: Do the outputs close in on one number?
  "yes": Write f(x) → that number. For [[1|x]] far away, the number is 0.
  "no": Take more inputs, closer in or farther out, until a trend shows.
```

## Going further

```quarry-parts
- title: 'Near zero: the graph shoots up or down'
  plain: 'Stand beside zero on the number line and take smaller and smaller steps toward it. On the right side, the table shows what happens: each input closer to 0 gives a larger output, and the outputs pass any number you name. On the left side the inputs are negative, so the outputs are negative too, and they fall below any number you name. It is the 1 mile trip at a crawl: the slower you go, the longer it takes, with no limit.'
  facts:
  - 'From the right: as x → 0^{+}, f(x) → ∞.'
  - 'From the left: as x → 0^{−}, f(x) → −∞.'
  - At x = 0 itself there is no output and no point on the graph.
  - 'The y-axis, which is the line x = 0, is the vertical asymptote of this graph: an up and down line that the curve runs alongside, closer and closer, while the outputs shoot off.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1
      - 0.5
      - 0.1
      - 0.01
      - 0.001
      "y":
      - 1
      - 2
      - 10
      - 100
      - 1000
    caption: Reading left to right, the inputs close in on 0 from the right and the outputs grow without bound.
  example:
    title: From the left side of zero
    q: 'What does f(x) = [[1|x]] do as x approaches 0 from the left? In plain words: the inputs are negative numbers sliding toward 0. Find where the outputs head.'
    visual:
      kind: fntable
      params:
        in: x
        out: f(x)
        x:
        - -1
        - -0.5
        - -0.1
        - -0.01
        - -0.001
        "y":
        - -1
        - -2
        - -10
        - -100
        - -1000
      caption: The inputs creep toward 0 from the left while the outputs fall lower and lower.
    steps:
    - do: 'Choose inputs left of 0 that close in on it: −1, −0.5, −0.1, −0.01, −0.001. They are the top row of the table.'
      because: From the left means through numbers less than 0. Each number in the list is nearer to 0 than the one before it.
    - do: Divide 1 by each input. In the column under −0.1 the output is −10, under −0.01 it is −100, and under −0.001 it is −1000.
      because: "1 ÷ 0.01 = 100, since 0.01 is [[1|100]] and dividing by a fraction multiplies by its flip. A positive divided by a negative is negative."
    - do: Read the trend along the bottom row. The outputs fall lower at every step, with no floor.
      because: Each step toward 0 makes the size of the output larger, and the sign stays negative.
    - do: 'Write it in arrow notation: as x → 0^{−}, f(x) → −∞.'
      because: The first half says where the inputs head. The second half says where the outputs head.
    a: As x → 0^{−}, f(x) → −∞.
    check: 'Multiply an input by its output: (−0.001) × (−1000) = 1, so the last column is right. Take one more step in: f(−0.0001) = −10,000, which continues the fall.'
    id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/parts/near-zero-the-graph-shoots-up-or-down/example
  counter:
  - wrong: −0.01 is farther left than −0.1, so the list −0.1, −0.01, −0.001 walks away from 0.
    why: −0.01 is one hundredth below 0 and −0.1 is one tenth below 0. One hundredth is the shorter distance.
    right: −0.01 sits between −0.1 and 0. The list −0.1, −0.01, −0.001 marches toward 0 from the left.
  tips:
  - To test the right side of 0, plug in 0.01. To test the left side, plug in −0.01. The sign of the output tells you whether the graph goes up or down.
- title: 'Far away: the graph flattens toward the x-axis'
  plain: 'Now walk far out along the number line. The table shows the right side: as the inputs grow by tens, the outputs shrink by tens. They close in on 0 and never get there. Far to the left the inputs are large negative numbers, and the outputs are small negative numbers, closing in on 0 from underneath. It is the 1 mile trip at higher and higher speeds: the time shrinks toward nothing, yet some time always passes.'
  facts:
  - 'To the right: as x → ∞, f(x) → 0. The outputs stay positive, so the curve sits above the x-axis.'
  - 'To the left: as x → −∞, f(x) → 0. The outputs stay negative, so the curve sits below the x-axis.'
  - No input gives the output 0, because 1 divided by a number is never 0.
  - 'The x-axis, which is the line y = 0, is the horizontal asymptote of this graph: a level line that the curve settles toward far to the right and far to the left.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1
      - 10
      - 100
      - 1000
      "y":
      - 1
      - 0.1
      - 0.01
      - 0.001
    caption: Each input is ten times the one before it, and each output is one tenth of the one before it.
  example:
    title: Far out to the left
    q: 'What does f(x) = [[1|x]] do as x goes to negative infinity? In plain words: the inputs are negative numbers of larger and larger size. Find where the outputs head.'
    visual:
      kind: fntable
      params:
        in: x
        out: f(x)
        x:
        - -1
        - -10
        - -100
        - -1000
        "y":
        - -1
        - -0.1
        - -0.01
        - -0.001
      caption: The inputs run off to the left while the outputs close in on 0 from below.
    steps:
    - do: 'Choose inputs running off to the left: −1, −10, −100, −1000. They are the top row of the table.'
      because: Going to negative infinity means falling below every number, so each input is ten times farther left than the one before.
    - do: Divide 1 by each input. Under −10 the output is −0.1, under −100 it is −0.01, and under −1000 it is −0.001.
      because: "1 ÷ 100 = 0.01, and a positive divided by a negative is negative."
    - do: Read the trend along the bottom row. The outputs get smaller in size at every step and stay negative.
      because: Cutting 1 into more parts makes each part smaller. The minus sign comes along from the input.
    - do: 'Write it in arrow notation: as x → −∞, f(x) → 0.'
      because: The outputs close in on 0, so 0 goes after the second arrow.
    a: As x → −∞, f(x) → 0.
    check: 'Multiply an input by its output: (−1000) × (−0.001) = 1, so the last column is right. Take one more step out: f(−10,000) = −0.0001, which is closer to 0 and still not 0.'
    id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/parts/far-away-the-graph-flattens-toward-the-x-axis/example
  counter:
  - wrong: Far enough out, the graph lands on the x-axis and stays there.
    why: Landing on the x-axis would mean [[1|x]] = 0 for some x, and then 1 = 0 × x = 0, which is false.
    right: The curve gets as close to the x-axis as you like and never touches it.
  tips:
  - To test far right, plug in 1000. To test far left, plug in −1000. A tiny positive answer means the curve is above the x-axis, a tiny negative answer means it is below.
```

## Common mistakes

```quarry-counter
- wrong: f(0) = 0, because 1 divided by nothing is nothing.
  why: "1 ÷ 0 asks for a number that gives 1 when multiplied by 0. Every number times 0 is 0, so no such number exists."
  right: f(0) has no value. The graph has no point at x = 0 and breaks into two branches there.
- wrong: As x → ∞, f(x) → 0 means the output equals 0 once x is big enough.
  why: 'If [[1|x]] were 0, then 1 would equal 0 × x, which is 0. That is false. At x = 1,000,000 the output is 0.000001: small, and still positive.'
  right: The outputs come as close to 0 as you like and never reach it. The arrow means approaches, not equals.
- wrong: Writing "as x → 0, f(x) → ∞" with no side named.
  why: The two sides disagree. From the right, f(0.001) = 1000. From the left, f(−0.001) = −1000.
  right: 'Name the side every time: as x → 0^{+}, f(x) → ∞, and as x → 0^{−}, f(x) → −∞.'
- wrong: Reading 0^{−} as "negative zero" or as 0 raised to a power, or reading x → 0^{−} as "x goes far into the negatives".
  why: The raised sign is a direction marker, not a sign on the number and not an exponent. Going far into the negatives is written x → −∞.
  right: x → 0^{−} means the inputs come toward 0 through numbers less than 0, such as −0.1, −0.01, −0.001.
- wrong: Every function with x in the bottom goes up on one side of 0 and down on the other.
  why: 'This is a case where the pattern of [[1|x]] does not carry over. For [[1|x²]], a square is positive on both sides: at x = 0.1 the output is [[1|0.01]] = 100, and at x = −0.1 the output is also [[1|0.01]] = 100.'
  right: The opposite directions belong to [[1|x]] because its output takes the sign of its input. For any other function, read the signs of its factors on each side; a test number on each side, closer than any other split point, shows the same.
```

## Tips

- Small bottom, big answer. Big bottom, small answer. Zero bottom, no answer.
- The sign tags along: the output of [[1|x]] has the same sign as the input.
- Check any point on the graph by multiplying: the input times the output must be 1.
- Unsure which way an arrow goes? Plug in a test number: 0.01 for 0^{+}, −0.01 for 0^{−}, 1000 for ∞, −1000 for −∞.
- An arrow statement has two halves, where x heads and where f(x) heads. If you wrote only one half, the statement is not finished.
- ∞ is not a number you can reach or plug in. It is a direction: growing past every number.
- The reciprocal function is the simplest rational function, which means one polynomial divided by another: the top is 1 and the bottom is x. Many graphs later in this unit share its pattern, a wall where the bottom is 0 and a level line far away; others add holes, walls with both sides going the same way, or slanted and curved far ends.

## Reminders

```quarry-remind
- skill: Dividing by a fraction
  text: 'Dividing by a fraction means multiplying by its flip: 1 ÷ [[1|4]] = 1 × 4 = 4.'
- skill: Small decimals as fractions
  text: "0.1 is [[1|10]], 0.01 is [[1|100]], 0.001 is [[1|1000]]. So 1 ÷ 0.01 = 1 × 100 = 100."
- skill: Signs when dividing
  text: 'A positive divided by a negative is negative: 1 ÷ (−2) = −[[1|2]]. The negative of a negative is positive: −(−10) = 10.'
- skill: Dividing by zero
  text: "1 ÷ 0 has no value, because no number times 0 gives 1."
- skill: Ordering negative numbers
  text: On the number line, −0.01 is to the right of −0.1 and closer to 0, the same way a debt of one cent is closer to nothing than a debt of ten cents.
- skill: Domain and range in interval form
  text: The domain is the set of inputs a function accepts and the range is the set of outputs it produces. "Every number except 0" is written (−∞, 0) ∪ (0, ∞).
- skill: Quadrants
  text: Quadrant I is the upper right, where x and y are both positive, such as (1, 1). Quadrant III is the lower left, where both are negative, such as (−1, −1).
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: evaluate the reciprocal function'
  q: 'For f(x) = [[1|x]], find f(4), f([[1|4]]) and f(−5). In plain words: each number in the parentheses is an input. Find its output.'
  steps:
  - do: 'Replace x by 4: f(4) = [[1|4]].'
    because: The rule says to divide 1 by the input.
  - do: 'Replace x by [[1|4]]: f([[1|4]]) = 1 ÷ [[1|4]] = 1 × 4 = 4.'
    because: Dividing by a fraction means multiplying by its flip, and the flip of [[1|4]] is 4.
  - do: 'Replace x by −5: f(−5) = 1 ÷ (−5) = −[[1|5]].'
    because: A positive divided by a negative is negative.
  a: |-
    f(4) = [[1|4]]
    f([[1|4]]) = 4
    f(−5) = −[[1|5]]
  check: 'Multiply each input by its output. Each product must be 1: 4 × [[1|4]] = 1, [[1|4]] × 4 = 1, (−5) × (−[[1|5]]) = 1.'
  id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/ladder/rung-1-evaluate-the-reciprocal-function
- title: 'rung 2: translate between words and arrow notation'
  q: '(a) Write in arrow notation: as x approaches 0 from the left, f(x) goes to negative infinity. (b) Say aloud: as x → ∞, f(x) → 0. In plain words: turn a sentence into symbols, then turn symbols back into a sentence.'
  steps:
  - do: For (a), turn "x approaches 0 from the left" into x → 0^{−}.
    because: The arrow means approaches. The left side of 0 is the negative side, so it is marked with a raised minus.
  - do: Turn "f(x) goes to negative infinity" into f(x) → −∞.
    because: Going to negative infinity means falling below every number, written −∞.
  - do: For (b), read x → ∞ as "x goes to infinity" and f(x) → 0 as "f of x approaches 0".
    because: Each arrow is read "goes to" or "approaches". The first half is about inputs, the second about outputs.
  a: |-
    (a) As x → 0^{−}, f(x) → −∞.
    (b) "As x goes to infinity, f of x approaches 0."
  check: 'Test both statements with numbers on f(x) = [[1|x]]. For (a), an input next to 0 on the left: f(−0.001) = −1000, far down, as the statement says. For (b), an input far to the right: f(1000) = 0.001, close to 0, as the statement says.'
  id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/ladder/rung-2-translate-between-words-and-arrow-notation
- title: 'rung 3: how far out is far enough'
  q: 'For f(x) = [[1|x]] with positive x, how large must x be before the output drops below [[1|500]]? In plain words: the output has a ceiling of [[1|500]]. Find the inputs that keep the output under it.'
  steps:
  - do: 'Find the border input, where the output is exactly [[1|500]]: [[1|x]] = [[1|500]] gives x = 500.'
    because: Two fractions with the same top, 1, are equal only when their bottoms match. This finds the one input that sits exactly on the ceiling, so we know where to look on each side of it.
  - do: 'Plug it back in: f(500) = [[1|500]] = 0.002.'
    because: 'Plugging the value back in shows it does what we wanted: the output equals the ceiling, not below it.'
  - do: 'Test a larger input: f(1000) = [[1|1000]] = 0.001, and 0.001 < 0.002.'
    because: A larger bottom makes a smaller fraction, so inputs past 500 fall under the ceiling.
  - do: 'Test a smaller input: f(100) = [[1|100]] = 0.01, and 0.01 > 0.002.'
    because: A smaller bottom makes a larger fraction, so inputs before 500 are over the ceiling.
  - do: 'State the result: the output is below [[1|500]] for every x > 500.'
    because: The border is at 500 and the outputs keep shrinking as x grows.
  a: x > 500
  check: Try the neighbors of the border. f(501) = [[1|501]] ≈ 0.001996 (rounded), which is below 0.002. f(499) = [[1|499]] ≈ 0.002004 (rounded), which is above 0.002. The switch happens at 500, as found. Any positive ceiling you choose, however low, has a border like this one. That is what "as x → ∞, f(x) → 0" promises.
  id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/ladder/rung-3-how-far-out-is-far-enough
- title: 'rung 4: a flipped sign'
  q: 'Let h(x) = −[[1|x]]. Write what h does as x → 0^{+}, as x → 0^{−}, as x → ∞ and as x → −∞. In plain words: this is the reciprocal with its sign switched. Find where the outputs head in each of the four directions.'
  visuals:
  - kind: fntable
    params:
      in: x
      out: h(x)
      x:
      - -0.1
      - -0.01
      - -0.001
      - 0.001
      - 0.01
      - 0.1
      "y":
      - 10
      - 100
      - 1000
      - -1000
      - -100
      - -10
    caption: 'Every output has the opposite sign from its input: positive on the left of 0 and negative on the right.'
  - kind: graph
    params:
      fn: recip
      a: -1
      xr:
      - -4
      - 4
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      points:
      - - 1
        - -1
        - (1, −1)
      - - -1
        - 1
        - (−1, 1)
    caption: The branches now sit in Quadrants II and IV, the reciprocal graph flipped over the x-axis.
  steps:
  - do: 'Right of 0: in the table, the columns under 0.1, 0.01 and 0.001 hold −10, −100 and −1000. Write: as x → 0^{+}, h(x) → −∞.'
    because: There [[1|x]] is a large positive number, and the minus sign in front turns it into a large negative one.
  - do: 'Left of 0: the columns under −0.1, −0.01 and −0.001 hold 10, 100 and 1000. Write: as x → 0^{−}, h(x) → ∞.'
    because: 'There [[1|x]] is a large negative number, and the negative of a negative is positive: −(−100) = 100.'
  - do: 'Far right: h(10) = −0.1, h(100) = −0.01, h(1000) = −0.001. Write: as x → ∞, h(x) → 0.'
    because: The size shrinks toward 0 exactly as for [[1|x]]. The sign is negative, so the curve comes in from below the x-axis.
  - do: 'Far left: h(−10) = 0.1, h(−100) = 0.01, h(−1000) = 0.001. Write: as x → −∞, h(x) → 0.'
    because: The size shrinks toward 0 again, this time from above the x-axis.
  a: |-
    As x → 0^{+}, h(x) → −∞.
    As x → 0^{−}, h(x) → ∞.
    As x → ∞, h(x) → 0.
    As x → −∞, h(x) → 0.
  check: 'For this function, input times output must be −1, because x × (−[[1|x]]) = −1. Test: 0.001 × (−1000) = −1, (−0.001) × 1000 = −1, 1000 × (−0.001) = −1, (−1000) × 0.001 = −1. All pass. A negative product means the input and the output have opposite signs, which matches branches in Quadrants II and IV. The gotcha: the two statements near zero trade places compared with [[1|x]], while the two far away statements stay at 0.'
  id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/ladder/rung-4-a-flipped-sign
- title: 'rung 5: read arrow notation from a shifted graph'
  q: 'The graph of g(x) = [[1|x − 2]] + 1 is shown. From the picture, write what g does as x → 2^{+}, as x → 2^{−}, as x → ∞ and as x → −∞. In plain words: slide along the curve toward the dashed vertical line from each side, then far out each way, and say where the height of the curve heads.'
  visual:
    kind: graph
    params:
      fn: recip
      h: 2
      k: 1
      xr:
      - -3
      - 7
      yr:
      - -4
      - 6
      marks:
      - asymptotes
      points:
      - - 3
        - 2
        - (3, 2)
      - - 1
        - 0
        - (1, 0)
    caption: 'The break sits at x = 2 and the curve levels off at height 1: the reciprocal shape moved 2 right and 1 up.'
  steps:
  - do: 'Find the break: the dashed vertical line at x = 2. The curve has no point there.'
    because: At x = 2 the bottom of the fraction is 2 − 2 = 0, and 1 ÷ 0 has no value.
  - do: 'Start on the branch to the right of the line and slide left toward x = 2. The curve climbs off the top of the picture. Write: as x → 2^{+}, g(x) → ∞.'
    because: Coming from the right is marked 2^{+}, and climbing past every height is written → ∞.
  - do: 'Start on the branch to the left of the line and slide right toward x = 2. The curve drops off the bottom of the picture. Write: as x → 2^{−}, g(x) → −∞.'
    because: Coming from the left is marked 2^{−}, and falling below every height is written → −∞.
  - do: 'Follow the right branch far to the right. It flattens toward the dashed level line at height 1. Write: as x → ∞, g(x) → 1.'
    because: The heights close in on 1, not 0, because the whole graph was lifted by 1.
  - do: 'Follow the left branch far to the left. It flattens toward the same level line from underneath. Write: as x → −∞, g(x) → 1.'
    because: The heights close in on 1 again, this time from below.
  a: |-
    As x → 2^{+}, g(x) → ∞.
    As x → 2^{−}, g(x) → −∞.
    As x → ∞, g(x) → 1.
    As x → −∞, g(x) → 1.
  check: 'Check each reading with a number. Next to 2 on the right: g(2.01) = [[1|0.01]] + 1 = 100 + 1 = 101, far up. Next to 2 on the left: g(1.99) = [[1|−0.01]] + 1 = −100 + 1 = −99, far down. Far right: g(1002) = [[1|1000]] + 1 = 1.001, a little above 1. Far left: g(−998) = [[1|−1000]] + 1 = 0.999, a little below 1. All four match the picture. The gotcha: the break is at 2 and the level is 1, so do not write 0 out of habit.'
  id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/ladder/rung-5-read-arrow-notation-from-a-shifted-graph
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/flash/on-a-1-mile-trip-at
  q: On a 1 mile trip at x miles per hour, the time is [[1|x]] hours. What happens to the time as the speed shrinks toward 0 from the positive side?
  a: |-
    The time grows without end.
    At [[1|2]] mile per hour the trip takes 2 hours. At [[1|100]] mile per hour it takes 100 hours.
    In arrow notation: as x → 0^{+}, f(x) → ∞.
- id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/flash/why-does-the-reciprocal-function-f-x
  q: Why does the reciprocal function f(x) = [[1|x]] have no point at x = 0?
  a: |-
    Because 1 ÷ 0 has no value.
    No number times 0 gives 1, so there is no output to plot.
    The graph never touches the y-axis, and its two branches stay separate.
- id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/flash/in-arrow-notation-what-do-x
  q: In arrow notation, what do x → 0^{+} and x → 0^{−} say out loud?
  a: |-
    x → 0^{+} says "x approaches 0 from the right", through inputs a little larger than 0.
    x → 0^{−} says "x approaches 0 from the left", through inputs a little smaller than 0.
    The arrow reads "approaches" or "goes to".
- id: college-algebra/rational-functions/the-reciprocal-function-and-arrow-notation/flash/for-f-x-1-x-what-do
  q: For f(x) = [[1|x]], what do the outputs do as x → ∞ and as x → −∞? Test x = 1000 and x = −1000.
  a: |-
    They close in on 0 and never reach it.
    f(1000) = [[1|1000]], a little above 0.
    f(−1000) = −[[1|1000]], a little below 0.
    In arrow notation: as x → ∞, f(x) → 0, and as x → −∞, f(x) → 0.
```
