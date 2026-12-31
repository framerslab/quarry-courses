---
id: "4b0a0aef-10f8-5727-aea0-e969c9e141c0"
slug: classification-metrics-roc-and-pr
title: Precision, recall, ROC, and PR
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/probabilistic-and-linear-classifiers/classification-metrics-roc-and-pr
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: google-mlcc
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Classification: Accuracy, recall, precision, and related metrics'
    url: https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-thresholding
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Thresholds and the confusion matrix'
    url: https://developers.google.com/machine-learning/crash-course/classification/thresholding
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-roc-auc
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Classification: ROC and AUC'
    url: https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-datasets
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Datasets: Dividing the original dataset'
    url: https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: sklearn-eval
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.4. Metrics and scoring: quantifying the quality of predictions'
    url: https://scikit-learn.org/stable/modules/model_evaluation.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "3.4.4.9. Precision, recall and F-measures"
  - id: sklearn-classification-threshold
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.3. Tuning the decision threshold for class prediction'
    url: https://scikit-learn.org/stable/modules/classification_threshold.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-precision-recall
    publisher: scikit-learn Developers
    title: 'scikit-learn Examples: Precision-Recall'
    url: https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: davis-goadrich-2006
    publisher: University of Wisconsin-Madison
    title: The Relationship Between Precision-Recall and ROC Curves
    url: https://ftp.cs.wisc.edu/machine-learning/shavlik-group/davis.icml06.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: saito-rehmsmeier-2015
    publisher: PLOS ONE
    title: The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets
    url: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: stanford-mse125
    publisher: Stanford University
    title: 'MS&E 125 Lecture 12: Classification error metrics'
    url: https://stanford-mse-125.github.io/website-2023/lectures/classification-metrics.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: tensorflow-precision-at-recall
    publisher: TensorFlow
    title: tf.keras.metrics.PrecisionAtRecall
    url: https://www.tensorflow.org/api_docs/python/tf/keras/metrics/PrecisionAtRecall
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Precision, recall, ROC, and PR

## In plain words

Raw **accuracy** misleads on imbalanced datasets: if only 1% of card charges are fraudulent, predicting "not fraud" every time achieves 99% accuracy while catching zero fraud. [src:google-mlcc] Evaluating a classifier starts with its **confusion matrix**, which counts **True Positives (TP)**, **False Positives (FP)**, **False Negatives (FN)**, and **True Negatives (TN)** at a chosen probability threshold `t`. [src:google-thresholding]

From those four counts come two complementary rates: **Precision** `TP / (TP + FP)` measures how often positive alerts are actually right, and **Recall** (sensitivity / true positive rate) `TP / (TP + FN)` measures what fraction of actual positives the model caught. Lowering threshold `t` can catch more positives, so recall rises or stays the same. It can also raise more false alarms, which often lowers precision. The **F1 score** `2TP / (2TP + FP + FN)` is their harmonic mean: it stays low when either one collapses, and it is 0 when no positive is caught. [src:google-mlcc] [src:sklearn-eval]

To judge ranking quality across *all* thresholds at once, plot the **ROC curve** (True Positive Rate vs False Positive Rate `FP / (FP + TN)`) and measure **ROC-AUC** (`0.5` for random guessing, `1.0` for perfect separation). [src:google-roc-auc] [src:google-mlcc] When positives are very rare, however, a huge TN count keeps FPR tiny even with many false alarms; in those regimes, the **Precision-Recall (PR) curve** and the numbers that sum it up, the area under it (**PR-AUC**) and **Average Precision**, show the cost of false positives more clearly. [src:davis-goadrich-2006] [src:google-roc-auc] [src:sklearn-precision-recall]

## Picture

```quarry-visual
caption: In this ROC plot, the illustrated classifier bends toward the top-left corner while the diagonal represents the expected ROC for random ranking. [src:google-roc-auc]
alt: 'A two-series ROC line chart plotting True Positive Rate (%) against False Positive Rate (%): Classifier rises from (0,0) through (10,72) and (20,86) to (100,100), above the Random diagonal from (0,0) to (100,100).'
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'ROC curve: model vs random (%)'
      data:
        values:
        - fpr: 0
          tpr: 0
          model: Classifier
        - fpr: 5
          tpr: 55
          model: Classifier
        - fpr: 10
          tpr: 72
          model: Classifier
        - fpr: 20
          tpr: 86
          model: Classifier
        - fpr: 40
          tpr: 95
          model: Classifier
        - fpr: 70
          tpr: 99
          model: Classifier
        - fpr: 100
          tpr: 100
          model: Classifier
        - fpr: 0
          tpr: 0
          model: Random
        - fpr: 20
          tpr: 20
          model: Random
        - fpr: 40
          tpr: 40
          model: Random
        - fpr: 70
          tpr: 70
          model: Random
        - fpr: 100
          tpr: 100
          model: Random
      mark: line
      encoding:
        x:
          field: fpr
          type: quantitative
          title: False positive rate (%)
        "y":
          field: tpr
          type: quantitative
          title: True positive rate (%)
        color:
          field: model
          type: nominal
  alt: 'A two-series ROC line chart plotting True Positive Rate (%) against False Positive Rate (%): Classifier rises from (0,0) through (10,72) and (20,86) to (100,100), above the Random diagonal from (0,0) to (100,100).'
```

![A two-series ROC line chart plotting True Positive Rate (%) against False Positive Rate (%): Classifier rises from (0,0) through (10,72) and (20,86) to (100,100), above the Random diagonal from (0,0) to (100,100).](./assets/diagrams/classification-metrics-roc-and-pr-picture-1.svg)

## Why it works

False positives and false negatives rarely carry equal cost, as missing a genuine medical alert differs sharply from flagging a promotional email. [src:google-mlcc] Decoupling probability estimation from threshold choice allows sweeping thresholds on validation scores to compare precision-recall tradeoffs without retraining. [src:sklearn-classification-threshold]

## The rule

When classes are imbalanced, inspect the confusion matrix, precision, recall, and PR-AUC beside ROC-AUC. [src:google-mlcc] [src:google-roc-auc] Choose the deployment threshold on validation data from the real costs of false positives and false negatives. [src:sklearn-classification-threshold] [src:google-roc-auc]

## How to do it

1. Check class prevalence first; if one class is rare, treat accuracy as misleading by itself. [src:google-mlcc]
2. Encode your positive class as 1 and the other class as 0, so that the metrics below score the right class. Then compute predicted probabilities with `predict_proba(X_val)[:, 1]` rather than jumping straight to default `0.5` hard labels. [src:sklearn-classification-threshold]
3. Inspect `roc_auc_score` for overall ranking and `average_precision_score` (one summary of the PR curve; the area under that curve by the trapezoid rule can differ) when rare-class false positives are expensive. [src:sklearn-eval] [src:sklearn-precision-recall] [src:google-roc-auc]
4. Sweep candidate thresholds on validation predictions, add up the cost of the false positives and false negatives at each, and pick the cheapest one that meets any recall floor or alert-volume budget. [src:sklearn-classification-threshold] [src:tensorflow-precision-at-recall] [src:saito-rehmsmeier-2015]
5. Lock that chosen threshold and evaluate its confusion matrix once on the sealed test set. [src:google-datasets]

## Worked example

```quarry-example
- id: machine-learning/probabilistic-and-linear-classifiers/classification-metrics-roc-and-pr/threshold-precision-recall-tradeoff
  title: Compare confusion counts, precision, recall, and F1 across two thresholds
  code: |-
    def report(name, tp, fp, fn, tn):
        acc = (tp + tn) / (tp + fp + fn + tn)
        prec = tp / (tp + fp) if (tp + fp) else 0.0
        rec = tp / (tp + fn) if (tp + fn) else 0.0
        f1 = 2 * prec * rec / (prec + rec) if (prec + rec) else 0.0
        print(f"{name:9s} | acc={acc:.3f} prec={prec:.3f} rec={rec:.3f} F1={f1:.3f}")

    # 1000 transactions: 50 fraud, 950 legitimate
    report("All-zero", tp=0, fp=0, fn=50, tn=950)
    report("t = 0.5", tp=40, fp=10, fn=10, tn=940)
    report("t = 0.2", tp=48, fp=32, fn=2, tn=918)
  stdin: ""
  output: |
    All-zero  | acc=0.950 prec=0.000 rec=0.000 F1=0.000
    t = 0.5   | acc=0.980 prec=0.800 rec=0.800 F1=0.800
    t = 0.2   | acc=0.966 prec=0.600 rec=0.960 F1=0.738
  text: Predicting all zeros reaches 95.0% accuracy with `0.000` recall. Its precision is undefined, because nothing was flagged, and the code prints `0.000` for it. Lowering the alert threshold from `0.5` to `0.2` lifts fraud recall from `0.800` to `0.960` while lowering precision from `0.800` to `0.600`, a typical precision-recall tradeoff.
```

## Trace

```quarry-trace
caption: Match each classification metric to what it measures and its blind spot
columns:
- Metric
- Formula
- Watch out for
rows:
- cells:
  - Accuracy
  - (TP + TN) / Total
  - Can hide complete minority-class failure
  text: A constant majority-class model looks strong whenever positives are rare. [src:google-mlcc]
- cells:
  - Precision
  - TP / (TP + FP)
  - Ignores missed positives (FN)
  text: If the only flagged example is an actual positive, precision is 100% and recall is `1 / P` (where `P` is the total number of actual positives; recall approaches zero as `P` grows). [src:google-mlcc]
- cells:
  - Recall (TPR)
  - TP / (TP + FN)
  - Ignores false alarm volume (FP)
  text: Flagging every row achieves 100% recall when positives exist and produces one false alert per actual negative. [src:stanford-mse125]
- cells:
  - PR-AUC vs ROC-AUC
  - Area under PR vs ROC curve
  - Low FPR can still mean many FP when negatives are large
  text: When the negative class is large, a low false-positive rate can still correspond to many false positives; PR-AUC focuses on positive alert quality without dividing by true negatives. [src:davis-goadrich-2006]
```

## The trap

Reporting a `0.98` ROC-AUC on a 0.1%-positive fraud problem can hide a weak classifier. Say a threshold catches 50 of 100 frauds and raises 1,000 false alarms among 100,000 legitimate rows: FPR is only 1%, yet precision is `50 / 1050`, below 5%. [src:davis-goadrich-2006] [src:saito-rehmsmeier-2015] Always inspect PR-AUC and precision at your target recall on rare-event tasks. [src:google-roc-auc] [src:tensorflow-precision-at-recall]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/classification-metrics-roc-and-pr/pr-vs-roc-imbalance
  q: Why can a classifier have a high ROC-AUC (such as 0.96) yet perform poorly on precision when positives make up only 0.2% of records?
  a: FPR is `FP / (FP + TN)`, dividing false positives by all actual negatives. With 0.2% positives, even a small FPR can produce more false positives than true positives, lowering precision despite a high ROC-AUC.
  why: A PR curve plots precision against recall, and neither of them uses true negatives, so the many correctly rejected negatives cannot hide the false alarms.
  cite: davis-goadrich-2006
- id: machine-learning/probabilistic-and-linear-classifiers/classification-metrics-roc-and-pr/threshold-direction
  q: If you raise a binary classifier's decision threshold from `0.5` to `0.8`, how do recall and false positives typically move?
  a: Both recall and false positives decrease (or stay equal) because fewer rows cross the stricter cutoff, usually increasing precision.
  why: Raising the cutoff can only remove rows from the flagged set, so neither TP nor FP can grow.
  cite: google-mlcc
- id: machine-learning/probabilistic-and-linear-classifiers/classification-metrics-roc-and-pr/f1-harmonic-mean
  q: Why does F1 use the harmonic mean of precision and recall instead of their simple arithmetic average?
  a: The harmonic mean stays close to the smaller of the two numbers, preventing a trivial all-positive model (100% recall, tiny precision) from scoring near 0.50.
  why: To earn a high F1 score, both precision and recall must be high simultaneously.
  cite: google-mlcc
```
