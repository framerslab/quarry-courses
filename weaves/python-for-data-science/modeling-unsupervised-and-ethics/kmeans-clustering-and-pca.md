---
id: b25263a2-9307-5016-8524-a94d92f71e2d
slug: kmeans-clustering-and-pca
title: k-means clustering, scaling, and PCA
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/modeling-unsupervised-and-ethics/kmeans-clustering-and-pca
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sklearn-cluster
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Clustering (k-means, hierarchical, silhouette)'
    url: https://scikit-learn.org/stable/modules/clustering.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-pca
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Principal component analysis (PCA)'
    url: https://scikit-learn.org/stable/modules/decomposition.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: timbers-ds
    publisher: CRC Press / Chapman & Hall
    title: 'Data Science: A First Introduction (Python Edition)'
    url: https://python.datasciencebook.ca/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: mit-60002
    publisher: Massachusetts Institute of Technology
    title: 'MIT OCW 6.0002: Introduction to Computational Thinking and Data Science'
    url: https://ocw.mit.edu/courses/6-0002-introduction-to-computational-thinking-and-data-science-fall-2016/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
---

# k-means clustering, scaling, and PCA

## In plain words

**Unsupervised learning** discovers structure in unlabeled feature matrices without a target column `y`. **k-means** and **hierarchical clustering** partition points into similarity groups based on distance, while **principal component analysis (PCA)** projects high-dimensional numeric features onto orthogonal axes capturing maximum variance for visualization, denoising, and compression. [src:sklearn-cluster] [src:sklearn-pca]

Because both k-means (minimizing within-cluster squared Euclidean distance, called **inertia**) and PCA (maximizing projected feature variance) depend directly on feature scale, choose feature scaling that reflects how much each feature should influence distances or variance (`StandardScaler` is a common choice when columns use different units and equalizing variances is appropriate). In k-means, each step assigns every point to its nearest centroid using straight Euclidean **Voronoi boundaries** in `O(n * k * d)` time per iteration, whereas agglomerative hierarchical clustering builds a nested tree (**dendrogram**) without fixing `k` upfront by merging closest pairs (an unconstrained implementation can require quadratic time and memory, with costs depending on linkage, implementation, and connectivity). [src:sklearn-cluster] [src:mit-60002]

Choosing `k` in k-means has no ground-truth label: plot inertia across `k` (looking for a diminishing-returns **elbow**), compute **silhouette scores** (`silhouette_score`, ranging from `-1` to `+1`), and check whether clusters correspond to meaningful domain segments. For PCA (`PCA(n_components=2)`), inspect `explained_variance_ratio_` and `components_` loadings to see how much variance the top components retain and which original features load onto them before interpreting a 2D scatter projection. [src:sklearn-pca] [src:timbers-ds]

## Picture

```quarry-visual
caption: Illustrative 2D PCA projection separating three synthetic k-means clusters. [src:sklearn-pca]
alt: 'Illustrative scatter plot titled Example: standardized PCA clusters across PC1 and PC2 showing three synthetic point groups labeled C1 at lower left, C2 at top center, and C3 at lower right. [src:sklearn-pca]'
text: Visualizing k-means cluster assignments in 2D PCA coordinates checks whether clusters form compact, separated groups in that projection. [src:sklearn-cluster]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: standardized PCA clusters'
      data:
        values:
        - pc1: -2.4
          pc2: -1.2
          grp: C1
        - pc1: -1.9
          pc2: -0.8
          grp: C1
        - pc1: -2.1
          pc2: -1.6
          grp: C1
        - pc1: -0.3
          pc2: 1.8
          grp: C2
        - pc1: 0.2
          pc2: 2.2
          grp: C2
        - pc1: 0.5
          pc2: 1.6
          grp: C2
        - pc1: 2.1
          pc2: -0.9
          grp: C3
        - pc1: 2.5
          pc2: -1.3
          grp: C3
        - pc1: 1.8
          pc2: -1.5
          grp: C3
      mark: point
      encoding:
        x:
          field: pc1
          type: quantitative
          title: PC1 (example axis)
        "y":
          field: pc2
          type: quantitative
          title: PC2 (example axis)
        color:
          field: grp
          type: nominal
  alt: 'Illustrative color-coded scatter plot titled Example: standardized PCA clusters showing synthetic clusters C1 near (-2.1, -1.2), C2 near (0.1, 1.9), and C3 near (2.1, -1.2). [src:sklearn-pca]'
```

![Illustrative color-coded scatter plot titled Example: standardized PCA clusters showing synthetic clusters C1 near (-2.1, -1.2), C2 near (0.1, 1.9), and C3 near (2.1, -1.2).](./assets/diagrams/kmeans-clustering-and-pca-picture-1.svg)

## Why it works

Clustering and PCA summarize multi-column numeric tables into group assignments and lower-dimensional projections without labeled targets. [src:sklearn-cluster] Checking feature scaling, silhouette scores, and algorithmic scaling costs clarifies what geometric structure the algorithm extracts and what dataset sizes it fits. [src:sklearn-pca] [src:mit-60002]

## The rule

Choose feature scaling that reflects how much each feature should influence distances or variance (`StandardScaler` is a common choice when units differ and equalizing feature variances is appropriate); evaluate `k` using silhouette score, elbow curve, and domain interpretability (not inertia alone), and inspect the sum of explained variance ratios of the two plotted components (`pca.explained_variance_ratio_[:2].sum()`) before interpreting a 2D projection. [src:sklearn-cluster] [src:sklearn-pca]

## How to do it

1. Scale the feature matrix before clustering: compute `X_sc = StandardScaler().fit_transform(X)` for an exploratory matrix shared by `KMeans`, `silhouette_score`, and `PCA`, or wrap `StandardScaler()` ahead of `KMeans(n_clusters=3, n_init="auto", random_state=42)` inside a scikit-learn `Pipeline`, fit the pipeline on the reference data first (`pipe.fit(X)`), and then obtain the scaled matrix via `pipe[:-1].transform(X)` before scoring cluster separation. [src:sklearn-cluster]
2. Sweep candidate cluster counts (for example, `k = 2..8`): using the scaled feature matrix `X_sc` (from `StandardScaler().fit_transform(X)` or the fitted pipeline's scaler step), fit `km = KMeans(n_clusters=k, n_init="auto", random_state=42).fit(X_sc)`, read `labels = km.labels_`, and record both `km.inertia_` (elbow curve) and `silhouette_score(X_sc, labels)` to gauge cluster separation. [src:sklearn-cluster]
3. Select the chosen cluster count `k_best` from the elbow, silhouette scores, and domain fit (for example, `k_best = 3`), refit `km_final = KMeans(n_clusters=k_best, n_init="auto", random_state=42).fit(X_sc)`, and save the final cluster labels (`df["cluster"] = km_final.labels_`). [src:sklearn-cluster]
4. Fit `PCA(n_components=2)` on `X_sc`, inspect `explained_variance_ratio_` and `components_` loadings, and scatter-plot PC1 vs PC2 colored by those final cluster labels (`km_final.labels_`). [src:sklearn-pca]
5. Profile each cluster back in original unscaled units using those final cluster labels (`df.groupby("cluster").median()`) to compare feature medians across segments. [src:sklearn-cluster]
6. Use `AgglomerativeClustering` (hierarchical clustering) on small-to-medium datasets when you want a nested cluster tree without fixing `k` upfront. [src:sklearn-cluster]

## Worked example

```quarry-example
- id: python-for-data-science/modeling-unsupervised-and-ethics/kmeans-clustering-and-pca/scaled-kmeans-and-pca
  title: 'Alternate exploratory workflow: standardize, sweep k, profile segments, and check PCA variance'
  code: |-
    import pandas as pd
    from sklearn.cluster import KMeans
    from sklearn.decomposition import PCA
    from sklearn.metrics import silhouette_score
    from sklearn.preprocessing import StandardScaler

    df = pd.DataFrame({
        "visits": [10, 12, 11, 50, 52, 48, 85, 88, 82],
        "spend_usd": [500, 520, 490, 100, 110, 95, 800, 820, 790],
        "tenure_mo": [14, 16, 15, 3, 4, 2, 30, 34, 28],
    })
    X_sc = StandardScaler().fit_transform(df)
    sweep = {}
    for k in (2, 3, 4):
        km_k = KMeans(n_clusters=k, n_init=10, random_state=42).fit(X_sc)
        sweep[k] = (
            round(float(km_k.inertia_), 2),
            round(float(silhouette_score(X_sc, km_k.labels_)), 3),
        )
    km3 = KMeans(n_clusters=3, n_init=10, random_state=42).fit(X_sc)
    profiles = (
        df.assign(cluster=km3.labels_)
        .groupby("cluster")
        .median()
        .sort_values("visits")
        .reset_index(drop=True)
        .astype(int)
    )
    pca = PCA(n_components=2).fit(X_sc)
    var_ratio = [round(float(v), 3) for v in pca.explained_variance_ratio_]
    var_sum = round(float(pca.explained_variance_ratio_[:2].sum()), 3)
    print("sweep:", sweep)
    print("profiles:", profiles.to_dict("records"))
    print("var_ratio:", var_ratio, "sum:", var_sum)
  stdin: ""
  output: |
    sweep: {2: (7.28, 0.684), 3: (0.22, 0.912), 4: (0.07, 0.742)}
    profiles: [{'visits': 11, 'spend_usd': 500, 'tenure_mo': 15}, {'visits': 50, 'spend_usd': 100, 'tenure_mo': 3}, {'visits': 85, 'spend_usd': 800, 'tenure_mo': 30}]
    var_ratio: [0.772, 0.226] sum: 0.998
  text: This alternate exploratory workflow standardizes a single customer table once into `X_sc` so `KMeans`, `silhouette_score`, and `PCA` share the same scaled coordinates (use a `Pipeline` combining `StandardScaler` and `KMeans` when assigning future batches). Sweeping `k = 2, 3, 4` shows an elbow in `inertia_` (`7.28` -> `0.22` -> `0.07`) paired with the highest silhouette score at `k = 3` (`0.912`), grouping the unscaled medians profiles three distinct segments (low-visit mid-spend, mid-visit low-spend newer accounts, and high-visit high-spend long-tenure accounts), and checking `pca.explained_variance_ratio_[:2].sum()` confirms the 2D projection retains `99.8%` of standardized variance (`0.772` on PC1, `0.226` on PC2). [src:sklearn-cluster] [src:sklearn-pca]
```

## Trace

```quarry-trace
caption: Compare k-means, hierarchical clustering, and PCA [src:sklearn-cluster] [src:sklearn-pca]
columns:
- Method
- Output
- Key assumption / limit
rows:
- cells:
  - '`KMeans`'
  - '`k` flat cluster labels + centroids'
  - Squared-Euclidean objective favors compact, roughly spherical clusters; sensitive to scale and outliers
  text: The squared-Euclidean objective favors compact, roughly spherical clusters (cluster shapes can vary) and is sensitive to scale and outliers; minimum achievable inertia cannot increase as `k` grows and reaches 0 by `k = n`. [src:sklearn-cluster]
- cells:
  - '`AgglomerativeClustering`'
  - Nested hierarchy (dendrogram)
  - An unconstrained implementation can require quadratic time and memory, depending on linkage, implementation, and connectivity
  text: Builds a nested cluster tree without fixing `k` upfront; an unconstrained implementation can require quadratic time and memory, with costs depending on the linkage, implementation, and connectivity. [src:sklearn-cluster] [src:mit-60002]
- cells:
  - '`PCA`'
  - Orthogonal low-dim coordinates
  - Linear projection only; maximizes variance, not class separation
  text: High variance does not guarantee predictive relevance for a supervised label. [src:sklearn-pca]
```

## The trap

Do not pick `k` by minimizing k-means inertia directly: the minimum achievable inertia cannot increase as `k` grows and reaches `0` by `k = n` (every distinct point becomes its own cluster). Also inspect feature scaling before running PCA or k-means: on mixed units (`revenue_usd` vs `clicks`), raw variance can be dominated by the largest-unit column, and k-means assigns points via straight nearest-centroid Voronoi boundaries so curved ring or moon shapes call for density-based clustering (`DBSCAN`). [src:sklearn-cluster] [src:sklearn-pca]

## Quick checks

```quarry-quick
- id: python-for-data-science/modeling-unsupervised-and-ethics/kmeans-clustering-and-pca/qc-inertia-monotone
  q: Why can you NOT choose the best number of clusters `k` by picking the `k` with the lowest k-means `inertia_`?
  a: Because the minimum achievable inertia cannot increase as `k` grows and reaches `0` by `k = n` (one cluster per distinct point), minimizing inertia alone favors the largest allowed `k` or ties with it.
  why: Selecting `k` balances compactness against parsimony using silhouette scores, elbow curves, and domain interpretability (note that repeated points can create ties and separate runs can reach different local optima).
  cite: sklearn-cluster
- id: python-for-data-science/modeling-unsupervised-and-ethics/kmeans-clustering-and-pca/qc-pca-unscaled
  q: You run `PCA(n_components=2)` on unscaled columns `age` (20-70) and `home_value` (100,000-900,000) and see `explained_variance_ratio_[0] = 0.9999`. What does this tell you, and what should you check next?
  a: PC1 captures 99.99% of the raw variance. `home_value` is a plausible driver given its much larger numeric range, but the ratio alone does not identify PC1's direction; inspect `pca.components_` loadings (and consider `StandardScaler` if equalizing variances fits the task).
  why: PCA maximizes raw variance unless features are scaled, and loadings show how each original variable contributes to each principal component.
  cite: sklearn-pca
- id: python-for-data-science/modeling-unsupervised-and-ethics/kmeans-clustering-and-pca/qc-kmeans-nonconvex
  q: When two natural groups form concentric rings (one circle surrounding another), why does ordinary Euclidean k-means fail to separate them with `k = 2`?
  a: With two centroids, ordinary Euclidean k-means assigns each point to its nearest centroid across a straight Voronoi boundary, which cannot separate an inner ring from a surrounding outer ring.
  why: Concentric rings share the same center; non-convex shapes call for density-based (`DBSCAN`) or spectral clustering instead.
  cite: sklearn-cluster
```
