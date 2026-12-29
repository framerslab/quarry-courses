---
id: "637bd708-b6ee-5bfb-aecd-0116e4d430af"
slug: find-the-serving
title: Find the serving on a food label
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/read-a-food-label/find-the-serving
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-serving-size
    publisher: U.S. Food and Drug Administration
    title: Serving Size on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/serving-size-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Size on the Nutrition Facts Label
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Information and The Percent Daily Value
---

# Find the serving on a food label

## In plain words

Picture a bag of crackers in a kitchen cupboard. On the back is a box headed Nutrition Facts. That box is the Nutrition Facts label, and its top holds the serving information: the serving size and the number of servings per container. [src:fda-serving-size]

A serving is one listed amount of the food. The serving size says how big that amount is, first in a household measure that suits the food, such as a cup, a slice or a piece, and then in grams. [src:fda-serving-size]

The letter g stands for grams. One package can hold more than one serving. The servings-per-container line counts them. [src:fda-serving-size] [src:fda-label-guide]

The serving size is the label's basis, meaning the amount its numbers describe. The nutrient amounts and calories on the label refer to that serving. [src:fda-label-guide]

Multiplying servings per container by the grams in one serving gives a nominal total: a weight worked out from the printed numbers, not weighed on a scale.

The short reading: the top of the label says how much one serving is and how many servings the package holds. Remember that servings per container is a count, serving size is an amount, and the serving size is not a recommendation of how much to eat or drink. [src:fda-serving-size]

To look up the meaning of these lines, read FDA's page on serving size. [src:fda-serving-size]

## Picture

```quarry-visual
caption: Read the two serving lines together
alt: The bag has four servings of 30 g. Four groups of 30 g add up to 120 g.
text: The bag has four servings of 30 g. Four groups of 30 g add up to 120 g.
drawing:
  kind: serving_label
  params:
    servings: 4
    count: 12
    food: crackers
    grams: 30
  alt: A cracker bag lists four servings per container. A green bracket marks Serving size and 12 crackers (30 g). Two loose crackers sit beside the bag.
```

![A cracker bag lists four servings per container. A green bracket marks Serving size and 12 crackers (30 g). Two loose crackers sit beside the bag.](./assets/diagrams/find-the-serving-picture-1.svg)

## Food labels

```quarry-labels
- id: crackers
  caption: Sample Crackers, fictional label
  alt: Four servings in the bag. One serving is 12 crackers, which weighs 30 g.
  text: Four servings in the bag. One serving is 12 crackers, which weighs 30 g.
  serving:
    value: "30"
    unit: g
  rows:
  - id: serving-mass
    label: Serving size by weight
    amount:
      value: "30"
      unit: g
  servings: "4"
```

## Why it works

The label divides the package into servings of one listed size. The servings-per-container line gives the count for the whole package. [src:fda-label-guide]

Four servings of 30 g each are four equal groups of 30 g, which is why multiplying the two lines gives the bag's nominal weight.

A serving gives the label's numbers a fixed basis. The nutrition information on the label is usually based on one serving, and some packages also show it for the whole package. [src:fda-serving-size]

Serving sizes are standardized to make similar foods easier to compare. [src:fda-label-guide]

By law they are based on the amount people typically eat or drink, not on how much they should. [src:fda-serving-size]

## The rule

Read the basis first. The serving size, given as a household measure and then in grams, is the amount the label's nutrient amounts and calories refer to. [src:fda-label-guide]

To find the nominal package weight, multiply servings per container by the grams in one serving, and keep the units: servings times grams per serving gives grams. The answer describes the printed numbers, and the serving size behind it is not a recommendation of how much to eat or drink. [src:fda-serving-size]

## How to do it

1. Find the Nutrition Facts label and look at its top, where the serving size and servings per container appear. [src:fda-serving-size]
2. Read servings per container and write the number with the word "servings".
3. Read the serving size. Note the household measure, then the grams that follow it. [src:fda-serving-size]
4. State the basis in one sentence, for example "The amounts on this label are for one serving of 30 g." If the label has two columns, one column is for one serving and the other is for the entire package. [src:fda-serving-size]
5. Multiply servings per container by grams per serving. Write the answer in grams and call it nominal.
6. Check by dividing the total by the number of servings. The result should match the printed serving size.
7. For a different amount, divide it by the serving size to see whether it is half a serving, one serving or more. [src:fda-label-guide]

## Worked example

```quarry-example
- id: nutrition/read-a-food-label/find-the-serving/nominal-bag-weight
  title: Find the nominal bag weight
  kind: package
  places: 0
  results:
  - label: crackers
    amount:
      value: "120"
      unit: g
  text: Multiply 4 servings by 30 g per serving. Divide 120 g by 4 to check. A 45 g pour is 45 divided by 30, or one and a half servings.
```

## The trap

The error to avoid is reading 30 g as the amount a person ought to eat. The serving size reflects the amount people typically eat or drink and is not a recommendation of how much anyone should. [src:fda-serving-size] A listed serving names the label's basis, so the 120 g bag holds four of those bases whatever amount anyone pours.

A second slip is swapping the two lines. The 4 is a count of servings with no weight unit, and the 30 g is a weight. Keep the unit beside each number so that servings times grams per serving ends in grams.

## Quick checks

```quarry-quick
- id: nutrition/read-a-food-label/find-the-serving/find-serving-qc-jar
  q: A fictional jar of Sample Bean Dip prints '6 servings per container' and 'Serving size 2 tbsp (15g)'. What amount do the label's numbers describe, and what nominal weight do the printed lines give for the jar?
  a: 'One serving of 2 tablespoons (15 g). The nominal jar weight is 6 × 15 g = 90 g. Check: 90 g ÷ 6 = 15 g.'
  why: The nutrient amounts and calories on a label refer to the serving size, and servings per container is the number of servings in the package [src:fda-label-guide]. Multiplying the two lines gives the total on the printed basis.
  cite: fda-label-guide
- id: nutrition/read-a-food-label/find-the-serving/find-serving-qc-half
  q: Someone pours 15 g from the Sample Crackers bag, which prints 4 servings of 30 g. How many servings of the label's basis is that, and does the label say whether 15 g is the right amount?
  a: "15 g ÷ 30 g = 0.5, so half a serving. Check: 0.5 × 30 g = 15 g. The label does not judge the amount, because the serving size is not a recommendation of how much to eat or drink [src:fda-serving-size]."
  why: The label lets a reader ask whether an amount is half a serving, one serving or more [src:fda-label-guide]. Serving sizes reflect what people typically eat or drink, not how much they should [src:fda-serving-size].
  cite: fda-label-guide
```
