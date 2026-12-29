---
id: "0550d361-559c-5001-94c8-856a811d6beb"
slug: overview
title: Exploring data and study design
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/exploring-data-and-study-design
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - distributions-histograms-and-box-plots
  - mean-median-iqr-and-standard-deviation
  - two-way-tables-and-simpsons-paradox
  - sampling-bias-and-experimental-design
---

# Exploring data and study design

## The story

Data does not speak until you look at its shape, its center, its spread, and how it was collected. This unit starts by turning raw numbers into histograms and box plots so clusters, skew, and outliers stand out at once. Next you measure center and spread with the mean, median, interquartile range, and standard deviation, and compare groups in two-way tables where Simpson's Paradox can flip a combined trend. The unit closes with random sampling, bias, and randomized controlled experiments so you know when data supports a general claim or a causal conclusion.

## In picture-book words

```quarry-eli5
text: |-
  Imagine timing your morning bus wait for a month and writing the minutes on index cards. A messy pile of thirty cards tells you almost nothing. Sort those cards into equal time buckets and line them up in order: right away you see where most mornings land, how wide the typical wait stretches, and whether one morning had an unusually long wait.

  A single summary number like an average can hide the real picture. Suppose 18 mornings take under 10 minutes, 8 run in the 10-to-20-minute bucket, 3 run in the 20-to-30-minute bucket, and one bus breakdown leaves you waiting 52 minutes: that single breakdown pulls the average upward even though a typical morning wait did not change. Reading the median alongside the mean shows both the typical wait and the pull of that single breakdown.

  How you gather the cards matters even more than how you summarize them. Asking only riders who look annoyed gives a biased picture, and noticing that riders carry umbrellas on slow bus mornings does not show that umbrellas slow down buses. Study design determines whether a data set supports generalizing to a population or testing cause and effect.
visual:
  kind: fntable
  params:
    in: Wait (min)
    out: Days
    x:
    - '[0, 10)'
    - '[10, 20)'
    - '[20, 30)'
    - '[30, 40)'
    - '[40, 50)'
    - '[50, 60)'
    "y":
    - 18
    - 8
    - 3
    - 0
    - 0
    - 1
    eval:
    - '[0, 10)'
  caption: 'The thirty morning bus waits sorted into equal 10-minute bins: 18 mornings cluster in [0, 10), 8 in [10, 20), 3 in [20, 30), two bins are empty, and the 1 breakdown delay of 52 minutes lands in [50, 60).'
```

## The plan

```quarry-plan
know:
- Mean x̄ = [[Σ x_{i}|n]]; median is the middle ordered value for odd n, or the average of the two middle ordered values for even n.
- IQR = Q_{3} − Q_{1}, with outlier fences Q_{1} − 1.5·IQR and Q_{3} + 1.5·IQR.
- For n ≥ 2, sample variance s² = [[Σ (x_{i} − x̄)²|n − 1]] and standard deviation s = √{s²} (undefined for n = 1 because the denominator is zero).
- Random sampling supports generalizing to a population; random assignment supports cause and effect.
rebuild:
- Conditional distributions in a two-way table. Rebuild them by dividing each cell count by its row or column total (defined whenever that row or column total is positive).
- How moving an observation farther out pulls the mean. Rebuild it by picturing a balance beam where shifting one point outward pulls the fulcrum toward it, which often places the mean past the median in a skewed tail.
- Why Simpson's Paradox happens. Rebuild it by comparing the subgroup rates alongside each group's share of its total in each subgroup (the weights that combine those subgroup rates into the overall rate).
sheet:
- 'Five-number summary: min, Q_{1}, median, Q_{3}, max.'
- 'Symmetric data without outliers: report mean and standard deviation.'
- 'Skewed data or outliers: report median and IQR.'
- 'Experimental design tools: control or placebo group, blinding, blocking, and replication.'
devices:
- Outliers and extreme tail values pull the mean; the median resists them.
- Random sample generalizes; random assignment supports cause and effect.
- Row total for row rates; check subgroups before trusting the combined rate.
```

## Refreshers

```quarry-refresh
id: statistics/exploring-data-and-study-design/refresh/percents-and-proportions
title: Percents and proportions
plain: When the whole (denominator) is positive, a proportion divides a part by that whole to give a number from 0 to 1 inclusive (it is undefined if the whole is 0). Multiplying that decimal by 100 writes the same share as a percent. Using either a proportion or a percent places counts from groups of different sizes on a common scale.
why: 'Raw counts mislead when group sizes differ: 20 late trains out of 40 is a far worse rate than 20 late trains out of 400. Dividing by the group total places every group on the same scale from 0 to 1.'
steps:
- 'The problem: 18 of 40 commuters ride the bus. Write the share as a proportion and as a percent.'
- 'Form the fraction of part over whole: [[18|40]].'
- 'Divide both numerator and denominator by 2 (which preserves the fraction''s value) to get [[9|20]], then divide: 9 ÷ 20 = 0.45.'
- 'Multiply by 100 to convert to a percent: 0.45 × 100 = 45, so the proportion is 0.45 and the percent is 45%.'
- 'Check: 45% of 40 is 0.45 × 40 = 18.'
tryit:
- id: statistics/exploring-data-and-study-design/refresh/percents-and-proportions/try/12-of-50
  q: "12 of 50 online orders are marked for pickup. What is the proportion and percent?"
  a: Proportion 0.24, or 24%, because [[12|50]] = [[24|100]] = 0.24.
- id: statistics/exploring-data-and-study-design/refresh/percents-and-proportions/try/35-pct-of-80
  q: If 35% of 80 theater seats are filled, how many seats are occupied?
  a: "28 seats, because 0.35 × 80 = 28."
counter:
- wrong: "18 out of 40 is [[18|22]] ≈ 81.8%."
  why: "22 is the remaining part (40 − 18), not the whole group of 40."
  right: 'Divide the part by the whole: [[18|40]] = 0.45 = 45%.'
tips:
- 'Always name the denominator aloud first: ask ''out of which whole group?'' before dividing.'
visual:
  kind: fraction_bars
  params:
    fractions:
    - - 1
      - 4
    - - 2
      - 5
    - - 3
      - 4
  caption: Proportions 0.25, 0.40, and 0.75 shown as shaded fractions of one whole bar.
```

```quarry-refresh
id: statistics/exploring-data-and-study-design/refresh/ordered-lists-and-medians
title: Ordered lists and medians
plain: Sorting a data set from smallest to largest puts every observation in rank order, much like lining up students from shortest to tallest so each person's height matches their place in line. The median is the value sitting right in the middle of that sorted list. When the list has an even number of values, average the two middle numbers.
why: Position in an unsorted list depends on recording order rather than size. In a sorted list, at least half the values fall at or below the median and at least half fall at or above it.
steps:
- 'The problem: find the median of {14, 7, 19, 11, 24, 15}.'
- 'Sort from least to greatest so the middle positions depend on numerical value rather than recording order: 7, 11, 14, 15, 19, 24.'
- 'Count the values: n = 6, which is even, so locate positions 3 and 4, which are 14 and 15.'
- 'With six observations there is no single middle entry, so average the two middle values in positions 3 and 4: [[14 + 15|2]] = 14.5.'
- 'Check: three values (7, 11, 14) lie below 14.5, three values (15, 19, 24) lie above 14.5, and 14.5 is the midpoint of the two middle values 14 and 15 because 14.5 − 14 = 0.5 = 15 − 14.5.'
tryit:
- id: statistics/exploring-data-and-study-design/refresh/ordered-lists-and-medians/try/odd-list
  q: Find the median of {9, 3, 12, 6, 15}.
  a: "9, because the sorted list 3, 6, 9, 12, 15 has 9 in the third of five positions."
- id: statistics/exploring-data-and-study-design/refresh/ordered-lists-and-medians/try/even-list
  q: Find the median of {4, 10, 6, 12}.
  a: "8, because sorting gives 4, 6, 10, 12 and [[6 + 10|2]] = 8."
counter:
- wrong: The median of {14, 7, 19, 11, 24} is 19 because 19 is in the third spot.
  why: The list was not sorted before taking the middle position.
  right: Sort to {7, 11, 14, 19, 24}; the true middle value is 14.
tips:
- Count how many numbers you wrote in the sorted list so you never drop a duplicate value.
visual:
  kind: number_line
  params:
    lo: 7
    hi: 24
    lo_closed: true
    hi_closed: true
    marks:
    - - 7
      - "7"
    - - 11
      - "11"
    - - 14
      - "14"
    - - 14.5
      - Med 14.5
    - - 15
      - "15"
    - - 19
      - "19"
    - - 24
      - "24"
  caption: The six sorted observations (7, 11, 14, 15, 19, 24) on a number line with the median 14.5 halfway between 14 and 15.
```

## Vocabulary

```quarry-vocab
- id: statistics/exploring-data-and-study-design/term/distribution
  term: distribution
  pronunciation: dis-trih-BYOO-shun
  plain: The complete pattern of values a variable takes and how often each value or range of values occurs.
  like: A skyline showing how tall each neighborhood's buildings are.
  example: Most test scores cluster between 70 and 90 with a thin tail down to 45.
  visual:
    kind: fntable
    params:
      in: Score bin
      out: Count
      x:
      - '[40, 50)'
      - '[50, 60)'
      - '[60, 70)'
      - '[70, 80)'
      - '[80, 90)'
      - '[90, 100)'
      "y":
      - 1
      - 2
      - 5
      - 11
      - 14
      - 7
    caption: Counts across score bins describe the distribution of 40 exams, including one score in [40, 50).
- id: statistics/exploring-data-and-study-design/term/histogram
  term: histogram
  pronunciation: HIS-tuh-gram
  plain: A graph for a numerical variable whose touching bars span consecutive intervals (typically equal-width so bar heights show count or relative frequency; unequal widths use frequency density so bar area reflects frequency).
  like: Sorting coins into equal-width slots where taller stacks mark crowded values.
  example: Battery life for 30 laptops grouped into 2-hour bins from 4 to 12 hours.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Laptop Battery Life (n = 30)
        layer:
        - mark:
            type: bar
            binSpacing: 0
            stroke: '#ffffff'
            strokeWidth: 1.5
          data:
            values:
            - min: 4
              max: 6
              count: 4
            - min: 6
              max: 8
              count: 9
            - min: 8
              max: 10
              count: 12
            - min: 10
              max: 12
              count: 5
          encoding:
            x:
              field: min
              type: quantitative
              bin:
                binned: true
                step: 2
              title: Battery life (hr)
              scale:
                domain:
                - 4
                - 12
            x2:
              field: max
            "y":
              field: count
              type: quantitative
              title: Laptops
              scale:
                domain:
                - 0
                - 14
        - mark:
            type: text
            dy: -6
          data:
            values:
            - mid: 5
              count: 4
              label: "4"
            - mid: 7
              count: 9
              label: "9"
            - mid: 9
              count: 12
              label: "12"
            - mid: 11
              count: 5
              label: "5"
          encoding:
            x:
              field: mid
              type: quantitative
            "y":
              field: count
              type: quantitative
            text:
              field: label
              type: nominal
        data:
          values: []
    caption: Histogram with touching 2-hour bars for 30 laptops, peaking at 12 laptops in [8, 10).
- id: statistics/exploring-data-and-study-design/term/box-plot
  term: box plot
  pronunciation: boks plot
  plain: A compact graph that draws a box from Q_{1} to Q_{3} with a median line, whiskers to the smallest and largest observations within the 1.5 × IQR fences, and any outliers plotted individually.
  like: A suitcase covering the middle half of the data with arms stopping at the farthest non-outlier values.
  example: A box from Q_{1} = 26 to Q_{3} = 36 with median 32, whiskers to 22 and 40, upper fence 51, and a separate dot for an outlier at 62.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Modified Box Plot of Repair Times
        width: 460
        height: 140
        encoding:
          x:
            field: x
            type: quantitative
            title: Repair time (min)
            scale:
              domain:
              - 18
              - 66
          "y":
            field: "y"
            type: quantitative
            scale:
              domain:
              - 0
              - 10
            axis: null
        layer:
        - mark: line
          data:
            values:
            - x: 22
              "y": 4
            - x: 22
              "y": 6
            - x: 22
              "y": 5
            - x: 26
              "y": 5
            - x: 26
              "y": 3.5
            - x: 26
              "y": 6.5
            - x: 36
              "y": 6.5
            - x: 36
              "y": 3.5
            - x: 36
              "y": 5
            - x: 40
              "y": 5
            - x: 40
              "y": 4
            - x: 40
              "y": 6
        - mark: point
          data:
            values:
            - x: 62
              "y": 5
        - mark:
            type: rule
            strokeDash:
            - 6
            - 4
          data:
            values:
            - x: 51
              "y": 0
              y2: 10
          encoding:
            x:
              field: x
              type: quantitative
            "y":
              field: "y"
              type: quantitative
              axis: null
            y2:
              field: y2
        - mark: line
          data:
            values:
            - x: 26
              "y": 3.5
            - x: 36
              "y": 3.5
        - mark: line
          data:
            values:
            - x: 32
              "y": 3.5
            - x: 32
              "y": 6.5
        - mark: text
          data:
            values:
            - x: 22
              "y": 7.6
              label: Min 22
            - x: 32
              "y": 7.6
              label: Med 32
            - x: 40
              "y": 9.1
              label: Whisker 40
            - x: 51
              "y": 7.6
              label: Fence 51
            - x: 62
              "y": 9.1
              label: Outlier 62
          encoding:
            text:
              field: label
              type: nominal
        - mark: text
          data:
            values:
            - x: 26
              "y": 1.8
              label: Q1 26
            - x: 36
              "y": 1.8
              label: Q3 36
          encoding:
            text:
              field: label
              type: nominal
        data:
          values: []
    caption: 'Modified box plot of 11 repair times: box from Q1 = 26 to Q3 = 36 with median 32, whiskers to 22 and 40, dashed upper fence at 51, and outlier plotted separately at 62.'
- id: statistics/exploring-data-and-study-design/term/skewness
  term: skewness
  pronunciation: SKYOO-nis
  plain: Asymmetry in a distribution, meaning the two sides around the center are not mirror images; a noticeably longer tail on one side is a common visual cue, though a distribution with equal tail extents can still be skewed when frequencies differ on the two sides.
  like: A mountain with a steep face on one side and a long gentle slope on the other.
  example: Household incomes are right-skewed because a few very high incomes stretch the right tail.
  visual:
    kind: number_line
    params:
      lo: 10
      hi: 48
      lo_closed: true
      hi_closed: true
      marks:
      - - 12.5
        - Q1
      - - 17
        - Med
      - - 22
        - Mean
      - - 29.5
        - Q3
      - - 48
        - Long right tail
    caption: 'Summary landmarks of a right-skewed data set on a number line: the upper half stretches far to the right (48 − 17 = 31 versus 17 − 10 = 7) and the mean (22) sits above the median (17), though a number line of landmarks alone does not display frequencies or peaks and skew alone does not guarantee that the mean exceeds the median in every distribution.'
- id: statistics/exploring-data-and-study-design/term/mean
  term: mean
  pronunciation: meen
  plain: The arithmetic average of a data set, found by adding all observations and dividing by the count n.
  like: Pooling everyone's money and handing out equal shares.
  example: For {6, 8, 10, 10, 16}, the mean is [[50|5]] = 10.
  visual:
    kind: balance
    params:
      left: −4, −2 below 10
      right: "+6 above 10"
    caption: The mean sits at the balance point where distances below and above cancel to zero.
- id: statistics/exploring-data-and-study-design/term/interquartile-range
  term: interquartile range
  pronunciation: in-ter-KWOR-tyle raynj
  plain: The spread of the middle 50% of an ordered data set, equal to Q_{3} − Q_{1}, which resists outliers.
  like: Measuring the width of the middle half of a line of runners while ignoring stragglers.
  example: With Q_{1} = 17 and Q_{3} = 25, the IQR is 25 − 17 = 8.
  visual:
    kind: number_line
    params:
      lo: 17
      hi: 25
      lo_closed: true
      hi_closed: true
      notation: true
      marks:
      - - 17
        - Q1 = 17
      - - 21
        - Med = 21
      - - 25
        - Q3 = 25
    caption: The IQR spans from Q1 = 17 to Q3 = 25, a width of 8 units.
- id: statistics/exploring-data-and-study-design/term/standard-deviation
  term: standard deviation
  pronunciation: STAN-derd dee-vee-AY-shun
  plain: 'A measure of spread around the mean: sample standard deviation s is the square root of sample variance s², and population standard deviation σ is the square root of population variance σ².'
  like: A ruler showing how far an ordinary observation lands from the average.
  example: For {2, 2, 5, 8, 8}, s² = 9 so s = 3.
  visual:
    kind: number_line
    params:
      lo: 2
      hi: 8
      lo_closed: true
      hi_closed: true
      marks:
      - - 2
        - x̄ − s = 2
      - - 5
        - x̄ = 5
      - - 8
        - x̄ + s = 8
    caption: Standard deviation s = 3 spans one typical step below (2) and above (8) the mean 5.
- id: statistics/exploring-data-and-study-design/term/confounding-variable
  term: confounding variable
  pronunciation: kon-FOWN-ding VAIR-ee-uh-bul
  plain: A third variable that influences both the explanatory factor and the outcome (a common cause rather than an effect of either), mixing its effect with the explanatory factor's effect in the data.
  like: Two cooks adding spice to the same pot so you cannot tell which one made the soup hot.
  example: In an observational comparison of two bike shops, bike type is a possible confounder when electric bikes have lower same-day completion rates and make up a much larger share of one shop's jobs (confirming a true causal confounder requires outside context beyond the observed rates alone).
  visual:
    kind: value_rows
    params:
      headings:
      - Shop
      - Std / Elec
      - Overall
      rows:
      - - Shop A
        - "80% / 40%"
        - "70.8%"
      - - Shop B
        - "90% / 50%"
        - "59.2%"
      focus:
      - 1
      - 2
    caption: Within both bike types, Shop B has the higher same-day rate (90% vs 80% on standard bikes, 50% vs 40% on electric bikes), yet Shop A has the higher overall rate (70.8% vs 59.2%) because electric bikes make up 77% of Shop B's jobs versus 23% of Shop A's.
```
