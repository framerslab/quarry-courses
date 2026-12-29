---
id: "0160b5c0-b3c3-58dd-ae6b-cdfe1451022b"
slug: gaussian-mixtures-and-em
title: Gaussian mixtures and EM
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: murphy-pml
    publisher: MIT Press
    title: 'Probabilistic Machine Learning: An Introduction (Book 1)'
    url: https://probml.github.io/pml-book/book1.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 4.0
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Mixtures of Gaussians and the EM Algorithm'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: sklearn-gmm
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Gaussian Mixture Models'
    url: https://scikit-learn.org/stable/modules/mixture.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Gaussian mixtures and EM

## In plain words

Hard clustering forces every border point into one group and struggles when clusters overlap or stretch into tilted ellipses. A **Gaussian Mixture Model (GMM)** models the data distribution as a weighted sum of `K` multivariate Gaussians: `p(x) = ∑_k π_k · N(x | μ_k, Σ_k)`, where mixing weights `π_k ≥ 0` sum to 1, `μ_k` is each component's mean, and covariance matrix `Σ_k` controls its elliptical shape and orientation. [src:murphy-pml] [src:cs229]

Because the true cluster label `z_i` of each observation is unobserved (**latent**), maximizing log-likelihood `∑_i log(∑_k π_k N(x_i | μ_k, Σ_k))` directly has no closed form. **Expectation-Maximization (EM)** alternates two steps. In the **E-step**, compute each component's soft posterior **responsibility** `r_{ik} = P(z_i = k | x_i)` via Bayes' rule. In the **M-step**, update each mixing weight `π_k`, mean `μ_k`, and covariance `Σ_k` as responsibility-weighted averages across all points. [src:cs229] [src:murphy-pml]

Each exact EM iteration leaves the observed-data log-likelihood unchanged or increases it (without guaranteeing convergence to a local maximum). With shared spherical covariance `Σ_k = σ² I` and fixed positive mixing weights as `σ → 0`, responsibilities concentrate on the unique nearest centroid, matching hard k-means assignment. To select component count `K`, compare candidate models by minimizing **BIC** or **AIC** (which add a parameter-count penalty to negative log-likelihood) or maximizing held-out log-likelihood. [src:murphy-pml] [src:sklearn-gmm]

## Picture

```quarry-visual
caption: EM alternates E-step soft responsibilities and M-step weighted parameter updates. [src:cs229]
alt: A cycle flowchart starting from Init params, flowing into E-step (compute soft responsibilities r_ik), then M-step (update weights, means, covariances), then Converged? diamond; No loops back to E-step and Yes exits to Final GMM.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        I[Init params] --> E[E-step: r_ik]
        E --> M[M-step: pi mu S]
        M --> C{LogL flat?}
        C -->|No| E
        C -->|Yes| F[Final GMM]
    title: Expectation-Maximization (EM) loop
  alt: A cycle flowchart starting from Init params, flowing into E-step (compute soft responsibilities r_ik), then M-step (update weights, means, covariances), then Converged? diamond; No loops back to E-step and Yes exits to Final GMM.
```

![A cycle flowchart starting from Init params, flowing into E-step (compute soft responsibilities r_ik), then M-step (update weights, means, covariances), then Converged? diamond; No loops back to E-step and Yes exits to Final GMM.](./assets/diagrams/gaussian-mixtures-and-em-picture-1.svg)

## Why it works

GMMs return soft component membership probabilities `P(z_i = k | x_i)` and per-point log-densities `log p(x)` rather than hard cluster IDs alone. [src:sklearn-gmm] The EM latent-variable template also appears in missing-data imputation, Hidden Markov Models, and variational inference. [src:murphy-pml]

## The rule

Use `GaussianMixture` when clusters have elliptical shapes, unequal spreads, or overlapping boundaries; choose `covariance_type` (`full`, `tied`, `diag`, or `spherical`) based on sample size, dimensionality, and feature correlation, and select `n_components` and `covariance_type` by minimizing BIC or maximizing held-out log-likelihood. [src:sklearn-gmm] [src:murphy-pml]

## How to do it

1. Standardize features and configure `GaussianMixture(init_params="kmeans", n_init=5)` so each of 5 restarts runs EM from k-means seeds. [src:sklearn-gmm]
2. In the E-step, compute `r_{ik} = π_k N(x_i | μ_k, Σ_k) / ∑_j π_j N(x_i | μ_j, Σ_j)` in log-space (`logsumexp`) for numerical stability. [src:murphy-pml]
3. In the M-step, compute effective cluster count `N_k = ∑_i r_{ik}`, then update `π_k = N_k / n`, `μ_k = (1/N_k) ∑_i r_{ik} x_i`, and `Σ_k`. [src:cs229]
4. After EM completes across restarts (keeping the highest-log-likelihood fit for each model), compare `gmm.bic(X)` across candidate component counts `K` and covariance types (`full`, `tied`, `diag`, `spherical`). [src:sklearn-gmm]
5. Use `gmm.predict_proba(X)` for soft memberships and `gmm.score_samples(X)` to flag low-density outliers. [src:sklearn-gmm]

## Worked example

```quarry-example
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/one-em-iteration-1d
  title: Run one exact E-step and M-step for a 1D two-component Gaussian Mixture [src:cs229]
  code: |-
    import numpy as np

    x = np.array([0.0, 1.0, 2.0])
    # Initial parameters: pi=[0.5, 0.5], mu=[0.0, 2.0], var=[1.0, 1.0]
    pi = np.array([0.5, 0.5])
    mu = np.array([0.0, 2.0])
    var = np.array([1.0, 1.0])

    # E-step: 1D Gaussian densities weighted by mixing proportions pi_k
    like = np.column_stack([
        pi[k] * (1.0 / np.sqrt(2.0 * np.pi * var[k])) * np.exp(-0.5 * ((x - mu[k]) ** 2) / var[k])
        for k in (0, 1)
    ])
    resp = like / like.sum(axis=1, keepdims=True)

    # M-step: effective counts N_k, updated weights, means, and variances
    N_k = resp.sum(axis=0)
    pi_new = N_k / len(x)
    mu_new = (resp.T @ x) / N_k
    var_new = np.array([np.sum(resp[:, k] * (x - mu_new[k]) ** 2) / N_k[k] for k in (0, 1)])

    print("Responsibilities col 0:", np.round(resp[:, 0], 3).tolist())
    print(f"N_k={np.round(N_k, 3).tolist()}, pi_new={np.round(pi_new, 3).tolist()}")
    print(f"mu_new={np.round(mu_new, 3).tolist()}, var_new={np.round(var_new, 3).tolist()}")
  stdin: ""
  output: |
    Responsibilities col 0: [0.881, 0.5, 0.119]
    N_k=[1.5, 1.5], pi_new=[0.5, 0.5]
    mu_new=[0.492, 1.508], var_new=[0.409, 0.409]
  text: For this 1D toy dataset, the example computes and normalizes the Gaussian densities directly (in higher dimensions, compute responsibilities in log space with logsumexp to avoid underflow). The midpoint `x = 1.0` splits `0.5 / 0.5` between both Gaussians while `x = 0.0` leans `0.881` toward component 0. In the full M-step, each component claims effective weight `N_k = 1.5`, shifting means inward from `[0.0, 2.0]` to `[0.492, 1.508]` and updating variances from `[1.0, 1.0]` to `[0.409, 0.409]`. [src:cs229] [src:murphy-pml]
```

## Trace

```quarry-trace
caption: Contrast k-means with Gaussian Mixture Models (EM) [src:murphy-pml]
columns:
- Feature
- k-means
- GMM with EM
rows:
- cells:
  - Cluster assignment
  - Hard (single cluster ID)
  - Soft posterior probabilities r_ik
  text: GMM captures boundary uncertainty instead of forcing every ambiguous row into one bin. [src:murphy-pml]
- cells:
  - Cluster shape
  - Convex polyhedral Voronoi cells
  - Gaussian component density contours are ellipsoids determined by Σ_k (ellipses in 2D) [src:murphy-pml]
  text: k-means partitions space into convex polyhedral Voronoi cells (which can be unbounded) and its objective favors compact, roughly spherical groups of comparable spread, while full GMM covariances adapt to stretched, rotated, and unequal-size clusters. [src:sklearn-gmm]
- cells:
  - Model selection
  - Elbow + silhouette
  - BIC / AIC / held-out log-likelihood
  text: Because a GMM defines a density `p(x)`, held-out log-likelihood measures predictive fit and BIC combines maximized training log-likelihood with a penalty for the number of fitted parameters. [src:sklearn-gmm]
```

## The trap

In unconstrained maximum-likelihood GMMs, a single Gaussian component can collapse onto one training point (`μ_k = x_i`, `Σ_k → 0`), driving its likelihood density toward `+∞` (a **singularity**). Libraries guard against this by adding a tiny positive diagonal floor `reg_covar` (for example `1e-6`) to every covariance matrix during the M-step. [src:murphy-pml] [src:sklearn-gmm]

## Quick checks

```quarry-quick
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/em-monotone
  q: How does the observed-data log-likelihood behave at each exact Expectation-Maximization (EM) iteration?
  a: Each exact EM iteration leaves the observed-data log-likelihood unchanged or increases it, though this alone does not guarantee convergence to a local maximum.
  why: Because different initializations can settle at different stationary points or local optima, multiple random or k-means++ restarts are commonly compared.
  cite: cs229
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/kmeans-as-gmm-limit
  q: Under what limit do GMM soft responsibilities converge to hard nearest-centroid assignments like k-means?
  a: With a shared spherical covariance `Σ_k = σ² I` and fixed positive mixing weights, responsibilities concentrate on the nearest centroid as `σ → 0`, provided the nearest centroid is unique.
  why: Squared Euclidean distance to the nearest mean dominates the Gaussian exponent in the small-variance limit.
  cite: murphy-pml
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/covariance-singularity
  q: Why does scikit-learn's `GaussianMixture` add a small `reg_covar` value to covariance diagonals?
  a: To prevent a component from collapsing onto a single point with zero variance, which would make the Gaussian density diverge to infinity and produce a singular covariance matrix.
  why: A tiny diagonal floor keeps `Σ_k` strictly positive definite and invertible during EM updates.
  cite: sklearn-gmm
```
