---
id: "7dc2ff5d-07d4-53f4-8d9d-42f7a7587e99"
slug: transfer-learning-and-vision-tasks
title: Transfer learning and vision tasks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/convolutional-networks-and-residual-architectures/transfer-learning-and-vision-tasks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-cv
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Fine-Tuning, Anchor Boxes, and Semantic Segmentation'
    url: https://d2l.ai/chapter_computer-vision/fine-tuning.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: cs231n-transfer
    publisher: Stanford University
    title: 'CS231n Course Notes: Transfer Learning'
    url: https://cs231n.github.io/transfer-learning/
    accessed: "2026-12-10"
    license: MIT
  - id: pytorch-conv
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Convolution and Pooling Layers'
    url: https://pytorch.org/docs/stable/nn.html#convolution-layers
    accessed: "2026-12-10"
    license: BSD-3-Clause
---

# Transfer learning and vision tasks

## In plain words

Convolutional backbones pretrained on large image datasets organize representations hierarchically: early layers detect generic edges, color contrasts, and textures, while deeper stages assemble domain-specific object parts. **Transfer learning** reuses those pretrained weights on a new target dataset instead of training from random initialization, reducing labeled-data and compute requirements when target visual statistics overlap the source domain. [src:d2l-cv] [src:cs231n-transfer]

Two adaptation regimes trade stability against flexibility: **linear probing** freezes all backbone weights and trains only a newly initialized task head (useful when target datasets are tiny), whereas **full fine-tuning** unfreezes part or all of the backbone using a smaller learning rate on pretrained layers (commonly 10x lower than the new head) so early features adapt gradually rather than being overwritten by large random head gradients. [src:d2l-cv] [src:cs231n-transfer]

The same pretrained visual encoder can drive distinct vision task heads beyond whole-image classification. **Object detection** predicts both class labels and bounding-box coordinates `(x1, y1, x2, y2)`, evaluating box overlap via **Intersection over Union (IoU)** (`area(A intersect B) / area(A union B)`) and removing duplicate overlapping detections around one object via **Non-Maximum Suppression (NMS)** whenever their IoU meets or exceeds a threshold (`IoU >= iou_thresh`). **Semantic segmentation** replaces global pooling with a spatial decoder (using transposed convolutions, bilinear upsampling, and skip connections from early high-resolution encoder stages) to emit per-pixel class logits trained with pixel-wise cross-entropy; those encoder skip connections supply fine edge and boundary locations discarded by repeated striding and pooling, complementing the coarse semantic context of deep maps. [src:d2l-cv] [src:pytorch-conv]

## Picture

```quarry-visual
caption: 'One pretrained visual backbone feeds three distinct task heads: GAP for classification, box+class+NMS for detection, and spatial upsampling for segmentation. [src:d2l-cv]'
alt: 'A branching diagram from a pretrained backbone into three task heads: classification using global average pooling and a linear layer, object detection using box and class heads followed by NMS with IoU, and semantic segmentation using decoder upsampling followed by per-pixel logits.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        BB[Pretrained Backbone] --> C["Classification: GAP -> Linear"]
        BB --> D["Detection: Boxes + Classes -> NMS (IoU)"]
        BB --> S["Segmentation: Decoder Upsample -> Pixel Logits"]
    title: Shared visual backbone with classification, detection, and segmentation heads
  alt: 'A branching diagram from a pretrained backbone into three task heads: classification using global average pooling and a linear layer, object detection using box and class heads followed by NMS with IoU, and semantic segmentation using decoder upsampling followed by per-pixel logits.'
```

![A branching diagram from a pretrained backbone into three task heads: classification using global average pooling and a linear layer, object detection using box and class heads followed by NMS with IoU, and semantic segmentation using decoder upsampling followed by per-pixel logits.](./assets/diagrams/transfer-learning-and-vision-tasks-picture-1.svg)

## Why it works

Training a deep vision backbone from scratch on a few hundred labeled images overfits quickly because millions of filters lack enough visual diversity to learn robust low-level features. [src:cs231n-transfer] At the same time, mismatching input preprocessing (channel order, pixel scale `[0, 1]` vs `[0, 255]`, or normalization mean and standard deviation) breaks pretrained filters immediately even when the architecture code is bug-free. [src:d2l-cv]

## The rule

Match the exact input normalization mean, standard deviation, and channel ordering used during pretraining, warm up or linearly probe a newly initialized head before unfreezing the backbone at a lower learning rate, and check BatchNorm mode carefully whenever fine-tuning with small batch sizes. [src:d2l-cv] [src:cs231n-transfer]

## How to do it

1. Load pretrained backbone weights and replace the final classification layer with a fresh head matching the target task (`K` classes, box+class predictors, or pixel decoder). [src:d2l-cv]
2. Apply the exact same pixel scaling and per-channel mean/std standardization used by the pretrained checkpoint. [src:cs231n-transfer]
3. Start with linear probing (backbone frozen, `requires_grad = False`) to establish a clean baseline and let the new head align before unfreezing deeper stages with a 5x-10x smaller learning rate. [src:d2l-cv]
4. For detection outputs, sort candidate boxes per class by confidence score and run NMS with an explicit IoU threshold (commonly `0.5`) to collapse duplicate boxes on the same object. [src:d2l-cv]

## Worked example

```quarry-example
- id: deep-learning/convolutional-networks-and-residual-architectures/transfer-learning-and-vision-tasks/iou-and-nms-postprocessing
  title: Compute bounding-box IoU and greedy Non-Maximum Suppression in NumPy
  code: |-
    import numpy as np

    def box_iou(a, b):
        x1 = max(a[0], b[0])
        y1 = max(a[1], b[1])
        x2 = min(a[2], b[2])
        y2 = min(a[3], b[3])
        inter = max(0, x2 - x1) * max(0, y2 - y1)
        area_a = (a[2] - a[0]) * (a[3] - a[1])
        area_b = (b[2] - b[0]) * (b[3] - b[1])
        return inter / (area_a + area_b - inter)

    def nms(boxes, scores, iou_thresh=0.5):
        order = np.argsort(scores)[::-1].tolist()
        kept = []
        while order:
            best = order.pop(0)
            kept.append(best)
            order = [idx for idx in order if box_iou(boxes[best], boxes[idx]) < iou_thresh]
        return kept

    boxes = (
        (10, 10, 50, 50),
        (12, 12, 52, 52),
        (15, 14, 54, 48),
        (100, 100, 140, 140),
        (104, 102, 144, 142),
    )
    scores = (0.92, 0.85, 0.60, 0.88, 0.72)

    print("IoU(0, 1):", f"{box_iou(boxes[0], boxes[1]):.4f}")
    print("IoU(0, 3):", f"{box_iou(boxes[0], boxes[3]):.4f}")
    print("IoU(3, 4):", f"{box_iou(boxes[3], boxes[4]):.4f}")
    print("Kept indices (thresh=0.5):", nms(boxes, scores, iou_thresh=0.5))
  stdin: ""
  output: |
    IoU(0, 1): 0.8223
    IoU(0, 3): 0.0000
    IoU(3, 4): 0.7467
    Kept indices (thresh=0.5): [0, 3]
  text: Boxes 0 and 1 overlap heavily (`IoU = 0.8223 >= 0.5`), boxes 0 and 3 are disjoint (`IoU = 0.0000`), and boxes 3 and 4 overlap (`IoU = 0.7467 >= 0.5`). Sorting by confidence keeps box 0 (`0.92`, suppressing boxes 1 and 2) and box 3 (`0.88`, suppressing box 4), returning surviving detections `[0, 3]`. [src:d2l-cv]
```

## Trace

```quarry-trace
caption: Match transfer strategy to target dataset size and domain similarity [src:cs231n-transfer] [src:d2l-cv]
columns:
- Target regime
- Strategy
- Learning rate & BN handling
rows:
- cells:
  - Small dataset, similar domain
  - Linear probe (freeze backbone)
  - Train head only; keep backbone BN in eval mode
  text: Reuses pretrained high-level features while minimizing risk of memorizing a small label set. [src:cs231n-transfer]
- cells:
  - Medium dataset, similar domain
  - Unfreeze top stages + head
  - Higher lr on head, ~10x lower lr on unfrozen backbone stages
  text: Adapts semantic features to new classes while preserving generic early edge filters. [src:d2l-cv]
- cells:
  - Large dataset or distant domain (e.g. medical)
  - Full fine-tuning
  - Small backbone lr with warmup; GroupNorm or frozen BN if batch size is tiny
  text: Allows early and mid-level filters to adapt to distinct imaging modalities. [src:cs231n-transfer]
```

## The trap

Setting `param.requires_grad = False` on a frozen backbone freezes learnable weights and BatchNorm's affine `gamma` and `beta` parameters, but without also setting its BatchNorm layers to `eval()`, `train()`-mode forward passes still overwrite the pretrained `running_mean` and `running_var` buffers with small target mini-batch statistics, silently degrading feature quality. In object detection, running class-agnostic NMS when two different objects overlap (such as a person standing right in front of a bicycle) suppresses the valid lower-scoring class; run NMS per class unless single-class suppression is intended. [src:d2l-cv] [src:cs231n-transfer]

## Quick checks

```quarry-quick
- id: deep-learning/convolutional-networks-and-residual-architectures/transfer-learning-and-vision-tasks/discriminative-lr
  q: When fine-tuning a pretrained ResNet with a randomly initialized 5-class classification head, why use a much smaller learning rate on the backbone than on the new head?
  a: The randomly initialized head produces large initial error gradients that can quickly overwrite useful pretrained backbone weights if the backbone takes large steps right away.
  why: Keeping backbone updates small (or probing the head first) lets the head align with pretrained features before gently refining the encoder.
  cite: d2l-cv
- id: deep-learning/convolutional-networks-and-residual-architectures/transfer-learning-and-vision-tasks/iou-calculation
  q: Two square boxes of area `100` each overlap in a region of area `25`. What is their Intersection over Union (IoU)?
  a: '`25 / (100 + 100 - 25) = 25 / 175 = 1 / 7 ~= 0.1429`.'
  why: Union area equals `area(A) + area(B) - intersection` so the overlap is not double-counted.
  cite: d2l-cv
- id: deep-learning/convolutional-networks-and-residual-architectures/transfer-learning-and-vision-tasks/segmentation-skip-connections
  q: Why do semantic segmentation decoders (such as U-Net or FPN) concatenate or add early high-resolution encoder feature maps to upsampled deep features?
  a: Deep feature maps carry strong semantic class context at coarse spatial resolution, while early encoder maps retain fine edge and boundary locations needed for sharp per-pixel masks.
  why: Repeated striding and pooling discard exact pixel boundaries that pure upsampling from the bottleneck cannot reconstruct alone.
  cite: d2l-cv
```
