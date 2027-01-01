---
id: "28b89c02-c59d-561e-b7b2-5cf05afb5c6c"
slug: carbocation-stability-and-shifts
title: Carbocation stability and shifts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Carbocation stability and shifts

## In plain words

When a leaving group goes first, the carbon it leaves has three bonds, an empty orbital and a positive charge. It is called a **carbocation**. Such a carbon is short of electrons, and each carbon group on it lends a little. So a tertiary cation is steadier than a secondary one, and a secondary one is steadier than a primary one. A cation next to a better spot moves there. Think of someone on a wobbly stone in a stream, with a firm stone one step away. Here a hydrogen or a methyl group on the next carbon takes the step. It crosses over with its two electrons, and the charge moves to the carbon it came from. This is called a **1,2-shift**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Cation
  - Groups
  - C−H
  rows:
  - - CH₃⁺
    - "0"
    - "0"
  - - CH₃CH₂⁺
    - "1"
    - "3"
  - - (CH₃)₂CH⁺
    - "2"
    - "6"
  - - (CH₃)₃C⁺
    - "3"
    - "9"
  focus:
  - 4
caption: Groups counts the carbon groups on the charged carbon, and C−H counts the bonds beside it that can lend electrons. The tertiary cation, in the last row, has most of both and is the steadiest.
```

![Values compared in marked rows](./assets/diagrams/carbocation-stability-and-shifts-picture-1.svg)

## Why it works

The C−H and C−C bonds beside the empty orbital can line up with it and let some of their electrons spread into it. A tertiary cation has three carbon groups to do this, and a methyl cation has none. A C=C or a benzene ring next to the charge does more, because its π electrons spread the charge over several carbons. A shift happens because it leads downhill. The pair that moves fills the empty orbital, and the orbital it empties sits on a carbon with more help around it.

## The rule

Stability: tertiary > secondary > primary > methyl. A cation next to a C=C, called allylic, or next to a benzene ring, called benzylic, is steadier than its count of carbons suggests. If a hydrogen or a carbon group on the neighboring carbon can move over with its bonding pair and leave a steadier cation, expect it to.

## How to do it

1. Draw the cation that forms first and name its class.
2. Look at each carbon joined to it. If an H moved over from that carbon, would the new cation be steadier than the one you have? Tertiary in place of secondary is steadier, and so is a place beside a C=C or a benzene ring when the first cation has none. If so, move the H.
3. If that carbon has no H to give, try a methyl group in the same way.
4. Move one group by one carbon, with its two electrons, and put the charge on the carbon it left.
5. If no neighbor gives a steadier cation, leave the first one as it is.
6. Add the nucleophile to the cation you end with, and expect a smaller share of unshifted product beside it.

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/example
title: A hydrogen steps over
q: "2-Iodo-3-methylpentane reacts with ethanol by SN1. Which ether is the main product?"
steps:
- do: Iodide leaves carbon 2 and gives CH₃−CH⁺−CH(CH₃)−CH₂CH₃, a secondary cation.
  because: SN1 begins with the loss of the leaving group, and carbon 2 is joined to two carbons.
- do: 'Move the H of carbon 3 to carbon 2: CH₃−CH₂−C⁺(CH₃)−CH₂CH₃.'
  because: Carbon 3 is joined to three carbons, so the charge lands on a tertiary carbon.
- do: Ethanol's oxygen joins carbon 3, and then H⁺ comes off the oxygen.
  because: The nucleophile joins the cation that is there when it arrives.
a: "3-Ethoxy-3-methylpentane"
check: The carbon skeleton is the same before and after, a chain of 5 with a methyl on carbon 3, because what moved was H. It went from carbon 3 to carbon 2, the charge went the other way, and the oxygen joined where the charge ended.
visual:
  kind: smiles
  params:
    smiles: CCC(C)(OCC)CC
    formula: C8H18O
    name: "3-Ethoxy-3-methylpentane"
  caption: The oxygen sits on carbon 3, one carbon away from where iodide was.
```

## The trap

Stopping at the first cation. When a secondary cation sits beside a tertiary or a crowded carbon, the product with its new group where the leaving group was is usually the smaller share.

## Other ways to see it

```quarry-ways
- label: As bookkeeping
  text: Write the two carbons side by side. Before the shift, the left one holds H and the right one holds the charge. After it, the right one holds H and the left one holds the charge. The pair of electrons moved one way, so the charge moved the other way. Nothing left the molecule.
- label: As a step downhill
  text: The first cation sits in a shallow dip and the shifted one in a deeper dip next to it. The hump between them is usually low, so the move is often over before a nucleophile arrives, and the nucleophile then finds the second cation.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[secondary cation] -->|H moves over| B[tertiary cation]
          A -->|slower| C[unshifted product]
          B --> D[shifted product]
      title: A cation beside a better spot
    caption: The shift usually wins the race, so the shifted product is usually the larger share.
```

## Common mistakes

```quarry-counter
- wrong: Every SN1 reaction rearranges.
  why: A shift needs a neighbor that offers a steadier cation. A tertiary cation beside CH₂ and CH₃ groups has none.
  right: Expect a shift only when moving one group by one carbon leaves a steadier cation.
- wrong: In a shift the hydrogen leaves as H⁺ and comes back.
  why: If it left as H⁺, it would leave its two electrons behind and a C=C would form.
  right: The hydrogen moves together with its two electrons, straight to the next carbon.
```

## Tips

- Check for a shift each time you draw a secondary cation: in SN1 here, and later in E1 and in additions to alkenes.
- One group, one carbon. If you moved something farther, start again.

## Reminders

```quarry-remind
- skill: Hybridization and resonance
  text: Resonance forms are two drawings of one ion, and only electrons differ between them. A shift moves an atom or a group, so it is a reaction that turns one ion into another.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/ladder/rung-1-put-three-cations-in-order
  title: 'Rung 1: put three cations in order'
  q: 'Order these cations, steadiest first: CH₃CH₂CH₂⁺, (CH₃)₂C⁺−CH₂CH₃, CH₃−CH⁺−CH₂CH₃.'
  steps:
  - do: 'Count the carbons joined to the charged carbon: 1, 3 and 2.'
    because: Each carbon group lends electrons to the empty orbital.
  - do: Put the largest count first.
    because: 'More groups mean a steadier cation: tertiary, then secondary, then primary.'
  a: (CH₃)₂C⁺−CH₂CH₃, then CH₃−CH⁺−CH₂CH₃, then CH₃CH₂CH₂⁺
  check: 'Count the C−H bonds on the carbons next to the charge: 3 + 3 + 2 = 8, then 3 + 2 = 5, then 2. The order is the same.'
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/ladder/rung-2-a-methyl-steps-over
  title: 'Rung 2: a methyl steps over'
  q: "3-Chloro-2,2-dimethylpentane loses its chloride. Which cation is left after a shift?"
  steps:
  - do: Loss of chloride gives (CH₃)₃C−CH⁺−CH₂CH₃, with the charge on carbon 3, a secondary carbon.
    because: Carbon 3 is joined to carbons 2 and 4.
  - do: 'Carbon 2 has no H to give, so move one of its methyl groups to carbon 3: (CH₃)₂C⁺−CH(CH₃)−CH₂CH₃.'
    because: Carbon 2 keeps three carbon neighbors, so the charge lands on a tertiary carbon.
  a: (CH₃)₂C⁺−CH(CH₃)−CH₂CH₃, a tertiary cation
  check: 'Count the carbons: 7 before, and 2 + 1 + 1 + 1 + 2 = 7 after. The charge is +1 both times. This time the skeleton itself has changed.'
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/ladder/rung-3-nothing-to-gain
  title: 'Rung 3: nothing to gain'
  q: "2-Chloro-2,4-dimethylpentane reacts with methanol by SN1. Does the cation shift, and which ether forms?"
  steps:
  - do: Loss of chloride gives (CH₃)₂C⁺−CH₂−CH(CH₃)₂, a tertiary cation.
    because: Carbon 2 is joined to two methyl groups and to carbon 3.
  - do: Try the neighbors. An H from a methyl group would leave a primary cation, and an H from carbon 3 a secondary one.
    because: Both would be worse than the cation you have, so nothing moves.
  - do: Methanol joins carbon 2 and loses H⁺.
    because: The charge has stayed where it formed.
  a: No shift. The ether is 2-methoxy-2,4-dimethylpentane.
  check: Carbon 4 is tertiary as well, but it is two carbons away from the charge, and moving there would only trade one tertiary cation for another.
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/ladder/rung-4-two-products-and-no-shift
  title: 'Rung 4: two products and no shift'
  q: "3-Chloropent-1-ene, CH₂=CH−CHCl−CH₂CH₃, reacts with methanol by SN1 and gives two ethers with the oxygen on different carbons. Which two, and why?"
  steps:
  - do: Loss of chloride gives CH₂=CH−CH⁺−CH₂CH₃.
    because: 'This is an allylic cation: the charge is next to a C=C.'
  - do: 'Draw its second resonance form: ⁺CH₂−CH=CH−CH₂CH₃.'
    because: The π electrons spread toward the empty orbital, so carbons 1 and 3 share the charge.
  - do: Methanol can join carbon 3 or carbon 1.
    because: A nucleophile can attack any carbon that carries part of the charge.
  a: "3-Methoxypent-1-ene and 1-methoxypent-2-ene. The allylic cation shares its charge between carbons 3 and 1, and methanol joins either one."
  check: "1-Chloropent-2-ene, ClCH₂−CH=CH−CH₂CH₃, loses chloride to give the same cation, so it leads to the same two ethers. No atom moved from one carbon to another; only π electrons did."
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/flash/order-the-classes-of-carbocation-by
  q: Order the classes of carbocation by stability, steadiest first.
  a: Tertiary, secondary, primary, methyl.
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/flash/what-does-a-group-take-with
  q: What does a group take with it in a 1,2-shift, and where does the charge end?
  a: It takes its two bonding electrons. The charge ends on the carbon it left.
- id: organic-chemistry/substitution-elimination-and-additions/carbocation-stability-and-shifts/flash/why-does-sn2-never-rearrange-the
  q: Why does SN2 never rearrange the skeleton?
  a: It makes no carbocation, so there is no empty orbital for a group to move into.
```
