---
id: f33c84aa-bc23-5b77-abf4-4b61a9ccb81d
slug: overview
title: Convolutional networks and residual architectures
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/convolutional-networks-and-residual-architectures
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - convolution-padding-stride-and-receptive-fields
  - pooling-modern-cnn-blocks-and-efficiency
  - residual-connections-and-deep-vision-backbones
  - transfer-learning-and-vision-tasks
---

# Convolutional networks and residual architectures

## The story

Exploit spatial locality with multi-channel 2D convolutions, factorize spatial and channel mixing with pooling and depthwise separable blocks, propagate gradients across deep backbones with residual skip connections, and adapt pretrained visual encoders to classification, detection, and segmentation.

## Vocabulary

```quarry-vocab
- id: translation-equivariance
  term: translation equivariance
  plain: The property of a convolutional layer whereby shifting an input image by a spatial offset produces an identical shift in the output feature map.
- id: receptive-field
  term: receptive field
  plain: The spatial region of the original input grid that influences a single activation cell at a given depth in a convolutional network.
- id: depthwise-separable-convolution
  term: depthwise separable convolution
  plain: Factorizing a standard multi-channel convolution into one spatial filter per input channel (depthwise) followed by a 1x1 channel-mixing convolution (pointwise).
- id: residual-connection
  term: residual connection
  plain: An additive skip pathway y = F(x) + x that routes layer inputs directly across a block so both activations and backward gradients have an identity branch.
- id: intersection-over-union
  term: Intersection over Union (IoU)
  plain: The ratio of the overlap area of two bounding boxes to the area of their union, ranging from 0 (disjoint) to 1 (identical).
- id: non-maximum-suppression
  term: Non-Maximum Suppression (NMS)
  plain: A greedy post-processing pass in object detection that keeps the highest-scoring box and discards lower-scoring boxes whose IoU with it meets or exceeds a threshold.
```
