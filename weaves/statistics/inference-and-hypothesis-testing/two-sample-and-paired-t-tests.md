---
id: "2bd885aa-afa2-55e5-ab1c-be95674727fc"
slug: two-sample-and-paired-t-tests
title: Two-sample and paired t-tests
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/inference-and-hypothesis-testing/two-sample-and-paired-t-tests
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Two-sample and paired t-tests

## In plain words

Think of three everyday comparisons: timing the same runners in both a new shoe and an old shoe and subtracting in the same named order for every runner (New minus Old) to cancel out stable runner-to-runner speed differences (while randomizing which shoe each runner tests first helps prevent practice, fatigue, or order effects); comparing average seedling growth between two separate groups of plants given different soils; and comparing the click-through rates of two separate groups of website visitors shown different button layouts. How your data are measured and how the study is designed determine which test fits: a **matched-pairs t-test** turns paired quantitative measurements into a single list of differences and runs a one-sample t-test on them, an **independent two-sample t-test** compares quantitative averages across two separate groups, and a **two-proportion z-test** compares categorical success rates across two separate groups (formulas and notation are in the rule below).

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Runner
  - Before / After
  - Diff d
  rows:
  - - Runner 1
    - "210 s / 205 s"
    - −5 s
  - - Runner 2
    - "224 s / 220 s"
    - −4 s
  - - Runner 3
    - "198 s / 192 s"
    - −6 s
  - - Runner 4
    - "215 s / 212 s"
    - −3 s
  focus: []
caption: In a matched-pairs design, each runner's before and after times pair into one difference d = after − before (shown here for 4 runners, with mean difference d̄ = −4.5 s, a 4.5 s drop).
```

![Values compared in marked rows](./assets/diagrams/two-sample-and-paired-t-tests-picture-1.svg)

## Why it works

When two samples are independent of each other, the variance of the difference in their sample means equals the sum of their individual mean variances, Var(x̄_{1} − x̄_{2}) = Var(x̄_{1}) + Var(x̄_{2}). When observations within each group are also independent draws with common variance σ_{1}² and σ_{2}², each group mean has exact variance [[σ_{i}²|n_{i}]] (i = 1, 2), giving Var(x̄_{1} − x̄_{2}) = [[σ_{1}²|n_{1}]] + [[σ_{2}²|n_{2}]] (under simple random sampling without replacement from finite populations of sizes N_{1}, N_{2}, the exact variance of each group mean is [[σ_{i}²|n_{i}]] · [[N_{i} − n_{i}|N_{i} − 1]] with σ_{i}² defined using denominator N_{i}, which is well approximated by [[σ_{i}²|n_{i}]] when each sample is a small fraction of its population). Estimating σ_{1} and σ_{2} with sample standard deviations s_{1} and s_{2} gives Welch's two-sample standard error √{[[s_{1}²|n_{1}]] + [[s_{2}²|n_{2}]]}. In contrast, when observations are linked in natural pairs by design (such as before and after on the same runner, or left and right eye), subtracting each runner's before time from their after time cancels out each runner's personal baseline speed: even if some runners are much faster or slower overall, their before-to-after changes can sit much closer together, shrinking the spread of the differences d_{i} compared with comparing two separate groups. Formally, paired measurements are typically dependent (though they can be statistically independent), and for independent pairs with the same marginal variances and per-group size n as two independent groups, analyzing the differences d_{i} accounts for within-pair covariance: positive within-pair covariance lowers the variance of the mean difference, zero within-pair covariance leaves it unchanged, and negative covariance raises it. Because pairing uses df = n − 1 (fewer than pooled 2n − 2, and fewer than Welch df whenever both sample variances are positive, though equal to the conservative by-hand bound min(n − 1, n − 1) = n − 1 and to Welch df when one sample variance is 0), higher power is not guaranteed when the within-pair correlation is very weak.

## The rule

**Two-proportion z-test** (H_{0}: p_{1} = p_{2}, where group i has x_{i} successes in n_{i} observations and p̂_{i} = [[x_{i}|n_{i}]]): z = [[p̂_{1} − p̂_{2}|√{p̂_{c}(1 − p̂_{c})(1/n_{1} + 1/n_{2})}]] with pooled p̂_{c} = [[x_{1} + x_{2}|n_{1} + n_{2}]] (requiring 0 < p̂_{c} < 1 so the pooled standard error is positive; if all observations are successes or all are failures, z is undefined); unpooled CI is (p̂_{1} − p̂_{2}) ± z^{*} √{[[p̂_{1}(1 − p̂_{1})|n_{1}]] + [[p̂_{2}(1 − p̂_{2})|n_{2}]]}. **Independent two-sample t** (requiring n_{1} ≥ 2 and n_{2} ≥ 2 to compute both sample variances, for hypothesized difference Δ_{0}, commonly Δ_{0} = 0): t = [[(x̄_{1} − x̄_{2}) − Δ_{0}|√{s_{1}²/n_{1} + s_{2}²/n_{2}}]] and CI (x̄_{1} − x̄_{2}) ± t^{*}_{df} √{[[s_{1}²|n_{1}]] + [[s_{2}²|n_{2}]]}, (requiring at least one positive sample variance so √{s_{1}²/n_{1} + s_{2}²/n_{2}} > 0; if both s_{1} = 0 and s_{2} = 0, t is undefined), with conservative df = min(n_{1} − 1, n_{2} − 1) by hand or Welch df = [[(v_{1} + v_{2})²|v_{1}²/(n_{1} − 1) + v_{2}²/(n_{2} − 1)]] (where v_{i} = [[s_{i}²|n_{i}]]) in software. **Matched-pairs t** (requiring n ≥ 2 complete pairs to compute s_{d}, for hypothesized mean difference μ_{d,0}, commonly μ_{d,0} = 0): form within-pair differences in a consistent order, such as d_{i} = x_{2i} − x_{1i} (After minus Before) with sample mean d̄ and sample standard deviation s_{d}, then compute t = [[d̄ − μ_{d,0}|s_{d}/√{n}]] (requiring s_{d} > 0; if all paired differences are identical, s_{d} = 0 and t is undefined) and CI d̄ ± t^{*}_{n − 1} · [[s_{d}|√{n}]] with df = n − 1.

## How to do it

1. Check the variable type and design first: categorical success rates from two independent groups → two-proportion z-test (paired binary outcomes require a different paired categorical test not covered here); quantitative means → t-test.
2. For means, inspect the study design: same units measured twice or deliberately matched pairs → paired t-test; two completely separate random groups → independent two-sample t-test.
3. For a paired t-test, verify that the paired differences d_{i} are independent across pairs (check how the pairs were sampled and ensure pairs do not share a common cluster or other source of dependence; random assignment of treatments within each pair does not by itself establish independence between pairs), take differences d_{i} first, and check distributional conditions on the differences (the exact t_{n − 1} reference assumes independent, identically distributed normal differences with positive variance; for approximate inference check for strong skew or outliers relative to n); use df = n − 1 (number of pairs minus 1).
4. For a two-sample t-test, verify that observations are independent within each group and that the two groups are independent of each other, and satisfy normality or sample-size checks in each group; use Welch's SE = √{[[s_{1}²|n_{1}]] + [[s_{2}²|n_{2}]]} with conservative df = min(n_{1} − 1, n_{2} − 1) by hand or the Welch df formula in software.
5. For a two-proportion z-test, verify independent observations within and between the two groups, check that pooled expected successes and failures (n_{1}p̂_{c}, n_{1}(1 − p̂_{c}), n_{2}p̂_{c}, n_{2}(1 − p̂_{c})) are at least 10 in each group, and pool p̂_{c} ONLY for the hypothesis test (for a two-proportion confidence interval, check at least 10 observed successes and 10 observed failures in each group and use unpooled p̂_{1} and p̂_{2}).
6. Compute the test statistic: paired t = [[d̄ − μ_{d,0}|s_{d}/√{n}]] (where μ_{d,0} is the hypothesized population mean difference from H_{0}: μ_{d} = μ_{d,0}, commonly μ_{d,0} = 0), two-sample Welch t = [[(x̄_{1} − x̄_{2}) − Δ_{0}|SE]] (where Δ_{0} is the hypothesized difference between population means from H_{0}: μ_{1} − μ_{2} = Δ_{0}, commonly Δ_{0} = 0), or two-proportion z = [[p̂_{1} − p̂_{2}|SE_{0}]] (for H_{0}: p_{1} = p_{2}, where SE_{0} is the pooled null standard error). Match the tail(s) to H_{a} (upper tail for >, lower tail for <, two-sided for ≠), find the corresponding p-value or critical value from the t_{df} or standard normal reference distribution, and reject H_{0} if p-value ≤ α (or if the test statistic falls in the rejection region); otherwise fail to reject H_{0}.

## Worked example

```quarry-example
id: statistics/inference-and-hypothesis-testing/two-sample-and-paired-t-tests/example
title: Matched-pairs t-test for 1-km pacing drill improvement
q: 'A random sample of nine track athletes run a 1-km time trial before and after a six-week pacing drill, with independent athlete differences d = after − before (in seconds). The 9 differences show no strong skew or outliers, with d̄ = −4.5 s and s_{d} = 4.5 s. Test H_{0}: μ_{d} ≥ 0 (boundary μ_{d,0} = 0) vs H_{a}: μ_{d} < 0 at α = 0.05 (one-sided critical t_{8} = −1.860).'
steps:
- do: 'Identify the design and check conditions: each runner supplies both a ''before'' and ''after'' time, so observations are matched pairs (n = 9 independent pairs, df = 9 − 1 = 8); exact paired t_{8} inference assumes nine independent, identically distributed normal differences with positive variance. Because n = 9 is small (so seeing no strong skew or outliers only shows no obvious violation rather than validating normality), the reported t_{8} p-value and decision below are explicitly conditional on modeling the population of 1-km time differences as approximately normal.'
  because: Because each runner's before and after times are linked by design on the same individual, treating the 18 times as two independent groups ignores the pairing and risks violating between-group independence while hiding individual improvement; at n = 9 pairs, the usual exact t_{8} reference requires independent, identically distributed normal differences with positive variance, and the approximation relies on no severe departure from normality.
- do: 'Compute standard error of the mean difference: SE_{d} = [[4.5|√{9}]] = [[4.5|3]] = 1.5 s.'
  because: The nine runners supply n = 9 independent within-pair differences d_{i}, so averaging those nine differences gives an estimated standard error of [[s_{d}|√{9}]] by the same one-sample mean rule.
- do: 'Compute the paired t-statistic: t = [[−4.5 − 0|1.5]] = −3.00.'
  because: The mean drop of 4.5 seconds is 3.00 standard errors below zero.
- do: 'Compare to critical t_{8} = −1.860 from the t-table: since −3.00 < −1.860 (software gives one-sided p ≈ 0.0085 < 0.05), reject H_{0}.'
  because: The one-sided alternative μ_{d} < 0 puts the rejection region in the lower tail, and the cutoff −1.860 leaves 5% of the t_{8} reference distribution below it, so landing at −3.00 puts the test statistic inside that 5% lower tail.
a: 't = −3.00 (df = 8), t < −1.860 (software one-sided p ≈ 0.0085 < 0.05): reject H_{0}; the data support a lower mean 1-km run time after the drill (though a single-group before-and-after design without a control group cannot establish that the drill caused the drop). (Conditional on modeling the population of 1-km time differences as approximately normal at n = 9.)'
check: 'Reverse the statistic: 0 + (−3.00)(1.5) = −4.5 s recovers d̄, and negative d = after − before means faster times after the drill, matching H_{a}: μ_{d} < 0; under the t_{8} distribution, t = −3.00 < −1.860 (the lower-tail cutoff at α = 0.05) and evaluating the lower-tail probability gives P(T_{8} ≤ −3.00) ≈ 0.008536 (which rounds to 0.0085 < 0.05), confirming both the reported p-value and rejection of H_{0}.'
```

## The trap

Running an independent two-sample t-test on paired before-and-after measurements (or vice versa). Look strictly at HOW the data was collected; never pick the test based on which one yields a smaller p-value.

## Other ways to see it

```quarry-ways
- label: Side-by-side design comparison
  text: Match the study structure directly to its test columns so you never swap degrees of freedom or standard error formulas.
  visual:
    kind: value_rows
    params:
      headings:
      - Feature
      - Two-sample t
      - Paired t
      rows:
      - - Samples
        - "2 independent"
        - "1 matched set"
      - - Statistic
        - x̄1 − x̄2
        - mean diff d̄
      - - df
        - Welch / min n−1
        - n − 1 (n pairs)
      focus:
      - 1
      - 3
    caption: Independent two-sample and matched-pairs t-tests differ in pairing, statistic, and degrees of freedom (two-sample uses Welch's df in software or conservative df = min(n₁ − 1, n₂ − 1) by hand).
- label: Why two-proportion tests pool under H_{0}
  text: 'For a two-proportion hypothesis test of H_{0}: p_{1} = p_{2}, the null hypothesis claims both groups share a single common success rate, so combining total successes divided by total trials (p̂_{c} = [[x_{1} + x_{2}|n_{1} + n_{2}]]) lets every trial count equally when estimating that shared null rate in the standard error. For a confidence interval of p_{1} − p_{2}, you do NOT assume p_{1} = p_{2}, so you keep p̂_{1} and p̂_{2} separate in √{[[p̂_{1}(1 − p̂_{1})|n_{1}]] + [[p̂_{2}(1 − p̂_{2})|n_{2}]]}.'
- label: Why Welch's unpooled two-sample t is the standard default
  text: Traditional pooled two-sample t-tests assume σ_{1} = σ_{2}, which often fails in practice. Welch's unpooled formula √{[[s_{1}²|n_{1}]] + [[s_{2}²|n_{2}]]} estimates each group's variance contribution separately rather than assuming equal population variances (note that Welch's t reference distribution remains approximate and can still perform poorly when samples are small and strongly skewed).
```

## Common mistakes

```quarry-counter
- wrong: A paired t-test on 9 runners measured before and after has df = 18 − 2 = 16.
  why: There are only 9 independent difference scores d_{1}, …, d_{9}, not 18 independent observations.
  right: A matched-pairs t-test on n pairs uses df = n − 1, which equals 9 − 1 = 8 for these nine pairs.
```

## Tips

- Always write down your subtraction order (for example, 'after − before' or 'Group 1 − Group 2') before computing t so you get the tail sign right.
- For a **two-sided** t-test at α = 0.05 of H_{0}: μ_{1} − μ_{2} = Δ_{0} (or H_{0}: μ_{d} = μ_{d,0}, where the hypothesized difference is commonly 0), check whether the matching closed 95% t-interval excludes the hypothesized value Δ_{0} (or μ_{d,0}): that hypothesized value lying strictly outside the interval matches two-sided p < 0.05, and lying outside or on an endpoint matches rejecting at α = 0.05 under the p ≤ 0.05 convention (this equivalence does not apply to one-sided tests, which use a smaller one-sided critical value and can reject at α = 0.05 even when the two-sided 95% interval contains the null value).

## Reminders

```quarry-remind
- skill: Experimental blocking and pairing
  text: 'Matched pairs are the tightest form of blocking from Exploring data and study design: either each subject receives both treatments, or each matched pair (such as twins) splits the two treatments one per member.'
- skill: Adding independent variances
  text: From Probability and random variables, Var(X − Y) = Var(X) + Var(Y) for independent X and Y, which is why a plus sign sits inside the square root of SE(x̄_{1} − x̄_{2}).
```

## Practice ladder

```quarry-ladder
- id: statistics/inference-and-hypothesis-testing/two-sample-and-paired-t-tests/ladder/rung-1-two-proportion-z
  title: 'Rung 1: two-proportion z-test for checkout conversion'
  q: 'In a randomized online A/B test (assuming individual visitors act independently within and between arms), Layout A converted 60 of 200 visitors (p̂_{A} = 0.30) and Layout B converted 84 of 200 visitors (p̂_{B} = 0.42). Test H_{0}: p_{A} = p_{B} vs H_{a}: p_{A} ≠ p_{B} at α = 0.05.'
  steps:
  - do: 'Check conditions and compute pooled proportion under H_{0}: visitors are randomly assigned to two separate arms and assumed to act independently within and between arms, counts satisfy 60, 140, 84, and 116 ≥ 10 (and pooled expected counts are 72 and 128 ≥ 10 in each arm), and p̂_{c} = [[60 + 84|200 + 200]] = [[144|400]] = 0.36.'
    because: Large success and failure counts support the normal approximation, and assuming p_{A} = p_{B} combines both arms to estimate the single null conversion rate.
  - do: 'Compute pooled SE: SE_{0} = √{0.36(0.64)([[1|200]] + [[1|200]])} = √{0.2304 × 0.01} = √{0.002304} = 0.048.'
    because: √{0.2304} = 0.48 and √{0.01} = 0.1, giving 0.48 × 0.1 = 0.048.
  - do: Compute z = [[0.30 − 0.42|0.048]] = [[−0.12|0.048]] = −2.50. Since |−2.50| > 1.96 (and a standard normal table or calculator gives two-sided p = 2 · P(Z ≤ −2.50) ≈ 2(0.006210) ≈ 0.0124 < 0.05), reject H_{0}.
    because: Two-sided H_{a} doubles the upper-tail probability beyond |z| = 2.50 and rejects at α = 0.05 whenever |z| ≥ Φ⁻¹(0.975) ≈ 1.95996 (rounded to 1.96 in standard tables).
  a: 'z = −2.50, p ≈ 0.0124 < 0.05: reject H_{0}; convincing evidence that Layout B converts at a different (higher) rate than Layout A.'
  check: (−2.50)(0.048) = −0.12 = 0.30 − 0.42 checks both the magnitude and sign of z; |−2.50| = 2.50 > 1.96 confirms rejection at α = 0.05, and doubling the standard normal lower-tail area P(Z ≤ −2.50) ≈ 0.006210 gives two-sided p = 2 · P(Z ≤ −2.50) ≈ 0.012419, which rounds to 0.0124.
- id: statistics/inference-and-hypothesis-testing/two-sample-and-paired-t-tests/ladder/rung-2-two-sample-t
  title: 'Rung 2: independent two-sample t-test for plant growth'
  q: 'Thirty-two seedlings are randomly assigned to two groups of 16 and grown in separate individual pots under identical conditions; neither group shows strong skew or outliers: New Soil gives x̄_{1} = 28 cm, s_{1} = 4 cm; Old Soil gives x̄_{2} = 24 cm, s_{2} = 3 cm. Test H_{0}: μ_{1} − μ_{2} = 0 vs H_{a}: μ_{1} − μ_{2} ≠ 0 at α = 0.05.'
  steps:
  - do: 'Check conditions and compute Welch''s SE: assume seedling outcomes are independent within and between the two groups of 16 (growing each seedling in its own pot helps prevent one seedling''s treatment from affecting another); using conservative df = 15 (or Welch''s estimated df) gives an approximate t reference distribution, and at n = 16 per group seeing no strong skew or outliers in either sample shows no obvious departure from normality, supporting the approximation without proving normality. Then SE = √{[[4²|16]] + [[3²|16]]} = √{1 + [[9|16]]} = √{[[25|16]]} = [[5|4]] = 1.25 cm.'
    because: 'We assume the 32 seedling outcomes are independent within and between the two randomly assigned groups (separate pots help prevent interference, though random assignment and separate pots alone do not prove independence), and at n = 16 per group the lack of strong skew or outliers supports the t approximation without proving normality. Under independence, variances add: 16/16 + 9/16 = 25/16.'
  - do: Compute t = [[28 − 24|1.25]] = [[4|1.25]] = +3.20; with conservative df = min(15, 15) = 15, the t-table gives critical t^{*}_{15} = 2.131 at α = 0.05 and 2.947 at α = 0.01, so |t| = 3.20 > 2.947 (p < 0.01 < 0.05) and we reject H_{0}.
    because: 'Because H_{a}: μ_{1} − μ_{2} ≠ 0 is two-sided, departures in either direction provide evidence against H_{0}, so we compare the magnitude |t| against symmetric cutoffs of the t_{15} reference distribution: 2.131 leaves 2.5% in each tail (5% total) and 2.947 leaves 0.5% in each tail (1% total), placing |t| = 3.20 inside both two-sided rejection regions.'
  a: 't = +3.20, p < 0.01: reject H_{0}; random assignment supports a causal conclusion that New Soil produced greater average growth for the seedlings studied (no sampling design is given to generalize that result to a wider population).'
  check: "3.20 × 1.25 = 4.00 cm = 28 − 24; with conservative df = 15, |t| = 3.20 exceeds both the two-sided 5% cutoff 2.131 and the two-sided 1% cutoff 2.947, confirming p < 0.01 and rejection at α = 0.05."
```

## Flash cards

```quarry-flash
- id: statistics/inference-and-hypothesis-testing/two-sample-and-paired-t-tests/flash/paired-vs-two-sample
  q: When is a paired analysis appropriate instead of a two-sample t-test, and what conditions make a matched-pairs t-test suitable?
  a: Use a paired analysis instead of a two-sample t-test when the two measurements come from the same subjects (before/after) or deliberately linked pairs; the paired t-test specifically also requires independent pairs and conditions supporting t inference on the differences d_{i}.
- id: statistics/inference-and-hypothesis-testing/two-sample-and-paired-t-tests/flash/pool-when
  q: In two-proportion inference, do you pool p̂_{c} for a confidence interval or for a hypothesis test?
  a: 'Pool p̂_{c} ONLY for a hypothesis test of H_{0}: p_{1} = p_{2}; use unpooled p̂_{1} and p̂_{2} for a confidence interval.'
```
