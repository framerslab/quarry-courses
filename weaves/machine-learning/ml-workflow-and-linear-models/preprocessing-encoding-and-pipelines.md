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
    title: 'scikit-learn User Guide: 8.3. Preprocessing data'
    url: https://scikit-learn.org/stable/modules/preprocessing.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: sklearn-impute
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 8.4. Imputation of missing values'
    url: https://scikit-learn.org/stable/modules/impute.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-onehotencoder
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: OneHotEncoder'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-standardscaler
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: StandardScaler'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-pitfalls
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 12. Common pitfalls and recommended practices'
    url: https://scikit-learn.org/stable/common_pitfalls.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "12.2. Data leakage"
  - id: sklearn-compose
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 8.1. Pipelines and composite estimators'
    url: https://scikit-learn.org/stable/modules/compose.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: sklearn-scaling-importance
    publisher: scikit-learn Developers
    title: 'scikit-learn Examples: Importance of Feature Scaling'
    url: https://scikit-learn.org/stable/auto_examples/preprocessing/plot_scaling_importance.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-mlp
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.17. Neural network models (supervised)'
    url: https://scikit-learn.org/stable/modules/neural_networks_supervised.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.17.7. Tips on Practical Use"
  - id: google-mlcc
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Categorical data: Vocabulary and one-hot encoding'
    url: https://developers.google.com/machine-learning/crash-course/categorical-data/one-hot-encoding
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-normalization
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Numerical data: Normalization'
    url: https://developers.google.com/machine-learning/crash-course/numerical-data/normalization
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: inria-mooc-categorical
    publisher: Inria
    title: 'Scikit-learn course: Encoding of categorical variables'
    url: https://inria.github.io/scikit-learn-mooc/python_scripts/03_categorical_pipeline.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: nist-location
    publisher: National Institute of Standards and Technology (NIST)
    title: 'NIST/SEMATECH e-Handbook of Statistical Methods: 1.3.5.1. Measures of Location'
    url: https://www.itl.nist.gov/div898/handbook/eda/section3/eda351.htm
    accessed: "2026-12-24"
    license: NIST public information
---

# Preprocessing and ML pipelines

## In plain words

Raw tabular data rarely arrives ready for numerical optimization: numeric columns contain missing entries (`NaN`) and wildly different scales, while categorical columns hold strings such as city names or plan tiers. **Data preprocessing** converts raw columns into numeric arrays through **imputation** (filling missing values with training medians or most-frequent labels), **categorical encoding**, and **feature scaling**. [src:sklearn-impute] [src:sklearn-preproc]

Different encodings fit different column types. **One-hot encoding** maps each nominal category to a binary indicator column without inventing a numeric ordering, and configuring `handle_unknown="ignore"` encodes a category unseen in training as zeros in all of that feature's indicator columns; [src:sklearn-preproc] [src:sklearn-onehotencoder] **ordinal encoding** preserves rank order (`low < mid < high`); [src:inria-mooc-categorical] and **target encoding** replaces each category of a high-cardinality column with a smoothed average of its training targets. [src:sklearn-preproc] For numeric features, **standardization** (`z = (x − μ) / σ`) gives each nonconstant training column mean 0 and standard deviation 1, placing columns on a common scale for distance-based models and gradient descent. [src:sklearn-standardscaler] [src:sklearn-scaling-importance] [src:google-normalization]

Every transformer that estimates statistics from data follows the **fit-on-train rule**: call `fit` or `fit_transform` strictly on the training fold, then call `transform` on validation and test folds using those stored training statistics. [src:sklearn-pitfalls] Wrapping numeric and categorical branches inside a scikit-learn `ColumnTransformer` and `Pipeline` lets cross-validation refit preprocessing inside each training fold, and the fitted pipeline applies its stored transforms at inference time. [src:sklearn-compose] [src:sklearn-pitfalls]

## Picture

```quarry-visual
caption: Fit the preprocessing steps and estimator on training rows. [src:sklearn-pitfalls]
alt: A top-down flowchart showing Train rows branching into Numeric (Median impute then StandardScaler) and Categorical (Mode impute then OneHotEncoder), joining inside ColumnTransformer into the Estimator.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R[Train rows] --> N[Numeric cols]
        R --> C[Category cols]
        N --> NI[Median impute]
        NI --> NS[StandardScaler]
        C --> CI[Mode impute]
        CI --> CE[One-hot encode]
        NS --> CT[ColumnTransformer]
        CE --> CT
        CT --> M[Fit estimator]
    title: Fit-on-train ColumnTransformer pipeline
  alt: A top-down flowchart showing Train rows branching into Numeric (Median impute then StandardScaler) and Categorical (Mode impute then OneHotEncoder), joining inside ColumnTransformer into the Estimator.
```

![A top-down flowchart showing Train rows branching into Numeric (Median impute then StandardScaler) and Categorical (Mode impute then OneHotEncoder), joining inside ColumnTransformer into the Estimator.](./assets/diagrams/preprocessing-encoding-and-pipelines-picture-1.svg)

## Why it works

Computing a feature's mean, median, or category frequencies across the entire dataset before splitting lets held-out rows shift training values, leaking test distribution information into training. [src:sklearn-pitfalls] Scale matters too. In a distance-based model such as `k`-NN, a column that varies by thousands can overpower one that varies by tenths. A regularized linear model penalizes weight size, and a weight's size depends on its column's units. [src:sklearn-preproc] [src:sklearn-scaling-importance]

## The rule

Put imputation, encoding, and scaling inside one `Pipeline`, so every preprocessing statistic comes from training rows and is reused unchanged on validation and test rows. [src:sklearn-compose] [src:sklearn-pitfalls]

## How to do it

1. On the training split or fold, separate numeric columns from categorical columns and inspect missing-value rates before choosing imputation strategies.
2. Use `SimpleImputer(strategy="median")` for skewed numeric columns and add a missing-indicator flag when missingness itself carries signal. [src:sklearn-impute] [src:nist-location]
3. Encode nominal categories with `OneHotEncoder(handle_unknown="ignore")` so a category unseen in training becomes zeros in that feature's indicator columns instead of raising an error. [src:sklearn-onehotencoder]
4. Standardize numeric features (`StandardScaler`) for linear models, SVMs, `k`-NN, PCA, and neural networks when columns have different units; tree models do not need rescaling. [src:sklearn-preproc] [src:sklearn-scaling-importance] [src:sklearn-mlp]
5. Chain preprocessing and modeling inside one `Pipeline` object, fit it on training rows (`pipe.fit(X_train, y_train)`) or inside cross-validation folds, and then score held-out validation or test rows. [src:sklearn-pitfalls]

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
  text: 'The training median is 30.0, giving imputed values `[15, 25, 30, 35, 45]` with exact mean 30.0 and population standard deviation 10.0. Calling `pipe.transform(X_test)` reuses those exact training parameters: `NaN` becomes `0.0` and `50.0` becomes `(50 − 30) / 10 = 2.0`.'
```

## Trace

```quarry-trace
caption: Choose the right preprocessing transform for each feature type
columns:
- Feature type
- Transform
- Why
rows:
- cells:
  - Numeric (skewed)
  - Median impute + StandardScaler
  - Median resists outliers; scaler aligns scales
  text: Median imputation is robust to outliers, while StandardScaler centers training features at mean 0 and gives nonconstant features unit variance (StandardScaler itself is sensitive to outliers). [src:nist-location] [src:sklearn-standardscaler]
- cells:
  - Nominal category
  - OneHotEncoder(handle_unknown='ignore')
  - Encodes unordered categories without rank
  text: Assigning cities integers 1, 2, 3 gives city 3 a numeric code three times the code for city 1, a numerical relationship with no meaning for the cities themselves. [src:google-mlcc]
- cells:
  - High-cardinality ID
  - Out-of-fold smoothed target encoding
  - Keeps width compact instead of sparse dummies
  text: Each training row is encoded from folds that leave it out, so its own target does not leak into its feature. Smoothing pulls the estimates for rare categories toward the overall training mean. [src:sklearn-preproc]
- cells:
  - Ordinal rank
  - OrdinalEncoder with explicit order
  - Preserves category order
  text: Supplying an explicit category list preserves category order (consecutive integer codes impose equal steps between adjacent categories). [src:inria-mooc-categorical]
```

## The trap

Calling `scaler.fit_transform(X_test)` instead of `scaler.transform(X_test)` re-centers the test batch around its own mean and standard deviation, so the model meets inputs on a different scale from the ones it learned on. On a single production row the variance is zero, so the scaler divides by 1, and each value is its own mean: `z = (x − μ) / σ` works out to `(x − x) / 1 = 0` whatever number the row held. Always `fit` on training data only and `transform` everywhere else. [src:sklearn-standardscaler] [src:sklearn-pitfalls]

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
  why: One-hot encoding gives each category its own weight.
  cite: google-mlcc
- id: machine-learning/ml-workflow-and-linear-models/preprocessing-encoding-and-pipelines/unknown-category
  q: How do you configure a deployed `OneHotEncoder` pipeline so a new unseen category in production does not raise an error?
  a: Configure `OneHotEncoder(handle_unknown="ignore")`, which sets all of that feature's indicator columns to zero for an unseen category and leaves the other features' columns as they are.
  why: By default the encoder raises an error for a category it did not see in training.
  cite: sklearn-preproc
```
