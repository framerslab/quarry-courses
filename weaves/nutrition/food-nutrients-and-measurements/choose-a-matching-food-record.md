---
id: "2ae283c9-6273-5531-ae6b-f37c5306c115"
slug: choose-a-matching-food-record
title: Match a food record
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-nutrients-and-measurements/choose-a-matching-food-record
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fdc-data-types
    publisher: USDA Agricultural Research Service
    title: FoodData Central Data Type Documentation
    url: https://fdc.nal.usda.gov/data-documentation/#dataTypeComparison
    accessed: "2026-11-26"
    license: CC0-1.0 (FDC data)
    section: Data Type Comparison
  - id: fdc-foundation
    publisher: USDA Agricultural Research Service
    title: FoodData Central Foundation Foods Documentation
    url: https://fdc.nal.usda.gov/Foundation_Foods_Documentation/#bkmk-3
    accessed: "2026-11-26"
    license: CC0-1.0 (FDC data)
    section: Nutrient Data and Weights
  - id: fdc-api-guide
    publisher: USDA Agricultural Research Service
    title: FoodData Central API Guide
    url: https://fdc.nal.usda.gov/api-guide/#bkmk-7
    accessed: "2026-11-26"
    license: CC0-1.0 (FDC data)
    section: Food Details
---

# Match a food record

## In plain words

A cook drains cooked carrots in a colander, then checks a carrot entry. The entry describes uncooked carrots and labels them raw. The cook needs an entry for carrots after cooking and draining.

A food record is an entry that describes a food and can give amounts for nutrients such as sodium. An identifier is the code for a particular entry. USDA FoodData Central calls that code an FDC ID. [src:fdc-foundation]

On the practice cards, preparation tells you how the carrots were handled. Check whether they were cooked, whether the cooking water was drained off, and whether salt was added.

A data type is a category of records. In FoodData Central, FNDDS stands for Food and Nutrient Database for Dietary Studies. It gives nutrient data for foods and drinks reported in the What We Eat in America survey. Branded Foods is a separate data type that uses information from branded product labels. [src:fdc-data-types]

In the fictional Carrot Finder, look for the FNDDS record for plain carrots that were cooked, drained and prepared without added salt. Find how many milligrams of sodium it lists per 100 g. The unit is milligrams (mg), and the mass basis tells you how much food the number refers to. Read “mg sodium per 100 g” as “milligrams of sodium in 100 grams of the food described on the card.”

Write down the preparation and the requested data type before you scan the options. Look up the amount on the matching card and keep its identifier, unit and mass basis with it.

## Picture

```quarry-visual
caption: Match the preparation and data type on the fictional carrot cards.
alt: Three fictional carrot records give sodium in mg per 100 g. DEMO-A is FNDDS, raw and plain, at 60 mg. DEMO-B is Branded Foods, cooked, drained and salted, at 180 mg. DEMO-C is FNDDS, cooked, drained and without added salt, at 45 mg. DEMO-C matches the request.
drawing:
  kind: record_cards
  params:
    cards:
    - - DEMO-A · FNDDS
      - Raw, plain
      - "60 mg"
    - - DEMO-B · Branded Foods
      - Cooked, drained, salted
      - "180 mg"
    - - DEMO-C · FNDDS
      - Cooked, drained, no added salt
      - "45 mg"
    focus: 3
  alt: Three fictional carrot records give sodium in mg per 100 g. DEMO-A is FNDDS, raw and plain, at 60 mg. DEMO-B is Branded Foods, cooked, drained and salted, at 180 mg. DEMO-C is FNDDS, cooked, drained and without added salt, at 45 mg. DEMO-C matches the request.
text: Three fictional carrot records give sodium in mg per 100 g. DEMO-A is FNDDS, raw and plain, at 60 mg. DEMO-B is Branded Foods, cooked, drained and salted, at 180 mg. DEMO-C is FNDDS, cooked, drained and without added salt, at 45 mg. DEMO-C matches the request.
```

![Three fictional carrot records give sodium in mg per 100 g. DEMO-A is FNDDS, raw and plain, at 60 mg. DEMO-B is Branded Foods, cooked, drained and salted, at 180 mg. DEMO-C is FNDDS, cooked, drained and without added salt, at 45 mg. DEMO-C matches the request.](./assets/diagrams/choose-a-matching-food-record-picture-1.svg)

## Why it works

USDA’s Foundation Foods documentation shows how a food description can distinguish raw and cooked foods. In that data type, a nutrient value given per 100 g refers to 100 g of the edible part of the food. [src:fdc-foundation]

All three Carrot Finder cards describe carrots. FNDDS narrows the choices to two cards. The full preparation tells you which of those two to read.

## The rule

Match the entry to the food description, including its full preparation, and the requested data type. Report the entry’s identifier and the nutrient amount with the printed unit and mass basis.

## How to do it

1. Before scanning the cards, write down the food, the full preparation and the requested data type. Note the nutrient, unit and mass basis you need.
2. Read the data type on each card. Keep the cards with the requested data type.
3. Check the preparation on those cards. Compare every detail in the request, including whether salt was added.
4. Read the amount and unit on the matching card. The line below the cards gives the nutrient and mass basis. Write down the identifier and the amount with its unit and basis.
5. Find milligrams of sodium per 100 g for plain carrots that were cooked, drained and prepared without added salt. Use the FNDDS data type. First keep the FNDDS cards, DEMO-A and DEMO-C. Then compare the preparations. DEMO-A is raw. DEMO-C is cooked, drained and without added salt. Read DEMO-C as 45 mg sodium per 100 g.
6. Check from the other direction. Find the only matching preparation first, then confirm FNDDS and read back the amount, unit and basis.

## The trap

If you pick the first card in the set, you get DEMO-A, with a value for raw carrots. Read the full preparation before copying a value.

DEMO-A, DEMO-B and DEMO-C are fictional practice identifiers. For a live FoodData Central lookup, copy the FDC ID from the entry you used. The FoodData Central API can use that ID to retrieve the entry’s details. [src:fdc-api-guide]

## Quick checks

```quarry-quick
- id: nutrition/food-nutrients-and-measurements/choose-a-matching-food-record/carrot-preparation-check
  q: DEMO-A is an FNDDS card. Which part of the request for plain cooked, drained carrots without added salt does it fail?
  a: The preparation. DEMO-A shows raw, plain carrots.
  why: DEMO-A matches the FNDDS data type. Its raw preparation fails the cooked, drained requirement.
  cite: fdc-foundation
- id: nutrition/food-nutrients-and-measurements/choose-a-matching-food-record/carrot-branded-transfer
  q: Use the same fictional cards. Which Branded Foods record describes cooked, drained carrots with added salt, and what is its sodium amount in mg per 100 g?
  a: DEMO-B (fictional), 180 mg sodium per 100 g.
  why: DEMO-B matches Branded Foods and the full preparation. Its sodium field shows 180 mg per 100 g.
  cite: fdc-data-types
```
