---
id: "69af1d5f-cb5d-597e-ba16-fb24e11a593c"
slug: compare-work-as-the-collection-doubles
title: Compare work as the collection doubles
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/search-sort-and-cost/compare-work-as-the-collection-doubles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ap-csp-ced
    publisher: College Board
    title: AP Computer Science Principles Course and Exam Description
    url: https://apcentral.collegeboard.org/media/pdf/ap-computer-science-principles-course-and-exam-description.pdf
    accessed: "2026-12-02"
    license: All rights reserved
  - id: fg-searching
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Algorithms, 2.2 Searching'
    url: https://www.csfieldguide.org.nz/en/chapters/algorithms/searching/
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: fg-sorting
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Algorithms, 2.3 Sorting'
    url: https://www.csfieldguide.org.nz/en/chapters/algorithms/sorting/
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
---

# Compare work as the collection doubles

## In plain words

An algorithm's **efficiency** estimates the work it does, and it is stated in terms of the size of the input. One informal measure counts how many times a step runs. [src:ap-csp-ced] In this unit the size is the number of cards and the step counted is a comparison, in the **worst case**: the input that makes a procedure work hardest, as the Field Guide's searches count their most checks. [src:fg-searching]

Different correct algorithms for the same problem can have different efficiencies. [src:ap-csp-ced] This lesson sees the difference by doubling the size of the input and comparing the counts.

Remember one sentence: count the comparisons, then double the cards and count again. To look it up, see essential knowledge AAP-4.A.3, AAP-4.A.5 and AAP-4.A.6 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: Worst-case comparisons of the two searches as the row grows [src:fg-searching]
alt: A table of the worst-case comparisons of linear and binary search. A sorted row of 15 cards needs at most 15 comparisons for linear search and 4 for binary search. A row of 31 cards needs at most 31 and 5. A row of 63 cards needs at most 63 and 6. The row for 63 cards is marked. [src:fg-searching]
drawing:
  kind: value_rows
  params:
    headings:
    - Cards
    - Linear worst
    - Binary worst
    rows:
    - - "15"
      - "15"
      - "4"
    - - "31"
      - "31"
      - "5"
    - - "63"
      - "63"
      - "6"
    focus:
    - 3
  alt: A table of the worst-case comparisons of linear and binary search. A sorted row of 15 cards needs at most 15 comparisons for linear search and 4 for binary search. A row of 31 cards needs at most 31 and 5. A row of 63 cards needs at most 63 and 6. The row for 63 cards is marked. [src:fg-searching]
```

![A table of the worst-case comparisons of linear and binary search. A sorted row of 15 cards needs at most 15 comparisons for linear search and 4 for binary search. A row of 31 cards needs at most 31 and 5. A row of 63 cards needs at most 63 and 6. The row for 63 cards is marked.](./assets/diagrams/compare-work-as-the-collection-doubles-picture-1.svg)

## Why it works

A linear search's worst case checks every card, so twice the cards means twice the comparisons. A binary search's first check, when it misses, removes the middle card and one side of the rest, so it leaves at most as many cards as before the doubling, and the worst case grows by one check. The Field Guide states the same: doubling the boxes doubles the most checks a linear search makes and adds one to the most a binary search makes. [src:fg-searching]

Selection sort grows faster than both. Its count is 1 + 2 + ... up to one less than the number of cards: 28 comparisons for 8 cards, and 120 for 16. From 4 cards on, doubling the cards multiplies the count by a little more than four, closer to four as the rows grow. [src:fg-sorting]

A single small input can mislead. On 3 cards a linear search makes at most 3 comparisons and a binary search at most 2, which looks like little difference. The counts for growing inputs show which procedure keeps up. [src:ap-csp-ced]

## The rule

To compare the efficiency of two procedures, count a step, such as a comparison, as a function of the input size. When a row doubles, a linear search's worst case doubles, a binary search's grows by one check, and, from 4 cards on, selection sort's count grows a little more than four times. [src:ap-csp-ced] [src:fg-searching] [src:fg-sorting]

## How to do it

1. Choose the measure of size, such as the number of cards, and the step to count, such as a comparison. [src:ap-csp-ced]
2. Write the worst-case count for one size.
3. Double the size and write the worst-case count again.
4. Compare the new count with the old one to see how the count grows.
5. Compare the growth of the procedures, not their counts on one small input.

## Trace

```quarry-trace
caption: Selection sort's comparisons as the row doubles [src:fg-sorting]
columns:
- Cards
- Comparisons
- Times the count before
rows:
- cells:
  - "4"
  - "6"
  - —
  text: "3 + 2 + 1 is 6. [src:fg-sorting]"
- cells:
  - "8"
  - "28"
  - about 4.7
  text: "7 + 6 + 5 + 4 + 3 + 2 + 1 is 28, and 28 / 6 is about 4.7. [src:fg-sorting]"
- cells:
  - "16"
  - "120"
  - about 4.3
  text: The sum of 1 to 15 is 120, and 120 / 28 is about 4.3. [src:fg-sorting]
- cells:
  - "32"
  - "496"
  - about 4.1
  text: The sum of 1 to 31 is 496, and 496 / 120 is about 4.1. [src:fg-sorting]
```

## The trap

Comparing one small input hides the difference. On 3 cards the two searches make at most 3 and at most 2 comparisons, but on 63 cards they make at most 63 and at most 6. Compare how the counts grow. [src:ap-csp-ced]

A best case can also mislead. A linear search whose target sits on the first card makes one comparison at any size; the worst case, a target absent from the row or first found on the last card, shows the cost of a big row. [src:fg-searching]

## Quick checks

```quarry-quick
- id: computer-science-foundations/search-sort-and-cost/compare-work-as-the-collection-doubles/double-the-linear
  q: A linear search of a row of 40 cards makes at most 40 comparisons. At most how many does it make on a row of 80 cards?
  a: At most 80 comparisons.
  why: The worst case checks every card, so doubling the cards doubles the worst-case count.
  cite: fg-searching
- id: computer-science-foundations/search-sort-and-cost/compare-work-as-the-collection-doubles/binary-on-127
  q: A binary search makes at most 5 checks on a sorted row of 31 cards and at most 6 on 63 cards. At most how many does it make on a sorted row of 127 cards?
  a: At most 7 checks.
  why: "127 cards are 63 doubled plus one. The first check reads the middle card, the 64th, and leaves at most 63 cards, which need at most 6 more checks."
  cite: fg-searching
```
