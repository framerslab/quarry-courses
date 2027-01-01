---
id: "7d2b484a-7dd9-5ed9-9e4c-11a27b3c776d"
slug: matter-measurement-and-sig-figs
title: Matter, units, and significant figures
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Matter, units, and significant figures

## In plain words

Pick up a glass of water. Chemistry asks two questions about it, or about any stuff in front of you: what kind is it, and how much is there? The stuff is **matter**: anything that has mass and takes up space, such as water, air, a coin or a cake. The second question is answered by a measurement, which has three parts: a number, a unit, and a limit on how finely the tool can read. A scale that shows 70.2 kg reads to the nearest tenth of a kilogram and says nothing about hundredths. The digits a measurement supports are its **significant figures**, and 70.2 has three. An answer worked out from measurements should show the digits they support and no others.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Reading
  - Counted
  - Figures
  rows:
  - - "40.07"
    - "4 0 0 7"
    - "4"
  - - "0.00830"
    - "8 3 0"
    - "3"
  - - "8.30"
    - "8 3 0"
    - "3"
  - - "1,500"
    - "1 5 ? ?"
    - "2 to 4"
  focus: []
caption: Zeros between digits count, zeros in front do not, and zeros at the end count when a decimal point is written. Without a point, 1,500 is unclear.
```

![Values compared in marked rows](./assets/diagrams/matter-measurement-and-sig-figs-picture-1.svg)

## Why it works

A length rounded to 2.3 cm could be anything from 2.25 to 2.35 cm, a blur of about 2 parts in 100. Multiply it by another length and the product carries at least that blur, however many digits the calculator prints. So the factor with the fewest significant figures sets the digits of a product or a quotient. A sum goes by place instead: one mass known only to a tenth of a gram leaves the whole total uncertain in the tenths, however finely the others were read. These rules are a shorthand. A full uncertainty calculation is more exact, and the shorthand is enough for this course.

## The rule

Count from the first digit that is not 0; zeros at the end count when a decimal point is written. **Multiplying or dividing**: the answer keeps as many significant figures as the factor with the fewest. **Adding or subtracting**: the answer stops at the last place that every number reaches. Counted objects and defined equalities, such as 1 m = 100 cm, are exact and set no limit.

## How to do it

1. Write each reading with its unit and with every digit the tool gave, zeros included.
2. Mark the exact numbers, such as 3 samples or 1,000 g in 1 kg. They set no limit.
3. Work the whole calculation with the extra digits in place. After each sum or difference, note the last place you can trust.
4. Round once, at the end. When the first digit you drop is 5 or more, round up; otherwise leave the last kept digit alone.
5. If zeros at the end could be misread, write the answer in scientific notation.

## Table

```quarry-table
head:
- Prefix
- Symbol
- Multiplies the unit by
- Example
rows:
- - mega
  - M
  - "10⁶"
  - "1 Mg = 10⁶ g, a metric ton"
- - kilo
  - k
  - "10³"
  - "1 kg = 10³ g"
- - deci
  - d
  - "10⁻¹"
  - "1 dL = 10⁻¹ L"
- - centi
  - c
  - "10⁻²"
  - "1 cm = 10⁻² m"
- - milli
  - m
  - "10⁻³"
  - "1 mL = 10⁻³ L"
- - micro
  - µ
  - "10⁻⁶"
  - "1 µg = 10⁻⁶ g"
- - nano
  - "n"
  - "10⁻⁹"
  - "1 nm = 10⁻⁹ m"
- - pico
  - p
  - "10⁻¹²"
  - "1 pm = 10⁻¹² m"
```

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/example
title: The mass of one scoop
q: An empty dish weighs 48.216 g on a fine balance. Three equal scoops of salt go into it, and a coarser balance reads 51.83 g for the dish and salt together. What is the mass of one scoop?
steps:
- do: 'Mass of the salt: 51.83 g − 48.216 g = 3.614 g, which can be trusted to the hundredths place.'
  because: In a subtraction the last place that both readings reach is the last one you can trust, and 51.83 stops at the hundredths. So the salt has three significant figures, 3.61, and the 4 is kept only as an extra digit.
- do: 'One scoop: 3.614 g ÷ 3 = 1.20467 g.'
  because: The scoops were counted, so 3 is exact and sets no limit.
- do: 'Round to three significant figures: 1.20 g.'
  because: The mass of the salt had three, and it is the only measured number in the division.
a: "1.20 g"
check: A scoop rounded to 1.20 g lies between 1.195 g and 1.205 g. Three of them weigh between 3.585 g and 3.615 g, and 3.614 g is in that range.
```

## The trap

Rounding in the middle of a calculation, or letting an exact number set the digits. In the scoop example the answer keeps three significant figures, not one, because the 3 scoops were counted and not measured.

## Other ways to see it

```quarry-ways
- label: As a photograph
  text: You can enlarge a photo of a distant sign as much as you like, but a word that was a blur stays a blur. A calculator does the same to a measurement. It prints more digits, and the extra ones say nothing more about the thing you measured.
- label: With numbers
  text: A length rounded to 2.3 cm lies between 2.25 and 2.35 cm. A length rounded to 2.30 cm lies between 2.295 and 2.305 cm, a range ten times as narrow. The final zero is a claim about how finely the ruler was read.
- label: As precision, not accuracy
  text: 'Four darts close together in the wrong corner of the board are precise: they agree with one another. They are not accurate: they miss the target. Significant figures report precision. They cannot show that a scale was badly set and reads 2 g too high every time.'
```

## Going further

```quarry-parts
- title: Sorting matter
  plain: A **pure substance** has the same makeup in every sample of it. A **mixture** holds two or more substances that keep their own identities, in proportions that can vary.
  facts:
  - 'Element: a pure substance that no chemical change can split into simpler ones, such as copper or oxygen.'
  - 'Compound: a pure substance of two or more elements, chemically joined in a fixed ratio. Ordinary water is 11.2% hydrogen and 88.8% oxygen by mass wherever it comes from.'
  - 'Homogeneous mixture, also called a solution: the same throughout, such as sugar water or clean air.'
  - 'Heterogeneous mixture: it has parts you can tell apart, such as gravel in water or a slab of granite.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          M[Matter] --> P[Pure substance]
          M --> X[Mixture]
          P --> E[Element]
          P --> C[Compound]
          X --> H[Homogeneous]
          X --> T[Heterogeneous]
      title: Kinds of matter
    caption: Matter is a pure substance or a mixture. A pure substance is an element or a compound; a mixture is homogeneous or heterogeneous.
- title: Physical and chemical changes
  plain: 'A **physical change** alters the form of a substance and leaves it the same substance: ice melts, and the liquid is water too. A **chemical change** makes a new substance: iron left in the rain turns to rust, and rust is not iron.'
  facts:
  - A physical property, such as color, melting point or density, can be measured without making a new substance.
  - A chemical property, such as how readily something burns, shows only when a new substance forms.
  - 'Bubbles, a new solid, a new color, heat or light can be signs of a chemical change. None of them is proof: water bubbles when it boils, and boiling is a physical change.'
- title: Units and temperature
  plain: Science uses the International System of Units, the SI. Its unit of mass is the kilogram, of length the meter, of time the second and of temperature the kelvin. A prefix in front of a unit multiplies it by a power of ten, as the table shows.
  facts:
  - The liter is not an SI unit, but it is accepted for use with the SI. 1 L = 1,000 cm³, so 1 mL = 1 cm³.
  - Temperature in kelvins = temperature in degrees Celsius + 273.15. A step of 1 K is the same size as a step of 1 °C; only the zero moves.
  - Dry ice at −78 °C is at −78 + 273.15 = 195.15, which is 195 K when kept to the ones place.
```

## Common mistakes

```quarry-counter
- wrong: "0.00830 m has five significant figures, one for each digit after the decimal point."
  why: The zeros in front only say where the point is. Written in millimeters, the same length is 8.30 mm and those zeros are gone.
  right: 'It has three: 8, 3 and the final 0.'
- wrong: "137.2 g + 0.064 g must be cut to two significant figures, because 0.064 has two."
  why: Sums and differences go by place, not by the count of digits.
  right: "137.264 g rounds to 137.3 g: the tenths place is the last one that both masses reach."
- wrong: Dissolving sugar in water is a chemical change, because the sugar disappears.
  why: Let the water dry up and the same sugar is left behind. No new substance formed.
  right: It is a physical change that makes a homogeneous mixture.
```

## Tips

- 1,500 is unclear, but 1.5 × 10³ has two significant figures and 1.500 × 10³ has four. Scientific notation settles it. Some books write 1,500. with a bare point at the end to show four significant figures.
- From kilo to the plain unit to milli to micro to nano, each step down divides by 10³: the powers of ten run 3, 0, −3, −6, −9.

## Reminders

```quarry-remind
- skill: Negative powers of ten
  text: 'A power of −3 moves the decimal point three places to the left: 8.30 × 10⁻³ = 0.00830.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/ladder/rung-1-count-the-digits
  title: 'Rung 1: count the digits'
  q: How many significant figures are in 0.0610 m, in 300.8 g and in 2,400 L?
  steps:
  - do: "0.0610: start at the 6 and count 6, 1, 0. That is three."
    because: The zeros before the 6 only place the decimal point. The final 0 is written after the point, so it was measured.
  - do: "300.8: count 3, 0, 0, 8. That is four."
    because: Zeros between other digits always count.
  - do: "2,400: the 2 and the 4 count, and the zeros cannot be judged."
    because: No decimal point is written, so the zeros may be measured or may only fill places.
  a: |-
    Three
    Four
    Two, three or four: the number is unclear as written
  check: 'In scientific notation the first two are 6.10 × 10⁻² m and 3.008 × 10² g, and every digit in front of the power of ten counts: three and four. The last could be 2.4, 2.40 or 2.400 × 10³ L.'
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/ladder/rung-2-a-product
  title: 'Rung 2: a product'
  q: A label is 4.15 cm wide and 2.3 cm tall. What is its area?
  steps:
  - do: "4.15 cm × 2.3 cm = 9.545 cm²."
    because: Area is width times height.
  - do: 'Round to two significant figures: 9.5 cm².'
    because: "4.15 has three significant figures and 2.3 has two; the smaller count decides."
  a: "9.5 cm²"
  check: The label is at least 4.145 × 2.25 = 9.32625 cm² and under 4.155 × 2.35 = 9.76425 cm². Even the first decimal is a little uncertain, so a second would mean nothing.
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/ladder/rung-3-a-sum
  title: 'Rung 3: a sum'
  q: Three powders weigh 137.2 g, 0.064 g and 5.81 g. What is their total mass?
  steps:
  - do: "137.2 + 0.064 + 5.81 = 143.074."
    because: Add all the digits first.
  - do: 'Round to the tenths: 143.1 g.'
    because: "137.2 stops at the tenths, so nothing after the tenths can be trusted in the sum. The number of significant figures in 0.064 does not matter here."
  a: "143.1 g"
  check: Put every mass at the ends of its rounding, and the total runs from 143.02 g to 143.13 g. Its hundredths are unknown.
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/ladder/rung-4-a-difference-then-a-product
  title: 'Rung 4: a difference, then a product'
  q: Work out (25.46 − 24.9) × 3.215 with the right number of significant figures.
  steps:
  - do: "25.46 − 24.9 = 0.56, trusted only to the tenths: one significant figure."
    because: "24.9 stops at the tenths, and the tenths digit, 5, is the only trusted digit left."
  - do: "0.56 × 3.215 = 1.8004."
    because: Carry the extra digit, 6, through the multiplication.
  - do: 'Round to one significant figure: 2.'
    because: The difference has one significant figure and 3.215 has four; the smaller count decides.
  a: "2"
  check: "24.9 could be from 24.85 to 24.95, so the difference runs from 0.51 to 0.61 and the product from 1.6 to 2.0. Only the ones digit is worth writing. Subtracting two nearly equal readings throws away most of their digits."
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/flash/which-two-kinds-of-matter-are
  q: Which two kinds of matter are pure substances?
  a: Elements and compounds.
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/flash/how-many-significant-figures-are-in
  q: How many significant figures are in 0.05020?
  a: 'Four: 5, 0, 2 and the final 0. The zeros in front do not count.'
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/flash/which-rule-rounds-a-sum-of
  q: Which rule rounds a sum of measurements?
  a: Stop at the last place that every number reaches.
- id: general-chemistry/matter-atoms-and-nomenclature/matter-measurement-and-sig-figs/flash/what-is-196-c-in-kelvins
  q: What is −196 °C in kelvins?
  a: "77 K, because −196 + 273.15 = 77.15, kept to the ones place."
```
