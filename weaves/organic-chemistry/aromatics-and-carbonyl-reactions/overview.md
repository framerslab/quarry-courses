---
id: "7666b18a-644b-5460-8278-68aaf499819b"
slug: overview
title: Aromatics and carbonyl reactions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - additions-to-conjugated-dienes
  - diels-alder-cycloaddition
  - dienes-diels-alder-and-aromaticity
  - electrophilic-aromatic-substitution
  - eas-directing-groups-and-snar
  - nucleophilic-aromatic-substitution
  - aldehydes-and-ketones-additions
  - acetals-imines-and-enamines
  - carboxylic-acids-and-acyl-substitution
  - esters-amides-and-nitriles
---

# Aromatics and carbonyl reactions

## The story

This unit is about two places in molecules where electrons are shared unevenly or in an unusual way: rows of p orbitals, and the C=O group. It begins with dienes, which add in two places and close into rings. A row that closes on itself with the right number of electrons, as in benzene, is unusually stable, and the next lessons follow what that does to its reactions: groups on the ring are traded, and the groups already there decide where the next one goes. The last four lessons take up the C=O. A nucleophile joins its carbon, and what happens next depends on whether anything on that carbon can leave.

## In picture-book words

```quarry-eli5
text: |-
  Think of six people who stand in a circle, holding hands, and each wears a hat. The circle is steady, and nobody wants to let go for long. When a new hat comes along, one of them trades the old hat for it, and the circle stays. Benzene is such a circle. The people are its six carbon atoms, and the hats are its hydrogens.

  Now think of someone holding a bag with both hands. Offer them something, and they let go with one hand to take it. A carbon that holds an oxygen by two bonds does this when a newcomer arrives.

  Sometimes that is the end of the story. Sometimes one of the things the carbon held before drops off, and it grips the oxygen with both hands again. The unit is about telling these cases apart.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Benzene ring
      - trades an H
    - - Ketone C=O
      - opens and adds
    - - Ester C=O
      - adds, then drops
  caption: Three habits, in the order of the unit.
```

## The plan

```quarry-plan
know:
- 'HX and a conjugated diene: cold gives the faster product (1,2 as a rule), warm the more stable one (often 1,4).'
- 'Aromatic: a ring, a p orbital on every atom, flat, 4n + 2 electrons.'
- 'On benzene, NH₂, OH, OR and alkyl groups: faster, ortho and para. Halogens: slower, ortho and para. C=O, C≡N, NO₂: slower, meta.'
- 'R−MgBr, then H₃O⁺: methanal gives a primary alcohol, other aldehydes a secondary one, ketones a tertiary one.'
- 'Acid chloride, anhydride, ester, amide, carboxylate ion: fastest to slowest.'
rebuild:
- The diene and dienophile behind a cyclohexene. Call the C=C carbons 2 and 3, cut 4 to 5 and 6 to 1, and give the C=C bonds back.
- Where a group sends E⁺. Draw the cation for ortho, meta and para, and see whether the + reaches the carbon with the group.
- Imine or enamine. Count the hydrogens on N and ask where the last H⁺ can come from.
- Which group leaves a C=O carbon. Let H⁺ settle first, then put H⁺ on each candidate and compare the pKa values.
sheet:
- 'E⁺ from its reagents: Br₂ with FeBr₃; HNO₃ with H₂SO₄ gives NO₂⁺; SO₃ with H₂SO₄; R−CO−Cl with AlCl₃ gives R−C≡O⁺.'
- 'SNAr: NO₂ ortho or para to the halide, F fastest. Benzyne: NH₂⁻ and an H next to the halide, two places for the nucleophile.'
- 'An aldehyde or a ketone with 2 R−OH and acid: acetal. With R−NH₂: imine. With R₂NH and an H on the next carbon: enamine. With (C₆H₅)₃P=CH−R: alkene.'
- 'LiAlH₄: ester to two alcohols, amide to amine, nitrile to R−CH₂−NH₂. NaBH₄: aldehydes and ketones, not esters.'
- 'pKa: HCl −8, carboxylic acids 5, alcohols 16, ammonia 38, alkanes 50.'
devices:
- 'Ring, row, flat, count: the four tests for an aromatic ring, in order.'
- 'Lone pair on the first atom: ortho and para.'
- Add, then leave. A ketone has no group of its own that leaves.
- Acid makes and splits an ester. HO⁻ only splits it.
```

## Refreshers

```quarry-refresh
id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/counting-pi-electrons-in-rings
title: Is this lone pair part of the π row?
plain: Think of a row of tables pushed together, with one long cloth over all of them. In CH₂=CH−CH=CH₂ the p orbitals of four carbons stand side by side like that, and the electrons spread along them. Such a line is a π row. Each double bond in the line brings two. A lone pair at the end or in the middle of the line can belong to it or lie beside it, and the atom that owns the pair decides. If that atom has a double bond in the row already, its p orbital is taken, and the lone pair lies beside the row. If it has none, and the atom can lie flat with its neighbors, one lone pair moves into a p orbital and joins.
why: One atom offers one p orbital to a row, and one orbital holds two electrons at most. So an atom can put a double bond into the row or a lone pair, and never both.
steps:
- 'The problem: how many electrons are in the π row of CH₂=CH−NH₂, and how many in that of CH₂=NH?'
- 'CH₂=CH−NH₂: the C=C brings 2. The N has no double bond and stands next to one, so its lone pair joins and brings 2 more.'
- That row has 4 electrons over three atoms.
- 'CH₂=NH: the N is part of the double bond, which brings 2. Its lone pair lies beside the row and is not counted.'
- 'Check with the outer electrons: N brings 5. In CH₂=CH−NH₂ it puts 3 into its three single bonds, and the 2 left over are in the row. In CH₂=NH it puts 1 into the bond to H, 1 into the σ part of C=N and 1 into the π part, and the 2 left over lie beside the row.'
tryit:
- id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/counting-pi-electrons-in-rings/try/the-oxygen-of-an-ether-next
  q: In CH₂=CH−O−CH₃ the O has two lone pairs. How many electrons are in the π row?
  a: "4: two from the C=C and two from one lone pair. The second pair of the O lies beside the row."
- id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/counting-pi-electrons-in-rings/try/a-charge-at-the-end-of
  q: How many electrons are in the π row of CH₂=CH−CH₂⁺?
  a: "2. The carbon with the + charge offers an empty p orbital, so it belongs to the row and brings none."
visual:
  kind: smiles
  params:
    smiles: C=CN.C=N
    name: In the row, and beside it
  caption: Left, N has no double bond, so its lone pair joins the C=C. Right, N is in the double bond, so its pair stays out.
counter:
- wrong: An atom with two lone pairs brings four electrons to the row.
  why: Only one of its orbitals points the right way to overlap with the neighbors.
  right: One pair joins at most, so it brings two. If the atom already has a double bond in the row, its pairs bring none.
tips:
- Ask first whether the atom has a double bond in the row. If it has, forget its lone pair.
```

```quarry-refresh
id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/carbonyl-electrophilicity-factors
title: Finding the carbon that is poor in electrons
plain: 'A hungry cat looks for a full bowl, and an electron-poor carbon looks for a partner with a pair to share. That partner is a nucleophile. In propanone, CH₃−CO−CH₃, the poor carbon is the middle one. Crowding can keep a partner away, so being poor is a first sign of where it may join, not the whole story. Two signs point to a poor carbon. It is bonded to an atom that draws electrons, such as O, N or a halogen. And a resonance structure with a + on it can be drawn. For a C=O both signs agree: the oxygen draws on both bonds, and the π pair can be moved onto it, which leaves C⁺−O⁻. Where an O or N feeds a lone pair into a C=C, the second sign decides.'
why: 'That second drawing is a small part of the real molecule, because the carbon lacks an octet in it. It is still a true hint: the real carbon has a part of that charge. If a C=C stands next to the C=O, the charge can be passed along, and a second carbon turns out to be poor as well.'
steps:
- 'The problem: find the two poor carbons of propenal, CH₂=CH−CHO.'
- 'Move the π pair of the C=O onto the oxygen: CH₂=CH−CH⁺−O⁻. The C=O carbon is the first poor one.'
- 'The + now stands next to a C=C, so that pair moves over: ⁺CH₂−CH=CH−O⁻. The CH₂ at the end is the second.'
- The CH in the middle never has the +.
- Check with the outer electrons. In the last drawing the CH₂ at the end has three bonds and no pair. That is 3 electrons and not the 4 of carbon, so it is +1. The O has one bond and three pairs, 7 and not 6, so it is −1.
tryit:
- id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/carbonyl-electrophilicity-factors/try/the-poor-carbon-of-a-nitrile
  q: Which carbon of CH₃−C≡N is poor in electrons?
  a: The one joined to N. A π pair can move onto the N, which leaves CH₃−C⁺=N⁻.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/carbonyl-electrophilicity-factors/try/a-lone-pair-that-pushes
  q: In CH₂=CH−O−CH₃, is the CH₂ at the end rich or poor?
  a: 'Rich. A lone pair on O can move in to make C=O⁺, a drawing in which every C and O has its octet, and the C=C pair moves out onto the CH₂: ⁻CH₂−CH=O⁺−CH₃.'
visual:
  kind: smiles
  params:
    smiles: C=CC=O.C=C[CH+][O-].[CH2+]C=C[O-]
    name: Propenal, drawn three ways
  caption: The + visits the C=O carbon and the far end of the C=C. Those two carbons are poor.
counter:
- wrong: The oxygen of a C=O is where a nucleophile attacks, because it is the reactive atom.
  why: Oxygen holds the extra share of electrons. Two partners that are both rich in electrons push each other away.
  right: The nucleophile goes to the carbon. H⁺ goes to the oxygen.
tips:
- Push electrons toward the O or N, and see which carbons are left with the +.
```

```quarry-refresh
id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/which-way-h-moves
title: Which way H⁺ moves, and how far
plain: 'Two people pull on one rope, and the stronger one ends up with it. HO⁻ and CH₃−CO₂⁻ both pull on an H⁺, and HO⁻ gets it. H⁺ ends up mostly with the stronger base, and the pKa values tell you which that is. Find the acid that gives H⁺ and the acid that would form. If the acid that forms has the higher pKa, the move goes forward. The gap between the two numbers tells you how far: each unit is a factor of ten.'
why: A high pKa means an acid that holds on to its H⁺. So H⁺ settles in the acid with the higher pKa, and the constant for the move is 10 to the power of the gap.
steps:
- 'The problem: the ion NH₂⁻ is put into ethanol. Does it take H⁺ from the alcohol, and how completely?'
- The acid that gives H⁺ is ethanol, pKa 16. The acid that would form is NH₃, pKa 38.
- The one that forms has the higher pKa, so the move goes forward.
- On the scale of these pKa values the constant is 10^{38 − 16} = 10²². In ethanol itself the number would differ, and the direction would not.
- 'Check the other way: ethoxide taking H⁺ from ammonia has 10^{16 − 38} = 10⁻²², which is as good as never.'
tryit:
- id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/which-way-h-moves/try/hydroxide-and-an-acid
  q: HO⁻ meets a carboxylic acid with pKa 5. Water counts here as an acid of pKa 14. What is the constant for the transfer?
  a: "10^{14 − 5} = 10⁹, so it runs almost to the end."
- id: organic-chemistry/aromatics-and-carbonyl-reactions/refresh/which-way-h-moves/try/hydroxide-and-an-alkyne
  q: Can HO⁻ take H⁺ from a terminal alkyne, pKa 25, to any useful extent?
  a: No. The constant is 10^{14 − 25} = 10^{−11}. A stronger base, such as NH₂⁻, is needed.
visual:
  kind: value_rows
  params:
    headings:
    - Acid
    - pKa
    - Its base
    rows:
    - - R−CO₂H
      - "5"
      - R−CO₂⁻
    - - R−OH
      - "16"
      - R−O⁻
    - - NH₃
      - "38"
      - NH₂⁻
    - - R−H
      - "50"
      - R⁻
    focus:
    - 4
  caption: Lower in the table, the acid is weaker and its base is stronger. A base takes H⁺ from any acid above its own.
counter:
- wrong: R−MgBr and an alcohol can wait side by side until a ketone is added.
  why: R−MgBr acts as R⁻, the base of the acid R−H, pKa about 50, and the alcohol has 16. So the transfer runs to the end, and it is fast.
  right: The alcohol uses up the R−MgBr before the ketone arrives.
tips:
- 'Subtract in this order: the pKa of the acid that forms, less the pKa of the acid used up.'
```

## Vocabulary

```quarry-vocab
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/1-2-product
  term: "1,2-product"
  plain: What forms when H and X join two neighboring carbons of a conjugated diene, carbon 1 and carbon 2 of its row.
  like: Two people who take seats side by side.
  example: "3-Bromobut-1-ene, from HBr and buta-1,3-diene."
  visual:
    kind: smiles
    params:
      smiles: CC(Br)C=C
      formula: C4H7Br
      name: "3-Bromobut-1-ene"
    caption: Br is on carbon 2 of the old diene, and the C=C is at the end.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/1-4-product
  term: "1,4-product"
  plain: What forms when H and X join the two ends of a conjugated diene, carbon 1 and carbon 4 of its row. The new C=C lies between carbons 2 and 3.
  like: Two people who take the end seats of a row of four.
  example: "1-Bromobut-2-ene, from HBr and buta-1,3-diene."
  visual:
    kind: smiles
    params:
      smiles: CC=CCBr
      formula: C4H7Br
      name: "1-Bromobut-2-ene"
    caption: Br is on carbon 4 of the old diene, and the C=C is in the middle.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/kinetic-control
  term: kinetic control
  plain: The case in which the product that forms fastest is the main one, because the reaction does not run back.
  like: First come, first served.
  example: HBr and buta-1,3-diene in the cold give mostly the 1,2-product.
  visual:
    kind: note
    params:
      lines:
      - cold, one way
      - the faster product leads
    caption: The lower climb decides.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/thermodynamic-control
  term: thermodynamic control
  plain: The case in which the most stable product is the main one, because the reaction runs both ways and comes to equilibrium.
  like: Shake a box of stones, and they settle in the lowest places.
  example: HBr and buta-1,3-diene kept warm give mostly the 1,4-product.
  visual:
    kind: note
    params:
      lines:
      - warm, both ways
      - the more stable product leads
    caption: The deeper valley decides.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/allylic-cation
  term: allylic cation
  plain: A carbocation whose charge sits next to a C=C. The carbon with the charge and the far end of the C=C share it.
  like: A load carried by two people at the ends of a pole.
  example: CH₃−CH⁺−CH=CH₂, left when H⁺ joins buta-1,3-diene.
  visual:
    kind: smiles
    params:
      smiles: C[CH+]C=C
      formula: C4H7+
      name: An allylic cation
    caption: One arrow moves the C=C over and the + to the other end.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/diels-alder-reaction
  term: Diels-Alder reaction
  pronunciation: DEELZ AL-der
  plain: A reaction in which a conjugated diene and a dienophile close to a ring of six in one step, with two new σ bonds and one C=C.
  like: A bar fixed across the open end of a horseshoe.
  example: Buta-1,3-diene and but-3-en-2-one give a cyclohexene that holds CO−CH₃.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)C1CCC=CC1
      formula: C8H12O
      name: A Diels-Alder product
    caption: The C=C of the ring lies across from the two carbons of the dienophile.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/dienophile
  term: dienophile
  pronunciation: dy-EE-nuh-file
  plain: 'The partner of the diene in a Diels-Alder reaction: a C=C or C≡C, best with a group on it that pulls electrons.'
  like: The bar that closes the horseshoe.
  example: Propenenitrile, CH₂=CH−C≡N.
  visual:
    kind: smiles
    params:
      smiles: C=CC#N
      formula: C3H3N
      name: Propenenitrile
    caption: The C≡N pulls electrons from the C=C next to it.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/s-cis
  term: s-cis
  pronunciation: ESS-siss
  plain: The shape of a conjugated diene in which both C=C lie on the same side of the single bond between them. The letter s stands for that single bond.
  like: A horseshoe, with both tips pointing the same way.
  example: Cyclopenta-1,3-diene is held s-cis by its ring.
  visual:
    kind: smiles
    params:
      smiles: C1=CCC=C1
      formula: C5H6
      name: Cyclopenta-1,3-diene
    caption: The ring keeps both C=C on one side of the single bond between them.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/endo
  term: endo
  plain: 'In the bridged product of cyclopenta-1,3-diene: a group that sits under the C=C, on the side away from the CH₂ bridge. For a C=O or a C≡N it is the main product as a rule.'
  like: Tucked under the roof.
  example: Both C=O groups in the main product of cyclopenta-1,3-diene and maleic anhydride.
  visual:
    kind: note
    params:
      lines:
      - CH₂ bridge above
      - C=C on one side
      - 'endo: under the C=C'
    caption: Endo is the inner place, away from the bridge.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/exo
  term: exo
  plain: 'In the same bridged product: a group that points to the side of the CH₂ bridge. For a C=O or a C≡N it is the more stable place as a rule, and it forms more slowly.'
  like: Out on the open side of the house.
  example: Heated long enough for the reaction to run back, an endo product can turn into the exo one.
  visual:
    kind: note
    params:
      lines:
      - CH₂ bridge above
      - 'exo: on its side'
      - less crowded
    caption: Exo is the outer place, on the side of the bridge.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/aromaticity
  term: aromatic
  plain: Said of a flat ring with a p orbital on every atom and 4n + 2 electrons in them. Such a ring is much more stable than its double bonds suggest.
  like: A line of people who close into a circle, so that no hand is left free.
  example: Benzene, with 6 electrons, and naphthalene, with 10.
  visual:
    kind: smiles
    params:
      smiles: c1ccccc1
      formula: C6H6
      name: Benzene
    caption: Six carbons, six p orbitals, six electrons.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/huckels-rule
  term: Hückel's rule
  pronunciation: HEW-kul
  plain: 'A flat ring with a p orbital on every atom is aromatic if those orbitals hold 4n + 2 electrons: 2, 6, 10, 14 and so on.'
  like: Shelves that are calm only when each one in use is full.
  example: C₅H₅⁻ has 2 · 2 + 2 = 6 electrons, so it is aromatic.
  visual:
    kind: note
    params:
      lines:
      - "4n + 2"
      - n = 0, 1, 2, 3
      - "2, 6, 10, 14"
    caption: The letter n counts the pairs of levels that are full. It is not a number of atoms.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/antiaromatic
  term: antiaromatic
  plain: Said of a flat ring with a p orbital on every atom and 4n electrons in them. It is less stable than an open row, and rings avoid it.
  like: A shelf left half full, so that everything on it slides.
  example: Cyclobutadiene, C₄H₄, with 4 electrons.
  visual:
    kind: smiles
    params:
      smiles: C1=CC=C1
      formula: C4H4
      name: Cyclobutadiene
    caption: 'Two C=C in a ring of four: 4 electrons.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/nonaromatic
  term: nonaromatic
  plain: Said of a molecule with no closed, flat loop of p orbitals. It gets no extra stability from a loop, whatever its count of electrons.
  like: A circle of dancers with one place empty.
  example: Cyclohepta-1,3,5-triene, whose CH₂ breaks the loop.
  visual:
    kind: smiles
    params:
      smiles: C1=CC=CCC=C1
      formula: C7H8
      name: Cyclohepta-1,3,5-triene
    caption: One corner is a CH₂ without a p orbital.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/electrophilic-aromatic-substitution
  term: electrophilic aromatic substitution
  plain: The trade of a hydrogen on an aromatic ring for an electrophile, in two steps. The ring opens its loop to bond with E⁺ and gets it back by losing H⁺.
  like: A newcomer squeezes in at the round table, and then one guest gets up.
  example: Benzene, HNO₃ and H₂SO₄ give nitrobenzene.
  visual:
    kind: smiles
    params:
      smiles: '[O-][N+](=O)c1ccccc1'
      formula: C6H5NO2
      name: Nitrobenzene
    caption: NO₂ has taken the place of one H.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/arenium-ion
  term: arenium ion
  pronunciation: uh-REE-nee-um
  plain: The cation halfway through an EAS. One ring carbon is sp³ and holds both E and H, and three others share the + charge.
  like: The moment when two guests stand at one seat.
  example: C₆H₆Br⁺, on the way from benzene to bromobenzene.
  visual:
    kind: smiles
    params:
      smiles: BrC1C=C[CH+]C=C1
      formula: C6H6Br+
      name: One drawing of an arenium ion
    caption: Here the + is straight across from the carbon with Br and H.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/ortho
  term: ortho
  plain: 'On a benzene ring: next to the group you count from. There are two such places, carbons 2 and 6.'
  like: The seats on your left and right at a round table for six.
  example: "1-Chloro-2-nitrobenzene."
  visual:
    kind: smiles
    params:
      smiles: Clc1ccccc1[N+](=O)[O-]
      formula: C6H4ClNO2
      name: "1-Chloro-2-nitrobenzene"
    caption: The two groups are neighbors.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/meta
  term: meta
  plain: 'On a benzene ring: two steps from the group you count from. There are two such places, carbons 3 and 5.'
  like: One seat past your neighbor.
  example: "1-Chloro-3-nitrobenzene."
  visual:
    kind: smiles
    params:
      smiles: Clc1cccc([N+](=O)[O-])c1
      formula: C6H4ClNO2
      name: "1-Chloro-3-nitrobenzene"
    caption: One carbon with an H stands between the two groups.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/para
  term: para
  plain: 'On a benzene ring: straight across from the group you count from. There is one such place, carbon 4.'
  like: The guest who faces you across the table.
  example: "1-Chloro-4-nitrobenzene."
  visual:
    kind: smiles
    params:
      smiles: Clc1ccc([N+](=O)[O-])cc1
      formula: C6H4ClNO2
      name: "1-Chloro-4-nitrobenzene"
    caption: The two groups are on opposite corners.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/snar
  term: SNAr
  pronunciation: ESS EN AY AR
  plain: A swap of a halide on an aromatic ring for a nucleophile, which adds first and lets the halide leave second. A strong puller ortho or para to the halide makes it possible.
  like: The newcomer squeezes in before the old guest gets up.
  example: "1-Fluoro-4-nitrobenzene and CH₃O⁻ give 1-methoxy-4-nitrobenzene."
  visual:
    kind: smiles
    params:
      smiles: COc1ccc([N+](=O)[O-])cc1
      formula: C7H7NO3
      name: "1-Methoxy-4-nitrobenzene"
    caption: OCH₃ stands where the halide was, straight across from NO₂.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/benzyne
  term: benzyne
  pronunciation: BEN-zine
  plain: A benzene ring that has lost H⁺ and a halide from neighboring carbons, so that they share a strained third bond. A nucleophile adds to either of them.
  like: A bridge with no memory of which bank it was built from.
  example: Made from chlorobenzene by NaNH₂, and gone a moment later.
  visual:
    kind: smiles
    params:
      smiles: C1=CC=CC#C1
      formula: C6H4
      name: Benzyne
    caption: 'C₆H₄: two hydrogens fewer than benzene.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/nucleophilic-addition
  term: nucleophilic addition
  plain: A nucleophile joins the carbon of a C=O, and the π pair goes to the oxygen. H⁺ then makes an OH. Nothing leaves.
  like: Letting go of a suitcase with one hand to shake another.
  example: Propanal and CH₃−MgBr, then H₃O⁺, give butan-2-ol.
  visual:
    kind: note
    params:
      lines:
      - Nu⁻ + C=O → Nu−C−O⁻
      - then H⁺
      - Nu−C−OH
    caption: 'Two events: the nucleophile joins, and then H⁺ does.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/grignard-reagent
  term: Grignard reagent
  pronunciation: green-YARD
  plain: R−MgX, made from a halide R−X and magnesium in dry ether. X is Cl, Br or I, and this unit writes R−MgBr. Its carbon is a strong nucleophile and a very strong base.
  like: 'A magnet turned around: the carbon now attacks.'
  example: CH₃CH₂−MgBr adds an ethyl group to a ketone.
  visual:
    kind: note
    params:
      lines:
      - R−Br + Mg → R−MgBr
      - in dry ether
    caption: The carbon next to magnesium is rich in electrons.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/cyanohydrin
  term: cyanohydrin
  pronunciation: sy-AN-oh-HY-drin
  plain: A molecule with an OH and a C≡N on the same carbon, made from an aldehyde or a ketone and HCN with some CN⁻.
  like: Two hooks on one peg.
  example: "2-Hydroxybutanenitrile, from propanal."
  visual:
    kind: smiles
    params:
      smiles: CCC(O)C#N
      formula: C4H7NO
      name: "2-Hydroxybutanenitrile"
    caption: The carbon with OH was the C=O carbon.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/wittig-reaction
  term: Wittig reaction
  pronunciation: VIT-ikh
  plain: A reaction that turns a C=O into a C=C in the same place. The carbon comes from a phosphorus ylide, and phosphorus takes the oxygen away.
  like: Changing the end of a tool and keeping the handle.
  example: Cyclopentanone and (C₆H₅)₃P=CH₂ give methylidenecyclopentane.
  visual:
    kind: smiles
    params:
      smiles: C=C1CCCC1
      formula: C6H10
      name: Methylidenecyclopentane
    caption: CH₂ stands where the oxygen of the ketone was.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/ylide
  term: ylide
  pronunciation: ILL-id
  plain: A carbon with a − charge joined to an atom with a + charge, here phosphorus. The carbon is a nucleophile.
  like: A pair of magnets joined at opposite poles.
  example: (C₆H₅)₃P=CH₂, made from bromomethane, a deadly poison that evaporates, and triphenylphosphine, then a strong base.
  visual:
    kind: note
    params:
      lines:
      - (C₆H₅)₃P⁺−CH₂⁻
      - also written
      - (C₆H₅)₃P=CH₂
    caption: Two ways to write one ylide.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/acetal
  term: acetal
  pronunciation: ASS-ih-tal
  plain: A carbon with two OR groups where a C=O used to be. It forms from an aldehyde or a ketone and an alcohol with acid, and lasts in base.
  like: A cap on a pen.
  example: "1,1-Dimethoxypropane, from propanal and methanol."
  visual:
    kind: smiles
    params:
      smiles: CCC(OC)OC
      formula: C5H12O2
      name: "1,1-Dimethoxypropane"
    caption: One carbon holds both oxygens. That is where the C=O was.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/hemiacetal
  term: hemiacetal
  pronunciation: HEM-ee-ASS-ih-tal
  plain: A carbon that holds one OH and one OR, halfway between a C=O and an acetal. Hemi means half.
  like: A coat with one arm in.
  example: The ring form of 5-hydroxypentanal, and that of glucose.
  visual:
    kind: smiles
    params:
      smiles: OC1CCCCO1
      formula: C5H10O2
      name: Ring form of 5-hydroxypentanal
    caption: The carbon with OH also holds the oxygen of the ring.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/imine
  term: imine
  pronunciation: IM-een
  plain: A molecule with a C=N, made from an aldehyde or a ketone and an amine with two hydrogens on N. Water leaves.
  like: The C=O with a new partner in the oxygen's seat.
  example: Cyclohexanone and methylamine give C₆H₁₀=N−CH₃.
  visual:
    kind: smiles
    params:
      smiles: CN=C1CCCCC1
      formula: C7H13N
      name: Imine of cyclohexanone
    caption: N has a double bond to the old C=O carbon.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/enamine
  term: enamine
  pronunciation: EE-nuh-meen
  plain: A molecule with N on a carbon of a C=C. It is made from an amine with one hydrogen on N and an aldehyde or a ketone that has an H on the carbon next to its C=O. Water leaves.
  like: An alkene and an amine that share a carbon.
  example: Pentan-3-one and pyrrolidine give CH₃−CH=C(CH₂CH₃)−N(CH₂)₄.
  visual:
    kind: smiles
    params:
      smiles: CC=C(CC)N1CCCC1
      formula: C9H17N
      name: Enamine of pentan-3-one
    caption: N has three single bonds, and the C=C runs to the next carbon.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/protecting-group
  term: protecting group
  plain: A group put on for a while so that a reagent leaves one part of a molecule alone. It is taken off afterward.
  like: Tape over the window frame while you paint the wall.
  example: An acetal over an aldehyde while a Grignard reagent is made elsewhere in the molecule.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Cap on
        - C=O → acetal
      - - Cap off
        - acetal → C=O
    caption: The work on the rest of the molecule is done between the two.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/carboxylic-acid-derivative
  term: carboxylic acid derivative
  plain: 'A compound whose C=O carbon also holds a group that can leave: an acid chloride, an anhydride, an ester or an amide. Water turns each into the acid or its ion, the slow ones only with acid or base and heat.'
  like: One lamp with four different shades.
  example: Ethanoyl chloride, CH₃−CO−Cl.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)Cl
      formula: C2H3ClO
      name: Ethanoyl chloride
    caption: The C=O carbon holds a CH₃ and a Cl. Only the Cl can leave.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/nucleophilic-acyl-substitution
  term: nucleophilic acyl substitution
  pronunciation: NEW-klee-oh-FIL-ik AY-sil
  plain: A swap at a C=O carbon in two steps. The nucleophile adds, and then the leaving group goes and the C=O closes again.
  like: A fourth person squeezes into an elevator for three, and another steps out.
  example: Butanoyl chloride and methanol give methyl butanoate.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - C=O with L
        - "3 groups"
      - - Nu adds
        - "4 groups"
      - - L leaves
        - "3 groups, C=O"
    caption: Add, then leave.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/amide
  term: amide
  pronunciation: AM-ide
  plain: A C=O with a nitrogen on its carbon. N shares its lone pair with the C=O, which makes the group flat and slow to react.
  like: 'A hinge that has been welded: it hardly turns.'
  example: N-Methylbenzamide, and the links that join one amino acid to the next along the chain of a protein.
  visual:
    kind: smiles
    params:
      smiles: CNC(=O)c1ccccc1
      formula: C8H9NO
      name: N-Methylbenzamide
    caption: N sits beside the C=O.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/fischer-esterification
  term: Fischer esterification
  plain: Making an ester from a carboxylic acid and an alcohol with strong acid as catalyst. It is an equilibrium, so extra alcohol helps.
  like: A two-way street with more cars sent in from one end.
  example: Ethanoic acid and a large excess of ethanol give mostly ethyl ethanoate.
  visual:
    kind: note
    params:
      lines:
      - R−CO₂H + R′−OH
      - ⇌  (H⁺)
      - R−CO₂R′ + H₂O
    caption: Water comes out, and taking it away also helps.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/term/saponification
  term: saponification
  pronunciation: suh-PON-ih-fih-KAY-shun
  plain: Splitting an ester with a base in water. It gives a carboxylate ion and an alcohol, and does not run back.
  like: A one-way street.
  example: Fat and NaOH give soap, the sodium salts of long-chain acids.
  visual:
    kind: note
    params:
      lines:
      - R−CO₂R′ + HO⁻
      - →
      - R−CO₂⁻ + R′−OH
    caption: One HO⁻ is used up for each ester group.
```
