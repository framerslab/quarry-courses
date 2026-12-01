---
id: edf629dd-ead6-5bee-bd29-8d8320bba0f0
slug: practice
title: 'Inverses and radical functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverses-and-radical-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverses and radical functions: practice

## Worked examples

```quarry-examples
- title: Inverse of the left half of a parabola
  q: f(x) = (x + 1)² − 4 with the restricted domain x ≤ −1. Find f^{−1}(x), and give its domain and range.
  steps:
  - do: Say what the question asks. f takes an input x that is −1 or less and gives an output. You need the rule that takes each output back to its input, plus the numbers that rule accepts and the numbers it produces.
    because: Knowing what you are looking for tells you when you are done.
  - do: Find the vertex and confirm the cut. The square (x + 1)² is smallest, equal to 0, when x = −1, and then f(−1) = 0 − 4 = −4. The vertex is (−1, −4), and x ≤ −1 keeps the left half.
    because: Keeping one whole side of the vertex, the vertex included, makes the parabola one-to-one and loses no output, so the cut sits at the vertex.
  - do: 'Write down the domain and range of f. Domain: x ≤ −1. Range: y ≥ −4.'
    because: The vertex is the lowest point, so the outputs start at −4 and go up. You will need both lists for the inverse.
  - do: 'Write y = (x + 1)² − 4, then swap the letters: x = (y + 1)² − 4.'
    because: The inverse trades the roles of input and output, and swapping x and y makes that trade on paper.
  - do: 'Add 4 to both sides: x + 4 = (y + 1)².'
    because: Adding 4 undoes the subtract 4, which was the last thing done to y.
  - do: 'Take the square root of both sides: y + 1 = ±√{x + 4}.'
    because: A number and its negative have the same square, so y + 1 is either √{x + 4} or its negative; the two are the same only when x + 4 = 0.
  - do: 'Choose the sign. The outputs of the inverse are the inputs of f, so y ≤ −1, which means y + 1 ≤ 0. Keep the minus: y + 1 = −√{x + 4}.'
    because: √{x + 4} is never negative, so the minus version is 0 or less for every x in the domain, as y + 1 must be. The plus version is above 0 for every x except −4.
  - do: 'Subtract 1 from both sides: y = −1 − √{x + 4}. So f^{−1}(x) = −1 − √{x + 4}.'
    because: Subtracting 1 leaves y alone.
  - do: 'State the domain and range of the inverse by trading the two lists from the third step. Domain: x ≥ −4. Range: y ≤ −1.'
    because: 'The inverse takes in what f put out, and puts out what f took in. The domain also agrees with the root: x + 4 ≥ 0 gives x ≥ −4.'
  a: |-
    f^{−1}(x) = −1 − √{x + 4}
    Domain: x ≥ −4, or [−4, ∞)
    Range: y ≤ −1, or (−∞, −1]
  check: Send a number around the loop. f(−4) = (−4 + 1)² − 4 = 9 − 4 = 5. Then f^{−1}(5) = −1 − √{5 + 4} = −1 − 3 = −4, the number you started with. With the plus sign you would get −1 + 3 = 2, which is not in the domain x ≤ −1, so the minus sign is the right one.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -1
      k: -4
      xr:
      - -6
      - 4
      yr:
      - -6
      - 8
      marks:
      - vertex
      points:
      - - -4
        - 5
        - (−4, 5)
      - - -1
        - -4
        - (−1, −4)
    caption: The whole parabola is drawn; keep only the part to the left of the vertex (−1, −4), where each height is reached once.
  id: college-algebra/inverses-and-radical-functions/example/inverse-of-the-left-half-of-a-parabola
- title: From a square root back to half a parabola
  q: f(x) = √{2x + 8}. Find the domain and range of f, then find f^{−1}(x) with its domain.
  steps:
  - do: 'Say what the question asks. First: which inputs does f accept, and which outputs can it give. Second: the rule that turns each output back into its input, and the inputs that rule is allowed to take.'
    because: There are two jobs here, and the answers to the first job are needed for the second.
  - do: 'Find the domain of f. The inside must be 0 or more: 2x + 8 ≥ 0. Subtract 8: 2x ≥ −8. Divide by 2: x ≥ −4.'
    because: A square root has no real value when its inside is negative. This step finds the inputs that keep the inside from going negative. At x = −4 the inside is 2 · (−4) + 8 = 0, the smallest value allowed.
  - do: 'Find the range of f. At x = −4 the output is √{0} = 0, and larger inputs give larger roots without limit. Range: y ≥ 0.'
    because: The square root symbol means the root that is 0 or more, so f never gives a negative output.
  - do: 'Write y = √{2x + 8} and swap the letters: x = √{2y + 8}.'
    because: Swapping x and y trades input and output, which is what an inverse function does.
  - do: 'Square both sides: x² = 2y + 8.'
    because: Squaring undoes a square root.
  - do: 'Subtract 8 from both sides: x² − 8 = 2y. Then divide both sides by 2: y = [[x² − 8|2]].'
    because: These steps undo the add 8 and the times 2, which leaves y alone.
  - do: Attach the domain. The inverse accepts only the outputs of f, so x ≥ 0. The inverse is f^{−1}(x) = [[x² − 8|2]] for x ≥ 0.
    because: Without the condition x ≥ 0 this formula is a whole parabola, which is not a one-to-one function. The condition keeps the half that matches f.
  - do: 'State the range of the inverse: y ≥ −4.'
    because: It is the domain of f. At x = 0 the inverse gives [[0 − 8|2]] = −4, and its outputs grow from there.
  a: |-
    Domain of f: x ≥ −4
    Range of f: y ≥ 0
    f^{−1}(x) = [[x² − 8|2]], for x ≥ 0
    Range of f^{−1}: y ≥ −4
  check: f(14) = √{2 · 14 + 8} = √{36} = 6. Then f^{−1}(6) = [[6² − 8|2]] = [[28|2]] = 14, back where you started. Notice that the formula would also turn −6 into 14, but f never gives the output −6, which is why the inverse is limited to x ≥ 0.
  visual:
    kind: graph
    params:
      fn: sqrt
      b: 2
      h: -4
      xr:
      - -6
      - 16
      yr:
      - -1
      - 7
      marks:
      - domain
      - range
      points:
      - - -4
        - 0
        - (−4, 0)
      - - 14
        - 6
        - (14, 6)
    caption: The graph starts at (−4, 0) and goes only right and up, which shows the domain x ≥ −4 and the range y ≥ 0.
  id: college-algebra/inverses-and-radical-functions/example/from-a-square-root-back-to-half-a-parabola
- title: Inverse of a fraction with x on the top and the bottom
  q: f(x) = [[2x + 1|x − 3]]. Find f^{−1}(x), and give the domain and range of both f and f^{−1}.
  steps:
  - do: Say what the question asks. f takes any x except one that makes its bottom zero. You need the rule that reverses f, and for each of the two functions the inputs it accepts and the outputs it can give.
    because: A rational function and its inverse each have one forbidden input, and those two numbers answer the domain and range questions.
  - do: 'Find the domain of f. Set the bottom equal to 0: x − 3 = 0, so x = 3. Throw that input out. Domain of f: x ≠ 3.'
    because: 'This finds the one input that would make the bottom zero, and dividing by zero has no answer. Plugging in shows it: f(3) would be [[7|0]].'
  - do: 'Write y = [[2x + 1|x − 3]] and swap the letters: x = [[2y + 1|y − 3]].'
    because: Swapping x and y trades input and output.
  - do: 'Multiply both sides by (y − 3): x(y − 3) = 2y + 1.'
    because: Multiplying by the bottom clears the fraction, so y is no longer trapped in a denominator.
  - do: 'Distribute the x: xy − 3x = 2y + 1.'
    because: You need the y terms as separate pieces before you can collect them.
  - do: 'Move every y term to the left and everything else to the right. Subtract 2y from both sides and add 3x to both sides: xy − 2y = 3x + 1.'
    because: y appears twice. You can solve for it only after all of its terms sit on one side.
  - do: 'Factor out y: y(x − 2) = 3x + 1.'
    because: xy − 2y is y times x minus y times 2, so y comes out front and now appears once.
  - do: 'Divide both sides by (x − 2): y = [[3x + 1|x − 2]]. So f^{−1}(x) = [[3x + 1|x − 2]].'
    because: Dividing by the bracket leaves y alone.
  - do: 'Find the domain of f^{−1}. Set its bottom equal to 0: x − 2 = 0, so x = 2. Domain of f^{−1}: x ≠ 2.'
    because: 'This finds the one input that would make the new bottom zero: f^{−1}(2) would be [[7|0]].'
  - do: 'Trade the lists. The range of f is the domain of f^{−1}: y ≠ 2. The range of f^{−1} is the domain of f: y ≠ 3.'
    because: Whatever one function puts out, the other takes in. So f never gives the output 2, and f^{−1} never gives the output 3.
  a: |-
    f^{−1}(x) = [[3x + 1|x − 2]]
    f: domain x ≠ 3, range y ≠ 2
    f^{−1}: domain x ≠ 2, range y ≠ 3
  check: 'f(4) = [[2 · 4 + 1|4 − 3]] = [[9|1]] = 9. Then f^{−1}(9) = [[3 · 9 + 1|9 − 2]] = [[28|7]] = 4, the starting number. The range can be tested too: asking for f(x) = 2 means 2x + 1 = 2(x − 3) = 2x − 6, which would need 1 = −6, so the output 2 never happens.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
    caption: The domain of f is every number except 3, which shows as an open circle.
  id: college-algebra/inverses-and-radical-functions/example/inverse-of-a-fraction-with-x-on-the-top-and-the-bottom
- title: A cubic, its inverse, and the round trip both ways
  q: f(x) = (x − 1)³ + 4. Find f^{−1}(x), say whether the domain needs a cut, and confirm that f and f^{−1} undo each other.
  steps:
  - do: Say what the question asks. You need the rule that reverses f. You also need to decide whether f is already a one-to-one function, and then show that doing f and then f^{−1}, or f^{−1} and then f, returns the x you started with.
    because: Three separate things are asked, and listing them keeps any from being skipped.
  - do: Decide about a cut. The graph of f is the graph of y = x³ moved right 1 and up 4. It climbs the whole way, so every horizontal line meets it once. No cut is needed.
    because: Moving a graph does not change how many times a horizontal line meets it, and y = x³ is a one-to-one function.
  - do: 'Write y = (x − 1)³ + 4 and swap the letters: x = (y − 1)³ + 4.'
    because: Swapping x and y trades input and output.
  - do: 'Subtract 4 from both sides: x − 4 = (y − 1)³.'
    because: Subtracting 4 undoes the add 4, the last thing done to y.
  - do: 'Take the cube root of both sides: ∛(x − 4) = y − 1.'
    because: The cube root undoes the cube. There is no ± here, because every number has only one real cube root.
  - do: 'Add 1 to both sides: y = ∛(x − 4) + 1. So f^{−1}(x) = ∛(x − 4) + 1.'
    because: Adding 1 leaves y alone.
  - do: State the domains. f accepts every real number, and so does f^{−1}.
    because: A cube root accepts negative numbers, zero and positive numbers, so nothing has to be thrown out.
  - do: 'Compute f(f^{−1}(x)). Put ∛(x − 4) + 1 in place of x in f: (∛(x − 4) + 1 − 1)³ + 4 = (∛(x − 4))³ + 4 = x − 4 + 4 = x.'
    because: The +1 and −1 cancel, cubing undoes the cube root, and −4 + 4 is 0.
  - do: 'Compute f^{−1}(f(x)). Put (x − 1)³ + 4 in place of x in f^{−1}: ∛((x − 1)³ + 4 − 4) + 1 = ∛((x − 1)³) + 1 = x − 1 + 1 = x.'
    because: Both orders must return x before you can call two functions inverses.
  a: |-
    f^{−1}(x) = ∛(x − 4) + 1
    No cut is needed. Both functions have the domain (−∞, ∞).
    f(f^{−1}(x)) = x and f^{−1}(f(x)) = x
  check: 'Use numbers. f(3) = (3 − 1)³ + 4 = 8 + 4 = 12, and f^{−1}(12) = ∛(12 − 4) + 1 = ∛8 + 1 = 2 + 1 = 3. The point (3, 12) is on the graph of f and the point (12, 3) is on the graph of f^{−1}: the same point reflected across the line y = x. A negative input works too: f(−1) = (−2)³ + 4 = −4, and f^{−1}(−4) = ∛(−8) + 1 = −2 + 1 = −1.'
  visual:
    kind: compose
    params:
      x: "3"
      inner: subtract 1, cube, add 4
      mid: "12"
      outer: subtract 4, cube root, add 1
      out: "3"
    caption: The second machine reverses each step of the first in the opposite order, so 3 goes in and 3 comes out.
  id: college-algebra/inverses-and-radical-functions/example/a-cubic-its-inverse-and-the-round-trip-both-ways
- title: Are they inverses? It depends on the domain
  q: f(x) = x² − 9 and g(x) = √{x + 9}. Is g the inverse of f when the domain of f is all real numbers? Is g the inverse of f when f has the restricted domain x ≥ 0?
  steps:
  - do: Say what the question asks. Two functions are inverses when each one undoes the other. So run an input through g and then f, and through f and then g, and see whether the input always comes back.
    because: Undoing has to work in both orders, for every allowed input.
  - do: 'Compute f(g(x)). Put √{x + 9} in place of x in f: (√{x + 9})² − 9 = x + 9 − 9 = x. This holds for every x that g accepts, which is x ≥ −9.'
    because: Squaring a square root gives back the inside, as long as the inside is 0 or more.
  - do: 'Compute g(f(x)). Put x² − 9 in place of x in g: √{x² − 9 + 9} = √{x²}.'
    because: The −9 and the +9 cancel under the root.
  - do: 'Test √{x²} with a positive input. Take x = 5: f(5) = 25 − 9 = 16, and g(16) = √{16 + 9} = √{25} = 5. The 5 came back.'
    because: A number test shows what √{x²} does in practice.
  - do: 'Test with a negative input. Take x = −5: f(−5) = 25 − 9 = 16, and g(16) = √{25} = 5. You put in −5 and got back 5.'
    because: The square root symbol always gives the root that is 0 or more, so √{x²} returns x only when x is 0 or more.
  - do: Answer the first question. With all real numbers allowed, g(f(x)) = x fails for every negative x, so g is not the inverse of f.
    because: 'On all real numbers f is not a one-to-one function: −5 and 5 share the output 16, and g can return only one of them.'
  - do: 'Answer the second question. With the restricted domain x ≥ 0, every allowed input comes back: g(f(x)) = √{x²} = x. Together with the second step, both orders give x, so g is the inverse of f.'
    because: The cut at the vertex, x = 0, removes the negative inputs that failed.
  a: |-
    All real numbers: no, because g(f(−5)) = 5, not −5.
    Restricted domain x ≥ 0: yes, because f(g(x)) = x and g(f(x)) = x.
  check: 'The table shows g(f(x)) for five inputs. The output matches the input in the columns under 0, 2 and 5, and it does not match in the columns under −5 and −2. A second way to see it: g gives only outputs that are 0 or more, so it could never hand back a negative input.'
  visual:
    kind: fntable
    params:
      in: x
      out: g(f(x))
      x:
      - -5
      - -2
      - 0
      - 2
      - 5
      "y":
      - 5
      - 2
      - 0
      - 2
      - 5
    caption: The output equals the input only in the columns where x is 0 or more.
  id: college-algebra/inverses-and-radical-functions/example/are-they-inverses-it-depends-on-the-domain
```

## Traps

```quarry-traps
- Reading f^{−1}(x) as 1 divided by f(x). The small −1 is a name tag that means inverse, not a power. For f(x) = x + 4 the inverse is x − 4, not [[1|x + 4]].
- Inverting a whole parabola. f(x) = x² fails the horizontal line test, so first give it a restricted domain by cutting at the vertex, then find the inverse of the half you kept.
- Leaving ± in the answer, or keeping the wrong sign. If you kept the half to the right of the vertex, the inverse uses the plus sign in front of the root. If you kept the left half, it uses the minus sign. Test one number to be sure it lands back in the restricted domain.
- Forgetting the domain of the inverse. The domain of f^{−1} is the range of f. The inverse of f(x) = √{x} is x² only for x ≥ 0, not the whole parabola.
- Giving a cube root a restriction. ∛(−8) = −2 is a real number, so a cube root function accepts every real number. Only even roots need the inside to be 0 or more.
- Using > where ≥ belongs. √{0} = 0 is allowed, so the domain of √{2x − 6} is x ≥ 3, with 3 included.
- Dividing too early in a rational function. After you clear the fraction, move every term that has y to one side, factor y out, and only then divide.
- Checking only one order. Two functions are inverses when f(g(x)) = x and g(f(x)) = x both hold. With f(x) = x² and g(x) = √{x}, the first order works and the second fails for negative x.
```

## Quick checks

```quarry-quick
- q: Where do you cut the domain of f(x) = (x − 4)² + 1 so that it becomes a one-to-one function?
  a: |-
    At the vertex, x = 4. Keep x ≥ 4 or keep x ≤ 4.
    On either half, each output comes from only one input.
  id: college-algebra/inverses-and-radical-functions/quick/where-do-you-cut-the-domain
- q: f(x) = x² + 6 with the restricted domain x ≤ 0. What is f^{−1}(x)?
  a: |-
    f^{−1}(x) = −√{x − 6}, for x ≥ 6
    The minus sign is there because the inverse must give back inputs that are 0 or less. Check: f(−2) = 10 and −√{10 − 6} = −2.
  id: college-algebra/inverses-and-radical-functions/quick/f-x-x2-6-with
- q: Find the inverse of f(x) = x³ + 7. Is a cut needed?
  a: |-
    f^{−1}(x) = ∛(x − 7)
    No cut is needed, because this cubic is already a one-to-one function. Check: f(1) = 8 and ∛(8 − 7) = 1.
  id: college-algebra/inverses-and-radical-functions/quick/find-the-inverse-of-f-x
- q: Find the domain of f(x) = √{3x + 12}.
  a: |-
    x ≥ −4, or [−4, ∞)
    The inside must be 0 or more: 3x + 12 ≥ 0 gives 3x ≥ −12, so x ≥ −4.
  id: college-algebra/inverses-and-radical-functions/quick/find-the-domain-of-f-x
- q: What is the domain of g(x) = ∛(x − 5)?
  a: |-
    Every real number, (−∞, ∞)
    A cube root accepts negative insides: g(−3) = ∛(−8) = −2.
  id: college-algebra/inverses-and-radical-functions/quick/what-is-the-domain-of-g-x
- q: Find the inverse of f(x) = [[3x|x + 2]].
  a: |-
    f^{−1}(x) = [[2x|3 − x]], with x ≠ 3
    Swap to get x = [[3y|y + 2]], clear the fraction to get xy + 2x = 3y, collect y to get 2x = y(3 − x), then divide. Check: f(4) = [[12|6]] = 2 and f^{−1}(2) = [[4|1]] = 4.
  id: college-algebra/inverses-and-radical-functions/quick/find-the-inverse-of-f-x-2
- q: The point (2, 9) is on the graph of f. Name a point that must be on the graph of f^{−1}.
  a: |-
    (9, 2)
    The inverse swaps input and output, which reflects the point across the line y = x.
  id: college-algebra/inverses-and-radical-functions/quick/the-point-2-9-is-on
- q: f(x) = 2x − 6 and g(x) = [[x + 6|2]]. Compute f(g(x)) and g(f(x)). Are f and g inverses?
  a: |-
    f(g(x)) = 2 · [[x + 6|2]] − 6 = x + 6 − 6 = x
    g(f(x)) = [[2x − 6 + 6|2]] = [[2x|2]] = x
    Yes. Both orders return x.
  id: college-algebra/inverses-and-radical-functions/quick/f-x-2x-6-and
```
