---
id: "30378bda-1564-5fe8-809c-280e1643cb81"
slug: check-a-sodium-claim-against-its-definition
title: Check a sodium claim against its definition
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/claims-on-food-labels-and-dietary-supplements/check-a-sodium-claim-against-its-definition
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-guide
    publisher: U.S. Food and Drug Administration
    title: 'Guidance for Industry: A Food Labeling Guide'
    url: https://www.fda.gov/media/81606/download
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: 'Questions N43 and N44 (accompanying information for relative claims); Appendix A: Definitions of Nutrient Content Claims (sodium)'
  - id: fda-healthy
    publisher: U.S. Food and Drug Administration
    title: Use of the "Healthy" Claim on Food Labeling
    url: https://www.fda.gov/food/nutrition-food-labeling-and-critical-foods/use-healthy-claim-food-labeling
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Updated "Healthy" Claim; Products that Will Now Qualify; Updated Criteria for Certain Food Groups
  - id: fda-claims
    publisher: U.S. Food and Drug Administration
    title: Label Claims for Conventional Foods and Dietary Supplements
    url: https://www.fda.gov/food/nutrition-food-labeling-and-critical-foods/label-claims-conventional-foods-and-dietary-supplements
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Health Claims; Nutrient Content Claims; Structure/Function Claims and Related Dietary Supplement Claims
---

# Check a sodium claim against its definition

## In plain words

FDA calls the Reference Amount Customarily Consumed the basis for determining a serving size. [src:fda-healthy] Its Food Labeling Guide writes that amount as RACC and defines sodium claims for an individual food per RACC, with separate definitions for meals and main dishes. [src:fda-guide] For an individual food, sodium free means less than 5 mg per RACC and per labeled serving, with no ingredient that is sodium chloride or generally understood to contain sodium, except as the guide notes. [src:fda-guide] Very low sodium means 35 mg or less per RACC and low sodium means 140 mg or less per RACC, each also per 50 g when the RACC is small, that is 30 g or less or 2 tablespoons or less. [src:fda-guide]

Reduced sodium means at least 25% less sodium per RACC than an appropriate reference food. [src:fda-guide] The guide says a relative claim such as reduced must state the percentage or fraction of the change, the reference food, and the amount of the nutrient in both foods. [src:fda-guide]

## Picture

```quarry-visual
caption: FDA's sodium claims and the sodium each allows per RACC [src:fda-guide]
alt: A table in two columns, claim and sodium per RACC, with four rows.
text: 'A table of FDA''s sodium claims per RACC: sodium free, less than 5 mg; very low sodium, 35 mg or less; low sodium, 140 mg or less; reduced sodium, at least 25% less than a reference food. [src:fda-guide]'
drawing:
  kind: value_rows
  params:
    headings:
    - Claim
    - Sodium per RACC
    rows:
    - - Sodium free
      - Under 5 mg
    - - Very low
      - "35 mg or less"
    - - Low
      - "140 mg or less"
    - - Reduced
      - "25%+ less"
    focus: []
  alt: A table in two columns, claim and sodium per RACC, with four rows.
```

![A table in two columns, claim and sodium per RACC, with four rows.](./assets/diagrams/check-a-sodium-claim-against-its-definition-picture-1.svg)

## Why it works

FDA says the rules for nutrient content claims help make sure terms such as high or low are used consistently for all types of food products. [src:fda-claims]

## The rule

Find the claim's row and compare the food's sodium per RACC with its limit, per labeled serving too for sodium free, and per 50 g too for very low and low when the RACC is small; for reduced, divide the drop by the reference food's sodium and check that it is at least 25%. [src:fda-guide]

## How to do it

1. Start from a made-up soup with 600 mg of sodium per RACC, labeled reduced sodium against a made-up regular soup with 800 mg. [src:fda-guide]
2. Find the drop: 800 − 600 = 200 mg, and 200 ÷ 800 = 25%, so the reduced claim meets its definition. [src:fda-guide]
3. Check low sodium too: 600 mg is more than 140 mg, so the soup does not meet the definition of low sodium. [src:fda-guide]

## The trap

Reduced does not mean low. [src:fda-guide] The guide says the reference food for a reduced sodium claim may not itself be low sodium, and a reduced food can still hold more than 140 mg per RACC. [src:fda-guide]

## Quick checks

```quarry-quick
- id: nutrition/claims-on-food-labels-and-dietary-supplements/check-a-sodium-claim-against-its-definition/cracker
  q: A made-up cracker has 150 mg of sodium per RACC. Does it meet FDA's definition of low sodium?
  a: No.
  why: Low sodium means 140 mg or less per RACC, and 150 mg is more.
  cite: fda-guide
- id: nutrition/claims-on-food-labels-and-dietary-supplements/check-a-sodium-claim-against-its-definition/broth
  q: A made-up broth has 700 mg of sodium per RACC against 1,000 mg in its reference food. By what percent is its sodium reduced?
  a: "30%."
  why: "1,000 − 700 = 300, and 300 ÷ 1,000 = 30%, which is at least the 25% reduced sodium asks."
  cite: fda-guide
```
