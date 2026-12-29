---
id: "72e318e6-8e29-5736-8207-f819ee691c9e"
slug: read-the-bmi-categories
title: Read the BMI categories
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/body-weight-and-its-measures/read-the-bmi-categories
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: hawaii-indicators
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Indicators of Health: Body Mass Index, Body Fat Content, and Fat Distribution'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/2-indicators-of-health-body-mass-index-body-fat-content-and-fat-distribution/
    accessed: "2026-12-07"
    license: CC BY-NC-SA 4.0. See https://creativecommons.org/licenses/by-nc-sa/4.0/
    section: 'Body Mass Index: How to Measure It and Its Limitations; Calculating BMI; Table 2.3 BMI Categories; BMI Limitations; Measuring Body Fat Content; Measuring Fat Distribution'
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY-NC-SA 4.0'
---

# Read the BMI categories

## In plain words

The textbook Human Nutrition’s Table 2.3, from the National Heart, Lung, and Blood Institute, sorts a BMI into four categories. [src:hawaii-indicators] Under 18.5 is underweight, 18.5 to 24.9 is healthy or normal weight, 25 to 29.9 is overweight, and over 30.0 is obese. [src:hawaii-indicators] As printed, the table leaves a BMI of exactly 30.0 between its last two rows. [src:hawaii-indicators]

The textbook says BMI is a fairly simple measurement that does not take into account fat mass or fat distribution in the body. [src:hawaii-indicators]

## Picture

```quarry-visual
caption: The BMI categories of Table 2.3, with short names [src:hawaii-indicators]
alt: A table in two columns, category and BMI, with four rows.
text: 'A table of the BMI categories in the textbook’s Table 2.3: underweight under 18.5, healthy or normal weight 18.5 to 24.9, overweight 25 to 29.9, and obese over 30.0. [src:hawaii-indicators]'
drawing:
  kind: value_rows
  params:
    headings:
    - Category
    - BMI
    rows:
    - - Underweight
      - Under 18.5
    - - Normal weight
      - "18.5 to 24.9"
    - - Overweight
      - "25 to 29.9"
    - - Obese
      - Over 30.0
    focus: []
  alt: A table in two columns, category and BMI, with four rows.
```

![A table in two columns, category and BMI, with four rows.](./assets/diagrams/read-the-bmi-categories-picture-1.svg)

## Why it works

The textbook says body fat weighs less than muscle mass for the same volume, so BMI can overestimate body fat in more muscular people and underestimate it in people who are overweight or obese. [src:hawaii-indicators]

## The rule

Find the row of Table 2.3 whose range holds the BMI: under 18.5, 18.5 to 24.9, 25 to 29.9, or over 30.0; a BMI of exactly 30.0 has no row in the table as printed. [src:hawaii-indicators]

## How to do it

1. Work out the BMI. [src:hawaii-indicators]
2. Find the range in Table 2.3 that holds it; exactly 30.0 has no row as printed. [src:hawaii-indicators]
3. Read the category in that row. [src:hawaii-indicators]

## The trap

A BMI is not a measure of body fat. [src:hawaii-indicators] The textbook gives the case of a muscular athlete, who may be placed in a heavier category than a less active person of the same height, though it calls this an infrequent problem. [src:hawaii-indicators]

## Quick checks

```quarry-quick
- id: nutrition/body-weight-and-its-measures/read-the-bmi-categories/worked
  q: Which category of Table 2.3 holds a BMI of 22.9?
  a: Healthy or normal weight.
  why: "22.9 is in the range 18.5 to 24.9."
  cite: hawaii-indicators
- id: nutrition/body-weight-and-its-measures/read-the-bmi-categories/pounds-case
  q: Which category of Table 2.3 holds a BMI of 27.5?
  a: Overweight.
  why: "27.5 is in the range 25 to 29.9."
  cite: hawaii-indicators
```
