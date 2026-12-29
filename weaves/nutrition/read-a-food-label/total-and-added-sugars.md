---
id: "96171a85-c90f-5293-9953-074b4ae682b2"
slug: total-and-added-sugars
title: Read the two sugars lines together
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/read-a-food-label/total-and-added-sugars
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-added-sugars
    publisher: U.S. Food and Drug Administration
    title: Added Sugars on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/added-sugars-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: How are Added Sugars Listed on the Nutrition Facts Label?
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Information and The Percent Daily Value
---

# Read the two sugars lines together

## In plain words

Imagine a cup holding five pencils, including two blue ones. The two blue pencils are already part of the five.

For a food made with several ingredients, use a U.S. Nutrition Facts label that lists both sugars amounts in grams. Look up **Serving size**. It tells you how much food counts as one **serving**. The **g** on the sugars lines stands for grams, the unit used to give the amounts of sugars. [src:fda-added-sugars] [src:fda-label-guide]

**Total Sugars** gives the whole amount of sugars shown for that serving. The line that starts with **Includes** gives the amount of **added sugars** shown. Table sugar stirred into the food as it’s made is one example of added sugars. In this lesson, **other sugars** means the rest of the total. [src:fda-added-sugars] [src:fda-label-guide]

In the fictional label below, one serving has 11 g of sugars altogether, including 4 g of added sugars. Remember the word **includes**. It tells you the 4 g is already counted in the 11 g. [src:fda-added-sugars]

## Picture

```quarry-visual
caption: Added sugars fit inside total sugars
alt: Imagine eleven squares for the total. Four are shaded for added sugars. Seven unshaded squares show the remaining sugars in the example.
text: Imagine eleven squares for the total. Four are shaded for added sugars. Seven unshaded squares show the remaining sugars in the example.
drawing:
  kind: included_sugars
  params:
    added_g: 4
    other_g: 7
  alt: The label gives 11 g total sugars and marks the indented Includes 4 g Added Sugars line. One strip below has eleven cells, with four filled and seven open.
```

![The label gives 11 g total sugars and marks the indented Includes 4 g Added Sugars line. One strip below has eleven cells, with four filled and seven open.](./assets/diagrams/total-and-added-sugars-picture-1.svg)

## Food labels

```quarry-labels
- id: bar
  caption: Fictional fruit-and-oat bar label
  alt: One 30 g serving lists 11 g total sugars, including 4 g added sugars.
  text: One 30 g serving lists 11 g total sugars, including 4 g added sugars.
  serving:
    value: "30"
    unit: g
  rows:
  - id: total-sugars
    label: Total Sugars
    amount:
      value: "11"
      unit: g
  - id: added-sugars
    label: Includes Added Sugars
    amount:
      value: "4"
      unit: g
    includedIn: total-sugars
```

## Why it works

Picture a fruit-and-oat bar made with table sugar. The Total Sugars line counts the sugars already present in the fruit and the sugar stirred in during preparation. Taking the printed added amount away from the printed total gives the grams of other sugars implied by those numbers. [src:fda-added-sugars]

## The rule

When both lines give grams for one serving, subtract the printed added sugars from the printed total sugars. The difference is the grams of other sugars per serving implied by the label. [src:fda-added-sugars] [src:fda-label-guide]

## How to do it

1. Find **Serving size** and use the amounts for one serving on both lines.
2. Read the whole amount on the **Total Sugars** line.
3. Read the added amount on the line that starts with **Includes**.
4. Subtract the added amount from the whole. Give the result in grams per serving. [src:fda-added-sugars] [src:fda-label-guide]

## Worked example

```quarry-example
- id: nutrition/read-a-food-label/total-and-added-sugars/other-sugars
  title: Read a fictional sugars label
  kind: difference
  places: 0
  results:
  - label: bar
    amount:
      value: "7"
      unit: g
    row: added-sugars
  text: The included 4 g already counts toward the 11 g total. [src:fda-added-sugars] Subtract 4 g from 11 g. Check by putting the 4 g and 7 g back together.
```

## The trap

Adding 11 g and 4 g gives 15 g, the wrong total. That’s **double-counting**, which means counting the same amount twice. The 4 g was already counted in the 11 g per serving. [src:fda-added-sugars] [src:fda-label-guide]

## Quick checks

```quarry-quick
- id: nutrition/read-a-food-label/total-and-added-sugars/includes-means-part
  q: Which line already counts the grams shown on the line that starts with Includes?
  a: The Total Sugars line.
  why: The word “includes” tells you the added sugars are part of the total. [src:fda-added-sugars]
  cite: fda-added-sugars
- id: nutrition/read-a-food-label/total-and-added-sugars/mixed-fruit-oats-transfer
  q: A fictional fruit-and-oat mix lists “Total Sugars 14 g” and “Includes 5 g Added Sugars” for one serving. How many grams of total sugars, added sugars and other sugars are in that serving?
  a: 'Per serving: 14 g total sugars, 5 g added sugars and 9 g other sugars.'
  why: The 5 g is already part of the 14 g, so the other sugars are 14 g − 5 g = 9 g. [src:fda-added-sugars]
  cite: fda-added-sugars
```
