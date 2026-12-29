---
id: "952fa516-0a2a-5235-8623-e665efe63410"
slug: distinguish-food-from-nutrient
title: Distinguish a food from a nutrient
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-nutrients-and-measurements/distinguish-food-from-nutrient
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
    license: Original NIDDK text under the site's copyright-free default, subject to its listed exceptions (https://www.niddk.nih.gov/copyright)
    section: Why is digestion important?
  - id: fda-label
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-11-26"
    license: Public domain unless otherwise noted under the FDA website policy (https://www.fda.gov/about-fda/about-website/website-policies#linking)
    section: Overview and Serving Information
---

# Distinguish a food from a nutrient

## In plain words

A shopper turns over an oat cup. The front says **Cinnamon Oat Cup**, and the back shows rows with names and amounts. In this fictional example, Cinnamon Oat Cup is the **food**, the item the shopper picked up. **Protein** and **iron** are **nutrients**, parts of the food that the label gives amounts for. [src:niddk-digestion] [src:fda-label]

A label excerpt shows part of a label. In this excerpt, the **serving size** tells you how much food the nutrient amounts describe. **Per serving** means for that amount of food. [src:fda-label]

In this excerpt, **g** means grams and **mg** means milligrams. These are the **units** for the listed amounts. Remember the food name and look up how much of each nutrient the label lists for one serving. [src:fda-label]

## Picture

```quarry-visual
caption: The food name is on the front. The nutrient amounts are on the back.
alt: The front of a fictional Cinnamon Oat Cup sits beside a label excerpt. Its serving is 50 g, with 5 g of protein and 2 mg of iron per serving.
drawing:
  kind: food_excerpt
  params:
    name: Cinnamon Oat Cup
    serving: "50 g"
    rows:
    - - Protein
      - "5 g"
    - - Iron
      - "2 mg"
  alt: The front of a fictional Cinnamon Oat Cup sits beside a label excerpt. Its serving is 50 g, with 5 g of protein and 2 mg of iron per serving.
text: The front of a fictional Cinnamon Oat Cup sits beside a label excerpt. Its serving is 50 g, with 5 g of protein and 2 mg of iron per serving.
```

![The front of a fictional Cinnamon Oat Cup sits beside a label excerpt. Its serving is 50 g, with 5 g of protein and 2 mg of iron per serving.](./assets/diagrams/distinguish-food-from-nutrient-picture-1.svg)

## Food labels

```quarry-labels
- id: oat-cup
  caption: Cinnamon Oat Cup label
  alt: One 50 g serving lists 5 g protein and 2 mg iron.
  text: Fictional example.
  serving:
    value: "50"
    unit: g
  rows:
  - id: protein
    label: Protein
    amount:
      value: "5"
      unit: g
  - id: iron
    label: Iron
    amount:
      value: "2"
      unit: mg
```

## Why it works

The body gets nutrients from food and can use them. Protein and carbohydrate are examples of nutrients. [src:niddk-digestion]

A U.S. Nutrition Facts label gives nutrient information for a particular food. In the FDA’s sample label, the **Total Carbohydrate** row gives the total amount of carbohydrate. **Calcium** and **Iron** each have their own row. [src:fda-label]

## The rule

Use the front of these packages to answer **What food is this?** Use the label excerpt to answer **How much of each listed nutrient is in one serving?** [src:fda-label]

## How to do it

1. Copy the food name from the front of the package.
2. Find the serving size on the label excerpt.
3. Read across each nutrient row to match its name to its amount and unit. If you write the amounts down, keep the serving size with them. [src:fda-label]
4. Try that on the fictional Cinnamon Oat Cup. The front names the food. The rows for one 50 g serving give 5 g protein and 2 mg iron.
5. Check by reading the numbers back the other way. The 5 g line names protein, and the 2 mg line names iron. Both are for the same 50 g of food.

## The trap

If you write **Iron** as the food name, check the package front. The name there is **Cinnamon Oat Cup**. A 50 g serving is 50 g of the food. The two rows give only the protein and iron amounts for that serving. [src:fda-label]

## Quick checks

```quarry-quick
- id: nutrition/food-nutrients-and-measurements/distinguish-food-from-nutrient/oat-cup-correct-the-food-name
  q: A shopper writes Iron as the food name for the 50 g serving in the picture. What food name should they write, and what does the Iron row report?
  a: The food is Cinnamon Oat Cup. The Iron row reports 2 mg of iron per 50 g serving.
  why: Cinnamon Oat Cup is on the package front. Iron and 2 mg share one row under the 50 g serving size.
  cite: fda-label
- id: nutrition/food-nutrients-and-measurements/distinguish-food-from-nutrient/bean-and-barley-soup-transfer
  q: A fictional package says Bean and Barley Soup on the front. Its label excerpt shows a 200 g serving, Total Carbohydrate 16 g and Calcium 60 mg. Name the food and both listed nutrients. Give each nutrient's amount per serving.
  a: The food is Bean and Barley Soup. For one 200 g serving, the two listed nutrients are total carbohydrate (16 g per serving) and calcium (60 mg per serving).
  why: Bean and Barley Soup is the name on the front. The two rows pair Total Carbohydrate with 16 g and Calcium with 60 mg for the same 200 g serving.
  cite: fda-label
```
