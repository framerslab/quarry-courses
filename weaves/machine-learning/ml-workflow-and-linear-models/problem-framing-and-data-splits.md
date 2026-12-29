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
  - id: acm-cs2023
    publisher: ACM / IEEE Computer Society
    title: CS2023 Artificial Intelligence and Machine Learning Knowledge Area
    url: https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm
    accessed: "2026-12-09"
    license: All rights reserved
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: google-mlcc
    publisher: Google Developers
    title: 'Google Machine Learning Crash Course: Datasets and Generalization'
    url: https://developers.google.com/machine-learning/crash-course
    accessed: "2026-12-09"
    license: CC BY 4.0
---

# Framing tasks and data splits

## In plain words

Machine learning learns a mapping from input **features** `X` to predictions or structure from data rather than hand-coded rules. Every applied project begins by choosing the learning paradigm: **supervised learning** fits labeled pairs `(x, y)` for regression (continuous targets) or classification (discrete classes), **unsupervised learning** finds clusters or compact representations from unlabeled `X`, and **reinforcement learning** learns a policy through sequential actions and scalar rewards. [src:acm-cs2023] [src:islp]

Performance on historical training rows alone does not measure out-of-sample error because a flexible model can memorize noise. To estimate **generalization** on unseen data, partition the dataset once into three disjoint sets: a **training set** to fit parameters, a **validation set** to compare models and tune hyperparameters, and a sealed **test set** touched once at the end to report final performance. For imbalanced classes, **stratified splitting** preserves the target proportion across every split; for sequential data, **time-based splitting** keeps all test records strictly later than training records. [src:google-mlcc] [src:islp]

**Data leakage** occurs when target-derived features unavailable at prediction time enter `X`, or when validation and test rows influence imputation, scaling, feature selection, or resampling before splitting. Splitting first and holding out the test set separates model fitting and tuning from final test scoring. [src:google-mlcc]

## Picture

```quarry-visual
caption: Split raw data into train, validation, and sealed test before fitting any model. [src:google-mlcc]
alt: A left-to-right flowchart showing Raw data splitting into Train 70%, Val 15%, and Test 15%; Train 70% feeds Fit model, Fit model and Val 15% feed Val score into Tune params and back to Fit model, and Fit model and Test 15% both feed Final check. [src:google-mlcc]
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
  alt: A left-to-right flowchart showing Raw data splitting into Train 70%, Val 15%, and Test 15%; Train 70% feeds Fit model, Fit model and Val 15% feed Val score into Tune params and back to Fit model, and Fit model and Test 15% both feed Final check. [src:google-mlcc]
```

![A left-to-right flowchart showing Raw data splitting into Train 70%, Val 15%, and Test 15%; Train 70% feeds Fit model, Fit model and Val 15% feed Val score into Tune params and back to Fit model, and Fit model and Test 15% both feed Final check.](./assets/diagrams/problem-framing-and-data-splits-picture-1.svg)

## Why it works

Selecting features and hyperparameters directly on the test set turns the test set into a second training set and masks overfitting until deployment. [src:islp] Defining the task, target, and split boundary before writing model code separates model selection from final test evaluation. [src:google-mlcc]

## The rule

Split into disjoint train, validation, and test sets before fitting preprocessing or computing statistics that inform the model, use class labels to stratify discrete targets when appropriate, split chronologically on time series, and keep the test set untouched until model selection finishes. [src:google-mlcc] [src:islp]

## How to do it

1. Classify the problem as regression, classification, unsupervised structure discovery, or sequential decision-making before choosing an algorithm. [src:acm-cs2023]
2. Audit every candidate input feature to confirm it is genuinely available at inference time and is not derived from the future target. [src:google-mlcc]
3. Set a fixed random seed and partition the dataset into disjoint training, validation, and sealed test splits (or reserve a sealed test split and use k-fold cross-validation on the remaining rows), using stratified splitting for classification or time cutoffs for chronological logs. [src:islp]
4. Fit preprocessing, feature transformations, and model parameters on the training split, and use validation scores (or cross-validation folds) to compare candidate features and models without fitting transforms on validation rows. [src:islp]
5. Evaluate the chosen frozen model on the sealed test set once after model selection finishes and report that test score alongside the baseline. [src:google-mlcc]

## Worked example

```quarry-example
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/stratified-three-way-split
  title: Create a repeatable 70/15/15 stratified train, validation, and test split [src:google-mlcc]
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
  text: Calling `train_test_split` first with `stratify=y` and then with `stratify=y_temp` under a fixed `random_state` yields repeatable 70/15/15 partitions where each split retains the 20.0% positive rate without row overlap. [src:google-mlcc] [src:islp]
```

## Trace

```quarry-trace
caption: Match each data partition to its exact role in an ML workflow [src:google-mlcc]
columns:
- Split
- Used for
- Touch limit
rows:
- cells:
  - Training (70%) [src:google-mlcc]
  - Fit parameters and scalers
  - Every training epoch
  text: Model weights, imputation medians, and scaling statistics learn exclusively from training rows. [src:google-mlcc]
- cells:
  - Validation (15%) [src:islp]
  - Compare models and tune settings
  - Repeated during selection
  text: Validation guides feature engineering, architecture choices, and regularization strength. [src:islp]
- cells:
  - Test (15%) [src:google-mlcc]
  - Estimate unseen generalization
  - Once after final freeze
  text: Using test results to make modeling decisions introduces selection bias into the final metric; re-running the same evaluation on an already frozen model does not change the fit. [src:google-mlcc]
```

## The trap

Randomly shuffling a time-ordered dataset (such as daily demand or fraud events) lets tomorrow's rows leak into today's training set, making metrics look artificially strong while failing live. Similarly, grouping multiple records from the same customer across train and test leaks entity identity; use `GroupShuffleSplit` or chronological cutoffs whenever rows are not independent. [src:google-mlcc] [src:islp]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/val-vs-test-role
  q: Why do ML workflows separate a validation set from a test set instead of tuning hyperparameters directly on the test set?
  a: Repeatedly picking hyperparameters that score highest on one split fits to that split's noise, so keeping a separate sealed test set separates final evaluation from selection bias.
  why: Once a split drives model selection decisions, its score reflects that selection and shifts upward relative to unseen data.
  cite: islp
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/time-series-split
  q: You are forecasting next-week retail sales from daily store logs. Why is a random 80/20 split a data-leakage bug?
  a: Random splitting places future days in the training set and past days in the test set, leaking future trends and autocorrelation into training.
  why: Production forecasting can only train on past timestamps to predict strictly later dates.
  cite: google-mlcc
- id: machine-learning/ml-workflow-and-linear-models/problem-framing-and-data-splits/paradigm-match
  q: Grouping unlabeled customer sessions into behavioral segments belongs to which learning paradigm?
  a: Unsupervised learning, because the dataset provides input features `X` with no target labels `y`.
  why: Supervised learning requires labeled targets and reinforcement learning requires sequential actions and reward feedback.
  cite: acm-cs2023
```
