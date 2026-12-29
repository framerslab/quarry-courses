---
id: "2a770a7e-a391-5470-bd7b-133032db99dc"
slug: chi-square-tests-for-categorical-data
title: Chi-square tests for categorical data
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/inference-and-hypothesis-testing/chi-square-tests-for-categorical-data
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Chi-square tests for categorical data

## In plain words

When data consists of counts across two or more categories, **chi-square (χ²) tests** compare every **observed count** (O) against the **expected count** (E) predicted by the null hypothesis (even a single binary categorical variable fits goodness-of-fit under the test conditions, with df = 1 when the null probabilities are fully specified). Picture dumping out a 120-piece bag of mixed fruit candies that claims equal shares of four flavors: a few pieces above or below 30 per flavor is normal luck, while 45 of one flavor and 21 of another points to a lopsided mix. One formula powers three tests: **goodness-of-fit** checks one categorical variable against claimed shares, **independence** checks whether two categorical variables are associated in one sample, and **homogeneity** checks whether several independent populations share the same categorical distribution.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Observed
    - O = 45
  - - Expected
    - E = 30
  - - Square diff
    - "15² = 225"
  - - Divide by E
    - "225 ÷ 30 = 7.5"
caption: Each category compares observed count O to expected count E via (O − E)² ÷ E before summing.
```

![A calculation drawn in stages](./assets/diagrams/chi-square-tests-for-categorical-data-picture-1.svg)

## Why it works

Adding raw differences (O − E) always sums to 0, so squaring (O − E)² makes departures in either direction nonnegative contributions to the test statistic. Each cell's contribution [[(O − E)²|E]] is the square of its **Pearson residual** [[O − E|√{E}]], where √{E} is the Pearson scaling factor (distinct from a single category count's exact binomial/multinomial standard deviation √{np(1 − p)}, yet chosen so the discrete finite-sample null distribution of the sum of those squared Pearson residuals, χ² = Σ [[(O − E)²|E]], is approximated by a χ² reference distribution under suitable conditions; after squaring, the denominator is E rather than E²): being off by 10 when you expected 15 contributes [[100|15]] = [[20|3]] ≈ 6.67, whereas a larger raw gap of 20 when you expected 500 contributes only [[400|500]] = 0.80 (and a gap of 10 at E = 500 contributes only [[100|500]] = 0.20). Because any departure from the expected counts increases these nonnegative cell terms and makes χ² larger than 0 (with larger discrepancies relative to √{E} producing larger χ²), Pearson's categorical chi-square tests in this lesson are right-tailed (in contrast to chi-square tests for a population variance, which can be left-tailed or two-tailed).

## The rule

**Chi-square statistic**: χ² = Σ [[(O − E)²|E]], computed from raw counts of independent observations (using the 10% rule of thumb when sampling without replacement from a finite population) and positive expected counts (E > 0); having every expected count E ≥ 5 is a common conservative guideline for using the χ² reference distribution approximation (smaller expected counts may call for an exact test or simulation). **Goodness-of-fit** (k ≥ 2 categories with fully specified positive null probabilities): E_{i} = n · p_{i}, with df = k − 1 (if model parameters must instead be estimated from the sample rather than specified in advance, the degrees of freedom and null distribution change and require a more advanced procedure). **Independence** (1 sample, 2 variables) and **Homogeneity** (multiple independent samples, 1 variable), requiring r ≥ 2 rows and c ≥ 2 columns with positive row and column totals: E = [[row total × column total|grand total]], df = (r − 1)(c − 1).

## How to do it

1. Identify the design and its null claim H_{0}: 1 sample, 1 variable → **goodness-of-fit** (H_{0}: the population category proportions match the specified distribution); 1 sample, 2 variables → **independence** (H_{0}: the two categorical variables are independent in the population); 2+ independent samples, 1 variable → **homogeneity** (H_{0}: all populations share the same category distribution).
2. Verify that observations can be treated as independent (checking that subjects are sampled independently, using the 10% rule of thumb if sampling without replacement from a finite population, and do not share clusters or interfere with one another; random assignment supports causal comparisons but does not by itself rule out dependence across outcomes), verify you are using RAW COUNTS (never percentages), and compute every expected count E > 0 (checking the common E ≥ 5 approximation guideline in each cell; when expected counts are very small, an exact test or simulation is preferred).
3. Compute [[(O − E)²|E]] for every cell and sum all terms to obtain χ².
4. Compute degrees of freedom: df = k − 1 for goodness-of-fit when all null category probabilities are fully specified in advance, or df = (r − 1)(c − 1) for a two-way table of independence or homogeneity.
5. Compare observed χ² against the right-tail critical value χ²_{α, df} (such as the rounded values in the reference table below), or compute the approximate right-tail p-value P(χ²_{df} ≥ observed χ²). **Decision**: reject H_{0} if observed χ² ≥ χ²_{α, df} (equivalently p-value ≤ α when using the unrounded critical value), and fail to reject H_{0} otherwise; near the boundary, use an unrounded critical value or a sufficiently precise p-value so table rounding does not reverse the decision. If you reject H_{0}, inspect which cells contributed the largest [[(O − E)²|E]] terms.

## Table

```quarry-table
head:
- Degrees of freedom (df)
- Critical χ² at α = 0.05
- Critical χ² at α = 0.01
rows:
- - "1"
  - "3.841"
  - "6.635"
- - "2"
  - "5.991"
  - "9.210"
- - "3"
  - "7.815"
  - "11.345"
- - "4"
  - "9.488"
  - "13.277"
- - "5"
  - "11.070"
  - "15.086"
- - "6"
  - "12.592"
  - "16.812"
```

## Worked example

```quarry-example
id: statistics/inference-and-hypothesis-testing/chi-square-tests-for-categorical-data/example
title: Chi-square goodness-of-fit test for four pastry flavors
q: A bakery predicts customers order four pastry flavors equally (25% each). From a month's ledger of 4,000 separate single-pastry orders (each from a different customer), a simple random sample of n = 120 orders is drawn without replacement, yielding Almond 45, Berry 21, Cocoa 30, and Lemon 24. Test the equal-share claim at α = 0.05 (critical χ²_{3} = 7.815).
steps:
- do: 'Check conditions and compute expected counts under equal shares: the 120 orders are a simple random sample without replacement from 4,000 separate customer orders, and 120 ≤ 10% of 4,000 (400), supporting approximate independence under the 10% rule of thumb; raw counts are used, and E = 120 × 0.25 = 30 for all four flavors (all E = 30 ≥ 5).'
  because: Pearson's statistic requires positive expected counts (E > 0) so division by E is defined, while checking all E ≥ 5 is a conservative guideline (alongside raw counts and independent or approximately independent observations) supporting the chi-square reference approximation; goodness-of-fit multiplies total sample size n by each claimed proportion.
- do: 'Compute each cell''s [[(O − E)²|E]]: Almond [[(45 − 30)²|30]] = [[225|30]] = 7.5; Berry [[(21 − 30)²|30]] = [[81|30]] = 2.7; Cocoa [[(30 − 30)²|30]] = 0; Lemon [[(24 − 30)²|30]] = [[36|30]] = 1.2.'
  because: Squaring each discrepancy (O − E)² keeps shortages (negative) and excesses (positive) from canceling out, and dividing by the expected count E = 30 weights each raw gap relative to what was expected (so the same raw gap contributes less when the expected count is larger).
- do: 'Sum all four terms: χ² = 7.5 + 2.7 + 0 + 1.2 = 11.4, with df = 4 − 1 = 3.'
  because: Four categories leave 4 − 1 = 3 degrees of freedom once the total 120 is fixed.
- do: 'Compare to critical χ²_{3} = 7.815 from the χ² table: since 11.4 > 7.815 (and > 11.345 at α = 0.01; software gives p ≈ 0.0097 < 0.05), reject H_{0}.'
  because: Under the χ²_{3} null reference distribution, only 5% of values exceed 7.815, and the upper-tail probability at 11.4 is p ≈ 0.0097 ≤ 0.05, which falls in the rejection region at α = 0.05 and gives evidence against equal ordering shares across the four flavors in the population represented by the ledger (Almond alone contributes 7.5 of the 11.4 total).
a: 'χ² = 11.4 (df = 3), χ² > 7.815 (software p ≈ 0.0097 < 0.05): reject H_{0}; convincing evidence that the four flavors are not ordered equally.'
check: Observed counts sum to 45 + 21 + 30 + 24 = 120 = 4 × 30 and raw differences O − E sum to (+15) + (−9) + 0 + (−6) = 0; summing the squared contributions gives 7.5 + 2.7 + 0 + 1.2 = 11.4, which in the reference table at df = 3 exceeds both the α = 0.05 cutoff (7.815) and the α = 0.01 cutoff (11.345), verifying p < 0.01 and rejection at α = 0.05 (evaluating the right-tail probability P(χ²_{3} ≥ 11.4) in statistical software or a calculator's chi-square distribution function confirms p ≈ 0.0097 < 0.01).
```

## The trap

Plugging percentages instead of raw counts into χ² = Σ [[(O − E)²|E]], or using the sample size n − 1 for degrees of freedom instead of the category counts: use df = k − 1 for goodness-of-fit with fully specified null probabilities, and use df = (r − 1)(c − 1) for two-way tests of independence or homogeneity.

## Other ways to see it

```quarry-ways
- label: Expected counts inside a 2×2 table
  text: 'In a two-way test of independence or homogeneity, expected cell counts preserve every row and column margin: multiply row total by column total and divide by the grand total.'
  visual:
    kind: area
    params:
      rows:
      - Remote (40)
      - Office (60)
      cols:
      - Transit (50)
      - Car (50)
      cells:
      - - O=28, E=20
        - O=12, E=20
      - - O=22, E=30
        - O=38, E=30
    caption: "2×2 commute table comparing observed counts O against expected independence counts E."
- label: Independence versus homogeneity
  text: 'Both use the exact same two-way expected-count formula and df = (r − 1)(c − 1), yet they differ in sampling design and null wording: Independence takes ONE sample and classifies two variables (H_{0}: no association); Homogeneity takes MULTIPLE independent samples and compares one variable''s distribution across populations (H_{0}: distributions are identical).'
- label: Why df uses categories, never n
  text: Whether you survey 120 or 12,000 bakery customers across 4 flavors, the fixed sample total imposes one constraint so once 3 flavor counts are known the 4th is forced. Because all four null probabilities are specified in advance, df = k − 1 = 3 here and depends on the number of categories, never on n.
```

## Common mistakes

```quarry-counter
- wrong: A large chi-square statistic tells you which exact direction or cause produced the difference.
  why: Chi-square is an omnibus test that aggregates squared differences from all cells into one nonnegative number (equal to 0 when every observed count matches its expected count).
  right: After rejecting H_{0}, inspect individual raw differences (O − E), Pearson residuals [[O − E|√{E}]], and the largest [[(O − E)²|E]] terms to see where counts diverged.
```

## Tips

- Verify that all expected counts E sum to the exact same grand total N as all observed counts O.
- The common large-sample approximation guideline E ≥ 5 applies to EXPECTED counts E, not observed counts O.

## Reminders

```quarry-remind
- skill: Two-way tables and zero-association counts
  text: In Exploring data and study design, zero-association counts apply the marginal rate across rows; that gives the expected-count formula E = [[row × col|N]].
```

## Practice ladder

```quarry-ladder
- id: statistics/inference-and-hypothesis-testing/chi-square-tests-for-categorical-data/ladder/rung-1-independence-test
  title: 'Rung 1: chi-square test of independence in a 2×2 commute table'
  q: 'One random sample of 100 workers drawn without replacement from a metro workforce of 50,000 workers is classified by work mode (40 Remote, 60 Office) and commute choice (50 Transit, 50 Car): Remote-Transit 28, Remote-Car 12, Office-Transit 22, Office-Car 38. Test independence at α = 0.05 (critical χ²_{1} = 3.841).'
  steps:
  - do: 'Check conditions and compute expected counts E = [[row × col|100]]: the 100 workers are a random sample with 100 ≤ 10% of 50,000 workers (supporting approximate independence under the 10% rule of thumb), raw counts are used, and expected counts are Remote-Transit = [[40 × 50|100]] = 20, Remote-Car = 20, Office-Transit = [[60 × 50|100]] = 30, Office-Car = 30 (all ≥ 5).'
    because: Verifying random sampling under the 10% condition (for approximate independence), raw counts, and all E ≥ 5 supports the χ² reference approximation; under independence with the observed column totals of 50 Transit and 50 Car out of 100 workers, each work group's fitted expected counts split 50/50 (20 and 20 for Remote; 30 and 30 for Office).
  - do: Compute χ² = [[(28 − 20)²|20]] + [[(12 − 20)²|20]] + [[(22 − 30)²|30]] + [[(38 − 30)²|30]] = [[64|20]] + [[64|20]] + [[64|30]] + [[64|30]] = [[16|5]] + [[16|5]] + [[32|15]] + [[32|15]] = [[32|3]] ≈ 10.67.
    because: Every cell differs from E by ±8, so each numerator is 64.
  - do: 'Compute df = (2 − 1)(2 − 1) = 1 and compare to the χ² table: 10.67 > 3.841 (and > 6.635 at α = 0.01; software gives p ≈ 0.0011 < 0.05), so reject H_{0}.'
    because: With the row totals (40, 60) and column totals (50, 50) fixed in a 2×2 table, choosing one cell count determines the other three, leaving df = 1; under the χ²_{1} reference distribution, 3.841 cuts off the upper 5%, so χ² = 10.67 falls well inside the rejection tail.
  a: 'χ² = [[32|3]] ≈ 10.67 (df = 1), χ² > 3.841 (software p ≈ 0.0011 < 0.05): reject H_{0}; work mode and commute choice are associated.'
  check: Every cell has raw difference O − E = ±8, so (O − E)² = 64 and χ² = 64 × ([[2|20]] + [[2|30]]) = 64 × [[1|6]] = [[32|3]] ≈ 10.67. At df = 1, 10.67 exceeds both the α = 0.05 cutoff (3.841) and the α = 0.01 cutoff (6.635), confirming p < 0.01 < 0.05 (software gives p ≈ 0.0011) and rejection of H_{0}.
- id: statistics/inference-and-hypothesis-testing/chi-square-tests-for-categorical-data/ladder/rung-2-homogeneity-vs-independence
  title: 'Rung 2: choosing homogeneity versus independence by sampling design'
  q: A planner takes ONE random sample of 300 state residents and records their region and favorite sport (Study A), then takes TWO separate random samples of 150 residents each from North and South counties and records favorite sport (Study B). Name the right chi-square test for each study.
  steps:
  - do: 'Study A uses a chi-square test of independence: one population sampled once, cross-classified on two categorical variables.'
    because: Neither region nor sport totals were fixed in advance by separate samples.
  - do: 'Study B uses a chi-square test of homogeneity: two independent populations sampled separately and compared on one categorical variable.'
    because: The planner fixed sample sizes 150 and 150 to compare whether North and South share the same sport distribution.
  a: 'Study A: test of independence. Study B: test of homogeneity.'
  check: Study A draws one sample of 300 residents and cross-classifies two variables (region and sport), which is a test of independence; Study B draws two separate samples of 150 from North and South counties to compare one variable's distribution across populations, which is a test of homogeneity (both share the same E and df = (r − 1)(c − 1) formulas).
```

## Flash cards

```quarry-flash
- id: statistics/inference-and-hypothesis-testing/chi-square-tests-for-categorical-data/flash/expected-formula
  q: How do you compute the expected count E for a cell in a two-way chi-square test?
  a: E = [[row total × column total|grand total]].
- id: statistics/inference-and-hypothesis-testing/chi-square-tests-for-categorical-data/flash/df-rules
  q: Give the degrees-of-freedom formulas for a goodness-of-fit test with fully specified null proportions and for a two-way chi-square test.
  a: 'Goodness-of-fit (fully specified null proportions): df = k − 1. Two-way independence or homogeneity: df = (r − 1)(c − 1).'
```
