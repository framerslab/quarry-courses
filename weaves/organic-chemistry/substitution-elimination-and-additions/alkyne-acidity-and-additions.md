---
id: ae4f88d2-0aa4-58f3-9a9e-fd098f372988
slug: alkyne-acidity-and-additions
title: Alkyne acidity and additions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Alkyne acidity and additions

## In plain words

An alkyne has a triple bond: one σ bond and two π bonds between two carbons. That gives it two talents. The first shows at the end of a chain. When the triple bond is the last link, in a **terminal alkyne**, a very strong base can pull off the hydrogen on its end. What is left, an **acetylide ion**, is a carbon with a negative charge, and it can join a new chain by SN2. The second talent is in the two π bonds. They can be used up one at a time, like a door with two locks. Open one and you have an alkene, cis or trans as you choose. Open both and you have an alkane.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[R−C≡C−R] -->|H₂, Lindlar| B[cis alkene]
      A -->|Na, NH₃| C[trans alkene]
      B -->|H₂, Pd| D[alkane]
      C -->|H₂, Pd| D
  title: One alkyne, two alkenes
caption: The way of adding hydrogen chooses the shape. Lindlar's catalyst stops at the cis alkene, and sodium in liquid ammonia stops at the trans alkene.
```

![One alkyne, two alkenes. R−C≡C−R leads to cis alkene (H₂, Lindlar) and trans alkene (Na, NH₃). cis alkene leads to alkane (H₂, Pd). trans alkene leads to alkane (H₂, Pd).](./assets/diagrams/alkyne-acidity-and-additions-picture-1.svg)

## Why it works

A carbon of a triple bond uses an sp orbital for its hydrogen, and half of an sp orbital is s. An s orbital sits close to the nucleus, so a lone pair left in an sp orbital is held well, and the acid is stronger: pKa about 25, against about 50 for an alkane. A base turns most of an alkyne into its ion only if the base's own acid is weaker than the alkyne. Amide ion, NH₂⁻, qualifies, since ammonia has pKa about 38. Hydroxide does not, since water has pKa about 15.7.

## The rule

NaNH₂ turns a terminal alkyne into an acetylide ion, which swaps with a methyl or primary halide by SN2. When the triple bond is inside the chain, H₂ on Lindlar's catalyst stops at the cis alkene and sodium in liquid ammonia stops at the trans alkene. H₂ on palladium goes on to the alkane. Water adds to a terminal alkyne R−C≡C−H to give a methyl ketone (with acid and a mercury(II) salt) or an aldehyde (with a bulky borane, then H₂O₂ and HO⁻). Ethyne, which has no R, gives ethanal with acid and mercury(II). HX adds to a terminal alkyne as it does to an alkene: one HX gives an alkene with X on the inner carbon, and a second HX puts its X on that same carbon.

## How to do it

1. Count the carbons of the target and of the alkyne. If some are missing, join them first, through the acetylide ion.
2. Pick the halide: methyl or primary. If it would have to be secondary or tertiary, let the other half of the target be the halide.
3. Choose the shape: Lindlar for cis, sodium in ammonia for trans.
4. For a C=O, choose the carbon: acid and mercury(II) for the inner carbon, a bulky borane for the end.
5. Write the enol first, then move its H from O to carbon and the double bond from C=C to C=O.

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/example
title: A longer chain with a chosen shape
q: Plan a route from hex-1-yne, CH₃CH₂CH₂CH₂−C≡C−H, to cis-non-4-ene. What would you change to get trans-non-4-ene?
steps:
- do: 'The target has 9 carbons and hex-1-yne has 6, so 3 are missing: use 1-bromopropane.'
  because: It is a primary halide with 3 carbons in a row.
- do: 'NaNH₂, then 1-bromopropane: CH₃CH₂CH₂CH₂−C≡C−CH₂CH₂CH₃, non-4-yne.'
  because: The acetylide ion joins the primary carbon by SN2.
- do: 'H₂ on Lindlar''s catalyst: cis-non-4-ene.'
  because: Both hydrogens come from one side, and the reaction stops at the alkene.
- do: For the trans alkene, replace the last step with sodium in liquid ammonia.
  because: Only the last step sets the shape. The chain is the same.
a: "1. NaNH₂, 2. CH₃CH₂CH₂Br, 3. H₂ on Lindlar's catalyst. For trans: 3. Na in liquid NH₃."
check: 'Read the target from its C=C. On one side is a propyl group, on the other a butyl group: 3 + 2 + 4 = 9 carbons, and counted from the propyl end the C=C starts at carbon 4. The last reagent sets the shape: one side for cis, opposite sides for trans.'
```

## The trap

Pairing an acetylide ion with a halide whose carbon with X is secondary or tertiary. The ion is a strong base, so such a halide loses HX and becomes an alkene, and the chain does not grow. Put that crowded carbon on the alkyne's side.

## Other ways to see it

```quarry-ways
- label: With pKa numbers
  text: 'Put a base and an acid together, and H⁺ goes to the side whose acid has the higher pKa. NH₂⁻ and a terminal alkyne: 38 against 25, so the equilibrium lies on the acetylide side, by a factor of about 10^{13} on the water scale of these values. In liquid ammonia the direction is the same. HO⁻ and the same alkyne: 15.7 against 25, so hardly any acetylide forms.'
- label: As a building kit
  text: An acetylide ion is a connector. Snap on a methyl or primary halide and the chain grows. Then use the triple bond left in the middle to set the shape of a double bond exactly where you want it.
```

## Going further

```quarry-parts
- title: Lengthen the chain
  plain: The acetylide ion is a good nucleophile and also a strong base. At a methyl or primary carbon it swaps, and a new bond between two carbons is made. At a secondary or tertiary carbon it mostly pulls off a hydrogen, and the halide turns into an alkene by E2.
  facts:
  - R−C≡C−H + NH₂⁻ → R−C≡C⁻ + NH₃
  - R−C≡C⁻ + CH₃−Br → R−C≡C−CH₃ + Br⁻
  - Ethyne, HC≡CH, has an H on each end, so it can be lengthened twice, one end after the other.
  example:
    id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/lengthen-the-chain/example
    title: Two carbons more
    q: Pent-1-yne, CH₃CH₂CH₂−C≡C−H, reacts with NaNH₂ and then with bromoethane. What is the product?
    steps:
    - do: NH₂⁻ takes the end H and leaves CH₃CH₂CH₂−C≡C⁻.
      because: Ammonia, pKa about 38, is a weaker acid than the alkyne, pKa about 25.
    - do: The negative carbon takes the place of Br in CH₃CH₂−Br.
      because: The carbon with Br is primary, so SN2 is open.
    a: Hept-3-yne, CH₃CH₂CH₂−C≡C−CH₂CH₃
    check: "5 + 2 = 7 carbons. Counted from the ethyl end, the triple bond starts at carbon 3."
- title: Stop at cis, or stop at trans
  plain: 'Lindlar''s catalyst is palladium that has been made less active on purpose. The alkyne lies on it and takes two hydrogens from one side, and the alkene then leaves before it can take more. Sodium in liquid ammonia works in single steps: an electron, a hydrogen, an electron, a hydrogen. Between the steps the two chains swing as far apart as they can, and the alkene keeps that shape.'
  facts:
  - 'Lindlar: syn, so the two chains are cis.'
  - 'Sodium in ammonia: the two hydrogens end anti, so the two chains are trans.'
  - Cis or trans has a meaning only when the triple bond is inside the chain.
  example:
    id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/stop-at-cis-or-stop-at-trans/example
    title: From hept-2-yne to its trans alkene
    q: How do you turn hept-2-yne into trans-hept-2-ene, and what does Lindlar's catalyst give instead?
    steps:
    - do: For trans, use sodium in liquid ammonia.
      because: Its two hydrogens end on opposite sides.
    - do: Lindlar's catalyst and H₂ give cis-hept-2-ene.
      because: Both hydrogens come from the metal's side.
    a: Sodium in liquid ammonia gives trans-hept-2-ene. H₂ on Lindlar's catalyst gives cis-hept-2-ene.
    check: Both products are C₇H₁₄, two hydrogens more than C₇H₁₂. Two hydrogens from one side leave the chains cis, and two on opposite sides leave them trans.
- title: 'Add water: from enol to C=O'
  plain: Add H and OH across one π bond of an alkyne, and the OH sits on a carbon of a C=C. Such a molecule is called an **enol**, and it does not last. The acid or base around it takes the H from O and puts an H on the other carbon, and the double bond moves from C=C to C=O. The two forms turn into each other all the time, and nearly all of the material sits as the C=O form. This is called **keto-enol tautomerism**.
  facts:
  - 'Acid, water and a mercury(II) salt: OH joins the inner carbon of a terminal alkyne, and the product is a methyl ketone, CH₃−CO−R. Ethyne, which has no R, gives ethanal.'
  - 'A bulky borane, then H₂O₂ and HO⁻: OH joins the end carbon, and the product is an aldehyde.'
  - For the two-carbon pair, the heats of formation of the gases are about −171 kJ/mol for ethanal and about −125 kJ/mol for its enol, so the C=O form lies lower by about 45 kJ/mol.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Alkyne
        - C≡C
      - - Add H, OH
        - enol, C=C−OH
      - - H moves
        - H−C−C=O
    caption: Water adds once. The enol then turns into a ketone or an aldehyde by moving one H and one double bond.
  example:
    id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/add-water-from-enol-to-c-o/example
    title: A ketone or an aldehyde
    q: "4-Methylpent-1-yne, HC≡C−CH₂−CH(CH₃)₂, takes up water (a) with acid and a mercury(II) salt and (b) with a bulky borane, then H₂O₂ and HO⁻. Name both products."
    steps:
    - do: (a) OH joins carbon 2 and gives the enol CH₂=C(OH)−CH₂−CH(CH₃)₂. Its H moves from O to carbon 1.
      because: OH goes to the more substituted carbon of the triple bond, as in the acid route from an alkene.
    - do: (b) OH joins carbon 1 and gives the enol HO−CH=CH−CH₂−CH(CH₃)₂. Its H moves from O to carbon 2.
      because: Boron takes the end carbon, and OH replaces it there.
    a: |-
      (a) 4-Methylpentan-2-one, CH₃−CO−CH₂−CH(CH₃)₂
      (b) 4-Methylpentanal, OHC−CH₂−CH₂−CH(CH₃)₂
    check: Both are C₆H₁₂O, the alkyne C₆H₁₀ plus water. In (a) the C=O carbon holds two carbon groups, as in a ketone. In (b) it holds an H, as in an aldehyde.
```

## Common mistakes

```quarry-counter
- wrong: Adding water to a terminal alkyne with acid and mercury(II) gives an alcohol, as with an alkene.
  why: The alcohol that forms first has its OH on a C=C. Such an enol turns into the C=O form, which lies much lower in energy.
  right: The product is a ketone, or ethanal when the alkyne is ethyne. It keeps the alkyne's carbons and has the formula of the alkyne plus one H₂O.
- wrong: H₂ on ordinary palladium stops at the alkene if you wait for the right moment.
  why: The alkene takes up H₂ on that metal as well.
  right: Use Lindlar's catalyst for cis or sodium in ammonia for trans.
```

## Tips

- Lindlar and cis go together: both hydrogens from one side.
- Ozone cuts a triple bond as well, and with water each inner carbon of the C≡C becomes a carboxylic acid group, −CO₂H.
- Sodium, sodium amide and liquid ammonia are dangerous to handle, and bromomethane is a poisonous gas. Plan these routes on paper.

## Reminders

```quarry-remind
- skill: Alkene addition mechanisms
  text: 'The patterns for alkenes carry over: with acid, the new OH or X ends on the more substituted carbon, and a surface adds both hydrogens to one face. What is new is that an OH on a C=C turns into a C=O.'
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/ladder/rung-1-is-the-base-strong-enough
  title: 'Rung 1: is the base strong enough?'
  q: Can methoxide, CH₃O⁻, turn a terminal alkyne into its acetylide ion? Methanol has pKa about 15.5 and the alkyne about 25.
  steps:
  - do: 'Write the reaction: R−C≡C−H + CH₃O⁻ ⇌ R−C≡C⁻ + CH₃OH.'
    because: The base takes H⁺ and becomes its own acid.
  - do: Compare the two acids. Methanol is the stronger one, so the equilibrium lies on the side of the alkyne.
    because: H⁺ ends up with the partner whose acid is weaker, and that is the alkyne.
  - do: On the scale of these pKa values, K = 10^{15.5 − 25} = 10^{−9.5}.
    because: Each unit of pKa is a factor of 10.
  a: No. On the scale of these values K is about 3 × 10^{−10}, so next to no acetylide forms.
  check: "10^{−9.5} = 10^{0.5} × 10^{−10}, and 10^{0.5} is about 3.2. Turn the numbers around for NH₂⁻: 10^{38 − 25} = 10^{13}, which is why NaNH₂ is used."
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/ladder/rung-2-which-half-is-the-halide
  title: 'Rung 2: which half is the halide?'
  q: "4,4-Dimethylpent-2-yne, CH₃−C≡C−C(CH₃)₃, is to be made from an acetylide ion and a halide. Which pair works?"
  steps:
  - do: Cut the bond on each side of C≡C in turn. One cut gives CH₃−C≡C⁻ and (CH₃)₃C−Br. The other gives (CH₃)₃C−C≡C⁻ and CH₃−Br.
    because: Either single bond next to the triple bond could be the new one.
  - do: Keep the second pair.
    because: Bromomethane is open to SN2. The tertiary bromide would lose HBr and give 2-methylpropene.
  a: "3,3-Dimethylbut-1-yne with NaNH₂, then bromomethane"
  check: "6 + 1 = 7 carbons, and 4,4-dimethylpent-2-yne has 5 + 2 = 7. The halide that is used is a methyl halide, and the one that is turned down is tertiary."
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/ladder/rung-3-one-ketone-or-two
  title: 'Rung 3: one ketone or two?'
  q: Water adds, with acid and a mercury(II) salt, to hex-3-yne and to hex-2-yne. How many ketones does each give?
  steps:
  - do: In hex-3-yne, CH₃CH₂−C≡C−CH₂CH₃, the two carbons of the triple bond are alike. OH on either gives hexan-3-one.
    because: The molecule is the same read from either end.
  - do: In hex-2-yne, CH₃−C≡C−CH₂CH₂CH₃, they differ. OH on carbon 2 gives hexan-2-one, and OH on carbon 3 gives hexan-3-one.
    because: Each of the two carbons holds one carbon group, so neither is clearly favored.
  a: Hex-3-yne gives one ketone, hexan-3-one. Hex-2-yne gives two, hexan-2-one and hexan-3-one.
  check: Number hex-3-yne from its other end and carbons 3 and 4 trade places, so their two ketones are one. In hex-2-yne carbons 2 and 3 do not trade places, so there are two. A terminal alkyne has one end with no carbon group, so it gives one main ketone. That is why this reaction is mostly used on terminal and on symmetric alkynes.
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/ladder/rung-4-hbr-once-and-twice
  title: 'Rung 4: HBr, once and twice'
  q: But-1-yne, HC≡C−CH₂−CH₃, takes up HBr. What forms with one HBr for each alkyne, and what with two?
  steps:
  - do: 'First HBr: H goes to carbon 1 and Br to carbon 2, giving CH₂=CBr−CH₂−CH₃.'
    because: 'Markovnikov''s rule holds here too: the charge builds on the more substituted carbon.'
  - do: 'Second HBr: H goes to carbon 1 again, and Br joins carbon 2.'
    because: A lone pair on the first Br can steady a charge on the carbon that holds it, so the charge forms on carbon 2 once more.
  a: 'One HBr: 2-bromobut-1-ene. Two HBr: 2,2-dibromobutane.'
  check: C₄H₆ + 2 HBr = C₄H₈Br₂, and CH₃−CBr₂−CH₂−CH₃ has 3 + 2 + 3 = 8 hydrogens. Both Br atoms are on carbon 2, where the charge formed each time.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/flash/why-can-nanh2-pull-h-from
  q: Why can NaNH₂ pull H⁺ from a terminal alkyne when NaOH cannot?
  a: Ammonia, pKa about 38, is a weaker acid than the alkyne, pKa about 25. Water, pKa about 15.7, is a stronger one.
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/flash/which-halides-can-an-acetylide-ion
  q: Which halides can an acetylide ion join by SN2?
  a: Methyl and primary ones. With secondary and tertiary ones it mostly acts as a base.
- id: organic-chemistry/substitution-elimination-and-additions/alkyne-acidity-and-additions/flash/how-do-you-get-a-cis
  q: How do you get a cis alkene from an alkyne with its triple bond inside the chain, and how a trans one?
  a: 'Cis: H₂ on Lindlar''s catalyst. Trans: sodium in liquid ammonia.'
```
