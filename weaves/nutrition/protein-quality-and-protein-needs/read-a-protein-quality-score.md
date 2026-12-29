---
id: "975e6a57-9715-5e01-ba84-1ef03d903e49"
slug: read-a-protein-quality-score
title: Read a protein quality score
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/protein-quality-and-protein-needs/read-a-protein-quality-score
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
---

# Read a protein quality score

## In plain words

Human Nutrition: 2020 Edition names digestibility as the second part of protein quality, because not all protein sources are digested equally. [src:hn-diet] It says animal-based proteins are in general completely broken down, while some plant proteins sit in fibrous cell walls and pass through unabsorbed. [src:hn-diet]

The textbook calls the **Protein Digestibility Corrected Amino Acid Score** (PDCAAS) a method the FDA adopted to rank a food's protein quality, from both its amino acids and how much of its protein is actually digested. [src:hn-diet] On its scale 1 is the highest rank and 0 the lowest. [src:hn-diet]

## Picture

```quarry-visual
caption: Protein quality scores (PDCAAS) of four foods in the textbook's table [src:hn-diet]
alt: A table in two columns, food and PDCAAS, with four rows.
text: 'A table of four PDCAAS values from the textbook: milk protein 1.00, beef 0.92, chickpeas 0.78 and whole wheat 0.42. [src:hn-diet]'
drawing:
  kind: value_rows
  params:
    headings:
    - Food
    - PDCAAS
    rows:
    - - Milk protein
      - "1.00"
    - - Beef
      - "0.92"
    - - Chickpeas
      - "0.78"
    - - Whole wheat
      - "0.42"
    focus: []
  alt: A table in two columns, food and PDCAAS, with four rows.
```

![A table in two columns, food and PDCAAS, with four rows.](./assets/diagrams/read-a-protein-quality-score-picture-1.svg)

## Why it works

The textbook names milk protein, egg white, whey and soy protein as the foods with a score of 1, the highest rank. [src:hn-diet]

## The rule

Read the score on the 0 to 1 scale: the closer to 1, the higher the protein quality. [src:hn-diet]

## How to do it

1. Start from chickpeas at 0.78 and whole wheat at 0.42. [src:hn-diet]
2. Compare: 0.78 is more than 0.42, so chickpeas rank higher. [src:hn-diet]
3. Find the gap: 0.78 − 0.42 = 0.36. [src:hn-diet]

## The trap

Soy protein is not ranked below animal proteins. [src:hn-diet] The textbook gives soy protein a score of 1, the same as milk protein, egg white and whey. [src:hn-diet]

## Quick checks

```quarry-quick
- id: nutrition/protein-quality-and-protein-needs/read-a-protein-quality-score/beef
  q: What PDCAAS does the textbook's table give beef?
  a: "0.92."
  why: Its table lists beef at 0.92.
  cite: hn-diet
- id: nutrition/protein-quality-and-protein-needs/read-a-protein-quality-score/gap
  q: By the textbook's table, how much higher is beef's score than whole wheat's?
  a: "0.50."
  why: "0.92 − 0.42 = 0.50."
  cite: hn-diet
```
