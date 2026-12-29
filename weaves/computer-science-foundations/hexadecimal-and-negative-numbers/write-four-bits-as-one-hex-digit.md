---
id: a7bea979-e5e9-5643-9768-751ba61f44cf
slug: write-four-bits-as-one-hex-digit
title: Write four bits as one hex digit
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/hexadecimal-and-negative-numbers/write-four-bits-as-one-hex-digit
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
  - id: fg-numbers
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Data Representation, Numbers'
    url: https://www.csfieldguide.org.nz/en/chapters/data-representation/numbers/
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
---

# Write four bits as one hex digit

## In plain words

A long phone number is easier to copy in groups, and binary is easier to copy in groups of four.

**Hexadecimal**, or hex for short, is a way of writing numbers in base 16. [src:wp-hexadecimal] It uses the digits 0 to 9 as decimal does, and the letters A to F for the digits worth 10 to 15. [src:wp-hexadecimal] [src:fg-numbers] One hex digit stands for exactly four bits, since four bits have 16 patterns, from 0000 to 1111. [src:wp-hexadecimal] [src:fg-numbers]

Remember one sentence: group the bits in fours from the right and write each group as one hex digit. To look it up, see the Field Guide's section on hexadecimal, in its chapter on numbers. [src:fg-numbers]

## Picture

```quarry-visual
caption: Four groups of four bits and their hex digits [src:fg-numbers]
alt: A table of four groups of four bits with their values and hex digits. 1001 is 9, written 9. 1010 is 10, written A. 1110 is 14, written E. 1111 is 15, written F. The second row, the first letter digit, is marked. [src:fg-numbers]
drawing:
  kind: value_rows
  params:
    headings:
    - Bits
    - Value
    - Hex digit
    rows:
    - - "1001"
      - "9"
      - "9"
    - - "1010"
      - "10"
      - A
    - - "1110"
      - "14"
      - E
    - - "1111"
      - "15"
      - F
    focus:
    - 2
  alt: A table of four groups of four bits with their values and hex digits. 1001 is 9, written 9. 1010 is 10, written A. 1110 is 14, written E. 1111 is 15, written F. The second row, the first letter digit, is marked. [src:fg-numbers]
```

![A table of four groups of four bits with their values and hex digits. 1001 is 9, written 9. 1010 is 10, written A. 1110 is 14, written E. 1111 is 15, written F. The second row, the first letter digit, is marked.](./assets/diagrams/write-four-bits-as-one-hex-digit-picture-1.svg)

## Why it works

Long binary numbers are tedious to copy, so people break them into groups of four bits and write one digit for each group. [src:fg-numbers] A group can be as large as 1111, which is 15, and the decimal digits stop at 9, so the letters A to F stand for 10 to 15. [src:fg-numbers]

Because 16 is a power of 2, hex is a dense way of writing binary, and an 8-bit byte is exactly two hex digits. [src:wp-hexadecimal] Hex is only a way of writing the bits down: the computer still stores them in binary. [src:fg-numbers]

## The rule

To write binary in hex, split the bits into groups of four from the right, adding 0s on the left of the last group if needed, and write each group's value as one digit, 0 to 9 or A to F. [src:fg-numbers] [src:wp-hexadecimal]

## How to do it

1. Split the bits into groups of four, starting from the right.
2. If the leftmost group has fewer than four bits, add 0s on its left.
3. Work out each group's value, 0 to 15, from its place values 8, 4, 2 and 1.
4. Write each value as one digit: 0 to 9 as they are, and 10 to 15 as A to F.

## Trace

```quarry-trace
caption: Trace writing 00101111 in hex [src:fg-numbers]
columns:
- Group
- Value
- Hex digit
rows:
- cells:
  - "0010"
  - "2"
  - "2"
  text: The left group is 0010, which is 2. [src:fg-numbers]
- cells:
  - "1111"
  - "15"
  - F
  text: The right group is 1111, which is 15, written F. [src:fg-numbers]
- cells:
  - "00101111"
  - —
  - "2F"
  text: Writing the two digits in order gives 2F. [src:wp-hexadecimal]
```

## The trap

Group from the right, not from the left: 101111 is 10 1111, which becomes 0010 1111 and so 2F, while grouping from the left would give 1011 11 and a wrong answer. [src:wp-hexadecimal]

A and a are the same hex digit: hex is usually written in either upper or lower case, and the case does not change the digit. [src:wp-hexadecimal]

## Quick checks

```quarry-quick
- id: computer-science-foundations/hexadecimal-and-negative-numbers/write-four-bits-as-one-hex-digit/f-zero
  q: Write the 8 bits 11110000 in hex.
  a: F0.
  why: "1111 is 15, written F, and 0000 is 0."
  cite: fg-numbers
- id: computer-science-foundations/hexadecimal-and-negative-numbers/write-four-bits-as-one-hex-digit/b-in-bits
  q: Which four bits does the hex digit B stand for?
  a: "1011."
  why: B is 11, and 11 is 8 + 2 + 1, so 1011.
  cite: fg-numbers
```
