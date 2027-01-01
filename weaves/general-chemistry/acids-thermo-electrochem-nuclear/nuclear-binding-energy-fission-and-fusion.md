---
id: da4dbfa5-0c0f-57a6-978d-995c13b43a40
slug: nuclear-binding-energy-fission-and-fusion
title: Binding energy, fission, and fusion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Binding energy, fission, and fusion

## In plain words

Weigh three protons and four neutrons one at a time and add the numbers. Then weigh the lithium-7 nucleus they make together. The nucleus is lighter than its parts. The missing mass, called the **mass defect**, left as energy when the parts came together, because mass and energy are two forms of one thing. To pull the nucleus apart you would have to pay the same energy back, so it is called the **binding energy**. Think of a magnet snapping onto a fridge door: energy goes out as it snaps on, and you have to work to get it off. Nuclei near iron and nickel are bound most tightly. So very heavy nuclei give out energy when they split, and many very light ones do when they join.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Binding energy (MeV per nucleon)
    data:
      values:
      - A: 2
        b: 1.11
      - A: 3
        b: 2.83
      - A: 4
        b: 7.07
      - A: 7
        b: 5.61
      - A: 12
        b: 7.68
      - A: 16
        b: 7.98
      - A: 40
        b: 8.55
      - A: 56
        b: 8.79
      - A: 62
        b: 8.79
      - A: 92
        b: 8.51
      - A: 107
        b: 8.55
      - A: 141
        b: 8.33
      - A: 235
        b: 7.59
      - A: 238
        b: 7.57
    layer:
    - mark: line
      encoding:
        x:
          field: A
          type: quantitative
          title: Mass number A
          scale:
            domain:
            - 0
            - 240
        "y":
          field: b
          type: quantitative
          title: MeV per nucleon
          scale:
            domain:
            - 0
            - 10
    - mark: point
      encoding:
        x:
          field: A
          type: quantitative
        "y":
          field: b
          type: quantitative
    - data:
        values:
        - A: 30
          b: 5.61
          t: Li-7
        - A: 26
          b: 2.83
          t: H-3
        - A: 58
          b: 8.95
          t: Fe-56
        - A: 222
          b: 7.9
          t: U-235
      mark: text
      encoding:
        x:
          field: A
          type: quantitative
        "y":
          field: b
          type: quantitative
        text:
          field: t
    - data:
        values:
        - A: 7
          b: 5.61
        - A: 30
          b: 5.61
      mark: line
      encoding:
        x:
          field: A
          type: quantitative
        "y":
          field: b
          type: quantitative
    - data:
        values:
        - A: 3
          b: 2.83
        - A: 26
          b: 2.83
      mark: line
      encoding:
        x:
          field: A
          type: quantitative
        "y":
          field: b
          type: quantitative
caption: Binding energy per nucleon, worked out from measured masses, for H-2, H-3, He-4, Li-7, C-12, O-16, Ca-40, Fe-56, Ni-62, Kr-92, Ag-107, Ba-141, U-235 and U-238. The labels H-3 and Li-7 stand at the end of a line drawn from their points. The curve climbs steeply for light nuclei (H-3 2.83, He-4 7.07), dips at Li-7 (5.61), peaks near iron and nickel (Fe-56 8.79) and sinks slowly to U-235 (7.59). A reaction that keeps the same protons and neutrons gives out energy when the total binding energy of what it makes is larger than that of what went in.
```

![Binding energy (MeV per nucleon). MeV per nucleon by Mass number A. Solid line: from 1.11 at 2 up to 7.07 at 4, down to 5.61 at 7, up to 8.79 at 56, level to 8.79 at 62 and down to 7.57 at 238. Solid line: 5.61 at 7 and 5.61 at 30. Dashed line: 2.83 at 3 and 2.83 at 26. Marked: Li-7, H-3, Fe-56 and U-235.](./assets/diagrams/nuclear-binding-energy-fission-and-fusion-picture-1.svg)

## Why it works

Two forces compete in a nucleus. The strong force pulls neighboring protons and neutrons together, but it reaches hardly farther than the next neighbor. The electric force pushes every proton away from every other, at any distance. In a small nucleus most particles sit at the surface with few neighbors, so joining two small nuclei gives them more pull. In a very large one, the push adds up over the whole nucleus while the pull stays local, so splitting pays. The best balance lies near iron and nickel. The energies are huge because each kilogram of lost mass is worth c², which is about 9 × 10¹⁶ joules.

## The rule

Mass defect: Δm = Z · m(¹H atom) + (A − Z) · m(neutron) − m(atom). Energy: E = Δm · c², which in the units of the nucleus is 931.5 MeV for each atomic mass unit, u. (1 MeV is a million electronvolts, 1.602 × 10⁻¹³ J.) Divide the binding energy by A to get the binding energy per nucleon, where a nucleon is a proton or a neutron. The larger it is, the more tightly the nucleus is bound. A nuclear reaction gives out energy when the masses after it add up to less than the masses before it.

## How to do it

1. Count the parts: Z hydrogen atoms and A − Z neutrons. Using whole hydrogen atoms brings in Z electrons, which cancel the electrons in the measured mass of the atom almost exactly.
2. Add their masses, subtract the mass of the atom, and keep every decimal until the subtraction is done.
3. Multiply Δm in u by 931.5 to get MeV, and divide by A to compare nuclei.
4. For a reaction, take the masses before minus the masses after. A positive difference is energy given out.
5. For joules per mole, turn u into grams per mole, then into kilograms, and multiply by c² = (2.998 × 10⁸ m/s)².

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/example
title: The binding energy of lithium-7
q: A lithium-7 atom (Z = 3) has a mass of 7.016003 u. A hydrogen atom has 1.007825 u and a neutron 1.008665 u. Find the mass defect, the binding energy in MeV, and the binding energy per nucleon.
steps:
- do: 'Parts: 3 × 1.007825 + 4 × 1.008665 = 3.023475 + 4.034660 = 7.058135 u.'
  because: Three protons, counted as hydrogen atoms, and 7 − 3 = 4 neutrons.
- do: Δm = 7.058135 − 7.016003 = 0.042132 u.
  because: Parts minus whole.
- do: E = 0.042132 × 931.5 = 39.25 MeV.
  because: Each u of mass is 931.5 MeV.
- do: "39.25 ÷ 7 = 5.61 MeV per nucleon."
  because: Seven nucleons share it.
a: |-
  Δm = 0.042132 u
  39.25 MeV
  5.61 MeV per nucleon
check: In SI units, 0.042132 g/mol is 4.2132 × 10⁻⁵ kg/mol, and times (2.998 × 10⁸)² that is about 3.7868 × 10¹² J/mol. Divided by 6.022 × 10²³ it is about 6.288 × 10⁻¹² J for one nucleus, and divided by 1.602 × 10⁻¹³ J/MeV that is about 39.25 MeV.
```

## The trap

Mixing masses. If you subtract the mass of the whole atom, its electrons included, the protons must bring their electrons too, so use the hydrogen atom, 1.007825 u. With the bare proton, 1.007276 u, lithium-7 comes out as 0.0405 u in place of 0.0421 u.

## Other ways to see it

```quarry-ways
- label: As a valley
  text: Line up all nuclei by size and picture their energy per particle as a valley, with iron and nickel at the bottom. Fusion rolls down from the light side and fission from the heavy side. From the bottom there is nowhere lower to go, so two iron nuclei give out no energy by fusing, and one gives out none by splitting.
- label: Next to burning
  text: Burning one molecule of hydrogen gas gives about 3 electronvolts (eV). Fusing one deuterium with one tritium, the two heavy kinds of hydrogen, gives 17.6 million eV. That is about 6 million times as much from one event.
- label: As falling dominoes
  text: 'One neutron splits a uranium-235 nucleus, and the split sends out new neutrons, most often two or three. If on average at least one of them goes on to split another nucleus, the reaction keeps itself going: a chain reaction. A power reactor running steadily holds the average at one.'
```

## Common mistakes

```quarry-counter
- wrong: Mass number is conserved, so mass is conserved too.
  why: A counts particles. The particles weigh a little less when they are bound more tightly.
  right: In the fission of rung 4, A is 236 on both sides, and the mass falls by 0.186 u.
- wrong: Any two nuclei give out energy when they fuse.
  why: Fusion pays only when everything it makes, loose neutrons included, has less mass than the two nuclei had together.
  right: For ordinary nuclei near stability, two that are each as heavy as iron, or heavier, take energy in when they fuse. In every case the measured masses decide.
```

## Tips

- Most nuclei have between 7 and 9 MeV per nucleon. If you get 0.8 or 80, look for a slip.
- The mass defect is a small difference between large numbers. Round only at the end.

## Reminders

```quarry-remind
- skill: Atoms, isotopes, and mass spectra
  text: An atomic mass unit is chosen so that 1 u for one atom is 1 g for a mole of them, to about nine figures.
- skill: Nuclear decay and half-life
  text: In every nuclear equation the A row and the Z row each add up. Mass is the third account, and its shortfall is the energy.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/ladder/rung-1-a-speck-of-mass
  title: 'Rung 1: a speck of mass'
  q: How much energy appears when 1.00 microgram of mass is turned into energy? For how many days would it light a 100-watt lamp?
  steps:
  - do: m = 1.00 × 10⁻⁹ kg, so E = (1.00 × 10⁻⁹)(2.998 × 10⁸)² = 8.99 × 10⁷ J.
    because: E = mc² needs kilograms and meters per second.
  - do: "8.99 × 10⁷ J ÷ 100 J/s = 8.99 × 10⁵ s, and ÷ 86,400 s per day = 10.4 days."
    because: A watt is a joule per second.
  a: "8.99 × 10⁷ J, enough for 10.4 days"
  check: "10.4 days × 86,400 s per day × 100 J/s ≈ 8.99 × 10⁷ J. A millionth of a gram running a lamp for over a week shows the size of c²."
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/ladder/rung-2-which-helium-is-tighter
  title: 'Rung 2: which helium is tighter?'
  q: Compare the binding energy per nucleon of helium-3 (3.016029 u) and helium-4 (4.002603 u).
  steps:
  - do: 'He-3: 2 × 1.007825 + 1.008665 = 3.024315 u, so Δm = 0.008286 u, or 7.718 MeV, or 2.57 MeV per nucleon.'
    because: Two protons and one neutron.
  - do: 'He-4: 2 × 1.007825 + 2 × 1.008665 = 4.032980 u, so Δm = 0.030377 u, or 28.30 MeV, or 7.07 MeV per nucleon.'
    because: Two protons and two neutrons.
  a: |-
    Helium-3: 2.57 MeV per nucleon
    Helium-4: 7.07 MeV per nucleon, bound far more tightly
  check: 'Adding one neutron to He-3 gives out 28.30 − 7.72 = 20.58 MeV. By mass: 3.016029 + 1.008665 − 4.002603 = 0.022091 u, and × 931.5 = 20.58 MeV.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/ladder/rung-3-a-fusion-reaction
  title: 'Rung 3: a fusion reaction'
  q: In ²₁H + ³₁H → ⁴₂He + ¹₀n the atomic masses are 2.014102, 3.016049 and 4.002603 u, and the neutron is 1.008665 u. How much energy does one reaction give out?
  steps:
  - do: 'Before: 5.030151 u. After: 4.002603 + 1.008665 = 5.011268 u.'
    because: Add each side. The two electrons on each side cancel.
  - do: Δm = 0.018883 u, and × 931.5 = 17.59 MeV.
    because: The mass that is gone is the energy given out.
  a: "17.59 MeV"
  check: 'From binding energies: He-4 has 28.30 MeV, while ²H and ³H have 2.22 and 8.48. The gain is 28.30 − 10.70 = 17.60 MeV, the same within rounding.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/ladder/rung-4-a-fission-reaction
  title: 'Rung 4: a fission reaction'
  q: One way uranium-235 splits is ²³⁵₉₂U + ¹₀n → ¹⁴¹₅₆Ba + ⁹²₃₆Kr + 3 ¹₀n. The atomic masses are 235.043930, 140.914403 and 91.926173 u. Find the energy from one such fission, and from one gram of uranium-235 if every nucleus split in this way.
  steps:
  - do: 'Before: 235.043930 + 1.008665 = 236.052595 u. After: 140.914403 + 91.926173 + 3 × 1.008665 = 235.866571 u.'
    because: Three neutrons come out for the one that went in.
  - do: Δm = 0.186024 u, and × 931.5 = 173.3 MeV.
    because: Mass before minus mass after.
  - do: "173.3 MeV × 1.602 × 10⁻¹³ J/MeV = 2.776 × 10⁻¹¹ J for one nucleus."
    because: Turn MeV into joules.
  - do: One gram holds [[6.022 × 10²³|235.04]] = 2.562 × 10²¹ nuclei, so the energy is 7.11 × 10¹⁰ J.
    because: Nuclei in a gram times the energy of each.
  a: "173.3 MeV for one fission\n7.11 × 10¹⁰ J for one gram"
  check: 'Both rows add up: 235 + 1 = 141 + 92 + 3 and 92 = 56 + 36. By mass lost: 0.186024 ÷ 235.04 of a gram is 7.91 × 10⁻⁷ kg, and × c² that is 7.11 × 10¹⁰ J.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/flash/what-is-the-mass-defect-of
  q: What is the mass defect of a nucleus?
  a: The mass of its separate parts minus its own mass.
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/flash/how-much-energy-is-1-u
  q: How much energy is 1 u of mass?
  a: "931.5 MeV."
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/flash/which-nuclei-are-bound-most-tightly
  q: Which nuclei are bound most tightly?
  a: Those near iron and nickel.
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-binding-energy-fission-and-fusion/flash/why-does-splitting-uranium-give-out
  q: Why does splitting uranium give out energy?
  a: The pieces are bound more tightly per nucleon than uranium, and together they have less mass.
```
