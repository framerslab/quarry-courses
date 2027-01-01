---
id: b1d4e3bb-9290-58ef-97f5-49a931b89d32
slug: overview
title: Alcohols, radicals, and spectra
version: "1.0.0"
contentType: reference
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
  lessons:
  - alcohols-ethers-and-epoxides
  - turning-oh-into-a-leaving-group
  - oxidizing-alcohols
  - building-and-breaking-ethers
  - opening-epoxides
  - radical-chain-reactions
  - radical-selectivity-and-allylic-bromination
  - ihd-mass-spec-ir-and-uv-vis
  - proton-and-carbon-nmr
  - splitting-and-structure-solving
---

# Alcohols, radicals, and spectra

## The story

Many of the substances in this unit are hazardous, and not each one has a warning beside it, so all its reactions stay on paper. This unit has three subjects. The first five lessons follow oxygen: what alcohols, ethers and epoxides are, how to make an OH leave, how to oxidize an alcohol, how to build an ether, and how to open an epoxide. Two lessons then turn to reactions in which electrons move one at a time, and to the question of which hydrogen a radical takes. The last three are about finding out what a molecule is, from its formula and its mass, from the light it takes up, and from the way its hydrogens and carbons answer in a magnet.

## In picture-book words

```quarry-eli5
text: |-
  Picture a workshop where molecules are taken apart and put together. A plain chain of carbons is like a smooth board: there is nothing to hold on to. Fix an oxygen to it, and it has a handle. You can pull at the handle, trade it for another, or join two boards with it.

  A smooth board without a handle needs a spark. A radical is an atom or a group with one single electron, and it wants a partner. It pulls a hydrogen off the chain, and now the chain has the single electron. So the next molecule is pulled in, and the next, until two singles meet.

  In the evening something lies on the bench, and it is far too small to see. So you ask it questions. A scale tells you its mass. Infrared light makes its bonds hum, each kind at its own pitch. A magnet and a radio let each hydrogen say who lives next door. When every answer fits one structure and no other, you know what you made.
visual:
  kind: stage_tiles
  params:
    stages:
    - - A handle
      - R−OH
    - - A spark
      - R•
    - - A question
      - IR, MS, NMR
  caption: 'The three subjects of the unit: molecules with a handle of oxygen, reactions that start with a spark, and the questions that show you what you have.'
```

## The plan

```quarry-plan
know:
- An OH leaves as water, in acid, or as TsO⁻. It does not leave as HO⁻.
- 'Primary alcohol: aldehyde with PCC, carboxylic acid with chromic acid in water. Secondary: ketone. Tertiary: no reaction.'
- 'Epoxide without acid: the less crowded carbon is attacked. With acid: the tertiary or benzylic one. The opening is anti as a rule.'
- 'Radicals, steadiest first: allylic and benzylic, tertiary, secondary, primary, methyl.'
- C=O near 1,715 cm⁻¹, strong. O−H of an alcohol from 3,200 to 3,600, broad.
- n neighbors split an NMR signal into n + 1 lines.
rebuild:
- The halves of a Williamson synthesis. Rebuild them by rubbing out one C−O bond and asking which carbon is open to SN2.
- ΔH of a radical step. Rebuild it as the bond that breaks minus the bond that forms.
- The shares of a halogenation. Rebuild them from number of H times rate.
- The IHD formula. Rebuild it from the 2n + 2 hydrogens of an open chain, and take away two for each ring or π bond.
- The heights of a cluster of lines. Rebuild them by tossing n coins.
sheet:
- 'pKa: alcohol about 16, thiol about 10.6, phenol about 10.'
- 'Rates for one primary, secondary and tertiary H: Cl• 1 : 4 : 5, Br• 1 : 80 : 1,600.'
- IHD = [[2C + 2 + N − H − X|2]].
- 'M and M + 2 at 3 : 1 mean one Cl, at 1 : 1 one Br.'
- '¹H in ppm: alkyl 0.8 to 1.8, beside C=O, C=C or a benzene ring 1.6 to 2.8, on a carbon with O or halogen 2.7 to 4.5, C=C 4.5 to 6.5, benzene ring 6.5 to 8.5, CHO 9 to 10, CO₂H 10 to 13.'
- '¹³C in ppm: alkyl 0 to 50, C−O 50 to 90, C=C and benzene rings 100 to 160, acid, ester and amide 160 to 185, aldehyde and ketone 190 to 220.'
devices:
- 'Crowded side: oxygen. Open side: halogen.'
- 'No acid: room decides. Acid: charge decides.'
- Dots go 0 to 2, 1 to 1, 2 to 0.
- 'Lines less one: the neighbors. Area: the group itself.'
```

## Refreshers

```quarry-refresh
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/oxidation-states-at-carbon
title: Find the oxidation number of a carbon
plain: An oxidation number is a way of keeping books on electrons. For each bond, ask which atom pulls harder, and give it both electrons. For a carbon without a charge this comes down to a short count. Each bond to H counts −1. Each bond to another C counts 0. Each bond to O, N or a halogen counts +1. Add them up. When the sum rises in a reaction, the carbon has been oxidized. When it falls, it has been reduced.
why: Hydrogen pulls on electrons a little less than carbon does, so carbon gains one on paper. Oxygen, nitrogen and the halogens pull harder, so carbon loses one. Between two carbons neither side wins.
steps:
- 'The problem: find the oxidation number of carbon 1 in propan-1-ol, in propanal and in propanoic acid.'
- 'Propan-1-ol, CH₃CH₂−CH₂−OH: one bond to O, two to H, one to C. That is 1 − 2 + 0 = −1.'
- 'Propanal, CH₃CH₂−CH=O: two bonds to O, one to H, one to C. That is 2 − 1 + 0 = +1.'
- 'Propanoic acid, CH₃CH₂−CO₂H: three bonds to O and one to C. That is +3.'
- 'Check: each step up is a rise of 2, and each step trades one bond to H for one bond to O. Losing a −1 and gaining a +1 makes 2.'
tryit:
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/oxidation-states-at-carbon/try/carbon-2-in-propan-2-ol-and
  q: What is the oxidation number of carbon 2 in propan-2-ol, CH₃−CH(OH)−CH₃, and in propanone, CH₃−CO−CH₃?
  a: "0 and +2. In the alcohol, one bond to O and one to H cancel. In propanone there are two bonds to O."
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/oxidation-states-at-carbon/try/water-adds-to-ethene-and-gives
  q: Water adds to ethene, CH₂=CH₂, and gives ethanol. Has the molecule as a whole been oxidized?
  a: No. Each carbon of ethene is −2. In ethanol the CH₂OH is −1 and the CH₃ is −3. The sum is −4 before and after.
counter:
- wrong: The C=O of an aldehyde counts +1, because there is one oxygen.
  why: The count goes by bonds and not by atoms, and a double bond is two bonds.
  right: C=O counts +2. With −1 for the H, the carbon of an aldehyde is at +1.
tips:
- 'A swap of O for a halogen changes nothing: both count +1. So R−OH to R−Br is no oxidation.'
visual:
  kind: value_rows
  params:
    headings:
    - Carbon 1
    - Number
    rows:
    - - CH₂−OH
      - −1
    - - CH=O
      - "+1"
    - - CO₂H
      - "+3"
    focus: []
  caption: Carbon 1 of propan-1-ol, propanal and propanoic acid. The number rises by 2 in each step.
```

```quarry-refresh
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/wavenumber-and-photon-energy
title: Wavelength, wavenumber and energy
plain: Light is a wave, and three numbers describe it. The wavelength, λ, is the length of one wave. The frequency, ν, is how many waves pass in a second, in hertz, Hz. The wavenumber is how many waves fit into one centimeter, in cm⁻¹. Light comes in portions called photons. A short wave has a high frequency, a high wavenumber and much energy in each photon. A long wave has little.
why: All light has one speed in empty space, c = 3.00 · 10^{8} m/s, and λ · ν = c. If the wave is half as long, twice as many pass in a second. The energy of a photon is E = hν, where h is a fixed number, Planck's constant, so twice the frequency means twice the energy.
steps:
- 'The problem: an infrared band stands at 1,700 cm⁻¹. How long is the wave in nanometers, nm, and how does the energy of its photon compare with one at 3,400 cm⁻¹?'
- "1,700 waves fit into 1 cm, and 1 cm is 10^{7} nm."
- So one wave is 10^{7} ÷ 1,700 = 5,900 nm long, rounded.
- "3,400 is twice 1,700, so a photon at 3,400 cm⁻¹ carries twice the energy."
- 'Check: at 3,400 cm⁻¹ the wave is 10^{7} ÷ 3,400 = 2,900 nm long, rounded. That is half as long, and half the length means twice the energy.'
tryit:
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/wavenumber-and-photon-energy/try/which-photon-carries-more-energy-one
  q: Which photon carries more energy, one of 217 nm or one of 450 nm, and how many times more?
  a: The one of 217 nm, about 2.1 times as much, because 450 ÷ 217 = 2.1. The shorter wave carries more.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/wavenumber-and-photon-energy/try/how-long-is-a-radio-wave
  q: How long is a radio wave of 400 MHz? One MHz is 10^{6} Hz.
  a: "0.75 m, because 3.00 · 10^{8} ÷ (4.00 · 10^{8}) = 0.75."
counter:
- wrong: "3,400 cm⁻¹ is a longer wave than 1,700 cm⁻¹, because the number is larger."
  why: The wavenumber counts how many waves fit into a centimeter. The more that fit, the shorter each one is.
  right: A higher wavenumber means a shorter wave and more energy.
tips:
- nm = 10^{7} ÷ cm⁻¹, and cm⁻¹ = 10^{7} ÷ nm. The same division goes both ways.
visual:
  kind: value_rows
  params:
    headings:
    - Kind
    - One wave
    - It moves
    rows:
    - - ultraviolet
      - "217 nm"
      - electrons
    - - infrared
      - "5,900 nm"
      - bonds
    - - radio
      - "0.75 m"
      - nuclear spins
    focus: []
  caption: Three kinds of light this unit uses, from the most energy in a photon to the least.
```

```quarry-refresh
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/from-a-ratio-to-numbers-and-shares
title: From a ratio to numbers and shares
plain: 'A ratio such as 2 : 3 gives you the parts and leaves out the whole. To share out a whole, add the parts, divide the whole by that sum to see how large one part is, and multiply back. To turn the parts into percent, divide each one by the sum and multiply by 100.'
why: A ratio does not change when you multiply every part by one number other than zero. The sum of the parts shows into how many equal portions the whole has to be cut.
steps:
- 'The problem: three signals have areas 1.0 : 1.5 : 1.0, and the molecule has 14 hydrogens. How many belong to each signal?'
- 'Make the parts whole numbers. Multiply by 2: 2 : 3 : 2.'
- 'Add them: 2 + 3 + 2 = 7.'
- One part is 14 ÷ 7 = 2 hydrogens, so the signals stand for 4, 6 and 4.
- 'Check: 4 + 6 + 4 = 14, and 4 ÷ 6 is the same as 1.0 ÷ 1.5.'
tryit:
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/from-a-ratio-to-numbers-and-shares/try/two-signals-have-areas-1-4
  q: 'Two signals have areas 1 : 4, and the molecule has 10 hydrogens. How many belong to each?'
  a: "2 and 8. The parts add up to 5, and 10 ÷ 5 = 2."
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/refresh/from-a-ratio-to-numbers-and-shares/try/two-products-form-in-the-ratio
  q: 'Two products form in the ratio 6 : 10. What percent of the mixture is each?'
  a: "37.5% and 62.5%, because 6 ÷ 16 = 0.375 and 10 ÷ 16 = 0.625."
counter:
- wrong: 'Areas of 1 : 3 mean one hydrogen and three hydrogens.'
  why: "2 and 6, or 3 and 9, stand in the same ratio."
  right: Scale the parts to the number of hydrogens in the formula.
tips:
- Percent shares should add up to 100. A miss of 1 or so may come from rounding, so check the sums before you accept it.
visual:
  kind: value_rows
  params:
    headings:
    - Area
    - Parts
    - H atoms
    rows:
    - - "1.0"
      - "2"
      - "4"
    - - "1.5"
      - "3"
      - "6"
    - - "1.0"
      - "2"
      - "4"
    focus: []
  caption: Seven parts share 14 hydrogens, so each part is 2 hydrogens.
```

## Vocabulary

```quarry-vocab
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/alcohol
  term: alcohol
  plain: A molecule with an OH group on a carbon that has only single bonds.
  like: Water with one hydrogen traded for a carbon group.
  example: Ethanol, CH₃CH₂OH.
  visual:
    kind: smiles
    params:
      smiles: CCO
      formula: C2H6O
      name: Ethanol
    caption: Ethanol, a primary alcohol with two carbons.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/phenol
  term: phenol
  plain: A molecule with an OH group on a carbon of a benzene ring. It gives up its H⁺ far more readily than an alcohol. The simplest one is itself called phenol.
  like: An alcohol whose ring helps to carry the charge.
  example: NaOH takes the H⁺ of phenol, pKa 10, and hardly that of ethanol, pKa 16.
  visual:
    kind: smiles
    params:
      smiles: Oc1ccccc1
      formula: C6H6O
      name: Phenol
    caption: The OH sits on the ring itself.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/ether
  term: ether
  plain: A molecule in which an oxygen stands between two carbon groups, R−O−R.
  like: Water with both hydrogens traded for carbon groups.
  example: Diethyl ether, CH₃CH₂−O−CH₂CH₃.
  visual:
    kind: smiles
    params:
      smiles: CCOCC
      formula: C4H10O
      name: Diethyl ether
    caption: One oxygen with two carbons on either side.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/epoxide
  term: epoxide
  plain: An ether whose oxygen and two carbons form a ring of three atoms. The strain of the ring makes it open readily.
  like: A mousetrap that is set.
  example: "2-Methyloxirane, C₃H₆O."
  visual:
    kind: smiles
    params:
      smiles: CC1CO1
      formula: C3H6O
      name: "2-Methyloxirane"
    caption: Two carbons and an oxygen in a ring, and one CH₃ group on it.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/thiol
  term: thiol
  plain: A molecule with an SH group on carbon, the sulfur twin of an alcohol. It is a stronger acid than an alcohol, with a pKa near 10.6.
  like: An alcohol with a larger atom in the place of oxygen.
  example: Ethanethiol, CH₃CH₂SH.
  visual:
    kind: smiles
    params:
      smiles: CCS
      formula: C2H6S
      name: Ethanethiol
    caption: Ethanol with S in the place of O.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/sulfide
  term: sulfide
  plain: A molecule in which a sulfur stands between two carbon groups, R−S−R′.
  like: An ether with sulfur in the place of oxygen.
  example: Dimethyl sulfide, CH₃−S−CH₃.
  visual:
    kind: smiles
    params:
      smiles: CSC
      formula: C2H6S
      name: Dimethyl sulfide
    caption: Sulfur between two CH₃ groups.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/alkoxide
  term: alkoxide
  plain: The ion RO⁻ that is left when an alcohol has lost its H⁺. It is a strong base and a good nucleophile.
  like: A hand that has let go of one thing and is ready to grab another.
  example: Methanol and NaH give sodium methoxide, CH₃O⁻ Na⁺.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Alcohol
        - CH₃−OH
      - - Add NaH
        - H₂ leaves
      - - Alkoxide
        - CH₃−O⁻
    caption: 'Sodium hydride takes the H⁺ and leaves the alkoxide. On paper only: sodium hydride reacts violently with alcohols and water, and the hydrogen it sets free burns.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/tosylate
  term: tosylate
  plain: A molecule R−OTs, made from an alcohol and tosyl chloride, TsCl. The OTs group leaves as TsO⁻, a very weak base.
  like: A guest who has been handed a coat.
  example: Ethanol, TsCl and pyridine give ethyl tosylate.
  visual:
    kind: smiles
    params:
      smiles: CCOS(=O)(=O)c1ccc(C)cc1
      formula: C9H12O3S
      name: Ethyl tosylate
    caption: The ethyl group is on the left. All the rest, from the oxygen on, leaves as one group.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/hydrate
  term: hydrate
  plain: 'The product of water and a C=O: a carbon that holds two OH groups. An aldehyde in water is partly in this form.'
  like: A closed door that water has opened.
  example: Ethanal and water give CH₃−CH(OH)₂.
  visual:
    kind: smiles
    params:
      smiles: CC(O)O
      formula: C2H6O2
      name: Hydrate of ethanal
    caption: Two OH groups and an H on one carbon, so it can be oxidized once more.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/disulfide
  term: disulfide
  plain: A molecule R−S−S−R, made when two thiols each lose the H on sulfur and join.
  like: Two hooks that catch each other.
  example: Two CH₃SH give CH₃−S−S−CH₃.
  visual:
    kind: smiles
    params:
      smiles: CSSC
      formula: C2H6S2
      name: Dimethyl disulfide
    caption: The bond between the two sulfur atoms is the new one.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/williamson-ether-synthesis
  term: Williamson ether synthesis
  plain: 'A way to make an ether: an alkoxide ion attacks a methyl or primary carbon that holds a leaving group, by SN2.'
  like: Coupling two train cars when only one has the hook that fits.
  example: (CH₃)₃C−O⁻ and CH₃−I give (CH₃)₃C−O−CH₃.
  visual:
    kind: smiles
    params:
      smiles: COC(C)(C)C
      formula: C5H12O
      name: tert-Butyl methyl ether
    caption: The crowded half brought the oxygen, and the CH₃ came from iodomethane.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/homolytic-cleavage
  term: homolytic cleavage
  plain: The breaking of a bond in which each of the two atoms keeps one of its electrons.
  like: Two friends who split the last two coins, one each.
  example: Light splits Br₂ into two Br•.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Before
        - Br−Br
      - - Light
        - one e⁻ each
      - - After
        - Br• + Br•
    caption: The two electrons of the bond part company, one to each atom.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/radical
  term: radical
  plain: An atom or a group with one unpaired electron, shown as a dot.
  like: A single dancer who cuts in on a pair.
  example: Cl• and CH₃•.
  visual:
    kind: value_rows
    params:
      headings:
      - Bromine as
      - Outer e⁻
      - Charge
      rows:
      - - Br•
        - "7"
        - "0"
      - - Br⁻
        - "8"
        - −1
      focus:
      - 1
    caption: A bromine radical has seven outer electrons and no charge. A bromide ion has eight.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/chain-reaction
  term: chain reaction
  plain: A reaction whose repeating steps give back the particle that they use, so that one start changes many molecules.
  like: A relay in which the baton never leaves the track.
  example: Bromine and ethane under light.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[X•] -->|+ R−H| B[R•]
          B -->|+ X₂| C[X•]
      title: Used and given back
    caption: The halogen atom X• that starts a turn is there again at the end of it.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/fishhook-arrow
  term: fishhook arrow
  plain: A curved arrow with half a head. It shows the move of one electron.
  like: A hook that is made to catch one fish.
  example: Br−Br → 2 Br• is drawn with two of them.
  visual:
    kind: value_rows
    params:
      headings:
      - Arrow
      - It moves
      rows:
      - - full head
        - two electrons
      - - half head
        - one electron
      focus:
      - 2
    caption: The head of the arrow tells you how many electrons move.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/bond-dissociation-energy
  term: bond dissociation energy
  plain: The energy it takes to split one mole of a bond evenly, so that each atom keeps one electron.
  like: The price of a pair of scissors for that bond.
  example: "439 kJ/mol for CH₃−H and 194 for Br−Br."
  visual:
    kind: vega_lite
    params:
      spec:
        title: Energy to split it, in kJ/mol
        data:
          values:
          - b: Br−Br
            e: 194
          - b: Cl−Cl
            e: 243
          - b: H−Br
            e: 366
          - b: CH₃−H
            e: 439
        mark: bar
        encoding:
          x:
            field: b
            type: nominal
            title: Bond
          "y":
            field: e
            type: quantitative
            title: kJ/mol
    caption: 'The bond between two halogen atoms is the weak one, and the halogen takes up the light, so it is the bond that light splits: Br−Br 194, Cl−Cl 243, H−Br 366, CH₃−H 439.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/selectivity
  term: selectivity
  plain: How strongly a reagent prefers one kind of place in a molecule over another.
  like: A picky eater against one who takes whatever is on the table.
  example: Br• takes a tertiary H about 1,600 times as fast as a primary one, Cl• about 5 times.
  visual:
    kind: value_rows
    params:
      headings:
      - Radical
      - "3° against 1°"
      rows:
      - - Cl•
        - "5 times"
      - - Br•
        - "1,600 times"
      focus:
      - 2
    caption: How much faster one tertiary (3°) H is taken than one primary (1°) H.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/hammond-s-postulate
  term: Hammond's postulate
  plain: The top of the climb in a step resembles whichever end of the step is closer to it in energy.
  like: Near the end of a walk the land looks like the place you are going to.
  example: The uphill step of Br• has a top that resembles the carbon radical.
  visual:
    kind: value_rows
    params:
      headings:
      - The step runs
      - The top is like
      rows:
      - - downhill (Cl•)
        - the start
      - - uphill (Br•)
        - the products
      focus: []
    caption: Where the top of the climb lies, for the step that takes an H from carbon.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/index-of-hydrogen-deficiency
  term: index of hydrogen deficiency
  plain: The number of rings plus π bonds in a molecule, worked out from its formula. IHD for short.
  like: Counting the empty seats to see how many people stayed home.
  example: 'C₆H₁₀: (12 + 2 − 10) ÷ 2 = 2.'
  visual:
    kind: smiles
    params:
      smiles: C1=CCCCC1
      formula: C6H10
      name: Cyclohexene
    caption: 'One ring and one C=C: an IHD of 2.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/molecular-ion
  term: molecular ion
  plain: The whole molecule with one electron knocked out, as it forms in the mass spectra of this unit. Its peak shows the mass of the molecule. Written M.
  like: The parcel on the scale before anybody opens it.
  example: Propanone, C₃H₆O, gives its molecular ion at 58.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Molecule
        - C₃H₆O
      - - One e⁻ out
        - C₃H₆O⁺
      - - Weighed
        - m/z 58
    caption: 'Propanone in a mass spectrometer: 36 + 6 + 16 = 58.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/base-peak
  term: base peak
  plain: The tallest bar in a mass spectrum, which belongs to the ion that the instrument counted most often. That ion is often a piece of the molecule.
  like: The song played most, not the longest one.
  example: Propanone, mass 58, has its base peak at 43, CH₃CO⁺.
  visual:
    kind: value_rows
    params:
      headings:
      - Bar
      - m/z
      - Ion
      rows:
      - - base peak
        - "43"
        - CH₃CO⁺
      - - M
        - "58"
        - C₃H₆O⁺
      focus:
      - 1
    caption: 'Two bars of propanone. The tallest is a piece, 15 units lighter than the molecule: a CH₃ was lost.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/wavenumber
  term: wavenumber
  plain: The number of waves that fit into one centimeter, written cm⁻¹. A higher wavenumber means more energy in a photon.
  like: How many fence posts stand along one stretch of road.
  example: The C=O of a ketone takes up light near 1,715 cm⁻¹.
  visual:
    kind: value_rows
    params:
      headings:
      - cm⁻¹
      - One wave
      rows:
      - - "1,000"
        - "10,000 nm"
      - - "2,000"
        - "5,000 nm"
      - - "4,000"
        - "2,500 nm"
      focus: []
    caption: Twice the wavenumber, half the wavelength.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/beer-lambert-law
  term: Beer-Lambert law
  plain: A = εbc. In a dilute solution, the absorbance A grows in step with the concentration c and the width b of the cell. ε belongs to the compound and the wavelength.
  like: Two layers of tinted glass darken twice as much as one, on this scale.
  example: ε = 1,000, b = 1 cm and c = 0.0005 mol/L give A = 0.5.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Absorbance, with ε = 1,000
        data:
          values:
          - c: 0
            a: 0
          - c: 0.25
            a: 0.25
          - c: 0.5
            a: 0.5
          - c: 0.75
            a: 0.75
          - c: 1
            a: 1
        mark: line
        encoding:
          x:
            field: c
            type: quantitative
            title: c in thousandths mol/L
          "y":
            field: a
            type: quantitative
            title: Absorbance A
    caption: 'In a cell 1 cm wide the absorbance is a straight line through zero: 0.5 at 0.0005 mol/L, and 1 at 0.001.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/nuclear-magnetic-resonance
  term: nuclear magnetic resonance
  plain: The answer of atomic nuclei in a strong magnet to radio waves of the right frequency. It shows the surroundings of each hydrogen or carbon. NMR for short.
  like: A choir in which each singer's pitch tells you where they stand.
  example: The ¹H NMR spectrum of propanone has one signal, near 2.2 ppm.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Magnet
        - two states
      - - Radio wave
        - flips them
      - - Spectrum
        - shows where
    caption: Three steps from a sample to a spectrum.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/chemical-shift
  term: chemical shift
  plain: 'The place of an NMR signal, δ, in ppm: its frequency minus that of the TMS signal, in Hz, divided by the frequency of the instrument in MHz.'
  like: A house number that is the same on every map.
  example: "868 Hz from TMS at 400 MHz is 2.17 ppm."
  visual:
    kind: value_rows
    params:
      headings:
      - Instrument
      - From TMS
      - δ
      rows:
      - - "400 MHz"
        - "868 Hz"
        - "2.17 ppm"
      - - "600 MHz"
        - "1,302 Hz"
        - "2.17 ppm"
      focus: []
    caption: Propanone in two instruments. The distance in Hz changes, and δ does not.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/integration
  term: integration
  plain: The areas under the signals of a ¹H spectrum. They stand in the ratio of the numbers of hydrogens.
  like: Weighing bags of equal coins to compare how many are in each.
  example: 'CH₃−O−CH₂−CO−CH₃ gives areas 3 : 2 : 3.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Area of each signal
        data:
          values:
          - g: OCH₃
            "n": 3
          - g: CH₂
            "n": 2
          - g: COCH₃
            "n": 3
        mark: bar
        encoding:
          x:
            field: g
            type: nominal
            title: Group
          "y":
            field: "n"
            type: quantitative
            title: Hydrogens
    caption: "1-Methoxypropan-2-one: 3, 2 and 3 hydrogens, and areas in the same ratio."
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/splitting
  term: splitting
  plain: The breaking up of an NMR signal into a cluster of lines by the hydrogens next door. n equal neighbors make n + 1 lines.
  like: 'Tossed coins: three coins can show four different numbers of heads.'
  example: In CH₃−CHCl₂ the CH₃ is a doublet and the CH a quartet.
  visual:
    kind: value_rows
    params:
      headings:
      - Neighbors
      - Lines
      - Name
      rows:
      - - "0"
        - "1"
        - singlet
      - - "1"
        - "2"
        - doublet
      - - "2"
        - "3"
        - triplet
      - - "3"
        - "4"
        - quartet
      focus: []
    caption: One line more than there are neighbors.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/term/coupling-constant
  term: coupling constant
  plain: The gap in Hz between one line of a split NMR signal and the next, written J. Two signals that split each other share it.
  like: The grip of a handshake, equal from both sides.
  example: 'Lines at 380.8, 388.0 and 395.2 Hz: J = 7.2 Hz.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: A triplet with J = 7 Hz
        data:
          values: []
        encoding:
          x:
            field: d
            type: quantitative
            title: Hz from the middle
            scale:
              domain:
              - -15
              - 15
          "y":
            field: h
            type: quantitative
            title: height
            scale:
              domain:
              - 0
              - 3
        layer:
        - mark: line
          data:
            values:
            - d: -15
              h: 0
            - d: -7
              h: 0
            - d: -7
              h: 1
            - d: -7
              h: 0
            - d: 0
              h: 0
            - d: 0
              h: 2
            - d: 0
              h: 0
            - d: 7
              h: 0
            - d: 7
              h: 1
            - d: 7
              h: 0
            - d: 15
              h: 0
        - mark: text
          data:
            values:
            - d: -7
              h: 1
              t: −7
            - d: 0
              h: 2
              t: "0"
            - d: 7
              h: 1
              t: "+7"
          encoding:
            text:
              field: t
    caption: 'Three lines, 1 : 2 : 1, with 7 Hz from each to the next.'
```
