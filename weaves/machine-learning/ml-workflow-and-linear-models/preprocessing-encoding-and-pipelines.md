---
id: d28a9f14-dd29-5d7c-b919-1aa857afcbbd
slug: preprocessing-encoding-and-pipelines
title: Preprocessing and ML pipelines
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/ml-workflow-and-linear-models/preprocessing-encoding-and-pipelines
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sklearn-preproc
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Preprocessing Data and Pipelines'
    url: https://scikit-learn.org/stable/modules/preprocessing.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: google-mlcc
    publisher: Google Developers
    title: 'Google Machine Learning Crash Course: Working with Numerical and Categorical Data'
    url: https://developers.google.com/machine-learning/crash-course
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Preprocessing and ML pipelines

## In plain words

Raw tabular data rarely arrives ready for numerical optimization: numeric columns contain missing entries (`NaN`) and wildly different scales, while categorical columns hold strings such as city names or plan tiers. **Data preprocessing** converts raw columns into numeric arrays through **imputation** (filling missing values with training medians or most-frequent labels), **categorical encoding**, and **feature scaling**. [src:sklearn-preproc] [src:google-mlcc]

Different encodings fit different column types. **One-hot encoding** maps each nominal category to a binary indicator column without inventing a numeric ordering, and configuring `handle_unknown="ignore"` encodes unseen categories at inference time as all-zero indicator rows; **ordinal encoding** preserves rank order (`low < mid < high`); and **target encoding** replaces high-cardinality categories with smoothed training-fold target averages. For numeric features, **standardization** (`z = (x − μ) / σ`) centers each feature at zero mean and unit standard deviation, placing columns on a common scale for distance-based models and gradient descent. [src:sklearn-preproc]

Every transformer that estimates statistics from data follows the **fit-on-train rule**: call `fit` or `fit_transform` strictly on the training fold, then call `transform` on validation and test folds using those stored training statistics. Wrapping numeric and categorical branches inside a scikit-learn `ColumnTransformer` and `Pipeline` refits preprocessing inside each training fold and applies those stored transforms at inference time. [src:sklearn-preproc] [src:islp]

## Picture

```quarry-visual
caption: Fit the preprocessing steps and estimator on training rows. [src:sklearn-preproc]
alt: A top-down flowchart showing Train columns branching into Numeric (Median impute then StandardScaler) and Categorical (Mode impute then OneHotEncoder), joining inside ColumnTransformer into the Estimator.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R[Train rows] --> N[Numeric cols]
        R --> C[Category cols]
        N --> NI[Median impute]
        NI --> NS[StandardScale]
        C --> CI[Mode impute]
        CI --> CE[One-hot encode]
        NS --> CT[ColumnTransform]
        CE --> CT
        CT --> M[Fit estimator]
    title: Fit-on-train ColumnTransformer pipeline
  alt: A top-down flowchart showing Train columns branching into Numeric (Median impute then StandardScaler) and Categorical (Mode impute then OneHotEncoder), joining inside ColumnTransformer into the Estimator.
```

![A top-down flowchart showing Train columns branching into Numeric (Median impute then StandardScaler) and Categorical (Mode impute then OneHotEncoder), joining inside ColumnTransformer into the Estimator.](./assets/diagrams/preprocessing-encoding-and-pipelines-picture-1.svg)

## Why it works

Computing a feature's mean, median, or category frequencies across the entire dataset before splitting lets held-out rows shift training values, leaking test distribution information into training. [src:sklearn-preproc] Furthermore, distance-based models (`k`-NN, SVMs) and regularized linear models penalize raw coordinate magnitudes, so unscaled features in thousands overpower features in tenths. [src:google-mlcc]

## The rule

Place imputation, encoding, and scaling steps inside a `Pipeline` (using `ColumnTransformer` when separate column subsets need different transforms) so every preprocessing statistic is estimated strictly on training folds and reused unchanged on validation and test rows. [src:sklearn-preproc]

## How to do it

1. On the training split or fold, separate numeric columns from categorical columns and inspect missing-value rates before choosing imputation strategies. [src:sklearn-preproc]
2. Use `SimpleImputer(strategy="median")` for skewed numeric columns and add a missing-indicator flag when missingness itself carries signal. [src:google-mlcc]
3. Encode nominal categories with `OneHotEncoder(handle_unknown="ignore")` so unseen categories at inference time map to all-zero indicator rows instead of raising runtime errors. [src:sklearn-preproc]
4. Standardize numeric features (`StandardScaler`) for linear models, SVMs, `k`-NN, PCA, and neural networks when columns have different units; tree models do not require monotonic rescaling. [src:islp]
5. Chain preprocessing and modeling inside one `Pipeline` object, fit it on training rows (`pipe.fit(X_train, y_train)`) or inside cross-validation folds, and then score held-out validation or test rows. [src:sklearn-preproc]

## Worked example

```quarry-example
- id: machine-learning/ml-workflow-and-linear-models/preprocessing-encoding-and-pipelines/fit-on-train-pipeline
  title: Impute and standardize training data, then transform held-out test rows
  code: |-
    import numpy as np
    from sklearn.impute import SimpleImputer
    from sklearn.pipeline import Pipeline
    from sklearn.preprocessing import StandardScaler

    X_train = np.array([[15.0], [25.0], [np.nan], [35.0], [45.0]])
    X_test = np.array([[np.nan], [50.0]])

    pipe = Pipeline([
        ("impute", SimpleImputer(strategy="median")),
        ("scale", StandardScaler()),
    ])

    Z_train = pipe.fit_transform(X_train)
    Z_test = pipe.transform(X_test)
    print("train median:", pipe.named_steps["impute"].statistics_[0])
    print("train mean/std:", pipe.named_steps["scale"].mean_[0], pipe.named_steps["scale"].scale_[0])
    print("Z_train:", Z_train.ravel().tolist())
    print("Z_test:", Z_test.ravel().tolist())
  stdin: ""
  output: |
    train median: 30.0
    train mean/std: 30.0 10.0
    Z_train: [-1.5, -0.5, 0.0, 0.5, 1.5]
    Z_test: [0.0, 2.0]
  text: 'The training median is 30.0, giving imputed values `[15, 25, 30, 35, 45]` with exact mean 30.0 and population standard deviation 10.0. Calling `pipe.transform(X_test)` reuses those exact training parameters: `NaN` becomes `0.0` and `50.0` becomes `(50 − 30) / 10 = 2.0`. [src:sklearn-preproc]'
```

## Trace

```quarry-trace
caption: Choose the right preprocessing transform for each feature type [src:sklearn-preproc]
columns:
- Feature type
- Transform
- Why
rows:
- cells:
  - Numeric (skewed)
  - Median impute + StandardScaler
  - Median resists outliers; scaler aligns scales
  text: Median imputation is robust to outliers, while StandardScaler centers training features at mean 0 and gives nonconstant features unit variance (StandardScaler itself is sensitive to outliers). [src:sklearn-preproc]
- cells:
  - Nominal category
  - OneHotEncoder(handle_unknown='ignore')
  - Encodes unordered categories without rank
  text: Assigning cities integers 1, 2, 3 gives city 3 a numeric code three times the code for city 1, a numerical relationship with no meaning for the cities themselves. [src:google-mlcc]
- cells:
  - High-cardinality ID
  - Out-of-fold smoothed target encoding
  - Keeps width compact instead of sparse dummies
  text: Smoothing toward the global training mean shrinks estimates for rare categories toward the overall rate. [src:sklearn-preproc]
- cells:
  - Ordinal rank
  - OrdinalEncoder with explicit order
  - Preserves category order
  text: Supplying an explicit category list preserves category order (consecutive integer codes impose equal steps between adjacent categories). [src:sklearn-preproc]
```

## The trap

Calling `scaler.fit_transform(X_test)` instead of `scaler.transform(X_test)` re-centers the test batch around its own mean and standard deviation, silently shifting the decision boundary and failing catastrophically on single-row production inference (where standard deviation is zero). Always `fit` on training data only and `transform` everywhere else. [src:sklearn-preproc] [src:google-mlcc]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/preprocessing-encoding-and-pipelines/fit-transform-bug
  q: What goes wrong if you call `StandardScaler().fit_transform(X)` on the full dataset before splitting into train and test?
  a: The test rows contribute to the computed mean and standard deviation, leaking test distribution statistics into training.
  why: Every learned preprocessing parameter must be estimated strictly from training data inside each split.
  cite: sklearn-preproc
- id: machine-learning/ml-workflow-and-linear-models/preprocessing-encoding-and-pipelines/onehot-vs-integer
  q: Why should nominal categories like `red`, `blue`, and `green` use one-hot encoding rather than integers `0`, `1`, `2` in a linear model?
  a: Integer codes impose an artificial numeric order and spacing (`green = 2 × blue`) that does not exist in unordered categories.
  why: One-hot encoding assigns each category its own independent weight.
  cite: google-mlcc
- id: machine-learning/ml-workflow-and-linear-models/preprocessing-encoding-and-pipelines/unknown-category
  q: How do you configure a deployed `OneHotEncoder` pipeline so a new unseen category in production does not raise an error?
  a: Configure `OneHotEncoder(handle_unknown="ignore")`, which encodes unseen categories as all-zero indicator rows.
  why: Production traffic routinely introduces new labels that were absent from historical training snapshots.
  cite: sklearn-preproc
```
