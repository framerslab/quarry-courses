---
id: "7082cfaf-6f74-5cbe-bc72-1b78095224af"
slug: compare-entries-per-100-g
title: Compare entries per 100 g
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-nutrients-and-measurements/compare-entries-per-100-g
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: usda-fdc-weights
    publisher: U.S. Department of Agriculture, Agricultural Research Service
    title: FoodData Central Foundation Foods Documentation, Weights
    url: https://fdc.nal.usda.gov/Foundation_Foods_Documentation/#bkmk-3
    accessed: "2026-11-26"
    license: CC0-1.0 (FoodData Central data only)
    section: Nutrient Data and Weights
---

# Compare entries per 100 g

## In plain words

Maya uses her kitchen scale to compare two bowls of cooked, drained beans. She has poured off the cooking liquid. She sets the scale to zero with each empty bowl in place, then adds beans until it reads 100 g. The letter g stands for grams, the unit the scale displays. [src:usda-fdc-weights]

Maya looks up the beans in the fictional Cooked Bean Pair. A food record is an entry for a food as described, here beans that have been cooked and drained. Protein is the nutrient she wants to compare. Read A’s “4.2 g protein per 100 g” as “4.2 grams of protein for every 100 grams of these beans.” [src:usda-fdc-weights]

The Food mass column shows 100 g for both bowls. Both amounts refer to edible food. Edible means the part you would eat, here the drained beans. To compare the numbers, look up the same nutrient in both records and check that the unit and the amount of food match. [src:usda-fdc-weights]

## Picture

```quarry-visual
caption: Compare the protein amounts for the same mass of cooked, drained beans.
alt: Both fictional bowls have 100 g of cooked, drained beans. Bowl A lists 4.2 g of protein and bowl B lists 3.4 g, on the same 100 g basis.
drawing:
  kind: value_rows
  params:
    headings:
    - Bowl
    - Food mass
    - Protein
    rows:
    - - Bowl A
      - "100 g"
      - "4.2 g"
    - - Bowl B
      - "100 g"
      - "3.4 g"
    focus: []
  alt: Both fictional bowls have 100 g of cooked, drained beans. Bowl A lists 4.2 g of protein and bowl B lists 3.4 g, on the same 100 g basis.
text: Both fictional bowls have 100 g of cooked, drained beans. Bowl A lists 4.2 g of protein and bowl B lists 3.4 g, on the same 100 g basis.
```

![Both fictional bowls have 100 g of cooked, drained beans. Bowl A lists 4.2 g of protein and bowl B lists 3.4 g, on the same 100 g basis.](./assets/diagrams/compare-entries-per-100-g-picture-1.svg)

## Food labels

```quarry-labels
- id: a
  caption: Bowl A
  alt: Each 100 g of edible beans lists 4.2 g protein.
  text: Fictional example.
  serving:
    value: "100"
    unit: g
  rows:
  - id: protein
    label: Protein
    amount:
      value: "4.2"
      unit: g
- id: b
  caption: Bowl B
  alt: Each 100 g of edible beans lists 3.4 g protein.
  text: Fictional example.
  serving:
    value: "100"
    unit: g
  rows:
  - id: protein
    label: Protein
    amount:
      value: "3.4"
      unit: g
```

## Why it works

The basis is the amount of food that each nutrient number describes. The Food mass column shows the basis for each bowl. Here both rows use 100 g of edible food. With the food mass fixed, the larger protein number tells you which record gives more protein for that same amount of beans. [src:usda-fdc-weights]

## The rule

Compare the same nutrient in the same unit for the same mass of edible food. The gap is the difference between the two amounts. Subtract the smaller amount from the larger one. Say which record lists more protein and by how many grams per 100 g of food. [src:usda-fdc-weights]

## How to do it

1. Check the Food mass column. Both rows show 100 g of edible food. [src:usda-fdc-weights]
2. Find the protein entry in each record. Check that both protein amounts are in grams.
3. Subtract the smaller amount from the larger. Name the record with more protein and give the gap per 100 g of edible food. You can check the subtraction by counting in tenths of a gram. One tenth of a gram is 0.1 g.

## Worked example

```quarry-example
- id: nutrition/food-nutrients-and-measurements/compare-entries-per-100-g/cooked-bean-pair
  title: Fictional Cooked Bean Pair
  kind: scale
  places: 1
  portion:
    value: "100"
    unit: g
  results:
  - label: a
    row: protein
    amount:
      value: "4.2"
      unit: g
  - label: b
    row: protein
    amount:
      value: "3.4"
      unit: g
  text: Both amounts use the same 100 g food mass. Subtract 3.4 g from 4.2 g to find that A lists 0.8 g more protein per 100 g. Another check uses tenths of a gram. The difference between 42 tenths and 34 tenths is 8 tenths, and 3.4 g plus 0.8 g gives 4.2 g.
```

## The trap

The 4.2 g on record A goes with 100 g of beans. Treating it as the protein in any bowl of A’s beans skips the 100 g basis in the Food mass column. [src:usda-fdc-weights]

Here, a portion is the amount of beans in a bowl. To calculate the protein for a different portion of the same beans, divide the portion’s mass in grams by 100. Multiply the listed protein amount by that result. A 50 g portion is half of 100 g, so it has half the listed protein. [src:usda-fdc-weights]

## Quick checks

```quarry-quick
- id: nutrition/food-nutrients-and-measurements/compare-entries-per-100-g/bean-mass-and-protein-mass
  q: Fictional record A says 4.2 g protein per 100 g of edible food. Which number describes the beans on the scale, and which describes the protein in that amount of beans?
  a: "100 g is the mass of the beans. 4.2 g is the mass of protein in those 100 g of beans."
  why: The Food mass column gives the mass of beans that the number in the Protein column describes.
  cite: usda-fdc-weights
- id: nutrition/food-nutrients-and-measurements/compare-entries-per-100-g/bean-pair-50-g
  q: Take equal 50 g portions from fictional records A and B. How much protein does each portion give, and what is the gap?
  a: A gives 2.1 g protein and B gives 1.7 g protein. A gives 0.4 g more protein in these 50 g portions.
  why: "50 g is half of 100 g, so halve both listed protein amounts. Subtract 1.7 g from 2.1 g to get 0.4 g, half the gap for 100 g."
  cite: usda-fdc-weights
```
