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
  - id: google-mlcc
    publisher: Google for Developers
    title: 'Machine Learning Crash Course: Production ML systems: Monitoring pipelines'
    url: https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Check metrics for important data slices
  - id: google-rules
    publisher: Google for Developers
    title: 'Rules of Machine Learning: Best Practices for ML Engineering'
    url: https://developers.google.com/machine-learning/guides/rules-of-ml
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: 'Rule #26: Look for patterns in the measured errors, and create new features'
  - id: seal
    publisher: arXiv
    title: 'SEAL: Interactive Tool for Systematic Error Analysis and Labeling'
    url: https://arxiv.org/pdf/2210.05839
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: sklearn-learning-curve
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Validation curves: plotting scores to evaluate models'
    url: https://scikit-learn.org/stable/modules/learning_curve.html#learning-curve
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: Learning curve
  - id: sklearn-cal
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Probability Calibration'
    url: https://scikit-learn.org/stable/modules/calibration.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-brier
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: brier_score_loss'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.brier_score_loss.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: guo-calibration
    publisher: ICML / arXiv
    title: On Calibration of Modern Neural Networks
    url: https://arxiv.org/pdf/1706.04599
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: sklearn-perm
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Permutation Feature Importance'
    url: https://scikit-learn.org/stable/modules/permutation_importance.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: molnar-pfi
    publisher: Christoph Molnar
    title: 'Interpretable Machine Learning, chapter 23: Permutation Feature Importance'
    url: https://christophm.github.io/interpretable-ml-book/feature-importance.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Use unseen data for PFI
  - id: lundberg-shap
    publisher: NeurIPS / arXiv
    title: A Unified Approach to Interpreting Model Predictions
    url: https://arxiv.org/pdf/1705.07874
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: d2l-shift
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 3.6: Environment and Distribution Shift'
    url: https://d2l.ai/chapter_linear-classification/environment-and-distribution-shift.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Types of Distribution Shift
  - id: concept-drift
    publisher: IEEE / arXiv
    title: 'Learning under Concept Drift: A Review'
    url: https://arxiv.org/pdf/2004.05785
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: klaise-monitoring
    publisher: ICML / arXiv
    title: Monitoring and explainability of models in production
    url: https://arxiv.org/pdf/2007.06299
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: fairml
    publisher: fairmlbook.org
    title: 'Fairness and Machine Learning: Limitations and Opportunities: Classification'
    url: https://fairmlbook.org/classification.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: gender-shades
    publisher: Proceedings of Machine Learning Research
    title: 'Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification'
    url: https://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf
    accessed: "2026-12-24"
    license: All rights reserved
---

# Error analysis, drift, and SHAP

## In plain words

An aggregate test score is only one summary of model behavior. Systematic **error analysis** inspects the model's worst validation mistakes and breaks metrics down by **subgroup slices** (region, demographic group, rare categories) to locate slice-level error gaps. [src:seal] [src:google-mlcc] **Learning curves** plot training and validation scores as training sample size increases, showing how the train-validation gap changes with more rows. [src:sklearn-learning-curve]

For models that output probabilities, **probability calibration** is checked with reliability diagrams (or the calibration component of the Brier decomposition), while overall **Brier score**, `(1/n) ∑ (p_i − y_i)²` for binary outcomes, measures probabilistic accuracy (reflecting calibration, resolution, and outcome uncertainty). [src:sklearn-cal] [src:sklearn-brier] When predicted probabilities are miscalibrated (common in SVMs, Naive Bayes, and deep nets), post-hoc **Platt scaling** (a fitted sigmoid) or **isotonic regression** (a fitted curve that never decreases) maps the scores to recalibrated probabilities. Fit it strictly on a held-out calibration split (or held-out validation folds inside `CalibratedClassifierCV`), then check the result on other held-out rows, because a small split can overfit, most of all with isotonic regression. [src:sklearn-cal] [src:guo-calibration] To inspect feature contributions, **permutation importance** measures how much held-out validation score drops when one feature column is shuffled; computing it on held-out data is essential because an overfitted model can rely on pure noise columns during training, making noisy features appear important on training data while they contribute nothing on unseen validation rows. [src:sklearn-perm] [src:molnar-pfi] **SHAP values** compute game-theoretic local feature attributions that sum, with a base value (the expected output), to the model output being explained for each row, such as its log-odds. [src:lundberg-shap]

Once deployed, models face **dataset shift**: under **covariate shift**, the input distribution `P(X)` changes while `P(Y | X)` stays stable; under **concept drift**, the input-to-label relationship `P(Y | X)` changes over time. [src:d2l-shift] [src:concept-drift] Production monitoring tracks incoming feature distributions, missing-rate spikes, and delayed outcome metrics [src:klaise-monitoring] [src:google-mlcc], while auditing **fairness metrics** such as **demographic parity** (equal positive selection rates) and **equalized odds** (equal TPR and FPR across groups), recognizing that these two can conflict: when base rates differ across groups, one classifier meets both only if its TPR equals its FPR. [src:fairml]

## Picture

```quarry-visual
caption: In this learning curve, the train-validation accuracy gap narrows steadily from 32 to 3 percentage points between 100 and 1,000 rows.
alt: 'A two-series line chart of accuracy (%) against training size from 100 to 1000 rows: Train accuracy eases from 98% down to 91%, while Validation accuracy rises from 66% to 88%, narrowing the gap from 32 to 3 percentage points.'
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
  alt: 'A two-series line chart of accuracy (%) against training size from 100 to 1000 rows: Train accuracy eases from 98% down to 91%, while Validation accuracy rises from 66% to 88%, narrowing the gap from 32 to 3 percentage points.'
```

![A two-series line chart of accuracy (%) against training size from 100 to 1000 rows: Train accuracy eases from 98% down to 91%, while Validation accuracy rises from 66% to 88%, narrowing the gap from 32 to 3 percentage points.](./assets/diagrams/error-analysis-fairness-and-drift-picture-1.svg)

## Why it works

Many ML failures happen after notebook training succeeds, including schema changes, miscalibrated risk scores, disparate subgroup error rates, and stale post-shift models. [src:google-mlcc] [src:guo-calibration] [src:klaise-monitoring] Auditing slices, calibration, feature attributions, and drift records how a model behaves across subgroups and over time.

## The rule

Before shipping, audit slice metrics, check probability calibration, and inspect feature contributions with held-out permutation importance or SHAP. [src:google-mlcc] [src:sklearn-cal] [src:sklearn-perm] [src:lundberg-shap] Then monitor inputs for shift and delayed labels for performance changes. [src:klaise-monitoring]

## How to do it

1. Review the highest-loss validation errors manually and categorize root causes (bad labels, missing features, specific slices). [src:seal] [src:google-rules]
2. For probabilistic models, assess calibration with `CalibrationDisplay` (and overall probabilistic accuracy with `brier_score_loss`). To recalibrate, let `CalibratedClassifierCV` use cross-validation folds. For a dedicated calibration split, wrap the trained model in `FrozenEstimator` first, so that only the calibrator is fitted on that split. [src:sklearn-cal] [src:sklearn-brier]
3. Compute `permutation_importance` on held-out validation data (and SHAP for per-row attributions) to inspect which features drive predictions [src:sklearn-perm] [src:lundberg-shap] and flag candidate proxy features for review.
4. Evaluate selection rate, TPR, and FPR separately across sensitive or high-stakes subgroups to surface disparate error rates before launch. [src:fairml] [src:google-mlcc]
5. Track live feature distributions, missing-value rates, and rolling ground-truth outcomes to monitor covariate shift and concept drift. [src:klaise-monitoring] [src:google-mlcc] [src:concept-drift]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/brier-and-fairness-slice-audit
  title: Compute Brier scores and compare demographic parity vs equalized odds across slices
  code: |-
    import numpy as np

    y = np.array([1, 0, 1, 0])
    p_close = np.array([0.8, 0.2, 0.8, 0.2])
    p_miss = np.array([0.9, 0.9, 0.9, 0.1])  # second row is confidently wrong
    print(f"Brier all close={np.mean((p_close - y)**2):.3f} vs one confident miss={np.mean((p_miss - y)**2):.3f}")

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
    Brier all close=0.040 vs one confident miss=0.210
    Group A: select=0.50, TPR=0.80, FPR=0.20
    Group B: select=0.35, TPR=0.80, FPR=0.20
  text: One confident error raises the overall Brier score over 5× from `0.040` to `0.210` (four rows are far too few to judge calibration, for example with a reliability curve). In the slice audit, Group A and Group B satisfy **equalized odds** in the sample (`TPR = 0.80`, `FPR = 0.20`), yet their selection rates differ (`0.50` vs `0.35`), violating demographic parity because their true base rates differ (`50%` vs `25%`).
```

## Trace

```quarry-trace
caption: Match production diagnostic tools to the failure mode they catch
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
  text: Changes in `P(X)` can be detected before labels arrive once enough incoming observations accumulate to distinguish a shift from sampling variation. [src:klaise-monitoring] [src:concept-drift]
- cells:
  - Concept drift P(Y|X)
  - Delayed-label performance & conditional-outcome checks
  - Retrain on recent windows; drop stale history
  text: Occurs when `P(Y | X)` changes; rolling delayed-label accuracy tracks performance drops, while confirming a change in `P(Y | X)` requires examining conditional outcomes rather than accuracy alone. [src:concept-drift] [src:klaise-monitoring]
- cells:
  - Subgroup disparity
  - Per-slice TPR, FPR, selection rate
  - Audit data coverage, features, and decision policy
  text: Aggregate accuracy can stay high while a minority slice suffers double the error rate. [src:gender-shades] [src:google-mlcc]
```

## The trap

Removing a protected attribute column (such as gender) from `X` does **not** eliminate group disparities (**fairness through unawareness**): correlated proxy features can still carry information about group membership, and skew in the training data can still cause disparities. [src:fairml] Group labels kept separately from model inputs support offline subgroup error audits across slices. [src:fairml] [src:google-mlcc]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/covariate-vs-concept-drift
  q: What is the difference between covariate shift and concept drift in a deployed ML model?
  a: Covariate shift means the input feature distribution `P(X)` changes while `P(Y | X)` stays stable; concept drift means the underlying relationship `P(Y | X)` itself changes over time.
  why: Monitoring incoming feature distributions can detect changes in `P(X)` before labels arrive once enough observations accumulate, whereas detecting changes in `P(Y | X)` requires ground-truth outcomes.
  cite: d2l-shift
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/permutation-importance-val
  q: Why should permutation feature importance be computed on a held-out validation set instead of the training set?
  a: An overfitted model can rely on pure noise columns during training, making noisy features appear important on training data while they contribute nothing on unseen validation rows.
  why: Shuffling a noise column that the model has memorized lowers the training score, even though that column says nothing about new rows.
  cite: sklearn-perm
- id: machine-learning/neural-networks-and-responsible-ml/error-analysis-fairness-and-drift/fairness-unawareness-trap
  q: Why does dropping a sensitive demographic column alone from `X` fail to eliminate group disparities?
  a: Other correlated proxy features can still carry information about group membership, and skew in the training data can still cause disparities. Keeping group labels separately from model inputs supports offline subgroup error audits.
  why: The other columns can rebuild much of the group signal, so only results measured per group show whether a gap remains.
  cite: fairml
```
