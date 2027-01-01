---
id: c2ce3d2d-2f98-5c30-bb83-37e685fc112e
slug: eas-directing-groups-and-snar
title: 'Directing groups: where the next group lands'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Directing groups: where the next group lands

## In plain words

A guest who is already at a round table can wave a newcomer over to some seats and make others look cold. A group on a benzene ring does the same for the next E⁺. The two places beside the group are called **ortho**. The two places one step farther on are **meta**. The one straight across is **para**. A group that gives electrons to the ring makes EAS faster, and E⁺ goes to ortho and para. A group that pulls electrons makes EAS slower, and E⁺ goes mostly to meta. The halogens are a mixed case. They make EAS slower, and yet they send E⁺ to ortho and para.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - On the ring
  - Speed
  - Goes to
  rows:
  - - OH
    - far faster
    - o, p
  - - CH₃
    - "25"
    - o, p
  - - Cl
    - "0.03"
    - o, p
  - - NO₂
    - "6 × 10⁻⁸"
    - meta
  focus:
  - 3
caption: Nitration of a ring that holds one group, with the speed for benzene set at 1. These are typical values, and they shift with the conditions. The letters o, p stand for ortho and para. Chlorine is the mixed case.
```

![Values compared in marked rows](./assets/diagrams/eas-directing-groups-and-snar-picture-1.svg)

## Why it works

After E⁺ has joined, the + charge is shared by the carbons ortho and para to E, and never by the ones meta to it. So a group that is ortho or para to E finds the charge on its own carbon. A giver, such as OCH₃ with its lone pair, steadies that charge, and ortho and para become the lowest climbs. A puller, such as NO₂, makes that charge worse. At meta the charge never touches the puller's carbon. So meta is not good for a puller's ring. It is the least bad.

## The rule

Look at the atom that is joined to the ring.
N or O with a lone pair that it can share with the ring, or an alkyl group: as a rule faster than benzene, ortho and para.
F, Cl, Br, I: slower than benzene, ortho and para.
An atom with no lone pair and a + or partial + charge, as in C=O, C≡N, NO₂, SO₃H and CF₃: slower than benzene, meta.
With two groups that disagree, the stronger giver decides as a rule.

## How to do it

1. Mark the atom of each group that is joined to the ring. Class the group as a giver, a halogen or a puller.
2. Mark the places it favors: ortho and para, or meta.
3. With two groups, look for places that both favor. If they disagree, follow the stronger giver, as a rule.
4. Cross out places that are taken, and be doubtful of a place squeezed between two groups.
5. If both ortho and para are open, expect a mixture. Para often leads, because ortho is crowded.
6. To plan a ring with two groups, ask which one, put on first, would send the other to the right place.

## Table

```quarry-table
head:
- Groups
- What they do
- Speed
- Place
rows:
- - NH₂, NHR, NR₂, OH, OR
  - feed a lone pair into the ring
  - much faster
  - ortho and para
- - NH−CO−R, O−CO−R
  - feed a lone pair that a C=O also pulls on
  - faster
  - ortho and para
- - CH₃ and other alkyl groups, C₆H₅
  - give a little
  - a little faster
  - ortho and para
- - F, Cl, Br, I
  - pull through the σ bond, give a little through a lone pair
  - slower
  - ortho and para
- - CHO, CO−R, CO₂H, CO₂R, C≡N, SO₃H, NO₂, CF₃, NR₃⁺
  - pull
  - much slower
  - meta
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/example
title: Two steps, two orders, two products
q: Benzene is to get one Cl and one CO−CH₃ group. Which order of the two reactions puts them meta to each other, and which puts them para?
steps:
- do: 'Class the groups. Cl is a halogen: ortho and para. CO−CH₃ is a puller: meta.'
  because: The first group on the ring directs the second.
- do: 'CO−CH₃ first (CH₃−CO−Cl with AlCl₃), then Cl₂ with FeCl₃: Cl lands at meta.'
  because: The C=O carbon has a partial + charge and no lone pair.
- do: 'Cl first (Cl₂ with FeCl₃), then CH₃−CO−Cl with AlCl₃: the new group lands mostly at para.'
  because: Cl directs to ortho and para, and the bulky newcomer avoids the crowded ortho places.
a: |-
  Meta: acylation, then chlorination
  Para: chlorination, then acylation
check: Both orders must be possible. Acylation needs a ring without a strong puller, and chlorobenzene is slow but still reacts. In the other order the ring with CO−CH₃ meets Cl₂, which is no Friedel-Crafts reaction.
visual:
  kind: smiles
  params:
    smiles: CC(=O)c1cccc(Cl)c1.CC(=O)c1ccc(Cl)cc1
    name: The two products
  caption: 'Left, meta: 1-(3-chlorophenyl)ethanone. Right, para: 1-(4-chlorophenyl)ethanone. Both are C₈H₇ClO.'
```

## The trap

Taking slow for meta. Speed and place are two questions. A halogen answers them slower, ortho and para, and it is the only family in the table that splits them this way.

## Other ways to see it

```quarry-ways
- label: With measured shares
  text: Nitration of toluene, C₆H₅−CH₃, gives 58% ortho, 4% meta and 38% para. There are two ortho places and one para place, so each ortho place takes 29% and the para place 38%. Nitration of nitrobenzene gives 6% ortho, 93% meta and less than 1% para.
- label: By drawing the cation
  text: Put E⁺ on a place and mark the three carbons that share the charge. With E at ortho or para, one of the marks falls on the carbon that holds the old group. With E at meta, none does. Then ask whether the old group likes a + next door.
  visual:
    kind: smiles
    params:
      smiles: COC1=CC(Br)C=C[CH+]1.CO[C+]1C=CC(Br)C=C1
      name: Meta attack, para attack
    caption: 'Left, Br at meta: the + never reaches the carbon with OCH₃. Right, Br at para: in one drawing it does, and the oxygen can feed it.'
- label: As a tug of war for the halogens
  text: Chlorine attracts the electrons of its σ bond, and that drains the whole ring, so everything is slower. Chlorine also has lone pairs, and one of them can feed a + on the carbon next to it. That help comes only when E is at ortho or para, so those two suffer least.
```

## Going further

```quarry-parts
- title: 'The same map for a nucleophile: SNAr'
  plain: 'Now turn the signs around. Suppose a ring holds a halogen, and a nucleophile joins the carbon that holds it. The ring takes on a − charge, and the same kind of places share it: ortho and para to the attack. So a puller such as NO₂, which holds E⁺ back, helps a nucleophile, provided that it stands ortho or para to the halogen. The reaction is called **SNAr**, and the next lesson follows it step by step.'
  facts:
  - 'EAS: a + on the ring, and givers at ortho and para help.'
  - 'SNAr: a − on the ring, and pullers at ortho and para help.'
  visual:
    kind: smiles
    params:
      smiles: Clc1ccc([N+](=O)[O-])cc1
      formula: C6H4ClNO2
      name: "1-Chloro-4-nitrobenzene"
    caption: NO₂ stands para to Cl, so it can hold the charge when a nucleophile joins the carbon with Cl.
```

## Common mistakes

```quarry-counter
- wrong: NO₂ directs to meta because it makes the meta place more reactive.
  why: NO₂ drains all six carbons. Every place is slower than in benzene.
  right: Meta is slowed least, so it leads.
- wrong: Aniline, C₆H₅−NH₂, gives only ortho and para products with HNO₃ and H₂SO₄.
  why: In strong acid nearly every NH₂ takes an H⁺ and becomes NH₃⁺. That group has a + charge and no lone pair, so it directs to meta.
  right: Expect a good share of the meta product. As NH−CO−CH₃, the group keeps its lone pair in acid and directs to ortho and para.
```

## Tips

- Cover all but the first atom of the group with a finger. A lone pair there that can reach into the ring means ortho and para.
- If a plan needs two ortho, para directors meta to each other, put one of them on as a puller first. A CO−R group directs to meta and can become CH₂−R afterward.

## Reminders

```quarry-remind
- skill: Aromaticity and EAS
  text: The closed loop of six electrons is worth about 150 kJ/mol, so the ring gives up an H⁺ in the last step of every EAS and gets its loop back.
- skill: Induction and resonance
  text: Electrons can be pulled along σ bonds, which is induction, or fed through a lone pair or a π bond, which is resonance. A group can do one, the other or both.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/ladder/rung-1-read-the-first-atom
  title: 'Rung 1: read the first atom'
  q: 'Three rings each hold one group: O−CH(CH₃)₂, C≡N and NH−CO−CH₃. Where does each send E⁺?'
  steps:
  - do: 'O−CH(CH₃)₂: the first atom is O with lone pairs. Ortho and para, and faster than benzene.'
    because: The oxygen can feed a + on the ring carbon next to it.
  - do: 'C≡N: the first atom is C with no lone pair and a partial + charge. Meta, and slower.'
    because: N pulls the electrons of the triple bond.
  - do: 'NH−CO−CH₃: the first atom is N with a lone pair. Ortho and para, and faster.'
    because: What counts is the atom on the ring. The C=O farther out takes part of the pair, so this group gives less than NH₂.
  a: Ortho and para; meta; ortho and para
  check: 'Draw the cation with E at para. The + reaches the carbon with the group: O there can add a third bond and make C=O⁺, N can add a fourth and make C=N⁺, and the C of C≡N cannot, and is short of electrons itself. So O and N favor para, and ortho for the same reason, and C≡N does not.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/ladder/rung-2-one-group-one-product
  title: 'Rung 2: one group, one main product'
  q: Ethyl benzoate, C₆H₅−CO₂CH₂CH₃, is nitrated once. What is the main product?
  steps:
  - do: 'The first atom of the group is the C of a C=O: a puller, so meta.'
    because: It has no lone pair, and two oxygens draw electrons from it.
  - do: The two meta places are mirror images of each other, so they count as one.
    because: Flip the ring over, and one falls on the other.
  a: Ethyl 3-nitrobenzoate
  check: 'C₉H₁₀O₂ has one H replaced by NO₂: C₉H₉NO₄. In the name the groups are on carbons 1 and 3, so one ring carbon stands between them, and that is meta.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/ladder/rung-3-two-groups-that-agree
  title: 'Rung 3: two groups that agree'
  q: "1-Methoxy-4-nitrobenzene is brominated once. Where does Br go?"
  steps:
  - do: OCH₃ on carbon 1 favors carbons 2, 6 and 4. Carbon 4 is taken.
    because: 'It is a giver: ortho and para.'
  - do: NO₂ on carbon 4 favors carbons 2 and 6.
    because: 'It is a puller: meta. Two steps from carbon 4 are carbons 2 and 6.'
  a: 'On carbon 2, which equals carbon 6: 2-bromo-1-methoxy-4-nitrobenzene'
  check: Both groups point at the same two places, and those are alike, so one product leads clearly.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/ladder/rung-4-two-groups-that-disagree
  title: 'Rung 4: two groups that disagree'
  q: A benzene ring holds NH−CO−CH₃ on carbon 1 and CH₃ on carbon 4. It is nitrated once. Where does NO₂ go?
  steps:
  - do: NH−CO−CH₃ favors carbons 2 and 6, and carbon 4 is taken. CH₃ favors carbons 3 and 5, and carbon 1 is taken.
    because: Both are givers, so each points to its own ortho and para places.
  - do: Follow the N.
    because: A lone pair on N gives far more than a CH₃ group, and the two open places beside it are no more crowded than the others.
  a: On carbon 2, next to the carbon with N
  check: With E at carbon 2, one drawing of the cation has the + on carbon 1, where N turns it into C=N⁺ and every C, N and O has its octet. With E at carbon 3, the + reaches the carbon with CH₃ and never the one with N.
  visual:
    kind: smiles
    params:
      smiles: Cc1ccc(NC(C)=O)c([N+](=O)[O-])c1
      formula: C9H10N2O3
      name: The main product
    caption: NO₂ sits beside the nitrogen group, and the CH₃ is straight across from that group.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/flash/which-places-share-the-charge-of
  q: Which places share the + charge after E⁺ has joined a benzene ring?
  a: The two carbons ortho to E and the one para to it, never the meta ones.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/flash/how-do-the-halogens-differ-from
  q: How do the halogens differ from the other directing groups?
  a: They slow the ring down and still direct to ortho and para.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/flash/two-groups-on-a-ring-disagree
  q: Two groups on a ring disagree. Which one decides where E⁺ goes?
  a: As a rule, the stronger giver of electrons. Crowding, or an H⁺ on a group in strong acid, can change the result.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/eas-directing-groups-and-snar/flash/what-kind-of-first-atom-makes
  q: What kind of first atom makes a group direct to meta?
  a: One with no lone pair and a + or partial + charge, as in NO₂, C≡N and C=O.
```
