---
id: "3a14304f-74cb-5ab7-bd85-f32cd622870a"
slug: k-means-and-hierarchical-clustering
title: k-means and hierarchical clusters
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering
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
  - id: sklearn-cluster
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Clustering'
    url: https://scikit-learn.org/stable/modules/clustering.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: google-mlcc
    publisher: Google Developers
    title: 'Google Machine Learning Crash Course: Clustering'
    url: https://developers.google.com/machine-learning/crash-course
    accessed: "2026-12-09"
    license: CC BY 4.0
---

# k-means and hierarchical clusters

## In plain words

When labels `y` do not exist, **clustering** groups similar observations together based on feature geometry. **k-means** partitions `n` points into `K` clusters by minimizing **inertia** (within-cluster sum of squared Euclidean distances to each centroid `μ_k`). Lloyd's algorithm alternates two steps until assignments stop changing: assign every point to its nearest centroid, then recompute each centroid as the mean of its assigned points. Because the objective is non-convex, **k-means++** chooses the first centroid uniformly and samples each subsequent centroid with probability proportional to its squared distance to the nearest existing centroid; running multiple restarts allows comparing final inertia values across initializations and keeping the lowest-inertia partition. [src:islp] [src:sklearn-cluster]

Because inertia never increases as `K` increases (reaching `0` when `K = n`), you cannot pick the `K` with lowest inertia. Instead, inspect an **elbow plot** (looking for diminishing returns) alongside the **silhouette score** `(b − a) / max(a, b)`, which compares nearest-neighbor cluster distance `b` against intra-cluster cohesion `a` (a negative score `s < 0` means `b < a`, indicating a likely misassignment or overlapping groups), plus downstream domain interpretability. [src:sklearn-cluster] [src:google-mlcc]

When you want to inspect cluster structure across multiple granularities without choosing `K` upfront, **agglomerative hierarchical clustering** starts with each point as its own cluster and merges the two closest clusters repeatedly into a tree (**dendrogram**). The **linkage** rule shapes the resulting groups: **Ward linkage** minimizes variance increases (compact spherical groups), **complete linkage** keeps maximum diameters tight, and **single linkage** can trace long chains. [src:islp] [src:sklearn-cluster]

## Picture

```quarry-visual
caption: This scatter plot illustrates three compact groups around their centroids (2, 2), (5, 8), and (9, 3). [src:islp]
alt: A scatter plot of 2D feature coordinates showing three distinct compact point clusters labeled C1 (bottom-left around x=2, y=2), C2 (top-center around x=5, y=8), and C3 (bottom-right around x=9, y=3). [src:islp]
drawing:
  kind: vega_lite
  params:
    spec:
      title: k-means clusters in 2D space
      data:
        values:
        - x: 1
          "y": 2
          c: C1
        - x: 2
          "y": 1
          c: C1
        - x: 2
          "y": 3
          c: C1
        - x: 3
          "y": 2
          c: C1
        - x: 4
          "y": 8
          c: C2
        - x: 5
          "y": 9
          c: C2
        - x: 5
          "y": 7
          c: C2
        - x: 6
          "y": 8
          c: C2
        - x: 8
          "y": 3
          c: C3
        - x: 9
          "y": 4
          c: C3
        - x: 9
          "y": 2
          c: C3
        - x: 10
          "y": 3
          c: C3
      mark: point
      encoding:
        x:
          field: x
          type: quantitative
          title: Feature 1
        "y":
          field: "y"
          type: quantitative
          title: Feature 2
        color:
          field: c
          type: nominal
  alt: A scatter plot of 2D feature coordinates showing three distinct compact point clusters labeled C1 (bottom-left around x=2, y=2), C2 (top-center around x=5, y=8), and C3 (bottom-right around x=9, y=3). [src:islp]
```

![A scatter plot of 2D feature coordinates showing three distinct compact point clusters labeled C1 (bottom-left around x=2, y=2), C2 (top-center around x=5, y=8), and C3 (bottom-right around x=9, y=3).](./assets/diagrams/k-means-and-hierarchical-clustering-picture-1.svg)

## Why it works

Clustering is used for customer segmentation, anomaly screening, and exploratory data inspection when labeled targets are unavailable. [src:google-mlcc] Comparing k-means with hierarchical clustering puts geometric assumptions, such as equal spherical spreads and feature scaling, side by side before interpreting cluster IDs. [src:islp]

## The rule

Standardize numeric features before Euclidean clustering when columns have different units or scales, initialize k-means with `k-means++` across multiple restarts, and evaluate candidate `K` using silhouette scores and domain interpretability rather than raw inertia alone. [src:sklearn-cluster] [src:islp]

## How to do it

1. Scale numeric features with `StandardScaler` when columns use different units so one large-unit column does not dictate distance calculations. [src:google-mlcc]
2. Fit `KMeans(n_clusters=K, init="k-means++", n_init=10, random_state=42)` separately for each candidate `K` (for example `2` to `8`), keeping the lowest-inertia restart within each `K`. [src:sklearn-cluster]
3. Plot both inertia (elbow) and `silhouette_score` across `K` to identify well-separated groupings. [src:sklearn-cluster]
4. If you scaled features in step 1, apply `scaler.inverse_transform(...)` to inspect cluster centroids in original units. [src:google-mlcc]
5. Use `AgglomerativeClustering(n_clusters=None, distance_threshold=0, linkage="ward")` on moderate datasets to build the full merge tree (`children_` and `distances_`) for plotting a dendrogram without fixing `K` upfront. [src:islp] [src:sklearn-cluster]

## Worked example

```quarry-example
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/inertia-and-silhouette-check
  title: Compute exact k-means centroids, total inertia, and one point's silhouette score
  code: |-
    import numpy as np

    cluster_a = np.array([[0.0, 0.0], [0.0, 2.0]])
    cluster_b = np.array([[7.0, 0.0], [9.0, 0.0]])

    mu_a = cluster_a.mean(axis=0)
    mu_b = cluster_b.mean(axis=0)
    inertia_a = np.sum((cluster_a - mu_a) ** 2)
    inertia_b = np.sum((cluster_b - mu_b) ** 2)

    # Silhouette score for p0 = (0, 0) in Cluster A
    p0 = cluster_a[0]
    a_dist = np.linalg.norm(p0 - cluster_a[1])
    b_dist = np.mean([np.linalg.norm(p0 - pt) for pt in cluster_b])
    sil = (b_dist - a_dist) / max(a_dist, b_dist)

    print(f"mu_A={mu_a.tolist()}, mu_B={mu_b.tolist()}, total inertia={inertia_a + inertia_b:.1f}")
    print(f"p0=(0,0): a={a_dist:.1f}, b={b_dist:.1f}, silhouette={sil:.3f}")
  stdin: ""
  output: |
    mu_A=[0.0, 1.0], mu_B=[8.0, 0.0], total inertia=4.0
    p0=(0,0): a=2.0, b=8.0, silhouette=0.750
  text: On these already comparable 2D coordinates, Cluster A centers at `(0.0, 1.0)` and Cluster B at `(8.0, 0.0)`, giving total squared distance inertia `4.0`. For point `(0, 0)`, its intra-cluster distance `a = 2.0` is far smaller than its average distance `b = 8.0` to Cluster B, yielding a silhouette score of `(8 − 2) / 8 = 0.750`. [src:sklearn-cluster] [src:islp]
```

## Trace

```quarry-trace
caption: Match clustering algorithms to dataset shape and size [src:sklearn-cluster]
columns:
- Algorithm
- Cluster geometry
- Scale and caveat
rows:
- cells:
  - k-means (k-means++)
  - Equal-variance spherical
  - '`O(n K d)` per Lloyd iteration (`O(T n K d)` for `T` iterations); sensitive to outliers [src:sklearn-cluster]'
  text: Euclidean means pull toward outliers and struggle with elongated or concentric shapes. [src:sklearn-cluster]
- cells:
  - Hierarchical (Ward)
  - Compact nested merges
  - Dense implementations can require `O(n²)` memory on very large datasets [src:sklearn-cluster]
  text: Standard dense implementations can require `O(n²)` memory (depending on implementation and connectivity constraints), limiting very large datasets; produces a full dendrogram to cut at any height. [src:islp] [src:sklearn-cluster]
- cells:
  - Hierarchical (Single)
  - Arbitrary connected chains
  - Vulnerable to noisy bridge points
  text: A few stray points between two clusters can fuse them prematurely into one chain. [src:islp]
```

## The trap

Running k-means on unstandardized features (for example annual income in tens of thousands beside age in decades) makes the high-variance column control 99% of every Euclidean distance, effectively clustering on one variable alone. Because Euclidean nearest-centroid assignment partitions space into convex polyhedral Voronoi cells (which are isotropic around centroids in Euclidean distance), elongated ellipses or uneven cluster sizes often split badly under k-means. [src:google-mlcc] [src:sklearn-cluster]

## Quick checks

```quarry-quick
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/why-not-min-inertia
  q: Why can you not choose the best number of clusters `K` by picking the `K` with the lowest k-means inertia?
  a: Adding another centroid never increases inertia; inertia falls monotonically to `0` at `K = n` (one cluster per data point), memorizing every row.
  why: Selecting `K` requires balancing compactness against separation (silhouette) and parsimony (elbow).
  cite: sklearn-cluster
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/kmeans-plus-plus
  q: How does `k-means++` initialization differ from picking `K` starting centroids uniformly at random?
  a: After choosing the first seed uniformly, `k-means++` samples each subsequent seed with probability proportional to its squared distance to the nearest chosen seed, spreading seeds across regions.
  why: Uniform random seeding frequently places two starting centroids inside one dense cluster while leaving another cluster unseeded.
  cite: sklearn-cluster
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/negative-silhouette
  q: What does a negative silhouette score (`s < 0`) tell you about a data point's cluster assignment?
  a: The point is closer on average to the nearest neighboring cluster (`b < a`) than to its own assigned cluster, indicating a likely misassignment or overlapping groups.
  why: Silhouette equals `(b − a) / max(a, b)`, which is negative whenever `b < a`.
  cite: islp
```
