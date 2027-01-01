---
id: fcfb6bb9-10cb-5836-b58d-56859e0e75c7
slug: lewis-structures-formal-charge-and-resonance
title: Lewis structures, formal charge, and resonance
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Lewis structures, formal charge, and resonance

## In plain words

You are seating guests at a dinner. You know how many have come, every one of them needs a seat, and most tables are full at eight. A **Lewis structure** is a drawing that seats the valence electrons of a molecule in this way. A line between two atoms is a shared pair, which is one bond. Two dots beside an atom are a **lone pair**, a pair that belongs to that atom alone. Most atoms are full at eight electrons, which is called an **octet**. Hydrogen is full at two. When there are too few electrons to give every atom its own eight, atoms share more: two shared pairs make a double bond, and three make a triple bond.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'CO₂: 4 + 6 + 6 = 16 electrons'
  - O–C–O uses 4, so 12 are left
  - "6 on each O, and none are left"
  - 'C has only 4: move in a pair from each O'
  - ':Ö=C=Ö:'
caption: Carbon dioxide, from the count to the drawing. In the last line each oxygen keeps two lone pairs, one drawn above it and one beside it, and shares two pairs with carbon. Every atom has eight electrons around it.
```

## Why it works

Eight is the number because a main-group atom bonds with the one s orbital and the three p orbitals of its valence shell, and four orbitals hold four pairs. Hydrogen's shell has only 1s, so it holds one pair. Formal charge is a bookkeeping test: split every shared pair evenly, and see whether each atom ends with as many electrons as it had alone. Atoms that end near zero have not had to give up or take on much, so a structure with small formal charges is usually the better picture. Where two drawings are equally good, neither is right alone: the electrons are spread over both places.

## The rule

Electrons to place = the sum of the valence electrons, plus one for each negative charge, minus one for each positive charge. **Formal charge** = valence electrons − nonbonding electrons − number of bonds. The nonbonding electrons are those in lone pairs and any single one, and a double bond counts as two bonds. The formal charges add up to the charge of the whole particle. Prefer the structure whose formal charges are closest to zero, with any negative one on the more electronegative atom. **Resonance**: when two or more good structures differ only in where the electrons are, the real particle is one structure, a blend of them, in which equally good drawings count equally.

## How to do it

1. Add up the valence electrons. Adjust for the charge of an ion.
2. If you are told which atoms are joined, use that. If not, a good first guess is to put the least electronegative atom in the center, but never hydrogen, and join the others to it. A longer molecule has several centers: work along it from one to the next. Draw single bonds, and subtract 2 electrons for each bond.
3. Give the outer atoms lone pairs until each has 8, or 2 for hydrogen. Put whatever is left on the central atom.
4. If the central atom has fewer than 8, turn a lone pair of an outer atom into a second or third bond. Leave boron and beryllium as they are: they often stay below 8.
5. Work out the formal charges and check that they add up to the charge of the particle.
6. If the double bond could stand equally well in another place, draw that structure too.

## Table

```quarry-table
head:
- Atom
- Bonds it usually makes
- Lone pairs it keeps
rows:
- - H
  - "1"
  - "0"
- - C
  - "4"
  - "0"
- - "N"
  - "3"
  - "1"
- - O
  - "2"
  - "2"
- - F, Cl, Br, I
  - "1"
  - "3"
```

## Worked example

```quarry-example
title: The formate ion, start to finish
q: Draw the Lewis structure of the formate ion, HCO₂⁻, in which H and both O atoms are joined to C. Give the formal charges, say how many resonance structures there are, and find how many bonds, on average, each oxygen has to carbon.
steps:
- do: 'Count: 1 + 4 + 2 × 6 + 1 = 18 electrons.'
  because: H brings 1, C brings 4 and each O brings 6. The charge of 1− is one more electron.
- do: 'Join H, O and O to C with single bonds: 3 × 2 = 6 electrons, leaving 12. Give each O three lone pairs: 12 electrons, leaving 0.'
  because: The outer atoms are filled first. Hydrogen is already full with its one bond.
- do: Carbon has three bonds, which is 6 electrons. Turn one lone pair of one O into a second bond, C=O.
  because: Carbon needs 8, and no electrons are left to add, so an outer atom has to share more.
- do: 'Formal charges: H is 1 − 0 − 1 = 0, C is 4 − 0 − 4 = 0, the O with two bonds is 6 − 4 − 2 = 0, and the O with one bond is 6 − 6 − 1 = −1.'
  because: Formal charge = valence electrons − electrons in lone pairs − number of bonds.
- do: The double bond could go to either O, so there are 2 resonance structures. On average each O has [[2 + 1|2]] = 1.5 bonds to carbon.
  because: The two drawings are equally good, and the ion is their average.
a: |-
  [H–C(=O)–O]⁻ and [H–C(–O)=O]⁻, with two lone pairs on the O of C=O and three on the other O
  C is in the center, with single bonds to H and to one O and a double bond to the other O.
  The O with the single bond has a formal charge of −1; every other atom has 0.
  2 resonance structures, with 1.5 bonds on average between C and each O
check: 'Electrons: 4 bonds hold 8, and the lone pairs hold 4 + 6 = 10, which makes 18. Charges: 0 + 0 + 0 − 1 = −1, the charge of the ion.'
id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/example
```

## The trap

Forgetting the charge of an ion in the count. A negative charge adds electrons and a positive charge removes them, which is the opposite of what the signs suggest. HCO₂⁻ has 17 + 1 = 18 electrons to place, not 17 − 1 = 16.

## Other ways to see it

```quarry-ways
- label: As a balance sheet
  text: 'Formal charge asks whether an atom has more or fewer electrons than it brought. Oxygen brings 6. With one bond and three lone pairs it holds 6 + 1 = 7, one more than it brought, so its formal charge is −1. With two bonds and two lone pairs it holds 4 + 2 = 6: zero. With three bonds and one lone pair it holds 2 + 3 = 5, one fewer: +1.'
  visual:
    kind: value_rows
    params:
      headings:
      - Bonds
      - Lone pairs
      - Charge
      rows:
      - - "1"
        - "3"
        - −1
      - - "2"
        - "2"
        - "0"
      - - "3"
        - "1"
        - "+1"
      focus:
      - 2
    caption: Oxygen with an octet, three ways. One bond gives a formal charge of −1, two bonds give 0, marked, and three bonds give +1.
- label: As a green wall
  text: Suppose you may describe a wall only with the words blue and yellow. For a green wall you would need both, and you would explain that the wall is one steady color between them. Lewis structures have the same trouble. They have only whole bonds to draw with, so a molecule whose bonds lie between single and double takes two drawings or more. Describing it that way is called resonance. The molecule itself never changes from one to the other.
```

## Common mistakes

```quarry-counter
- wrong: The formate ion flips back and forth between its two resonance structures.
  why: Then it would have one short and one long bond at every moment. The two bonds are found to be equal, between a single and a double bond in length. One set of electrons, spread over both places, explains that.
  right: There is one ion, and it looks the same all the time. The two drawings are two halves of one description.
- wrong: Every atom in a molecule must have exactly eight electrons around it.
  why: Hydrogen has 2, boron is often left with 6, and a central atom from row 3 or below can have 10 or 12.
  right: Carbon, nitrogen, oxygen and fluorine never have more than 8. Check the others by their formal charges.
```

## Tips

- If the total number of electrons is odd, as in NO with 5 + 6 = 11, one electron stays unpaired and no structure gives every atom an octet.
- A formal charge is not a real charge on the atom. It is a score for comparing drawings. The partial charges, δ+ and δ−, are a better guide to where the electrons are.
- Count the dots and lines of the finished drawing: 2 electrons for each line, 2 for each lone pair and 1 for any single electron. The total must be the number you started with.

## Reminders

```quarry-remind
- skill: Quantum orbitals and periodic trends
  text: 'For the main groups the last digit of the group number gives the valence electrons: C in Group 14 has 4, N in 15 has 5, O in 16 has 6 and F in 17 has 7. Helium, with 2, is the exception.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: single bonds only'
  q: Draw the Lewis structure of nitrogen trifluoride, NF₃. How many lone pairs does the nitrogen have?
  steps:
  - do: 'Count: 5 + 3 × 7 = 26 electrons. N goes in the center. Three N–F bonds use 6, leaving 20.'
    because: Nitrogen is less electronegative than fluorine, so it is the central atom.
  - do: Three lone pairs on each F use 18, leaving 2. These go on N as one lone pair.
    because: The outer atoms are filled first, and what is left goes to the center.
  a: N joined to three F atoms by single bonds, with 1 lone pair on N and 3 on each F
  check: Nitrogen has 3 bonds and 1 lone pair, 6 + 2 = 8 electrons. Its formal charge is 5 − 2 − 3 = 0.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/ladder/rung-1-single-bonds-only
- title: 'Rung 2: too few electrons'
  q: In diazene, N₂H₂, the atoms are joined in the order H, N, N, H. Draw its Lewis structure.
  steps:
  - do: 'Count: 2 × 1 + 2 × 5 = 12 electrons. Three single bonds, H–N–N–H, use 6, leaving 6.'
    because: Each H brings 1 and each N brings 5.
  - do: Each N has two bonds, 4 electrons, so it needs 4 more. Together they need 8, and only 6 are left.
    because: Being short by 2 electrons means one more pair has to be shared.
  - do: Make the N–N bond double. That uses 2 of the 6. The other 4 go on as one lone pair for each N.
    because: The added pair counts for both nitrogens, which saves the 2 electrons that were missing.
  a: H–N=N–H, with one lone pair on each N
  check: 'Bonds: 1 + 2 + 1 = 4, which is 8 electrons. Lone pairs: 2 × 2 = 4. The total is 12. Each N has the usual 3 bonds and 1 lone pair.'
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/ladder/rung-2-too-few-electrons
- title: 'Rung 3: choosing by formal charge'
  q: Nitrosyl fluoride, FNO, has N in the center and 18 valence electrons. Both F–N=O and F=N–O give every atom an octet. Which one is the better structure?
  steps:
  - do: 'F–N=O: F has 6 lone electrons and 1 bond, 7 − 6 − 1 = 0. N has 2 and 3, 5 − 2 − 3 = 0. O has 4 and 2, 6 − 4 − 2 = 0.'
    because: Formal charge = valence electrons − electrons in lone pairs − number of bonds.
  - do: 'F=N–O: F has 4 and 2, 7 − 4 − 2 = +1. N is 0 as before. O has 6 and 1, 6 − 6 − 1 = −1.'
    because: The same formula, with the double bond on the other side.
  - do: Choose F–N=O.
    because: Its formal charges are all zero. The other one puts +1 on fluorine, the most electronegative element.
  a: F–N=O
  check: 'The usual numbers of bonds say the same: F makes 1, N makes 3 and O makes 2.'
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/ladder/rung-3-choosing-by-formal-charge
- title: 'Rung 4: where eight does not hold'
  q: Draw the Lewis structures of BF₃ and PF₅. How many electrons surround the central atom in each?
  steps:
  - do: 'BF₃: 3 + 3 × 7 = 24 electrons. Three bonds use 6, and three lone pairs on each F use the other 18. Boron is left with 6.'
    because: Boron brings only 3 electrons, and all 3 are in bonds.
  - do: Leave it at 6. A double bond B=F would make fluorine 7 − 4 − 2 = +1 and boron 3 − 0 − 4 = −1.
    because: With three single bonds every formal charge is 0, which is better than a positive fluorine.
  - do: 'PF₅: 5 + 5 × 7 = 40 electrons. Five bonds use 10, and three lone pairs on each F use the other 30. Phosphorus has 10 around it.'
    because: From row 3 down, this way of counting may give a central atom more than four pairs. It is a way to draw the five bonds, not a claim that five separate pairs sit on phosphorus.
  a: |-
    BF₃: three single B–F bonds, three lone pairs on each F, none on B, so 6 electrons around B
    PF₅: five single P–F bonds, three lone pairs on each F, none on P, so 10 electrons around P
  check: 'The formal charges are 0 throughout: B is 3 − 0 − 3 and P is 5 − 0 − 5. BF₃ also readily takes a lone pair from ammonia, as an atom with only 6 would.'
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/ladder/rung-4-where-eight-does-not-hold
```

## Flash cards

```quarry-flash
- q: How do you work out the formal charge of an atom?
  a: Valence electrons − nonbonding electrons − number of bonds.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/flash/how-do-you-work-out-the
- q: How many valence electrons do you place in NH₄⁺?
  a: "8. Nitrogen brings 5 and the four hydrogens bring 4, and the charge of 1+ takes one away."
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/flash/how-many-valence-electrons-do-you
- q: What is a lone pair?
  a: A pair of valence electrons that belongs to one atom alone and is not shared.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/flash/what-is-a-lone-pair
- q: Two Lewis structures of a molecule differ only in where the electrons are, and both are equally good. What does the molecule look like?
  a: One structure, the average of the two. It does not switch between them.
  id: general-chemistry/electrons-bonding-and-imfs/lewis-structures-formal-charge-and-resonance/flash/two-lewis-structures-of-a-molecule
```
