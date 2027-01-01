---
id: "78e2ceba-c6f2-57fd-ad41-09484472bdc4"
slug: electrolysis-and-faradays-law
title: Electrolysis and Faraday's law
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Electrolysis and Faraday's law

## In plain words

A rechargeable battery that runs down is a reaction going downhill. Charging it drives the same reaction back uphill with electricity from outside. That is **electrolysis**: an outside supply forces a reaction that would not go by itself. It splits water into hydrogen and oxygen, frees aluminum from its ore, and lays a skin of silver on a spoon. The useful part is that you can count the electrons. Electric current is charge per second, so a clock and a current meter tell you how many electrons went through, the way a turnstile counts people into a stadium. Each ion takes a fixed number of electrons, so the count tells you how much was made.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Charge
    - "2,250 C"
  - - Electrons
    - "0.02332 mol"
  - - Silver
    - "0.02332 mol"
  - - Mass
    - "2.52 g"
caption: The chain for the spoon. 0.750 A for 3,000 s is 2,250 C. Dividing by 96,485 C/mol gives 0.02332 mol of electrons, one electron for each Ag⁺ gives the same moles of silver, and that is 2.52 g.
```

![A calculation drawn in stages](./assets/diagrams/electrolysis-and-faradays-law-picture-1.svg)

## Why it works

An ampere is one coulomb per second, so current times time is charge. The charge of one electron is 1.602 × 10⁻¹⁹ C in size, and for a mole of them, 6.022 × 10²³, that comes to about 96,500 C. The accepted value, from the unrounded numbers, is 96,485 C. Dividing a charge by that number therefore counts electrons in moles. The balanced half-reaction does the rest, because it says how many electrons each atom or molecule of product needs. Which metal it is matters only through that number. The answer is as good as one assumption: that every electron went into the reaction you want and none into a side reaction.

## The rule

Faraday's law: the moles made at an electrode are in proportion to the charge that has passed. For a steady current, charge = I · t, with the current I in amperes, the time t in seconds and the charge in coulombs. Moles of electrons = [[I · t|96,485 C/mol]]. Moles of product = moles of electrons ÷ electrons needed for each particle of product. If a reaction has E_{cell} = −1.23 V, the supply has to provide at least 1.23 V before it can run, and in practice more.

## How to do it

1. Turn the time into seconds and multiply by the current. That is the charge in coulombs.
2. Divide by 96,485 C/mol to get moles of electrons.
3. Write the half-reaction and divide by the electrons it needs for each particle of product.
4. Turn moles of product into grams with the molar mass, or into liters with the gas law.
5. To find a time or a current, run the same chain backward from the grams.

## Table

```quarry-table
head:
- Feature
- Galvanic cell
- Electrolytic cell
rows:
- - Reaction
  - spontaneous, ΔG < 0
  - driven, ΔG > 0
- - E_{cell}
  - positive
  - negative
- - Energy
  - chemical to electrical
  - electrical to chemical
- - Anode
  - oxidation, the − side
  - oxidation, the + side
- - Cathode
  - reduction, the + side
  - reduction, the − side
- - Electrons in the wire
  - anode to cathode
  - anode to cathode, pushed by the supply
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/example
title: Silver on a spoon
q: In a workshop, because silver baths are poisonous, a spoon hangs as the cathode in a bath of silver ions, and a steady 0.750 A runs for 50.0 minutes. Every electron goes into Ag⁺ + e⁻ → Ag(s). What mass of silver (107.87 g/mol) lands on the spoon?
steps:
- do: 'Charge: 50.0 min = 3,000 s, and 0.750 C/s × 3,000 s = 2,250 C.'
  because: An ampere is a coulomb per second, so the time must be in seconds.
- do: 'Electrons: 2,250 C ÷ 96,485 C/mol = 0.02332 mol.'
  because: The charge of one mole of electrons is 96,485 C in size.
- do: 'Silver: 0.02332 mol.'
  because: Each Ag⁺ takes one electron.
- do: 'Mass: 0.02332 mol × 107.87 g/mol = 2.52 g.'
  because: Moles times molar mass is mass.
a: "2.52 g of silver"
check: 'Count single electrons: 2,250 C ÷ (1.602 × 10⁻¹⁹ C) ≈ 1.4045 × 10²², and as many silver atoms. Divide by 6.022 × 10²³ for 0.02332 mol, and times 107.87 g/mol that is 2.52 g.'
```

## The trap

Leaving the time in minutes. 0.750 A for 50.0 minutes is 2,250 C. Multiplying 0.750 by 50.0 gives 37.5, and an answer 60 times too small.

## Other ways to see it

```quarry-ways
- label: One mole of electrons, three baths
  text: 'Picture one mole of electrons sent through three baths in a row: a silver solution, a copper solution, and a melt that holds Al³⁺, because in water hydrogen would form in place of aluminum. (That last one is work for industry. A melt that hot burns, and the current can kill.) Each Ag⁺ takes one electron, so 1 mol of silver appears. Each Cu²⁺ takes two, so half a mole of copper appears. Each Al³⁺ takes three, so a third of a mole of aluminum appears.'
  visual:
    kind: fntable
    params:
      in: Ion
      out: mol of metal
      x:
      - Ag⁺
      - Cu²⁺
      - Al³⁺
      "y":
      - "1"
      - "1/2"
      - "1/3"
    caption: 'What one mole of electrons deposits: 1 mol of silver, 1/2 mol of copper or 1/3 mol of aluminum.'
- label: As a battery run in reverse
  text: 'The two processes stay where they belong: oxidation at the anode, reduction at the cathode. What changes is who does the pushing. In a battery the reaction pushes the electrons. In electrolysis the supply pulls them out of the anode, which makes the anode positive, and pushes them into the cathode, which makes it negative.'
```

## Common mistakes

```quarry-counter
- wrong: The anode is the negative side in every cell.
  why: That holds for a galvanic cell. Charge a rechargeable battery and its minus terminal stays minus, but reduction now happens there, so that terminal has become the cathode. The anode is now the plus terminal.
  right: Name the electrodes by what happens there. Oxidation is at the anode and reduction at the cathode, in both kinds of cell.
- wrong: The same charge deposits the same number of moles of any metal.
  why: Ions of different charge take different numbers of electrons.
  right: For equal charge, silver from Ag⁺ is twice the moles of copper from Cu²⁺.
```

## Tips

- Write the units through the whole chain: C/s × s, then ÷ C/mol, then ÷ electrons, then × g/mol.
- The charge I · t is often written Q too. It is not the reaction quotient Q of the Nernst equation.

## Reminders

```quarry-remind
- skill: Galvanic cells and the Nernst equation
  text: The Faraday constant, 96,485 C/mol, is the size of the charge of one mole of electrons. It linked voltage to energy there and links current to moles here.
- skill: Nomenclature, moles, and molar mass
  text: 'Moles times molar mass gives grams: 0.02332 mol of silver at 107.87 g/mol is 2.52 g.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/ladder/rung-1-count-the-electrons
  title: 'Rung 1: count the electrons'
  q: A current of 1.20 A runs for 2.00 hours. How many moles of electrons pass?
  steps:
  - do: "2.00 h = 7,200 s, and 1.20 × 7,200 = 8,640 C."
    because: Charge is current times time in seconds.
  - do: "8,640 ÷ 96,485 = 0.0895 mol."
    because: Divide by the charge of one mole.
  a: "0.0895 mol of electrons"
  check: "0.0895 × 96,485 ≈ 8,640 C, to three figures."
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/ladder/rung-2-how-long-will-it-take
  title: 'Rung 2: how long will it take?'
  q: How many minutes does a current of 3.50 A need to deposit 5.00 g of copper (63.55 g/mol) from Cu²⁺?
  steps:
  - do: 'Copper: 5.00 ÷ 63.55 = 0.07868 mol. Electrons: 2 × 0.07868 = 0.15736 mol.'
    because: Cu²⁺ + 2 e⁻ → Cu needs two electrons for each atom.
  - do: 'Charge: 0.15736 × 96,485 = 15,183 C.'
    because: Run the chain backward, from moles to coulombs.
  - do: 'Time: 15,183 ÷ 3.50 = 4,338 s = 72.3 min.'
    because: Time is charge divided by current.
  a: "72.3 minutes"
  check: 'Forward again: 3.50 A × 4,338 s = 15,183 C, or 0.1574 mol of electrons, half as much copper, 0.0787 mol, and 5.00 g.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/ladder/rung-3-gases-from-water
  title: 'Rung 3: gases from water'
  q: 'On paper only, because hydrogen mixed with oxygen explodes at a spark: a current of 5.00 A splits water for 30.0 minutes: 2 H₂O → 2 H₂ + O₂. Find the liters of H₂ and of O₂ at 298 K and 1.00 atm. R = 0.08206 L·atm/(mol·K).'
  steps:
  - do: 'Electrons: 5.00 × 1,800 ÷ 96,485 = 0.0933 mol.'
    because: "30.0 min is 1,800 s."
  - do: 'H₂: 0.0933 ÷ 2 = 0.0466 mol. O₂: 0.0933 ÷ 4 = 0.0233 mol.'
    because: Making H₂ from two H⁺ takes two electrons. Making O₂ from two water molecules gives up four.
  - do: One mole of gas fills 0.08206 × 298 ÷ 1.00 = 24.45 L, so H₂ is 1.14 L and O₂ is 0.570 L.
    because: V = nRT ÷ P.
  a: "1.14 L of H₂ and 0.570 L of O₂"
  check: The volumes are 2 to 1, as the balanced equation asks.
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/ladder/rung-4-the-charge-of-an-ion
  title: 'Rung 4: the charge of an ion'
  q: A current of 2.00 A runs for 45.0 minutes through a solution of a chromium salt (poisonous, so this is for paper) and deposits 0.970 g of chromium (52.00 g/mol). Every electron goes into chromium. What is the charge of the chromium ion?
  steps:
  - do: 'Electrons: 2.00 × 2,700 ÷ 96,485 = 0.0560 mol.'
    because: "45.0 min is 2,700 s."
  - do: 'Chromium: 0.970 ÷ 52.00 = 0.01865 mol.'
    because: Mass divided by molar mass.
  - do: '[[0.0560|0.01865]] = 3.00 electrons for each atom, so the ion is Cr³⁺.'
    because: An ion that takes three electrons to become a neutral atom has a charge of +3.
  a: "+3: the ion is Cr³⁺"
  check: With three electrons for each atom, 5,400 ÷ 96,485 ÷ 3 × 52.00 ≈ 0.970 g, the mass on the electrode. With two it would have been 1.46 g.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/flash/what-does-electrolysis-do
  q: What does electrolysis do?
  a: It uses an outside supply to force a reaction that would not go by itself.
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/flash/how-do-you-get-moles-of
  q: How do you get moles of electrons from a steady current and a time?
  a: Multiply amperes by seconds, then divide by 96,485 C/mol.
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/flash/how-many-moles-of-aluminum-does
  q: How many moles of aluminum does one mole of electrons deposit from a melt that holds Al³⁺?
  a: One third of a mole, because each ion takes three electrons.
- id: general-chemistry/acids-thermo-electrochem-nuclear/electrolysis-and-faradays-law/flash/where-does-reduction-happen-in-an
  q: Where does reduction happen in an electrolytic cell?
  a: At the cathode, as in every cell. Here the cathode is the negative side.
```
