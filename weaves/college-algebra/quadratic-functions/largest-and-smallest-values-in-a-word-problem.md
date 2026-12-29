---
id: "1d7def55-6550-5dd0-81c5-6569d3164ac2"
slug: largest-and-smallest-values-in-a-word-problem
title: Largest and smallest values in a word problem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Largest and smallest values in a word problem

## In plain words

**The big picture:** You will find the largest or smallest amount in a situation. Build a quadratic model, then check that its vertex input is allowed. This applies the output limits from the last lesson. Next, find where a quadratic graph meets the axes.

A question about the biggest area, greatest revenue or lowest cost asks for a turning point. First express the amount as a function of one input. If it is quadratic, the vertex gives both when the largest or smallest value occurs and how large it is. The input must also fit the story.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: -2
  h: 12
  k: 288
  xr:
  - 0
  - 24
  yr:
  - 0
  - 320
  marks:
  - vertex
  points:
  - - 12
    - 288
    - width 12 ft, area 288 sq ft
caption: 'In a word problem the vertex carries two answers: its input says where the peak is, and its output says how big the peak is.'
```

![The graph of y = −2(x − 12)² + 288 for x from 0 to 24, with the vertex marked.](./assets/diagrams/largest-and-smallest-values-in-a-word-problem-picture-1.svg)

## Why it works

Write the quadratic function in vertex form, f(x) = a(x − h)² + k. The squared piece (x − h)² is never negative, and it is 0 only when x = h. If a is negative, a(x − h)² is 0 or below, so it can only take away from k. The most f can be is k, reached at x = h. If a is positive, the piece can only add, so the least f can be is k. A quadratic shows up in these stories because each measurement is a number times the same letter plus a number, with the number on the letter not 0, as in x and 44 − 2x. Multiplying two such pieces makes a squared term that does not cancel.

## The rule

For f(x) = ax² + bx + c, the vertex is at x = [[−b|2a]]. If a < 0, the parabola opens down and f has a **maximum value**, f([[−b|2a]]). If a > 0, the parabola opens up and f has a **minimum value**, f([[−b|2a]]). The two models used most: area of a rectangle = width × length, and revenue = price × number sold.

## How to do it

1. Use the fence constraint to name the input. Let w be each width of the dog run. The three fenced sides total 48 feet, so the remaining length is 48 − 2w. Both dimensions must be positive: 0 < w < 24.
2. Use the rectangle area rule, width × length: A(w) = w(48 − 2w). Distribute to get −2w² + 48w, so a = −2 and b = 48 for the vertex rule.
3. Apply the opening rule. Since a = −2 is negative, the vertex gives a maximum, which is the largest area the question asks for.
4. Use the vertex input rule: w = [[−b|2a]] = [[−48|2 × (−2)]] = 12. Check the constraint 0 < 12 < 24; this width is allowed.
5. Use the length constraint again: 48 − 2(12) = 24 feet. Use the area rule: 12 × 24 = 288 square feet. State both dimensions and the area, because the input and the output answer different parts of the question.
6. Check the model and maximum: 12 + 12 + 24 = 48 feet of fence. Completing the square gives A(w) = −2(w − 12)² + 288. A square is never negative, so −2(w − 12)² is 0 or less, and the area cannot exceed 288. The allowed width 12 makes that square zero, so 288 square feet is reached.

## Table

```quarry-table
head:
- The question says
- It asks for
- Answer with
rows:
- - What width gives the largest area?
  - the input at the vertex
  - a length, such as feet
- - What is the largest area?
  - the output at the vertex
  - an area, such as square feet
- - What price brings in the most revenue?
  - the price that the input at the vertex gives
  - dollars per item
- - What is the most revenue?
  - the output at the vertex
  - dollars
- - When is the ball highest?
  - the input at the vertex
  - a time, such as seconds
- - How high does the ball go?
  - the output at the vertex
  - a height, such as feet
```

## Worked example

```quarry-example
title: 'Worked example: a dog run against a barn'
q: You have 48 feet of fence to build a rectangular dog run against the side of a barn. The barn wall is one long side, so the fence covers only the other three sides. What dimensions give the largest area, and what is that area?
steps:
- do: 'Let w be the width in feet: the length of each of the two sides that stick out from the barn.'
  because: You control the width. Every other measurement will be written with this one letter.
- do: 'Write the length of the side across from the barn: 48 − 2w feet.'
  because: 'The fence makes three pieces: w + w + length = 48. The two widths use up 2w, and what is left is the length. Test with w = 10: 10 + 10 + 28 = 48.'
- do: 'Build the area function: A(w) = w(48 − 2w).'
  because: The area of a rectangle is width × length.
- do: 'Distribute: A(w) = 48w − 2w², which is −2w² + 48w in general form. So a = −2, b = 48, c = 0.'
  because: General form shows a and b, the two numbers the vertex needs.
- do: Check the sign of a. It is −2, which is negative, so the parabola opens down and the vertex is its top.
  because: A top means the vertex gives the maximum value. If a were positive, the vertex would give a smallest area instead, and any largest area would have to come from the ends of the allowed widths.
- do: 'Find the input at the vertex: w = [[−b|2a]] = [[−48|2 × (−2)]] = [[−48|−4]] = 12.'
  because: This finds the one width where the area stops climbing and starts falling. A negative divided by a negative is positive.
- do: 'Find the length: 48 − 2(12) = 48 − 24 = 24 feet.'
  because: The question asks for dimensions, which means both sides of the rectangle.
- do: 'Put w = 12 back into the function: A(12) = 12 × 24 = 288.'
  because: The maximum value is the output at the vertex. Feet times feet gives square feet.
- do: Write the answer in a sentence with units.
  because: A bare 12 or 288 does not say which is the width and which is the area.
a: |-
  Width (each side sticking out from the barn): 12 feet
  Length (the side across from the barn): 24 feet
  Largest area: 288 square feet
check: 'A second way, by completing the square: −2w² + 48w = −2(w² − 24w) = −2((w − 12)² − 144) = −2(w − 12)² + 288. The vertex form shows the vertex (12, 288), the same answer. Neighbors agree too: A(11) = 11 × 26 = 286 and A(13) = 13 × 22 = 286, both smaller than 288. The fence adds up: 12 + 12 + 24 = 48 feet.'
visuals:
- kind: area
  params:
    rows:
    - w
    cols:
    - "48 − 2w"
    cells:
    - - A = w(48 − 2w)
  caption: 'The dog run: width w, length 48 − 2w, with the barn wall along the top side.'
- kind: fntable
  params:
    in: w
    out: A(w)
    x:
    - 0
    - 4
    - 8
    - 12
    - 16
    - 20
    - 24
    "y":
    - 0
    - 160
    - 256
    - 288
    - 256
    - 160
    - 0
    eval:
    - 12
  caption: The areas climb to 288 in the column under 12, then fall back in mirror pairs.
- kind: graph
  params:
    fn: square
    a: -2
    h: 12
    k: 288
    xr:
    - 0
    - 24
    yr:
    - 0
    - 320
    marks:
    - vertex
    points:
    - - 12
      - 288
      - 'top: (12, 288)'
    - - 8
      - 256
      - (8, 256)
    - - 16
      - 256
      - (16, 256)
  caption: The area parabola opens down, and its vertex (12, 288) gives the width and the largest area.
id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/example
asks: Find the two dimensions that give the greatest fenced area.
plan: Count the three fenced sides, write area as width times length, then find and check the vertex.
```

## The trap

Wrong: report only the vertex input. Right: give the requested dimensions or price and the largest or smallest amount, with units.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Walk along a parabola that opens down, from left to right. You go uphill, reach one highest point, then go downhill. That highest point is the vertex. Nothing on the curve is higher, so its height is the maximum value. Flip the picture for a parabola that opens up: you walk down into a valley, and the lowest point, the vertex again, gives the minimum value.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 3
      k: 9
      xr:
      - 0
      - 6
      yr:
      - 0
      - 10
      marks:
      - vertex
      points:
      - - 3
        - 9
        - 'top: (3, 9)'
    caption: Every other point on this parabola is lower than the vertex (3, 9).
- label: With small numbers
  text: 'Look at the table. The input x is one side of a rectangle whose two sides add up to 6, so the other side is 6 − x and the output is the area, x(6 − x). Read the output row from left to right: it climbs to 9 in the column under 3, then falls back by the same steps. The two 8s match, and so do the two 5s. The largest output sits in the middle column, and that column is the vertex.'
  visual:
    kind: fntable
    params:
      in: x
      out: x(6 − x)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 0
      - 5
      - 8
      - 9
      - 8
      - 5
      - 0
      eval:
      - 3
    caption: The outputs rise to 9 under x = 3 and fall back in mirror pairs on either side.
- label: As a story
  text: A cart sells burritos. Price them at almost nothing and the line goes around the block, but each sale brings in pennies. Price them sky high and each sale would bring in a lot, but nobody buys. Both ends give poor revenue. Somewhere in between, price and number sold balance, and the money taken in is as large as it can be. When each dollar added to the price loses the same number of sales, revenue is a quadratic in the price whose graph opens down, and that balance point is its vertex.
- label: A rule of thumb
  text: 'The question word picks the coordinate. Where, when, what width, what price: answer from the input at the vertex, turned into the quantity asked for when your letter stands for something else (a number of price increases becomes a price). How much, how high, how large, what revenue: answer with the output at the vertex. Many questions ask for both, so give both, each with its own unit.'
```

## Ways to say and write it

```quarry-forms
words: The biggest value of a quadratic is the height of its vertex when the parabola opens down. The smallest value is the height of its vertex when the parabola opens up.
sentence: The maximum value or minimum value of a quadratic function is the y-value of its vertex, and it happens at the x-value of the vertex.
math:
- vertex at x = [[−b|2a]]
- 'a < 0: maximum value = f([[−b|2a]])'
- 'a > 0: minimum value = f([[−b|2a]])'
- 'f(x) = a(x − h)² + k: the value is k, and it happens at x = h'
analogy: The top of a hill has a location on the map and a height above the ground. The location is the input. The height is the maximum value.
visual:
  kind: graph
  params:
    fn: square
    a: -1
    h: 3
    k: 9
    xr:
    - 0
    - 6
    yr:
    - 0
    - 10
    compare:
      fn: square
      a: 1
      h: 3
      k: 1
    marks:
    - vertex
    points:
    - - 3
      - 9
      - maximum value 9
    - - 3
      - 1
      - minimum value 1
  caption: The solid parabola opens down, so its vertex is a top. The dashed one opens up, so its vertex is a bottom.
```

## Going further

```quarry-parts
- title: The quadratic is given
  plain: 'What it asks: Find a highest or lowest value from a supplied formula.'
  strategy:
    title: The plan
    steps:
    - Identify what the input and output measure.
    - Read a and b, then calculate the vertex input.
    - Check that the input is allowed; for whole-number inputs compare allowed neighbors when needed.
    - Evaluate the function at that input.
    - Use the opening to name a maximum or minimum and include units.
  tips:
  - 'Wrong: a downward-opening parabola gives a minimum. Right: its vertex is the maximum.'
  - 'Trick: symmetric allowed neighbors give a quick arithmetic check.'
  visual:
    kind: graph
    params:
      fn: square
      a: -16
      h: 2
      k: 70
      xr:
      - 0
      - 4.2
      yr:
      - 0
      - 80
      marks:
      - vertex
      points:
      - - 2
        - 70
        - (2, 70)
      - - 1
        - 54
        - (1, 54)
      - - 3
        - 54
        - (3, 54)
    caption: The matching heights at t = 1 and t = 3 sit on either side of the top at t = 2.
- title: Build an area model
  plain: 'What it asks: Choose dimensions when fencing limits a rectangle.'
  strategy:
    title: The plan
    steps:
    - Sketch and count every fenced segment, including dividers.
    - Write the total fence as the sum of those lengths.
    - Solve for length in terms of width and require both to be positive.
    - Multiply width by length to get the area quadratic.
    - Find its allowed vertex, then recover the other dimension and area.
    - Add the fence segments again to check the constraint.
  tips:
  - 'Wrong: count a shared wall as fence or omit a divider. Right: count only the segments the fence actually covers.'
  - 'Trick: write the fence equation before expanding the area.'
  visual:
    kind: area
    params:
      rows:
      - w
      cols:
      - "48 − 2w"
      cells:
      - - A = w(48 − 2w)
    caption: 'The dog run: width w, length 48 − 2w, with the barn wall along the top side.'
- title: Revenue from a sales rule
  plain: 'What it asks: Choose a price when demand is written as a function of price.'
  strategy:
    title: The plan
    steps:
    - Name the price input and restrict price and sales to nonnegative values.
    - Multiply price by the number sold to form revenue.
    - Expand and find the vertex input.
    - Check the vertex is an allowed price, then calculate sales and revenue.
  tips:
  - 'Wrong: maximize the number sold alone. Right: maximize price times number sold.'
  visual:
    kind: fntable
    params:
      in: p
      out: R(p)
      x:
      - 5
      - 6
      - 7
      - 7.5
      - 8
      - 9
      - 10
      "y":
      - 1000
      - 1080
      - 1120
      - 1125
      - 1120
      - 1080
      - 1000
      eval:
      - 7.5
    caption: Revenue climbs to 1125 in the column under 7.5 and falls back in mirror pairs.
- title: Revenue from price changes
  plain: 'What it asks: Build both price and demand from the same input.'
  strategy:
    title: The plan
    steps:
    - Let the input count changes from the starting price.
    - Write the new price and new sales count using that input.
    - Multiply the two expressions to get revenue.
    - Find the vertex input and check its allowed range.
    - For fixed increments, compare the allowed counts on either side if the vertex count is not an integer.
    - Convert the chosen count back to a price, then state sales and revenue.
  tips:
  - 'Wrong: answer with the number of increases as the price. Right: put that count into the price expression.'
  visual:
    kind: machine
    params:
      input: x = 5 increases
      rule: R(x) = (10 + x)(200 − 10x)
      output: $2,250
    caption: The input is the number of increases, so the price is 10 + 5 = 15 dollars, not 5.
```

## Common mistakes

```quarry-counter
- wrong: The largest area of the dog run is 12.
  why: "12 is the input at the vertex: the width, in feet. The question asked for the maximum value, which is the output."
  right: 'Put 12 back into the function: A(12) = 12 × 24 = 288. The largest area is 288 square feet, and it happens when the width is 12 feet.'
- wrong: With 48 feet of fence on three sides, the length is 48 − w, so A(w) = w(48 − w), the best width is 24 feet and the area is 576 square feet.
  why: The fence has two width pieces, not one. A run 24 feet wide and 24 feet long would need 24 + 24 + 24 = 72 feet of fence, and you have 48.
  right: 'Subtract both widths: the length is 48 − 2w. Then A(w) = w(48 − 2w), the best width is 12 feet and the largest area is 288 square feet.'
- wrong: To take in the most money, charge the highest price.
  why: A higher price sells fewer items. With the burrito rule 300 − 20p, a price of $15 sells 300 − 300 = 0 burritos, so the revenue is $0.
  right: 'Revenue is price × number sold, a quadratic function of the price. Its vertex gives the best price: $7.50, for $1,125 a day.'
- wrong: Every quadratic function in a word problem has a largest value at its vertex.
  why: If a is positive, the parabola opens up and keeps climbing on both sides. The vertex is then the lowest point. C(x) = 2x² − 80x + 1100 has no maximum value.
  right: 'Check the sign of a first. Negative a: the vertex gives a maximum value. Positive a: the vertex gives a minimum value, here $300 per chair at 20 chairs.'
- wrong: In the T-shirt problem the vertex is at x = 5, so the best price is $5.
  why: x was defined as the number of $1 increases, not the price.
  right: 'Turn x back into the price: 10 + 5 = 15 dollars per shirt.'
```

## Tips

- Write the constraint before the quadratic.
- Keep the input, the output and their units separate.
- Check allowed inputs, including whether counts must be whole numbers.

## Reminders

```quarry-remind
- skill: The vertex from general form
  text: 'For f(x) = ax² + bx + c the vertex is at x = [[−b|2a]], and its y-value is the output there. For f(x) = x² − 6x + 1: x = [[6|2]] = 3, and f(3) = 9 − 18 + 1 = −8.'
- skill: Which way a parabola opens
  text: A negative a opens down, like a hill. A positive a opens up, like a valley. y = −2x² opens down. y = 2x² opens up.
- skill: Dividing signed numbers
  text: 'A negative divided by a negative is positive: −48 ÷ (−4) = 12. A positive divided by a negative is negative: 48 ÷ (−4) = −12.'
- skill: Distributing
  text: 'Multiply the outside by every term inside: w(48 − 2w) = 48w − 2w².'
- skill: Multiplying two brackets
  text: 'Multiply each term in the first bracket by each term in the second, then add: (10 + x)(200 − 10x) = 2000 − 100x + 200x − 10x².'
- skill: Area and perimeter of a rectangle
  text: Area = width × length. Perimeter = the four sides added up. A 3 by 5 rectangle has area 15 square units and perimeter 3 + 5 + 3 + 5 = 16 units.
- skill: Order of operations
  text: 'Square first, then multiply, then add or subtract: −16(2)² = −16 × 4 = −64, not (−32)².'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the formula is given, find the top'
  q: A ball is tossed up from a balcony. Its height in feet, t seconds after the toss, is f(t) = −16t² + 64t + 6. When is the ball highest, and how high is it then?
  steps:
  - do: Read a = −16, b = 64, c = 6.
    because: The function is already in general form, so no modeling is needed.
  - do: Note that a is negative, so the parabola opens down and the vertex is the top.
    because: A top means the height has a maximum value.
  - do: 'Find the input at the vertex: t = [[−b|2a]] = [[−64|2 × (−16)]] = [[−64|−32]] = 2.'
    because: This finds the one time at which the ball stops rising and starts falling.
  - do: 'Put t = 2 back in: f(2) = −16(2)² + 64(2) + 6 = −16(4) + 128 + 6 = −64 + 128 + 6 = 70.'
    because: The maximum value is the output at the vertex. Square first, then multiply, then add.
  - do: 'Answer with units: seconds for the time, feet for the height.'
    because: The two numbers measure different things.
  a: |-
    The ball is highest 2 seconds after the toss.
    Its height then is 70 feet.
  check: f(1) = −16 + 64 + 6 = 54 and f(3) = −144 + 192 + 6 = 54. The ball is at the same height at 1 second and at 3 seconds, so the axis of symmetry is halfway between them, at t = 2. Both heights are below 70.
  visual:
    kind: graph
    params:
      fn: square
      a: -16
      h: 2
      k: 70
      xr:
      - 0
      - 4.2
      yr:
      - 0
      - 80
      marks:
      - vertex
      points:
      - - 2
        - 70
        - (2, 70)
      - - 1
        - 54
        - (1, 54)
      - - 3
        - 54
        - (3, 54)
    caption: The matching heights at t = 1 and t = 3 sit on either side of the top at t = 2.
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/ladder/rung-1-the-formula-is-given-find-the-top
  asks: Find when the height is greatest and state that height.
  plan: Use the vertex input for time, then substitute to find height. Check that the opening is downward and the time is allowed.
- title: 'rung 2: the formula is given, find the bottom'
  q: A workshop finds that when it builds x chairs a day, each chair costs C(x) = 2x² − 80x + 1100 dollars to make. How many chairs a day make the cost per chair smallest, and what is that cost?
  steps:
  - do: Read a = 2, b = −80, c = 1100.
    because: The function is in general form. Keep the minus sign with the 80.
  - do: Note that a is positive, so the parabola opens up and the vertex is the bottom.
    because: A bottom means the cost has a minimum value. There is no maximum value here.
  - do: 'Find the input at the vertex: x = [[−b|2a]] = [[−(−80)|2 × 2]] = [[80|4]] = 20.'
    because: This finds the number of chairs where the cost stops falling and starts rising. The opposite of −80 is 80.
  - do: 'Put x = 20 back in: C(20) = 2(20)² − 80(20) + 1100 = 2(400) − 1600 + 1100 = 800 − 1600 + 1100 = 300.'
    because: The minimum value is the output at the vertex.
  - do: 'Answer with units: chairs for the input, dollars per chair for the output.'
    because: "20 and 300 mean different things."
  a: |-
    Build 20 chairs a day.
    The smallest cost is $300 per chair.
  check: 'Completing the square: 2x² − 80x + 1100 = 2(x² − 40x) + 1100 = 2((x − 20)² − 400) + 1100 = 2(x − 20)² − 800 + 1100 = 2(x − 20)² + 300. The vertex is (20, 300). Neighbors: C(19) = 722 − 1520 + 1100 = 302 and C(21) = 882 − 1680 + 1100 = 302, both larger than 300.'
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: 20
      k: 300
      xr:
      - 10
      - 30
      yr:
      - 0
      - 520
      marks:
      - vertex
      points:
      - - 20
        - 300
        - 'bottom: (20, 300)'
    caption: This parabola opens up, so the vertex is the lowest point and gives a minimum value.
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/ladder/rung-2-the-formula-is-given-find-the-bottom
  asks: Find the production level with the lowest cost per item.
  plan: Use the vertex input for the item count, then evaluate the cost. Check an upward opening and an allowed whole-number count.
- title: 'rung 3: build the area function, fence on all four sides'
  q: You have 60 feet of fence for a rectangular garden, fenced on all four sides. What dimensions give the largest area, and what is that area?
  steps:
  - do: Let w be the width in feet and L the length in feet.
    because: Start with a name for each side, then get rid of one of them.
  - do: 'Write the fence total: 2w + 2L = 60. Divide every term by 2: w + L = 30. So L = 30 − w.'
    because: 'A rectangle has two widths and two lengths. Test with w = 10: the sides are 10, 20, 10, 20, which add up to 60.'
  - do: 'Build the area function: A(w) = w(30 − w) = 30w − w² = −w² + 30w. So a = −1, b = 30.'
    because: Area is width × length. A lone −w² means a = −1.
  - do: Note that a is negative, so the parabola opens down and there is a maximum value.
    because: The vertex is the top.
  - do: 'Find the input at the vertex: w = [[−b|2a]] = [[−30|2 × (−1)]] = [[−30|−2]] = 15.'
    because: This finds the width where the area peaks.
  - do: 'Find the length: L = 30 − 15 = 15 feet.'
    because: The question asks for both dimensions.
  - do: 'Put w = 15 back in: A(15) = 15 × 15 = 225 square feet.'
    because: The maximum value is the output at the vertex.
  a: |-
    Dimensions: 15 feet by 15 feet, a square
    Largest area: 225 square feet
  check: 'A(14) = 14 × 16 = 224 and A(16) = 16 × 14 = 224, both smaller than 225. The fence adds up: 15 + 15 + 15 + 15 = 60 feet. In vertex form, −w² + 30w = −((w − 15)² − 225) = −(w − 15)² + 225, with vertex (15, 225).'
  visual:
    kind: area
    params:
      rows:
      - w
      cols:
      - "30 − w"
      cells:
      - - A = w(30 − w)
    caption: The length is 30 − w, not 60 − w, because the fence must cover two widths and two lengths.
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/ladder/rung-3-build-the-area-function-fence-on-all-four-sides
  asks: Find the largest rectangle with all four sides fenced.
  plan: Count two widths and two lengths, solve for length, then maximize width times length.
- title: 'rung 4: revenue from a sales rule'
  q: A food cart sells burritos. At a price of p dollars each, it sells 300 − 20p burritos a day. What price brings in the most revenue, and how much revenue is that?
  steps:
  - do: 'Build the revenue function: R(p) = p(300 − 20p).'
    because: Revenue = price × number sold. The price is p and the number sold is 300 − 20p.
  - do: 'Distribute: R(p) = 300p − 20p² = −20p² + 300p. So a = −20, b = 300.'
    because: General form shows a and b.
  - do: Note that a is negative, so the parabola opens down and there is a maximum value.
    because: The vertex is the top of the revenue curve.
  - do: 'Find the input at the vertex: p = [[−b|2a]] = [[−300|2 × (−20)]] = [[−300|−40]] = 7.5.'
    because: This finds the one price where revenue stops rising and starts falling.
  - do: 'Find the number sold at that price: 300 − 20(7.5) = 300 − 150 = 150 burritos.'
    because: You need the number sold to compute the revenue, and it confirms the price still sells something.
  - do: 'Put p = 7.5 back in: R(7.5) = 7.5 × 150 = 1125.'
    because: The maximum value is the output at the vertex.
  a: |-
    Best price: $7.50 per burrito
    Most revenue: $1,125 per day, from 150 burritos
  check: 'Look at the table. The outputs under 7 and 8 are both 1120: R(7) = 7 × 160 and R(8) = 8 × 140. The axis of symmetry is halfway between 7 and 8, at 7.5, and the output there, 1125, is larger than both.'
  visual:
    kind: fntable
    params:
      in: p
      out: R(p)
      x:
      - 5
      - 6
      - 7
      - 7.5
      - 8
      - 9
      - 10
      "y":
      - 1000
      - 1080
      - 1120
      - 1125
      - 1120
      - 1080
      - 1000
      eval:
      - 7.5
    caption: Revenue climbs to 1125 in the column under 7.5 and falls back in mirror pairs.
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/ladder/rung-4-revenue-from-a-sales-rule
  asks: Choose the price that gives the greatest revenue.
  plan: Multiply price by the sales rule. Find the vertex, then check the price, number sold and revenue.
- title: 'rung 5: revenue when you must build the price and the number sold'
  q: A booth sells 200 T-shirts a week at $10 each. For every $1 it raises the price, it sells 10 fewer shirts a week. What price gives the most weekly revenue, and what is that revenue?
  steps:
  - do: Let x be the number of $1 price increases.
    because: The price and the number sold both change with the number of increases, so one letter can describe both.
  - do: 'Write the price: 10 + x dollars. Write the number sold: 200 − 10x shirts.'
    because: 'Each increase adds $1 to the price and removes 10 shirts. Test with x = 1: price $11, 190 shirts sold.'
  - do: 'Build the revenue function: R(x) = (10 + x)(200 − 10x).'
    because: Revenue = price × number sold.
  - do: 'Multiply each term by each term: 10 × 200 = 2000, 10 × (−10x) = −100x, x × 200 = 200x, x × (−10x) = −10x². Add them: R(x) = −10x² + 100x + 2000. So a = −10, b = 100.'
    because: Expanding gives general form. −100x + 200x = 100x.
  - do: Note that a is negative, so the parabola opens down and there is a maximum value.
    because: The vertex is the top.
  - do: 'Find the input at the vertex: x = [[−b|2a]] = [[−100|2 × (−10)]] = [[−100|−20]] = 5.'
    because: This finds the number of increases where revenue peaks. It is not yet the price.
  - do: 'Turn x into what the question asked for: price = 10 + 5 = 15 dollars. Number sold = 200 − 10(5) = 150 shirts.'
    because: The question asks for a price, and x counts increases.
  - do: 'Compute the revenue: R(5) = 15 × 150 = 2250.'
    because: The maximum value is the output at the vertex.
  a: |-
    Best price: $15 per shirt (5 increases of $1)
    Most revenue: $2,250 per week, from 150 shirts
  check: 'Use the general form as a second route: R(5) = −10(25) + 100(5) + 2000 = −250 + 500 + 2000 = 2250. Neighbors: R(4) = 14 × 160 = 2240 and R(6) = 16 × 140 = 2240, both smaller than 2250.'
  visual:
    kind: machine
    params:
      input: x = 5 increases
      rule: R(x) = (10 + x)(200 − 10x)
      output: $2,250
    caption: The input is the number of increases, so the price is 10 + 5 = 15 dollars, not 5.
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/ladder/rung-5-revenue-when-you-must-build-the-price-and-the-number-sold
  asks: Choose the best price when each price increase changes demand.
  plan: Let the input count price increases. Build both price and sales from that input, multiply them and find the vertex.
- title: 'rung 6: a pen with a divider and a fraction for a'
  q: A farmer has 120 feet of fence for a rectangular pen with one divider across the middle, which splits it into two equal pens. The divider runs parallel to the width. What dimensions give the largest total area, and what is that area?
  steps:
  - do: Let w be the width in feet and L the length in feet.
    because: Name both sides first.
  - do: 'Count the fence pieces: three pieces of length w (two ends and the divider) and two pieces of length L. So 3w + 2L = 120.'
    because: The divider is as long as the width, and it uses fence too.
  - do: 'Solve for L: 2L = 120 − 3w, so L = 60 − [[3|2]]w.'
    because: 'Subtract 3w from both sides, then divide every term by 2. Test with w = 10: L = 60 − 15 = 45, and 3(10) + 2(45) = 120.'
  - do: 'Build the area function: A(w) = w(60 − [[3|2]]w) = 60w − [[3|2]]w² = −[[3|2]]w² + 60w. So a = −[[3|2]], b = 60.'
    because: Total area is width × length. The divider does not change the area.
  - do: Note that a is negative, so the parabola opens down and there is a maximum value.
    because: The vertex is the top.
  - do: 'Find the input at the vertex: w = [[−b|2a]] = [[−60|2 × (−[[3|2]])]] = [[−60|−3]] = 20.'
    because: "2 × [[3|2]] = 3, so the bottom is −3. This finds the width where the area peaks."
  - do: 'Find the length: L = 60 − [[3|2]](20) = 60 − 30 = 30 feet.'
    because: The question asks for both dimensions.
  - do: 'Compute the area: A(20) = 20 × 30 = 600 square feet.'
    because: The maximum value is the output at the vertex.
  a: |-
    Width: 20 feet (the divider is also 20 feet)
    Length: 30 feet
    Largest total area: 600 square feet
  check: 'The fence adds up: 3(20) + 2(30) = 60 + 60 = 120 feet. Neighbors: at w = 18 the length is 60 − 27 = 33 and the area is 18 × 33 = 594. At w = 22 the length is 60 − 33 = 27 and the area is 22 × 27 = 594. Both are smaller than 600.'
  visual:
    kind: area
    params:
      rows:
      - w
      cols:
      - L ÷ 2
      - L ÷ 2
      cells:
      - - pen 1
        - pen 2
    caption: 'Three pieces of fence have length w: the left end, the divider and the right end.'
  id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/ladder/rung-6-a-pen-with-a-divider-and-a-fraction-for-a
  asks: Maximize area when an inside divider also uses fence.
  plan: Count the divider as another width. Solve the fence equation for length, then maximize width times length.
```

## Flash cards

```quarry-flash
- id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/flash/a-word-problem-asks-for-the
  q: A word problem asks for the largest or smallest amount, and the rule for that amount is a quadratic function. What one job does the question become?
  a: |-
    Find the vertex of the parabola, and check that it opens the right way for the question and that the problem allows its input.
    Its first number says where the highest or lowest point happens.
    Its second number says how big or how small the amount is there.
- id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/flash/in-f-x-ax2-bx
  q: In f(x) = ax² + bx + c, how does the sign of a tell you whether you have a **maximum value** or a **minimum value**?
  a: |-
    If a < 0, the parabola opens down, so the vertex is the top: a maximum value.
    If a > 0, the parabola opens up, so the vertex is the bottom: a minimum value.
- id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/flash/think-of-a-ball-tossed-straight
  q: Think of a ball tossed straight up. You compute x = [[−b|2a]]. Which question about the ball does that answer, and what step is still left?
  a: |-
    It answers when the ball is at the top: the input at the vertex.
    Still left: put that input back into the function.
    The output is how high the ball got: the maximum value.
- id: college-algebra/quadratic-functions/largest-and-smallest-values-in-a-word-problem/flash/why-does-a-squared-term-show
  q: Why does a squared term show up in a pen's area or a shop's revenue?
  a: |-
    Both measurements are written as a number times the same letter plus a number, with the number on the letter not 0.
    Area = width × length, and revenue = price × number sold.
    Multiplying two such pieces makes a squared term.
```
