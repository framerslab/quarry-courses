---
id: fa7bfcef-448d-5107-8bfb-cbe2da296d1f
slug: read-the-macronutrient-ranges
title: Read the macronutrient ranges
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/dietary-reference-intakes-and-food-records/read-the-macronutrient-ranges
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: hawaii-dri
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Understanding Dietary Reference Intakes'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/12-understanding-daily-reference-intakes/
    accessed: "2026-12-06"
    license: CC BY 4.0. See https://creativecommons.org/licenses/by/4.0/
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY 4.0'
    section: 'Dietary Reference Intakes: A Brief Overview; Determining Dietary Reference Intakes; Understanding the Difference; Table 12.1 Acceptable Macronutrient Distribution Ranges; Tips for Using the Dietary Reference Intakes to Plan Your Diet'
  - id: usda-fnic
    publisher: USDA National Agricultural Library, Food and Nutrition Information Center
    title: Food and Nutrition Information Center (FNIC)
    url: https://www.nal.usda.gov/programs/fnic
    accessed: "2026-12-06"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: How many calories are in one gram of fat, carbohydrate, or protein?
---

# Read the macronutrient ranges

## In plain words

The textbook Human Nutrition calls the **Acceptable Macronutrient Distribution Range** (AMDR) the calculated range of how much energy from carbohydrates, fats and protein is recommended for a healthy diet. [src:hawaii-dri] Its Table 12.1 gives the ranges for adults, the group it lists as over 19, as a percent of calories: protein 10 to 35, carbohydrates 45 to 65 and fat 20 to 35. [src:hawaii-dri]

The ranges are a percent of total energy intake, so a nutrient's grams are turned into calories first. [src:hawaii-dri] The USDA's Food and Nutrition Information Center says carbohydrates and protein each provide 4 calories per gram and fat provides 9. [src:usda-fnic]

## Picture

```quarry-visual
caption: The adult ranges of Table 12.1, as a percent of calories [src:hawaii-dri]
alt: A table in two columns, nutrient and adult range in percent, with three rows.
text: 'A table of the adult ranges in the textbook''s Table 12.1, as a percent of calories: protein 10 to 35, carbohydrates 45 to 65, and fat 20 to 35. [src:hawaii-dri]'
drawing:
  kind: value_rows
  params:
    headings:
    - Nutrient
    - Adults (%)
    rows:
    - - Protein
      - "10 to 35"
    - - Carbohydrates
      - "45 to 65"
    - - Fat
      - "20 to 35"
    focus: []
  alt: A table in two columns, nutrient and adult range in percent, with three rows.
```

![A table in two columns, nutrient and adult range in percent, with three rows.](./assets/diagrams/read-the-macronutrient-ranges-picture-1.svg)

## Why it works

The textbook says Table 12.1 gives ranges for three age groups, children 1 to 3, children and adolescents 4 to 18, and adults, because different subgroups in a population often have different requirements. [src:hawaii-dri]

## The rule

Turn the grams into calories, at 4 calories per gram for carbohydrate and protein and 9 for fat, divide by the day's calories, and say whether the percent is below, inside or above Table 12.1's range. [src:usda-fnic] [src:hawaii-dri]

## How to do it

1. A made-up adult's 2,000-calorie day has 250 grams of carbohydrate: 250 × 4 = 1,000 calories. [src:usda-fnic]
2. The AMDR is a percent of total energy intake, so divide by the made-up day's 2,000 calories: 1,000 ÷ 2,000 = 0.50, or 50 percent. [src:hawaii-dri]
3. Compare: 50 is between 45 and 65, inside the adult range for carbohydrates. [src:hawaii-dri]

## The trap

Fat's share uses 9 calories per gram, not 4. [src:usda-fnic] For a made-up day of 2,000 calories with 60 grams of fat, 60 × 9 = 540 calories, or 27 percent of 2,000; at 4 calories per gram the same 60 grams would give 240 calories, or 12 percent of 2,000. [src:usda-fnic]

## Quick checks

```quarry-quick
- id: nutrition/dietary-reference-intakes-and-food-records/read-the-macronutrient-ranges/protein-share
  q: A made-up adult's 2,000-calorie day has 75 grams of protein. What percent of the calories is that?
  a: "15 percent."
  why: "75 × 4 = 300 calories, and 300 ÷ 2,000 = 0.15, or 15 percent."
  cite: usda-fnic
- id: nutrition/dietary-reference-intakes-and-food-records/read-the-macronutrient-ranges/fat-share
  q: A made-up adult's 2,000-calorie day has 80 grams of fat. What percent of the calories is that?
  a: "36 percent."
  why: "80 × 9 = 720 calories, and 720 ÷ 2,000 = 0.36, or 36 percent."
  cite: usda-fnic
```
