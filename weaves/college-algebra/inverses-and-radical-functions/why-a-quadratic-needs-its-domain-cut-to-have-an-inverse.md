---
id: b94a9aa9-e40a-5b71-9bdd-d8168f655361
slug: why-a-quadratic-needs-its-domain-cut-to-have-an-inverse
title: Why a quadratic needs its domain cut to have an inverse
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Why a quadratic needs its domain cut to have an inverse

## In plain words

Picture a machine that squares numbers. Put in 3 and 9 comes out. Put in −3 and 9 comes out again. Now run the machine backward: hand it 9 and ask what went in. It cannot answer, because two different numbers made 9. An inverse function is that backward machine, and it must give one clear answer every time. The fix is to agree ahead of time to use only half of the inputs, for example only 0 and up. Then 9 can only have come from 3. On the graph, you keep one half of the U-shaped curve, split at its turning point, the vertex. The inputs you keep are called the restricted domain.

## Picture

```quarry-visual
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
  - 4
  marks:
  - vertex
  points:
  - - -2
    - 4
    - (−2, 4)
  - - 2
    - 4
    - (2, 4)
  - - 0
    - 0
    - vertex (0, 0)
caption: The horizontal line at height 4 meets y = x² twice, once on each side of the vertex, so the output 4 comes from two inputs.
```

![The graph of y = x² for x from −4 to 4, with the vertex marked.](./assets/diagrams/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse-picture-1.svg)

## Why it works

A parabola is a mirror image of itself across the vertical line through its vertex. Step the same distance d to the left and to the right of the vertex, to h − d and h + d, and the squared part is (−d)² on one side and d² on the other. Those are equal, so the two outputs are equal. Every output except the vertex's own comes from two inputs, one on each side. Keeping one side keeps exactly one input from each pair. Cut anywhere else and you keep both inputs of some pair, or lose outputs for no reason.

## The rule

A quadratic f(x) = a(x − h)² + k, with a ≠ 0, has its vertex at (h, k). On all real numbers it is not a one-to-one function, so it has no inverse function. On the restricted domain x >= h (the right half) or x <= h (the left half) it is a one-to-one function, so it has an inverse function. The range does not change: y >= k when a > 0, and y <= k when a < 0.

## How to do it

1. Find the vertex (h, k). In the form a(x − h)² + k, read it off, remembering that the sign inside the parentheses is the opposite of h. In the form ax² + bx + c, compute h = −[[b|2a]], then k = f(h).
2. Picture the vertical line x = h through the vertex. It splits the parabola into a left half and a right half that mirror each other.
3. Choose one half. If the problem names a side, use that side. If it does not, keep the right half.
4. Write the restricted domain: x >= h, which is [h, ∞), for the right half, or x <= h, which is (−∞, h], for the left half. The vertex stays in either way.
5. Write the range. If a is positive the parabola opens up and the range is y >= k. If a is negative it opens down and the range is y <= k.
6. Check with two inputs the same distance from h, such as h − 1 and h + 1. They give the same output, and only one of them is still allowed.

## Table

```quarry-table
head:
- Function
- Vertex
- Right half
- Left half
- Range
rows:
- - x²
  - (0, 0)
  - x >= 0
  - x <= 0
  - y >= 0
- - (x − 5)²
  - (5, 0)
  - x >= 5
  - x <= 5
  - y >= 0
- - (x + 3)² − 2
  - (−3, −2)
  - x >= −3
  - x <= −3
  - y >= −2
- - −2(x − 1)² + 8
  - (1, 8)
  - x >= 1
  - x <= 1
  - y <= 8
```

## Worked example

```quarry-example
title: Cutting (x − 2)² + 1 at its vertex
q: 'Let f(x) = (x − 2)² + 1. First show that f, used on all real numbers, is not a one-to-one function. Then cut its domain at the vertex, keeping the right half, and give the restricted domain and the range. In plain words: find two different inputs with the same output, then choose which inputs to keep so that this can never happen.'
steps:
- do: Read the vertex off the formula. f(x) = (x − 2)² + 1 matches a(x − h)² + k with a = 1, h = 2 and k = 1. The vertex is (2, 1).
  because: 'The squared part (x − 2)² is smallest, namely 0, when x = 2, and then f(2) = 0 + 1 = 1. The sign inside the parentheses is the opposite of h: x − 2 means h = 2.'
- do: 'Pick two inputs the same distance from 2, one on each side: x = 0 and x = 4. Each is 2 units from the vertex.'
  because: The parabola is a mirror image across the line x = 2, so a mirrored pair like this is where a repeated output shows up.
- do: Compute both outputs. f(0) = (0 − 2)² + 1 = (−2)² + 1 = 4 + 1 = 5. f(4) = (4 − 2)² + 1 = 2² + 1 = 4 + 1 = 5.
  because: 'Squaring erases the sign: (−2)² and 2² are both 4.'
- do: 'Conclude that f on all real numbers is not a one-to-one function: the inputs 0 and 4 are different, and both give 5.'
  because: A one-to-one function never sends two inputs to the same output. On the first graph, the horizontal line at height 5 meets the parabola at (0, 5) and at (4, 5).
- do: Cut at the vertex and keep the right half. The restricted domain is x >= 2, which is [2, ∞) in interval notation.
  because: To the right of the vertex the curve only climbs, so no height can come up twice. The 2 itself stays in, because the output 1 is made by the input 2 alone.
- do: Look again at the pair from step 3. The input 0 is less than 2, so it is no longer allowed. The input 4 is still allowed. The output 5 now comes from 4 and from nothing else.
  because: The cut removes exactly one input from every mirrored pair. The second graph shows the line at height 5 meeting the kept half once.
- do: 'Write the range: y >= 1, which is [1, ∞).'
  because: a = 1 is positive, so the parabola opens up and the vertex is its lowest point. (x − 2)² is never negative, so f(x) is never below 0 + 1 = 1, and the right half alone still climbs through every height from 1 upward.
a: |-
  On all real numbers f is not a one-to-one function, because f(0) = 5 and f(4) = 5.
  Restricted domain: x >= 2, or [2, ∞).
  Range: y >= 1, or [1, ∞).
  On this restricted domain f is a one-to-one function, so it has an inverse function.
check: 'A second way, with algebra instead of the picture. Ask which inputs give the output 5: solve (x − 2)² + 1 = 5. Subtract 1 from both sides: (x − 2)² = 4. Two numbers square to 4, so x − 2 = 2 or x − 2 = −2, which gives x = 4 or x = 0. On all real numbers that is two inputs. On x >= 2 only x = 4 is allowed, so it is one input. The table of the kept half agrees: read along its output row and the numbers only rise, with none appearing twice.'
visuals:
- kind: graph
  params:
    fn: square
    h: 2
    k: 1
    xr:
    - -1
    - 5
    yr:
    - 0
    - 11
    hlines:
    - 5
    marks:
    - vertex
    points:
    - - 0
      - 5
      - (0, 5)
    - - 4
      - 5
      - (4, 5)
    - - 2
      - 1
      - vertex (2, 1)
  caption: 'Before the cut: the line at height 5 meets the parabola at x = 0 and at x = 4.'
- kind: graph
  params:
    fn: square
    h: 2
    k: 1
    xr:
    - 2
    - 5
    yr:
    - 0
    - 11
    hlines:
    - 5
    marks:
    - vertex
    points:
    - - 4
      - 5
      - (4, 5)
    - - 2
      - 1
      - vertex (2, 1)
  caption: 'After the cut: only the half with x >= 2 is drawn, and the line at height 5 meets it once.'
- kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - 2
    - 3
    - 4
    - 5
    "y":
    - 1
    - 2
    - 5
    - 10
    solve: 5
  caption: On the kept half the output 5 sits in one cell, under the input 4.
id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/example
```

## The trap

Cutting at x = 0 out of habit. That works only when the vertex sits on the y-axis, as in x² or x² + 5. For (x − 4)², the inputs 3 and 5 are both positive and both give 1, so x >= 0 fixes nothing. Find the vertex first, every time, and cut at its x value h.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Look at the right half of y = x², drawn here starting at the vertex (0, 0). The horizontal line at height 4 meets it once, at (2, 4). On the full parabola the same line also meets the left half, at (−2, 4). Erasing the left half is what cutting the domain means. The curve that is left passes the horizontal line test, so it is the graph of a one-to-one function.
  visual:
    kind: graph
    params:
      fn: square
      xr:
      - 0
      - 4
      yr:
      - -1
      - 10
      hlines:
      - 4
      marks:
      - vertex
      - domain
      - range
      points:
      - - 2
        - 4
        - (2, 4)
      - - 0
        - 0
        - vertex (0, 0)
    caption: 'Only the right half is drawn: the line at height 4 now meets the curve once.'
- label: As a table
  text: 'In the table for y = x², the output 4 sits in two cells: under −2 and under 2. The arrows point up to both inputs. That is one output with two inputs, so the full table does not describe a one-to-one function. Now cover every column to the left of 0. In what is left, each output appears once.'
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
      solve: 4
    caption: The two highlighted 4s in the output row come from the inputs −2 and 2, one on each side of 0.
- label: As a story
  text: 'You hike down into a valley and up the other side. Your altimeter reads 500 feet twice: once on the way down and once on the way up. A friend who hears only the number 500 cannot tell where you are on the trail. If you both agree first that you are on the uphill half, the height alone pins down your spot. The lowest point of the valley is the vertex, and the uphill half is the restricted domain.'
- label: Run it backward
  text: An inverse function sends each output back to its input. For y = x² on all real numbers, the output 9 would have to go back to 3 and also to −3. One starting value with two arrows is not a function at all. Keep only x >= 0 and the arrow to −3 disappears. Now 9 goes back to 3 and to nothing else.
  visual:
    kind: mapping
    params:
      pairs:
      - - 9
        - 3
      - - 9
        - -3
      ok: false
    caption: Running y = x² backward, the single value 9 points to two answers, so the backward rule is not a function until the domain is cut.
- label: As a rule of thumb
  text: Fold at the vertex, keep one side. Find the x value of the vertex, h. Keep all of x ≥ h or all of x ≤ h. A domain with inputs on both sides of h works only if no two of them sit the same distance from h, so the usual cut keeps one whole side. If the problem does not say which side, keep the right side.
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of x equals x minus 2, squared, plus 1, for x at least 2. Or say: f, restricted to x greater than or equal to 2.'
sentence: The function is used only for inputs on one side of the vertex, here the inputs that are 2 or more.
math:
- f(x) = (x − 2)² + 1, x >= 2
- 'domain: [2, ∞)'
- '{x | x >= 2}'
- 'the left half instead: x <= 2, or (−∞, 2]'
- 'graph words: the right half of the parabola, starting at the vertex (2, 1)'
analogy: A road that dips into a valley and climbs out passes each height twice. Keep only the climb out, and each height marks one spot.
visual:
  kind: number_line
  params:
    lo: 2
    hi: null
    lo_closed: true
    notation: true
  caption: 'The restricted domain x >= 2: a filled dot at 2, because the vertex stays, and shading to the right.'
```

## Strategy

```quarry-strategy
title: Cutting a parabola so each output comes from one input
steps:
- Find the vertex (h, k).
- 'Pick the side to keep: the one the problem names, or the right side if it names none.'
- 'Write the restricted domain: x >= h or x <= h, with the vertex included.'
- 'Write the range from k: upward if the parabola opens up, downward if it opens down.'
- Test two inputs that mirror each other across x = h. Only one of them may still be allowed.
flow:
- ask: Is the quadratic written as a(x − h)² + k?
  "yes": Read the vertex (h, k) off it. The sign inside the parentheses is the opposite of h.
  "no": Compute h = −[[b|2a]], then k = f(h).
- ask: Does the problem already give a domain or name a side?
  "yes": Check that it stays on one side of x = h. If it does, use it. If it reaches past h, move the cut to h.
  "no": 'Keep the right half: x >= h.'
- ask: Does the parabola open up (a > 0)?
  "yes": The vertex is the lowest point. For a kept side that runs on without end, the range is y >= k when it begins at x = h, and y >= f(c) when it begins at another x, c. For a stretch with two ends, the range runs between the outputs at the two ends, each one included only if its input is kept.
  "no": The vertex is the highest point. For a kept side that runs on without end, the range is y <= k when it begins at x = h, and y <= f(c) when it begins at another x, c. For a stretch with two ends, the range runs between the outputs at the two ends, each one included only if its input is kept.
- ask: Are two allowed inputs the same distance from h on opposite sides?
  "yes": They give the same output, so the cut is in the wrong place. Move it to the vertex.
  "no": Each output comes from one input. The cut function is a one-to-one function and has an inverse function.
```

## Common mistakes

```quarry-counter
- wrong: For f(x) = (x − 4)², use the restricted domain x >= 0.
  why: The vertex is at x = 4, not 0. The inputs 3 and 5 are both allowed and f(3) = (−1)² = 1 and f(5) = 1² = 1. Two inputs still share an output.
  right: 'Cut at the vertex: x >= 4 for the right half, or x <= 4 for the left half.'
- wrong: Any smaller domain will do. For f(x) = x², use −1 <= x <= 3.
  why: That domain still has inputs on both sides of the vertex at 0. f(−1) = 1 and f(1) = 1. Making the domain smaller is not enough. An interval domain has to stay on one side of the vertex.
  right: Use x >= 0 or x <= 0. The shorter stretch 0 <= x <= 3 would also be one-to-one, but it loses every output above 9.
- wrong: For f(x) = (x + 3)² − 2, read the vertex as x = 3 and keep x >= 3.
  why: x + 3 means h = −3. The domain x >= 3 does give a one-to-one function, but it starts at f(3) = 36 − 2 = 34, so every output from −2 up to, but not including, 34 is thrown away for no reason.
  right: Keep x >= −3. The range is then all of y >= −2, the same as the whole parabola.
- wrong: For f(x) = (x − 2)² + 1 with x >= 2, write the range as y >= 2.
  why: That mixes up h and k. The 2 is the input at the vertex. The output there is f(2) = 0 + 1 = 1.
  right: 'Domain uses h: x >= 2. Range uses k: y >= 1.'
- wrong: Cut the domain of f(x) = 2x + 1 before looking for its inverse function.
  why: This is a case where the rule does not apply. A slanted line already passes the horizontal line test, so no two inputs share an output. Cutting it only discards inputs.
  right: Cut a domain only when the function fails the horizontal line test, as every parabola does.
```

## Tips

- Memory cue: fold at the vertex, keep one side.
- Quick check for any cut: h − 1 and h + 1 always give the same output, so a domain that allows both is not one-to-one. Passing this check is not proof: an interval domain must also lie wholly on one side of h.
- The vertex stays in the half you keep. Write x >= h or x <= h with a square bracket, because the output k comes from the input h alone.
- Cutting at the vertex never changes the range. Each half reaches every height the whole parabola reaches.
- Domain uses h, range uses k. Say it once before writing the answer: inputs from h, outputs from k.
- When no side is named, keep the right half. When a side is named, or the function comes with a domain, use it and check that it stays on one side of h.
- You do not need to memorize the table of cuts. Find the vertex and rebuild the answer in a few seconds.

## Reminders

```quarry-remind
- skill: One-to-one function
  text: 'Every output comes from exactly one input. On a graph, no horizontal line meets it twice. y = 2x + 1 passes. y = x² fails: the line at height 4 meets it at x = −2 and at x = 2.'
- skill: Inverse function
  text: The function that undoes another one. If f sends 3 to 9, its inverse function sends 9 back to 3.
- skill: Parabola and vertex
  text: 'The graph of a quadratic is a U-shaped curve called a parabola, and its turning point is the vertex. For a(x − h)² + k the vertex is (h, k), with the opposite sign inside: (x + 3)² − 2 is (x − (−3))² − 2, so the vertex is (−3, −2).'
- skill: Vertex from ax² + bx + c
  text: 'h = −[[b|2a]], then k = f(h). For x² − 6x + 1: h = −[[−6|2]] = 3 and k = 9 − 18 + 1 = −8.'
- skill: Opens up or opens down
  text: In a(x − h)² + k, a positive a opens the parabola upward and the vertex is the lowest point. A negative a opens it downward and the vertex is the highest point.
- skill: Squaring a negative number
  text: 'A negative times a negative is positive: (−3)² = (−3) × (−3) = 9, the same as 3².'
- skill: Order of operations
  text: 'Square first, then multiply, then add: −2(0 − 1)² + 8 = −2 × 1 + 8 = 6.'
- skill: Interval notation
  text: x >= 2 is written [2, ∞). The square bracket says 2 is included, and infinity always gets a round one. x <= −3 is written (−∞, −3].
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the plain parabola'
  q: 'f(x) = x². Cut the domain so that f is a one-to-one function, keeping the right half. Give the restricted domain and the range. In plain words: decide which inputs to keep so that no output is made twice.'
  steps:
  - do: Find the vertex. x² is the same as 1(x − 0)² + 0, so h = 0 and k = 0. The vertex is (0, 0).
    because: x² is smallest, namely 0, when x = 0.
  - do: 'See the problem first: f(−3) = (−3)² = 9 and f(3) = 3² = 9.'
    because: Two different inputs with the same output means f on all real numbers is not a one-to-one function.
  - do: 'Keep the right half: x >= 0, or [0, ∞).'
    because: From every pair such as −3 and 3, only the one at or to the right of the vertex stays.
  - do: 'Write the range: y >= 0, or [0, ∞).'
    because: A square is never negative, and the right half still reaches every height from 0 up.
  a: |-
    Restricted domain: x >= 0, or [0, ∞).
    Range: y >= 0, or [0, ∞).
  check: 'Look at the table of the kept half. Read along the output row: the numbers only rise, and none appears twice. The output 9 sits under the input 3 alone, because −3 is no longer an allowed input.'
  visual:
    kind: fntable
    params:
      in: x
      out: x²
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 0
      - 1
      - 4
      - 9
      solve: 9
    caption: With inputs from 0 up, the output 9 appears once, under the input 3.
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/ladder/rung-1-the-plain-parabola
- title: 'Rung 2: the vertex moved sideways'
  q: 'f(x) = (x − 5)². Cut the domain so that f is a one-to-one function, keeping the right half. Give the restricted domain and the range. In plain words: find where the parabola turns, then keep the inputs from there on.'
  steps:
  - do: Find the vertex. (x − 5)² matches (x − h)² with h = 5, and nothing is added, so k = 0. The vertex is (5, 0).
    because: 'The square is 0 when x = 5. The sign inside is the opposite of h: x − 5 means h = 5.'
  - do: 'Test a mirrored pair: f(4) = (4 − 5)² = (−1)² = 1 and f(6) = (6 − 5)² = 1² = 1.'
    because: "4 and 6 are each 1 unit from the vertex, on opposite sides, so they give the same output."
  - do: 'Keep the right half: x >= 5, or [5, ∞).'
    because: The cut goes at the x value of the vertex, which is 5, not at 0. Now 4 is out and 6 stays.
  - do: 'Write the range: y >= 0, or [0, ∞).'
    because: The parabola opens up and its lowest output is f(5) = 0.
  a: |-
    Restricted domain: x >= 5, or [5, ∞).
    Range: y >= 0, or [0, ∞).
  check: 'In the table of the kept half, the output row rises from 0 with no number repeated. Test the tempting cut as well: with x >= 0 the inputs 4 and 6 would both be allowed, and both give 1, so that cut fails.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 5
      - 6
      - 7
      - 8
      "y":
      - 0
      - 1
      - 4
      - 9
    caption: Starting at the vertex input 5, every output appears once.
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/ladder/rung-2-the-vertex-moved-sideways
- title: 'Rung 3: a plus sign inside, and the left half'
  q: 'f(x) = (x + 3)² − 2. Cut the domain so that f is a one-to-one function, this time keeping the left half. Give the restricted domain and the range. In plain words: find the turning point, then keep the inputs at or to the left of it.'
  steps:
  - do: Rewrite x + 3 as x − (−3). So h = −3 and k = −2. The vertex is (−3, −2).
    because: 'The form a(x − h)² + k has a subtraction inside, so a plus 3 means h = −3. Plug it in to confirm: f(−3) = (−3 + 3)² − 2 = 0 − 2 = −2.'
  - do: 'Test a mirrored pair: f(−4) = (−4 + 3)² − 2 = (−1)² − 2 = 1 − 2 = −1, and f(−2) = (−2 + 3)² − 2 = 1² − 2 = 1 − 2 = −1.'
    because: −4 and −2 are each 1 unit from −3, on opposite sides.
  - do: 'Keep the left half: x <= −3, or (−∞, −3].'
    because: The left half is the inputs at or to the left of the vertex. The square bracket sits on −3 because the vertex stays in.
  - do: 'Write the range: y >= −2, or [−2, ∞).'
    because: a = 1 is positive, so the parabola opens up and its lowest output is k = −2. Moving left from the vertex, the left half climbs through every height above −2.
  a: |-
    Restricted domain: x <= −3, or (−∞, −3].
    Range: y >= −2, or [−2, ∞).
  check: In the table of the kept half, no number appears twice in the output row. The output −1 from step 2 sits under the input −4 alone, because −2 is to the right of the vertex and is not an allowed input.
  visuals:
  - kind: number_line
    params:
      lo: null
      hi: -3
      hi_closed: true
      notation: true
    caption: 'The restricted domain x <= −3: a filled dot at −3 and shading to the left.'
  - kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -6
      - -5
      - -4
      - -3
      "y":
      - 7
      - 2
      - -1
      - -2
      solve: -1
    caption: On the left half the output −1 appears once, under the input −4.
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/ladder/rung-3-a-plus-sign-inside-and-the-left-half
- title: 'Rung 4: a parabola that opens down'
  q: 'f(x) = −2(x − 1)² + 8. Cut the domain so that f is a one-to-one function, keeping the right half. Give the restricted domain and the range. In plain words: the curve is an upside-down U, so find its top, keep the inputs from there on, and say which heights it reaches.'
  steps:
  - do: 'Read the vertex: a = −2, h = 1, k = 8. The vertex is (1, 8).'
    because: 'The formula matches a(x − h)² + k. Plug in to confirm: f(1) = −2 × 0² + 8 = 8.'
  - do: Notice that a = −2 is negative, so the parabola opens down and the vertex is the highest point.
    because: −2 times a square is never positive, so f(x) is never above 8.
  - do: 'Test a mirrored pair: f(0) = −2(0 − 1)² + 8 = −2 × 1 + 8 = 6, and f(2) = −2(2 − 1)² + 8 = −2 × 1 + 8 = 6.'
    because: Square first, then multiply by −2, then add 8. The inputs 0 and 2 are each 1 unit from 1, on opposite sides.
  - do: 'Keep the right half: x >= 1, or [1, ∞).'
    because: The cut still goes at the x value of the vertex. Opening down changes the range, not the place of the cut.
  - do: 'Write the range: y <= 8, or (−∞, 8].'
    because: The vertex is the top, and the right half falls through every height below 8.
  a: |-
    Restricted domain: x >= 1, or [1, ∞).
    Range: y <= 8, or (−∞, 8].
  check: In the table of the kept half, the output row only falls and no number appears twice. The output 6 sits under the input 2 alone, because 0 is left of the vertex and is not allowed.
  visuals:
  - kind: graph
    params:
      fn: square
      a: -2
      h: 1
      k: 8
      xr:
      - 1
      - 4
      yr:
      - -11
      - 9
      marks:
      - vertex
      points:
      - - 1
        - 8
        - vertex (1, 8)
      - - 2
        - 6
        - (2, 6)
    caption: The kept right half starts at the top, (1, 8), and only falls.
  - kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1
      - 2
      - 3
      - 4
      "y":
      - 8
      - 6
      - 0
      - -10
      solve: 6
    caption: The output 6 appears once, under the input 2.
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/ladder/rung-4-a-parabola-that-opens-down
- title: 'Rung 5: standard form, so find the vertex first'
  q: 'f(x) = x² − 6x + 1. Cut the domain so that f is a one-to-one function. Give the restricted domain and the range. In plain words: the turning point is hidden in this form, so compute it, then keep the inputs from there on.'
  steps:
  - do: 'Name the numbers in ax² + bx + c: a = 1, b = −6, c = 1.'
    because: The formula for the vertex uses a and b.
  - do: Compute h = −[[b|2a]] = −[[−6|2 × 1]] = −[[−6|2]] = −(−3) = 3.
    because: This finds the one input where the parabola turns around, which is where the cut goes.
  - do: 'Plug 3 back in: k = f(3) = 3² − 6 × 3 + 1 = 9 − 18 + 1 = −8. The vertex is (3, −8).'
    because: The output at the turning input is the height of the vertex.
  - do: 'Test a mirrored pair: f(2) = 2² − 6 × 2 + 1 = 4 − 12 + 1 = −7, and f(4) = 4² − 6 × 4 + 1 = 16 − 24 + 1 = −7.'
    because: "2 and 4 are each 1 unit from 3. Equal outputs confirm that x = 3 is the mirror line, and that f on all real numbers is not a one-to-one function."
  - do: 'Keep the right half: x >= 3, or [3, ∞).'
    because: The problem names no side, so take the usual choice, the right half.
  - do: 'Write the range: y >= −8, or [−8, ∞).'
    because: a = 1 is positive, so the parabola opens up and its lowest output is k = −8.
  a: |-
    Vertex: (3, −8).
    Restricted domain: x >= 3, or [3, ∞).
    Range: y >= −8, or [−8, ∞).
  check: 'In the table of the kept half, the output row rises from −8 and no number appears twice. The vertex is confirmed a second way by step 4: the outputs at 2 and at 4 match, and f(3) = −8 is lower than both.'
  visuals:
  - kind: graph
    params:
      fn: square
      h: 3
      k: -8
      xr:
      - 0
      - 6
      yr:
      - -9
      - 2
      hlines:
      - -7
      marks:
      - vertex
      points:
      - - 2
        - -7
        - (2, −7)
      - - 4
        - -7
        - (4, −7)
      - - 3
        - -8
        - vertex (3, −8)
    caption: The line at height −7 meets the full parabola at x = 2 and x = 4, one on each side of the vertex.
  - kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 3
      - 4
      - 5
      - 6
      "y":
      - -8
      - -7
      - -4
      - 1
    caption: From the vertex input 3 onward, the outputs rise and none repeats.
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/ladder/rung-5-standard-form-so-find-the-vertex-first
- title: 'Rung 6: is the given cut in the right place?'
  q: 'g(x) = 2x² + 8x + 3 is given with the domain x <= −1. Is g a one-to-one function on that domain? If not, move the cut so that it is, keeping the left side, and give the range. In plain words: check whether the allowed inputs stay on one side of the turning point. If they do not, find two allowed inputs with the same output and repair the domain.'
  steps:
  - do: Name a = 2 and b = 8, then compute h = −[[b|2a]] = −[[8|2 × 2]] = −[[8|4]] = −2.
    because: This finds the input where the parabola turns around, the only place a cut works without losing outputs.
  - do: 'Plug −2 back in: k = g(−2) = 2 × (−2)² + 8 × (−2) + 3 = 8 − 16 + 3 = −5. The vertex is (−2, −5).'
    because: The output at the turning input is the height of the vertex.
  - do: Compare the given domain with the vertex. x <= −1 reaches past −2, so it holds inputs on both sides of the vertex, for example −3 and −1.
    because: An interval domain works only if it stays on one side of x = h. Here −3 is left of −2 and −1 is right of −2, and both satisfy x <= −1.
  - do: 'Compute both outputs: g(−3) = 2 × 9 + 8 × (−3) + 3 = 18 − 24 + 3 = −3, and g(−1) = 2 × 1 + 8 × (−1) + 3 = 2 − 8 + 3 = −3.'
    because: −3 and −1 are each 1 unit from −2, so they mirror each other. Two allowed inputs with the same output means g is not a one-to-one function on x <= −1.
  - do: 'Move the cut to the vertex: x <= −2, or (−∞, −2].'
    because: Now −1 is out and −3 stays, so the output −3 comes from one input.
  - do: 'Write the range: y >= −5, or [−5, ∞).'
    because: a = 2 is positive, so the parabola opens up and its lowest output is k = −5.
  a: |-
    No. On x <= −1, g(−3) = −3 and g(−1) = −3.
    Corrected restricted domain: x <= −2, or (−∞, −2].
    Range: y >= −5, or [−5, ∞).
  check: 'In the table of the corrected domain, no number appears twice in the output row, and the output −3 sits under the input −3 alone. The graph shows the same thing: the line at height −3 meets the full parabola on both sides of x = −2, and only the left meeting point has x <= −2.'
  visuals:
  - kind: graph
    params:
      fn: square
      a: 2
      h: -2
      k: -5
      xr:
      - -5
      - 1
      yr:
      - -6
      - 14
      hlines:
      - -3
      marks:
      - vertex
      points:
      - - -3
        - -3
        - (−3, −3)
      - - -1
        - -3
        - (−1, −3)
      - - -2
        - -5
        - vertex (−2, −5)
    caption: The inputs −3 and −1 both satisfy x <= −1 and both give −3, so the given cut is too far right.
  - kind: fntable
    params:
      in: x
      out: g(x)
      x:
      - -5
      - -4
      - -3
      - -2
      "y":
      - 13
      - 3
      - -3
      - -5
    caption: With the cut moved to x <= −2, every output appears once.
  id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/ladder/rung-6-is-the-given-cut-in-the-right-place
```

## Flash cards

```quarry-flash
- id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/flash/a-machine-squares-numbers-why-can
  q: A machine squares numbers. Why can it not be run backward when every number is allowed in?
  a: |-
    Two different inputs give the same output: 3 and −3 both give 9.
    Handed 9, the backward machine has two possible answers. An inverse function must give one clear answer every time.
- id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/flash/why-is-x-0-the
  q: Why is x >= 0 the wrong cut for f(x) = (x − 6)²?
  a: |-
    The vertex is at x = 6, not at 0.
    The inputs 5 and 7 are both allowed by x >= 0, and both give 1, so nothing is fixed.
    Cut at the vertex: x >= 6 or x <= 6.
- id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/flash/f-x-x2-6x
  q: f(x) = x² − 6x + 2. What restricted domain keeps the right half of the parabola?
  a: |-
    h = −[[b|2a]] = −[[−6|2]] = 3, so the restricted domain is x >= 3, which is [3, ∞).
    Check: f(2) = −6 and f(4) = −6. Same output, and only 4 is still allowed.
- id: college-algebra/inverses-and-radical-functions/why-a-quadratic-needs-its-domain-cut-to-have-an-inverse/flash/you-cut-a-parabola-at-its
  q: You cut a parabola at its vertex (h, k) and keep one half. Does the range change?
  a: |-
    No. One half still reaches every height the whole curve reached.
    If a > 0 it opens up: y >= k.
    If a < 0 it opens down: y <= k.
```
