---
id: "6952b3d3-b6d2-5723-8b37-7089b9168c0d"
slug: raoults-law-and-vapor-pressure
title: 'Raoult''s law: the vapor above a solution'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Raoult's law: the vapor above a solution

## In plain words

Set out two dishes, one of pure water and one of strong sugar water. The sugar water dries up more slowly. A liquid is always losing molecules to the space above it. In a closed jar the vapor builds up until as many molecules come back as leave, and the pressure it settles at is the liquid's **vapor pressure**. Now dissolve something that does not evaporate, such as sugar. Fewer of the molecules at the surface are water, so fewer leave in each second, and the vapor settles at a lower pressure. In an ideal solution, and nearly so in a dilute one, the drop keeps step with the mixture. If 90 percent of the molecules in the liquid are water, the vapor pressure is 90 percent of what pure water has.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - X: 0.7
        P: 16.66
      - X: 1
        P: 23.8
    encoding:
      x:
        field: X
        type: quantitative
        title: Mole fraction of water
        scale:
          domain:
          - 0.7
          - 1
      "y":
        field: P
        type: quantitative
        title: Pressure (torr)
        scale:
          domain:
          - 16
          - 24
    layer:
    - mark: line
      data:
        values:
        - X: 0.7
          P: 16.66
        - X: 1
          P: 23.8
    - mark: point
      data:
        values:
        - X: 0.8
          P: 19
        - X: 0.9
          P: 21.4
        - X: 1
          P: 23.8
    - mark: text
      data:
        values:
        - X: 0.775
          P: 19.2
          label: "19.0"
        - X: 0.875
          P: 21.6
          label: "21.4"
        - X: 0.97
          P: 23.3
          label: "23.8"
      encoding:
        text:
          field: label
caption: Water vapor above an ideal solution at 25 °C, as Raoult's law gives it. Strong sugar water strays from this line. Pure water has 23.8 torr. At a mole fraction of 0.9 the law gives 21.4 torr, and at 0.8 it gives 19.0 torr.
```

![Pressure (torr) by Mole fraction of water. 16.66 at 0.7 and 23.8 at 1. 19 at 0.8, 21.4 at 0.9 and 23.8 at 1. Marked: 19.0, 21.4 and 23.8.](./assets/diagrams/raoults-law-and-vapor-pressure-picture-1.svg)

## Why it works

In a closed jar, leaving and coming back must balance. Molecules come back at a rate set by the pressure of the vapor. In the simplest picture they leave at a rate set by the solvent's share of all the molecules, which is the mole fraction X. Cut the rate of leaving to X times what it was, and the rate of coming back has to fall to the same fraction. So does the pressure. The argument assumes that a solvent molecule is held as tightly in the solution as in the pure liquid. It is a picture and not a proof. A mixture in which every part follows the law, whatever the proportions, is called ideal, and the solvent of a dilute solution comes close to it.

## The rule

**Raoult's law**, for an ideal solution whose solute does not evaporate, and nearly so for a dilute one: P_{solution} = X_{solvent}P°_{solvent}, where P° is the vapor pressure of the pure solvent at the same temperature. The drop is ΔP = X_{solute}P°_{solvent}. If two liquids that both evaporate make an ideal solution, each follows the law and P_{total} = X_{A}P°_{A} + X_{B}P°_{B}. For a salt, count every ion as a particle of solute.

## How to do it

1. Find the moles of each part. For a salt, as a first estimate, multiply its moles by the number of ions in the formula.
2. Divide the moles of solvent by the moles of everything. That is X_{solvent}.
3. Multiply X_{solvent} by the vapor pressure of the pure solvent at that temperature.
4. If the solute evaporates too, do the same for it and add the two pressures.
5. To find what the vapor is made of, divide each partial pressure by the total.

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/example
title: Water over a urea solution
q: "90.0 g of urea (60.06 g/mol), a solid whose molecules stay whole and do not evaporate, is dissolved in 486 g of water at 25 °C. Pure water has a vapor pressure of 23.8 torr at that temperature. What vapor pressure does Raoult's law give the solution?"
steps:
- do: 'Urea: [[90.0|60.06]] = 1.499 mol. Water: [[486|18.02]] = 26.97 mol.'
  because: A mole fraction needs moles.
- do: X_{water} = [[26.97|26.97 + 1.499]] = 0.947.
  because: The solvent's moles go on top, and everything goes below.
- do: P = 0.947 × 23.8 torr = 22.5 torr.
  because: Raoult's law.
a: "22.5 torr"
check: 'Find the drop from the solute''s share: 1 − 0.947 = 0.053, and 0.053 × 23.8 = 1.3 torr. Then 23.8 − 1.3 = 22.5.'
```

## The trap

Multiplying by the solute's mole fraction. X_{solute}P° is the drop in vapor pressure, not the vapor pressure that is left.

## Other ways to see it

```quarry-ways
- label: As a row of exits
  text: 'Picture 1,000 exits in a row, with water at every one: at 25 °C that is 23.8 torr. Put sugar at 50 of them, and 950 are left, so the law gives 0.950 × 23.8 = 22.6 torr. Put sugar at 100, and it gives 21.4 torr. Each exit that is lost costs the same 0.0238 torr, and that is why the graph is a straight line.'
- label: With two liquids that both evaporate
  text: Hexane and heptane are so alike that each keeps very close to its own straight line. At 30 °C pure hexane has a vapor pressure of 187 torr and pure heptane 58.4 torr. The total for a mixture runs very nearly straight from one value to the other.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - X: 0
            P: 58.4
          - X: 1
            P: 187
        encoding:
          x:
            field: X
            type: quantitative
            title: Mole fraction of hexane
            scale:
              domain:
              - 0
              - 1
          "y":
            field: P
            type: quantitative
            title: Pressure (torr)
            scale:
              domain:
              - 0
              - 200
        layer:
        - mark: line
          data:
            values:
            - X: 0
              P: 58.4
            - X: 1
              P: 187
        - mark: line
          data:
            values:
            - X: 0
              P: 0
            - X: 1
              P: 187
        - mark: line
          data:
            values:
            - X: 0
              P: 58.4
            - X: 1
              P: 0
        - mark: text
          data:
            values:
            - X: 0.35
              P: 125
              label: total
            - X: 0.68
              P: 78
              label: hexane
            - X: 0.82
              P: 28
              label: heptane
          encoding:
            text:
              field: label
    caption: Hexane mixed with heptane at 30 °C. Each partial pressure is drawn as the straight line of an ideal solution, and at every mixture the two add up to the total.
- label: As a line that can bend
  text: The law belongs to ideal mixtures, in which unlike molecules attract each other about as strongly as like ones do. Acetone and chloroform attract each other more strongly, so both are held back and the total falls below the straight line. Ethanol and water fit together less well, and their total rises above it.
```

## Common mistakes

```quarry-counter
- wrong: Dissolving anything in water lowers the total vapor pressure above it.
  why: That holds for solutes that do not evaporate. Ethanol, a liquid that evaporates readily, adds a vapor of its own.
  right: Add the partial pressures of every part that evaporates.
- wrong: "0.1 mol of salt and 0.1 mol of sugar lower the vapor pressure of the same water equally."
  why: NaCl comes apart into two ions, so it puts in twice as many particles.
  right: The salt lowers it about twice as much.
```

## Tips

- A solution's vapor pressure is always worked out from the solvent's at the same temperature. 23.8 torr belongs to water at 25 °C only.
- The name of a solute that does not evaporate never appears in the law. Only its number of particles does.

## Reminders

```quarry-remind
- skill: Mole fraction
  text: X_{A} = [[n_{A}|n_{total}]], and all the mole fractions add up to 1.
- skill: Dalton's law
  text: The total pressure of a mixture of gases is the sum of the partial pressures.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/ladder/rung-1-from-a-share
  title: 'Rung 1: from a share'
  q: In an ideal solution at 25 °C, 1 molecule in every 10 is a solute that does not evaporate. Pure water has a vapor pressure of 23.8 torr. What does the solution have?
  steps:
  - do: X_{water} = 1 − 0.100 = 0.900.
    because: The rest of the molecules are water.
  - do: P = 0.900 × 23.8 = 21.4 torr.
    because: Raoult's law.
  a: "21.4 torr"
  check: The drop is 0.100 × 23.8 ≈ 2.4 torr, and 23.8 − 2.4 = 21.4.
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/ladder/rung-2-a-salt-counts-by-its-ions
  title: 'Rung 2: a salt counts by its ions'
  q: "0.100 mol of calcium chloride, CaCl₂, is dissolved in 20.0 mol of water at 25 °C. What vapor pressure does Raoult's law give? Pure water has 23.8 torr."
  steps:
  - do: CaCl₂ gives one Ca²⁺ and two Cl⁻, so there are 3 × 0.100 = 0.300 mol of ions.
    because: Each ion takes a place in the liquid.
  - do: X_{water} = [[20.0|20.0 + 0.300]] = 0.985.
    because: Solvent over everything, ions included.
  - do: P = 0.985 × 23.8 = 23.4 torr.
    because: Raoult's law.
  a: "23.4 torr"
  check: The drop is [[0.300|20.3]] × 23.8 ≈ 0.35 torr. For 0.100 mol of sugar it would be [[0.100|20.1]] × 23.8 = 0.12 torr, about a third as much.
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/ladder/rung-3-two-liquids-that-evaporate
  title: 'Rung 3: two liquids that evaporate'
  q: A mixture at 30 °C is 0.400 hexane and 0.600 heptane by mole fraction. Pure hexane has a vapor pressure of 187 torr and pure heptane 58.4 torr. Take the mixture as ideal. What is the total vapor pressure?
  steps:
  - do: 'Hexane: 0.400 × 187 = 74.8 torr.'
    because: Each liquid follows Raoult's law with its own P°.
  - do: 'Heptane: 0.600 × 58.4 = 35.0 torr.'
    because: The same step for the other liquid.
  - do: P_{total} = 74.8 + 35.0 = 109.8 torr.
    because: Dalton's law adds the partial pressures.
  a: About 110 torr
  check: The total lies between the two pure values, 58.4 and 187, and nearer to that of heptane, which is the larger part.
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/ladder/rung-4-what-the-vapor-is-made-of
  title: 'Rung 4: what the vapor is made of'
  q: A liquid at 30 °C is 0.400 hexane and 0.600 heptane by mole fraction, as in rung 3. Pure hexane has a vapor pressure of 187 torr and pure heptane 58.4 torr. What is the mole fraction of hexane in the vapor above it?
  steps:
  - do: The partial pressures are 74.8 torr of hexane and 35.0 torr of heptane.
    because: 'In an ideal solution each liquid''s mole fraction multiplies its pure vapor pressure: 0.400 × 187 and 0.600 × 58.4, as in rung 3.'
  - do: 'Hexane in the vapor: [[74.8|109.8]] = 0.681.'
    because: In a gas, the mole fraction is the share of the pressure.
  a: "0.681"
  check: Heptane's share is [[35.0|109.8]] ≈ 0.319, and 0.681 + 0.319 = 1.000. The vapor is richer in the liquid that evaporates more readily. In distillation, which specialists do in equipment that catches the vapor and has a safe vent, because such vapors burn, that vapor is drawn off, condensed and partly evaporated again, and it grows richer each time.
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/flash/what-is-the-vapor-pressure-of
  q: What is the vapor pressure of a liquid?
  a: The pressure its vapor settles at in a closed space, when as many molecules come back as leave.
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/flash/in-raoult-s-law-whose-mole-fraction
  q: In Raoult's law, whose mole fraction multiplies P°?
  a: That of the substance whose P° it is, counted in the liquid. When the solute does not evaporate, that is the solvent.
- id: general-chemistry/gases-solids-and-solutions/raoults-law-and-vapor-pressure/flash/pure-water-has-23-8-torr-what
  q: Pure water has 23.8 torr at 25 °C. What does a solution with X = 0.950 for water have, if its solute does not evaporate?
  a: "22.6 torr, because 0.950 × 23.8 = 22.6."
```
