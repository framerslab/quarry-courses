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
  - id: ucb-data100
    publisher: University of California, Berkeley
    title: 'Data 100: Principles and Techniques of Data Science, course notes: Sampling'
    url: https://ds100.org/course-notes/sampling/
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sep-simpson
    publisher: Stanford Encyclopedia of Philosophy
    title: Simpson's Paradox (Jan Sprenger and Naftali Weinberger)
    url: https://plato.stanford.edu/entries/paradox-simpson/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: wilke-ink
    publisher: Claus O. Wilke
    title: 'Fundamentals of Data Visualization: 17 The principle of proportional ink'
    url: https://clauswilke.com/dataviz/proportional-ink.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: wilke-amounts
    publisher: Claus O. Wilke
    title: 'Fundamentals of Data Visualization: 6 Visualizing amounts'
    url: https://clauswilke.com/dataviz/visualizing-amounts.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 4.0
  - id: mdsr-ethics
    publisher: Benjamin S. Baumer, Daniel T. Kaplan and Nicholas J. Horton
    title: 'Modern Data Science with R (2e): 8 Data science ethics'
    url: https://mdsr-book.github.io/mdsr2e/ch-ethics.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: nist-8053
    publisher: National Institute of Standards and Technology (NIST)
    title: 'NISTIR 8053: De-Identification of Personal Information'
    url: https://nvlpubs.nist.gov/nistpubs/ir/2015/NIST.IR.8053.pdf
    accessed: "2026-12-24"
    license: Public information (NIST)
  - id: nist-800-122
    publisher: National Institute of Standards and Technology (NIST)
    title: 'SP 800-122: Guide to Protecting the Confidentiality of Personally Identifiable Information (PII)'
    url: https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-122.pdf
    accessed: "2026-12-25"
    license: Public information (NIST)
  - id: sweeney-kanonymity
    publisher: Latanya Sweeney
    title: 'k-anonymity: a model for protecting privacy'
    url: https://dataprivacylab.org/dataprivacy/projects/kanonymity/kanonymity.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: catalog-selection-bias
    publisher: Catalogue of Bias Collaboration
    title: 'Catalog of Bias: Selection bias'
    url: https://catalogofbias.org/biases/selection-bias/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mit-60002
    publisher: Massachusetts Institute of Technology
    title: 'MIT OCW 6.0002, Lecture 14: Classification and Statistical Sins'
    url: https://ocw.mit.edu/courses/6-0002-introduction-to-computational-thinking-and-data-science-fall-2016/b9d60f4ecb325e4648f9cf0379419338_MIT6_0002F16_lec14.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: metricgate-retention
    publisher: MetricGate
    title: Retention Curves in Product Analytics
    url: https://metricgate.com/blogs/retention-curves-product-analytics/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: fairml-intro
    publisher: Solon Barocas, Moritz Hardt and Arvind Narayanan
    title: 'Fairness and Machine Learning: Introduction'
    url: https://fairmlbook.org/introduction.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: learningds-scope
    publisher: Sam Lau, Joey Gonzalez and Deb Nolan
    title: 'Learning Data Science: 2.2. Target Population, Access Frame, and Sample'
    url: https://learningds.org/ch/02/data_scope_construct.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 4.0
  - id: gebru-datasheets
    publisher: Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III and Kate Crawford
    title: Datasheets for Datasets
    url: https://arxiv.org/pdf/1803.09010
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: mitchell-model-cards
    publisher: Margaret Mitchell, Simone Wu, Andrew Zaldivar, Parker Barnes, Lucy Vasserman, Ben Hutchinson, Elena Spitzer, Inioluwa Deborah Raji and Timnit Gebru
    title: Model Cards for Model Reporting
    url: https://arxiv.org/pdf/1810.03993
    accessed: "2026-12-25"
    license: arXiv perpetual non-exclusive license
---

# Sampling bias, paradox, and ethics

## In plain words

**Responsible data science** audits who is missing from a dataset, checks whether confounding variables reverse pooled trends (**Simpson's paradox**), anchors bar charts at zero, and protects personal privacy against **re-identification** attacks. [src:mdsr-ethics] [src:sep-simpson] [src:wilke-ink] Even syntactically correct Python code can mislead when built on biased samples, truncated axes, or weakly anonymized personal records. [src:ucb-data100] [src:wilke-ink] [src:nist-8053]

**Selection bias** occurs when the mechanism collecting records excludes part of the population systematically, [src:ucb-data100] as in **survivorship bias**, where restricting retention metrics to still-active accounts inflates cohort retention estimates while excluding dropped-out records can bias other outcomes in either direction. [src:mit-60002] [src:metricgate-retention] [src:catalog-selection-bias] **Simpson's paradox** arises when two groups are spread unevenly across a confounding subgroup variable (such as how selective a department is): Group B can then have a higher rate than Group A inside *every* subgroup while Group A has a higher rate once pooled together. [src:sep-simpson]

Visual integrity and privacy carry equal weight: bar charts encode quantity by bar length from the baseline, so cutting a bar chart's y-axis at `95%` exaggerates a small `1%` difference visually. [src:wilke-ink] For personal data, deleting names and emails alone does **not** anonymize a table: quasi-identifiers such as 5-digit ZIP code, birth date, and gender can together describe one person only, and a public voter or registry record with the same values then gives the name. A study of 1990 census data estimated that this combination was likely unique for 87% of the United States population. [src:nist-8053] [src:sweeney-kanonymity] Collect minimal personal data, aggregate or apply privacy safeguards before sharing, and document dataset limitations alongside every model. [src:nist-800-122] [src:nist-8053] [src:mitchell-model-cards]

## Picture

```quarry-visual
caption: 'Illustrative Simpson''s paradox example: Group B exceeds Group A in both Routine and Complex tiers yet trails in the pooled All rate.'
alt: 'Illustrative grouped bar chart titled Example: Simpson''s paradox (%) showing synthetic rates for Routine (A 80 vs B 90), Complex (A 30 vs B 40), and pooled All (A 71.7 vs B 48.3).'
text: Unequal subgroup weights reverse the pooled comparison when Routine and Complex tiers are combined. [src:sep-simpson]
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
  alt: 'Illustrative grouped bar chart titled Example: Simpson''s paradox (%) with synthetic rates: Routine has Group A 80 and Group B 90; Complex has Group A 30 and Group B 40; All has Group A 71.7 and Group B 48.3.'
```

![Illustrative grouped bar chart titled Example: Simpson's paradox (%) with synthetic rates: Routine has Group A 80 and Group B 90; Complex has Group A 30 and Group B 40; All has Group A 71.7 and Group B 48.3.](./assets/diagrams/sampling-bias-simpsons-paradox-and-ethics-picture-1.svg)

## Why it works

Every modeling pipeline inherits the sampling frame of its input data, and a supervised one inherits its historical labels too. [src:fairml-intro] [src:ucb-data100] Stratifying rates by plausible confounders checks whether subgroup weights reverse a pooled comparison, [src:sep-simpson] and measuring quasi-identifier uniqueness quantifies linkage re-identification risk before publishing row-level tables. [src:sweeney-kanonymity] [src:nist-8053]

## The rule

Ask who is missing from the sample, including those who dropped out. [src:ucb-data100] [src:mit-60002] Compare rates inside the subgroups of likely confounders as well as pooled. [src:sep-simpson] Start bar charts at zero. [src:wilke-ink] Treat combinations of quasi-identifiers, such as ZIP code and birth date, as identifying personal data. [src:nist-8053] [src:mdsr-ethics]

## How to do it

1. Document the data-generating process before modeling: who entered the table, who was excluded or dropped out, and what proxies stand in for unmeasured outcomes. [src:learningds-scope] [src:gebru-datasheets] [src:fairml-intro]
2. Stratify key rates with `groupby(["confounder", "group"])` alongside pooled totals to test whether subgroup weights drive the headline gap. [src:sep-simpson]
3. Keep bar chart baselines at `0` (use a dot plot with clear axis labels when zooming into narrow fluctuations around a high baseline). [src:wilke-ink] [src:wilke-amounts]
4. Inspect minimum group size on quasi-identifier tuples (`df.groupby(["zip3", "birth_year", "dept"], dropna=False, observed=True).size().min()`) as a `k`-anonymity check before releasing microdata, on a table with one row per person. `dropna=False` counts rows with a missing value too, and a minimum of 1 means that some row is unique. Drop or coarsen fields until the minimum is high enough, and prefer aggregated tables over row-level exports. [src:nist-8053]
5. Evaluate model error rates across demographic or operational subgroups (`false positive rate`, `false negative rate`) rather than reporting overall accuracy alone. [src:mitchell-model-cards]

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
  text: Group B beats Group A by 10 percentage points in both `Routine` (90% vs 80%) and `Complex` (40% vs 30%), yet because 100 of Group B's 120 cases landed in `Complex` while 100 of Group A's 120 landed in `Routine`, the pooled rate flips sharply to A (71.7% vs 48.3%).
```

## Trace

```quarry-trace
caption: Match four ethical and statistical pitfalls to their diagnostic check
columns:
- Pitfall
- How it misleads
- Concrete safeguard
rows:
- cells:
  - Survivorship bias
  - Analyzes only surviving users/firms, ignoring dropouts
  - Include churned/failed cohorts in denominator
  text: 'For retention, divide by the original cohort: everyone who started, including those who left. [src:metricgate-retention] [src:catalog-selection-bias]'
- cells:
  - Simpson's paradox
  - Pooled average reverses every subgroup's ranking
  - Stratify by confounders and inspect subgroup weights
  text: Use causal context to decide whether stratified or pooled rates answer the question. [src:sep-simpson]
- cells:
  - Truncated bar y-axis
  - Visually exaggerates small gaps (for example, starting an axis at 94% stretches a 2-point gap) [src:wilke-ink]
  - Start bar lengths at 0; [src:wilke-ink] label scales prominently
  text: Readers compare the lengths of the bars, and lengths are in the same ratio as the values only when they start at 0. [src:wilke-ink]
- cells:
  - Linkage re-identification
  - Quasi-identifiers match stripped rows back to real people
  - Minimize PII, coarsen/aggregate, check `k`-anonymity
  text: Dropping `name` and `email` can leave people identifiable through the remaining fields, which should be assessed for linkage risk. [src:nist-8053]
```

## The trap

Removing direct identifiers (`name`, `email`, `ssn`) and publishing row-level data as 'anonymized' is a common practice that often fails: joining 5-digit ZIP code, date of birth, and gender against public records can uniquely pinpoint individuals. [src:sweeney-kanonymity] [src:nist-8053] Equally deceptive: reporting one pooled conversion rate or accuracy metric without checking subgroup breakdowns hides both Simpson's paradox and disparate subgroup error rates. [src:sep-simpson] [src:mitchell-model-cards]

## Quick checks

```quarry-quick
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/qc-simpsons-cause
  q: Clinic B has a higher recovery rate than Clinic A for mild cases AND for severe cases, yet Clinic A has a higher overall recovery rate. What explains this?
  a: 'Simpson''s paradox: the two clinics have different mixes of mild and severe cases, and the weights used to pool mild and severe cases reverse the ranking.'
  why: Unequal subgroup mix weights across a confounder can reverse a pooled average even when one clinic has a higher rate within every subgroup (for example, when severe cases have lower recovery rates and Clinic B treats a larger share of them).
  cite: sep-simpson
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/qc-reidentification
  q: A hospital strips patient names and phone numbers from a table before publishing it, keeping full birth date, 5-digit ZIP code, and sex. Is this table anonymous?
  a: No; those three quasi-identifiers can together be unique to one patient, and a public voter or directory record with the same values then reveals the name.
  why: Privacy protection requires data minimization, coarsening/aggregation, or formal privacy safeguards rather than dropping names alone.
  cite: nist-8053
- id: python-for-data-science/modeling-unsupervised-and-ethics/sampling-bias-simpsons-paradox-and-ethics/qc-survivorship
  q: An analyst surveys only customers who stayed subscribed for 12 months and concludes average onboarding satisfaction is 4.8/5. Which bias affects this conclusion?
  a: 'Survivorship bias (a form of selection bias): customers who canceled during months 1 to 11 are missing from the sample, so the average reflects only 12-month survivors rather than all onboarded customers.'
  why: Measuring only survivors excludes the responses of customers who canceled, whose onboarding experience is unobserved and may differ substantially from survivors.
  cite: mit-60002
```
