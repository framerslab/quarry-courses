---
id: faef51dd-fe7d-56da-b97c-dbce9d18a9e0
slug: overview
title: Substitution, elimination, additions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - sn2-and-sn1-substitution
  - nucleophiles-and-solvents
  - carbocation-stability-and-shifts
  - e2-e1-and-mechanism-choice
  - zaitsev-hofmann-and-e2-geometry
  - alkene-addition-mechanisms
  - oxymercuration-and-hydroboration
  - syn-and-anti-additions-and-ozonolysis
  - alkyne-acidity-and-additions
---

# Substitution, elimination, additions

## The story

This unit covers three kinds of change at carbon. In a substitution, one group takes the place of another. In an elimination, a group and a hydrogen leave and a double bond forms. In an addition, a double or triple bond opens and takes on new groups. The first five lessons follow a carbon that holds a leaving group, and choose among four paths by its class, the reagent and the solvent. The last four take up alkenes and alkynes, and ask of each reagent which carbon gets which group, and on which face.

## In picture-book words

```quarry-eli5
text: |-
  Think of a carbon atom as a person with four hands, each holding on to something. Now one of those partners, a bromine say, is ready to let go.

  A new partner can take the free hand. That is a substitution. Or a neighbor lets go of a hydrogen, and the two carbons use their free hands to hold each other twice. That is an elimination, and the double hold is a double bond.

  An addition runs the other way. Two carbons that hold each other twice let go of one hold, and each takes a new partner. The unit is about which of these happens, and which hand gets which partner.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Substitution
      - one group swaps
    - - Elimination
      - a C=C forms
    - - Addition
      - a C=C opens
  caption: Three kinds of change at carbon, in the order of the unit.
```

## The plan

```quarry-plan
know:
- 'SN2: one step, rate = k[RX][Nu], inverted. SN1: the leaving group goes first, rate = k[RX], both faces.'
- 'Strong base: E2. Weak base and good nucleophile: SN2. Neither: SN1 with E1. A primary carbon and a small strong base: mostly SN2.'
- 'Carbocations: tertiary, secondary, primary, methyl, steadiest first.'
- H⁺ adds to the carbon that leaves the steadier cation.
- Lindlar gives cis, sodium in ammonia gives trans.
rebuild:
- Markovnikov's rule. Draw both cations and keep the steadier one.
- What a solvent does. Ask whether it has a hydrogen on O or N that can cage a small negative ion.
- The product of E2 on a ring. Draw the chair, put the leaving group axial, and look for an axial H on each neighbor.
- The product of ozone. Rub out the C=C and write =O on each of its two carbons.
sheet:
- 'Protic (H on O or N): water, alcohols, acetic acid. Aprotic: acetone, DMSO, DMF, acetonitrile.'
- 'Small base: most groups on the C=C (Zaitsev). Bulky base: fewest (Hofmann).'
- 'Hg(OAc)₂ and H₂O, then NaBH₄: OH on the more substituted carbon, no shift. BH₃, then H₂O₂ and HO⁻: OH on the less substituted carbon, syn.'
- 'Br₂: anti. H₂ on Pd, OsO₄, RCO₃H: syn. O₃, then (CH₃)₂S: two C=O.'
- 'pKa: HBr −9, H₃O⁺ −1.7, HN₃ 4.7, HCN 9.2, water 15.7, terminal alkyne 25, ammonia 38.'
devices:
- The digit counts the particles in the slow step.
- 'Glove outside, bare hand inside: a bulky base takes the outer hydrogen.'
- 'The rich get richer: H goes where hydrogens already are.'
- 'Bromonium ions and epoxides open from the back: anti.'
```

## Refreshers

```quarry-refresh
id: organic-chemistry/substitution-elimination-and-additions/refresh/classify-the-carbon
title: Methyl, primary, secondary, tertiary
plain: Pick one carbon and count the other carbons joined to it. With none it is a methyl carbon, with one it is primary, with two secondary and with three tertiary. Hydrogens and halogens do not count. In this unit the carbon to pick is the one that holds the leaving group or the positive charge.
why: Plain carbon groups such as methyl and ethyl do two things to the carbon they are on. They take up room around it, and they lend it some of their electrons. Both effects grow with the count, so the count alone predicts a good deal.
steps:
- 'The problem: in CH₃−CH₂−CHCl−CH₃, classify the carbon that holds Cl.'
- 'Find it: it is the third carbon from the left.'
- 'List what it is joined to: Cl, H, the CH₂ on its left and the CH₃ on its right.'
- 'Count the carbons in that list: 2, so it is secondary.'
- 'Check: Cl + H + 2 carbons make 4 bonds, as carbon should have.'
tryit:
- id: organic-chemistry/substitution-elimination-and-additions/refresh/classify-the-carbon/try/classify-the-carbon-with-br-in
  q: Classify the carbon with Br in (CH₃)₃C−Br.
  a: Tertiary, because it is joined to three carbons.
- id: organic-chemistry/substitution-elimination-and-additions/refresh/classify-the-carbon/try/classify-the-carbon-with-br-ring
  q: Classify the carbon with Br in bromocyclohexane, a ring of six carbons with Br on one of them.
  a: Secondary. It is joined to its two neighbors in the ring, and to Br and H.
visual:
  kind: smiles
  params:
    smiles: CCC(Cl)C
    formula: C4H9Cl
    name: "2-Chlorobutane"
  caption: Two bonds run from the carbon with Cl to other carbons, so it is secondary.
counter:
- wrong: (CH₃)₂CH−CH₂−Br is secondary, because it is branched.
  why: The branch is on the next carbon. The carbon with Br is joined to one carbon.
  right: The carbon with Br is primary.
tips:
- Put a finger on the carbon that holds the leaving group before you count.
```

```quarry-refresh
id: organic-chemistry/substitution-elimination-and-additions/refresh/leaving-group-ability-from-pka
title: Judging a leaving group by pKa
plain: 'A leaving group goes off with both electrons of its bond, so it has to be stable with them. A weak base is. To see how weak a base is, look up its acid: the lower the pKa of the acid, the weaker the base. HBr has pKa about −9, so Br⁻ is a very weak base and leaves well. Water has pKa about 15.7, so HO⁻ is a strong base and does not leave by itself.'
why: 'An acid with a low pKa gives up its H⁺ readily, which means that the partner left behind is content with the pair of electrons. Leaving a carbon asks for the same thing. The pKa is a first guide: the strength of the bond to carbon and the solvent count as well.'
steps:
- 'The problem: rank Br⁻, H₂O and F⁻ as leaving groups.'
- 'Add an H⁺ to each to find its acid: HBr, H₃O⁺ and HF.'
- 'Write the pKa values: about −9, about −1.7 and 3.2.'
- 'The lowest pKa marks the best leaving group: Br⁻, then H₂O, then F⁻.'
- 'Check: HBr is a stronger acid than H₃O⁺, and H₃O⁺ is stronger than HF, so the bases get stronger in the order Br⁻, H₂O, F⁻.'
tryit:
- id: organic-chemistry/substitution-elimination-and-additions/refresh/leaving-group-ability-from-pka/try/rank-chloride-iodide-fluoride
  q: HI is a stronger acid than HCl, and HCl is stronger than HF. Rank Cl⁻, I⁻ and F⁻ as leaving groups.
  a: I⁻, Cl⁻, F⁻, best first. The stronger the acid, the weaker the base and the better it leaves.
- id: organic-chemistry/substitution-elimination-and-additions/refresh/leaving-group-ability-from-pka/try/why-acid-helps-oh-leave
  q: Why does the OH of an alcohol leave in strong acid, when it does not leave otherwise?
  a: The acid puts H⁺ on the oxygen, so what leaves is H₂O. Its acid, H₃O⁺, has pKa about −1.7. Without acid, HO⁻ would have to leave, and its acid, water, has pKa about 15.7.
visual:
  kind: value_rows
  params:
    headings:
    - Group
    - pKa
    - Leaves
    rows:
    - - Br⁻
      - −9
      - well
    - - H₂O
      - −1.7
      - well
    - - F⁻
      - "3.2"
      - badly
    - - HO⁻
      - "15.7"
      - not alone
    focus:
    - 1
  caption: Each pKa is that of the acid the group belongs to. The lower it is, the better the group leaves.
counter:
- wrong: F⁻ is the best leaving group of the halides, because fluorine attracts electrons most.
  why: The small F⁻ is the strongest base of the four halide ions, and the C−F bond is the strongest of the four bonds.
  right: I⁻ leaves best, then Br⁻, then Cl⁻. F⁻ comes last by a wide margin.
tips:
- Good leaving groups are weak bases. Add H⁺ in your head and look at the acid you get.
- This unit uses the scale of many organic chemistry books, with water at 15.7 and H₃O⁺ at −1.7. The unit on acids uses 14 and 0, and no comparison here comes out differently.
```

```quarry-refresh
id: organic-chemistry/substitution-elimination-and-additions/refresh/alkene-ez-nomenclature
title: Naming alkenes E and Z
plain: The two carbons of a C=C cannot turn against each other, so groups on them stay on their side. To name the shape, rank the two groups on each carbon by atomic number, as for R and S. If the higher-ranked group of one carbon and the higher-ranked group of the other are on the same side, the alkene is Z. If they are on opposite sides, it is E.
why: Cis and trans compare two like groups. An alkene with four different groups has no like pair to compare, so those words fail. Ranking needs no like pair. It works whenever each carbon of the C=C holds two different groups.
steps:
- 'The problem: in 2-bromobut-2-ene, CH₃−CBr=CH−CH₃, the Br and carbon 4 are on the same side. Is it E or Z?'
- 'Rank the groups on carbon 2: Br, then CH₃.'
- 'Rank the groups on carbon 3: CH₃, then H.'
- 'Compare the two higher ones, Br and the CH₃ on carbon 3: same side, so it is Z.'
- 'Check: the lower ones, the CH₃ on carbon 2 and the H on carbon 3, are then also on one side, the other one.'
tryit:
- id: organic-chemistry/substitution-elimination-and-additions/refresh/alkene-ez-nomenclature/try/trans-pent-2-ene
  q: Is trans-pent-2-ene E or Z?
  a: E. The higher-ranked groups are methyl on carbon 2 and ethyl on carbon 3, and in the trans form they are on opposite sides.
- id: organic-chemistry/substitution-elimination-and-additions/refresh/alkene-ez-nomenclature/try/two-methylbut-2-ene
  q: Is 2-methylbut-2-ene, (CH₃)₂C=CH−CH₃, E or Z?
  a: Neither. Carbon 2 holds two methyl groups, so its two sides are the same.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Rank
      - on each carbon
    - - Same side
      - Z
    - - Opposite sides
      - E
  caption: Rank the two groups on each carbon of the C=C, then compare the winners.
counter:
- wrong: Z always means cis.
  why: In 2-bromobut-2-ene with the Br opposite carbon 4, the two CH₃ groups are on the same side, so the chain is cis. The higher-ranked groups, Br and that CH₃, are on opposite sides.
  right: That alkene is cis along its chain and is named E. Rank the groups every time.
tips:
- 'A line to remember it by: Z is for ze zame zide, the same side.'
```

## Vocabulary

```quarry-vocab
- id: organic-chemistry/substitution-elimination-and-additions/term/leaving-group
  term: leaving group
  plain: The group that goes from a carbon in a substitution or an elimination, taking both electrons of its bond with it. Good ones are weak bases.
  like: A guest who takes the coat and the hat and goes.
  example: Br⁻ is the leaving group of bromoethane, CH₃CH₂−Br.
  visual:
    kind: note
    params:
      lines:
      - R−Br → R⁺ + Br⁻
      - Br⁻ keeps both electrons
    caption: 'The bond breaks unevenly: both electrons go with the leaving group.'
- id: organic-chemistry/substitution-elimination-and-additions/term/sn2-reaction
  term: SN2 reaction
  plain: A substitution in one step. The nucleophile comes in opposite the leaving group while it goes, and the arrangement at the carbon is inverted.
  like: Pushing onto a stool from one side while the sitter slides off the other.
  example: Azide ion turns (R)-2-iodopentane into (S)-2-azidopentane.
  visual:
    kind: note
    params:
      lines:
      - Nu⁻ + R−X → Nu−R + X⁻
      - one step
      - rate = k[RX][Nu]
    caption: Both partners are in the single step.
- id: organic-chemistry/substitution-elimination-and-additions/term/sn1-reaction
  term: SN1 reaction
  plain: A substitution in which the leaving group goes first and slowly. The nucleophile then joins the flat carbocation from either face.
  like: A seat that is empty for a moment before the next person sits down.
  example: "3-Chloro-3-methylheptane and water give 3-methylheptan-3-ol in both mirror-image forms."
  visual:
    kind: note
    params:
      lines:
      - R−X → R⁺ + X⁻   slow
      - R⁺ + Nu⁻ → R−Nu   fast
      - rate = k[RX]
    caption: The slow step holds RX alone, so the rate law does too.
- id: organic-chemistry/substitution-elimination-and-additions/term/polar-protic
  term: polar protic
  plain: Said of a polar solvent that has a hydrogen on O or N. It holds negative ions by hydrogen bonds.
  like: A crowd that hangs on to every newcomer's sleeves.
  example: Water, methanol and acetic acid.
  visual:
    kind: smiles
    params:
      smiles: CO
      formula: CH4O
      name: Methanol
    caption: Methanol has a hydrogen on oxygen, so it is protic.
- id: organic-chemistry/substitution-elimination-and-additions/term/polar-aprotic
  term: polar aprotic
  plain: Said of a polar solvent with no hydrogen on O or N. It leaves negative ions nearly bare.
  like: A room where nobody stops you on the way to the door.
  example: Acetone, DMSO, DMF and acetonitrile.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)C
      formula: C3H6O
      name: Acetone
    caption: All six hydrogens of acetone are on carbon, so it is aprotic.
- id: organic-chemistry/substitution-elimination-and-additions/term/carbocation
  term: carbocation
  plain: A carbon with three bonds, an empty orbital and a positive charge. It is flat, and carbon groups on it make it steadier.
  like: 'A chair with one leg short: neighbors help to hold it up.'
  example: (CH₃)₃C⁺, the tertiary cation left when 2-bromo-2-methylpropane loses Br⁻.
  visual:
    kind: smiles
    params:
      smiles: C[C+](C)C
      formula: C4H9+
      name: tert-Butyl cation
    caption: Three methyl groups surround the charged carbon.
- id: organic-chemistry/substitution-elimination-and-additions/term/1-2-shift
  term: "1,2-shift"
  plain: The move of a hydrogen or a carbon group, with its two bonding electrons, from the neighboring carbon to a carbocation. The charge moves to the carbon it left.
  like: Stepping from a wobbly stone to a firm one beside it.
  example: CH₃−CH⁺−CH(CH₃)₂ becomes CH₃−CH₂−C⁺(CH₃)₂.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Before
        - secondary C⁺
      - - H moves over
        - with 2 electrons
      - - After
        - tertiary C⁺
    caption: The group moves one carbon one way, and the charge one carbon the other way.
- id: organic-chemistry/substitution-elimination-and-additions/term/elimination
  term: elimination
  plain: A reaction in which a leaving group and a hydrogen on the neighboring carbon both go, and a double bond forms between the two carbons.
  like: Two neighbors drop what they hold and take each other's free hand.
  example: Bromocyclopentane and sodium ethoxide give cyclopentene.
  visual:
    kind: note
    params:
      lines:
      - H−C−C−X
      - loses H and X
      - C=C
    caption: H and X go from neighboring carbons.
- id: organic-chemistry/substitution-elimination-and-additions/term/e2-reaction
  term: E2 reaction
  plain: An elimination in one step. A strong base takes the hydrogen while the leaving group goes, and the two nearly always point opposite ways.
  like: Pulling a cloth from one side while the plate slides off the other.
  example: "1-Bromohexane and tert-butoxide give hex-1-ene."
  visual:
    kind: note
    params:
      lines:
      - base + H−C−C−X
      - one step
      - rate = k[RX][base]
    caption: The base and RX are both in the single step.
- id: organic-chemistry/substitution-elimination-and-additions/term/e1-reaction
  term: E1 reaction
  plain: An elimination in two steps. The leaving group goes first and slowly, and a weak base then takes a hydrogen from a carbon beside the charge.
  like: The guest has gone before anyone clears the table.
  example: "3-Chloro-3-ethylpentane in ethanol gives some 3-ethylpent-2-ene."
  visual:
    kind: note
    params:
      lines:
      - R−X → R⁺ + X⁻   slow
      - R⁺ − H⁺ → C=C   fast
      - rate = k[RX]
    caption: E1 has the slow step of SN1, so it has the same rate law.
- id: organic-chemistry/substitution-elimination-and-additions/term/zaitsev-rule
  term: Zaitsev's rule
  pronunciation: ZYT-sef
  plain: When an elimination can give several alkenes, a small base mostly gives the one with the most carbon groups on its double bond.
  like: Given the choice, water settles in the lowest hollow.
  example: "2-Bromo-2-methylpentane and ethoxide give mostly 2-methylpent-2-ene."
  visual:
    kind: smiles
    params:
      smiles: CC(C)=CCC
      formula: C6H12
      name: "2-Methylpent-2-ene"
    caption: Three carbon groups sit on this double bond.
- id: organic-chemistry/substitution-elimination-and-additions/term/hofmann-product
  term: Hofmann product
  plain: The alkene with the fewest carbon groups on its double bond, the main one when a bulky base takes an outer hydrogen.
  like: A hand in a thick glove picks from the outside of the bush.
  example: "2-Bromo-2-methylpentane and tert-butoxide give mostly 2-methylpent-1-ene."
  visual:
    kind: smiles
    params:
      smiles: C=C(C)CCC
      formula: C6H12
      name: "2-Methylpent-1-ene"
    caption: Two carbon groups sit on this double bond.
- id: organic-chemistry/substitution-elimination-and-additions/term/anti-periplanar
  term: anti-periplanar
  pronunciation: AN-tee PAIR-ih-PLAY-ner
  plain: In one plane and pointing opposite ways along the bond between two carbons. H and the leaving group sit like this in nearly every E2 reaction.
  like: Clock hands at twelve and at six.
  example: 'On a cyclohexane ring: H and X on neighboring carbons, both axial, one up and one down.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - X, in front
        - "12 o'clock"
      - - H, behind
        - "6 o'clock"
    caption: The view along the bond between the two carbons.
- id: organic-chemistry/substitution-elimination-and-additions/term/markovnikov-rule
  term: Markovnikov's rule
  pronunciation: mar-KOV-nih-kof
  plain: When HX adds to an alkene through a carbocation, H goes to the carbon that leaves the steadier cation, and X joins the charged carbon.
  like: 'The rich get richer: H goes where hydrogens already are.'
  example: HBr and propene give 2-bromopropane.
  visual:
    kind: smiles
    params:
      smiles: CC(Br)C
      formula: C3H7Br
      name: "2-Bromopropane"
    caption: Br is on the middle carbon, where the charge was.
- id: organic-chemistry/substitution-elimination-and-additions/term/oxymercuration
  term: oxymercuration
  plain: A route from an alkene to an alcohol through a bridged mercury ion. OH ends on the more substituted carbon, and nothing shifts.
  like: A saddle across both carbons keeps them in place.
  example: "3-Methylbut-1-ene gives 3-methylbutan-2-ol."
  visual:
    kind: note
    params:
      lines:
      - "1. Hg(OAc)₂, H₂O"
      - "2. NaBH₄"
      - 'OH: more groups, no shift'
    caption: The second step puts H where mercury was.
- id: organic-chemistry/substitution-elimination-and-additions/term/hydroboration
  term: hydroboration
  plain: The addition of boron and hydrogen to one face of an alkene in one step, boron on the less crowded carbon. Oxidation then puts OH in boron's place.
  like: Boron keeps a seat for oxygen.
  example: Pent-1-ene gives pentan-1-ol.
  visual:
    kind: note
    params:
      lines:
      - "1. BH₃"
      - "2. H₂O₂, HO⁻"
      - 'OH: fewer groups, syn'
    caption: Boron joins first, and OH replaces it.
- id: organic-chemistry/substitution-elimination-and-additions/term/syn-addition
  term: syn addition
  plain: An addition in which both new groups join the same face of the double bond.
  like: Two stickers on the same side of a sheet of paper.
  example: H₂ on palladium, and OsO₄.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Carbon 1
        - new group up
      - - Carbon 2
        - new group up
    caption: On a ring, syn leaves the two new groups cis.
- id: organic-chemistry/substitution-elimination-and-additions/term/anti-addition
  term: anti addition
  plain: An addition in which the two new groups join opposite faces of the double bond.
  like: One sticker on the front of the paper and one on the back.
  example: Br₂ and cyclopentene give trans-1,2-dibromocyclopentane.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Carbon 1
        - new group up
      - - Carbon 2
        - new group down
    caption: On a ring, anti leaves the two new groups trans.
- id: organic-chemistry/substitution-elimination-and-additions/term/bromonium-ion
  term: bromonium ion
  plain: A three-membered ring of two carbons and a positively charged bromine, made when Br₂ meets an alkene. It covers one face.
  like: A bridge that blocks one side of the road.
  example: Bromide opens it from the other face, so Br₂ adds anti.
  visual:
    kind: smiles
    params:
      smiles: C1C[Br+]1
      formula: C2H4Br+
      name: Bromonium ion of ethene
    caption: Bromine is joined to both carbons of the old C=C.
- id: organic-chemistry/substitution-elimination-and-additions/term/epoxide
  term: epoxide
  plain: A three-membered ring of two carbons and one oxygen, made when a peroxy acid meets an alkene.
  like: A bent paper clip, ready to spring open.
  example: Water with a little acid opens it from the back, to a trans diol on a ring.
  visual:
    kind: smiles
    params:
      smiles: C1CO1
      formula: C2H4O
      name: Oxirane, the smallest epoxide
    caption: One oxygen is joined to both carbons.
- id: organic-chemistry/substitution-elimination-and-additions/term/ozonolysis
  term: ozonolysis
  pronunciation: oh-zoh-NOL-ih-sis
  plain: Cutting a C=C with ozone. With dimethyl sulfide afterward, each of its two carbons ends as a C=O.
  like: Cutting a string and tying a bead on each end.
  example: "2-Methylpent-2-ene gives propanone and propanal."
  visual:
    kind: note
    params:
      lines:
      - (CH₃)₂C=CH−CH₂−CH₃
      - "1. O₃   2. (CH₃)₂S"
      - (CH₃)₂C=O + O=CH−CH₂−CH₃
    caption: Three carbons on each piece, six in all.
- id: organic-chemistry/substitution-elimination-and-additions/term/terminal-alkyne
  term: terminal alkyne
  plain: An alkyne with its triple bond at the end of the chain, so that one of its carbons holds an H. That H has pKa about 25.
  like: The last link of a chain, with a loose end.
  example: Pent-1-yne, CH₃CH₂CH₂−C≡C−H.
  visual:
    kind: smiles
    params:
      smiles: CCCC#C
      formula: C5H8
      name: Pent-1-yne
    caption: The triple bond is at the end, and its last carbon holds the H.
- id: organic-chemistry/substitution-elimination-and-additions/term/acetylide-ion
  term: acetylide ion
  pronunciation: uh-SET-ih-lide
  plain: The negative ion left when a very strong base takes the H from a terminal alkyne. It joins methyl and primary halides by SN2.
  like: A connector that snaps on to the next piece.
  example: Pent-1-yne and NaNH₂, then bromoethane, give hept-3-yne.
  visual:
    kind: smiles
    params:
      smiles: CCCC#[C-]
      formula: C5H7-
      name: Ion of pent-1-yne
    caption: The end carbon holds the charge.
- id: organic-chemistry/substitution-elimination-and-additions/term/enol
  term: enol
  pronunciation: EE-nol
  plain: A molecule with an OH on a carbon of a C=C. It turns into a ketone or an aldehyde.
  like: A coin set on its edge.
  example: Water added to pent-1-yne gives an enol first, then pentan-2-one.
  visual:
    kind: smiles
    params:
      smiles: C=C(O)CCC
      formula: C5H10O
      name: Enol of pentan-2-one
    caption: The OH sits on a carbon of the C=C.
- id: organic-chemistry/substitution-elimination-and-additions/term/keto-enol-tautomerism
  term: keto-enol tautomerism
  pronunciation: KEE-toh EE-nol taw-TOM-er-iz-um
  plain: The quick change of an enol and its C=O form into each other, by moving one H and one double bond. Nearly all sits as C=O.
  like: A coin on its edge soon lies flat.
  example: CH₂=C(OH)−CH₂CH₂CH₃ turns into CH₃−CO−CH₂CH₂CH₃.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)CCC
      formula: C5H10O
      name: Pentan-2-one
    caption: The C=O form of the pair, with the same formula as the enol.
```
