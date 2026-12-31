---
id: "6c79767a-8738-58a6-8981-2f10b85e798c"
slug: overview
title: Neural foundations and backpropagation
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/neural-foundations-and-backpropagation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - tensors-affine-layers-and-activations
  - loss-functions-and-softmax-cross-entropy
  - computation-graphs-and-backpropagation
  - weight-initialization-and-gradient-flow
---

# Neural foundations and backpropagation

## The story

Represent batched data as tensors, compose affine layers with nonlinear activations, stabilize softmax cross-entropy loss, trace reverse-mode backpropagation through computation graphs, and calibrate weight initialization so signals and gradients stay finite across depth.

## Vocabulary

```quarry-vocab
- id: affine-layer
  term: affine layer
  plain: A parameterized linear map plus bias shift, Z = XW + b, that projects a batch of input vectors into a new feature space.
- id: activation-function
  term: activation function
  plain: An elementwise nonlinear map such as ReLU, GELU, or tanh applied after an affine layer so stacked layers do not collapse into one affine transformation.
- id: logits
  term: logits
  plain: Unnormalized real-valued class scores output by the final linear layer before softmax or sigmoid maps them into probabilities.
- id: backpropagation
  term: backpropagation
  plain: Reverse-mode automatic differentiation that walks a computation graph from loss back to inputs, multiplying upstream gradients by local Jacobians to obtain every parameter gradient in one backward pass.
- id: vanishing-gradient
  term: vanishing gradient
  plain: Shrinkage of backpropagated gradients toward zero across many layers, exponential in depth when every layer shrinks them by at least the same factor below 1.
- id: kaiming-initialization
  term: Kaiming initialization
  plain: Weight initialization that draws zero-mean entries with variance 2 / fan_in so the expected activation second moment stays roughly constant across layers that use ReLU.
```
