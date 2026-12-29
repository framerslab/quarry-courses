---
id: "6c6fdf2f-76a5-5bf5-9db5-fcca39d8c35c"
slug: classify-a-household-from-its-answers
title: Classify a household from its answers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/food-security-and-food-assistance/classify-a-household-from-its-answers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ers-measure
    publisher: U.S. Department of Agriculture, Economic Research Service
    title: 'Food Security in the U.S.: Measurement'
    url: https://www.ers.usda.gov/topics/food-nutrition-assistance/food-security-in-the-us/measurement
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: What Is Food Security?; Does USDA Measure Hunger?; How Are Food Security and Insecurity Measured?; How Many Households Are Interviewed ...?
---

# Classify a household from its answers

## In plain words

USDA places a household by its answers to questions about the last 12 months, each naming lack of money as the reason. [src:ers-measure] The questions run from least severe, such as worrying that food would run out, to most severe, such as not eating for a whole day. [src:ers-measure]

A household that reports three or more such conditions is classified as food insecure. [src:ers-measure] A household with no children has very low food security when it reports at least the three least severe conditions and also that adults ate less than they felt they should and cut or skipped meals in 3 or more months. [src:ers-measure]

## Picture

```quarry-visual
caption: How many questions USDA's survey module asks, by household [src:ers-measure]
alt: A table in two columns, household and number of questions, with two rows.
text: 'A table of the survey module''s length: 10 questions for households without children and 18 for households with children. [src:ers-measure]'
drawing:
  kind: value_rows
  params:
    headings:
    - Household
    - Questions
    rows:
    - - No children
      - "10"
    - - With children
      - "18"
    focus: []
  alt: A table in two columns, household and number of questions, with two rows.
```

![A table in two columns, household and number of questions, with two rows.](./assets/diagrams/classify-a-household-from-its-answers-picture-1.svg)

## Why it works

The service says about 40,000 households answer the food security questions each December, in a supplement to the Current Population Survey. [src:ers-measure]

## The rule

Count the conditions the household reports: three or more make it food insecure, and very low food security also needs the conditions of reduced intake the service names. [src:ers-measure]

## How to do it

1. Start from a made-up household with no children that worried its food would run out, found the food did not last, and could not afford balanced meals. [src:ers-measure]
2. Count: 1 + 1 + 1 = 3 conditions, so the household is classified as food insecure. [src:ers-measure]
3. Check very low: it reported no reduced intake by adults, so it is not very low food security. [src:ers-measure]

## The trap

Children add questions and change the count. [src:ers-measure] The service says that in a household with children, two more affirmative answers are needed for very low food security. [src:ers-measure]

## Quick checks

```quarry-quick
- id: nutrition/food-security-and-food-assistance/classify-a-household-from-its-answers/two
  q: A made-up household reports two conditions in the last 12 months. Is it classified as food insecure?
  a: No.
  why: USDA classifies a household as food insecure when it reports three or more conditions.
  cite: ers-measure
- id: nutrition/food-security-and-food-assistance/classify-a-household-from-its-answers/questions
  q: How many questions does the module ask a household with children?
  a: "18."
  why: The service says the module has 10 items for households without children and 18 for households with children.
  cite: ers-measure
```
