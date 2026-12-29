---
id: a09e56cc-e98d-5d05-8a37-3355c14cef7c
slug: keep-a-remainder
title: Keep a remainder
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/quantities-and-text/keep-a-remainder
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
---

# Keep a remainder

## In plain words

You have a stack of 38 postcards and display sleeves that hold six cards each. Fill as many sleeves as you can. The number of full sleeves is your **group count**. The number of loose cards is your **remainder**.

In Python 3.13, read `38 // 6` as “How many full sleeves?” and `38 % 6` as “How many cards stay loose?” Remember `//` for full groups and `%` for leftovers. To look them up, find **floor division** and **remainder** in the Python tutorial’s Numbers section. [src:psf-numbers]

## Picture

```quarry-visual
caption: Count full sleeves and loose postcards separately.
alt: Six sleeves each contain six postcard marks. Two more marks sit outside the sleeves. The 36 packed cards and two loose cards account for all 38.
drawing:
  kind: grouped_marks
  params:
    groups: 6
    solid: 6
    open: 0
    loose: 2
    label: Sleeves
  alt: Six sleeves each contain six postcard marks. Two more marks sit outside the sleeves. The 36 packed cards and two loose cards account for all 38.
```

![Six sleeves each contain six postcard marks. Two more marks sit outside the sleeves. The 36 packed cards and two loose cards account for all 38.](./assets/diagrams/keep-a-remainder-picture-1.svg)

## Why it works

Six full sleeves use 36 cards. Adding the two loose cards gives the whole stack again. On paper, write `6 * 6 + 2 = 38`. Read `*` as “times,” `+` as “plus” and `=` as “equals.” [src:psf-numbers]

Two is smaller than six. If six or more cards were loose, you could fill another sleeve.

## The rule

The **total** is how many items you start with. It can be any whole number from zero up. The **group size** is how many items fit in one full group. It can be any whole number from one up. Here, whole numbers are the counts 0, 1, 2 and so on.

Put the total on the left and the group size on the right. With `//` between them, Python gives the number of full groups. With `%` between them, it gives the remainder. The remainder is smaller than the group size. When it is zero, the full groups use all the items. [src:psf-numbers]

## How to do it

1. Write down the total and the group size.
2. Use `//` between those numbers to find the number of full groups.
3. Use `%` between the same numbers to find the remainder.
4. Multiply the group count by the group size and add the remainder. Check that you get the total and that the remainder is smaller than one full group. [src:psf-numbers]
5. When you type the program, `cards = 38` gives the name `cards` the value 38. The line `cards_per_sleeve = 6` gives the group size its own name, with underscores between the words. [src:psf-numbers]

## Worked example

```quarry-example
- id: programming-in-python/quantities-and-text/keep-a-remainder/postcards-in-sleeves
  title: Pack 38 postcards
  code: |
    cards = 38
    cards_per_sleeve = 6

    print(cards // cards_per_sleeve)
    print(cards % cards_per_sleeve)
  stdin: ""
  output: "6\n2\n"
  text: Save the code as `postcards.py` and run the file. Count full sleeves on the first output line and loose cards on the second. As a second check, subtract 6 repeatedly from 38 to reach 32, 26, 20, 14, 8 and 2.
```

## Trace

```quarry-trace
caption: Trace the postcard program
columns:
- Instruction
- Value or output
rows:
- cells:
  - '`cards = 38`'
  - "38"
  text: Give the name cards the postcard count.
- cells:
  - '`cards_per_sleeve = 6`'
  - "6"
  text: Save the capacity of one sleeve.
- cells:
  - '`cards // cards_per_sleeve`'
  - "6"
  text: Six full sleeves use 36 cards. A seventh would require 42.
- cells:
  - '`cards % cards_per_sleeve`'
  - "2"
  text: Two cards remain. Six groups of six and two loose cards account for all 38 cards.
```

## The trap

If you catch yourself reading `%` as “percent,” read `38 % 6` aloud as “How many cards are left?” Its answer counts two loose cards. If you swap the two results, you get two full sleeves and six loose cards. Six loose cards would fill one more sleeve, so the swap fails the remainder check. [src:psf-numbers]

## Quick checks

```quarry-quick
- id: programming-in-python/quantities-and-text/keep-a-remainder/tags-in-pockets
  q: You have 26 gift tags. Each pocket holds 8. What do 26 // 8 and 26 % 8 give? Label each answer.
  a: "26 // 8 gives 3 full pockets. 26 % 8 gives 2 loose tags."
  why: Three pockets use 24 tags. The 2 left cannot fill a pocket of 8.
  cite: psf-numbers
- id: programming-in-python/quantities-and-text/keep-a-remainder/screws-in-bags
  q: A greenhouse has 319 plant tags. Each tray fits 29 tags. Predict the outputs of `319 // 29` and `319 % 29`. What do they tell you?
  a: '`319 // 29` gives 11 full trays and `319 % 29` gives 0 loose tags.'
  why: Eleven trays of 29 use all 319 tags.
  cite: psf-numbers
```
