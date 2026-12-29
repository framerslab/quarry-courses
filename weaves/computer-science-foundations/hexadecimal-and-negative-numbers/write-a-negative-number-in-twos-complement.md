---
id: "7807e227-a686-56e7-a7ec-4d09ba2511f4"
slug: write-a-negative-number-in-twos-complement
title: Write a negative number in two's complement
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/hexadecimal-and-negative-numbers/write-a-negative-number-in-twos-complement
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
  - id: ucsd-twos-complement
    publisher: University of California San Diego, Computer Science and Engineering
    title: CSE 30, Lecture 3, Oct 6
    url: https://cseweb.ucsd.edu/classes/fa97/cse30/lec3/
    accessed: "2026-12-25"
    license: All rights reserved
    section: Two's complement arithmetic
---

# Write a negative number in two's complement

## In plain words

A car's mileage counter that runs backward past 0000 shows 9999, and two's complement uses the same idea in binary.

**Two's complement** is the most common way computers represent whole numbers that can be negative. [src:wp-twos-complement] Its leftmost bit shows the sign, 0 for a number that is not negative and 1 for a negative one, and a number that is not negative is written in binary as usual. [src:wp-twos-complement] To write a negative number, write its size in binary, invert every bit, and add 1. [src:wp-twos-complement]

Remember one sentence: invert the bits and add 1. To look it up, see Wikipedia's article Two's complement. [src:wp-twos-complement]

## Picture

```quarry-visual
caption: Four numbers in 4-bit two's complement
alt: A table of four numbers written in 4-bit two's complement. 6 is 0110. 1 is 0001. Minus 1 is 1111. Minus 6 is 1010. The last row is marked. [src:wp-twos-complement]
drawing:
  kind: value_rows
  params:
    headings:
    - Number
    - "4 bits"
    rows:
    - - "6"
      - "0110"
    - - "1"
      - "0001"
    - - "-1"
      - "1111"
    - - "-6"
      - "1010"
    focus:
    - 4
  alt: A table of four numbers written in 4-bit two's complement. 6 is 0110. 1 is 0001. Minus 1 is 1111. Minus 6 is 1010. The last row is marked. [src:wp-twos-complement]
```

![A table of four numbers written in 4-bit two's complement. 6 is 0110. 1 is 0001. Minus 1 is 1111. Minus 6 is 1010. The last row is marked.](./assets/diagrams/write-a-negative-number-in-twos-complement-picture-1.svg)

## Why it works

Four bits have 16 patterns; two's complement gives the eight that start with 0 to the numbers 0 to 7 and the eight that start with 1 to the numbers -8 to -1, so 4 bits hold -8 to 7. [src:wp-twos-complement] Zero has only one pattern, 0000, which leaves room for one more negative number than positive. [src:wp-twos-complement]

The same arithmetic works on two's-complement numbers as on ordinary binary numbers, which is why computers use it, as the next lesson shows. [src:wp-twos-complement] [src:ucsd-twos-complement]

## The rule

To write a negative number in two's complement, write its size in binary with all the bits, invert every bit, and add 1, dropping any carry; a number that is not negative is written in binary with a 0 in front. [src:wp-twos-complement]

## How to do it

1. Write the size of the number in binary, using all the bits, with 0s on the left.
2. Invert every bit: each 0 becomes 1 and each 1 becomes 0.
3. Add 1, dropping any carry out of the leftmost place.

## Trace

```quarry-trace
caption: Trace writing -3 in 4-bit two's complement
columns:
- Step
- Bits
- Why
rows:
- cells:
  - size in binary
  - "0011"
  - "3 is 2 + 1"
  text: "3 in 4 bits is 0011. [src:wp-twos-complement]"
- cells:
  - invert
  - "1100"
  - every bit flips
  text: Each 0 becomes 1 and each 1 becomes 0. [src:wp-twos-complement]
- cells:
  - add 1
  - "1101"
  - "1100 + 1"
  text: Adding 1 gives 1101, which is -3. [src:wp-twos-complement]
```

## The trap

Inverting alone is not enough: inverting 0110 gives 1001, and 1 must still be added to make 1010 for -6. [src:wp-twos-complement]

Writing a 1 in front of the size, as 1110 for -6, does not give two's complement: worked out by inverting and adding 1, -6 is 1010, and 1110 is -2. [src:wp-twos-complement] [src:dis-signed-integers]

## Quick checks

```quarry-quick
- id: computer-science-foundations/hexadecimal-and-negative-numbers/write-a-negative-number-in-twos-complement/minus-one-eight-bits
  q: Write -1 in 8-bit two's complement.
  a: "11111111."
  why: "1 is 00000001, inverting gives 11111110, and adding 1 gives 11111111."
  cite: wp-twos-complement
- id: computer-science-foundations/hexadecimal-and-negative-numbers/write-a-negative-number-in-twos-complement/four-bit-range
  q: What are the smallest and largest numbers 4-bit two's complement can hold?
  a: "-8 and 7."
  why: The eight patterns starting with 0 are 0 to 7, and the eight starting with 1 are -8 to -1.
  cite: wp-twos-complement
```
