---
id: "7b1033b5-7c22-5ea3-ae1d-b86dec6b744b"
slug: dienes-diels-alder-and-aromaticity
title: 'Aromaticity: from an open diene to a closed ring'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Aromaticity: from an open diene to a closed ring

## In plain words

In a line of people holding hands, the two at the ends each have a hand free. Let the line close into a circle, and nobody is left at an end. A conjugated diene is such a line. Its p orbitals stand side by side, and the row stops at both ends. In benzene, C₆H₆, the row of p orbitals runs all the way around a flat ring, and six electrons are spread over it. An open row gains a little stability from sharing its electrons. This closed ring gains about ten times as much. A ring steadied in this way is **aromatic**. It takes the right number of electrons in the loop: 2, 6, 10, 14, and so on.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Heat given off with H₂
    data:
      values:
      - ring: "1 C=C"
        kJ: 119
      - ring: diene
        kJ: 228
      - ring: "3 × 119"
        kJ: 357
      - ring: benzene
        kJ: 206
    mark: bar
    encoding:
      x:
        field: ring
        type: nominal
        sort: null
        title: Ring of six carbons
      "y":
        field: kJ
        type: quantitative
        title: kJ/mol
caption: 'Rings of six carbons, in kJ/mol: cyclohexene 119, its 1,3-diene 228 and benzene 206 were measured. The bar 3 × 119 = 357 is worked out, for three C=C that do not share electrons. Benzene lies about 150 below it.'
```

![Heat given off with H₂. kJ/mol by Ring of six carbons. 119 at 1 C=C, 228 at diene, 357 at 3 × 119 and 206 at benzene.](./assets/diagrams/dienes-diels-alder-and-aromaticity-picture-1.svg)

## Why it works

Take a flat ring of equal atoms with equal bonds. Its p orbitals mix into energy levels: one at the bottom, then levels that come in equal pairs, and in an even ring a single one at the top. Two electrons fill the bottom one, and each pair takes four more, so a filled set holds 4n + 2 electrons, with n = 0, 1, 2 or more. With 4n electrons, the last pair of levels is only half full. A flat ring like that is less stable than the open row, and molecules avoid it when they can. Cyclooctatetraene, C₈H₈, bends into the shape of a tub, so its p orbitals do not line up all the way around.

## The rule

**Hückel's rule**: a molecule is aromatic when it passes four tests.
1. It has a ring.
2. Every atom of that ring offers a p orbital.
3. The ring is flat.
4. The p orbitals of the ring hold 4n + 2 electrons: 2, 6, 10, 14.
A ring that passes tests 1 to 3 and holds 4n electrons (4, 8, 12) is **antiaromatic**. A molecule that fails test 1, 2 or 3 is **nonaromatic**: it has no closed, flat loop of p orbitals.

## How to do it

1. Find the ring and go around it atom by atom. An sp³ atom, such as a CH₂, ends the test: nonaromatic.
2. Count the electrons in the p orbitals. Each double bond in the ring brings 2.
3. A carbon with a + charge, three neighbors and no double bond in the ring brings 0. An atom with a lone pair and no double bond in the ring brings 2, one pair and never two.
4. Leave out the lone pair of an atom that has a double bond in the ring. It lies in the plane of the ring.
5. Compare the total with 4n + 2, and ask whether the ring can lie flat. A ring of eight atoms or more may bend out of flat.

## Table

```quarry-table
head:
- Ring
- Every atom has a p orbital?
- Electrons
- Result
rows:
- - benzene, C₆H₆
  - "yes"
  - "3 · 2 = 6"
  - aromatic
- - cyclobutadiene, C₄H₄
  - "yes"
  - "2 · 2 = 4"
  - antiaromatic
- - cyclopenta-1,3-diene, C₅H₆
  - 'no: one CH₂'
  - not counted
  - nonaromatic
- - the ion C₅H₅⁻
  - "yes"
  - "2 · 2 + 2 = 6"
  - aromatic
- - cyclooctatetraene, C₈H₈
  - yes, and the ring is a tub
  - "8"
  - nonaromatic
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/example
title: A hydrocarbon that gives up H⁺
q: The CH₂ group of cyclopenta-1,3-diene has pKa 16. For an ordinary alkane the value is about 50. Explain the gap by counting electrons before and after H⁺ leaves.
steps:
- do: 'Before: the ring has two C=C bonds and one CH₂. The CH₂ carbon is sp³.'
  because: It has four σ bonds and no p orbital to offer, so the loop is broken and the molecule is nonaromatic.
- do: 'After: H⁺ has left and the pair of electrons stays. That carbon now has a lone pair next to a C=C, so it is sp² and the pair is in a p orbital.'
  because: A lone pair next to a π bond joins the row.
- do: 'Count: 2 · 2 from the double bonds and 2 from the pair make 6.'
  because: "6 is 4n + 2 with n = 1, and all five atoms offer a p orbital in a flat ring."
a: Before, the CH₂ breaks the loop, so the 4 π electrons do not run around the ring, and the molecule is nonaromatic. After, 6 electrons fill a closed loop, and the ion C₅H₅⁻ is aromatic. Giving up H⁺ earns the ion that stability, so this H⁺ leaves far more readily than one from an alkane.
check: 'The pKa values differ by 50 − 16 = 34, a factor of 10³⁴ in the acid constant. Ethanol, with pKa 16, is about as strong an acid as this hydrocarbon. Count the ion the other way too: five atoms with one electron each, and one more for the charge, make 6.'
visual:
  kind: smiles
  params:
    smiles: C1=CCC=C1.C1=C[CH-]C=C1
    name: C₅H₆ and its ion
  caption: Left, the CH₂ breaks the loop. Right, the carbon that lost H⁺ has a lone pair and closes it.
```

## The trap

Counting electrons before looking for gaps. One sp³ atom in the ring ends the matter, however good the number looks. Walk around the ring first, and count second.

## Other ways to see it

```quarry-ways
- label: With measured heats
  text: Hydrogen turns each of these molecules into a ring or chain without double bonds, and the heat given off shows how high in energy it was. Buta-1,3-diene gives off about 15 kJ/mol less than two separate double bonds would. Benzene gives off about 150 kJ/mol less than three would. That gap is what the closed loop is worth.
- label: As shelves filled from the bottom
  text: 'Picture shelves for electrons. The lowest is a single shelf with room for two. Above it the shelves come in pairs, with room for two on each. A ring is calm when every shelf in use is full: 2 electrons, then 2 + 4 = 6, then 6 + 4 = 10. With 4 electrons, the last two sit alone on two equal shelves. A ring with an even number of atoms has one more single shelf at the very top, and it stays empty here.'
  visual:
    kind: value_rows
    params:
      headings:
      - Shelves in use
      - Room
      - Total
      rows:
      - - lowest one
        - "2"
        - "2"
      - - first pair
        - "4"
        - "6"
      - - second pair
        - "4"
        - "10"
      - - third pair
        - "4"
        - "14"
      focus:
      - 2
    caption: Benzene's six electrons fill the lowest shelf and the first pair.
- label: Through the Diels-Alder reaction
  text: While a diene and a dienophile close, six electrons move around a loop of six atoms, four from one partner and two from the other. For that moment the loop has benzene's count. This is one way to see why 4 + 2 closes in one step with warmth alone, and why two C=C, face to face, do not.
```

## Common mistakes

```quarry-counter
- wrong: Any ring with alternating single and double bonds is aromatic.
  why: Cyclobutadiene, C₄H₄, alternates too. It has 4 electrons in its loop, and it is so reactive that it joins with itself unless it is kept very cold.
  right: The number has to be 4n + 2, and the ring has to be flat.
- wrong: Cyclopenta-1,3-diene is antiaromatic, because its double bonds hold 4 electrons.
  why: Its CH₂ carbon has no p orbital, so there is no closed loop to count around.
  right: It is nonaromatic. It behaves as an ordinary diene, and a very good one for the Diels-Alder reaction.
```

## Tips

- Say the tests in order: ring, row, flat, count. Stop at the first one that fails.
- The rule was worked out for a single ring. In naphthalene, C₁₀H₈, two rings share a side, and the count around the outer edge gives 10. It is aromatic. Larger sets of rings need more care than this one count.

## Reminders

```quarry-remind
- skill: Hybridization and resonance
  text: An atom offers a p orbital if it has a π bond, if it is a C⁺ with three neighbors, or if it has a lone pair next to such an atom. A ring can be aromatic only if this conjugated row of p orbitals runs all the way around it.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/ladder/rung-1-three-double-bonds-and-a
  title: 'Rung 1: three double bonds and a CH₂'
  q: Cyclohepta-1,3,5-triene, C₇H₈, has a ring of seven carbons with three C=C bonds and one CH₂. Is it aromatic? Is the ion C₇H₇⁺, made by taking H⁻ from the CH₂?
  steps:
  - do: 'The molecule: the CH₂ is sp³, so test 2 fails.'
    because: Six electrons do not help when the loop is broken.
  - do: 'The ion: H⁻ takes both electrons of its bond along, and the carbon is left with an empty p orbital. All seven atoms offer one.'
    because: A carbon with a + charge is sp².
  - do: 'Count for the ion: 3 · 2 + 0 = 6, in a flat ring.'
    because: An empty p orbital closes the loop and brings no electrons.
  a: The molecule is nonaromatic. The ion C₇H₇⁺ is aromatic.
  check: Seven atoms share six electrons, which is one electron short of one each. That matches the charge of +1.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/ladder/rung-2-a-ring-with-sulfur
  title: 'Rung 2: a ring with sulfur'
  q: Thiophene, C₄H₄S, is a flat ring of four carbons and one sulfur, with two C=C bonds. Sulfur has two lone pairs. Is thiophene aromatic?
  visual:
    kind: smiles
    params:
      smiles: C1=CSC=C1
      formula: C4H4S
      name: Thiophene
    caption: Two C=C bonds and one sulfur in a ring of five.
    given: true
  steps:
  - do: The four carbons each offer a p orbital. Sulfur has no double bond and stands next to two, so it offers one too, with a lone pair in it.
    because: A lone pair next to a π bond joins the row.
  - do: 'Count one pair of the sulfur: 2 · 2 + 2 = 6.'
    because: An atom joins the loop with one p orbital. Its second pair lies in the plane of the ring.
  a: Yes, with 6 electrons
  check: Count both pairs of the sulfur, and the total is 8, with 4 of them from one atom. That atom has one p orbital in the loop, and it holds two at most. So 6 stands.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/ladder/rung-3-the-smallest-ring
  title: 'Rung 3: the smallest ring'
  q: A ring of three carbons has one C=C, and its third carbon is either positive, C₃H₃⁺, or negative, C₃H₃⁻. Classify both ions, taken as flat and with a p orbital on every carbon.
  steps:
  - do: 'C₃H₃⁺: every atom offers a p orbital, one of them empty. Count: 2 + 0 = 2.'
    because: "4n + 2 with n = 0 is 2."
  - do: 'C₃H₃⁻: 2 from the C=C and 2 from the lone pair make 4.'
    because: "4 is 4n with n = 1."
  - do: Three points always lie in one plane, so this ring of carbons cannot bend into a tub.
    because: The way out that cyclooctatetraene takes is closed to it. The real ion can change its bond lengths or bend an H out of the plane, and so it does.
  a: C₃H₃⁺ is aromatic. A flat C₃H₃⁻ is antiaromatic.
  check: This predicts that the positive ion can be made and kept as a salt while the negative one is very hard to make, and that is what chemists find.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/ladder/rung-4-two-more-electrons
  title: 'Rung 4: two more electrons'
  q: Cyclooctatetraene, C₈H₈, takes two electrons from potassium, a metal that catches fire on water, and becomes C₈H₈²⁻. Its bent ring turns flat. Why?
  steps:
  - do: 'Before: 4 · 2 = 8 electrons. Flat, the ring would be antiaromatic, so it is a tub.'
    because: "8 is 4n with n = 2, and a bent ring avoids that."
  - do: 'After: 8 + 2 = 10 electrons.'
    because: Each potassium atom gives one electron.
  - do: "10 is 4n + 2 with n = 2."
    because: Flat now means aromatic, so the ring gains by lying flat.
  a: With 10 electrons the flat ring is aromatic, and that stability is worth more than the strain of flattening it
  check: 'On the shelves: 2 + 4 + 4 = 10 fills the lowest shelf and two pairs, with none left alone.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/flash/what-are-the-four-tests-for
  q: What are the four tests for an aromatic molecule?
  a: A ring, a p orbital on every atom of it, a flat shape, and 4n + 2 electrons in those p orbitals.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/flash/how-many-electrons-does-an-atom
  q: How many electrons does an atom with two lone pairs and no double bond bring to a ring's loop?
  a: Two. It joins the loop with one p orbital, and the second pair stays in the plane of the ring.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/flash/about-how-much-is-the-closed
  q: About how much is the closed loop of benzene worth?
  a: 'About 150 kJ/mol: benzene gives off that much less heat with H₂ than three separate C=C bonds would.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/dienes-diels-alder-and-aromaticity/flash/what-is-an-antiaromatic-ring
  q: What is an antiaromatic ring?
  a: A flat ring with a p orbital on every atom and 4n electrons in them, such as cyclobutadiene.
```
