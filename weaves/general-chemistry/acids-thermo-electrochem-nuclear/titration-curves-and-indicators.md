---
id: f012e7db-2902-586d-9bb5-0f7e34399ab8
slug: titration-curves-and-indicators
title: Titration curves and indicators
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Titration curves and indicators

## In plain words

To weigh a bag on an old balance you add known weights until it tips. A titration finds out how much acid is in a flask in the same way: you add a strong base, a little at a time, until the two match. The known base sits in a burette, a tall marked tube with a tap, and you read the pH after each addition. (Strong bases burn skin and eyes, so people who do this wear goggles and gloves.) At first the pH creeps up. Then it leaps. (With a very weak or a very dilute acid the leap is too small to use.) The leap marks the **equivalence point**. For an acid with one proton and a base with one OH⁻, that is where the moles of base added equal the moles of acid that were in the flask. With a weak acid the curve tells you one thing more: halfway to that point, the pH is very close to pK_{a}.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Propanoic acid with NaOH
    data:
      values:
      - V: 0
        pH: 2.85
      - V: 1
        pH: 3.44
      - V: 2
        pH: 3.73
      - V: 4
        pH: 4.06
      - V: 7
        pH: 4.35
      - V: 10
        pH: 4.57
      - V: 15
        pH: 4.87
      - V: 20
        pH: 5.17
      - V: 24
        pH: 5.47
      - V: 27
        pH: 5.82
      - V: 28.5
        pH: 6.15
      - V: 29.4
        pH: 6.56
      - V: 29.8
        pH: 7.04
      - V: 29.95
        pH: 7.65
      - V: 30
        pH: 8.9
      - V: 30.05
        pH: 10.16
      - V: 30.2
        pH: 10.76
      - V: 30.6
        pH: 11.23
      - V: 31.5
        pH: 11.62
      - V: 33
        pH: 11.91
      - V: 36
        pH: 12.2
      - V: 40
        pH: 12.4
      - V: 45
        pH: 12.55
    layer:
    - mark: line
      encoding:
        x:
          field: V
          type: quantitative
          title: "0.200 M NaOH added (mL)"
          scale:
            domain:
            - 0
            - 45
        "y":
          field: pH
          type: quantitative
          title: pH
          scale:
            domain:
            - 0
            - 14
    - data:
        values:
        - V: 15
          pH: 4.87
        - V: 30
          pH: 8.9
      mark: point
      encoding:
        x:
          field: V
          type: quantitative
        "y":
          field: pH
          type: quantitative
    - data:
        values:
        - V: 13
          pH: 5.6
          t: halfway 4.87
        - V: 20
          pH: 8.2
          t: equivalence 8.90
      mark: text
      encoding:
        x:
          field: V
          type: quantitative
        "y":
          field: pH
          type: quantitative
        text:
          field: t
caption: The pH of 40.0 mL of 0.150 M propanoic acid (pK_{a} = 4.87) as 0.200 M NaOH is added. At 15 mL, halfway, the pH is 4.87. At 30 mL, equivalence, it is 8.90.
```

![Propanoic acid with NaOH. pH by 0.200 M NaOH added (mL). From 2.85 at 0 up to 12.55 at 45. 4.87 at 15 and 8.9 at 30. Marked: halfway 4.87 and equivalence 8.90.](./assets/diagrams/titration-curves-and-indicators-picture-1.svg)

## Why it works

Close to the equivalence point there is hardly any acid or base left over to hold the pH in place. One drop turns a trace of leftover acid into a trace of leftover base, and [H₃O⁺] falls by several powers of ten. Halfway there, half of the HA has become A⁻, so the ratio [A⁻] ÷ [HA] is 1, its logarithm is 0, and pH ≈ pK_{a}. At equivalence a weak acid has all turned into A⁻, which is a weak base, so the pH there is above 7. A strong acid leaves only a neutral salt, and the pH is 7.00.

## The rule

At the equivalence point of an acid with one proton and a base with one OH⁻, C_{acid} · V_{acid} = C_{base} · V_{base}. For a weak acid titrated with a strong base, at half that volume of base, pH ≈ pK_{a}, as long as far more HA and A⁻ are present than H₃O⁺ and OH⁻. At 25 °C the pH at equivalence is 7.00 for a strong acid with a strong base, above 7 for a weak acid with a strong base, and below 7 for a weak base with a strong acid.

## How to do it

1. Work out the moles of acid at the start, and the volume of base that brings the same number of moles.
2. For the volume you are asked about, subtract: moles of acid minus moles of base added.
3. Decide the stage from what is left, and use its row in the table.
4. Whenever you need a concentration, divide by the total volume, flask plus added base.
5. Choose an indicator whose color change falls inside the leap.

## Table

```quarry-table
head:
- Stage, weak acid with strong base
- In the flask
- How to find the pH
rows:
- - Start
  - HA
  - 'weak acid: x ≈ √{K_{a} · C} when x is small beside C'
- - Before equivalence
  - HA and A⁻
  - pH = pK_{a} + log₁₀[[ [A⁻] | [HA] ]], unless one of the two is nearly gone
- - Halfway
  - HA and A⁻ in equal amounts
  - pH ≈ pK_{a}
- - Equivalence
  - A⁻
  - 'weak base: K_{b} = K_{w} ÷ K_{a}, in the total volume'
- - After equivalence
  - A⁻ and leftover OH⁻
  - the leftover OH⁻ alone, once there is clearly more of it than A⁻ makes
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/example
title: An unknown acid
q: "25.00 mL of a solution of an unknown weak acid, with one proton to give, is titrated with 0.1250 M NaOH. The pH leaps at 18.40 mL. When 9.20 mL had been added, the pH was 4.20. Find the concentration of the acid and its K_{a}."
steps:
- do: 'Moles of base at the leap: 0.1250 mol/L × 0.01840 L = 2.300 × 10⁻³ mol.'
  because: Moles are molarity times liters.
- do: The flask held 2.300 × 10⁻³ mol of acid, so C = [[2.300 × 10⁻³ mol|0.02500 L]] = 0.09200 M.
  because: At equivalence the moles match, and each acid gives one proton.
- do: "9.20 mL is half of 18.40 mL, so pK_{a} = 4.20 and K_{a} = 10^{−4.20} = 6.3 × 10⁻⁵."
  because: Halfway to equivalence, pH ≈ pK_{a}.
a: "0.09200 M\nK_{a} = 6.3 × 10⁻⁵"
check: C · V for the acid is 0.09200 × 25.00 = 2.300 mmol, and for the base 0.1250 × 18.40 = 2.300 mmol. And −log₁₀(6.3 × 10⁻⁵) = 4.20.
```

## The trap

Using the starting volume at the equivalence point. Base has been added, so the solution is bigger. In rung 3, 6.00 mmol sits in 70.0 mL, not in 40.0 mL.

## Other ways to see it

```quarry-ways
- label: As a count of moles
  text: 'Say the flask starts with 6.0 mmol of HA (1 mmol is a thousandth of a mole). After 2.0 mmol of OH⁻ there are 4.0 of HA and 2.0 of A⁻. After 3.0 there are 3.0 of each: halfway. After 6.0 there is no HA, only 6.0 of A⁻: equivalence. After 6.4 there is 0.4 of OH⁻ with nothing left to react with.'
- label: By the shape of the curve
  text: A weak acid starts higher than a strong one of the same concentration, runs through a flat stretch where HA and A⁻ together act as a buffer, then leaps through a shorter range. Once there is a clear excess of base the two curves run together, because leftover OH⁻ sets the pH in both flasks.
```

## Going further

```quarry-parts
- title: Choosing an indicator
  plain: An **indicator** is a dye, most often a weak acid, whose two forms, HIn and In⁻, have different colors. A drop or two is enough to see and too little to disturb the titration. Its color turns over about two units of pH, around the pK_{a} of the dye. The one you want turns inside the leap of your curve.
  facts:
  - 'Methyl red: red to yellow from pH 4.2 to 6.2.'
  - 'Bromothymol blue: yellow to blue from pH 6.0 to 7.6.'
  - 'Phenolphthalein: colorless to pink-red from pH 8.0 to 10.0.'
```

## Common mistakes

```quarry-counter
- wrong: Every titration has its equivalence point at pH 7.
  why: Equivalence means the moles match. It does not mean the solution is neutral.
  right: Look at what is left in the flask. A⁻ from a weak acid makes it basic, and BH⁺ from a weak base makes it acidic.
- wrong: A weak acid needs less base than a strong acid of the same volume and concentration.
  why: The base takes every proton, including those the weak acid was holding on to.
  right: If each molecule gives the same number of protons, the same moles of acid need the same moles of base. Only the shape of the curve differs.
```

## Tips

- The pH is under pK_{a} while HA is ahead of A⁻, and over it once A⁻ is ahead. In an ordinary titration of a weak acid with a strong base, the turn comes close to halfway.
- The equivalence point is a fact about moles. The end point is where the indicator turns. A good indicator puts the two within a drop of each other.

## Reminders

```quarry-remind
- skill: Buffers, the common ion, and solubility
  text: With HA and A⁻ both present, pH = pK_{a} + log₁₀[[ [A⁻] | [HA] ]], and moles can stand in for concentrations.
- skill: Weak acids, weak bases, and their salts
  text: For a weak base alone, [OH⁻] is close to √{K_{b} · C}, and pH = 14.00 − pOH at 25 °C.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/ladder/rung-1-the-volume-that-matches
  title: 'Rung 1: the volume that matches'
  q: How many milliliters of 0.0800 M KOH bring 20.0 mL of 0.120 M HNO₃ to its equivalence point, and what is the pH there at 25 °C?
  steps:
  - do: 'Acid: 20.0 mL × 0.120 M = 2.40 mmol.'
    because: Milliliters times molarity gives millimoles.
  - do: 'Base: 2.40 mmol ÷ 0.0800 M = 30.0 mL.'
    because: One KOH for each HNO₃.
  - do: 'The flask holds K⁺ and NO₃⁻ in water: pH 7.00.'
    because: They come from a strong base and a strong acid, so neither changes the water.
  a: "30.0 mL, pH 7.00"
  check: "30.0 × 0.0800 = 2.40 mmol, the same as the acid."
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/ladder/rung-2-before-equivalence
  title: 'Rung 2: before equivalence'
  q: "40.0 mL of 0.150 M propanoic acid (pK_{a} = 4.87) is titrated with 0.200 M NaOH. Find the volume at equivalence and the pH after 20.0 mL of base."
  steps:
  - do: 'Acid: 40.0 × 0.150 = 6.00 mmol. Equivalence: 6.00 ÷ 0.200 = 30.0 mL.'
    because: The moles must match.
  - do: 'After 20.0 mL: 4.00 mmol of OH⁻ added, so A⁻ = 4.00 mmol and HA = 6.00 − 4.00 = 2.00 mmol.'
    because: Each OH⁻ turns one HA into A⁻.
  - do: pH = 4.87 + log₁₀[[4.00|2.00]] = 4.87 + 0.30 = 5.17.
    because: Both partners are present, so it is a buffer.
  a: Equivalence at 30.0 mL; pH 5.17 at 20.0 mL
  check: "10^{5.17 − 4.87} = 10^{0.30} ≈ 2.0, the ratio 4.00 ÷ 2.00. And 20.0 mL is past halfway (15.0 mL), so the pH must be above 4.87."
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/ladder/rung-3-at-equivalence
  title: 'Rung 3: at equivalence'
  q: In the same titration, 30.0 mL of 0.200 M NaOH brings 40.0 mL of 0.150 M propanoic acid (K_{a} = 1.34 × 10⁻⁵) to equivalence. Find the pH there at 25 °C, and choose between methyl red (color change from pH 4.2 to 6.2) and phenolphthalein (8.0 to 10.0).
  steps:
  - do: The flask holds 6.00 mmol of A⁻ in 40.0 + 30.0 = 70.0 mL, so [A⁻] = 0.0857 M.
    because: Concentrations use the total volume.
  - do: K_{b} = [[1.0 × 10⁻¹⁴|1.34 × 10⁻⁵]] = 7.5 × 10⁻¹⁰.
    because: A⁻ is a weak base, and K_{a} · K_{b} = K_{w}.
  - do: '[OH⁻] = √{(7.5 × 10⁻¹⁰)(0.0857)} = 8.0 × 10⁻⁶ M, pOH = 5.10, pH = 8.90.'
    because: Weak base in water, with the usual shortcut.
  - do: Phenolphthalein.
    because: It turns between 8.0 and 10.0, which holds 8.90. Methyl red would have finished turning by pH 6.2, before the leap.
  a: pH 8.90; phenolphthalein
  check: "10^{−5.10} ≈ 7.9 × 10⁻⁶ M, and (7.9 × 10⁻⁶)² ÷ 0.0857 = 7.3 × 10⁻¹⁰, which is K_{b} within rounding. A weak acid with a strong base must come out above 7."
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/ladder/rung-4-a-weak-base-in-the-flask
  title: 'Rung 4: a weak base in the flask'
  q: "50.0 mL of 0.120 M ammonia (K_{b} = 1.8 × 10⁻⁵) is titrated with 0.200 M HCl. Find the pH at the equivalence point at 25 °C, and choose between methyl red and phenolphthalein."
  steps:
  - do: 'Ammonia: 50.0 × 0.120 = 6.00 mmol, so equivalence is at 6.00 ÷ 0.200 = 30.0 mL of acid.'
    because: NH₃ + H₃O⁺ → NH₄⁺ + H₂O, one for one.
  - do: 'The flask holds 6.00 mmol of NH₄⁺ in 80.0 mL: 0.0750 M.'
    because: All the ammonia has taken a proton.
  - do: K_{a} = [[1.0 × 10⁻¹⁴|1.8 × 10⁻⁵]] = 5.6 × 10⁻¹⁰, so [H₃O⁺] = √{(5.6 × 10⁻¹⁰)(0.0750)} = 6.5 × 10⁻⁶ M and pH = 5.19.
    because: NH₄⁺ is a weak acid.
  - do: Methyl red.
    because: It turns between 4.2 and 6.2, which holds 5.19.
  a: pH 5.19; methyl red
  check: "10^{−5.19} ≈ 6.5 × 10⁻⁶ M, and (6.5 × 10⁻⁶)² ÷ 0.0750 = 5.6 × 10⁻¹⁰, the K_{a} of NH₄⁺. A weak base with a strong acid must come out below 7, so this curve leaps down."
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/flash/what-is-equal-at-the-equivalence
  q: What is equal at the equivalence point of an acid with one proton and a base with one OH⁻?
  a: The moles of base added and the moles of acid that were in the flask.
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/flash/a-titration-needs-24-0-ml-of
  q: A weak acid with one proton needs 24.0 mL of a strong base to reach equivalence. At what volume do you read pK_{a}?
  a: At 12.0 mL, halfway, where pH ≈ pK_{a}.
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/flash/why-is-the-ph-above-7
  q: Why is the pH above 7 when a weak acid has been matched by a strong base?
  a: The flask holds A⁻, a weak base, and it makes OH⁻ in water.
- id: general-chemistry/acids-thermo-electrochem-nuclear/titration-curves-and-indicators/flash/how-do-you-choose-an-indicator
  q: How do you choose an indicator?
  a: Take one whose color change falls inside the leap of the curve.
```

## More pictures

```quarry-visuals
- kind: vega_lite
  params:
    spec:
      title: Strong acid and weak acid
      data:
        values:
        - V: 0
          pH: 2.85
        - V: 2
          pH: 3.73
        - V: 7
          pH: 4.35
        - V: 15
          pH: 4.87
        - V: 24
          pH: 5.47
        - V: 28.5
          pH: 6.15
        - V: 29.8
          pH: 7.04
        - V: 30
          pH: 8.9
        - V: 30.2
          pH: 10.76
        - V: 31.5
          pH: 11.62
        - V: 36
          pH: 12.2
        - V: 45
          pH: 12.55
      layer:
      - mark: line
        encoding:
          x:
            field: V
            type: quantitative
            title: "0.200 M NaOH added (mL)"
            scale:
              domain:
              - 0
              - 45
          "y":
            field: pH
            type: quantitative
            title: pH
            scale:
              domain:
              - 0
              - 14
      - data:
          values:
          - V: 0
            pH: 0.82
          - V: 7
            pH: 1.01
          - V: 15
            pH: 1.26
          - V: 24
            pH: 1.73
          - V: 28.5
            pH: 2.36
          - V: 29.8
            pH: 3.24
          - V: 30
            pH: 7
          - V: 30.2
            pH: 10.76
          - V: 31.5
            pH: 11.62
          - V: 36
            pH: 12.2
          - V: 45
            pH: 12.55
        mark:
          type: line
          strokeDash:
          - 5
          - 3
        encoding:
          x:
            field: V
            type: quantitative
          "y":
            field: pH
            type: quantitative
      - data:
          values:
          - V: 13
            pH: 5.6
            t: propanoic acid
          - V: 13
            pH: 1.9
            t: HCl
        mark: text
        encoding:
          x:
            field: V
            type: quantitative
          "y":
            field: pH
            type: quantitative
          text:
            field: t
  caption: "40.0 mL of 0.150 M acid each time. The solid line is propanoic acid, the dashed line HCl. Both reach equivalence at 30 mL. HCl starts lower, leaps further, and passes pH 7.00 there."
```

![Strong acid and weak acid. pH by 0.200 M NaOH added (mL). Solid line: from 2.85 at 0 up to 12.55 at 45. Dashed line: from 0.82 at 0 up to 12.55 at 45. Marked: propanoic acid and HCl.](./assets/diagrams/titration-curves-and-indicators-picture-2.svg)
