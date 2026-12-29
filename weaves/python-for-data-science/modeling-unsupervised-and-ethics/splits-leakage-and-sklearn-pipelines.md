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
---

# Splits, leakage, and pipelines

## In plain words

**Predictive modeling** evaluates how well a model generalizes to unseen data by splitting observations into separate **training**, **validation**, and **test** sets before fitting any feature scaler, imputer, or encoder. Wrapping preprocessing and estimation inside a scikit-learn `Pipeline` and `ColumnTransformer` chains steps together so preprocessing transformers fit only on training rows and keep validation and test rows out of preprocessing fits. [src:sklearn-pitfalls] [src:sklearn-compose]

Before fitting any transformer, hold back a test set with `train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)` (for classification, `stratify=y` preserves class proportions; for time series, split strictly chronologically instead of shuffling). Do not fit `SimpleImputer`, `StandardScaler`, or `OneHotEncoder` on the full dataset prior to splitting; computing means or category lists across test rows leaks test distribution knowledge into training. [src:sklearn-pitfalls]

Similar to composing small Python functions where one output feeds the next input, a `ColumnTransformer` routes numeric columns through median imputation plus `StandardScaler` and categorical columns through imputation plus `OneHotEncoder(handle_unknown="ignore")` (which encodes unseen categories as all zeros across the indicator columns instead of raising `ValueError`), then passes the combined feature matrix into an estimator inside one `Pipeline`. Calling `pipe.fit(X_train, y_train)` learns every preprocessing statistic strictly from `X_train`, and `pipe.predict(X_test)` applies those frozen training parameters to `X_test`. [src:sklearn-compose]

## Picture

```quarry-visual
caption: Split before preprocessing so fit sees train only and test sees transform only. [src:sklearn-pitfalls]
alt: 'Left-to-right flowchart from Raw table to Train/Test split, branching to Train: fit Pipe (sending learned params to Test: transform) and Test: transform, leading to Test score.'
text: Splitting before fitting scalers, imputers, and encoders keeps held-out test rows out of preprocessing fits (how representative Test score is also depends on choosing an appropriate split). [src:sklearn-pitfalls]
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

Split train and test sets first (chronologically for time series, stratified for imbalanced classes), fit every imputer, scaler, and encoder on training folds only (a `ColumnTransformer` inside a `Pipeline` is a standard way to bundle those steps), and apply `.transform()` / `.predict()` to validation and test sets. [src:sklearn-pitfalls] [src:sklearn-compose]

## How to do it

1. Audit features for target leakage before splitting: remove any column recorded after the prediction time (such as refund date when predicting purchase). [src:sklearn-pitfalls]
2. Hold out a final test set once at the start (`train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)` for imbalanced classification, or a chronological split for time series), and reserve a validation split or cross-validation folds inside the remaining development data for hyperparameter tuning so the test set stays untouched until final evaluation. [src:sklearn-pitfalls]
3. Build separate numeric (`SimpleImputer`, `StandardScaler`) and categorical (`SimpleImputer`, `OneHotEncoder(handle_unknown="ignore")`) sub-pipelines inside a `ColumnTransformer`. [src:sklearn-compose]
4. Chain the preprocessor and estimator inside `Pipeline([("prep", preprocessor), ("model", estimator)])`. [src:sklearn-compose]
5. Select hyperparameters on validation folds inside `X_train`, then fit the chosen pipeline on `X_train` with `pipe.fit(X_train, y_train)` to learn scaling and weights on training data only, and evaluate once on the held-out test set with `pipe.score(X_test, y_test)` or task-specific metrics. [src:sklearn-pitfalls]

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
  text: '`SimpleImputer`, `StandardScaler`, and `OneHotEncoder` learn medians, means, modes, and categories strictly inside `pipe.fit(X_tr, y_tr)`, then transform the two held-out test rows (`278.9`, `509.5`) without using test statistics or raising an error on unseen categories. [src:sklearn-compose] [src:sklearn-pitfalls]'
```

## Trace

```quarry-trace
caption: Spot four common forms of data leakage and their exact fixes [src:sklearn-pitfalls]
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
  text: Temporal forecasting tasks train on earlier dates and test on later dates. [src:sklearn-pitfalls]
- cells:
  - Tuning `alpha` repeatedly on test set
  - Human choices overfit the test score
  - Tune on CV folds; touch test set once at end
  text: Reserve the test set strictly for final reporting. [src:sklearn-pitfalls]
```

## The trap

Calling `X_scaled = StandardScaler().fit_transform(X)` or `df["age"].fillna(df["age"].median())` on the entire DataFrame BEFORE `train_test_split` leaks test-set distribution statistics into training. Worse still, encoding categoricals with `pd.get_dummies(df)` before splitting leaks unseen test categories and breaks when future production records omit a category. Always use `OneHotEncoder(handle_unknown="ignore")` inside a `Pipeline`. [src:sklearn-pitfalls] [src:sklearn-compose]

## Quick checks

```quarry-quick
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/qc-fit-before-split
  q: Why does running `SimpleImputer().fit_transform(X)` before `train_test_split(X, y)` invalidate your test-set evaluation?
  a: Because imputation statistics (mean or median) were computed using test rows, leaking held-out test information into training.
  why: In real deployment, future test observations are unavailable when computing training medians; wrap the imputer in a `Pipeline` so it fits on training folds only.
  cite: sklearn-pitfalls
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/qc-handle-unknown
  q: What happens at prediction time if a test row has a new city never seen in `X_train` when using `OneHotEncoder(handle_unknown="ignore")`?
  a: The encoder outputs all zeros for that row's city indicator columns instead of raising `ValueError`.
  why: '`handle_unknown="ignore"` lets production and cross-validation pipelines encode rare or newly appearing category values as zeros without raising `ValueError`.'
  cite: sklearn-compose
- id: python-for-data-science/modeling-unsupervised-and-ethics/splits-leakage-and-sklearn-pipelines/qc-time-split
  q: You are forecasting next-week store demand from 2024-2026 daily sales. Why should you avoid random `train_test_split`?
  a: Random shuffling puts future days into training and past days into testing, creating temporal leakage and unrealistically optimistic error.
  why: Time-dependent forecasting requires chronological splits (`TimeSeriesSplit` or a cutoff date) so training strictly precedes testing.
  cite: sklearn-pitfalls
```
