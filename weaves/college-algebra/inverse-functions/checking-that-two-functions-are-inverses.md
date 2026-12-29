---
id: cd90d35d-3a7c-5f41-818d-4e1d13e87f57
slug: checking-that-two-functions-are-inverses
title: Checking that two functions are inverses
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Checking that two functions are inverses

## In plain words

Think of a round trip. One bus takes you from home to work. A second bus claims to run the same route backwards. To test the claim, ride the first bus and then the second, and see whether you step off where you started. Then test it from the other end: start at work, ride the second bus and then the first. If both round trips end where they began, from every stop, the two routes undo each other. Two functions are tested the same way. Put a number into one, feed the result into the other, and see whether your starting number comes back. Do it in both orders. If you always get your starting number back, each one is the inverse function of the other.

## Picture

```quarry-visual
kind: compose
params:
  x: x
  inner: g
  mid: g(x)
  outer: f
  out: x
caption: If f and g are inverses, whatever goes into the first machine comes out of the second unchanged, and the same must hold with the machines in the other order.
```

![Two machines in a row: x goes into g, g(x) comes out and goes into f, and x comes out.](./assets/diagrams/checking-that-two-functions-are-inverses-picture-1.svg)

## Why it works

An inverse function sends each output back to its input. So if f(a) = b, the inverse must give g(b) = a. Chain those two facts: g(f(a)) = g(b) = a. That is the statement g(f(x)) = x, and it says g undoes f. But being inverses is a two-way promise: f must also undo g, which is f(g(x)) = x. One order can pass while the other fails. Squaring sends both 3 and −3 to 9. A square root machine sends 9 back to 3 only, so the trip that starts at −3 never gets home. Checking one order would miss that.

## The rule

Two functions f and g are inverses of each other exactly when both of these are true: f(g(x)) = x for every input x that g accepts, and g(f(x)) = x for every input x that f accepts. When both hold, g is f^{−1} and f is g^{−1}. If either one fails, even for a single input, they are not inverses.

## How to do it

1. Write down both rules, f(x) and g(x), side by side.
2. First order, f(g(x)): copy the rule for f, but wherever it has x, write an empty pair of parentheses. Then put the whole formula for g(x) inside the parentheses.
3. Simplify. The result must be exactly x. Not x + 2, not 3x, not −x.
4. Second order, g(f(x)): copy the rule for g with empty parentheses in place of x, and put the whole formula for f(x) inside.
5. Simplify. Again the result must be exactly x.
6. Decide. If both orders gave x, for every input the inner function accepts, f and g are inverses. If either one gave anything else, they are not, and you can stop at the first failure.
7. Spot check with one number: pick a number f accepts, run it through f and then g, and confirm it comes back. Then pick a number g accepts and run it through g and then f.

## Table

```quarry-table
head:
- Check
- What you do
- What it shows
rows:
- - f(g(x)) = x
  - g first, then f
  - f undoes g
- - g(f(x)) = x
  - f first, then g
  - g undoes f
- - Both give x
  - Both round trips come home
  - f and g are inverses
```

## Worked example

```quarry-example
title: A linear pair, checked in both orders
q: 'Are f(x) = 3x − 5 and g(x) = [[x + 5|3]] inverses of each other? In plain words: if you run any number through one of them and then through the other, in either order, do you always get that number back?'
steps:
- do: 'Write the plan: compute f(g(x)) and g(f(x)), and see whether each one simplifies to x.'
  because: Being inverses is a two-way promise, so there are two things to test.
- do: 'Start f(g(x)). The rule for f is f( ) = 3( ) − 5. Put g(x) in the parentheses: f(g(x)) = 3 · [[x + 5|3]] − 5.'
  because: f(g(x)) means g goes first and its whole output becomes the input of f.
- do: Simplify 3 · [[x + 5|3]] to x + 5.
  because: Multiplying by 3 cancels dividing by 3, the same way 3 · [[12|3]] = 12.
- do: Now f(g(x)) = x + 5 − 5 = x.
  because: Adding 5 and then subtracting 5 leaves nothing extra. The first order passes.
- do: 'Start g(f(x)). The rule for g is g( ) = [[( ) + 5|3]]. Put f(x) in the parentheses: g(f(x)) = [[(3x − 5) + 5|3]].'
  because: g(f(x)) means f goes first and its whole output becomes the input of g.
- do: 'Simplify the top: 3x − 5 + 5 = 3x. So g(f(x)) = [[3x|3]].'
  because: −5 and +5 add to 0.
- do: '[[3x|3]] = x.'
  because: Dividing by 3 cancels multiplying by 3. The second order passes.
- do: Both orders gave exactly x, so f and g are inverses.
  because: 'That is the rule: f(g(x)) = x and g(f(x)) = x together.'
a: |-
  f(g(x)) = x
  g(f(x)) = x
  Yes, f and g are inverses of each other, so g = f^{−1}.
check: 'A second way, with a real number in place of x. Start with 4. f first: f(4) = 3 · 4 − 5 = 7, then g(7) = [[7 + 5|3]] = [[12|3]] = 4. Back to 4. Now g first: g(4) = [[4 + 5|3]] = [[9|3]] = 3, then f(3) = 3 · 3 − 5 = 4. Back to 4 again. Both round trips agree with the algebra.'
visual:
  kind: compose
  params:
    x: "4"
    inner: 'f: times 3, then minus 5'
    mid: "7"
    outer: 'g: plus 5, then divide by 3'
    out: "4"
  caption: The 4 that goes into f comes back out of g, which is what g(f(x)) = x looks like for one number.
id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/example
```

## The trap

Stopping after one order. Getting f(g(x)) = x feels like the finish, but it is half of the test. With f(x) = x² and g(x) = √{x}, the first order gives (√{x})² = x and passes, while the second order gives g(f(−3)) = √{9} = 3, which is not −3. Always write both lines, f(g(x)) and g(f(x)), before you answer yes.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Line up two machines. Drop 4 into f, which multiplies by 3 and subtracts 5: out comes 7. Drop that 7 into g, which adds 5 and divides by 3: out comes 4. The number you put in is the number you get out. Now swap the machines and do it again. If the number always survives, the machines are inverses.'
  visual:
    kind: compose
    params:
      x: "4"
      inner: 'f: times 3, then minus 5'
      mid: "7"
      outer: 'g: plus 5, then divide by 3'
      out: "4"
    caption: 'Follow the 4: it changes to 7 in the middle and returns to 4 at the end.'
- label: As a story
  text: 'A secret code moves every letter 3 places forward in the alphabet. A decoder moves every letter 3 places back. To trust the pair, you test two things. Encode a message and then decode it: you should read the original message. Decode a message and then encode it: you should again read the original. If either test garbles the text, the two are not a matched pair.'
- label: With small numbers
  text: 'Let f add 4 and let g subtract 4. Start with 10. Through f you get 14, then through g you get 10. Now the other order: through g you get 6, then through f you get 10. Any starting number behaves the same way, because (x − 4) + 4 = x and (x + 4) − 4 = x. Both orders return x, so f and g are inverses.'
- label: Why one order is not enough
  text: 'Let f square its input and let g take the square root. Start with 9, g first: √{9} = 3, then 3² = 9. Home again. Now start with −3, f first: (−3)² = 9, then √{9} = 3. You left from −3 and arrived at 3. The trouble is that f sends two different inputs, 3 and −3, to the same output 9, and g can send 9 back to only one of them. The first order never notices. The second order does.'
  visual:
    kind: mapping
    params:
      pairs:
      - - "3"
        - "9"
      - - −3
        - "9"
      ok: true
    caption: Two arrows land on 9, so no function can send 9 back to both 3 and −3.
- label: Rule of thumb
  text: Out and back, both ways. If either trip leaves you anywhere except x, the answer is no.
```

## Ways to say and write it

```quarry-forms
words: f of g of x equals x, and g of f of x equals x.
sentence: Doing g and then f returns every input unchanged, and doing f and then g returns every input unchanged.
math:
- f(g(x)) = x
- g(f(x)) = x
- (f ∘ g)(x) = x and (g ∘ f)(x) = x, where the small circle is another way to write f(g(x)) and g(f(x))
- g = f^{−1} and f = g^{−1}
analogy: 'A round trip: out on one bus, back on the other, and you step off where you got on, whichever end you start from.'
visual:
  kind: note
  params:
    lines:
    - f(g(x)) = x
    - g(f(x)) = x
    - Both must be true.
    - Then g = f^{−1}.
  caption: 'The whole test fits on one card: two lines, and both have to come out as x.'
```

## Strategy

```quarry-strategy
title: Testing whether f and g are inverses
steps:
- 'Quick screen: pick one number a that f accepts, find f(a), then put that result into g. If you do not get a back, stop: they are not inverses.'
- 'Write f(g(x)): the rule for f with the whole of g(x), in parentheses, in place of x. Simplify.'
- 'If the result is not exactly x, stop: they are not inverses.'
- 'Write g(f(x)): the rule for g with the whole of f(x), in parentheses, in place of x. Simplify.'
- If this result is also exactly x for every input f accepts, f and g are inverses. If not, they are not, even though the first order passed.
- Check your algebra with a number in both orders.
flow:
- ask: Pick a number a that f accepts. Does g(f(a)) come back to a?
  "yes": A good sign, but not proof. Go on and test with x.
  "no": Stop. They are not inverses. One failed number is enough.
- ask: Does f(g(x)) simplify to exactly x?
  "yes": Go on to the other order.
  "no": Stop. They are not inverses.
- ask: Does g(f(x)) simplify to exactly x?
  "yes": 'Both orders passed for every input each inner function accepts: f and g are inverses.'
  "no": They are not inverses, even though the first order passed.
```

## Common mistakes

```quarry-counter
- wrong: 'Checking only f(g(x)) and saying yes. For f(x) = x² and g(x) = √{x}: f(g(x)) = (√{x})² = x, so they are inverses.'
  why: 'The other order fails. Take x = −3: f(−3) = 9 and g(9) = √{9} = 3. You started at −3 and came back to 3. One order passing does not force the other to pass.'
  right: Compute both f(g(x)) and g(f(x)). Here the second is not always x, so this f and g are not inverses.
- wrong: 'Trying one number and calling it proven. For f(x) = 2x − 1 and g(x) = 3x − 2, take x = 1: g(1) = 1 and f(1) = 1, so f(g(1)) = 1 and g(f(1)) = 1. They must be inverses.'
  why: 'The number 1 happens to work. Take x = 2: g(2) = 4 and f(4) = 7, not 2. With the letter x, f(g(x)) = 2(3x − 2) − 1 = 6x − 5, which is not x.'
  right: A number that fails proves they are not inverses. A number that works proves nothing by itself. When f and g accept endlessly many inputs, the algebra with x is what covers all of them at once.
- wrong: 'Multiplying the two formulas in place of composing them. For f(x) = 3x and g(x) = [[x|3]]: f(x) · g(x) = 3x · [[x|3]] = x², which is not x, so they are not inverses.'
  why: The test is not about multiplying f by g. It is about feeding the output of one into the other.
  right: 'Put g(x) inside f: f(g(x)) = 3 · [[x|3]] = x. Then put f(x) inside g: g(f(x)) = [[3x|3]] = x. They are inverses.'
- wrong: Dropping the parentheses. For f(x) = 2x + 6 and g(x) = [[x|2]] − 3, writing f(g(x)) = 2 · [[x|2]] − 3 + 6 = x + 3 and deciding they are not inverses.
  why: The 2 in f multiplies its whole input. Without parentheses it only reached the [[x|2]] and missed the −3.
  right: f(g(x)) = 2([[x|2]] − 3) + 6 = x − 6 + 6 = x. The other order is g(f(x)) = [[2x + 6|2]] − 3 = (x + 3) − 3 = x. They are inverses.
```

## Tips

- Memory device: out and back, both ways. Out through one function, back through the other, and you must land on x. Then again with the order reversed.
- The answer to each check must be exactly x. If you get x plus or minus a leftover number, such as x − 6, the two functions are not inverses.
- Always wrap the inserted formula in parentheses before you simplify. Most wrong answers here come from a lost pair of parentheses, not from the idea.
- A number can show that two functions are not inverses. One number that works cannot show that they are. Use numbers to catch mistakes, and the letter x to prove.
- You may stop at the first order that fails. One failure settles the question.
- The order of the names does not matter for the verdict: if g is the inverse function of f, then f is the inverse function of g.

## Reminders

```quarry-remind
- skill: Composing two functions
  text: 'f(g(x)) means do g first, then feed its output into f. Work from the inside out: if g(2) = 7 and f(7) = 1, then f(g(2)) = 1.'
- skill: Substituting a whole expression
  text: 'Replace x by the whole expression, in parentheses: with f(x) = 2x + 6, f(x − 3) = 2(x − 3) + 6, not 2x − 3 + 6.'
- skill: Distributing
  text: 'The number in front multiplies every term inside: 2(x − 3) = 2x − 6.'
- skill: Multiplying cancels dividing
  text: "3 · [[x + 5|3]] = x + 5, the same way 3 · [[12|3]] = 12."
- skill: A fraction times its flip
  text: '[[2|3]] · [[3|2]] = [[6|6]] = 1. Multiply top by top and bottom by bottom.'
- skill: Square roots
  text: √{9} = 3 because 3 × 3 = 9. The √ sign always gives the answer that is not negative, so √{9} is 3 and never −3.
- skill: Squaring a negative
  text: (−3)² = (−3) × (−3) = 9. A negative times a negative is positive.
- skill: What f^{−1} means
  text: The −1 in f^{−1} is part of a name, not a power. f^{−1}(x) is the inverse function, not [[1|f(x)]].
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: adding and subtracting'
  q: 'Are f(x) = x + 4 and g(x) = x − 4 inverses? In plain words: does running a number through one and then the other, in either order, always return that number?'
  steps:
  - do: f(g(x)) = (x − 4) + 4.
    because: f adds 4 to its input, and the input is all of g(x), which is x − 4.
  - do: (x − 4) + 4 = x.
    because: −4 and +4 add to 0. The first order passes.
  - do: g(f(x)) = (x + 4) − 4.
    because: g subtracts 4 from its input, and the input is all of f(x), which is x + 4.
  - do: (x + 4) − 4 = x.
    because: "+4 and −4 add to 0. The second order passes."
  a: |-
    f(g(x)) = x
    g(f(x)) = x
    Yes, they are inverses.
  check: 'With the number 10: g(10) = 6 and f(6) = 10. The other order: f(10) = 14 and g(14) = 10. Both trips return 10.'
  id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/ladder/rung-1-adding-and-subtracting
- title: 'Rung 2: multiplying and dividing'
  q: Are f(x) = 5x and g(x) = [[x|5]] inverses? The question asks whether both round trips return x.
  steps:
  - do: f(g(x)) = 5 · [[x|5]].
    because: f multiplies its input by 5, and the input is g(x) = [[x|5]].
  - do: "5 · [[x|5]] = x."
    because: Multiplying by 5 cancels dividing by 5. The first order passes.
  - do: g(f(x)) = [[5x|5]].
    because: g divides its input by 5, and the input is f(x) = 5x.
  - do: '[[5x|5]] = x.'
    because: Dividing by 5 cancels multiplying by 5. The second order passes.
  a: |-
    f(g(x)) = x
    g(f(x)) = x
    Yes, they are inverses.
  check: 'With the number 10: f(10) = 50 and g(50) = 10. The other order: g(10) = 2 and f(2) = 10. Both trips return 10.'
  id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/ladder/rung-2-multiplying-and-dividing
- title: 'Rung 3: a pair that looks right and is not'
  q: Are f(x) = 2x + 6 and g(x) = [[x|2]] − 6 inverses? The question asks whether both round trips return x. One failure is enough to say no.
  steps:
  - do: f(g(x)) = 2([[x|2]] − 6) + 6.
    because: f doubles its whole input and adds 6. The input is all of g(x), so it goes in parentheses.
  - do: 'Distribute the 2: 2 · [[x|2]] = x and 2 · (−6) = −12. So f(g(x)) = x − 12 + 6.'
    because: The 2 multiplies both terms inside the parentheses.
  - do: x − 12 + 6 = x − 6.
    because: −12 + 6 = −6.
  - do: x − 6 is not x, so stop here. They are not inverses.
    because: The result must be exactly x. A leftover −6 means the round trip lands 6 short every time.
  a: |-
    f(g(x)) = x − 6, which is not x.
    No, they are not inverses.
  check: 'With the number 10: g(10) = [[10|2]] − 6 = −1, then f(−1) = 2 · (−1) + 6 = 4. You started at 10 and returned to 4, which is 10 − 6, as the algebra said. Changing the 6 in g to a 3 repairs the pair: with g(x) = [[x|2]] − 3, f(g(x)) = 2([[x|2]] − 3) + 6 = x − 6 + 6 = x, and g(f(x)) = [[2x + 6|2]] − 3 = (x + 3) − 3 = x.'
  id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/ladder/rung-3-a-pair-that-looks-right-and-is-not
- title: 'Rung 4: fractions in the rules'
  q: Are f(x) = [[2|3]]x − 4 and g(x) = [[3|2]](x + 4) inverses? The question asks whether both round trips return x.
  steps:
  - do: f(g(x)) = [[2|3]] · [[3|2]](x + 4) − 4.
    because: f multiplies its input by [[2|3]] and subtracts 4. The input is all of g(x).
  - do: '[[2|3]] · [[3|2]] = [[6|6]] = 1, so f(g(x)) = 1 · (x + 4) − 4 = x + 4 − 4.'
    because: A fraction times its flip is 1, and multiplying by 1 changes nothing.
  - do: x + 4 − 4 = x.
    because: "+4 and −4 add to 0. The first order passes."
  - do: g(f(x)) = [[3|2]](([[2|3]]x − 4) + 4).
    because: g adds 4 to its input and then multiplies by [[3|2]]. The input is all of f(x).
  - do: Inside the outer parentheses, −4 + 4 = 0, which leaves [[3|2]] · [[2|3]]x.
    because: Simplify inside parentheses first.
  - do: '[[3|2]] · [[2|3]]x = 1 · x = x.'
    because: Again a fraction times its flip is 1. The second order passes.
  a: |-
    f(g(x)) = x
    g(f(x)) = x
    Yes, they are inverses.
  check: 'With the number 6: f(6) = [[2|3]] · 6 − 4 = 4 − 4 = 0, then g(0) = [[3|2]] · (0 + 4) = 6. The other order: g(6) = [[3|2]] · 10 = 15, then f(15) = [[2|3]] · 15 − 4 = 10 − 4 = 6. Both trips return 6.'
  id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/ladder/rung-4-fractions-in-the-rules
- title: 'Rung 5: one order passes, the other fails'
  q: Are f(x) = x² and g(x) = √{x} inverses, when f accepts every number? The question asks whether both round trips return x for every input each function accepts.
  steps:
  - do: f(g(x)) = (√{x})².
    because: f squares its input, and the input is g(x) = √{x}.
  - do: (√{x})² = x for every x that g accepts, which is 0 and the positive numbers.
    because: √{x} is the number whose square is x, so squaring it gives x back. The first order passes.
  - do: g(f(x)) = √{x²}.
    because: g takes the square root of its input, and the input is f(x) = x².
  - do: 'Test a positive input, x = 5: √{5²} = √{25} = 5.'
    because: A quick number shows what √{x²} does. Here it returned the 5.
  - do: 'Test a negative input, x = −3: √{(−3)²} = √{9} = 3.'
    because: f accepts negative numbers, so they must be tested too. (−3)² = 9, and √{9} is 3, never −3.
  - do: "3 is not −3, so g(f(x)) is not x for every input. The second order fails."
    because: One input that does not come back is enough to fail the check.
  a: |-
    f(g(x)) = x, so the first order passes.
    g(f(−3)) = 3, not −3, so the second order fails.
    No, they are not inverses as given.
  check: 'A second way to see the failure: f(3) = 9 and f(−3) = 9, so two different inputs share the output 9. g(9) is one number, 3. No function g could return both 3 and −3 from the single input 9, so no g can undo this f on every number.'
  visual:
    kind: compose
    params:
      x: −3
      inner: 'f: square it'
      mid: "9"
      outer: 'g: take the square root'
      out: "3"
    caption: The trip starts at −3 and ends at 3, so this order does not return the input.
  id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/ladder/rung-5-one-order-passes-the-other-fails
```

## Flash cards

```quarry-flash
- id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/flash/what-two-things-must-both-be
  q: What two things must both be true for f and g to be inverses of each other?
  a: |-
    f(g(x)) = x for every input that g accepts.
    g(f(x)) = x for every input that f accepts.
    Like two bus routes: both round trips must end where they began.
- id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/flash/you-worked-out-f-g-x-and-it
  q: You worked out f(g(x)) and it came to x. Can you say yes, they are inverses?
  a: Not yet. That is half of the test. You rode the round trip from one end. Now work out g(f(x)) as well. One order can pass while the other fails.
- id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/flash/you-simplify-f-g-x-and-get-x
  q: You simplify f(g(x)) and get x + 2. What do you conclude?
  a: f and g are **not** inverses. The result must be exactly x. Not x + 2, not 3x, not −x. You can stop at the first failure.
- id: college-algebra/inverse-functions/checking-that-two-functions-are-inverses/flash/with-f-x-x2-and-g-x
  q: With f(x) = (x − 1)² and g(x) = √{x} + 1, the order f(g(x)) hands back x for every x that g accepts. Why are they still not inverses?
  a: |-
    The other order fails. Start at −2:
    f(−2) = (−3)² = 9
    g(9) = √{9} + 1 = 4, which is not −2.
    Squaring sends both −2 and 4 to 9, and g can send 9 back to only one of them. The trip that starts at −2 never gets home.
```
