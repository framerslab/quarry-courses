---
id: "212989fd-5353-5789-968c-862c7d61b0ec"
slug: read-the-minimum-internal-temperatures
title: Read the minimum internal temperatures
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/handling-storing-and-cooking-food/read-the-minimum-internal-temperatures
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fs-temps
    publisher: U.S. Department of Health and Human Services (FoodSafety.gov)
    title: Cook to a Safe Minimum Internal Temperature
    url: https://www.foodsafety.gov/food-safety-charts/safe-minimum-internal-temperatures
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Safe Minimum Internal Temperature Chart for Cooking
---

# Read the minimum internal temperatures

## In plain words

FoodSafety.gov's chart gives the minimum internal temperature for cooking most kinds of meat, poultry, seafood and egg dishes, checked with a food thermometer. [src:fs-temps] Steaks, roasts and chops of beef, pork, veal and lamb are cooked to 145°F with a rest time of 3 minutes, ground meat and sausage to 160°F, and all poultry to 165°F. [src:fs-temps]

The chart gives fish 145°F, egg dishes 160°F, and leftovers and casseroles 165°F. [src:fs-temps] It says rest time lets the innermost parts and juices of certain meats finish cooking. [src:fs-temps]

## Picture

```quarry-visual
caption: Minimum internal temperatures from FoodSafety.gov's chart [src:fs-temps]
alt: A table in two columns, food and temperature, with four rows.
text: 'A table of four minimum internal temperatures: pork chops 145°F with a 3-minute rest, ground beef 160°F, chicken 165°F and leftovers 165°F. [src:fs-temps]'
drawing:
  kind: value_rows
  params:
    headings:
    - Food
    - Temperature
    rows:
    - - Pork chops
      - "145°F + 3 min"
    - - Ground beef
      - "160°F"
    - - Chicken
      - "165°F"
    - - Leftovers
      - "165°F"
    focus: []
  alt: A table in two columns, food and temperature, with four rows.
```

![A table in two columns, food and temperature, with four rows.](./assets/diagrams/read-the-minimum-internal-temperatures-picture-1.svg)

## Why it works

FoodSafety.gov says to use a food thermometer to check whether meat has reached a temperature hot enough to kill the germs that cause food poisoning. [src:fs-temps]

## The rule

Find the food's row and its type, read the temperature, and add the rest time where the chart gives one. [src:fs-temps]

## How to do it

1. Start from a made-up pork roast. [src:fs-temps]
2. Find its row: pork steaks, roasts and chops, 145°F with a rest time of 3 minutes. [src:fs-temps]
3. Read the whole step: cook to 145°F, then let it rest 3 minutes. [src:fs-temps]

## The trap

Ground meat does not share the roast's temperature. [src:fs-temps] The chart gives ground beef, pork, veal and lamb and their sausage 160°F, and ground poultry 165°F, while steaks, roasts and chops take 145°F with a rest. [src:fs-temps]

## Quick checks

```quarry-quick
- id: nutrition/handling-storing-and-cooking-food/read-the-minimum-internal-temperatures/turkey
  q: What minimum internal temperature does FoodSafety.gov's chart give a whole turkey?
  a: "165°F."
  why: The chart gives 165°F for all poultry, whole birds included.
  cite: fs-temps
- id: nutrition/handling-storing-and-cooking-food/read-the-minimum-internal-temperatures/gap
  q: By the chart, how many degrees higher is ground beef's temperature than a beef steak's?
  a: "15°F."
  why: Ground meat is 160°F and steaks are 145°F, and 160 − 145 = 15.
  cite: fs-temps
```
