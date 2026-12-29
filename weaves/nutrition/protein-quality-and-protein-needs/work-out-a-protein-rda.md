---
id: "71ad2b33-e98d-5f35-a1e1-859c5c8e41c3"
slug: work-out-a-protein-rda
title: Work out a protein RDA
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/protein-quality-and-protein-needs/work-out-a-protein-rda
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: hn-diet
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Proteins, Diet, and Personal Choices'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/6-proteins-diet-and-personal-choices/
    accessed: "2026-12-07"
    license: CC BY-NC-SA 4.0. See https://creativecommons.org/licenses/by-nc-sa/4.0/
    section: How Much Protein Does a Person Need in Their Diet?; Protein Quality; Protein Digestibility Corrected Amino Acid Score (PDCAAS)
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY-NC-SA 4.0'
  - id: dga-2025
    publisher: U.S. Department of Health and Human Services and U.S. Department of Agriculture
    title: Dietary Guidelines for Americans, 2025–2030
    url: https://realfood.gov/documents/DGA.pdf
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Prioritize Protein Foods at Every Meal
---

# Work out a protein RDA

## In plain words

Human Nutrition: 2020 Edition gives the Institute of Medicine's RDA for protein as 56 grams a day for adult males and 46 grams for adult females, with an AMDR of 10 to 35 percent of calories. [src:hn-diet] For healthy adults it works the RDA out from body weight: weight in pounds ÷ 2.2, times 0.8 grams per kilogram. [src:hn-diet]

The Dietary Guidelines for Americans, 2025–2030 give protein serving goals of 1.2 to 1.6 grams of protein per kilogram of body weight per day, adjusted as needed for individual calorie requirements. [src:dga-2025]

## Picture

```quarry-visual
caption: Two protein figures per kilogram of body weight per day, and their sources [src:hn-diet] [src:dga-2025]
alt: A table in two columns, figure and grams per kilogram, with two rows.
text: 'A table of two figures: the Institute of Medicine''s RDA for healthy adults, 0.8 grams of protein per kilogram of body weight, and the 2025–2030 Guidelines'' serving goals of 1.2 to 1.6 grams per kilogram per day. [src:hn-diet] [src:dga-2025]'
drawing:
  kind: value_rows
  params:
    headings:
    - Figure
    - g per kg
    rows:
    - - RDA, IOM
      - "0.8"
    - - DGA 2025 goal
      - "1.2 to 1.6"
    focus: []
  alt: A table in two columns, figure and grams per kilogram, with two rows.
```

![A table in two columns, figure and grams per kilogram, with two rows.](./assets/diagrams/work-out-a-protein-rda-picture-1.svg)

## Why it works

The textbook says the RDAs for protein were set by assessing nitrogen balance, the balance between the nitrogen taken in and the nitrogen used and excreted. [src:hn-diet]

## The rule

Turn pounds into kilograms by dividing by 2.2, then multiply by the figure per kilogram. [src:hn-diet]

## How to do it

1. Start from a made-up adult who weighs 154 pounds. [src:hn-diet]
2. Turn pounds into kilograms: 154 ÷ 2.2 = 70 kilograms. [src:hn-diet]
3. Multiply by the RDA's figure: 70 × 0.8 = 56 grams of protein a day. [src:hn-diet]

## The trap

The Guidelines' goal is not the RDA. [src:hn-diet] [src:dga-2025] For the same made-up 70-kilogram adult, the 2025–2030 goals of 1.2 to 1.6 grams per kilogram give 70 × 1.2 = 84 to 70 × 1.6 = 112 grams a day. [src:dga-2025]

## Quick checks

```quarry-quick
- id: nutrition/protein-quality-and-protein-needs/work-out-a-protein-rda/rda
  q: By the textbook's formula, what is the protein RDA for a made-up adult who weighs 110 pounds?
  a: "40 grams a day."
  why: "110 ÷ 2.2 = 50 kilograms, and 50 × 0.8 = 40 grams."
  cite: hn-diet
- id: nutrition/protein-quality-and-protein-needs/work-out-a-protein-rda/amdr
  q: What AMDR for protein does the textbook give for adults?
  a: "10 to 35 percent of calories."
  why: Its table gives an AMDR of 10 to 35 percent of calories for adults 19 and older.
  cite: hn-diet
```
