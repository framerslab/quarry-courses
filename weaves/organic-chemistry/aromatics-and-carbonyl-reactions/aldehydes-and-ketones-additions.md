---
id: a125879b-cd70-552e-b8c0-95afffa6210d
slug: aldehydes-and-ketones-additions
title: 'Aldehydes and ketones: adding to the C=O'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Aldehydes and ketones: adding to the C=O

## In plain words

Picture someone who holds a suitcase with both hands. To shake your hand, they let go with one and keep the suitcase in the other. The carbon of a C=O does the same. It holds the oxygen by two bonds. Oxygen draws the electrons toward itself, which leaves this carbon short of them and open to a nucleophile. When one arrives, the carbon gives up its second bond to the oxygen. The oxygen keeps that pair and has a − charge, and an H⁺ added afterward turns it into OH. This is **nucleophilic addition**. Aldehydes and ketones react in this way, because nothing on their C=O carbon is able to leave.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: CCC=O.CCC(C)[O-].CCC(C)O
  name: A CH₃ group adds, then H⁺
caption: Left, propanal. A CH₃ group joins its C=O carbon, and the oxygen keeps a pair of electrons (middle). Then H⁺ makes the OH of butan-2-ol (right).
```

![A CH₃ group adds, then H⁺](./assets/diagrams/aldehydes-and-ketones-additions-picture-1.svg)

## Why it works

Why does nothing leave? To bring the C=O back, the carbon would have to push out one of its other groups with a pair of electrons, as H⁻ from an aldehyde or R⁻ from either. Both are far stronger bases than HO⁻, so they stay where they are, and the oxygen waits with its charge until H⁺ comes. The carbon of a C=O is flat, and a nucleophile can join it from above or from below. If the product has a new chiral center, both arrangements form, in equal amounts when nothing else in the mixture is chiral.

## The rule

As a rule aldehydes react faster than similar ketones. Below, R, R′ and R″ are carbon groups, alike or different.
H⁻ from NaBH₄ or LiAlH₄: an aldehyde gives a primary alcohol (methanal gives methanol), a ketone a secondary one.
R″−MgBr, a **Grignard reagent**, then H₃O⁺: methanal gives a primary alcohol, any other aldehyde a secondary one, a ketone a tertiary one.
HCN with some CN⁻: OH and C≡N on one carbon, a **cyanohydrin**.
An ylide, a negative carbon held next to a positive phosphorus: a C=C in the place of the C=O. This is the **Wittig reaction**.

## How to do it

1. Find the C=O carbon and count its hydrogens: two in methanal, one in other aldehydes, none in ketones.
2. Find the nucleophile in the reagent: the H of NaBH₄ or LiAlH₄, the carbon joined to Mg, or the C of CN⁻. In an ylide it is the carbon next to P.
3. For a Grignard reagent or LiAlH₄, look for an H on O or N anywhere in the molecule. It reacts first.
4. For a hydride, R″−MgBr or CN⁻, bond the nucleophile to the C=O carbon and write OH in place of =O.
5. An ylide goes another way: rub out the O and the phosphorus group, and join the two carbons by a C=C.
6. To plan an alcohol backward, cut one bond from the C−OH carbon to a carbon group. That group comes as R″−MgBr, and what is left is the C=O compound.

## Table

```quarry-table
head:
- Reagent
- What joins the carbon
- From R−CHO
- From R−CO−R′
rows:
- - NaBH₄, or LiAlH₄ then water
  - H
  - R−CH₂−OH
  - R−CH(OH)−R′
- - R″−MgBr, then H₃O⁺
  - R″
  - R−CH(OH)−R″
  - R−C(OH)(R′)−R″
- - HCN with some CN⁻
  - C≡N
  - R−CH(OH)−C≡N
  - R−C(OH)(R′)−C≡N, unless it is crowded
- - (C₆H₅)₃P=CH−R″
  - a C=C in place of the C=O
  - R−CH=CH−R″
  - R−C(R′)=CH−R″
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/example
title: One aldehyde, two nucleophiles
q: "2-Methylpropanal, (CH₃)₂CH−CHO, is treated (a) with NaBH₄, and (b) with CH₃CH₂CH₂−MgBr and then H₃O⁺. Give both products, and say which has a new chiral center."
steps:
- do: The C=O carbon holds one H, so this is an aldehyde.
  because: The class of the alcohol follows from that count.
- do: '(a) An H joins that carbon and =O becomes OH: (CH₃)₂CH−CH₂−OH.'
  because: NaBH₄ delivers H⁻.
- do: '(b) A propyl group joins that carbon and =O becomes OH: (CH₃)₂CH−CH(OH)−CH₂CH₂CH₃.'
  because: The carbon joined to Mg is the nucleophile.
- do: Look at the C−OH carbon. In (a) it holds two H. In (b) it holds H, OH, a branched group and a propyl group, all different.
  because: A chiral center needs four different groups.
a: |-
  (a) 2-Methylpropan-1-ol, a primary alcohol, with no chiral center
  (b) 2-Methylhexan-3-ol, a secondary alcohol, as a racemic mixture
check: '(a) C₄H₈O gains two H: C₄H₁₀O. (b) C₄H₈O gains C₃H₇ and H: C₇H₁₆O, and the name hexane with one methyl also counts 7 carbons. Put both C−OH carbons to the test: H, H in (a) are two alike, so it is no chiral center. In (b) no two of the four are alike.'
visual:
  kind: smiles
  params:
    smiles: CC(C)CO.CC(C)C(O)CCC
    name: The two alcohols
  caption: Left, H has joined the C=O carbon. Right, a propyl group has.
```

## The trap

Drawing the C=O again after the nucleophile has joined. An aldehyde and R″−MgBr do not give a ketone, because H⁻ would have to leave. After H⁺ the oxygen is an OH.

## Other ways to see it

```quarry-ways
- label: With two arrows
  text: The first arrow runs from the pair of the nucleophile to the carbon of the C=O. The second runs from the π bond to the oxygen. The two go together, because a carbon cannot hold five bonds. Afterward the carbon is sp³, with four groups around it.
- label: With water as the test
  text: Water adds to a C=O too, and the balance between the two forms can be measured. In water, methanal exists almost wholly with the water added, about 1000 molecules for each one without. For propanone it is the other way around, about 1 in 1000. The two hydrogens of methanal leave its carbon bare. The two CH₃ groups of propanone crowd the carbon and lend it electrons.
  visual:
    kind: value_rows
    params:
      headings:
      - In water
      - On C=O
      - Ratio
      rows:
      - - methanal
        - H, H
        - "1000"
      - - propanone
        - "2 CH₃"
        - "0.001"
      focus:
      - 1
    caption: The ratio is molecules with water added for each molecule without. Aldehydes in general take up a nucleophile more readily than ketones.
```

## Going further

```quarry-parts
- title: 'Grignard reagents: a carbon that attacks'
  plain: In R−Br the carbon is poor in electrons, because Br draws them away. Magnesium metal turns R−Br into R−MgBr, and now the carbon is the rich partner, because magnesium gives electrons up readily. So the same carbon that a nucleophile could attack has become a nucleophile itself. This is one of the main ways to make a new C−C bond. The price is that R−MgBr is also a very strong base. Water, an alcohol, a carboxylic acid or an amine with an H on N gives it H⁺ at once, and all that comes of it is R−H.
  facts:
  - Methyl, primary, secondary and tertiary halides can all be turned into Grignard reagents, and so can bromobenzene. The halide is a chloride, a bromide or an iodide.
  - The solvent is a dry ether, and acid is added only after the C=O has reacted.
  - R−Li, an organolithium reagent, adds to a C=O in the same way.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - R−Br
        - C is poor
      - - R−MgBr
        - C is rich
      - - C=O, then H⁺
        - R on C−OH
    caption: Magnesium turns the carbon from the one that is attacked into the one that attacks.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/grignard-reagents-a-carbon-that-attacks/example
    title: An OH in the way
    q: "8-Hydroxyoctan-2-one, HO−(CH₂)₆−CO−CH₃, is treated with one equivalent of CH₃−MgBr and then with acid. What comes out? What changes with two equivalents?"
    steps:
    - do: 'One equivalent: the OH gives its H⁺ to CH₃⁻, and methane, CH₄, bubbles off.'
      because: An alcohol has pKa about 16 and methane about 50. This transfer is much faster than an addition to the C=O.
    - do: The C=O is untouched. Acid puts the H back on the O⁻, and the starting ketone comes out again.
      because: No CH₃−MgBr is left for the C=O.
    - do: 'Two equivalents: the first is lost as before, and the second adds to the C=O.'
      because: Once the H⁺ has gone, nothing stands in its way.
    a: |-
      One equivalent: the starting ketone, and methane
      Two equivalents: methane again, and 7-methyloctane-1,7-diol, HO−(CH₂)₆−C(OH)(CH₃)₂
    check: 'The ketone is C₈H₁₆O₂. In the second case it gains CH₃ from the second CH₃−MgBr and H from the acid: C₉H₂₀O₂. The diol has 6 CH₂ groups, one C and 2 CH₃: 9 carbons.'
- title: 'The Wittig reaction: C=O to C=C'
  plain: 'Triphenylphosphine, (C₆H₅)₃P, has a lone pair on phosphorus and replaces a halide by SN2. A strong base then takes an H⁺ from the carbon next to the phosphorus. What is left is an **ylide**: a carbon with a − charge joined to a phosphorus with a + charge, also written P=C. Its carbon joins the carbon of a C=O. Oxygen goes to phosphorus, and the two leave together as (C₆H₅)₃P=O. The two carbons stay behind, joined by a C=C in exactly the place where the C=O was.'
  facts:
  - The bond between P and O is very strong. Forming it drives the reaction.
  - 'Where the alkene can be E or Z: with an aldehyde, an ylide whose carbon holds H and an alkyl group gives mostly Z. If it holds H and a C=O group instead, E leads.'
  visual:
    kind: smiles
    params:
      smiles: O=C1CCCC1.C=C1CCCC1
      name: Before and after (C₆H₅)₃P=CH₂
    caption: 'Cyclopentanone (left) becomes methylidenecyclopentane (right). The double bond has not moved: only the atom at its end is new.'
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/the-wittig-reaction-c-o-to-c-c/example
    title: Which half brings the phosphorus?
    q: Plan 3-ethylpent-2-ene, CH₃−CH=C(CH₂CH₃)₂, by a Wittig reaction. Two pairs are possible. Which is better?
    steps:
    - do: Cut the C=C. One end has 2 carbons, CH₃−CH, and the other has 5, C(CH₂CH₃)₂.
      because: One end was the C=O carbon and the other the carbon of the ylide.
    - do: 'Pair 1: pentan-3-one with (C₆H₅)₃P=CH−CH₃. That ylide comes from bromoethane, a primary halide.'
      because: The phosphine replaces the halide by SN2, and primary carbons are open to it.
    - do: 'Pair 2: ethanal with (C₆H₅)₃P=C(CH₂CH₃)₂. That ylide comes from 3-bromopentane, a secondary halide.'
      because: The bulky phosphine reaches a secondary carbon poorly.
    a: 'Pair 1: pentan-3-one and the ylide made from bromoethane'
    check: 'Carbons: 5 + 2 = 7, and the alkene is C₇H₁₄. No question of E or Z comes up, because one end of the C=C holds two ethyl groups. For the choice, look at the halides: CH₃CH₂−Br has one carbon on C−Br, and 3-bromopentane has two, so the phosphine reaches the first more easily.'
```

## Common mistakes

```quarry-counter
- wrong: Put the acid in together with NaBH₄ or CH₃−MgBr, so that the C=O reacts faster.
  why: H⁺ meets the reagent first. H⁻ becomes H₂, and CH₃⁻ becomes CH₄.
  right: Nucleophile first, H₃O⁺ second. That is why the steps are numbered 1 and 2 over the arrow.
- wrong: Ketones react faster than aldehydes, because two carbon groups steady the carbon of the C=O.
  why: They do steady it, and they stand in the nucleophile's way. Both make the climb higher for the nucleophile.
  right: As a rule methanal is fastest, then other aldehydes, then ketones.
```

## Tips

- With R″−MgBr, the hydrogens on the C=O carbon tell the class: 2 primary, 1 secondary, 0 tertiary.
- In a Wittig product, let the more crowded end of the C=C come from the C=O compound.
- HCN is a deadly poison that evaporates easily, and acid sets it free from NaCN. NaBH₄ burns skin and eyes, and with acid or water it gives off hydrogen, which burns. LiAlH₄, Grignard reagents and R−Li react violently with water, some R−Li catch fire in air, and ether catches fire very readily. Bromomethane, bromoethane and other small halides are poisons or burn readily. Here all of them stay on paper.

## Reminders

```quarry-remind
- skill: Alcohols and their oxidation
  text: Adding H⁻ and then H⁺ to a C=O is the oxidation of an alcohol run backward. A ketone goes back to a secondary alcohol, and an aldehyde to a primary one.
- skill: Which way H⁺ moves
  text: H⁺ goes to the base whose acid has the higher pKa. R″−H has about 50, so R″⁻ takes H⁺ from an alcohol, 16, and from water, 14.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/ladder/rung-1-three-carbonyls-one-reagent
  title: 'Rung 1: three C=O compounds, one reagent'
  q: Methanal, benzaldehyde (C₆H₅−CHO) and cyclopentanone each meet CH₃−MgBr and then H₃O⁺. Which class of alcohol does each give?
  steps:
  - do: 'Count the H on each C=O carbon: 2, 1 and 0.'
    because: These hydrogens stay on the carbon.
  - do: Add one CH₃. The C−OH carbon now holds 1, 2 and 3 carbon groups.
    because: The class of an alcohol is that count.
  a: |-
    Methanal: ethanol, primary
    Benzaldehyde: 1-phenylethan-1-ol, secondary
    Cyclopentanone: 1-methylcyclopentan-1-ol, tertiary
  check: 'On each C−OH carbon, hydrogens plus carbon groups make 3, and the OH is the fourth: 2 + 1, 1 + 2, 0 + 3.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/ladder/rung-2-two-double-bonds
  title: 'Rung 2: two double bonds'
  q: Pent-4-enal, CH₂=CH−CH₂CH₂−CHO, is treated with NaBH₄. Which double bond reacts?
  steps:
  - do: H⁻ is a nucleophile, so look for a carbon that is short of electrons.
    because: A nucleophile brings a pair and needs a place for it.
  - do: The C=O carbon is one. The two carbons of the C=C are not.
    because: Oxygen pulls on the C=O pair. The C=C pair lies between two like atoms and is itself rich in electrons.
  a: 'The C=O alone: pent-4-en-1-ol, CH₂=CH−CH₂CH₂−CH₂−OH'
  check: 'C₅H₈O gains two H, not four: C₅H₁₀O. H₂ on palladium is the reagent that would take the C=C.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/ladder/rung-3-cyanide-comes-back
  title: 'Rung 3: cyanide comes back'
  q: Propanal and HCN hardly react until a little NaCN is added. Then they give a cyanohydrin. What does the CN⁻ do, and is it used up?
  steps:
  - do: CN⁻ joins the C=O carbon and leaves CH₃CH₂−CH(O⁻)−C≡N.
    because: CN⁻ is a good nucleophile. HCN has no free pair on its carbon.
  - do: The O⁻ takes H⁺ from HCN, and a new CN⁻ is set free.
    because: HCN, with pKa 9.2, is a stronger acid than the alcohol that forms.
  a: CN⁻ is the nucleophile, and each round gives one back, so it is a catalyst. The product is 2-hydroxybutanenitrile, CH₃CH₂−CH(OH)−C≡N, as a racemic mixture.
  check: C₃H₆O + HCN = C₄H₇NO. The sum holds no NaCN, as it should for a catalyst.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/ladder/rung-4-three-ways-to-one-alcohol
  title: 'Rung 4: three ways to one alcohol'
  q: Find every pair of a ketone and a Grignard reagent that gives 2-cyclohexylbutan-2-ol, drawn here.
  visual:
    kind: smiles
    params:
      smiles: CCC(C)(O)C1CCCCC1
      formula: C10H20O
      name: "2-Cyclohexylbutan-2-ol"
    caption: The C−OH carbon holds a methyl, an ethyl and a cyclohexyl group.
    given: true
  steps:
  - do: 'Cut off the methyl group: CH₃−MgBr and 1-cyclohexylpropan-1-one.'
    because: Any carbon group on the C−OH carbon can be the one that arrived.
  - do: 'Cut off the ethyl group: CH₃CH₂−MgBr and 1-cyclohexylethanone.'
    because: What is left holds the methyl and the ring.
  - do: 'Cut off the ring: cyclohexyl-MgBr and butan-2-one.'
    because: What is left holds the methyl and the ethyl.
  a: 'Three pairs: CH₃−MgBr with 1-cyclohexylpropan-1-one, CH₃CH₂−MgBr with 1-cyclohexylethanone, and cyclohexyl-MgBr with butan-2-one'
  check: 'Count carbons in each pair: 1 + 9, 2 + 8 and 6 + 4. Each makes 10. And in each pair the C=O carbon and the newcomer together bring a methyl, an ethyl and a cyclohexyl group.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/flash/why-does-a-ketone-add-a
  q: Why does a ketone add a nucleophile and not swap a group for it?
  a: A group could leave only as R⁻, a far stronger base than HO⁻, so it stays.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/flash/which-alcohols-does-a-grignard-reagent
  q: Which alcohols does a Grignard reagent give with methanal, another aldehyde, and a ketone?
  a: A primary, a secondary and a tertiary alcohol, after H₃O⁺.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/flash/what-uses-up-a-grignard-reagent
  q: What uses up a Grignard reagent before it reaches a C=O?
  a: An H on O or N, as in water, an alcohol, a carboxylic acid or an amine with an N−H.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/aldehydes-and-ketones-additions/flash/what-does-a-wittig-reaction-do
  q: What does a Wittig reaction do to a C=O?
  a: It puts a C=C in the same place, and the oxygen leaves on phosphorus.
```
