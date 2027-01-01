---
id: "93674b79-aa45-5392-bae4-11b58baf8279"
slug: practice
title: 'Alcohols, radicals, and spectra: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Alcohols, radicals, and spectra: practice

## Worked examples

```quarry-examples
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/example/one-alcohol-four-flasks
  title: One alcohol, four flasks
  q: Cyclohexanol, C₆H₁₂O, is shared out among four flasks. A gets PCC. B gets NaH and then iodomethane. C gets PBr₃. D gets a little H₂SO₄ and heat. Name the main product in each flask, and say how a spectrum shows that the alcohol has changed.
  steps:
  - do: 'The alcohol is secondary: the carbon with the OH holds one H and two ring carbons.'
    because: Its class decides what each reagent can do.
  - do: 'A: cyclohexanone. The O−H band is gone and a strong band stands near 1,715 cm⁻¹.'
    because: PCC takes the H of the OH and the H of the carbon and leaves a C=O.
  - do: 'B: methoxycyclohexane. The O−H band is gone and there is no C=O band. In the ¹H spectrum a singlet of 3 H stands near 3.3 ppm.'
    because: NaH makes the alkoxide, and its oxygen attacks the CH₃ of iodomethane.
  - do: 'C: bromocyclohexane, C₆H₁₁Br. The molecular ion gives two equal peaks, at 162 and 164.'
    because: "72 + 11 = 83, and 83 + 79 = 162 and 83 + 81 = 164. The two isotopes of bromine are about equally common."
  - do: 'D: cyclohexene. A weak band stands near 1,650 cm⁻¹ and another a little above 3,000.'
    because: Water leaves, then H⁺, and a C=C forms. Its carbons are sp² and hold H.
  a: |-
    A: cyclohexanone
    B: methoxycyclohexane
    C: bromocyclohexane
    D: cyclohexene
    In each of them the broad O−H band has gone.
  check: Count the IHD. Cyclohexanol, B and C have 1, for the ring. A and D have 2, for the ring and one π bond, and those are the two that show a C=O or a C=C.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/example/from-an-alkane-to-a-diol
  title: From an alkane to a diol
  q: 'Methylcyclohexane goes through four steps: (1) Br₂ and light, (2) sodium ethoxide and heat, (3) a peroxy acid, RCO₃H, (4) water with a trace of acid. Give the main product of each step. In the last product, which OH came from the water?'
  visual:
    kind: smiles
    params:
      smiles: CC1CCCCC1
      formula: C7H14
      name: Methylcyclohexane
    caption: 'The start: a ring of six carbons with one CH₃ group.'
    given: true
  steps:
  - do: (1) 1-Bromo-1-methylcyclohexane.
    because: Bromine is choosy, and the ring carbon with the CH₃ holds the one tertiary H.
  - do: (2) 1-Methylcyclohexene.
    because: The bromide is tertiary and ethoxide is a strong base, one that burns skin and eyes, so E2 runs. The C=C inside the ring has three carbon groups on it, and the one outside the ring would have two.
  - do: (3) The epoxide of 1-methylcyclohexene. One of its ring carbons is tertiary and the other secondary.
    because: A peroxy acid puts one oxygen across the C=C.
  - do: (4) Water attacks the tertiary carbon from the face away from the oxygen. The product is trans-1-methylcyclohexane-1,2-diol, in both mirror-image forms.
    because: With acid present, the carbon that bears a positive charge best is attacked, and the opening is anti.
  a: |-
    (1) 1-Bromo-1-methylcyclohexane
    (2) 1-Methylcyclohexene
    (3) Its epoxide
    (4) trans-1-Methylcyclohexane-1,2-diol. The OH on the carbon with the CH₃ came from the water.
  check: 'Follow the formulas: C₇H₁₄, C₇H₁₃Br, C₇H₁₂, C₇H₁₂O, C₇H₁₄O₂. HBr is lost in step 2, O is gained in step 3 and H₂O in step 4. In step 4 the ring oxygen keeps its bond to the secondary carbon, so the OH on the tertiary one is the water''s, and it came from the other face: trans.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/example/does-the-product-fit-its-spectra
  title: Does the product fit its spectra?
  q: 'Ethylbenzene, C₆H₅−CH₂−CH₃, is treated with NBS and light. The product has molecular ion peaks of equal height at 184 and 186. Its ¹H signals are: near 7.3 ppm, 5 H. 5.2 ppm, 1 H, quartet. 2.0 ppm, 3 H, doublet. Which product do you expect, and do the spectra agree?'
  steps:
  - do: 'Expect Br on the carbon next to the ring: C₆H₅−CHBr−CH₃.'
    because: Br• takes a benzylic H, and the radical picks up Br there.
  - do: 'The mass fits: C₈H₉Br is 96 + 9 + 79 = 184, with a partner at 186.'
    because: Two equal peaks 2 units apart mean one Br.
  - do: The quartet of 1 H and the doublet of 3 H are a CH beside a CH₃.
    because: The CH has three neighbors and the CH₃ has one.
  - do: The CH stands at 5.2, further left than a carbon with Br alone would put it.
    because: It has both Br and the benzene ring on it, and the two effects add up.
  a: (1-Bromoethyl)benzene, C₆H₅−CHBr−CH₃. All the spectra agree.
  check: Test the rival C₆H₅−CH₂−CH₂−Br. It has the same mass, and it would show two triplets of 2 H each and no signal of 3 H.
```

## Traps

```quarry-traps
- Letting HO⁻ leave from an alcohol. An OH needs an H⁺ or a tosyl group first.
- Giving the halide to the crowded half of an ether. RO⁻ then makes an alkene.
- Opening an epoxide without looking for acid over the arrow.
- Expecting the steadiest radical to win with chlorine, without counting the hydrogens of each kind.
- Forgetting the second end of an allylic radical.
- Taking the tallest bar of a mass spectrum for the mass of the molecule.
- Reading the lines of an NMR signal as its own hydrogens. The lines count the neighbors, plus one.
```

## Quick checks

```quarry-quick
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/cyclohexanol-or-4-methylphenol-which-one
  q: 'Cyclohexanol or 4-methylphenol: which one dissolves in aqueous NaOH as its ion?'
  a: "4-Methylphenol. Its OH is on a benzene ring, pKa about 10, so HO⁻ takes the H⁺. Cyclohexanol, pKa about 16, keeps it."
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/s-octan-2-ol-is-treated-with
  q: (S)-Octan-2-ol is treated with TsCl and pyridine, and then with sodium azide, NaN₃, in DMSO. Is the azide R or S?
  a: R. TsCl keeps the arrangement, and azide turns it over once. N ranks first on the carbon, as O did, so the letter changes.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/heptan-2-ol-and-chromic-acid-in
  q: 'Heptan-2-ol and chromic acid in water: does the product go on to a carboxylic acid?'
  a: No. It stops at heptan-2-one, because the C=O carbon has no H left to lose.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/2-2-3-trimethyloxirane-meets-sodium-azide-without
  q: "2,2,3-Trimethyloxirane meets sodium azide without acid. To which carbon does the N₃ go?"
  a: To carbon 3, which holds one CH₃ and one H. Carbon 2, with two CH₃ groups, is more crowded.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/a-benzylic-c-h-bond-costs-376
  q: A benzylic C−H bond costs 376 kJ/mol, and H−Br gives back 366. What is ΔH when Br• takes a benzylic H?
  a: "+10 kJ/mol, because 376 − 366 = 10. For a tertiary H it is +34."
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/what-is-the-ihd-of-c6h8cln
  q: What is the IHD of C₆H₈ClN?
  a: "3, because (12 + 2 + 1 − 8 − 1) ÷ 2 = 3."
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/a-molecule-of-c-h-and
  q: A molecule of C, H and one halogen has molecular ion peaks of equal height at 122 and 124. What is its formula?
  a: C₃H₇Br. Equal peaks mean Br, 122 − 79 = 43, and 43 = 3 · 12 + 7.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/quick/into-how-many-lines-is-the
  q: Into how many lines is the CH₂ signal of CH₃−CO−O−CH₂−CH₃ split, and near which shift does it stand?
  a: Four, from the three H of the CH₃ next door. Near 4.1 ppm, because the CH₂ sits on oxygen.
```
