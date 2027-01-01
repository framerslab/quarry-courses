---
id: "2494db60-8f5c-55e9-a5de-ce3b905b6944"
slug: proton-and-carbon-nmr
title: "1H and 13C NMR elucidation"
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# 1H and 13C NMR elucidation

## In plain words

Put a sample in a strong magnet, send radio waves through it, and its hydrogen atoms answer. Each one answers at a pitch that depends on where it sits in the molecule, as a voice in a choir tells you which section the singer stands in. This is **nuclear magnetic resonance**, or NMR. The spectrum is a row of peaks called signals, and you ask it three questions. How many signals are there? That is the number of kinds of hydrogen. How large is each one? That tells you how many hydrogens are of that kind, compared with the others. Where does it stand? That tells you what is close by: an oxygen, a C=O, a benzene ring. Carbon atoms answer too, in a spectrum of their own.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: CH₃−O−CH₂−CO−CH₃, ¹H
    data:
      values: []
    encoding:
      x:
        field: d
        type: quantitative
        title: chemical shift in ppm
        scale:
          domain:
          - 5
          - 0
      "y":
        field: h
        type: quantitative
        title: number of H
        scale:
          domain:
          - 0
          - 4
    layer:
    - mark: line
      data:
        values:
        - d: 5
          h: 0
        - d: 4
          h: 0
        - d: 4
          h: 2
        - d: 4
          h: 0
        - d: 3.4
          h: 0
        - d: 3.4
          h: 3
        - d: 3.4
          h: 0
        - d: 2.2
          h: 0
        - d: 2.2
          h: 3
        - d: 2.2
          h: 0
        - d: 0
          h: 0
    - mark: text
      data:
        values:
        - d: 4
          h: 2
          t: CH₂
        - d: 3.4
          h: 3
          t: OCH₃
        - d: 2.2
          h: 3
          t: COCH₃
      encoding:
        text:
          field: t
caption: 'A sketch of the spectrum of 1-methoxypropan-2-one. Three signals mean three kinds of hydrogen. The height of each line here stands for its area: 2, 3 and 3 hydrogens, near 4.0, 3.4 and 2.2 ppm. The scale runs from right to left.'
```

![CH₃−O−CH₂−CO−CH₃, ¹H. number of H by chemical shift in ppm. From 0 at 5 to 0 at 0, turning 5 times between 0 at 5 and 3 at 3.4. Marked: CH₂, OCH₃ and COCH₃.](./assets/diagrams/proton-and-carbon-nmr-picture-1.svg)

## Why it works

The nucleus of a hydrogen atom is a tiny magnet. In a strong field it points with the field or against it, and slightly more nuclei point with it. A radio wave of the right frequency flips them. The electrons around the nucleus weaken the field that reaches it, like a coat. An oxygen next door pulls part of the coat away. The nucleus then feels more of the field and answers at a higher frequency. A benzene ring does it another way: its π electrons circle in the field and add to it at the hydrogens on the rim. Each hydrogen adds the same amount to its signal, so the area under the signal counts them.

## The rule

In a spectrum whose signals stand clear of one another, number of signals = number of kinds of hydrogen. The areas, called the **integration**, stand in the ratio of the numbers of hydrogens. The place is the **chemical shift**, δ, in ppm. It is the frequency of the signal minus that of TMS, (CH₃)₄Si, in Hz, divided by the frequency of the instrument in MHz. TMS stands at 0. Hydrogens with fewer electrons around them have a higher δ and stand further left. In an ordinary ¹³C spectrum each kind of carbon gives one line as a rule, mostly between 0 and 220 ppm.

## How to do it

1. Count the signals. A signal may be a cluster of fine lines. Count each cluster once. The next lesson reads the lines inside it.
2. Scale the areas until they add up to the hydrogens of the formula.
3. Find each shift in the table, and note what those hydrogens sit on or beside.
4. Count the ¹³C lines. Fewer lines than carbons usually means that some carbons are alike, often by symmetry. Now and then two lines fall on one spot by chance.
5. Join the pieces. Then predict the spectrum of your answer, and compare.

## Table

```quarry-table
head:
- δ of ¹H, ppm
- The hydrogen sits on
- Example, dissolved in CDCl₃
rows:
- - "0.8 to 1.8"
  - an sp³ carbon with only C and H around it
  - propane 0.90 and 1.32, cyclohexane 1.43
- - "1.6 to 2.8"
  - a carbon beside a C=O, a C=C or a benzene ring
  - propanone 2.17, methylbenzene 2.36
- - "2.2 to 3.0"
  - a carbon that holds an amine N
  - triethylamine 2.53
- - "2.7 to 4.5"
  - a carbon that holds O, Cl or Br
  - CH₃ of methanol 3.49, 1,2-dichloroethane 3.73
- - "4.5 to 6.5"
  - a C=C
  - ethene 5.40
- - "6.5 to 8.5"
  - a benzene ring
  - benzene 7.36
- - "9 to 10"
  - the C=O carbon of an aldehyde
  - ethanal about 9.8
- - "10 to 13, broad"
  - the O of a carboxylic acid
  - acetic acid about 11
- - "0.5 to 5.5, often broad"
  - the O of an alcohol or the N of an amine
  - moves with the concentration
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/example
title: Two esters, one formula
q: 'Two bottles hold esters with the formula C₆H₁₂O₂. In both ¹H spectra there are two signals, with areas in the ratio 3 : 1. In A the large one is at 1.20 ppm and the small one at 3.66. In B the large one is at 1.45 and the small one at 1.97. Find both structures.'
steps:
- do: 'The formula has 12 hydrogens, so 3 : 1 means 9 H and 3 H.'
  because: "3 + 1 = 4 parts, and 12 ÷ 4 = 3 for each part."
- do: 'Nine hydrogens of one kind, near 1 ppm, are three CH₃ groups on one carbon: C(CH₃)₃. The other three are a CH₃.'
  because: The three CH₃ groups are alike, and only carbon is close to them.
- do: C(CH₃)₃, CH₃ and the CO₂ of an ester add up to C₆H₁₂O₂, so nothing is missing.
  because: "4 + 1 + 1 = 6 carbons and 9 + 3 = 12 hydrogens."
- do: 'In A the CH₃ is at 3.66, so it sits on the oxygen: (CH₃)₃C−CO−O−CH₃.'
  because: Hydrogens on a carbon that holds O stand between 2.7 and 4.5.
- do: 'In B the CH₃ is at 1.97, so it sits on the C=O: CH₃−CO−O−C(CH₃)₃.'
  because: Beside a C=O the zone is 1.6 to 2.8.
a: |-
  A: (CH₃)₃C−CO−O−CH₃, methyl 2,2-dimethylpropanoate
  B: CH₃−CO−O−C(CH₃)₃, tert-butyl acetate
check: The large signals agree. In B the C(CH₃)₃ sits on the oxygen, so its hydrogens, one carbon further out, move a little to the left, from 1.20 to 1.45.
```

## The trap

Counting signals by carbon atoms. Hydrogens on two different carbons can be one kind, as in propanone. Two hydrogens on one carbon can be two kinds, as in the CH₂ of a molecule with a chiral center. Look for the symmetry first.

## Other ways to see it

```quarry-ways
- label: As bags of coins
  text: 'The size of a signal is a weight, not a count. Bags that weigh 3 and 2 units may hold 3 and 2 coins, or 6 and 4. The formula of the molecule settles it. If it has 10 hydrogens, sizes of 3 : 2 mean 6 and 4.'
- label: With two instruments
  text: 'At 400 MHz a certain signal stands 1,480 Hz from the zero mark, and at 600 MHz it stands 2,220 Hz away. Divide: 1,480 ÷ 400 = 3.70, and 2,220 ÷ 600 = 3.70. The number in Hz depends on the magnet. The number in ppm belongs to the molecule.'
- label: As a street
  text: Read the scale as house numbers. Around 1 live hydrogens with only carbon for company. Around 2 they live beside a C=O or a benzene ring, and around 3.5 on a carbon that holds an oxygen. The benzene ring itself is at 7. Near 10 live aldehydes, and from 10 to 13, at the far end, acids.
```

## Going further

```quarry-parts
- title: One kind or two? Swap and compare
  plain: 'When you are not sure whether two hydrogens are alike, do a test on paper. Put D, the heavy isotope of hydrogen, in the place of the first and draw the product. Start again, put D in the place of the second, and draw that product. Then compare the two drawings. You seldom need the test for a CH₃: the group spins so fast that its three hydrogens always count as one kind. You need it for the two hydrogens of a CH₂ when the molecule has a chiral center.'
  facts:
  - 'The same molecule: the two hydrogens are called homotopic. One signal, as for CH₂Cl₂.'
  - 'Mirror images: enantiotopic. One signal in an ordinary solvent, as for the CH₂ of ethanol.'
  - 'Diastereomers: diastereotopic. Two signals as a rule, as for the CH₂ of butan-2-ol, CH₃CH(OH)−CH₂−CH₃.'
  - 'Different molecules altogether: two kinds, as for the CH₃ and the CH₂ of ethanol.'
  visual:
    kind: value_rows
    params:
      headings:
      - Products
      - Signals
      rows:
      - - the same
        - one
      - - mirror images
        - one
      - - diastereomers
        - two
      focus:
      - 3
    caption: Swap each hydrogen in turn and compare the products. The marked row is the one that is often missed.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/one-kind-or-two-swap-and/example
    title: A ring with two different ends
    q: How many kinds of hydrogen has 1-methoxy-4-methylbenzene, CH₃−C₆H₄−OCH₃, with its two groups at opposite ends of the ring?
    visual:
      kind: smiles
      params:
        smiles: COc1ccc(C)cc1
        formula: C8H10O
        name: "1-Methoxy-4-methylbenzene"
      caption: A mirror plane runs the length of the molecule, through both groups.
      given: true
    steps:
    - do: The CH₃ on the ring and the CH₃ on the oxygen are two kinds.
      because: One holds on to carbon and the other to oxygen.
    - do: The two ring hydrogens beside the OCH₃ are one kind, and the two beside the CH₃ are another.
      because: The mirror plane trades left for right. It does not trade one end for the other.
    a: 'Four, with areas 3 : 3 : 2 : 2'
    check: "3 + 3 + 2 + 2 = 10 hydrogens, as in C₈H₁₀O. The ring has four H in two matching pairs, so it gives two kinds, and the two CH₃ groups make four."
- title: The carbon spectrum
  plain: Ordinary carbon, ¹²C, is not a magnet and gives no signal. About one carbon atom in a hundred is ¹³C, and those answer. The scale is much wider than for hydrogen, so the lines seldom fall on one another. A second radio wave is sent in to blot out the effect of the hydrogens, and then each kind of carbon shows as one sharp line. In an ordinary ¹³C spectrum the heights do not count atoms. A carbon that holds no hydrogen often gives a short line.
  facts:
  - "0 to 50 ppm: sp³ carbon with only C and H around it. The CH₃ of methylbenzene is at 21."
  - "50 to 90: sp³ carbon that holds an O. Methanol is at 50, and the OCH₂ of ethyl acetate at 60."
  - "100 to 160: sp² carbon of a C=C or a benzene ring. Benzene is at 128."
  - "160 to 185: C=O of an acid, an ester or an amide. Ethyl acetate is at 171."
  - "190 to 220: C=O of an aldehyde or a ketone. Propanone is at 207."
  visual:
    kind: vega_lite
    params:
      spec:
        title: Ethyl acetate, ¹³C
        data:
          values: []
        encoding:
          x:
            field: d
            type: quantitative
            title: chemical shift in ppm
            scale:
              domain:
              - 220
              - 0
          "y":
            field: h
            type: quantitative
            title: height
            scale:
              domain:
              - 0
              - 1.5
        layer:
        - mark: line
          data:
            values:
            - d: 220
              h: 0
            - d: 171
              h: 0
            - d: 171
              h: 1
            - d: 171
              h: 0
            - d: 60
              h: 0
            - d: 60
              h: 1
            - d: 60
              h: 0
            - d: 21
              h: 0
            - d: 21
              h: 1
            - d: 21
              h: 0
            - d: 14
              h: 0
            - d: 14
              h: 1
            - d: 14
              h: 0
            - d: 0
              h: 0
        - mark: text
          data:
            values:
            - d: 171
              h: 1
              t: "171"
            - d: 60
              h: 1
              t: "60"
            - d: 21
              h: 1
              t: "21"
            - d: 14
              h: 1
              t: "14"
          encoding:
            text:
              field: t
    caption: 'CH₃−CO−O−CH₂−CH₃ has four kinds of carbon and gives four lines: the C=O at 171, the OCH₂ at 60, and the two CH₃ groups at 21 and 14. All are drawn at one height, because the heights do not count atoms.'
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/the-carbon-spectrum/example
    title: Three ketones, told apart by counting
    q: Three bottles hold pentan-2-one, pentan-3-one and 3-methylbutan-2-one, CH₃−CO−CH(CH₃)₂. All are C₅H₁₀O. Their ¹³C spectra show 3, 4 and 5 lines. Which is which?
    steps:
    - do: 'Pentan-3-one, CH₃CH₂−CO−CH₂CH₃, has the same group on both sides of the C=O: 3 kinds of carbon.'
      because: CH₃, CH₂ and C=O.
    - do: "3-Methylbutan-2-one has two CH₃ groups that are alike: 4 kinds."
      because: CH₃ on the C=O, the C=O, the CH and the pair of CH₃ groups.
    - do: 'Pentan-2-one, CH₃−CO−CH₂CH₂CH₃, has no two carbons alike: 5 kinds.'
      because: Each carbon stands at its own place in the chain.
    a: "3 lines: pentan-3-one\n4 lines: 3-methylbutan-2-one\n5 lines: pentan-2-one"
    check: 'Count each one again by its like carbons: pentan-3-one has two CH₃ and two CH₂ that match, 5 − 2 = 3. 3-Methylbutan-2-one has one matching pair, 5 − 1 = 4. Pentan-2-one has none, 5. In each spectrum one line should also stand between 190 and 220, because all three are ketones.'
```

## Common mistakes

```quarry-counter
- wrong: A molecule with eight carbons shows eight lines in its ¹³C spectrum.
  why: Carbons that symmetry makes alike answer at one place.
  right: "1,4-Dimethoxybenzene has eight carbons and three lines: the two OCH₃, the two ring carbons that hold O, and the four ring carbons that hold H."
- wrong: The O−H of an alcohol always stands at the same place.
  why: Hydrogen bonds pull electrons away from it, and how many there are depends on the concentration and the temperature.
  right: When heavy water, D₂O, is added to the sample, the O−H trades its H for D, which does not show in a ¹H spectrum, and the signal is gone.
```

## Tips

- Effects add up. The CH₂ of CH₃−O−CH₂−CO−CH₃ stands near 4.0, further left than the OCH₃, because it has an oxygen on one side and a C=O on the other.
- CDCl₃ is chloroform with D in place of H, so that the solvent does not drown the sample. The trace of CHCl₃ in it gives a small signal at 7.26. Do not count it.
- The magnet of an NMR instrument pulls iron and steel toward it with great force, and it is a danger to people with a pacemaker or other implants. CDCl₃ is a poison that evaporates easily. Here you read spectra, and do not take them.

## Reminders

```quarry-remind
- skill: IHD, mass spec, IR, and UV-Vis
  text: Work out the IHD and read the IR before you open the NMR spectrum. Then you know whether to look for a C=O, an O−H or a benzene ring.
- skill: Compare molecules with several chiral centers
  text: Near a chiral center, no mirror plane can trade the two hydrogens of a CH₂. That is why the two can differ, as diastereomers do.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/ladder/rung-1-two-ketones
  title: 'Rung 1: two ketones'
  q: How many ¹H signals does propanone give, CH₃−CO−CH₃? And butanone, CH₃−CO−CH₂−CH₃?
  steps:
  - do: 'In propanone the two CH₃ groups are alike: one signal.'
    because: Turn the molecule round and each takes the place of the other.
  - do: In butanone the CH₃ on the C=O, the CH₂ and the CH₃ at the end are three kinds.
    because: 'Each has its own neighbors: a CH₃ on the C=O, a CH₂ on the C=O, and a CH₃ on that CH₂.'
  a: One, and three
  check: 'In propanone all 6 hydrogens of C₃H₆O are in the one signal. In butanone the areas should be 3 : 2 : 3, which adds up to the 8 hydrogens of C₄H₈O.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/ladder/rung-2-from-hz-to-ppm
  title: 'Rung 2: from Hz to ppm'
  q: In an instrument of 400 MHz a hydrocarbon gives a single signal, 2,944 Hz from TMS. Find δ. What kind of hydrogen is it? How far from TMS would the signal be at 600 MHz?
  steps:
  - do: δ = 2,944 ÷ 400 = 7.36 ppm.
    because: δ is the distance in Hz divided by the frequency in MHz.
  - do: The hydrogens are on a benzene ring.
    because: "7.36 lies between 6.5 and 8.5."
  - do: At 600 MHz the distance is 7.36 · 600 = 4,416 Hz.
    because: δ stays the same, so the distance grows with the frequency.
  a: "7.36 ppm, a hydrogen on a benzene ring, and 4,416 Hz"
  check: The distance should grow as 600 ÷ 400 = 1.5, and 2,944 · 1.5 = 4,416. The molecule could be benzene, whose six hydrogens are all alike.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/ladder/rung-3-symmetry-names-the-isomer
  title: 'Rung 3: symmetry names the isomer'
  q: 'A compound C₈H₁₀O₂ has two ¹H signals, at 6.8 and 3.8 ppm, with areas 2 : 3. What is it?'
  steps:
  - do: 'Ten hydrogens in the ratio 2 : 3 are 4 H and 6 H.'
    because: "2 + 3 = 5 parts, and 10 ÷ 5 = 2 for each part."
  - do: The IHD is [[2 · 8 + 2 − 10|2]] = 4, and the 4 H at 6.8 sit on a benzene ring.
    because: A benzene ring uses up 4, and 6.8 is in its zone.
  - do: The 6 H at 3.8 are two CH₃ groups, each on an oxygen.
    because: Two carbons and two oxygens are left, and 3.8 is in the zone of a carbon that holds O.
  - do: The two OCH₃ groups are at opposite ends of the ring.
    because: Only then are the four ring hydrogens all alike.
  a: 'CH₃O−C₆H₄−OCH₃ with the groups at opposite ends: 1,4-dimethoxybenzene'
  check: Try the others. With the groups on neighboring carbons the ring has two kinds of hydrogen, and with one carbon between them it has three.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/ladder/rung-4-a-ch-with-two-signals
  title: 'Rung 4: a CH₂ with two signals'
  q: How many ¹H signals do 1,3-dichloropropane, Cl−CH₂−CH₂−CH₂−Cl, and 1,2-dichloropropane, CH₃−CHCl−CH₂−Cl, give?
  steps:
  - do: 'In 1,3-dichloropropane the two CH₂Cl groups are alike and the CH₂ in the middle is different: two signals.'
    because: The molecule has a mirror plane through its middle carbon.
  - do: In 1,2-dichloropropane carbon 2 is a chiral center.
    because: It holds CH₃, H, Cl and CH₂Cl, four different groups.
  - do: The two H of its CH₂Cl are two kinds. With the CH₃ and the CHCl that makes four signals.
    because: Put D in the place of the one H or of the other. The two products have the same arrangement at carbon 2 and opposite ones at carbon 1, so they are diastereomers.
  a: |-
    Two for 1,3-dichloropropane
    Four for 1,2-dichloropropane
  check: 'Areas: 4 : 2 for the first, and 3 : 1 : 1 : 1 for the second. Both add up to the 6 hydrogens of C₃H₆Cl₂.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/flash/what-do-the-number-the-size
  q: What do the number, the size and the place of the ¹H signals tell you?
  a: The number of kinds of hydrogen, the ratio of the hydrogens of each kind, and what is close by.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/flash/how-do-you-turn-hz-into
  q: How do you turn Hz into ppm?
  a: Take the frequency of the signal minus that of TMS, in Hz, and divide it by the frequency of the instrument in MHz.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/flash/where-in-a-h-spectrum-do
  q: Where in a ¹H spectrum do you look for hydrogens on a benzene ring, and on a carbon that holds O?
  a: On a benzene ring, 6.5 to 8.5 ppm. On a carbon that holds O, 2.7 to 4.5 ppm.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/proton-and-carbon-nmr/flash/a-c-spectrum-has-fewer-lines
  q: A ¹³C spectrum has fewer lines than the molecule has carbons. What does that mean?
  a: Usually that some carbons are alike, often by symmetry. Now and then two lines fall on one spot by chance.
```
