---
id: "2ed0ca46-dd5b-5a36-bb3a-3bbc8d655329"
slug: practice
title: 'Substitution, elimination, additions: practice'
version: "1.0.0"
contentType: exercise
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
---

# Substitution, elimination, additions: practice

## Worked examples

```quarry-examples
- id: organic-chemistry/substitution-elimination-and-additions/example/moving-a-bromine-inward
  title: Moving a bromine one carbon inward
  q: Plan two steps that turn 1-bromohexane into 2-bromohexane.
  steps:
  - do: 'Eliminate HBr with potassium tert-butoxide: hex-1-ene.'
    because: The carbon is primary, so it takes a bulky base to get mostly E2 and not SN2.
  - do: 'Add HBr with no peroxide: 2-bromohexane.'
    because: H⁺ goes to the CH₂ end and leaves a secondary cation on carbon 2, which bromide joins.
  a: "1. (CH₃)₃C−OK, 2. HBr"
  check: HBr left in step 1 and came back in step 2, so the formula is C₆H₁₃Br at both ends. The new chiral center on carbon 2 forms in both mirror-image arrangements.
- id: organic-chemistry/substitution-elimination-and-additions/example/moving-a-bromine-to-the-end
  title: Moving a bromine to the end
  q: Plan two steps that turn 2-bromo-2,3-dimethylbutane into 1-bromo-2,3-dimethylbutane.
  steps:
  - do: 'Eliminate HBr with potassium tert-butoxide: 2,3-dimethylbut-1-ene.'
    because: The bulky base takes an H from an outer methyl group. The inner H on carbon 3 would lead to 2,3-dimethylbut-2-ene.
  - do: 'Add HBr with a peroxide: 1-bromo-2,3-dimethylbutane.'
    because: A bromine atom joins the CH₂ end first, so Br stays on the less substituted carbon.
  a: "1. (CH₃)₃C−OK, 2. HBr with a peroxide"
  check: Change either choice and it fails. With ethoxide in step 1 the main alkene has no CH₂ end. Without the peroxide in step 2 the bromine goes back to carbon 2.
- id: organic-chemistry/substitution-elimination-and-additions/example/reading-the-evidence
  title: Reading the evidence
  q: "3-Chloro-2-methylpentane reacts with ethanol. The main ether has its oxygen on carbon 2, though chloride was on carbon 3, and the rate follows the concentration of the chloride alone. Which path is it, and what is the ether?"
  steps:
  - do: The rate law is rate = k[RX], and the solvent is a weak base and a weak nucleophile, so the path is SN1.
    because: Ethanol comes in after the slow step.
  - do: Loss of chloride gives (CH₃)₂CH−CH⁺−CH₂−CH₃, a secondary cation.
    because: Carbon 3 is joined to carbons 2 and 4.
  - do: 'The H of carbon 2 moves to carbon 3: (CH₃)₂C⁺−CH₂−CH₂−CH₃.'
    because: Carbon 2 is joined to three carbons, so the new cation is tertiary.
  - do: Ethanol joins carbon 2 and loses H⁺.
    because: The nucleophile goes to the carbon with the charge.
  a: SN1 with a 1,2-shift. The ether is 2-ethoxy-2-methylpentane.
  check: SN2 would have put the oxygen on carbon 3, where chloride was. An oxygen on carbon 2 needs a cation that moved.
- id: organic-chemistry/substitution-elimination-and-additions/example/from-ethyne-to-a-trans-alkene
  title: From ethyne to a trans alkene
  q: Plan a route from ethyne, HC≡CH, to trans-hept-3-ene, with halides of no more than three carbons.
  steps:
  - do: 'Read the target: CH₃CH₂−CH=CH−CH₂CH₂CH₃. The C=C joins an ethyl and a propyl group.'
    because: The two carbons of ethyne become the two carbons of the C=C.
  - do: 'NaNH₂, then bromoethane: but-1-yne.'
    because: One end of ethyne loses H⁺ and joins the primary halide.
  - do: 'NaNH₂, then 1-bromopropane: hept-3-yne.'
    because: But-1-yne has one H left on its triple bond, so the other end can be lengthened too.
  - do: 'Sodium in liquid ammonia: trans-hept-3-ene.'
    because: The two hydrogens end on opposite sides.
  a: "1. NaNH₂, 2. CH₃CH₂Br, 3. NaNH₂, 4. CH₃CH₂CH₂Br, 5. Na in liquid NH₃"
  check: 'Cut the product with ozone in your head: propanal, 3 carbons, and butanal, 4 carbons, make 7. The route brought in 2 + 2 + 3 = 7. Cis-hept-3-ene would give the same pieces. Sodium in ammonia is what makes it trans.'
```

## Traps

```quarry-traps
- Letting a tertiary carbon react by SN2, or a methyl or ordinary primary carbon by SN1.
- Changing R to S by habit after SN2. The arrangement always inverts, but the letter depends on the ranks of the new groups.
- Missing a 1,2-shift. Check for one each time a secondary cation forms, in SN1, in E1 and when HX or acidic water adds to an alkene.
- Choosing the E2 product on a ring from a flat drawing, without asking which hydrogens are axial.
- Using acid and water to make an alcohol from an alkene whose cation would shift, when oxymercuration would keep the skeleton.
- Overlooking a peroxide written over the arrow. It turns the addition of HBr around, and no other HX.
- Losing carbons in a drawing. Count them before and after every step, above all when ozone cuts a ring.
```

## Quick checks

```quarry-quick
- id: organic-chemistry/substitution-elimination-and-additions/quick/which-reacts-faster-with-iodide-ion
  q: Which reacts faster with iodide ion by SN2, bromoethane or 2-bromopropane?
  a: Bromoethane. Its carbon with Br is primary, and that of 2-bromopropane is secondary.
- id: organic-chemistry/substitution-elimination-and-additions/quick/a-swap-gives-only-the-inverted
  q: A swap at a chiral carbon gives only the inverted form. SN1 or SN2?
  a: SN2. A flat cation would have given both forms.
- id: organic-chemistry/substitution-elimination-and-additions/quick/cyanide-attacks-1-bromobutane-faster-in
  q: Cyanide ion attacks 1-bromobutane. Is it faster in methanol or in DMSO?
  a: In DMSO, which is aprotic and leaves the ion nearly bare.
- id: organic-chemistry/substitution-elimination-and-additions/quick/2-chloro-2-methylpropane-meets-sodium-hydroxide
  q: "2-Chloro-2-methylpropane meets concentrated sodium hydroxide in ethanol. Which path, and which alkene?"
  a: E2, giving 2-methylpropene. The carbon is tertiary, so SN2 is closed.
- id: organic-chemistry/substitution-elimination-and-additions/quick/hbr-adds-to-2-methylpropene-which
  q: HBr adds to 2-methylpropene, (CH₃)₂C=CH₂. Which carbon takes the Br?
  a: The one with the two methyl groups, because H on the CH₂ end leaves a tertiary cation there.
- id: organic-chemistry/substitution-elimination-and-additions/quick/how-do-you-turn-hex-1
  q: How do you turn hex-1-ene into hexan-1-ol?
  a: 'Hydroboration, then oxidation: 1. BH₃, 2. H₂O₂ and HO⁻. It puts OH on the less substituted carbon.'
- id: organic-chemistry/substitution-elimination-and-additions/quick/cyclohexene-takes-up-br2-are-the
  q: Cyclohexene takes up Br₂. Are the two bromines cis or trans?
  a: Trans, because bromine adds anti.
- id: organic-chemistry/substitution-elimination-and-additions/quick/water-acid-and-a-mercury-ii
  q: Water, acid and a mercury(II) salt act on propyne, CH₃−C≡C−H. What is the product?
  a: Propanone (acetone). OH joins the inner carbon, and the enol turns into the C=O form.
```
