---
id: "2cdadb8b-a746-59aa-a4b8-e1f9f35adcf9"
slug: conditional-probability-and-bayes-theorem
title: Conditional probability and Bayes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/probability-and-random-variables/conditional-probability-and-bayes-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Conditional probability and Bayes

## In plain words

**Conditional probability** P(A | B) measures the chance of A after you already know B happened, shrinking the universe of possibilities down to B alone. **Bayes' Theorem** reverses the direction of conditioning: combining a test's detection rate with the fault's prevalence (base rate) and false-positive rate tells you how likely a real fault is given an alert. Think of a hypothetical smoke alarm that rings on 90% of real fires and false-alarms on 5% of all non-fire days: whenever the daily fire base rate is below [[1|19]] (about 5.26%), false alarms outnumber alarms triggered by real fires.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Pack state
  - Pos alert
  - Neg alert
  rows:
  - - Faulty (2%)
    - "90% (0.018)"
    - "10% (0.002)"
  - - Sound (98%)
    - "5% (0.049)"
    - "95% (0.931)"
  focus: []
caption: 'Conditional alert rates by pack state: faulty packs (2%) trigger Pos at 90% (joint 0.018) and Neg at 10% (joint 0.002), while sound packs (98%) trigger Pos at 5% (joint 0.049) and Neg at 95% (joint 0.931).'
```

![Values compared in marked rows](./assets/diagrams/conditional-probability-and-bayes-theorem-picture-1.svg)

## Why it works

Once an event B with P(B) > 0 is known, outcomes outside B are excluded and the remaining probabilities inside B rescale to sum to 1, giving P(A | B) = [[P(A ∩ B)|P(B)]]. Multiplying both sides gives P(A ∩ B) = P(B) · P(A | B) when P(B) > 0, and symmetrically P(A ∩ B) = P(A) · P(B | A) when P(A) > 0. When both P(A) > 0 and P(B) > 0, equating those two forms of P(A ∩ B) derives Bayes' Theorem, while the Law of Total Probability computes the denominator P(B) by adding every branch that ends in B.

## The rule

For P(B) > 0: P(A | B) = [[P(A ∩ B)|P(B)]]. For P(A) > 0: P(A ∩ B) = P(A) · P(B | A). **Bayes' Theorem** (for P(B) > 0, P(A) > 0, and P(A^{c}) > 0): P(A | B) = [[P(B &#124; A) · P(A)|P(B &#124; A) · P(A) + P(B &#124; A^{c}) · P(A^{c})]].

## How to do it

1. Write out the given probabilities clearly with vertical bars: separate the prior P(A) from the likelihood P(B | A) and false-alarm rate P(B | A^{c}).
2. Draw a two-stage probability tree (or imagine 1,000 cases): first branch by the hidden state A vs A^{c}, then branch by the observed evidence B vs B^{c}.
3. Multiply along each path to find the joint probabilities P(A ∩ B) and P(A^{c} ∩ B).
4. Add all paths ending in the observed evidence B to obtain the total probability P(B).
5. Divide the target path P(A ∩ B) by the total evidence probability P(B) to get the posterior P(A | B).

## Worked example

```quarry-example
id: statistics/probability-and-random-variables/conditional-probability-and-bayes-theorem/example
title: Updating a rare battery-fault test with Bayes' Theorem
q: In a warehouse, 2% of battery packs have a hidden cell fault (F). A diagnostic scanner flags 90% of faulty packs (P(+ | F) = 0.90) and falsely flags 5% of sound packs (P(+ | F^{c}) = 0.05). If a randomly tested pack triggers a positive alert (+), find P(F | +).
steps:
- do: 'List the branch probabilities: P(F) = 0.02, P(F^{c}) = 0.98, P(+ | F) = 0.90, P(+ | F^{c}) = 0.05.'
  because: Faulty and sound packs are complements, summing to 1.
- do: 'Compute both positive-alert paths: true positives P(F ∩ +) = 0.02 × 0.90 = 0.018; false positives P(F^{c} ∩ +) = 0.98 × 0.05 = 0.049.'
  because: The general multiplication rule multiplies each state's prior by its conditional alert rate.
- do: 'Sum both paths for total positive alerts: P(+) = 0.018 + 0.049 = 0.067.'
  because: The Law of Total Probability adds all disjoint ways to see a positive alert.
- do: 'Divide true positives by all positives: P(F | +) = [[0.018|0.067]] = [[18|67]] ≈ 0.269 (26.9%).'
  because: Conditioning on '+' restricts the sample space to the 6.7% of packs that triggered the alert.
a: P(F | +) = [[18|67]] ≈ 0.269 (26.9%).
check: In a hypothetical cohort of 1,000 packs matching these exact rates, 20 would be faulty (18 flagged) and 980 sound (49 falsely flagged), giving 18 + 49 = 67 total alerts and [[18|67]] ≈ 26.9% truly faulty.
```

## The trap

Two distinct mistakes often distort conditional probability: transposing the conditional (swapping P(A | B) with P(B | A); the prosecutor's fallacy is a well-known example that confuses P(evidence | innocent) with P(innocent | evidence), or P(evidence | guilty) with P(guilty | evidence)) and base-rate neglect (ignoring how common an event is in the population). A 90% detection rate P(+ | F) = 0.90 is not the same as P(F | +): with fault prevalence p, detection rate s, and false-positive rate f, false alerts outnumber true alerts exactly when (1 − p)f > ps. When p is small enough relative to f (for example, p = 0.005, s = 0.90, and f = 0.05), false alerts outnumber true alerts and pull P(F | +) well below 90%.

## Other ways to see it

```quarry-ways
- label: As a hypothetical cohort of 1,000 cases
  text: 'Translate probabilities into model-implied counts in a hypothetical cohort of 1,000 packs matching the stated rates so every step becomes whole-number arithmetic: 20 faulty would yield 18 alerts and 980 sound would yield 49 false alerts, so 18 of 67 alerts would be genuine.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "1,000 packs"
        - "20 faulty"
      - - True alerts
        - "18 of 20"
      - - False alerts
        - "49 of 980"
      - - Share faulty
        - "18 ÷ 67 ≈ 26.9%"
    caption: Natural frequencies out of 1,000 show Bayes' Theorem as whole-number ratios.
- label: Why base rates dominate rare-event screens
  text: In a hypothetical cohort of 1,000 battery packs matching these exact rates, 98% (980) are sound and 2% (20) are faulty; a 5% false-alarm rate applied to the 980 sound packs creates 49 false alarms, outnumbering the 18 true alarms produced by a 90% detection rate on the 20 faulty packs.
- label: Updating twice with a conditionally independent second test
  text: Today's posterior becomes tomorrow's prior. Suppose a second scan is conditionally independent of the first given the pack's status, meaning that within faulty packs the second scan still triggers at 0.90 regardless of the first result, and within sound packs it still triggers at 0.05. Starting from the updated probabilities after one positive scan, P(F | +_{1}) = [[18|67]] and P(F^{c} | +_{1}) = [[49|67]] (replacing the original priors P(F) = 0.02 and P(F^{c}) = 0.98), the faulty-positive path is [[18|67]] × 0.90 = [[16.2|67]] and the sound-positive path is [[49|67]] × 0.05 = [[2.45|67]]; dividing gives P(F | +_{1}, +_{2}) = [[16.2|16.2 + 2.45]] = [[16.2|18.65]] = [[324|373]] ≈ 86.9%.
```

## Common mistakes

```quarry-counter
- wrong: Since P(+ | F) = 0.90, a pack that tests positive has a 90% probability of being faulty.
  why: 'That swaps the condition: 0.90 is P(+ | F), ignoring the 2% base rate and 5% false alarms among 98% healthy packs.'
  right: 'Compute P(F | +) via Bayes'' Theorem: [[0.018|0.018 + 0.049]] ≈ 26.9%.'
- wrong: P(A | B) + P(B | A) must equal 1.
  why: P(A | B) and P(B | A) condition on different events and have no fixed sum; instead, P(A | B) + P(A^{c} | B) = 1.
  right: 'Complements inside the SAME condition sum to 1: P(F | +) + P(F^{c} | +) = 1.'
```

## Tips

- Whenever Bayes feels algebraic, pick a concrete cohort size that turns the given rates into whole-number counts (often 1,000 or 10,000, or a larger power of 10 when rates have more decimal places) and fill in the four counts, or work directly with the probabilities.
- Always verify that the two terms in the denominator of Bayes' Theorem include the numerator as one of its pieces.

## Reminders

```quarry-remind
- skill: Conditional distributions in two-way tables
  text: In Exploring data and study design, the conditional E-book share among Youth divided the joint cell (35) by the Youth row total (80); conditional probability uses that same restriction rule.
- skill: Probability multiplication rule
  text: For dependent stages with P(A) > 0, multiply P(A) by P(B | A), never by unconditional P(B); if P(A) = 0, then P(A ∩ B) = 0 directly.
```

## Practice ladder

```quarry-ladder
- id: statistics/probability-and-random-variables/conditional-probability-and-bayes-theorem/ladder/rung-1-shipping-table
  title: 'Rung 1: reading conditional probabilities both ways from a table'
  q: Of 200 parcels, 80 went Express (72 on-time, 8 late) and 120 went Standard (96 on-time, 24 late). Find P(On-time | Express) and P(Express | Late).
  steps:
  - do: 'Restrict to the 80 Express parcels: P(On-time | Express) = [[72|80]] = 0.90.'
    because: Express is the given condition, so 80 is the denominator.
  - do: 'Find total late parcels (8 + 24 = 32) and restrict to them: P(Express | Late) = [[8|32]] = 0.25.'
    because: Late is now the given condition, so 32 is the denominator.
  a: P(On-time | Express) = 0.90 (90%); P(Express | Late) = 0.25 (25%).
  check: 'Check both answers: 0.90 × 80 = 72 on-time Express parcels, and P(Standard | Late) = [[24|32]] = 0.75 so P(Express | Late) + P(Standard | Late) = 0.25 + 0.75 = 1 (and by Bayes, ([[8|80]])([[80|200]]) ÷ [[32|200]] = 0.25).'
- id: statistics/probability-and-random-variables/conditional-probability-and-bayes-theorem/ladder/rung-2-two-suppliers
  title: 'Rung 2: tracing a defective sensor back to its supplier'
  q: Supplier A provides 60% of a plant's sensors (2% defective) and Supplier B provides 40% (5% defective). First, find the overall defect rate P(D) for a randomly chosen sensor. Then, given that a randomly chosen sensor is defective (D), find P(B | D).
  steps:
  - do: 'Multiply along both defective branches: P(A ∩ D) = 0.60 × 0.02 = 0.012; P(B ∩ D) = 0.40 × 0.05 = 0.020.'
    because: Each supplier's share multiplies by its own defect rate.
  - do: 'Add both branches for total defect rate: P(D) = 0.012 + 0.020 = 0.032.'
    because: Every defective sensor comes from either Supplier A or Supplier B.
  - do: 'Apply Bayes'' Theorem: P(B | D) = [[0.020|0.032]] = [[20|32]] = [[5|8]] = 0.625 (62.5%).'
    because: Divide Supplier B's defective share by all defective sensors.
  a: P(D) = 0.032 (3.2%); P(B | D) = 0.625 (62.5%).
  check: 'Out of 1,000 sensors: 600 from A give 12 defects, 400 from B give 20 defects; 20 of 32 defects are from B, and [[20|32]] = 62.5%.'
```

## Flash cards

```quarry-flash
- id: statistics/probability-and-random-variables/conditional-probability-and-bayes-theorem/flash/conditional-formula
  q: How is P(A | B) defined in terms of P(A ∩ B) and P(B)?
  a: P(A | B) = [[P(A ∩ B)|P(B)]], provided P(B) > 0.
- id: statistics/probability-and-random-variables/conditional-probability-and-bayes-theorem/flash/base-rate
  q: Why can a highly accurate screening test produce mostly false positives?
  a: A low base rate does not by itself force most positive results to be false. For prevalence p (with 0 < p < 1), detection rate s, and false-positive rate f, false positives outnumber true positives exactly when (1 − p)f > ps, equivalently f > ps/(1 − p). When p is very small, 1 − p is close to 1, so any false-positive rate exceeding that threshold lets the large negative majority generate more false positives than the small positive group generates true positives.
```
