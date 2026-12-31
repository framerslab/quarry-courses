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
    url: https://arxiv.org/pdf/1406.2661
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: goodfellow-2016
    publisher: NeurIPS / arXiv
    title: 'NIPS 2016 Tutorial: Generative Adversarial Networks (arXiv:1701.00160)'
    url: https://arxiv.org/pdf/1701.00160
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: ho-2020-ddpm
    publisher: NeurIPS / arXiv
    title: Denoising Diffusion Probabilistic Models (arXiv:2006.11239)
    url: https://arxiv.org/pdf/2006.11239
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: song-2021-ddim
    publisher: ICLR / arXiv
    title: Denoising Diffusion Implicit Models (arXiv:2010.02502)
    url: https://arxiv.org/pdf/2010.02502
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: luo-2022
    publisher: arXiv
    title: 'Understanding Diffusion Models: A Unified Perspective (arXiv:2208.11970)'
    url: https://arxiv.org/pdf/2208.11970
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: lin-2023
    publisher: arXiv
    title: Common Diffusion Noise Schedules and Sample Steps are Flawed (arXiv:2305.08891)
    url: https://arxiv.org/pdf/2305.08891
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: 'Table 1: Common schedule definitions'
  - id: sun-2025
    publisher: arXiv
    title: Is Noise Conditioning Necessary for Denoising Generative Models? (arXiv:2502.13129)
    url: https://arxiv.org/pdf/2502.13129
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "6.1 Main Observations"
  - id: rombach-2022
    publisher: CVPR / arXiv
    title: High-Resolution Image Synthesis with Latent Diffusion Models (arXiv:2112.10752)
    url: https://arxiv.org/html/2112.10752
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: yang-2024-cogvideox
    publisher: arXiv
    title: 'CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer (arXiv:2408.06072)'
    url: https://arxiv.org/html/2408.06072
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: evans-2024-stable-audio
    publisher: arXiv
    title: Fast Timing-Conditioned Latent Audio Diffusion (arXiv:2402.04825)
    url: https://arxiv.org/html/2402.04825
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: d2l-gan
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 16.1: Generative Adversarial Networks'
    url: https://d2l.ai/chapter_generative-adversarial-networks/gan.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-image-diffusion
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 17.4: Diffusion for Images'
    url: https://d2l.ai/chapter_diffusion-models/image-diffusion.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "17.4.1 The Denoising U-Net"
  - id: lu-2022-dpm-solver-plus
    publisher: Machine Intelligence Research / arXiv
    title: 'DPM-Solver++: Fast Solver for Guided Sampling of Diffusion Probabilistic Models (arXiv:2211.01095)'
    url: https://arxiv.org/html/2211.01095
    accessed: "2026-12-25"
    license: arXiv non-exclusive distribution license 1.0
  - id: d2l-latent-diffusion
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 17.7: Latent Diffusion and Transformers'
    url: https://d2l.ai/chapter_diffusion-models/latent-diffusion.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-few-step
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 17.8: Few-Step Generation'
    url: https://d2l.ai/chapter_diffusion-models/few-step.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# GANs and diffusion models

## In plain words

A **Generative Adversarial Network (GAN)** pits a generator `G(z)` (mapping noise `z ~ p(z)` to synthetic samples) against a discriminator `D(x)` (estimating the probability that `x` came from real data `p_data` rather than `p_g`) in a two-player minimax game: `min_G max_D V(D, G) = E_(x ~ p_data)[log D(x)] + E_(z ~ p(z))[log(1 - D(G(z)))]`. For a fixed generator `G`, wherever `p_data(x) + p_g(x) > 0`, the optimal discriminator satisfies `D*(x) = p_data(x) / (p_data(x) + p_g(x))`; at the global equilibrium `p_g = p_data`, `D*(x) = 0.5` wherever the common density is positive (and is unconstrained where both densities vanish), giving `V(D*, G) = -log(4) ~= -1.3863` and matching minimization of Jensen-Shannon divergence between `p_data` and `p_g`. Early in training `D` rejects samples with confidence: its sigmoid output `D(G(z))` saturates near `0`, and almost no gradient of `log(1 - D(G(z)))` passes back through it to `G`. Practical loops instead minimize the non-saturating loss `-log D(G(z))`, which sends `G` a strong gradient there and shares the same fixed point. [src:goodfellow-2014] Because GAN training alternates saddle-point updates rather than minimizing one fixed scalar loss, it can exhibit **mode collapse** (where `G` maps diverse `z` inputs to only a small subset of real modes) or oscillating discriminator-generator dynamics. [src:goodfellow-2014] [src:goodfellow-2016]

**Denoising Diffusion Probabilistic Models (DDPMs)** replace adversarial play with a fixed Markov forward noising chain and a regression objective. Given a variance schedule `beta_1, ..., beta_T` with `alpha_t = 1 - beta_t` and cumulative product `alpha_bar_t = prod_(s=1..t) alpha_s`, each forward step adds Gaussian noise `q(x_t | x_(t-1)) = N(sqrt(1 - beta_t) x_(t-1), beta_t I)`. Because sums of independent Gaussians stay Gaussian, any step `t` can be sampled in closed form directly from `x_0`: `x_t = sqrt(alpha_bar_t) x_0 + sqrt(1 - alpha_bar_t) eps` with `eps ~ N(0, I)`. [src:ho-2020-ddpm] [src:luo-2022] [src:song-2021-ddim]

To train the reverse process, DDPM samples a random step `t in {1, ..., T}` and Gaussian noise `eps`, constructs `x_t`, and trains a neural network `eps_theta(x_t, t)` (conditioned on timestep `t`) using simple mean squared error `L_simple = E_(t, x_0, eps)[||eps - eps_theta(x_t, t)||^2]`. [src:ho-2020-ddpm] At generation time, DDPM starts from pure noise `x_T ~ N(0, I)` and iteratively denoises `x_T -> x_(T-1) -> ... -> x_0` over `T` sequential network evaluations (or fewer steps with accelerated ODE/SDE samplers). [src:ho-2020-ddpm] [src:lu-2022-dpm-solver-plus]

## Picture

```quarry-visual
caption: Across a 100-step linear schedule, shortened for illustration, DDPM signal weight sqrt(alpha_bar_t) declines while noise weight sqrt(1 - alpha_bar_t) rises. A training schedule runs until the signal is close to 0. [src:ho-2020-ddpm]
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

GANs and diffusion models represent two distinct generative paradigms: single-pass implicit adversarial sampling versus iterative likelihood-aligned denoising. [src:goodfellow-2016] [src:ho-2020-ddpm] Knowing their exact training objectives and sampling costs clarifies why modern image, video, and audio pipelines pair a VAE latent space with a diffusion denoiser [src:d2l-latent-diffusion] [src:yang-2024-cogvideox] [src:evans-2024-stable-audio] while latency-critical synthesis uses distilled or adversarial generators. [src:d2l-few-step]

## The rule

In GAN training, update `G` with the non-saturating objective `-log D(G(z))` and track sample diversity alongside discriminator outputs; in DDPM training, jump directly to random `t` via `alpha_bar_t`, condition the denoiser on `t`, and budget inference latency for multi-step reverse sampling. [src:goodfellow-2014] [src:ho-2020-ddpm]

## How to do it

1. Precompute the DDPM schedule buffers `beta_t`, `alpha_t = 1 - beta_t`, and `alpha_bar_t = cumprod(alpha_t)` once before training. [src:ho-2020-ddpm]
2. Verify `alpha_bar_T` approaches `0` at the final step `T` before training (for example, `T = 1000` with linear `beta` from `1e-4` to `0.02` reaches `alpha_bar_1000 ~= 4e-5`) so `x_T` closely matches `N(0, I)`. [src:ho-2020-ddpm] [src:lin-2023]
3. At each diffusion training step, sample uniform `t in {1..T}` and `eps ~ N(0, I)`, compute `x_t = sqrt(alpha_bar_t) * x_0 + sqrt(1 - alpha_bar_t) * eps`, and regress `eps_theta(x_t, t)` against `eps` with MSE. [src:ho-2020-ddpm]
4. In a GAN loop, detach `G(z)` when updating `D` so discriminator gradients do not flow backward through `G`, freeze `D` parameters while updating `G` with `-log D(G(z))`, and unfreeze them before the next `D` update. [src:d2l-gan]
5. Budget generation compute by counting denoiser forward passes (`T` passes for vanilla DDPM vs `1` pass for a GAN generator). [src:song-2021-ddim]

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
  text: When `p_g = p_data` (`D = 0.5`), the GAN minimax value equals `-ln(4) = -1.3863`, whereas a confident discriminator (`0.95` real, `0.05` fake) raises `V(D, G)` to `-0.1026`. In the 100-step DDPM schedule, shortened to illustrate the formula, `alpha_bar_t` drops from `0.9999` at `t = 1` to `0.7772` at `t = 50` and `0.3636` at `t = 100`, jumping directly to `x_50 = [1.1176, -0.6456]` in one formula with noise-prediction MSE `0.0100` (a mean over the two coordinates; the squared norm in the objective is twice that). A schedule for training runs longer, until `alpha_bar_T` is close to `0`.
```

## Trace

```quarry-trace
caption: Compare VAE, GAN, and DDPM generative model tradeoffs
columns:
- Model family
- Training objective
- Sampling passes and failure mode
rows:
- cells:
  - VAE
  - Maximize ELBO (reconstruction log-likelihood - KL)
  - "1 decoder pass; blurry reconstructions or posterior collapse"
  text: Single-pass latent sampling with explicit likelihood bound. [src:luo-2022] [src:goodfellow-2016]
- cells:
  - GAN
  - Minimax adversarial game between G and D
  - "1 generator pass; mode collapse and training oscillation"
  text: Implicit density with fast single-step sampling and saddle-point optimization. [src:goodfellow-2016]
- cells:
  - DDPM
  - MSE noise prediction E[||eps - eps_theta(x_t, t)||^2]
  - T iterative reverse steps; high inference latency
  text: Stable regression training over random timesteps traded against multi-step sampling cost. [src:ho-2020-ddpm] [src:rombach-2022]
```

## The trap

In a DDPM, one shared network `eps_theta(x_t, t)` handles every noise level from nearly clean (`t = 1`) to almost pure Gaussian noise (`t = T`). [src:ho-2020-ddpm] Embed `t` with sines and cosines, as DDPM does, at frequencies that suit the range of `t`, so that the network can tell nearby noise levels apart. [src:ho-2020-ddpm] [src:d2l-image-diffusion] Without `t` the network has to infer the noise level from `x_t` alone: in one comparison most such models lost only a little sample quality, but the deterministic DDIM sampler failed badly. [src:sun-2025]

## Quick checks

```quarry-quick
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/gan-optimal-discriminator-equilibrium
  q: In the original GAN minimax game, what is the optimal discriminator output `D*(x)` when `p_g = p_data`, and what is `V(D*, G)`?
  a: Wherever the common density is positive (`p_data(x) + p_g(x) > 0`), `D*(x) = p_data(x) / (p_data(x) + p_g(x)) = 0.5` (its value is unconstrained where both densities vanish), yielding `V(D*, G) = log(0.5) + log(0.5) = -log(4) ~= -1.3863`.
  why: With equal densities, a sample at any `x` is as likely to be real as generated, and the game weights both sources equally.
  cite: goodfellow-2014
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/ddpm-closed-form-forward
  q: How does DDPM training avoid running `t` sequential noising steps to construct `x_t` from `x_0`?
  a: 'Using cumulative signal retention `alpha_bar_t = prod_(s=1..t) (1 - beta_s)`, it samples `x_t` in one closed-form step: `x_t = sqrt(alpha_bar_t) * x_0 + sqrt(1 - alpha_bar_t) * eps`.'
  why: Composing independent linear Gaussian transitions yields another Gaussian with analytically known mean and variance.
  cite: ho-2020-ddpm
- id: deep-learning/generative-models-and-training-at-scale/gans-and-diffusion-models/gan-vs-diffusion-sampling-cost
  q: What is the primary inference-time cost difference between generating a sample from a GAN versus a vanilla DDPM?
  a: A GAN generates a sample in 1 forward pass through `G(z)`, whereas a vanilla DDPM runs `T` sequential forward passes through `eps_theta(x_t, t)` from `t = T` down to `1`.
  why: Each reverse step of a vanilla DDPM takes the output of the previous step as its input, so the steps of one sample run one after another.
  cite: ho-2020-ddpm
```
