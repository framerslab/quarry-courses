---
id: a6406351-7951-518a-add4-619ceba7d2b2
slug: read-the-national-food-security-figures
title: Read the national food security figures
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-security-and-food-assistance/read-the-national-food-security-figures
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ers-stats
    publisher: U.S. Department of Agriculture, Economic Research Service
    title: 'Food Security in the U.S.: Key Statistics & Graphics'
    url: https://www.ers.usda.gov/topics/food-nutrition-assistance/food-security-in-the-us/key-statistics-graphics
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Food Security Status of U.S. Households in 2024; How Many People Lived in Food-insecure Households?
---

# Read the national food security figures

## In plain words

The Economic Research Service says 86.3 percent of U.S. households, 115.7 million, were food secure throughout 2024. [src:ers-stats] It says 13.7 percent, 18.3 million households, were food insecure at some time during the year. [src:ers-stats]

Of all households, 8.3 percent had low food security and 5.4 percent had very low food security in 2024. [src:ers-stats] It says 47.9 million people lived in food-insecure households. [src:ers-stats]

## Picture

```quarry-visual
caption: U.S. households by food security in 2024, in percent [src:ers-stats]
alt: A table in two columns, status and percent of households, with three rows.
text: 'A table of U.S. households in 2024: 86.3 percent food secure, 8.3 percent with low food security and 5.4 percent with very low food security. [src:ers-stats]'
drawing:
  kind: value_rows
  params:
    headings:
    - Status
    - Percent
    rows:
    - - Food secure
      - "86.3"
    - - Low
      - "8.3"
    - - Very low
      - "5.4"
    focus: []
  alt: A table in two columns, status and percent of households, with three rows.
```

![A table in two columns, status and percent of households, with three rows.](./assets/diagrams/read-the-national-food-security-figures-picture-1.svg)

## Why it works

The service says the 2024 rate of food insecurity was not statistically significantly different from the 13.5 percent of 2023. [src:ers-stats]

## The rule

Add the two insecure ranges to get the food-insecure share, and check it against 100 minus the food-secure share. [src:ers-stats]

## How to do it

1. Start from the 2024 figures: 8.3 percent low and 5.4 percent very low food security. [src:ers-stats]
2. Add them: 8.3 + 5.4 = 13.7 percent food insecure. [src:ers-stats]
3. Check: 100 − 86.3 = 13.7, the same share. [src:ers-stats]

## The trap

A change between years may not be a real change. [src:ers-stats] The service says 13.7 percent in 2024 was not statistically significantly different from 13.5 percent in 2023. [src:ers-stats]

## Quick checks

```quarry-quick
- id: nutrition/food-security-and-food-assistance/read-the-national-food-security-figures/households
  q: By the 2024 figures, how many million households were there in all, food secure plus food insecure?
  a: "134.0 million."
  why: "115.7 + 18.3 = 134.0."
  cite: ers-stats
- id: nutrition/food-security-and-food-assistance/read-the-national-food-security-figures/very-low
  q: What percent of U.S. households had very low food security in 2024?
  a: "5.4 percent."
  why: The service gives 5.4 percent, 7.2 million households.
  cite: ers-stats
```
