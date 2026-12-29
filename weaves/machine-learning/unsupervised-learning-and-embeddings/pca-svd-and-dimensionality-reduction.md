---
id: ca69bfa9-6839-5983-879e-712d5ea24623
slug: pca-svd-and-dimensionality-reduction
title: PCA, SVD, and embeddings
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/unsupervised-learning-and-embeddings/pca-svd-and-dimensionality-reduction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: murphy-pml
    publisher: MIT Press
    title: 'Probabilistic Machine Learning: An Introduction (Book 1)'
    url: https://probml.github.io/pml-book/book1.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 4.0
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Principal Components Analysis'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: sklearn-decomp
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Matrix Decomposition and PCA'
    url: https://scikit-learn.org/stable/modules/decomposition.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# PCA, SVD, and embeddings

## In plain words

In high dimensions, the **curse of dimensionality** changes Euclidean geometry: volume expands exponentially, data points grow sparse, and distances between nearest and farthest neighbors converge. **Dimensionality reduction** projects `d`-dimensional data into a compact `k`-dimensional subspace (`k << d`), and **Principal Component Analysis (PCA)** retains the orthogonal linear directions of maximal sample variance. [src:murphy-pml] [src:islp]

PCA finds orthogonal unit axes (**principal components**) that maximize projected sample variance, equivalently minimizing squared reconstruction error `||X − Z W^T||²`. After centering (and standardizing when units differ) `X`, compute the **Singular Value Decomposition (SVD)** `X_c = U S V^T`: the columns of `V` are the principal axes, the projected coordinates are `Z = X_c V_k = U_k S_k`, and the fraction of variance explained by component `j` equals `s_j² / ∑ s_m²`. Computing SVD directly obtains these vectors without forming the explicit product `X_c^T X_c`, avoiding the squared condition number of the covariance matrix. [src:sklearn-decomp] [src:cs229]

Plot a **scree / cumulative variance explained** curve to pick `k` (for example retaining 90% to 95% variance). Keep in mind that PCA is linear and unsupervised: it maximizes total input variance `X`, not predictive correlation with a supervised label `y`. When PCA feeds a supervised model, fit centering and PCA strictly on training data and apply `.transform()` to held-out splits; fitting on combined train and test rows leaks test observations into the learned mean and projection axes. For discrete text, items, or nonlinear manifolds, learned **dense embeddings** (such as neural embedding layers) map objects into low-dimensional vectors where semantic similarity corresponds to small angle or distance. [src:islp] [src:murphy-pml]

## Picture

```quarry-visual
caption: In this chart, the first four principal components explain 96% of variance, the fewest needed to reach at least 95%. [src:islp]
alt: 'A bar chart of cumulative variance explained (%) across principal components: PC1 explains 52%, PC2 reaches 78%, PC3 reaches 90%, PC4 reaches 96%, and PC5 reaches 100%. [src:islp]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: PCA cumulative variance explained (%)
      data:
        values:
        - pc: PC1
          pct: 52
        - pc: PC2
          pct: 78
        - pc: PC3
          pct: 90
        - pc: PC4
          pct: 96
        - pc: PC5
          pct: 100
      mark: bar
      encoding:
        x:
          field: pc
          type: nominal
          title: Principal components kept
        "y":
          field: pct
          type: quantitative
          title: Cumulative variance (%)
  alt: 'A bar chart of cumulative variance explained (%) across principal components: PC1 explains 52%, PC2 reaches 78%, PC3 reaches 90%, PC4 reaches 96%, and PC5 reaches 100%. [src:islp]'
```

![A bar chart of cumulative variance explained (%) across principal components: PC1 explains 52%, PC2 reaches 78%, PC3 reaches 90%, PC4 reaches 96%, and PC5 reaches 100%.](./assets/diagrams/pca-svd-and-dimensionality-reduction-picture-1.svg)

## Why it works

PCA connects SVD from linear algebra to data compression, visualization, and lower-dimensional input matrices for downstream models. [src:cs229] PCA captures orthogonal linear directions of highest input variance, whereas nonlinear and learned embedding methods capture local neighborhood structure or task-specific similarity. [src:murphy-pml]

## The rule

Center features (and standardize when feature units differ) before fitting PCA via SVD. In supervised evaluation, fit centering, scaling, and PCA strictly on training data (inside a `Pipeline` or via separate train `.fit` and test `.transform` calls) and check downstream validation metrics rather than raw variance alone. [src:sklearn-decomp] [src:islp]

## How to do it

1. Center each numeric feature on the training set (and standardize with `StandardScaler()` when feature units differ), fitting any scaling or `PCA` strictly on training rows inside a `Pipeline` before transforming validation or test sets. [src:sklearn-decomp]
2. Verify the SVD equivalence on the same preprocessed matrix `X_s` (standardized or centered): run `U, s, Vt = np.linalg.svd(X_s, full_matrices=False)` and compare the retained prefix `(s**2 / np.sum(s**2))[:pca.n_components_]` against `pca.explained_variance_ratio_`. [src:cs229]
3. To choose a compression target explicitly, fit full `PCA()` (or compute SVD) on the training data, inspect the full cumulative explained-variance curve (`explained_variance_ratio_.cumsum()`), and then retain the smallest prefix `k` reaching your target variance. [src:islp]
4. Evaluate reconstruction error `||X_c − Z V_k^T||²` to quantify how much information dropping `d − k` components discards. [src:murphy-pml]
5. Do not assume PCA improves supervised accuracy; compare a PCA workflow against regularized models on full features. [src:islp]

## Worked example

```quarry-example
- id: machine-learning/unsupervised-learning-and-embeddings/pca-svd-and-dimensionality-reduction/pca-via-numpy-svd
  title: Compute exact PCA axes and variance explained via SVD in NumPy
  code: |-
    import numpy as np

    X = np.array([[-3.0, -1.0], [-1.0, -3.0], [1.0, 3.0], [3.0, 1.0]])
    X_c = X - X.mean(axis=0)  # already centered at (0, 0)
    U, s, Vt = np.linalg.svd(X_c, full_matrices=False)
    var_ratio = (s ** 2) / np.sum(s ** 2)

    # Project onto first principal component only (k=1)
    Z1 = X_c @ Vt[:1].T
    X_recon = Z1 @ Vt[:1]
    recon_sse = float(np.sum((X_c - X_recon) ** 2))

    print("singular values^2:", np.round(s ** 2, 1).tolist())
    print("variance explained:", np.round(var_ratio, 3).tolist())
    print("PC1 axis:", np.round(np.abs(Vt[0]), 3).tolist(), "recon SSE:", round(recon_sse, 1))
  stdin: ""
  output: |
    singular values^2: [32.0, 8.0]
    variance explained: [0.8, 0.2]
    PC1 axis: [0.707, 0.707] recon SSE: 8.0
  text: The centered data matrix has squared singular values `32.0` and `8.0`, so PC1 along the 45-degree diagonal `[0.707, 0.707]` captures exactly `32 / 40 = 80.0%` of total variance. Dropping PC2 leaves reconstruction squared error equal to exactly the discarded squared singular value `8.0`. [src:cs229] [src:sklearn-decomp]
```

## Trace

```quarry-trace
caption: Compare linear PCA against alternative representation methods [src:murphy-pml]
columns:
- Method
- Objective
- Best use case
rows:
- cells:
  - PCA (via SVD)
  - Max orthogonal linear variance
  - Linear compression, denoising, and decorrelation [src:sklearn-decomp]
  text: PCA projects unseen rows using the fitted centering and components; retaining all feature directions gives an invertible transform, while truncation yields approximate reconstruction (reproducibility also depends on the solver and random seed). [src:sklearn-decomp]
- cells:
  - t-SNE / UMAP
  - Preserve local neighborhood structure approximately [src:murphy-pml]
  - "2D visual exploration (nonlinear, not linear features) [src:murphy-pml]"
  text: t-SNE matches pairwise similarity distributions and UMAP fits a fuzzy neighborhood graph for 2D visual inspection, though global distances and cluster sizes can distort. [src:murphy-pml]
- cells:
  - Dense embeddings
  - Depends on training method [src:murphy-pml]
  - Words, products, graphs, images
  text: The objective depends on the training method and can encourage semantically related items to have nearby vectors in low-dimensional space. [src:murphy-pml]
```

## The trap

Because PCA ignores labels `y`, dropping low-variance principal components can silently erase the exact direction that separates two classes. Likewise, fitting `PCA` on unstandardized mixed-unit features points PC1 along whichever column has the largest numeric scale (such as salary in dollars over age in years). [src:islp] [src:sklearn-decomp]

## Quick checks

```quarry-quick
- id: machine-learning/unsupervised-learning-and-embeddings/pca-svd-and-dimensionality-reduction/svd-variance-ratio
  q: If a centered data matrix has singular values `s = [6, 2, 0]`, what fraction of total variance does the first principal component explain?
  a: '`36 / (36 + 4 + 0) = 36 / 40 = 90%`, because variance along each component is proportional to `s_j²`.'
  why: The eigenvalues of `X_c^T X_c` equal the squared singular values of `X_c`.
  cite: cs229
- id: machine-learning/unsupervised-learning-and-embeddings/pca-svd-and-dimensionality-reduction/pca-ignores-labels
  q: Can keeping only the top two principal components ever hurt a downstream supervised classifier's accuracy?
  a: Yes; PCA maximizes unsupervised variance in `X`, so a low-variance direction discarded by PCA may carry the primary signal separating classes `y`.
  why: High feature variance does not guarantee high predictive relevance for a supervised target.
  cite: islp
- id: machine-learning/unsupervised-learning-and-embeddings/pca-svd-and-dimensionality-reduction/pca-fit-on-train
  q: Why must `PCA` be fitted only on `X_train` and applied to `X_test` with `.transform()` instead of fitting on the combined dataset?
  a: Fit PCA on `X_train` and reuse its learned mean and axes to transform `X_test`; fitting on both lets test observations influence the representation used to evaluate the model.
  why: Estimating unsupervised preprocessing parameters from training data only (via separate train fit/test transform calls or a `Pipeline`) keeps test distribution information out of the learned transform.
  cite: sklearn-decomp
```
