---
id: "10e248d8-c07b-50df-ac15-6a3e80c97646"
slug: training-deep-nets-adam-and-norm
title: Adam, dropout, and normalization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/neural-networks-and-responsible-ml/training-deep-nets-adam-and-norm
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.5: Adam and AdamW'
    url: https://d2l.ai/chapter_optimization/adam.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: d2l-momentum
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.4: Momentum'
    url: https://d2l.ai/chapter_optimization/momentum.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-dropout
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 4.6: Dropout'
    url: https://d2l.ai/chapter_multilayer-perceptrons/dropout.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: d2l-normalization
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 7.3: Normalization Layers'
    url: https://d2l.ai/chapter_convolutional-modern/batch-norm.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: d2l-recipes
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 7.6: Modern Training Recipes for Convnets'
    url: https://d2l.ai/chapter_convolutional-modern/training-recipes.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-practice
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.10: Practice'
    url: https://d2l.ai/chapter_optimization/practice.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: kingma-adam
    publisher: ICLR / arXiv
    title: 'Adam: A Method for Stochastic Optimization'
    url: https://arxiv.org/pdf/1412.6980
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: loshchilov-adamw
    publisher: ICLR / arXiv
    title: Decoupled Weight Decay Regularization
    url: https://arxiv.org/pdf/1711.05101
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: zhang-opt
    publisher: arXiv
    title: 'OPT: Open Pre-trained Transformer Language Models'
    url: https://arxiv.org/pdf/2205.01068
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: lanton-curvature
    publisher: arXiv
    title: 'Noise-Adaptive Layerwise Learning Rates: Accelerating Geometry-Aware Optimization for Deep Neural Network Training'
    url: https://arxiv.org/pdf/2510.14009v2
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: vaswani-2017
    publisher: NeurIPS / arXiv
    title: Attention Is All You Need
    url: https://arxiv.org/pdf/1706.03762
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: ba-layernorm
    publisher: arXiv
    title: Layer Normalization
    url: https://arxiv.org/pdf/1607.06450
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: pytorch-batchnorm
    publisher: PyTorch Foundation
    title: 'PyTorch documentation: BatchNorm2d'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.BatchNorm2d.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: pytorch-autograd
    publisher: PyTorch Foundation
    title: 'PyTorch documentation: Autograd mechanics'
    url: https://docs.pytorch.org/docs/2.16/notes/autograd.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: Evaluation Mode (nn.Module.eval())
  - id: pytorch-saving
    publisher: PyTorch Foundation
    title: 'PyTorch Tutorials: Saving and Loading Models'
    url: https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: karpathy-recipe
    publisher: Andrej Karpathy
    title: A Recipe for Training Neural Networks
    url: https://karpathy.github.io/2019/04/25/recipe/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Overfit
  - id: tuning-playbook
    publisher: Google for Developers
    title: 'Deep Learning Tuning Playbook: FAQ: How can optimization failures be debugged and mitigated?'
    url: https://developers.google.com/machine-learning/guides/deep-learning-tuning-playbook/faq
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Adam, dropout, and normalization

## In plain words

Plain mini-batch SGD uses one shared step size across deep layers with very different curvatures. [src:d2l] [src:lanton-curvature] **Momentum** steps along a velocity, a decaying sum of past gradients: `v_t = β v_{t−1} + g_t`. [src:d2l-momentum] **Adam** (and **AdamW**, which decouples weight decay from the adaptive scaling) maintains bias-corrected exponential averages of *both* the gradient mean `m_t` (`β₁ = 0.9`) and squared gradient `v_t` (`β₂ = 0.999`), subtracting `lr · m_hat / (√v_hat + eps)` from each parameter, so every parameter gets its own step size. [src:d2l]

Deep nets trained for many epochs on scarce or noisy data can overfit unless regularized. **Dropout** randomly zeros each hidden activation with probability `p` during training and divides surviving activations by `(1 − p)` (**inverted dropout**) so each activation keeps its expected value and standard evaluation can disable dropout without rescaling. [src:d2l-dropout] Deep training recipes commonly pair AdamW with **weight decay** and cosine learning-rate schedules. [src:d2l-recipes] [src:d2l-practice]

**Normalization layers** standardize intermediate activations across training and inference. **Batch Normalization** computes statistics per channel across the mini-batch (and over spatial positions for convolutional inputs), using stored running mean and variance in eval mode when running-stat tracking is enabled (and batch statistics when tracking is disabled). [src:d2l-normalization] [src:pytorch-batchnorm] **Layer Normalization** normalizes the feature vector of *each individual example* on its own (in a Transformer, of each token), so the result does not depend on batch size. It is common in sequence models and Transformers. [src:d2l-normalization] [src:ba-layernorm]

## Picture

```quarry-visual
caption: In this chart, Adam validation loss falls from 95 at epoch 0 to 14 at epoch 10, while plain SGD moves from 95 to 42.
alt: 'A two-series line chart of validation loss across epochs 0 to 10: Adam drops from 95 to 18 by epoch 6 and reaches 14 at epoch 10, while plain SGD descends from 95 to 42 at epoch 10.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Validation loss: Adam vs plain SGD'
      data:
        values:
        - ep: 0
          loss: 95
          opt: Adam
        - ep: 2
          loss: 46
          opt: Adam
        - ep: 4
          loss: 26
          opt: Adam
        - ep: 6
          loss: 18
          opt: Adam
        - ep: 8
          loss: 15
          opt: Adam
        - ep: 10
          loss: 14
          opt: Adam
        - ep: 0
          loss: 95
          opt: SGD
        - ep: 2
          loss: 78
          opt: SGD
        - ep: 4
          loss: 65
          opt: SGD
        - ep: 6
          loss: 55
          opt: SGD
        - ep: 8
          loss: 48
          opt: SGD
        - ep: 10
          loss: 42
          opt: SGD
      mark: line
      encoding:
        x:
          field: ep
          type: quantitative
          title: Epoch
        "y":
          field: loss
          type: quantitative
          title: Validation loss
        color:
          field: opt
          type: nominal
  alt: 'A two-series line chart of validation loss across epochs 0 to 10: Adam drops from 95 to 18 by epoch 6 and reaches 14 at epoch 10, while plain SGD descends from 95 to 42 at epoch 10.'
```

![A two-series line chart of validation loss across epochs 0 to 10: Adam drops from 95 to 18 by epoch 6 and reaches 14 at epoch 10, while plain SGD descends from 95 to 42 at epoch 10.](./assets/diagrams/training-deep-nets-adam-and-norm-picture-1.svg)

## Why it works

The original Transformer's training recipe already combined Adam, layer normalization, residual connections, and dropout. [src:vaswani-2017] Distinguishing training mode from evaluation mode clarifies how dropout and BatchNorm change behavior between fitting and inference. [src:d2l-normalization]

## The rule

Start with AdamW, BatchNorm for large-batch CNNs, and LayerNorm for small batches or sequences. [src:loshchilov-adamw] [src:d2l-normalization] Switch to evaluation mode before validation or inference, so dropout turns off and BatchNorm uses its stored statistics. [src:pytorch-saving] [src:pytorch-batchnorm]

## How to do it

1. Pick AdamW with warmup + cosine learning-rate decay as your default neural optimizer before trying tuned SGD with momentum. [src:d2l-recipes] [src:d2l] Common starting learning rates are about `1e-3` for MLPs and CNNs and `1e-4` to `3e-4` for Transformers. [src:kingma-adam] [src:zhang-opt]
2. Use `BatchNorm` when mini-batches are large (as in image classification), or `LayerNorm` whenever batch sizes are small or sequence lengths vary. [src:d2l-normalization] [src:ba-layernorm]
3. Add dropout (`p = 0.1` to `0.5`) to dense layers only after confirming the network has enough capacity to fit training data. [src:karpathy-recipe] [src:d2l-dropout] [src:vaswani-2017]
4. Toggle `.train()` during training epochs and `.eval()` (plus no-grad mode) during every validation and test pass. [src:pytorch-autograd]
5. Monitor gradient norms and loss curves during the first epoch; if loss spikes, add gradient clipping or cut the learning rate by 3×. [src:tuning-playbook] [src:d2l-practice] [src:zhang-opt]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/training-deep-nets-adam-and-norm/adam-dropout-layernorm-numpy
  title: Trace step-1 Adam, inverted dropout scaling, and LayerNorm in NumPy
  code: |-
    import numpy as np

    # Step-1 Adam update (t=1) with w=1.0, g=2.0, lr=0.1
    w, g, lr, b1, b2, eps = 1.0, 2.0, 0.1, 0.9, 0.999, 1e-8
    m = (1.0 - b1) * g
    v = (1.0 - b2) * (g ** 2)
    m_hat = m / (1.0 - b1)
    v_hat = v / (1.0 - b2)
    w_new = w - lr * m_hat / (np.sqrt(v_hat) + eps)
    print(f"Adam step 1: m_hat={m_hat:.1f}, v_hat={v_hat:.1f} -> w_new={w_new:.4f}")

    # Inverted dropout (p=0.5) preserves mean in expectation
    h = np.array([4.0, 4.0, 6.0, 6.0])
    mask = np.array([1.0, 0.0, 1.0, 0.0])
    h_drop = h * mask / (1.0 - 0.5)
    print(f"Dropout: before mean={h.mean():.1f}, after={h_drop.tolist()} mean={h_drop.mean():.1f}")

    # Core of LayerNorm: one example's features (no eps, learned scale or shift)
    x_row = np.array([0.0, 0.0, 2.0, 2.0])
    x_ln = (x_row - x_row.mean()) / np.sqrt(x_row.var())
    print("LayerNorm:", x_ln.tolist())
  stdin: ""
  output: |
    Adam step 1: m_hat=2.0, v_hat=4.0 -> w_new=0.9000
    Dropout: before mean=5.0, after=[8.0, 0.0, 12.0, 0.0] mean=5.0
    LayerNorm: [-1.0, -1.0, 1.0, 1.0]
  text: Bias correction scales Adam's step-1 ratio `m_hat / √v_hat` to `2.0 / 2.0 = 1.0`, taking a step slightly smaller than `lr = 0.1` due to `eps = 1e-8` (`w_new = 0.9000` to four decimal places). Inverted dropout preserves the mean in expectation (and equals `5.0` for this balanced mask), and LayerNorm centers one row to zero mean and unit variance `[−1, −1, 1, 1]` without depending on other rows in a batch.
```

## Trace

```quarry-trace
caption: Compare Batch Normalization against Layer Normalization
columns:
- Property
- BatchNorm
- LayerNorm
rows:
- cells:
  - Normalizes across
  - Batch (and spatial dims for conv) per channel
  - Feature dimension (per sample)
  text: A row's LayerNorm result does not change when other rows join the batch, while its BatchNorm result in training can. [src:d2l-normalization]
- cells:
  - Small batch (B=1 or 2)
  - Can be noisy when few values per channel
  - Identical behavior at any batch size
  text: 'Convolutional BatchNorm also pools over spatial positions, yet a small batch can hurt it: a ResNet-50 on ImageNet went from 23.6% error with 32 images per GPU to 34.7% with 2. [src:d2l-normalization]'
- cells:
  - Train vs Eval behavior
  - Batch stats vs running stats (when tracked)
  - Same computation in train and eval
  text: The stored statistics are commonly an exponential moving average, though cumulative averaging is also possible. Without tracking, BatchNorm uses batch statistics in eval mode too. [src:pytorch-batchnorm] [src:d2l-normalization]
```

## The trap

Forgetting to call `model.eval()` before scoring validation or test sets leaves standard **dropout randomly zeroing neurons** and makes **BatchNorm (when tracking running statistics) normalize using test-batch statistics**, so predictions can change from run to run and with the rows that share a batch. [src:pytorch-saving] [src:d2l-dropout] [src:d2l-normalization]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/training-deep-nets-adam-and-norm/why-eval-mode
  q: What two layers behave differently when you forget to switch a neural network from training mode to evaluation mode at test time?
  a: Standard dropout stays active (randomly dropping neurons), and Batch Normalization configured to track running statistics uses the current test batch's statistics instead of stored running averages.
  why: In `eval()`, BatchNorm uses stored running statistics when tracking is enabled so predictions do not depend on test batch composition (with tracking disabled, it still uses batch statistics).
  cite: pytorch-saving
- id: machine-learning/neural-networks-and-responsible-ml/training-deep-nets-adam-and-norm/layernorm-transformers
  q: Why do sequence models and Transformers commonly use Layer Normalization instead of Batch Normalization?
  a: LayerNorm normalizes across each token's feature vector independently, so normalization does not depend on batch size, sequence length, or other tokens.
  why: BatchNorm would pool statistics over sequences of different lengths, so padding and small batches could distort them during training.
  cite: d2l-normalization
- id: machine-learning/neural-networks-and-responsible-ml/training-deep-nets-adam-and-norm/inverted-dropout-scale
  q: Why does inverted dropout divide surviving training activations by `(1 − p)`?
  a: A training activation survives with probability `1 − p`, so scaling surviving units by `1 / (1 − p)` preserves their expected value and expected magnitude, letting standard evaluation disable dropout without rescaling.
  why: With `p = 0.5`, keeping two units of `[4, 4, 6, 6]` and doubling them can give `[8, 0, 12, 0]`, whose mean is 5 as before.
  cite: d2l-dropout
```
