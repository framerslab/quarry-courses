---
id: "09257bdf-2411-5eb2-8b10-c2ed93451654"
slug: curved-arrow-resonance
title: Draw resonance structures with curved arrows
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Draw resonance structures with curved arrows

## In plain words

Sometimes one drawing cannot describe a molecule, and two drawings together can. Think of a statue photographed from the front and from the side. Neither photograph is the statue, and the statue does not flip from one to the other. The acetate ion, CH₃CO₂⁻, is like that. One drawing gives the double bond to one oxygen and the negative charge to the other. A second drawing swaps them. In the real ion the two oxygens are alike, and they share the charge equally. The drawings are **resonance structures**, and the one real ion, a blend of them, is the **resonance hybrid**. A **curved arrow** shows which pair of electrons you moved to turn one drawing into the next.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: CC(=O)[O-].CC([O-])=O
  name: Acetate ion, drawn twice
caption: 'The two resonance structures of the acetate ion: the double bond and the negative charge trade places, and no atom moves.'
```

![Acetate ion, drawn twice](./assets/diagrams/curved-arrow-resonance-picture-1.svg)

## Why it works

A Lewis structure puts every electron pair on one atom or between two. Some pairs are spread over three atoms or more, and then no single Lewis structure is right. Measured lengths show it. Benzene, C₆H₆, is drawn with three single and three double bonds around a ring, yet all six are 1.397 Å long. That is between the C−C bond of ethane, 1.536 Å, and the C=C bond of ethene, 1.339 Å. Electrons with more room have lower energy, so a molecule whose electrons are spread out, or **delocalized**, is more stable than any one of its drawings suggests.

## The rule

The tail of a curved arrow starts at an electron pair, a lone pair or a bond. The head points to where the pair goes. In resonance that is onto an atom, where it becomes a lone pair, or between two atoms, where it becomes a bond. Every electron of the molecules in this unit is paired, and from one resonance structure to the next only lone pairs and π bonds move. No atom moves, no σ bond breaks, the total charge stays the same, and C, N, O and F never hold more than eight electrons. The sign ↔ joins the structures. The best one, or the best ones when several are alike, is what the hybrid resembles most. It has the most full octets, then the fewest charges, then its negative charge on the more electronegative atom.

## How to do it

1. Put in the lone pairs and the formal charges.
2. Look for one of the four patterns in the table.
3. Draw an arrow from the electron pair to its new place. If that gives an atom ten electrons, draw a second arrow that moves a π bond off that atom.
4. Draw the result and work out its formal charges.
5. Check it: the same atoms in the same places, the same total charge, and at most eight electrons on each C, N, O and F.
6. Rank the structures: full octets first, then fewest charges, then where the charges sit.

## Table

```quarry-table
head:
- Pattern
- Arrows
- Before and after
rows:
- - A lone pair next to a π bond
  - 'two: the lone pair becomes a π bond, and the old π bond becomes a lone pair at its far end'
  - ⁻O−C=O ↔ O=C−O⁻
- - A π bond next to a carbon with a + charge
  - 'one: the π bond moves over to the charged carbon'
  - CH₂=CH−CH₂⁺ ↔ ⁺CH₂−CH=CH₂
- - A lone pair next to a carbon with a + charge
  - 'one: the lone pair becomes a π bond'
  - CH₃−O−CH₂⁺ ↔ CH₃−O⁺=CH₂
- - A π bond between two different atoms
  - 'one: the π bond becomes a lone pair on the more electronegative atom'
  - CH₂=O ↔ ⁺CH₂−O⁻
```

## Worked example

```quarry-example
title: A lone pair next to a double bond
q: Methoxyethene is CH₂=CH−O−CH₃. Draw its second resonance structure, and say which of the two describes the molecule better.
visual:
  kind: smiles
  params:
    smiles: C=COC.[CH2-]C=[O+]C
    name: Methoxyethene, drawn twice
  caption: 'Left, the structure without charges. Right, the structure after the two arrows: − on the end carbon, + on the oxygen.'
  given: false
steps:
- do: 'The O has two lone pairs and stands next to the C=C: a lone pair next to a π bond.'
  because: That is the first pattern in the table, so expect two arrows.
- do: 'First arrow: from a lone pair on O to the space between the O and the CH next to it. That bond becomes O=C.'
  because: The CH carbon would now hold ten electrons, so a pair has to leave it.
- do: 'Second arrow: from the C=C bond to the end carbon. The result is ⁻CH₂−CH=O⁺−CH₃.'
  because: The π pair becomes a lone pair on the CH₂.
- do: 'Formal charges: O has 6 − 2 − 3 = +1, and the end carbon has 4 − 2 − 3 = −1.'
  because: Valence electrons − unshared electrons − bonds.
- do: Both drawings give every C and O eight electrons, and the first has no charges. The first is better.
  because: Octets are a tie, so the number of charges decides.
a: ⁻CH₂−CH=O⁺−CH₃. The uncharged structure is the better description. The second is a smaller part of the blend, and it puts a little negative charge on the end carbon.
check: 'Electrons: 3 · 4 + 6 · 1 + 6 = 24, which is 12 pairs. Each drawing has 10 bonds and 2 lone pairs, and both have a total charge of 0. The first drawing has 0 charged atoms and the second has 2, so the first is the better one.'
id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/example
```

## The trap

Starting an arrow at a + charge. A + marks missing electrons, so there is no pair there to move. Start at the pair next door and point the head toward the +.

## Other ways to see it

```quarry-ways
- label: As arithmetic
  text: 'Count the bonds from carbon to each oxygen of acetate. The upper oxygen has 2 in the first drawing and 1 in the second, and the other oxygen has 1 and then 2. The two drawings count equally, so take the average: 1.5 bonds from carbon to each oxygen, and −½ for a formal charge that is 0 in one drawing and −1 in the other. The count says what symmetry says: the two oxygens are alike.'
  visual:
    kind: value_rows
    params:
      headings:
      - Bonds to C
      - Upper O
      - Lower O
      rows:
      - - Drawing 1
        - "2"
        - "1"
      - - Drawing 2
        - "1"
        - "2"
      - - Real ion
        - "1.5"
        - "1.5"
      focus:
      - 3
    caption: 'The real ion is the average of its two equal drawings: 1.5 bonds to each oxygen.'
- label: As a sentence
  text: 'Read each arrow aloud: this pair of electrons goes there. The tail names the pair, and the head names the place. No arrow ever says that an atom moves.'
- label: As four patterns
  text: 'Nearly every case is one of the four in the table. Look for a lone pair next to a π bond, a π bond next to a C⁺, a lone pair next to a C⁺, or a π bond between two different atoms. Benzene adds one more: the three π bonds of its ring all move one place around. With no pattern of this kind, there is usually no second structure worth drawing.'
```

## Common mistakes

```quarry-counter
- wrong: The acetate ion switches back and forth between its two drawings.
  why: Then one C−O bond would be short and the other long at every moment, and the two would keep trading places.
  right: There is one ion, and its two C−O bonds are equal all the time. The drawings are two descriptions of it.
- wrong: In CH₃CH₂NH₂ the lone pair on N can move over to make C=N.
  why: The carbon next to the N already has four σ bonds. A fifth bond would give it ten electrons, and it has no π bond to move away.
  right: With no π bond and no + charge next to the lone pair, there is no second structure to draw.
```

## Tips

- ↔ joins two drawings of one molecule. ⇌ joins two different molecules that turn into each other.
- Add up the charges in each drawing. If the total changes, there is a mistake: electrons were lost or added on the way, or a formal charge is wrong.
- A rule of thumb for ions of the same kind: the more good structures a charge has, the farther it is spread and the more stable the ion is.

## Reminders

```quarry-remind
- skill: Formal charge
  text: 'Valence electrons − unshared electrons − bonds. An O with one bond and three lone pairs: 6 − 6 − 1 = −1.'
- skill: π bonds
  text: A double bond is one σ and one π bond. Only the π part moves in resonance.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one arrow'
  q: In the ion CH₂=CH−CH₂⁺, a π bond stands next to a carbon with a + charge. Draw the second structure, and say where the charge is in the real ion.
  steps:
  - do: Draw one arrow from the C=C bond to the space between the middle carbon and the CH₂⁺.
    because: The π pair moves to the carbon that lacks electrons.
  - do: 'The first carbon has lost its share of the pair, so it now has the + charge: ⁺CH₂−CH=CH₂.'
    because: 'It has three bonds and no lone pair: 4 − 0 − 3 = +1.'
  a: ⁺CH₂−CH=CH₂. In the real ion, the two end carbons share the + charge equally.
  check: The two drawings are mirror images, so neither end can hold more of the charge than the other.
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/ladder/rung-1-one-arrow
- title: 'Rung 2: octets come first'
  q: One ion has the structures CH₃−O−CH₂⁺ and CH₃−O⁺=CH₂. Which one is better?
  steps:
  - do: 'First structure: the carbon with the + charge has three bonds, so 6 electrons.'
    because: Each bond gives an atom two electrons toward its octet.
  - do: 'Second structure: that carbon has four bonds, 8 electrons. The O has three bonds and one lone pair, 8 electrons.'
    because: The lone pair of the O became a bond that both atoms count.
  - do: The second has more full octets, so it is better.
    because: Octets are compared before the place of the charge.
  a: CH₃−O⁺=CH₂
  check: The O has 6 − 2 − 3 = +1, so both drawings have a total charge of +1. A + charge on oxygen looks worse than one on carbon, and full octets outweigh it.
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/ladder/rung-2-octets-come-first
- title: 'Rung 3: the place of a negative charge'
  q: Ethanal, CH₃CHO, can lose a proton from its CH₃ and become an ion drawn as ⁻CH₂−CH=O. Draw the other resonance structure, and pick the better one.
  steps:
  - do: 'Two arrows: the lone pair on the CH₂ becomes C=C, and the C=O π pair moves onto the O. The result is CH₂=CH−O⁻.'
    because: It is a lone pair next to a π bond.
  - do: Both have full octets, and both have one charge.
    because: The first two tests are a tie.
  - do: The charge is on C in one and on O in the other, and O is the more electronegative.
    because: That is the third test.
  a: CH₂=CH−O⁻, with the negative charge on oxygen, is the better structure
  check: 'Formal charges in the new drawing: O has 6 − 6 − 1 = −1 and the CH₂ carbon has 4 − 0 − 4 = 0, a total of −1 as before.'
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/ladder/rung-3-the-place-of-a-negative-charge
- title: 'Rung 4: a charge that travels'
  q: How many resonance structures like the first one can you draw for CH₂=CH−CH=CH−CH₂⁺, and which carbons share the + charge? Number the carbons 1 to 5 from the left.
  steps:
  - do: 'The charge starts on carbon 5. Move the π bond of carbons 3 and 4 to between 4 and 5: the charge is now on carbon 3.'
    because: A π bond stands next to a carbon with a + charge.
  - do: 'Now the π bond of carbons 1 and 2 stands next to carbon 3. Move it to between 2 and 3: the charge is on carbon 1.'
    because: It is the same pattern again.
  a: Three structures; carbons 1, 3 and 5 share the + charge
  check: 'Each drawing has two π bonds and one charged carbon: 2 · 2 + 1 = 5 carbons, all used. With the charge on carbon 2, carbon 1 would have no partner for a π bond, so that drawing fails.'
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/ladder/rung-4-a-charge-that-travels
```

## Flash cards

```quarry-flash
- q: Which electrons move between resonance structures?
  a: Lone pairs and π bonds. The atoms and the σ bonds stay where they are.
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/flash/which-electrons-move-between-resonance-structures
- q: What does the tail of a curved arrow mark?
  a: 'The electron pair that moves: a lone pair or a bond.'
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/flash/what-does-the-tail-of-a
- q: What are the three tests for the best resonance structure, in order?
  a: The most full octets, then the fewest charges, then negative charge on the more electronegative atom.
  id: organic-chemistry/structure-bonding-and-acids/curved-arrow-resonance/flash/what-are-the-three-tests-for
```
