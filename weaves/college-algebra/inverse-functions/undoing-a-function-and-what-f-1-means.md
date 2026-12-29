---
id: "63a5c084-a708-5f39-889d-eda4e9bbbd4a"
slug: undoing-a-function-and-what-f-1-means
title: Undoing a function, and what f^-1 means
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Undoing a function, and what f^-1 means

## In plain words

Think of a coat check. You hand over your coat and get a numbered ticket. That is a function: coat in, ticket number out. At the end of the night you run it backward: ticket number in, coat out. The backward process is the **inverse function**. It takes each output back to the input it came from. If a function f turns 3 into 7, its inverse turns 7 back into 3. The inverse is written f^{−1} and read as f inverse. The small −1 is part of the name, a tag that says: this is f, run backward. It is not a power, and it does not mean 1 divided by f.

## Picture

```quarry-visual
kind: mapping
params:
  pairs:
  - - 1
    - 5
  - - 2
    - 9
  - - 3
    - 7
  - - 4
    - 2
  - - 7
    - 10
  ok: true
caption: 'Each arrow is f going forward. Follow an arrow from its tip back to its tail and you are using f^{−1}: the arrow from 3 to 7 gives f^{−1}(7) = 3.'
```

![A mapping diagram: 1 goes to 5, 2 goes to 9, 3 goes to 7, 4 goes to 2 and 7 goes to 10. It is a function.](./assets/diagrams/undoing-a-function-and-what-f-1-means-picture-1.svg)

## Why it works

Undoing means getting back what you started with. If f sends a to b, the only way to return to a is to send b to a. So f(a) = b forces f^{−1}(b) = a. The symbol itself is a convention. People chose −1 because undoing a function is a little like dividing after multiplying: both take you back to where you began. But here the −1 sits on the name f, not on a number, so it does not mean 1 over f. Ignore that and answers break: with f(x) = 2x + 3, f^{−1}(11) = 4, while [[1|f(11)]] = [[1|25]].

## The rule

When f has an inverse function and f(a) = b, then f^{−1}(b) = a. The inverse function f^{−1} takes each output of f back to the input it came from. The −1 is part of the name, not a power: f^{−1}(x) does not mean [[1|f(x)]].

## How to do it

1. Read f^{−1}(b) as a question in plain words: b came out of f. Which input went in?
2. Rewrite the question as f(?) = b. The number inside f^{−1}( ) is an output of f.
3. Find that input. In a table, find b in the output row and read the input above it. With a formula, set the formula equal to b and solve for x.
4. Write the answer as f^{−1}(b) = the input you found.
5. Check by going forward: put your answer into f and confirm that b comes out.

## Table

```quarry-table
head:
- Written
- Say it
- What it means
- Value, with f(x) = 2x + 3
rows:
- - f(11)
  - f of 11
  - Put 11 into f and read the output.
  - "2 · 11 + 3 = 25"
- - f^{−1}(11)
  - f inverse of 11
  - "11 came out of f. Find the input that went in."
  - "4, because f(4) = 2 · 4 + 3 = 11"
- - '[[1|f(11)]]'
  - one over f of 11
  - "1 divided by the output f(11). This is a reciprocal."
  - '[[1|25]]'
- - '[f(11)]^{−1}'
  - f of 11, all to the power −1
  - Another way to write [[1|f(11)]]. The brackets make the −1 a power.
  - '[[1|25]]'
- - "5^{−1}"
  - "5 to the power −1"
  - 'On a number, −1 is a power: 1 divided by the number.'
  - '[[1|5]], no function involved'
```

## Worked example

```quarry-example
title: Reading f^{−1}(7) from a table, and telling it apart from two look-alikes
q: 'The table shows a function f. Find f^{−1}(7). Then show that the answer is not f(7) and not [[1|f(7)]]. In plain words, f^{−1}(7) asks: 7 came out of f, which input went in?'
steps:
- do: 'Say what is asked. f^{−1}(7) means: 7 came out of f. Find the input that went in.'
  because: f^{−1} takes an output of f back to its input, so the 7 here is an output of f, not an input.
- do: Rewrite the question as f(?) = 7.
  because: f(a) = b and f^{−1}(b) = a are the same fact read in two directions.
- do: Look along the bottom row of the table, the f(x) row, for 7. It appears once, in the third column.
  because: The bottom row holds the outputs of f, and 7 is being used as an output.
- do: Read the input directly above that 7. It is 3. So f(3) = 7.
  because: In the table each output sits under the input that produced it.
- do: 'Write the answer: f^{−1}(7) = 3.'
  because: The rule says f(a) = b gives f^{−1}(b) = a. Here a = 3 and b = 7.
- do: Compare with f(7). Find 7 in the top row, in the last column. Below it is 10, so f(7) = 10.
  because: 'f(7) uses 7 as an input. f^{−1}(7) uses 7 as an output. Those are different questions, and here their answers differ: 3 and 10.'
- do: Compare with [[1|f(7)]]. Since f(7) = 10, this is [[1|10]].
  because: "1 over f(7) is 1 divided by an output. It is a reciprocal, not the inverse function."
a: |-
  f^{−1}(7) = 3
  f(7) = 10, a different question
  [[1|f(7)]] = [[1|10]], a reciprocal and not an inverse
check: 'Go forward. Put the answer 3 into f: the column under the input 3 shows 7, so f(3) = 7. Since f turns 3 into 7, undoing f turns 7 back into 3. The answer holds.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - 1
    - 2
    - 3
    - 4
    - 7
    "y":
    - 5
    - 9
    - 7
    - 2
    - 10
    solve: 7
  caption: The 7 in the output row is highlighted, and the arrow points up to its input, 3.
id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/example
```

## The trap

Reading f^{−1}(x) as [[1|f(x)]]. On the name of a function, −1 means inverse, not 1 over. To avoid the mistake, say f inverse out loud and turn f^{−1}(b) into the question f(?) = b before you compute anything. When 1 over f(x) is meant, it is written [[1|f(x)]] or [f(x)]^{−1}, with the −1 outside brackets.

## Other ways to see it

```quarry-ways
- label: 'As a picture: walk the arrows backward'
  text: 'Draw the inputs of f in one oval and the outputs in another, with an arrow from each input to its output. f follows the arrows from tail to tip: 1 to 4, 2 to 6, 3 to 8. The inverse function f^{−1} uses the very same arrows, walked from tip to tail: 4 back to 1, 6 back to 2, 8 back to 3. No new arrows are drawn. So f(2) = 6 and f^{−1}(6) = 2 are one arrow, read in two directions.'
  visual:
    kind: mapping
    params:
      pairs:
      - - 1
        - 4
      - - 2
        - 6
      - - 3
        - 8
      ok: true
    caption: f goes along each arrow from left to right. f^{−1} goes back along the same arrow from right to left.
- label: 'As a story: caller ID'
  text: 'A contact list with one number saved under each name is a function: you pick a name and it gives that number. When no two names share a number, caller ID is its inverse function: a number on the list comes in and the phone shows the name. Caller ID does no arithmetic on the phone number. It does not divide 1 by it. It looks up who the number belongs to. That is what f^{−1} does: it looks up which input an output belongs to.'
- label: 'With small numbers: a round trip'
  text: 'Let g be the function that adds 5. Put in 4 and g gives 9. To undo that, subtract 5, and 9 goes back to 4. So g(4) = 9 and g^{−1}(9) = 4. Try another: g(10) = 15, so g^{−1}(15) = 10. Going through g and then through g^{−1} brings you back to the number you started with, like walking 5 steps forward and then 5 steps back.'
  visual:
    kind: compose
    params:
      x: "4"
      inner: 'g: add 5'
      mid: "9"
      outer: 'g^{−1}: subtract 5'
      out: "4"
    caption: The number 4 goes in, becomes 9, and the inverse brings it back to 4.
- label: 'A rule of thumb: two questions'
  text: 'f answers the question: this went in, what comes out? f^{−1} answers the opposite question: this came out, what went in? Whenever you see f^{−1}(7), say to yourself: 7 came out of f, what went in? Then rewrite it as f(?) = 7 and hunt for the input.'
  visual:
    kind: note
    params:
      lines:
      - 'f(3) = 7: 3 went in, 7 came out'
      - 'f^{−1}(7) = 3: 7 came out, 3 went in'
      - One fact, read in two directions
    caption: The two statements carry the same information, with input and output trading roles.
- label: Why the −1 cannot be a power
  text: Test it with numbers. Let g add 5, so g(4) = 9, and undoing gives g^{−1}(9) = 4. If the −1 were a power, g^{−1}(9) would be 1 divided by g(9). But g(9) = 14, so that reading gives [[1|14]]. The number [[1|14]] does not take you back to 4, so it undoes nothing. A power of −1 belongs on a number, as in 5^{−1} = [[1|5]]. On the name of a function, −1 means inverse.
```

## Ways to say and write it

```quarry-forms
words: 'Say: f inverse of 7 equals 3. Say f inverse, never f to the minus one.'
sentence: The inverse function of f takes 7, an output of f, back to 3, the input it came from.
math:
- f(a) = b says the same thing as f^{−1}(b) = a
- f(3) = 7, so f^{−1}(7) = 3
- f^{−1}(x) does not mean [[1|f(x)]]
- '[f(x)]^{−1} = [[1|f(x)]], a reciprocal, because the −1 sits outside the brackets'
analogy: 'A coat check run backward: hand in ticket 7 and get back coat 3, the coat that ticket was given for.'
visual:
  kind: machine
  params:
    input: "7, an output of f"
    rule: 'f^{−1}: which input did f turn into 7?'
    output: "3"
  caption: The inverse machine takes in an output of f and gives back the input that made it.
```

## Strategy

```quarry-strategy
title: Evaluating f^{−1}(b) at one number
steps:
- Look at where the −1 sits. On the name, as in f^{−1}(b), it means the inverse function. Outside brackets, as in [f(b)]^{−1}, it means 1 over f(b).
- 'Say the question in plain words: b came out of f. Which input went in?'
- Rewrite it as f(?) = b.
- 'Find the input from whatever describes f: one given fact, a table, or a formula.'
- Write f^{−1}(b) = that input.
- 'Go forward to check: put the input into f and see that b comes out.'
flow:
- ask: Is the −1 outside brackets, as in [f(b)]^{−1}, or is the expression written [[1|f(b)]]?
  "yes": That is a reciprocal. Find f(b), then write 1 over it. Stop here.
  "no": It is the inverse function f^{−1}(b). Go on.
- ask: Are you given one fact such as f(a) = b?
  "yes": 'Read it backward: f^{−1}(b) = a.'
  "no": Go on.
- ask: Is f given as a table?
  "yes": Find b in the output row. The input above it is f^{−1}(b).
  "no": Go on.
- ask: Is f given as a formula?
  "yes": Set the formula equal to b and solve for x. That x is f^{−1}(b).
  "no": You need more information about f before you can answer.
```

## Common mistakes

```quarry-counter
- wrong: f^{−1}(7) = [[1|f(7)]]. In the example table f(7) = 10, so f^{−1}(7) = [[1|10]].
  why: The −1 on the name of a function is not a power. [[1|10]] is not even an input in the table, so it cannot be the input that produced 7.
  right: Find 7 among the outputs. It sits under the input 3, so f^{−1}(7) = 3.
- wrong: To find f^{−1}(7), find 7 in the input row and read the number below it, which gives 10.
  why: That is f(7), the forward direction. In f^{−1}(7) the 7 is an output of f.
  right: 'Find 7 in the output row and read the input above it: f^{−1}(7) = 3.'
- wrong: f(3) = 7, so f^{−1}(3) = 7.
  why: The inverse must be fed the output, 7, not the input, 3. The fact f(3) = 7 says nothing about what f^{−1} does to 3.
  right: f(3) = 7 gives f^{−1}(7) = 3. The two numbers trade places.
- wrong: The inverse is the opposite, so if g(x) = x + 5 then g^{−1}(9) = −g(9) = −14.
  why: Inverse means undo, not change the sign. g(4) = 9, so the inverse has to send 9 back to 4, and −14 does not do that.
  right: 'g adds 5, so g^{−1} subtracts 5: g^{−1}(9) = 9 − 5 = 4.'
- wrong: A −1 written up high is never a power, so 5^{−1} must be some kind of inverse of 5.
  why: The rule in this lesson is about the name of a function. On a number or a variable, −1 is an ordinary power.
  right: "5^{−1} = [[1|5]] and x^{−1} = [[1|x]]. Only on a function name, as in f^{−1}(x), does −1 mean inverse."
```

## Tips

- Say f inverse out loud. Saying f to the minus one invites the 1 over mistake.
- Translate before you compute: f^{−1}(b) = ? becomes f(?) = b.
- Memory cue: f asks what comes out. f inverse asks what went in.
- Check every answer by going forward. Put your answer into f. If the number you started with comes out, you are right.
- Look at where the −1 sits. Right after the name and before the parentheses, f^{−1}(x), it means inverse. Outside brackets, [f(x)]^{−1}, or on a number, it is a power.
- In a table, the number inside f^{−1}( ) is found in the output row, never the input row.
- Every function in this lesson has each output coming from only one input, so there is one way back. What happens when two inputs share an output is handled later in this unit.

## Reminders

```quarry-remind
- skill: Function notation
  text: f(3) = 7 means the input is 3 and the output is 7. The number inside the parentheses goes in. The number after the equals sign comes out.
- skill: Reading a table of values
  text: Inputs are in the top row and each output sits directly below its input. If 3 is on top and 7 is under it, then f(3) = 7.
- skill: A power of −1 on a number
  text: 'On a number, the power −1 means 1 divided by that number, called its reciprocal: 5^{−1} = [[1|5]] and 2^{−1} = [[1|2]].'
- skill: Solving a linear equation
  text: 'Undo the steps in reverse order, doing the same thing to both sides: 2x + 3 = 11 becomes 2x = 8 after subtracting 3, then x = 4 after dividing by 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one fact, read backward'
  q: 'A one-to-one function h has h(2) = 9. Find h^{−1}(9). In plain words: 9 came out of h, which input went in?'
  steps:
  - do: 'Read the fact h(2) = 9 as: input 2, output 9.'
    because: In function notation the number inside the parentheses is the input and the number after the equals sign is the output.
  - do: 'Turn the fact around: the output 9 goes back to the input 2. So h^{−1}(9) = 2.'
    because: The rule says f(a) = b gives f^{−1}(b) = a. Here a = 2 and b = 9.
  a: h^{−1}(9) = 2
  check: 'Go forward: the given fact says h(2) = 9, so 2 is the input that produces 9. The answer is not [[1|9]], and it is not h(9), which the problem never gives.'
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/ladder/rung-1-one-fact-read-backward
- title: 'Rung 2: a table where the same number sits in both rows'
  q: 'The table shows a function p. Find p^{−1}(3) and p^{−1}(0). In plain words: 3 came out of p, which input went in? Then the same question for 0.'
  steps:
  - do: For p^{−1}(3), look for 3 in the bottom row, the p(t) row. It is in the first column.
    because: 'The number inside p^{−1}( ) is an output of p, and outputs live in the bottom row. Gotcha: 3 also sits in the top row, but that 3 is an input.'
  - do: 'Read the input above it: 0. So p^{−1}(3) = 0.'
    because: p(0) = 3, and the inverse reads that fact backward.
  - do: For p^{−1}(0), look for 0 in the bottom row. It is in the second column, under the input 1.
    because: Again the number inside p^{−1}( ) is an output, so search the output row.
  - do: Write p^{−1}(0) = 1.
    because: p(1) = 0, read backward.
  a: |-
    p^{−1}(3) = 0
    p^{−1}(0) = 1
  check: 'Go forward: the column under the input 0 shows 3, so p(0) = 3. The column under the input 1 shows 0, so p(1) = 0. Compare with the tempting wrong reading: p(3) = 1, which is not p^{−1}(3) = 0.'
  visual:
    kind: fntable
    params:
      in: t
      out: p(t)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 3
      - 0
      - 4
      - 1
      - 2
      solve: 3
    caption: The highlighted 3 is the one in the output row, and its arrow points up to the input 0.
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/ladder/rung-2-a-table-where-the-same-number-sits-in-both-rows
- title: 'Rung 3: a formula with one step'
  q: 'Let g(x) = x + 5. Find g^{−1}(12). In plain words: 12 came out of g, which input went in?'
  steps:
  - do: Rewrite the question as g(x) = 12, which is x + 5 = 12.
    because: g^{−1}(12) is the input that g turns into 12. This equation finds that one input.
  - do: 'Subtract 5 from both sides: x = 12 − 5 = 7.'
    because: g added 5, and subtracting 5 undoes adding 5.
  - do: Write g^{−1}(12) = 7.
    because: "7 is the input whose output is 12."
  a: g^{−1}(12) = 7
  check: 'Go forward: g(7) = 7 + 5 = 12. The output is 12, as required.'
  visual:
    kind: machine
    params:
      input: "12"
      rule: 'g^{−1}: undo add 5, so subtract 5'
      output: "7"
    caption: The inverse of adding 5 is subtracting 5, so 12 goes back to 7.
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/ladder/rung-3-a-formula-with-one-step
- title: 'Rung 4: a formula with two steps'
  q: 'Let f(x) = 2x + 3. Find f^{−1}(11). In plain words: 11 came out of f, which input went in?'
  steps:
  - do: Rewrite the question as f(x) = 11, which is 2x + 3 = 11.
    because: f^{−1}(11) is the input that f turns into 11. Solving this equation finds it.
  - do: 'Subtract 3 from both sides: 2x = 8.'
    because: f multiplied by 2 first and added 3 last. Undo the last step first.
  - do: 'Divide both sides by 2: x = 4.'
    because: Dividing by 2 undoes multiplying by 2.
  - do: Write f^{−1}(11) = 4.
    because: "4 is the input whose output is 11."
  a: f^{−1}(11) = 4
  check: 'Go forward: f(4) = 2 · 4 + 3 = 8 + 3 = 11. The output is 11, as required.'
  visual:
    kind: balance
    params:
      left: "2x + 3"
      right: "11"
    caption: Finding f^{−1}(11) is the same job as solving 2x + 3 = 11 for x.
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/ladder/rung-4-a-formula-with-two-steps
- title: 'Rung 5: what an inverse means in a story'
  q: A ride costs C(m) = 3m + 4 dollars for a trip of m miles. Say in words what C^{−1}(19) means, then find it.
  steps:
  - do: 'Say what C does: miles go in, dollars come out.'
    because: The input m is miles and the output C(m) is the cost.
  - do: 'Say what C^{−1} does: dollars go in, miles come out. So C^{−1}(19) is the number of miles that costs 19 dollars.'
    because: The inverse function takes each output of C, a cost, back to the input it came from, a distance.
  - do: Rewrite as C(m) = 19, which is 3m + 4 = 19.
    because: This equation finds the one distance whose cost is 19 dollars.
  - do: 'Subtract 4 from both sides: 3m = 15.'
    because: C added 4 last, so undo that first.
  - do: 'Divide both sides by 3: m = 5.'
    because: Dividing by 3 undoes multiplying by 3.
  a: |-
    C^{−1}(19) = 5
    Meaning: a ride that costs 19 dollars is 5 miles long.
  check: 'Go forward: C(5) = 3 · 5 + 4 = 15 + 4 = 19 dollars. A 5 mile ride costs 19 dollars, so 19 dollars goes back to 5 miles.'
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/ladder/rung-5-what-an-inverse-means-in-a-story
- title: 'Rung 6: the inverse and the reciprocal side by side'
  q: Let k(x) = 3x − 2. Find k^{−1}(10) and [[1|k(10)]], and show they are different numbers.
  steps:
  - do: For k^{−1}(10), rewrite the question as k(x) = 10, which is 3x − 2 = 10.
    because: 'k^{−1}(10) asks: 10 came out of k, which input went in?'
  - do: 'Add 2 to both sides: 3x = 12.'
    because: k subtracted 2 last, and adding 2 undoes that.
  - do: 'Divide both sides by 3: x = 4. So k^{−1}(10) = 4.'
    because: Dividing by 3 undoes multiplying by 3.
  - do: For [[1|k(10)]], first find k(10) = 3 · 10 − 2 = 28.
    because: Here 10 is an input of k, so it goes into the formula.
  - do: 'Write 1 over that output: [[1|k(10)]] = [[1|28]].'
    because: A reciprocal is 1 divided by the number.
  - do: 'Compare: 4 is not [[1|28]].'
    because: One answers which input gives 10. The other divides 1 by the output at 10. They are different questions.
  a: |-
    k^{−1}(10) = 4
    [[1|k(10)]] = [[1|28]]
    The two are different, so k^{−1}(x) is not [[1|k(x)]].
  check: 'For the inverse, go forward: k(4) = 3 · 4 − 2 = 12 − 2 = 10. For the reciprocal: 28 × [[1|28]] = 1, which is what a reciprocal must do.'
  id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/ladder/rung-6-the-inverse-and-the-reciprocal-side-by-side
```

## Flash cards

```quarry-flash
- id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/flash/at-a-coat-check-the-function
  q: 'At a coat check, the function is: coat in, ticket number out. What does the **inverse function** do?'
  a: 'It runs the coat check backward: ticket number in, coat out. It takes each output back to the input it came from.'
- id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/flash/you-know-f-5-12-what
  q: A function f has an inverse, and f(5) = 12. What is f^{−1}(12), and why?
  a: f^{−1}(12) = 5. Since f sends 5 to 12 and sends no other input to 12, the way back sends 12 to 5.
- id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/flash/does-f-1-x-mean-1-f-x
  q: Does f^{−1}(x) mean [[1|f(x)]]?
  a: 'No. The −1 is part of the name. It is a tag that says: this is f, run backward. It is not a power. When 1 over f(x) is meant, it is written [[1|f(x)]] or [f(x)]^{−1}.'
- id: college-algebra/inverse-functions/undoing-a-function-and-what-f-1-means/flash/with-f-x-2x-3
  q: With f(x) = 2x + 3, find f^{−1}(9). Say first what the question asks.
  a: |-
    It asks: 9 came out of f. Which input went in?
    Set 2x + 3 = 9, so 2x = 6 and x = 3.
    f^{−1}(9) = 3.
    Check by going forward: f(3) = 2 · 3 + 3 = 9.
```
