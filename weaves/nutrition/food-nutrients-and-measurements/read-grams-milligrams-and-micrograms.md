---
id: "0266e67d-08e1-5107-8065-a89246b1bf4b"
slug: read-grams-milligrams-and-micrograms
title: Read grams, milligrams and micrograms
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-nutrients-and-measurements/read-grams-milligrams-and-micrograms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-label-serving
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label, Serving Information
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label#ServingInformation
    accessed: "2026-11-26"
    license: Public domain unless otherwise noted, per FDA Website Policies (https://www.fda.gov/about-fda/about-website/website-policies#linking)
    section: Serving Information, one-serving table
  - id: fda-label-units
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label, The Percent Daily Value (%DV)
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label#PercentDailyValue
    accessed: "2026-11-26"
    license: Public domain unless otherwise noted, per FDA Website Policies (https://www.fda.gov/about-fda/about-website/website-policies#linking)
    section: The Percent Daily Value
  - id: nist-metric-prefixes
    publisher: National Institute of Standards and Technology
    title: Metric (SI) Prefixes
    url: https://www.nist.gov/pml/owm/metric-si-prefixes
    accessed: "2026-11-26"
    section: SI prefixes table and Mass note
    license: Public information unless marked copyrighted (NIST website policy)
    attribution: National Institute of Standards and Technology
---

# Read grams, milligrams and micrograms

## In plain words

A shopper copies three rows from a fictional package onto a note. They write “Protein 5 g,” “Iron 1.25 mg” and “Vitamin D 3 mcg.” Each amount is for one serving of the food.

The units in the note are grams (g), milligrams (mg) and micrograms (mcg). Read each number with its unit. [src:fda-label-serving] [src:fda-label-units]

The FDA’s table for its sample U.S. Nutrition Facts label shows protein in g, iron in mg and vitamin D in mcg. In the one-serving column, each amount is for the quantity of food listed as the serving size. That is what “per serving” means here. [src:fda-label-serving]

Grams, milligrams and micrograms are units of mass. In SI notation, the Greek letter mu goes before g to mean micrograms. [src:nist-metric-prefixes]

To convert an amount is to write the same mass in another unit. Remember to keep the number, unit and “per serving” together in your note. Look up the operation on the arrow when you need to change units.

## Picture

```quarry-visual
caption: The fictional iron row gives the same mass per serving in each unit.
alt: The tiles read 0.00125 g, 1.25 mg and 1,250 mcg from left to right. At each step right multiply by 1,000. At each step left divide by 1,000.
drawing:
  kind: conversion_tiles
  params:
    values:
    - "0.00125 g"
    - "1.25 mg"
    - "1,250 mcg"
    factor: "1,000"
  alt: The tiles read 0.00125 g, 1.25 mg and 1,250 mcg from left to right. At each step right multiply by 1,000. At each step left divide by 1,000.
text: The tiles read 0.00125 g, 1.25 mg and 1,250 mcg from left to right. At each step right multiply by 1,000. At each step left divide by 1,000.
```

![The tiles read 0.00125 g, 1.25 mg and 1,250 mcg from left to right. At each step right multiply by 1,000. At each step left divide by 1,000.](./assets/diagrams/read-grams-milligrams-and-micrograms-picture-1.svg)

## Why it works

Think of a sheet of paper cut into four equal pieces. You can count one whole sheet or four quarters of a sheet. Both counts describe the same amount of paper. In the same way, it takes more micrograms than milligrams to describe a given mass of iron in one serving.

## The rule

There are exactly 1,000 mg in 1 g and 1,000 mcg in 1 mg. To move from g to mg or mg to mcg, multiply by 1,000 at each step. To move the other way, divide by 1,000 at each step. [src:nist-metric-prefixes]

Two steps multiply or divide by 1,000,000. Keep the amount tied to the same serving.

## How to do it

1. Copy the name on the row, the number and its unit. Write “per serving” beside the amount.
2. Find the starting unit and the unit you want in the picture. Follow the arrow for each step.
3. Multiply or divide as the arrow shows. Write the result with its new unit and “per serving.”
4. Follow the arrows back to the starting unit. Check that you get the original number.
5. Try the fictional Iron Row. Multiply 1.25 mg by 1,000 to write it as 1,250 mcg per serving. Divide 1.25 mg by 1,000 to write it as 0.00125 g per serving.
6. Check with parts of a milligram. One milligram gives 1,000 mcg, and a quarter milligram gives 250 mcg. They add to 1,250 mcg.

## The trap

Copying 1.25 mg as 1.25 mcg makes the recorded mass one thousandth of the original. When you switch from mg to mcg, the smaller unit takes a larger number to describe the same mass. If the number shrinks, check the arrow and use multiplication for that step.

## Quick checks

```quarry-quick
- id: nutrition/food-nutrients-and-measurements/read-grams-milligrams-and-micrograms/copy-iron-row-unit
  q: The fictional Iron Row shows 1.25 mg per serving. A shopper copies it as 1.25 mcg per serving. What should the note say if the shopper wants to copy the row as printed?
  a: "1.25 mg per serving."
  why: Copy the printed number and unit together. Changing only mg to mcg changes the mass.
  cite: fda-label-serving
- id: nutrition/food-nutrients-and-measurements/read-grams-milligrams-and-micrograms/vitamin-d-3-mcg
  q: A fictional vitamin D row shows 3 mcg per serving. Write that amount in mg and in g. How can you check the gram value in one step?
  a: "0.003 mg per serving and 0.000003 g per serving. Multiply 0.000003 by 1,000,000 to recover 3 mcg per serving."
  why: From mcg to mg, divide by 1,000 once. From mcg to g, divide by 1,000 twice. The one-step check multiplies by the two factors of 1,000 together.
  cite: nist-metric-prefixes
```
