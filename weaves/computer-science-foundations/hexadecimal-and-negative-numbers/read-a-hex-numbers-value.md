---
id: "1e4aa4e6-9502-5240-a3f1-d12e2fe65ca4"
slug: read-a-hex-numbers-value
title: Read a hex number's value
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/hexadecimal-and-negative-numbers/read-a-hex-numbers-value
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-hexadecimal
    publisher: Wikipedia contributors
    title: 'Wikipedia: Hexadecimal'
    url: https://en.wikipedia.org/wiki/Hexadecimal
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: uvm-hexadecimal
    publisher: Clayton Cafiero and Surya Malik, University of Vermont
    title: 'CS 2210 Computer Organization: Hexadecimal'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/03_bits_bytes_words/hexadecimal.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: dis-number-bases
    publisher: Suzanne J. Matthews, Tia Newhall and Kevin C. Webb
    title: 'Dive Into Systems: 4.1. Number Bases and Unsigned Integers'
    url: https://diveintosystems.org/book/C4-Binary/bases.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 4.0
---

# Read a hex number's value

## In plain words

In decimal the places are worth 1, 10 and 100; in hex they are worth 1, 16 and 256. [src:dis-number-bases]

Hex is a **positional** system in base 16: each place is worth 16 times the place to its right. [src:wp-hexadecimal] [src:dis-number-bases] To find a hex number's value, multiply each digit's value by its place value and add the results. [src:wp-hexadecimal] For example, FF is 15 times 16 plus 15, which is 255, the same number as the binary 11111111. [src:uvm-hexadecimal]

Remember one sentence: the hex places are worth 1, 16, 256 and so on from the right. To look it up, see section 4.1 of the book Dive Into Systems, Number Bases and Unsigned Integers. [src:dis-number-bases]

## Picture

```quarry-visual
caption: The value of the hex number 2F
alt: A table of the places of the hex number 2F. In the 16s place the digit 2 is worth 32. In the 1s place the digit F is worth 15. The total, 32 plus 15, is 47. The last row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Place
    - Digit
    - Worth
    rows:
    - - "16s"
      - "2"
      - "32"
    - - "1s"
      - F
      - "15"
    - - total
      - "2F"
      - "47"
    focus:
    - 3
  alt: A table of the places of the hex number 2F. In the 16s place the digit 2 is worth 32. In the 1s place the digit F is worth 15. The total, 32 plus 15, is 47. The last row is marked.
```

![A table of the places of the hex number 2F. In the 16s place the digit 2 is worth 32. In the 1s place the digit F is worth 15. The total, 32 plus 15, is 47. The last row is marked.](./assets/diagrams/read-a-hex-numbers-value-picture-1.svg)

## Why it works

The place values are powers of 16, since 16 is the base: 16 to the power 0 is 1, to the power 1 is 16, and to the power 2 is 256. [src:dis-number-bases] The same idea gave the binary place values 1, 2, 4 and 8 in the unit Information in bits, with 2 as the base.

A number is often marked as hex so it is not read as decimal: programs written in languages such as C put 0x in front, as in 0x1EB, and in mathematics a small 16 is written after it. [src:wp-hexadecimal] [src:uvm-hexadecimal]

## The rule

The value of a hex number is the sum of each digit's value times its place value, the places being worth 1, 16, 256 and so on from the right. [src:dis-number-bases]

## How to do it

1. Write the place values under the digits from the right: 1, 16, 256 and so on.
2. Turn each digit into its value, 0 to 15.
3. Multiply each value by its place value.
4. Add the results.

## Trace

```quarry-trace
caption: Trace the value of the hex number 1EB
columns:
- Place
- Digit
- Worth
rows:
- cells:
  - "256s"
  - "1"
  - "256"
  text: "1 times 256 is 256."
- cells:
  - "16s"
  - E
  - "224"
  text: E is 14 [src:uvm-hexadecimal], and 14 times 16 is 224.
- cells:
  - "1s"
  - B
  - "11"
  text: B is 11 [src:uvm-hexadecimal], and 11 times 1 is 11.
- cells:
  - total
  - "1EB"
  - "491"
  text: "256 + 224 + 11 is 491. [src:wp-hexadecimal]"
```

## The trap

Hex 10 is not ten: it is one 16 and no 1s, so 16. [src:wp-hexadecimal]

A letter digit is worth its own value times its place, not its place in the alphabet [src:wp-hexadecimal]: the E in 1EB is worth 14 times 16, not 5.

## Quick checks

```quarry-quick
- id: computer-science-foundations/hexadecimal-and-negative-numbers/read-a-hex-numbers-value/a-zero
  q: What is the hex number A0 in decimal?
  a: "160."
  why: A is 10, and 10 times 16 is 160, plus 0 in the 1s place.
  cite: wp-hexadecimal
- id: computer-science-foundations/hexadecimal-and-negative-numbers/read-a-hex-numbers-value/hex-ten
  q: What is the hex number 10 in decimal?
  a: "16."
  why: It is one 16 and no 1s.
  cite: wp-hexadecimal
```
