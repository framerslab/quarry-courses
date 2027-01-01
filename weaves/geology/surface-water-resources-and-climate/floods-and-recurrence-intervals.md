---
id: a6165f61-af48-57ae-9901-b952a60e939e
slug: floods-and-recurrence-intervals
title: Floods and recurrence intervals
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Floods and recurrence intervals

## In plain words

Nobody can name the date of a river's next big flood, because it depends on rain and snow that have not fallen. What you can give is a chance. Keep a list of the river's **annual peak**, the highest flow of each year. Small peaks fill the list and huge ones are rare. If a flow is reached in about 1 year out of every 50, its chance in any one year is 1 in 50, or 2%, and people call it a 50-year flood. The name tempts you to wait 50 years for the next. The river keeps no calendar. It is like a die with 50 sides, rolled once a year: the same side can come up twice in a row, or stay away for a century.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Chance of a 100-year flood (%)
    data:
      values:
      - "n": 0
        c: 0
      - "n": 10
        c: 9.6
      - "n": 20
        c: 18.2
      - "n": 30
        c: 26
      - "n": 40
        c: 33.1
      - "n": 50
        c: 39.5
      - "n": 60
        c: 45.3
      - "n": 70
        c: 50.5
      - "n": 80
        c: 55.2
      - "n": 90
        c: 59.5
      - "n": 100
        c: 63.4
      - "n": 120
        c: 70.1
      - "n": 140
        c: 75.5
      - "n": 160
        c: 80
      - "n": 180
        c: 83.6
      - "n": 200
        c: 86.6
    mark: line
    encoding:
      x:
        field: "n"
        type: quantitative
        title: Length of the wait (years)
      "y":
        field: c
        type: quantitative
        title: Chance (%)
        scale:
          domain:
          - 0
          - 100
caption: 'The chance of at least one 100-year flood grows with the wait: 26% in 30 years, 63% in 100, and never quite 100%.'
```

![Chance of a 100-year flood (%). Chance (%) by Length of the wait (years). From 0 at 0 up to 86.6 at 200.](./assets/diagrams/floods-and-recurrence-intervals-picture-1.svg)

## Why it works

Suppose the river and its climate stay the same and one year says nothing about the next, so next year's peak is drawn from the same bag as the N peaks on your list. Sorted by size, those N peaks, no two of them equal, leave N + 1 gaps: one above the largest, one below the smallest, and N − 1 between neighbors. Next year's peak has to land in one of them, and before any peak is known no gap is favored over another. The peak ranked m has m gaps above it, so a fair estimate of the chance of going past it is m out of N + 1. For several years, count the quiet ones: each year stays quiet with chance 1 − P, and the chances of independent years multiply.

## The rule

If a flow has the chance P of being reached in any one year, its **recurrence interval** is T = [[1|P]] years. A record gives an estimate: rank N annual peaks from the largest, m = 1, down. For the peak ranked m, T ≈ [[N + 1|m]] and P ≈ [[m|N + 1]].
If the river does not change and one year's peak says nothing about the next year's, the chance of at least one such flood in n years is 1 − (1 − P)^{n}.

## How to do it

1. List the highest flow of each year and count the years, N.
2. Rank the peaks from the largest, m = 1, to the smallest, m = N.
3. Divide N + 1 by the rank to get T, and take 1 ÷ T for the chance in one year.
4. For n years, find the chance that all n stay quiet, (1 − P)^{n}, and subtract it from 1.

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/example
title: The second largest peak in 24 years
q: A gauge has recorded a river's annual peak for 24 years. The river stays the same, and one year says nothing about the next. A peak of 310 m³/s ranks second. Estimate its recurrence interval, its chance in any one year, and the chance that a flow this high comes at least once in the next 10 years.
steps:
- do: T = [[24 + 1|2]] = 12.5 years.
  because: N = 24 and m = 2.
- do: P = [[1|12.5]] = 0.08, or 8%.
  because: The yearly chance is one over the recurrence interval.
- do: 'Ten quiet years: 0.92^{10} ≈ 0.434.'
  because: Each year stays quiet with chance 1 − 0.08 = 0.92, and the ten chances multiply.
- do: 'At least one: 1 − 0.434 = 0.566.'
  because: Either all ten years are quiet or at least one is not.
a: |-
  T = 12.5 years
  P = 8% in any one year
  About a 57% chance in the next 10 years
check: 'From the gaps: 2 of the 25 gaps lie above it, and 2 ÷ 25 = 0.08. For the ten quiet years, square again and again: 0.92² ≈ 0.846, 0.846² ≈ 0.716 and 0.716² ≈ 0.513 make eight years, and 0.513 · 0.846 ≈ 0.434.'
```

## The trap

Hearing a schedule in the name. A 100-year flood is a flow with a 1% chance in every year, not one that comes each hundred years. After it has come, next year's chance is 1% again.

## Other ways to see it

```quarry-ways
- label: With nine years of records
  text: Sort nine annual peaks from the largest down. The second largest was reached or passed in 2 of the 9 years. The rule counts it as 2 out of 10, because next year's peak could also land above or below everything on the list. So its chance in a year is 20%, and on average it is reached once in 5 years.
  visual:
    kind: value_rows
    params:
      headings:
      - Rank m
      - T = 10 ÷ m
      - P = m ÷ 10
      rows:
      - - "1, the largest"
        - "10 years"
        - "10%"
      - - "2"
        - "5 years"
        - "20%"
      - - "5, the middle"
        - "2 years"
        - "50%"
      - - "9, the smallest"
        - "1.1 years"
        - "90%"
      focus:
      - 2
    caption: Nine peaks make N + 1 = 10 the top of the fraction.
- label: As one storm on a graph
  text: A graph of discharge against time through a storm is a **hydrograph**. It climbs to a peak and falls away. The wait from the center of the rain, the time around which its amounts balance, to the peak is the **lag time**. Pave the ground and less rain soaks in, while drains rush the rest to the river together. The peak comes sooner and stands higher, so flows that were rare become common and the old recurrence intervals stop fitting the river.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Flow after the same rain (m³/s)
        data:
          values:
          - h: 0
            q: 10
            land: forested
          - h: 1
            q: 10
            land: forested
          - h: 2
            q: 12
            land: forested
          - h: 3
            q: 16
            land: forested
          - h: 4
            q: 24
            land: forested
          - h: 5
            q: 34
            land: forested
          - h: 6
            q: 40
            land: forested
          - h: 7
            q: 38
            land: forested
          - h: 8
            q: 32
            land: forested
          - h: 9
            q: 26
            land: forested
          - h: 10
            q: 21
            land: forested
          - h: 11
            q: 17
            land: forested
          - h: 12
            q: 14
            land: forested
          - h: 0
            q: 10
            land: paved
          - h: 1
            q: 16
            land: paved
          - h: 2
            q: 42
            land: paved
          - h: 3
            q: 68
            land: paved
          - h: 4
            q: 60
            land: paved
          - h: 5
            q: 42
            land: paved
          - h: 6
            q: 28
            land: paved
          - h: 7
            q: 20
            land: paved
          - h: 8
            q: 15
            land: paved
          - h: 9
            q: 12
            land: paved
          - h: 10
            q: 11
            land: paved
          - h: 11
            q: 10
            land: paved
          - h: 12
            q: 10
            land: paved
        mark: line
        encoding:
          x:
            field: h
            type: quantitative
            title: Hours since the rain began
          "y":
            field: q
            type: quantitative
            title: Discharge (m³/s)
          color:
            field: land
            type: nominal
          strokeDash:
            field: land
            type: nominal
            scale:
              domain:
              - forested
              - paved
              range:
              - - 1
                - 0
              - - 5
                - 3
    caption: 'Made-up numbers for one valley: paved, it peaks at 68 m³/s after 3 hours; forested, at 40 m³/s after 6.'
```

## Ways to say and write it

```quarry-forms
words: The recurrence interval is estimated as one more than the number of years, divided by the rank.
sentence: As long as the river stays the same and the years do not affect one another, a 25-year flood has a 4% chance every year, whatever happened the year before.
math:
- T ≈ [[N + 1|m]]
- P = [[1|T]]
- chance of at least one in n years = 1 − (1 − P)^{n}
analogy: 'Rolling a die has no memory: a six last time does not make a six less likely now.'
```

## Strategy

```quarry-strategy
title: Which chance is being asked for?
steps:
- 'Turn the flood''s name into a yearly chance first: a T-year flood has P = 1 ÷ T.'
- Decide whether the question is about one year or a stretch of years.
flow:
- ask: Is the question about one year?
  "yes": The answer is P = 1 ÷ T, even if the same flood came last year.
  "no": Go on.
- ask: Is it about at least one flood in n years?
  "yes": Use 1 − (1 − P)^{n}.
  "no": For a flood in every one of n years, raise P to the power n.
```

## Common mistakes

```quarry-counter
- wrong: In 100 years a 100-year flood is certain to come.
  why: Each year can stay quiet, and a hundred quiet years have the chance 0.99^{100} ≈ 0.37.
  right: The chance of at least one in 100 years is about 63%.
- wrong: The largest peak in a 30-year list must be the 100-year flood.
  why: The largest of 30 peaks has T = 31 ÷ 1 = 31 years. A list cannot by itself name a flood much rarer than its own length.
  right: Rarer floods are estimated by fitting a curve to the list, and the estimate changes as the list grows or the valley changes.
```

## Tips

- Rank 1 is the largest: big flood, small rank, long interval.
- To find the chance of at least one, find the chance of none first.
- The rule rests on a river that stays the same. A new town, a dam or a changing climate makes the old list a poor guide.

## Reminders

```quarry-remind
- skill: Powers of a number below 1
  text: 'Multiplying by 0.9 again and again shrinks a number: 0.9² = 0.81 and 0.9³ = 0.729.'
- skill: Mass wasting, rivers, and deltas
  text: A flood's size is a discharge, Q = A · v, in m³/s.
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/ladder/rung-1-read-the-name
  title: 'Rung 1: read the name'
  q: What is the chance of a 20-year flood in any one year? What is the chance that the year passes without one?
  steps:
  - do: P = [[1|20]] = 0.05.
    because: The yearly chance is one over the recurrence interval.
  - do: 'Without one: 1 − 0.05 = 0.95.'
    because: The two chances cover everything, so they add to 1.
  a: "5%\n95%"
  check: "20 · 0.05 = 1: on average one such flood in 20 years."
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/ladder/rung-2-rank-a-short-record
  title: 'Rung 2: rank a short record'
  q: The table shows nine annual peaks in m³/s. Estimate the recurrence interval of the 150 m³/s peak and its chance in one year.
  visual:
    kind: fntable
    params:
      in: Year
      out: Peak
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      - 7
      - 8
      - 9
      "y":
      - 120
      - 85
      - 210
      - 150
      - 95
      - 175
      - 60
      - 140
      - 110
      eval:
      - 4
    caption: Annual peaks of a small river, in m³/s. Year 4 is the one asked about.
    given: true
  steps:
  - do: 'In order: 210, 175, 150, 140, 120, 110, 95, 85, 60. So 150 has rank m = 3.'
    because: Rank by size, not by date.
  - do: T = [[9 + 1|3]] ≈ 3.3 years.
    because: There are N = 9 years.
  - do: P = [[3|10]] = 0.30.
    because: One over T is m over N + 1.
  a: |-
    T ≈ 3.3 years
    P = 30%
  check: "10 ÷ 3.33 ≈ 3, the rank. In the list, 3 of the 9 years reached 150 m³/s, a share of 33%, close to the 30% of the rule."
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/ladder/rung-3-forty-years-by-the-river
  title: 'Rung 3: forty years by the river'
  q: A cabin stands exactly at the level that a 50-year flood reaches. One year says nothing about the next. What is the chance that the water reaches it at least once in 40 years?
  steps:
  - do: P = [[1|50]] = 0.02, so a quiet year has chance 0.98.
    because: Start with one year.
  - do: "0.98^{40} ≈ 0.446."
    because: All 40 years must be quiet, so raise 0.98 to the power 40.
  - do: "1 − 0.446 = 0.554."
    because: What is left is the chance that at least one year is not quiet.
  a: About 55%
  check: 'In steps of ten years: 0.98^{10} ≈ 0.817, and 0.817 to the power 4 is about 0.446. A 50-year flood is more likely than not within 40 years.'
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/ladder/rung-4-choose-the-flood-to-build-for
  title: 'Rung 4: choose the flood to build for'
  q: One year's peak says nothing about the next year's. A footbridge must last 20 years, and its owners accept at most a 10% chance that a flood tops it in that time. Is it enough to build it at the level of the 100-year flood? At the level of the 200-year flood?
  steps:
  - do: "100-year flood: 0.99^{20} ≈ 0.818, so the chance of at least one is 1 − 0.818 = 0.182."
    because: Twenty quiet years at 0.99 each.
  - do: "18.2% is more than 10%, so it is not enough."
    because: Compare with what the owners accept.
  - do: "200-year flood: P = 0.005 and 0.995^{20} ≈ 0.905, so the chance is 0.095."
    because: The same steps with 1 − 0.005 = 0.995.
  - do: "9.5% is less than 10%, so it is enough."
    because: The requirement is at most 10%.
  a: |-
    The 100-year flood is not enough: 18.2%.
    The 200-year flood is enough: 9.5%.
  check: 'In steps of ten years: 0.99^{10} ≈ 0.9044 and 0.9044² ≈ 0.818; 0.995^{10} ≈ 0.9511 and 0.9511² ≈ 0.905.'
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/flash/a-25-year-flood-came-last
  q: A 25-year flood came last year. What is its chance this year?
  a: "4%, because 1 ÷ 25 = 0.04, as long as one year says nothing about the next."
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/flash/the-largest-peak-in-49-years
  q: 'The largest peak in 49 years of records: what is its estimated recurrence interval?'
  a: "50 years, because (49 + 1) ÷ 1 = 50."
- id: geology/surface-water-resources-and-climate/floods-and-recurrence-intervals/flash/what-does-paving-a-valley-do
  q: What does paving a valley do to a storm's lag time and peak flow?
  a: The lag time gets shorter and the peak gets higher.
```
