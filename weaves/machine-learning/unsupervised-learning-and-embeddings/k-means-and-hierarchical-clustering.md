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
  - id: bu-kmeans
    publisher: Boston University
    title: 'DS701 Tools for Data Science: Recap: k-Means Clustering'
    url: https://ds701.cds.bu.edu/03-Clustering-I-kmeans-recap.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: bu-hierarchical
    publisher: Boston University
    title: 'DS701 Tools for Data Science: Recap: Hierarchical Clustering'
    url: https://ds701.cds.bu.edu/04-Clustering-II-hierarchical-recap.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sklearn-cluster
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Clustering'
    url: https://scikit-learn.org/stable/modules/clustering.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: sklearn-kmeans
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: KMeans'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-silhouette
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: silhouette_score'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-agglomerative
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: AgglomerativeClustering'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-standardscaler
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: StandardScaler'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: kmeans-pp
    publisher: D. Arthur and S. Vassilvitskii (SODA 2007)
    title: 'k-means++: The Advantages of Careful Seeding'
    url: https://theory.stanford.edu/~sergei/papers/kMeansPP-soda.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cs229
    publisher: Stanford University
    title: CS229 Lecture Notes
    url: https://cs229.stanford.edu/main_notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "10. Clustering and the k-means algorithm"
  - id: cmu-kmeans
    publisher: Carnegie Mellon University
    title: 'Data Mining 36-462/36-662: Clustering 1: K-means, K-medoids'
    url: https://www.stat.cmu.edu/~ryantibs/datamining/lectures/04-clus1.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: vmls
    publisher: Cambridge University Press
    title: 'Introduction to Applied Linear Algebra: Vectors, Matrices, and Least Squares'
    url: https://web.stanford.edu/~boyd/vmls/vmls.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "4.3 The k-means algorithm"
  - id: google-mlcc
    publisher: Google Developers
    title: 'Clustering course: What is clustering?'
    url: https://developers.google.com/machine-learning/clustering/overview
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-evaluate-clusters
    publisher: Google Developers
    title: 'Clustering course: Evaluating results'
    url: https://developers.google.com/machine-learning/clustering/kmeans/evaluate-results
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-kmeans-limits
    publisher: Google Developers
    title: 'Clustering course: k-means advantages and disadvantages'
    url: https://developers.google.com/machine-learning/clustering/kmeans/advantages-disadvantages
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: r-hclust
    publisher: The R Project
    title: 'R manual: hclust: Hierarchical Clustering'
    url: https://stat.ethz.ch/R-manual/R-devel/library/stats/html/hclust.html
    accessed: "2026-12-24"
    license: GPL-2 | GPL-3
---

# k-means and hierarchical clusters

## In plain words

When labels `y` do not exist, **clustering** groups similar observations together based on feature geometry. **k-means** partitions `n` points into `K` clusters by minimizing **inertia** (within-cluster sum of squared Euclidean distances to each centroid `μ_k`). [src:bu-kmeans] [src:sklearn-cluster] Lloyd's algorithm alternates two steps until assignments stop changing: assign every point to its nearest centroid, then recompute each centroid as the mean of its assigned points. [src:kmeans-pp] Because the objective is non-convex, **k-means++** chooses the first centroid uniformly and samples each subsequent centroid with probability proportional to its squared distance to the nearest existing centroid; running multiple restarts allows comparing final inertia values across initializations and keeping the lowest-inertia partition. [src:kmeans-pp] [src:cs229]

The lowest possible inertia never increases as `K` increases (it reaches `0` when `K = n`), so you cannot pick `K` by the lowest inertia. [src:bu-kmeans] Instead, inspect an **elbow plot** (looking for diminishing returns) alongside the **silhouette score** `(b − a) / max(a, b)`, which compares nearest-neighbor cluster distance `b` against intra-cluster cohesion `a` (a negative score `s < 0` means `b < a`, so the point probably sits in the wrong cluster, while a score near `0` marks overlapping groups, and a point alone in its cluster is given `0`), plus downstream domain interpretability. [src:bu-kmeans] [src:sklearn-silhouette] [src:google-evaluate-clusters]

When you want to inspect cluster structure across multiple granularities without choosing `K` upfront, **agglomerative hierarchical clustering** starts with each point as its own cluster and merges the two closest clusters repeatedly into a tree (**dendrogram**). [src:bu-hierarchical] The **linkage** rule shapes the resulting groups: **Ward linkage** minimizes variance increases (compact spherical groups), **complete linkage** keeps maximum diameters tight, and **single linkage** can trace long chains. [src:sklearn-cluster] [src:r-hclust] [src:bu-hierarchical]

## Picture

```quarry-visual
caption: This scatter plot illustrates three compact groups around their centroids (2, 2), (5, 8), and (9, 3).
alt: A scatter plot of 2D feature coordinates showing three distinct compact point clusters labeled C1 (bottom-left around x=2, y=2), C2 (top-center around x=5, y=8), and C3 (bottom-right around x=9, y=3).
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
  alt: A scatter plot of 2D feature coordinates showing three distinct compact point clusters labeled C1 (bottom-left around x=2, y=2), C2 (top-center around x=5, y=8), and C3 (bottom-right around x=9, y=3).
```

![A scatter plot of 2D feature coordinates showing three distinct compact point clusters labeled C1 (bottom-left around x=2, y=2), C2 (top-center around x=5, y=8), and C3 (bottom-right around x=9, y=3).](./assets/diagrams/k-means-and-hierarchical-clustering-picture-1.svg)

## Why it works

Clustering is used for customer segmentation, anomaly screening, and exploratory data inspection when labeled targets are unavailable. [src:google-mlcc] [src:bu-kmeans] Comparing k-means with hierarchical clustering puts geometric assumptions, such as equal spherical spreads and feature scaling, side by side before interpreting cluster IDs. [src:bu-kmeans] [src:bu-hierarchical]

## The rule

Standardize features of different scales before Euclidean clustering. [src:bu-kmeans] Run `k-means++` with several restarts, [src:sklearn-cluster] and choose `K` by silhouette scores and domain sense rather than by inertia alone. [src:bu-kmeans] [src:google-evaluate-clusters]

## How to do it

1. Scale numeric features with `StandardScaler` when columns use different units so one large-unit column does not dictate distance calculations. [src:sklearn-standardscaler] [src:bu-kmeans]
2. Fit `KMeans(n_clusters=K, init="k-means++", n_init=10, random_state=42)` separately for each candidate `K` (for example `2` to `8`), keeping the lowest-inertia restart within each `K`. For each seed after the first, scikit-learn draws several candidates by the `k-means++` rule and keeps the one that lowers inertia most. [src:sklearn-kmeans] [src:bu-kmeans]
3. Plot both inertia (elbow) and `silhouette_score` across `K` to identify well-separated groupings. The silhouette score needs at least 2 clusters and fewer clusters than rows. [src:bu-kmeans] [src:sklearn-cluster] [src:sklearn-silhouette]
4. If you scaled features in step 1, apply `scaler.inverse_transform(...)` to `cluster_centers_` to read the centroids in original units. [src:sklearn-standardscaler]
5. Use `AgglomerativeClustering(n_clusters=None, distance_threshold=0, linkage="ward")` on moderate datasets to build the full merge tree (`children_` and `distances_`) for plotting a dendrogram without fixing `K` upfront. [src:sklearn-agglomerative] [src:sklearn-cluster]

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
  text: On these already comparable 2D coordinates, Cluster A centers at `(0.0, 1.0)` and Cluster B at `(8.0, 0.0)`, giving total squared distance inertia `4.0`. For point `(0, 0)`, its intra-cluster distance `a = 2.0` is far smaller than its average distance `b = 8.0` to Cluster B, yielding a silhouette score of `(8 − 2) / 8 = 0.750`.
```

## Trace

```quarry-trace
caption: Match clustering algorithms to dataset shape and size
columns:
- Algorithm
- Cluster geometry
- Scale and caveat
rows:
- cells:
  - k-means (k-means++)
  - Equal-variance spherical
  - '`O(n K d)` per Lloyd iteration (`O(T n K d)` for `T` iterations); sensitive to outliers [src:vmls] [src:sklearn-kmeans] [src:google-kmeans-limits]'
  text: Euclidean means pull toward outliers and struggle with elongated or irregular shapes. [src:google-kmeans-limits] [src:sklearn-cluster]
- cells:
  - Hierarchical (Ward)
  - Compact nested merges
  - Dense implementations can require `O(n²)` memory on very large datasets [src:bu-hierarchical]
  text: The full dendrogram can be cut at any height, which gives coarser or finer groups from one run. [src:bu-hierarchical] [src:sklearn-cluster]
- cells:
  - Hierarchical (Single)
  - Arbitrary connected chains
  - Vulnerable to noisy bridge points
  text: A few stray points between two clusters can fuse them prematurely into one chain. [src:bu-hierarchical]
```

## The trap

Running k-means on unstandardized features (for example annual income in tens of thousands beside age in decades) can let the high-variance column settle almost every Euclidean distance, so the clusters follow that one variable. [src:bu-kmeans] Because Euclidean nearest-centroid assignment partitions space into convex polyhedral Voronoi cells, and minimizing inertia assumes isotropic clusters, elongated ellipses or uneven cluster sizes often split badly under k-means. [src:cmu-kmeans] [src:sklearn-cluster] [src:bu-kmeans]

## Quick checks

```quarry-quick
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/why-not-min-inertia
  q: Why can you not choose the best number of clusters `K` by picking the `K` with the lowest k-means inertia?
  a: The lowest possible inertia never rises when you add a centroid, and it reaches `0` at `K = n` (one cluster per data point), which memorizes every row.
  why: Selecting `K` requires balancing compactness against separation (silhouette) and parsimony (elbow).
  cite: bu-kmeans
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/kmeans-plus-plus
  q: How does `k-means++` initialization differ from picking `K` starting centroids uniformly at random?
  a: After choosing the first seed uniformly, `k-means++` samples each subsequent seed with probability proportional to its squared distance to the nearest chosen seed, spreading seeds across regions.
  why: Uniform random seeding can place two starting centroids inside one dense cluster while leaving another cluster unseeded.
  cite: kmeans-pp
- id: machine-learning/unsupervised-learning-and-embeddings/k-means-and-hierarchical-clustering/negative-silhouette
  q: What does a negative silhouette score (`s < 0`) tell you about a data point's cluster assignment?
  a: The point is closer on average to the nearest neighboring cluster (`b < a`) than to its own assigned cluster, so it has probably been put in the wrong cluster.
  why: In `(b − a) / max(a, b)` the denominator is positive, so the score is negative exactly when `b < a`.
  cite: sklearn-silhouette
```
