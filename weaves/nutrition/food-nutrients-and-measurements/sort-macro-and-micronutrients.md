---
id: a14408b8-29c2-5940-ac65-8ec65da81cdb
slug: sort-macro-and-micronutrients
title: Sort macro- and micronutrients
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-nutrients-and-measurements/sort-macro-and-micronutrients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: niddk-digestion
    publisher: National Institute of Diabetes and Digestive and Kidney Diseases
    title: Your Digestive System & How it Works
    url: https://www.niddk.nih.gov/health-information/digestive-diseases/digestive-system-how-it-works#whyis
    accessed: "2026-11-26"
    license: Most NIDDK site information is copyright-free, subject to exceptions. See https://www.niddk.nih.gov/copyright
    section: Why is digestion important?
  - id: fda-label
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label#ServingInformation
    accessed: "2026-11-26"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: Overview and Serving Information
  - id: fdc-foundation
    publisher: USDA Agricultural Research Service, FoodData Central
    title: FoodData Central Foundation Foods Documentation
    url: https://fdc.nal.usda.gov/Foundation_Foods_Documentation/
    accessed: "2026-11-26"
    license: CC0 1.0 for FDC data. Documentation cited for classification facts. See https://fdc.nal.usda.gov/api-guide/#bkmk-6
    section: Nutrient Data and Weights
---

# Sort macro- and micronutrients

## In plain words

At the kitchen counter, Maya copies selected lines from the Nutrition Facts label on a fictional cereal box onto two sets of note cards. She writes one nutrient name per card. The cereal is the food. Food and drink supply nutrients, substances your body needs to function. [src:niddk-digestion]

Maya sorts carbohydrate, fat and protein together. USDA lists each as a macronutrient. Its documentation lists vitamin D under Vitamins and calcium under Minerals. [src:fdc-foundation]

Maya calls her first column **Macronutrients**. In this card sort, she uses **Micronutrients** as the heading for cards for vitamins or minerals.

## Picture

```quarry-visual
caption: Sort the fictional cards by nutrient type.
alt: Three cards under Macronutrients read Carbohydrate, Fat and Protein. The Micronutrients column shows Vitamin D and Calcium.
drawing:
  kind: value_rows
  params:
    headings:
    - Macronutrients
    - Micronutrients
    rows:
    - - Carbohydrate
      - Vitamin D
    - - Fat
      - Calcium
    - - Protein
      - ""
    focus: []
  alt: Three cards under Macronutrients read Carbohydrate, Fat and Protein. The Micronutrients column shows Vitamin D and Calcium.
text: Three cards under Macronutrients read Carbohydrate, Fat and Protein. The Micronutrients column shows Vitamin D and Calcium.
```

![Three cards under Macronutrients read Carbohydrate, Fat and Protein. The Micronutrients column shows Vitamin D and Calcium.](./assets/diagrams/sort-macro-and-micronutrients-picture-1.svg)

## Why it works

On the sample Nutrition Facts label, find the nutrient name and the amount per serving. The unit shows how that amount is measured. Maya copies the name calcium because that is the word she can look up under minerals. [src:fda-label] [src:fdc-foundation]

## The rule

Put carbohydrate, fat and protein under Macronutrients. [src:fdc-foundation]

For this exercise, put the cards for vitamins or minerals under Micronutrients.

## How to do it

1. Write **Macronutrients** and **Micronutrients** above two spaces.
2. Read the nutrient name on each card. When you are unsure of its type, look for the name in the USDA table. [src:fdc-foundation]
3. Place the cards for macronutrients under Macronutrients. Place the cards for vitamins and minerals under Micronutrients.
4. Match each name to the starting cards. Count the cards in each group to check that the two counts add up to the starting total.
5. Try the sort with Maya’s cereal cards. Put carbohydrate, fat and protein in the first column. Vitamin D and calcium go in the second column. USDA lists vitamin D under Vitamins and calcium under Minerals. [src:fdc-foundation]
6. Check that every card is present once. The first column has three cards and the second has two. That accounts for all five starting cards.

## The trap

On the FDA’s sample label, the printed number for calcium is larger than the one for total fat. Calcium is listed in milligrams and total fat in grams. For the card sort, cover the number and its unit and read the nutrient name again. Calcium belongs with the minerals. [src:fda-label] [src:fdc-foundation]

## Quick checks

```quarry-quick
- id: nutrition/food-nutrients-and-measurements/sort-macro-and-micronutrients/calcium-largest-number
  q: On a fictional cereal label, calcium has the biggest printed number. Which column gets the calcium card?
  a: Put calcium in the Micronutrients column, following the card-sort rule for minerals.
  why: The USDA documentation lists calcium under Minerals. The size of the numeral on the label does not affect the sort.
  cite: fdc-foundation
- id: nutrition/food-nutrients-and-measurements/sort-macro-and-micronutrients/soup-card-transfer
  q: Two fictional soup cards read fat and vitamin C. The vitamin C card is marked vitamin. Sort them into the two groups and explain where vitamin C goes.
  a: Fat goes under Macronutrients. Put the vitamin C card under Micronutrients because the card already says vitamin.
  why: This exercise groups cards for vitamins or minerals in the same column. USDA lists fat as a macronutrient.
  cite: fdc-foundation
```
