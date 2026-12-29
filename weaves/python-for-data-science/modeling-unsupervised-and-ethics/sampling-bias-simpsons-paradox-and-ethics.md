---
id: "0ed6c4fb-9aa5-59b6-b446-5d7dc7c956a8"
slug: sampling-bias-simpsons-paradox-and-ethics
title: Sampling bias, paradox, and ethics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acm-dstf
    publisher: Association for Computing Machinery (ACM)
    title: Computing Competencies for Undergraduate Data Science Curricula (Data Ethics & Governance)
    url: https://dstf.acm.org/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: ucb-data100
    publisher: University of California, Berkeley
    title: 'UC Berkeley Data 100: Principles and Techniques of Data Science'
    url: https://ds100.org/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: adhikari-cit
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Sampling Bias and Causality'
    url: https://inferentialthinking.com/
    accessed: "2026-12-09"
    license: CC BY-NC 4.0
---

# Sampling bias, paradox, and ethics

## In plain words

**Responsible data science** audits who is missing from a dataset, checks whether confounding variables reverse pooled trends (**Simpson's paradox**), anchors bar charts at zero, and protects personal privacy against **re-identification** attacks. Even syntactically correct Python code can mislead when built on biased samples, truncated axes, or weakly anonymized personal records. [src:acm-dstf] [src:ucb-data100]

**Selection bias** occurs when the mechanism collecting records excludes part of the population systematically, as in **survivorship bias**, where restricting retention metrics to still-active accounts inflates cohort retention estimates while excluding dropped-out records can bias other outcomes in either direction. **Simpson's paradox** arises when a confounding subgroup variable (such as department difficulty or case severity) has unequal group sizes, causing Group B to have a higher rate than Group A inside *every* subgroup while Group A has a higher rate once pooled together. [src:adhikari-cit] [src:ucb-data100]

Visual integrity and privacy carry equal weight: bar charts encode quantity by bar length from the baseline, so cutting a bar chart's y-axis at `95%` exaggerates a small `1%` difference visually. For personal data, deleting names and emails alone does **not** anonymize a table: combining quasi-identifiers such as 5-digit ZIP code, birth date, and gender uniquely re-identifies a large share of individuals when linked to public voter or registry records. Collect minimal personal data, aggregate or apply privacy safeguards before sharing, and document dataset limitations alongside every model. [src:acm-dstf] [src:ucb-data100]

## Picture

```quarry-visual
caption: 'Illustrative Simpson''s paradox example: Group B exceeds Group A in both Routine and Complex tiers yet trails in the pooled All rate. [src:ucb-data100]'
alt: 'Illustrative grouped bar chart titled Example: Simpson''s paradox (%) showing synthetic rates for Routine (A 80 vs B 90), Complex (A 30 vs B 40), and pooled All (A 71.7 vs B 48.3). [src:ucb-data100]'
text: Unequal subgroup weights reverse the pooled comparison when Routine and Complex tiers are combined. [src:ucb-data100]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: Simpson''s paradox (%)'
      data:
        values:
        - tier: Routine
          grp: Group A
          rate: 80
        - tier: Routine
          grp: Group B
          rate: 90
        - tier: Complex
          grp: Group A
          rate: 30
        - tier: Complex
          grp: Group B
          rate: 40
        - tier: All
          grp: Group A
          rate: 71.7
        - tier: All
          grp: Group B
          rate: 48.3
      mark: bar
      encoding:
        x:
          field: tier
          type: nominal
          sort: null
          title: Subgroup
        "y":
          field: rate
          type: quantitative
          title: Success rate (%)
        color:
          field: grp
          type: nominal
        xOffset:
          field: grp
          type: nominal
  alt: 'Illustrative grouped bar chart titled Example: Simpson''s paradox (%) with synthetic rates: Routine has Group A 80 and Group B 90; Complex has Group A 30 and Group B 40; All has Group A 71.7 and Group B 48.3. [src:ucb-data100]'
```

![Illustrative grouped bar chart titled Example: Simpson's paradox (%) with synthetic rates: Routine has Group A 80 and Group B 90; Complex has Group A 30 and Group B 40; All has Group A 71.7 and Group B 48.3.](./assets/diagrams/sampling-bias-simpsons-paradox-and-ethics-picture-1.svg)

## Why it works

Every modeling pipeline inherits the sampling frame and historical labels of its input data. [src:acm-dstf] Stratifying rates by plausible confounders checks whether subgroup weights reverse a pooled comparison, and measuring quasi-identifier uniqueness quantifies linkage re-identification risk before publishing row-level tables. [src:ucb-data100] [src:acm-dstf]

## The rule

Audit who is absent from the sample (selection/survivorship bias), stratify rates by potential confounders to check for Simpson's paradox, anchor bar charts at zero, and treat combinations of quasi-identifiers (ZIP, birth date, rare traits) as identifying personal data. [src:acm-dstf] [src:ucb-data100]

## How to do it

1. Document the data-generating process before modeling: who entered the table, who was excluded or dropped out, and what proxies stand in for unmeasured outcomes. [src:acm-dstf]
2. Stratify key rates with `groupby(["confounder", "group"])` alongside pooled totals to test whether subgroup weights drive the headline gap. [src:ucb-data100]
3. Keep bar chart baselines at `0` (use line or dot plots with clear axis labels when zooming into narrow fluctuations around a high baseline). [src:ucb-data100]
4. Inspect minimum group size on quasi-identifier tuples (`df.groupby(["zip3", "birth_year", "dept"]).size().min()`) as a `k`-anonymity check before releasing microdata, and prefer aggregated tables over row-level exports. [src:acm-dstf]
5. Evaluate model error rates across demographic or operational subgroups (`false positive rate`, `false negative rate`) rather than reporting overall accuracy alone. [src:acm-dstf]

## Worked example

```quarry-example
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/check-simpsons-paradox
  title: Compute subgroup vs pooled rates in pandas to expose Simpson's paradox
  code: |-
    import pandas as pd

    df = pd.DataFrame([
        {"tier": "Routine", "grp": "A", "ok": 80, "n": 100},
        {"tier": "Routine", "grp": "B", "ok": 18, "n": 20},
        {"tier": "Complex", "grp": "A", "ok": 6, "n": 20},
        {"tier": "Complex", "grp": "B", "ok": 40, "n": 100},
    ])
    df["rate_pct"] = (100 * df["ok"] / df["n"]).round(1)
    pooled = df.groupby("grp")[["ok", "n"]].sum()
    pooled["rate_pct"] = (100 * pooled["ok"] / pooled["n"]).round(1)
    print("subgroups:", df[["tier", "grp", "rate_pct"]].to_dict("records"))
    print("pooled:", pooled["rate_pct"].to_dict())
  stdin: ""
  output: |
    subgroups: [{'tier': 'Routine', 'grp': 'A', 'rate_pct': 80.0}, {'tier': 'Routine', 'grp': 'B', 'rate_pct': 90.0}, {'tier': 'Complex', 'grp': 'A', 'rate_pct': 30.0}, {'tier': 'Complex', 'grp': 'B', 'rate_pct': 40.0}]
    pooled: {'A': 71.7, 'B': 48.3}
  text: Group B beats Group A by 10 percentage points in both `Routine` (90% vs 80%) and `Complex` (40% vs 30%), yet because 100 of Group B's 120 cases landed in `Complex` while 100 of Group A's 120 landed in `Routine`, the pooled rate flips sharply to A (71.7% vs 48.3%). [src:ucb-data100] [src:adhikari-cit]
```

## Trace

```quarry-trace
caption: Match four ethical and statistical pitfalls to their diagnostic check [src:acm-dstf] [src:ucb-data100]
columns:
- Pitfall
- How it misleads
- Concrete safeguard
rows:
- cells:
  - Survivorship bias
  - Analyzes only surviving users/firms, ignoring dropouts
  - Include churned/failed cohorts in denominator
  text: Restricting retention to users still active inflates the cohort retention estimate, while excluding dropped-out records can bias other outcomes in either direction. [src:adhikari-cit]
- cells:
  - Simpson's paradox
  - Pooled average reverses every subgroup's ranking
  - Stratify by confounders and inspect subgroup weights
  text: Use causal context to decide whether stratified or pooled rates answer the question. [src:ucb-data100]
- cells:
  - Truncated bar y-axis
  - Visually exaggerates small gaps (for example, starting an axis at 94% stretches a 2-point gap) [src:ucb-data100]
  - Start bar lengths at 0; label scales prominently [src:ucb-data100]
  text: Readers judge bar chart magnitudes by bar height ratio from a zero baseline, so start bar lengths at 0 and avoid truncating the y-axis, which distorts visual proportions. [src:ucb-data100]
- cells:
  - Linkage re-identification
  - Quasi-identifiers match stripped rows back to real people
  - Minimize PII, coarsen/aggregate, check `k`-anonymity
  text: Dropping `name` and `email` can leave people identifiable through the remaining fields, which should be assessed for linkage risk. [src:acm-dstf]
```

## The trap

Removing direct identifiers (`name`, `email`, `ssn`) and publishing row-level data as 'anonymized' is one of the most frequent real-world data privacy failures: joining 5-digit ZIP code, date of birth, and gender against public records can uniquely pinpoint individuals. Equally deceptive: reporting one pooled conversion rate or accuracy metric without checking subgroup breakdowns hides both Simpson's paradox and disparate subgroup error rates. [src:acm-dstf] [src:ucb-data100]

## Quick checks

```quarry-quick
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/qc-simpsons-cause
  q: Clinic B has a higher recovery rate than Clinic A for mild cases AND for severe cases, yet Clinic A has a higher overall recovery rate. What explains this?
  a: 'Simpson''s paradox: the two clinics have different mixes of mild and severe cases, and the weights used to pool mild and severe cases reverse the ranking.'
  why: Unequal subgroup mix weights across a confounder can reverse a pooled average even when one clinic has a higher rate within every subgroup (for example, when severe cases have lower recovery rates and Clinic B treats a larger share of them).
  cite: ucb-data100
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/qc-reidentification
  q: A hospital strips patient names and phone numbers from a table before publishing it, keeping full birth date, 5-digit ZIP code, and sex. Is this table anonymous?
  a: No; those three quasi-identifiers together uniquely identify a large fraction of people and allow re-identification by linking against public voter or directory records.
  why: Privacy protection requires data minimization, coarsening/aggregation, or formal privacy safeguards rather than dropping names alone.
  cite: acm-dstf
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/qc-survivorship
  q: An analyst surveys only customers who stayed subscribed for 12 months and concludes average onboarding satisfaction is 4.8/5. Which bias affects this conclusion?
  a: 'Survivorship bias (a form of selection bias): customers who canceled during months 1 to 11 are missing from the sample, so the average reflects only 12-month survivors rather than all onboarded customers.'
  why: Measuring only survivors excludes the responses of customers who canceled, whose onboarding experience is unobserved and may differ substantially from survivors.
  cite: adhikari-cit
```
