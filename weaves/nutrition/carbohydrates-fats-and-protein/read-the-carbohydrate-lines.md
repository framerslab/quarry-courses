---
id: e6c8df91-26a4-5ebf-9067-27f4d7d0cddf
slug: read-the-carbohydrate-lines
title: Read the carbohydrate lines
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/carbohydrates-fats-and-protein/read-the-carbohydrate-lines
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
    section: "1. Serving Information (Example); 3. Nutrients (Added Sugars and Total Sugars); Nutrients Without a %DV"
  - id: hawaii-carbs
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Chapter 4, Introduction (Carbohydrates)'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/4-introduction/
    accessed: "2026-12-07"
    license: CC BY 4.0. See https://creativecommons.org/licenses/by/4.0/
    section: Simple/Fast-Releasing Carbohydrates; Monosaccharides; Disaccharides; Complex/Slow-Releasing Carbohydrates; Starches; Dietary Fibers
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY 4.0'
---

# Read the carbohydrate lines

## In plain words

The FDA’s sample lasagna label lists Total Carbohydrate 34 g for one serving. [src:fda-label-guide] Beneath it are Dietary Fiber 4 g, Total Sugars 6 g and Added Sugars 0 g. [src:fda-label-guide]

The textbook counts sugars among the carbohydrates, and every dietary fiber it names is a carbohydrate except lignin. [src:hawaii-carbs]

**Total Sugars** counts the sugars present naturally in a food, such as the sugar in milk and fruit, together with any added sugars. [src:fda-label-guide] **Added Sugars** counts sugars added during processing, sweeteners sold as foods such as table sugar, sugars from syrups and honey, and sugars from concentrated fruit or vegetable juices. [src:fda-label-guide] The word includes before Added Sugars means that the added grams are counted inside Total Sugars. [src:fda-label-guide]

## Picture

```quarry-visual
caption: The lines beneath Total Carbohydrate on the FDA’s sample lasagna label
alt: A table in three columns, label line, grams and where the grams are included, with one row for each of three label lines.
text: A table of the three lines beneath Total Carbohydrate, 34 grams, for one serving of the FDA’s sample lasagna. Dietary Fiber is 4 grams and Total Sugars 6 grams. Added Sugars, 0 grams, are included in Total Sugars. [src:fda-label-guide]
drawing:
  kind: value_rows
  params:
    headings:
    - Label line
    - Grams
    - Included in
    rows:
    - - Dietary Fiber
      - "4"
      - ""
    - - Total Sugars
      - "6"
      - ""
    - - Added Sugars
      - "0"
      - Total Sugars
    focus: []
  alt: A table in three columns, label line, grams and where the grams are included, with one row for each of three label lines.
```

![A table in three columns, label line, grams and where the grams are included, with one row for each of three label lines.](./assets/diagrams/read-the-carbohydrate-lines-picture-1.svg)

## Why it works

The FDA guide says no Daily Reference Value has been set for total sugars, so the Total Sugars line prints no %DV. [src:fda-label-guide] Added Sugars prints one, 0% on the sample label. [src:fda-label-guide]

The sample label prints no line for starch. [src:fda-label-guide]

## The rule

Read Total Carbohydrate first, then the lines beneath it: Dietary Fiber, Total Sugars and Added Sugars. [src:fda-label-guide] Read Added Sugars as part of Total Sugars, never on top of it. [src:fda-label-guide]

## How to do it

1. Find Total Carbohydrate. On the sample label it reads 34 g. [src:fda-label-guide]
2. Read the lines beneath it. On the sample label they are Dietary Fiber 4 g and Total Sugars 6 g. [src:fda-label-guide]
3. Read Added Sugars, 0 g on the sample label, as the part of Total Sugars that was added. [src:fda-label-guide]
4. Subtract to find the sugars present naturally: 6 g − 0 g = 6 g for the sample serving. [src:fda-label-guide]

## The trap

Added Sugars is not a second helping of sugar. The word includes means the added grams are already counted in Total Sugars. [src:fda-label-guide] Adding them to Total Sugars counts the same grams twice. [src:fda-label-guide]

## Quick checks

```quarry-quick
- id: nutrition/carbohydrates-fats-and-protein/read-the-carbohydrate-lines/sugars-in-all
  q: A made-up label lists Total Sugars 12 g, including 10 g Added Sugars. How many grams of sugars does one serving hold, and how many are present naturally?
  a: "12 g of sugars, of which 2 g are present naturally."
  why: The 10 g of added sugars are included in the 12 g of total sugars. 12 − 10 = 2 g.
  cite: fda-label-guide
- id: nutrition/carbohydrates-fats-and-protein/read-the-carbohydrate-lines/no-percent
  q: On the FDA’s sample lasagna label, which carbohydrate line prints no %DV?
  a: Total Sugars.
  why: No Daily Reference Value has been set for total sugars. Total Carbohydrate, Dietary Fiber and Added Sugars each print a %DV.
  cite: fda-label-guide
```
