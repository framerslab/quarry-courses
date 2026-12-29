---
id: ee947939-dd29-5baf-8c9c-8ed7390dcf2d
slug: compare-energy-in-and-energy-out
title: Compare energy in and energy out
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/calories-and-nutrient-classes/compare-energy-in-and-energy-out
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: nhlbi-energy-balance
    publisher: National Heart, Lung, and Blood Institute, National Institutes of Health
    title: 'Heart-Healthy Living: For Children'
    url: https://www.nhlbi.nih.gov/health/heart-healthy-living/children
    accessed: "2026-12-02"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Eat Right; Get Active
  - id: nlm-nutrition-terms
    publisher: MedlinePlus, U.S. National Library of Medicine
    title: 'Definitions of Health Terms: Nutrition'
    url: https://medlineplus.gov/definitions/nutritiondefinitions.html
    accessed: "2026-12-02"
    license: Works produced by the federal government are not copyrighted under U.S. law. See https://medlineplus.gov/about/using/usingcontent/
    section: Calories; Metabolism; Nutrient; Nutrition
  - id: fda-calories
    publisher: U.S. Food and Drug Administration
    title: Calories on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/calories-nutrition-facts-label
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: What Are Calories?; Calories Go Big; Make Calories Work for You; Size Matters
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: Sample Label for Frozen Lasagna; 1. Serving Information; 2. Calories; 3. Nutrients; 4. The Percent Daily Value (%DV)
---

# Compare energy in and energy out

## In plain words

The National Heart, Lung, and Blood Institute compares two amounts of energy and calls the comparison **energy balance**: the balance between the calories in what a person eats and drinks and the calories the person burns. [src:nhlbi-energy-balance] It names the two sides **energy in**, the calories consumed, and **energy out**, the calories burned. [src:nhlbi-energy-balance]

The Calories line gives the energy in one serving. [src:fda-label-guide] Energy in counts the servings a person actually eats and drinks: two servings supply twice the calories of one. [src:fda-label-guide]

Energy out is the calories a body burns. [src:nhlbi-energy-balance] **Metabolism** is the process the body uses to get or make energy from food. [src:nlm-nutrition-terms] The institute notes that everyday activities use energy, and that some kinds of physical activity use a lot. [src:nhlbi-energy-balance]

## Picture

```quarry-visual
caption: The institute’s three cases
alt: 'A table of three cases over time. Energy in the same as energy out: weight stays the same. More in than out: weight goes up. More out than in: weight goes down.'
text: 'A table of three cases over time. Energy in the same as energy out: weight stays the same. More in than out: weight goes up. More out than in: weight goes down. [src:nhlbi-energy-balance]'
drawing:
  kind: value_rows
  params:
    headings:
    - Over time
    - Body weight
    rows:
    - - In equals out
      - Stays the same
    - - More in
      - Goes up
    - - More out
      - Goes down
    focus: []
  alt: 'A table of three cases over time. Energy in the same as energy out: weight stays the same. More in than out: weight goes up. More out than in: weight goes down.'
```

![A table of three cases over time. Energy in the same as energy out: weight stays the same. More in than out: weight goes up. More out than in: weight goes down.](./assets/diagrams/compare-energy-in-and-energy-out-picture-1.svg)

## Why it works

The institute states three cases. The same amount of energy in and energy out over time means weight stays the same. [src:nhlbi-energy-balance] More in than out over time means weight gain. [src:nhlbi-energy-balance] More out than in over time means weight loss. [src:nhlbi-energy-balance]

Each of the institute’s cases carries the words over time. [src:nhlbi-energy-balance]

The FDA says calorie needs may be higher or lower than 2,000 a day depending on age, sex, height, weight and physical activity level. [src:fda-calories] It uses 2,000 calories a day as a general guide for nutrition advice. [src:fda-calories]

## The rule

Compare the two sides in the same unit, calories, over the same stretch of time. Then name the case with the institute’s three lines. The same energy in and energy out over time means weight stays the same. [src:nhlbi-energy-balance] More energy in than out over time means weight gain. [src:nhlbi-energy-balance] More energy out than in over time means weight loss. [src:nhlbi-energy-balance]

## How to do it

1. Write the energy in for the stretch of time, in calories.
2. Write the energy out for the same stretch of time, in calories.
3. Subtract the smaller number from the larger one to see how far apart the two sides are. When the two numbers are equal, the difference is zero.
4. Name the case: the same, more in than out, or more out than in.
5. Say what the institute states for that case over time. [src:nhlbi-energy-balance]

## The trap

The FDA calls 2,000 calories a day a general guide and says a person’s calorie needs may be higher or lower. [src:fda-calories] In a made-up example, use the energy out number the example gives, and do not put 2,000 in its place.

## Quick checks

```quarry-quick
- id: nutrition/calories-and-nutrient-classes/compare-energy-in-and-energy-out/name-the-case
  q: In a made-up week, a character’s energy in is 14,000 calories and energy out is 14,000 calories. Which of the institute’s three cases is this?
  a: 'Energy in the same as energy out: over time, weight stays the same.'
  why: "14,000 calories in equals 14,000 calories out. The institute’s first case is the same amount of energy in and energy out over time."
  cite: nhlbi-energy-balance
- id: nutrition/calories-and-nutrient-classes/compare-energy-in-and-energy-out/how-far-apart
  q: In another made-up week, energy in is 15,400 calories and energy out is 14,000 calories. How far apart are the two sides, and which case is it?
  a: "1,400 calories apart, with more energy in than out."
  why: "15,400 − 14,000 = 1,400 calories. Energy in is the larger side, so this is the institute’s case of more in than out."
  cite: nhlbi-energy-balance
```
