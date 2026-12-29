---
id: "916c0d08-496b-5068-b08a-8ac5441f0467"
slug: work-out-calories-from-grams
title: Work out calories from grams
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/calories-and-nutrient-classes/work-out-calories-from-grams
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: usda-fnic
    publisher: USDA National Agricultural Library, Food and Nutrition Information Center
    title: Food and Nutrition Information Center (FNIC)
    url: https://www.nal.usda.gov/programs/fnic
    accessed: "2026-12-02"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: How many calories are in one gram of fat, carbohydrate, or protein?
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: Sample Label for Frozen Lasagna; 1. Serving Information; 2. Calories; 3. Nutrients; 4. The Percent Daily Value (%DV)
  - id: hawaii-nutrients
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Chapter 1, Introduction'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/1-introduction/
    accessed: "2026-12-02"
    license: CC BY 4.0. See https://creativecommons.org/licenses/by/4.0/
    section: What are Nutrients?; Macronutrients; Water; Micronutrients
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY 4.0'
  - id: fda-calories
    publisher: U.S. Food and Drug Administration
    title: Calories on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/calories-nutrition-facts-label
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: What Are Calories?; Calories Go Big; Make Calories Work for You; Size Matters
  - id: fda-rounding
    publisher: U.S. Food and Drug Administration
    title: 'Guidance for Industry: Guide for Developing and Using Data Bases for Nutrition Labeling'
    url: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/guidance-industry-guide-developing-and-using-data-bases-nutrition-labeling
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: "7. Round the values according to FDA rounding rules"
---

# Work out calories from grams

## In plain words

The FDA’s sample lasagna label lists Total Fat 9 g, Total Carbohydrate 34 g and Protein 15 g for one serving. [src:fda-label-guide] Fat, carbohydrate and protein are sources of the calories that a label counts. [src:fda-calories]

The USDA’s Food and Nutrition Information Center gives general numbers. Carbohydrates provide 4 calories per gram. [src:usda-fnic] Protein provides 4 calories per gram. [src:usda-fnic] Fat provides 9 calories per gram. [src:usda-fnic]

**Calories per gram** means the calories that one gram of the nutrient supplies. [src:usda-fnic] The textbook Human Nutrition gives 4 kilocalories for each gram of digestible carbohydrate. [src:hawaii-nutrients] Fiber is a carbohydrate that digestive enzymes in the human intestine cannot break down. [src:hawaii-nutrients] The lasagna label lists Dietary Fiber 4 g within its 34 g of Total Carbohydrate, so 34 × 4 calories is an **estimate** for the carbohydrate, not an exact count. [src:fda-label-guide] [src:hawaii-nutrients]

## Picture

```quarry-visual
caption: 'Grams times calories per gram, line by line: an estimate'
alt: 'A table for the FDA’s sample lasagna label, worked with the general numbers. Fat: 9 grams times 9 is 81 calories. Carbohydrate: 34 grams times 4 is 136 calories. Protein: 15 grams times 4 is 60 calories. The estimate is 81 plus 136 plus 60, which is 277 calories.'
text: 'A table for the FDA’s sample lasagna label, worked with the general numbers. Fat: 9 grams times 9 is 81 calories. Carbohydrate: 34 grams times 4 is 136 calories. Protein: 15 grams times 4 is 60 calories. The estimate is 81 plus 136 plus 60, which is 277 calories. [src:fda-label-guide] [src:usda-fnic]'
drawing:
  kind: value_rows
  params:
    headings:
    - Nutrient
    - Grams × per g
    - Calories
    rows:
    - - Fat
      - "9 × 9"
      - "81"
    - - Carbohydrate
      - "34 × 4"
      - "136"
    - - Protein
      - "15 × 4"
      - "60"
    - - Estimate
      - ""
      - "277"
    focus:
    - 4
  alt: 'A table for the FDA’s sample lasagna label, worked with the general numbers. Fat: 9 grams times 9 is 81 calories. Carbohydrate: 34 grams times 4 is 136 calories. Protein: 15 grams times 4 is 60 calories. The estimate is 81 plus 136 plus 60, which is 277 calories.'
```

![A table for the FDA’s sample lasagna label, worked with the general numbers. Fat: 9 grams times 9 is 81 calories. Carbohydrate: 34 grams times 4 is 136 calories. Protein: 15 grams times 4 is 60 calories. The estimate is 81 plus 136 plus 60, which is 277 calories.](./assets/diagrams/work-out-calories-from-grams-picture-1.svg)

## Why it works

The textbook Human Nutrition gives the same three numbers in kilocalories: nine per gram of lipids, four per gram of digestible carbohydrates and four per gram of proteins. [src:hawaii-nutrients]

The three results add because Calories on a label counts the energy from all sources in the serving. [src:fda-calories]

With 9 calories per gram of fat and 4 per gram of carbohydrate and of protein, 9 g of fat, 34 g of carbohydrate and 15 g of protein give an estimate of 81 + 136 + 60 = 277 calories. [src:fda-label-guide] [src:usda-fnic] The lasagna label prints 280 calories for one serving. [src:fda-label-guide] The FDA’s rounding rules express a calorie amount above 50 to the nearest 10 calories. [src:fda-rounding] The same rules express 5 g or more of total fat to the nearest gram. [src:fda-rounding] Under those rules the printed Calories and the printed grams are rounded amounts, so an estimate worked from the grams need not equal the printed Calories. [src:fda-rounding]

## The rule

Multiply the grams of carbohydrate by 4, the grams of protein by 4 and the grams of fat by 9. [src:usda-fnic] Add the three results to estimate the calories those three nutrients supply in one serving. [src:usda-fnic]

The result is an estimate, partly because the label’s grams are rounded amounts. [src:fda-rounding] The textbook’s 4 per gram is for digestible carbohydrate, and fiber is a carbohydrate that human digestive enzymes cannot break down. [src:hawaii-nutrients]

## How to do it

1. Read three lines from the label: Total Fat, Total Carbohydrate and Protein, each in grams. The sample label lists 9 g, 34 g and 15 g. [src:fda-label-guide]
2. Multiply the grams of fat by 9: for the lasagna’s 9 g of fat, 9 × 9 = 81 calories. [src:fda-label-guide] [src:usda-fnic]
3. Multiply the grams of carbohydrate by 4: for the lasagna’s 34 g of carbohydrate, 34 × 4 = 136 calories. [src:fda-label-guide] [src:usda-fnic]
4. Multiply the grams of protein by 4: for the lasagna’s 15 g of protein, 15 × 4 = 60 calories. [src:fda-label-guide] [src:usda-fnic]
5. Add the three results: 81 + 136 + 60 = 277 calories, an estimate for one serving of the lasagna. [src:fda-label-guide] [src:usda-fnic]

## The trap

Fat has its own number. Each gram of fat supplies 9 calories, not 4. [src:usda-fnic] Multiplying the lasagna’s 9 g of fat, 34 g of carbohydrate and 15 g of protein all by 4 gives 58 × 4 = 232 calories, where the fat’s 9 per gram gives 277. [src:fda-label-guide] [src:usda-fnic] Write the 9 beside the fat line before you multiply.

## Quick checks

```quarry-quick
- id: nutrition/calories-and-nutrient-classes/work-out-calories-from-grams/calories-from-fat
  q: A label lists Total Fat 10 g for one serving. With the general numbers, about how many calories does that fat supply?
  a: About 90 calories.
  why: Fat provides 9 calories per gram. 10 × 9 = 90 calories, an estimate.
  cite: usda-fnic
- id: nutrition/calories-and-nutrient-classes/work-out-calories-from-grams/three-lines
  q: A cereal label lists Total Fat 2 g, Total Carbohydrate 30 g and Protein 4 g for one serving. With the general numbers, about how many calories do the three supply together?
  a: About 154 calories.
  why: 'Fat: 2 × 9 = 18. Carbohydrate: 30 × 4 = 120. Protein: 4 × 4 = 16. 18 + 120 + 16 = 154 calories, an estimate.'
  cite: usda-fnic
```
