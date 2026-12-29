---
id: "4b2f208b-eba0-5f5f-968c-db9af4be828d"
slug: compare-a-few-days-with-a-reference-value
title: Compare a few days with a reference value
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/dietary-reference-intakes-and-food-records/compare-a-few-days-with-a-reference-value
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: hawaii-dri
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, Understanding Dietary Reference Intakes'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/12-understanding-daily-reference-intakes/
    accessed: "2026-12-06"
    license: CC BY 4.0. See https://creativecommons.org/licenses/by/4.0/
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY 4.0'
    section: 'Dietary Reference Intakes: A Brief Overview; Determining Dietary Reference Intakes; Understanding the Difference; Table 12.1 Acceptable Macronutrient Distribution Ranges; Tips for Using the Dietary Reference Intakes to Plan Your Diet'
  - id: nci-record
    publisher: National Cancer Institute, National Institutes of Health
    title: 'Dietary Assessment Primer, Food Record: Overview'
    url: https://epi.grants.cancer.gov/dietary-assessment-primer/profiles/record/
    accessed: "2026-12-06"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Description; What can the food record be used for?; What are the limitations?
---

# Compare a few days with a reference value

## In plain words

The textbook Human Nutrition says the DRI values are meant to assess and plan average intake over time, not intake on every single day. [src:hawaii-dri]

The Dietary Assessment Primer says a single record, of one or more days, cannot account for day-to-day variation, so two or more records kept at non-consecutive times are needed to estimate the distribution of usual intakes in a group. [src:nci-record]

## Picture

```quarry-visual
caption: A made-up adult's carbohydrate share on three days and its average, beside the adult range of 45 to 65 percent [src:hawaii-dri]
alt: A table in two columns, day and carbohydrate share in percent of calories, with four rows.
text: 'A table of a made-up adult''s carbohydrate share of calories on each of three days: 40, 55 and 58 percent, with an average of the three daily shares of 51 percent, which is inside the adult range of 45 to 65 percent in the textbook''s Table 12.1. [src:hawaii-dri]'
drawing:
  kind: value_rows
  params:
    headings:
    - Day
    - Carbohydrate %
    rows:
    - - Day 1
      - "40"
    - - Day 2
      - "55"
    - - Day 3
      - "58"
    - - Average
      - "51"
    focus: []
  alt: A table in two columns, day and carbohydrate share in percent of calories, with four rows.
```

![A table in two columns, day and carbohydrate share in percent of calories, with four rows.](./assets/diagrams/compare-a-few-days-with-a-reference-value-picture-1.svg)

## Why it works

The textbook says the EAR, and the RDA set from it, are worked out for a target group within a given life stage and for a particular sex. [src:hawaii-dri] Table 12.1 gives its macronutrient ranges by age group. [src:hawaii-dri]

## The rule

In a made-up record, add the days' shares, divide by the number of days, and compare the average with the range Table 12.1 gives for the record's age group. [src:hawaii-dri]

## How to do it

1. The values are meant for average intake over time, so add the made-up record's three days: 40 + 55 + 58 = 153. [src:hawaii-dri]
2. Divide the made-up total by its 3 days for the average: 153 ÷ 3 = 51 percent. [src:hawaii-dri]
3. Compare: 51 is between 45 and 65, inside the adult range for carbohydrates. [src:hawaii-dri]

## The trap

A single day is not the average. [src:hawaii-dri] Day 1's 40 percent is below the range of 45 to 65, while the three-day average of 51 percent is inside it; the textbook says the values are meant for average intake over time. [src:hawaii-dri]

## Quick checks

```quarry-quick
- id: nutrition/dietary-reference-intakes-and-food-records/compare-a-few-days-with-a-reference-value/carbohydrate-average
  q: A made-up adult's three-day record gives carbohydrate as 50, 62 and 71 percent of calories. What is the average of the three shares, and is it inside the adult range of 45 to 65?
  a: "61 percent, inside the range."
  why: "50 + 62 + 71 = 183, and 183 ÷ 3 = 61, which is between 45 and 65."
  cite: hawaii-dri
- id: nutrition/dietary-reference-intakes-and-food-records/compare-a-few-days-with-a-reference-value/over-time
  q: Why does the textbook say intakes are compared with the DRI values as an average?
  a: The values are meant to assess average intake over time, not intake on every single day.
  why: The textbook says the values are meant to assess and plan average intake over time.
  cite: hawaii-dri
```
