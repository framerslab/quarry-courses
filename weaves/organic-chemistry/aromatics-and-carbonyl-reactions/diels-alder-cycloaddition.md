---
id: "355ed841-6094-5b09-b6b3-5d986385de73"
slug: diels-alder-cycloaddition
title: 'Diels-Alder: build a ring in one step'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Diels-Alder: build a ring in one step

## In plain words

Take a horseshoe and a short bar. Slide the bar across the open end, fix it at both tips, and the horseshoe has become a closed ring. In a **Diels-Alder reaction** the horseshoe is a conjugated diene, four carbons in a row. The bar is a second molecule with a C=C or a C≡C, called the **dienophile**, which means diene lover. The two new bonds form in the same step, one at each tip, and the product holds a new ring of six carbons. No ion forms on the way, and no catalyst is needed, though warmth often helps. Few reactions build two C−C bonds at once, so chemists reach for this one whenever a target holds a six-membered ring.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: C=CC=C.C=CC(C)=O.CC(=O)C1CCC=CC1
  name: Diene, dienophile, product
caption: Buta-1,3-diene (left) and but-3-en-2-one (middle) close to the ring on the right. Its C=C lies where the diene had its single bond.
```

![Diene, dienophile, product](./assets/diagrams/diels-alder-cycloaddition-picture-1.svg)

## Why it works

A C−C σ bond is stronger than the π part of a double bond, so trading two π bonds for two σ bonds gives out heat. In the usual case the diene's electrons flow into the dienophile. A C=O, a C≡N or a NO₂ on the dienophile pulls on them and speeds the reaction up, and so does a group on the diene that gives electrons, such as OCH₃ or CH₃. Because the two bonds close together, nothing has time to turn. Groups that were on one side of the dienophile are on one side of the ring.

## The rule

The diene reacts in its **s-cis** shape, with both C=C on the same side of the single bond between them. Carbons 1 and 4 of the diene bond to the two carbons of the dienophile, and the new C=C lies between carbons 2 and 3. Arrangements are kept: groups that are cis on the dienophile are cis on the ring, and trans groups are trans. A C≡C as dienophile leaves a second C=C in the ring, opposite the first.

## How to do it

1. Find the diene and turn it into the s-cis shape. Number its carbons 1 to 4.
2. Find the C=C or C≡C of the dienophile, as a rule the one next to a C=O, a C≡N or a NO₂. Number it 5 and 6.
3. Draw a six-membered ring with bonds 4 to 5 and 6 to 1, and put the C=C between carbons 2 and 3. If 5 and 6 came from a C≡C, leave a C=C between them as well.
4. Copy each group to the carbon it was on. Keep cis cis and trans trans.
5. To plan backward from a cyclohexene: call the C=C carbons 2 and 3, cut the bonds 4 to 5 and 6 to 1, and give the C=C bonds back.

## Table

```quarry-table
head:
- Diene
- Its shape
- Does it react?
rows:
- - buta-1,3-diene
  - turns back and forth between s-trans and s-cis
  - yes, while it is s-cis
- - cyclopenta-1,3-diene
  - held s-cis by its ring
  - yes, so fast that it joins with itself within hours at room temperature
- - "3-methylidenecyclohexene"
  - 'held s-trans: the C=C bonds point apart'
  - 'no: its tips cannot reach one dienophile'
- - penta-1,4-diene
  - not conjugated
  - 'no: a CH₂ stands between the double bonds'
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/example
title: Close the ring
q: "2,3-Dimethylbuta-1,3-diene, CH₂=C(CH₃)−C(CH₃)=CH₂, is warmed with but-3-en-2-one, CH₂=CH−CO−CH₃. What forms?"
steps:
- do: 'Diene: the four carbons of CH₂=C−C=CH₂. Dienophile: the C=C next to the C=O.'
  because: The C=O pulls electrons, which makes its C=C the good partner.
- do: Join the two CH₂ tips of the diene to the two carbons of that C=C. This closes a ring of six.
  because: "4 carbons + 2 carbons = 6."
- do: Put the new C=C between the two carbons that hold the CH₃ groups.
  because: They are carbons 2 and 3 of the diene.
- do: Copy the CO−CH₃ group to its carbon.
  because: It takes no part in the change.
a: "1-(3,4-Dimethylcyclohex-3-en-1-yl)ethanone: a cyclohexene with CH₃ on both carbons of its C=C and CO−CH₃ on the far side"
check: 'C₆H₁₀ + C₄H₆O = C₁₀H₁₆O. The product has 6 ring carbons, 2 CH₃ on the ring and 2 carbons in CO−CH₃: 10 carbons. The C=C lies between the carbons with CH₃, as carbons 2 and 3 of the diene were, and CO−CH₃ is on a carbon from the dienophile.'
visual:
  kind: smiles
  params:
    smiles: CC(=O)C1CCC(C)=C(C)C1
    formula: C10H16O
    name: The product
  caption: The C=C holds the two CH₃ groups, and the C=O group sits on the side that came from the dienophile.
```

## The trap

Drawing the C=C where one of the diene's double bonds was. The two old double bonds are gone. The new one lies between them, where the single bond was.

## Other ways to see it

```quarry-ways
- label: By counting bonds
  text: 'Going in: two π bonds of the diene and one of the dienophile. Coming out: one π bond and two new σ bonds. Six electrons move, in three pairs, around a loop of six atoms.'
  visual:
    kind: value_rows
    params:
      headings:
      - Bonds
      - Before
      - After
      rows:
      - - π bonds
        - "3"
        - "1"
      - - new σ bonds
        - "0"
        - "2"
      - - Pairs that move
        - "3"
        - "3"
      focus:
      - 2
    caption: Two π pairs become two σ bonds, and the third becomes the C=C of the ring.
- label: As three arrows
  text: Number the diene 1 to 4 and the dienophile 5 and 6. The pair of 1=2 moves to between 2 and 3. The pair of 3=4 makes the bond from 4 to 5. The pair of 5=6 makes the bond from 6 to 1. Every atom keeps four bonds.
```

## Going further

```quarry-parts
- title: Endo and exo on a ring diene
  plain: When the diene is itself a ring, the product has a bridge. In the product of cyclopenta-1,3-diene, the bridge is the old CH₂. A group from the dienophile can now point two ways. It can sit under the new C=C, on the side away from the CH₂ bridge, and that is called **endo**. Or it can point to the side of the CH₂ bridge, and that is called **exo**. For a dienophile with a C=O or a C≡N, the endo product is the main one as a rule.
  facts:
  - With a C=O on the dienophile, endo forms faster as a rule. While the bonds form, the C=O lies under the π electrons of the diene, and they can reach into the empty π* orbital of the C=O. That lowers the climb.
  - Exo is the more stable one as a rule, because it is less crowded. If the mixture is hot enough for the reaction to run backward, exo can win. It is kinetic against thermodynamic control again.
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Forms
      - Stable
      rows:
      - - endo
        - faster
        - less
      - - exo
        - slower
        - more
      focus:
      - 1
    caption: Endo is under the new C=C. Exo is on the side of the CH₂ bridge. The marked row is the main product as a rule.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/endo-and-exo-on-a-ring-diene/example
    title: A bridged ring
    q: Cyclopenta-1,3-diene, C₅H₆, joins maleic anhydride, C₄H₂O₃, a five-membered ring whose C=C stands between two C=O groups. How are the two C=O groups placed in the main product?
    steps:
    - do: The carbons of the dienophile's C=C bond to carbons 1 and 4 of the diene. The CH₂ becomes the bridge.
      because: Carbons 1 and 4 are the tips of the diene, and both are joined to the CH₂.
    - do: The two C=O groups are cis to each other.
      because: The ring of the anhydride holds them cis at the start, and the arrangement is kept.
    - do: 'Both are endo: under the C=C, away from the CH₂ bridge.'
      because: With C=O groups on the dienophile, that product forms faster as a rule.
    a: Cis to each other, and both endo
    check: 'Turn the anhydride over before it closes. Both C=O groups would then point to the side of the CH₂ bridge: that is the exo product, still cis, and it forms more slowly. One up and one down cannot be, because the small ring holds them together.'
    visual:
      kind: smiles
      params:
        smiles: C1=CCC=C1.O=C1C=CC(=O)O1
        name: The two partners
      caption: Left, the diene, held s-cis by its ring. Right, maleic anhydride, with its C=C between the two C=O groups.
- title: Which end meets which
  plain: If the diene and the dienophile both have two unlike ends, two rings are possible. Use partial charges to choose. A group that gives electrons makes one tip of the diene rich. A group that pulls makes the far carbon of the dienophile poor. The rich tip joins the poor carbon in the main product.
  facts:
  - A giving group on carbon 1 of the diene ends mostly next door to the pulling group, 1,2 on the ring.
  - A giving group on carbon 2 of the diene ends mostly straight across from it, 1,4 on the ring.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/which-end-meets-which/example
    title: Rich end to poor end
    q: "2-Ethoxybuta-1,3-diene, CH₂=C(OCH₂CH₃)−CH=CH₂, joins propenenitrile, CH₂=CH−C≡N. Where are the two groups on the ring of the main product?"
    steps:
    - do: A lone pair on O can move in and push the pair of 1=2 onto carbon 1. Carbon 1 is the rich tip.
      because: It is a lone pair next to a π bond, one of the arrow patterns of resonance.
    - do: The C≡N pulls the C=C pair toward itself, so the CH₂ end of propenenitrile is poor.
      because: One arrow moves the C=C pair toward the carbon of C≡N, and a second moves a π pair of the C≡N onto N. That leaves a + on the CH₂.
    - do: Join carbon 1 to that CH₂, and carbon 4 to the CH that holds C≡N.
      because: Rich meets poor, and the other two ends are left for each other.
    a: 'Straight across: 4-ethoxycyclohex-3-ene-1-carbonitrile'
    check: 'Walk around the ring from the carbon with OCH₂CH₃: carbon 1 (CH₂), then the CH₂ of propenenitrile, then the CH with C≡N. That is three steps, half of a ring of six.'
    visual:
      kind: smiles
      params:
        smiles: CCOC1=CCC(C#N)CC1
        formula: C9H13NO
        name: The main product
      caption: OCH₂CH₃ and C≡N sit on opposite corners of the ring.
```

## Common mistakes

```quarry-counter
- wrong: Two dienophiles close to a four-membered ring in the same way when they are warmed.
  why: With heat alone, a one-step closure works for a loop of six electrons, four from one partner and two from the other. Two C=C bonds bring four.
  right: Warmth joins a diene and a dienophile, 4 + 2 carbons. That is why the reaction is written [4+2].
- wrong: A cis dienophile gives a mixture of cis and trans products.
  why: A mixture would need a stage with one bond made and the other open, in which the C−C bond could turn. Both bonds form in one step.
  right: Cis gives cis only, and trans gives trans only.
```

## Tips

- Find the C=C in a cyclohexene. The bonds to cut are the ones two steps away from it, one on each side.
- Check with the formula: diene plus dienophile equals product, atom for atom.
- Buta-1,3-diene is a gas that burns readily and can cause cancer. Propenal, but-3-en-2-one and propenenitrile are poisons that evaporate easily and catch fire, and the first two burn eyes and lungs. Maleic anhydride burns skin and can cause asthma. Here they stay on paper.

## Reminders

```quarry-remind
- skill: Syn addition
  text: New bonds that form on one face leave cis groups cis. A Diels-Alder reaction is a syn addition to the dienophile.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/ladder/rung-1-can-it-react
  title: 'Rung 1: can it react?'
  q: Only one of these two dienes takes part in a Diels-Alder reaction. Which one, and why?
  visual:
    kind: smiles
    params:
      smiles: C1=CCCC=C1.C=C1CCCC=C1
    caption: Left, both C=C bonds are inside the ring. Right, one is inside the ring and one points out of it.
    given: true
  steps:
  - do: 'Left: the ring holds both C=C bonds on the same side of the single bond between them. That is s-cis.'
    because: The four carbons are neighbors in one small ring, so the row bends around it.
  - do: 'Right: the outer C=C points one way and the inner one the other way. That is s-trans, and the ring does not let it turn.'
    because: The single bond between them is part of the ring.
  a: The left one, cyclohexa-1,3-diene
  check: Its tips, carbons 1 and 4, face each other across the ring, close enough for the two carbons of a dienophile to reach both. On the right, one tip lies outside the ring, too far from the other.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/ladder/rung-2-trans-stays-trans
  title: 'Rung 2: trans stays trans'
  q: Buta-1,3-diene joins trans-but-2-enedinitrile, a C=C with one C≡N on each carbon, on opposite sides. Describe the product.
  steps:
  - do: 'Close the ring: a cyclohexene with a C≡N on each of the two carbons opposite the C=C.'
    because: Those two carbons came from the dienophile.
  - do: Draw one C≡N up and one down.
    because: They were trans on the C=C, and both bonds form in one step.
  - do: Both mirror-image forms appear in equal amounts.
    because: The diene can close on either face of the flat dienophile, with equal chance.
  a: trans-Cyclohex-4-ene-1,2-dicarbonitrile, as a racemic mixture
  check: 'Turn one form any way you like: it never falls on its mirror image, so there are two. The cis dinitrile, from the cis dienophile, has a mirror plane and is a single meso compound.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/ladder/rung-3-a-triple-bond-as-the-bar
  title: 'Rung 3: a triple bond as the bar'
  q: Buta-1,3-diene joins ethyl propynoate, HC≡C−CO₂CH₂CH₃. How many C=C bonds does the ring have, and where?
  steps:
  - do: The new σ bonds go to the two carbons of the C≡C.
    because: One of its two π bonds is used, and the other stays.
  - do: One C=C lies between carbons 2 and 3 of the diene. The other lies between the two carbons that were the C≡C.
    because: A triple bond that loses one π bond is a double bond.
  a: 'Two, opposite each other: ethyl cyclohexa-1,4-diene-1-carboxylate'
  check: C₄H₆ + C₅H₆O₂ = C₉H₁₂O₂. In the ring, a CH₂ stands on each side between the two double bonds.
  visual:
    kind: smiles
    params:
      smiles: CCOC(=O)C1=CCC=CC1
      formula: C9H12O2
      name: The product
    caption: Two C=C bonds face each other across the ring.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/ladder/rung-4-work-backward
  title: 'Rung 4: work backward'
  q: A cyclohexene has a CH₃ and a NO₂ on the two carbons opposite its C=C, trans to each other. Which diene and which dienophile make it?
  steps:
  - do: Call the C=C carbons 2 and 3. Their neighbors in the ring are 1 and 4, and the two carbons with groups are 5 and 6.
    because: The C=C of the product is always the middle of the old diene.
  - do: Cut the bonds 4 to 5 and 6 to 1. Put C=C bonds at 1=2, 3=4 and 5=6.
    because: This runs the three arrows backward.
  - do: 'Read off the pieces: CH₂=CH−CH=CH₂ and CH₃−CH=CH−NO₂. The second one must be trans.'
    because: The arrangement on the ring is the one the dienophile had.
  a: Buta-1,3-diene and trans-1-nitroprop-1-ene
  check: 'Run it forward. In the trans dienophile CH₃ and NO₂ are on opposite sides, and both bonds form at once, so they are trans on the ring, as in the target. The cis one would give the cis ring. The atoms add up: C₄H₆ + C₃H₅NO₂ = C₇H₁₁NO₂.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/flash/what-shape-must-the-diene-have
  q: What shape must the diene have in a Diels-Alder reaction?
  a: 's-cis: both C=C on the same side of the single bond between them.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/flash/where-is-the-c-c-of
  q: Where is the C=C of the ring after a Diels-Alder reaction?
  a: Between carbons 2 and 3 of the diene, where its single bond was.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/diels-alder-cycloaddition/flash/which-groups-make-a-good-dienophile
  q: Which groups make a good dienophile?
  a: Groups that pull electrons from its C=C, such as C=O, C≡N and NO₂.
```
