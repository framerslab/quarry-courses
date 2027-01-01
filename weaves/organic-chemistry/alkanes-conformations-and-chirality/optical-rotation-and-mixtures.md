---
id: ec33ecfc-ee72-54ed-b141-fa0ca60b15ff
slug: optical-rotation-and-mixtures
title: Read a mixture from the light it turns
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Read a mixture from the light it turns

## In plain words

Light is a wave that shakes sideways. In ordinary light the direction of the shaking changes all the time, and no direction is preferred. A polarizing filter, like the ones in some sunglasses, lets through only the part that shakes in one direction. Send that light through a solution of one hand of a chiral molecule and the direction comes out turned. A substance that does this is **optically active**, and the instrument that reads the angle is a polarimeter. Two molecules that are mirror images and do not match are called **enantiomers**. They turn the light by the same angle in opposite directions: one is (+), clockwise as you face the light, and the other is (−). Equal amounts of the two make a **racemic mixture**, or racemate, and the turns cancel to 0°.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Rotation against share of (+)
    data:
      values:
      - p: 0
        r: -62
      - p: 100
        r: 62
    encoding:
      x:
        field: p
        type: quantitative
        title: '% of the (+) enantiomer'
        scale:
          domain:
          - 0
          - 100
      "y":
        field: r
        type: quantitative
        title: specific rotation (°)
        scale:
          domain:
          - -70
          - 70
    layer:
    - mark: line
    - mark: point
      data:
        values:
        - p: 50
          r: 0
        - p: 20
          r: -37.2
    - mark: text
      data:
        values:
        - p: 41
          r: 4
          t: 'racemic: 0°'
        - p: 37
          r: -48
          t: "20%: −37.2°"
      encoding:
        text:
          field: t
caption: Specific rotation against the share of the (+) enantiomer, for the compound of the worked example. Pure (−) gives −62°, pure (+) gives +62°, the racemic mixture gives 0°, and a sample with 20% (+) gives −37.2°.
```

![Rotation against share of (+). specific rotation (°) by % of the (+) enantiomer. −62 at 0 and 62 at 100. 0 at 50 and −37.2 at 20. Marked: racemic: 0° and 20%: −37.2°.](./assets/diagrams/optical-rotation-and-mixtures-picture-1.svg)

## Why it works

A molecule tumbling in a solution meets the light from every side, and in most positions it turns the light a little. If the molecule matches its mirror image, then for each position there is an equally common mirrored position, which turns the light back by the same amount. The sum is 0. A chiral molecule has no such partner position among its own, so as a rule something is left over. Its enantiomer holds exactly the mirrored positions, so what is left over has the same size and the opposite sign. Nothing in this argument uses the ranking rules, and that is why R and S do not tell you the sign.

## The rule

**Specific rotation**: [α] = [[α|l · c]], where α is the angle you read in degrees, l is the length of the tube in decimeters (1 dm = 10 cm), and c is the concentration in g/mL. Tables give it for a stated temperature and color of light, and write it in degrees, though its full unit is degrees · mL/(g · dm).
**Enantiomeric excess**, ee: the share of the major enantiomer minus the share of the minor one, in percent.
ee = [[specific rotation of the mixture|specific rotation of the pure enantiomer]] · 100%, with the signs left out. Both values have to be measured under the same conditions, and nothing else in the sample may turn the light.
Major share = [[100% + ee|2]]. Minor share = [[100% − ee|2]].

## How to do it

1. From the reading α, compute the specific rotation of the sample.
2. Divide its size by the size of the pure enantiomer's value and multiply by 100%. That is the ee.
3. Compare the signs. The major enantiomer is the one whose sign matches the sample.
4. Split the rest, 100% − ee, equally. Half goes to each enantiomer.
5. Check that the two shares add to 100% and differ by the ee.

## Table

```quarry-table
head:
- Property
- Two enantiomers
rows:
- - melting and boiling point
  - the same
- - density
  - the same
- - solubility in water
  - the same
- - specific rotation
  - same size, opposite sign
- - behavior toward a chiral partner, such as an enzyme
  - can differ
```

## Worked example

```quarry-example
title: From an angle to two shares
q: The pure (S) enantiomer of a compound has [α] = −62.0°. A sample of the compound, 0.200 g/mL in a tube 1.00 dm long, turns the light by −7.44°. At this concentration the rotation is in proportion to the ee. Find the ee and the share of each enantiomer.
steps:
- do: '[α] of the sample = [[−7.44°|1.00 · 0.200]] = −37.2°.'
  because: Dividing by length and concentration makes readings from different tubes comparable.
- do: ee = [[37.2|62.0]] · 100% = 60%.
  because: The turn comes from the part of the sample with no partner to cancel it.
- do: The sign is −, the sign of pure (S), so (S) is the major enantiomer.
  because: The part that is left over keeps its own sign.
- do: '(S): (100 + 60) ÷ 2 = 80%. (R): (100 − 60) ÷ 2 = 20%.'
  because: The other 40% is half (S) and half (R), 20% each.
a: |-
  ee 60%
  80% (S) and 20% (R)
check: 'Mix the pure values: 0.80 · (−62.0°) + 0.20 · (+62.0°) = −49.6° + 12.4° = −37.2°, the value of the sample.'
id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/example
```

## The trap

Reading 60% ee as 60% of one enantiomer. The ee is a lead, not a share. With 60% ee the major enantiomer makes up 80%, and the minor one 20%.

## Other ways to see it

```quarry-ways
- label: As a tug of war
  text: Pair every (+) molecule with a (−) molecule and the pair pulls to a draw. Only the molecules left without a partner move the light. The enantiomeric excess is the share of the sample that has no partner.
- label: With your nose
  text: Carvone has two enantiomers. (R)-carvone is the main scent of spearmint oil, and (S)-carvone is the main scent of caraway and dill seed oil. The receptors in your nose are chiral themselves, so the two fit them differently, as your two feet fit a left shoe differently.
```

## Common mistakes

```quarry-counter
- wrong: The (R) enantiomer is always the (+) one.
  why: 'R comes from ranking atoms in a drawing. The sign comes from an instrument. There is no rule between them: (R)-carvone is (−), and (R)-limonene, from orange peel, is (+).'
  right: Measure the sign, or look it up. Knowing one enantiomer's sign gives you the other's.
- wrong: A sample that turns the light by 0° has no chiral molecules in it.
  why: In a racemic mixture every molecule is chiral, and the turns cancel.
  right: A reading of 0° can mean achiral molecules, equal amounts of two enantiomers, or turns from different compounds that happen to cancel. The light alone cannot tell you which.
```

## Tips

- Halfway check: an ee of 0% is 50 to 50, and an ee of 100% is one pure enantiomer. 50% ee is 75 to 25.
- The rule that the rotation is in proportion to the ee holds well in dilute solutions of most compounds. Chemists confirm an important ee by separating the two enantiomers.

## Reminders

```quarry-remind
- skill: Tell R from S at a chiral center
  text: A center has two arrangements, R and S, and each is the mirror image of the other.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the other enantiomer'
  q: The (R) enantiomer of a compound has [α] = +23.1°. What are the values for the (S) enantiomer and for the racemic mixture?
  steps:
  - do: '(S): −23.1°.'
    because: Enantiomers have the same size and opposite signs.
  - do: 'Racemic mixture: 0.50 · 23.1° + 0.50 · (−23.1°) = 0°.'
    because: Equal amounts cancel.
  a: |-
    (S): −23.1°
    Racemic mixture: 0°
  check: The two pure values lie the same distance from 0 on opposite sides, and the racemic mixture lies halfway between them.
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/ladder/rung-1-the-other-enantiomer
- title: 'Rung 2: ee from amounts'
  q: A flask holds 30 g of the (R) enantiomer and 10 g of the (S) enantiomer. Find the ee.
  steps:
  - do: 'Shares: 30 ÷ 40 = 75% and 10 ÷ 40 = 25%.'
    because: The whole sample is 40 g.
  - do: "75% − 25% = 50%."
    because: The ee is the difference of the shares.
  a: "50% ee, in favor of (R)"
  check: Pair 10 g with 10 g. Of 40 g, 20 g has no partner, and 20 ÷ 40 = 50%.
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/ladder/rung-2-ee-from-amounts
- title: 'Rung 3: specific rotation from a reading'
  q: A solution with 0.150 g/mL in a 20 cm tube turns the light by +3.90°. Find [α].
  steps:
  - do: "20 cm = 2.00 dm."
    because: The formula takes the length in decimeters.
  - do: '[α] = [[+3.90°|2.00 · 0.150]] = [[+3.90°|0.300]] = +13.0°.'
    because: Divide the reading by length times concentration.
  a: "+13.0°"
  check: "13.0 · 2.00 · 0.150 = 3.90, the reading."
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/ladder/rung-3-specific-rotation-from-a-reading
- title: 'Rung 4: mix a racemate with a pure enantiomer'
  q: You mix 3.0 g of a racemic mixture with 1.0 g of its pure (+) enantiomer, for which [α] = +48°. Find the ee and the specific rotation of the mixture.
  steps:
  - do: '(+): 1.5 + 1.0 = 2.5 g. (−): 1.5 g. In all 4.0 g.'
    because: Half of the racemic mixture is (+).
  - do: ee = [[2.5 − 1.5|4.0]] · 100% = 25%.
    because: One gram out of four has no partner.
  - do: '[α] = 0.25 · 48° = +12°.'
    because: The rotation is in proportion to the ee.
  a: "25% ee\n+12°"
  check: 'Weigh the parts directly: 3.0 g at 0° and 1.0 g at +48° give [[0 + 48|4.0]] = +12°.'
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/ladder/rung-4-mix-a-racemate-with-a-pure-enantiomer
```

## Flash cards

```quarry-flash
- q: What is a racemic mixture, and what is its rotation?
  a: Equal amounts of two enantiomers. Its rotation is 0°.
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/flash/what-is-a-racemic-mixture-and
- q: A sample is 90% (R) and 10% (S). What is its ee?
  a: "80%, because 90 − 10 = 80."
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/flash/a-sample-is-90-r-and
- q: Which properties of two enantiomers are the same, and which are not?
  a: Melting point, boiling point, density and solubility in water are the same. The sign of the rotation differs, and the behavior toward chiral partners can differ.
  id: organic-chemistry/alkanes-conformations-and-chirality/optical-rotation-and-mixtures/flash/which-properties-of-two-enantiomers-are
```
