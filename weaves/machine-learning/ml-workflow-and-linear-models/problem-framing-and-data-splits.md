---
id: "13d4f27e-f229-5521-a595-af588c35df22"
slug: problem-framing-and-data-splits
title: Framing tasks and data splits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-introduction
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Introduction'
    url: https://d2l.ai/chapter_introduction/index.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-generalization
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 2.6 Generalization'
    url: https://d2l.ai/chapter_linear-regression/generalization.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: google-mlcc
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Datasets: Dividing the original dataset'
    url: https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-ml-glossary
    publisher: Google Developers
    title: Machine Learning Glossary
    url: https://developers.google.com/machine-learning/glossary#label-leakage
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: label leakage
  - id: sklearn-pitfalls
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 12. Common pitfalls and recommended practices'
    url: https://scikit-learn.org/stable/common_pitfalls.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "12.2. Data leakage"
  - id: sklearn-cv
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.1. Cross-validation: evaluating estimator performance'
    url: https://scikit-learn.org/stable/modules/cross_validation.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: imblearn-pitfalls
    publisher: The imbalanced-learn developers
    title: 'imbalanced-learn User Guide: 9. Common pitfalls and recommended practices'
    url: https://imbalanced-learn.org/stable/common_pitfalls.html
    accessed: "2026-12-24"
    license: MIT License
    section: "9.1. Data leakage"
  - id: inria-mooc-time
    publisher: Inria
    title: 'Scikit-learn course: Non i.i.d. data'
    url: https://inria.github.io/scikit-learn-mooc/python_scripts/cross_validation_time.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: cawley-talbot-2010
    publisher: Journal of Machine Learning Research
    title: On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation
    url: https://www.jmlr.org/papers/volume11/cawley10a/cawley10a.pdf
    accessed: "2026-12-26"
    license: All rights reserved
    section: "5. Bias in Performance Estimation"
---

# Framing tasks and data splits

## In plain words

Machine learning learns a mapping from input **features** `X` to predictions or structure from data rather than hand-coded rules. Every applied project begins by choosing the learning paradigm: **supervised learning** fits labeled pairs `(x, y)` for regression (continuous targets) or classification (discrete classes), **unsupervised learning** finds clusters or compact representations from unlabeled `X`, and **reinforcement learning** learns a policy through sequential actions and scalar rewards. [src:d2l-introduction]

Performance on historical training rows alone does not measure out-of-sample error because a flexible model can memorize noise. To estimate **generalization** on unseen data, partition the dataset once into three disjoint sets: a **training set** to fit parameters, a **validation set** to compare models and tune hyperparameters, and a sealed **test set** touched once at the end to report final performance. [src:d2l-generalization] For imbalanced classes, **stratified splitting** keeps the class proportions close to equal across the splits when each class has enough rows; for sequential data, **time-based splitting** keeps all test records strictly later than training records. [src:sklearn-cv] [src:inria-mooc-time] When a label looks ahead, such as next week's sales, also leave a gap before the test period, so that every training label was already known at the cutoff.

**Data leakage** occurs when target-derived features unavailable at prediction time enter `X`, or when validation and test rows influence imputation, scaling, feature selection, or resampling before splitting. [src:sklearn-pitfalls] [src:google-ml-glossary] [src:imblearn-pitfalls] Splitting first and holding out the test set separates model fitting and tuning from final test scoring. [src:sklearn-cv]

## Picture

```quarry-visual
caption: Split raw data into train, validation, and sealed test before fitting any model. [src:sklearn-pitfalls] [src:d2l-generalization]
alt: A left-to-right flowchart showing Raw data splitting into Train 70%, Val 15%, and Test 15%; Train 70% feeds Fit model, Fit model and Val 15% feed Val score into Tune params and back to Fit model, and Fit model and Test 15% both feed Final check.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        D[(Raw data)] --> TR[Train 70%]
        D --> VA[Val 15%]
        D --> TE[Test 15%]
        TR --> M[Fit model]
        M --> VS[Val score]
        VA --> VS
        VS --> T[Tune params]
        T --> M
        M --> F[Final check]
        TE --> F
    title: Train, validation, and test split workflow
  alt: A left-to-right flowchart showing Raw data splitting into Train 70%, Val 15%, and Test 15%; Train 70% feeds Fit model, Fit model and Val 15% feed Val score into Tune params and back to Fit model, and Fit model and Test 15% both feed Final check.
```

![A left-to-right flowchart showing Raw data splitting into Train 70%, Val 15%, and Test 15%; Train 70% feeds Fit model, Fit model and Val 15% feed Val score into Tune params and back to Fit model, and Fit model and Test 15% both feed Final check.](./assets/diagrams/problem-framing-and-data-splits-picture-1.svg)

## Why it works

Selecting features and hyperparameters directly on the test set makes the test set part of model selection, which can hide overfitting until deployment. [src:google-mlcc] Defining the task, target, and split boundary before writing model code separates model selection from final test evaluation.

## The rule

Split into train, validation, and test sets before fitting anything. [src:d2l-generalization] [src:sklearn-pitfalls] Stratify imbalanced classes, split time series by date, and keep the test set sealed until model selection finishes. [src:sklearn-cv]

## How to do it

1. Classify the problem as regression, classification, unsupervised structure discovery, or sequential decision-making before choosing an algorithm. [src:d2l-introduction]
2. Audit every candidate input feature to confirm it is genuinely available at inference time and is not derived from the future target. [src:sklearn-pitfalls] [src:google-ml-glossary]
3. Set a fixed random seed and partition the dataset into disjoint training, validation, and sealed test splits (or reserve a sealed test split and use k-fold cross-validation on the remaining rows), using stratified splitting for classification or time cutoffs for chronological logs, with a gap as long as the labels look ahead. [src:sklearn-pitfalls] [src:d2l-generalization] [src:sklearn-cv]
4. Fit preprocessing, feature transformations, and model parameters on the training split, and use validation scores (or cross-validation folds) to compare candidate features and models without fitting transforms on validation rows. [src:sklearn-cv] [src:d2l-generalization]
5. Evaluate the chosen frozen model on the sealed test set once after model selection finishes [src:d2l-generalization] and report that test score beside the score of a simple baseline, such as always predicting the training mean or the most frequent class.

## Worked example

```quarry-example
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/stratified-three-way-split
  title: Create a repeatable 70/15/15 stratified train, validation, and test split
  code: |-
    import numpy as np
    from sklearn.model_selection import train_test_split

    rng = np.random.default_rng(42)
    X = rng.normal(size=(1000, 4))
    y = np.array([1] * 200 + [0] * 800)

    X_train, X_temp, y_train, y_temp = train_test_split(
        X, y, test_size=0.30, stratify=y, random_state=42
    )
    X_val, X_test, y_val, y_test = train_test_split(
        X_temp, y_temp, test_size=0.50, stratify=y_temp, random_state=42
    )

    for name, ys in [("train", y_train), ("val", y_val), ("test", y_test)]:
        print(f"{name:5s}: n={len(ys):3d}, pos={ys.sum():3d} ({ys.mean():.1%})")
  stdin: ""
  output: |
    train: n=700, pos=140 (20.0%)
    val  : n=150, pos= 30 (20.0%)
    test : n=150, pos= 30 (20.0%)
  text: Calling `train_test_split` first with `stratify=y` and then with `stratify=y_temp` under a fixed `random_state` yields repeatable 70/15/15 partitions where each split retains the 20.0% positive rate without row overlap.
```

## Trace

```quarry-trace
caption: Match each data partition to its exact role in an ML workflow
columns:
- Split
- Used for
- Touch limit
rows:
- cells:
  - Training (70%)
  - Fit parameters and scalers
  - Every training epoch
  text: Model weights, imputation medians, and scaling statistics learn exclusively from training rows. [src:sklearn-pitfalls] [src:d2l-generalization]
- cells:
  - Validation (15%)
  - Compare models and tune settings
  - Repeated during selection
  text: Validation guides feature engineering, architecture choices, and regularization strength. [src:google-mlcc] [src:d2l-generalization]
- cells:
  - Test (15%)
  - Estimate unseen generalization
  - Once after final freeze
  text: Using test results to make modeling decisions introduces selection bias into the final metric; [src:cawley-talbot-2010] [src:sklearn-cv] re-running the same evaluation on an already frozen model does not change the fit.
```

## The trap

Randomly shuffling a time-ordered dataset (such as daily demand or fraud events) lets tomorrow's rows leak into today's training set, so the score can look better than live performance. [src:inria-mooc-time] Records of one customer in both train and test cause a similar problem when the model must work for customers it has never seen. In that case keep all rows of a customer in one split with `GroupShuffleSplit`. [src:sklearn-cv]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/val-vs-test-role
  q: Why do ML workflows separate a validation set from a test set instead of tuning hyperparameters directly on the test set?
  a: Repeatedly picking hyperparameters that score highest on one split fits to that split's noise, so keeping a separate sealed test set separates final evaluation from selection bias.
  why: Once a split drives model selection decisions, its score reflects that selection and tends to look better than the score on unseen data.
  cite: d2l-generalization
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/time-series-split
  q: You are forecasting next-week retail sales from daily store logs. Why is a random 80/20 split a data-leakage bug?
  a: Random splitting places future days in the training set and past days in the test set, leaking future trends and autocorrelation into training.
  why: Production forecasting can only train on past timestamps to predict strictly later dates.
  cite: inria-mooc-time
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/paradigm-match
  q: Grouping unlabeled customer sessions into behavioral segments belongs to which learning paradigm?
  a: Unsupervised learning, because the dataset provides input features `X` with no target labels `y`.
  why: Supervised learning requires labeled targets and reinforcement learning requires sequential actions and reward feedback.
  cite: d2l-introduction
```
