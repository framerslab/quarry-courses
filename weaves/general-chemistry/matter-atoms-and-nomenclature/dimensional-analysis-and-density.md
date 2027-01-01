---
id: "5fb9a364-262d-5d09-9719-bf4fbd190f55"
slug: dimensional-analysis-and-density
title: Dimensional analysis and density
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Dimensional analysis and density

## In plain words

A shelf 2 m long is also 200 cm long. You can change the unit of a measurement without changing the amount. Since 1 m and 100 cm are the same length, the fraction [[100 cm|1 m]] has equal amounts on top and bottom, so it is worth 1, and multiplying by 1 changes nothing but the label. A fraction like this is a **conversion factor**. Lining up conversion factors so that the units you do not want cancel is called **dimensional analysis**. **Density** fits in the same chain. It is the mass of one unit of volume: if each milliliter of an oil has a mass of 0.92 g, then [[0.92 g|1 mL]] turns any volume of that oil into a mass.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Start
    - "0.750 L"
  - - × 1,000 mL/L
    - "750. mL"
  - - × 0.920 g/mL
    - "690. g"
  - - ÷ 1,000 g/kg
    - "0.690 kg"
caption: 'A bottle of oil, from liters to kilograms: each factor cancels the unit before it and leaves the next one. The bare point after 750 and 690 shows that the final zero counts, so each has three significant figures.'
```

![A calculation drawn in stages](./assets/diagrams/dimensional-analysis-and-density-picture-1.svg)

## Why it works

Units multiply and cancel the way numbers do: grams over grams divide to 1. So the unit left at the end tells you what you have found, and a wrong unit there means that a factor is upside down or missing. Density can serve as a factor because it does not depend on how much you have. Two liters of the oil have twice the mass and twice the volume of one liter, and the 2s cancel in [[mass|volume]]. A property like that is **intensive**. Mass and volume, which grow with the sample, are **extensive**.

## The rule

Amount in the new unit = amount in the old unit × [[new unit|old unit]], where the top and the bottom are equal amounts. (Temperature scales do not convert this way: from degrees Celsius to kelvins you add 273.15.) For an area or a volume, square or cube the whole factor, number and unit together. Density is d = [[m|V]], so m = d × V and V = [[m|d]].

## How to do it

1. Write the amount you are given with its unit, and write the unit the answer needs.
2. List what connects the two: equalities such as 1 kg = 1,000 g, and rates such as a density, which pairs a mass with a volume.
3. Turn each of them into a fraction, with the unit you want to remove on the opposite side of the line.
4. Cancel the units first. Touch the numbers only when the unit left over is the one you need.
5. Judge the size: the same amount in a smaller unit needs a larger number.

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/example
title: The mass of a bottle of oil
q: A bottle holds 0.750 L of cooking oil with a density of 0.920 g/mL. What is the mass of the oil in kilograms?
steps:
- do: 'Plan the units: L → mL → g → kg.'
  because: The density speaks in milliliters and grams, so the liters have to become milliliters before it can be used.
- do: "0.750 L × [[1,000 mL|1 L]] × [[0.920 g|1 mL]] × [[1 kg|1,000 g]]."
  because: 'Each unit to be removed stands on top once and on the bottom once: L, then mL, then g.'
- do: "0.750 × 1,000 × 0.920 ÷ 1,000 = 0.690, so the mass is 0.690 kg."
  because: Only kilograms are left. The two measured numbers have three significant figures each, and the factors of 1,000 are exact.
a: "0.690 kg"
check: "1 L is 1,000 mL and 1 kg is 1,000 g, so 0.920 g/mL is the same density as 0.920 kg/L. Then 0.750 L × 0.920 kg/L = 0.690 kg."
```

## The trap

Converting a volume with a factor meant for a length. 1 m is 100 cm, but 1 m³ is (100 cm)³ = 1,000,000 cm³, so the whole factor has to be cubed.

## Other ways to see it

```quarry-ways
- label: As trading money for tokens
  text: A token costs 4 dollars, and you have 20 dollars. 20 dollars × [[1 token|4 dollars]] = 5 tokens. The dollars go on the bottom because they are what you want to get rid of.
- label: As one stretch of time
  text: "2.5 h × [[60 min|1 h]] = 150 min. The number changed and the unit changed, and the stretch of time stayed the same. That is what multiplying by a fraction worth 1 does."
- label: As packing
  text: 'Two suitcases of the same size can weigh very different amounts, depending on what is packed in them. Density compares equal spaces: grams in one milliliter of this against grams in one milliliter of that.'
```

## Common mistakes

```quarry-counter
- wrong: "3.4 g × [[1 g|1,000 mg]] = 0.0034 mg."
  why: Nothing cancels here. The unit that comes out is g²/mg, which shows that the factor is upside down.
  right: "3.4 g × [[1,000 mg|1 g]] = 3.4 × 10³ mg."
- wrong: Cutting a metal bar in half halves its density.
  why: Each half has half the mass and also half the volume, so the 2s cancel.
  right: Each half has the density of the whole bar. Density is intensive.
```

## Tips

- Read a density aloud as a sentence: 0.920 g/mL says that each milliliter has a mass of 0.920 g.
- For equal masses, the denser material takes up less space, because V = [[m|d]] has the density on the bottom.
- A density belongs to a temperature. Most substances swell a little when they are warmed, so the same mass fills more space and the density falls.

## Reminders

```quarry-remind
- skill: Significant figures in a product
  text: The measured factor with the fewest significant figures sets the digits. Defined equalities, such as 1 L = 1,000 mL, set no limit.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/ladder/rung-1-one-factor
  title: 'Rung 1: one factor'
  q: Write 3.4 g in milligrams.
  steps:
  - do: "1 g = 1,000 mg, so use [[1,000 mg|1 g]]."
    because: Grams have to cancel, so they go on the bottom.
  - do: "3.4 g × [[1,000 mg|1 g]] = 3.4 × 10³ mg."
    because: "3.4 has two significant figures, and scientific notation shows them."
  a: "3.4 × 10³ mg"
  check: 'Go back: 3.4 × 10³ mg ÷ 1,000 mg per gram = 3.4 g. A milligram is smaller than a gram, so the number had to grow.'
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/ladder/rung-2-from-prefix-to-prefix
  title: 'Rung 2: from prefix to prefix'
  q: A dust grain is 5.20 × 10⁴ nm wide. Write the width in micrometers.
  steps:
  - do: "5.20 × 10⁴ nm × [[10⁻⁹ m|1 nm]] = 5.20 × 10⁻⁵ m."
    because: 'Go through the plain unit, the meter: nano means 10⁻⁹.'
  - do: "5.20 × 10⁻⁵ m × [[1 µm|10⁻⁶ m]] = 5.20 × 10¹ µm = 52.0 µm."
    because: Micro means 10⁻⁶, and dividing by 10⁻⁶ adds 6 to the exponent.
  a: "52.0 µm"
  check: A micrometer is 1,000 nm, and 52,000 ÷ 1,000 = 52.0.
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/ladder/rung-3-a-cubed-factor
  title: 'Rung 3: a cubed factor'
  q: A storage tank holds 0.0450 m³ of water. How many liters is that?
  steps:
  - do: "0.0450 m³ × ([[100 cm|1 m]])³ = 0.0450 × 10⁶ cm³ = 4.50 × 10⁴ cm³."
    because: 'A cubic meter is 100 cm long, 100 cm wide and 100 cm tall, so the factor is used three times: 100³ = 10⁶.'
  - do: "4.50 × 10⁴ cm³ = 4.50 × 10⁴ mL, and × [[1 L|1,000 mL]] gives 45.0 L."
    because: "1 cm³ and 1 mL are the same volume."
  a: "45.0 L"
  check: A cubic meter is 1,000,000 cm³ ÷ 1,000 cm³ per liter = 1,000 L, and 0.0450 × 1,000 = 45.0.
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/ladder/rung-4-a-density-from-two-water-levels
  title: 'Rung 4: a density from two water levels'
  q: A solid stone that soaks up no water weighs 61.84 g. Lowered right under the water in a measuring cylinder, with no bubbles on it, it raises the water level from 40.5 mL to 63.2 mL. What is the density of the stone?
  steps:
  - do: 'Volume of the stone: 63.2 mL − 40.5 mL = 22.7 mL.'
    because: The stone pushes aside its own volume of water. Both levels stop at the tenths, so the difference does too.
  - do: d = [[61.84 g|22.7 mL]] = 2.7242 g/mL.
    because: Density is mass divided by volume.
  - do: 'Round to three significant figures: 2.72 g/mL.'
    because: "22.7 has three and 61.84 has four."
  a: "2.72 g/mL"
  check: "2.72 g/mL × 22.7 mL = 61.7 g, close to the 61.84 g on the scale. If the volume were a tenth of a milliliter off, the density would be 2.74 or 2.71 g/mL, so the third digit is the last one worth writing."
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/ladder/rung-5-two-rates-in-one-chain
  title: 'Rung 5: two rates in one chain'
  q: A pump moves 2.5 mL of salt water every second, and each milliliter holds 0.040 g of salt. How many kilograms of salt pass through it in exactly 1 hour?
  steps:
  - do: "1 h = 3,600 s."
    because: 'The pump is timed in seconds: 60 minutes of 60 seconds.'
  - do: "3,600 s × [[2.5 mL|1 s]] × [[0.040 g|1 mL]] = 360 g."
    because: Seconds cancel, then milliliters cancel, and grams are left.
  - do: "360 g × [[1 kg|1,000 g]] = 0.36 kg."
    because: "2.5 and 0.040 have two significant figures each; the hour is given as exact."
  a: "0.36 kg"
  check: Each second carries 2.5 × 0.040 = 0.10 g of salt, and 3,600 seconds carry 360 g.
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/flash/how-many-cubic-centimeters-are-in
  q: How many cubic centimeters are in 1 mL?
  a: 'Exactly 1: a milliliter and a cubic centimeter are the same volume.'
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/flash/where-does-the-unit-you-want
  q: Where does the unit you want to remove go in a conversion factor?
  a: On the opposite side of the fraction line, so that it cancels.
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/flash/what-volume-of-oil-at-0-92
  q: What volume of oil at 0.92 g/mL has a mass of 23 g?
  a: "25 mL, because V = [[m|d]] = 23 ÷ 0.92 = 25."
- id: general-chemistry/matter-atoms-and-nomenclature/dimensional-analysis-and-density/flash/is-density-intensive-or-extensive
  q: Is density intensive or extensive?
  a: 'Intensive: it does not depend on how much you have.'
```
