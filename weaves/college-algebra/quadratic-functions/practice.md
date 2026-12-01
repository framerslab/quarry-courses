---
id: "2536d4a4-3346-5e7e-8f5e-cf2df6c1ccd8"
slug: practice
title: 'Quadratic functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Quadratic functions: practice

## Worked examples

```quarry-examples
- title: One parabola, read from every side
  q: For f(x) = 2x² − 12x + 10, find the vertex form, the vertex, the axis of symmetry, the way it opens, the range, and all the intercepts.
  steps:
  - do: 'Say what is asked: rewrite the rule so the turning point shows, then report where the graph turns, which way it opens, which outputs it reaches, and where it crosses the two axes.'
    because: Naming the pieces first keeps a long question in order.
  - do: 'Factor 2 out of the two x terms only: f(x) = 2(x² − 6x) + 10.'
    because: Completing the square needs a plain x² inside the bracket. The 10 has no x, so it waits outside.
  - do: Complete the square inside the bracket. Half of −6 is −3 and (−3)² = 9, so x² − 6x = (x − 3)² − 9. Now f(x) = 2[(x − 3)² − 9] + 10.
    because: Half it, square it, subtract it. The bracket keeps the same value in a new outfit.
  - do: 'Multiply the 2 through: f(x) = 2(x − 3)² − 18 + 10 = 2(x − 3)² − 8.'
    because: The −9 sat inside a bracket multiplied by 2, so it is worth −18 outside. Then −18 + 10 = −8.
  - do: 'Read the vertex form: a = 2, h = 3, k = −8. The vertex is (3, −8) and the axis of symmetry is x = 3.'
    because: In a(x − h)² + k the vertex is (h, k), and the axis of symmetry is the vertical line through it.
  - do: 'Opening and range: a = 2 is positive, so the parabola opens up and −8 is the minimum value. The domain is all real numbers and the range is [−8, ∞).'
    because: Any number can be squared, so every input is allowed. The outputs start at the vertex's y-value and go up.
  - do: 'y-intercept: f(0) = 2(0) − 12(0) + 10 = 10, the point (0, 10).'
    because: The graph meets the y-axis where the input is 0, and in general form that leaves only c.
  - do: 'Count the x-intercepts before finding them: b² − 4ac = (−12)² − 4(2)(10) = 144 − 80 = 64. It is positive, so there are two.'
    because: The discriminant tells how many inputs give the output 0.
  - do: 'Find them. Set 2x² − 12x + 10 = 0 and divide both sides by 2: x² − 6x + 5 = 0. Factor: (x − 1)(x − 5) = 0, so x = 1 or x = 5. The points are (1, 0) and (5, 0).'
    because: The graph meets the x-axis where the output is 0. The numbers −1 and −5 multiply to 5 and add to −6, and each bracket set to 0 gives one input.
  a: |-
    Vertex form: f(x) = 2(x − 3)² − 8
    Vertex: (3, −8)
    Axis of symmetry: x = 3
    Opens up, with minimum value −8
    Range: [−8, ∞)
    y-intercept: (0, 10)
    x-intercepts: (1, 0) and (5, 0)
  check: 'A second way to the vertex: h = [[−b|2a]] = [[12|4]] = 3, and f(3) = 2(9) − 12(3) + 10 = 18 − 36 + 10 = −8, which matches (3, −8). The x-intercepts 1 and 5 are each 2 steps from x = 3, as the axis of symmetry requires, and f(1) = 2 − 12 + 10 = 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: 3
      k: -8
      xr:
      - -1
      - 7
      yr:
      - -10
      - 12
      marks:
      - vertex
      points:
      - - 0
        - 10
        - (0, 10)
      - - 1
        - 0
        - (1, 0)
      - - 3
        - -8
        - (3, −8)
      - - 5
        - 0
        - (5, 0)
    caption: The two x-intercepts sit the same distance on either side of the vertex at x = 3.
  id: college-algebra/quadratic-functions/example/one-parabola-read-from-every-side
- title: The most area from 44 feet of fence
  q: You have 44 feet of fence for a rectangular dog run against the back wall of a house. The wall is one side, so the fence covers only the other three sides. What dimensions give the largest area, and what is that area?
  steps:
  - do: 'Say what is asked: among all the rectangles this fence can make, find the one with the most area, and state its sides and its area with units.'
    because: A question about the most or the least of something modeled by a quadratic is answered at the vertex, when the parabola opens the right way for the question (down for a largest, up for a smallest) and the vertex's input is one the problem allows (here each side from the wall must be more than 0 and less than 22 feet, and the vertex input, 11 feet, is inside that range).
  - do: 'Let x be the length in feet of each of the two sides that run out from the wall. The side across from the wall gets what is left: 44 − 2x feet.'
    because: Two sides use x feet each, and the three fenced sides must total 44 feet.
  - do: 'Write the area: A(x) = x(44 − 2x) = 44x − 2x² = −2x² + 44x.'
    because: Area of a rectangle is one side times the other. Multiplying x through the bracket puts the rule in general form.
  - do: Read a = −2, b = 44, c = 0. Since a is negative, the parabola opens down, so it has a highest point.
    because: A parabola that opens down has a maximum value at its vertex.
  - do: 'Find where the vertex is: x = [[−b|2a]] = [[−44|2(−2)]] = [[−44|−4]] = 11.'
    because: The vertex of ax² + bx + c is at x = [[−b|2a]]. A negative divided by a negative is positive.
  - do: 'Find the third side: 44 − 2(11) = 44 − 22 = 22 feet.'
    because: The question asks for dimensions, so both side lengths are needed.
  - do: 'Find the area: A(11) = 11 × 22 = 242 square feet.'
    because: The maximum value is the output at the vertex, and area is measured in square feet.
  a: |-
    The two sides running out from the wall are 11 feet each, and the side across from the wall is 22 feet.
    The largest area is 242 square feet.
  check: 'Complete the square: −2x² + 44x = −2(x² − 22x) = −2[(x − 11)² − 121] = −2(x − 11)² + 242, so the vertex is (11, 242). The neighbors agree: A(10) = 10 × 24 = 240 and A(12) = 12 × 20 = 240, both smaller than 242 and equal to each other. The fence adds up: 11 + 11 + 22 = 44.'
  visual:
    kind: graph
    params:
      fn: square
      a: -2
      h: 11
      k: 242
      xr:
      - 0
      - 22
      yr:
      - 0
      - 260
      marks:
      - vertex
      points:
      - - 10
        - 240
        - (10, 240)
      - - 11
        - 242
        - (11, 242)
      - - 12
        - 240
        - (12, 240)
    caption: The area climbs, peaks at x = 11, and falls again by the same amounts on the other side.
  id: college-algebra/quadratic-functions/example/the-most-area-from-44-feet-of-fence
- title: The price that brings in the most money
  q: A candle maker sells 40 candles a week at $10 each. Each time the price goes up by $1, 2 fewer candles sell. What price brings in the most revenue, and how much is that revenue?
  steps:
  - do: 'Say what is asked: revenue is the money taken in, which is price times number sold. Find the price that makes that product as large as possible, and the amount.'
    because: Raising the price earns more per candle but sells fewer candles, so the best price sits somewhere in the middle.
  - do: Let n be the number of $1 raises. The price is 10 + n dollars and the number sold is 40 − 2n candles.
    because: Each raise adds $1 to the price and removes 2 candles from the weekly sales.
  - do: 'Write the revenue: R(n) = (10 + n)(40 − 2n).'
    because: Revenue is price times number sold.
  - do: 'Multiply out, one cell of the area picture at a time: 400 − 20n + 40n − 2n² = −2n² + 20n + 400.'
    because: 'Every part of the first bracket multiplies every part of the second. Then the two n terms combine: −20n + 40n = 20n.'
  - do: Read a = −2 and b = 20. The parabola opens down, so it has a maximum. Its vertex is at n = [[−b|2a]] = [[−20|2(−2)]] = [[−20|−4]] = 5.
    because: A negative a means a highest point, and x = [[−b|2a]] locates it.
  - do: 'Turn n back into what was asked: the price is 10 + 5 = $15, and the number sold is 40 − 2(5) = 30 candles.'
    because: n counts raises. The question asks for a price in dollars.
  - do: 'Find the revenue: 15 × 30 = $450.'
    because: The maximum value is the output at the vertex.
  a: |-
    Charge $15 per candle.
    That sells 30 candles a week, for a maximum revenue of $450.
  check: 'The revenue is 0 when either bracket is 0: 10 + n = 0 at n = −10, and 40 − 2n = 0 at n = 20. The vertex sits halfway between them: [[−10 + 20|2]] = 5, the same n. The neighbors agree: R(4) = 14 × 32 = 448 and R(6) = 16 × 28 = 448, both below 450.'
  visual:
    kind: area
    params:
      rows:
      - "10"
      - "n"
      cols:
      - "40"
      - −2n
      cells:
      - - "400"
        - −20n
      - - "40n"
        - −2n²
    caption: The four cells are the four products in (10 + n)(40 − 2n); the two middle cells combine to 20n.
  id: college-algebra/quadratic-functions/example/the-price-that-brings-in-the-most-money
- title: How high, and when it lands
  q: A stone is thrown upward from a ledge over the sea. Its height above the water, in meters, t seconds after the throw is H(t) = −5t² + 20t + 25. How high is the ledge, what is the greatest height, when is it reached, and when does the stone hit the water?
  steps:
  - do: 'Say what is asked: the height at time 0 (the y-intercept), the vertex (when the stone is highest and how high), and the positive time at which the height is 0 (an intercept on the horizontal axis).'
    because: Each part of the story is one part of the parabola.
  - do: 'Ledge: H(0) = −5(0) + 20(0) + 25 = 25. The ledge is 25 meters above the water.'
    because: At the moment of the throw t = 0, and in general form that leaves only c.
  - do: Read a = −5 and b = 20. The parabola opens down, so there is a maximum. It happens at t = [[−b|2a]] = [[−20|2(−5)]] = [[−20|−10]] = 2 seconds.
    because: The vertex of a quadratic in general form is at the input [[−b|2a]].
  - do: 'Greatest height: H(2) = −5(2)² + 20(2) + 25 = −20 + 40 + 25 = 45 meters.'
    because: 'The maximum value is the output at the vertex. Square first: 2² = 4, then −5 × 4 = −20.'
  - do: 'Landing: set −5t² + 20t + 25 = 0 and divide every term by −5 to get t² − 4t − 5 = 0.'
    because: Hitting the water means the height is 0. Dividing both sides by the same nonzero number keeps the equation true and leaves smaller numbers.
  - do: 'Factor: (t − 5)(t + 1) = 0, so t = 5 or t = −1.'
    because: The numbers −5 and 1 multiply to −5 and add to −4. Setting each bracket to 0 finds the times that make the height zero.
  - do: Keep t = 5 and discard t = −1.
    because: Time starts at the throw, so a negative time is not part of this story.
  a: |-
    The ledge is 25 meters above the water.
    The greatest height is 45 meters, reached 2 seconds after the throw.
    The stone hits the water 5 seconds after the throw.
  check: 'The two solutions −1 and 5 are mirror images across the axis of symmetry, so the vertex is at t = [[−1 + 5|2]] = 2, matching the formula. The quadratic formula agrees on the landing: b² − 4ac = 400 + 500 = 900 and √{900} = 30, so t = [[−20 ± 30|−10]], which gives −1 and 5. Also H(5) = −125 + 100 + 25 = 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: -5
      h: 2
      k: 45
      xr:
      - 0
      - 5.5
      yr:
      - 0
      - 50
      marks:
      - vertex
      points:
      - - 0
        - 25
        - (0, 25)
      - - 2
        - 45
        - (2, 45)
      - - 5
        - 0
        - (5, 0)
    caption: The stone starts at height 25, peaks at 45 after 2 seconds, and reaches height 0 after 5 seconds.
  id: college-algebra/quadratic-functions/example/how-high-and-when-it-lands
- title: A parabola that never touches the x-axis
  q: For f(x) = x² − 4x + 7, find the vertex, the range and the intercepts.
  steps:
  - do: 'Say what is asked: find the turning point, the set of outputs the function reaches, and the points where the graph meets each axis, if it meets them at all.'
    because: A parabola always crosses the y-axis once, but it may miss the x-axis.
  - do: Complete the square. Half of −4 is −2 and (−2)² = 4, so x² − 4x = (x − 2)² − 4. Then f(x) = (x − 2)² − 4 + 7 = (x − 2)² + 3.
    because: Vertex form shows the turning point. The + 7 rides along and combines with the −4.
  - do: 'Read the vertex: h = 2 and k = 3, so the vertex is (2, 3). Since a = 1 is positive, the parabola opens up and 3 is the minimum value.'
    because: In a(x − h)² + k the vertex is (h, k), and a positive a opens up.
  - do: 'Range: [3, ∞). The domain is all real numbers.'
    because: The outputs start at the vertex's y-value and go up without end.
  - do: 'y-intercept: f(0) = 0 − 0 + 7 = 7, the point (0, 7).'
    because: The graph meets the y-axis where the input is 0.
  - do: 'x-intercepts: b² − 4ac = (−4)² − 4(1)(7) = 16 − 28 = −12. It is negative, so there are none.'
    because: An x-intercept needs an input with output 0, and a negative discriminant means the equation x² − 4x + 7 = 0 has no real solution.
  - do: Stop there. Do not push the quadratic formula further.
    because: The formula would need √{−12}, and no real number has a negative square.
  a: |-
    Vertex: (2, 3)
    Range: [3, ∞)
    y-intercept: (0, 7)
    x-intercepts: none
  check: 'The picture agrees without the discriminant: the lowest point is at height 3, above the x-axis, and the parabola opens up, so it can never come down to height 0. The vertex also checks a second way: h = [[−b|2a]] = [[4|2]] = 2 and f(2) = 4 − 8 + 7 = 3.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: 3
      xr:
      - -1
      - 5
      yr:
      - -1
      - 12
      marks:
      - vertex
      points:
      - - 0
        - 7
        - (0, 7)
      - - 2
        - 3
        - (2, 3)
    caption: The lowest point is 3 units above the x-axis, so the curve never reaches it.
  id: college-algebra/quadratic-functions/example/a-parabola-that-never-touches-the-x-axis
```

## Traps

```quarry-traps
- Reading the sign of h wrong. Vertex form is a(x − h)² + k, so f(x) = (x + 3)² − 2 has h = −3 and its vertex is (−3, −2), not (3, −2). Ask which x makes the bracket zero.
- Losing the factor a when completing the square. In 2(x² − 6x) + 10 the −9 lives inside a bracket multiplied by 2, so it is worth −18 outside, not −9.
- 'Using [[−b|2a]] carelessly. When b is negative, −b is positive: for x² − 10x + 3, x = [[10|2]] = 5. And the bottom is 2a, not a.'
- Answering where when the question asks how much. The x-coordinate of the vertex says where the maximum value or minimum value happens; the y-coordinate is the value itself. Read the question again before writing the answer.
- 'Pointing the range the wrong way. Check the sign of a first: opens up gives [k, ∞), opens down gives (−∞, k]. The domain is all real numbers either way.'
- Mixing up k and c. In general form c is the y-intercept. In vertex form k is the height of the vertex, and it is the y-intercept only when h = 0.
- 'Sign slips in the discriminant. (−4)² is 16, never −16, and when a and c have opposite signs the term −4ac becomes an addition: (−2)² − 4(1)(−15) = 4 + 60.'
```

## Quick checks

```quarry-quick
- q: What is the vertex of f(x) = −2(x + 1)² + 7, and which way does the parabola open?
  a: |-
    Vertex: (−1, 7)
    It opens down, because a = −2 is negative. x + 1 is x − (−1), so h = −1.
  id: college-algebra/quadratic-functions/quick/what-is-the-vertex-of-f-x
- q: Find the vertex of f(x) = x² − 10x + 3.
  a: |-
    (5, −22)
    x = [[−b|2a]] = [[10|2]] = 5, and f(5) = 25 − 50 + 3 = −22.
  id: college-algebra/quadratic-functions/quick/find-the-vertex-of-f-x
- q: What is the range of f(x) = 3(x − 2)² − 4?
  a: |-
    [−4, ∞)
    a = 3 is positive, so the parabola opens up and the outputs start at k = −4.
  id: college-algebra/quadratic-functions/quick/what-is-the-range-of-f-x
- q: Write x² + 8x + 5 in vertex form.
  a: |-
    (x + 4)² − 11
    Half of 8 is 4 and 4² = 16, so x² + 8x = (x + 4)² − 16, and −16 + 5 = −11.
  id: college-algebra/quadratic-functions/quick/write-x2-8x-5
- q: How many x-intercepts does f(x) = x² − 6x + 9 have?
  a: |-
    One, at x = 3.
    b² − 4ac = 36 − 36 = 0, and the rule factors as (x − 3)².
  id: college-algebra/quadratic-functions/quick/how-many-x-intercepts-does-f-x
- q: What is the y-intercept of f(x) = 4x² − 7x − 9?
  a: |-
    (0, −9)
    Putting in x = 0 leaves only c.
  id: college-algebra/quadratic-functions/quick/what-is-the-y-intercept-of-f-x
- q: Does f(x) = −x² + 4x − 1 have a maximum value or a minimum value, and what is it?
  a: |-
    A maximum value of 3.
    a = −1 is negative, so the parabola opens down. x = [[−4|2(−1)]] = 2 and f(2) = −4 + 8 − 1 = 3.
  id: college-algebra/quadratic-functions/quick/does-f-x-x2-4x
- q: A parabola crosses the x-axis at x = −2 and x = 6. What is its axis of symmetry?
  a: |-
    x = 2
    The axis of symmetry is halfway between two points at the same height: [[−2 + 6|2]] = 2.
  id: college-algebra/quadratic-functions/quick/a-parabola-crosses-the-x-axis-at
```
