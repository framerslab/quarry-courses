---
id: "6f7967ef-51de-539c-b863-c446afd7a4a4"
slug: regression-classification-and-cv
title: OLS, k-NN, logistic regression, CV
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/modeling-unsupervised-and-ethics/regression-classification-and-cv
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sklearn-cv
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Cross-validation - evaluating estimator performance'
    url: https://scikit-learn.org/stable/modules/cross_validation.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-metrics
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Metrics and scoring'
    url: https://scikit-learn.org/stable/modules/model_evaluation.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: timbers-ds
    publisher: CRC Press / Chapman & Hall
    title: 'Data Science: A First Introduction (Python Edition)'
    url: https://python.datasciencebook.ca/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: ucb-data100
    publisher: University of California, Berkeley
    title: 'UC Berkeley Data 100: Principles and Techniques of Data Science'
    url: https://ds100.org/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
---

# OLS, k-NN, logistic regression, CV

## In plain words

Core supervised models are evaluated with **k-fold cross-validation (`cross_val_score`)** to compare candidate complexities: **ordinary least squares (OLS / Ridge)** predicts continuous targets, **k-nearest neighbors (k-NN)** predicts by local distance, and **logistic regression** estimates class probabilities. Choose evaluation metrics matched to the task (RMSE or MAE for regression; precision, recall, F1, PR-AUC, or ROC-AUC for imbalanced classification) and choose feature scaling suited to the distance metric or L2 regularization penalty (`StandardScaler` is a common default when feature scales differ, because unscaled features receive unequal L2 penalties and larger-unit columns can dominate Euclidean distance). [src:sklearn-cv] [src:timbers-ds]

As model complexity increases (such as raising polynomial degree or decreasing `k` in k-NN toward `1`), **training error** falls toward zero while **cross-validation error** typically forms a U-shape: high on the left (**underfitting / high bias**), lowest in the middle, and rising on the right (**overfitting / high variance**) as the model fits training noise. Remedies for overfitting include reducing model complexity (such as polynomial degree), increasing L2 regularization (`Ridge` `alpha`), or gathering more training data. [src:ucb-data100] [src:sklearn-cv]

Pass the entire preprocessing `Pipeline` into `cross_val_score(pipe, X_train, y_train, cv=5, scoring=...)` (or `GridSearchCV`) so scalers and encoders re-fit inside every fold without test-fold preprocessing leakage. For binary classification with rare positives (for example, 2% fraud), plain accuracy hits 98% by predicting all zeros, so inspect the **confusion matrix**, **precision**, **recall**, **F1**, and **PR-AUC** / **ROC-AUC** instead. [src:sklearn-metrics] [src:timbers-ds]

## Picture

```quarry-visual
caption: 'Illustrative error curves: cross-validation RMSE rises at higher complexity while training RMSE keeps falling. [src:ucb-data100]'
alt: 'Illustrative two-line chart titled Example: bias-variance error curve across synthetic Complexity 1 to 6: Train RMSE falls from 18 to 2, while CV RMSE falls from 19 to 6 at complexity 3 then rises to 22 at complexity 6. [src:timbers-ds]'
text: Tracking held-out CV error alongside training error shows when training error drops while validation error rises. [src:ucb-data100]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: bias-variance error curve'
      data:
        values:
        - deg: 1
          rmse: 18
          split: Train
        - deg: 2
          rmse: 10
          split: Train
        - deg: 3
          rmse: 5
          split: Train
        - deg: 4
          rmse: 4
          split: Train
        - deg: 5
          rmse: 3
          split: Train
        - deg: 6
          rmse: 2
          split: Train
        - deg: 1
          rmse: 19
          split: CV
        - deg: 2
          rmse: 11
          split: CV
        - deg: 3
          rmse: 6
          split: CV
        - deg: 4
          rmse: 9
          split: CV
        - deg: 5
          rmse: 15
          split: CV
        - deg: 6
          rmse: 22
          split: CV
      mark: line
      encoding:
        x:
          field: deg
          type: quantitative
          title: Model complexity
        "y":
          field: rmse
          type: quantitative
          title: RMSE
        color:
          field: split
          type: nominal
  alt: 'Illustrative two-series line plot titled Example: bias-variance error curve over synthetic Model complexity 1 to 6: Train RMSE is 18, 10, 5, 4, 3, 2 while CV RMSE is 19, 11, 6, 9, 15, 22. [src:timbers-ds]'
```

![Illustrative two-series line plot titled Example: bias-variance error curve over synthetic Model complexity 1 to 6: Train RMSE is 18, 10, 5, 4, 3, 2 while CV RMSE is 19, 11, 6, 9, 15, 22.](./assets/diagrams/regression-classification-and-cv-picture-1.svg)

## Why it works

Each model family makes different assumptions: OLS estimates linear weights, k-NN predicts from local neighbors under a chosen feature scale, and `LogisticRegression` outputs estimated class probabilities via `predict_proba` with L2 regularization (`C`). [src:timbers-ds] Comparing candidate pipelines inside the same k-fold CV split against a simple baseline (`DummyRegressor` / `DummyClassifier`) provides a reference score to judge whether added complexity improves validation metrics over trivial prediction. [src:sklearn-cv]

## The rule

Compare candidate models against a dummy baseline using k-fold cross-validation over the full `Pipeline`, choose a feature scale suited to the distance metric or regularization penalty (`StandardScaler` is a common default when numeric feature scales differ), and pick metrics (RMSE/MAE or precision/recall/PR-AUC/ROC-AUC) that match class balance and error costs. [src:sklearn-cv] [src:sklearn-metrics]

## How to do it

1. Choose a cross-validation splitter first (`KFold` for regression, or `StratifiedKFold` for imbalanced classification) so every model is judged on the exact same folds. [src:sklearn-cv]
2. Define a trivial baseline (`DummyRegressor` predicting training mean or `DummyClassifier` predicting majority class) alongside candidate models that wrap a suitable scaler (commonly `StandardScaler` when numeric units differ) ahead of `KNeighborsClassifier`, `Ridge`, or `LogisticRegression` inside a `Pipeline` so distance calculations and L2 penalties reflect the chosen feature scale. [src:sklearn-metrics] [src:timbers-ds]
3. Evaluate the `Dummy` baseline and each candidate pipeline on the same CV folds via `cross_val_score(est, X_train, y_train, cv=splitter, scoring=...)` (for example, `"neg_root_mean_squared_error"` for regression or `"f1"` for imbalanced classification), and tune candidate hyperparameters (`n_neighbors`, `alpha`, `C`) with `GridSearchCV` on those folds. [src:sklearn-cv]
4. To inspect detailed classification metrics beyond fold summary scores, generate validation class predictions and probabilities either by fitting the pipeline on a training split and calling `pipe.predict(X_val)` and `pipe.predict_proba(X_val)` or via `cross_val_predict` with `method="predict"` and `method="predict_proba"` across `StratifiedKFold` partitions. [src:sklearn-cv] [src:sklearn-metrics]
5. On those validation predictions and probabilities, inspect `classification_report` (precision, recall, F1) and `roc_auc_score` alongside cross-validation scores, especially for imbalanced classification. [src:sklearn-metrics]
6. Refit the chosen pipeline once on all of `X_train, y_train` and report the single final score on the untouched test set. [src:timbers-ds]

## Worked example

```quarry-example
- id: python-for-data-science/modeling-unsupervised-and-ethics/regression-classification-and-cv/cv-knn-vs-logistic
  title: Compare a dummy baseline, logistic regression, and k-NN with 5-fold CV [src:sklearn-cv]
  code: |-
    import numpy as np
    from sklearn.dummy import DummyClassifier
    from sklearn.linear_model import LogisticRegression
    from sklearn.model_selection import StratifiedKFold, cross_val_score
    from sklearn.neighbors import KNeighborsClassifier
    from sklearn.pipeline import make_pipeline
    from sklearn.preprocessing import StandardScaler

    X = np.array(
        [[i, 10 * i] for i in range(1, 16)]
        + [[100 + i, 900 + 10 * i] for i in range(5)],
        dtype=np.float64,
    )
    y = np.array([0] * 15 + [1] * 5)
    cv = StratifiedKFold(n_splits=5, shuffle=False)
    models = [
        ("dummy", DummyClassifier(strategy="most_frequent")),
        ("logreg", make_pipeline(StandardScaler(), LogisticRegression())),
        ("knn3", make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=3))),
    ]
    for name, est in models:
        scores = cross_val_score(est, X, y, cv=cv, scoring="f1")
        print(f"{name}: mean_f1={scores.mean():.3f} std={scores.std():.3f}")
  stdin: ""
  output: |
    dummy: mean_f1=0.000 std=0.000
    logreg: mean_f1=1.000 std=0.000
    knn3: mean_f1=1.000 std=0.000
  text: '`DummyClassifier(strategy="most_frequent")` scores `0.000` F1 on this 25%-positive dataset by predicting only class 0, while `make_pipeline(StandardScaler(), clf)` scales each training fold inside `cross_val_score` and reports both mean and standard deviation to summarize fold-to-fold spread (not a formal significance test between models). [src:sklearn-cv] [src:sklearn-metrics]'
```

## Trace

```quarry-trace
caption: Compare three introductory scikit-learn model families [src:timbers-ds] [src:sklearn-metrics]
columns:
- Model or evaluation utility
- Task
- Key requirement
rows:
- cells:
  - '`LinearRegression` / `Ridge`'
  - Regression (numeric `y`)
  - Choose appropriate feature scale when regularizing (`Ridge`); inspect residual plot
  text: Outputs linear weights; `Ridge` shrinks coefficient components along directions in feature space, with stronger shrinkage in poorly determined directions caused by collinearity (an individual coefficient can increase in magnitude relative to its OLS estimate). [src:timbers-ds]
- cells:
  - '`KNeighborsClassifier` / `KNeighborsRegressor`'
  - Classification or regression
  - Choose a feature scale suited to the distance metric; tune `k` via CV (`k=1` can overfit)
  text: Choose a feature scale suited to the distance metric and tune `k` by cross-validation, since `k=1` can overfit training noise. [src:timbers-ds]
- cells:
  - '`LogisticRegression`'
  - Binary / multiclass classification
  - Choose an appropriate feature scale and tune `C` when using regularization. Tune a decision threshold for binary classification when the task calls for it.
  text: Outputs estimated class probabilities via `predict_proba` (verify calibration separately before treating scores as exact probabilities). [src:timbers-ds]
- cells:
  - '`cross_val_score(..., scoring=...)`'
  - Model selection on train set
  - The `neg_root_mean_squared_error` scorer returns negative RMSE so higher scores are better (`cross_val_score` reports the selected scorer's output) [src:sklearn-cv]
  text: Fit any data-dependent scaler inside each cross-validation training fold, typically by passing the full `Pipeline` to `cross_val_score` (a bare estimator is valid after a fixed transformation or one fitted on independent data, whereas fitting a scaler on the entire cross-validation dataset before splitting leaks information from the validation folds). [src:sklearn-cv]
```

## The trap

Evaluating an imbalanced classifier (such as 1% defect detection) with accuracy alone gives a deceptive 99% score to a model that predicts 'no defect' for every item. Likewise, running `KNeighborsClassifier(n_neighbors=1)` on training data yields 100% training accuracy while memorizing noise, and omitting feature scaling lets a salary column (0 to 200,000) outweigh an age column (18 to 80) in raw Euclidean distance. [src:sklearn-metrics] [src:timbers-ds]

## Quick checks

```quarry-quick
- id: python-for-data-science/modeling-unsupervised-and-ethics/regression-classification-and-cv/qc-knn-scaling
  q: 'A dataset has two features: `years_experience` (0 to 20) and `annual_salary` (40,000 to 180,000). What happens under raw Euclidean distance if you fit `KNeighborsClassifier` without scaling?'
  a: A salary difference greater than $20 contributes more to Euclidean distance than any possible difference in `years_experience`, so salary gaps usually dominate unless salaries are close or tied; standardizing both columns puts them on comparable scales.
  why: Raw Euclidean distance squares coordinate differences directly, so larger-unit columns outweigh smaller-unit columns unless features are scaled to match the distance metric.
  cite: timbers-ds
- id: python-for-data-science/modeling-unsupervised-and-ethics/regression-classification-and-cv/qc-imbalanced-accuracy
  q: In a credit-card dataset where 99.5% of transactions are legitimate and 0.5% are fraud, why is accuracy a poor metric, and what should you inspect instead?
  a: Predicting 'legitimate' for every row scores 99.5% accuracy while catching 0% of fraud; inspect precision, recall, F1, confusion matrix, and PR-AUC instead.
  why: Precision and recall isolate false alarms versus missed positive cases directly rather than averaging over an overwhelming majority class.
  cite: sklearn-metrics
- id: python-for-data-science/modeling-unsupervised-and-ethics/regression-classification-and-cv/qc-overfit-signature
  q: Your polynomial regression gets Train RMSE = `2.1` and 5-fold CV RMSE = `24.8`. Is this underfitting or overfitting, and what adjustment addresses it?
  a: 'Overfitting (high variance): reduce polynomial degree, add L2 regularization (`Ridge` with larger `alpha`), or gather more training data.'
  why: A huge gap between low training error and high cross-validation error shows the model is fitting training noise rather than generalizable signal.
  cite: ucb-data100
```
