---
id: "893d6df1-8fb7-524c-86d9-6640dbb13389"
slug: sn2-and-sn1-substitution
title: SN2 and SN1 substitution
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# SN2 and SN1 substitution

## In plain words

A carbon can swap one group for another. The group that goes takes the two electrons of its bond with it and is called the **leaving group**; bromide, Br⁻, is a common one. The partner that comes in, the nucleophile, brings two electrons of its own. Picture a stool with someone on it. In one kind of swap, a newcomer pushes on from one side while the sitter slides off the other: one move, two people. That is **SN2**. In the other kind, the sitter gets up first, the stool stands empty for a moment, and then a newcomer sits down from either side: two moves. That is **SN1**. How crowded the carbon is, and how well it can bear a positive charge, mostly decide which one happens.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Question
  - SN2
  - SN1
  rows:
  - - Steps
    - one
    - two or three
  - - Slow step has
    - RX, Nu
    - RX
  - - Product
    - inverted
    - both
  focus: []
caption: 'RX is the molecule that holds the leaving group X, with R for its carbon part, and Nu is the nucleophile. SN2 has both in its one step, and the slow step of SN1 has RX alone. The last row is for a carbon that is a chiral center in the product: SN2 gives the inverted form, and SN1 gives both forms.'
```

![Values compared in marked rows](./assets/diagrams/sn2-and-sn1-substitution-picture-1.svg)

## Why it works

Every C−X bond has an empty orbital, called the antibonding orbital, and its larger end lies on the side away from X. In SN2 the nucleophile's electrons must go into that end, so the attack comes from behind, and the other three groups swing over like the ribs of an umbrella in the wind. Carbon groups on the reacting carbon block that side. In SN1 the slow part is X leaving, before any nucleophile arrives. The carbon it leaves is flat and open on both faces.

## The rule

**SN2**: one step, rate = k[RX][Nu]. The new group enters opposite the old one, so the arrangement at the carbon is inverted. **SN1**: two steps through a positively charged carbon, or three when a neutral nucleophile such as water has to lose an H⁺ at the end; rate = k[RX]. Both faces are open, so where the carbon ends as a chiral center both arrangements form, often not in exactly equal amounts. Square brackets mean concentration: [RX] is that of the molecule with the leaving group, and [Nu] that of the nucleophile. The number k is fixed by the reaction, the solvent and the temperature.

## How to do it

1. Find the carbon that holds the leaving group and count the carbons joined to it.
2. Read its row in the table to see which paths are open.
3. If both are open, look at the nucleophile. A strong one, such as azide, N₃⁻, or cyanide, CN⁻, favors SN2. Water or an alcohol alone leaves the field to SN1.
4. For SN2, draw the new group on the side opposite the old one.
5. For SN1, draw the flat carbon with its positive charge, then the product of attack on each face.

## Table

```quarry-table
head:
- Carbon that holds X
- Carbons joined to it
- SN2
- SN1
rows:
- - methyl
  - "0"
  - fastest
  - closed
- - primary
  - "1"
  - fast, but very slow if the next carbon holds three carbon groups
  - closed
- - primary, next to a C=C or a benzene ring
  - "1"
  - fast
  - open
- - secondary
  - "2"
  - slower
  - slow
- - tertiary
  - "3"
  - closed
  - open
```

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/example
title: Azide takes the place of iodide
q: Azide ion, N₃⁻, replaces the iodide of (R)-2-iodopentane in one step. (a) Is the 2-azidopentane that forms R or S? (b) The azide concentration is tripled and the concentration of 2-iodopentane is halved. What happens to the rate?
steps:
- do: One step means SN2, so the azide enters opposite the iodide and the arrangement at carbon 2 is inverted.
  because: In SN2 the new bond forms on the back side while the old one breaks.
- do: 'Rank the groups on carbon 2. Before: I, propyl, methyl, H. After: N₃, propyl, methyl, H.'
  because: Iodine and nitrogen both have a higher atomic number than carbon, and propyl beats methyl because its first carbon holds another carbon.
- do: The new group ranks first, as the old one did, so the inversion turns R into S.
  because: When the order of the ranks is the same, a new arrangement means a new letter.
- do: The new rate is [[1|2]] · 3 = 1.5 times the old one.
  because: Both concentrations stand in rate = k[RX][Nu].
a: |-
  (a) (S)-2-azidopentane
  (b) The rate becomes 1.5 times as large.
check: For (a), an azide put exactly where the iodide was would leave the letter R, so on the opposite side it gives S. For (b), put numbers in. With both concentrations at 0.10, [RX][Nu] is 0.010. With 0.05 and 0.30 it is 0.015, and 0.015 ÷ 0.010 = 1.5.
```

## The trap

Reading the 1 and the 2 as numbers of steps. They count the particles in the slowest step. SN2 has two particles in its single step; SN1 has one particle in its slow first step.

## Other ways to see it

```quarry-ways
- label: As an energy climb
  text: SN2 goes over one pass. SN1 goes over two, with a valley between them where the positively charged carbon sits. The first SN1 pass is the higher one, so it sets the pace, and a nucleophile that waits beyond it cannot speed it up.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - x: 2
            e: 78
            label: SN2
          - x: 1
            e: 88
            label: SN1
          - x: 2
            e: 62
            label: carbocation
        encoding:
          x:
            field: x
            type: quantitative
            title: Progress
          "y":
            field: e
            type: quantitative
            title: Energy, a sketch
            scale:
              domain:
              - 0
              - 100
        layer:
        - data:
            values:
            - x: 0
              e: 40
            - x: 0.25
              e: 41.4
            - x: 0.5
              e: 45.6
            - x: 0.75
              e: 51.7
            - x: 1
              e: 59
            - x: 1.25
              e: 66.3
            - x: 1.5
              e: 72.4
            - x: 1.75
              e: 76.6
            - x: 2
              e: 78
            - x: 2.25
              e: 75.7
            - x: 2.5
              e: 69.2
            - x: 2.75
              e: 59.5
            - x: 3
              e: 48
            - x: 3.25
              e: 36.5
            - x: 3.5
              e: 26.8
            - x: 3.75
              e: 20.3
            - x: 4
              e: 18
          mark: line
        - data:
            values:
            - x: 0
              e: 40
            - x: 0.25
              e: 47
            - x: 0.5
              e: 64
            - x: 0.75
              e: 81
            - x: 1
              e: 88
            - x: 1.25
              e: 84.2
            - x: 1.5
              e: 75
            - x: 1.75
              e: 65.8
            - x: 2
              e: 62
            - x: 2.25
              e: 63.5
            - x: 2.5
              e: 67
            - x: 2.75
              e: 70.5
            - x: 3
              e: 72
            - x: 3.25
              e: 64.1
            - x: 3.5
              e: 45
            - x: 3.75
              e: 25.9
            - x: 4
              e: 18
          mark:
            type: line
            strokeDash:
            - 6
            - 4
        - mark: text
          encoding:
            text:
              field: label
    caption: One pass for SN2, the solid line. Two for SN1, the dashed line, with the carbocation in the valley. The heights show the shape of the climb and are not measurements.
- label: With numbers
  text: Leave the units out and take k = 2, [RX] = 0.1 and [Nu] = 0.1. For SN2 the rate is 2 · 0.1 · 0.1 = 0.02, and doubling [Nu] makes it 0.04. For SN1 the rate is 2 · 0.1 = 0.2, whatever [Nu] is.
- label: As a room with a back door
  text: 'Each carbon group on the reacting carbon stands at the back door. With none or one there, a nucleophile gets in while the leaving group goes out the front. With three there, nobody gets in. A crowd on the very next carbon can block the door too: 1-bromo-2,2-dimethylpropane is primary, and its SN2 is very slow. SN1 needs no back door: the leaving group goes out first, and carbon groups on the reacting carbon itself now help by steadying the charge.'
```

## Common mistakes

```quarry-counter
- wrong: Doubling the concentration of the nucleophile doubles the rate of any substitution.
  why: In SN1 the nucleophile comes in after the slow step, so it is not in the rate law.
  right: It doubles the rate of an SN2 reaction and leaves the rate of an SN1 reaction as it was.
- wrong: A primary carbon can never take the SN1 path.
  why: When CH₂=CH−CH₂−Br loses bromide, the double bond shares the positive charge between two carbons.
  right: A primary carbon next to a C=C or a benzene ring can react by SN1 as well as by SN2.
```

## Tips

- Work backward from a product: when you start from one pure mirror-image form, one inverted form points to SN2, and a mixture of both forms points to SN1.
- This lesson looks at swaps alone. A strong base may take a hydrogen instead, and the lesson on E2 and E1 puts the two side by side.
- Sodium azide and sodium cyanide are strong poisons, and acid sets free HN₃ or HCN from them, poisons that can be breathed in. The reactions with them in this unit are for paper only.

## Reminders

```quarry-remind
- skill: Chirality and R/S assignment
  text: Turning a chiral center inside out gives its mirror-image arrangement. A flat carbon that is attacked from both faces gives both arrangements.
- skill: Organic acids, ARIO, and arrows
  text: A good leaving group is a weak base, so look up its acid. HBr has pKa about −9, and Br⁻ leaves well. Water has pKa about 15.7, and HO⁻ does not.
- skill: Intermolecular forces
  text: Water and alcohols form hydrogen bonds with small anions such as Cl⁻. That helps a leaving group go and holds a nucleophile back, and the next lesson builds on it.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/ladder/rung-1-the-less-crowded-carbon
  title: 'Rung 1: the less crowded carbon'
  q: Iodide ion replaces the chloride of 1-chlorobutane, and in a second reaction that of 2-chlorobutane, both by SN2. Which reaction is faster?
  steps:
  - do: In 1-chlorobutane the carbon with Cl is joined to 1 carbon, so it is primary. In 2-chlorobutane it is joined to 2, so it is secondary.
    because: The class of a carbon is the number of carbons joined to it.
  - do: The primary one is faster.
    because: It has less in the way of an attack from behind.
  a: The reaction of 1-chlorobutane
  check: 'Count what stands beside each reacting carbon: one carbon group and two H atoms in the first, two carbon groups and one H in the second. The first leaves more room at the back.'
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/ladder/rung-2-read-the-rates
  title: 'Rung 2: read the rates'
  q: The picture gives three measurements of one substitution. The concentrations of RX and of the nucleophile are in moles per liter, and the rate is in moles per liter per second. Is the reaction SN1 or SN2, and what is k?
  visual:
    kind: value_rows
    params:
      headings:
      - '[RX]'
      - '[Nu]'
      - Rate
      rows:
      - - "0.10"
        - "0.10"
        - "3.0 × 10⁻⁶"
      - - "0.10"
        - "0.30"
        - "3.0 × 10⁻⁶"
      - - "0.20"
        - "0.10"
        - "6.0 × 10⁻⁶"
      focus: []
    caption: Three starting mixtures and the rate of each.
    given: true
  steps:
  - do: 'Compare rows 1 and 2: [Nu] is tripled and the rate stays the same.'
    because: Only [Nu] changed, so the nucleophile is not in the rate law.
  - do: 'Compare rows 1 and 3: [RX] is doubled and the rate doubles.'
    because: Only [RX] changed, so the rate follows [RX] to the first power.
  - do: Rate = k[RX], so k = 3.0 × 10⁻⁶ ÷ 0.10 = 3.0 × 10⁻⁵ per second.
    because: Dividing the rate of row 1 by its [RX] leaves k.
  a: SN1, with k = 3.0 × 10⁻⁵ per second
  check: 'Row 3: 3.0 × 10⁻⁵ · 0.20 = 6.0 × 10⁻⁶, the rate in the picture.'
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/ladder/rung-3-a-tertiary-center
  title: 'Rung 3: a tertiary center'
  q: One mirror-image form of 3-chloro-3-methylheptane reacts with water, and OH takes the place of Cl. What does the alcohol consist of?
  steps:
  - do: Carbon 3 is joined to a methyl, an ethyl and a butyl group, so it is tertiary and the swap is SN1.
    because: A tertiary carbon is closed to SN2.
  - do: Chloride leaves, and carbon 3 is flat, with its three groups in one plane.
    because: Three groups around a carbon with an empty orbital spread out as far as they can.
  - do: Water joins from either face and then loses H⁺.
    because: Nothing blocks one face for good, though a chloride ion that lingers there can leave the inverted form slightly ahead.
  a: "3-Methylheptan-3-ol, as both mirror-image forms in nearly equal amounts"
  check: 'Carbon 3 of the alcohol holds OH, methyl, ethyl and butyl: four different groups, so two mirror-image forms do exist. The flat cation is open on both, so they form in nearly equal amounts.'
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/ladder/rung-4-inverted-with-the-same-letter
  title: 'Rung 4: inverted, with the same letter'
  q: Cyanide ion replaces the bromide of (R)-2-bromo-1-methoxypropane, CH₃−CHBr−CH₂−OCH₃, by SN2. Is the product R or S?
  steps:
  - do: 'Rank the groups before the swap: Br, CH₂OCH₃, CH₃, H.'
    because: Bromine has the highest atomic number, and the carbon of CH₂OCH₃ holds an oxygen.
  - do: 'Rank them after it: CH₂OCH₃, CN, CH₃, H.'
    because: Compare what the two carbons hold. CH₂OCH₃ has O first and CN has N first, and O beats N.
  - do: The swap inverts the arrangement, which would turn R into S. The new group also ranks second where the old one ranked first, which turns the letter once more.
    because: Trading the ranks of two groups flips the letter, even with nothing moved.
  a: R. The product is (R)-3-methoxy-2-methylpropanenitrile, with its arrangement inverted.
  check: Two flips of the letter cancel. Had cyanide ranked first, one flip would have been left and the product would be S.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/flash/write-the-rate-laws-of-sn2
  q: Write the rate laws of SN2 and SN1.
  a: 'SN2: rate = k[RX][Nu]. SN1: rate = k[RX].'
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/flash/what-does-sn2-do-to-the
  q: What does SN2 do to the arrangement at a chiral carbon?
  a: It inverts it, because the new group enters opposite the old one.
- id: organic-chemistry/substitution-elimination-and-additions/sn2-and-sn1-substitution/flash/which-class-of-carbon-is-closed
  q: Which class of carbon is closed to SN2, and which two are normally closed to SN1?
  a: Tertiary is closed to SN2. Methyl and primary are closed to SN1, unless the primary carbon is next to a C=C or a benzene ring.
```
