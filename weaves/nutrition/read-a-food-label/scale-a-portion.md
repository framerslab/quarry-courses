---
id: e635279f-8632-5384-8c6b-11f7be6479d0
slug: scale-a-portion
title: Scale a label amount to a portion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/read-a-food-label/scale-a-portion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fda-serving-size
    publisher: U.S. Food and Drug Administration
    title: Serving Size on the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/serving-size-nutrition-facts-label
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Size on the Nutrition Facts Label
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label#ServingInformation
    accessed: "2026-11-25"
    license: Public domain unless otherwise noted
    section: Serving Information and The Percent Daily Value
---

# Scale a label amount to a portion

## In plain words

Imagine a strip of four stickers. Half a strip has two stickers. A full strip and a half strip give you six. Use the same idea to work out an amount from the fictional label below.

A **portion** is the amount of food in the example. On a U.S. Nutrition Facts label, the **serving size** tells you how much food counts as one serving. Look near the top for a measure such as one piece and the amount of food in grams (g). [src:fda-serving-size]

**Per serving** means for one serving. On the FDA’s sample label, the Sodium row gives the **nutrient amount** for one serving. It lists that amount in milligrams (mg). [src:fda-label-guide]

Read the fictional label below as “one 40 g piece has 120 mg of sodium.” The example portion is 60 g of food. Look up the serving size and the sodium row before you calculate. Remember what the units measure here. Grams describe the whole piece of food, and milligrams describe the sodium in it.

## Picture

```quarry-visual
caption: Scale food and sodium together
alt: The 60 g portion is 40 g plus 20 g. The corresponding sodium amounts are 120 mg and 60 mg, for 180 mg in all.
text: The 60 g portion is 40 g plus 20 g. The corresponding sodium amounts are 120 mg and 60 mg, for 180 mg in all.
drawing:
  kind: portion_label
  params:
    serving_g: 40
    extra_g: 20
    sodium_mg: 120
  alt: A wrapper lists 120 mg sodium for one 40 g piece. A plate holds one whole bar and half a bar. A brace groups them as 60 g of food and 180 mg sodium.
```

![A wrapper lists 120 mg sodium for one 40 g piece. A plate holds one whole bar and half a bar. A brace groups them as 60 g of food and 180 mg sodium.](./assets/diagrams/scale-a-portion-picture-1.svg)

## Food labels

```quarry-labels
- id: portion
  caption: Fictional portion label
  alt: One piece weighs 40 g. It lists 120 mg of sodium per serving.
  text: One piece weighs 40 g. It lists 120 mg of sodium per serving.
  serving:
    value: "40"
    unit: g
  rows:
  - id: sodium
    label: Sodium
    amount:
      value: "120"
      unit: mg
```

## Why it works

In the FDA’s label guide, the two-serving example doubles the nutrient amounts listed for one serving. [src:fda-label-guide]

In the fictional examples, treat the label numbers as exact and imagine the sodium spread evenly through the food. Each half of a serving then has half the sodium. A quarter is one of four equal parts and can be written as 0.25.

## The rule

To **scale** an amount is to multiply it by a number called a **multiplier**. Divide the grams of food in the portion by the grams of food in one serving. The gram units cancel because both numbers measure food in grams. The multiplier has no mass unit and tells you how many servings the portion represents. A multiplier of 1.5 means one and a half servings.

In these fictional examples, multiply the nutrient amount for one serving by that multiplier. Keep the unit from the nutrient row on the answer.

## How to do it

1. On the fictional label, find the serving size in grams of food and the sodium amount in milligrams per serving.
2. Divide the grams of food in the portion by the grams of food in one serving.
3. Multiply the sodium amount by the multiplier you found. Write the result in milligrams of sodium.

## Worked example

```quarry-example
- id: nutrition/read-a-food-label/scale-a-portion/sixty-gram-portion
  title: Sodium in a 60 g portion
  kind: scale
  places: 0
  results:
  - label: portion
    amount:
      value: "180"
      unit: mg
    row: sodium
  text: Divide 60 g by 40 g to get 1.5. Multiply 120 mg by 1.5. Or add the 120 mg for one serving and the 60 mg for half a serving.
  portion:
    value: "60"
    unit: g
```

## The trap

Dividing 60 g of food by 120 mg of sodium mixes the food amount with the nutrient amount. Use the two food amounts, 60 g and 40 g, to find the multiplier. Bring in the 120 mg of sodium when you multiply.

## Quick checks

```quarry-quick
- id: nutrition/read-a-food-label/scale-a-portion/scale-a-portion-multiplier
  q: The first fictional label lists 120 mg of sodium for 40 g of food. For a 60 g portion, what is the multiplier and what unit belongs on the sodium answer?
  a: "1.5 (one and a half servings). The sodium answer is in mg."
  why: Dividing 60 g of food by 40 g of food gives 1.5. The sodium amount on the label is in milligrams.
  cite: fda-label-guide
- id: nutrition/read-a-food-label/scale-a-portion/scale-a-portion-smaller-portion
  q: A different fictional label lists 200 mg of sodium per 80 g serving. How much sodium is in a 20 g portion of that example food?
  a: "50 mg of sodium"
  why: A 20 g portion is one quarter of an 80 g serving because 20 g ÷ 80 g = 0.25. One quarter of 200 mg is 50 mg.
  cite: fda-label-guide
```
