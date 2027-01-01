---
id: ee41ab52-fc7c-5bb5-b6a1-3c90344b0c0a
slug: intermolecular-forces-and-properties
title: Intermolecular forces and properties
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Intermolecular forces and properties

## In plain words

Molecules cling to one another. The pull between neighbors is far weaker than the bonds inside a molecule, but it decides whether a substance is a gas, a liquid or a solid at room temperature. Think of a crowd of couples holding hands: the couples are the molecules, held firmly together, and the crowd around them stands only loosely packed. Heat the crowd and the couples drift apart from one another, while each pair keeps holding hands. That is boiling. The pulls between molecules are called **intermolecular forces**. In each of them the pull is between a slightly positive place on one molecule and a slightly negative place on another. The stronger they are, the more heat it takes to separate the molecules.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Main force
  - Boils at
  rows:
  - - dispersion
    - −42 °C
  - - dipole-dipole
    - −25 °C
  - - hydrogen bond
    - "78 °C"
  focus: []
caption: 'Three molecules of nearly the same mass: propane (44 g/mol) in the first row, dimethyl ether (46) in the second and ethanol (46) in the third. The stronger the force between molecules, the higher the boiling point, here at 1 atm: −42 °C, −25 °C and 78 °C.'
```

![Values compared in marked rows](./assets/diagrams/intermolecular-forces-and-properties-picture-1.svg)

## Why it works

A polar molecule has a δ+ end and a δ− end, and the δ+ end of one attracts the δ− end of the next. A nonpolar molecule has no lasting ends, but its electrons are always moving. For an instant there are more of them on one side, which makes a brief dipole. That dipole pushes and pulls on the electrons of the neighbor and makes a matching dipole there, and the two attract. A large cloud of electrons is held loosely and shifts more, so large molecules attract more strongly. A liquid boils when its vapor pressure has risen to the pressure of the air around it, and molecules that cling harder need a higher temperature for that.

## The rule

**Dispersion forces** act between all molecules and as a rule grow with the number of electrons and with the area of contact. **Dipole-dipole forces** act between polar molecules. A **hydrogen bond** is a strong attraction, most often between an H that is bonded to N, O or F and a lone pair on an N, O or F nearby. **Ion-dipole forces** act between an ion and a polar molecule. For molecules of similar size the usual order is hydrogen bonding > dipole-dipole > dispersion alone. Stronger forces usually go with a higher boiling point, more resistance to flow, more surface tension and, at the same temperature, a lower vapor pressure. The boiling points in this unit are at 1 atm.

## How to do it

1. Draw the Lewis structure and find the shape. Decide whether the molecule is polar.
2. Look for an H bonded directly to N, O or F. If there is one, and a lone pair on an N, O or F as well, the molecules usually form hydrogen bonds with one another.
3. List the forces. Every molecule has dispersion. Polar ones add dipole-dipole.
4. As a first estimate for molecules of similar size, rank them by their strongest kind of force.
5. If the kinds are the same, the molecule with more electrons usually boils higher. If the electrons are equal in number, the longer, less compact molecule usually does. With hydrogen bonds, how many each molecule can form counts too.
6. If the size and the kind of force point in different directions, look up a measured value.

## Table

```quarry-table
head:
- Force
- Acts between
- Example
rows:
- - Dispersion
  - all molecules
  - propane, CCl₄, and every other substance made of molecules
- - Dipole-dipole
  - polar molecules
  - acetone, dimethyl ether
- - Hydrogen bond
  - H on N, O or F and a lone pair on N, O or F
  - water, ethanol, ammonia
- - Ion-dipole
  - ions and polar molecules
  - Na⁺ and Cl⁻ dissolved in water
```

## Worked example

```quarry-example
title: Three liquids of one size
q: Butane, CH₃CH₂CH₂CH₃, and acetone, (CH₃)₂C=O, both have a molar mass of 58 g/mol, and 1-propanol, CH₃CH₂CH₂OH, has 60 g/mol. Order them by boiling point, from the lowest, and name the strongest force in each.
steps:
- do: 'Butane has only C–C and C–H bonds, so it is nonpolar: dispersion only.'
  because: Carbon and hydrogen pull on electrons almost equally.
- do: 'Acetone has a polar C=O bond, and the rest of the molecule does not balance it: dipole-dipole. Every H is on carbon, so acetone forms no hydrogen bonds with its own kind.'
  because: The carbon of C=O is trigonal planar, with O at one corner and carbon at the other two.
- do: "1-Propanol has an O–H: hydrogen bonds."
  because: An H on O is attracted to a lone pair on the O of a neighbor.
- do: The order is butane, acetone, 1-propanol.
  because: The masses are nearly equal, so as a first estimate dispersion is about the same in all three, and the added force decides.
a: Butane (dispersion) < acetone (dipole-dipole) < 1-propanol (hydrogen bonds)
check: The measured boiling points are about 0 °C, 56 °C and 97 °C.
id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/example
```

## The trap

Thinking that boiling breaks molecules apart. When water boils, the hydrogen bonds between molecules let go and the O–H bonds inside them do not. The bubbles in the pot are steam, H₂O, not hydrogen and oxygen.

## Other ways to see it

```quarry-ways
- label: As a ladder
  text: Climb with three molecules of about 30 g/mol. On the bottom rung ethane, C₂H₆, has dispersion only and boils at −89 °C. One rung up formaldehyde, CH₂O, is polar as well and boils at −19 °C. On the top rung methanol, CH₃OH, adds hydrogen bonds and boils at 65 °C. Each new kind of force raised the boiling point by 70 to 84 degrees.
- label: With the energy
  text: Boiling one mole of water takes about 41 kJ. Breaking its molecules into atoms would take about 926 kJ, since each molecule has two O–H bonds of about 463 kJ/mol. The kettle pays the small price, not the large one. Steam is made of whole H₂O molecules.
```

## Going further

```quarry-parts
- title: 'Dispersion: size and shape'
  plain: In the simple sorting used here, dispersion is the only force between nonpolar molecules, so they show it most clearly. Two things make it stronger. More electrons make a cloud that shifts more. And a long molecule can lie along its neighbor and touch it in many places, while a round one touches at one spot, like two pencils side by side against two marbles.
  facts:
  - How readily an electron cloud shifts is called its **polarizability**. Among atoms or molecules of a like kind, it grows with the number of electrons and with the size of the cloud.
  - 'Size: propane, C₃H₈, boils at −42 °C, butane, C₄H₁₀, at about 0 °C, pentane, C₅H₁₂, at 36 °C and hexane, C₆H₁₄, at 69 °C.'
  - 'Shape: three molecules have the formula C₅H₁₂. The straight chain, pentane, boils at 36 °C, the branched one, isopentane, at 28 °C and the round one, neopentane, at 9.5 °C.'
  visual:
    kind: fntable
    params:
      in: Carbon atoms
      out: Boils at, °C
      x:
      - 3
      - 4
      - 5
      - 6
      "y":
      - −42
      - "0"
      - "36"
      - "69"
    caption: 'Boiling points of the straight chains with 3 to 6 carbon atoms: −42, about 0, 36 and 69 °C. Each added carbon brings more electrons and raises the boiling point.'
  example:
    title: Fluorine or chlorine around carbon
    q: CF₄ and CCl₄ are both tetrahedral. Which has the higher boiling point?
    steps:
    - do: Both are nonpolar, so both have dispersion forces only.
      because: Four equal pulls toward the corners of a tetrahedron cancel, whatever the four atoms are.
    - do: 'Count electrons: CF₄ has 6 + 4 × 9 = 42, and CCl₄ has 6 + 4 × 17 = 74. CCl₄ boils higher.'
      because: More electrons in a larger cloud shift more, so the brief dipoles are stronger.
    a: CCl₄
    check: 'Measured: CCl₄ boils at 77 °C and CF₄ at −128 °C. The C–F bond is the more polar of the two, which does not matter once the pulls cancel.'
    id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/parts/dispersion-size-and-shape/example
- title: Hydrogen bonds
  plain: 'Hydrogen has one electron and no inner shell. When it is bonded to N, O or F, that electron is drawn away, and the bare side of the H can come very close to a lone pair on a neighbor. The attraction that results is usually among the strongest between small neutral molecules. It is not a covalent bond: the H remains bonded to its own atom and is attracted to the other.'
  facts:
  - To give a hydrogen bond of the usual kind, a molecule needs an H on N, O or F. To receive one, it needs a lone pair on N, O or F that is free to face the H.
  - Dimethyl ether, CH₃–O–CH₃, has H and O, but every H is on carbon. Its molecules cannot form hydrogen bonds with one another.
  - Water boils at 100 °C. H₂S has the same shape and nearly twice the mass, but forms no hydrogen bonds to speak of, and it boils at −60 °C.
  visual:
    kind: note
    params:
      lines:
      - O–H ··· O
      - 'O–H: a covalent bond, inside a molecule'
      - 'H ··· O: a hydrogen bond, between two'
      - Boiling breaks the dots, not the line
    caption: A hydrogen bond between two water molecules. The line is the covalent bond that holds H to its own oxygen. The dots are the attraction to a lone pair on the oxygen of the next molecule.
  example:
    title: Who can bond with whom
    q: Take methanol, CH₃OH, trimethylamine, (CH₃)₃N, and methane, CH₄. Which can form hydrogen bonds with its own kind? Which can receive a hydrogen bond from water?
    steps:
    - do: Look for an H on N, O or F. Methanol has O–H. In trimethylamine and in methane every H is on carbon. Only methanol forms hydrogen bonds with its own kind.
      because: Trimethylamine contains both H and N, but the H must be bonded to the N, and it is not.
    - do: Look for a lone pair on N, O or F. Methanol has two on O and trimethylamine has one on N, so both can receive one from water's O–H. Methane has none.
      because: Water supplies the H, so the other molecule needs only the lone pair.
    a: |-
      With its own kind: methanol only
      From water: methanol and trimethylamine
    check: 'Methanol has both an O–H and lone pairs, trimethylamine has a lone pair and no N–H, and methane has neither. The boiling points fit: methanol 65 °C, trimethylamine about 2 °C and methane −162 °C.'
    id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/parts/hydrogen-bonds/example
- title: What the forces do to a liquid
  plain: The same attractions show up in everything a liquid does. Molecules that hold on tightly are slow to leave, slow to slide past one another, and pull the surface of the liquid together.
  facts:
  - '**Vapor pressure** is the pressure of the vapor above a liquid in a closed container at a given temperature, once it is steady and some liquid is left. Strong forces keep molecules in the liquid, so at a given temperature the vapor pressure is lower.'
  - '**Viscosity** is resistance to flow. Strong forces and long molecules that tangle both raise it, which is why cooking oil pours more slowly than water.'
  - '**Surface tension** is the energy it takes to make each new square meter of surface. Molecules at the surface have fewer neighbors and are pulled inward, so a small drop draws itself into a ball.'
  - A liquid with a low boiling point usually has a high vapor pressure at room temperature and, in the same air, dries up fast.
  visual:
    kind: value_rows
    params:
      headings:
      - Property
      - Strong forces
      rows:
      - - Boiling point
        - high
      - - Vapor pressure
        - low
      - - Viscosity
        - high
      - - Surface tension
        - high
      focus:
      - 2
    caption: What strong forces between the molecules do to four properties of a liquid at a given temperature. Vapor pressure, marked, is low, and the other three are high.
  example:
    title: Two spills on a bench
    q: 'A thought experiment, because both vapors catch fire easily: a drop of pentane and a drop of hexane of the same size lie on a bench at 20 °C. Which has the higher vapor pressure, and which dries up first?'
    steps:
    - do: Both are nonpolar chains. Hexane, C₆H₁₄, has more electrons and more contact than pentane, C₅H₁₂, so its forces are stronger.
      because: Dispersion grows with the number of electrons and with the area of contact.
    - do: Pentane has the weaker forces, so it has the higher vapor pressure and dries up first.
      because: Its molecules need less energy to leave the liquid.
    a: Pentane, in both cases
    check: Pentane boils at 36 °C, only 16 degrees above the bench, and hexane at 69 °C.
    id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/parts/what-the-forces-do-to-a-liquid/example
- title: Ions in water, and why water is special
  plain: 'A water molecule is bent, so its pulls do not cancel: the oxygen side is δ− and the hydrogen side is δ+. Drop salt into water and the molecules turn their oxygen side to each Na⁺ and their hydrogen side to each Cl⁻. One such attraction is weaker than the bond between the ions, but every ion gets several, and with the ions free to spread out as well, that is enough to take many crystals apart.'
  facts:
  - A smaller ion or one with a larger charge attracts water more strongly. Mg²⁺ holds water molecules more tightly than Na⁺ does.
  - 'Each water molecule usually takes part in up to four hydrogen bonds: it gives two through its H atoms and receives two on its lone pairs.'
  - That network gives water a high boiling point and a high surface tension for so small a molecule. Water also dissolves salts and many polar substances, and it takes in a lot of heat for each degree it warms, which helps to keep the temperature of a living body steady.
  visual:
    kind: value_rows
    params:
      headings:
      - Ion
      - Water's side
      rows:
      - - Na⁺
        - oxygen, δ−
      - - Cl⁻
        - hydrogen, δ+
      focus: []
    caption: How water molecules turn around dissolved salt. Na⁺ faces the oxygen side, which is δ−. Cl⁻ faces the hydrogen side, which is δ+.
```

## Common mistakes

```quarry-counter
- wrong: Any molecule that contains both H and O can form hydrogen bonds with its own kind.
  why: The H has to be bonded to the O, or to N or F. In acetone every H is on carbon.
  right: Acetone can receive a hydrogen bond from water, but two acetone molecules cannot form one with each other.
- wrong: A nonpolar substance always boils at a lower temperature than a polar one.
  why: Dispersion grows with size. CCl₄ is nonpolar and has 74 electrons. Acetone is polar and has 32.
  right: CCl₄ boils at 77 °C and acetone at 56 °C. Compare the kinds of force only between molecules of similar size.
```

## Tips

- Intermolecular means between molecules, and intramolecular means inside one. An international flight goes between nations.
- A hydrogen bond is not the bond between H and O inside water. It is the pull from one molecule to the next. (A large molecule can also hold itself in shape with such bonds.)
- When you explain a boiling point, name the force and the feature that causes it: "hydrogen bonds, because it has an O–H."

## Reminders

```quarry-remind
- skill: Lewis, VSEPR, and hybridization
  text: A molecule is usually polar if its bonds are polar and their pulls do not cancel. Water is bent and polar, and CO₂ is linear and nonpolar.
```

## Flash cards

```quarry-flash
- q: What does a molecule usually need to give a hydrogen bond?
  a: An H bonded directly to N, O or F.
  id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/flash/what-must-a-molecule-have-to
- q: Which intermolecular force acts between all molecules?
  a: The dispersion force.
  id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/flash/which-intermolecular-force-acts-between-all
- q: What comes apart when water boils?
  a: The hydrogen bonds between the molecules. The O–H bonds inside them stay whole.
  id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/flash/what-comes-apart-when-water-boils
- q: Two liquids are at the same temperature. The one with stronger forces between its molecules has which vapor pressure, the higher or the lower?
  a: As a rule the lower. Strong forces keep its molecules in the liquid.
  id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/flash/two-liquids-are-at-the-same
- q: Why does pentane boil at a higher temperature than neopentane, with the same formula C₅H₁₂?
  a: Pentane is a long chain and touches its neighbors over a larger area, so its dispersion forces are stronger.
  id: general-chemistry/electrons-bonding-and-imfs/intermolecular-forces-and-properties/flash/why-does-pentane-boil-at-a
```
