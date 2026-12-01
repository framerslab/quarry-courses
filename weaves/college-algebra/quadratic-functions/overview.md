---
id: "1dd7ba7e-e05e-5842-9caa-eb0f3e56cd72"
slug: overview
title: Quadratic functions
version: "1.0.0"
contentType: reference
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
  lessons:
  - the-parabola-and-its-parts
  - the-vertex-form-f-x-a-x-h-2-k
  - from-general-form-to-vertex-form
  - domain-and-range-of-a-quadratic
  - largest-and-smallest-values-in-a-word-problem
  - the-intercepts-and-what-the-discriminant-says
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.2 Quadratic Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-2-quadratic-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
---

# Quadratic functions

## The story

**The big picture:** Quadratic functions connect formulas with curved graphs called parabolas. The vertex is the turning point that ties together the graph, its possible outputs and its largest or smallest value. You will read graphs and tables, rewrite formulas, find domain and range, solve area and revenue problems, and find intercepts or complex roots.

**The parabola and its parts:** Name the vertex, symmetry line, opening and intercepts.

**Vertex form:** Read the graph from a formula and build a formula from graph features.

**General form to vertex form:** Complete the square or use the vertex shortcut.

**Domain and range:** State the allowed inputs and possible outputs.

**Largest and smallest values:** Build a model and check which input gives the requested amount.

**Intercepts and the discriminant:** Count and find real intercepts, solve for complex roots, and sketch the graph.

## In picture-book words

```quarry-eli5
text: |-
  Picture a valley seen from the side, with the flat water line of a lake drawn across it. The curve of the ground is a **parabola**, and a rule built on x², called a **quadratic function**, is what draws it. The valley has one lowest spot, its floor. That turning point is the **vertex**. Fold the picture along the up-and-down line through the floor and the left slope lands on the right slope. That fold line is the **axis of symmetry**. Flip the valley over and it becomes a hill, with the vertex at the top.

  The same valley can be written down two ways. The **general form**, f(x) = ax² + bx + c, is how the rule usually arrives, with the floor hidden. The **vertex form**, f(x) = a(x − h)² + k, shows the floor (h, k) in plain sight. A method called completing the square turns the first into the second. Once you have the floor, you know the heights. You can stand as far left or right as you like, so every x is allowed, and the ground runs from the floor upward without end. The height of the floor is the **minimum value**. On a hill, the height of the top is the **maximum value**, and that is what a question about the biggest area or the most money is asking for.

  Now look at the water line, which is the x-axis. A valley that dips below the water has two shores. A valley whose floor sits exactly on the water touches it at one spot. A valley that stays above the water has no shore. The shores are the x-intercepts. One small number, the **discriminant** b² − 4ac, tells you how many shores to expect before you solve anything. The y-intercept is the one spot where the ground crosses the y-axis, and every quadratic function has exactly one.
visual:
  kind: graph
  params:
    fn: square
    a: 1
    h: 2
    k: -1
    xr:
    - -1
    - 5
    yr:
    - -2
    - 6
    points:
    - - 2
      - -1
      - 'floor: vertex (2, −1)'
    - - 1
      - 0
      - shore (1, 0)
    - - 3
      - 0
      - shore (3, 0)
    - - 0
      - 3
      - y-intercept (0, 3)
  caption: The valley f(x) = x² − 4x + 3 has its floor at the vertex (2, −1), dips below the water line (the x-axis) to make two shores at (1, 0) and (3, 0), and crosses the y-axis at (0, 3).
```

## The plan

```quarry-plan
know:
- 'What a **quadratic function** is: f(x) = ax² + bx + c with a ≠ 0. The highest power of x is x², and the graph is always a **parabola**.'
- Which way it opens. If a > 0 the parabola opens up and the **vertex** is its lowest point, so there is a **minimum value**. If a < 0 it opens down and the vertex is its highest point, so there is a **maximum value**. Either way, the value is the y-coordinate of the vertex, k.
- 'Reading vertex form. In f(x) = a(x − h)² + k the vertex is (h, k) and the **axis of symmetry** is the vertical line x = h. Example: f(x) = 2(x − 3)² + 5 has vertex (3, 5) and axis x = 3.'
- 'Finding the vertex from **general form**: h = [[−b|2a]], then k = f(h). Example: for f(x) = x² − 4x + 3, h = [[4|2]] = 2 and k = f(2) = 4 − 8 + 3 = −1, so the vertex is (2, −1).'
- The intercepts. The y-intercept is where x = 0, and it is always (0, c). The x-intercepts are where y = 0, so you solve ax² + bx + c = 0. There are two, one or none.
- 'The discriminant D = b² − 4ac counts the x-intercepts before you solve: D > 0 means two, D = 0 means one (the vertex sits on the x-axis), D < 0 means none.'
- In a word problem, a question about the largest or the smallest amount is a question about the vertex, once you check that the parabola opens the right way for the question (down for a largest, up for a smallest) and that the vertex's input is one the problem allows. Its first number says where the largest or smallest amount happens. Its second number says how big or how small that amount is.
rebuild:
- 'Vertex form from general form. Do not memorize the finished formula. Complete the square each time, with the one extra step for the number a in front of x², or take the shortcut: h = [[−b|2a]], k = f(h), and a is the same in both forms.'
- 'Domain and range. Do not memorize two range formulas. Sketch a valley or a hill and read it. You can stand at any x, so the domain is (−∞, ∞). A valley''s heights run from the floor up: [k, ∞). A hill''s heights run from the top down: (−∞, k].'
- The axis of symmetry. It is the vertical line through the vertex, so once you have the vertex (h, k) you have the line x = h. There is nothing separate to memorize.
- 'Why the y-intercept is (0, c). Put 0 in for x: the ax² term and the bx term both become 0 and only c is left. This takes a few seconds, so rebuild it if you forget it.'
- Why the discriminant counts. It is the number under the square root in x = [[−b ± √{b² − 4ac}|2a]]. A positive number under the root gives two answers from the ±. Zero gives one answer. A negative number has no real square root, so there are no x-intercepts.
- Setting up a largest or smallest word problem. Write the amount as a quadratic function from the sentence, using area of a rectangle = width × length or revenue = price × number sold, then find the vertex and check that the parabola opens the right way and that the vertex's input makes sense in the problem. Each problem is built fresh, so there is no setup formula to memorize.
sheet:
- 'General form: f(x) = ax² + bx + c, a ≠ 0.'
- 'Vertex form: f(x) = a(x − h)² + k. Vertex (h, k). Axis of symmetry x = h.'
- 'Vertex from general form: h = [[−b|2a]], k = f(h).'
- 'The completed square, to look up and not to memorize: f(x) = a(x + [[b|2a]])² + c − [[b²|4a]].'
- 'a > 0: opens up, minimum value k, range [k, ∞).'
- 'a < 0: opens down, maximum value k, range (−∞, k].'
- 'Domain of every quadratic function: (−∞, ∞).'
- 'Width: if a is larger than 1 or smaller than −1, the parabola is narrower than y = x². If a is between −1 and 1, it is wider.'
- 'y-intercept: (0, c). x-intercepts: x = [[−b ± √{b² − 4ac}|2a]], each written as a point (x, 0).'
- 'Discriminant D = b² − 4ac: D > 0 two x-intercepts, D = 0 one, D < 0 none.'
- 'Word problem models: area of a rectangle = width × length. Revenue = price × number sold.'
devices:
- 'Which way it opens: a positive a smiles and a negative a frowns. A smile opens up and has a lowest point. A frown opens down and has a highest point.'
- 'Reading vertex form: inside lies, outside tells the truth. h sits inside the parentheses and reads with its sign switched, so (x − 3)² means h = 3 and (x + 3)² means h = −3. k sits outside and reads exactly as written.'
- 'Vertex from general form: h is the x-intercept formula with the ± square root part crossed out. x = [[−b ± √{b² − 4ac}|2a]] becomes h = [[−b|2a]]. Say it as: opposite of b, over two a.'
- 'The intercepts: name the intercept by its letter, then set the other letter to 0. For the y-intercept, x is 0. For the x-intercepts, y is 0.'
- 'The discriminant: as D steps down from positive to zero to negative, the count of x-intercepts steps down 2, 1, 0.'
- 'Word problems: words such as largest, smallest, highest, most and least are vertex words. When you see one, find the vertex, then check that the parabola opens the right way and that the vertex''s input is one the problem allows.'
```

## Refreshers

```quarry-refresh
title: Completing the square
plain: 'Completing the square rewrites an expression like x² + 6x as a perfect square with a small correction: (x + 3)² − 9. Picture floor tiles. You have one big square tile, x by x, and six strips, each x long and 1 wide. Lay three strips along the right side and three along the bottom. The shape is almost a bigger square, x + 3 on each side, but one corner is missing. The missing corner is 3 by 3, so it holds 9 small tiles. The bigger square is what you want to write, and the 9 is what you owe for the corner you borrowed.'
steps:
- 'The question: rewrite x² + 6x as one squared bracket plus or minus a number. Nothing is being solved. The value stays the same and only the way it is written changes.'
- Find the number in front of x. It is 6. In the picture this is the six strips.
- 'Take half of it: 6 ÷ 2 = 3. Half, because the strips are shared between two sides of the square, 3 on the right and 3 on the bottom.'
- Write the bracket (x + 3)². This is the full big square, x + 3 on each side.
- 'Square the half: 3² = 9. This is the area of the corner, which the full square counts but x² + 6x does not have.'
- 'Subtract it: x² + 6x = (x + 3)² − 9. Subtracting 9 removes the corner you added, so the value has not changed.'
- 'Check by multiplying out: (x + 3)² = (x + 3)(x + 3) = x² + 3x + 3x + 9 = x² + 6x + 9. Take away 9 and you are back at x² + 6x.'
- 'Check with a number, x = 2: x² + 6x = 4 + 12 = 16, and (2 + 3)² − 9 = 25 − 9 = 16. The two forms give the same value.'
why: The area picture is the reason. x² + 6x is the big square plus the six strips, an L-shaped region. A full square of side x + 3 has area x² + 6x + 9, which is that L plus a 3 by 3 corner. So the L equals the full square minus the corner. Half of the middle number gives the side of the corner, and its square gives the corner's area. The new form is useful because a squared bracket is never negative, so you can see that the smallest value of (x + 3)² − 9 is −9, reached when x = −3.
tryit:
- q: Rewrite x² + 10x as a squared bracket minus a number.
  a: |-
    (x + 5)² − 25
    Half of 10 is 5, and 5² = 25 is the corner to subtract.
  id: college-algebra/quadratic-functions/refresh/completing-the-square/try/rewrite-x2-10x-as-a
- q: Rewrite x² − 8x + 3 by completing the square.
  a: |-
    (x − 4)² − 13
    Half of −8 is −4, and (−4)² = 16, so x² − 8x = (x − 4)² − 16. The + 3 rides along: −16 + 3 = −13.
  id: college-algebra/quadratic-functions/refresh/completing-the-square/try/rewrite-x2-8x-3
- q: Rewrite x² + 2x − 7 by completing the square.
  a: |-
    (x + 1)² − 8
    Half of 2 is 1, and 1² = 1, so x² + 2x = (x + 1)² − 1. Then −1 − 7 = −8.
  id: college-algebra/quadratic-functions/refresh/completing-the-square/try/rewrite-x2-2x-7
counter:
- wrong: x² + 6x = (x + 3)²
  why: (x + 3)² multiplies out to x² + 6x + 9. It has 9 extra, the corner tile.
  right: x² + 6x = (x + 3)² − 9
- wrong: x² + 6x = (x + 6)² − 36
  why: This uses the whole 6 in the bracket. (x + 6)² has a middle term of 12x, twice too much.
  right: 'Use half of 6: x² + 6x = (x + 3)² − 9.'
tips:
- 'Memory cue: half it, square it, subtract it.'
- 'A minus sign in the middle works the same way: half of −8 is −4, so x² − 8x = (x − 4)² − 16. The square of the half is always subtracted, because a square is never negative.'
- 'A number already at the end waits its turn: x² + 6x + 2 = (x + 3)² − 9 + 2 = (x + 3)² − 7.'
- Check any answer by putting in a small number such as x = 1 on both sides.
remind:
- skill: Expanding a square
  text: (x + 3)² means (x + 3)(x + 3) = x² + 3x + 3x + 9 = x² + 6x + 9. The middle term is there; (x + 3)² is not x² + 9.
- skill: Squaring a negative
  text: 'A negative times a negative is positive: (−4)² = (−4)(−4) = 16.'
visual:
  kind: area
  params:
    rows:
    - x
    - "3"
    cols:
    - x
    - "3"
    cells:
    - - x²
      - "3x"
    - - "3x"
      - "9"
  caption: The parts x², 3x and 3x add up to x² + 6x; the corner 9 is the piece that completes the square, so it is subtracted afterward.
id: college-algebra/quadratic-functions/refresh/completing-the-square
```

```quarry-refresh
title: Solving a quadratic equation
plain: 'Solving a quadratic equation means finding every number x that makes ax² + bx + c come out to 0. Think of a lock that may open with two keys, one key, or no key at all. There are two standard tools. Factoring splits the expression into two brackets multiplied together, and a product is 0 only when one of its pieces is 0. The quadratic formula is the tool that always works: you put a, b and c in, and it hands back the answers. Inside the formula sits a small number called the discriminant, b² − 4ac. It tells you ahead of time how many answers to expect.'
steps:
- 'The question: solve x² − 2x − 15 = 0. In plain words: find every x that makes the left side come out to 0.'
- 'Method 1, factoring. Look for two numbers that multiply to −15 (the last number) and add to −2 (the number in front of x). Try pairs that multiply to −15: 3 and −5 add to −2, so that pair works.'
- 'Write the brackets: (x + 3)(x − 5) = 0. Multiply out to confirm: x² − 5x + 3x − 15 = x² − 2x − 15.'
- Set each bracket equal to 0. This finds the inputs that make one of the two factors zero, and a product is 0 only when one of its factors is 0. x + 3 = 0 gives x = −3. x − 5 = 0 gives x = 5.
- 'Plug both back in. x = 5: 25 − 10 − 15 = 0. x = −3: 9 + 6 − 15 = 0. Both work.'
- 'Method 2, the quadratic formula: x = [[−b ± √{b² − 4ac}|2a]]. Read off a = 1, b = −2, c = −15, keeping each sign with its number.'
- 'Work the discriminant on its own line: b² − 4ac = (−2)² − 4(1)(−15) = 4 + 60 = 64. It is positive, so expect two solutions.'
- 'Finish the formula. Here −b is −(−2) = 2, so x = [[2 ± √{64}|2]] = [[2 ± 8|2]]. With plus: [[10|2]] = 5. With minus: [[−6|2]] = −3. These are the same two answers factoring gave.'
- 'What the discriminant says in general: positive means two real solutions; zero means one, because adding and subtracting 0 give the same number; negative means no real solution, because no real number has a negative square.'
why: 'Factoring works because of a special property of zero: if two numbers multiply to 0, at least one of them must be 0. No other target number behaves that way, which is why everything is moved to one side first. The quadratic formula comes from completing the square on ax² + bx + c = 0 one time, with letters, so nobody has to redo that work for each equation. The ± appears because a positive number and its negative have the same square. The discriminant sits under the square root, so its sign decides whether that root is a real number.'
tryit:
- q: Solve x² + 2x − 24 = 0 by factoring.
  a: |-
    x = −6 or x = 4
    6 and −4 multiply to −24 and add to 2, so (x + 6)(x − 4) = 0.
  id: college-algebra/quadratic-functions/refresh/solving-a-quadratic-equation/try/solve-x2-2x-24
- q: Solve 2x² + 3x − 2 = 0 with the quadratic formula.
  a: |-
    x = [[1|2]] or x = −2
    b² − 4ac = 9 + 16 = 25 and √{25} = 5, so x = [[−3 ± 5|4]]: [[2|4]] = [[1|2]] and [[−8|4]] = −2.
  id: college-algebra/quadratic-functions/refresh/solving-a-quadratic-equation/try/solve-2x2-3x-2
- q: Without solving, how many real solutions does x² + 4x + 5 = 0 have?
  a: |-
    None.
    b² − 4ac = 16 − 20 = −4, which is negative.
  id: college-algebra/quadratic-functions/refresh/solving-a-quadratic-equation/try/without-solving-how-many-real-solutions
counter:
- wrong: From (x + 3)(x − 5) = 0, reading the solutions as x = 3 and x = −5.
  why: A solution makes its bracket zero, so its sign is the opposite of the number in the bracket.
  right: x + 3 = 0 gives x = −3, and x − 5 = 0 gives x = 5.
- wrong: Solving x² − 2x = 15 by writing x(x − 2) = 15, then x = 15 or x − 2 = 15.
  why: Only 0 forces one factor to be 0. Two numbers can multiply to 15 in many ways, such as 3 × 5 or 30 × [[1|2]].
  right: 'Move the 15 over first: x² − 2x − 15 = 0. Then factor and set each bracket to 0.'
tips:
- Compute b² − 4ac on its own line before anything else. It tells you how many answers to expect and keeps the signs under control.
- The whole top of the formula is divided by 2a, not only the square root.
- Plug each answer back into the original equation. A wrong sign shows up at once.
remind:
- skill: Subtracting a negative
  text: 'Subtracting a negative number adds: 4 − (−60) = 4 + 60 = 64. That is what happens in b² − 4ac when a and c have opposite signs, so that 4ac is negative.'
- skill: Square root
  text: √{64} = 8 because 8 × 8 = 64. The root sign means the number that is not negative and, multiplied by itself, gives the inside. The equation x² = 64 has two solutions, 8 and −8, but √{64} is 8 alone.
visual:
  kind: note
  params:
    lines:
    - ax² + bx + c = 0
    - x = [[−b ± √{b² − 4ac}|2a]]
    - 'b² − 4ac > 0: two real solutions'
    - 'b² − 4ac = 0: one real solution'
    - 'b² − 4ac < 0: no real solution'
  caption: The number under the root, b² − 4ac, decides how many solutions come out of the formula.
id: college-algebra/quadratic-functions/refresh/solving-a-quadratic-equation
```

```quarry-refresh
title: Shifts and stretches of a graph
plain: Start with the graph of y = x², a U with its lowest point at (0, 0). Three numbers move and reshape it without changing what kind of curve it is. In y = a(x − h)² + k, the number h slides the U left or right, k slides it up or down, and a stretches it taller, squashes it flatter, or flips it upside down. Think of a photo on a phone screen. You can drag it sideways, drag it up, pinch it taller, or turn it over, and it is the same photo. Reading a, h and k tells you where the U went and what happened to its shape.
steps:
- 'The question: describe how y = 2(x − 3)² + 1 comes from y = x², and find its lowest point. Start from three points on y = x²: (−1, 1), (0, 0) and (1, 1).'
- 'Read h from inside the bracket: x − 3 means h = 3, so the graph slides 3 to the right. The bracket is 0 when x = 3, so the lowest point now sits at x = 3 and not at x = 0.'
- Read a = 2 in front. Every height measured from the lowest point is doubled, so the U is narrower and steeper. One step sideways now rises 2 where it used to rise 1.
- Read k = 1 at the end. The whole graph slides up 1, because 1 is added to every output.
- 'Follow the three points. (0, 0) goes to (3, 1). (1, 1) goes right 3 to x = 4, its height 1 doubles to 2, then it rises 1 to height 3: the point (4, 3). In the same way (−1, 1) goes to (2, 3).'
- 'Check with the rule. At x = 4: y = 2(4 − 3)² + 1 = 2(1) + 1 = 3. At x = 3: y = 2(0) + 1 = 1. The lowest point is (3, 1). The lessons call this turning point the vertex.'
- The sign of a matters too. A positive a keeps the U opening up. A negative a, such as −2, flips it over so it opens down, and (3, 1) becomes the highest point.
why: 'k is added after the squaring, so it changes every output by the same amount, and the graph rises or falls as a whole. h acts inside the bracket, before the squaring, and it acts backwards: for x − 3 to equal the old input 0, x must be 3, so every point shows up 3 units later, which is a slide to the right. a multiplies the squared part, so every height above the turning point is multiplied by a. Multiplying by a negative number turns each height into a depth, and that is the flip.'
tryit:
- q: Describe how y = (x + 2)² − 5 comes from the plain parabola, and give its lowest point.
  a: |-
    It slides left 2 and down 5.
    Lowest point: (−2, −5).
    x + 2 is x − (−2), so h = −2.
  id: college-algebra/quadratic-functions/refresh/shifts-and-stretches-of-a-graph/try/describe-how-y-x
- q: Describe how y = −[[1|2]](x − 4)² + 3 comes from the plain parabola, and give its turning point.
  a: |-
    It slides right 4 and up 3, flips to open down, and is half as tall, so it looks wider.
    Highest point: (4, 3).
  id: college-algebra/quadratic-functions/refresh/shifts-and-stretches-of-a-graph/try/describe-how-y-1-2-x
counter:
- wrong: Reading y = (x − 3)² as a slide 3 to the left because of the minus sign.
  why: The bracket is zero at x = 3, so the turning point sits at x = 3, which is to the right of 0.
  right: x − 3 slides right 3. x + 3 slides left 3.
- wrong: Saying a = 2 makes the parabola twice as wide.
  why: a multiplies heights, not widths. Doubling every height makes the U climb faster, so it looks narrower.
  right: A size of a larger than 1 makes the U narrower. A size of a between 0 and 1 makes it wider.
tips:
- 'Memory cue: inside the bracket acts backwards, outside acts as written.'
- To find the sideways slide, ask which x makes the bracket zero. That x is h.
- Test one point with the rule after you describe the moves. If the point does not fit, a sign is off.
remind:
- skill: Order of operations
  text: 'Bracket first, then the square, then multiply, then add: 2(4 − 3)² + 1 = 2(1)² + 1 = 2 + 1 = 3.'
visual:
  kind: explorer
  name: transformations
  params:
    fn: sq
    a: 2
    b: 1
    h: 3
    k: 1
  caption: With x² chosen, move the sliders for a, h and k one at a time (a never to 0) and watch the solid curve leave the dashed y = x².
id: college-algebra/quadratic-functions/refresh/shifts-and-stretches-of-a-graph
```

## Vocabulary

```quarry-vocab
- term: quadratic function
  plain: A function whose highest power of x is x². Its rule can be written f(x) = ax² + bx + c with a not zero, and its graph is a parabola.
  like: A machine that squares its input, scales it, then adds a few extras.
  example: f(x) = 2x² − 3x + 1 is a quadratic function. Put in 2 and you get 2(4) − 3(2) + 1 = 3.
  visual:
    kind: machine
    params:
      input: x = 2
      rule: "2x² − 3x + 1"
      output: "3"
    caption: The input 2 is squared inside the rule and nothing is raised past the square, which is what makes the function quadratic.
  id: college-algebra/quadratic-functions/term/quadratic-function
- term: parabola
  plain: The U-shaped curve that a quadratic function draws. It has one turning point, and its left half is the mirror image of its right half.
  like: The path of a tossed ball, or a bowl seen from the side.
  example: The graph of y = x² is a parabola with its lowest point at (0, 0).
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 9
      points:
      - - -2
        - 4
        - (−2, 4)
      - - 0
        - 0
        - (0, 0)
      - - 2
        - 4
        - (2, 4)
    caption: The points (−2, 4) and (2, 4) sit at the same height on either side of the turning point.
  id: college-algebra/quadratic-functions/term/parabola
- term: vertex
  plain: 'The turning point of a parabola: the lowest point when it opens up, the highest point when it opens down. In vertex form it is (h, k).'
  like: The bottom of a bowl or the top of a hill.
  example: f(x) = (x − 2)² + 1 has its vertex at (2, 1).
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: 1
      xr:
      - -1
      - 5
      yr:
      - -1
      - 10
      marks:
      - vertex
      points:
      - - 2
        - 1
        - (2, 1)
    caption: 'The curve comes down, turns at (2, 1), and goes back up: that turning point is the vertex.'
  id: college-algebra/quadratic-functions/term/vertex
- term: axis of symmetry
  plain: The vertical line through the vertex. Fold the parabola along it and the two halves land on each other. Its equation is x = h.
  like: The crease down the middle of a paper heart.
  example: For f(x) = (x − 2)² + 1 the axis of symmetry is the line x = 2.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: 1
      xr:
      - -1
      - 5
      yr:
      - -1
      - 10
      marks:
      - vertex
      hlines:
      - 5
      points:
      - - 0
        - 5
        - (0, 5)
      - - 2
        - 1
        - (2, 1)
      - - 4
        - 5
        - (4, 5)
    caption: The points (0, 5) and (4, 5) are at the same height, each 2 steps from the line x = 2 through the vertex.
  id: college-algebra/quadratic-functions/term/axis-of-symmetry
- term: vertex form
  plain: A quadratic function written as f(x) = a(x − h)² + k. The vertex (h, k) and the way the parabola opens can be read straight from the rule.
  like: 'A street address: it tells you where the turning point lives.'
  example: f(x) = 3(x − 1)² − 4 is in vertex form. Its vertex is (1, −4) and it opens up.
  visual:
    kind: note
    params:
      lines:
      - f(x) = a(x − h)² + k
      - 'vertex: (h, k)'
      - 'a > 0: opens up'
      - 'a < 0: opens down'
    caption: The two numbers h and k in the rule are the two coordinates of the vertex.
  id: college-algebra/quadratic-functions/term/vertex-form
- term: general form
  plain: A quadratic function written as f(x) = ax² + bx + c, fully multiplied out. The number c is the y-intercept, and the vertex takes one short calculation.
  like: A receipt that lists every item but not where the total peaks.
  example: f(x) = 3x² − 6x − 1 is in general form with a = 3, b = −6 and c = −1. It is the same function as 3(x − 1)² − 4.
  visual:
    kind: note
    params:
      lines:
      - f(x) = ax² + bx + c
      - 'y-intercept: (0, c)'
      - vertex at x = [[−b|2a]]
    caption: In general form c shows the y-intercept at once, and the vertex comes from x = [[−b|2a]].
  id: college-algebra/quadratic-functions/term/general-form
- term: maximum value
  plain: The largest output a quadratic function reaches. It exists only when the parabola opens down, and it equals k, the y-value of the vertex.
  like: 'The height of a hilltop: nowhere on the hill is higher.'
  example: f(x) = −(x − 3)² + 4 has a maximum value of 4, reached at x = 3.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 3
      k: 4
      xr:
      - 0
      - 6
      yr:
      - -5
      - 6
      marks:
      - vertex
      hlines:
      - 4
      points:
      - - 3
        - 4
        - (3, 4)
    caption: The curve touches the line y = 4 at the vertex and never rises above it.
  id: college-algebra/quadratic-functions/term/maximum-value
- term: minimum value
  plain: The smallest output a quadratic function reaches. It exists only when the parabola opens up, and it equals k, the y-value of the vertex.
  like: 'The depth of a valley floor: nowhere in the valley is lower.'
  example: f(x) = (x + 1)² − 2 has a minimum value of −2, reached at x = −1.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -1
      k: -2
      xr:
      - -4
      - 2
      yr:
      - -3
      - 7
      marks:
      - vertex
      hlines:
      - -2
      points:
      - - -1
        - -2
        - (−1, −2)
    caption: The curve touches the line y = −2 at the vertex and never drops below it.
  id: college-algebra/quadratic-functions/term/minimum-value
```
