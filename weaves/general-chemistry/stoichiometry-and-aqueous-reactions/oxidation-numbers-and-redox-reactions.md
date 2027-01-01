---
id: "017a1a4d-5b9b-5445-95bb-86d9d26116c7"
slug: oxidation-numbers-and-redox-reactions
title: Oxidation numbers and redox reactions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Oxidation numbers and redox reactions

## In plain words

When one person pays another, every dollar that leaves one wallet lands in the other. Atoms trade electrons on the same terms. Stand an iron nail in a blue solution of copper(II) sulfate, which is harmful if swallowed, and it takes on a coat of copper: Fe(s) + Cu²⁺(aq) → Fe²⁺(aq) + Cu(s). Each iron atom has handed two electrons to a copper ion. Losing electrons is **oxidation**, gaining them is **reduction**, and a reaction with both is a **redox reaction**. To follow the electrons in any formula, chemists give each atom an **oxidation number**: the charge it would have if the electrons of every bond belonged to the atom that pulls on them harder. (Two equal atoms split theirs evenly.)

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Atom
  - Before
  - After
  rows:
  - - Iron
    - "0"
    - "+2"
  - - Copper
    - "+2"
    - "0"
  focus: []
caption: Oxidation numbers for the nail in copper(II) sulfate. Iron goes from 0 to +2 and loses 2 electrons; copper goes from +2 to 0 and gains those 2.
```

![Values compared in marked rows](./assets/diagrams/oxidation-numbers-and-redox-reactions-picture-1.svg)

## Why it works

Electrons that leave one atom have to arrive at another, so oxidation and reduction always come as a pair. An electron is negative, so losing some makes the number go up, and gaining some makes it go down: a gain of electrons reduces the number. For an ion of one atom the oxidation number is its real charge. In a molecule or a larger ion it is bookkeeping: the sulfur in SO₄²⁻ is given +6, but it is not an S⁶⁺ ion. The account is useful because a changed number shows at once which atom lost electrons and which one gained them.

## The rule

The oxidation numbers of all the atoms in a formula add up to its charge, which is 0 for a neutral formula. Oxidation is a rise in oxidation number and reduction is a fall, and over the whole reaction the total rise equals the total fall. The substance whose atom is oxidized is the **reducing agent**. The substance whose atom is reduced is the **oxidizing agent**.

## How to do it

1. Give 0 to every element that stands alone, and give an ion of one atom its charge.
2. For any other formula, go down the table line by line. Where two lines clash, the upper one wins. If one kind of atom is left, get it from the sum. In a salt of two larger ions, such as NH₄NO₃, take the ions one at a time: the sum for the whole would give only an average.
3. Compare each element on the two sides of the arrow. A number that rises is oxidation, and one that falls is reduction. If no number changes, the reaction is not redox.
4. Multiply each change by the number of atoms that make it. The electrons lost must equal the electrons gained.
5. Name the agents. The substance that was oxidized is the reducing agent, and the substance that was reduced is the oxidizing agent.

## Table

```quarry-table
head:
- Order
- Atom
- Oxidation number
- Example
rows:
- - "1"
  - any element by itself
  - "0"
  - Fe, O₂, S
- - "2"
  - an ion of one atom
  - its charge
  - Cu²⁺ is +2
- - "3"
  - fluorine in a compound
  - −1
  - F in HF
- - "4"
  - a Group 1 metal; a Group 2 metal
  - "+1; +2"
  - Na in NaCl; Ca in CaO
- - "5"
  - hydrogen
  - "+1, or −1 when joined to an atom that pulls less hard, as metals do"
  - H in H₂O; H in NaH
- - "6"
  - oxygen
  - −2, unless a line above forces another value; −1 in peroxides, which hold an O–O link, as in H–O–O–H, or the ion O₂²⁻
  - O in CO₂
- - "7"
  - chlorine, bromine, iodine
  - −1, unless joined to oxygen or to a halogen above it in the group
  - Cl in HCl
- - "8"
  - any other atom
  - what makes the sum right
  - S in SO₂ is +4
```

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/example
title: Iron from its ore
q: 'In a simple picture of iron making, iron(III) oxide is heated with carbon: 2 Fe₂O₃(s) + 3 C(s) → 4 Fe(l) + 3 CO₂(g). Which element is oxidized and which is reduced? Name both agents, and count the electrons that move.'
steps:
- do: 'Iron: in Fe₂O₃, 2 × Fe + 3 × (−2) = 0, so Fe is +3. In Fe(l) it is 0.'
  because: Oxygen is −2, the formula is neutral, and an element by itself is 0.
- do: 'Carbon: C(s) is 0. In CO₂, C + 2 × (−2) = 0, so C is +4.'
  because: The same two lines of the table, read for carbon.
- do: Iron falls from +3 to 0, so it is reduced. Carbon rises from 0 to +4, so it is oxidized.
  because: A fall is a gain of electrons and a rise is a loss.
- do: Fe₂O₃ is the oxidizing agent, and carbon is the reducing agent.
  because: Fe₂O₃ holds the atom that takes electrons, and carbon gives them.
- do: 'Electrons: 4 Fe × 3 = 12 gained, and 3 C × 4 = 12 lost.'
  because: Multiply each change by the number of atoms in the balanced equation.
a: |-
  Carbon is oxidized and is the reducing agent.
  Iron is reduced, and Fe₂O₃ is the oxidizing agent.
  12 electrons move.
check: The 12 lost equal the 12 gained. Oxygen is −2 on both sides, so it changed partners without gaining or losing electrons.
```

## The trap

Naming the agents the wrong way round. The reducing agent is the substance that is oxidized: it gives its electrons away and so reduces its partner. In the nail, iron is oxidized, so iron is the reducing agent.

## Other ways to see it

```quarry-ways
- label: As a memory line
  text: 'OIL RIG: Oxidation Is Loss, Reduction Is Gain. Both words are about electrons.'
- label: As steps on a line
  text: Put the oxidation numbers of one element on a number line. A move to the right is oxidation, a move to the left is reduction, and the length of the move is the number of electrons for each atom.
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      notation: false
      marks:
      - - -2
        - −2
      - - -2
        - H₂S
      - - 0
        - "0"
      - - 0
        - S
      - - 4
        - "4"
      - - 4
        - SO₂
      - - 6
        - "6"
      - - 6
        - SO₄²⁻
    caption: Sulfur at −2 in H₂S, 0 as the element, +4 in SO₂ and +6 in SO₄²⁻. Burning sulfur, S to SO₂, is a move of 4 to the right.
```

## Going further

```quarry-parts
- title: Which metal gives way
  plain: 'Some metals give up electrons more readily than others. The **activity series** lists them in order. For the simple ions listed here, in water, a metal can turn the ions of a metal below it back into metal, and it does nothing to the ions of a metal above it. Hydrogen has a place in the list as well: a metal above hydrogen can react with the H⁺ of an acid such as HCl and give off hydrogen gas.'
  facts:
  - 'From most to least ready to give electrons: K, Ca, Na, Mg, Al, Zn, Fe, Ni, Sn, Pb, H₂, Cu, Ag, Au. The ions meant are K⁺, Ca²⁺, Na⁺, Mg²⁺, Al³⁺, Zn²⁺, Fe²⁺, Ni²⁺, Sn²⁺, Pb²⁺, H⁺, Cu²⁺, Ag⁺ and Au³⁺, each at 1 M and 25 °C.'
  - Iron stands above copper, so Fe(s) + Cu²⁺(aq) → Fe²⁺(aq) + Cu(s) goes. Copper in a solution of Fe²⁺ does nothing.
  - 'Zinc stands above hydrogen: Zn(s) + 2 H⁺(aq) → Zn²⁺(aq) + H₂(g).'
  - K, Ca and Na react with water itself, so they cannot be used to bring other metals out of a solution.
  - The list says what can happen, not how fast. A skin of oxide on aluminum, for example, holds its reactions back.
```

## Common mistakes

```quarry-counter
- wrong: There is no oxidation without oxygen.
  why: The word comes from reactions with oxygen, but iron loses two electrons to Cu²⁺ with no oxygen taking part.
  right: Oxidation is any loss of electrons, whatever takes them.
- wrong: CaCO₃ → CaO + CO₂ is a redox reaction, because oxygen moves.
  why: Ca is +2, C is +4 and O is −2 before and after. Atoms changed partners, and no number changed.
  right: It is not a redox reaction.
- wrong: In SO₄²⁻, S + 4 × (−2) = 0, so S is +8.
  why: The numbers add up to the charge of the formula, and the charge here is −2.
  right: S + 4 × (−2) = −2, so S is +6.
```

## Tips

- Two atoms of the same element pull equally, so the electrons between them are split evenly. That is why oxygen is 0 in O₂.
- An element by itself on one side of the arrow and in a compound on the other is a strong sign of redox: its number has most likely left 0.
- Write +2 for an oxidation number and 2+ for the charge of an ion. The order of the sign tells a reader which one you mean.

## Reminders

```quarry-remind
- skill: Electrons and charge
  text: An electron has a charge of −1. An iron atom that loses two of them becomes Fe²⁺.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/ladder/rung-1-one-element-three-formulas
  title: 'Rung 1: one element, three formulas'
  q: Find the oxidation number of nitrogen in N₂O, NO₃⁻ and NH₄⁺. For N₂O give the average of its two nitrogen atoms.
  steps:
  - do: 'N₂O: 2 × N + (−2) = 0, so N is +1.'
    because: Oxygen is −2, and two nitrogen atoms share the +2 that is needed, +1 each on average.
  - do: 'NO₃⁻: N + 3 × (−2) = −1, so N is +5.'
    because: The sum is the charge of the ion, −1, not 0.
  - do: 'NH₄⁺: N + 4 × (+1) = +1, so N is −3.'
    because: Nitrogen pulls harder than hydrogen, so each H counts as +1.
  a: "+1 on average in N₂O\n+5 in NO₃⁻\n−3 in NH₄⁺"
  check: 'Put them back: 2 − 2 = 0, 5 − 6 = −1 and −3 + 4 = +1, the three charges.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/ladder/rung-2-where-two-lines-clash
  title: 'Rung 2: where two lines clash'
  q: Find the oxidation number of oxygen in Na₂O₂ and of hydrogen in CaH₂.
  steps:
  - do: 'Na₂O₂: Na is +1, so 2 + 2 × O = 0 and O is −1.'
    because: The line for Group 1 metals stands above the line for oxygen, so sodium is fixed first.
  - do: 'CaH₂: Ca is +2, so 2 + 2 × H = 0 and H is −1.'
    because: Hydrogen is joined only to a metal here.
  a: |-
    O is −1 in Na₂O₂
    H is −1 in CaH₂
  check: "2 × (+1) + 2 × (−1) = 0 for Na₂O₂, and 2 + 2 × (−1) = 0 for CaH₂. With O at −2, Na₂O₂ would add up to 2 − 4 = −2, and the formula has no charge."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/ladder/rung-3-will-it-react
  title: 'Rung 3: will it react'
  q: Picture one strip of copper in a solution of silver nitrate, which burns skin, and another in a solution of zinc nitrate. Copper forms Cu²⁺ when it reacts. What happens in each? Write the net ionic equation for any reaction.
  steps:
  - do: Silver stands below copper in the activity series, so copper gives electrons to Ag⁺. Zinc stands above copper, so nothing happens to Zn²⁺.
    because: A metal gives electrons only to the ions of metals below it.
  - do: 'Cu goes from 0 to +2 and loses 2 electrons. Each Ag⁺ gains 1, so it takes two: Cu(s) + 2 Ag⁺(aq) → Cu²⁺(aq) + 2 Ag(s).'
    because: The electrons lost must equal the electrons gained.
  a: |-
    Silver nitrate: Cu(s) + 2 Ag⁺(aq) → Cu²⁺(aq) + 2 Ag(s)
    Zinc nitrate: no reaction
  check: The series runs Zn, then Cu, then Ag, so copper can give electrons to Ag⁺ and not to Zn²⁺. In the equation the charge is +2 on each side, with 1 Cu and 2 Ag, and NO₃⁻ is a spectator.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/ladder/rung-4-one-element-both-ways
  title: 'Rung 4: one element, both ways'
  q: 'Hydrogen peroxide breaks down: 2 H₂O₂ → 2 H₂O + O₂. What is oxidized, and what is reduced?'
  steps:
  - do: In H₂O₂, 2 × (+1) + 2 × O = 0, so O is −1. In H₂O it is −2, and in O₂ it is 0.
    because: Hydrogen comes first in the table, so oxygen takes what is left of the sum.
  - do: Of the 4 oxygen atoms, 2 fall from −1 to −2 and 2 rise from −1 to 0.
    because: Two end up in the two water molecules and two in the O₂.
  a: Oxygen is both. Half of its atoms are oxidized to O₂ and half are reduced to H₂O, so H₂O₂ is the oxidizing agent and the reducing agent.
  check: "2 atoms lose 1 electron each and 2 atoms gain 1 each: 2 lost and 2 gained."
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/what-does-oil-rig-stand-for
  q: What does OIL RIG stand for?
  a: Oxidation Is Loss, Reduction Is Gain, of electrons.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/what-is-the-oxidation-number-of
  q: What is the oxidation number of Cl in ClO₃⁻?
  a: "+5, because Cl + 3 × (−2) = −1."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/what-do-the-oxidation-numbers-in
  q: What do the oxidation numbers in a formula add up to?
  a: The charge of the formula, which is 0 when it is neutral.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/which-is-the-oxidizing-agent-in
  q: Which is the oxidizing agent in Mg(s) + Ni²⁺(aq) → Mg²⁺(aq) + Ni(s)?
  a: Ni²⁺. It takes the electrons, so it is reduced.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/redox-reaction
  q: redox reaction
  a: Losing electrons is oxidation, gaining them is reduction, and a reaction with both is a redox reaction.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/reducing-agent
  q: reducing agent
  a: The substance whose atom is oxidized is the reducing agent.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/oxidation-numbers-and-redox-reactions/flash/oxidizing-agent
  q: oxidizing agent
  a: The substance whose atom is reduced is the oxidizing agent.
```
