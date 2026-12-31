---
id: "302c11f7-4a08-5a11-8182-9b86e787a43a"
slug: splits-leakage-and-sklearn-pipelines
title: Splits, leakage, and pipelines
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sklearn-pitfalls
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Common pitfalls and recommended practices'
    url: https://scikit-learn.org/stable/common_pitfalls.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-compose
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Pipelines and composite estimators'
    url: https://scikit-learn.org/stable/modules/compose.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-cv
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.1. Cross-validation: evaluating estimator performance'
    url: https://scikit-learn.org/stable/modules/cross_validation.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: sklearn-onehot
    publisher: scikit-learn Developers
    title: 'scikit-learn API reference: OneHotEncoder'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-mixed-types
    publisher: scikit-learn Developers
    title: 'scikit-learn example gallery: Column Transformer with Mixed Types'
    url: https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-impute
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 8.4. Imputation of missing values'
    url: https://scikit-learn.org/stable/modules/impute.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: data100-cv
    publisher: University of California, Berkeley
    title: 'Data 100: Principles and Techniques of Data Science, course notes: Cross Validation and Regularization'
    url: https://ds100.org/course-notes/cv-reg/
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: muller-categorical
    publisher: Andreas C. Müller
    title: 'Applied Machine Learning in Python: Categorical Variables'
    url: https://amueller.github.io/aml/01-ml-workflow/04-categorical-variables.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ibm-leakage
    publisher: IBM
    title: What is Data Leakage in Machine Learning?
    url: https://www.ibm.com/think/topics/data-leakage-machine-learning
    accessed: "2026-12-24"
    license: All rights reserved
---

# Splits, leakage, and pipelines

## In plain words

**Predictive modeling** evaluates how well a model generalizes to unseen data by splitting observations into separate **training**, **validation**, and **test** sets before fitting any feature scaler, imputer, or encoder. [src:sklearn-cv] [src:sklearn-pitfalls] Wrapping preprocessing and estimation inside a scikit-learn `Pipeline` and `ColumnTransformer` chains the steps together. Split first, then fit the whole pipeline on training rows, or pass it whole to cross-validation, which fits it again on the training folds of each round. No row is then scored with preprocessing that was fitted on it. [src:sklearn-pitfalls] [src:sklearn-compose]

Before fitting any transformer, hold back a test set with `train_test_split(X, y, test_size=0.2, random_state=42)`. For classification, add `stratify=y` to keep the class proportions about the same in both parts, and check that a rare class still has test rows; for time series, split strictly chronologically instead of shuffling. [src:sklearn-pitfalls] [src:sklearn-cv] [src:data100-cv] Do not fit `SimpleImputer`, `StandardScaler`, or `OneHotEncoder` on the full dataset prior to splitting; computing means or category lists across test rows leaks test distribution knowledge into training. [src:sklearn-pitfalls]

Similar to composing small Python functions where one output feeds the next input, a `ColumnTransformer` routes numeric columns through median imputation plus `StandardScaler` and categorical columns through imputation plus `OneHotEncoder(handle_unknown="ignore")` (which encodes unseen categories as all zeros across the indicator columns instead of raising `ValueError`), then passes the combined feature matrix into an estimator inside one `Pipeline`. [src:sklearn-mixed-types] [src:sklearn-impute] [src:sklearn-onehot] Calling `pipe.fit(X_train, y_train)` learns every preprocessing statistic strictly from `X_train`, and `pipe.predict(X_test)` applies those frozen training parameters to `X_test`. [src:sklearn-compose] [src:sklearn-pitfalls]

## Picture

```quarry-visual
caption: Split before preprocessing so fit sees train only and test sees transform only. [src:sklearn-pitfalls]
alt: 'Left-to-right flowchart from Raw table to Train/Test split, branching to Train: fit Pipe (sending learned params to Test: transform) and Test: transform, leading to Test score.'
text: Splitting before fitting scalers, imputers, and encoders keeps held-out test rows out of preprocessing fits (how representative Test score is also depends on choosing an appropriate split). [src:sklearn-pitfalls] [src:sklearn-cv]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Raw[Raw table] --> Sp[Train/Test split]
        Sp --> Tr[Train: fit Pipe]
        Sp --> Te[Test: transform]
        Tr -->|learned params| Te
        Te --> Met[Test score]
    title: Leak-free scikit-learn pipeline
  alt: 'Flowchart from Raw table to Train/Test split, splitting to Train: fit Pipe (sending learned params to Test: transform) and Test: transform, leading to Test score.'
```

![Flowchart from Raw table to Train/Test split, splitting to Train: fit Pipe (sending learned params to Test: transform) and Test: transform, leading to Test score.](./assets/diagrams/splits-leakage-and-sklearn-pipelines-picture-1.svg)

## Why it works

Data leakage from fitting preprocessing on held-out rows can inflate offline validation and test scores compared with performance on unseen future data. [src:sklearn-pitfalls] Packaging imputation, scaling, and encoding inside one `Pipeline` applies the same sequence of fitted transformers during cross-validation and prediction calls on new inputs. [src:sklearn-compose]

## The rule

Split off the test set before fitting anything: chronologically for time series, stratified for imbalanced classes. [src:sklearn-pitfalls] [src:sklearn-cv] Fit every imputer, scaler, and encoder on training folds only, for example inside one `Pipeline`. [src:sklearn-pitfalls] [src:sklearn-compose] Then apply the fitted steps to validation and test rows. [src:sklearn-pitfalls]

## How to do it

1. Audit features for target leakage before splitting: remove any column recorded after the prediction time (such as refund date when predicting purchase). [src:sklearn-pitfalls] [src:ibm-leakage]
2. Hold out a final test set once at the start (`train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)` for imbalanced classification, or a chronological split for time series), and reserve a validation split or cross-validation folds inside the remaining development data for hyperparameter tuning so the test set stays untouched until final evaluation. [src:sklearn-cv] [src:data100-cv]
3. Build separate numeric (`SimpleImputer`, `StandardScaler`) and categorical (`SimpleImputer`, `OneHotEncoder(handle_unknown="ignore")`) sub-pipelines inside a `ColumnTransformer`. [src:sklearn-mixed-types] [src:sklearn-impute] [src:sklearn-compose]
4. Chain the preprocessor and estimator inside `Pipeline([("prep", preprocessor), ("model", estimator)])`. [src:sklearn-compose]
5. Select hyperparameters on validation folds inside `X_train`, then fit the chosen pipeline on `X_train` with `pipe.fit(X_train, y_train)` to learn scaling and weights on training data only, and evaluate once on the held-out test set with `pipe.score(X_test, y_test)` or task-specific metrics. [src:sklearn-cv] [src:sklearn-pitfalls] [src:data100-cv]

## Worked example

```quarry-example
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/column-transformer-pipeline
  title: Compose numeric scaling and one-hot encoding inside a Pipeline
  code: |-
    import pandas as pd
    from sklearn.compose import ColumnTransformer
    from sklearn.impute import SimpleImputer
    from sklearn.linear_model import Ridge
    from sklearn.model_selection import train_test_split
    from sklearn.pipeline import Pipeline
    from sklearn.preprocessing import OneHotEncoder, StandardScaler

    df = pd.DataFrame({
        "sqft": [900, 1200, 1500, 1800, 2100, 2400, 1100, 1950],
        "city": ["A", "A", "B", "B", "A", "B", "A", "B"],
        "price": [210, 270, 350, 410, 460, 530, 245, 435],
    })
    X_tr, X_te, y_tr, y_te = train_test_split(df[["sqft", "city"]], df["price"], test_size=0.25, random_state=42)
    prep = ColumnTransformer([
        ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), ["sqft"]),
        ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")), ("ohe", OneHotEncoder(handle_unknown="ignore"))]), ["city"]),
    ])
    pipe = Pipeline([("prep", prep), ("model", Ridge(alpha=1.0))])
    pipe.fit(X_tr, y_tr)
    print("steps:", list(pipe.named_steps))
    print("test_preds:", [round(float(v), 1) for v in pipe.predict(X_te)])
  stdin: ""
  output: |
    steps: ['prep', 'model']
    test_preds: [278.9, 509.5]
  text: '`SimpleImputer`, `StandardScaler`, and `OneHotEncoder` learn medians, means, modes, and categories strictly inside `pipe.fit(X_tr, y_tr)`, then transform the two held-out test rows (`278.9`, `509.5`) without using test statistics. Both held-out cities also occur in the training rows; `handle_unknown="ignore"` would matter for a city that they lack.'
```

## Trace

```quarry-trace
caption: Spot four common forms of data leakage and their exact fixes
columns:
- Leaky pattern
- What leaks
- Leak-free fix
rows:
- cells:
  - '`scaler.fit_transform(X)` before split'
  - Test mean and std enter training scale
  - Put `StandardScaler` inside `Pipeline`
  text: Every preprocessing step with state must fit on train folds only. [src:sklearn-pitfalls]
- cells:
  - Selecting top features on full `X, y`
  - Test labels guide feature selection
  - Place feature selection inside CV `Pipeline`
  text: Pre-split feature screening can produce inflated accuracy even on pure noise. [src:sklearn-pitfalls]
- cells:
  - Random split on time-ordered rows
  - Future rows train model predicting the past
  - Use chronological split or `TimeSeriesSplit`
  text: Temporal forecasting tasks train on earlier dates and test on later dates, with a gap between them when a target covers several days. [src:data100-cv] [src:sklearn-cv]
- cells:
  - Tuning `alpha` repeatedly on test set
  - Human choices overfit the test score
  - Tune on CV folds; touch test set once at end
  text: Reserve the test set strictly for final reporting. [src:data100-cv]
```

## The trap

Calling `X_scaled = StandardScaler().fit_transform(X)` or `df["age"].fillna(df["age"].median())` on the entire DataFrame BEFORE `train_test_split` leaks test-set distribution statistics into training. [src:sklearn-pitfalls] Encoding categoricals with `pd.get_dummies(df)` before splitting also lets test rows decide which columns exist, and encoding a later batch by itself gives other columns when a category is missing from it. [src:muller-categorical] [src:sklearn-pitfalls] Use `OneHotEncoder(handle_unknown="ignore")` inside a `Pipeline`. [src:sklearn-onehot] [src:sklearn-compose]

## Quick checks

```quarry-quick
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/qc-fit-before-split
  q: Why does running `SimpleImputer().fit_transform(X)` before `train_test_split(X, y)` invalidate your test-set evaluation?
  a: Because the imputation statistics (here, each column's mean) were computed using test rows, leaking held-out test information into training.
  why: In real deployment, future test observations are unavailable when computing training means; wrap the imputer in a `Pipeline` so it fits on training folds only.
  cite: sklearn-pitfalls
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/qc-handle-unknown
  q: What happens at prediction time if a test row has a new city never seen in `X_train` when using `OneHotEncoder(handle_unknown="ignore")`?
  a: The encoder outputs all zeros for that row's city indicator columns instead of raising `ValueError`.
  why: The indicator columns are fixed when the encoder is fitted, so a new city matches none of them. A rare city that did occur in the training rows keeps its own column here.
  cite: sklearn-onehot
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/qc-time-split
  q: You are forecasting next-week store demand from 2024-2026 daily sales. Why should you avoid random `train_test_split`?
  a: Random shuffling puts future days into training and past days into testing, so the model learns from the future and its error estimate can be far too optimistic.
  why: Time-dependent forecasting requires chronological splits (`TimeSeriesSplit` or a cutoff date) so training strictly precedes testing. If a target covers the coming week, also leave a gap of that length before the test period, or the last training targets include test days.
  cite: sklearn-cv
```
