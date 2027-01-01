---
id: "2199c86c-186d-57ed-8a4e-c92f4c665ef1"
slug: practice
title: 'Aromatics and carbonyl reactions: practice'
version: "1.0.0"
contentType: exercise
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
---

# Aromatics and carbonyl reactions: practice

## Worked examples

```quarry-examples
- id: organic-chemistry/aromatics-and-carbonyl-reactions/example/two-para-directors-placed-meta
  title: Two ortho, para directors placed meta
  q: Plan a route from benzene to 1-bromo-3-butylbenzene. Both groups send the next one to ortho and para, and here they stand meta.
  steps:
  - do: 'Put the four carbons on as an acyl group: CH₃CH₂CH₂−CO−Cl and AlCl₃.'
    because: A C=O on the ring directs to meta, and an acyl group does not shift.
  - do: 'Br₂ and FeBr₃: Br goes on meta to the C=O.'
    because: The puller is the only group on the ring, so it decides.
  - do: Reduce the C=O to CH₂ with zinc amalgam and HCl.
    because: CO−CH₂CH₂CH₃ becomes CH₂CH₂CH₂CH₃, the butyl group. Mercury is a poison, one more reason why this route is for paper.
  a: "1. CH₃CH₂CH₂−CO−Cl, AlCl₃\n2. Br₂, FeBr₃\n3. Zn(Hg), HCl"
  check: 'Change the order and it fails. If the C=O is reduced before the bromine comes, the butyl group sends Br to ortho and para. The product is C₁₀H₁₃Br: 6 + 4 carbons.'
  visual:
    kind: smiles
    params:
      smiles: CCCC(=O)c1cccc(Br)c1.CCCCc1cccc(Br)c1
      name: After step 2, and at the end
    caption: Left, the C=O that put Br at meta. Right, the same carbon as CH₂.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/example/a-ring-with-an-arm
  title: A ring with an arm
  q: Plan two steps from molecules of four carbons or fewer to cyclohex-3-en-1-ylmethanol, a cyclohexene with a CH₂−OH group across from its C=C.
  visual:
    kind: smiles
    params:
      smiles: OCC1CCC=CC1
      formula: C7H12O
      name: The target
    caption: A ring of six with one C=C and one CH₂−OH.
    given: true
  steps:
  - do: 'See the cyclohexene and think of a Diels-Alder reaction. Cut the ring: buta-1,3-diene, and a two-carbon partner that holds the arm.'
    because: The C=C carbons are 2 and 3 of the old diene, and the arm sits on the dienophile's side.
  - do: Do not use CH₂=CH−CH₂−OH as the partner. Use propenal, CH₂=CH−CHO.
    because: A dienophile wants a puller on its C=C. A C=O is one, and CH₂−OH is not. Propenal is a strong poison, and butadiene a gas that burns readily, so the plan stays on paper.
  - do: Then NaBH₄ turns the CHO into CH₂−OH.
    because: Hydride joins the C=O carbon and leaves the C=C alone. NaBH₄ burns skin and gives off hydrogen with acid or water, so this stays on paper too.
  a: "1. Buta-1,3-diene and propenal, warmed\n2. NaBH₄"
  check: C₄H₆ + C₃H₄O = C₇H₁₀O, the aldehyde. Two more H give C₇H₁₂O, the target.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/example/a-double-bond-in-one-place
  title: A double bond in one place only
  q: Plan two steps from benzene to 2-phenylbut-1-ene, CH₂=C(C₆H₅)−CH₂CH₃, with no other alkene beside it.
  steps:
  - do: 'The carbon with the ring also holds an ethyl group. Make it first as a ketone: benzene, CH₃CH₂−CO−Cl and AlCl₃ give C₆H₅−CO−CH₂CH₃.'
    because: A C=C can come from a C=O at the same carbon.
  - do: Treat the ketone with (C₆H₅)₃P=CH₂.
    because: The Wittig reaction puts =CH₂ exactly where =O was.
  - do: 'Compare the other way: CH₃−MgBr, then acid to take water out of the tertiary alcohol. That gives mostly 2-phenylbut-2-ene.'
    because: Loss of water favors the C=C with more carbon groups on it.
  a: "1. CH₃CH₂−CO−Cl, AlCl₃\n2. (C₆H₅)₃P=CH₂"
  check: 'C₉H₁₀O loses O and gains CH₂: C₁₀H₁₂. The target has 6 + 4 carbons and 5 + 2 + 5 hydrogens.'
  visual:
    kind: smiles
    params:
      smiles: CCC(=O)c1ccccc1.CCC(=C)c1ccccc1
      name: The ketone and the alkene
    caption: Only the atom at the end of the double bond has changed.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/example/from-an-acid-to-an-amine
  title: From an acid to an amine
  q: Plan three steps that turn benzoic acid, C₆H₅−CO₂H, into N-benzylethanamine, C₆H₅−CH₂−NH−CH₂CH₃.
  steps:
  - do: Read the target backward. C₆H₅−CH₂−NH−CH₂CH₃ is an amine. It can come from the amide C₆H₅−CO−NH−CH₂CH₃, whose C=O becomes CH₂.
    because: LiAlH₄ does that to an amide.
  - do: The amide is below the acid on the ladder, but the acid and ethylamine give a salt. So make the acid chloride with SOCl₂.
    because: It gives the carbon a good leaving group.
  - do: Two equivalents of CH₃CH₂−NH₂ give the amide. LiAlH₄ and then water give the amine.
    because: 'One ethylamine joins the carbon, and the other takes up the HCl. Ethylamine burns skin and catches fire readily, SOCl₂ is a poison, and LiAlH₄ reacts violently with water: paper only.'
  a: "1. SOCl₂\n2. CH₃CH₂−NH₂, two equivalents\n3. LiAlH₄, then water"
  check: 'The amide is C₉H₁₁NO and the target C₉H₁₃N: O has gone and two H have come. Bromomethylbenzene and ethylamine would be shorter, but the nitrogen could take on a second benzyl group.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/example/one-ring-attacked-both-ways
  title: One ring, attacked both ways
  q: Plan two steps from chlorobenzene to N,N-diethyl-4-nitroaniline, a ring with N(CH₂CH₃)₂ on carbon 1 and NO₂ on carbon 4.
  steps:
  - do: Ask whether diethylamine can replace Cl on chlorobenzene itself. It cannot.
    because: SNAr needs a strong puller ortho or para to the halide, and there is none.
  - do: 'Put one on: HNO₃ and H₂SO₄ give mostly 1-chloro-4-nitrobenzene, which is separated from the ortho product.'
    because: 'Cl slows the ring and still directs to ortho and para, and para is the less crowded. This acid mixture burns skin and can run away with heat: paper only.'
  - do: Now warm it with diethylamine, (CH₃CH₂)₂NH.
    because: NO₂ is para to Cl and can hold the − charge while the amine is on the ring. Warm diethylamine gives off a vapor that catches fire readily.
  a: "1. HNO₃, H₂SO₄\n2. (CH₃CH₂)₂NH, heat"
  check: 'The NO₂⁺ came as an electrophile and the amine as a nucleophile, and Cl helped with both: it pointed to para, and then it left. The product is C₁₀H₁₄N₂O₂.'
  visual:
    kind: smiles
    params:
      smiles: CCN(CC)c1ccc([N+](=O)[O-])cc1
      formula: C10H14N2O2
      name: N,N-Diethyl-4-nitroaniline
    caption: N(CH₂CH₃)₂ stands where Cl was, straight across from NO₂.
```

## Traps

```quarry-traps
- Leaving the C=C where it was. In a 1,4-addition and in a Diels-Alder reaction the new C=C lies between carbons 2 and 3 of the diene.
- Counting electrons in a ring that has an sp³ atom. With a gap in the row, the count means nothing.
- Making a chain with R−Cl and AlCl₃ when its cation would shift. Put it on as R−CO and reduce the C=O.
- Choosing the order of two groups on a ring without asking which one directs the other.
- Planning a Grignard reagent in a molecule that also holds an OH, an NH, a CO₂H or an open C=O.
- Writing an imine for an amine with one H on N, or an enamine for one with two.
- Stopping R−MgBr or LiAlH₄ halfway on an ester. The ketone or the aldehyde made first reacts faster than the ester.
```

## Quick checks

```quarry-quick
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/hbr-adds-to-a-diene-at
  q: HBr adds to a diene at 0 °C, and then the mixture is warmed for hours. Why can the main product change?
  a: When it is warm the addition runs both ways, so the faster product turns into the more stable one.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/a-flat-ring-of-nine-carbons
  q: A flat ring of nine CH groups has four C=C and one carbon with a lone pair and a − charge. Is it aromatic?
  a: Yes. 4 · 2 + 2 = 10 electrons, which is 4n + 2 with n = 2, and every atom offers a p orbital.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/where-does-br-go-on-benzonitrile
  q: Br₂ and FeBr₃ act on benzonitrile, C₆H₅−C≡N. Where does Br go, and is it faster or slower than with benzene?
  a: To meta, and slower. The carbon of C≡N has no lone pair and pulls electrons from the ring.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/which-swap-is-faster-with-methoxide
  q: Which reacts faster with CH₃O⁻, 1-fluoro-2-nitrobenzene or 1-iodo-2-nitrobenzene?
  a: The fluoride. The slow step is the arrival of CH₃O⁻, and F leaves its carbon poorest in electrons.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/which-carbonyl-compound-gives-heptan-4
  q: Which aldehyde gives heptan-4-ol with CH₃CH₂CH₂−MgBr and then H₃O⁺?
  a: Butanal. Its C=O carbon holds one H and a propyl group, and the second propyl group joins it.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/a-ketone-and-an-ester-in
  q: A molecule holds a ketone and an ester, and only the ester is to become an alcohol. What must be done before LiAlH₄ is added?
  a: Turn the ketone into an acetal. LiAlH₄ would reduce it too, and water with acid gives it back afterward.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/can-ammonia-turn-an-ester-into
  q: Can ammonia turn an ester into an amide? Can methanol turn an amide into an ester by itself?
  a: Yes, slowly, because the amide is lower on the ladder. No, because the ester is higher.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/quick/one-flask-of-ester-gets-acid
  q: One flask of ester gets a trace of H₂SO₄ and water, another a trace of NaOH and water. In which can the ester be split almost wholly?
  a: In the acid one, if there is plenty of water, since the acid comes back each time. NaOH is used up, so a trace splits only a trace.
```
