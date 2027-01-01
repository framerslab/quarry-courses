---
id: fb191172-50b1-55d5-bfad-02ad91ee3b56
slug: atomic-structure-isotopes-and-mass-spec
title: Atoms, isotopes, and mass spectra
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Atoms, isotopes, and mass spectra

## In plain words

A coin, a leaf and the air in this room are all built from atoms, and an atom is built from at most three kinds of smaller particle. **Protons**, which carry a positive charge, and **neutrons**, which carry none, sit together in a tiny center called the **nucleus**. **Electrons**, which carry a negative charge, move in the space around it. The number of protons names the element: every atom with 37 protons is rubidium, and every rubidium atom has 37. The number of neutrons can vary. Atoms of one element with different numbers of neutrons are **isotopes** of that element. Natural rubidium is a mix of two isotopes, so the mass printed for it in the periodic table, the chart of all the elements, is an average over the mix.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Mass spectrum of rubidium
    data:
      values:
      - mz: "85"
        share: 72.17
      - mz: "87"
        share: 27.83
    mark: bar
    encoding:
      x:
        field: mz
        type: nominal
        title: m/z of the ions, all 1+
      "y":
        field: share
        type: quantitative
        title: Share of the atoms (%)
caption: 'For ions of 1+, m/z is very close to the mass number. Each bar is one isotope of rubidium: 72.17% of its atoms have 48 neutrons (rubidium-85) and 27.83% have 50 (rubidium-87).'
```

![Mass spectrum of rubidium. Share of the atoms (%) by m/z of the ions, all 1+. 72.17 at 85 and 27.83 at 87.](./assets/diagrams/atomic-structure-isotopes-and-mass-spec-picture-1.svg)

## Why it works

A proton and a neutron have nearly the same mass, and each is about 1,800 times as heavy as an electron. So an atom's mass depends almost entirely on how many particles its nucleus holds, and an extra neutron makes the atom heavier without making it a different element. Any sample large enough to weigh holds a vast number of atoms, and for most elements the isotopes come in nearly the same proportions wherever the sample was dug up. So the mass on a balance is the number of atoms times the average mass of one. The more common isotope pulls that average toward its own mass, because more of the atoms being averaged have that mass.

## The rule

The **atomic number** Z is the number of protons. The **mass number** A is the number of protons plus the number of neutrons. So neutrons = A − Z, and electrons = Z − charge, where the charge is 0 for an atom with as many electrons as protons. The **average atomic mass** is the sum, over the isotopes, of (fraction of the atoms) × (mass of one atom), where the fractions add to 1.

## How to do it

1. Find Z in a periodic table: it is the element's atomic number, the one that counts 1, 2, 3 and so on through the table.
2. Subtract Z from the mass number to get the neutrons.
3. For the electrons, subtract the charge from Z, sign included. A charge of 2+ leaves Z − 2 electrons, and a charge of 2− gives Z + 2.
4. For an average atomic mass, turn each percentage into a fraction and multiply it by the mass of that isotope.
5. Keep the extra digits until the products are added, then round the total.

## Table

```quarry-table
head:
- Particle
- Where
- Charge
- Mass (atomic mass units, u)
rows:
- - proton
  - nucleus
  - "1+"
  - "1.0073"
- - neutron
  - nucleus
  - "0"
  - "1.0087"
- - electron
  - around the nucleus
  - "1−"
  - "0.00055"
```

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/example
title: The average of a few thousand atoms
q: 'The element thallium has two natural isotopes. Picture 2,500 thallium atoms in their natural mix: 738 of thallium-203, each with a mass of 202.972 u, and 1,762 of thallium-205, each with a mass of 204.974 u. What is the average mass of one atom?'
steps:
- do: 'The lighter atoms together: 738 × 202.972 u = 149,793.3 u.'
  because: Every one of them has the same mass, so multiply the mass by the count.
- do: 'The heavier atoms together: 1,762 × 204.974 u = 361,164.2 u.'
  because: The second isotope is handled the same way, with its own count and mass.
- do: 'Add and share out: (149,793.3 + 361,164.2) u ÷ 2,500 = 204.3830 u, which rounds to 204.383 u.'
  because: An average is the total divided by how many there are. The atoms were counted, so the masses, with six significant figures, set the digits.
a: "204.383 u"
check: Use the rule with fractions instead of counts. The heavier isotope is 204.974 − 202.972 = 2.002 u heavier and makes up 1,762 ÷ 2,500 = 0.7048 of the atoms, so the average is 202.972 + 0.7048 × 2.002 = 204.383 u.
```

## The trap

Taking neutrons from the average. The box for rubidium says 85.468, and 85.468 − 37 = 48.468 is the neutron count of no atom at all. Neutrons come from the mass number of one isotope: 85 − 37 = 48, or 87 − 37 = 50.

## Other ways to see it

```quarry-ways
- label: As a bag of two kinds of coin
  text: A bag holds 3 coins of 5 g and 1 coin of 9 g. The total is 24 g for 4 coins, so the average coin is 6 g. No coin in the bag weighs 6 g, and 6 is nearer to 5 than to 9 because there are more light coins. An average atomic mass works the same way.
- label: As a balance point
  text: Picture a ruler with a weight of 72 at the 84.9 mark and a weight of 28 at the 86.9 mark. It balances a little more than a quarter of the way from the first mark to the second. That point is the average atomic mass of rubidium, about 85.5.
```

## Going further

```quarry-parts
- title: Writing an isotope
  plain: 'An isotope is written with two small numbers in front of the element''s symbol: its mass number, raised, and then its atomic number, lowered. ^{87}_{37}Rb has 37 protons and 87 − 37 = 50 neutrons. In words it is rubidium-87. When the two numbers are stacked, the mass number is the top one and the atomic number the bottom one.'
  facts:
  - The bottom number may be left out, because the symbol Rb already means 37 protons.
  - Atomic masses are given in **atomic mass units**, u. One u is one twelfth of the mass of a carbon-12 atom, so an atom of carbon-12 has a mass of exactly 12 u.
  - 'A mass number is a count, so it is whole. The mass of an atom is a measurement: rubidium-87 has mass number 87 and a mass of 86.909 u.'
  - 'The number with decimals in a periodic table box is the average atomic mass in u. Tables often call it the atomic weight and print the number alone, because an atomic weight is a ratio: the average mass of an atom divided by one twelfth of the mass of a carbon-12 atom. It is not a mass number.'
- title: Ions
  plain: 'An atom with as many electrons as protons has no charge overall: it is neutral. An atom that has lost or gained electrons is an **ion**. Losing electrons leaves it positive, and it is called a **cation**. Gaining electrons makes it negative, and it is called an **anion**.'
  facts:
  - 'The charge goes at the top right, the number before the sign: Ba²⁺ has lost two electrons and S²⁻ has gained two.'
  - 'A charge of one is written with the sign alone: Rb⁺ has 37 protons and 36 electrons.'
  - The nucleus does not change when an ion forms, so Rb⁺ is rubidium too.
- title: Reading a mass spectrum
  plain: 'A **mass spectrometer** turns the atoms or molecules of a sample (a molecule is a group of atoms joined together) into ions and sorts the ions by their mass divided by their charge, written m/z. The chart it draws is a **mass spectrum**: one peak for each m/z, taller where more ions arrived.'
  facts:
  - For an ion with a charge of 1+, m/z is the same number as its mass in u. The ion lacks one electron, but that changes the mass too little to matter here.
  - When the ions are single atoms of one element, all with charge 1+, each peak is one isotope. The position of the peak gives the isotope's mass, and its height gives the isotope's share of the atoms, as long as the instrument catches every isotope equally well.
  - 'Heights are often drawn with the tallest peak set at 100. Then the heights are not percentages of the sample: divide each height by the sum of all the heights to get the fractions.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Silicon, tallest peak set at 100
        data:
          values:
          - mz: "28"
            height: 100
          - mz: "29"
            height: 5.08
          - mz: "30"
            height: 3.35
        mark: bar
        encoding:
          x:
            field: mz
            type: nominal
            title: Mass-to-charge ratio, m/z
          "y":
            field: height
            type: quantitative
            title: Height of the peak
    caption: Silicon has three stable isotopes. The heights 100, 5.08 and 3.35 add to 108.43, so silicon-28 is 100 ÷ 108.43 = 92.2% of the atoms.
```

## Common mistakes

```quarry-counter
- wrong: Se²⁻ has 32 protons, because its charge is 2−.
  why: An atom with 32 protons is germanium, a different element. Making an ion moves electrons and leaves the nucleus alone.
  right: Se²⁻ has 34 protons, like every selenium atom, and 36 electrons.
- wrong: The isotopes of rubidium are 85 and 87, so the average atomic mass is 86 u.
  why: That average treats the two as equally common. Nearly three atoms in four are the lighter one.
  right: The average is 85.47 u, nearer to the common isotope.
- wrong: An isotope is a radioactive atom.
  why: The word only says that atoms of one element differ in their neutrons. Some isotopes are radioactive, and many are not.
  right: Carbon-12, carbon-13 and carbon-14 are all isotopes of carbon. Of the three, only carbon-14 is radioactive.
```

## Tips

- An average atomic mass lies between the lightest and the heaviest isotope. If your answer falls outside, look for a slip in the fractions.
- In the symbol of an isotope the mass number is on top, and it is the larger number for every atom but hydrogen-1, where both are 1. Top minus bottom gives the neutrons.

## Reminders

```quarry-remind
- skill: Percent to fraction
  text: 'Divide by 100, which moves the decimal point two places to the left: 27.83% = 0.2783.'
- skill: Subtracting a negative
  text: 'Subtracting a negative number adds: 34 − (−2) = 36.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/ladder/rung-1-a-neutral-atom
  title: 'Rung 1: a neutral atom'
  q: How many protons, neutrons and electrons are in a neutral atom of ^{91}_{40}Zr, zirconium-91?
  steps:
  - do: 'Protons: 40. Neutrons: 91 − 40 = 51.'
    because: The bottom number counts protons, and the top number counts protons and neutrons together.
  - do: 'Electrons: 40.'
    because: A neutral atom has one electron for each proton.
  a: "40 protons\n51 neutrons\n40 electrons"
  check: "40 + 51 = 91, the mass number, and 40 positive charges cancel 40 negative ones."
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/ladder/rung-2-an-anion
  title: 'Rung 2: an anion'
  q: How many protons, neutrons and electrons are in ^{80}_{34}Se²⁻, an ion of selenium?
  steps:
  - do: 'Protons: 34. Neutrons: 80 − 34 = 46.'
    because: The nucleus is read as before. The charge has nothing to do with it.
  - do: 'Electrons: 34 − (−2) = 36.'
    because: 'The charge is −2, and subtracting −2 adds 2: the atom has gained two electrons.'
  a: "34 protons\n46 neutrons\n36 electrons"
  check: "34 + 46 = 80, the mass number, and 34 positive charges with 36 negative ones leave 2−."
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/ladder/rung-3-from-the-counts-to-the-symbol
  title: 'Rung 3: from the counts to the symbol'
  q: An ion has 22 protons, 26 neutrons and 18 electrons. Element 22 is titanium, Ti. Write the symbol of the ion with its mass number, atomic number and charge.
  steps:
  - do: 'Mass number: 22 + 26 = 48.'
    because: It counts everything in the nucleus.
  - do: 'Charge: 22 − 18 = 4, positive.'
    because: There are four more protons than electrons, so four electrons have been lost.
  a: ^{48}_{22}Ti⁴⁺
  check: 'Read it back: 48 − 22 = 26 neutrons and 22 − 4 = 18 electrons.'
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/ladder/rung-4-peaks-that-do-not-add-to-100
  title: 'Rung 4: peaks that do not add to 100'
  q: The mass spectrum of silicon has peaks at 27.977 u, 28.976 u and 29.974 u, with heights 100, 5.08 and 3.35. The tallest was set at exactly 100. What is the average atomic mass of silicon?
  steps:
  - do: 'Add the heights: 100 + 5.08 + 3.35 = 108.43.'
    because: The heights are compared with the tallest peak, so their sum stands for the whole sample.
  - do: 'Fractions: 100 ÷ 108.43 = 0.92225, 5.08 ÷ 108.43 = 0.04685 and 3.35 ÷ 108.43 = 0.03090.'
    because: Each fraction is one isotope's share of all the atoms, and the three add to 1.
  - do: "0.92225 × 27.977 + 0.04685 × 28.976 + 0.03090 × 29.974 = 25.802 + 1.358 + 0.926 = 28.086 u."
    because: Each mass counts as often as its isotope occurs.
  - do: 'Round to the hundredths: 28.09 u.'
    because: The height 5.08 has three significant figures, so the product 1.358 can be trusted only to the hundredths, and a sum stops where its least certain term stops.
  a: "28.09 u"
  check: 'Count up from 28 instead. The lightest is 0.023 below 28 and the others are 0.976 and 1.974 above it: −0.92225 × 0.023 + 0.04685 × 0.976 + 0.03090 × 1.974 = 0.086, so the average is 28.086 u.'
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/ladder/rung-5-from-the-average-back-to-the-mix
  title: 'Rung 5: from the average back to the mix'
  q: Iridium has two natural isotopes, with masses 190.96 u and 192.96 u, and an average atomic mass of 192.22 u. To the nearest whole percent, what percentage of its atoms is each isotope?
  steps:
  - do: Call the lighter isotope's fraction x. The other fraction is 1 − x.
    because: There are only two isotopes, so the fractions add to 1.
  - do: "190.96x + 192.96(1 − x) = 192.22."
    because: This is the rule for the average, with the answer known and the fraction unknown.
  - do: "192.96 − 2.00x = 192.22, so 2.00x = 0.74 and x = 0.37."
    because: Multiply out the bracket, gather the x terms, and divide by 2.00.
  - do: The lighter isotope is 37% of the atoms and the heavier is 63%.
    because: "1 − 0.37 = 0.63. The difference 0.74 has two significant figures, so the percentages do too."
  a: "37% of mass 190.96 u\n63% of mass 192.96 u"
  check: "0.37 × 190.96 + 0.63 × 192.96 = 70.66 + 121.56 = 192.22 u."
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/ladder/rung-6-which-element-is-it
  title: 'Rung 6: which element is it?'
  q: 'A piece of pure metal gives a mass spectrum with two peaks: m/z 63, with 69% of the ions, and m/z 65, with 31%. All the ions are 1+. A periodic table gives nickel 58.69 u, copper 63.55 u and zinc 65.38 u. Which metal is it?'
  steps:
  - do: 'Estimate the average from the mass numbers: 0.69 × 63 + 0.31 × 65 = 63.6.'
    because: Every ion is 1+, so m/z reads as mass. The mass numbers stand in for the exact masses, so this is an estimate.
  - do: 'Compare: 63.6 is closest to copper, 63.55 u.'
    because: Nickel is about 5 u away and zinc nearly 2 u away, far more than the error of the estimate.
  a: Copper
  check: Copper has 29 protons, so the peaks are copper-63 with 34 neutrons and copper-65 with 36. The average has to lie between 63 and 65, and that alone rules out nickel and zinc.
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/flash/what-does-the-atomic-number-count
  q: What does the atomic number count, and what does the mass number count?
  a: The atomic number counts the protons. The mass number counts the protons plus the neutrons.
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/flash/how-many-electrons-are-in-te
  q: How many electrons are in Te²⁻, if tellurium has 52 protons?
  a: "54: the charge 2− means two electrons more than protons."
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/flash/in-the-mass-spectrum-of-an
  q: All the ions of an element carry a charge of 1+ and are caught equally well. What do the position and the height of a peak in its mass spectrum tell you?
  a: The position gives the isotope's mass, and the height gives its share of the atoms.
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/flash/why-is-an-average-atomic-mass
  q: An element has two isotopes, one more common than the other. Why is its average atomic mass nearer to one of them?
  a: The more common isotope pulls the average toward its own mass.
- id: general-chemistry/matter-atoms-and-nomenclature/atomic-structure-isotopes-and-mass-spec/flash/average-atomic-mass
  q: average atomic mass
  a: The average atomic mass is the sum, over the isotopes, of (fraction of the atoms) × (mass of one atom), where the fractions add to 1.
```
