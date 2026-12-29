---
id: "13ef3219-3d31-509d-b21f-fdb0369df517"
slug: read-percent-daily-value
title: Read percent Daily Value
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/read-a-food-label/read-percent-daily-value
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-percent-dv
    publisher: U.S. Food and Drug Administration
    title: The Lows and Highs of Percent Daily Value on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/lows-and-highs-percent-daily-value-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: The Lows and Highs of Percent Daily Value
  - id: fda-daily-value
    publisher: U.S. Food and Drug Administration
    title: Daily Value on the Nutrition and Supplement Facts Labels
    url: https://www.fda.gov/food/nutrition-facts-label/daily-value-nutrition-and-supplement-facts-labels
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Daily Value on the Nutrition and Supplement Facts Labels, Sodium row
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

# Read percent Daily Value

## In plain words

Imagine a phone battery at 22%. If you split the full charge into 100 equal parts, 22 parts would be filled. To read any percent, first ask what counts as 100%.

On a U.S. Nutrition Facts label, the serving size tells you how much food counts as one serving. [src:fda-serving-size]

The Daily Value (DV) is the label’s daily reference amount for a nutrient. [src:fda-daily-value]

The label lists amounts for nutrients such as sodium. The per-serving Percent Daily Value (%DV) gives the share of the Daily Value in one serving. [src:fda-percent-dv]

Read “Sodium 22% DV” as “One serving contains 22 out of 100 equal parts of the sodium Daily Value.” Remember to read the nutrient name and serving size with the percent. To find the amount that counts as 100%, look up the nutrient in the FDA’s Daily Values table. [src:fda-daily-value]

## Picture

```quarry-visual
caption: Read both percentages on the same scale
alt: Panel A shows 4% DV and panel B shows 22% DV. Both percentages use the FDA sodium Daily Value of 2,300 mg.
text: Panel A shows 4% DV and panel B shows 22% DV. Both percentages use the FDA sodium Daily Value of 2,300 mg. [src:fda-daily-value]
drawing:
  kind: daily_value_tracks
  params:
    serving_g: 30
    rows:
    - - 90
      - 4
    - - 510
      - 22
  alt: Two sodium rows share a 30 g serving size. A shows 90 mg and 4% DV with a short fill. B shows 510 mg and 22% DV with a fill just under a quarter of the same track.
```

![Two sodium rows share a 30 g serving size. A shows 90 mg and 4% DV with a short fill. B shows 510 mg and 22% DV with a fill just under a quarter of the same track.](./assets/diagrams/read-percent-daily-value-picture-1.svg)

## Food labels

```quarry-labels
- id: a
  caption: Fictional label A
  alt: A 30 g serving lists 90 mg sodium and 4% Daily Value.
  text: A 30 g serving lists 90 mg sodium and 4% Daily Value.
  serving:
    value: "30"
    unit: g
  rows:
  - id: sodium
    label: Sodium
    amount:
      value: "90"
      unit: mg
  - id: sodium-dv
    label: Sodium Daily Value
    amount:
      value: "4"
      unit: '%'
- id: b
  caption: Fictional label B
  alt: A 30 g serving lists 510 mg sodium and 22% Daily Value.
  text: A 30 g serving lists 510 mg sodium and 22% Daily Value.
  serving:
    value: "30"
    unit: g
  rows:
  - id: sodium
    label: Sodium
    amount:
      value: "510"
      unit: mg
  - id: sodium-dv
    label: Sodium Daily Value
    amount:
      value: "22"
      unit: '%'
```

## Why it works

To express an amount as a percent, you need a whole to compare it with. For %DV, the whole is the Daily Value for the same nutrient. That reference is the denominator, the number you divide by. [src:fda-daily-value]

Use the same units for both amounts. To calculate the share as a percentage, divide the nutrient amount in one serving by its Daily Value, then multiply by 100. Both sodium bars use the same denominator, so they show shares on the same scale. [src:fda-daily-value]

## The rule

In the FDA’s general guide, 5% DV or less is low and 20% DV or more is high. Both cutoffs are included. A value between them falls into neither of those two ranges. Apply the guide to the named nutrient in one serving. [src:fda-percent-dv]

## How to do it

1. Find the serving size. “Per serving” means for one portion of that size. [src:fda-serving-size]
2. Find the row for the nutrient. If the row shows a %DV, read the per-serving value. [src:fda-percent-dv]
3. Use the FDA’s cutoffs to see whether the printed %DV is low, high, or between the two ranges for that nutrient per serving. [src:fda-percent-dv]
4. To compare %DVs across two labels, use the same nutrient and make sure the serving sizes match. [src:fda-percent-dv]

## Worked example

```quarry-example
- id: nutrition/read-a-food-label/read-percent-daily-value/printed-sodium-amounts
  title: Read the two panels at their printed weight
  kind: scale
  places: 0
  results:
  - label: a
    amount:
      value: "90"
      unit: mg
    row: sodium
  - label: b
    amount:
      value: "510"
      unit: mg
    row: sodium
  text: Use the FDA sodium Daily Value of 2,300 mg. [src:fda-daily-value] Divide the printed 90 mg and 510 mg by that amount and multiply by 100 to get about 3.9% and 22.2%. Round to a whole percent for 4% and 22%. [src:fda-rounding] The FDA guide classifies 4% DV as low and 22% DV as high for sodium in these servings. [src:fda-percent-dv]
  portion:
    value: "30"
    unit: g
```

## The trap

When you see 22% DV on the sodium row, ask what 100% stands for. Here the whole is the sodium Daily Value of 2,300 mg. [src:fda-daily-value]

A percent by food weight would use the weight of the food as its whole. In these fictional panels that serving weight is 30 g.

## Quick checks

```quarry-quick
- id: nutrition/read-a-food-label/read-percent-daily-value/sodium-guide-endpoints
  q: Two fictional sodium rows show exactly 5% DV and exactly 20% DV per serving. How does the FDA guide classify them?
  a: "5% DV is low and 20% DV is high for sodium per serving. [src:fda-percent-dv]"
  why: The low range includes 5% DV and the high range includes 20% DV. [src:fda-percent-dv]
  cite: fda-percent-dv
- id: nutrition/read-a-food-label/read-percent-daily-value/sodium-different-servings
  q: Fictional Panel C shows sodium at 12% DV per 30 g serving. Fictional Panel D shows sodium at 24% DV per 60 g serving. What does D’s 24% describe? Do the printed percentages describe equal portions of food?
  a: One 60 g serving of D contains 24% of the sodium Daily Value. The portions are different sizes, 30 g for C and 60 g for D. [src:fda-percent-dv]
  why: Each printed %DV refers to the amount of sodium in one serving of that food. [src:fda-percent-dv]
  cite: fda-percent-dv
```
