---
id: "3595de95-57e9-5f34-9231-9a949926e0fa"
slug: horizontal-and-slant-asymptotes
title: Horizontal and slant asymptotes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Horizontal and slant asymptotes

## In plain words

Picture a tug of war between the top and the bottom of the fraction while x grows huge. Each side's strength is its highest power of x. If the bottom is stronger, the fraction shrinks toward 0. If the two are equally strong, neither wins, and the outputs settle at one steady number. That steady height is a flat line the graph leans toward far to the left and far to the right: a horizontal asymptote. If the top is stronger by exactly one power, the graph keeps rising or falling, but it leans toward a tilted straight line: a slant asymptote. You can find either line from the formula alone, without plotting a single point.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: 3
  h: 1
  k: 2
  xr:
  - -8
  - 10
  yr:
  - -6
  - 10
  marks:
  - asymptotes
  points:
  - - -5
    - 1.5
    - (−5, 1.5)
  - - 7
    - 2.5
    - (7, 2.5)
caption: 'The graph of y = [[2x + 1|x − 1]]: far to the left and far to the right the curve flattens toward the line y = 2, which is 2 ÷ 1, the leading coefficients.'
```

![The graph of y = 3/(x − 1) + 2 for x from −8 to 10, with the asymptotes marked.](./assets/diagrams/horizontal-and-slant-asymptotes-picture-1.svg)

## Why it works

Divide every term on the top and on the bottom by the highest power of x in the bottom. The value of the fraction does not change. For [[2x + 1|x − 1]] this gives (2 + [[1|x]]) ÷ (1 − [[1|x]]). You saw with the reciprocal function that [[1|x]] goes to 0 when x is huge, so the fraction goes to 2 ÷ 1 = 2. Only the leading terms survive. For a slant asymptote, division rewrites the function as a line plus a leftover fraction with a stronger bottom. The leftover fades to 0, so the graph closes in on the line.

## The rule

For a top that is not the constant 0, compare the degree of the top with the degree of the bottom. Top degree < bottom degree: horizontal asymptote y = 0. Degrees equal: horizontal asymptote y = [[leading coefficient of the top|leading coefficient of the bottom]]. Top degree = bottom degree + 1: no horizontal asymptote, and the slant asymptote is y = the quotient of top ÷ bottom with the remainder dropped. Top degree bigger by 2 or more: neither.

## How to do it

1. Find the degree of the top and the degree of the bottom: the highest power of x in each. Write both numbers down. A top that is the constant 0 has no degree: that function is 0 wherever it is defined.
2. If the top's degree is smaller, the horizontal asymptote is y = 0. Stop.
3. If the degrees are equal, divide the leading coefficient of the top by the leading coefficient of the bottom, keeping both signs. That number is the height of the horizontal asymptote. Stop.
4. If the top's degree is exactly one more, divide the top by the bottom with polynomial division. The quotient, without the remainder, is the slant asymptote.
5. If the top's degree is two or more above the bottom's, report that there is no horizontal asymptote and no slant asymptote.
6. As a consistency check, try a big input such as x = 100 or x = 1000; the output is usually close to the line you found. The degrees or the division decide the asymptote; the number only checks it.

## Table

```quarry-table
head:
- Compare the degrees
- Far out, the graph
- Asymptote
- Small example
rows:
- - Top degree < bottom degree
  - sinks toward 0
  - 'Horizontal: y = 0'
  - '[[3x|x² + 1]] has y = 0'
- - Top degree = bottom degree
  - levels off at a number
  - 'Horizontal: y = leading coefficient of the top ÷ leading coefficient of the bottom'
  - '[[6x² + 1|2x² − 5]] has y = 3'
- - Top degree = bottom degree + 1
  - follows a tilted line
  - 'Slant: y = the quotient of top ÷ bottom'
  - '[[x² + 1|x]] has y = x'
- - Top degree bigger by 2 or more
  - follows a curve, not a line
  - Neither
  - '[[x³ + 1|x]] has no horizontal or slant asymptote'
```

## Worked example

```quarry-example
title: 'Equal degrees: reading the horizontal asymptote'
q: 'Find the horizontal asymptote of f(x) = [[8x² − 3x + 1|2x² + 7]]. In plain words: when x is huge, positive or negative, what height does the graph settle at?'
steps:
- do: 'Find the degree of the top: 8x² − 3x + 1 has highest power x², so the degree is 2.'
  because: The degree is the highest power of x. It measures how strong the top is when x is huge.
- do: 'Find the degree of the bottom: 2x² + 7 has highest power x², so the degree is 2.'
  because: The same measurement for the other side of the tug of war.
- do: 'Compare the degrees: 2 = 2. They are equal.'
  because: Equal degrees means neither side wins, so the graph levels off at a number that is not 0.
- do: 'Read the leading coefficients: 8 on the top and 2 on the bottom.'
  because: Far out, −3x + 1 and + 7 are tiny next to the x² terms, so the fraction behaves like [[8x²|2x²]].
- do: 'Divide: 8 ÷ 2 = 4. The horizontal asymptote is y = 4.'
  because: In [[8x²|2x²]] the x² on the top and the bottom cancel, leaving [[8|2]] = 4.
- do: 'Say it in arrow notation: as x → ∞, f(x) → 4, and as x → −∞, f(x) → 4.'
  because: A horizontal asymptote describes both far ends of the graph, and a rational function settles at the same height on both.
a: The horizontal asymptote is the line y = 4.
check: 'Plug in big inputs, the columns of the table. f(100) = [[79701|20007]] ≈ 3.984 and f(1000) = [[7997001|2000007]] ≈ 3.998 (both rounded). The outputs close in on 4. A third way: divide every term by x² to get (8 − [[3|x]] + [[1|x²]]) ÷ (2 + [[7|x²]]). The small fractions go to 0, leaving 8 ÷ 2 = 4.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - 10
    - 100
    - 1000
    "y":
    - 3.725
    - 3.984
    - 3.998
  caption: 'Outputs of f rounded to three decimals: each step farther out lands closer to 4.'
id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/example
```

## The trap

Dividing the leading coefficients without first comparing the degrees. The ratio of leading coefficients is the horizontal asymptote only when the two degrees are equal. For [[3x + 1|x² − 4]] the tempting answer y = 3 is wrong: the bottom is stronger, so the answer is y = 0. Write the two degrees down before you touch the coefficients.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Look at the far left and the far right edges of the graph of y = [[2x + 1|x − 1]]. The curve does wild things near x = 1, where there is a vertical asymptote. Far away from there it calms down and flattens toward the dashed line y = 2. At x = 100 the height is [[201|99]] ≈ 2.03 (rounded). A horizontal asymptote is a statement about the edges of the picture, not the middle.
  visual:
    kind: graph
    params:
      fn: recip
      a: 3
      h: 1
      k: 2
      xr:
      - -8
      - 10
      yr:
      - -6
      - 10
      marks:
      - asymptotes
      points:
      - - -5
        - 1.5
        - (−5, 1.5)
      - - 7
        - 2.5
        - (7, 2.5)
    caption: 'Follow the curve to either edge: it settles toward the horizontal line y = 2.'
- label: As a story
  text: A hall costs 300 dollars to rent, plus 20 dollars of food per guest. With x guests the total is 20x + 300, so the cost per guest is c(x) = [[20x + 300|x]]. With 10 guests each person pays 50 dollars. With 100 guests, 23 dollars. With 1000 guests, 20.30 dollars. The 300 dollar rental is spread thinner and thinner, so the cost per guest settles toward 20 dollars. That is the horizontal asymptote y = 20, and it is exactly 20 ÷ 1, the two leading coefficients.
  visual:
    kind: fntable
    params:
      in: guests x
      out: cost per guest c(x)
      x:
      - 10
      - 100
      - 1000
      - 10000
      "y":
      - 50
      - 23
      - 20.3
      - 20.03
    caption: 'Read the output row from left to right: the cost per guest drops toward 20 and never goes below it.'
- label: 'A rule of thumb: cover up the small terms'
  text: 'Cover every term except the leading one on the top and on the bottom, then simplify what you see. [[8x² − 3x + 1|2x² + 7]] becomes [[8x²|2x²]] = 4, so y = 4. [[5x|x² + 4]] becomes [[5x|x²]] = [[5|x]], a number over a growing x, so y = 0. [[x² + 3x + 5|x + 1]] becomes [[x²|x]] = x, a tilted line, so the asymptote is slant. Warning: the cover-up shows only the slope of a slant asymptote. The full line here is y = x + 2, and division finds the + 2.'
- label: A memory device
  text: 'BOBO BOTN EATS DC. Bigger On Bottom: y = 0. Bigger On Top: No horizontal asymptote. Exponents Are The Same: Divide Coefficients. Bigger means the higher degree, not the larger numbers. Add one line of your own to finish it: bigger on top by exactly one means divide for the slant asymptote.'
  visual:
    kind: note
    params:
      lines:
      - 'BOBO: Bigger On Bottom, y = 0'
      - 'BOTN: Bigger On Top, No horizontal asymptote'
      - 'EATS DC: Exponents Are The Same, Divide Coefficients'
      - 'Bigger on top by exactly 1: divide, slant asymptote y = quotient'
    caption: Four lines that sort every rational function by comparing two degrees.
- label: Why it must be true
  text: 'Division rewrites [[x² + 3x + 5|x + 1]] as x + 2 + [[3|x + 1]]. The first part, x + 2, is a line. The second part, [[3|x + 1]], is how far the curve sits above that line, a negative number where the curve is below it. At x = 100 that difference is [[3|101]] ≈ 0.03. At x = 1000 it is [[3|1001]] ≈ 0.003. The difference never reaches 0, but its size shrinks below any size you name. That shrinking difference is what the word asymptote means. A horizontal asymptote works the same way with a flat line: [[2x + 1|x − 1]] = 2 + [[3|x − 1]], and the difference [[3|x − 1]] fades away.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of x approaches 2 as x goes to infinity, and also as x goes to negative infinity. For a slant asymptote say: far out, the graph follows the line y equals x plus 2.'
sentence: The line y = 2 is a horizontal asymptote of f when the outputs get as close to 2 as you like far to the right and far to the left. A slant asymptote is a tilted line that the graph gets as close to as you like at both far ends.
math:
- as x → ∞, f(x) → 2
- as x → −∞, f(x) → 2
- 'horizontal asymptote: y = 2'
- 'slant asymptote: y = mx + b with m ≠ 0, where f(x) − (mx + b) → 0 as x → ∞ and as x → −∞'
analogy: A plane that levels off at cruising height is following a horizontal asymptote. A plane that settles onto a steady climb path is following a slant asymptote.
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -1000
    - -100
    - 10
    - 100
    - 1000
    "y":
    - 1.997
    - 1.97
    - 2.333
    - 2.03
    - 2.003
  caption: 'Outputs of f(x) = [[2x + 1|x − 1]], rounded to three decimals: at both far ends they close in on 2.'
```

## Strategy

```quarry-strategy
title: Finding the horizontal or slant asymptote
steps:
- 'Write down two numbers: the degree of the top and the degree of the bottom. If the function is in factored form, multiply the leading terms of the brackets to find each. A top that is the constant 0 has no degree: that function is 0 wherever it is defined.'
- 'Top degree smaller: the horizontal asymptote is y = 0.'
- 'Degrees equal: the horizontal asymptote is y = leading coefficient of the top ÷ leading coefficient of the bottom, signs included.'
- 'Top degree exactly one more: divide the top by the bottom with polynomial division. The slant asymptote is y = the quotient, with the remainder dropped.'
- 'Top degree two or more above: there is no horizontal asymptote and no slant asymptote.'
- 'Consistency check: plug in x = 100 or x = 1000. The output is usually near the horizontal asymptote''s height, or near the slant line''s height at that x. The algebra decides; a single input only checks it.'
flow:
- ask: Is the top's degree smaller than the bottom's degree?
  "yes": The horizontal asymptote is y = 0. Stop.
  "no": Go on.
- ask: Are the two degrees equal?
  "yes": The horizontal asymptote is y = leading coefficient of the top ÷ leading coefficient of the bottom. Stop.
  "no": The top's degree is bigger, so there is no horizontal asymptote. Go on.
- ask: Is the top's degree exactly one more than the bottom's degree?
  "yes": Divide the top by the bottom. The slant asymptote is y = the quotient. Ignore the remainder.
  "no": 'The top''s degree is bigger by 2 or more: no horizontal asymptote and no slant asymptote.'
```

## Going further

```quarry-parts
- title: 'Bottom-heavy: the top''s degree is smaller'
  plain: When the bottom has the higher power, it outgrows the top. You are sharing a small pile among a crowd that grows faster than the pile. Each share shrinks toward nothing, so the graph sinks onto the x-axis at both far ends.
  facts:
  - 'Test: top degree < bottom degree.'
  - 'Asymptote: horizontal, y = 0 (the x-axis).'
  - No division and no coefficients are needed.
  - A top that is a nonzero number, such as 5, has degree 0.
  visual:
    kind: graph
    params:
      fn: recip
      a: 2
      h: 1
      k: 0
      xr:
      - -7
      - 9
      yr:
      - -6
      - 6
      marks:
      - asymptotes
      points:
      - - -3
        - -0.5
        - (−3, −0.5)
      - - 5
        - 0.5
        - (5, 0.5)
    caption: 'The graph of y = [[2|x − 1]]: degree 0 over degree 1, so both far ends flatten onto the line y = 0.'
  example:
    title: A bottom-heavy function
    q: 'Find the horizontal asymptote of p(x) = [[5x|x² + 4]]. In plain words: when x is huge, what height do the outputs settle toward?'
    steps:
    - do: 'Degree of the top: 5x has x to the first power, so the degree is 1.'
      because: The degree is the highest power of x, and it measures the top's strength far out.
    - do: 'Degree of the bottom: x² + 4 has highest power x², so the degree is 2.'
      because: The + 4 does not matter far out. The x² term decides the strength.
    - do: 'Compare: 1 < 2, so the bottom is stronger.'
      because: A stronger bottom means dividing by something that outgrows the top.
    - do: 'Write the horizontal asymptote: y = 0.'
      because: Far out the fraction behaves like [[5x|x²]] = [[5|x]], and 5 divided by a huge number is close to 0.
    a: 'Horizontal asymptote: y = 0.'
    check: 'Plug in big inputs: p(100) = [[500|10004]] ≈ 0.050 and p(1000) = [[5000|1000004]] ≈ 0.005 (both rounded). The outputs shrink toward 0.'
    id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/parts/bottom-heavy-the-top-s-degree-is-smaller/example
- title: 'Balanced: the degrees are equal'
  plain: When the top and the bottom have the same highest power, they grow at the same pace. Far out, the powers of x cancel each other, and what remains is the number in front of each. The graph levels off at that ratio.
  facts:
  - 'Test: top degree = bottom degree.'
  - 'Asymptote: horizontal, y = leading coefficient of the top ÷ leading coefficient of the bottom.'
  - Keep the signs of both coefficients.
  - The height can be a fraction or a negative number. It is 0 only in the bottom-heavy case.
  visual:
    kind: graph
    params:
      fn: recip
      a: -1
      h: -1
      k: 3
      xr:
      - -9
      - 7
      yr:
      - -3
      - 9
      marks:
      - asymptotes
      points:
      - - -6
        - 3.2
        - (−6, 3.2)
      - - 4
        - 2.8
        - (4, 2.8)
    caption: 'The graph of y = [[3x + 2|x + 1]]: degree 1 over degree 1, so both far ends level off at y = 3 ÷ 1 = 3.'
  example:
    title: A balanced function
    q: 'Find the horizontal asymptote of q(x) = [[3x + 2|x + 1]]. In plain words: when x is huge, what steady number do the outputs approach?'
    steps:
    - do: 'Degree of the top: 3x + 2 has degree 1. Degree of the bottom: x + 1 has degree 1.'
      because: Each has x to the first power as its highest power.
    - do: 'Compare: 1 = 1, so the degrees are equal.'
      because: Equal strength means the outputs level off at a number that is not 0.
    - do: 'Read the leading coefficients: 3 on the top, 1 on the bottom.'
      because: A bare x means 1x, so its coefficient is 1.
    - do: 'Divide: 3 ÷ 1 = 3. The horizontal asymptote is y = 3.'
      because: Far out the fraction behaves like [[3x|x]], and the x cancels to leave 3.
    a: 'Horizontal asymptote: y = 3.'
    check: 'Plug in big inputs: q(100) = [[302|101]] ≈ 2.990 and q(1000) = [[3002|1001]] ≈ 2.999 (both rounded). The outputs close in on 3.'
    id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/parts/balanced-the-degrees-are-equal/example
- title: 'Top-heavy by exactly one: a slant asymptote'
  plain: When the top's highest power is exactly one above the bottom's, the powers do not fully cancel. One x is left over, so far out the function behaves like a line with a slope. Dividing the top by the bottom tells you exactly which line.
  facts:
  - 'Test: top degree = bottom degree + 1.'
  - 'Horizontal asymptote: none.'
  - 'Slant asymptote: y = the quotient of top ÷ bottom. Drop the remainder.'
  - The quotient is always a line y = mx + b with m ≠ 0.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 0
      xr:
      - -8
      - 8
      yr:
      - -8
      - 8
      points:
      - - -5
        - -5.2
        - (−5, −5.2)
      - - -2
        - -2.5
        - (−2, −2.5)
      - - -1
        - -2
        - (−1, −2)
      - - 1
        - 2
        - (1, 2)
      - - 2
        - 2.5
        - (2, 2.5)
      - - 5
        - 5.2
        - (5, 5.2)
    caption: The dots are points of y = [[x² + 1|x]]. Near the middle they stray, but far out they sit almost on the line y = x, the slant asymptote.
  example:
    title: A slant asymptote with a one-term bottom
    q: 'Find the slant asymptote of r(x) = [[x² + 1|x]]. In plain words: far out, which tilted line does the graph follow?'
    steps:
    - do: 'Degrees: the top has degree 2 and the bottom has degree 1.'
      because: "2 = 1 + 1, so the top is stronger by exactly one. That is the slant case."
    - do: 'Divide each term of the top by x: [[x²|x]] + [[1|x]] = x + [[1|x]].'
      because: When the bottom is a single term, a fraction with a sum on top splits into one fraction per term.
    - do: 'Name the pieces: the quotient is x and the leftover fraction is [[1|x]].'
      because: The quotient is the part with no x in a bottom.
    - do: Drop the leftover. The slant asymptote is y = x.
      because: '[[1|x]] goes to 0 when x is huge, so only the line remains.'
    a: |-
      Slant asymptote: y = x.
      Horizontal asymptote: none.
    check: 'Plug in x = 100: r(100) = [[10001|100]] = 100.01, and the line y = x gives 100. The gap is 0.01, which is [[1|100]], the leftover fraction.'
    id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/parts/top-heavy-by-exactly-one-a-slant-asymptote/example
- title: 'Top-heavy by two or more: neither'
  plain: When the top's highest power beats the bottom's by two or more, the outputs race away faster than any straight line can follow. Far out the graph follows a curve, such as a parabola. There is no horizontal asymptote and no slant asymptote to report.
  facts:
  - 'Test: top degree is at least bottom degree + 2.'
  - 'Horizontal asymptote: none.'
  - 'Slant asymptote: none.'
  - The graph can still have a vertical asymptote. That comes from the bottom being zero, which is a separate question.
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - -4
      - 4
      yr:
      - -2
      - 12
      points:
      - - -2.5
        - 5.85
        - (−2.5, 5.85)
      - - -2
        - 3.5
        - (−2, 3.5)
      - - 1
        - 2
        - (1, 2)
      - - 2
        - 4.5
        - (2, 4.5)
      - - 2.5
        - 6.65
        - (2.5, 6.65)
    caption: The dots are points of y = [[x³ + 1|x]]. They follow the parabola y = x², a curve, so no straight line can serve as an asymptote far out.
  example:
    title: A function with neither line
    q: 'Does s(x) = [[x³ + 1|x]] have a horizontal asymptote or a slant asymptote? In plain words: far out, does the graph level off, follow a tilted line, or do neither?'
    steps:
    - do: 'Degrees: the top has degree 3 and the bottom has degree 1.'
      because: The highest powers are x³ and x to the first power.
    - do: 'Subtract the degrees: 3 − 1 = 2.'
      because: The size of the gap between the degrees decides the case.
    - do: The top is stronger by 2, so there is no horizontal asymptote and no slant asymptote.
      because: A horizontal asymptote needs a gap of 0 or a stronger bottom. A slant asymptote needs a gap of exactly 1.
    a: |-
      Horizontal asymptote: none.
      Slant asymptote: none.
    check: 'Split the fraction: s(x) = x² + [[1|x]], so far out the graph follows the curve y = x². With numbers: s(10) = [[1001|10]] = 100.1 and s(100) = [[1000001|100]] = 10000.01. Going 10 times farther out made the output about 100 times larger. A tilted line would make it about 10 times larger, and a horizontal asymptote would hold it steady.'
    id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/parts/top-heavy-by-two-or-more-neither/example
```

## Common mistakes

```quarry-counter
- wrong: For [[3x + 1|x² − 4]], dividing the leading coefficients to get y = 3 ÷ 1 = 3.
  why: 'The degrees are 1 and 2, not equal. The ratio of leading coefficients applies only when the degrees match. Here the bottom is stronger. A big input shows it: the value at x = 100 is [[301|9996]] ≈ 0.030, nowhere near 3.'
  right: Top degree < bottom degree, so the horizontal asymptote is y = 0.
- wrong: For [[5 + 2x|1 − 4x]], dividing the first written numbers to get y = 5 ÷ 1 = 5.
  why: The leading coefficient belongs to the highest power of x, not to whatever is written first. The leading terms are 2x and −4x. At x = 100 the value is [[205|−399]] ≈ −0.514, nowhere near 5.
  right: y = 2 ÷ (−4) = −[[1|2]].
- wrong: For [[x² + 3x + 5|x + 1]], covering the small terms to get [[x²|x]] = x and writing the slant asymptote as y = x.
  why: The cover-up finds the slope but loses the constant. At x = 100 the function is about 102.03, while y = x gives 100. That gap of about 2 never closes, so y = x is not an asymptote.
  right: 'Divide fully: the quotient is x + 2, so the slant asymptote is y = x + 2.'
- wrong: A graph can never touch or cross its horizontal asymptote.
  why: A horizontal asymptote only describes the far ends. In the middle the graph is free. [[x|x² + 1]] has horizontal asymptote y = 0, yet at x = 0 its value is [[0|1]] = 0, so the graph sits on that line there.
  right: Only a vertical asymptote can never be crossed, because the function has no output there. A horizontal asymptote or a slant asymptote may be crossed in the middle of the graph.
- wrong: '[[x³ + 1|x]] is top-heavy, so it has a slant asymptote.'
  why: A slant asymptote needs the top's degree to be exactly one more. Here the gap is 3 − 1 = 2, and far out the graph follows the parabola y = x², which is a curve.
  right: No horizontal asymptote and no slant asymptote.
- wrong: Writing the slant asymptote of [[2x² − 5|x − 3]] as y = 2x + 6 + [[13|x − 3]].
  why: That whole expression is the function itself, rewritten. An asymptote is a straight line, and the leftover fraction is the part that fades to 0.
  right: 'Keep only the quotient: y = 2x + 6.'
```

## Tips

- Memory device, BOBO BOTN EATS DC: Bigger On Bottom, y = 0. Bigger On Top, No horizontal asymptote. Exponents Are The Same, Divide Coefficients. Then add your own last line: bigger on top by exactly one, divide for the slant asymptote.
- Check any answer for consistency with a big input. Plug in x = 100 or x = 1000. The output usually lands close to the horizontal asymptote's height, or close to the slant line's height at that x. If it does not, look again at the algebra, which is what decides.
- Strength means degree, not the size of the numbers. [[1000x|x²]] equals [[1000|x]], which still sinks to 0.
- A rational function has at most one of these two lines, never both, and the same line serves the far left and the far right.
- Canceling a common factor does not change this answer, because it lowers both degrees by the same amount. [[(x − 1)(x + 2)|(x − 1)(x + 5)]] and [[x + 2|x + 5]] both give y = 1.
- Write the answer as an equation of a line, not as a bare number. A horizontal asymptote is y = a number, a vertical asymptote is x = a number, and a slant asymptote is y = mx + b.
- If the division leaves remainder 0, the bottom canceled completely. The graph is then the quotient polynomial itself with a hole, a removable discontinuity, wherever the bottom was zero. For example, [[x² − 4|x − 2]] is the line y = x + 2 with a hole at x = 2.

## Reminders

```quarry-remind
- skill: Degree of a polynomial
  text: The degree is the highest power of x. 4x³ − x + 7 has degree 3. A nonzero number alone, such as 5, has degree 0.
- skill: Leading coefficient
  text: The number in front of the highest power of x, with its sign, wherever that term is written. 5 + 2x − 6x² has leading coefficient −6.
- skill: Arrow notation
  text: 'x → ∞ reads x grows without bound, and f(x) → 4 reads the outputs approach 4. Example: as x → ∞, [[1|x]] → 0, because [[1|1000]] = 0.001.'
- skill: Polynomial division
  text: 'Divide the leading terms, multiply back, subtract, repeat. (x² + 5x + 6) ÷ (x + 2): x² ÷ x = x, subtract x² + 2x to leave 3x + 6, then 3x ÷ x = 3 and nothing is left. The quotient is x + 3.'
- skill: Subtracting a negative
  text: 'Subtracting a negative number adds: −5 − (−18) = −5 + 18 = 13.'
- skill: Dividing signed numbers
  text: 'Different signs give a negative answer and same signs give a positive one: −6 ÷ 3 = −2 and −6 ÷ (−3) = 2.'
- skill: Reducing a fraction
  text: 'Divide the top and the bottom by the same number: [[2|4]] = [[1|2]], dividing both by 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a number over a line'
  q: 'Find the horizontal asymptote of g(x) = [[5|x + 2]]. In plain words: the input x gets huge. What do the outputs settle toward?'
  steps:
  - do: 'Degree of the top: 5 has no x at all, so its degree is 0.'
    because: A plain number does not grow when x grows.
  - do: 'Degree of the bottom: x + 2 has x to the first power, so its degree is 1.'
    because: The highest power of x in the bottom is the first power.
  - do: 'Compare: 0 < 1, so the bottom is stronger.'
    because: The bottom grows while the top stays at 5.
  - do: 'Write the horizontal asymptote: y = 0.'
    because: A fixed number divided by a larger and larger number shrinks toward 0.
  a: 'Horizontal asymptote: y = 0.'
  check: g(1000) = [[5|1002]] ≈ 0.005 and g(−1000) = [[5|−998]] ≈ −0.005 (both rounded). Both far ends hug 0.
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-1-a-number-over-a-line
- title: 'Rung 2: equal degrees, read the two front numbers'
  q: 'Find the horizontal asymptote of h(x) = [[9x + 2|3x − 4]]. In plain words: what steady height do the outputs approach when x is huge?'
  steps:
  - do: 'Degrees: 9x + 2 has degree 1 and 3x − 4 has degree 1.'
    because: Each has x to the first power as its highest power.
  - do: 'Compare: the degrees are equal.'
    because: Equal degrees means the answer is a ratio of leading coefficients.
  - do: 'Leading coefficients: 9 on the top, 3 on the bottom.'
    because: These are the numbers in front of the highest power on each side.
  - do: 'Divide: 9 ÷ 3 = 3. The horizontal asymptote is y = 3.'
    because: Far out the fraction behaves like [[9x|3x]] = 3.
  a: 'Horizontal asymptote: y = 3.'
  check: h(100) = [[902|296]] ≈ 3.047 and h(1000) = [[9002|2996]] ≈ 3.005 (both rounded). The outputs close in on 3.
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-2-equal-degrees-read-the-two-front-numbers
- title: 'Rung 3: leading terms that are not written first'
  q: 'Find the horizontal asymptote of k(x) = [[5 + 2x − 6x²|3x² + x + 1]]. In plain words: what height does the graph settle at far out?'
  steps:
  - do: 'Find the highest power on the top: it is x², in the term −6x². The degree is 2.'
    because: The leading term is the one with the highest power, wherever it is written. Here it is written last.
  - do: 'Find the highest power on the bottom: x², in the term 3x². The degree is 2.'
    because: The bottom is already written with its highest power first.
  - do: 'Compare: the degrees are equal.'
    because: So the answer is the ratio of the leading coefficients.
  - do: 'Leading coefficients: −6 on the top, with its sign, and 3 on the bottom.'
    because: The sign belongs to the coefficient. Dropping it would put the asymptote on the wrong side of the x-axis.
  - do: 'Divide: −6 ÷ 3 = −2. The horizontal asymptote is y = −2.'
    because: A negative divided by a positive is negative.
  a: 'Horizontal asymptote: y = −2.'
  check: k(100) = [[−59795|30101]] ≈ −1.986 and k(1000) = [[−5997995|3001001]] ≈ −1.999 (both rounded). The outputs close in on −2. The tempting answer 5 ÷ 3, from the first written numbers, is nowhere near these values.
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-3-leading-terms-that-are-not-written-first
- title: 'Rung 4: factored form'
  q: 'Find the horizontal asymptote of m(x) = [[(2x − 1)(x + 3)|(x − 2)(4x + 5)]]. In plain words: what height do the outputs settle at when x is huge?'
  steps:
  - do: 'Leading term of the top: multiply the x terms of the two brackets, 2x · x = 2x². The degree is 2 and the leading coefficient is 2.'
    because: When brackets are multiplied out, the highest power comes only from multiplying the highest terms together. You do not need the rest of the expansion.
  - do: 'Leading term of the bottom: x · 4x = 4x². The degree is 2 and the leading coefficient is 4.'
    because: The same shortcut on the bottom.
  - do: 'Compare: the degrees are equal.'
    because: So divide the leading coefficients.
  - do: 'Divide: 2 ÷ 4 = [[1|2]]. The horizontal asymptote is y = [[1|2]].'
    because: '[[2|4]] reduces to [[1|2]]. A fraction is a perfectly good height for a horizontal line.'
  a: 'Horizontal asymptote: y = [[1|2]].'
  check: 'Multiplying out fully gives [[2x² + 5x − 3|4x² − 3x − 10]], with the same leading coefficients 2 and 4. With numbers: m(100) = [[20497|39690]] ≈ 0.516 and m(1000) = [[2004997|3996990]] ≈ 0.502 (both rounded). The outputs close in on 0.5.'
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-4-factored-form
- title: 'Rung 5: a first slant asymptote'
  q: 'Find the slant asymptote of n(x) = [[x² + 3x + 5|x + 1]]. In plain words: far out, which tilted line does the graph follow?'
  steps:
  - do: 'Degrees: the top has degree 2 and the bottom has degree 1. The top''s degree is exactly one more.'
    because: 'That is the slant case: there is no horizontal asymptote, and division gives the line.'
  - do: 'Divide the leading terms: x² ÷ x = x. Write x as the first piece of the quotient.'
    because: Polynomial division starts by asking what times the bottom's leading term gives the top's leading term.
  - do: 'Multiply back and subtract: x(x + 1) = x² + x, and (x² + 3x + 5) − (x² + x) = 2x + 5.'
    because: Subtracting removes the x² term and shows what is still left to divide.
  - do: 'Divide the leading terms again: 2x ÷ x = 2. The quotient is now x + 2.'
    because: The same question, asked of what is left.
  - do: 'Multiply back and subtract: 2(x + 1) = 2x + 2, and (2x + 5) − (2x + 2) = 3.'
    because: "3 has degree 0, lower than the bottom's degree 1, so the division stops. The remainder is 3."
  - do: 'Rewrite the function: n(x) = x + 2 + [[3|x + 1]].'
    because: Top ÷ bottom equals the quotient plus the remainder over the bottom.
  - do: Drop the leftover fraction. The slant asymptote is y = x + 2.
    because: '[[3|x + 1]] has the stronger bottom, so it goes to 0 far out and only the line remains.'
  a: |-
    Slant asymptote: y = x + 2.
    Horizontal asymptote: none.
  check: 'Multiply back: (x + 2)(x + 1) + 3 = x² + 3x + 2 + 3 = x² + 3x + 5, the original top. With numbers: n(100) = [[10305|101]] ≈ 102.03 (rounded), and the line gives 100 + 2 = 102. The gap is [[3|101]] ≈ 0.03.'
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 2
      xr:
      - -10
      - 10
      yr:
      - -10
      - 12
      points:
      - - -9
        - -7.375
        - (−9, −7.375)
      - - -4
        - -3
        - (−4, −3)
      - - -2
        - -3
        - (−2, −3)
      - - 0
        - 5
        - (0, 5)
      - - 2
        - 5
        - (2, 5)
      - - 7
        - 9.375
        - (7, 9.375)
    caption: The dots are points of n(x). Near x = −1 they stray from the line y = x + 2, and at the far ends they sit close to it.
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-5-a-first-slant-asymptote
- title: 'Rung 6: a missing term and a leading coefficient'
  q: 'Find the slant asymptote of t(x) = [[2x² − 5|x − 3]]. In plain words: far out, which tilted line does the graph follow?'
  steps:
  - do: 'Degrees: top 2, bottom 1. The top''s degree is exactly one more, so divide.'
    because: A gap of exactly one means a slant asymptote.
  - do: 'Rewrite the top with a placeholder: 2x² + 0x − 5.'
    because: The top has no x term. Writing 0x keeps like terms lined up during the subtraction.
  - do: 'Divide the leading terms: 2x² ÷ x = 2x. Multiply back: 2x(x − 3) = 2x² − 6x. Subtract: (2x² + 0x − 5) − (2x² − 6x) = 6x − 5.'
    because: "0x − (−6x) = 6x. Subtracting a negative adds."
  - do: 'Divide the leading terms again: 6x ÷ x = 6. The quotient is now 2x + 6. Multiply back: 6(x − 3) = 6x − 18. Subtract: (6x − 5) − (6x − 18) = 13.'
    because: −5 − (−18) = −5 + 18 = 13. A plain number has lower degree than the bottom, so the division stops.
  - do: 'Rewrite the function: t(x) = 2x + 6 + [[13|x − 3]].'
    because: Quotient plus remainder over the bottom.
  - do: Drop the leftover fraction. The slant asymptote is y = 2x + 6.
    because: '[[13|x − 3]] goes to 0 far out.'
  a: |-
    Slant asymptote: y = 2x + 6.
    Horizontal asymptote: none.
  check: 'Multiply back: (2x + 6)(x − 3) + 13 = 2x² − 6x + 6x − 18 + 13 = 2x² − 5, the original top. With numbers: t(100) = [[19995|97]] ≈ 206.13 (rounded), and the line gives 2(100) + 6 = 206. The gap is [[13|97]] ≈ 0.13.'
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-6-a-missing-term-and-a-leading-coefficient
- title: 'Rung 7: a degree 3 top over a degree 2 bottom'
  q: 'Find the slant asymptote of w(x) = [[x³ − 2x² + 4|x² + 1]]. In plain words: far out, which tilted line does the graph follow?'
  steps:
  - do: 'Degrees: top 3, bottom 2. The top''s degree is exactly one more, so divide.'
    because: The slant case depends on the gap between the degrees being 1, not on the degrees being 2 and 1.
  - do: 'Rewrite the top with a placeholder: x³ − 2x² + 0x + 4.'
    because: The top has no x term, and the subtraction is safer with every power present.
  - do: 'Divide the leading terms: x³ ÷ x² = x. Multiply back: x(x² + 1) = x³ + x. Subtract: (x³ − 2x² + 0x + 4) − (x³ + x) = −2x² − x + 4.'
    because: "0x − x = −x. The x³ terms cancel, as they should."
  - do: 'Divide the leading terms again: −2x² ÷ x² = −2. The quotient is now x − 2. Multiply back: −2(x² + 1) = −2x² − 2. Subtract: (−2x² − x + 4) − (−2x² − 2) = −x + 6.'
    because: "4 − (−2) = 6. The leftover −x + 6 has degree 1, lower than the bottom's degree 2, so the division stops here."
  - do: 'Rewrite the function: w(x) = x − 2 + [[−x + 6|x² + 1]].'
    because: Quotient plus remainder over the bottom. The remainder may contain x, as long as its degree is below the bottom's.
  - do: Drop the leftover fraction. The slant asymptote is y = x − 2.
    because: The leftover has degree 1 over degree 2, so its bottom is stronger and it goes to 0 far out.
  a: |-
    Slant asymptote: y = x − 2.
    Horizontal asymptote: none.
  check: 'Multiply back: (x − 2)(x² + 1) + (−x + 6) = x³ + x − 2x² − 2 − x + 6 = x³ − 2x² + 4, the original top. With numbers: w(100) = [[980004|10001]] ≈ 97.99 (rounded), and the line gives 100 − 2 = 98. The curve sits about 0.01 below the line.'
  id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/ladder/rung-7-a-degree-3-top-over-a-degree-2-bottom
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/flash/before-you-look-for-a-horizontal
  q: Before you look for a horizontal or slant asymptote, what two numbers do you write down first?
  a: |-
    The degree of the top and the degree of the bottom: the highest power of x in each.
    Think of a tug of war. Each side's strength is its highest power of x, and the stronger side decides what the graph does when x is huge.
- id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/flash/what-is-the-horizontal-asymptote-of
  q: What is the horizontal asymptote of [[6x² + 1|2x² − 5]]?
  a: |-
    y = 3.
    The degrees are equal (both 2), so the tug of war is a tie.
    Divide the leading coefficients: [[6|2]] = 3.
- id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/flash/for-7x-2-x3-1
  q: For [[7x + 2|x³ − 1]], why is y = 7 the wrong horizontal asymptote, and what is the right one?
  a: |-
    The right answer is y = 0.
    The top has degree 1 and the bottom has degree 3, so the bottom is stronger and the fraction shrinks toward 0.
    Dividing leading coefficients works only when the two degrees are equal.
- id: college-algebra/rational-functions/horizontal-and-slant-asymptotes/flash/when-does-a-graph-have-a
  q: When does a graph have a slant asymptote, and how do you find it?
  a: |-
    When the top's degree is exactly one more than the bottom's degree.
    Divide the top by the bottom and keep the quotient without the remainder.
    For [[x² + 3x + 1|x + 1]] the quotient is x + 2 with remainder −1, so the slant asymptote is y = x + 2.
```
