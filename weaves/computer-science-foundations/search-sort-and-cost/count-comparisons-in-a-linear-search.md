---
id: "08bbe448-980c-55ae-9017-b0626ff8ce1f"
slug: count-comparisons-in-a-linear-search
title: Count comparisons in a linear search
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/search-sort-and-cost/count-comparisons-in-a-linear-search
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

# Count comparisons in a linear search

## In plain words

A box of ticket stubs sits in no particular order, and you need one particular stub. With no order to use, the plan is to look at the stubs one after another until it turns up or no stub is left. [src:fg-searching]

That plan is **linear search**, also called sequential search: check each item of a list, in order, until the item you want is found or every item has been checked. [src:ap-csp-ced] [src:fg-searching]

In this unit the items are cards in a row of one or more cards, each showing a whole number, and the item you want is the **target**. Checking one card against the target is one **comparison**. The number of comparisons is this unit's measure of the work a procedure does, as the Field Guide counts the checks of its searches [src:fg-searching] and the comparisons of its sorts. [src:fg-sorting]

The linear search of this lesson has four steps. Step 1: take the first card. Step 2: if it shows the target, announce found, with its position, and stop. Step 3: if no card is left after it, announce not found and stop. Step 4: take the next card and go to step 2. These steps are this lesson's way of writing the search the Field Guide describes. [src:fg-searching]

Remember one sentence: a linear search makes one comparison for each card it reaches. To look it up, see essential knowledge AAP-2.O.5 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: Three linear searches of the row 7 3 9 4 [src:fg-searching]
alt: A table of three linear searches of the row 7 3 9 4. The target 7 takes 1 comparison and is found at position 1. The target 9 takes 3 comparisons and is found at position 3. The target 5 takes 4 comparisons and is not found. The row for 5 is marked. [src:fg-searching]
drawing:
  kind: value_rows
  params:
    headings:
    - Target
    - Comparisons
    - Result
    rows:
    - - "7"
      - "1"
      - position 1
    - - "9"
      - "3"
      - position 3
    - - "5"
      - "4"
      - not found
    focus:
    - 3
  alt: A table of three linear searches of the row 7 3 9 4. The target 7 takes 1 comparison and is found at position 1. The target 9 takes 3 comparisons and is found at position 3. The target 5 takes 4 comparisons and is not found. The row for 5 is marked. [src:fg-searching]
```

![A table of three linear searches of the row 7 3 9 4. The target 7 takes 1 comparison and is found at position 1. The target 9 takes 3 comparisons and is found at position 3. The target 5 takes 4 comparisons and is not found. The row for 5 is marked.](./assets/diagrams/count-comparisons-in-a-linear-search-picture-1.svg)

## Why it works

The search stops as soon as a card matches, so the count depends on where the target is. A target on the first card costs one comparison. A target whose first match is the last card costs as many comparisons as there are cards. [src:fg-searching]

A target that is not in the row costs the most: the search can say not found only after it has checked every card, because any unchecked card might be the target. So on a row of 4 cards the most a linear search can make is 4 comparisons, and on a row of 10,000 it is 10,000. [src:ap-csp-ced]

When the target is on exactly one card, equally likely to be any of them, a linear search looks at about half the cards on average. The Field Guide gives rough figures: about 5 of 10 items, and about 5,000 of 10,000. [src:fg-searching]

## The rule

A linear search checks the cards in order and stops at the first card that shows the target, or after the last card. It makes one comparison for each card it checks: one when the target is first, and as many as there are cards when its first match is the last card or it is not in the row. [src:ap-csp-ced] [src:fg-searching]

## How to do it

1. Write the row and the target.
2. Compare the target with the first card and count 1. [src:fg-searching]
3. If the card does not match and a card is left after it, move to the next card, compare and add 1 to the count. Repeat until a card matches or no card is left. [src:fg-searching]
4. Announce the result: the position of the first matching card, or not found after the last card.
5. Check the count: it equals the position of the matching card, or the number of cards when nothing matched. [src:fg-searching] [src:ap-csp-ced]

## Trace

```quarry-trace
caption: Trace a linear search for 9 in the row 7 3 9 4 [src:fg-searching]
columns:
- Comparison
- Card
- Shows 9?
rows:
- cells:
  - "1"
  - "7"
  - "no"
  text: The first card shows 7. Go on to the next card. [src:fg-searching]
- cells:
  - "2"
  - "3"
  - "no"
  text: The second card shows 3. Go on. [src:fg-searching]
- cells:
  - "3"
  - "9"
  - "yes"
  text: The third card shows 9. Announce found at position 3 and stop. The fourth card is never checked. [src:fg-searching]
```

## The trap

A linear search that stops early cannot say not found. If you check three cards of `7 3 9 4` for the target 4 and stop, the 4 on the last card is missed. A linear search says not found only after the last card. [src:ap-csp-ced] [src:fg-searching]

When the target appears twice, the search stops at the first one. In the row `6 2 8 2 5`, a search for 2 stops at position 2 after two comparisons and never reaches the second 2. [src:fg-searching]

## Quick checks

```quarry-quick
- id: computer-science-foundations/search-sort-and-cost/count-comparisons-in-a-linear-search/first-of-two-matches
  q: A linear search looks for the target `2` in the row `6 2 8 2 5`. How many comparisons does it make, and at which position does it announce found?
  a: It makes 2 comparisons and announces found at position 2.
  why: The first card shows 6, which does not match. The second card shows 2, which matches, so the search stops there and never reaches the second 2.
  cite: fg-searching
- id: computer-science-foundations/search-sort-and-cost/count-comparisons-in-a-linear-search/ten-cards-no-match
  q: A row holds 10 cards, and none of them shows the target. How many comparisons does a linear search make before it announces not found?
  a: It makes 10 comparisons.
  why: 'Any unchecked card might show the target, so the search checks every card before it can announce not found: one comparison for each of the 10 cards.'
  cite: ap-csp-ced
```
