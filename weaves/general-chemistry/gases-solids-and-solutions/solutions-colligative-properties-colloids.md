---
id: "2039d777-6865-5138-a4e0-e8690751d0f2"
slug: solutions-colligative-properties-colloids
title: Solutions, colligative laws, colloids
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Solutions, colligative laws, colloids

## In plain words

Salt melts ice on a winter road because salt water freezes at a lower temperature than pure water. Dissolved particles make the solvent less ready to leave the liquid, whether it would join the ice or go off as vapor. So a solution freezes lower and boils higher than the pure solvent. What matters is how many particles are dissolved in a given amount of solvent, not what they are. A property that depends only on that count is a **colligative property**. The count is taken as **molality**, m: the moles of solute for each kilogram of solvent. Soluble salts split into ions, so one mole of NaCl gives two moles of particles. The number of particles that each formula unit gives is the **van't Hoff factor**, i.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - m: 0
        T: 0
      - m: 1
        T: -1.86
    encoding:
      x:
        field: m
        type: quantitative
        title: Molality (mol/kg)
        scale:
          domain:
          - 0
          - 1
      "y":
        field: T
        type: quantitative
        title: Freezing point (°C)
        scale:
          domain:
          - -6
          - 0
    layer:
    - mark: line
      data:
        values:
        - m: 0
          T: 0
        - m: 1
          T: -1.86
    - mark: line
      data:
        values:
        - m: 0
          T: 0
        - m: 1
          T: -3.72
    - mark: line
      data:
        values:
        - m: 0
          T: 0
        - m: 1
          T: -5.58
    - mark: text
      data:
        values:
        - m: 0.85
          T: -1.2
          label: sugar
        - m: 0.85
          T: -2.7
          label: NaCl
        - m: 0.92
          T: -4.6
          label: CaCl₂
      encoding:
        text:
          field: label
caption: 'The freezing point of water as the ideal law gives it: it falls in a straight line as solute is added. Real salts stray from the line as the solution gets stronger. NaCl gives 2 ions, so its line is twice as steep as sugar''s. CaCl₂ gives 3, so its line is three times as steep.'
```

![Freezing point (°C) by Molality (mol/kg). Solid line: 0 at 0 and −1.86 at 1. Dashed line: 0 at 0 and −3.72 at 1. Dotted line: 0 at 0 and −5.58 at 1. Marked: sugar, NaCl and CaCl₂.](./assets/diagrams/solutions-colligative-properties-colloids-picture-1.svg)

## Why it works

At every temperature a solution of something that does not evaporate has a lower vapor pressure than the pure solvent. Boiling starts when the vapor pressure reaches the pressure of the air, so the solution must be hotter. Freezing is a balance between molecules that join the ice and molecules that leave it. The solute stays out of the ice, so fewer solvent molecules reach the crystal, and the balance between ice and solution lies at a lower temperature. In a dilute solution both shifts are proportional to the number of dissolved particles for each kilogram of solvent. Molality is used because a kilogram of solvent stays a kilogram when the liquid warms and swells.

## The rule

Molality is m = [[moles of solute|kilograms of solvent]]. The freezing point falls by ΔT_{f} = iK_{f}m and the boiling point rises by ΔT_{b} = iK_{b}m. For water K_{f} = 1.86 °C/m and K_{b} = 0.512 °C/m, where the m in the unit means mol/kg. The ideal i is 1 for molecules that stay whole, such as sugar, 2 for NaCl and 3 for CaCl₂. These are laws for dilute solutions, and they assume that only the solvent evaporates or freezes.

## How to do it

1. Turn the solute's grams into moles and divide by the kilograms of solvent, not of solution.
2. Decide i: 1 for molecules that stay whole, or the number of ions for a soluble salt.
3. Multiply i, m and the solvent's constant to get the size of the shift.
4. Subtract the shift from the freezing point, or add it to the boiling point.
5. To find an unknown molar mass, run it backward: from the shift to molality, from molality to moles, then grams divided by moles.

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/example
title: Water for a solar heater
q: "150. g of propylene glycol (76.09 g/mol) is mixed into 1,000. g of water to keep a solar heater from freezing. Its molecules stay whole and hardly evaporate. Find the freezing point and the boiling point at 1 atm that the laws give. (At this strength they are estimates. A real heater needs the figures of the maker.)"
steps:
- do: n = [[150.|76.09]] = 1.971 mol, so m = [[1.971 mol|1.000 kg]] = 1.971 mol/kg.
  because: Molality divides by kilograms of water alone.
- do: i = 1.
  because: A molecule that stays whole counts once.
- do: ΔT_{f} = 1 × 1.86 × 1.971 = 3.67 °C, so the freezing point is 0.00 − 3.67 = −3.67 °C.
  because: The shift goes down from water's freezing point.
- do: ΔT_{b} = 1 × 0.512 × 1.971 = 1.01 °C, so the boiling point is 100.00 + 1.01 = 101.01 °C.
  because: The shift goes up from water's boiling point.
a: |-
  Freezing point: −3.67 °C
  Boiling point: 101.01 °C
check: 'The two shifts should be in the ratio of the constants: [[3.67|1.01]] ≈ 3.63 and [[1.86|0.512]] ≈ 3.63.'
```

## The trap

Giving the shift as the answer. ΔT_{f} = 3.67 °C means that water freezes 3.67 degrees lower, at −3.67 °C. With a salt, the other common slip is to leave out i.

## Other ways to see it

```quarry-ways
- label: As a count, not a name
  text: Take three samples of 1 kg of water. Dissolve 0.60 mol of sugar in one, 0.30 mol of NaCl in the next and 0.20 mol of CaCl₂ in the last. Each now holds 0.60 mol of particles, so the law gives all three the same freezing point, −1.1 °C.
- label: On the phase diagram
  text: Draw water's phase diagram. For a dilute solution of something that does not evaporate, lower the border between liquid and gas a little everywhere, as Raoult's law says. The new border reaches 1 atm farther to the right, so boiling starts later. It meets the border between solid and gas farther to the left, and at that point the solution, ice and vapor last together. The border between solid and liquid starts from that point, so it has moved left too, and freezing starts at a lower temperature. The liquid has gained ground at both ends. The drawing is for the moment boiling or freezing starts. As ice forms or water boils away, the solution left behind grows stronger and its borders move on.
- label: As a property of the solvent alone
  text: 'K_{f} can be worked out without any solute: K_{f} = [[RT²M|ΔH_{fus}]]. Here T is the melting point of the pure solvent in kelvins, M is the molar mass of the solvent in kg/mol, and ΔH_{fus} is the heat that melts a mole of it. For water T is 273.15 K, M is 0.01802 kg/mol and ΔH_{fus} is 6,010 J/mol. That gives 1.86 °C for each mole of particles in a kilogram.'
```

## Going further

```quarry-parts
- title: Osmotic pressure
  plain: Some membranes let water through but hold back what is dissolved in it. Put pure water on one side and sugar water on the other, at the same pressure, and more water moves toward the sugar side than comes back. That flow is **osmosis**. You can stop the net flow by pressing on the solution. The extra pressure that does it exactly, so that as much water goes back as comes in, is the **osmotic pressure**, Π.
  facts:
  - For a dilute solution Π = iMRT, where M here is the molarity of the solution, its moles of solute in each liter, and not a molar mass. R = 0.08206 L·atm/(mol·K) and T is in kelvins.
  - It is large even for weak solutions. Sugar water at 0.0200 mol/L and 22 °C has Π = 0.484 atm, enough to hold up a column of water 5 m high.
  - Press harder than Π and water is driven out of the solution. This is reverse osmosis, one way to make drinking water from the sea.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Pure water] -->|water| B[Sugar water]
      title: Through the membrane
    caption: Water crosses the membrane from the pure side to the side with dissolved sugar. The sugar cannot cross back.
  example:
    id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/parts/osmotic-pressure/example
    title: The pull of weak salt water
    q: Find the osmotic pressure of a 0.0150 mol/L solution of NaCl at 25.0 °C. Take i = 2.
    steps:
    - do: iM = 2 × 0.0150 = 0.0300 mol of particles in each liter.
      because: Each NaCl gives two ions.
    - do: Π = iMRT = (0.0300)(0.08206)(298.15) = 0.734 atm.
      because: R in L·atm/(mol·K) needs mol/L and kelvins.
    a: "0.734 atm"
    check: "0.0300 mol of an ideal gas in 1 L at 25.0 °C has the same pressure, because P = [[nRT|V]] has the same form."
- title: Colloids
  plain: 'Milk looks even, but it is not a solution. It is a **colloid**: a mixture whose scattered particles are roughly 1 nm to 1,000 nm across. Those particles are larger than a sugar molecule, but small enough for the jostling of the liquid''s molecules to keep them from settling, often for a very long time. Shine a narrow beam of light through a colloid and the particles scatter it. That is the **Tyndall effect**. In a dim room you can usually see the beam from the side, unless the colloid is very thin. In a true solution your eye sees no beam.'
  facts:
  - 'Solution: single molecules or ions, most of them under about 1 nm, such as salt water. Clear, and never settles.'
  - 'Colloid: about 1 nm to 1,000 nm, such as milk, fog and gelatin. Scatters a beam of light.'
  - 'Suspension: over about 1,000 nm, such as muddy water. Left standing, its particles settle, or rise if they are lighter than the liquid.'
  - One end of a soap molecule is charged and is drawn to water, while its long nonpolar tail sits in oil. A coat of soap keeps drops of oil apart in the water, so they rinse away.
  visual:
    kind: value_rows
    params:
      headings:
      - Mixture
      - Particle size
      rows:
      - - Solution
        - under 1 nm
      - - Colloid
        - "1 to 1,000 nm"
      - - Suspension
        - over 1,000 nm
      focus:
      - 2
    caption: Mixtures sorted by the size of their particles. The limits are rough.
  example:
    id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/parts/colloids/example
    title: Three sizes, three mixtures
    q: 'A laboratory measures the particles scattered through three mixtures made with water, all of them denser than water: 0.5 nm in the first, 200 nm in the second and 20,000 nm in the third. Name each kind of mixture, and say which of them settle when left standing.'
    steps:
    - do: "0.5 nm: a solution. It does not settle."
      because: Particles under about 1 nm are single molecules or ions.
    - do: "200 nm: a colloid. It does not settle, or only very slowly."
      because: It lies between about 1 nm and 1,000 nm, where the jostling of the water's molecules keeps the particles up.
    - do: "20,000 nm: a suspension. It settles."
      because: Particles over about 1,000 nm that are denser than water are too heavy for that jostling to hold up.
    a: |-
      Solution, colloid, suspension
      Only the suspension settles
    check: 'The three sizes fall on the three sides of the two limits, 1 nm and 1,000 nm, and 20,000 nm is 20 times the upper one. A narrow beam of light agrees: it passes unseen through the first and shows from the side in the second.'
```

## Common mistakes

```quarry-counter
- wrong: CaCl₂ and sugar, each at 0.10 mol/kg, lower the freezing point equally.
  why: CaCl₂ gives three ions, one Ca²⁺ and two Cl⁻, and sugar gives one particle.
  right: 'The ideal shift for CaCl₂ is 3 times as large: 0.56 °C against 0.19 °C.'
- wrong: Molality is moles of solute for each kilogram of solution.
  why: The kilograms in it are of solvent alone.
  right: "1 mol of sugar added to 1 kg of water is 1 mol/kg, though the solution weighs 1.34 kg."
```

## Tips

- Small m is molality, for each kilogram of solvent. Capital M is molarity, for each liter of solution.
- Shifts are small near the boiling point and larger near the freezing point: for water 1.86 is more than 3 times 0.512.

## Reminders

```quarry-remind
- skill: Strong electrolytes
  text: A soluble salt splits completely into ions. Na₂SO₄ gives two Na⁺ and one SO₄²⁻, so its ideal i is 3.
- skill: Raoult's law
  text: A solute that does not evaporate lowers the solvent's vapor pressure in proportion to its share of the particles.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/ladder/rung-1-sugar-water
  title: 'Rung 1: sugar water'
  q: What is the freezing point of a 0.250 mol/kg solution of sugar in water?
  steps:
  - do: Sugar molecules stay whole, so i = 1 and ΔT_{f} = 1 × 1.86 × 0.250 = 0.465 °C.
    because: Put the molality into the law.
  - do: Freezing point = 0.000 − 0.465 = −0.465 °C.
    because: A solution freezes lower.
  a: −0.465 °C
  check: A quarter of a mole gives a quarter of 1.86, which is 0.465.
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/ladder/rung-2-salt-water-about-as-strong-as-the-sea
  title: 'Rung 2: salt water about as strong as the sea'
  q: "35.0 g of NaCl (58.44 g/mol) is dissolved in 1.00 kg of water. Where does the law put its freezing point?"
  steps:
  - do: m = [[35.0|58.44]] ÷ 1.00 = 0.599 mol/kg.
    because: Moles over kilograms of water.
  - do: i = 2, so ΔT_{f} = 2 × 1.86 × 0.599 = 2.23 °C.
    because: Na⁺ and Cl⁻ count separately.
  - do: Freezing point = −2.23 °C.
    because: Subtract from 0.00 °C.
  a: −2.23 °C
  check: Without the 2 the answer would be −1.11 °C. Real salt water of this strength freezes near −2 °C, a little above the ideal value, because the pull between its ions makes them count as slightly fewer than two.
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/ladder/rung-3-weigh-a-molecule-with-a-thermometer
  title: 'Rung 3: weigh a molecule with a thermometer'
  q: "4.00 g of a sweetener dissolves in 50.0 g of water. Its molecules stay whole. The solution freezes at −0.978 °C. What is the molar mass?"
  steps:
  - do: m = [[ΔT_{f}|K_{f}]] = [[0.978|1.86]] = 0.526 mol/kg.
    because: The shift is known, so solve the law for m.
  - do: n = 0.526 mol/kg × 0.0500 kg = 0.0263 mol.
    because: Molality times the kilograms of water gives moles.
  - do: M = [[4.00 g|0.0263 mol]] = 152 g/mol.
    because: Grams divided by moles.
  a: "152 g/mol"
  check: 'Put 152 g/mol back: [[4.00|152]] = 0.0263 mol in 0.0500 kg is 0.526 mol/kg, and 1.86 × 0.526 = 0.978 °C, the measured drop. The sweetener xylitol, C₅H₁₂O₅, has a molar mass of 152.1 g/mol, so it fits.'
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/ladder/rung-4-measure-i
  title: 'Rung 4: measure i'
  q: A 0.100 mol/kg solution in water (K_{f} = 1.86 °C/m) of a salt AB, which splits into A⁺ and B⁻, freezes at −0.348 °C. What is its real van't Hoff factor?
  steps:
  - do: i = [[ΔT_{f}|K_{f}m]] = [[0.348|1.86 × 0.100]] = 1.87.
    because: Solve the law for i.
  - do: The ideal value is 2, so each formula unit acts like 1.87 particles.
    because: Ions of opposite charge attract, so they do not act as if they were fully free.
  a: "1.87"
  check: With i = 2 the solution would freeze at −0.372 °C. The measured shift is a little smaller, as it should be when i is below 2.
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/flash/what-makes-a-property-of-a
  q: What makes a property of a solution colligative?
  a: It depends only on how many particles are dissolved in a given amount of solvent, not on what they are.
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/flash/what-is-the-ideal-van-t-hoff
  q: What is the ideal van't Hoff factor of magnesium nitrate, Mg(NO₃)₂?
  a: "3: one Mg²⁺ and two NO₃⁻."
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/flash/how-does-a-beam-of-light
  q: How does a beam of light tell a colloid from a solution?
  a: An ordinary colloid scatters enough of the light for the beam to show from the side. A solution scatters too little for you to see.
- id: general-chemistry/gases-solids-and-solutions/solutions-colligative-properties-colloids/flash/what-is-the-osmotic-pressure-of
  q: What is the osmotic pressure of a solution?
  a: The extra pressure on it that exactly stops the net flow of solvent in through a membrane that holds back the solute.
```
