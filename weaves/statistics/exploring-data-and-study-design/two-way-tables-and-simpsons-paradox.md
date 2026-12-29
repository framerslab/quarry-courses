---
id: "78d3186a-bd73-5a5e-83de-0ae862d260fa"
slug: two-way-tables-and-simpsons-paradox
title: Two-way tables and Simpson's Paradox
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/exploring-data-and-study-design/two-way-tables-and-simpsons-paradox
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Two-way tables and Simpson's Paradox

## In plain words

A **two-way contingency table** sorts observations by two categorical (group-label) variables, one down the rows and one across the columns. The same table answers three different questions depending on which denominator you pick: dividing a row or column total by the grand total gives a **marginal distribution** (overall shares), dividing a single cell by the grand total gives a **joint distribution** (both traits together), and dividing a cell by its own row or column total gives a **conditional distribution** (shares within one subgroup). Think of two bike repair shops: Shop B can post a higher same-day rate than Shop A on standard bikes and also on electric bikes, yet post a lower combined rate if Shop B handled mostly slower electric jobs. That reversal is **Simpson's Paradox**.

## Picture

```quarry-visual
kind: area
params:
  rows:
  - Youth (80)
  - Adult (120)
  cols:
  - Print (120)
  - E-book (80)
  cells:
  - - "45"
    - "35"
  - - "75"
    - "45"
caption: Two-way table of 200 library patrons cross-classified by age group and reading format.
```

![Two-way table of 200 library patrons cross-classified by age group and reading format.](./assets/diagrams/two-way-tables-and-simpsons-paradox-picture-1.svg)

## Why it works

Raw counts answer questions about totals, but when row sizes differ, comparing raw counts does not compare rates. Conditional distributions put every subgroup on a 100% scale so you can compare rates and see whether knowing one variable changes the distribution of the other (categorical association). When a third variable is distributed unevenly across groups, pooling the subgroups produces a weighted average that can reverse the direction of every individual subgroup comparison.

## The rule

In a two-way table with grand total N > 0: marginal rate = [[row or column total|N]]; conditional rate given a row = [[cell count|row total]] whenever that row total is positive (and similarly for a positive column total; a zero-total conditioning group has no defined conditional rate). Two categorical variables are **associated** when the conditional distributions differ across groups. Always check whether a confounding variable reverses an aggregated rate (**Simpson's Paradox**).

## How to do it

1. Compute every row total, every column total, and the grand total N along the margins of the table.
2. Identify which subgroup is the given condition (the group you are restricting to, often signaled by 'among', 'given', or 'of those who...'); that subgroup's row or column total becomes your denominator.
3. Divide each cell inside that row (or column) by its row (or column) total to form the conditional distribution.
4. Compare matching conditional percentages across groups: equal conditional distributions indicate no association, while differing ones indicate association.
5. When comparing overall rates across groups, split the table by plausible confounding variables to check for Simpson's Paradox.

## Table

```quarry-table
head:
- Metric
- What it compares
- Denominator used
rows:
- - Marginal distribution
  - Totals for one variable alone
  - Grand total (all observations)
- - Joint proportion
  - One cell out of the whole table
  - Grand total (all observations)
- - Conditional distribution
  - Row or column breakdown within one subgroup
  - That subgroup's row or column total
```

## Worked example

```quarry-example
id: statistics/exploring-data-and-study-design/two-way-tables-and-simpsons-paradox/example
title: Simpson's Paradox in two bike repair shops
q: Shop A finished 80 of 100 standard bikes and 12 of 30 electric bikes on the same day. Shop B finished 27 of 30 standard bikes and 50 of 100 electric bikes on the same day. Compare both shops within each bike type and overall, and explain the reversal.
steps:
- do: 'Compute standard-bike conditional rates: Shop A = [[80|100]] = 80%; Shop B = [[27|30]] = 90%.'
  because: Restricting to standard bikes holds bike type fixed when comparing the two shops.
- do: 'Compute electric-bike conditional rates: Shop A = [[12|30]] = 40%; Shop B = [[50|100]] = 50%.'
  because: Restricting to electric bikes holds bike type fixed when comparing the two shops.
- do: 'Pool all jobs per shop: Shop A completed [[80 + 12|100 + 30]] = [[92|130]] ≈ 70.8%; Shop B completed [[27 + 50|30 + 100]] = [[77|130]] ≈ 59.2%.'
  because: Adding numerators and denominators combines both job types into one overall rate.
- do: 'Explain the reversal through uneven weights: Shop A took 100 standard bikes and 30 electric bikes, whereas Shop B took 30 standard bikes and 100 electric bikes. Because electric bikes had lower observed same-day rates in both shops, heavier weighting on electric bikes pulls Shop B''s combined rate below Shop A''s (these counts explain the arithmetic reversal without establishing a causal effect of shop choice).'
  because: An overall rate is a weighted average of subgroup rates weighted by each subgroup's share of total jobs.
a: Shop B has the higher observed same-day rate on standard bikes (90% vs 80%) and electric bikes (50% vs 40%), yet Shop A leads overall (70.8% vs 59.2%) because electric repairs had lower observed same-day rates in both shops and made up a much larger share of Shop B's jobs (77% vs 23%).
check: 'Check both weighted averages: Shop A''s rate is [[100|130]](80%) + [[30|130]](40%) = [[8,000 + 1,200|130]]% = [[9,200|130]]% ≈ 70.8%, and Shop B''s rate is [[30|130]](90%) + [[100|130]](50%) = [[2,700 + 5,000|130]]% = [[7,700|130]]% ≈ 59.2%. Shop A leads overall (70.8% > 59.2%) even though Shop B leads in both categories (90% > 80% and 50% > 40%).'
```

## The trap

Reversing the condition in a conditional proportion: 'percent of Adults who prefer E-books' divides by the Adult total ([[45|120]] = 37.5%), NOT by the E-book total ([[45|80]] = 56.25%) and NOT by the grand total ([[45|200]] = 22.5%).

## Other ways to see it

```quarry-ways
- label: As conditional rate bars
  text: Comparing conditional bars side by side isolates subgroup performance from differences in group size. When one group handles a much heavier mix of harder cases, its overall average drops even if it leads inside every subgroup, the hallmark of Simpson's paradox.
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 4
        - 5
      - - 9
        - 10
      - - 2
        - 5
      - - 1
        - 2
    caption: 'Unweighted conditional same-day rates: Shop A vs Shop B on standard bikes (80% vs 90%) and electric bikes (40% vs 50%).'
- label: Reading the phrasing to pick the denominator
  text: 'Watch how three everyday questions about one cell in a 160-visitor museum survey (64 Members and 96 Non-members; 80 use an audio guide and 80 do not, with 40 Members using an audio guide) pick three different denominators: ''what share of all visitors are Members using an audio guide?'' divides by 160 ([[40|160]] = 25%), ''among Members, what share use an audio guide?'' divides by 64 ([[40|64]] = 62.5%), and ''of visitors using an audio guide, what share are Members?'' divides by 80 ([[40|80]] = 50%).'
- label: Why checking association needs rows or columns
  text: If two variables have zero association, the conditional proportions inside every row match the column marginal proportions. Any gap between conditional distributions across rows indicates association.
```

## Common mistakes

```quarry-counter
- wrong: In the library table (35 Youth E-book, 80 total Youth, 80 total E-book, 200 total), the share of Youth preferring E-books is [[35|200]] = 17.5%.
  why: '[[35|200]] is the joint proportion of all 200 patrons who are both Youth and E-book readers, not the conditional rate among Youth.'
  right: 'Condition on Youth (80 patrons): [[35|80]] = 0.4375 = 43.75%.'
```

## Tips

- Watch out when 'of' names the outcome rather than the conditioning group: in 'the share of Print readers among Youth', 'among Youth' sets the conditioning group, so the denominator is all 80 Youth ([[45|80]] = 56.25%), not the 120 Print readers.
- Whenever an aggregated comparison surprises you, ask what confounding variable might have very different proportions across the two groups.

## Reminders

```quarry-remind
- skill: Weighted averages
  text: 'A weighted average multiplies each subgroup''s rate by its share of the total, then adds the products: share_{1} × rate_{1} + share_{2} × rate_{2}. For example, if 30% of all jobs belong to a group with a 90% on-time rate and 70% belong to a group with a 50% on-time rate, the combined on-time rate is 0.30(90%) + 0.70(50%) = 27% + 35% = 62%, pulled toward the larger subgroup.'
```

## Practice ladder

```quarry-ladder
- id: statistics/exploring-data-and-study-design/two-way-tables-and-simpsons-paradox/ladder/rung-1-marginal-vs-conditional
  title: 'Rung 1: marginal versus conditional rates in a commuter survey'
  q: Among 250 campus commuters, 60 Students travel by Bike and 40 by Bus; 45 Staff travel by Bike and 105 by Bus. Find the marginal percent traveling by Bike and the conditional percent traveling by Bike for each group.
  steps:
  - do: 'Find margins: Student total = 60 + 40 = 100; Staff total = 45 + 105 = 150; Bike total = 60 + 45 = 105; Bus total = 40 + 105 = 145.'
    because: Marginal totals add across rows and down columns; 100 + 150 = 250 and 105 + 145 = 250 check both ways.
  - do: 'Marginal Bike share: [[105|250]] = 0.42 = 42%.'
    because: Marginal distributions divide a margin total by the grand total 250.
  - do: 'Conditional Bike shares: Students = [[60|100]] = 60%; Staff = [[45|150]] = 30%.'
    because: Divide each group's Bike count by that group's own row total.
  a: 'Marginal Bike share: 42%. Conditional shares: 60% of Students vs 30% of Staff.'
  check: 'Multiply each rate back by its group total: 0.60 × 100 = 60 Student cyclists and 0.30 × 150 = 45 Staff cyclists sum to 105, matching 0.42 × 250 = 105 (and the weighted average [[100|250]](60%) + [[150|250]](30%) = 24% + 18% = 42%).'
- id: statistics/exploring-data-and-study-design/two-way-tables-and-simpsons-paradox/ladder/rung-2-association-check
  title: 'Rung 2: judging categorical association from conditional rates'
  q: In a survey of 200 library patrons, 45 of 80 Youth choose Print and 35 choose E-book; 75 of 120 Adults choose Print and 45 choose E-book (120 Print and 80 E-book overall). Is there an association between age group and reading format, and keeping the age-group totals (80 Youth, 120 Adults) and the 80 E-book readers overall fixed, what Youth and Adult E-book counts would show zero association?
  steps:
  - do: 'Compute and compare conditional E-book rates: Youth = [[35|80]] = 43.75% differs from Adult = [[45|120]] = 37.5% (a 6.25 percentage-point gap).'
    because: Association exists whenever conditional distributions differ across groups.
  - do: 'The marginal E-book rate is [[80|200]] = 40%. Under zero association, both groups match 40%: 0.40 × 80 = 32 Youth E-books and 0.40 × 120 = 48 Adult E-books.'
    because: Independence means knowing age group does not change the 40% format split.
  a: Yes, among the 200 surveyed patrons there is an observed E-book rate difference of 6.25 percentage points between the age groups in this table (43.75% vs 37.5%); zero association in this table would give 32 Youth and 48 Adult E-book readers.
  check: 'Verify each observed rate by multiplying back: 0.4375 × 80 = 35 confirms [[35|80]] = 43.75%, 0.375 × 120 = 45 confirms [[45|120]] = 37.5%, and 43.75% − 37.5% = 6.25 percentage points confirms the gap. Under zero association, the conditional E-book rates match at [[32|80]] = [[48|120]] = 40%, the E-book total is 32 + 48 = 80, and the matching Print counts (80 − 32 = 48 Youth and 120 − 48 = 72 Adults) preserve both row totals (48 + 32 = 80 and 72 + 48 = 120) and the Print total (48 + 72 = 120).'
```

## Flash cards

```quarry-flash
- id: statistics/exploring-data-and-study-design/two-way-tables-and-simpsons-paradox/flash/marginal-vs-conditional
  q: What is the denominator of a marginal proportion versus a conditional proportion?
  a: A marginal proportion divides a row or column total by the grand total N; a conditional proportion divides a cell count by its conditioning row or column total.
- id: statistics/exploring-data-and-study-design/two-way-tables-and-simpsons-paradox/flash/simpsons-paradox
  q: What is Simpson's Paradox?
  a: A comparison that favors one group in every subgroup reverses when the subgroups are combined, because the subgroup counts weight the subgroup rates differently across groups (whether or not the grouping variable has a causal role).
```
