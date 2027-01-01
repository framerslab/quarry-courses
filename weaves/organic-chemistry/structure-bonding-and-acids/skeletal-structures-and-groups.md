---
id: e47f87c1-9ac1-599f-a277-f47b78f6fd20
slug: skeletal-structures-and-groups
title: Read a skeletal structure and find its functional groups
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Read a skeletal structure and find its functional groups

## In plain words

A road map draws the roads as plain lines and writes names only at the places you might stop. Chemists draw carbon molecules the same way. Each corner of the zigzag and each loose end is a carbon atom, and its letter is left out. A carbon atom makes four bonds, so any bond you do not see goes to a hydrogen atom, which is left out too. Every other kind of atom, such as oxygen or nitrogen, is written, together with the hydrogens it holds. This drawing is a **skeletal structure**. What stands out in it is where most reactions start: a double or triple bond, or an atom that is not carbon or hydrogen. The atoms at such a place form a **functional group**.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: C=CCCO
  formula: C4H8O
  name: But-3-en-1-ol
caption: 'But-3-en-1-ol, C₄H₈O: four carbons without letters, an OH that is written out, and one C=C at the end far from it.'
```

![But-3-en-1-ol](./assets/diagrams/skeletal-structures-and-groups-picture-1.svg)

## Why it works

Most of a carbon molecule is C−C and C−H bonds. They are strong, and carbon and hydrogen pull on the electrons between them almost equally, so few reactions start there. Leaving the hydrogens out loses nothing, because carbon's four bonds let you put every one back by counting. An oxygen, a nitrogen or a halogen (fluorine, chlorine, bromine or iodine) pulls electrons toward itself, and a double or triple bond holds electrons that are easier to reach. That is why two molecules with different frames and the same functional group tend to react alike.

## The rule

In a skeletal structure, every corner and every line end without a letter is a carbon atom. Where a triple bond meets the next line the drawing runs straight, and that meeting point, if it has no letter, is a carbon too. In this unit every neutral carbon makes four bonds, and every carbon marked + or − makes three. Add up the bonds drawn, a single bond as 1, a double bond as 2 and a triple bond as 3. Each bond that is missing goes to a hydrogen. Every **heteroatom**, meaning any atom other than carbon or hydrogen, is written with its hydrogens. A **functional group** is an atom, or a set of atoms and bonds, that reacts in much the same way in every molecule that holds it.

## How to do it

1. Count the corners and the line ends that have no letter, and the points without a letter where a triple bond meets the next line. That is the number of carbons.
2. At each one, add up the bonds drawn and subtract from 4 (from 3 if the carbon is marked + or −). That is its number of hydrogens.
3. Read the written atoms with the hydrogens beside them.
4. Add everything up and write the formula: C first, H second, then the other elements in alphabetical order.
5. Circle each double bond, each triple bond and each heteroatom, and match it with the table. The groups with a C=O have the next lesson to themselves.

## Table

```quarry-table
head:
- Group
- What to look for
- Example
rows:
- - Alkene
  - C=C
  - CH₂=CH₂, ethene
- - Alkyne
  - C≡C
  - HC≡CH, ethyne
- - Aromatic ring (the benzene kind)
  - a ring of six carbons whose bonds are single and double in turn, or with a circle inside
  - C₆H₆, benzene
- - Alkyl halide
  - F, Cl, Br or I on a carbon that has only single bonds
  - CH₃Cl, chloromethane
- - Alcohol
  - OH on a carbon that has only single bonds
  - CH₃CH₂OH, ethanol
- - Phenol
  - OH on an aromatic ring
  - C₆H₅OH, phenol
- - Ether
  - O between two carbons, neither of them the carbon of a C=O
  - CH₃OCH₃, dimethyl ether
- - Amine
  - neutral N with three single bonds, to one, two or three carbons (none of them the carbon of a C=O) and otherwise to H
  - CH₃NH₂, methylamine
```

## Worked example

```quarry-example
title: From a drawing to a formula
q: The drawing shows a molecule with one oxygen atom. Give its formula and name its functional groups.
visual:
  kind: smiles
  params:
    smiles: CC(C)COCC=C
  caption: A branch at the left, an O in the chain and a double bond at the right end.
  given: true
steps:
- do: 'Count the corners and line ends without a letter: 4 to the left of the O and 3 to the right, so 7 carbons.'
  because: The branch at the left gives one more line end, and every line end is a carbon.
- do: 'Give each carbon its hydrogens. Left of the O: CH₃ and CH₃ at the two ends, CH where they meet, then CH₂. Right of the O: CH₂, CH and CH₂.'
  because: The bonds drawn count 1, 1, 3 and 2 on the left and 2, 3 and 2 on the right, and each count is taken from 4.
- do: 'Add the hydrogens: 3 + 3 + 1 + 2 + 2 + 1 + 2 = 14. The formula is C₇H₁₄O.'
  because: The O has no hydrogen written beside it, so it adds none.
- do: 'Name the groups: the O sits between two carbons and neither is part of a C=O, so it is an ether. The C=C is an alkene.'
  because: The atoms next to a heteroatom decide its name.
a: C₇H₁₄O; an ether and an alkene
check: 'An open chain of 7 carbons with only single bonds holds 2 · 7 + 2 = 16 hydrogens, and an O between two carbons does not change that. A C=C takes the place of two hydrogens: 16 − 2 = 14. The one O is in the ether and the one C=C is the alkene, so no group is left unnamed.'
id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/example
```

## The trap

Reading a letter as one more carbon. In the drawing of ethanol, one line end and one corner are carbons, and the other line stops at OH: two carbons, not three.

## Other ways to see it

```quarry-ways
- label: From a Lewis structure
  text: Begin with the Lewis structure you know from general chemistry, with every atom, bond and lone pair drawn. Draw the carbon chain as a zigzag. Rub out each hydrogen on a carbon together with its bond, then rub out every letter C that still has a line to another atom. A carbon with no such line, as in methane, CH₄, keeps its letters. A skeletal structure is a Lewis structure with the carbons, their hydrogens and most lone pairs left for you to count, so the octets and the formal charges are unchanged.
- label: By the lines at a corner
  text: At a neutral carbon, one line means CH₃, two mean CH₂, three mean CH, and four mean a carbon with no hydrogen. Count a double bond as two lines and a triple bond as three.
  visual:
    kind: smiles
    params:
      smiles: CCC(C)C(C)(C)C
      formula: C8H18
    caption: 'All four cases in one molecule, C₈H₁₈: five ends (CH₃), one corner with two lines (CH₂), one with three (CH) and one with four (C).'
- label: With small numbers
  text: 'Two lines that meet at a corner have two ends and one corner, so three carbons: CH₃, CH₂ and CH₃. That is propane, C₃H₈. Make one of the lines double and the count becomes CH₂, CH and CH₃, which is propene, C₃H₆.'
```

## Common mistakes

```quarry-counter
- wrong: A corner where a double bond and a single bond meet is CH₂, because two lines meet there.
  why: The double bond counts as 2, so three of the carbon's four bonds are drawn.
  right: "4 − 3 = 1, so the corner is CH."
- wrong: An N at a corner with two single bonds hides a hydrogen, the way a carbon would.
  why: Only the hydrogens on carbon are left out.
  right: A nitrogen that holds a hydrogen is written NH. An N written alone holds none.
```

## Tips

- Write the number of hydrogens beside each corner before you add them up.
- Lone pairs are rarely drawn. A neutral O has two and a neutral N has one.
- A name such as but-3-en-1-ol is a label here. How names are built begins in the next unit, with the alkanes.

## Reminders

```quarry-remind
- skill: Formal charge
  text: 'Formal charge = valence electrons − unshared electrons − bonds. A carbon with three bonds and no lone pair: 4 − 0 − 3 = +1.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one corner'
  q: This drawing has one line end, one corner and the letters Cl. What is the formula, and what is the group?
  visual:
    kind: smiles
    params:
      smiles: CCCl
    caption: Two lines that meet at one corner; one of them ends at Cl.
    given: true
  steps:
  - do: The line end and the corner are 2 carbons.
    because: Cl is an atom of its own, so its end of the line is not a carbon.
  - do: The end has one bond drawn, so it is CH₃. The corner has two, so it is CH₂.
    because: "4 − 1 = 3 and 4 − 2 = 2."
  a: C₂H₅Cl, an alkyl halide
  check: Drawn in full it is CH₃−CH₂−Cl, and each carbon has four bonds.
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/ladder/rung-1-one-corner
- title: 'Rung 2: a ring'
  q: A ring with five corners holds one double bond. What is its formula?
  visual:
    kind: smiles
    params:
      smiles: C1=CCCC1
    caption: Five corners, no line ends, one double bond.
    given: true
  steps:
  - do: Five corners are 5 carbons.
    because: A ring has corners and no ends.
  - do: The two corners on the double bond have three bonds drawn, so each is CH. The other three have two, so each is CH₂.
    because: The double bond counts as 2, and the single bond beside it as 1.
  - do: "2 · 1 + 3 · 2 = 8 hydrogens."
    because: Add the hydrogens of all five corners.
  a: C₅H₈
  check: 'A ring of five CH₂ corners is C₅H₁₀, and turning one single bond into a double bond removes two hydrogens: C₅H₈.'
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/ladder/rung-2-a-ring
- title: 'Rung 3: a ring with a circle'
  q: Give the formula of this molecule, and say whether its OH makes it an alcohol or a phenol. The circle stands for three double bonds spread around the ring.
  visual:
    kind: smiles
    params:
      smiles: COc1ccc(CO)cc1
    caption: An aromatic ring with an O at the left and a corner that leads to OH at the right.
    given: true
  steps:
  - do: The ring has 6 carbons, and each spends 3 of its 4 bonds inside the ring.
    because: Two single bonds to its neighbors and a share of the double bonds make 3.
  - do: Four ring carbons hold one hydrogen each. The two that carry a side group hold none.
    because: The fourth bond goes either to a hydrogen or to the side group.
  - do: 'The side groups are O−CH₃ and CH₂−OH. Carbons: 6 + 1 + 1 = 8. Hydrogens: 4 + 3 + 2 + 1 = 10.'
    because: A line end is CH₃, a corner with two lines is CH₂, and the hydrogen of OH is written.
  - do: The OH is on the CH₂, which has only single bonds.
    because: A phenol has its OH on the ring itself.
  a: C₈H₁₀O₂; the OH makes it an alcohol (it also holds an ether and an aromatic ring)
  check: 'Start from benzene, C₆H₆. Trading an H for OCH₃ adds CH₂O, and trading another for CH₂OH adds CH₂O again: C₈H₁₀O₂. The OH came in with the CH₂, so it is on that carbon and not on the ring: an alcohol.'
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/ladder/rung-3-a-ring-with-a-circle
- title: 'Rung 4: a carbon with a charge'
  q: One corner of this ion is written CH+, a carbon with a + charge. Check its hydrogen count with the rule for a charged carbon, and give the formula of the ion.
  visual:
    kind: smiles
    params:
      smiles: CC[CH+]C
    caption: Two line ends, one plain corner and one corner written CH+.
    given: true
  steps:
  - do: The charged corner has two bonds drawn, so it holds 3 − 2 = 1 hydrogen, the one that is written.
    because: A carbon with a charge of +1 has three bonds and no lone pair.
  - do: The others are CH₃, CH₂ and CH₃, so the hydrogens add up to 3 + 2 + 1 + 3 = 9.
    because: Neutral carbons are counted from 4.
  a: "1 hydrogen; C₄H₉⁺"
  check: 'The formal charge on that carbon is 4 valence electrons − 0 unshared − 3 bonds = +1, as the drawing says. For the whole ion: butane is C₄H₁₀, and taking away H⁻ leaves C₄H₉⁺.'
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/ladder/rung-4-a-carbon-with-a-charge
```

## Flash cards

```quarry-flash
- q: What stands at a corner with no letter and no charge?
  a: A carbon atom, with enough hydrogens to give it four bonds.
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/flash/what-stands-at-a-corner-with
- q: How many hydrogens are on a neutral carbon drawn with three single bonds?
  a: "1, because 4 − 3 = 1."
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/flash/how-many-hydrogens-are-on-a
- q: What is a heteroatom?
  a: Any atom other than carbon or hydrogen.
  id: organic-chemistry/structure-bonding-and-acids/skeletal-structures-and-groups/flash/what-is-a-heteroatom
```
