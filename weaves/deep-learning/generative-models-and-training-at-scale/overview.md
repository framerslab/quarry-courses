---
id: a40b4959-0b63-5e96-9169-021fe071d7ab
slug: overview
title: Generative models and training at scale
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/generative-models-and-training-at-scale
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - autoencoders-and-variational-autoencoders
  - gans-and-diffusion-models
  - mixed-precision-gradient-accumulation-and-memory
  - distributed-training-and-inference-optimization
---

# Generative models and training at scale

## The story

Formulate VAEs with reparameterization and ELBO, contrast adversarial GAN objectives against iterative denoising diffusion, budget GPU memory under mixed precision, checkpointing, and gradient accumulation, and analyze distributed sharding, quantization, and KV-cache sizing.

## Vocabulary

```quarry-vocab
- id: elbo
  term: Evidence Lower Bound (ELBO)
  plain: A tractable lower bound on log p(x) equal to expected reconstruction log-likelihood minus KL divergence between the approximate posterior q(z|x) and prior p(z).
- id: reparameterization-trick
  term: reparameterization trick
  plain: Rewriting a Gaussian latent draw as z = mu + sigma * eps with parameter-free noise eps ~ N(0, I) so gradients flow deterministically into mu and sigma.
- id: ddpm
  term: denoising diffusion probabilistic model (DDPM)
  plain: A generative model that corrupts data with a fixed Gaussian noise schedule q(x_t | x_(t-1)) and trains a network eps_theta(x_t, t) to reverse each noising step iteratively.
- id: activation-checkpointing
  term: activation checkpointing
  plain: A memory-compute tradeoff that discards selected forward-pass activations and recomputes them from saved layer checkpoints during backpropagation.
- id: kv-cache
  term: KV cache
  plain: Autoregressive inference storage that retains prior tokens' projected Key and Value tensors per layer so each new decoding step avoids recomputing past projections.
```
