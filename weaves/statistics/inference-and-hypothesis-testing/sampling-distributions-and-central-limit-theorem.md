---
id: "3599cae2-8f79-5e70-858b-2a95dc31453a"
slug: sampling-distributions-and-central-limit-theorem
title: Sampling distributions and the CLT
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/inference-and-hypothesis-testing/sampling-distributions-and-central-limit-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Sampling distributions and the CLT

## In plain words

Think of weighing individual apples from an orchard versus recording the average apple weight in each 36-apple crate: single apples vary widely in size from one to the next, yet the average weight per crate varies far less from crate to crate and clusters around the orchard's true average. A **sampling distribution** captures that crate-to-crate fluctuation of a sample statistic such as the sample mean x̄ or sample proportion p̂ across repeated random samples, and its spread is measured by the **standard error**. Under the **Central Limit Theorem (CLT)**, when draws are independent and identically distributed from a population with finite, positive variance, the sampling distribution of x̄ (or p̂) becomes approximately normal as sample size n grows large enough, centered at the true population parameter.

## Picture

```quarry-visual
kind: fntable
params:
  in: "n"
  out: SE (σ = 60)
  x:
  - 1
  - 9
  - 36
  - 100
  - 400
  "y":
  - 60
  - 20
  - 10
  - 6
  - 3
  eval:
  - 36
caption: For a population with σ = 60, standard error SE = σ ÷ √n drops from 60 at n = 1 to 10 at n = 36 and 3 at n = 400.
```

![A table of the inputs n and the outputs SE (σ = 60): 1 gives 60, 9 gives 20, 36 gives 10, 100 gives 6 and 400 gives 3.](./assets/diagrams/sampling-distributions-and-central-limit-theorem-picture-1.svg)

![A table of the inputs n and the outputs SE (σ = 60): 1 gives 60, 9 gives 20, 36 gives 10, 100 gives 6 and 400 gives 3.](./assets/diagrams/sampling-distributions-and-central-limit-theorem-picture-2.svg)

## Why it works

Every observation in an independent sample adds variance σ², so the sum of n observations has variance nσ² and the average x̄ = [[sum|n]] has variance [[nσ²|n²]] = [[σ²|n]], taking standard deviation [[σ|√{n}]]; intuitively, mixing high and low draws lets extreme individual deviations offset one another, shrinking the spread of x̄. Why does the standardized shape approach a bell curve? Adding independent draws combines many possible outcomes into the middle: for fair six-sided dice, one die is flat, the sum of two dice is a triangle peaking at 7, and sums of three or more dice round smoothly into a bell shape because far more combinations land near the center than in the extremes. That Central Limit Theorem effect turns non-normal populations with finite variance into an approximately normal sampling distribution once n is large enough for the population's skew and outliers (for proportions, np ≥ 10 and n(1 − p) ≥ 10 is a standard check).

## The rule

For independent random observations of size n (and approximately under simple random sampling without replacement from a finite population of size N with n ≤ 10% of N, where the exact standard deviation multiplies by the finite-population correction √{[[N − n|N − 1]]} when the population variance uses denominator N): **sample mean** x̄ has μ_{x̄} = μ and σ_{x̄} = [[σ|√{n}]] (exact for independent draws, approximate under the 10% condition); independent draws from a normal population give an exactly normal x̄, while for other populations with finite variance the sample size needed for approximate normality depends on the population distribution (n ≥ 30 is only a rough heuristic for moderately skewed data, not a guarantee). **Sample proportion** p̂ has μ_{p̂} = p and σ_{p̂} = √{[[p(1 − p)|n]]} (exact for independent draws, approximate under the 10% condition), commonly screened with the rule-of-thumb guidelines np ≥ 10 and n(1 − p) ≥ 10 (meeting these guidelines does not guarantee an accurate normal approximation for every tail probability being estimated).

## How to do it

1. Distinguish parameter (a fixed population quantity such as μ, σ, or p, whether unknown, known from prior information, or specified by a null hypothesis) from statistic (a random value computed from a sample, such as x̄, s, or p̂).
2. Check independence: for independent draws (such as sampling with replacement or an independent process), use the independent-draw standard error directly; when taking a simple random sample without replacement from a finite population, the draws are dependent; checking n ≤ 10% of the population ensures the sampling fraction is small so dependence is weak and supports approximating the standard error with the independent-draw formula.
3. Check the normal approximation conditions for your target statistic (population normality or sample size for x̄; success-failure counts for p̂).
4. Compute the sampling distribution's center and standard error (applying the finite-population correction if sampling without replacement exceeds 10% of the population).
5. Standardize the observed statistic with z = [[statistic − parameter|SE]] and use the normal distribution to find the probability. When approximating a discrete count X or sample proportion p̂ = X/n with a continuous normal curve, you can optionally apply a half-count continuity correction: each integer count k occupies the continuous band [k − 0.5, k + 0.5], so P(X ≥ k) starts at continuous cutoff k − 0.5 (proportion-scale cutoff [[k − 0.5|n]], even though discrete p̂ itself takes only multiples of 1/n) and P(X ≤ k) ends at continuous cutoff k + 0.5 (proportion-scale cutoff [[k + 0.5|n]]).

## Worked example

```quarry-example
id: statistics/inference-and-hypothesis-testing/sampling-distributions-and-central-limit-theorem/example
title: Probability of a heavy sample average using the CLT
q: Parcel weights at a freight hub of over 50,000 daily parcels are mildly right-skewed with population mean μ = 50 kg and standard deviation σ = 12 kg. A random sample of n = 36 parcels is drawn without replacement (well under 10% of the hub's parcels, so draws are treated as nearly independent), and the mild skew makes a normal approximation reasonable for x̄ at n = 36. Describe the sampling distribution of x̄ and estimate P(x̄ > 54 kg) using the normal approximation.
steps:
- do: 'Check conditions: 36 is well under 10% of the 50,000+ hub parcels (supporting the independent-draw SE approximation), and with mild skew we use the CLT normal approximation for x̄ (noting that n ≥ 30 alone does not guarantee accuracy for heavily skewed populations).'
  because: Checking both the small sampling fraction (under 10% of the hub) and the population's mild skew at n = 36 verifies before calculating that draws behave nearly independently and that x̄ is approximately bell-shaped.
- do: 'Find center and approximate standard error: μ_{x̄} = 50 kg and σ_{x̄} ≈ [[12|√{36}]] = [[12|6]] = 2 kg (for sampling without replacement from a finite hub of size N > 50,000, the exact SE is 2√{[[N − 36|N − 1]]} kg, which is within 0.04% of 2 kg).'
  because: The mean of x̄ matches the population mean μ = 50 kg, while averaging 36 parcels divides the individual spread σ = 12 kg by √{36} = 6 (the finite-population factor √{[[N − 36|N − 1]]} exceeds 0.9996 for N > 50,000, changing SE by under 0.04%).
- do: 'Convert x̄ = 54 to a z-score: z = [[54 − 50|2]] = +2.0.'
  because: Divide the difference from μ by the standard error 2, not by σ = 12.
- do: 'Find the upper-tail normal probability: P(Z > 2.00) = 1 − Φ(2.00) ≈ 1 − 0.97725 = 0.02275 (0.0228 to four decimal places, or about 2.3%, close to the Empirical Rule''s 2.5% estimate).'
  because: Standard normal tables report cumulative left-tail area Φ(z) = P(Z ≤ z); because total area under the normal curve is 1, the upper-tail probability above z = 2.00 equals 1 minus the left-tail area Φ(2.00).
a: The sampling distribution of x̄ has exact mean 50 kg and approximate standard error SE ≈ 2 kg (exact finite-population SE = 2√{[[N − 36|N − 1]]} kg for hub size N > 50,000); under the normal approximation (mean 50 kg, SD ≈ 2 kg), P(x̄ > 54 kg) ≈ 0.0228 (about 2.3%).
check: 'Verify the independent-draw SE approximation and tail area: 2² × 36 = 144 = 12² confirms [[σ|√{n}]] = 2 kg (approximating the exact 2√{[[N − 36|N − 1]]} kg), 50 + 2(2) = 54 sits about 2 SE above the mean, and 1 − 0.9772 = 0.0228 (about 2.3%).'
```

## The trap

Dividing by the individual standard deviation σ instead of the standard error [[σ|√{n}]] when finding a probability about a sample mean x̄. Always ask: is the question about ONE individual x or about an AVERAGE x̄ of n items?

## Other ways to see it

```quarry-ways
- label: Individual spread versus mean spread
  text: For parcels with μ = 50 kg and σ = 12 kg, the ±2σ span for individual parcels is 50 ± 24 kg ([26, 74]), while for n = 36 independent draws, the ±2SE span for sample means squeezes six times tighter into 50 ± 4 kg ([46, 54]). Note that n = 36 alone does not guarantee approximate normality; interpreting [46, 54] as capturing about 95% of sample means requires a good normal approximation.
  visual:
    kind: number_line
    params:
      lo: 46
      hi: 54
      lo_closed: true
      hi_closed: true
      marks:
      - - 26
        - μ − 2σ
      - - 46
        - "46"
      - - 50
        - μ = 50
      - - 54
        - "54"
      - - 74
        - μ + 2σ
    caption: For n = 36 independent draws (μ = 50 kg, SE = 12 ÷ √36 = 2 kg), the ±2SE span [46, 54] is six times narrower than the ±2σ span [26, 74] for individual values; when a normal approximation holds, about 95% of sample means sit inside [46, 54].
- label: Three distributions to distinguish
  text: 'Distinguish three shapes: (1) the population distribution (all units, fixed), (2) one sample''s data distribution (the n points you collected), and (3) the sampling distribution of x̄ (hypothetical averages across many samples of size n). The CLT applies to #3, NEVER #2.'
- label: Why unbiasedness and small spread are both needed
  text: 'Random sampling centers the sampling distributions of the sample mean x̄ and sample proportion p̂ on the true population parameters μ and p (unbiasedness), while a larger sample size n shrinks the standard error (higher precision). Both matter: a small random sample stays centered on the target but varies widely from sample to sample, whereas a huge sample from a biased sampling frame packs tightly around the wrong target because increasing n alone never fixes selection bias.'
```

## Common mistakes

```quarry-counter
- wrong: Taking a sample of n = 500 from a skewed income distribution makes the histogram of those 500 incomes bell-shaped.
  why: A large sample typically mirrors the population's own skewed shape; the Central Limit Theorem applies to the distribution of sample MEANS x̄ across repeated samples (for populations with finite variance), not to the raw observations.
  right: A large sample typically reflects the population's skewed shape rather than turning bell-shaped (though any single sample of 500 need not look skewed). As n grows, the Central Limit Theorem applies to the sampling distribution of x̄ when the population has finite variance, with how close that distribution is to normal at n = 500 depending on the population's skew and tail weight.
- wrong: When p = 0.02 and n = 100, p̂ is approximately normal because n ≥ 30.
  why: For proportions, expected successes np = 100(0.02) = 2 < 10, so p̂ piles against 0 and stays strongly right-skewed.
  right: 'For sample proportions p̂, check expected counts np ≥ 10 and n(1 − p) ≥ 10 rather than n ≥ 30: at p = 0.02 and n = 100, np = 2 < 10, so p̂ is not approximately normal here even though n ≥ 30.'
```

## Tips

- Do not treat n ≥ 30 as a universal switch for the CLT: independent draws from a normal population make x̄ exactly normal at any sample size (even n = 4), whereas a heavily skewed population with finite variance can need well above n = 30 for a close normal approximation.
- Check the 10% condition whenever sampling without replacement from a finite population.

## Reminders

```quarry-remind
- skill: Normal z-scores
  text: Once the CLT establishes approximate normality, convert any sample mean or proportion to z = [[statistic − mean|SE]] as taught in Probability and random variables.
- skill: Random sampling
  text: Without random sampling (taught in Exploring data and study design), the sampling distribution can be biased and shifted away from the true population parameter.
```

## Practice ladder

```quarry-ladder
- id: statistics/inference-and-hypothesis-testing/sampling-distributions-and-central-limit-theorem/ladder/rung-1-sample-size-effect
  title: 'Rung 1: how quadrupling sample size changes standard error'
  q: A normal population has σ = 18, and both samples consist of independent observations drawn from it. Compare the standard error of x̄ for n = 9 and n = 36, and state what happens to the probability of landing within ±6 units of μ.
  steps:
  - do: 'For n = 9: SE = [[18|√{9}]] = [[18|3]] = 6, so ±6 units is ±1 SE (about 68% chance).'
    because: Because the population is normal, x̄ is normal at n = 9, and at SE = 6 a window of ±6 units equals ±1 standard error.
  - do: 'For n = 36: SE = [[18|√{36}]] = [[18|6]] = 3, so ±6 units is ±2 SE (about 95% chance).'
    because: Quadrupling n from 9 to 36 cuts SE in half, doubling how many standard errors fit inside ±6.
  a: SE drops from 6 to 3; the chance of landing within ±6 of μ rises from about 68% to about 95%.
  check: 'Verify both SEs: 6² × 9 = 324 = 18² confirms SE = 6 and 3² × 36 = 324 = 18² confirms SE = 3. Thus ±6 is ±[[6|6]] = ±1 SE at n = 9 (normal central area ≈ 68.27%, about 68%) and ±[[6|3]] = ±2 SE at n = 36 (normal central area ≈ 95.45%, about 95%).'
- id: statistics/inference-and-hypothesis-testing/sampling-distributions-and-central-limit-theorem/ladder/rung-2-proportion-sampling
  title: 'Rung 2: sampling distribution of a sample proportion p̂'
  q: Half of all 100,000 voters in a city favor a park bond (p = 0.50). A poll takes a simple random sample of n = 100 voters without replacement. Check normality, compute μ_{p̂} and σ_{p̂}, and estimate P(p̂ > 0.55) using the normal approximation both without and with a continuity correction.
  steps:
  - do: 'Check sampling fraction and success-failure counts: 100 out of 100,000 voters is 0.1% ≤ 10% (supporting the independent-draw SE approximation for sampling without replacement), and np = 100(0.50) = 50 ≥ 10 and n(1 − p) = 50 ≥ 10, so p̂ is well modeled as approximately normal.'
    because: Sampling only 0.1% of the 100,000 voters satisfies the 10% small-sampling-fraction guideline so without-replacement draws behave closely like independent draws, and having at least 10 expected successes and 10 expected failures checks that each outcome is sufficiently common in the expected sample counts, supporting a normal approximation.
  - do: 'Compute mean and standard error: μ_{p̂} = 0.50; the independent-draw formula gives √{[[0.50(0.50)|100]]} = √{0.0025} = 0.05, and substituting N = 100,000 into the finite-population correction gives exact SE = 0.05√{[[99,900|99,999]]} ≈ 0.049975 (which rounds to 0.05 for the normal approximations below).'
    because: When sampling distinct voters without replacement from N = 100,000 voters, the exact standard error is √{[[p(1 − p)|n]]} · √{[[N − n|N − 1]]} = 0.05√{[[99,900|99,999]]} ≈ 0.049975, which is so close to 0.05 that 0.05 is used for the normal approximations.
  - do: 'Standardize the cutoff 0.55 without continuity correction: z = [[0.55 − 0.50|0.05]] = +1.0, giving the uncorrected normal upper-tail estimate P(p̂ > 0.55) ≈ 1 − 0.8413 = 0.1587 (about 16%). With continuity correction, each integer count k is represented on the continuous normal curve by the band [k − 0.5, k + 0.5], so 55.5 separates the band for 55 successes ([54.5, 55.5]) from the band for 56 successes ([55.5, 56.5]); because more than 55 successes means at least 56 (first attainable sample proportion 56/100 = 0.56), the continuous approximation starts at cutoff 55.5 successes (proportion-scale cutoff 0.555), giving z = [[0.555 − 0.50|0.05]] = +1.10 and upper-tail area 1 − 0.8643 = 0.1357.'
    because: The standard normal table gives left-tail area 0.8413 at z = 1.0 (leaving 0.1587 in the upper tail, matching the Empirical Rule's ~16%) and 0.8643 at z = 1.10 (leaving 0.1357), where 55.5 is the boundary between the continuity-correction bands for 55 and 56 successes so the full band for 56 and above is included while 55 is excluded.
  a: p̂ has mean 0.50 and exact without-replacement standard error SE = 0.05√{[[99,900|99,999]]} ≈ 0.049975 (well approximated by 0.05). Using the approximate normal model with mean 0.50 and SD 0.05, P(p̂ > 0.55) ≈ 0.1587 without continuity correction and P(p̂ > 0.55) ≈ 0.1357 with continuity correction.
  check: "0.05² = 0.0025 and 100 × 0.0025 = 0.25 = 0.50 × 0.50 confirms the unadjusted SE of 0.05, and multiplying by √{[[99,900|99,999]]} ≈ 0.99950 gives exact SE ≈ 0.049975. Using 0.05 without continuity correction, z = [[0.55 − 0.50|0.05]] = 1.0 gives upper-tail area 1 − 0.8413 = 0.1587; with continuity correction, starting at continuous cutoff 55.5 successes (proportion-scale cutoff 55.5/100 = 0.555, immediately below the first attainable sample proportion 56/100 = 0.56) gives z = [[0.555 − 0.50|0.05]] = 1.10 and upper-tail area 1 − 0.8643 = 0.1357."
```

## Flash cards

```quarry-flash
- id: statistics/inference-and-hypothesis-testing/sampling-distributions-and-central-limit-theorem/flash/clt-se-mean
  q: What is the standard error formula for a sample mean x̄?
  a: For independent draws, σ_{x̄} = [[σ|√{n}]] (estimated by [[s|√{n}]] when σ is unknown, using sample SD s with denominator n − 1). For simple random sampling without replacement from a population of size N (with population variance σ² using denominator N), σ_{x̄} = [[σ|√{n}]]√{[[N − n|N − 1]]}, while the estimated standard error using s (denominator n − 1) is [[s|√{n}]]√{[[N − n|N]]}.
- id: statistics/inference-and-hypothesis-testing/sampling-distributions-and-central-limit-theorem/flash/prop-conditions
  q: What two count guidelines support using an approximate normal model for the sampling distribution of p̂?
  a: np ≥ 10 and n(1 − p) ≥ 10 (requiring at least 10 expected successes and 10 expected failures keeps the discrete distribution of p̂ away from the 0 and 1 boundaries so it is not strongly skewed; when sampling without replacement from a finite population, also check the 10% condition to use the independent-draw standard error).
```
