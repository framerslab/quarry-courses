---
id: "14e9fa3a-59b0-596c-a7fc-ba39ce103535"
slug: read-the-calories-line
title: Read the Calories line
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/calories-and-nutrient-classes/read-the-calories-line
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
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: Sample Label for Frozen Lasagna; 1. Serving Information; 2. Calories; 3. Nutrients; 4. The Percent Daily Value (%DV)
  - id: fda-calories
    publisher: U.S. Food and Drug Administration
    title: Calories on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/calories-nutrition-facts-label
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: What Are Calories?; Calories Go Big; Make Calories Work for You; Size Matters
  - id: hawaii-nutrients
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Chapter 1, Introduction'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/1-introduction/
    accessed: "2026-12-02"
    license: CC BY 4.0. See https://creativecommons.org/licenses/by/4.0/
    section: What are Nutrients?; Macronutrients; Water; Micronutrients
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY 4.0'
---

# Read the Calories line

## In plain words

The FDA’s guide to the Nutrition Facts label uses a sample label for a frozen lasagna as its example throughout. [src:fda-label-guide] Near the top of that label is the Calories line, and it reads 280. [src:fda-label-guide]

On a label, **Calories** is the total energy from all sources in one serving of the food or drink. [src:fda-calories] The sources are carbohydrate, fat, protein and alcohol. [src:fda-calories] The Calories number is printed in large, bold type. [src:fda-calories]

On a label like the sample, the Calories number belongs to one serving. [src:fda-label-guide] Some packages carry a dual-column label instead, with a second column for the whole package or for one unit. [src:fda-label-guide] The serving size line above the Calories says how much food one serving is. [src:fda-label-guide] On the sample label one serving of lasagna is 1 cup, so the label says that 1 cup of this lasagna supplies 280 calories. [src:fda-label-guide]

The textbook Human Nutrition also writes this energy unit as the **kilocalorie**, or **kcal**. [src:hawaii-nutrients] The Calorie printed on a food label is the same amount of energy as one kilocalorie. [src:hawaii-nutrients]

## Picture

```quarry-visual
caption: Calories for 1, 2 and 4 servings of the FDA’s sample lasagna
alt: A table for the FDA’s sample lasagna label. One serving is 1 cup and 280 calories. Two servings are 2 cups and 560 calories. The whole package is four servings and 1,120 calories.
text: A table for the FDA’s sample lasagna label. One serving is 1 cup and 280 calories. Two servings are 2 cups and 560 calories. The whole package is four servings and 1,120 calories. [src:fda-label-guide]
drawing:
  kind: value_rows
  params:
    headings:
    - Servings
    - Lasagna
    - Calories
    rows:
    - - "1"
      - "1 cup"
      - "280"
    - - "2"
      - "2 cups"
      - "560"
    - - "4"
      - Whole package
      - "1,120"
    focus:
    - 1
  alt: A table for the FDA’s sample lasagna label. One serving is 1 cup and 280 calories. Two servings are 2 cups and 560 calories. The whole package is four servings and 1,120 calories.
```

![A table for the FDA’s sample lasagna label. One serving is 1 cup and 280 calories. Two servings are 2 cups and 560 calories. The whole package is four servings and 1,120 calories.](./assets/diagrams/read-the-calories-line-picture-1.svg)

## Why it works

The FDA’s guide works the sample label both ways. Two cups of the lasagna are two servings, and the guide doubles the calories to 560. [src:fda-label-guide] The whole package holds 4 servings, and the guide gives 1,120 calories for it. [src:fda-label-guide]

Two servings of a food supply two times the calories of one serving. [src:fda-label-guide] This is the scaling from the earlier lesson on portions, with calories in place of sodium.

## The rule

Read the serving size first, then the Calories number in the per-serving column. That number is the energy in one serving. [src:fda-label-guide] A dual-column label also prints Calories per package or per unit. [src:fda-label-guide]

For another amount of the food, count how many servings it is. Multiply the per-serving Calories by that number of servings. [src:fda-label-guide] The answer is in calories.

## How to do it

1. Find the serving size near the top of the label. On the sample label it is 1 cup. [src:fda-label-guide]
2. Find the Calories line. On the sample label it reads 280. [src:fda-label-guide]
3. Count the servings in the amount of food. Two cups of the lasagna are 2 servings. [src:fda-label-guide]
4. Multiply the printed Calories by the number of servings. For 2 servings of the lasagna, 280 × 2 = 560 calories. [src:fda-label-guide]

## The trap

On the sample label, the Calories number is for one serving. [src:fda-label-guide] One package of food may hold more than one serving. [src:fda-calories] The sample package holds 4 servings, so the whole package is 1,120 calories and not 280. [src:fda-label-guide] A second trap sits on the front of a package. The FDA notes that fat-free and no added sugars do not mean calorie-free. [src:fda-calories]

## Quick checks

```quarry-quick
- id: nutrition/calories-and-nutrient-classes/read-the-calories-line/half-serving
  q: The FDA’s sample lasagna label lists 280 calories for a serving of 1 cup. How many calories are in half a cup?
  a: "140 calories."
  why: Half a cup is half a serving. Half of 280 calories is 140 calories.
  cite: fda-label-guide
- id: nutrition/calories-and-nutrient-classes/read-the-calories-line/three-servings
  q: The same label lists 280 calories for one serving. How many calories are in 3 servings?
  a: "840 calories."
  why: "280 calories × 3 = 840 calories."
  cite: fda-label-guide
```
