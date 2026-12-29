---
id: db563134-28b1-54df-b375-0a9a60ddd32d
slug: autoencoders-and-variational-autoencoders
title: Autoencoders and variational autoencoders
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/generative-models-and-training-at-scale/autoencoders-and-variational-autoencoders
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: kingma-2013
    publisher: ICLR / arXiv
    title: Auto-Encoding Variational Bayes (arXiv:1312.6114)
    url: https://arxiv.org/abs/1312.6114
    accessed: "2026-12-10"
    license: All rights reserved
  - id: goodfellow-dl
    publisher: MIT Press
    title: 'Deep Learning: Chapter 14 - Autoencoders'
    url: https://www.deeplearningbook.org/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs231n
    publisher: Stanford University
    title: 'CS231n Convolutional Neural Networks for Visual Recognition: Generative Models'
    url: https://cs231n.github.io/
    accessed: "2026-12-10"
    license: All rights reserved
---

# Autoencoders and variational autoencoders

## In plain words

A deterministic **autoencoder** pairs an encoder `z = f_enc(x)` that compresses an input `x` into a lower-dimensional bottleneck vector `z` with a decoder `x_hat = f_dec(z)` trained to minimize reconstruction error such as `||x - x_hat||^2`. Because no distribution constraint shapes the bottleneck, a plain autoencoder can pack training examples onto isolated islands in latent space, leaving large regions that decode to arbitrary outputs when sampled directly. [src:goodfellow-dl] [src:cs231n]

A **Variational Autoencoder (VAE)** defines a probabilistic latent-variable model with prior `p(z) = N(0, I)` and an encoder network `q_phi(z | x) = N(z; mu(x), diag(sigma^2(x)))` that predicts a mean vector `mu` and log-variance vector `logvar = log(sigma^2)`. Exact marginal likelihood `log p_theta(x) = log integral p_theta(x | z) p(z) dz` is intractable for deep decoders, so VAE training maximizes the **Evidence Lower Bound (ELBO)**: `ELBO(x) = E_(z ~ q_phi(z|x))[log p_theta(x | z)] - D_KL(q_phi(z | x) || p(z))`. Minimizing `-ELBO` balances reconstruction fidelity against pulling `q_phi(z | x)` toward `N(0, I)`. For a diagonal Gaussian posterior against `N(0, I)`, the KL term evaluates in closed form as `D_KL = -0.5 * sum_j (1 + logvar_j - mu_j^2 - exp(logvar_j))`. Predicting `logvar = log(sigma^2)` lets an unconstrained linear layer output any real value while `sigma = exp(0.5 * logvar)` remains strictly positive and enters the closed-form KL directly without taking `log` of tiny variances (parameterizing `sigma` directly through a strictly positive map is also valid). When an expressive decoder models `p(x)` without using `z`, optimization can drive `q_phi(z | x) ~= N(0, I)` across inputs so `D_KL` approaches `0` and the decoder ignores the latent code (**posterior collapse**). [src:kingma-2013] [src:cs231n]

Sampling `z ~ N(mu, diag(sigma^2))` directly creates a stochastic node whose output has no pathwise derivative with respect to `mu` or `sigma`. The **reparameterization trick** moves randomness into an auxiliary parameter-free draw `eps ~ N(0, I)` and computes `z = mu + sigma * eps` (`sigma = exp(0.5 * logvar)`). Now `dz / dmu = 1` and `dz / dsigma = eps` pass gradients directly through the latent bottleneck into the encoder weights during standard backpropagation. [src:kingma-2013]

## Picture

```quarry-visual
caption: Reparameterization isolates stochastic noise eps so gradients flow directly into encoder outputs mu and logvar. [src:kingma-2013]
alt: 'A left-to-right flowchart: Input x enters Encoder producing mu and logvar; a separate KL branch computes KL(q || N(0,I)), while mu, sigma=exp(0.5*logvar), and external noise eps combine at z = mu + sigma * eps, which feeds Decoder to yield x_hat and Reconstruction loss.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X((x)) --> Enc[Encoder]
        Enc --> Mu[mu]
        Enc --> LV[logvar]
        Mu --> KL[KL vs N 0 I]
        LV --> KL
        Mu --> Rep[z = mu + sigma * eps]
        LV --> Rep
        Eps((eps ~ N 0 I)) --> Rep
        Rep --> Dec[Decoder]
        Dec --> Xhat((x_hat))
        Xhat --> Rec[Recon loss]
    title: VAE forward graph with reparameterization and ELBO terms
  alt: 'A left-to-right flowchart: Input x enters Encoder producing mu and logvar; a separate KL branch computes KL(q || N(0,I)), while mu, sigma=exp(0.5*logvar), and external noise eps combine at z = mu + sigma * eps, which feeds Decoder to yield x_hat and Reconstruction loss.'
```

![A left-to-right flowchart: Input x enters Encoder producing mu and logvar; a separate KL branch computes KL(q || N(0,I)), while mu, sigma=exp(0.5*logvar), and external noise eps combine at z = mu + sigma * eps, which feeds Decoder to yield x_hat and Reconstruction loss.](./assets/diagrams/autoencoders-and-variational-autoencoders-picture-1.svg)

## Why it works

Deterministic bottlenecks compress data for dimensionality reduction or anomaly scoring, whereas VAEs provide a structured, sampleable latent space used directly in latent diffusion models and representation learning. [src:kingma-2013] [src:cs231n] Tracking the reconstruction-versus-KL tradeoff is the foundation of likelihood-based deep generative modeling. [src:goodfellow-dl]

## The rule

Have the VAE encoder predict `mu` and either `logvar` (with `sigma = exp(0.5 * logvar)`) or a strictly positive scale `sigma`, sample via `z = mu + sigma * eps`, and minimize `loss = recon_loss + kl_loss` while logging both terms separately to detect posterior collapse. [src:kingma-2013]

## How to do it

1. Split the encoder output head into two unconstrained linear layers producing `mu` and `logvar` of shape `(B, d_z)`. [src:kingma-2013]
2. Compute `sigma = exp(0.5 * logvar)`, draw `eps ~ N(0, I)` of shape `(B, d_z)`, and form `z = mu + sigma * eps`. [src:kingma-2013]
3. Evaluate the closed-form per-example KL divergence `-0.5 * sum(1 + logvar - mu^2 - exp(logvar), axis=-1)` and average over the batch. [src:kingma-2013]
4. Pass `z` through the decoder to obtain the reconstruction `x_hat`, compute per-example reconstruction negative log-likelihood (summed across feature dimensions so its scale matches the summed KL term), and minimize `recon + kl`. [src:cs231n]
5. Monitor `kl` across training epochs; if `kl` collapses near `0` while reconstruction stagnates, inspect decoder capacity or KL warmup scheduling. [src:goodfellow-dl]

## Worked example

```quarry-example
- id: deep-learning/generative-models-and-training-at-scale/autoencoders-and-variational-autoencoders/vae-reparam-and-elbo-numpy
  title: Compute VAE reparameterization, closed-form Gaussian KL, and ELBO in NumPy
  code: |-
    import numpy as np

    # VAE reparameterization z = mu + sigma * eps and exact Gaussian KL divergence
    mu = np.array([0.5, -0.5])
    logvar = np.array([0.0, -np.log(2.0)])
    sigma = np.exp(0.5 * logvar)
    eps = np.array([0.4, -0.8])

    z = mu + sigma * eps
    # Closed-form KL(N(mu, diag(sigma^2)) || N(0, I))
    kl = -0.5 * float(np.sum(1.0 + logvar - mu ** 2 - np.exp(logvar)))

    # Squared-error reconstruction term (negative log-likelihood up to constant)
    x = np.array([1.0, 0.0, 0.5])
    x_hat = np.array([0.8, 0.2, 0.4])
    recon = float(np.sum((x - x_hat) ** 2))
    elbo = -recon - kl
    loss = recon + kl

    print("sigma:", np.round(sigma, 4).tolist(), "z:", np.round(z, 4).tolist())
    print(f"dz/dmu=[1.0, 1.0], dz/dsigma={eps.tolist()}")
    print(f"recon={recon:.4f}, kl={kl:.4f}, ELBO={elbo:.4f}, loss={loss:.4f}")
  stdin: ""
  output: |
    sigma: [1.0, 0.7071] z: [0.9, -1.0657]
    dz/dmu=[1.0, 1.0], dz/dsigma=[0.4, -0.8]
    recon=0.0900, kl=0.3466, ELBO=-0.4366, loss=0.4366
  text: From `logvar = [0, -ln(2)]`, `sigma` evaluates to `[1.0, 0.7071]` and reparameterization produces `z = [0.9, -1.0657]` with exact pathwise derivatives `dz/dmu = [1.0, 1.0]` and `dz/dsigma = [0.4, -0.8]`. Combining reconstruction error `0.0900` with closed-form Gaussian KL `0.3466` gives estimated `ELBO = -0.4366` (up to an additive Gaussian constant) and training loss `-ELBO = 0.4366`. [src:kingma-2013]
```

## Trace

```quarry-trace
caption: Compare deterministic autoencoders against variational autoencoders [src:cs231n]
columns:
- Property
- Deterministic Autoencoder
- Variational Autoencoder (VAE)
rows:
- cells:
  - Encoder output
  - Single point z = f_enc(x)
  - Distribution parameters (mu(x), logvar(x))
  text: The VAE maps each input to a Gaussian distribution over latent coordinates rather than one point. [src:kingma-2013]
- cells:
  - Training objective
  - Reconstruction loss only
  - Reconstruction loss + D_KL(q(z|x) || N(0, I))
  text: Adding KL divergence regularizes the aggregated latent codes toward the unit Gaussian prior. [src:kingma-2013]
- cells:
  - New sample generation
  - Latent space may contain unmapped gaps
  - Sample z ~ N(0, I) and run decoder f_dec(z)
  text: Prior matching defines a direct sampling distribution at inference time. [src:cs231n]
```

## The trap

Because `ELBO = -recon_loss - kl_loss` is *maximized*, gradient descent minimizes `-ELBO = recon_loss + kl_loss`. Writing `loss = recon_loss - kl_loss` by copying the minus sign from the ELBO equation drives `D_KL` toward infinity and causes `logvar` to overflow to `NaN` within a few steps. Also avoid averaging `recon_loss` across pixels while summing `kl_loss` across latent dimensions, which silently multiplies the relative KL weight by the number of pixels. [src:kingma-2013] [src:cs231n]

## Quick checks

```quarry-quick
- id: deep-learning/generative-models-and-training-at-scale/autoencoders-and-variational-autoencoders/reparameterization-gradient-path
  q: Why does writing `z = mu + sigma * eps` with `eps ~ N(0, I)` allow backpropagation into a VAE encoder?
  a: It moves the stochastic sampling step into an external parameter-free input `eps`, making `z` a deterministic differentiable function of `mu` and `sigma` with `dz/dmu = 1` and `dz/dsigma = eps`.
  why: Reverse-mode autodiff cannot differentiate directly through a random sampling operation whose distribution depends on network weights.
  cite: kingma-2013
- id: deep-learning/generative-models-and-training-at-scale/autoencoders-and-variational-autoencoders/elbo-two-terms-tradeoff
  q: What competing pressures do the two terms of the VAE ELBO exert on the encoder `q_phi(z | x)`?
  a: The reconstruction log-likelihood term pushes `q_phi(z | x)` to preserve input-specific information in `z`, while the KL divergence term pulls `q_phi(z | x)` toward the input-independent prior `N(0, I)`.
  why: Balancing both terms trades per-example reconstruction sharpness against smooth coverage of the prior latent distribution.
  cite: kingma-2013
- id: deep-learning/generative-models-and-training-at-scale/autoencoders-and-variational-autoencoders/posterior-collapse-mechanism
  q: What characterizes posterior collapse in a trained VAE?
  a: The encoder sets `q_phi(z | x) ~= N(0, I)` (`mu ~= 0`, `sigma ~= 1`) for every input `x` so `D_KL` drops near `0` and the decoder ignores the latent code `z`.
  why: When an expressive decoder models `p(x)` without using `z`, setting `q(z | x) = p(z)` zeroes the KL penalty.
  cite: cs231n
```
