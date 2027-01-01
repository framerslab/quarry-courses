---
id: "6a493683-84e8-5cc0-a94e-aa2e515523b6"
slug: ihd-mass-spec-ir-and-uv-vis
title: IHD, mass spec, IR, and UV-Vis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# IHD, mass spec, IR, and UV-Vis

## In plain words

How do you find out what a molecule is, when it is far too small to see? You question it, as a detective questions witnesses. First you count. A formula alone tells you how many rings and double bonds the molecule must hold, because each of them costs it two hydrogens. That count is the **index of hydrogen deficiency**, or IHD. Then you measure. A mass spectrometer weighs the molecule. Infrared light, IR, makes its bonds vibrate, and each kind of bond answers at its own place. Ultraviolet and visible light, UV-Vis, shows whether double bonds stand in a conjugated row, and roughly how long the row is. No single witness names the molecule. Together they leave few suspects.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - You use
  - You learn
  rows:
  - - the formula
    - rings + π bonds
  - - the mass peaks
    - mass, Cl, Br, N
  - - infrared
    - kinds of bond
  - - ultraviolet
    - conjugated row
  focus:
  - 1
caption: Start with the marked row. The formula costs no measurement beyond itself, and it tells you what to look for in the other three.
```

![Values compared in marked rows](./assets/diagrams/ihd-mass-spec-ir-and-uv-vis-picture-1.svg)

## Why it works

A chain of n carbons with single bonds only holds 2n + 2 hydrogens: two on each carbon, and one more at each end. To close a ring, or to make a π bond, two atoms each give up a hydrogen, so each ring and each π bond costs two. A halogen sits where a hydrogen could be, so it is counted like one. An oxygen fits between two atoms and changes nothing. A nitrogen makes three bonds, so it brings room for one hydrogen more. Put together, these give the formula of the rule.

## The rule

IHD = [[2C + 2 + N − H − X|2]], where each letter is a number of atoms and X counts all the halogens. O and S are left out. The formula is for a neutral molecule with all its electrons paired and the usual number of bonds: four on C, three on N, two on O and S, one on H and X. IHD = rings + π bonds. In a mass spectrum, two molecular peaks 2 units apart at about 3 : 1 mean one Cl, and at about 1 : 1 one Br. An odd whole-number mass of the molecular ion means an odd number of N. In UV-Vis, A = εbc for a dilute solution.

## How to do it

1. Work out the IHD. An IHD of 4 or more makes you look for a benzene ring.
2. Read the mass of the molecule at the right-hand end of the mass spectrum, where the molecular ion stands if it shows. Some molecules break up so readily that it is missing. Look for a partner 2 units higher, and for an odd mass.
3. In the IR, look near 1,700 cm⁻¹ first (C=O?), then above 3,200 (O−H or N−H?), then near 2,200 (a triple bond?), and then at the line at 3,000.
4. Give each unit of the IHD a place: a C=O, a ring, a C=C.
5. Write down the pieces you are sure of, and leave the rest to NMR, the subject of the next two lessons.

## Table

```quarry-table
head:
- IR zone, cm⁻¹
- Look of the band
- Bond
- Found in
rows:
- - "3,200 to 3,600"
  - strong, broad
  - O−H
  - alcohol, phenol
- - "2,500 to 3,300"
  - very broad
  - O−H
  - carboxylic acid
- - "3,300 to 3,500"
  - narrower than O−H
  - N−H
  - 'amine or amide: two bands for NH₂, one for NH'
- - about 3,300
  - sharp
  - ≡C−H
  - alkyne with its triple bond at the end
- - "3,000 to 3,100"
  - weak to medium
  - H on an sp² carbon
  - alkene, benzene ring
- - "2,850 to 3,000"
  - strong
  - H on an sp³ carbon
  - most organic molecules
- - "2,100 to 2,260"
  - sharp; C≡C weak, or absent when both sides are alike; C≡N medium to strong
  - C≡C, C≡N
  - alkyne, nitrile
- - "1,650 to 1,820"
  - strong
  - C=O
  - ester about 1,735, aldehyde 1,725, ketone 1,715, acid 1,710, amide 1,650
- - "1,600 to 1,680"
  - weak to medium
  - C=C
  - alkene; a benzene ring near 1,600
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/example
title: Four clues, one skeleton
q: 'A compound has the formula C₈H₇ClO. Its molecular ion gives peaks at 154 and 156, about 3 : 1. The tallest peak is at 139, with a partner at 141, again about 3 : 1. The IR spectrum has a strong band near 1,690 cm⁻¹ and none above 3,100. Which pieces does the molecule hold, and how are they joined?'
steps:
- do: IHD = [[2 · 8 + 2 − 7 − 1|2]] = 5.
  because: The one Cl counts like an H, and the O is left out. Five is enough for a benzene ring, which takes four, and one π bond more.
- do: The band at 1,690 is a C=O with a ring or a C=C beside it, and there is no O−H. So a benzene ring with a C=O on it uses up the 5.
  because: A conjugated C=O absorbs near 1,685, a little below the usual 1,715.
- do: From 154 to 139 the molecule loses 15, which fits a CH₃. With the band at 1,690 it most likely sat on the C=O.
  because: "12 + 3 = 15. The bond beside a C=O breaks readily in the ion, so CH₃−C=O is the best fit."
- do: The Cl is on the ring.
  because: 'The piece at 139 and 141 is again 3 : 1, so it has kept the Cl. The C=O already holds the CH₃ and the ring, which leaves the ring as the only place for the Cl.'
a: 'Most likely a benzene ring that holds Cl and CH₃−C=O: CH₃−CO−C₆H₄−Cl. These clues do not say which ring carbon holds the Cl, and an NMR spectrum would confirm the pieces.'
check: 'Add up CH₃, CO, C₆H₄ and Cl: C₈H₇ClO, with mass 96 + 7 + 35 + 16 = 154. The isomer C₆H₅−CO−CH₂Cl has no CH₃. It would lose CH₂Cl, 49 units, and leave 105.'
```

## The trap

Taking the tallest bar of a mass spectrum for the molecule. The tallest is the base peak, and it may be a piece. The molecular ion, when it shows, stands at the right-hand end, and any partner beyond it comes from a heavier isotope.

## Other ways to see it

```quarry-ways
- label: With three molecules of six carbons
  text: 'An open chain of six carbons with single bonds only is C₆H₁₄. Cyclohexane, C₆H₁₂, lacks two hydrogens: one ring. Benzene, C₆H₆, lacks eight: one ring and three π bonds, four in all. Count the missing hydrogens and halve the number.'
  visual:
    kind: value_rows
    params:
      headings:
      - Molecule
      - H missing
      - IHD
      rows:
      - - hexane
        - "0"
        - "0"
      - - cyclohexane
        - "2"
        - "1"
      - - benzene
        - "8"
        - "4"
      focus: []
    caption: The IHD is half the number of missing hydrogens.
- label: As balls on springs
  text: A light ball on a stiff spring shakes fast, and a heavy ball on a slack spring shakes slowly. Hydrogen is the lightest atom, so bonds to H lie highest in the IR spectrum. A triple bond is stiffer than a double one, so C≡C lies above C=C.
```

## Going further

```quarry-parts
- title: 'Weigh it: the mass spectrum'
  plain: A mass spectrometer knocks one electron out of a molecule, as a rule with a beam of fast electrons. What is left is a positive ion with the whole mass of the molecule, called the **molecular ion** and written M. Many of these ions then break, and the charged pieces are weighed too. The spectrum is a row of bars. How far a bar stands to the right shows its mass divided by its charge, m/z. The charge is nearly always 1, so you can read m/z as the mass. The height shows how many such ions there were. The tallest bar is called the **base peak**. It is often a piece, not the molecule.
  facts:
  - 'One Cl: M and M + 2 in a ratio of about 3 : 1, because about 76% of chlorine atoms are ³⁵Cl and 24% are ³⁷Cl.'
  - 'One Br: M and M + 2 about equal, because about 51% of bromine atoms are ⁷⁹Br and 49% are ⁸¹Br.'
  - N has an even mass, 14, and an odd number of bonds, 3. That is why an odd number of N makes the mass of a molecule odd.
  - A gap of 15 below M points to a lost CH₃, 18 to H₂O, which is common for alcohols, and 29 to CH₃CH₂ or CHO.
  - In a hydrocarbon, a strong peak at 91 is most often C₇H₇⁺, a sign of a benzene ring with a carbon on it.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Share of the atoms, in percent
        data:
          values:
          - i: ³⁵Cl
            p: 76
          - i: ³⁷Cl
            p: 24
          - i: ⁷⁹Br
            p: 51
          - i: ⁸¹Br
            p: 49
        mark: bar
        encoding:
          x:
            field: i
            type: nominal
            title: Isotope
          "y":
            field: p
            type: quantitative
            title: Percent
    caption: 'Chlorine: 76 to 24, about 3 : 1. Bromine: 51 to 49, about 1 : 1. A molecule with one such atom shows the same pair of heights.'
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/weigh-it-the-mass-spectrum/example
    title: A pair at 150 and 152
    q: A molecule of C, H and one halogen gives two molecular ion peaks of equal height, at 150 and 152, and a strong peak at 71. What is its formula?
    steps:
    - do: Two equal peaks 2 units apart mean one Br.
      because: '³⁵Cl and ³⁷Cl would give 3 : 1.'
    - do: "150 − 79 = 71, so the strong peak is what is left when Br goes."
      because: The lighter peak of the pair holds ⁷⁹Br.
    - do: "71 = 5 · 12 + 11, so the piece is C₅H₁₁."
      because: Six carbons would weigh 72.
    a: C₅H₁₁Br
    check: 'The heavier peak agrees: 152 − 81 = 71. And the IHD is (10 + 2 − 11 − 1) ÷ 2 = 0, an open chain.'
- title: 'Make the bonds vibrate: IR'
  plain: The atoms of a bond swing in and out all the time, and a bond takes up infrared light that swings at the same pace. The scale is the **wavenumber**, the number of waves that fit into one centimeter, written cm⁻¹. A higher wavenumber means more energy. The spectrum runs from high numbers on the left to low ones on the right, and on the usual chart, which plots the light that gets through, each band that is taken up points down. Read the part above 1,500 first. There each zone belongs mostly to one kind of bond, so it points to the functional groups that are there. The crowded part below 1,500 is called the fingerprint region. It differs from compound to compound, mirror-image forms apart, and it is used to compare a sample with a known one.
  facts:
  - 'The line at 3,000 divides most C−H bonds: H on an sp³ carbon a little below, H on the sp² carbon of an alkene or a benzene ring a little above. The H of a CHO is an exception, near 2,720 and 2,820.'
  - A C=O next to a C=C or a benzene ring absorbs some 30 cm⁻¹ lower than one that stands alone.
  - A bond shows only if the swing changes the way charge is spread in the molecule. The C≡C of but-2-yne, CH₃−C≡C−CH₃, is the same on both sides, and its band is missing.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Typical place of a band, in cm⁻¹
        data:
          values:
          - b: C=C
            w: 1650
          - b: C=O
            w: 1715
          - b: C≡N
            w: 2250
          - b: C−H
            w: 2950
          - b: N−H
            w: 3400
        mark: bar
        encoding:
          x:
            field: b
            type: nominal
            title: Bond
          "y":
            field: w
            type: quantitative
            title: Wavenumber in cm⁻¹
    caption: 'One typical value for each bond: C=C 1,650, C=O 1,715, C≡N 2,250, C−H on an sp³ carbon 2,950 and N−H 3,400.'
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/make-the-bonds-vibrate-ir/example
    title: Three bottles of C₄H₈O
    q: Three bottles hold butan-2-one, but-3-en-1-ol, CH₂=CH−CH₂CH₂−OH, and tetrahydrofuran, a ring of four CH₂ groups and an O. Bottle 1 shows a broad band near 3,300 and a weak one near 1,645. Bottle 2 shows neither of these and no strong band near 1,715. Bottle 3 shows a strong band near 1,715. Which is which?
    steps:
    - do: Bottle 3 is butan-2-one.
      because: The band near 1,715 is a C=O.
    - do: Bottle 1 is but-3-en-1-ol.
      because: The broad band is an O−H, and the weak one a C=C.
    - do: Bottle 2 is tetrahydrofuran.
      because: It has no O−H, no C=C and no C=O.
    a: "1: but-3-en-1-ol\n2: tetrahydrofuran\n3: butan-2-one"
    check: 'C₄H₈O has an IHD of (8 + 2 − 8) ÷ 2 = 1. Each isomer uses it up in its own way: a C=C, a ring and a C=O.'
- title: 'Shine ultraviolet light on it: UV-Vis'
  plain: Ultraviolet and visible light lift an electron to a higher orbital. In a row of C=C bonds the strong band comes from the jump between the highest filled orbital of the row, called the HOMO, and the lowest empty one, the LUMO. The longer the row, the closer these two lie. A smaller gap asks for less energy, and that means a longer wavelength. The wavelength that is taken up most is written λ_{max}. A single C=C takes up light below 200 nm, where ordinary instruments do not look. So a strong band above that is a sign of a conjugated row. A C=O alone gives only a weak one, near 280 nm.
  facts:
  - β-Carotene, the color of carrots, has 11 C=C in a row. It takes up blue light, near 450 nm, and looks orange.
  - 'The **Beer-Lambert law**: A = εbc. A is the absorbance, ε a number that belongs to the compound at that wavelength, b the width of the cell in cm, and c the concentration in mol/L.'
  - So twice the concentration gives twice the absorbance.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Wavelength taken up most, in nm
        data:
          values:
          - "n": "1"
            l: 171
          - "n": "2"
            l: 217
          - "n": "3"
            l: 258
          - "n": "4"
            l: 290
        mark: bar
        encoding:
          x:
            field: "n"
            type: nominal
            title: Number of C=C in the row
          "y":
            field: l
            type: quantitative
            title: Wavelength in nm
    caption: Ethene 171 nm, buta-1,3-diene 217, hexa-1,3,5-triene 258 and octa-1,3,5,7-tetraene 290. Each C=C added to the row moves the band to a longer wavelength.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/shine-ultraviolet-light-on-it-uv/example
    title: How much diene?
    q: A solution of buta-1,3-diene in a cell 1.0 cm wide has an absorbance of 0.42 at 217 nm. Take ε there as 21,000 L/(mol·cm). What is its concentration? Would penta-1,4-diene, CH₂=CH−CH₂−CH=CH₂, at the same concentration read the same?
    steps:
    - do: c = A ÷ (εb) = 0.42 ÷ (21,000 · 1.0) = 2.0 · 10^{−5} mol/L.
      because: Solve A = εbc for c.
    - do: Penta-1,4-diene would read close to zero.
      because: Its CH₂ in the middle breaks the row, so it absorbs like two separate C=C, below 200 nm.
    a: "2.0 · 10^{−5} mol/L. No, the other diene would read close to zero."
    check: 'Put it back: 21,000 · 1.0 · 2.0 · 10^{−5} = 0.42. In penta-1,4-diene the CH₂ has no p orbital, so the longest row is one C=C, and ethene, with one C=C, takes up most at 171 nm.'
```

## Common mistakes

```quarry-counter
- wrong: An IHD of 4 proves a benzene ring.
  why: Four C=C in an open chain, or two C≡C, count 4 as well.
  right: Take it as a hint. A band near 1,600 cm⁻¹, C−H bands above 3,000 and NMR signals near 7 ppm together make a benzene ring very likely.
- wrong: A C=O band together with a very broad O−H band means a ketone and an alcohol.
  why: In a carboxylic acid the two stand on one carbon, and pairs of acid molecules hold each other by strong hydrogen bonds. That spreads the O−H band from about 3,300 down to 2,500.
  right: If the broad band runs down over the C−H bands, think of CO₂H. If it stands apart above 3,200, think of an alcohol.
```

## Tips

- For a neutral molecule, an IHD that comes out negative, or with a half in it, means that an atom was miscounted.
- Look for the C=O band first. It is strong, it stands alone, and whether it is there or not halves the list of suspects.

## Reminders

```quarry-remind
- skill: Read a skeletal structure and find its functional groups
  text: 'Each zone of the IR table stands for one bond of a functional group: O−H for an alcohol, C≡N for a nitrile, C=O for the carbonyl groups.'
- skill: 'Hybridization and resonance: find the conjugated row'
  text: Double bonds are in one row only if single bonds alternate with them. One sp³ carbon between them breaks the row.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/ladder/rung-1-count-for-a-hydrocarbon
  title: 'Rung 1: count for a hydrocarbon'
  q: Find the IHD of C₇H₁₂, and name two ways to use it up.
  steps:
  - do: IHD = [[2 · 7 + 2 − 12|2]] = 2.
    because: There is no N and no halogen.
  - do: Two units can be one C≡C, or one ring and one C=C.
    because: A triple bond holds two π bonds. A ring counts one and a C=C counts one.
  a: "2. For example hept-1-yne, or 1-methylcyclohexene."
  check: The open chain is C₇H₁₆. It has four hydrogens more than C₇H₁₂, and half of four is two.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/ladder/rung-2-count-with-nitrogen
  title: 'Rung 2: count with nitrogen'
  q: Nicotine has the formula C₁₀H₁₄N₂. Find its IHD and its whole-number mass. Does the mass fit the number of N atoms?
  steps:
  - do: IHD = [[2 · 10 + 2 + 2 − 14|2]] = 5.
    because: Each N adds one.
  - do: The mass is 120 + 14 + 28 = 162.
    because: C counts 12, H counts 1 and N counts 14.
  - do: "162 is even, and two is an even number of N atoms."
    because: Only an odd number of N makes the mass odd.
  a: IHD 5, mass 162. It fits.
  check: 'Nicotine has a ring of five atoms and a ring of six with three double bonds in it: 2 rings and 3 π bonds make 5. For the mass, take the pieces: C₅H₁₀N for the ring of five with its CH₃ is 84, C₅H₄N is 78, and 84 + 78 = 162.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/ladder/rung-3-an-odd-mass
  title: 'Rung 3: an odd mass'
  q: A molecule holds only C, H and N, with no more than two N atoms. Its molecular ion is at 73. The IR spectrum has two bands between 3,300 and 3,500 cm⁻¹. Find the formula, and say what kind of group it has.
  steps:
  - do: The odd mass means an odd number of N, so there is one. That leaves 73 − 14 = 59 for C and H.
    because: Of 0, 1 and 2, only 1 is odd.
  - do: "59 = 4 · 12 + 11, so the formula is C₄H₁₁N, and its IHD is [[2 · 4 + 2 + 1 − 11|2]] = 0."
    because: Five carbons would weigh 60, and three would leave 23 hydrogens, far more than they can hold.
  - do: Two N−H bands mean an NH₂ group.
    because: An NH shows one band, and an N without H shows none.
  a: C₄H₁₁N, with an NH₂ group on a chain without rings or π bonds. One example is CH₃CH₂CH₂CH₂−NH₂.
  check: The mass of CH₃CH₂CH₂CH₂NH₂ is 48 + 11 + 14 = 73. The N holds one chain and two H, so it should show the two N−H bands, and it does.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/ladder/rung-4-one-formula-three-ir-spectra
  title: 'Rung 4: one formula, three IR spectra'
  q: Butanoic acid, ethyl acetate and 4-hydroxybutan-2-one all are C₄H₈O₂. Spectrum A has a strong band at 1,740 cm⁻¹ and nothing above 3,000. Spectrum B has a strong band at 1,710 and a very broad one from 2,500 to 3,300. Spectrum C has a strong band at 1,715 and a separate broad one near 3,400. Which is which?
  steps:
  - do: All three have a C=O.
    because: Each has a strong band between 1,650 and 1,820, and the IHD of C₄H₈O₂ is 1.
  - do: A is ethyl acetate.
    because: It has no O−H, and an ester absorbs a little above a ketone.
  - do: B is butanoic acid.
    because: The O−H of an acid makes one very broad band that runs down over the C−H bands.
  - do: C is 4-hydroxybutan-2-one.
    because: The O−H band of an alcohol stands apart, above 3,200.
  a: |-
    A: ethyl acetate
    B: butanoic acid
    C: 4-hydroxybutan-2-one
  check: 'Count the O−H groups in the names: the ester has none, and the other two have one each. That matches the spectra with none and with one. The two are told apart by the band itself: the acid''s is very broad and runs over the C−H bands, and the alcohol''s stands alone near 3,400.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/flash/what-does-the-ihd-count
  q: What does the IHD count, and how do you find it?
  a: Rings + π bonds. IHD = [[2C + 2 + N − H − X|2]].
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/flash/two-molecular-peaks-2-units-apart
  q: 'Two molecular peaks stand 2 units apart. What do 3 : 1 and 1 : 1 mean?'
  a: 'About 3 : 1 means one Cl, and about 1 : 1 one Br.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/flash/where-does-a-c-o-absorb
  q: Where does the C=O of a ketone absorb in the IR, and where the O−H of an alcohol?
  a: The C=O near 1,715 cm⁻¹, strong. The O−H from 3,200 to 3,600 cm⁻¹, strong and broad.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/ihd-mass-spec-ir-and-uv-vis/flash/what-does-a-longer-conjugated-row
  q: What does a longer conjugated row do to the light a molecule takes up?
  a: The gap gets smaller, so the wavelength gets longer.
```
