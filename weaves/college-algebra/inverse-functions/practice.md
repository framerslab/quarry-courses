---
id: "5ed7f2f0-33ab-5682-9ea2-0618c8a55e06"
slug: practice
title: 'Inverse functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverse functions: practice

## Worked examples

```quarry-examples
- title: A table read backward
  q: The first picture is the table of a function h. (a) Is h a one-to-one function? (b) Find h^{−1}(6). (c) Give the domain and the range of h^{−1}.
  steps:
  - do: 'Say what each part asks. Part (a): does any output appear twice? Part (b): h^{−1}(6) means the output of h is 6; find the input that gave it. Part (c): list the inputs and the outputs of h^{−1}.'
    because: An inverse function takes an output back to its input, so every question about h^{−1} is a question about h read backward.
  - do: 'Scan the output row of the first table: 8, 3, 10, 6, 1. No number repeats, so h is a one-to-one function.'
    because: A repeated output would mean two inputs share it, and the inverse would not know which input to return.
  - do: Find 6 in the output row of the first table. It sits under the input 4, so h(4) = 6 and h^{−1}(6) = 4.
    because: f(a) = b gives f^{−1}(b) = a.
  - do: 'Swap the two rows of the table to get the table of h^{−1}, shown in the second picture: inputs 8, 3, 10, 6, 1 and outputs 1, 2, 3, 4, 5.'
    because: Each pair (a, b) of h becomes the pair (b, a) of h^{−1}.
  - do: 'Read the domain and the range off the second table. The domain of h^{−1} is its input row: 8, 3, 10, 6, 1. The range of h^{−1} is its output row: 1, 2, 3, 4, 5.'
    because: The inputs of h^{−1} are the outputs of h, so the domain and the range trade places.
  a: |-
    (a) Yes, h is a one-to-one function.
    (b) h^{−1}(6) = 4.
    (c) Domain of h^{−1}: the numbers 1, 3, 6, 8, 10. Range of h^{−1}: the numbers 1, 2, 3, 4, 5.
  check: 'Run the round trip. h^{−1}(6) = 4, and the first table gives h(4) = 6, the number you started with. The second table agrees: its column under 6 holds 4. The domain of h^{−1} also holds five numbers, the same count as the outputs of h.'
  visuals:
  - kind: fntable
    params:
      in: x
      out: h(x)
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 8
      - 3
      - 10
      - 6
      - 1
      solve: 6
    caption: The output 6 appears once, under the input 4.
  - kind: fntable
    params:
      in: x
      out: h^{−1}(x)
      x:
      - 8
      - 3
      - 10
      - 6
      - 1
      "y":
      - 1
      - 2
      - 3
      - 4
      - 5
      eval:
      - 6
    caption: 'The same table with its rows swapped: the column under 6 now holds 4.'
  id: college-algebra/inverse-functions/example/a-table-read-backward
- title: 'A linear function: find the inverse, prove it, and match a point'
  q: Find the inverse function of f(x) = 4x − 6. Prove your answer by composing both ways. Then say which point on the graph of f^{−1} matches the point (3, 6) on the graph of f.
  steps:
  - do: Say what is asked. Find the rule that takes each output of f back to its input. Then show that f followed by that rule, and that rule followed by f, both return the starting x.
    because: Two functions are inverses only when both orders of composition give x.
  - do: Write y = 4x − 6.
    because: y is a shorter name for the output f(x).
  - do: 'Swap x and y: x = 4y − 6.'
    because: The inverse trades the roles of input and output, so the two letters trade places.
  - do: 'Add 6 to both sides: x + 6 = 4y.'
    because: In 4y − 6 the subtraction happened last, so it is undone first, and doing it to both sides keeps the equation balanced.
  - do: 'Divide both sides by 4: y = [[x + 6|4]]. So f^{−1}(x) = [[x + 6|4]].'
    because: Dividing by 4 undoes multiplying by 4 and leaves y alone.
  - do: 'Compose in the first order: f(f^{−1}(x)) = 4·[[x + 6|4]] − 6 = (x + 6) − 6 = x.'
    because: Multiplying by 4 cancels the division by 4, then the 6s cancel.
  - do: 'Compose in the second order: f^{−1}(f(x)) = [[(4x − 6) + 6|4]] = [[4x|4]] = x.'
    because: The −6 and +6 cancel on top, then 4x divided by 4 is x.
  - do: Match the point. (3, 6) is on the graph of f because f(3) = 4·3 − 6 = 6. Swap its coordinates to get (6, 3) on the graph of f^{−1}.
    because: Each point (a, b) of f becomes (b, a) of f^{−1}, its mirror image in the line y = x.
  a: |-
    f^{−1}(x) = [[x + 6|4]]
    Both compositions return x, so the two functions are inverses.
    The point (3, 6) on the graph of f matches (6, 3) on the graph of f^{−1}.
  check: Use numbers in place of letters. f(5) = 4·5 − 6 = 14, and f^{−1}(14) = [[14 + 6|4]] = [[20|4]] = 5, the starting input. For the point, f^{−1}(6) = [[6 + 6|4]] = [[12|4]] = 3, so (6, 3) is on the graph of f^{−1}.
  visual:
    kind: graph
    params:
      fn: line
      m: 4
      c: -6
      xr:
      - -2
      - 8
      yr:
      - -2
      - 8
      compare:
        fn: line
        m: 0.25
        c: 1.5
      points:
      - - 3
        - 6
        - (3, 6)
      - - 6
        - 3
        - (6, 3)
      - - 2
        - 2
        - (2, 2)
    caption: 'The steep line is f and the dashed line is f^{−1}: (3, 6) and (6, 3) mirror each other, and the two lines meet at (2, 2) on the line y = x.'
  id: college-algebra/inverse-functions/example/a-linear-function-find-the-inverse-prove-it-and-match-a-point
- title: A fraction formula, and the range found through the inverse
  q: Find the inverse function of f(x) = [[2x + 1|x − 3]]. Then give the domain and the range of f.
  steps:
  - do: Say what is asked. Find the rule that takes each output of f back to its input. Then list the inputs f accepts (its domain) and the outputs f can produce (its range).
    because: Naming the goal first tells you when you are done.
  - do: Write y = [[2x + 1|x − 3]].
    because: y is a shorter name for the output f(x).
  - do: 'Swap x and y: x = [[2y + 1|y − 3]].'
    because: The inverse trades the roles of input and output, so the two letters trade places.
  - do: 'Multiply both sides by (y − 3): x(y − 3) = 2y + 1.'
    because: Multiplying by the bottom clears the fraction, and doing it to both sides keeps the equation balanced.
  - do: 'Distribute the x: xy − 3x = 2y + 1.'
    because: The x in front multiplies each term inside the parentheses.
  - do: 'Gather every term that contains y on the left and everything else on the right. Subtract 2y from both sides and add 3x to both sides: xy − 2y = 3x + 1.'
    because: y appears in two places, and it can be isolated only after all of its terms are on one side.
  - do: 'Factor y out of the left side: y(x − 2) = 3x + 1.'
    because: xy − 2y is y times x minus y times 2, so y is a common factor. Now y appears only once.
  - do: 'Divide both sides by (x − 2): y = [[3x + 1|x − 2]]. So f^{−1}(x) = [[3x + 1|x − 2]].'
    because: Dividing undoes the multiplication by (x − 2) and leaves y alone.
  - do: 'Find the domain of f. Set its bottom equal to 0: x − 3 = 0 gives x = 3. This finds the one input that would make the bottom zero, so it is thrown out. Plugging it in shows why: f(3) would be [[7|0]], which has no value. Domain of f: all real numbers except 3.'
    because: Division by zero has no answer, and nothing else in the formula limits x.
  - do: 'Find the domain of f^{−1} the same way: x − 2 = 0 gives x = 2, and f^{−1}(2) would be [[7|0]]. Domain of f^{−1}: all real numbers except 2.'
    because: The same division rule applies to the inverse formula.
  - do: 'Hand that set to f as its range. Range of f: all real numbers except 2.'
    because: The inputs of f^{−1} are the outputs of f, so the domain of one is the range of the other.
  a: |-
    f^{−1}(x) = [[3x + 1|x − 2]]
    Domain of f: all real numbers except 3
    Range of f: all real numbers except 2
  check: 'Round trip with a number: f(4) = [[2·4 + 1|4 − 3]] = [[9|1]] = 9, and f^{−1}(9) = [[3·9 + 1|9 − 2]] = [[28|7]] = 4, the starting input. For the range, try to make f produce 2: [[2x + 1|x − 3]] = 2 gives 2x + 1 = 2x − 6, which says 1 = −6. That is never true, so 2 is not an output of f.'
  id: college-algebra/inverse-functions/example/a-fraction-formula-and-the-range-found-through-the-inverse
- title: One order works, the other fails
  q: Let f(x) = x² with every real number allowed as an input, and let g(x) = √{x}. Are f and g inverses of each other? If not, repair f so that they are.
  steps:
  - do: 'Say what is asked. Inverses must return the starting number in both orders: f(g(x)) = x and g(f(x)) = x, for every allowed input.'
    because: One order alone is not enough to call two functions inverses.
  - do: 'Test the first order. g accepts only x >= 0, and f(g(x)) = (√{x})² = x. With a number: g(9) = 3 and f(3) = 9. This order passes.'
    because: Squaring a square root returns the number under the root.
  - do: Test the second order with a negative input. f(−3) = (−3)² = 9, and g(9) = √{9} = 3. You started at −3 and came back at 3. This order fails.
    because: The symbol √ always returns the root that is 0 or positive, so it cannot return −3.
  - do: Name the cause. f(−3) = 9 and f(3) = 9, so f is not a one-to-one function. In the picture, the horizontal line y = 9 meets the graph twice, so f fails the horizontal line test.
    because: When two inputs share an output, no rule can send that output back to both.
  - do: 'Repair f with a restricted domain: keep only x >= 0. Now each output comes from one input, and g(f(x)) = √{x²} = x for every x >= 0. With a number: f(3) = 9 and g(9) = 3.'
    because: Keeping the right half of the U removes the second input that shared each output.
  - do: Compare domains and ranges. The repaired f has domain x >= 0 and range y >= 0. g has domain x >= 0 and range y >= 0. The domain of each is the range of the other.
    because: The inputs of an inverse function are the outputs of the original function.
  a: |-
    No, not with all real numbers as inputs of f: g(f(−3)) = 3, not −3.
    With the restricted domain x >= 0 on f, yes: f^{−1}(x) = √{x}.
  check: 'Test the repaired pair at a fresh number in each order: g(f(5)) = √{25} = 5 and f(g(16)) = 4² = 16. Both return the starting number. The input −3 that caused the failure is no longer in the domain of f.'
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - -4
      - 4
      yr:
      - -1
      - 10
      hlines:
      - 9
      points:
      - - -3
        - 9
        - (−3, 9)
      - - 3
        - 9
        - (3, 9)
    caption: The flat line at height 9 meets the graph at two points, so the output 9 has two inputs.
  id: college-algebra/inverse-functions/example/one-order-works-the-other-fails
- title: A shifted square with a restricted domain
  q: The function f(x) = x² − 4 is given the restricted domain x >= 0. (a) Explain why the restriction is needed. (b) Find f^{−1}(x) with its domain and its range. (c) Say what changes if the kept piece is x <= 0 instead.
  steps:
  - do: Say what is asked. Show that f cannot be undone without the restriction, find the undoing rule for the kept piece, and then see how the answer depends on which piece is kept.
    because: The restricted domain is part of the function, so it shapes the inverse.
  - do: 'Test two inputs without the restriction: f(3) = 3² − 4 = 5 and f(−3) = (−3)² − 4 = 5. Two inputs share the output 5, so the full U fails the horizontal line test. With x >= 0, only the input 3 remains.'
    because: An inverse function can return only one input for each output.
  - do: 'Find the range of the kept piece. A square is never below 0, so x² − 4 is never below −4, and the lowest output is f(0) = −4. Range of f: y >= −4.'
    because: The range of f will become the domain of f^{−1}.
  - do: 'Write y = x² − 4, then swap x and y: x = y² − 4.'
    because: The inverse trades the roles of input and output.
  - do: 'Add 4 to both sides: x + 4 = y².'
    because: The subtraction happened last, so it is undone first.
  - do: 'Take the square root of both sides. Both √{x + 4} and −√{x + 4} square to x + 4: y = √{x + 4} or y = −√{x + 4}.'
    because: A number and its negative have the same square, so undoing a square gives two candidates.
  - do: 'Choose the sign. The outputs of f^{−1} are the inputs of f, and those are x >= 0. So keep the root that is 0 or positive: f^{−1}(x) = √{x + 4}.'
    because: The restricted domain of f is the range of f^{−1}, and it decides the sign of the root.
  - do: 'State the domain and the range of f^{−1}. Domain: x >= −4. Range: y >= 0. The formula agrees, since √{x + 4} needs x + 4 >= 0.'
    because: The domain and the range trade places between f and f^{−1}.
  - do: 'For part (c), keep x <= 0 instead. The algebra is the same up to the two candidates, but now the outputs of the inverse must be 0 or negative, so f^{−1}(x) = −√{x + 4}. Test: f(−3) = 5 and −√{5 + 4} = −3.'
    because: A different kept piece means a different range for the inverse, and so the other sign.
  a: |-
    (a) Without it, f(3) = 5 and f(−3) = 5, so f is not a one-to-one function.
    (b) f^{−1}(x) = √{x + 4}, with domain x >= −4 and range y >= 0.
    (c) With x <= 0 kept, f^{−1}(x) = −√{x + 4}.
  check: 'Round trip on the kept piece: f(3) = 3² − 4 = 5 and f^{−1}(5) = √{5 + 4} = √{9} = 3. The other order: f^{−1}(0) = √{4} = 2 and f(2) = 2² − 4 = 0. The pictures agree: the point (3, 5) on the first graph is the point (5, 3) on the second.'
  visuals:
  - kind: graph
    params:
      fn: square
      k: -4
      xr:
      - 0
      - 4
      yr:
      - -5
      - 8
      points:
      - - 0
        - -4
        - (0, −4)
      - - 2
        - 0
        - (2, 0)
      - - 3
        - 5
        - (3, 5)
    caption: The kept piece of f starts at (0, −4) and only rises, so no height is used twice.
  - kind: graph
    params:
      fn: sqrt
      h: -4
      xr:
      - -5
      - 8
      yr:
      - -1
      - 4
      marks:
      - domain
      - range
      points:
      - - -4
        - 0
        - (−4, 0)
      - - 0
        - 2
        - (0, 2)
      - - 5
        - 3
        - (5, 3)
    caption: The inverse carries the same three points with their coordinates swapped, and its domain starts at −4.
  id: college-algebra/inverse-functions/example/a-shifted-square-with-a-restricted-domain
```

## Traps

```quarry-traps
- Reading f^{−1}(x) as [[1|f(x)]]. The −1 is a label for the inverse function, not a power. For f(x) = 2x, f^{−1}(8) = 4, while [[1|f(8)]] = [[1|16]].
- Checking only one order of composition. f(x) = x² and g(x) = √{x} give f(g(x)) = x, yet g(f(−3)) = 3. Compose both ways before calling two functions inverses.
- Mixing up the two line tests. The vertical line test asks whether a graph is a function at all. The horizontal line test asks whether that function is a one-to-one function and so has an inverse function.
- Swapping x and y and then stopping. After the swap you must still solve for y. The equation x = 4y − 6 describes the inverse but does not yet give its formula; solving it gives y = [[x + 6|4]].
- Undoing the steps in the order they were done. For f(x) = 2x + 3, the inverse subtracts 3 first and then divides by 2, giving [[x − 3|2]], not [[x|2]] − 3.
- 'Leaving ± in the inverse of a squared function. An inverse function gives one output, so the restricted domain picks the sign: keep the sign whose outputs land in that domain. For x² itself, x >= 0 gives the positive root and x <= 0 gives the negative root.'
- Copying the domain of f as the domain of f^{−1}. The domain of f^{−1} is the range of f, which is often a different set. For f(x) = x² − 4 with x >= 0, the inverse √{x + 4} accepts x >= −4, which is the range of f.
- 'Mirroring the graph in the x-axis or the y-axis. The mirror for an inverse is the line y = x: the point (a, b) becomes (b, a), not (a, −b) or (−a, b).'
```

## Quick checks

```quarry-quick
- q: f has an inverse function and f(2) = 9. What is f^{−1}(9)?
  a: f^{−1}(9) = 2, because the inverse function sends each output back to the input it came from.
  id: college-algebra/inverse-functions/quick/if-f-2-9-what-is
- q: For f(x) = 5x, is f^{−1}(x) equal to [[1|5x]]?
  a: No. f^{−1}(x) = [[x|5]], because undoing multiply by 5 is divide by 5. The −1 is a label, not a power.
  id: college-algebra/inverse-functions/quick/for-f-x-5x-is-f-1-x
- q: f(x) = x + 4 and g(x) = x − 4. Compose both ways. Are they inverses?
  a: Yes. f(g(x)) = (x − 4) + 4 = x and g(f(x)) = (x + 4) − 4 = x, so both orders return x.
  id: college-algebra/inverse-functions/quick/f-x-x-4-and
- q: The horizontal line y = 2 crosses the graph of g at x = 1 and at x = 5. Is g a one-to-one function?
  a: No. g(1) = 2 and g(5) = 2, so two inputs share an output and the graph fails the horizontal line test.
  id: college-algebra/inverse-functions/quick/the-horizontal-line-y-2
- q: A one-to-one function f has domain x >= 1 and range y >= 0. What are the domain and the range of f^{−1}?
  a: |-
    Domain of f^{−1}: x >= 0
    Range of f^{−1}: y >= 1
    The two sets trade places, because the inputs of f^{−1} are the outputs of f.
  id: college-algebra/inverse-functions/quick/f-has-domain-x-1
- q: The point (−2, 6) is on the graph of a one-to-one function f. Which point must be on the graph of f^{−1}?
  a: (6, −2), because each point (a, b) becomes (b, a), its mirror image in the line y = x.
  id: college-algebra/inverse-functions/quick/the-point-2-6-is-on
- q: f(x) = x² with the restricted domain x <= 0. What is f^{−1}(16)?
  a: f^{−1}(16) = −4. Both 4 and −4 have the square 16, but only −4 is in the restricted domain.
  id: college-algebra/inverse-functions/quick/f-x-x2-with-the-restricted
- q: Find the inverse function of f(x) = 3x + 12.
  a: 'f^{−1}(x) = [[x − 12|3]]. Swap to get x = 3y + 12, subtract 12, then divide by 3. Check: f(1) = 15 and f^{−1}(15) = [[3|3]] = 1.'
  id: college-algebra/inverse-functions/quick/find-the-inverse-function-of-f-x
```
