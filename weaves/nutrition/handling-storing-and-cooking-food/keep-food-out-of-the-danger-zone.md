---
id: e51fc5b3-58fd-59d6-b6cb-1681bf233e3d
slug: keep-food-out-of-the-danger-zone
title: Keep food out of the danger zone
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/handling-storing-and-cooking-food/keep-food-out-of-the-danger-zone
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fsis-danger
    publisher: U.S. Department of Agriculture, Food Safety and Inspection Service
    title: '"Danger Zone" (40°F - 140°F)'
    url: https://www.fsis.usda.gov/food-safety/safe-food-handling-and-preparation/food-safety-basics/danger-zone-40f-140f
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Keep Food Out of the "Danger Zone"; Storing Leftovers; Reheating
  - id: fs-steps
    publisher: U.S. Department of Health and Human Services (FoodSafety.gov)
    title: "4 Steps to Food Safety"
    url: https://www.foodsafety.gov/keep-food-safe/4-steps-to-food-safety
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Clean; Separate; Cook to the Right Temperature; Chill
---

# Keep food out of the danger zone

## In plain words

USDA's Food Safety and Inspection Service says bacteria grow most rapidly between 40°F and 140°F, doubling in number in as little as 20 minutes, and calls that range the **danger zone**. [src:fsis-danger] It says never to leave food out of refrigeration over 2 hours, or over 1 hour when the temperature is above 90°F. [src:fsis-danger]

FoodSafety.gov says a refrigerator should be set to 40°F or below and a freezer to 0°F or below. [src:fs-steps] The service says to keep hot food at or above 140°F, and to reheat leftovers to 165°F. [src:fsis-danger]

## Picture

```quarry-visual
caption: Temperatures and times that keep food out of the danger zone [src:fsis-danger] [src:fs-steps]
alt: A table in two columns, what and the limit, with four rows.
text: 'A table of limits: the danger zone runs from 40°F to 140°F; food stays out of refrigeration no more than 2 hours, or 1 hour above 90°F; and a freezer is set to 0°F or below. [src:fsis-danger] [src:fs-steps]'
drawing:
  kind: value_rows
  params:
    headings:
    - What
    - Limit
    rows:
    - - Danger zone
      - "40°F to 140°F"
    - - Out, normal
      - "2 hours"
    - - Out, over 90°F
      - "1 hour"
    - - Freezer
      - "0°F or below"
    focus: []
  alt: A table in two columns, what and the limit, with four rows.
```

![A table in two columns, what and the limit, with four rows.](./assets/diagrams/keep-food-out-of-the-danger-zone-picture-1.svg)

## Why it works

The service says one of the most common causes of foodborne illness is improper cooling of cooked foods, so leftovers go into shallow containers and into the refrigerator at 40°F or below within two hours. [src:fsis-danger]

## The rule

Check the temperature first: above 90°F the limit out of refrigeration is 1 hour, otherwise 2 hours. [src:fsis-danger]

## How to do it

1. Start from a made-up picnic at 95°F where a salad comes out at 1:00 p.m. [src:fsis-danger]
2. Check the temperature: 95°F is above 90°F, so the limit is 1 hour. [src:fsis-danger]
3. Add the limit: 1:00 p.m. plus 1 hour is 2:00 p.m., the latest it may stay out. [src:fsis-danger]

## The trap

Doubling is fast, not slow. [src:fsis-danger] The service says bacteria in the danger zone can double in number in as little as 20 minutes, so in 1 hour they can double as many as three times. [src:fsis-danger]

## Quick checks

```quarry-quick
- id: nutrition/handling-storing-and-cooking-food/keep-food-out-of-the-danger-zone/fridge
  q: At what temperature or below does FoodSafety.gov say to set a refrigerator?
  a: "40°F."
  why: It says a refrigerator should be set to 40°F or below and a freezer to 0°F or below.
  cite: fs-steps
- id: nutrition/handling-storing-and-cooking-food/keep-food-out-of-the-danger-zone/dinner
  q: A made-up dinner comes off the stove at 7:00 p.m. on a 70°F evening. By the service's limit, by what time do the leftovers go into the refrigerator?
  a: "9:00 p.m."
  why: "70°F is not above 90°F, so the limit is 2 hours, and 7:00 plus 2 hours is 9:00."
  cite: fsis-danger
```
