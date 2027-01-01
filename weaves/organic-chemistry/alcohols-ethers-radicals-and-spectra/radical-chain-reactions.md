---
id: "1a1f0aa7-858f-518a-bd83-17d70d9531ab"
slug: radical-chain-reactions
title: Free-radical chain reactions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Free-radical chain reactions

## In plain words

So far, electrons have moved in pairs. In this lesson they move one at a time. A bond can split evenly, so that each of its two atoms keeps one electron. This is called **homolytic cleavage**. Each piece, an atom or a group with one unpaired electron, is called a **radical**. Picture a dance where everybody has a partner, and then one single dancer cuts in. He takes a partner and leaves somebody else single, who cuts in on the next pair. There is always one single dancer, so the cutting in goes on and on. That is a **chain reaction**. A few radicals at the start can change a great many molecules, because each of the repeating steps uses up one radical and makes a new one.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Start
    - "2 Br• from Br₂"
  - - Take an H
    - R• + HBr
  - - Take a Br
    - R−Br + Br•
  - - End
    - R−R
caption: 'Bromine and an alkane, R−H. The dot marks the unpaired electron, and each tile names what its step makes. The two middle steps repeat: Br• takes an H from R−H, and R• takes a Br from Br₂ and sets a new Br• free.'
```

![A calculation drawn in stages](./assets/diagrams/radical-chain-reactions-picture-1.svg)

## Why it works

An unpaired electron cannot vanish. When a radical meets a molecule whose electrons are all paired, the number of electrons is odd before the step and odd after it, so one of the products must be a radical. The chain ends only when two radicals meet, and that is rare, because there are so few of them at any moment. How well the chain runs depends on energy. If the two repeating steps together give out heat, and neither has a steep climb, each turn leads readily to the next.

## The rule

Initiation makes radicals, propagation uses one and makes one, and termination uses up two and makes none, most often by joining them. The energy it takes to split one mole of a bond evenly is its **bond dissociation energy**, measured for the gas. ΔH, the heat that a step takes in (plus) or gives out (minus), is the energy of the bond that breaks − the energy of the bond that forms. Carbon radicals, steadiest first: allylic (next to a C=C) and benzylic (next to a benzene ring), then tertiary, secondary, primary, methyl.

## How to do it

1. Initiation: find the weakest bond, as a rule the one between two halogen atoms, and split it evenly with light or heat.
2. First propagation step: the halogen atom X• takes an H from a carbon. Write R• and HX.
3. Second propagation step: R• takes an X from X₂. Write R−X and a new X•.
4. Add the two steps, and cross out what stands on both sides.
5. For the energy of a step, subtract: the bond that breaks minus the bond that forms. A result with a minus sign means that heat comes out.

## Table

```quarry-table
head:
- Bond
- Energy in kJ/mol
- What is left when it splits evenly
rows:
- - CH₃−H
  - "439"
  - a methyl radical and H•
- - CH₃CH₂−H
  - "421"
  - a primary radical and H•
- - (CH₃)₂CH−H
  - "411"
  - a secondary radical and H•
- - (CH₃)₃C−H
  - "400"
  - a tertiary radical and H•
- - C₆H₅CH₂−H
  - "376"
  - a benzylic radical and H•
- - CH₂=CHCH₂−H
  - "369"
  - an allylic radical and H•
- - Cl−Cl
  - "243"
  - two chlorine atoms
- - Br−Br
  - "194"
  - two bromine atoms
- - H−Cl
  - "431"
  - H• and a chlorine atom
- - H−Br
  - "366"
  - H• and a bromine atom
- - CH₃CH₂−Cl
  - "352"
  - a primary radical and a chlorine atom
- - CH₃CH₂−Br
  - "293"
  - a primary radical and a bromine atom
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/example
title: The heat of one turn
q: 'Ethane, CH₃CH₃, and bromine turn into bromoethane and HBr under light. Write the two propagation steps. Find ΔH for each step and for one whole turn of the chain, with these bond energies in kJ/mol: CH₃CH₂−H 421, H−Br 366, Br−Br 194, CH₃CH₂−Br 293.'
steps:
- do: 'First step: CH₃CH₃ + Br• → CH₃CH₂• + HBr. ΔH = 421 − 366 = +55 kJ/mol.'
  because: A C−H bond breaks, and an H−Br bond forms.
- do: 'Second step: CH₃CH₂• + Br₂ → CH₃CH₂Br + Br•. ΔH = 194 − 293 = −99 kJ/mol.'
  because: A Br−Br bond breaks, and a C−Br bond forms.
- do: 'Add them: CH₃CH₃ + Br₂ → CH₃CH₂Br + HBr. ΔH = 55 − 99 = −44 kJ/mol.'
  because: Br• and CH₃CH₂• stand on both sides, so they cross out.
a: |-
  First step: +55 kJ/mol
  Second step: −99 kJ/mol
  One turn: −44 kJ/mol, so heat comes out
check: 'Take the whole equation at once. Broken: 421 + 194 = 615. Formed: 293 + 366 = 659. And 615 − 659 = −44.'
```

## The trap

Making the product by joining two radicals. R• + Br• → R−Br can happen, but it uses up two radicals and ends a chain. Nearly all of the product comes from the second propagation step, R• + Br₂ → R−Br + Br•.

## Other ways to see it

```quarry-ways
- label: By counting dots
  text: 'Count the radicals before and after each step. Start: from 0 to 2. Each repeating step: from 1 to 1. End: from 2 to 0. The three kinds of step have the names initiation, propagation and termination.'
- label: As a round trip
  text: 'The Br• that the first repeating step uses is given back by the second. The R• that the first one makes is used by the second. Cross out both, and what is left is the whole reaction: R−H + Br₂ → R−Br + HBr.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Br•] -->|+ R−H| B[R•]
          B -->|+ Br₂| C[Br•]
      title: One turn of the chain
    caption: HBr is set free at the first arrow and R−Br at the second. The turn ends with the radical it began with, so it can run again.
- label: As money paid and money back
  text: To split a bond you pay its energy. When a bond forms you get its energy back. A step that pays 194 and gets back 293 leaves 99 over, and that comes out as heat.
```

## Going further

```quarry-parts
- title: One electron, one fishhook
  plain: A curved arrow with a full head moves two electrons. A radical step needs a sign for one electron. Its arrow has half a head and is called a **fishhook arrow**. When a bond splits evenly, draw two of them, one from the bond to each atom. When a radical takes a hydrogen, draw three. The radical's own electron and one electron of the C−H bond meet between the radical and the H, and they become the new bond. The other electron of the C−H bond goes to the carbon and makes it the new radical.
  facts:
  - 'Br−Br → 2 Br•: two fishhooks, both from the bond.'
  - 'Br• + H−CH₃ → Br−H + •CH₃: three fishhooks.'
  - 'CH₃• + •CH₃ → CH₃−CH₃: two fishhooks, one from each dot to the space between.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - A bond splits
        - "2 fishhooks"
      - - An H is taken
        - "3 fishhooks"
      - - Two join
        - "2 fishhooks"
    caption: Count one fishhook for each electron that moves.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/one-electron-one-fishhook/example
    title: Fishhooks for the second step
    q: A tertiary radical, (CH₃)₃C•, takes a bromine atom from Br−Br. Say where each fishhook starts and ends.
    steps:
    - do: One starts at the dot on carbon and ends between the carbon and the nearer Br.
      because: The new C−Br bond needs one electron from the carbon.
    - do: One starts at the Br−Br bond and ends at the same place.
      because: The new bond needs a second electron, and it comes from the bond that breaks.
    - do: One starts at the Br−Br bond and ends at the farther Br.
      because: That atom keeps the other electron and leaves as Br•.
    a: 'Three fishhooks: from the dot to the new bond, from Br−Br to the new bond, and from Br−Br to the Br that leaves'
    check: Three electrons are in play, one from the dot and two from the bond. Afterward two are in C−Br and one is on Br•, which makes three.
```

## Common mistakes

```quarry-counter
- wrong: Each molecule of product needs its own bit of light.
  why: One split Br₂ gives two bromine atoms, and each of them can start a chain that turns over many molecules before two radicals meet.
  right: Light starts the chains. After that they run by themselves until two radicals meet.
- wrong: A radical is a kind of ion.
  why: In homolytic cleavage each atom takes back the electron it brought to the bond, so neither one gains a charge.
  right: Br• is neutral and has seven electrons in its outer shell. Br⁻ has eight and a negative charge.
```

## Tips

- Check each step by its dots: 0 to 2, 1 to 1, or 2 to 0. Anything else is a slip.
- The weaker the C−H bond, the steadier the radical it leaves.
- Many of the substances in this lesson are hazardous, and not all of them are named here. Bromine and chlorine are poisonous gases or vapors, and with light and an alkane they can react violently. Here you work with them on paper.

## Reminders

```quarry-remind
- skill: 'Hybridization and resonance: find the conjugated row'
  text: An allylic or a benzylic radical stands next to a π bond, so its single electron joins the conjugated row and is spread over several carbons. That is why these two lead the list.
- skill: Hess's law and bond energies
  text: The enthalpy change of a reaction does not depend on the path. Add the steps, or subtract all the bonds formed from all the bonds broken, and you get the same number.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/ladder/rung-1-name-the-kind-of-step
  title: 'Rung 1: name the kind of step'
  q: 'Say whether each step is initiation, propagation or termination: (a) CH₃CH₂• + Cl₂ → CH₃CH₂Cl + Cl•, (b) 2 CH₃CH₂• → CH₃CH₂CH₂CH₃, (c) Cl₂ → 2 Cl•.'
  steps:
  - do: In (a) there is one dot on each side.
    because: CH₃CH₂• is used, and Cl• is made.
  - do: In (b) two dots become none.
    because: The two single electrons become one bond.
  - do: In (c) no dot becomes two.
    because: The Cl−Cl bond splits evenly.
  a: |-
    (a) Propagation
    (b) Termination
    (c) Initiation
  check: 'Only (b) makes a molecule with four carbons. A trace of butane in the product is a sign that two ethyl radicals met. The dots agree: 1 to 1 in (a), 2 to 0 in (b), 0 to 2 in (c).'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/ladder/rung-2-rank-three-radicals
  title: 'Rung 2: rank three radicals'
  q: 'Rank these radicals, steadiest first: CH₃CH₂CH₂•, CH₂=CH−CH•−CH₃ and CH₃CH₂−C•(CH₃)₂.'
  steps:
  - do: The first is primary.
    because: The carbon with the dot is joined to one carbon.
  - do: The second is allylic.
    because: The carbon with the dot stands next to a C=C, so the single electron is spread over two carbons.
  - do: The third is tertiary.
    because: The carbon with the dot is joined to three carbons.
  a: CH₂=CH−CH•−CH₃, then CH₃CH₂−C•(CH₃)₂, then CH₃CH₂CH₂•
  check: The bond energies of the table agree. A C−H bond that leaves an allylic radical costs about 369 kJ/mol or less, a tertiary one 400 and a primary one 421.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/ladder/rung-3-a-chain-that-will-not
  title: 'Rung 3: a chain that will not run'
  q: 'Iodine and methane do not form iodomethane under light. Show why with these energies in kJ/mol: CH₃−H 439, H−I 298, I−I 152 and CH₃−I 239.'
  steps:
  - do: 'First step: CH₄ + I• → CH₃• + HI. ΔH = 439 − 298 = +141 kJ/mol.'
    because: The bond that breaks is far stronger than the one that forms.
  - do: 'Second step: CH₃• + I₂ → CH₃I + I•. ΔH = 152 − 239 = −87 kJ/mol.'
    because: I−I breaks, and C−I forms.
  - do: 'One turn: 141 − 87 = +54 kJ/mol.'
    because: The second step gives back less than the first one takes.
  a: Each turn takes in 54 kJ/mol, and its first step is a climb of at least 141 kJ/mol, so the chain does not run.
  check: 'Whole equation: broken 439 + 152 = 591, formed 239 + 298 = 537, and 591 − 537 = +54.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/ladder/rung-4-light-that-splits-chlorine
  title: 'Rung 4: light that splits chlorine'
  q: One mole of light particles (photons) of wavelength λ carries 119,600 ÷ λ kilojoules, with λ in nanometers. A lamp gives violet light of 400 nm. Chlorine takes up violet light. Can the lamp split Cl−Cl, 243 kJ/mol? Can it split a C−H bond of ethane, 421 kJ/mol?
  steps:
  - do: At 400 nm, 119,600 ÷ 400 = 299 kJ/mol.
    because: Put the wavelength into the formula.
  - do: Cl−Cl needs 243 kJ/mol, so the light can split it.
    because: "299 is more than 243."
  - do: The C−H bond needs 421 kJ/mol, so it is left alone.
    because: "299 is less than 421, and one molecule takes up one photon at a time."
  a: It can split Cl−Cl. It cannot split the C−H bond.
  check: Turn the formula round. As far as energy goes, Cl−Cl can be split by light of up to 119,600 ÷ 243 ≈ 492 nm, and 400 is below that. The C−H bond needs 119,600 ÷ 421 ≈ 284 nm or less, which is ultraviolet.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/flash/what-is-a-radical
  q: What is a radical?
  a: An atom or a group with an unpaired electron. The radicals of this unit have one.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/flash/how-do-you-find-h-of
  q: How do you find ΔH of a radical step from bond energies?
  a: The energy of the bond that breaks − the energy of the bond that forms.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-chain-reactions/flash/rank-carbon-radicals-steadiest-first
  q: Rank carbon radicals, steadiest first.
  a: Allylic and benzylic, then tertiary, secondary, primary, methyl.
```
