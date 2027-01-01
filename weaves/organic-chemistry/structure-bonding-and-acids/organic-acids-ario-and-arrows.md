---
id: "0f754876-ff97-5c56-be12-21f9fd8be75c"
slug: organic-acids-ario-and-arrows
title: Rank organic acids with ARIO
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Rank organic acids with ARIO

## In plain words

An acid gives up its proton readily when what is left behind can bear the load. What is left is the conjugate base. It keeps the pair of electrons that held the proton, usually with a negative charge. Think of that charge as a heavy bag. A strong person carries it better, two people can share it, a friend can take some of the weight, and a bag held close to the body is lighter to carry. Those are the four questions to ask about a conjugate base, and their first letters spell **ARIO**. Which Atom holds the charge? Does Resonance spread it? Do nearby atoms draw it away, which is called Induction? Which Orbital holds it?

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - A · Atom
    - which one?
  - - R · Resonance
    - spread out?
  - - I · Induction
    - drawn away?
  - - O · Orbital
    - how much s?
caption: The four questions of ARIO, in order. Each one is asked about the conjugate base, after the proton has gone.
```

![A calculation drawn in stages](./assets/diagrams/organic-acids-ario-and-arrows-picture-1.svg)

## Why it works

Two acids lose the same thing, H⁺, so whatever lowers the energy of A⁻ more than it lowers the energy of HA makes the loss cost less and the pKa lower. A nucleus with a stronger pull does that. So does a larger atom, or several atoms that share the charge, or electronegative atoms nearby that draw electrons toward themselves, or an orbital with a larger share of s, which holds the pair more tightly. Down a column of the periodic table the acid itself matters too: the bond from H to a larger atom is longer and weaker, so it takes less energy to break.

## The rule

Take H⁺ off each acid and compare the conjugate bases. Atom: across a row, the more electronegative atom holds the charge better (C < N < O < F); down a column, the larger atom does (F < Cl < Br < I). Resonance: a charge shared by more atoms, above all by more O or N atoms, is more stable. **Induction**: electronegative atoms nearby draw electrons away through the σ bonds, more so when there are more of them and less so with distance. Orbital: more s holds the pair more tightly, so sp beats sp², and sp² beats sp³. The more stable base belongs to the stronger acid. The first clear difference usually decides, and a measured pKa overrules the guide.

## How to do it

1. Find the proton that each acid would lose, the one with the lowest pKa.
2. Draw each conjugate base with its lone pairs and its charge.
3. Atom: is the charge on different atoms? In one row compare electronegativity, and in one column compare size.
4. Resonance: can the pair move into a π bond next door? Draw the structures and see which atoms share the charge.
5. Induction: count the electronegative atoms nearby, and how many bonds away they are.
6. Orbital: compare the hybridization of the atoms that hold the pair.
7. Match the more stable base with the stronger acid, and compare with the pKa values you know.

## Table

```quarry-table
head:
- Question
- Acids, weakest first
- pKa
rows:
- - Atom, across a row
  - CH₄, NH₃, H₂O, HF
  - about 50, 38, 14, 3.2
- - Atom, down a column
  - HF, HCl, HBr
  - "3.2, about −8, about −9"
- - Resonance
  - CH₃CH₂OH, CH₃CO₂H
  - "16, 4.8"
- - Induction
  - CH₃CO₂H, ClCH₂CO₂H, Cl₂CHCO₂H, Cl₃CCO₂H
  - "4.8, 2.9, 1.3, 0.7"
- - Orbital
  - CH₃CH₃ (sp³), HC≡CH (sp)
  - about 50, about 25
```

## Worked example

```quarry-example
title: Four acids in order
q: 'Rank these from the strongest acid to the weakest: ethanol, CH₃CH₂OH; trifluoroethanol, CF₃CH₂OH; acetic acid, CH₃CO₂H; and fluoroacetic acid, FCH₂CO₂H.'
steps:
- do: Take H⁺ from each OH. All four conjugate bases hold the charge on O.
  because: The atom is a tie, so go on to resonance.
- do: CH₃CO₂⁻ and FCH₂CO₂⁻ share the charge between two O atoms. CH₃CH₂O⁻ and CF₃CH₂O⁻ keep it on one. So the two carboxylic acids are stronger than the two alcohols.
  because: In the first pair the O⁻ is next to a C=O. In the second pair it is next to an sp³ CH₂.
- do: Within each pair, look at the fluorines. FCH₂CO₂⁻ is more stable than CH₃CO₂⁻, and CF₃CH₂O⁻ is more stable than CH₃CH₂O⁻.
  because: 'F is very electronegative and draws electrons away through the σ bonds: induction.'
a: FCH₂CO₂H, then CH₃CO₂H, then CF₃CH₂OH, then CH₃CH₂OH
check: The measured pKa values, in that order, are 2.6, 4.8, 12.5 and 15.9.
id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/example
```

## The trap

Using electronegativity down a column. Fluorine is more electronegative than bromine, yet HBr, pKa about −9, is a far stronger acid than HF, pKa 3.2. Within a column, compare size.

## Other ways to see it

```quarry-ways
- label: One question at a time, with numbers
  text: Trade one H of acetic acid's CH₃ for Cl and the pKa falls from 4.8 to 2.9. Trade two and it is 1.3. Trade all three and it is 0.7. The charge sits on the same CO₂⁻ group in all four conjugate bases, so the atom and the resonance are the same, and induction makes most of the difference.
- label: As the pair that is left behind
  text: 'A proton transfer has two curved arrows. One runs from an electron pair of the base, most often a lone pair, to the H. The other runs from the H−A bond to A. ARIO is about the pair that the second arrow puts on A: which atom gets it, how far it can spread, what pulls on it, and which orbital it lands in.'
- label: As a tie-breaker
  text: Take the questions in order, and let the first that separates the two bases make your first guess. If both hold the charge on O, the atom is a tie, so go on to resonance. If both share it over the same CO₂⁻ group, that is a tie too, so go on to induction.
```

## Common mistakes

```quarry-counter
- wrong: NH₃ must be a stronger acid than ethyne, HC≡CH, because N is more electronegative than C and Atom comes first.
  why: 'ARIO is a guide, and here a later question outweighs an earlier one: the sp orbital of ethyne holds the pair very tightly.'
  right: Ethyne, pKa about 25, is the stronger acid. NH₃ has pKa 38.
- wrong: C₆H₅CH₂OH holds a benzene ring, so its pKa is close to that of phenol, 10.
  why: The CH₂ between the O and the ring is sp³ and breaks the row, so the ring cannot share the charge.
  right: It is an ordinary alcohol, with a pKa of about 15.
```

## Tips

- Change your question from which acid is stronger to which base is more stable.
- The stronger the acid, the weaker its conjugate base. H₂N⁻ is a very strong base because NH₃ is a very weak acid.
- Resonance helps only if the charge itself is in the row. A π bond somewhere else in the molecule does not spread it.

## Reminders

```quarry-remind
- skill: Ka and pKa of a weak acid
  text: Ka measures how far a weak acid HA gives up its proton in water, and pKa = −log₁₀ Ka, so the stronger acid has the lower pKa.
- skill: Resonance and the share of s
  text: 'Resonance spreads a charge over several atoms, and a larger share of s holds a pair more tightly: these are the R and the O of ARIO.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one column'
  q: Which is the stronger acid, H₂O or H₂S?
  steps:
  - do: The conjugate bases are HO⁻ and HS⁻, with the charge on O and on S.
    because: Take H⁺ off each.
  - do: O and S are in one column, so compare size. S is larger, and its bond to H is longer and weaker.
    because: Down a column, size counts for more than electronegativity.
  a: H₂S
  check: The measured pKa values are 7.0 for H₂S and 14.0 for H₂O.
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/ladder/rung-1-one-column
- title: 'Rung 2: near and far'
  q: Propanoic acid, CH₃CH₂CO₂H, has pKa 4.9. Trading one H for Cl gives CH₃CHClCO₂H or ClCH₂CH₂CO₂H. Put the three acids in order, strongest first.
  steps:
  - do: All three conjugate bases hold the charge on the same CO₂⁻ group.
    because: The atom and the resonance are ties.
  - do: The Cl draws electrons away in both chlorinated acids, so both are stronger than propanoic acid.
    because: 'Cl is electronegative: induction.'
  - do: In CH₃CHClCO₂H the Cl is on the carbon next to the CO₂⁻. In the other it is one carbon farther away.
    because: Induction fades with each bond.
  a: CH₃CHClCO₂H, then ClCH₂CH₂CO₂H, then CH₃CH₂CO₂H
  check: The measured pKa values are 2.8, 4.0 and 4.9.
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/ladder/rung-2-near-and-far
- title: 'Rung 3: one oxygen too far'
  q: Peracetic acid, which burns skin and eyes, is acetic acid with one more O before the H. Its pKa is 8.2, against 4.8 for acetic acid. Why is it the weaker acid?
  visual:
    kind: smiles
    params:
      smiles: CC(=O)OO
      name: Peracetic acid
    caption: A C=O, then an O, then an OH.
    given: true
  steps:
  - do: Both conjugate bases hold the charge on O.
    because: The atom is a tie.
  - do: In acetate the O⁻ is next to the C=O carbon, so two O atoms share the charge.
    because: A lone pair next to a π bond can move.
  - do: In the other base the O⁻ is next to an O that has no π bond, so its charge stays where it is.
    because: Pushing the pair toward the middle O would give that O ten electrons.
  a: Its conjugate base has no resonance to spread the charge
  check: With the charge on one O, it should look more like an alcohol, pKa 16. It lies between, at 8.2, because the O and the C=O nearby draw electrons away by induction.
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/ladder/rung-3-one-oxygen-too-far
- title: 'Rung 4: when the base has no charge'
  q: Two ions lose H⁺ from N. Pyridine with an H⁺ on its N has pKa 5.2. Triethylamine with an H⁺ on its N, (CH₃CH₂)₃NH⁺, has pKa 10.8. Which question of ARIO explains the gap? In pyridine, the N takes the place of one CH of a benzene ring.
  steps:
  - do: The conjugate bases are pyridine and (CH₃CH₂)₃N, both neutral, each with a lone pair on N.
    because: Taking H⁺ from an ion with one + charge leaves a neutral molecule. The atom is a tie.
  - do: Neither lone pair is shared by resonance. Pyridine's lies in the plane of the ring, and the other is on an N between sp³ carbons.
    because: The N of pyridine already uses its p orbital for a π bond of the ring.
  - do: Pyridine's N counts 2 + 1 = 3 and is sp². The other counts 3 + 1 = 4 and is sp³.
    because: One third s holds the pair more tightly than one quarter s does.
  a: 'The orbital: the pair in the sp² orbital is held more tightly, so pyridine is the weaker base and its ion the stronger acid. The groups on the two N atoms and the water around the ions differ as well, so the orbital is the main reason and not the only one.'
  check: 'The numbers give the direction: for pyridine taking H⁺ from (CH₃CH₂)₃NH⁺, K = 10^{5.2 − 10.8} = 10^{−5.6}, so the proton stays on triethylamine, the stronger base. The same order of orbitals shows when H⁺ is pulled off carbon in the gas phase. It costs 1,758 kJ/mol for ethane (sp³), 1,704 for ethene (sp²) and 1,580 for ethyne (sp).'
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/ladder/rung-4-when-the-base-has-no-charge
```

## Flash cards

```quarry-flash
- q: What do the letters of ARIO stand for?
  a: 'Atom, Resonance, Induction, Orbital: four questions about the conjugate base.'
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/flash/what-do-the-letters-of-ario
- q: 'HF, HCl or HBr: which is the strongest acid, and why?'
  a: HBr. Down a column, the larger atom holds the charge better and has the weaker bond to H.
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/flash/hf-hcl-or-hbr-which-is
- q: What is induction?
  a: Electronegative atoms nearby draw electrons away through the σ bonds.
  id: organic-chemistry/structure-bonding-and-acids/organic-acids-ario-and-arrows/flash/what-is-induction
```
