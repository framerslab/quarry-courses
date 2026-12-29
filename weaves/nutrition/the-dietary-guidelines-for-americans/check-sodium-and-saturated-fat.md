---
id: "09017288-89af-5d75-b94d-69d7db94742e"
slug: check-sodium-and-saturated-fat
title: Check sodium and saturated fat
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/the-dietary-guidelines-for-americans/check-sodium-and-saturated-fat
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: dga-2025
    publisher: U.S. Department of Health and Human Services and U.S. Department of Agriculture
    title: Dietary Guidelines for Americans, 2025–2030
    url: https://realfood.gov/documents/DGA.pdf
    accessed: "2026-12-05"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Eat the Right Amount for You; Prioritize Protein Foods at Every Meal; Consume Dairy; Eat Vegetables & Fruits Throughout the Day; Incorporate Healthy Fats; Focus on Whole Grains; Limit Highly Processed Foods, Added Sugars, & Refined Carbohydrates; Added Sugars; Sodium
  - id: dga-2020
    publisher: U.S. Department of Agriculture and U.S. Department of Health and Human Services
    title: Dietary Guidelines for Americans, 2020–2025
    url: https://www.dietaryguidelines.gov/sites/default/files/2021-03/Dietary_Guidelines_for_Americans-2020-2025.pdf
    accessed: "2026-12-05"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Executive Summary; Guideline 4 (the limits)
  - id: usda-fnic
    publisher: USDA National Agricultural Library, Food and Nutrition Information Center
    title: Food and Nutrition Information Center (FNIC)
    url: https://www.nal.usda.gov/programs/fnic
    accessed: "2026-12-05"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: How many calories are in one gram of fat, carbohydrate, or protein?
---

# Check sodium and saturated fat

## In plain words

The 2025–2030 edition says the general population, ages 14 and above, should consume less than 2,300 milligrams of sodium a day. [src:dga-2025] For children it gives less than 1,200 milligrams a day at ages 1 to 3, less than 1,500 at ages 4 to 8 and less than 1,800 at ages 9 to 13. [src:dga-2025]

It says saturated fat should in general not exceed 10 percent of total daily calories. [src:dga-2025] At 2,000 calories a day, 10 percent is 200 calories. [src:dga-2025] Fat supplies 9 calories per gram, so 200 ÷ 9 is about 22 grams of saturated fat. [src:usda-fnic]

## Picture

```quarry-visual
caption: Daily sodium limits by age
alt: A table in two columns, age and sodium limit, with four rows.
text: 'A table of the edition’s daily sodium limits: less than 1,200 milligrams at ages 1 to 3, 1,500 at ages 4 to 8, 1,800 at ages 9 to 13 and 2,300 from age 14. [src:dga-2025]'
drawing:
  kind: value_rows
  params:
    headings:
    - Age
    - Less than, mg
    rows:
    - - "1 to 3"
      - "1,200"
    - - "4 to 8"
      - "1,500"
    - - "9 to 13"
      - "1,800"
    - - "14 and up"
      - "2,300"
    focus: []
  alt: A table in two columns, age and sodium limit, with four rows.
```

![A table in two columns, age and sodium limit, with four rows.](./assets/diagrams/check-sodium-and-saturated-fat-picture-1.svg)

## Why it works

The edition says highly processed foods that are high in sodium should be avoided. [src:dga-2025] The 2020–2025 edition also set sodium at less than 2,300 milligrams a day, and less for children younger than 14, and saturated fat at less than 10 percent of calories a day from age 2. [src:dga-2020]

## The rule

For a made-up day, compare its sodium with the edition’s limit for the age given. [src:dga-2025] For saturated fat, take 10 percent of the day’s calories and divide by 9 to read the limit in grams. [src:dga-2025] [src:usda-fnic]

## How to do it

1. For a made-up 10-year-old, find the edition’s sodium limit for the age: less than 1,800 milligrams at ages 9 to 13. [src:dga-2025]
2. Compare the made-up day’s sodium with the limit. [src:dga-2025]
3. For saturated fat, take 10 percent of the day’s calories: 2,000 × 0.10 = 200 calories. [src:dga-2025]
4. Divide by 9 calories per gram: 200 ÷ 9 is about 22 grams. [src:usda-fnic]
5. Compare the made-up day’s saturated fat with the limit itself, 10 percent of calories: its calories from saturated fat, grams × 9, must not exceed 200. [src:dga-2025] [src:usda-fnic]

## The trap

The saturated fat limit is a percent of calories, not a fixed number of grams. At 1,800 calories a day it is 180 calories, or 20 grams. [src:dga-2025] [src:usda-fnic]

## Quick checks

```quarry-quick
- id: nutrition/the-dietary-guidelines-for-americans/check-sodium-and-saturated-fat/ten-year-old
  q: A made-up 10-year-old eats 1,650 milligrams of sodium in a day. Is that under the 2025–2030 limit for ages 9 to 13?
  a: Yes. 1,650 milligrams is less than 1,800.
  why: The edition’s limit for ages 9 to 13 is less than 1,800 milligrams a day.
  cite: dga-2025
- id: nutrition/the-dietary-guidelines-for-americans/check-sodium-and-saturated-fat/saturated-2400
  q: At 2,400 calories a day, about how many grams of saturated fat is 10 percent of calories?
  a: About 27 grams.
  why: "2,400 × 0.10 = 240 calories, and 240 ÷ 9 is about 26.7, or about 27 grams."
  cite: usda-fnic
```
