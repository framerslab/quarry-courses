---
id: "34f06abe-92a3-5c97-ba24-67e5dd6f92d2"
slug: sort-a-label-claim-into-its-kind
title: Sort a label claim into its kind
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/claims-on-food-labels-and-dietary-supplements/sort-a-label-claim-into-its-kind
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-claims
    publisher: U.S. Food and Drug Administration
    title: Label Claims for Conventional Foods and Dietary Supplements
    url: https://www.fda.gov/food/nutrition-food-labeling-and-critical-foods/label-claims-conventional-foods-and-dietary-supplements
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Health Claims; Nutrient Content Claims; Structure/Function Claims and Related Dietary Supplement Claims
---

# Sort a label claim into its kind

## In plain words

FDA names three kinds of claims that food and dietary supplement labels can carry, each defined by statute or FDA regulations: health claims, nutrient content claims and structure/function claims. [src:fda-claims] A **health claim** describes a relationship between a food substance and reduced risk of a disease or health-related condition, and FDA says it needs both parts, the substance and the disease or condition. [src:fda-claims]

A **nutrient content claim** describes the level of a nutrient with terms such as free, high and low, or compares it with another food with terms such as more, reduced and lite. [src:fda-claims] A **structure/function claim** describes the role of a nutrient or dietary ingredient in the normal structure or function of the human body, as in FDA's example "calcium builds strong bones." [src:fda-claims]

## Picture

```quarry-visual
caption: FDA's own example statements, sorted by the kind of statement FDA calls each [src:fda-claims]
alt: A table in two columns, example statement and its kind, with three rows.
text: 'A table of FDA''s example statements: calcium builds strong bones is a structure/function claim, only 200 mg of sodium is a nutrient content claim because it implies a low level, and a statement on fruits and vegetables in general is dietary guidance. [src:fda-claims]'
drawing:
  kind: value_rows
  params:
    headings:
    - Example
    - Kind
    rows:
    - - Calcium, bones
      - Struct/function
    - - Only 200 mg
      - Nutrient
    - - Fruit and veg
      - Guidance
    focus: []
  alt: A table in two columns, example statement and its kind, with three rows.
```

![A table in two columns, example statement and its kind, with three rows.](./assets/diagrams/sort-a-label-claim-into-its-kind-picture-1.svg)

## Why it works

FDA says statements about dietary patterns or general categories of foods, such as fruits and vegetables, in maintaining good health are dietary guidance, not health claims. [src:fda-claims] It says dietary guidance statements and structure/function claims, unlike health claims, are not subject to premarket review and authorization by FDA. [src:fda-claims]

## The rule

Read what the claim names: a substance and reduced risk of a disease or condition make a health claim, a nutrient's level or a comparison makes a nutrient content claim, and a role in the body's normal structure or function makes a structure/function claim. [src:fda-claims]

## How to do it

1. Start from FDA's example "fiber maintains bowel regularity." [src:fda-claims]
2. Ask what it names: a nutrient and a normal function of the body, with no disease. [src:fda-claims]
3. Sort it: FDA gives it as an example of a structure/function claim. [src:fda-claims]

## The trap

A number on a label can become a claim. [src:fda-claims] FDA says "200 mg of sodium" may state the amount, but "only 200 mg of sodium" implies the level is low, so the food must meet the definition of low or say that it does not. [src:fda-claims]

## Quick checks

```quarry-quick
- id: nutrition/claims-on-food-labels-and-dietary-supplements/sort-a-label-claim-into-its-kind/calcium
  q: Which kind of claim is "calcium builds strong bones," by FDA's page?
  a: A structure/function claim.
  why: FDA gives it as an example of a claim about a nutrient's role in the body's normal structure.
  cite: fda-claims
- id: nutrition/claims-on-food-labels-and-dietary-supplements/sort-a-label-claim-into-its-kind/premarket
  q: By FDA's page, does FDA review "fiber maintains bowel regularity" before it goes on a label?
  a: No.
  why: FDA says structure/function claims are not subject to premarket review and authorization by FDA.
  cite: fda-claims
```
