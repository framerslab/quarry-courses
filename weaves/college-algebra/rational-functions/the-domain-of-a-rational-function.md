---
id: f791991a-e70f-54c5-971e-0a7736b77d68
slug: the-domain-of-a-rational-function
title: The domain of a rational function
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/the-domain-of-a-rational-function
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The domain of a rational function

## In plain words

Picture a vending machine with one broken button. Every other button drops a snack. Press the broken one and nothing comes out. A rational function is a fraction machine: one polynomial on top, another polynomial on the bottom. You feed it a number for x. It works out the top, works out the bottom, then divides. Almost every number goes through. The only numbers that fail are the ones that turn the bottom into 0, because no number can be divided by 0. The domain is the list of buttons that work: every real number except the ones that make the bottom zero. Finding the domain means finding the broken buttons and taping over them.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  h: 3
  xr:
  - -2
  - 8
  yr:
  - -6
  - 6
  marks:
  - domain
caption: The graph of y = [[1|x − 3]] has no point above or below x = 3, so its shadow on the x-axis has a gap at 3.
```

![The graph of y = 1/(x − 3) for x from −2 to 8, with the domain marked.](./assets/diagrams/the-domain-of-a-rational-function-picture-1.svg)

## Why it works

Division is multiplication run backward. 12 ÷ 3 = 4 because 4 × 3 = 12. So 12 ÷ 0 asks: what number times 0 gives 12? No number does, since anything times 0 is 0. An input that makes the bottom 0 therefore has no output, so it cannot be in the domain. Nothing else can go wrong. A polynomial only adds, subtracts and multiplies, and those work for every real number. So the top never causes trouble, and the bottom causes trouble only where it equals 0. That is why you look at the bottom and nowhere else.

## The rule

A rational function has the form f(x) = [[P(x)|Q(x)]], where P(x) and Q(x) are polynomials and Q(x) is not the zero polynomial.
Domain of f: every real number x with Q(x) ≠ 0. Solve Q(x) = 0 on the original formula, before any canceling, and leave out each solution.

## How to do it

1. Say what is asked. 'Find the domain' means: list every input x that gives an output.
2. Cover the top. Copy down only the bottom of the formula as it was given. Do not cancel anything first.
3. Set the bottom equal to 0. This hunts for the inputs that would make the machine divide by 0.
4. Solve that equation. If the bottom is a line, undo the adding and the multiplying. If it has x² or higher, factor it and set each factor equal to 0.
5. Plug each solution back into the original bottom and confirm that you get 0.
6. Write the domain: all real numbers except those solutions. On a number line, put an open dot at each excluded number and write the pieces between them in interval notation, joined by ∪.

## Worked example

```quarry-example
title: A quadratic bottom with two excluded inputs
q: 'Find the domain of f(x) = [[2x + 1|x² − x − 12]]. In plain words: list every input x that gives an output, by first finding the inputs that do not.'
steps:
- do: 'Cover the top, 2x + 1. Write down only the bottom: x² − x − 12.'
  because: The top is a polynomial, and a polynomial accepts every real number. Only the bottom can stop the division.
- do: 'Set the bottom equal to 0: x² − x − 12 = 0.'
  because: This step hunts for the inputs that would make the machine divide by 0, so they can be thrown out. It is not solving f(x) = 0.
- do: Factor the bottom. Find two numbers that multiply to −12 and add to −1. They are −4 and 3, so x² − x − 12 = (x − 4)(x + 3).
  because: (−4) × 3 = −12 and −4 + 3 = −1. A factored bottom shows its zeros one factor at a time.
- do: Set each factor equal to 0. x − 4 = 0 gives x = 4. x + 3 = 0 gives x = −3.
  because: A product is 0 only when one of its factors is 0, so these two small equations find every zero of the bottom.
- do: 'Plug each value back into the original bottom. At x = 4: 4² − 4 − 12 = 16 − 4 − 12 = 0. At x = −3: (−3)² − (−3) − 12 = 9 + 3 − 12 = 0.'
  because: Both make the bottom 0. The top is 9 at x = 4 and −5 at x = −3, so f(4) would be 9 ÷ 0 and f(−3) would be −5 ÷ 0. Neither has an answer.
- do: Throw out −3 and 4 and keep everything else. On the number line, put an open dot at −3 and an open dot at 4, then shade the three stretches around them.
  because: 'Two excluded numbers cut the line into three pieces: left of −3, between −3 and 4, and right of 4.'
- do: 'Write the pieces in interval notation from left to right: (−∞, −3) ∪ (−3, 4) ∪ (4, ∞).'
  because: A round parenthesis means that end is left out, and ∪ joins the pieces into one set.
a: |-
  Excluded inputs: x = −3 and x = 4
  Domain: (−∞, −3) ∪ (−3, 4) ∪ (4, ∞)
  In words: all real numbers except −3 and 4
check: 'A second way, in two parts. First, multiply the factors back out: (x − 4)(x + 3) = x² + 3x − 4x − 12 = x² − x − 12, which matches the bottom, so the factoring is right. Second, test one number from each piece in the bottom: x = −4 gives 16 + 4 − 12 = 8, x = 0 gives −12, and x = 5 gives 25 − 5 − 12 = 8. None is 0, so all three pieces belong to the domain, and f(0) = [[1|−12]] = −[[1|12]] is a real output.'
visual:
  kind: number_line
  params:
    pieces:
    - - null
      - -3
      - false
      - false
    - - -3
      - 4
      - false
      - false
    - - 4
      - null
      - false
      - false
    marks:
    - - -3
      - −3
    - - 4
      - "4"
  caption: Open dots at −3 and 4 cut the line into the three pieces of the domain.
id: college-algebra/rational-functions/the-domain-of-a-rational-function/example
```

## The trap

Canceling before you find the domain. f(x) = [[x² − 1|x − 1]] factors to [[(x − 1)(x + 1)|x − 1]] and cancels to x + 1, which looks as if it accepts every number. But the original formula at x = 1 is 0 ÷ 0, which has no answer. The domain is still (−∞, 1) ∪ (1, ∞). Always solve bottom = 0 on the formula as it was given, and simplify only after that.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the number line. For f(x) = [[x|x² − 4]], the bottom is 0 at x = −2 and at x = 2, since (−2)² − 4 = 0 and 2² − 4 = 0. Erase those two dots. Everything that is still drawn is the domain: three stretches of line with two tiny gaps.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -2
        - false
        - false
      - - -2
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
      marks:
      - - -2
        - −2
      - - 2
        - "2"
    caption: Two open dots, at −2 and at 2, mark the only inputs that the function refuses.
- label: As a story
  text: 'The machine for f(x) = [[5|x − 3]] has two jobs: subtract 3 from your number, then divide 5 by the result. Feed it 4 and it computes 5 ÷ 1 = 5. Feed it 8 and it computes 5 ÷ 5 = 1. Feed it 3 and it reaches 5 ÷ 0 and jams. The number 3 is the broken button. Every other button works.'
  visual:
    kind: machine
    params:
      input: x = 3
      rule: "5 ÷ (x − 3)"
      output: no output
    caption: The input 3 makes the rule ask for 5 ÷ 0, so nothing comes out.
- label: With small numbers
  text: 'Take f(x) = [[6|x − 2]] and try whole numbers. In the table, the columns under 0, 1, 3, 4 and 5 each hold an output. There is no column under 2, because f(2) would be 6 ÷ 0. Look at the columns under 1 and 3, the neighbors of 2: both hold ordinary numbers. The trouble sits at 2 alone, not near it.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 3
      - 4
      - 5
      "y":
      - -3
      - -6
      - 6
      - 3
      - 2
    caption: Every input shown has an output; the input 2 is missing because it makes the bottom zero.
- label: Why it must be true
  text: Sharing 12 cookies among 3 plates puts 4 on each. Among 2 plates, 6 each. Among 1 plate, all 12. Among 0 plates, there is nowhere to put a cookie, and no count per plate makes sense. A fraction is a sharing problem, with the bottom as the number of plates. When the bottom is 0, the question has no answer, so that input has no output.
  visual:
    kind: divzero
    params:
      "n": 12
    caption: Sharing among 3, 2 and 1 groups works; sharing among 0 groups has no answer.
- label: As a rule of thumb
  text: The top can be zero. The bottom cannot. Cover the top with your thumb, ask 'when is the bottom 0?', and throw those numbers out. Everything else stays.
```

## Ways to say and write it

```quarry-forms
words: 'Say: ''x can be any real number except 3.'' Or: ''all reals but 3.'''
sentence: The domain of f(x) = [[5|x − 3]] is every real number other than 3, because 3 is the one input that makes the bottom zero.
math:
- x ≠ 3
- (−∞, 3) ∪ (3, ∞)
- '{x | x ≠ 3}'
- 'Graph words: the graph has no point straight above or below x = 3'
analogy: A road that runs forever in both directions with one bridge out at mile 3. You can stand anywhere on the road except on that one spot.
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
    marks:
    - - 3
      - "3"
  caption: The open dot at 3 is the one input left out; everything on both sides of it is in the domain.
```

## Strategy

```quarry-strategy
title: Finding the domain of a rational function
steps:
- Work from the formula exactly as it was given. Do not simplify or cancel yet.
- Ignore the top. Write the bottom by itself.
- Set the bottom equal to 0. The solutions are the inputs to throw out, not the domain itself.
- 'Solve. A bottom like 2x − 6 takes two moves: add 6, then divide by 2. A bottom with x² or x³ needs factoring first, then each factor is set equal to 0.'
- Plug every solution back into the original bottom to see the 0 with your own eyes.
- Line the excluded numbers up from smallest to largest. They cut the number line into pieces. Write each piece with round parentheses and join the pieces with ∪.
- 'Count: one excluded number makes two pieces, two make three, three make four. If nothing is excluded, the domain is (−∞, ∞).'
flow:
- ask: Is there an x anywhere in the bottom?
  "yes": Go on to the next question.
  "no": 'The bottom is a fixed nonzero number, so it can never be 0. Domain: (−∞, ∞).'
- ask: Is the bottom a square plus a positive number, such as x² + 9?
  "yes": 'A square is never negative, so the bottom is never 0. Exclude nothing. Domain: (−∞, ∞).'
  "no": Go on to the next question.
- ask: Is the bottom a line, such as 3x + 2?
  "yes": Set it equal to 0 and solve for x. Exclude that one number.
  "no": Factor the bottom completely, set every factor that contains x equal to 0, and exclude every solution.
- ask: Did you cancel a common factor before solving bottom = 0?
  "yes": Go back to the original formula. A canceled factor still excludes its input.
  "no": Write the domain in interval notation with a gap at each excluded number.
```

## Common mistakes

```quarry-counter
- wrong: For f(x) = [[x − 2|x + 5]], leaving out x = 2 because it makes the top 0.
  why: 'Zero divided by a nonzero number is 0, which is a perfectly good output: f(2) = [[0|7]] = 0. A zero on top never breaks a fraction.'
  right: Only the bottom matters. x + 5 = 0 gives x = −5, so the domain is (−∞, −5) ∪ (−5, ∞), and 2 stays in.
- wrong: For g(x) = [[3|x² + 16]], leaving out x = 4 and x = −4 because 16 is 4².
  why: That would be right for x² − 16. Here the bottom is x² + 16. At x = 4 it is 16 + 16 = 32, and at x = −4 it is also 32. A square is never negative, so x² + 16 is always 16 or more.
  right: Nothing is excluded. The domain is (−∞, ∞).
- wrong: For f(x) = [[1|x − 4]], solving x − 4 = 0 and answering 'the domain is x = 4'.
  why: Solving bottom = 0 finds the broken input, not the working ones. 4 is the one number that is not in the domain.
  right: 'The domain is everything except 4: (−∞, 4) ∪ (4, ∞).'
- wrong: For f(x) = [[1|x + 7]], leaving out x = 7 because a 7 is sitting in the bottom.
  why: "7 + 7 = 14, not 0. The excluded number is the one that makes the whole bottom zero, and that usually has the opposite sign from the number you see."
  right: 'Solve x + 7 = 0 to get x = −7. Check: −7 + 7 = 0. Domain: (−∞, −7) ∪ (−7, ∞).'
- wrong: For h(x) = [[x² − 9|4]], leaving out x = 3 and x = −3. This is a case where the rule has nothing to do.
  why: The x² − 9 is on top. The bottom is the fixed number 4, which is never 0. h(3) = [[0|4]] = 0 is an ordinary output.
  right: No x in the bottom means nothing to exclude. The domain is (−∞, ∞).
```

## Tips

- Memory device: 'The top can be zero. The bottom cannot.' Cover the top with your thumb before you start.
- Check in two directions. Each excluded number, plugged into the original bottom, must give exactly 0. One allowed number from each piece must give a bottom that is not 0.
- Count your pieces. One excluded number gives two intervals, two give three, three give four. If the count is off, a zero of the bottom is missing or an extra one slipped in.
- Count your zeros. A bottom whose highest power is x² has at most two zeros, and one with x³ has at most three, because each zero uses up one factor containing x.
- Use round parentheses at every excluded number and at −∞ and ∞. A square bracket would say the number is included, and it is not.
- Watch the sign. The factor (x − 4) excludes 4, and the factor (x + 3) excludes −3. When unsure, plug the number in and see whether the factor becomes 0.
- Find the domain first, simplify second. Write the excluded numbers at the top of your page so they survive any canceling later.

## Reminders

```quarry-remind
- skill: Domain
  text: The domain is the set of all inputs a function accepts. For f(x) = [[1|x]], the domain is every real number except 0.
- skill: Dividing by zero
  text: No number can be divided by 0. 8 ÷ 0 asks what number times 0 gives 8, and nothing does. But 0 ÷ 8 = 0, because 0 × 8 = 0.
- skill: Solving a linear equation
  text: 'Undo the adding first, then the multiplying. 2x − 6 = 0: add 6 to get 2x = 6, then divide by 2 to get x = 3.'
- skill: A product equal to zero
  text: If two things multiply to 0, one of them is 0. (x − 4)(x + 3) = 0 means x − 4 = 0 or x + 3 = 0, so x = 4 or x = −3.
- skill: Factoring x² + bx + c
  text: Find two numbers that multiply to c and add to b. For x² − x − 12, the numbers are −4 and 3, so it factors as (x − 4)(x + 3).
- skill: A square is never negative
  text: 'x² >= 0 for every real number x: 3² = 9 and (−3)² = 9. So x² plus a positive number is never 0.'
- skill: Interval notation
  text: 'A round parenthesis leaves the end out, and ∪ means ''together with''. (−∞, 3) ∪ (3, ∞) reads: everything below 3, together with everything above 3.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one number to leave out'
  q: 'Find the domain of f(x) = [[4|x − 6]]. In plain words: which inputs give an output?'
  steps:
  - do: 'Look at the bottom only: x − 6.'
    because: The top is the number 4. It never causes trouble.
  - do: 'Set the bottom equal to 0 and solve: x − 6 = 0, so x = 6.'
    because: This finds the one input that would make the bottom zero, so it can be thrown out. Adding 6 to both sides leaves x alone.
  - do: 'Plug it back in: 6 − 6 = 0, so f(6) would be 4 ÷ 0.'
    because: Division by 0 has no answer, so 6 is not in the domain.
  - do: 'Write everything else: (−∞, 6) ∪ (6, ∞).'
    because: One excluded number cuts the number line into two pieces.
  a: |-
    Excluded input: x = 6
    Domain: (−∞, 6) ∪ (6, ∞)
  check: Try a number on each side of 6. f(5) = [[4|5 − 6]] = [[4|−1]] = −4 and f(7) = [[4|7 − 6]] = [[4|1]] = 4. Both work. Only 6 fails.
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 6
        - false
        - false
      - - 6
        - null
        - false
        - false
      marks:
      - - 6
        - "6"
    caption: One open dot at 6 splits the domain into two pieces.
  id: college-algebra/rational-functions/the-domain-of-a-rational-function/ladder/rung-1-one-number-to-leave-out
- title: 'Rung 2: a line on the bottom, a fraction to leave out'
  q: 'Find the domain of g(x) = [[x + 1|3x + 2]]. In plain words: find the input that breaks the division, then keep all the others.'
  steps:
  - do: 'Write the bottom and set it equal to 0: 3x + 2 = 0.'
    because: This finds the input that makes the bottom zero. The top, x + 1, is ignored.
  - do: 'Subtract 2 from both sides: 3x = −2.'
    because: Subtracting 2 undoes the + 2 and keeps the equation balanced.
  - do: 'Divide both sides by 3: x = −[[2|3]].'
    because: Dividing by 3 undoes the multiplying by 3. The answer is a fraction. Leave it exact.
  - do: 'Plug it back in: 3 × (−[[2|3]]) + 2 = −2 + 2 = 0.'
    because: The bottom really is 0 there, so −[[2|3]] must be left out.
  - do: 'Write the domain: (−∞, −[[2|3]]) ∪ (−[[2|3]], ∞).'
    because: One excluded number, two pieces.
  a: |-
    Excluded input: x = −[[2|3]]
    Domain: (−∞, −[[2|3]]) ∪ (−[[2|3]], ∞)
  check: g(0) = [[0 + 1|3 × 0 + 2]] = [[1|2]], so 0 is allowed. g(−1) = [[−1 + 1|3 × (−1) + 2]] = [[0|−1]] = 0, so −1 is allowed too, even though it makes the top 0. Only −[[2|3]] gives a zero bottom.
  id: college-algebra/rational-functions/the-domain-of-a-rational-function/ladder/rung-2-a-line-on-the-bottom-a-fraction-to-leave-out
- title: 'Rung 3: a bottom that is never zero'
  q: 'Find the domain of h(x) = [[x − 3|x² + 9]]. In plain words: is there any input that makes the bottom 0?'
  steps:
  - do: 'Write the bottom and set it equal to 0: x² + 9 = 0.'
    because: 'Same hunt as always: look for inputs that make the bottom zero.'
  - do: 'Subtract 9 from both sides: x² = −9.'
    because: This asks which number, multiplied by itself, gives −9.
  - do: Stop. No real number squared is negative, so this equation has no solution.
    because: x² is 0 or more for every real x, so x² + 9 is 9 or more. The bottom never reaches 0.
  - do: 'Exclude nothing. Domain: (−∞, ∞).'
    because: With no input that breaks the division, every real number is allowed.
  a: |-
    Excluded inputs: none
    Domain: (−∞, ∞), all real numbers
  check: 'Test the tempting numbers. At x = 3 the bottom is 3² + 9 = 18. At x = −3 it is (−3)² + 9 = 18. At x = 0 it is 9, the smallest value it ever takes. It is never 0. The gotcha: x² + 9 is not (x − 3)(x + 3). That product is x² − 9. Also, x = 3 makes the top 0, which gives h(3) = [[0|18]] = 0, an ordinary output.'
  visual:
    kind: squares
    params: {}
    caption: The graph of y = x² never dips below the x-axis, so x² plus a positive number can never be 0.
  id: college-algebra/rational-functions/the-domain-of-a-rational-function/ladder/rung-3-a-bottom-that-is-never-zero
- title: 'Rung 4: pull out a number, then a difference of squares'
  q: 'Find the domain of k(x) = [[x|2x² − 18]]. In plain words: find every input that makes 2x² − 18 equal 0 and leave those out.'
  steps:
  - do: 'Set the bottom equal to 0: 2x² − 18 = 0.'
    because: This finds the inputs that would force a division by 0.
  - do: 'Factor out the 2: 2(x² − 9) = 0.'
    because: Both terms share a factor of 2, since 18 = 2 × 9.
  - do: Factor x² − 9 as (x − 3)(x + 3), giving 2(x − 3)(x + 3) = 0.
    because: (x − 3)(x + 3) = x² + 3x − 3x − 9 = x² − 9. The middle terms cancel.
  - do: 'Set each factor that contains x equal to 0: x − 3 = 0 gives x = 3, and x + 3 = 0 gives x = −3.'
    because: A product is 0 only when a factor is 0. The factor 2 is never 0, so it adds nothing.
  - do: 'Plug both back in: 2 × 3² − 18 = 18 − 18 = 0, and 2 × (−3)² − 18 = 18 − 18 = 0.'
    because: Both inputs make the bottom zero, so both are thrown out.
  - do: 'Write the domain: (−∞, −3) ∪ (−3, 3) ∪ (3, ∞).'
    because: Two excluded numbers cut the line into three pieces.
  a: |-
    Excluded inputs: x = −3 and x = 3
    Domain: (−∞, −3) ∪ (−3, 3) ∪ (3, ∞)
  check: 'A second route to the same zeros: 2x² = 18, so x² = 9, and the two numbers whose square is 9 are 3 and −3. Also test allowed inputs: k(0) = [[0|−18]] = 0, so 0 stays in the domain even though it makes the top 0, and k(1) = [[1|2 − 18]] = −[[1|16]] works. The gotcha is forgetting −3.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -3
        - false
        - false
      - - -3
        - 3
        - false
        - false
      - - 3
        - null
        - false
        - false
      marks:
      - - -3
        - −3
      - - 3
        - "3"
    caption: Both −3 and 3 are left out, because squaring either one gives 9.
  id: college-algebra/rational-functions/the-domain-of-a-rational-function/ladder/rung-4-pull-out-a-number-then-a-difference-of-squares
- title: 'Rung 5: a common factor that tempts you to cancel'
  q: 'Find the domain of m(x) = [[x² − 4|x² − 7x + 10]]. In plain words: which inputs does the formula, as written, accept?'
  steps:
  - do: 'Do not cancel anything yet. Write the original bottom and set it equal to 0: x² − 7x + 10 = 0.'
    because: The domain belongs to the formula as it was given, before any simplifying.
  - do: 'Factor: two numbers that multiply to 10 and add to −7 are −2 and −5, so (x − 2)(x − 5) = 0.'
    because: (−2) × (−5) = 10 and −2 + (−5) = −7.
  - do: 'Set each factor equal to 0: x = 2 and x = 5.'
    because: These are the inputs that make the bottom zero, so they are the ones to throw out.
  - do: 'Plug both back in: 2² − 7 × 2 + 10 = 4 − 14 + 10 = 0, and 5² − 7 × 5 + 10 = 25 − 35 + 10 = 0.'
    because: Both make the original bottom 0.
  - do: 'Notice the top: x² − 4 = (x − 2)(x + 2). It shares the factor (x − 2) with the bottom. Keep 2 excluded anyway.'
    because: At x = 2 the original formula is 0 ÷ 0. That asks what number times 0 gives 0, and every number does, so there is no single answer. The canceled form [[x + 2|x − 5]] matches m only at inputs m already accepts.
  - do: 'Write the domain: (−∞, 2) ∪ (2, 5) ∪ (5, ∞).'
    because: Two excluded numbers, three pieces.
  a: |-
    Excluded inputs: x = 2 and x = 5
    Domain: (−∞, 2) ∪ (2, 5) ∪ (5, ∞)
  check: 'Plug into the original, not the canceled form. At x = 2: top 2² − 4 = 0, bottom 0, so 0 ÷ 0, no answer. At x = 5: top 25 − 4 = 21, bottom 0, so 21 ÷ 0, no answer. At x = 0: m(0) = [[−4|10]] = −[[2|5]], which works. Two excluded numbers and three pieces, as expected.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 2
        - false
        - false
      - - 2
        - 5
        - false
        - false
      - - 5
        - null
        - false
        - false
      marks:
      - - 2
        - "2"
      - - 5
        - "5"
    caption: The input 2 stays excluded even though its factor cancels.
  id: college-algebra/rational-functions/the-domain-of-a-rational-function/ladder/rung-5-a-common-factor-that-tempts-you-to-cancel
- title: 'Rung 6: a cubic bottom with three excluded inputs'
  q: 'Find the domain of p(x) = [[x + 2|x³ − 4x² − 5x]]. In plain words: find every input that makes the bottom 0, then keep all the rest.'
  steps:
  - do: 'Set the bottom equal to 0: x³ − 4x² − 5x = 0.'
    because: This finds every input that would force a division by 0.
  - do: 'Factor out x: x(x² − 4x − 5) = 0.'
    because: Every term of the bottom contains at least one x.
  - do: 'Factor the part in parentheses: two numbers that multiply to −5 and add to −4 are −5 and 1. So x(x − 5)(x + 1) = 0.'
    because: (−5) × 1 = −5 and −5 + 1 = −4.
  - do: 'Set each of the three factors equal to 0: x = 0, x − 5 = 0 gives x = 5, and x + 1 = 0 gives x = −1.'
    because: A product is 0 only when a factor is 0. The lone x out front is a factor too, and it is the one people forget.
  - do: 'Plug each back into the original bottom. At 0: 0 − 0 − 0 = 0. At 5: 125 − 100 − 25 = 0. At −1: (−1)³ − 4 × (−1)² − 5 × (−1) = −1 − 4 + 5 = 0.'
    because: All three make the bottom zero, so all three are thrown out.
  - do: 'Put them in order, −1, 0, 5, and write the domain: (−∞, −1) ∪ (−1, 0) ∪ (0, 5) ∪ (5, ∞).'
    because: Three excluded numbers cut the line into four pieces.
  a: |-
    Excluded inputs: x = −1, x = 0 and x = 5
    Domain: (−∞, −1) ∪ (−1, 0) ∪ (0, 5) ∪ (5, ∞)
  check: 'Test one number from each of the four pieces in the original bottom. At x = −2: −8 − 16 + 10 = −14. At x = −[[1|2]]: −[[1|8]] − 1 + [[5|2]] = [[11|8]]. At x = 1: 1 − 4 − 5 = −8. At x = 6: 216 − 144 − 30 = 42. None is 0, so all four pieces belong. Also, x = −2 makes the top 0, and p(−2) = [[0|−14]] = 0 is an ordinary output, so −2 stays in the domain.'
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - -1
        - false
        - false
      - - -1
        - 0
        - false
        - false
      - - 0
        - 5
        - false
        - false
      - - 5
        - null
        - false
        - false
      marks:
      - - -1
        - −1
      - - 0
        - "0"
      - - 5
        - "5"
    caption: Three open dots, at −1, 0 and 5, leave four pieces of domain.
  id: college-algebra/rational-functions/the-domain-of-a-rational-function/ladder/rung-6-a-cubic-bottom-with-three-excluded-inputs
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/the-domain-of-a-rational-function/flash/in-the-vending-machine-picture-which
  q: In the vending machine picture, which buttons are the broken ones for a rational function?
  a: |-
    The inputs that turn the bottom of the fraction into 0.
    Every other real number works, so the domain is all real numbers except those.
- id: college-algebra/rational-functions/the-domain-of-a-rational-function/flash/why-do-you-check-only-the
  q: Why do you check only the bottom of a rational function when finding the domain, and never the top?
  a: |-
    The top is a polynomial. It only adds, subtracts and multiplies, and those work for every real number.
    The one step that can fail is the division, and it fails only when the bottom equals 0.
- id: college-algebra/rational-functions/the-domain-of-a-rational-function/flash/find-the-domain-of-f-x
  q: Find the domain of f(x) = [[x + 1|x² − 5x + 6]].
  a: |-
    Set the bottom equal to 0: x² − 5x + 6 = 0.
    Factor: (x − 2)(x − 3) = 0, so x = 2 or x = 3.
    Check: 2² − 5 · 2 + 6 = 0 and 3² − 5 · 3 + 6 = 0.
    Domain: (−∞, 2) ∪ (2, 3) ∪ (3, ∞).
- id: college-algebra/rational-functions/the-domain-of-a-rational-function/flash/f-x-x2-9-x
  q: f(x) = [[x² − 9|x − 3]] cancels to x + 3. Is x = 3 in the domain?
  a: |-
    No. In the formula as it was given, x = 3 makes the bottom 0, and the machine tries 0 ÷ 0, which has no answer.
    Domain: (−∞, 3) ∪ (3, ∞).
    Solve bottom = 0 first. Cancel only after that.
```
