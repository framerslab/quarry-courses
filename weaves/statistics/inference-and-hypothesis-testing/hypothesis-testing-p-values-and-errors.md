---
id: f31582d2-0b1e-5298-a8ed-e0d87af8d76e
slug: hypothesis-testing-p-values-and-errors
title: Hypothesis tests, p-values and errors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/inference-and-hypothesis-testing/hypothesis-testing-p-values-and-errors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Hypothesis tests, p-values and errors

## In plain words

Picture a jury trial that starts with a default presumption of innocence and can make two kinds of mistakes: convicting an innocent defendant (a false alarm) or acquitting a guilty defendant (missing a real offense). A **hypothesis test** uses that same default-and-error structure to weigh sample evidence against a baseline claim called the **null hypothesis** in favor of a competing **alternative hypothesis**. Before looking at the data you choose a **significance level** (a rejection cutoff), then compute a **p-value** measuring how often the baseline null model would produce sample evidence at least as strong against the null claim as what you observed, in the direction of the alternative, and reject the baseline claim when the p-value falls at or below your cutoff. As in a trial, every decision balances a **Type I error** (false alarm), a **Type II error** (missing a real effect), and **statistical power** (the chance of catching a real effect); the exact symbols, formulas, and error bounds appear in the rule below.

## Picture

```quarry-visual
kind: area
params:
  rows:
  - H0 true
  - H0 false
  cols:
  - Reject H0
  - Fail to reject
  cells:
  - - Type I error (P(reject H0 | H0 true) ≤ α)
    - Correct (≥ 1 − α)
  - - Power (1−β)
    - Type II (β)
caption: Every hypothesis test lands in one of four cells linking reality (H0 true or false) with your decision; for a valid level-α test, the Type I error probability P(reject H0 | H0 true) is at most α at each null parameter value (exact size α means the supremum of those null rejection probabilities is α), and the adjacent cell has the complementary probability.
```

![Every hypothesis test lands in one of four cells linking reality (H0 true or false) with your decision; for a valid level-α test, the Type I error probability P(reject H0 | H0 true) is at most α at each null parameter value (exact size α means the supremum of those null rejection probabilities is α), and the adjacent cell has the complementary probability.](./assets/diagrams/hypothesis-testing-p-values-and-errors-picture-1.svg)

## Why it works

Like a jury trial presuming innocence unless evidence strongly contradicts it, statistical testing starts from a null hypothesis H_{0}: a **simple null** specifies a single probability distribution (such as p = 0.10 for independent Bernoulli trials), whereas a **composite null** covers a family of distributions (for example, H_{0}: μ = 500 with unknown σ > 0 is composite because many normal distributions share mean 500, as are a one-sided null p ≤ 0.10 evaluated at its boundary p = 0.10 and a null of independence across many possible marginal distributions). Under independent, identically distributed normal sampling with any σ > 0, the t-statistic has the exact same t_{n − 1} null reference distribution regardless of σ (while for a one-proportion z-test the standard normal curve approximates the discrete null sampling distribution). A p-value measures how extreme the observed statistic is under the specified null model and its sampling and probability assumptions; if our sample lands deep in the tail (tiny p-value), either a rare fluke occurred, H_{0} is wrong, or one of the model assumptions fails, so when the assumptions hold it gives statistical evidence for H_{a}. Conversely, a large p-value means the chosen test statistic provides insufficient evidence against H_{0} under the reference model (other features of the data might still conflict with that model), NOT that H_{0} is true.

## The rule

Set H_{0} and H_{a} before looking at data: a two-sided test (H_{a}: ≠) uses an equality null (H_{0}: =), while a one-sided test uses a composite null (H_{0}: ≤ against H_{a}: >, or H_{0}: ≥ against H_{a}: <) covering all values on the non-alternative side, with the boundary value p_{0} or μ_{0} setting the reference tail. Compute **one-proportion z** = [[p̂ − p_{0}|√{p_{0}(1 − p_{0})/n}]] (requiring 0 < p_{0} < 1 so the denominator is positive; at p_{0} = 0 or 1, z is undefined) or **one-mean t** = [[x̄ − μ_{0}|s/√{n}]] (df = n − 1, requiring s > 0 so the estimated standard error is positive; if all observations are identical, s = 0 and t is undefined). **Decision**: if p-value ≤ α, reject H_{0} (the result meets the chosen significance cutoff α; the strength of the evidence for H_{a} depends on the size of the p-value and the validity of the model assumptions); if p-value > α, fail to reject H_{0}. A valid level-α test keeps the rejection probability at most α at every null parameter value: for a simple null, exact size α means that probability equals α, whereas for a composite null, exact size α means the supremum (the least upper bound on the rejection probabilities over all null parameter values, which may be approached without being attained) is α while the probability at a specific interior null value can be strictly below α. **Power** at a specified alternative distribution = 1 − β = P(reject H_{0} | the specified alternative holds, naming both the alternative parameter and any nuisance parameters it depends on, such as both μ and true σ for a one-sample t-test).

## How to do it

1. State H_{0} (with =, or for a one-sided test a composite null such as ≤ or ≥ evaluated at its boundary) and H_{a} (with <, >, or ≠) strictly in terms of population parameters (p or μ), never sample statistics (p̂ or x̄), and pick α (such as 0.05).
2. Verify random sampling, independence (if sampling without replacement from a finite population, check the 10% condition so the independent-draw approximation is close; for independent trials such as sampling with replacement or an explicitly modeled independent Bernoulli process, the 10% condition is not needed), and distributional conditions: for a one-proportion z-test, check expected null counts np_{0} ≥ 10 and n(1 − p_{0}) ≥ 10; for a one-mean t-test (as in the preceding lesson on confidence intervals), check that either the population is roughly normal (inspecting the sample for strong skew or outliers, especially at smaller n) or, for a population with finite positive variance, n is large enough to support approximate t inference.
3. Compute the test statistic (z using p_{0} in SE_{0}, or t using s / √{n} with df = n − 1).
4. Compare the test statistic to its critical value or compute the p-value matching the tail direction of H_{a}. Using the standard normal left-tail area Φ(z): for a lower-tailed test (<), the p-value is Φ(z) directly and the α cutoff is the z-value with left-tail area α; for an upper-tailed test (>), the p-value is 1 − Φ(z) and the α cutoff has left-tail area 1 − α; for a two-sided test (≠), the p-value is 2 · (1 − Φ(|z|)) and you reject when |z| ≥ z^{*} = Φ⁻¹(1 − α/2) (where Φ⁻¹(q) denotes the z-score with cumulative left-tail area q in a standard normal table), meaning either z ≤ −z^{*} or z ≥ +z^{*} (for example, at α = 0.05, both z ≤ −1.960 and z ≥ +1.960 lie in the rejection region; use the unrounded cutoff for boundary decisions). For a t-test, look up the critical value in a t-table at df = n − 1, or enter the observed t and df = n − 1 into a calculator or software t-distribution function to compute the upper-tail probability P(T_{df} ≥ t), lower-tail probability P(T_{df} ≤ t), or two-sided probability 2 · P(T_{df} ≥ |t|). (Note that the t reference p-value is exact for independent, identically distributed normal observations with positive variance and is an approximation when sampling without replacement from a finite population, as in the tea-box exercise below, while the one-proportion z-test p-value is an approximation to a discrete distribution.)
5. Compare p-value to α (or the test statistic to its critical value) and write the conclusion in context: reject H_{0} or fail to reject H_{0} (never 'accept' H_{0} as true).

## Worked example

```quarry-example
id: statistics/inference-and-hypothesis-testing/hypothesis-testing-p-values-and-errors/example
title: One-sample z-test for a machine's defect rate
q: 'A factory machine is rated at a defect rate of at most 10% (boundary p_{0} = 0.10). An engineer suspects defects exceed 10% and inspects n = 100 parts modeled as independent Bernoulli trials, finding 16 defects (p̂ = 0.16). Test H_{0}: p ≤ 0.10 versus H_{a}: p > 0.10 at α = 0.05.'
steps:
- do: 'Check conditions at the null boundary p_{0} = 0.10 (which sets the upper-tail reference distribution for H_{0}: p ≤ 0.10): the 100 parts are modeled as independent Bernoulli trials (so no finite-population 10% check is needed), and np_{0} = 100(0.10) = 10 ≥ 10, n(1 − p_{0}) = 90 ≥ 10.'
  because: 'For fixed n = 100 independent Bernoulli trials, observing 16 or more defects becomes more likely as the true defect rate p rises, so the boundary p = 0.10 gives the largest upper-tail probability allowed under H_{0}: p ≤ 0.10 and controls the test. At p = 0.10, the exact defect count follows Binomial(100, 0.10) (whereas sampling without replacement from a finite run uses the 10% rule of thumb as a practical guideline for the independent-draw approximation, since the finite-population correction changes continuously with the sampling fraction). Both expected counts at the boundary are at least 10, so the normal approximation is commonly used alongside the exact binomial test, and SE_{0} is evaluated at p_{0} = 0.10.'
- do: 'Compute null standard error: SE_{0} = √{[[0.10(0.90)|100]]} = √{0.0009} = 0.03.'
  because: Under H_{0}, the sampling spread of p̂ uses p_{0} = 0.10 rather than p̂ = 0.16.
- do: 'Compute the test statistic: z = [[0.16 − 0.10|0.03]] = [[0.06|0.03]] = +2.00.'
  because: The observed rate sits exactly 2.00 null standard errors above 0.10.
- do: 'For the one-sample z-test, read the upper-tail normal-approximation p-value P(Z ≥ 2.00) ≈ 0.0228; since 0.0228 ≤ 0.05 (equivalently z = +2.00 ≥ 1.645), the z-test rejects H_{0}. As an exact comparison for discrete counts under Binomial(100, 0.10), sum the exact null probabilities P(X = k) for all counts k at or above 16: P(X ≥ 16) = Σ_{k=16}^{100} C(100, k)(0.10)^{k}(0.90)^{100 − k} ≈ 0.0399 ≤ 0.05 (where C(100, k) counts the ways to choose which k of the 100 parts are defective), which here also rejects H_{0}.'
  because: 'Comparing the z-test''s normal-approximation p-value (≈ 0.0228) with α = 0.05 yields the z-test rejection decision, and comparing against the exact binomial p-value (≈ 0.0399) shows both agree at 16 defects. The two methods can disagree on borderline counts: under independent Bernoulli trials with p = 0.10, the unadjusted z-cutoff rule rejects at 15 or more defects (actual Type I error rate P(X ≥ 15) ≈ 0.0726 > 0.05), whereas the valid exact level-0.05 binomial rule rejects only at 16 or more defects (actual Type I error rate ≈ 0.0399 ≤ 0.05).'
a: 'z = +2.00, normal-approximation p-value ≈ 0.0228 ≤ 0.05 (exact binomial p-value ≈ 0.0399 ≤ 0.05): reject H_{0} at α = 0.05; the data give evidence that the defect rate exceeds 10%.'
check: 'Sum the exact Binomial(100, 0.10) probabilities P(X = k) = C(100, k)(0.10)^{k}(0.90)^{100 − k}: P(X = 16) ≈ 0.0193, P(X = 17) ≈ 0.0106, P(X = 18) ≈ 0.0054, P(X = 19) ≈ 0.0026, P(X = 20) ≈ 0.0012, and the remaining upper tail P(X ≥ 21) ≈ 0.0008, giving P(X ≥ 16) ≈ 0.0193 + 0.0106 + 0.0054 + 0.0026 + 0.0012 + 0.0008 = 0.0399 ≤ 0.05. Adding P(X = 15) = C(100, 15)(0.10)^{15}(0.90)^{85} ≈ 0.0327 gives P(X ≥ 15) ≈ 0.0327 + 0.0399 = 0.0726 > 0.05, confirming that a valid α = 0.05 exact binomial test rejects at 16 or more defects; observing 16 defects meets this cutoff. For the normal approximation, 0.10 + 2.00 × 0.03 = 0.16 confirms z = +2.00, and the standard normal upper-tail area at z = 2.00 is P(Z ≥ 2.00) = 1 − Φ(2.00) ≈ 1 − 0.97725 = 0.02275, which rounds to 0.0228.'
```

## The trap

Confusing the p-value with P(H_{0} is true | data): the p-value is P(test statistic at least as extreme as observed, in the direction of H_{a} | null reference distribution derived from the null model), whereas computing a posterior probability for H_{0} via Bayes' Theorem additionally requires prior probabilities over hypotheses and a model for the data under competing alternatives.

## Other ways to see it

```quarry-ways
- label: As a rejection tail on the z-line
  text: At one-sided α = 0.05, the standard-normal rejection rule is z ≥ Φ⁻¹(0.95) ≈ 1.645 for an upper-tailed test or z ≤ −Φ⁻¹(0.95) ≈ −1.645 for a lower-tailed test (use full calculator or software precision when a test statistic lands right on the boundary). In an upper-tailed test, seeing z = 2.00 lands well inside the rejection tail, with p ≈ 0.0228 ≤ 0.05.
  visual:
    kind: number_line
    params:
      pieces:
      - - 1.645
        - null
        - true
        - false
      notation: false
      marks:
      - - 0
        - Null center (0)
      - - 1.645
        - Φ⁻¹(0.95) ≈ 1.645
      - - 2
        - Observed 2.00
    caption: Observed z = 2.00 falls past the α = 0.05 upper-tailed cutoff Φ⁻¹(0.95) ≈ 1.645.
- label: How to raise statistical power
  text: 'With other conditions held fixed for each change, power (1 − β) generally rises when: (1) sample size n increases (smaller SE separates the null and alternative curves, though for discrete tests such as an exact binomial test, power can occasionally dip at particular sample sizes due to discreteness), (2) the alternative parameter value moves farther from H_{0} in the direction specified by H_{a}, (3) population variability σ is smaller, or (4) α is raised (trading higher Type I risk for lower Type II risk).'
- label: Statistical significance versus practical importance
  text: With n = 100,000, a tiny 0.1-second speed gain can produce p < 0.001 (statistically significant) while being useless to users. Whenever you test a parameter that has a matching confidence interval (such as a mean, proportion, or difference of means), pair the p-value with that interval to judge practical effect size.
```

## Common mistakes

```quarry-counter
- wrong: A p-value of 0.0228 means there is a 2.28% probability that the machine's true defect rate is 10%.
  why: A p-value assumes H_{0} is true and gives the null probability of obtaining a test statistic at least as extreme as the observed value in the direction of H_{a}, not the probability of H_{0} or of the exact observed data alone. For 16 or more defects out of 100 at p_{0} = 0.10, the exact binomial upper tail is about 0.0399 while the uncorrected normal approximation gives about 0.0228.
  right: Under the uncorrected normal approximation, if the true defect rate were 10%, random sampling would produce a sample defect rate of 16% or higher in about 2.28% of samples (about 3.99% under the exact binomial distribution).
- wrong: 'Because p = 0.064 > 0.05, we proved H_{0}: μ = 500 mL is true.'
  why: Failing to reject H_{0} only means the sample lacked strong enough evidence to rule out 500 mL (for instance, because n was small).
  right: 'Fail to reject H_{0}: we do not have convincing evidence that the mean fill differs from 500 mL.'
```

## Tips

- In a one-proportion z-test, use p_{0} in SE_{0}; in a one-proportion confidence interval, use p̂ in SE.
- For the one-sample t-test on independent normal observations at a fixed alternative μ ≠ μ_{0}, fixed population spread σ, and fixed significance level α, increasing the sample size n raises power while holding the exact Type I error rate fixed at α for every σ > 0 at μ = μ_{0} (even though H_{0}: μ = μ_{0} with unknown σ is composite) (when normality holds only approximately, the actual Type I error rate is approximate rather than exact); in discrete tests (like proportion tests), larger n generally improves power, though both power and the actual Type I error rate can sawtooth as the rejection cutoff crosses integer counts.
- For matching continuous procedures with the same standard error (such as a one-sample t-interval and a two-sided one-sample t-test), a claimed null value lies outside or on an endpoint of the closed (1 − α) CI if and only if the two-sided level-α test rejects with p ≤ α (and lies strictly outside the CI if and only if p < α); by contrast, the one-proportion z-interval (using p̂ in SE) and the one-proportion z-test (using p_{0} in SE_{0}) use different proportions in their standard errors, so they can occasionally disagree near the boundary.

## Reminders

```quarry-remind
- skill: Conditional probability direction
  text: Remember from Bayes' Theorem in Probability and random variables that P(data | H_{0}) and P(H_{0} | data) are generally different and cannot be interchanged.
- skill: Confidence intervals
  text: A two-sided C% confidence interval has the form estimate ± (critical value) · SE; this lesson links that interval to a two-sided test at α = 1 − [[C|100]] (for example, a 95% interval pairs with α = 0.05).
```

## Practice ladder

```quarry-ladder
- id: statistics/inference-and-hypothesis-testing/hypothesis-testing-p-values-and-errors/ladder/rung-1-one-sample-t-test
  title: 'Rung 1: two-sided one-sample t-test for tea box weight'
  q: 'A tea packager targets μ_{0} = 250 g across a production lot of 6,000 boxes. A random sample of n = 25 boxes taken without replacement has x̄ = 246.5 g and s = 10 g (roughly symmetric, no outliers). Test H_{0}: μ = 250 vs H_{a}: μ ≠ 250 at α = 0.05 (two-sided critical t^{*}_{24} = 2.064).'
  steps:
  - do: 'Check conditions: random sample with 25 ≤ 10% of 6,000 boxes (supporting approximate independence), and the roughly symmetric sample with no outliers shows no strong departure from normality at n = 25. Compute SE = [[10|√{25}]] = [[10|5]] = 2.0 g and df = 25 − 1 = 24.'
    because: With σ unknown, the t distribution with df = n − 1 is exact for independent normal draws and remains reasonable here given approximate independence and absence of skew or outliers.
  - do: Compute t = [[246.5 − 250|2.0]] = −1.75.
    because: The sample mean sits 1.75 standard errors below the 250 g target.
  - do: 'Compare |t| = 1.75 against critical t^{*}_{24} = 2.064: since 1.75 < 2.064 (software gives two-sided p ≈ 0.093 > 0.05), fail to reject H_{0}.'
    because: At df = 24, two-sided significance at α = 0.05 requires |t| ≥ t_{0.025, 24} ≈ 2.0639, so |t| = 1.75 does not cross the threshold.
  a: 't = −1.75 (df = 24), |t| < 2.064 (software p ≈ 0.093 > 0.05): fail to reject H_{0}; insufficient evidence that mean box weight differs from 250 g.'
  check: Reversing the t-statistic gives 250 + (−1.75)(2.0) = 246.5 = x̄. On t_{24}, |−1.75| = 1.75 < 2.064 confirms failing to reject H_{0}, and doubling P(T_{24} ≥ 1.75) ≈ 0.04645 gives two-sided p ≈ 0.0929 (rounding to 0.093 > 0.05).
- id: statistics/inference-and-hypothesis-testing/hypothesis-testing-p-values-and-errors/ladder/rung-2-errors-in-context
  title: 'Rung 2: describing Type I and Type II errors in context'
  q: 'In the factory defect test (H_{0}: p ≤ 0.10 vs H_{a}: p > 0.10, with the reference tail calculated at the boundary p = 0.10), plant policy is to halt and service the machine if H_{0} is rejected, and otherwise keep running and shipping parts. State what a Type I error and a Type II error mean in plain operational terms, and which consequence each causes under this policy.'
  steps:
  - do: 'Type I error: concluding the defect rate exceeds 10% when p ≤ 0.10 is actually true, which halts and services a healthy machine unnecessarily (wasted downtime).'
    because: A Type I error rejects H_{0} when H_{0} is true (false alarm).
  - do: 'Type II error: failing to detect that the defect rate exceeds 10% when p > 0.10 is actually true, so the machine keeps running and shipping parts at a defect rate above 10%.'
    because: A Type II error fails to reject H_{0} when H_{a} is true (missed signal).
  a: 'Type I: concluding the defect rate exceeds 10% when p ≤ 0.10, which falsely halts and services a healthy machine. Type II: failing to detect that the defect rate exceeds 10% when p > 0.10, so the machine keeps running and shipping parts at a defect rate above 10%.'
  check: 'Verify reality vs decision and policy consequence under H_{0}: p ≤ 0.10 vs H_{a}: p > 0.10 (with the reference tail calculated at the boundary p = 0.10): Type I pairs ''H_{0} true (p ≤ 0.10)'' with ''reject'', which triggers an unnecessary halt and service of a healthy machine; Type II pairs ''H_{0} false (p > 0.10)'' with ''fail to reject'', which keeps the machine running and shipping parts at a defect rate above 10%.'
```

## Flash cards

```quarry-flash
- id: statistics/inference-and-hypothesis-testing/hypothesis-testing-p-values-and-errors/flash/power-def
  q: What is statistical power in terms of β?
  a: Power = 1 − β, the probability of correctly rejecting H_{0} under a specified true alternative distribution (naming both the alternative parameter and any nuisance parameters power depends on, such as both the alternative mean μ and the population standard deviation σ for a one-sample t-test).
- id: statistics/inference-and-hypothesis-testing/hypothesis-testing-p-values-and-errors/flash/null-se-prop
  q: 'Which proportion enters the standard error of a one-proportion z-test: p_{0} or p̂?'
  a: The null proportion p_{0}, because the test evaluates probabilities assuming H_{0} is true.
```
