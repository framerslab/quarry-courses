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
  - id: bu-gmm
    publisher: Boston University
    title: 'DS701 Tools for Data Science: Soft Clustering with Gaussian Mixture Models'
    url: https://ds701.cds.bu.edu/06-Clustering-III-GMM-EM.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: handbook-gmm
    publisher: O'Reilly Media / Jake VanderPlas
    title: 'Python Data Science Handbook: In Depth: Gaussian Mixture Models'
    url: https://jakevdp.github.io/PythonDataScienceHandbook/05.12-gaussian-mixtures.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND
  - id: mathworks-gmm
    publisher: MathWorks
    title: 'Statistics and Machine Learning Toolbox: Cluster Data Using Gaussian Mixture Model'
    url: https://www.mathworks.com/help/stats/clustering-using-gaussian-mixture-models.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cs229
    publisher: Stanford University
    title: CS229 Lecture Notes
    url: https://cs229.stanford.edu/main_notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "11. EM algorithms"
  - id: em-monograph
    publisher: M. R. Gupta and Y. Chen (Foundations and Trends in Signal Processing)
    title: Theory and Use of the EM Algorithm
    url: https://mayagupta.org/publications/EMbookGuptaChen2010.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: kulis-jordan
    publisher: B. Kulis and M. I. Jordan (arXiv)
    title: 'Revisiting k-means: New Algorithms via Bayesian Nonparametrics'
    url: https://arxiv.org/pdf/1111.0352
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution licence
    section: "2.1 Gaussian Mixture Models and k-means"
  - id: sklearn-gmm
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Gaussian Mixture Models'
    url: https://scikit-learn.org/stable/modules/mixture.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-gaussianmixture
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: GaussianMixture'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.mixture.GaussianMixture.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-gmm-selection
    publisher: scikit-learn Developers
    title: 'scikit-learn Examples: Gaussian Mixture Model Selection'
    url: https://scikit-learn.org/stable/auto_examples/mixture/plot_gmm_selection.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-outliers
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Novelty and Outlier Detection'
    url: https://scikit-learn.org/stable/modules/outlier_detection.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: stan-mixtures
    publisher: Stan Development Team
    title: 'Stan User''s Guide: Finite Mixtures'
    url: https://mc-stan.org/docs/stan-users-guide/finite-mixtures.html
    accessed: "2026-12-24"
    license: CC BY-ND 4.0
  - id: amelia-mi
    publisher: The Comprehensive R Archive Network (CRAN)
    title: 'Amelia: Introduction to Multiple Imputation'
    url: https://cran.r-project.org/web/packages/Amelia/vignettes/intro-mi.html
    accessed: "2026-12-24"
    license: GPL (>= 2)
  - id: bu-kmeans
    publisher: Boston University
    title: 'DS701 Tools for Data Science: Recap: k-Means Clustering'
    url: https://ds701.cds.bu.edu/03-Clustering-I-kmeans-recap.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cmu-kmeans
    publisher: Carnegie Mellon University
    title: 'Data Mining 36-462/36-662: Clustering 1: K-means, K-medoids'
    url: https://www.stat.cmu.edu/~ryantibs/datamining/lectures/04-clus1.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: scipy-spatial
    publisher: The SciPy community
    title: 'SciPy User Guide: Spatial Data Structures and Algorithms (scipy.spatial)'
    url: https://docs.scipy.org/doc/scipy/tutorial/spatial.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: Voronoi diagrams
---

# Gaussian mixtures and EM

## In plain words

Hard clustering forces every border point into one group, even where clusters overlap, and Euclidean k-means struggles when clusters stretch into tilted ellipses. [src:mathworks-gmm] [src:handbook-gmm] A **Gaussian Mixture Model (GMM)** models the data distribution as a weighted sum of `K` multivariate Gaussians: `p(x) = ∑_k π_k · N(x | μ_k, Σ_k)`, where mixing weights `π_k ≥ 0` sum to 1, `μ_k` is each component's mean, and covariance matrix `Σ_k` controls its elliptical shape and orientation. [src:bu-gmm] [src:mathworks-gmm]

Because the true cluster label `z_i` of each observation is unobserved (**latent**), maximizing log-likelihood `∑_i log(∑_k π_k N(x_i | μ_k, Σ_k))` directly has no closed form. [src:cs229] [src:bu-gmm] **Expectation-Maximization (EM)** alternates two steps. In the **E-step**, compute each component's soft posterior **responsibility** `r_{ik} = P(z_i = k | x_i)` via Bayes' rule. In the **M-step**, update each mixing weight `π_k`, mean `μ_k`, and covariance `Σ_k` as responsibility-weighted averages across all points. [src:bu-gmm] [src:handbook-gmm]

Each exact EM iteration leaves the observed-data log-likelihood unchanged or increases it (without guaranteeing convergence to a local maximum). [src:em-monograph] With shared spherical covariance `Σ_k = σ² I` and fixed positive mixing weights as `σ → 0`, responsibilities concentrate on the unique nearest centroid, matching hard k-means assignment. [src:kulis-jordan] To select component count `K`, compare candidate models by minimizing **BIC** or **AIC** (which add a parameter-count penalty to negative log-likelihood) or maximizing held-out log-likelihood. [src:mathworks-gmm] [src:handbook-gmm]

## Picture

```quarry-visual
caption: EM alternates E-step soft responsibilities and M-step weighted parameter updates. [src:handbook-gmm]
alt: A cycle flowchart starting from Init params, flowing into E-step (compute soft responsibilities r_ik), then M-step (update weights, means, covariances), then a LogL flat? diamond that tests convergence; No loops back to E-step and Yes exits to Final GMM.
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
  alt: A cycle flowchart starting from Init params, flowing into E-step (compute soft responsibilities r_ik), then M-step (update weights, means, covariances), then a LogL flat? diamond that tests convergence; No loops back to E-step and Yes exits to Final GMM.
```

![A cycle flowchart starting from Init params, flowing into E-step (compute soft responsibilities r_ik), then M-step (update weights, means, covariances), then a LogL flat? diamond that tests convergence; No loops back to E-step and Yes exits to Final GMM.](./assets/diagrams/gaussian-mixtures-and-em-picture-1.svg)

## Why it works

GMMs return soft component membership probabilities `P(z_i = k | x_i)` and per-point log-densities `log p(x)` rather than hard cluster IDs alone. [src:handbook-gmm] [src:sklearn-gaussianmixture] The EM latent-variable template also appears in missing-data imputation, Hidden Markov Models, and variational inference. [src:em-monograph] [src:amelia-mi] [src:sklearn-gmm]

## The rule

Use `GaussianMixture` when clusters are elliptical, unequal in spread, or overlapping. [src:mathworks-gmm] [src:bu-gmm] [src:handbook-gmm] Choose `n_components` and `covariance_type` by the lowest BIC or the highest held-out log-likelihood. [src:sklearn-gmm-selection] [src:handbook-gmm]

## How to do it

1. Standardize features. For each candidate component count `K` and covariance type, configure a model such as `GaussianMixture(n_components=K, covariance_type="full", init_params="kmeans", n_init=5)`, so each of its 5 restarts runs EM from k-means seeds. [src:sklearn-gaussianmixture]
2. In the E-step, compute `r_{ik} = π_k N(x_i | μ_k, Σ_k) / ∑_j π_j N(x_i | μ_j, Σ_j)` in log-space (`logsumexp`) for numerical stability. [src:bu-gmm] [src:stan-mixtures]
3. In the M-step of a `full` covariance model, compute effective cluster count `N_k = ∑_i r_{ik}`, then update `π_k = N_k / n`, `μ_k = (1/N_k) ∑_i r_{ik} x_i`, and, with the new `μ_k`, `Σ_k = (1/N_k) ∑_i r_{ik} (x_i − μ_k)(x_i − μ_k)^T`. [src:bu-gmm] The other covariance types restrict that last update: `diag` keeps only its diagonal, `spherical` averages the diagonal, and `tied` pools one matrix across components.
4. After EM completes across restarts (keeping the highest-log-likelihood fit for each model), compare `gmm.bic(X)` across candidate component counts `K` and covariance types (`full`, `tied`, `diag`, `spherical`). [src:sklearn-gaussianmixture] [src:sklearn-gmm-selection]
5. Use `gmm.predict_proba(X)` for soft memberships and `gmm.score_samples(X)` to flag low-density outliers. [src:handbook-gmm] [src:sklearn-gaussianmixture] [src:sklearn-outliers]

## Worked example

```quarry-example
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/one-em-iteration-1d
  title: Run one exact E-step and M-step for a 1D two-component Gaussian Mixture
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
  text: For this 1D toy dataset, the example computes and normalizes the Gaussian densities directly (in higher dimensions, compute responsibilities in log space with logsumexp to avoid underflow). [src:stan-mixtures] The midpoint `x = 1.0` splits `0.5 / 0.5` between both Gaussians while `x = 0.0` leans `0.881` toward component 0. In the full M-step, each component claims effective weight `N_k = 1.5`, shifting means inward from `[0.0, 2.0]` to `[0.492, 1.508]` and updating variances from `[1.0, 1.0]` to `[0.409, 0.409]`.
```

## Trace

```quarry-trace
caption: Contrast k-means with Gaussian Mixture Models (EM)
columns:
- Feature
- k-means
- GMM with EM
rows:
- cells:
  - Cluster assignment
  - Hard (single cluster ID)
  - Soft posterior probabilities r_ik
  text: GMM captures boundary uncertainty instead of forcing every ambiguous row into one bin. [src:handbook-gmm]
- cells:
  - Cluster shape
  - Convex polyhedral Voronoi cells
  - Gaussian component density contours are ellipsoids determined by Σ_k (ellipses in 2D) [src:mathworks-gmm] [src:cs229]
  text: The k-means cells can be unbounded, [src:cmu-kmeans] [src:scipy-spatial] and the k-means objective favors compact, roughly spherical groups of comparable spread, [src:bu-kmeans] while full GMM covariances adapt to stretched, rotated, and unequal-size clusters. [src:mathworks-gmm] [src:handbook-gmm]
- cells:
  - Model selection
  - Elbow + silhouette
  - BIC / AIC / held-out log-likelihood
  text: Because a GMM defines a density `p(x)`, held-out log-likelihood measures predictive fit and BIC combines maximized training log-likelihood with a penalty for the number of fitted parameters. [src:handbook-gmm] [src:mathworks-gmm]
```

## The trap

In unconstrained maximum-likelihood GMMs, a single Gaussian component can collapse onto one training point (`μ_k = x_i`, `Σ_k → 0`), driving its likelihood density toward `+∞` (a **singularity**). [src:em-monograph] [src:sklearn-gmm] Libraries guard against this by adding a tiny positive diagonal floor `reg_covar` (for example `1e-6`) to every covariance matrix. [src:sklearn-gaussianmixture] [src:mathworks-gmm]

## Quick checks

```quarry-quick
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/em-monotone
  q: How does the observed-data log-likelihood behave at each exact Expectation-Maximization (EM) iteration?
  a: Each exact EM iteration leaves the observed-data log-likelihood unchanged or increases it, though this alone does not guarantee convergence to a local maximum.
  why: The E-step builds a lower bound that touches the log-likelihood at the current parameters, and the M-step moves to the parameters that maximize that bound.
  cite: cs229
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/kmeans-as-gmm-limit
  q: Under what limit do GMM soft responsibilities converge to hard nearest-centroid assignments like k-means?
  a: With a shared spherical covariance `Σ_k = σ² I` and fixed positive mixing weights, responsibilities concentrate on the nearest centroid as `σ → 0`, provided the nearest centroid is unique.
  why: Squared Euclidean distance to the nearest mean dominates the Gaussian exponent in the small-variance limit.
  cite: kulis-jordan
- id: machine-learning/unsupervised-learning-and-embeddings/gaussian-mixtures-and-em/covariance-singularity
  q: Why does scikit-learn's `GaussianMixture` add a small `reg_covar` value to covariance diagonals?
  a: To prevent a component from collapsing onto a single point with zero variance, which would make the Gaussian density diverge to infinity and produce a singular covariance matrix.
  why: A tiny diagonal floor keeps `Σ_k` strictly positive definite and invertible during EM updates.
  cite: sklearn-gmm
```
