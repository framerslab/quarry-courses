---
id: b3b4edc6-bb1a-5ae9-afb2-16871b5466eb
slug: gans-and-diffusion-models
title: GANs and diffusion models
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: goodfellow-2014
    publisher: NeurIPS / arXiv
    title: Generative Adversarial Nets (arXiv:1406.2661)
    url: https://arxiv.org/abs/1406.2661
    accessed: "2026-12-10"
    license: All rights reserved
  - id: ho-2020-ddpm
    publisher: NeurIPS / arXiv
    title: Denoising Diffusion Probabilistic Models (arXiv:2006.11239)
    url: https://arxiv.org/abs/2006.11239
    accessed: "2026-12-10"
    license: All rights reserved
  - id: d2l-gan
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Generative Adversarial Networks'
    url: https://d2l.ai/chapter_generative-adversarial-networks/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
  - id: cs231n
    publisher: Stanford University
    title: 'CS231n Convolutional Neural Networks for Visual Recognition: Generative Models'
    url: https://cs231n.github.io/
    accessed: "2026-12-10"
    license: All rights reserved
---

# GANs and diffusion models

## In plain words

A **Generative Adversarial Network (GAN)** pits a generator `G(z)` (mapping noise `z ~ p(z)` to synthetic samples) against a discriminator `D(x)` (estimating the probability that `x` came from real data `p_data` rather than `p_g`) in a two-player minimax game: `min_G max_D V(D, G) = E_(x ~ p_data)[log D(x)] + E_(z ~ p(z))[log(1 - D(G(z)))]`. For a fixed generator `G`, wherever `p_data(x) + p_g(x) > 0`, the optimal discriminator satisfies `D*(x) = p_data(x) / (p_data(x) + p_g(x))`; at the global equilibrium `p_g = p_data`, `D*(x) = 0.5` wherever the common density is positive (and is unconstrained where both densities vanish), giving `V(D*, G) = -log(4) ~= -1.3863` and matching minimization of Jensen-Shannon divergence between `p_data` and `p_g`. Early in training when `D(G(z))` is near `0`, `log(1 - D(G(z)))` has flat gradients with respect to `G`, so practical loops instead minimize the non-saturating loss `-log D(G(z))`, which has steeper gradients near `0` and shares the same fixed point. Because GAN training alternates saddle-point updates rather than minimizing one fixed scalar loss, it can exhibit **mode collapse** (where `G` maps diverse `z` inputs to only a small subset of real modes) or oscillating discriminator-generator dynamics. [src:goodfellow-2014] [src:d2l-gan]

**Denoising Diffusion Probabilistic Models (DDPMs)** replace adversarial play with a fixed Markov forward noising chain and a regression objective. Given a variance schedule `beta_1, ..., beta_T` with `alpha_t = 1 - beta_t` and cumulative product `alpha_bar_t = prod_(s=1..t) alpha_s`, each forward step adds Gaussian noise `q(x_t | x_(t-1)) = N(sqrt(1 - beta_t) x_(t-1), beta_t I)`. Because sums of independent Gaussians stay Gaussian, any step `t` can be sampled in closed form directly from `x_0`: `x_t = sqrt(alpha_bar_t) x_0 + sqrt(1 - alpha_bar_t) eps` with `eps ~ N(0, I)`. [src:ho-2020-ddpm]

To train the reverse process, DDPM samples a random step `t in {1, ..., T}` and Gaussian noise `eps`, constructs `x_t`, and trains a neural network `eps_theta(x_t, t)` (conditioned on timestep `t`) using simple mean squared error `L_simple = E_(t, x_0, eps)[||eps - eps_theta(x_t, t)||^2]`. At generation time, DDPM starts from pure noise `x_T ~ N(0, I)` and iteratively denoises `x_T -> x_(T-1) -> ... -> x_0` over `T` sequential network evaluations (or fewer steps with accelerated ODE/SDE samplers). [src:ho-2020-ddpm] [src:cs231n]

## Picture

```quarry-visual
caption: Across a 100-step linear schedule, DDPM signal weight sqrt(alpha_bar_t) declines while noise weight sqrt(1 - alpha_bar_t) rises. [src:ho-2020-ddpm]
alt: 'A two-series line chart over the linear diffusion schedule as step t increases: the signal weight sqrt(alpha_bar_t) decreases while the noise weight sqrt(1 - alpha_bar_t) rises.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: DDPM forward schedule weights (T=100, beta 1e-4 to 0.02)
      data:
        values:
        - step: 0
          weight: 1
          series: Signal sqrt(alpha_bar)
        - step: 20
          weight: 0.98
          series: Signal sqrt(alpha_bar)
        - step: 40
          weight: 0.923
          series: Signal sqrt(alpha_bar)
        - step: 60
          weight: 0.834
          series: Signal sqrt(alpha_bar)
        - step: 80
          weight: 0.724
          series: Signal sqrt(alpha_bar)
        - step: 100
          weight: 0.603
          series: Signal sqrt(alpha_bar)
        - step: 0
          weight: 0
          series: Noise sqrt(1 - alpha_bar)
        - step: 20
          weight: 0.199
          series: Noise sqrt(1 - alpha_bar)
        - step: 40
          weight: 0.386
          series: Noise sqrt(1 - alpha_bar)
        - step: 60
          weight: 0.552
          series: Noise sqrt(1 - alpha_bar)
        - step: 80
          weight: 0.69
          series: Noise sqrt(1 - alpha_bar)
        - step: 100
          weight: 0.798
          series: Noise sqrt(1 - alpha_bar)
      mark: line
      encoding:
        x:
          field: step
          type: quantitative
          title: Diffusion step t
        "y":
          field: weight
          type: quantitative
          title: Forward coefficient
        color:
          field: series
          type: nominal
  alt: 'A two-series line chart over the linear diffusion schedule as step t increases: the signal weight sqrt(alpha_bar_t) decreases while the noise weight sqrt(1 - alpha_bar_t) rises.'
```

![A two-series line chart over the linear diffusion schedule as step t increases: the signal weight sqrt(alpha_bar_t) decreases while the noise weight sqrt(1 - alpha_bar_t) rises.](./assets/diagrams/gans-and-diffusion-models-picture-1.svg)

## Why it works

GANs and diffusion models represent two distinct generative paradigms: single-pass implicit adversarial sampling versus iterative likelihood-aligned denoising. [src:ho-2020-ddpm] Knowing their exact training objectives and sampling costs clarifies why modern image, video, and audio pipelines pair a VAE latent space with a diffusion denoiser while latency-critical synthesis uses distilled or adversarial generators. [src:cs231n]

## The rule

In GAN training, update `G` with the non-saturating objective `-log D(G(z))` and track sample diversity alongside discriminator outputs; in DDPM training, jump directly to random `t` via `alpha_bar_t`, condition the denoiser on `t`, and budget inference latency for multi-step reverse sampling. [src:goodfellow-2014] [src:ho-2020-ddpm]

## How to do it

1. Precompute the DDPM schedule buffers `beta_t`, `alpha_t = 1 - beta_t`, and `alpha_bar_t = cumprod(alpha_t)` once before training. [src:ho-2020-ddpm]
2. Verify `alpha_bar_T` approaches `0` at the final step `T` before training (for example, `T = 1000` with linear `beta` from `1e-4` to `0.02` reaches `alpha_bar_1000 ~= 4e-5`) so `x_T` closely matches `N(0, I)`. [src:ho-2020-ddpm]
3. At each diffusion training step, sample uniform `t in {1..T}` and `eps ~ N(0, I)`, compute `x_t = sqrt(alpha_bar_t) * x_0 + sqrt(1 - alpha_bar_t) * eps`, and regress `eps_theta(x_t, t)` against `eps` with MSE. [src:ho-2020-ddpm]
4. In a GAN loop, detach `G(z)` when updating `D` so discriminator gradients do not flow backward through `G`, then freeze `D` parameters when updating `G` with `-log D(G(z))`. [src:d2l-gan]
5. Budget generation compute by counting denoiser forward passes (`T` passes for vanilla DDPM vs `1` pass for a GAN generator). [src:cs231n]

## Worked example

```quarry-example
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/gan-minimax-and-ddpm-forward-numpy
  title: Evaluate GAN minimax equilibrium and DDPM closed-form forward noising in NumPy
  code: |-
    import numpy as np

    # 1) GAN minimax value V(D, G) = log D(x) + log(1 - D(G(z)))
    for label, d_real, d_fake in (("optimal p_g=p_data", 0.5, 0.5), ("sharp discriminator", 0.95, 0.05)):
        v = float(np.log(d_real) + np.log(1.0 - d_fake))
        print(f"GAN {label}: V(D,G)={v:.4f}")

    # 2) DDPM linear noise schedule (T=100, beta from 1e-4 to 0.02)
    T = 100
    betas = np.linspace(1e-4, 0.02, T)
    alpha_bar = np.cumprod(1.0 - betas)
    for t in (1, 50, 100):
        ab = float(alpha_bar[t - 1])
        print(f"t={t:3d}: alpha_bar={ab:.4f}, signal={np.sqrt(ab):.4f}, noise={np.sqrt(1.0 - ab):.4f}")

    # 3) Closed-form forward noising at t=50 and noise-prediction MSE
    x_0 = np.array([1.0, -1.0])
    eps = np.array([0.5, 0.5])
    ab50 = float(alpha_bar[49])
    x_50 = np.sqrt(ab50) * x_0 + np.sqrt(1.0 - ab50) * eps
    eps_pred = np.array([0.4, 0.6])
    mse = float(np.mean((eps - eps_pred) ** 2))
    print(f"x_50={np.round(x_50, 4).tolist()}, noise MSE={mse:.4f}")
  stdin: ""
  output: |
    GAN optimal p_g=p_data: V(D,G)=-1.3863
    GAN sharp discriminator: V(D,G)=-0.1026
    t=  1: alpha_bar=0.9999, signal=0.9999, noise=0.0100
    t= 50: alpha_bar=0.7772, signal=0.8816, noise=0.4720
    t=100: alpha_bar=0.3636, signal=0.6030, noise=0.7978
    x_50=[1.1176, -0.6456], noise MSE=0.0100
  text: When `p_g = p_data` (`D = 0.5`), the GAN minimax value equals `-ln(4) = -1.3863`, whereas a confident discriminator (`0.95` real, `0.05` fake) raises `V(D, G)` to `-0.1026`. In the 100-step DDPM schedule, `alpha_bar_t` drops from `0.9999` at `t = 1` to `0.7772` at `t = 50` and `0.3636` at `t = 100`, jumping directly to `x_50 = [1.1176, -0.6456]` in one formula with noise-prediction MSE `0.0100`. [src:goodfellow-2014] [src:ho-2020-ddpm]
```

## Trace

```quarry-trace
caption: Compare VAE, GAN, and DDPM generative model tradeoffs [src:cs231n]
columns:
- Model family
- Training objective
- Sampling passes and failure mode
rows:
- cells:
  - VAE
  - Maximize ELBO (recon - KL)
  - "1 decoder pass; blurry reconstructions or posterior collapse"
  text: Single-pass latent sampling with explicit likelihood bound. [src:cs231n]
- cells:
  - GAN
  - Minimax adversarial game between G and D
  - "1 generator pass; mode collapse and training oscillation"
  text: Implicit density with fast single-step sampling and saddle-point optimization. [src:goodfellow-2014]
- cells:
  - DDPM
  - MSE noise prediction E[||eps - eps_theta(x_t, t)||^2]
  - T iterative reverse steps; high inference latency
  text: Stable regression training over random timesteps traded against multi-step sampling cost. [src:ho-2020-ddpm]
```

## The trap

In a DDPM, one shared network `eps_theta(x_t, t)` handles every noise level from nearly clean (`t = 1`) to almost pure Gaussian noise (`t = T`). Omitting timestep conditioning (or passing unnormalized raw integers `t` instead of sinusoidal/learned embeddings) leaves the denoiser unable to tell how much noise is present in `x_t`, causing reverse sampling to drift off the data manifold. [src:ho-2020-ddpm]

## Quick checks

```quarry-quick
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/gan-optimal-discriminator-equilibrium
  q: In the original GAN minimax game, what is the optimal discriminator output `D*(x)` when `p_g = p_data`, and what is `V(D*, G)`?
  a: Wherever the common density is positive (`p_data(x) + p_g(x) > 0`), `D*(x) = p_data(x) / (p_data(x) + p_g(x)) = 0.5` (its value is unconstrained where both densities vanish), yielding `V(D*, G) = log(0.5) + log(0.5) = -log(4) ~= -1.3863`.
  why: When generated and real densities match identically, the Bayes-optimal classifier outputs `0.5` wherever the common density is positive and is unconstrained where both densities vanish.
  cite: goodfellow-2014
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/ddpm-closed-form-forward
  q: How does DDPM training avoid running `t` sequential noising steps to construct `x_t` from `x_0`?
  a: 'Using cumulative signal retention `alpha_bar_t = prod_(s=1..t) (1 - beta_s)`, it samples `x_t` in one closed-form step: `x_t = sqrt(alpha_bar_t) * x_0 + sqrt(1 - alpha_bar_t) * eps`.'
  why: Composing independent linear Gaussian transitions yields another Gaussian with analytically known mean and variance.
  cite: ho-2020-ddpm
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/gan-vs-diffusion-sampling-cost
  q: What is the primary inference-time cost difference between generating a sample from a GAN versus a vanilla DDPM?
  a: A GAN generates a sample in 1 forward pass through `G(z)`, whereas a vanilla DDPM runs `T` sequential forward passes through `eps_theta(x_t, t)` from `t = T` down to `1`.
  why: Each reverse diffusion step depends on the output of the previous step, preventing parallelization across denoising steps for one sample.
  cite: ho-2020-ddpm
```
