---
id: "83ce30f1-2070-59e8-87ea-ef5113ca47a8"
slug: practice
title: 'Structure, bonding, and acids: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Structure, bonding, and acids: practice

## Worked examples

```quarry-examples
- id: organic-chemistry/structure-bonding-and-acids/example/read-raspberry-ketone
  title: Reading one molecule from end to end
  q: Raspberry ketone, which occurs in raspberries, is drawn here. Give its formula and its functional groups. Count the carbons that are bonded to three atoms, and name their hybridization. Which group holds the most acidic hydrogen?
  visual:
    kind: smiles
    params:
      smiles: CC(=O)CCc1ccc(O)cc1
      name: Raspberry ketone
    caption: A C=O near the left end, two plain corners, and an aromatic ring with an OH.
    given: true
  steps:
  - do: 'Carbons: 4 in the chain and 6 in the ring make 10. Hydrogens: CH₃ 3, two CH₂ 4, the ring 4 and the OH 1 make 12. Oxygens: 2.'
    because: The C=O carbon and the two ring carbons with a side group already have four bonds.
  - do: 'The C=O stands between two carbons: a ketone. The OH is on the ring: a phenol. The ring is aromatic.'
    because: Neighbors decide the name of a group.
  - do: 'sp² carbons: the 6 of the ring and the C=O carbon, 7 in all.'
    because: Each has three neighbors and no lone pair.
  - do: The most acidic hydrogen is on the phenol OH, pKa about 10. The hydrogens next to the C=O have a pKa of about 19.
    because: The lower pKa is the looser grip.
  a: |-
    C₁₀H₁₂O₂
    A ketone, a phenol and an aromatic ring
    7 sp² carbons
    The OH of the phenol
  check: 'A chain of 10 carbons with only single bonds holds 22 hydrogens. Closing one ring costs 2, the three double bonds of the ring cost 6, and the C=O costs 2: 22 − 10 = 12. Each O is used once, in the ketone and in the phenol. The other three carbons are CH₃ and two CH₂, with four neighbors each, so 10 − 3 = 7 are sp². And pKa 10 is lower than 19.'
- id: organic-chemistry/structure-bonding-and-acids/example/a-carbon-acid-that-beats-an-alcohol
  title: A carbon that beats an oxygen
  q: The middle CH₂ of pentane-2,4-dione, CH₃COCH₂COCH₃, has pKa about 9, and ethanol has 16. Explain with ARIO how a hydrogen on carbon can be the more acidic one, and find K for the reaction of pentane-2,4-dione with CH₃CH₂O⁻.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)CC(=O)C
      formula: C5H8O2
      name: Pentane-2,4-dione
    caption: The middle corner is a CH₂ with a C=O on each side.
    given: true
  steps:
  - do: 'Conjugate bases: the diketone keeps its pair on the middle carbon, and ethanol keeps its pair on O.'
    because: Taken alone, the Atom question favors ethanol.
  - do: 'The pair on the middle carbon stands next to two C=O bonds. It can move toward either one, which puts the charge on either O: three resonance structures, with the charge on C, on one O and on the other O.'
    because: A lone pair next to a π bond gives a second structure, and here there are two such π bonds.
  - do: In CH₃CH₂O⁻ the charge stays on one O.
    because: Its neighbor is an sp³ CH₂. So Resonance favors the diketone, and here it outweighs the atom.
  - do: K = 10^{16 − 9} = 10^{7}.
    because: Ethanol is the acid formed, and the diketone is the acid used up.
  a: |-
    Its conjugate base shares the charge among one C and two O atoms, and ethoxide keeps it on one O
    K is about 10^{7}, so with one ethoxide ion for each molecule the diketone loses its proton almost completely
  check: With one C=O beside the carbon, as in propanone, the pKa is about 19. The second C=O lowers it by about 10 more, which fits a charge that is spread farther. K run backward is 10^{9 − 16} = 10^{−7}, and 10^{7} · 10^{−7} = 1.
- id: organic-chemistry/structure-bonding-and-acids/example/two-steps-three-moves
  title: Two steps, three moves
  q: On paper, dimethylamine, (CH₃)₂NH, reacts with iodomethane, CH₃−I, a poisonous liquid. Then a second (CH₃)₂NH takes a proton from the product. Write both steps, name the moves, and say where each arrow starts.
  steps:
  - do: 'Step 1: (CH₃)₂NH + CH₃−I → (CH₃)₃NH⁺ + I⁻. One arrow starts at the lone pair on N and points to the carbon of CH₃−I. The other starts at the C−I bond and points to I.'
    because: That carbon already has eight electrons, so the I leaves with its pair as the N arrives.
  - do: 'Step 1 joins two moves: nucleophilic attack and loss of a leaving group.'
    because: They happen together, in one step.
  - do: 'Step 2: (CH₃)₂NH + (CH₃)₃NH⁺ ⇌ (CH₃)₂NH₂⁺ + (CH₃)₃N. One arrow starts at the lone pair on the N of dimethylamine and points to the H. The other starts at the N−H bond and points to its N.'
    because: An H has room for one pair only, so its old bond has to go.
  - do: Step 2 is a proton transfer.
    because: An H⁺ moves from an acid to a base.
  a: |-
    Step 1: nucleophilic attack with loss of a leaving group, arrows from the lone pair on N and from the C−I bond
    Step 2: proton transfer, arrows from the lone pair on N and from the N−H bond
  check: The total charge is 0 on both sides of step 1 and +1 on both sides of step 2. For step 2 the pKa values are 9.8 for (CH₃)₃NH⁺ and 10.7 for (CH₃)₂NH₂⁺, so the right side is somewhat favored.
```

## Traps

```quarry-traps
- Missing the carbon at the end of a line, or counting the end that carries a letter as a carbon.
- Naming a C=O without its neighbors, so that one amide or acid becomes two groups.
- Counting bonds instead of bonded atoms when you find a hybridization.
- Moving an atom, or breaking a σ bond, between two resonance structures.
- Using 38, the pKa of NH₃ as an acid, when NH₃ is the base. The number for that is 9.2, the pKa of NH₄⁺.
- Comparing electronegativity down a column, where the size of the atom counts for more.
- Starting a curved arrow at a + charge or at an H instead of at an electron pair.
```

## Quick checks

```quarry-quick
- id: organic-chemistry/structure-bonding-and-acids/quick/hydrogens-at-the-end-of-a-triple-bond
  q: A line end is joined to the chain by a triple bond. How many hydrogens does that carbon hold?
  a: "1, because 4 − 3 = 1."
- id: organic-chemistry/structure-bonding-and-acids/quick/which-group-is-ch3ch2co2ch3
  q: Which functional group is in CH₃CH₂CO₂CH₃?
  a: 'An ester: the O beside the C=O carbon leads on to a CH₃.'
- id: organic-chemistry/structure-bonding-and-acids/quick/hybridization-of-carbon-in-co2
  q: What is the hybridization of the carbon in O=C=O?
  a: sp, because it is bonded to two atoms and has no lone pair.
- id: organic-chemistry/structure-bonding-and-acids/quick/are-these-resonance-structures
  q: Are CH₃−CH=O and CH₂=CH−OH resonance structures of one molecule?
  a: No. A hydrogen has moved from C to O, so they are two different molecules.
- id: organic-chemistry/structure-bonding-and-acids/quick/how-long-is-the-row
  q: How many atoms are in the conjugated row of CH₂=CH−CH=O?
  a: 'Four: three carbons and the O, each with a p orbital in a π bond.'
- id: organic-chemistry/structure-bonding-and-acids/quick/does-ethoxide-take-a-proton-from-phenol
  q: Does CH₃CH₂O⁻ take the proton of phenol?
  a: Yes. Ethanol, pKa 16, is formed from phenol, pKa 10, so K is about 10^{6}.
- id: organic-chemistry/structure-bonding-and-acids/quick/methanol-or-methylamine
  q: Which is the stronger acid, CH₃OH or CH₃NH₂, and which question of ARIO decides?
  a: 'CH₃OH. Atom decides: O and N are in one row, and O is the more electronegative.'
- id: organic-chemistry/structure-bonding-and-acids/quick/where-does-the-arrow-start
  q: Water adds to the ion (CH₃)₃C⁺. Where does the arrow start, and where does it point?
  a: It starts at a lone pair on the O of water and points to the carbon with the + charge.
```
