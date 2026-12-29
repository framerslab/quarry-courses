---
id: b17073ad-cbea-5996-96ef-b3a1cea5a3fc
slug: tell-saturated-unsaturated-and-trans-fats-apart
title: Tell saturated, unsaturated and trans fats apart
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: nutrition/carbohydrates-fats-and-protein/tell-saturated-unsaturated-and-trans-fats-apart
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: hawaii-lipids-work
    publisher: University of Hawai‘i at Mānoa Food Science and Human Nutrition Program
    title: 'Human Nutrition: 2020 Edition, How Lipids Work'
    url: https://pressbooks.oer.hawaii.edu/humannutrition2/chapter/5-how-lipids-work/
    accessed: "2026-12-07"
    license: CC BY-NC-SA 4.0. See https://creativecommons.org/licenses/by-nc-sa/4.0/
    section: Triglycerides Structure and Functions; Fatty Acids; Degrees of Saturation; Cis or Trans Fatty Acids?
    attribution: 'University of Hawai‘i at Mānoa Food Science and Human Nutrition Program, Human Nutrition: 2020 Edition, CC BY-NC-SA 4.0'
  - id: fda-label-guide
    publisher: U.S. Food and Drug Administration
    title: How to Understand and Use the Nutrition Facts Label
    url: https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label
    accessed: "2026-12-02"
    license: FDA website text and graphics are in the public domain unless otherwise noted. See https://www.fda.gov/about-fda/about-website/website-policies#linking
    section: "1. Serving Information (Example); 3. Nutrients (Added Sugars and Total Sugars); Nutrients Without a %DV"
---

# Tell saturated, unsaturated and trans fats apart

## In plain words

A fatty acid is a carbon chain with a carboxylic acid group at one end and a methyl group at the other. [src:hawaii-lipids-work] Its carbon atoms bond to each other and to hydrogen atoms. [src:hawaii-lipids-work] **Saturation** says whether the chain holds as many hydrogen atoms as it can. [src:hawaii-lipids-work]

In a **saturated** fatty acid each available carbon bond holds a hydrogen atom, and all the carbon atoms of the chain are joined by single bonds. [src:hawaii-lipids-work] An **unsaturated** fatty acid has one or more double bonds between carbon atoms. [src:hawaii-lipids-work] One double bond makes it **monounsaturated**. [src:hawaii-lipids-work] Two or more make it **polyunsaturated**. [src:hawaii-lipids-work]

Foods high in saturated fatty acids, such as butter and the fat in meat, tend to be solid at room temperature. [src:hawaii-lipids-work] Foods rich in unsaturated fatty acids, such as olive oil, tend to be liquid. [src:hawaii-lipids-work]

## Picture

```quarry-visual
caption: Fatty acids by their double bonds
alt: A table in two columns, fatty acid and double bonds, with one row for each of three kinds of fatty acid.
text: 'A table of three kinds of fatty acid by the double bonds between the carbon atoms of the chain. Saturated: none. Monounsaturated: one. Polyunsaturated: two or more. [src:hawaii-lipids-work]'
drawing:
  kind: value_rows
  params:
    headings:
    - Fatty acid
    - Double bonds
    rows:
    - - Saturated
      - None
    - - Monounsaturated
      - One
    - - Polyunsaturated
      - Two or more
    focus: []
  alt: A table in two columns, fatty acid and double bonds, with one row for each of three kinds of fatty acid.
```

![A table in two columns, fatty acid and double bonds, with one row for each of three kinds of fatty acid.](./assets/diagrams/tell-saturated-unsaturated-and-trans-fats-apart-picture-1.svg)

## Why it works

A **trans** fatty acid has its hydrogen atoms on opposite sides of a double bond. [src:hawaii-lipids-work] Most trans fatty acids do not occur naturally in foods and are a result of **hydrogenation**. [src:hawaii-lipids-work] Hydrogenation adds hydrogen to the double bonds of a vegetable oil and turns it into a semisolid fat. [src:hawaii-lipids-work] Partial hydrogenation leaves the fatty acids less unsaturated rather than saturated. [src:hawaii-lipids-work] Some trans fats do occur naturally, in meat and dairy foods from cows, sheep and goats. [src:hawaii-lipids-work] The FDA guide notes that most uses of artificial trans fat in the United States food supply were phased out as of 2018. [src:fda-label-guide]

The FDA’s sample lasagna label lists Total Fat 9 g, and beneath it Saturated Fat 4.5 g and Trans Fat 0 g. [src:fda-label-guide] Saturated Fat prints a %DV, 23% on the sample label. [src:fda-label-guide] Trans Fat prints none, because the FDA found no sufficient basis to set a Daily Value for it. [src:fda-label-guide]

## The rule

Count the double bonds in the chain. A chain with none is saturated. [src:hawaii-lipids-work] A chain with one is monounsaturated. [src:hawaii-lipids-work] A chain with two or more is polyunsaturated. [src:hawaii-lipids-work] A chain with its hydrogen atoms on opposite sides of a double bond is trans. [src:hawaii-lipids-work]

## How to do it

1. Read the chain of the fatty acid.
2. Count the double bonds between its carbon atoms. [src:hawaii-lipids-work]
3. Name it: none is saturated, one is monounsaturated, and two or more is polyunsaturated. [src:hawaii-lipids-work]
4. At each double bond, check the hydrogen atoms: on opposite sides of the bond, the fatty acid is trans. [src:hawaii-lipids-work]
5. On a label, read Total Fat, then the Saturated Fat and Trans Fat lines beneath it. The sample label lists 9 g, 4.5 g and 0 g. [src:fda-label-guide]

## The trap

Solid or liquid is only a tendency: the textbook names palm oil, a tropical oil, as highly saturated. [src:hawaii-lipids-work] Count the double bonds, not the look of the oil.

## Quick checks

```quarry-quick
- id: nutrition/carbohydrates-fats-and-protein/tell-saturated-unsaturated-and-trans-fats-apart/two-double-bonds
  q: A fatty acid’s chain has two double bonds between carbon atoms. Is it saturated, monounsaturated or polyunsaturated?
  a: Polyunsaturated.
  why: A fatty acid with two or more double bonds is polyunsaturated.
  cite: hawaii-lipids-work
- id: nutrition/carbohydrates-fats-and-protein/tell-saturated-unsaturated-and-trans-fats-apart/fat-lines
  q: The FDA’s sample lasagna label lists Total Fat 9 g, Saturated Fat 4.5 g and Trans Fat 0 g. Which of the two lines beneath Total Fat prints a %DV?
  a: Saturated Fat, at 23% DV. Trans Fat prints none.
  why: The sample label prints 23% DV beside Saturated Fat. The FDA set no Daily Value for trans fat, so its line has no %DV.
  cite: fda-label-guide
```
