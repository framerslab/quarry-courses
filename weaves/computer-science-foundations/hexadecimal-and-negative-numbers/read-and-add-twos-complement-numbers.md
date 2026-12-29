---
id: "7ac62a95-12c7-5e6d-900d-8271f8db686c"
slug: read-and-add-twos-complement-numbers
title: Read and add two's-complement numbers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/hexadecimal-and-negative-numbers/read-and-add-twos-complement-numbers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-twos-complement
    publisher: Wikipedia contributors
    title: 'Wikipedia: Two''s complement'
    url: https://en.wikipedia.org/wiki/Two%27s_complement
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: dis-signed-integers
    publisher: Suzanne J. Matthews, Tia Newhall and Kevin C. Webb
    title: 'Dive Into Systems: 4.3. Signed Binary Integers'
    url: https://diveintosystems.org/book/C4-Binary/signed.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 4.0
  - id: dis-addition
    publisher: Suzanne J. Matthews, Tia Newhall and Kevin C. Webb
    title: 'Dive Into Systems: 4.4.1. Addition'
    url: https://diveintosystems.org/book/C4-Binary/arithmetic_addition.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 4.0
  - id: uvm-overflow
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 2210 Computer Organization: Overflow'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/03_bits_bytes_words/overflow.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Read and add two's-complement numbers

## In plain words

On a clock face, going 9 hours forward from 6 lands on 3, and two's-complement sums wrap around in the same way.

In 4-bit two's complement the leftmost bit is worth -8 instead of 8, and the other bits keep their values 4, 2 and 1, so 1010 is -8 + 2, which is -6. [src:wp-twos-complement] Two's-complement numbers are added exactly as ordinary binary numbers are, column by column with carries, as the full adders of the unit Logic gates and an adder add them, and any carry out of the leftmost place is dropped. [src:wp-twos-complement] [src:dis-addition]

Remember one sentence: the leftmost bit counts as negative, and a carry out of it is dropped. To look it up, see Wikipedia's article Two's complement. [src:wp-twos-complement]

## Picture

```quarry-visual
caption: Reading four 4-bit two's-complement numbers
alt: A table of four 4-bit two's-complement numbers, what the leftmost bit is worth and the value. 0111 has a leftmost 0 and is 7. 1000 has a leftmost bit worth -8 and is -8. 1101 is -8 + 4 + 1, which is -3. 1111 is -8 + 4 + 2 + 1, which is -1. The third row is marked. [src:wp-twos-complement]
drawing:
  kind: value_rows
  params:
    headings:
    - Bits
    - Leftmost
    - Value
    rows:
    - - "0111"
      - "0"
      - "7"
    - - "1000"
      - "-8"
      - "-8"
    - - "1101"
      - "-8"
      - "-3"
    - - "1111"
      - "-8"
      - "-1"
    focus:
    - 3
  alt: A table of four 4-bit two's-complement numbers, what the leftmost bit is worth and the value. 0111 has a leftmost 0 and is 7. 1000 has a leftmost bit worth -8 and is -8. 1101 is -8 + 4 + 1, which is -3. 1111 is -8 + 4 + 2 + 1, which is -1. The third row is marked. [src:wp-twos-complement]
```

![A table of four 4-bit two's-complement numbers, what the leftmost bit is worth and the value. 0111 has a leftmost 0 and is 7. 1000 has a leftmost bit worth -8 and is -8. 1101 is -8 + 4 + 1, which is -3. 1111 is -8 + 4 + 2 + 1, which is -1. The third row is marked.](./assets/diagrams/read-and-add-twos-complement-numbers-picture-1.svg)

## Why it works

The leftmost bit, worth minus 8 in 4 bits, takes away more than the other bits can add, so every pattern starting with 1 is negative. [src:dis-signed-integers] Because addition works the same as for ordinary binary numbers, one adding circuit serves for both. [src:wp-twos-complement]

A sum too big or too small for the bits **overflows**: in 8 bits, 01111111 is 127, and adding 1 gives 10000000, which is -128. [src:uvm-overflow]

## The rule

In two's complement the leftmost bit is worth minus its usual place value, so -8 in 4 bits and -128 in 8 bits; add as for ordinary binary numbers and drop any carry out of the leftmost place, and a result outside the range is an overflow. [src:wp-twos-complement] [src:uvm-overflow]

## How to do it

1. To read, add up the place values of the 1 bits, counting the leftmost as negative.
2. To add, write the two numbers in the same number of bits and add them column by column with carries, as a chain of full adders does.
3. Drop any carry out of the leftmost place.
4. If the true sum of the two numbers is outside the range of the bits, the result has overflowed and reads as a wrong value.

## Trace

```quarry-trace
caption: Trace adding 6 and -3 in 4-bit two's complement
columns:
- Step
- Bits
- Value
rows:
- cells:
  - "6"
  - "0110"
  - "6"
  text: "6 is 4 + 2."
- cells:
  - "-3"
  - "1101"
  - "-3"
  text: "1101 is -8 + 4 + 1, which is -3. [src:wp-twos-complement]"
- cells:
  - add
  - "10011"
  - —
  text: "0110 + 1101 is 10011 in binary, five bits long."
- cells:
  - drop the carry
  - "0011"
  - "3"
  text: Dropping the carry leaves 0011, which is 3, and 6 + -3 is 3.
```

## The trap

The dropped carry is not an error [src:wp-twos-complement]: 6 + -3 produces a fifth bit, and dropping it gives the right answer, 3.

A sum can be wrong without any carry being dropped: in 4 bits, 0111 + 0001 is 1000, which reads as -8, not 8, because 8 is outside the range -8 to 7. [src:wp-twos-complement] [src:uvm-overflow]

## Quick checks

```quarry-quick
- id: computer-science-foundations/hexadecimal-and-negative-numbers/read-and-add-twos-complement-numbers/read-1001
  q: What number is 1001 in 4-bit two's complement?
  a: "-7."
  why: The leftmost bit is worth -8 and the last bit 1, so -8 + 1.
  cite: wp-twos-complement
- id: computer-science-foundations/hexadecimal-and-negative-numbers/read-and-add-twos-complement-numbers/add-minus-one
  q: Add 0101 and 1111 in 4-bit two's complement. What are the 4 bits and the value of the sum?
  a: "0100, which is 4."
  why: "0101 + 1111 is 10100; dropping the carry leaves 0100, and 5 + -1 is 4."
  cite: wp-twos-complement
```
