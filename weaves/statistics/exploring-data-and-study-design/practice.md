---
id: a49f3660-076b-5ce5-922f-bd8946fc680e
slug: practice
title: 'Exploring data and study design: practice'
version: "1.0.0"
contentType: exercise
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
---

# Exploring data and study design: practice

## Worked examples

```quarry-examples
- id: statistics/exploring-data-and-study-design/example/bakery-wait-times-fences
  title: Outlier fences on bakery wait times
  q: 'Nine customer wait times (in minutes) are sorted: {3, 5, 6, 7, 8, 9, 10, 12, 24}. Find the five-number summary, IQR, and check for outliers.'
  steps:
  - do: 'Median is the 5th value: 8. Lower half {3, 5, 6, 7} gives Q_{1} = [[5 + 6|2]] = 5.5; upper half {9, 10, 12, 24} gives Q_{3} = [[10 + 12|2]] = 11.'
    because: With n = 9, the 5th value splits the data into two four-value halves.
  - do: IQR = 11 − 5.5 = 5.5; fences are 5.5 − 1.5(5.5) = −2.75 and 11 + 1.5(5.5) = 19.25.
    because: "1.5 × 5.5 = 8.25."
  - do: 'Compare observations to [−2.75, 19.25]: 24 > 19.25, so 24 is an upper outlier and the right whisker ends at 12.'
    because: "12 is the largest observation at or below 19.25."
  - do: 'Read the observed endpoints from the sorted list (min = 3, max = 24) and assemble the five-number summary: (3, 5.5, 8, 11, 24).'
    because: The five-number summary always records the true minimum and maximum of the data set, so 24 stays as the maximum even though it is flagged as an outlier and excluded from the right whisker.
  a: 'Five-number summary: 3, 5.5, 8, 11, 24; IQR = 5.5; 24 is an outlier.'
  check: Scanning the 9 sorted values {3, 5, 6, 7, 8, 9, 10, 12, 24} confirms that 3 is the first value (minimum), 8 is the 5th value (median, with 4 values on each side), and 24 is the 9th and last value (maximum). Midpoint checks confirm Q_{1} = 5.5 (halfway between 5 and 6) and Q_{3} = 11 (halfway between 10 and 12), completing the five-number summary (3, 5.5, 8, 11, 24) with 2 values in each quartile region. Fence checks give 5.5 − 8.25 = −2.75 < 3 (no lower outlier), 11 + 8.25 = 19.25 < 24 (24 is an upper outlier), and 12 ≤ 19.25 for the next-largest value (confirming 24 is the sole outlier and the upper whisker ends at 12).
- id: statistics/exploring-data-and-study-design/example/commute-standard-deviation
  title: Sample mean and standard deviation of four daily commute times
  q: Four daily bus commute times (in minutes) are {19, 25, 25, 31}. Compute x̄, s², and s.
  steps:
  - do: 'Mean: x̄ = [[19 + 25 + 25 + 31|4]] = [[100|4]] = 25 min.'
    because: Add all four durations and divide by 4.
  - do: 'Deviations from 25: −6, 0, 0, +6. Sum of squared deviations: 36 + 0 + 0 + 36 = 72.'
    because: Square each signed deviation before adding.
  - do: Sample variance s² = [[72|4 − 1]] = [[72|3]] = 24 min², so s = √{24} ≈ 4.90 min.
    because: Divide by n − 1 = 3 for a sample and take the nonnegative square root.
  a: x̄ = 25 min, s² = 24 min², s = √{24} ≈ 4.90 min.
  check: Signed deviations (−6) + 0 + 0 + 6 = 0 confirm the mean, (4 − 1) × 24 = 72 matches the sum of squared deviations, and 4.895² = 23.961025 < 24 < 24.059025 = 4.905² verifies that s rounds to 4.90.
- id: statistics/exploring-data-and-study-design/example/study-app-simpsons-paradox
  title: Comparing two study apps across difficulty tiers
  q: On Beginner drills, App X users solved 36 of 40 and App Y users solved 10 of 10. On Advanced drills, App X solved 4 of 10 and App Y solved 20 of 40. Show why App X has a higher combined rate even though App Y leads on both tiers.
  steps:
  - do: 'Beginner rates: App X = [[36|40]] = 90%; App Y = [[10|10]] = 100%. Advanced rates: App X = [[4|10]] = 40%; App Y = [[20|40]] = 50%.'
    because: Restricting to one difficulty tier at a time holds the tier label fixed when comparing the two apps.
  - do: 'Combined rates: App X = [[36 + 4|40 + 10]] = [[40|50]] = 80%; App Y = [[10 + 20|10 + 40]] = [[30|50]] = 60%.'
    because: Pooling totals weights each tier by how many drills were attempted there.
  - do: 'Explain the reversal through uneven tier weights: 80% of App X''s attempts were Beginner drills, while 80% of App Y''s attempts were Advanced drills, which had lower observed solve rates in both apps.'
    because: Different subgroup weights produce the arithmetic reversal in Simpson's Paradox without establishing a causal effect of app choice.
  a: App Y wins Beginner (100% vs 90%) and Advanced (50% vs 40%), yet App X leads combined (80% vs 60%) because App X had mostly Beginner drills.
  check: 'Weighted checks for both apps: App X has 0.8(90%) + 0.2(40%) = 72% + 8% = 80%, while App Y has 0.2(100%) + 0.8(50%) = 20% + 40% = 60%, confirming App X leads overall (80% > 60%) even though App Y leads in both tiers (100% > 90% and 50% > 40%).'
```

## Traps

```quarry-traps
- Calling a distribution right-skewed when its tall peak is on the right instead of checking which way the long tail stretches.
- In a modified box plot, drawing whiskers all the way out to flagged outliers instead of stopping at the last observation inside the 1.5·IQR fences (unlike a min-max box plot, which extends whiskers to the observed minimum and maximum).
- Reporting mean and standard deviation for heavily skewed data where median and IQR give a truer summary.
- Dividing by n rather than n − 1 when computing sample variance s².
- Using the wrong margin total as the denominator for a conditional proportion in a two-way table.
- Assuming a large sample size eliminates selection bias or that correlation in an observational study proves causation.
```

## Quick checks

```quarry-quick
- id: statistics/exploring-data-and-study-design/quick/skew-direction
  q: A unimodal histogram has a tall peak near 15 (with values starting at 10) and a long, thin tail stretching out to 90. Is it left-skewed or right-skewed?
  a: Right-skewed, because the distribution peaks near the left end at 15 and its long, thin tail stretches to the right.
- id: statistics/exploring-data-and-study-design/quick/upper-fence
  q: A data set has Q_{1} = 16.5 and Q_{3} = 25. Find both 1.5·IQR outlier fences and determine whether 3 and 37.75 are flagged as outliers.
  a: Lower fence = 3.75 and upper fence = 37.75, because IQR = 25 − 16.5 = 8.5 and 1.5(8.5) = 12.75, giving 16.5 − 12.75 = 3.75 and 25 + 12.75 = 37.75. Thus 3 is a lower outlier (3 < 3.75), whereas 37.75 is not an outlier because it lies on the upper fence rather than strictly above it.
- id: statistics/exploring-data-and-study-design/quick/shift-effect
  q: Every score in a class rises by 5 points. How do the mean and standard deviation change?
  a: The mean rises by 5 points, and the standard deviation stays unchanged.
- id: statistics/exploring-data-and-study-design/quick/zero-sd
  q: When is the sample standard deviation s equal to 0?
  a: For a sample of size n ≥ 2 (so s is defined), s = 0 exactly when every observation in the sample has the exact same value.
- id: statistics/exploring-data-and-study-design/quick/conditional-denominator
  q: In a table of 150 students (60 athletes, 90 non-athletes), 42 athletes drink water daily. What is the conditional percent of athletes who drink water daily?
  a: "70%, because [[42|60]] = 0.70."
- id: statistics/exploring-data-and-study-design/quick/causal-design
  q: 'Which study feature supports a cause-and-effect conclusion: random sampling or random assignment?'
  a: Random assignment of treatments in a controlled experiment.
```
