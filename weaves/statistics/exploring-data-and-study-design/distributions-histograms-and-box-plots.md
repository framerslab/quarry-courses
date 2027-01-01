---
id: "5de5a361-0ad1-51b0-845c-42465439b5af"
slug: distributions-histograms-and-box-plots
title: Distributions, histograms and box plots
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Distributions, histograms and box plots

## In plain words

Picture sorting a month of daily delivery counts onto a shelf of equal-width, side-by-side buckets: the tallest stack marks the most common bucket (the modal interval for those bucket edges), a long trail of sparse buckets stretching to the right suggests right skew, and a lone card sitting far past the rest stands out as an outlier. A **distribution** tells you every value a variable (either a numeric quantitative measurement or a group-label categorical trait) takes and how often those values occur. A **histogram** draws touching bars over adjacent numeric bins to reveal peaks, gaps, and **skewness**, while a **box plot** summarizes the ordered data by its quartiles and flags **outliers** outside the 1.5·IQR fences defined in the rule below.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Modified Box Plot of Daily Deliveries
    width: 460
    height: 140
    encoding:
      x:
        field: x
        type: quantitative
        title: Daily deliveries
        scale:
          domain:
          - 10
          - 50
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
        - x: 14
          "y": 4
        - x: 14
          "y": 6
        - x: 14
          "y": 5
        - x: 17
          "y": 5
        - x: 17
          "y": 3.5
        - x: 17
          "y": 6.5
        - x: 25
          "y": 6.5
        - x: 25
          "y": 3.5
        - x: 25
          "y": 5
        - x: 27
          "y": 5
        - x: 27
          "y": 4
        - x: 27
          "y": 6
    - mark: point
      data:
        values:
        - x: 46
          "y": 5
    - mark:
        type: rule
        strokeDash:
        - 6
        - 4
      data:
        values:
        - x: 37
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
        - x: 17
          "y": 3.5
        - x: 25
          "y": 3.5
    - mark: line
      data:
        values:
        - x: 21
          "y": 3.5
        - x: 21
          "y": 6.5
    - mark: text
      data:
        values:
        - x: 14
          "y": 7.6
          label: Min 14
        - x: 21
          "y": 7.6
          label: Med 21
        - x: 27
          "y": 9.1
          label: Whisker 27
        - x: 37
          "y": 7.6
          label: Fence 37
        - x: 46
          "y": 9.1
          label: Outlier 46
      encoding:
        text:
          field: label
          type: nominal
    - mark: text
      data:
        values:
        - x: 17
          "y": 1.8
          label: Q1 17
        - x: 25
          "y": 1.8
          label: Q3 25
      encoding:
        text:
          field: label
          type: nominal
    data:
      values: []
caption: 'Modified box plot of the 11 daily deliveries: box from Q1 = 17 to Q3 = 25 with median 21, whiskers to 14 and 27, dashed upper fence at 37, and outlier plotted separately at 46.'
```

![Modified Box Plot of Daily Deliveries. Daily deliveries. Marked: Min 14, Med 21, Whisker 27, Fence 37, Outlier 46, Q1 17 and Q3 25.](./assets/diagrams/distributions-histograms-and-box-plots-picture-1.svg)

## Why it works

Raw lists of numbers obscure clusters, gaps, and tails that stand out in a frequency table or plot. Grouping values into equal-width intervals in a histogram preserves area-to-frequency proportionality so you can describe two separate shape features: symmetry or skew (symmetric, right-skewed, or left-skewed) and number of peaks (**unimodal** for one peak, **bimodal** for two peaks, or more). These features combine freely, so a histogram can be both symmetric and bimodal. A box plot summarizes any data set with five order landmarks (min, Q_{1}, median, Q_{3}, max) for side-by-side group comparisons, and the 1.5·IQR fence gives a fixed numerical rule for flagging unusual observations.

## The rule

Describe any quantitative distribution by shape, center, spread, and unusual features. The **five-number summary** is (min, Q_{1}, median, Q_{3}, max) with IQR = Q_{3} − Q_{1}; an observation is a suspected **outlier** if x < Q_{1} − 1.5·IQR or x > Q_{3} + 1.5·IQR.

## How to do it

1. Choose contiguous bins that cover every observation (for example, half-open intervals [0, 10), [10, 20), [20, 30) where the final upper endpoint exceeds the maximum, or explicitly include the maximum in the last bin), tally the count or relative frequency in each bin, and draw touching bars. With equal bin widths, bar heights match those bin counts or relative frequencies; with unequal bin widths, set each bar height to frequency density = [[bin count|bin width]] (so bar area = height × width recovers the bin count).
2. Inspect the histogram's shape: note the number of peaks (modes) and whether the distribution is asymmetric (skewed); a longer tail stretching right is a common visual cue for right-skewness and a longer tail stretching left for left-skewness, though unequal frequencies on the two sides can also create skewness even when the two tail extents match.
3. To build a modified box plot, sort all n values and find the median. For n ≥ 2, split the data into a lower half and an upper half (for odd n, exclude the overall median itself before forming the two halves), then take Q_{1} as the median of the lower half and Q_{3} as the median of the upper half; for a single observation (n = 1), Q_{1}, the median, and Q_{3} all equal that value.
4. Compute IQR = Q_{3} − Q_{1} and both fences: lower fence = Q_{1} − 1.5·IQR and upper fence = Q_{3} + 1.5·IQR.
5. Draw the box from Q_{1} to Q_{3} with a line across it at the median, extend the whiskers to the smallest and largest observations at or between the fences (an observation equal to either fence is not an outlier and is eligible to be a whisker endpoint), and plot any values strictly beyond the fences individually as outliers.

## Worked example

```quarry-example
id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots/example
title: Five-number summary and outlier check for daily deliveries
q: 'A courier logs 11 daily package counts, sorted in order: {14, 16, 17, 18, 20, 21, 22, 24, 25, 27, 46}. Find the five-number summary, compute the IQR, and test whether 46 is an outlier.'
steps:
- do: 'Locate the median (6th of 11 values): median = 21.'
  because: Five values lie below 21 and five values lie above 21.
- do: 'Find Q_{1} from the lower five values {14, 16, 17, 18, 20}: Q_{1} = 17. Find Q_{3} from the upper five values {22, 24, 25, 27, 46}: Q_{3} = 25.'
  because: With odd n = 11, exclude the median itself and take the middle value of each five-element half.
- do: 'Write the five-number summary: min = 14, Q_{1} = 17, median = 21, Q_{3} = 25, max = 46; and compute IQR = 25 − 17 = 8.'
  because: "14 and 46 are the smallest and largest observations in the data set (the five-number summary keeps the true maximum 46 even when a modified box plot marks it separately as an outlier), and IQR measures the width of the middle box from Q_{1} to Q_{3}."
- do: 'Compute the fences: lower fence = 17 − 1.5(8) = 5; upper fence = 25 + 1.5(8) = 37.'
  because: "1.5 × 8 = 12, subtracted from Q_{1} and added to Q_{3}."
- do: 'Compare all values to [5, 37]: no value is below 5, while 46 > 37, so 46 is an upper outlier and the right whisker stops at 27.'
  because: Whiskers end at the most extreme observation inside the fences.
a: 'Five-number summary: 14, 17, 21, 25, 46; IQR = 8; 46 is an outlier because 46 > 37.'
check: 'Count check confirms the quartiles: 2 values lie below 17, 2 between 17 and 21, 2 between 21 and 25, and 2 above 25 (2 + 1 + 2 + 1 + 2 + 1 + 2 = 11). For the fences, 17 − 14 = 3 < 12 (so no lower outlier), 46 − 25 = 21 > 12 (so 46 is an upper outlier), and the second-largest value 27 satisfies 27 − 25 = 2 ≤ 12 (confirming 46 is the only outlier and the upper whisker ends at 27).'
```

## The trap

Confusing the direction of skew: a distribution is right-skewed when its thin tail stretches right, NOT when the tall peak sits on the right. Also, in the modified box plot taught here, never draw a whisker all the way out to a flagged outlier (unlike a min-max box plot, whose whiskers extend to the observed minimum and maximum).

## Other ways to see it

```quarry-ways
- label: As a histogram of touching bars
  text: A histogram groups quantitative observations into touching equal-width bins so bar heights display how observations cluster. Dividing every bin count by the total n switches the vertical axis from raw counts to relative frequencies (proportions or percents) without changing the shape of the distribution.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Cyclist Commute Histogram (n = 40)
        layer:
        - mark:
            type: bar
            binSpacing: 0
            stroke: '#ffffff'
            strokeWidth: 1.5
          data:
            values:
            - min: 0
              max: 10
              count: 6
            - min: 10
              max: 20
              count: 14
            - min: 20
              max: 30
              count: 12
            - min: 30
              max: 40
              count: 8
          encoding:
            x:
              field: min
              type: quantitative
              bin:
                binned: true
                step: 10
              title: Commute (min)
              scale:
                domain:
                - 0
                - 40
            x2:
              field: max
            "y":
              field: count
              type: quantitative
              title: Cyclists
              scale:
                domain:
                - 0
                - 16
        - mark:
            type: text
            dy: -6
          data:
            values:
            - mid: 5
              count: 6
              label: "6"
            - mid: 15
              count: 14
              label: "14"
            - mid: 25
              count: 12
              label: "12"
            - mid: 35
              count: 8
              label: "8"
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
    caption: Histogram with touching 10-minute bars for 40 cyclist commute times, peaking at 14 cyclists in [10, 20).
- label: As a four-quarter ribbon
  text: A box plot uses quartiles that divide ordered ranks into roughly equal quarters at Q_{1}, the median, and Q_{3}. When observations are distinct, each quartile interval holds roughly 25% of the data, and a shorter span indicates greater concentration for a comparable count, while a wider span indicates values spread thin. With ties at a quartile, however, tied observations can pile up on a boundary or make boundaries coincide, so the corresponding numerical intervals can contain very different counts.
- label: Why bin width matters
  text: Wide bins can hide separate peaks by merging them into one lump, while narrow bins can amplify sampling noise into a jagged comb. Comparing two bin widths can help assess whether a peak is stable, though a peak appearing at both widths can still depend on where the bin edges fall.
```

## Common mistakes

```quarry-counter
- wrong: A longer right whisker on a box plot means more than 25% of the data lies above Q_{3}.
  why: Whisker length measures a numerical span, not a count, so the fraction of observations strictly above Q_{3} cannot be read from how long the whisker looks. Quartiles mark rank positions, ties at Q_{3} can change the count strictly above Q_{3}, and any separately plotted upper outliers lie beyond the right whisker (while lower outliers lie beyond the left whisker).
  right: A longer right whisker measures a larger gap from Q_{3} to the largest observation within the fences, not that more observations lie above Q_{3}; that gap can be large even if only one observation lies above Q_{3}, and the share strictly above Q_{3} cannot be inferred from whisker length alone (especially when ties or outliers are present).
- wrong: Because a box plot is symmetric with the median centered between Q_{1} and Q_{3}, the data must be unimodal and bell-shaped.
  why: A box plot displays only five order landmarks and hides clusters, valleys, and gaps inside the box; a symmetric bimodal dataset with two separate peaks produces a symmetric box plot.
  right: Inspect a histogram or dot plot alongside the box plot to check for multiple peaks or gaps.
```

## Tips

- Think of 'skew' as 'skewer': the thin skewer points in the direction of the tail.
- Use relative frequency histograms when comparing distribution shapes or shares across groups with different sample sizes; use counts when absolute frequency is what matters.

## Reminders

```quarry-remind
- skill: Interval notation
  text: A half-open bin [10, 20) includes 10 (closed bracket) and excludes 20 (open parenthesis), so boundary values like 20 fall cleanly into [20, 30) and never double-count.
- skill: Finding a median
  text: Always sort the values first; for an even count, average the two middle observations.
```

## Practice ladder

```quarry-ladder
- id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots/ladder/rung-1-relative-frequency
  title: 'Rung 1: reading relative frequencies from histogram bins'
  q: 'Forty cyclists log commute times in four equal bins: [0, 10) has 6, [10, 20) has 14, [20, 30) has 12, and [30, 40) has 8. Find the relative frequency of [10, 20) and the percent commuting under 20 minutes.'
  steps:
  - do: 'Verify the total count: 6 + 14 + 12 + 8 = 40.'
    because: Every cyclist belongs to exactly one half-open interval.
  - do: 'Relative frequency of [10, 20): [[14|40]] = 0.35 = 35%.'
    because: Divide the bin's frequency by the total sample size 40.
  - do: 'Under 20 minutes covers [0, 10) and [10, 20): 6 + 14 = 20 cyclists, so [[20|40]] = 0.50 = 50%.'
    because: Half-open [10, 20) stops right below 20, so adding the first two bins gives everyone strictly under 20 minutes.
  a: Relative frequency of [10, 20) is 0.35 (35%); 50% commute under 20 minutes.
  check: For the [10, 20) bin, 0.35 × 40 = 14 cyclists matches the given count; the remaining two bins hold 12 + 8 = 20 cyclists, which is the other 50%, confirming 50% + 50% = 100%.
- id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots/ladder/rung-2-even-quartiles
  title: 'Rung 2: quartiles, skewness, and fences with even n'
  q: 'Eight repair bills (in dollars) are sorted: {10, 12, 13, 15, 19, 25, 34, 48}. Find Q_{1}, median, Q_{3}, the upper outlier fence, and describe the shape.'
  steps:
  - do: Split the 8 sorted values into lower half {10, 12, 13, 15} and upper half {19, 25, 34, 48}; median = [[15 + 19|2]] = 17.
    because: With even n = 8, the median averages the 4th and 5th values, leaving four values in each half.
  - do: Q_{1} = [[12 + 13|2]] = 12.5 and Q_{3} = [[25 + 34|2]] = 29.5, so IQR = 29.5 − 12.5 = 17.
    because: Each four-value half has its own median halfway between its middle two numbers.
  - do: Upper fence = 29.5 + 1.5(17) = 29.5 + 25.5 = 55; since 48 ≤ 55, there is no upper outlier.
    because: "1.5 × 17 = 25.5; every value sits at or below 55."
  - do: Check the lower fence (12.5 − 25.5 = −13, so 10 ≥ −13 is no lower outlier) and group the eight bills into equal-width bins [10, 20), [20, 30), [30, 40), and [40, 50), giving counts 5, 1, 1, and 1. Five bills pack into the lowest bin while single bills trail out to 48, so the distribution is right-skewed.
    because: Bin counts show directly where values cluster and which direction the thin tail stretches; the longer upper half (Q_{3} − median = 12.5 vs median − Q_{1} = 4.5) agrees with that right tail.
  a: Q_{1} = 12.5, median = 17, Q_{3} = 29.5; upper fence = 55 (no outliers); right-skewed.
  check: 'Midpoint checks confirm the quartiles: 12.5 is halfway between 12 and 13, 17 is halfway between 15 and 19, and 29.5 is halfway between 25 and 34, with 2 observations in each of the four regions. For the fences, 1.5 × 17 = 25.5 gives lower fence 12.5 − 25.5 = −13 < 10 (no lower outlier) and upper fence 29.5 + 25.5 = 55 ≥ 48 (no upper outlier), and sorting the data into equal-width bins [10, 20), [20, 30), [30, 40), and [40, 50) gives counts 5, 1, 1, and 1, confirming that most values cluster at the low end with a long right tail.'
```

## Flash cards

```quarry-flash
- id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots/flash/five-number-summary
  q: five-number summary
  a: (min, Q_{1}, median, Q_{3}, max) with IQR = Q_{3} − Q_{1}
- id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots/flash/outlier-fence
  q: What are the two 1.5·IQR outlier fences?
  a: Lower fence Q_{1} − 1.5·IQR and upper fence Q_{3} + 1.5·IQR.
- id: statistics/exploring-data-and-study-design/distributions-histograms-and-box-plots/flash/upper-outlier-fence-example
  q: If a dataset has Q_{1} = 18 and Q_{3} = 30, what is the upper 1.5 × IQR outlier fence?
  a: IQR = 30 − 18 = 12, so the upper fence is Q_{3} + 1.5 × 12 = 30 + 18 = 48.
```
