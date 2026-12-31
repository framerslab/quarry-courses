---
id: "5419afda-243a-5694-bd63-c1344e39c0c0"
slug: overview
title: Unsupervised learning and embeddings
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/unsupervised-learning-and-embeddings
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - k-means-and-hierarchical-clustering
  - gaussian-mixtures-and-em
  - pca-svd-and-dimensionality-reduction
---

# Unsupervised learning and embeddings

## The story

Discover unlabeled group structure with k-means and hierarchical clustering, model elliptical overlapping clusters with Gaussian Mixture Models and Expectation-Maximization, and compress high-dimensional data with PCA, SVD, and dense embeddings.

## Vocabulary

```quarry-vocab
- id: inertia
  term: inertia (within-cluster SSE)
  plain: The sum of squared Euclidean distances from every data point to its assigned cluster centroid, minimized locally by k-means.
- id: silhouette-score
  term: silhouette score
  plain: A cluster-quality metric comparing a point's average distance within its assigned cluster against its distance to the nearest neighboring cluster.
- id: gaussian-mixture-model
  term: Gaussian Mixture Model (GMM)
  plain: A probabilistic latent-variable model expressing data as a weighted sum of K multivariate Gaussian components, assigning soft posterior responsibilities.
- id: expectation-maximization
  term: Expectation-Maximization (EM)
  plain: An alternating iterative algorithm that computes latent posterior responsibilities (E-step) and updates parameters to maximize expected log-likelihood (M-step).
- id: principal-component
  term: principal component
  plain: A unit direction along which centered data vary most among the directions at right angles to the earlier components. The components are the right singular vectors of the centered data matrix.
```
