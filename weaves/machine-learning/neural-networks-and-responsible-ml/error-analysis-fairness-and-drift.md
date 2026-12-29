---
id: df0eba96-87bd-5789-b389-12b115fda979
slug: error-analysis-fairness-and-drift
title: Error analysis, drift, and SHAP
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acm-cs2023
    publisher: ACM / IEEE Computer Society
    title: CS2023 Artificial Intelligence and Machine Learning Knowledge Area
    url: https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm
    accessed: "2026-12-09"
    license: All rights reserved
  - id: google-mlcc
    publisher: Google Developers
    title: 'Google Machine Learning Crash Course: Fairness and Production ML'
    url: https://developers.google.com/machine-learning/crash-course
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: fastai
    publisher: fast.ai
    title: 'Practical Deep Learning for Coders: Data Ethics and Error Analysis'
    url: https://course.fast.ai/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: sklearn-cal
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Probability Calibration'
    url: https://scikit-learn.org/stable/modules/calibration.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-perm
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Permutation Feature Importance'
    url: https://scikit-learn.org/stable/modules/permutation_importance.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: lundberg-shap
    publisher: NeurIPS / arXiv
    title: 'Lundberg & Lee (2017): A Unified Approach to Interpreting Model Predictions (SHAP)'
    url: https://arxiv.org/abs/1705.07874
    accessed: "2026-12-10"
    license: All rights reserved
---

# Error analysis, drift, and SHAP

## In plain words

An aggregate test score is only one summary of model behavior. Systematic **error analysis** inspects the model's worst validation mistakes and breaks metrics down by **subgroup slices** (region, device, demographic group, rare categories) to locate slice-level error gaps. **Learning curves** plot training and validation scores as training sample size increases, showing how the train-validation gap changes with more rows. [src:fastai] [src:google-mlcc]

For models that output probabilities, **probability calibration** is checked with reliability diagrams (or the calibration component of the Brier decomposition), while overall **Brier score** `(1/n) ∑ (p_i − y_i)²` measures probabilistic accuracy (reflecting calibration, resolution, and outcome uncertainty). When predicted probabilities are miscalibrated (common in SVMs, Naive Bayes, and deep nets), post-hoc **Platt scaling** or **isotonic regression** is fitted strictly on a held-out calibration split (or held-out validation folds inside `CalibratedClassifierCV`). To inspect feature contributions, **permutation importance** measures how much held-out validation score drops when one feature column is shuffled; computing it on held-out data is essential because an overfitted model can rely on pure noise columns during training, making noisy features appear important on training data while having zero or negative impact on unseen validation rows. **SHAP values** compute game-theoretic local feature attributions summing to each row's prediction. [src:sklearn-cal] [src:sklearn-perm] [src:lundberg-shap]

Once deployed, models face **dataset shift**: under **covariate shift**, the input distribution `P(X)` changes while `P(Y | X)` stays stable; under **concept drift**, the input-to-label relationship `P(Y | X)` changes over time. Production monitoring tracks incoming feature distributions, missing-rate spikes, and delayed outcome metrics, while auditing **fairness metrics** such as **demographic parity** (equal positive selection rates) and **equalized odds** (equal TPR and FPR across groups), recognizing that when base rates differ across groups, different fairness definitions mathematically conflict and require explicit domain judgment. [src:acm-cs2023] [src:google-mlcc]

## Picture

```quarry-visual
caption: In this learning curve, the train-validation accuracy gap narrows steadily from 32 to 3 percentage points between 100 and 1,000 rows. [src:google-mlcc]
alt: 'A two-series line chart of accuracy (%) against training size from 100 to 1000 rows: Train accuracy eases from 98% down to 91%, while Validation accuracy rises from 66% to 88%, narrowing the gap from 32 to 3 percentage points. [src:google-mlcc]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Learning curve by training size
      data:
        values:
        - "n": 100
          acc: 98
          split: Train
        - "n": 250
          acc: 96
          split: Train
        - "n": 500
          acc: 94
          split: Train
        - "n": 750
          acc: 92
          split: Train
        - "n": 1000
          acc: 91
          split: Train
        - "n": 100
          acc: 66
          split: Validation
        - "n": 250
          acc: 76
          split: Validation
        - "n": 500
          acc: 83
          split: Validation
        - "n": 750
          acc: 86
          split: Validation
        - "n": 1000
          acc: 88
          split: Validation
      mark: line
      encoding:
        x:
          field: "n"
          type: quantitative
          title: Training samples
        "y":
          field: acc
          type: quantitative
          title: Accuracy (%)
        color:
          field: split
          type: nominal
  alt: 'A two-series line chart of accuracy (%) against training size from 100 to 1000 rows: Train accuracy eases from 98% down to 91%, while Validation accuracy rises from 66% to 88%, narrowing the gap from 32 to 3 percentage points. [src:google-mlcc]'
```

![A two-series line chart of accuracy (%) against training size from 100 to 1000 rows: Train accuracy eases from 98% down to 91%, while Validation accuracy rises from 66% to 88%, narrowing the gap from 32 to 3 percentage points.](./assets/diagrams/error-analysis-fairness-and-drift-picture-1.svg)

## Why it works

Many ML failures happen after notebook training succeeds, including schema changes, miscalibrated risk scores, disparate subgroup error rates, and stale post-shift models. [src:acm-cs2023] Auditing slices, calibration, feature attributions, and drift records how a model behaves across subgroups and over time. [src:google-mlcc]

## The rule

Before shipping a model, audit subgroup slice metrics, assess probability calibration (for probabilistic models) with reliability curves or the calibration component of the Brier decomposition, inspect feature contributions via held-out permutation importance or SHAP, and set monitoring for input covariate shift and delayed-label performance changes. [src:acm-cs2023] [src:sklearn-cal] [src:lundberg-shap]

## How to do it

1. Review 30 to 50 highest-loss validation errors manually and categorize root causes (bad labels, missing features, specific slices). [src:fastai]
2. For probabilistic models, assess calibration with `CalibrationDisplay` (and overall probabilistic accuracy with `brier_score_loss`); fit `CalibratedClassifierCV` using cross-validation validation folds or a dedicated held-out calibration split so calibration never fits on rows used to train the base estimator. [src:sklearn-cal]
3. Compute `permutation_importance` on held-out validation data (and SHAP for per-row attributions) to inspect which features drive predictions and flag candidate proxy features for review. [src:sklearn-perm] [src:lundberg-shap]
4. Evaluate selection rate, TPR, and FPR separately across sensitive or high-stakes subgroups to surface disparate error rates before launch. [src:acm-cs2023]
5. Track live feature distributions, missing-value rates, and rolling ground-truth outcomes to monitor covariate shift and concept drift. [src:google-mlcc]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/brier-and-fairness-slice-audit
  title: Compute Brier scores and compare demographic parity vs equalized odds across slices
  code: |-
    import numpy as np

    y = np.array([1, 0, 1, 0])
    p_cal = np.array([0.8, 0.2, 0.8, 0.2])
    p_over = np.array([0.9, 0.9, 0.9, 0.1])
    print(f"Brier calibrated={np.mean((p_cal - y)**2):.3f} vs overconfident={np.mean((p_over - y)**2):.3f}")

    # Subgroup fairness audit: equal TPR and FPR, different base rates (50% vs 25%)
    groups = {
        "Group A": {"tp": 40, "fp": 10, "fn": 10, "tn": 40},
        "Group B": {"tp": 20, "fp": 15, "fn": 5, "tn": 60},
    }
    for name, c in groups.items():
        total = c["tp"] + c["fp"] + c["fn"] + c["tn"]
        sel_rate = (c["tp"] + c["fp"]) / total
        tpr = c["tp"] / (c["tp"] + c["fn"])
        fpr = c["fp"] / (c["fp"] + c["tn"])
        print(f"{name}: select={sel_rate:.2f}, TPR={tpr:.2f}, FPR={fpr:.2f}")
  stdin: ""
  output: |
    Brier calibrated=0.040 vs overconfident=0.210
    Group A: select=0.50, TPR=0.80, FPR=0.20
    Group B: select=0.35, TPR=0.80, FPR=0.20
  text: One confident error raises the overall Brier score over 5× from `0.040` to `0.210` (overall Brier score measures probabilistic accuracy; assessing calibration alone uses reliability curves or the Brier calibration component). In the slice audit, Group A and Group B satisfy **equalized odds** in the sample (`TPR = 0.80`, `FPR = 0.20`), yet their selection rates differ (`0.50` vs `0.35`), violating demographic parity because their true base rates differ (`50%` vs `25%`). [src:sklearn-cal] [src:acm-cs2023]
```

## Trace

```quarry-trace
caption: Match production diagnostic tools to the failure mode they catch [src:google-mlcc]
columns:
- Failure mode
- Diagnostic tool
- Action
rows:
- cells:
  - Distorted probabilities
  - Reliability curve + Brier decomposition
  - Apply Platt or isotonic calibration on held-out split
  text: High ROC-AUC does not guarantee calibrated probabilities; reliability curves or the calibration component of the Brier decomposition isolate calibration from overall Brier score. [src:sklearn-cal]
- cells:
  - Covariate shift P(X)
  - Live feature distribution checks
  - Inspect upstream pipelines and retrain on fresh data
  text: Changes in `P(X)` can be detected before labels arrive once enough incoming observations accumulate to distinguish a shift from sampling variation. [src:google-mlcc]
- cells:
  - Concept drift P(Y|X)
  - Delayed-label performance & conditional-outcome checks
  - Retrain on recent windows; drop stale history
  text: Occurs when `P(Y | X)` changes; rolling delayed-label accuracy tracks performance drops, while confirming a change in `P(Y | X)` requires examining conditional outcomes rather than accuracy alone. [src:google-mlcc]
- cells:
  - Subgroup disparity
  - Per-slice TPR, FPR, selection rate
  - Audit data coverage, features, and decision policy
  text: Aggregate accuracy can stay high while a minority slice suffers double the error rate. [src:acm-cs2023]
```

## The trap

Removing a protected attribute column (such as gender or zip code) from `X` does **not** eliminate group disparities (**fairness through unawareness**): correlated proxy features can still carry information about group membership, and skew in the training data can still cause disparities. Group labels kept separately from model inputs support offline subgroup error audits across slices. [src:acm-cs2023] [src:google-mlcc]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/covariate-vs-concept-drift
  q: What is the difference between covariate shift and concept drift in a deployed ML model?
  a: Covariate shift means the input feature distribution `P(X)` changes while `P(Y | X)` stays stable; concept drift means the underlying relationship `P(Y | X)` itself changes over time.
  why: Monitoring incoming feature distributions can detect changes in `P(X)` before labels arrive once enough observations accumulate, whereas detecting changes in `P(Y | X)` requires ground-truth outcomes.
  cite: google-mlcc
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/permutation-importance-val
  q: Why should permutation feature importance be computed on a held-out validation set instead of the training set?
  a: An overfitted model can rely on pure noise columns during training, making noisy features appear important on training data while having little or negative impact on unseen validation rows.
  why: Held-out permutation importance measures how shuffling a feature affects performance on unseen data.
  cite: sklearn-perm
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/fairness-unawareness-trap
  q: Why does dropping a sensitive demographic column alone from `X` fail to eliminate group disparities?
  a: Other correlated proxy features can still carry information about group membership, and skew in the training data can still cause disparities. Keeping group labels separately from model inputs supports offline subgroup error audits.
  why: Auditing slice-level TPR, FPR, and calibration directly is necessary to surface and address disparities.
  cite: acm-cs2023
```
