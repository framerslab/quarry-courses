---
id: e4dcfda1-fa13-5490-b6da-9fb48164ef3d
slug: name-what-fda-reviews-before-a-supplement-is-sold
title: Name what FDA reviews before a supplement is sold
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/claims-on-food-labels-and-dietary-supplements/name-what-fda-reviews-before-a-supplement-is-sold
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-supp
    publisher: U.S. Food and Drug Administration
    title: Questions and Answers on Dietary Supplements
    url: https://www.fda.gov/food/information-consumers-using-dietary-supplements/questions-and-answers-dietary-supplements
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: What is a dietary supplement?; What is FDA's role ...?; When must a manufacturer or distributor notify FDA ...?; What information must the manufacturer disclose on the label ...?; Are dietary supplement serving sizes standardized ...?; Does FDA routinely analyze ...?; Is it legal to market ...?
  - id: fda-ndi
    publisher: U.S. Food and Drug Administration
    title: New Dietary Ingredients in Dietary Supplements - Background for Industry
    url: https://www.fda.gov/food/new-dietary-ingredient-ndi-notification-process/new-dietary-ingredients-dietary-supplements-background-industry
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: What is a "new dietary ingredient"?
  - id: ods
    publisher: National Institutes of Health, Office of Dietary Supplements
    title: 'Dietary Supplements: What You Need to Know'
    url: https://ods.od.nih.gov/factsheets/WYNTK-Consumer/
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: The Dietary Supplement Label; Quality; Federal Regulation of Dietary Supplements
  - id: fda-claims
    publisher: U.S. Food and Drug Administration
    title: Label Claims for Conventional Foods and Dietary Supplements
    url: https://www.fda.gov/food/nutrition-food-labeling-and-critical-foods/label-claims-conventional-foods-and-dietary-supplements
    accessed: "2026-12-07"
    license: A work of the U.S. federal government, cited for facts in the course's own words.
    section: Health Claims; Nutrient Content Claims; Structure/Function Claims and Related Dietary Supplement Claims
---

# Name what FDA reviews before a supplement is sold

## In plain words

FDA says that under the 1994 Act it does not have the authority to approve dietary supplements before they are marketed. [src:fda-supp] The NIH Office of Dietary Supplements says medicines must be approved by FDA before they can be sold, and supplements do not require this approval. [src:ods] FDA says the firm is responsible for making sure its supplements are not adulterated or misbranded, and that FDA is generally limited to enforcement after products reach the market. [src:fda-supp]

A supplement with a **new dietary ingredient**, one not marketed in the United States in a dietary supplement before October 15, 1994, needs a notification with safety information to FDA. [src:fda-ndi] [src:fda-supp] The notification is due at least 75 days before the product is introduced or delivered for introduction into interstate commerce, unless the ingredient is in the food supply in a form not chemically altered. [src:fda-supp] A structure/function claim on a supplement is not approved by FDA, and the firm must notify FDA of the claim's text no later than 30 days after marketing the supplement with it. [src:fda-claims]

## Picture

```quarry-visual
caption: Two notices FDA's pages name for supplements, and when each is due [src:fda-supp] [src:fda-claims]
alt: A table in two columns, notice to FDA and when it is due, with two rows.
text: 'A table of two notices to FDA: a new dietary ingredient''s notification at least 75 days before the product is introduced or delivered for introduction into interstate commerce, and a structure/function claim''s text no later than 30 days after marketing with the claim. [src:fda-supp] [src:fda-claims]'
drawing:
  kind: value_rows
  params:
    headings:
    - Notice to FDA
    - Due
    rows:
    - - New ingredient
      - "75+ days before"
    - - S/F claim text
      - "30 days after"
    focus: []
  alt: A table in two columns, notice to FDA and when it is due, with two rows.
```

![A table in two columns, notice to FDA and when it is due, with two rows.](./assets/diagrams/name-what-fda-reviews-before-a-supplement-is-sold-picture-1.svg)

## Why it works

FDA says it does not test dietary supplements before they are sold. [src:fda-supp] The NIH Office of Dietary Supplements says independent organizations offer quality testing and seals, and that these seals do not guarantee that a product is safe or effective. [src:ods]

## The rule

Name the notice and count the days: unless the ingredient is in the food supply in a form not chemically altered, a new dietary ingredient's notification goes in at least 75 days before the product is introduced or delivered for introduction into interstate commerce. [src:fda-supp] A structure/function claim's text goes in no later than 30 days after marketing with the claim. [src:fda-claims]

## How to do it

1. Start from a made-up supplement with a new dietary ingredient that is not in the food supply, first delivered for introduction into interstate commerce on day 100 of a year. [src:fda-supp]
2. Count back 75 days: 100 − 75 = 25, so the notification is due by day 25 at the latest. [src:fda-supp]
3. If it is marketed with a structure/function claim from day 100, count forward 30 days: 100 + 30 = 130, so the claim's notice is due by day 130. [src:fda-claims]

## The trap

A structure/function claim on a supplement is not an FDA finding. [src:fda-claims] FDA says that when a supplement's label carries one, it must also carry a disclaimer that FDA has not evaluated the claim and that the product is not meant for diagnosing, treating, curing or preventing any disease, which only a drug can legally claim. [src:fda-claims]

## Quick checks

```quarry-quick
- id: nutrition/claims-on-food-labels-and-dietary-supplements/name-what-fda-reviews-before-a-supplement-is-sold/approve
  q: By FDA's page, does FDA approve dietary supplements before they are marketed?
  a: No.
  why: FDA says that under the 1994 Act it does not have the authority to approve them before they are marketed.
  cite: fda-supp
- id: nutrition/claims-on-food-labels-and-dietary-supplements/name-what-fda-reviews-before-a-supplement-is-sold/day-200
  q: A made-up supplement contains a new dietary ingredient that is not in the food supply. It is first delivered for introduction into interstate commerce on day 200. By which day must its notification reach FDA at the latest?
  a: Day 125.
  why: 'At least 75 days before: 200 − 75 = 125.'
  cite: fda-supp
```
