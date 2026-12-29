---
id: e5f21ad3-27aa-52f8-b89e-52c5f97d9d1b
slug: check-a-food-against-the-healthy-claim
title: Check a food against the healthy claim
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/claims-on-food-labels-and-dietary-supplements/check-a-food-against-the-healthy-claim
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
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

# Check a food against the healthy claim

## In plain words

FDA announced a final rule on December 19, 2024 that updates the "healthy" claim manufacturers can voluntarily use on food packages. [src:fda-healthy] FDA's claims page calls healthy an implied nutrient content claim. [src:fda-claims] Under the updated rule, a product must contain a certain amount of food from at least one food group or subgroup the Dietary Guidelines recommend, and meet limits for added sugars, saturated fat and sodium. [src:fda-healthy]

The amounts are set per RACC and vary by food group. [src:fda-healthy] For a grains product, FDA's table asks for at least 3/4 oz whole-grain equivalent and sets limits of 5 g added sugars, 230 mg sodium and 1 g saturated fat. [src:fda-healthy]

## Picture

```quarry-visual
caption: FDA's healthy criteria for a grains product, per RACC [src:fda-healthy]
alt: A table in two columns, criterion and amount per RACC, with four rows.
text: 'A table of FDA''s healthy criteria for a grains product per RACC: at least 3/4 oz whole-grain equivalent, and no more than 5 g added sugars, 230 mg sodium and 1 g saturated fat. [src:fda-healthy]'
drawing:
  kind: value_rows
  params:
    headings:
    - Grains product
    - Per RACC
    rows:
    - - Whole grain
      - "3/4 oz or more"
    - - Added sugars
      - "5 g or less"
    - - Sodium
      - "230 mg or less"
    - - Saturated fat
      - "1 g or less"
    focus: []
  alt: A table in two columns, criterion and amount per RACC, with four rows.
```

![A table in two columns, criterion and amount per RACC, with four rows.](./assets/diagrams/check-a-food-against-the-healthy-claim-picture-1.svg)

## Why it works

FDA says foods the Dietary Guidelines encourage, such as vegetables, fruits, whole grains, seafood, eggs, beans, nuts and seeds, with no added ingredients except water, automatically qualify for the claim. [src:fda-healthy] It names fortified white bread, highly sweetened yogurt and highly sweetened cereal as products that qualified under the original claim and do not under the updated one. [src:fda-healthy]

## The rule

For a product from one food group, check the food group minimum first, then each of the three limits for that group, all per RACC; FDA's table sets other criteria for oils, mixed products and meals. [src:fda-healthy]

## How to do it

1. Start from a made-up whole-grain cracker with 1 oz whole-grain equivalent, 2 g added sugars, 260 mg sodium and 0.5 g saturated fat per RACC. [src:fda-healthy]
2. Check the minimum and two limits: 1 oz is more than 3/4 oz, 2 g is under 5 g, and 0.5 g is under 1 g. [src:fda-healthy]
3. Check sodium: 260 mg is over the 230 mg limit, so the cracker does not meet FDA's criteria. [src:fda-healthy]

## The trap

The limits are not the same for every food group. [src:fda-healthy] For a dairy product FDA's table allows 2.5 g added sugars and 2 g saturated fat per RACC, against 5 g and 1 g for a grains product. [src:fda-healthy]

## Quick checks

```quarry-quick
- id: nutrition/claims-on-food-labels-and-dietary-supplements/check-a-food-against-the-healthy-claim/dairy-sugars
  q: By FDA's table, what is the added sugars limit per RACC for a dairy product to carry the healthy claim?
  a: "2.5 g."
  why: FDA's table gives 5% of the Daily Value, 2.5 g, for a dairy product.
  cite: fda-healthy
- id: nutrition/claims-on-food-labels-and-dietary-supplements/check-a-food-against-the-healthy-claim/cereal
  q: A made-up grains product has 6 g added sugars per RACC. Does it meet FDA's added sugars limit for the healthy claim?
  a: No.
  why: The limit for a grains product is 5 g per RACC, and 6 g is more.
  cite: fda-healthy
```
