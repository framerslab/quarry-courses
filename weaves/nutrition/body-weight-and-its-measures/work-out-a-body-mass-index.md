---
id: "0aac5a88-92b0-5746-af1d-ea45c9f8ac2c"
slug: work-out-a-body-mass-index
title: Work out a body mass index
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/body-weight-and-its-measures/work-out-a-body-mass-index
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

# Work out a body mass index

## In plain words

The textbook Human Nutrition says **body mass index** (BMI) is calculated using height and weight measurements. [src:hawaii-indicators]

It gives two ways to work it out: weight in kilograms divided by height in meters, squared; or weight in pounds multiplied by 703, then divided by height in inches, squared. [src:hawaii-indicators]

## Picture

```quarry-visual
caption: A made-up adult’s BMI, worked in metric units [src:hawaii-indicators]
alt: A table in two columns, step and value, with four rows.
text: 'A table of a made-up adult’s BMI worked with the textbook’s metric formula: a weight of 70 kilograms, a height of 1.75 meters, a height squared of 3.0625, and a BMI of about 22.9. [src:hawaii-indicators]'
drawing:
  kind: value_rows
  params:
    headings:
    - Step
    - Value
    rows:
    - - Weight
      - "70 kg"
    - - Height
      - "1.75 m"
    - - Height squared
      - "3.0625"
    - - BMI
      - About 22.9
    focus: []
  alt: A table in two columns, step and value, with four rows.
```

![A table in two columns, step and value, with four rows.](./assets/diagrams/work-out-a-body-mass-index-picture-1.svg)

## Why it works

The textbook calls 703 the conversion factor for pounds and inches, so the two ways give about the same BMI. [src:hawaii-indicators]

## The rule

Work out a BMI as the textbook does: weight in kilograms divided by height in meters squared, or weight in pounds times 703 divided by height in inches squared. [src:hawaii-indicators]

## How to do it

1. Square the height: 1.75 × 1.75 = 3.0625. [src:hawaii-indicators]
2. Divide the weight by it: 70 ÷ 3.0625 = 22.86. [src:hawaii-indicators]
3. Round the result: about 22.9. [src:hawaii-indicators]

## The trap

Square the height before dividing, not after. [src:hawaii-indicators] Dividing 70 by 1.75 alone gives 40, which is not a BMI. [src:hawaii-indicators]

## Quick checks

```quarry-quick
- id: nutrition/body-weight-and-its-measures/work-out-a-body-mass-index/pounds
  q: A made-up adult weighs 160 pounds and is 64 inches tall. What is the BMI, to one decimal place?
  a: About 27.5.
  why: "160 × 703 = 112,480; 64 × 64 = 4,096; 112,480 ÷ 4,096 = 27.46, about 27.5."
  cite: hawaii-indicators
- id: nutrition/body-weight-and-its-measures/work-out-a-body-mass-index/metric
  q: A made-up adult weighs 63 kilograms and is 1.6 meters tall. What is the BMI, to one decimal place?
  a: About 24.6.
  why: "1.6 × 1.6 = 2.56; 63 ÷ 2.56 = 24.61, about 24.6."
  cite: hawaii-indicators
```
