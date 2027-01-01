---
id: c61bb8bf-ee8d-5eb2-be3b-26da8dc693b2
slug: esters-amides-and-nitriles
title: Esters, amides and nitriles at work
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Esters, amides and nitriles at work

## In plain words

On a two-way street you find cars at both ends. On a one-way street they all collect at one end. An ester can be split on either kind of street. With water and acid it is two-way. Ester and water turn into carboxylic acid and alcohol, these turn back, and the mixture settles somewhere in between. With water and a base such as NaOH it is one-way. The split runs to the end, and what is left is a carboxylate ion and the alcohol. That is the reaction that turns fat into soap. Amides and nitriles are split by acid or by base too, but they need long heating. This lesson also follows two reagents that do more than split: hydride and Grignard reagents.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Ester becomes
  - Way
  - With
  rows:
  - - R−CO₂H
    - ⇌
    - H⁺
  - - R−CO₂⁻
    - →
    - HO⁻
  - - R−CH₂−OH
    - →
    - LiAlH₄
  - - R−C(OH)R″₂
    - →
    - R″MgBr
  focus:
  - 1
caption: The ester is R−CO₂R′, and each row also gives the alcohol R′−OH. The first two happen in water. Only the first runs both ways.
```

![Values compared in marked rows](./assets/diagrams/esters-amides-and-nitriles-picture-1.svg)

## Why it works

What makes the base path one-way? HO⁻ joins the C=O carbon and RO⁻ leaves, which could still run back. But now a carboxylic acid, pKa about 5, stands beside RO⁻, whose acid has pKa about 16. H⁺ moves from one to the other, and the constant for that move is 10^{16 − 5} = 10¹¹. The carboxylate ion that is left stands at the bottom of the ladder, and the alcohol cannot attack it. In acid no such step waits at the end. Every step runs both ways, so the amounts of water and alcohol decide.

## The rule

R−CO₂H + R′−OH ⇌ R−CO₂R′ + H₂O, with strong acid as catalyst: **Fischer esterification**, and backward the splitting of an ester.
R−CO₂R′ + HO⁻ → R−CO₂⁻ + R′−OH: **saponification**. The base is used up.
LiAlH₄, then water: an ester gives R−CH₂−OH and R′−OH, an amide gives an amine, a nitrile gives R−CH₂−NH₂.
Two R″−MgBr, then H₃O⁺: an ester gives a tertiary alcohol with two R″ groups. Only an ester of methanoic acid, H−CO₂R′, gives a secondary one.

## How to do it

1. Name the group. For an ester or an amide, draw a line between the C=O carbon and its O or N: when water does the splitting, that bond breaks. A nitrile takes up water first and becomes an amide, and then the same holds.
2. Water with acid or base: give OH to the C=O side and H to the other side. Then ask whether the mixture is acidic or basic, and write CO₂H or CO₂⁻, amine or ammonium ion.
3. LiAlH₄ on an ester: the C=O carbon becomes CH₂−OH and the OR′ side becomes R′−OH.
4. LiAlH₄ on an amide: the C=O becomes CH₂ and the N stays on.
5. A Grignard reagent on an ester: put two R″ groups and an OH on the old C=O carbon.

## Table

```quarry-table
head:
- Reagent
- Ester, R−CO₂R′
- Amide, R−CO−NHR′
- Nitrile, R−C≡N
rows:
- - H₃O⁺, heat
  - R−CO₂H and R′−OH, at equilibrium
  - R−CO₂H and R′−NH₃⁺, slowly
  - R−CO₂H and NH₄⁺, by way of the amide
- - NaOH in water, heat
  - R−CO₂⁻ and R′−OH
  - R−CO₂⁻ and R′−NH₂, slowly
  - R−CO₂⁻ and NH₃, by way of the amide
- - LiAlH₄, then water
  - R−CH₂−OH and R′−OH
  - R−CH₂−NHR′
  - R−CH₂−NH₂
- - R″−MgBr, then H₃O⁺
  - R−C(OH)R″₂ and R′−OH
  - R″−H, because the H on N uses the reagent up
  - the ketone R−CO−R″
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/example
title: One ester, two flasks
q: Propyl benzoate, C₆H₅−CO₂−CH₂CH₂CH₃, is heated for a long time (a) with water and a little H₂SO₄, and (b) with water and an excess of NaOH. What is in each flask at the end?
steps:
- do: Cut between the C=O carbon and the O of the propyl group. The pieces are C₆H₅−CO and O−CH₂CH₂CH₃.
  because: The nucleophile joins the C=O carbon, and the propoxy side is what leaves.
- do: (a) Benzoic acid and propan-1-ol form, and they also turn back into the ester.
  because: Each step in acid can run both ways.
- do: (b) Benzoic acid forms and at once gives H⁺ to the base.
  because: Its pKa is about 4, and the acids of the bases there, water and propan-1-ol, have 14 and about 16.
- do: The ion C₆H₅−CO₂⁻ does not react with propan-1-ol.
  because: It stands at the bottom of the ladder.
a: |-
  (a) Benzoic acid, propan-1-ol and some of the ester, with water and the H₂SO₄
  (b) Sodium benzoate, propan-1-ol, water and the NaOH that was in excess, and no ester
check: 'The acid in (a) is a catalyst: it is there at the end. In (b) one NaOH is used up for each ester, and the excess stays. To get benzoic acid out of (b), HCl would have to take up that excess first, which gives off much heat, and then put H⁺ on the ion.'
visual:
  kind: smiles
  params:
    smiles: CCCOC(=O)c1ccccc1
    formula: C10H12O2
    name: Propyl benzoate
  caption: The bond that breaks lies between the C=O carbon and the oxygen of the propyl group.
```

## The trap

Writing an alcohol for an amide and LiAlH₄. In an ester the C−O bond breaks and the alcohol keeps an O. In an amide the O is lost and the N stays, so the product is an amine.

## Other ways to see it

```quarry-ways
- label: With amounts
  text: For ethanoic acid and ethanol, K for making the ester is about 4. Mix one mole of each, and two thirds of the acid ends as ester, because 0.67 · 0.67 ÷ (0.33 · 0.33) is about 4. Mix one mole of acid with ten of ethanol, and 97% of the acid ends as ester. The constant has not changed. The crowd of alcohol has pushed the balance over.
  visual:
    kind: value_rows
    params:
      headings:
      - Acid
      - Alcohol
      - Ester
      rows:
      - - "1 mole"
        - "1 mole"
        - "67%"
      - - "1 mole"
        - "10 moles"
        - "97%"
      focus:
      - 2
    caption: The last column is the share of the acid that ends as ester, for K = 4 and no water at the start.
- label: By what is lost from the carbon
  text: 'Follow the bonds to O and N from one carbon: the C=O carbon of an ester or an amide, or the C≡N carbon of a nitrile. Each has three. Splitting with water keeps three, so all of them end as the carboxylic acid, or as its ion in base. LiAlH₄ puts hydrogens in their place. An ester keeps one bond to O and becomes an alcohol. An amide and a nitrile keep one bond to N and become an amine.'
```

## Going further

```quarry-parts
- title: Why strong reagents add twice
  plain: Give an ester one R″−MgBr, and the R″ joins the C=O carbon. The OR′ leaves, and a ketone has formed. A ketone is more reactive than an ester, because it has no OR to share a lone pair with its C=O. So the next R″−MgBr goes to the ketone, and the reaction cannot be stopped halfway. An ester of methanoic acid, H−CO₂R′, goes by way of an aldehyde instead and ends as a secondary alcohol. LiAlH₄ adds twice as well, with hydride. An aldehyde forms first, it takes a second H⁻, and a primary alcohol comes out. An amide takes another path with LiAlH₄. Its oxygen leaves, bound to aluminum, and its nitrogen stays.
  facts:
  - NaBH₄ is too mild for esters and amides. It reduces an aldehyde or a ketone and leaves an ester beside it alone.
  - 'To stop an ester at the aldehyde: one equivalent of DIBAL, a bulky aluminum hydride, in the cold. What is left of it is used up with care, because it reacts violently with water, and then water and acid set the aldehyde free.'
  - 'To stop at a ketone: begin with the acid chloride and use R₂CuLi, a milder source of R than R−MgBr.'
  visual:
    kind: smiles
    params:
      smiles: CCC(=O)OC.CCC(C)=O.CCC(C)(C)O
      name: Ester, ketone, alcohol
    caption: Methyl propanoate and CH₃−MgBr. The ketone in the middle reacts faster than the ester, so it does not collect.
- title: Nitriles, and one carbon more
  plain: A nitrile, R−C≡N, has no C=O, and yet it belongs to this family. Its carbon has three bonds to N, as the carbon of an acid has three bonds to O. Water, with acid or base and heat, adds to the triple bond and gives an amide, and then splits the amide into the acid, or into its ion if a base did it. That makes nitriles useful for building. Cyanide replaces a primary halide by SN2 and brings one carbon with it, so an alkyl bromide becomes an acid that is one carbon longer.
  facts:
  - R−Br + CN⁻ → R−C≡N + Br⁻. Then H₃O⁺ and heat turn R−C≡N into R−CO₂H.
  - R−MgBr and CO₂, then H₃O⁺, also gives R−CO₂H. It works for halides that SN2 cannot use, such as bromobenzene.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/nitriles-and-one-carbon-more/example
    title: Two ends from one nitrile
    q: "1-Bromo-3-methylbutane, (CH₃)₂CHCH₂CH₂−Br, is treated with NaCN in DMSO. What does the product give (a) with H₃O⁺ and heat, and (b) with LiAlH₄ and then water?"
    steps:
    - do: 'CN⁻ takes the place of Br⁻: (CH₃)₂CHCH₂CH₂−C≡N, 4-methylpentanenitrile.'
      because: The carbon with Br is primary, and DMSO is a polar aprotic solvent. Both favor SN2.
    - do: (a) The C≡N carbon becomes CO₂H, and the N leaves as NH₄⁺.
      because: Water supplies two O, and the carbon keeps its three bonds to them.
    - do: (b) The C≡N carbon becomes CH₂−NH₂.
      because: Hydride opens both π bonds, and the N stays on.
    a: |-
      (a) 4-Methylpentanoic acid
      (b) 4-Methylpentan-1-amine
    check: The bromide is C₅H₁₁Br. The acid, C₆H₁₂O₂, and the amine, C₆H₁₅N, both have one carbon more. The branch sits two bonds from the carbon that held Br, and no bond there was touched. So it is on carbon 4, counted from the new end carbon.
    visual:
      kind: smiles
      params:
        smiles: CC(C)CCC(=O)O.CC(C)CCCN
        name: The acid and the amine
      caption: The last carbon of each chain came from cyanide.
```

## Common mistakes

```quarry-counter
- wrong: One equivalent of CH₃−MgBr turns ethyl propanoate into a ketone.
  why: The first ketone molecules react faster than the ester around them, so they take the reagent that is left.
  right: You would get some tertiary alcohol and some unchanged ester. For a ketone, use the acid chloride with R₂CuLi.
- wrong: A base should speed up the making of an ester from an acid and an alcohol, since it speeds up the splitting.
  why: The base takes H⁺ from the carboxylic acid first. The carboxylate ion that is left does not let an alcohol join it.
  right: Use acid to make an ester. Use acid or base to split one.
```

## Tips

- Acid is a catalyst here and comes back. Base is a reagent and is used up, one for each ester group.
- To see what an amide or an ester was made from, cut at the C=O carbon, put OH on the C=O side and H on the other.
- Hot NaOH solution burns skin and eyes badly. Cyanide salts are deadly, and acid sets HCN free from them, so none may be left when acid comes. LiAlH₄, Grignard reagents and R₂CuLi react violently with water, and LiAlH₄ gives off hydrogen, which burns. Here all of it stays on paper.

## Reminders

```quarry-remind
- skill: Equilibrium constant
  text: At equilibrium, K is the product of the concentrations on the right over the product of those on the left. For ester and water over acid and alcohol, K = [[ester · water|acid · alcohol]]. Here the volume cancels, so amounts can stand in for concentrations.
- skill: The ladder
  text: Acid chloride, anhydride, ester and acid, amide, carboxylate ion, from the fastest to the slowest.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/ladder/rung-1-read-an-ester
  title: 'Rung 1: read an ester'
  q: Which acid and which alcohol make the ester drawn here?
  visual:
    kind: smiles
    params:
      smiles: CCCCOC(=O)C(C)C
      formula: C8H16O2
    caption: Look for the carbon with the double-bonded oxygen, and cut on the side of the other oxygen.
    given: true
  steps:
  - do: 'The C=O side is (CH₃)₂CH−CO. Give it an OH: 2-methylpropanoic acid.'
    because: The acid keeps the C=O.
  - do: 'The other side is O−CH₂CH₂CH₂CH₃. Give it an H: butan-1-ol.'
    because: The alcohol keeps the oxygen that links the two.
  a: "2-Methylpropanoic acid and butan-1-ol"
  check: C₄H₈O₂ + C₄H₁₀O − H₂O = C₈H₁₆O₂.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/ladder/rung-2-two-like-groups
  title: 'Rung 2: two like groups'
  q: Ethyl propanoate, CH₃CH₂−CO₂CH₂CH₃, meets an excess of C₆H₅−MgBr, then H₃O⁺. What forms?
  steps:
  - do: 'First C₆H₅−MgBr: the ring joins, CH₃CH₂O⁻ leaves, and a ketone is left, C₆H₅−CO−CH₂CH₃.'
    because: The ester has a leaving group, so the C=O closes.
  - do: 'Second C₆H₅−MgBr: another ring joins the ketone, and H₃O⁺ gives the OH.'
    because: The ketone has nothing that can leave.
  a: "1,1-Diphenylpropan-1-ol, (C₆H₅)₂C(OH)−CH₂CH₃, with ethanol beside it"
  check: 'Take the two rings and the OH off the C−OH carbon. What is left is that carbon with CH₃CH₂, the acid part of ethyl propanoate. The formula is C₁₅H₁₆O: 12 carbons from the rings and 3 from the ester.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/ladder/rung-3-what-stays-on
  title: 'Rung 3: what stays on?'
  q: LiAlH₄, then water, acts on (a) C₆H₁₁−CO₂CH₃ and (b) C₆H₁₁−CO−NH−CH₃, where C₆H₁₁ is a cyclohexyl group. Give the products.
  steps:
  - do: (a) OCH₃ leaves, an aldehyde forms, and a second hydride makes C₆H₁₁−CH₂−OH.
    because: CH₃O⁻ is the better leaving group on that carbon, so the C=O closes once.
  - do: (b) The oxygen leaves, bound to aluminum, and hydride makes C₆H₁₁−CH₂−NH−CH₃.
    because: N is the poorer leaving group, and its lone pair helps to push the oxygen out.
  a: |-
    (a) Cyclohexylmethanol and methanol
    (b) 1-Cyclohexyl-N-methylmethanamine, an amine
  check: '(a) The ester C₈H₁₄O₂ gains four H: C₇H₁₄O + CH₄O. (b) The amide C₈H₁₅NO becomes C₈H₁₇N. It loses O and gains two H, and its C−N bond is whole.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/ladder/rung-4-which-bond-broke
  title: 'Rung 4: which bond broke?'
  q: An ester is made from ethanoic acid and (R)-butan-2-ol. It is then split with NaOH in water. Is the butan-2-ol that comes out R, S or a mixture?
  steps:
  - do: HO⁻ joins the C=O carbon, and the oxygen of the butan-2-ol part leaves from there.
    because: It is acyl substitution, not SN2 at the chiral carbon.
  - do: The chiral carbon keeps its four bonds from start to finish, its bond to O among them.
    because: The bond that breaks is on the other side of that O.
  a: R only
  check: Try the other two paths. An SN2 attack of HO⁻ on the chiral carbon would give S, and a cation would give both. Finding R alone rules them out.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/flash/why-does-saponification-run-to-the
  q: Why does saponification run to the end?
  a: The carboxylic acid gives its H⁺ to the base, and the carboxylate ion that is left does not react with the alcohol.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/flash/what-does-lialh4-make-of-an
  q: What does LiAlH₄ make of an ester, and of an amide?
  a: Two alcohols from an ester, and an amine from an amide.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/flash/why-does-a-grignard-reagent-add
  q: Why does a Grignard reagent add twice to an ester?
  a: The ketone that forms first, or the aldehyde from a methanoate, is more reactive than the ester.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/esters-amides-and-nitriles/flash/how-can-you-turn-a-primary
  q: How can you turn a primary alkyl bromide into an acid with one carbon more?
  a: Cyanide gives the nitrile by SN2, and H₃O⁺ with heat turns that into the acid.
```
