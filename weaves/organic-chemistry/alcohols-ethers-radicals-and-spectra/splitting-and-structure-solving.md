---
id: "0d2f0f4b-ce53-52a8-a4fb-18d90543fed0"
slug: splitting-and-structure-solving
title: Count the neighbors, then solve the structure
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Count the neighbors, then solve the structure

## In plain words

Look closely at an NMR signal, and you often find a small cluster of lines where you expected one. The hydrogens next door do that, and it is called **splitting**. Think of each of them as a tossed coin. One coin can land in two ways, so one neighbor makes two lines. Two coins can show two heads, one of each, or two tails. That makes three lines, and the middle one is twice as tall, because one of each can come about in two ways. Three coins make four lines. So count the lines, take away one, and you know how many hydrogens sit on the carbons next door. That tells you which piece is joined to which, and with it you can put a whole molecule together.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'A CH₂ beside a CH₃: four lines'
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
          - 4
    layer:
    - mark: line
      data:
        values:
        - d: -15
          h: 0
        - d: -10.5
          h: 0
        - d: -10.5
          h: 1
        - d: -10.5
          h: 0
        - d: -3.5
          h: 0
        - d: -3.5
          h: 3
        - d: -3.5
          h: 0
        - d: 3.5
          h: 0
        - d: 3.5
          h: 3
        - d: 3.5
          h: 0
        - d: 10.5
          h: 0
        - d: 10.5
          h: 1
        - d: 10.5
          h: 0
        - d: 15
          h: 0
    - mark: text
      data:
        values:
        - d: -10.5
          h: 1
          t: "1"
        - d: -3.5
          h: 3
          t: "3"
        - d: 3.5
          h: 3
          t: "3"
        - d: 10.5
          h: 1
          t: "1"
      encoding:
        text:
          field: t
caption: 'One signal, seen close up. Three neighbors split it into four lines with heights 1 : 3 : 3 : 1. The gap between one line and the next is the same each time, here 7 Hz.'
```

![A CH₂ beside a CH₃: four lines. height by Hz from the middle. From 0 at −15 to 0 at 15, turning 7 times between 0 at −15 and 3 at −3.5. Marked: 1, 3, 3 and 1.](./assets/diagrams/splitting-and-structure-solving-picture-1.svg)

## Why it works

Each hydrogen next door is a small magnet. It points along the big field or against it, with nearly equal odds, and so it adds a little to the field your hydrogens feel or takes a little away. The sample holds so many molecules that every combination occurs. Combinations that add up to the same push fall on one line, and the line is that much taller. The effect travels through the bonds and fades on the way: clear across the three bonds of H−C−C−H, and as a rule lost beyond. Hydrogens of one kind do not split one another. Two hydrogens on one carbon do, if they are of two kinds, as in =CH₂ or beside a chiral center. An H on oxygen hops from molecule to molecule so fast that it usually takes no part.

## The rule

In the simple spectra of this unit, n equal hydrogens on the neighboring carbons, all coupled alike, split a signal into n + 1 lines. One line is a singlet, two a doublet, three a triplet, four a quartet, seven a septet. The heights follow row n of Pascal's triangle. In such a cluster the gap between one line and the next, in Hz, is the **coupling constant**, J. It is the same in both signals that split each other, and in every instrument. Two sets of a and b neighbors with different J values give up to (a + 1)(b + 1) lines, and each J shows as a gap that repeats.

## How to do it

1. Start with the formula. Find the IHD, and let the mass and the IR name the groups that use it up.
2. Count the ¹³C lines, and look for a C=O above 160 ppm.
3. For each ¹H signal write down three things: the shift, the number of H, and, for a plain n + 1 cluster, the number of lines less one.
4. Turn each signal into a piece, and join the pieces so that each has the neighbors it asks for. The shifts show which end sits on O, on C=O or on a ring.
5. Add up the atoms. Then predict every signal of your answer, and compare it with the data.

## Table

```quarry-table
head:
- What you see
- Areas
- The piece
- Why
rows:
- - triplet and quartet
  - "3 : 2"
  - CH₃−CH₂−
  - the CH₃ has 2 neighbors, the CH₂ has 3
- - doublet and septet
  - "6 : 1"
  - (CH₃)₂CH−
  - each CH₃ has 1 neighbor, the CH has 6
- - singlet near 1
  - "9"
  - (CH₃)₃C−
  - the carbon in the middle holds no H
- - singlet near 3.3 to 3.9
  - "3"
  - CH₃−O−
  - the oxygen keeps the next H out of reach
- - two doublets, or nearly so, between 6.5 and 8.5
  - "2 : 2"
  - a benzene ring with two different groups at opposite ends
  - each ring H has 1 neighbor
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/example
title: From a formula to one structure
q: 'A liquid has the formula C₄H₇ClO. The IR spectrum has a strong band at 1,715 cm⁻¹ and no O−H band. The ¹³C spectrum has four lines, one of them at 205 ppm. The ¹H signals are: 2.2 ppm, 3 H, singlet. 2.9 ppm, 2 H, triplet. 3.7 ppm, 2 H, triplet. What is it?'
steps:
- do: IHD = [[2 · 4 + 2 − 7 − 1|2]] = 1. The band at 1,715 and the line at 205 show a ketone, and its C=O uses up the 1.
  because: An aldehyde would show an H between 9 and 10 ppm, and there is none.
- do: 'The singlet at 2.2 is a CH₃ beside the C=O: CH₃−CO−.'
  because: "3 H and no neighbors, in the zone of a carbon beside a C=O."
- do: 'The two triplets are two CH₂ groups side by side: −CH₂−CH₂−.'
  because: Three lines mean two neighbors. Each CH₂ sees the two hydrogens of the other.
- do: The CH₂ at 3.7 holds the Cl, and the one at 2.9 sits beside the C=O.
  because: A carbon that holds Cl stands between 2.7 and 4.5. The other CH₂ has a C=O beside it and a Cl one carbon further on, and both move it to the left.
- do: 'Join the pieces: CH₃−CO−CH₂−CH₂−Cl.'
  because: The C=O has two open ends, and the CH₃ and the chain fill them.
a: CH₃−CO−CH₂−CH₂−Cl, 4-chlorobutan-2-one
check: 'The pieces hold 4 carbons, 7 hydrogens, one Cl and one O, and four kinds of carbon. Test the rival ClCH₂−CO−CH₂−CH₃: it would show a singlet of 2 H, a quartet and a triplet of 3 H, which is not what you see.'
```

## The trap

Counting the wrong hydrogens as neighbors. Leave out the hydrogens of the signal's own kind: Br−CH₂−CH₂−Br shows a single line, because all four are alike. Leave out those beyond the next carbon: in CH₃−O−CH₂−CH₃ the CH₃ on the oxygen is a singlet.

## Other ways to see it

```quarry-ways
- label: By tossing three coins
  text: 'Three coins can land in 2 · 2 · 2 = 8 ways. One way has three heads, three ways have two heads, three have one, and one has none. Those are the heights of the four lines: 1, 3, 3, 1.'
  visual:
    kind: pascal
    params:
      rows: 6
      mark: 3
    caption: 'Row 3, marked, is for three neighbors: 1, 3, 3, 1. Row 6, for six neighbors, is 1, 6, 15, 20, 15, 6, 1.'
- label: As a handshake
  text: If I shake your hand, you shake mine, and the grip is the same from both sides. When one group splits another, it is split in return, with the same gap in Hz. So a cluster split by a J of 7.2 Hz has a partner somewhere that is split by 7.2 Hz as well.
```

## Going further

```quarry-parts
- title: Two unlike sets of neighbors
  plain: The n + 1 count needs neighbors that all act alike. On a chain whose bonds turn freely that is nearly true, and J is close to 7 Hz for each. A C=C cannot turn. A hydrogen across from yours on the other side of the double bond acts more strongly than one on the same side. Then do the splitting twice. The first neighbor splits the signal into two lines. The second splits each of those two again. One neighbor of each sort gives four lines of equal height, called a doublet of doublets.
  facts:
  - 'Along a chain that turns freely, H−C−C−H: J about 7 Hz.'
  - 'Two H trans on a C=C: about 12 to 18 Hz.'
  - 'Two H cis on a C=C: about 6 to 12 Hz.'
  - 'Two H on neighboring carbons of a benzene ring: about 8 Hz.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Two neighbors, two J values
        data:
          values: []
        encoding:
          x:
            field: d
            type: quantitative
            title: Hz from the middle
            scale:
              domain:
              - -20
              - 20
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
            - d: -20
              h: 0
            - d: -14.25
              h: 0
            - d: -14.25
              h: 1
            - d: -14.25
              h: 0
            - d: -3.35
              h: 0
            - d: -3.35
              h: 1
            - d: -3.35
              h: 0
            - d: 3.35
              h: 0
            - d: 3.35
              h: 1
            - d: 3.35
              h: 0
            - d: 14.25
              h: 0
            - d: 14.25
              h: 1
            - d: 14.25
              h: 0
            - d: 20
              h: 0
        - mark: text
          data:
            values:
            - d: -14.25
              h: 1
              t: A
            - d: -3.35
              h: 1
              t: B
            - d: 3.35
              h: 1
              t: C
            - d: 14.25
              h: 1
              t: D
          encoding:
            text:
              field: t
    caption: A doublet of doublets with J values of 17.6 and 10.9 Hz. From A to B, and from C to D, is the smaller one. From A to C, and from B to D, is the larger one.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/two-unlike-sets-of-neighbors/example
    title: The CH of styrene
    q: In styrene, C₆H₅−CH=CH₂, the hydrogen of the CH stands at 6.70 ppm. Its J is 17.6 Hz with the trans hydrogen of the CH₂ and 10.9 Hz with the cis one. How many lines does it give, and where are they, in Hz, at 400 MHz?
    steps:
    - do: One neighbor of each sort gives (1 + 1)(1 + 1) = 4 lines.
      because: The two J values differ, so the two neighbors do not count as one set.
    - do: The middle is at 6.70 · 400 = 2,680 Hz.
      because: Hz = ppm times the frequency in MHz.
    - do: 'Go half of each J up or down: 8.8 + 5.45 = 14.25 and 8.8 − 5.45 = 3.35. The lines are at 2,694.25, 2,683.35, 2,676.65 and 2,665.75 Hz.'
      because: Each neighbor moves the line by half its J, one way or the other.
    a: Four lines of equal height, at 2,694.25, 2,683.35, 2,676.65 and 2,665.75 Hz
    check: 'The gaps give the J values back: 2,694.25 − 2,683.35 = 10.9 and 2,694.25 − 2,676.65 = 17.6.'
```

## Common mistakes

```quarry-counter
- wrong: A quartet comes from a group with four hydrogens.
  why: The lines count the hydrogens next door, plus one. The area counts the hydrogens of the group itself.
  right: A quartet has three neighbors. With an area of 2 it is a CH₂ beside a CH₃.
- wrong: The CH₂ in the middle of CH₃−CH₂−CH₂−Br gives (3 + 1)(2 + 1) = 12 lines.
  why: That many lines need two J values that are clearly different. Here both are close to 7 Hz, and most of the lines fall on one another.
  right: 'When the two J values are too close for the instrument to tell apart, count all five neighbors as one set: 5 + 1 = 6 lines. When it can tell them apart, more lines show.'
```

## Tips

- The outer lines of a septet are a twentieth as tall as the middle one and are often lost in the noise. If 6 H next door are a doublet, look again for seven lines.
- In a real spectrum the two halves of a cluster are rarely quite equal. The taller half leans toward the signal of the partner.

## Reminders

```quarry-remind
- skill: "1H and 13C NMR elucidation"
  text: The areas give only a ratio. Scale them to the hydrogens of the formula before you turn a signal into a CH₃, a CH₂ or a CH.
- skill: IHD, mass spec, IR, and UV-Vis
  text: IHD = rings + π bonds. If your structure has more or fewer than the formula asks for, it is wrong, however well one signal fits.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/ladder/rung-1-lines-for-two-neighbors
  title: 'Rung 1: lines for two neighbors'
  q: "1,1-Dichloroethane is CH₃−CHCl₂. How many lines has each of its two ¹H signals, and how tall are they?"
  steps:
  - do: 'The CH₃ has one neighbor, the H of the CHCl₂: 1 + 1 = 2 lines, 1 : 1.'
    because: Row 1 of Pascal's triangle is 1, 1.
  - do: 'The CHCl₂ has three neighbors, the H of the CH₃: 3 + 1 = 4 lines, 1 : 3 : 3 : 1.'
    because: Row 3 is 1, 3, 3, 1.
  a: 'The CH₃ is a doublet, 1 : 1. The CHCl₂ is a quartet, 1 : 3 : 3 : 1.'
  check: 'One neighbor gives 1 + 1 = 2 lines of equal height. Three neighbors give 3 + 1 = 4 lines, and their 8 spin combinations sort as 1 : 3 : 3 : 1. The areas are something else: 3 for the doublet and 1 for the quartet. Lines count the neighbors, and area counts the hydrogens of the signal itself.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/ladder/rung-2-find-the-partner
  title: 'Rung 2: find the partner'
  q: In a 400 MHz spectrum, signal P has lines at 380.8, 388.0 and 395.2 Hz from TMS. Signal Q has lines at 1,380.4, 1,387.6, 1,394.8 and 1,402.0 Hz. Signal R has lines at 1,512.0, 1,517.6 and 1,523.2 Hz. Which one is the likely neighbor of P, and what is the shift of P?
  steps:
  - do: The gap in P is 388.0 − 380.8 = 7.2 Hz.
    because: J is the gap between one line and the next.
  - do: The gap in Q is 1,387.6 − 1,380.4 = 7.2 Hz, and in R 1,517.6 − 1,512.0 = 5.6 Hz.
    because: Partners have the same J, so R is out.
  - do: The middle of P is at 388.0 ÷ 400 = 0.97 ppm.
    because: The shift is read at the middle of the cluster.
  a: Q is the likely neighbor of P, since both show a gap of 7.2 Hz. P is at 0.97 ppm.
  check: 'P has three lines, so its neighbors are 2 H. Q has four, so its neighbors are 3 H. A CH₃ next to a CH₂ fits both. Its shift fits too: 0.97 ppm lies in the zone of a CH₃ with only carbon around it.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/ladder/rung-3-three-signals-one-ether
  title: 'Rung 3: three signals, one ether'
  q: 'C₄H₁₀O shows no O−H band in the IR. Its ¹H signals are: 1.1 ppm, 6 H, doublet. 3.3 ppm, 3 H, singlet. 3.5 ppm, 1 H, septet. What is it?'
  steps:
  - do: IHD = [[2 · 4 + 2 − 10|2]] = 0, and there is no O−H, so it is an ether without a ring.
    because: The oxygen has two carbons beside it.
  - do: "6 H as a doublet and 1 H as a septet are (CH₃)₂CH−."
    because: Six H see one neighbor, and one H sees six.
  - do: The CH at 3.5 sits on the oxygen, and so does the CH₃ at 3.3.
    because: Both are between 2.7 and 4.5, and the CH₃ has no neighbors.
  a: (CH₃)₂CH−O−CH₃, 2-methoxypropane
  check: Two other ethers are C₄H₁₀O. Diethyl ether would show two signals, a triplet and a quartet. 1-Methoxypropane would show four.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/ladder/rung-4-a-ring-with-two-ends
  title: 'Rung 4: a ring with two ends'
  q: 'A compound has the formula C₉H₁₀O₂, a strong IR band at 1,690 cm⁻¹ and seven ¹³C lines, one of them at 191 ppm. Its ¹H signals are: 9.9 ppm, 1 H, singlet. 7.8 ppm, 2 H, doublet. 7.0 ppm, 2 H, doublet. 4.1 ppm, 2 H, quartet. 1.4 ppm, 3 H, triplet. What is it?'
  steps:
  - do: 'IHD = [[2 · 9 + 2 − 10|2]] = 5: a benzene ring, 4, and a C=O, 1.'
    because: There are signals near 7 and 8 ppm, and the band at 1,690 is a conjugated C=O.
  - do: The H at 9.9 and the line at 191 are a CHO.
    because: An H between 9 and 10 together with a carbon line near 191 points to an aldehyde. It is a singlet, so its neighbor, a ring carbon, holds no H.
  - do: The quartet at 4.1 and the triplet at 1.4 are CH₃−CH₂−O−.
    because: Areas 2 and 3 with four and three lines are an ethyl group, and 4.1 puts its CH₂ on oxygen.
  - do: The two doublets of 2 H each are a ring with two different groups at opposite ends.
    because: Each ring H has one neighbor. A mirror plane makes the left side and the right side alike.
  a: 'CH₃−CH₂−O−C₆H₄−CHO with the groups at opposite ends: 4-ethoxybenzaldehyde'
  check: 'C₂H₅O, C₆H₄ and CHO add up to C₉H₁₀O₂. The kinds of carbon are CH₃, OCH₂, CHO and four in the ring: seven, as seen.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/flash/a-h-signal-is-a-quartet
  q: A ¹H signal is a quartet. What does that tell you?
  a: 'If its heights are 1 : 3 : 3 : 1, take one from the four lines: three equal hydrogens sit on the carbons next door.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/flash/how-do-you-know-that-two
  q: How do you know that two signals split each other?
  a: They show the same J, and their shifts, areas and line counts fit together. The same J alone is a hint, not a proof.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/splitting-and-structure-solving/flash/a-doublet-of-6-h-and
  q: A doublet of 6 H and a septet of 1 H. Which piece?
  a: (CH₃)₂CH−. Each CH₃ has 1 neighbor, and the CH has 6.
```
