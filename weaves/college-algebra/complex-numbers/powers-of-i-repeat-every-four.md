---
id: f9528bc8-52f9-5695-82c2-b895266c44e6
slug: powers-of-i-repeat-every-four
title: Powers of i repeat every four
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Powers of i repeat every four

## In plain words

**The big picture**
Simplify powers of i by removing complete groups of four. Each group equals 1, so only the leftover power matters. Combine this with the multiplication and division you learned before. This finishes the unit and prepares you to work with complex solutions of equations.

Think of the four seasons: spring, summer, fall, winter, then spring again. Suppose someone asks what season it will be 9 seasons from now. You do not count all nine. Two full years change nothing, and one season is left over, so you move ahead one season. Powers of i work the same way. Multiply i by itself again and again and the answers go i, −1, −i, 1, and then start over. Only four answers are possible, ever. So a huge power such as i^{47} is not a long calculation. You take out every full group of four and ask how many copies of i are left over.

## Picture

```quarry-visual
kind: fntable
params:
  in: "n"
  out: iⁿ
  x:
  - 1
  - 2
  - 3
  - 4
  - 5
  - 6
  - 7
  - 8
  "y":
  - i
  - −1
  - −i
  - "1"
  - i
  - −1
  - −i
  - "1"
caption: The output row reads i, −1, −i, 1 under 1 through 4, and then the same four values again under 5 through 8.
```

![A table of the inputs n and the outputs iⁿ: 1 gives i, 2 gives −1, 3 gives −i, 4 gives 1, 5 gives i, 6 gives −1, 7 gives −i and 8 gives 1.](./assets/diagrams/powers-of-i-repeat-every-four-picture-1.svg)

## Why it works

Start from the one fact you know, i² = −1, and multiply by i one more time at each step. i³ = i² · i = (−1) · i = −i. Then i^{4} = i² · i² = (−1)(−1) = 1. Now watch the next one: i^{5} = i^{4} · i = 1 · i = i, which is where the list began. Multiplying by 1 changes nothing, so every full group of four copies of i can be thrown away. If n = 4k + r, then i^{n} = (i^{4})^{k} · i^{r} = 1^{k} · i^{r} = i^{r}. Only the r leftover copies matter.

## The rule

i^{1} = i, i² = −1, i³ = −i, i^{4} = 1, and then the list repeats. For any whole number n >= 0, divide n by 4 and call the remainder r. Then i^{n} = i^{r}: remainder 1 gives i, remainder 2 gives −1, remainder 3 gives −i, and remainder 0 gives 1.

## How to do it

1. For i^{47}, use the four-power rule: 47 = 4 · 11 + 3. Dividing the exponent by 4 leaves remainder 3, so there are 11 complete groups of four and 3 factors left.
2. Use the exponent rules to separate those groups: i^{47} = (i^{4})^{11} · i³. Multiplying powers adds their exponents, and 4 · 11 + 3 = 47.
3. Replace each group with 1: (i^{4})^{11} · i³ = 1^{11} · i³ = i³. The rule i^{4} = 1 means complete groups do not change the product.
4. Use the remainder-3 value: i³ = i² · i = (−1) · i = −i. This follows from i² = −1, so i^{47} = −i.
5. Check using pairs instead of groups of four: i^{47} = (i²)^{23} · i = (−1)^{23} · i = −i. There are 23 pairs and one factor left because 47 = 2 · 23 + 1. An odd number of negative factors gives a negative product, confirming the answer.

## Table

```quarry-table
head:
- Remainder of n ÷ 4
- Value of i^{n}
- Smallest example with n ≥ 1
- A larger example
rows:
- - "1"
  - i
  - i^{1} = i
  - i^{9} = i
- - "2"
  - −1
  - i² = −1
  - i^{10} = −1
- - "3"
  - −i
  - i³ = −i
  - i^{11} = −i
- - "0"
  - "1"
  - i^{4} = 1
  - i^{12} = 1
```

## Worked example

```quarry-example
title: A large power of i
q: Simplify i^{47}.
steps:
- do: 'Say what the question asks: i^{47} means 47 copies of i multiplied together. Find which of the four values i, −1, −i or 1 that product equals.'
  because: Every power of i lands on one of those four values, so the job is to pick the right one, not to multiply 47 times.
- do: 'Divide the exponent by 4: 47 ÷ 4 = 11 remainder 3.'
  because: "4 × 11 = 44 and 47 − 44 = 3. The 47 copies of i make 11 full groups of four with 3 copies left over."
- do: 'Split the power into the full groups and the leftover: i^{47} = (i^{4})^{11} · i³.'
  because: Multiplying powers of the same base adds the exponents, and 4 × 11 + 3 = 47.
- do: 'Replace i^{4} with 1: (i^{4})^{11} · i³ = 1^{11} · i³ = i³.'
  because: i^{4} = 1, and 1 raised to any power is still 1, so the 11 full groups disappear.
- do: 'Read the value for remainder 3: i³ = −i.'
  because: i³ = i² · i = (−1) · i = −i.
a: i^{47} = −i
check: 'A second way, using pairs instead of groups of four: 47 = 2 × 23 + 1, so i^{47} = (i²)^{23} · i = (−1)^{23} · i. An odd number of −1 factors multiplies to −1, so the result is −1 · i = −i. Both ways agree.'
visual:
  kind: note
  params:
    lines:
    - "47 = 4 × 11 + 3"
    - i^{47} = (i^{4})^{11} · i³
    - = 1^{11} · i³
    - = i³
    - = −i
  caption: The 11 full groups of four turn into 1 and vanish, so only the 3 leftover copies of i decide the answer.
id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/example
```

## The trap

Using the wrong number from the division. In 47 ÷ 4 = 11 remainder 3, the 11 only counts full groups of four, and each full group equals 1 and disappears. The answer comes from the remainder, 3, so i^{47} = i³ = −i. A second form of the same mistake: when the remainder is 0, the answer is 1, not 0. No power of i is ever 0.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Plot the four values in the complex plane. 1 sits one unit to the right of the center, i sits one unit up, −1 sits one unit to the left, and −i sits one unit down. Now multiply by i and watch where you go: 1 · i = i (right to top), i · i = −1 (top to left), −1 · i = −i (left to bottom), −i · i = −i² = 1 (bottom to right). Each multiplication by i is one quarter turn counterclockwise. Four quarter turns make a full turn, so you are home again.'
  visual:
    kind: angle
    params:
      deg: 90
      label: × i
      square: true
    caption: One multiplication by i carries the point at 1 a quarter turn up to the point at i, and four of these turns return to the start.
- label: As a story
  text: Picture a lamp knob with four positions that clicks around in a circle. You turn it 47 clicks. Where does it end up? Every 4 clicks bring it back to where it started, so 44 of the clicks cancel out and only 3 clicks count. The powers of i are that knob. The four positions are i, −1, −i and 1, and the exponent is the number of clicks.
- label: With small numbers
  text: 'Write the powers out one at a time and look at the table. Under 1, 2, 3, 4 the outputs are i, −1, −i, 1. Under 5, 6, 7, 8 they are i, −1, −i, 1 again. Look at the column under 7: it holds −i. Now use the rule: 7 ÷ 4 = 1 remainder 3, and the column under 3 also holds −i. The remainder points you to the matching column in the first group of four; a remainder of 0 points to the column under 4.'
  visual:
    kind: fntable
    params:
      in: "n"
      out: iⁿ
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      - 7
      - 8
      "y":
      - i
      - −1
      - −i
      - "1"
      - i
      - −1
      - −i
      - "1"
      eval:
      - 7
    caption: The column under 7 holds −i, the same value as the column under 3, because 7 is one full group of four plus 3.
- label: Why it must be true
  text: 'Four copies of i multiply to 1: i · i · i · i = (i · i)(i · i) = (−1)(−1) = 1. Multiplying anything by 1 leaves it unchanged. So in a long product of copies of i, you can cross out the copies four at a time without changing the value. What is left after all the crossing out is 0, 1, 2 or 3 copies, and that is the remainder of the exponent divided by 4.'
  visual:
    kind: note
    params:
      lines:
      - i · i · i · i = (i · i)(i · i)
      - = (−1)(−1)
      - = 1
      - so i^{n + 4} = i^{n} · 1 = i^{n}
    caption: Four copies of i multiply to 1, so adding 4 to the exponent never changes the value.
- label: As a rule of thumb
  text: 'Look at the exponent before you divide. An even exponent always gives a real number, 1 or −1, because the copies of i pair up into copies of i² = −1. An odd exponent always gives i or −i, because one copy of i is left without a partner. For an even exponent, take half of it: if the half is even the answer is 1, and if the half is odd the answer is −1. For i^{10}, half of 10 is 5, which is odd, so i^{10} = −1.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: the powers of i go i, negative one, negative i, one, and then repeat. Read i^{n} as i to the n.'
sentence: The value of i raised to a whole number power depends only on the remainder when the exponent is divided by 4.
math:
- i^{1} = i, i² = −1, i³ = −i, i^{4} = 1
- i^{n + 4} = i^{n}
- i^{n} = i^{r}, where r is the remainder of n ÷ 4
- i^{4k} = 1, i^{4k + 1} = i, i^{4k + 2} = −1, i^{4k + 3} = −i
analogy: 'Like the four seasons: after any number of full years you are back in the same season, so only the leftover seasons matter.'
visual:
  kind: note
  params:
    lines:
    - i^{1} = i
    - i² = −1
    - i³ = −i
    - i^{4} = 1
    - i^{5} = i, and the list starts over
  caption: Four values in a fixed order, and the fifth power is back at the first one.
```

## Strategy

```quarry-strategy
title: Simplifying a power of i
steps:
- 'Say what the question asks: i^{n} means n copies of i multiplied together, and the answer is one of four values: i, −1, −i or 1.'
- 'If the base is a number times i, split the number off first: (2i)^{5} = 2^{5} · i^{5}. A base with a plus or minus inside, such as 1 + i, is multiplied out instead.'
- Divide the exponent by 4. Keep the remainder and ignore the quotient.
- 'Read the value: remainder 1 gives i, remainder 2 gives −1, remainder 3 gives −i, remainder 0 gives 1.'
- Put the value back into the expression and finish the arithmetic, real parts with real parts and imaginary parts with imaginary parts.
- Check a second way by pairing the copies with i² = −1.
flow:
- ask: Is the base i alone, with nothing else inside the parentheses?
  "yes": Go on to the exponent.
  "no": 'If it is a number times i, split it first: (2i)^{5} = 2^{5} · i^{5}, and (−i)^{n} = (−1)^{n} · i^{n}. Then handle the power of i. A base such as 1 + i is multiplied out instead.'
- ask: Is the exponent 4 or more?
  "yes": Divide it by 4 and keep only the remainder.
  "no": 'The exponent is already the remainder. Read the answer from the list: i^{0} = 1, i^{1} = i, i² = −1, i³ = −i.'
- ask: Is the remainder 0?
  "yes": The answer is 1, never 0.
  "no": Remainder 1 gives i, remainder 2 gives −1, remainder 3 gives −i.
- ask: Is the power of i part of a longer expression?
  "yes": Replace each power of i with its value, then combine real parts and imaginary parts.
  "no": You are done. Check by pairing the copies with i² = −1.
```

## Going further

```quarry-parts
- title: Dividing by a power of i
  plain: 'A power of i on the bottom of a fraction looks harder than it is. First shrink the power with the loop of four, so the bottom is i, −1, −i or 1. Dividing by −1 or by 1 is ordinary. For i and −i, use one fact: i times −i is 1, because i · (−i) = −i² = 1. So 1 divided by i is −i, and 1 divided by −i is i. In words: dividing by i is the same as multiplying by −i, the way dividing by a half is the same as multiplying by 2.'
  facts:
  - '[[1|i]] = −i, because i · (−i) = −i² = 1.'
  - '[[1|−i]] = i, because (−i) · i = −i² = 1.'
  - 'Shrink the power first: i³ = −i, so [[1|i³]] = [[1|−i]] = i.'
  - 'Another way: multiply the top and the bottom by i. [[3|i]] = [[3i|i²]] = [[3i|−1]] = −3i.'
  - 'A power of i times a bracket: shrink the power, then multiply as usual. i^{5}(4 + 3i³) = i(4 − 3i).'
  - 'Trap: [[1|i]] = i. Check: i · i = −1, not 1.'
  visual:
    kind: note
    params:
      lines:
      - '[[1|i]] = −i'
      - '[[1|i²]] = [[1|−1]] = −1'
      - '[[1|i³]] = [[1|−i]] = i'
      - '[[1|i^{4}]] = [[1|1]] = 1'
    caption: One over each power of i, read off the loop i, −1, −i, 1.
  example:
    id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/parts/dividing-by-a-power-of-i/example
    title: Two fractions with powers of i on the bottom
    q: 'Simplify [[3|i]] + [[2|i³]] and write the answer in the form a + bi. In plain words: turn each fraction into a multiple of i, then add.'
    hints:
    - Dividing by i is the same as multiplying by −i.
    - i³ = −i, and dividing by −i is the same as multiplying by i.
    steps:
    - do: 'First fraction: [[3|i]] = 3 · [[1|i]] = 3 · (−i) = −3i.'
      because: '[[1|i]] = −i, since i · (−i) = −i² = 1.'
    - do: 'Shrink the power in the second: i³ = i² · i = −i, so [[2|i³]] = [[2|−i]].'
      because: i² = −1.
    - do: '[[2|−i]] = 2 · [[1|−i]] = 2 · i = 2i.'
      because: '[[1|−i]] = i, since (−i) · i = −i² = 1.'
    - do: 'Add: −3i + 2i = −i.'
      because: 'Both are i terms, so their numbers combine: −3 + 2 = −1.'
    a: −i
    check: 'Multiply each piece back by its bottom: (−3i) · i = −3i² = 3 and (2i) · i³ = 2i^{4} = 2, the two tops. In the form a + bi the answer is 0 − i.'
  counter:
  - wrong: '[[3|i]] = 3i'
    why: 'Check by multiplying back: 3i · i = 3i² = −3, not 3. Dividing by i flips the sign.'
    right: '[[3|i]] = −3i, because (−3i) · i = −3i² = 3.'
  - wrong: i³ = 3i
    why: i³ means i · i · i, not 3 · i. i · i · i = i² · i = −i.
    right: i³ = −i, so [[2|i³]] = [[2|−i]] = 2i.
- title: Powers of a complex number such as 1 + i
  plain: 'To raise 1 + i to a power, square it first: (1 + i)² = 2i, a plain number times i. From there the powers grow in small steps, and (1 + i)^{4} = (2i)² = −4 is a real number. So every four steps the power is multiplied by −4. Like a staircase that turns the same corner every few steps, the pattern repeats, and that lets you predict the next power without multiplying it all out.'
  facts:
  - (1 + i)² = 2i and (1 − i)² = −2i.
  - (1 + i)^{4} = (2i)² = −4 and (1 − i)^{4} = (−2i)² = −4.
  - 'Every four steps multiply by −4: (1 + i)^{k + 4} = −4 · (1 + i)^{k}.'
  - 'Odd powers: (1 + i)³ = (1 + i)² (1 + i) = 2i(1 + i) = −2 + 2i.'
  - To predict a power, find the step that repeats and apply it once more.
  - 'Trap: (1 + i)² = 1² + i² = 0. The middle products, i and i, are lost.'
  visual:
    kind: note
    params:
      lines:
      - (1 + i)^{1} = 1 + i
      - (1 + i)^{3} = −2 + 2i
      - (1 + i)^{5} = −4 − 4i
      - (1 + i)^{7} = 8 − 8i
      - (1 + i)^{9} = 16 + 16i
    caption: Each line is the line above times (1 + i)² = 2i, and each line is −4 times the line two above it.
  example:
    id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/parts/powers-of-a-complex-number-such-as-1-i/example
    title: Odd powers of 1 + i, and the next one
    q: 'Find (1 + i)^{k} for k = 3, 5 and 7, then predict (1 + i)^{9}. In plain words: work out three powers, find the step that repeats, and use it to give the next power.'
    hints:
    - Find (1 + i)² first. Then (1 + i)³ = (1 + i)² · (1 + i).
    - (1 + i)^{4} = ((1 + i)²)². Going from k to k + 4 multiplies by that number.
    steps:
    - do: 'Square: (1 + i)² = 1 + i + i + i² = 1 + 2i − 1 = 2i.'
      because: Four products, then i² = −1.
    - do: 'k = 3: (1 + i)³ = (1 + i)² (1 + i) = 2i(1 + i) = 2i + 2i² = −2 + 2i.'
      because: One more factor of 1 + i, and 2i² = −2.
    - do: 'Fourth power: (1 + i)^{4} = (2i)² = 4i² = −4.'
      because: (1 + i)^{4} = (1 + i)² · (1 + i)².
    - do: 'k = 5: (1 + i)^{5} = (1 + i)^{4} (1 + i) = −4(1 + i) = −4 − 4i.'
      because: Four more steps past k = 1 multiply by −4.
    - do: 'k = 7: (1 + i)^{7} = (1 + i)^{4} (1 + i)³ = −4(−2 + 2i) = 8 − 8i.'
      because: Four steps past k = 3, so multiply that answer by −4.
    - do: 'Predict k = 9: (1 + i)^{9} = −4 · (1 + i)^{5} = −4(−4 − 4i) = 16 + 16i.'
      because: The step that repeats is times −4 every four powers, and 9 is four past 5.
    a: |-
      (1 + i)³ = −2 + 2i
      (1 + i)^{5} = −4 − 4i
      (1 + i)^{7} = 8 − 8i
      (1 + i)^{9} = 16 + 16i
    check: 'A second route to k = 9: (1 + i)^{8} = (−4)² = 16, so (1 + i)^{9} = 16(1 + i) = 16 + 16i, the same answer.'
  counter:
  - wrong: (1 + i)² = 1² + i² = 1 − 1 = 0
    why: Squaring a sum needs all four products. The middle products, i and i, add 2i.
    right: (1 + i)² = 1 + 2i + i² = 2i.
  - wrong: (1 + i)^{5} = 1^{5} + i^{5} = 1 + i
    why: The power of a sum is not the sum of the powers. Build it from (1 + i)^{4} = −4.
    right: (1 + i)^{5} = −4(1 + i) = −4 − 4i.
- title: A power of i times a bracket
  plain: A bracket is a package with several terms inside. A factor outside the package reaches every term. When powers of i appear in both places, use the four-step cycle on each power first. Then multiply the reduced outside factor by every term inside, as you would share each kind of item in a package. This keeps the power rules separate from the multiplication.
  facts:
  - For each power of i, divide its exponent by 4 and keep the remainder.
  - Remainders 0, 1, 2 and 3 give 1, i, −1 and −i.
  - Reduce the outside power and every power inside the bracket separately.
  - Multiply the outside factor by every term inside the bracket. This is the distributive law.
  - Replace any i² from the products with −1, then combine real parts and i parts.
  - A second route distributes first, adds exponents in each product of powers of i, and then uses the cycle.
  visual:
    kind: note
    params:
      lines:
      - i^{11}(6 + 2i^{5})
      - = (−i)(6 + 2i)
      - = −6i − 2i²
      - = 2 − 6i
    caption: Reduce each power, multiply both terms, then use i² = −1.
  example:
    id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/parts/a-power-of-i-times-a-bracket/example
    title: Reduce both powers, then multiply
    q: 'Simplify i^{11}(6 + 2i^{5}) and write the answer in the form a + bi. In plain words: replace both powers of i with their cycle values, then multiply the whole bracket.'
    hints:
    - "11 leaves remainder 3 when divided by 4; 5 leaves remainder 1."
    - After reducing the powers, multiply −i by both terms of 6 + 2i.
    steps:
    - do: 'Reduce the outside power: 11 = 4 · 2 + 3, so i^{11} = i³ = −i.'
      because: Each group of four contributes i^{4} = 1.
    - do: 'Reduce the inside power: 5 = 4 · 1 + 1, so i^{5} = i.'
      because: One copy of i remains after the complete group of four.
    - do: 'Substitute both values: i^{11}(6 + 2i^{5}) = (−i)(6 + 2i).'
      because: The power inside the bracket is reduced separately from the power outside.
    - do: 'Distribute: (−i)(6 + 2i) = −6i − 2i².'
      because: The factor −i multiplies both terms inside the bracket.
    - do: 'Use i² = −1: −6i − 2(−1) = 2 − 6i.'
      because: The last product is a real number. Write the real part first.
    a: "2 − 6i"
    check: 'A second way is to distribute before reducing: i^{11}(6 + 2i^{5}) = 6i^{11} + 2i^{16}. The cycle gives i^{11} = −i and i^{16} = 1, so this is −6i + 2, the same answer.'
  counter:
  - wrong: i^{11} = 11i
    why: An exponent counts factors, not a coefficient. Eleven copies of i leave three after two complete groups of four.
    right: i^{11} = i³ = −i.
  - wrong: (−i)(6 + 2i) = −6i + 2i
    why: The outside factor must multiply the second term too. Its product with 2i is −2i² = 2.
    right: (−i)(6 + 2i) = −6i − 2i² = 2 − 6i.
```

## Common mistakes

```quarry-counter
- wrong: 'i^{12}: 12 ÷ 4 = 3 remainder 0, so i^{12} = 0.'
  why: A remainder of 0 means no copies of i are left over after the full groups. The full groups are still there, and each one equals 1. A product of 1s is 1. No power of i can equal 0.
  right: i^{12} = (i^{4})³ = 1³ = 1.
- wrong: 'i^{22}: 22 ÷ 4 = 5 remainder 2, so i^{22} = i^{5} = i.'
  why: This uses the quotient 5 instead of the remainder 2. The quotient only counts how many full groups of four there are, and every full group equals 1 no matter how many there are.
  right: 'Use the remainder: i^{22} = i² = −1.'
- wrong: i^{6} has an even exponent, so i^{6} = 1.
  why: Even or odd is not enough. An even exponent gives 1 or −1, and you need the remainder after dividing by 4 to tell which. Here i^{6} = (i²)³ = (−1)³ = −1.
  right: "6 ÷ 4 = 1 remainder 2, so i^{6} = i² = −1."
- wrong: (2i)^{4} = 1, because any fourth power in this lesson is 1.
  why: The cycle belongs to i alone. Here the base is 2i, so the 2 is raised to the power as well.
  right: (2i)^{4} = 2^{4} · i^{4} = 16 · 1 = 16.
- wrong: −i² and (−i)² are the same thing.
  why: Without parentheses the exponent touches only the i, and the minus sign waits outside. With parentheses the minus sign is squared too.
  right: |-
    −i² = −(i²) = −(−1) = 1.
    (−i)² = (−i)(−i) = i² = −1.
```

## Tips

- Do not memorize the list as four separate facts. Rebuild it in ten seconds from i² = −1: start at i, and multiply by i each time to get −1, then −i, then 1.
- Memory device: say the letters as I won, I won, for i, 1, i, 1. Then put minus signs on the middle two: i, −1, −i, 1.
- Sanity check before you finish: an even exponent must give 1 or −1, and an odd exponent must give i or −i. If your answer breaks this, redo the division.
- For a long exponent, only the last two digits matter. For i^{1234}, use 34: 34 ÷ 4 = 8 remainder 2, so i^{1234} = −1.
- On a calculator, 47 ÷ 4 shows 11.75. The remainder is not 75 and not 7. Read the decimal ending: .0 means remainder 0, .25 means 1, .5 means 2, and .75 means 3.
- Check any answer a second way by pairing: write the power with i² = −1, as in i^{14} = (i²)^{7} = (−1)^{7} = −1.

## Reminders

```quarry-remind
- skill: Division with a remainder
  text: 'To divide 14 by 4, find the largest multiple of 4 that fits: 4 × 3 = 12. Subtract: 14 − 12 = 2. So 14 ÷ 4 = 3 remainder 2. The remainder is always smaller than 4.'
- skill: The imaginary unit
  text: 'i is the number whose square is −1: i² = −1.'
- skill: Multiplying powers of the same base
  text: 'Add the exponents: i² · i³ = i^{5}, because 2 copies and 3 more copies make 5 copies.'
- skill: A power of a power
  text: 'Multiply the exponents: (i^{4})³ = i^{12}, because 3 groups of 4 copies make 12 copies.'
- skill: Powers of −1
  text: 'An even number of negative signs multiplies to 1 and an odd number to −1: (−1)^{4} = 1 and (−1)³ = −1.'
- skill: Powers of 1 and the zero exponent
  text: "1 to any power is 1, as in 1^{11} = 1. A power with exponent 0 has no copies to multiply, which leaves 1: i^{0} = 1."
- skill: Negative times negative
  text: 'Two minus signs cancel: −2 · (−i) = 2i.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one step past a full group'
  q: Simplify i^{5}.
  steps:
  - do: 'Say what the question asks: i^{5} means 5 copies of i multiplied together. Find which of the four values it equals.'
    because: The answer must be i, −1, −i or 1.
  - do: 'Divide the exponent by 4: 5 ÷ 4 = 1 remainder 1.'
    because: "4 × 1 = 4 and 5 − 4 = 1, so there is one full group of four and 1 copy left over."
  - do: Write i^{5} = i^{4} · i^{1} = 1 · i = i.
    because: The full group i^{4} equals 1, and multiplying by 1 changes nothing.
  a: i^{5} = i
  check: 'Multiply one copy at a time: i, then −1, then −i, then 1, then i. The fifth value is i.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-1-one-step-past-a-full-group
- title: 'Rung 2: remainder 2'
  q: Simplify i^{10}.
  steps:
  - do: 'Say what the question asks: 10 copies of i multiplied together. Find the value.'
    because: The answer must be one of the four values in the cycle.
  - do: 'Divide the exponent by 4: 10 ÷ 4 = 2 remainder 2.'
    because: "4 × 2 = 8 and 10 − 8 = 2."
  - do: Write i^{10} = (i^{4})² · i² = 1 · i² = −1.
    because: The two full groups each equal 1, and the leftover i² is −1 by the definition of the imaginary unit.
  a: i^{10} = −1
  check: 'Pair the copies instead: i^{10} = (i²)^{5} = (−1)^{5}. Five negative signs is an odd number, so the product is −1.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-2-remainder-2
- title: 'Rung 3: remainder 0, the one that fools people'
  q: Simplify i^{24}.
  steps:
  - do: 'Say what the question asks: 24 copies of i multiplied together. Find the value.'
    because: The answer must be one of the four values in the cycle.
  - do: 'Divide the exponent by 4: 24 ÷ 4 = 6 remainder 0.'
    because: "4 × 6 = 24 exactly, so nothing is left over."
  - do: Write i^{24} = (i^{4})^{6} = 1^{6} = 1.
    because: The copies of i split into 6 full groups with none left over, and every full group equals 1. A remainder of 0 means the answer is 1, not 0.
  a: i^{24} = 1
  check: 'Pair the copies: i^{24} = (i²)^{12} = (−1)^{12}. Twelve negative signs is an even number, so the product is 1.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-3-remainder-0-the-one-that-fools-people
- title: 'Rung 4: a three-digit exponent'
  q: Simplify i^{203}.
  steps:
  - do: 'Say what the question asks: 203 copies of i multiplied together. Find the value without multiplying 203 times.'
    because: Only the remainder of 203 ÷ 4 matters.
  - do: Use the last two digits, 03. Split 203 = 200 + 3.
    because: "200 = 4 × 50, so the 200 is made of complete groups of four and leaves nothing over."
  - do: 'Divide 3 by 4: the quotient is 0 and the remainder is 3. So 203 ÷ 4 = 50 remainder 3.'
    because: "3 is already smaller than 4, so all 3 are left over. As a check, 4 × 50 + 3 = 203."
  - do: 'Read the value for remainder 3: i^{203} = i³ = −i.'
    because: i³ = i² · i = (−1) · i = −i.
  a: i^{203} = −i
  check: 'Pair the copies: 203 = 2 × 101 + 1, so i^{203} = (i²)^{101} · i = (−1)^{101} · i. The exponent 101 is odd, so (−1)^{101} = −1 and the result is −i.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-4-a-three-digit-exponent
- title: 'Rung 5: two powers in one expression'
  q: Simplify 3i^{14} − 2i^{7} and write the answer in the form a + bi.
  steps:
  - do: 'Say what the question asks: find the value of each power of i, put those values in, and then do the arithmetic that remains.'
    because: Each power of i is one of four known values, so the expression turns into ordinary arithmetic.
  - do: 'Find i^{14}: 14 ÷ 4 = 3 remainder 2, so i^{14} = i² = −1.'
    because: "4 × 3 = 12 and 14 − 12 = 2."
  - do: 'Find i^{7}: 7 ÷ 4 = 1 remainder 3, so i^{7} = i³ = −i.'
    because: "4 × 1 = 4 and 7 − 4 = 3."
  - do: 'Substitute: 3(−1) − 2(−i).'
    because: Each power is replaced by its value, with parentheses to keep the signs safe.
  - do: 'Multiply: 3(−1) = −3 and −2(−i) = 2i. The result is −3 + 2i.'
    because: 'The two minus signs cancel: (−2) · (−i) = 2 · i = 2i.'
  a: "3i^{14} − 2i^{7} = −3 + 2i"
  check: 'Find each power by pairing: i^{14} = (i²)^{7} = (−1)^{7} = −1, and i^{7} = (i²)³ · i = (−1)³ · i = −i. Then 3(−1) − 2(−i) = −3 + 2i, a complex number with real part −3 and imaginary part 2.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-5-two-powers-in-one-expression
- title: 'Rung 6: a number riding along with i'
  q: Simplify (2i)^{5}.
  steps:
  - do: 'Say what the question asks: (2i)^{5} means 5 copies of 2i multiplied together. That is five 2s and five copies of i.'
    because: The exponent sits outside the parentheses, so it applies to everything inside, the 2 as well as the i.
  - do: 'Split the product: (2i)^{5} = 2^{5} · i^{5}.'
    because: Multiplication can be done in any order, so the five 2s can be gathered together and the five copies of i gathered together.
  - do: Compute 2^{5} = 32.
    because: "2 · 2 = 4, then 8, then 16, then 32."
  - do: 'Compute i^{5}: 5 ÷ 4 = 1 remainder 1, so i^{5} = i.'
    because: One full group of four equals 1, and 1 copy of i is left.
  - do: 'Multiply the two results: 32 · i = 32i.'
    because: The number part and the i part are put back together.
  a: (2i)^{5} = 32i
  check: 'Build it up in stages: (2i)² = 4i² = −4. Then (2i)^{4} = (−4)² = 16. Then (2i)^{5} = 16 · 2i = 32i.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-6-a-number-riding-along-with-i
- title: 'Rung 7: four powers in a row'
  q: Simplify i^{30} + i^{31} + i^{32} + i^{33}.
  steps:
  - do: 'Say what the question asks: find the value of each of the four powers, then add them.'
    because: Each power is one of the four values in the cycle.
  - do: 'i^{30}: 30 ÷ 4 = 7 remainder 2, so i^{30} = −1.'
    because: "4 × 7 = 28 and 30 − 28 = 2. Remainder 2 gives −1."
  - do: 'i^{31}: 31 ÷ 4 = 7 remainder 3, so i^{31} = −i.'
    because: "31 − 28 = 3. Remainder 3 gives −i."
  - do: 'i^{32}: 32 ÷ 4 = 8 remainder 0, so i^{32} = 1.'
    because: "4 × 8 = 32 exactly. Remainder 0 gives 1."
  - do: 'i^{33}: 33 ÷ 4 = 8 remainder 1, so i^{33} = i.'
    because: "33 − 32 = 1. Remainder 1 gives i."
  - do: 'Add: −1 + (−i) + 1 + i = (−1 + 1) + (−i + i) = 0 + 0i = 0.'
    because: Real parts are combined with real parts and imaginary parts with imaginary parts, and each pair cancels.
  a: i^{30} + i^{31} + i^{32} + i^{33} = 0
  check: 'Pull i^{30} out of every term: i^{30}(1 + i + i² + i³) = i^{30}(1 + i − 1 − i) = i^{30} · 0 = 0. Any four powers of i in a row add to 0, because they are the four values i, −1, −i and 1 in some order.'
  id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-7-four-powers-in-a-row
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-8-a-power-of-i-on-two-bottoms
  title: 'Rung 8: a power of i on two bottoms'
  q: 'Simplify [[5|i²]] − [[2|i]] and write the answer in the form a + bi. In plain words: turn each fraction into a plain number or an i term, then subtract.'
  hints:
  - i² = −1, so the first fraction is 5 over −1.
  - Dividing by i is the same as multiplying by −i.
  steps:
  - do: 'First fraction: i² = −1, so [[5|i²]] = [[5|−1]] = −5.'
    because: A number over −1 changes sign.
  - do: 'Second fraction: [[2|i]] = 2 · (−i) = −2i.'
    because: '[[1|i]] = −i.'
  - do: 'Subtract: −5 − (−2i) = −5 + 2i.'
    because: Taking away −2i is the same as adding 2i.
  a: −5 + 2i
  check: 'Multiply back: (−2i) · i = −2i² = 2, the top of the second fraction, and −5 · i² = 5, the top of the first.'
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-9-a-large-power-on-the-bottom
  title: 'Rung 9: a large power on the bottom'
  q: 'Simplify [[1|i^{7}]] + [[6|i²]] and write the answer in the form a + bi. In plain words: shrink each power with the loop of four, then divide.'
  hints:
  - "7 ÷ 4 = 1 remainder 3, so i^{7} = i³ = −i."
  - '[[1|−i]] = i, and i² = −1.'
  steps:
  - do: 'Shrink the power: 7 ÷ 4 = 1 remainder 3, so i^{7} = i³ = −i.'
    because: Only the remainder counts in the loop of four.
  - do: 'First fraction: [[1|i^{7}]] = [[1|−i]] = i.'
    because: (−i) · i = −i² = 1.
  - do: 'Second fraction: [[6|i²]] = [[6|−1]] = −6.'
    because: i² = −1.
  - do: 'Add: i + (−6) = −6 + i.'
    because: Real part first, then the i part.
  a: −6 + i
  check: 'Multiply back: i · i^{7} = i^{8} = 1, the top of the first fraction, and −6 · i² = 6, the top of the second.'
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-10-a-power-of-i-times-a-bracket
  title: 'Rung 10: a power of i times a bracket'
  q: 'Simplify i^{5}(4 + 3i³) and write the answer in the form a + bi. In plain words: shrink each power of i, then multiply.'
  hints:
  - i^{5} = i, because 5 ÷ 4 leaves remainder 1.
  - i³ = −i, so the bracket is 4 − 3i.
  steps:
  - do: 'Shrink the powers: i^{5} = i and i³ = −i.'
    because: "5 ÷ 4 leaves remainder 1, and 3 ÷ 4 leaves remainder 3."
  - do: The bracket is 4 + 3(−i) = 4 − 3i, so the expression is i(4 − 3i).
    because: "3 times −i is −3i."
  - do: 'Multiply: i(4 − 3i) = 4i − 3i² = 4i + 3 = 3 + 4i.'
    because: −3i² = −3 · (−1) = 3.
  a: "3 + 4i"
  check: 'Multiply out first instead: i^{5} · 4 + i^{5} · 3i³ = 4i^{5} + 3i^{8} = 4i + 3, the same.'
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-11-the-cube-of-1-i
  title: 'Rung 11: the cube of 1 − i'
  q: 'Find (1 − i)³ and write it in the form a + bi. In plain words: square 1 − i, then multiply by 1 − i once more.'
  hints:
  - (1 − i)² = 1 − 2i + i² = −2i.
  - Then (1 − i)³ = −2i(1 − i).
  steps:
  - do: 'Square: (1 − i)² = 1 − i − i + i² = 1 − 2i − 1 = −2i.'
    because: Four products, then i² = −1.
  - do: 'Multiply once more: (1 − i)³ = −2i(1 − i) = −2i + 2i² = −2i − 2.'
    because: −2i times −i is 2i², and 2i² = −2.
  - do: 'Write it real part first: −2 − 2i.'
    because: The form a + bi.
  a: (1 − i)³ = −2 − 2i
  check: 'A second way, with the cube pattern (a − b)³ = a³ − 3a²b + 3ab² − b³ and a = 1, b = i: 1 − 3i + 3i² − i³ = 1 − 3i − 3 + i = −2 − 2i.'
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-12-a-power-that-is-a-multiple-of-four
  title: 'Rung 12: a power that is a multiple of four'
  q: 'Find (1 + i)^{12}. In plain words: use (1 + i)^{4} = −4 so you do not multiply twelve times.'
  hints:
  - (1 + i)² = 2i, so (1 + i)^{4} = (2i)² = −4.
  - "12 = 4 · 3, so (1 + i)^{12} = (−4)³."
  steps:
  - do: 'Square: (1 + i)² = 2i, so (1 + i)^{4} = (2i)² = 4i² = −4.'
    because: Four products, then i² = −1, twice.
  - do: 'Split the power: 12 = 4 · 3, so (1 + i)^{12} = ((1 + i)^{4})³ = (−4)³.'
    because: A power of a power multiplies the exponents.
  - do: (−4)³ = (−4)(−4)(−4) = −64.
    because: Three negatives multiply to a negative, and 4 · 4 · 4 = 64.
  a: (1 + i)^{12} = −64
  check: 'A second route: (1 + i)^{8} = (−4)² = 16, and (1 + i)^{12} = 16 · (−4) = −64.'
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-13-find-the-pattern-then-predict
  title: 'Rung 13: find the pattern, then predict'
  q: 'Find (−1 + i)^{k} for k = 2, 4 and 6, then predict (−1 + i)^{8}. In plain words: work out three powers, find the step that repeats, and give the next one.'
  hints:
  - (−1 + i)² = 1 − 2i + i² = −2i.
  - Each step of two in k multiplies by (−1 + i)² = −2i.
  steps:
  - do: 'Square: (−1 + i)² = (−1)(−1) + (−1)(i) + (i)(−1) + i² = 1 − 2i − 1 = −2i.'
    because: Four products, then i² = −1.
  - do: 'k = 4: (−1 + i)^{4} = (−2i)² = 4i² = −4.'
    because: The fourth power is the square of the square.
  - do: 'k = 6: (−1 + i)^{6} = (−1 + i)^{4} (−1 + i)² = −4 · (−2i) = 8i.'
    because: Two more steps multiply by −2i.
  - do: 'Predict k = 8: (−1 + i)^{8} = ((−1 + i)^{4})² = (−4)² = 16.'
    because: The eighth power is the square of the fourth.
  a: |-
    (−1 + i)² = −2i
    (−1 + i)^{4} = −4
    (−1 + i)^{6} = 8i
    (−1 + i)^{8} = 16
  check: 'Each answer is the one before times −2i: −2i · (−2i) = 4i² = −4, −4 · (−2i) = 8i, and 8i · (−2i) = −16i² = 16.'
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/ladder/rung-14-reduce-two-powers-before-distributing
  title: 'Rung 14: reduce two powers before distributing'
  q: 'Simplify i^{14}(7 + 5i^{9}) and write the answer in the form a + bi. In plain words: reduce both powers, then multiply each term in the bracket.'
  hints:
  - "14 leaves remainder 2 and 9 leaves remainder 1 when divided by 4."
  - The reduced outside factor is −1. Apply it to both terms in the bracket.
  steps:
  - do: 'Reduce: i^{14} = i² = −1 and i^{9} = i.'
    because: "14 = 4 · 3 + 2 and 9 = 4 · 2 + 1."
  - do: 'Substitute: i^{14}(7 + 5i^{9}) = (−1)(7 + 5i).'
    because: Use each reduced value in its original position.
  - do: 'Distribute: (−1)(7 + 5i) = −7 − 5i.'
    because: Multiplying the whole bracket by −1 changes both signs.
  a: −7 − 5i
  check: 'Distribute first as a second check: 7i^{14} + 5i^{23}. The cycle gives −7 + 5(−i) = −7 − 5i. The equivalent form −(7 + 5i) has the same value.'
```

## Flash cards

```quarry-flash
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/flash/which-four-values-can-a-power
  q: Which four values can a whole-number power of i equal?
  a: i, −1, −i or 1. Like the four seasons, the list goes around once and then starts over. No whole-number power of i is ever anything else.
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/flash/what-is-i-26
  q: What is i^{26}?
  a: −1. 26 ÷ 4 = 6 remainder 2. The 6 full groups of four each equal 1 and drop out, like full years that leave the season unchanged. The remainder 2 gives i² = −1.
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/flash/the-exponent-divides-by-4-with
  q: The exponent divides by 4 with remainder 0, as in i^{12}. What is the value?
  a: "1, not 0. A remainder of 0 means only full groups of four, and each full group equals 1. So i^{12} = 1."
- id: college-algebra/complex-numbers/powers-of-i-repeat-every-four/flash/what-is-the-shortcut-for-a
  q: What is the shortcut for a long exponent, such as i^{1307}?
  a: Use only the last two digits, because every full hundred is already made of complete groups of four. Here 07 ÷ 4 = 1 remainder 3, so i^{1307} = i³ = −i.
```

## What to keep

- What a test asks from this lesson: simplify a power of i, divide by a power of i, simplify powers of i times a bracket, and find powers of a number such as 1 + i to predict the next one.
- Divide the exponent by 4 and keep the remainder: 1 gives i, 2 gives −1, 3 gives −i, and 0 gives 1.
- [[1|i]] = −i, and (1 + i)² = 2i, so (1 + i)^{4} = −4.
