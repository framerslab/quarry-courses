---
id: "28484d79-ed7b-5881-9f90-02a17995da46"
slug: read-a-supplement-facts-panel
title: Read a Supplement Facts panel
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/claims-on-food-labels-and-dietary-supplements/read-a-supplement-facts-panel
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-supp
    publisher: U.S. Food and Drug Administration
    title: Questions and Answers on Dietary Supplements
    url: https://www.fda.gov/food/information-consumers-using-dietary-supplements/questions-and-answers-dietary-supplements
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: What is a dietary supplement?; What is FDA's role ...?; When must a manufacturer or distributor notify FDA ...?; What information must the manufacturer disclose on the label ...?; Are dietary supplement serving sizes standardized ...?; Does FDA routinely analyze ...?; Is it legal to market ...?
  - id: ods
    publisher: National Institutes of Health, Office of Dietary Supplements
    title: 'Dietary Supplements: What You Need to Know'
    url: https://ods.od.nih.gov/factsheets/WYNTK-Consumer/
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: The Dietary Supplement Label; Quality; Federal Regulation of Dietary Supplements
  - id: ecfr-101-4
    publisher: U.S. Food and Drug Administration (eCFR, Office of the Federal Register)
    title: "21 CFR 101.4, Food; designation of ingredients"
    url: https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-101/subpart-A/section-101.4
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: (g)
---

# Read a Supplement Facts panel

## In plain words

FDA says Congress defined dietary supplement in the Dietary Supplement Health and Education Act of 1994: a product intended for ingestion that contains a dietary ingredient intended to supplement the diet. [src:fda-supp] Dietary ingredients include vitamins and minerals, herbs and other botanicals, amino acids, and substances such as enzymes and live microbials. [src:fda-supp] A supplement must be swallowed, and its label must call it a dietary supplement or an equivalent term such as iron supplement. [src:fda-supp]

FDA says the label carries a **Supplement Facts** panel that lists the serving size and the number of servings per container, declares each dietary ingredient, and gives its amount per serving unless the ingredient is part of a proprietary blend. [src:fda-supp] Ingredients not in the panel, such as fillers, binders and flavorings, go in an Other Ingredients list beneath it. [src:fda-supp] FDA's regulation puts that list immediately below the panel, or immediately to its right when there is not enough space below. [src:ecfr-101-4]

## Picture

```quarry-visual
caption: 'What a made-up supplement label shows: its panel and its other ingredients [src:fda-supp]'
alt: A table in two columns, line and what it says, with four rows.
text: 'A table of a made-up supplement label: its Supplement Facts panel gives a serving size of 2 gummies, 30 servings per container and 60 mg of vitamin C per serving, and the Other Ingredients list beneath it names sugar and pectin. [src:fda-supp]'
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - Says
    rows:
    - - Serving size
      - "2 gummies"
    - - Servings
      - "30"
    - - Vitamin C
      - "60 mg"
    - - Other
      - Sugar, pectin
    focus: []
  alt: A table in two columns, line and what it says, with four rows.
```

![A table in two columns, line and what it says, with four rows.](./assets/diagrams/read-a-supplement-facts-panel-picture-1.svg)

## Why it works

FDA says no law or regulation limits the serving size of a dietary supplement or the amount of a dietary ingredient in a serving; the manufacturer decides. [src:fda-supp] The NIH Office of Dietary Supplements says supplements come in forms such as tablets, capsules, gummies and powders, and that the manufacturer suggests the serving size. [src:ods]

## The rule

Read the serving size first, then each dietary ingredient's amount per serving, and multiply by the servings per container to estimate the amount in the whole container from the label; an ingredient in a proprietary blend may show no amount of its own to multiply. [src:fda-supp]

## How to do it

1. Start from the made-up panel: a serving is 2 gummies with 60 mg of vitamin C, and the container holds 30 servings. [src:fda-supp]
2. Find the gummies in the container: 2 × 30 = 60 gummies. [src:fda-supp]
3. Estimate the vitamin C in the container from the label: 60 × 30 = 1,800 mg. [src:fda-supp]

## The trap

Not every ingredient on the panel shows its own amount. [src:fda-supp] FDA says the panel gives the amount per serving for each dietary ingredient except those that are part of a proprietary blend. [src:fda-supp]

## Quick checks

```quarry-quick
- id: nutrition/claims-on-food-labels-and-dietary-supplements/read-a-supplement-facts-panel/servings
  q: A made-up container holds 90 capsules, and a serving is 3 capsules. How many servings does it hold?
  a: "30 servings."
  why: "90 ÷ 3 = 30."
  cite: fda-supp
- id: nutrition/claims-on-food-labels-and-dietary-supplements/read-a-supplement-facts-panel/other
  q: Where does FDA say fillers and flavorings appear on a supplement label?
  a: In the ingredient list beneath the Supplement Facts panel, or immediately to its right when there is not enough space below.
  why: FDA's regulation puts a supplement's ingredient list immediately below the panel, or immediately to its right when there is not enough space below.
  cite: ecfr-101-4
```
