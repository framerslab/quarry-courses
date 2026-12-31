---
id: "661e13c5-66df-5b23-90d2-21174746d088"
slug: overview
title: Neural networks and responsible ML
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/neural-networks-and-responsible-ml
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - mlps-activations-and-forward-pass
  - computational-graphs-and-backprop
  - training-deep-nets-adam-and-norm
  - cnns-and-self-attention-intuition
  - error-analysis-fairness-and-drift
---

# Neural networks and responsible ML

## The story

Build multilayer perceptrons with nonlinear activations, derive exact gradients with computational graphs and backpropagation, train deep networks with Adam, dropout, normalization, CNNs, and self-attention, and audit deployed models for calibration, drift, interpretability, and fairness.

## Vocabulary

```quarry-vocab
- id: activation-function
  term: activation function
  plain: An elementwise nonlinear map such as ReLU or GELU placed between affine neural layers so stacked layers can represent curved decision boundaries.
- id: backpropagation
  term: backpropagation
  plain: Reverse-mode automatic differentiation that applies the chain rule backward through a computational graph to compute all parameter gradients in one backward pass.
- id: adam-optimizer
  term: Adam optimizer
  plain: An adaptive gradient optimizer tracking bias-corrected exponential moving averages of first moments (momentum) and squared gradients per parameter.
- id: self-attention
  term: scaled dot-product self-attention
  plain: A sequence mixing mechanism computing softmax(Q K^T / √d_k) V so every token dynamically weights and aggregates context from all positions.
- id: calibration
  term: probability calibration
  plain: 'Alignment between predicted probabilities and empirical frequencies: among events predicted at 70%, roughly 70% actually occur.'
```
