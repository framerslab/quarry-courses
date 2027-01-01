---
id: df6e8863-76bf-5d70-8614-2577e74bf217
slug: series-and-parallel-capacitors-and-inductors
title: Series and parallel capacitors and inductors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Series and parallel capacitors and inductors

## In plain words

Two buckets side by side hold as much as one wide bucket, and two capacitors side by side act as one larger capacitor. Join their ends, top to top and bottom to bottom, and they are in parallel: their capacitances add. Put them one after the other, in series, and the pair acts as a smaller capacitor than either one. If both start empty, the same charge has to go onto both, and each one takes a share of the voltage. Inductors go the other way round. In series they add. In parallel the pair has less inductance than either one. So inductors combine the way resistors do, and capacitors combine the opposite way.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Part
  - Series
  - Parallel
  rows:
  - - R
    - adds
    - shrinks
  - - L
    - adds
    - shrinks
  - - C
    - shrinks
    - adds
  focus:
  - 3
caption: The capacitor is the odd one out. Shrinks means that the result is smaller than the smallest part.
```

![Values compared in marked rows](./assets/diagrams/series-and-parallel-capacitors-and-inductors-picture-1.svg)

## Why it works

In parallel, two capacitors have the same voltage, so the same slope, and their currents add: i = C_{1} [[dv|dt]] + C_{2} [[dv|dt]] = (C_{1} + C_{2}) [[dv|dt]]. That is the law of one capacitor of size C_{1} + C_{2}. In series they carry the same current, so their slopes are [[i|C_{1}]] and [[i|C_{2}]], and their voltages add. The whole slope is i([[1|C_{1}]] + [[1|C_{2}]]), so the reciprocals add. For inductors the roles of v and i swap, and so do the two rules.

## The rule

Capacitors in parallel: C_{eq} = C_{1} + C_{2} + ⋯. Capacitors in series: [[1|C_{eq}]] = [[1|C_{1}]] + [[1|C_{2}]] + ⋯, which for two is C_{eq} = [[C_{1}C_{2}|C_{1} + C_{2}]]. Inductors in series: L_{eq} = L_{1} + L_{2} + ⋯. Inductors in parallel: [[1|L_{eq}]] = [[1|L_{1}]] + [[1|L_{2}]] + ⋯. The inductor rules hold when the field of one coil does not pass through another.

## How to do it

1. Find what two parts share. Both ends joined means parallel. One path with no branch between them means series.
2. Pick the rule: capacitors add in parallel, and inductors add in series. For the other arrangement, add the reciprocals and turn the result over.
3. Work from the innermost group outward, and redraw after each step.
4. Check the size. Adding gives more than the largest part. Reciprocals give less than the smallest.
5. To split a voltage over series capacitors that started empty, find the charge q = C_{eq}V. Each one holds that same q, so each one's voltage is q divided by its own C.

## Worked example

```quarry-example
id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/example
title: Three capacitors on one supply
q: A 9 μF capacitor is in series with a parallel pair of 10 μF and 8 μF. All three start empty, and the group is then charged to 12 V. Find the equivalent capacitance, and the voltage across each part.
steps:
- do: 'The parallel pair: 10 μF + 8 μF = 18 μF.'
  because: Start with the innermost group, and parallel capacitances add.
- do: 'In series with 9 μF: C_{eq} = [[9 · 18|9 + 18]] = [[162|27]] = 6 μF.'
  because: 'Two capacitors in series: product over sum.'
- do: 'Charge: q = 6 μF × 12 V = 72 μC.'
  because: The group takes the charge of its equivalent, and in series the same charge goes onto each part.
- do: 'The 9 μF capacitor: [[72 μC|9 μF]] = 8 V. The pair: [[72 μC|18 μF]] = 4 V.'
  because: v = [[q|C]] for each part.
a: |-
  C_{eq} = 6 μF
  8 V across the 9 μF capacitor
  4 V across the 10 μF and the 8 μF capacitors
check: The voltages add to 8 + 4 = 12 V. The pair holds 10 μF × 4 V + 8 μF × 4 V = 40 + 32 = 72 μC, the same charge as the 9 μF capacitor.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[12 V] --> A[9 μF]
        A --> B[10 μF]
        A --> C[8 μF]
        B --> G[0 V]
        C --> G
    title: One in series with a pair
  caption: The 9 μF capacitor is in series with the pair, 10 μF and 8 μF side by side.
```

## The trap

Treating capacitors as if they were resistors. In series, resistances add and capacitances do not. If your answer for capacitors in series is larger than the smallest one, you used the wrong rule.

## Other ways to see it

```quarry-ways
- label: As plates
  text: Two equal capacitors in parallel are like one with twice the plate area. It holds twice the charge at the same voltage, so C doubles. In series they are like one with twice the gap between its outer plates. The same charge then takes twice the voltage, so C halves.
- label: By what the parts share
  text: Parallel parts share their voltage, and series parts share their current. Write each part's law with the shared quantity, then add the other one. Every rule of this lesson comes out of that one move.
  visual:
    kind: value_rows
    params:
      headings:
      - Joined in
      - Same
      - Add up
      rows:
      - - Parallel
        - voltage
        - currents
      - - Series
        - current
        - voltages
      focus: []
    caption: What parts have in common, and what adds.
```

## Common mistakes

```quarry-counter
- wrong: "10 μF and 40 μF in series make 50 μF."
  why: Adding is the rule for capacitors in parallel. In series each one takes part of the voltage, so the pair holds less charge for each volt.
  right: '[[10 · 40|10 + 40]] = 8 μF.'
- wrong: Two capacitors in series always share the voltage equally.
  why: Two that started empty hold the same charge, and v = [[q|C]], so the smaller capacitor takes the larger voltage.
  right: Of 12 V across 9 μF and 18 μF that started empty, the 9 μF capacitor takes 8 V.
```

## Tips

- Memory cue: L goes with R, and C goes against them.
- Keep every value in the same prefix, all in μF or all in mH, and the answer comes out in it too.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: A capacitor obeys i = C [[dv|dt]] and holds the charge q = Cv. An inductor obeys v = L [[di|dt]].
- skill: Kirchhoff's laws
  text: Currents into a node equal currents out of it, and voltages along a series path add up to the whole.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/ladder/rung-1-two-equal-capacitors
  title: 'Rung 1: two equal capacitors'
  q: Two 33 μF capacitors are joined first in parallel, then in series. Find the equivalent capacitance each time.
  steps:
  - do: 'In parallel: 33 + 33 = 66 μF.'
    because: They share a voltage, so their currents add.
  - do: 'In series: [[33 · 33|33 + 33]] = 16.5 μF.'
    because: Product over sum. For two equal ones that is half of one.
  a: "66 μF in parallel and 16.5 μF in series"
  check: Half of 66 μF is 33 μF. In series, [[1|33]] + [[1|33]] = [[2|33]], and turned over that is 16.5.
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/ladder/rung-2-two-coils
  title: 'Rung 2: two coils'
  q: A 12 mH and a 20 mH inductor stand far apart, so that neither field reaches the other coil. Find their inductance in series and in parallel.
  steps:
  - do: 'In series: 12 + 20 = 32 mH.'
    because: They share a current, so their voltages add.
  - do: 'In parallel: [[12 · 20|12 + 20]] = [[240|32]] = 7.5 mH.'
    because: The reciprocals add, which for two parts is product over sum.
  a: "32 mH in series and 7.5 mH in parallel"
  check: "32 − 20 = 12. In parallel, [[1|12]] + [[1|20]] = [[5|60]] + [[3|60]] = [[8|60]], and [[60|8]] = 7.5."
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/ladder/rung-3-three-in-a-row
  title: 'Rung 3: three in a row'
  q: Capacitors of 4 μF, 5 μF and 20 μF are in series. Find the equivalent capacitance.
  steps:
  - do: '[[1|C_{eq}]] = [[1|4]] + [[1|5]] + [[1|20]] = [[5|20]] + [[4|20]] + [[1|20]] = [[10|20]].'
    because: With three parts, add the three reciprocals over one common denominator. Product over sum is for two at a time.
  - do: C_{eq} = [[20|10]] = 2 μF.
    because: Turn the sum over at the end.
  a: "2 μF"
  check: 'Two at a time: [[4 · 5|9]] = [[20|9]] μF, then with 20 μF the product is [[400|9]] and the sum is [[200|9]], and [[400|200]] = 2.'
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/ladder/rung-4-build-a-value-you-do-not-have
  title: 'Rung 4: build a value you do not have'
  q: You need 15 μF, and the drawer holds only 10 μF capacitors. Show how three of them make 15 μF.
  steps:
  - do: One alone gives 10 μF, so 5 μF is missing.
    because: Parallel parts add, so look for a second branch of 5 μF.
  - do: Two in series give [[10 · 10|10 + 10]] = 5 μF.
    because: Two equal capacitors in series give half of one.
  - do: 'Put that series pair in parallel with the third: 5 + 10 = 15 μF.'
    because: Parallel capacitances add.
  a: Two in series, and that pair in parallel with the third
  check: At 6 V the single one holds 60 μC. The pair has 3 V on each and holds 30 μC. The total is 90 μC, and 90 μC ÷ 6 V = 15 μF.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/flash/how-do-you-combine-capacitors-in
  q: How do you combine capacitors in parallel?
  a: 'Add them: C_{eq} = C_{1} + C_{2} + ⋯.'
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/flash/which-is-smaller-than-its-smallest
  q: 'Which is smaller than its smallest part: inductors in series, or inductors in parallel?'
  a: Inductors in parallel, because their reciprocals add.
- id: electrical-engineering/energy-storage-and-transients/series-and-parallel-capacitors-and-inductors/flash/two-empty-capacitors-in-series-are
  q: Two empty capacitors in series are charged together. What do they have in common?
  a: The charge q. The voltage splits as [[q|C]], so the smaller capacitor takes more of it.
```
