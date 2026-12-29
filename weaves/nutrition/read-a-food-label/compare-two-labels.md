---
id: dbc37ccc-8530-574c-8354-9e4f23bcfd2a
slug: compare-two-labels
title: Compare two labels on the same basis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/read-a-food-label/compare-two-labels
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Information and The Percent Daily Value
  - id: fda-serving-size
    publisher: U.S. Food and Drug Administration
    title: Serving Size on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/serving-size-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Size on the Nutrition Facts Label
  - id: fda-rounding
    publisher: U.S. Food and Drug Administration
    title: Guide for Developing and Using Data Bases for Nutrition Labeling
    url: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/guidance-industry-guide-developing-and-using-data-bases-nutrition-labeling
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Round the values according to FDA rounding rules
---

# Compare two labels on the same basis

## In plain words

Imagine two bags of rice with different weights and prices. To compare prices, work out what the same weight of rice would cost from each bag. Use that idea to compare the amount of sodium in two foods.

On a U.S. Nutrition Facts label, look near the top for the serving size. For this comparison, use labels that show the serving weight in grams (g). Nutrient amounts usually refer to one serving, and some labels also give amounts for the whole package. Find the sodium amount in milligrams (mg). [src:fda-serving-size] [src:fda-label-guide]

On fictional label A, “180 mg sodium per 30 g” means 180 mg of sodium for each 30 g of food. The basis is the food weight the sodium number refers to. An estimate is an approximate amount, worked out here from the printed numbers.

Which fictional food has more estimated sodium in 60 g of food? Look up two numbers on each label, the weight of one serving and the sodium amount for that serving. Remember to compare both foods at the same weight.

## Picture

```quarry-visual
caption: Compare the same food weight
alt: At 60 g, the estimates are 360 mg of sodium for A and 240 mg for B. The printed servings weigh 30 g and 55 g, respectively.
text: At 60 g, the estimates are 360 mg of sodium for A and 240 mg for B. The printed servings weigh 30 g and 55 g, respectively.
drawing:
  kind: equal_portion_labels
  params:
    panels:
    - - 30
      - 180
    - - 55
      - 220
    portion_g: 60
  alt: A lists 180 mg sodium per 30 g and B lists 220 mg per 55 g. At the same 60 g portion, the estimates beneath them are about 360 mg for A and 240 mg for B.
```

![A lists 180 mg sodium per 30 g and B lists 220 mg per 55 g. At the same 60 g portion, the estimates beneath them are about 360 mg for A and 240 mg for B.](./assets/diagrams/compare-two-labels-picture-1.svg)

## Food labels

```quarry-labels
- id: a
  caption: Fictional label A
  alt: One 30 g serving lists 180 mg of sodium.
  text: One 30 g serving lists 180 mg of sodium.
  serving:
    value: "30"
    unit: g
  rows:
  - id: sodium
    label: Sodium
    amount:
      value: "180"
      unit: mg
- id: b
  caption: Fictional label B
  alt: One 55 g serving lists 220 mg of sodium.
  text: One 55 g serving lists 220 mg of sodium.
  serving:
    value: "55"
    unit: g
  rows:
  - id: sodium
    label: Sodium
    amount:
      value: "220"
      unit: mg
```

## Why it works

Two servings of the same food weigh twice as much as one serving. To estimate sodium for two servings, double the milligrams listed for one serving. [src:fda-serving-size]

Scaling means multiplying the food weight and its sodium amount by the same number. The calculation assumes the same amount of sodium for each gram of a given food. You can also find the sodium amount for 1 g first, then multiply it by the number of grams you want.

## The rule

Divide the food weight you want by the weight of one printed serving. That tells you how many servings, including any part of a serving, fit in that weight. Multiply the printed sodium amount by that number.

Use grams for both food weights and milligrams for sodium. Rounding means replacing a number with a nearby value. If a number was rounded before printing, the estimate uses that rounded value.

## How to do it

1. On each label, find the serving weight in grams and the sodium amount in milligrams for that same serving. [src:fda-label-guide] If the label also gives sodium for the whole package, use the per-serving number. [src:fda-serving-size]
2. Pick one food weight for both labels. Use 60 g here.
3. For each food, divide 60 g by its serving weight and multiply the result by its printed sodium amount.
4. Compare the estimates. Report the milligrams of sodium per 60 g of food for each label.

## Worked example

```quarry-example
- id: nutrition/read-a-food-label/compare-two-labels/equal-weight-sodium
  title: Compare sodium at 60 g
  kind: scale
  places: 0
  results:
  - label: a
    amount:
      value: "360"
      unit: mg
    row: sodium
  - label: b
    amount:
      value: "240"
      unit: mg
    row: sodium
  text: A lists 6 mg per gram and B lists 4 mg per gram. Multiply each by 60 g. B lists more sodium per printed serving and less at equal weight. FDA guidance provides for rounding the printed sodium amounts, so each scaled result is an estimate. [src:fda-rounding]
  portion:
    value: "60"
    unit: g
```

## The trap

B lists more sodium per printed serving. That serving weighs 55 g, while A’s weighs 30 g. At 60 g each, B has the lower sodium estimate. Name the nutrient and the food weight when you report which amount is higher or lower.

## Quick checks

```quarry-quick
- id: nutrition/read-a-food-label/compare-two-labels/compare-printed-sodium
  q: Which fictional label lists more sodium per printed serving? Give both sodium amounts and serving weights.
  a: B lists more sodium per printed serving. B lists 220 mg per 55 g and A lists 180 mg per 30 g.
  why: B’s 220 mg is greater than A’s 180 mg. Those amounts are for the two different printed servings, 55 g for B and 30 g for A.
  cite: fda-serving-size
- id: nutrition/read-a-food-label/compare-two-labels/compare-sodium-at-80-g
  q: Fictional label C lists 140 mg sodium per 40 g of food. Fictional label D lists 240 mg sodium per 60 g of food. Estimate the sodium in 80 g of each food. Which has more sodium on that basis?
  a: D has more estimated sodium per 80 g of food. C has about 280 mg of sodium and D has about 320 mg of sodium, each per 80 g of food.
  why: For C, multiply 140 mg by (80 g ÷ 40 g) to get 280 mg. For D, multiply 240 mg by (80 g ÷ 60 g) to get 320 mg. Both results are for 80 g of food.
  cite: fda-label-guide
```
