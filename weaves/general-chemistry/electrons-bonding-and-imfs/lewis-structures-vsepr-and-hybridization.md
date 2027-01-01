---
id: "14f4604d-6e98-542e-81b5-f77a1ca83537"
slug: lewis-structures-vsepr-and-hybridization
title: Lewis, VSEPR, and hybridization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Lewis, VSEPR, and hybridization

## In plain words

Pairs of electrons repel one another, so the pairs around an atom spread out as far as they can. Balloons tied together at their necks do the same: two point opposite ways, three make a flat triangle, and four point to the corners of a pyramid with a triangular base. That is the idea of **VSEPR**, short for valence shell electron pair repulsion. Count the directions in which an atom holds electrons. Each atom bonded to it is one direction, whether the bond is single, double or triple, and each lone pair is one. A direction is called an **electron domain**. The number of domains sets the angles. The **molecular shape** is then named from the atoms alone.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Molecule
  - Lone pairs
  - Angle
  rows:
  - - CH₄
    - "0"
    - "109.5°"
  - - NH₃
    - "1"
    - "106.7°"
  - - H₂O
    - "2"
    - "104.5°"
  focus: []
caption: 'Three molecules whose central atom has four electron domains. With no lone pair the angle between bonds is 109.5°. Each lone pair squeezes it: 106.7° in ammonia with one, 104.5° in water with two.'
```

![Values compared in marked rows](./assets/diagrams/lewis-structures-vsepr-and-hybridization-picture-1.svg)

## Why it works

Four pairs drawn on flat paper would stand 90° apart. In space they can do better: pointing to the four corners of a tetrahedron, a pyramid with a triangular base, they are all 109.5° apart, and no arrangement of four gives them more room. Greater distance means weaker repulsion and lower energy, so the molecule settles there. A lone pair is held by one nucleus only, so it spreads wider than a bonding pair and pushes the bonds closer together. A double bond counts as one domain because its two pairs lie in the same direction, between the same two atoms.

## The rule

Domains = bonded atoms + lone pairs on the central atom. 2 domains stand 180° apart, 3 stand 120° apart, 4 stand 109.5° apart, 5 stand 120° or 90° from their neighbors, and 6 stand 90° from theirs. In both, opposite ones are 180° apart. Lone pairs usually make the angles between bonds a little smaller. A molecule is **polar** if one side of it is slightly negative and the other slightly positive. That usually takes polar bonds whose pulls do not cancel. **Hybridization**, in this simple model, and when no lone pair is spread over neighboring atoms, follows the domains: 2 is sp, 3 is sp², 4 is sp³.

## How to do it

1. Draw the Lewis structure.
2. Count the domains on the central atom: one for each bonded atom and one for each lone pair.
3. Take the angles from the number of domains. Lone pairs usually make the angles between bonds a little smaller. They do not where they balance one another, as in XeF₂ and XeF₄.
4. Name the shape from the positions of the atoms only. Use the table.
5. For polarity, mark the polar bonds and ask whether the pulls cancel. Equal pulls cancel when they point evenly all round: in two opposite directions, to the corners of a flat triangle, or to the corners of a tetrahedron. A lone pair on the central atom, or one atom that differs from the rest, usually spoils it.
6. For hybridization, read the label from the number of domains.

## Table

```quarry-table
head:
- Domains
- Lone pairs
- Shape
- Angles
- Example
rows:
- - "2"
  - "0"
  - linear
  - "180°"
  - CO₂
- - "3"
  - "0"
  - trigonal planar, a flat triangle
  - "120°"
  - BF₃
- - "3"
  - "1"
  - bent
  - a little under 120°
  - SO₂
- - "4"
  - "0"
  - tetrahedral
  - "109.5°"
  - CH₄
- - "4"
  - "1"
  - trigonal pyramidal
  - under 109.5°
  - NH₃
- - "4"
  - "2"
  - bent
  - under 109.5°
  - H₂O
- - "5"
  - "0"
  - trigonal bipyramidal
  - "120°, 90° and 180°"
  - PF₅
- - "5"
  - "1"
  - seesaw
  - well under 120°, a little under 90°, a little under 180°
  - SF₄
- - "5"
  - "2"
  - T-shaped
  - a little under 90°, a little under 180°
  - BrF₃
- - "5"
  - "3"
  - linear
  - "180°"
  - XeF₂
- - "6"
  - "0"
  - octahedral
  - "90° and 180°"
  - SF₆
- - "6"
  - "1"
  - square pyramidal
  - a little under 90°, a little under 180°
  - BrF₅
- - "6"
  - "2"
  - square planar
  - "90° and 180°"
  - XeF₄
```

## Worked example

```quarry-example
title: 'BF₃ and NF₃: one letter apart'
q: The Lewis structure of BF₃ has three bonds and no lone pair on boron. That of NF₃ has three bonds and one lone pair on nitrogen. Find the shape, the angle, the hybridization and the polarity of each.
steps:
- do: 'BF₃: 3 bonded atoms and 0 lone pairs make 3 domains. The shape is trigonal planar, 120°, and boron is sp².'
  because: Three directions spread out in a flat triangle, and 3 domains go with sp².
- do: 'NF₃: 3 bonded atoms and 1 lone pair make 4 domains. The shape is trigonal pyramidal, the angle is under 109.5°, and nitrogen is sp³.'
  because: Four directions point to the corners of a tetrahedron. One corner is the lone pair, which squeezes the bonds and is left out of the name.
- do: 'BF₃ is nonpolar: three equal pulls, 120° apart in one plane, cancel.'
  because: No side of the flat triangle differs from another.
- do: 'NF₃ is polar: all three fluorines are on one side of the nitrogen, so their pulls do not cancel.'
  because: Fluorine has the higher electronegativity, and the pyramid has a top and a bottom that differ.
a: |-
  BF₃: trigonal planar, 120°, sp², nonpolar
  NF₃: trigonal pyramidal, under 109.5°, sp³, polar
check: The measured angles are 120° for BF₃ and 102.4° for NF₃, below 109.5° as predicted.
id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/example
```

## The trap

Naming the shape from the domains. Ammonia has four domains, which point to the corners of a tetrahedron, but its shape is not tetrahedral. Only four atoms are there to see, one N above three H, and they make a low pyramid. Count the domains with the lone pairs, then name the shape without them.

## Other ways to see it

```quarry-ways
- label: In two looks
  text: 'Look at water twice. First see everything: oxygen has two bonds and two lone pairs, four domains pointing to the corners of a pyramid with a triangular base. Now cover the lone pairs and look at the atoms only: H, O and H in a bent line. The first look explains the angle. The second look gives the name of the shape, bent.'
- label: As people on a bench
  text: Four people sit down on a round bench and spread out evenly. One of them spreads their elbows, and the other three have to sit closer together. A lone pair has wide elbows, because only one nucleus holds it. A bonding pair is drawn out toward a second nucleus and takes up less room beside the central atom.
- label: With a limit
  text: 'The count for H₂S is the same as for water: two bonds and two lone pairs. The model says bent, with an angle under 109.5°, and both are right. The measured angle, though, is 92.1°, far below water''s 104.5°. So trust VSEPR for the shape and for the direction of the squeeze, and take the exact angle from a measurement.'
```

## Going further

```quarry-parts
- title: Polar bonds, polar molecules
  plain: 'A bond between atoms of clearly different electronegativity usually has a δ− end, at the atom that pulls harder, and a δ+ end. Such a pair of ends is a **dipole**. Picture each polar bond as a rope that pulls on the center of the molecule. If the pulls balance, the molecule as a whole has no δ− side and is nonpolar. If they do not, one side of the molecule is δ− and the other δ+: it is polar.'
  facts:
  - CO₂ is linear. Its two C=O pulls are equal and opposite, so CO₂ is nonpolar although its bonds are polar.
  - Water is bent. Its two O–H pulls both lean toward the oxygen side, so they add up, and water is polar.
  - 'In CCl₄ four equal pulls point to the corners of a tetrahedron and cancel. Replace one chlorine with hydrogen and they no longer do: CHCl₃ is polar.'
  - Molecules made only of carbon and hydrogen are usually treated as nonpolar, whatever their shape.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - -3.875
        - 3
        - O–H
      - - 0
        - 0
        - 3.875
        - 3
        - O–H
      - - 0
        - 0
        - 0
        - 6
        - net
      guides:
      - - -3.875
        - 3
        - 0
        - 6
      - - 3.875
        - 3
        - 0
        - 6
      angle: []
    caption: 'The pulls of water''s two O–H bonds, equal in size and 104.5° apart, as arrows drawn from one point. The sideways parts are equal and opposite, so they cancel. The upward parts add: 3 + 3 = 6. The net pull points to the oxygen side, so water is polar.'
  example:
    title: Two oxides with two oxygens
    q: CO₂ has 16 valence electrons and SO₂ has 18. Which of the two molecules is polar?
    steps:
    - do: 'CO₂: the Lewis structure is O=C=O with no lone pair on carbon. 2 domains, linear.'
      because: Each double bond is one domain.
    - do: 'SO₂: two S–O bonds use 4 electrons and the octets of the oxygens use 12, leaving 18 − 16 = 2, one lone pair on sulfur. With two bonded atoms that is 3 domains, so the shape is bent.'
      because: Moving a pair in from an oxygen to give sulfur its octet makes a double bond, and the number of domains stays the same.
    - do: In CO₂ the two pulls are opposite and cancel. In SO₂ they meet at about 120° and do not.
      because: Oxygen pulls harder than carbon or sulfur, so every bond here is polar. The shape decides whether the pulls balance.
    a: SO₂ is polar. CO₂ is not.
    check: The measured angles are 180° in CO₂ and 119.5° in SO₂.
    id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/parts/polar-bonds-polar-molecules/example
- title: Hybridization, sigma bonds and pi bonds
  plain: 'An atom''s s orbital is round, and its p orbitals stand at 90° to one another. Neither fits an angle of 109.5°. **Hybridization** is the description that fits: blend the s orbital with one, two or three p orbitals, and you get the same number of equal orbitals, called hybrids, that point along the domains. Any p orbital left out of the blend is free to make the second or third bond.'
  facts:
  - One s and one p make two sp orbitals, 180° apart. One s and two p make three sp² orbitals, 120° apart. One s and three p make four sp³ orbitals, 109.5° apart.
  - A **sigma bond** (σ) is formed by two orbitals that meet head on, along the line between the nuclei. Every single bond is a sigma bond.
  - A **pi bond** (π) is formed by two p orbitals side by side, with electrons on both sides of that line. It is the second bond of a double bond, and the second and third of a triple bond.
  - Turning one end of a double bond would pull the side-by-side p orbitals out of line, so a double bond does not rotate the way a single bond does.
  visual:
    kind: value_rows
    params:
      headings:
      - Bond
      - Sigma (σ)
      - Pi (π)
      rows:
      - - single
        - "1"
        - "0"
      - - double
        - "1"
        - "1"
      - - triple
        - "1"
        - "2"
      focus: []
    caption: What each kind of bond is made of. Every bond has one sigma bond. A double bond adds one pi bond, and a triple bond adds two.
  example:
    title: Both carbons of acetonitrile
    q: Acetonitrile is CH₃–C≡N. Give the hybridization and the bond angle at each carbon, and count the sigma and pi bonds of the molecule.
    steps:
    - do: 'The CH₃ carbon is bonded to 4 atoms and has no lone pair: 4 domains, sp³, about 109.5°.'
      because: Three hydrogens and the other carbon are four directions.
    - do: 'The other carbon is bonded to 2 atoms and has no lone pair: 2 domains, sp, 180°.'
      because: The triple bond is one direction, and the single bond to CH₃ is the other.
    - do: 'Sigma: 3 from C–H, 1 from C–C and 1 from C≡N, 5 in all. Pi: 2, both in C≡N.'
      because: Each bond has one sigma. A triple bond has two pi bonds besides.
    a: |-
      CH₃ carbon: sp³, about 109.5°
      C≡N carbon: sp, 180°
      5 sigma bonds and 2 pi bonds
    check: 'Shared pairs counted from the formula: 3 + 1 + 3 = 7, and 5 + 2 = 7.'
    id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/parts/hybridization-sigma-bonds-and-pi-bonds/example
```

## Common mistakes

```quarry-counter
- wrong: A molecule with polar bonds is a polar molecule.
  why: The pulls can cancel. CO₂ and BF₃ have polar bonds and symmetric shapes.
  right: Find the shape first, then ask whether the pulls balance.
- wrong: The double bond in SO₂ counts as two domains, so sulfur has four.
  why: Both pairs of a double bond lie in one direction, between the same two atoms.
  right: 'Sulfur has 3 domains: two bonded atoms and one lone pair. The angle, 119.5°, is close to 120° and far from 109.5°.'
```

## Tips

- The letters s, p, p, p counted off by domains give the label: 2 domains use s and p, sp; 3 use s, p and p, sp²; 4 use all four, sp³.
- Only the lone pairs on the central atom count among its domains. The lone pairs on the outer atoms do not.
- Hybridization describes a shape you already know. It does not cause the shape, so find the domains first.

## Reminders

```quarry-remind
- skill: Lewis structures, formal charge, and resonance
  text: After the outer atoms have their octets, the electrons left over go on the central atom as lone pairs. NF₃ ends with one lone pair on N, and BF₃ with none on B.
- skill: Ionic, covalent, and metallic bonds
  text: δ− marks the atom that pulls harder on the shared pair, and δ+ marks the other one.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: four atoms of one kind'
  q: In silicon tetrachloride, SiCl₄, silicon has four single bonds and no lone pair. Find the shape and the angle, and say whether the molecule is polar.
  steps:
  - do: "4 bonded atoms and 0 lone pairs make 4 domains: tetrahedral, 109.5°."
    because: Four directions are farthest apart at the corners of a tetrahedron.
  - do: The four Si–Cl bonds are polar, and their pulls are equal, so they cancel. The molecule is nonpolar.
    because: The four corners of a tetrahedron are all alike, so no side of the molecule differs from another.
  a: Tetrahedral, 109.5°, nonpolar
  check: This is the case of CCl₄ with silicon in the place of carbon, one row lower in the same column.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/ladder/rung-1-four-atoms-of-one-kind
- title: 'Rung 2: one atom changed'
  q: Replace one chlorine of SiCl₄ with hydrogen to get SiHCl₃. What happens to the shape and to the polarity?
  steps:
  - do: Silicon is bonded to 4 atoms and has no lone pair, so there are 4 domains and the shape is tetrahedral, with angles near 109.5°.
    because: The count depends on how many atoms there are, not on which ones.
  - do: The pulls no longer cancel. Three corners pull with chlorine's strength and one with hydrogen's. The molecule is polar.
    because: Chlorine's electronegativity is 3.16 and hydrogen's is 2.20, so the four pulls are not equal.
  a: Tetrahedral as before, but polar
  check: It is the same change as from CCl₄, nonpolar, to CHCl₃, polar.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/ladder/rung-2-one-atom-changed
- title: 'Rung 3: a molecule with two centers'
  q: In formic acid, HCOOH, carbon is bonded to H, to one O by a double bond, and to a second O that also holds an H. Each O has two lone pairs. Find the shape and the hybridization at carbon, find the shape at the O that holds the H, and count the sigma and pi bonds.
  steps:
  - do: 'Carbon: 3 bonded atoms and 0 lone pairs make 3 domains. Trigonal planar, about 120°, sp².'
    because: The double bond is one domain.
  - do: 'The O that holds the H: 2 bonded atoms and 2 lone pairs make 4 domains. Bent, under 109.5° by the model.'
    because: Its neighbors are C and H. The count is the same as for the oxygen in water, and the count is all this model uses. It does not show that one lone pair of this oxygen is partly shared with the C=O beside it.
  - do: 'Sigma: H–C, C=O, C–O and O–H give 1 each, 4 in all. Pi: 1, in C=O.'
    because: Each bond has one sigma, and the double bond adds one pi.
  a: |-
    Carbon: trigonal planar, sp²
    The O that holds the H: bent
    4 sigma bonds and 1 pi bond
  check: 'Carbon has H, O and O around it: 3 domains. The O that holds the H has C, H and two lone pairs: 4. Four pairs of atoms are joined, so 4 sigma, and the fifth shared pair is the pi bond. The electrons fit: 10 in bonds and 8 in lone pairs make 18, and 1 + 4 + 6 + 6 + 1 = 18.'
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/ladder/rung-3-a-molecule-with-two-centers
- title: 'Rung 4: five domains'
  q: Find the shape and the polarity of XeF₂, with 22 valence electrons, and of BrF₃, with 28.
  steps:
  - do: 'XeF₂: 2 bonds use 4 and the fluorines take 12, leaving 6, three lone pairs on Xe. BrF₃: 3 bonds use 6 and the fluorines take 18, leaving 4, two lone pairs on Br. Both central atoms have 5 domains.'
    because: "2 + 3 = 5 and 3 + 2 = 5. Xenon and bromine are in rows 5 and 4, so they can hold more than eight electrons."
  - do: 'Five domains have two kinds of place: three around the middle, 120° apart, and two at the poles, 90° from the middle. Lone pairs take the middle.'
    because: A domain in the middle has only two neighbors at 90°, and one at a pole has three. The lone pairs need the room most.
  - do: 'XeF₂: three lone pairs fill the middle, and the fluorines sit at the two poles. The shape is linear, and the two pulls cancel: nonpolar.'
    because: The poles are 180° apart.
  - do: 'BrF₃: two lone pairs and one F are in the middle, and two F are at the poles. The shape is a T, and the pulls do not cancel: polar.'
    because: The pull of the F in the middle has nothing opposite to balance it.
  a: |-
    XeF₂: linear, nonpolar
    BrF₃: T-shaped, polar
  check: 'Both match the rows with 5 domains in the table: 3 lone pairs give linear, and 2 give T-shaped.'
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/ladder/rung-4-five-domains
```

## Flash cards

```quarry-flash
- q: How many electron domains does the carbon in CO₂ have?
  a: Two. Each double bond is one domain, and carbon has no lone pair.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/flash/how-many-electron-domains-does-the
- q: Why is the angle in NH₃ smaller than the angle in CH₄?
  a: Nitrogen has a lone pair, which spreads wider than a bonding pair and pushes the bonds closer together.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/flash/why-is-the-angle-in-nh3
- q: An atom has three electron domains. What is its hybridization?
  a: sp². One s orbital and two p orbitals blend into three.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/flash/an-atom-has-three-electron-domains
- q: What are the bonds of a triple bond?
  a: One sigma bond and two pi bonds.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/flash/what-are-the-bonds-of-a
- q: What two things usually make a molecule polar?
  a: Its bonds are polar, and their pulls do not cancel.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/flash/what-two-things-make-a-molecule
- q: molecular shape
  a: The molecular shape is then named from the atoms alone.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-vsepr-and-hybridization/flash/molecular-shape
```
