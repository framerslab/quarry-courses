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
    url: https://arxiv.org/pdf/1312.6114
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: kingma-welling-2019
    publisher: Foundations and Trends in Machine Learning / arXiv
    title: An Introduction to Variational Autoencoders (arXiv:1906.02691)
    url: https://arxiv.org/pdf/1906.02691
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: bank-2020
    publisher: arXiv
    title: Autoencoders (arXiv:2003.05991)
    url: https://arxiv.org/pdf/2003.05991
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: bowman-2016
    publisher: arXiv
    title: Generating Sentences from a Continuous Space (arXiv:1511.06349)
    url: https://arxiv.org/pdf/1511.06349
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: he-2019
    publisher: ICLR / arXiv
    title: Lagging Inference Networks and Posterior Collapse in Variational Autoencoders (arXiv:1901.05534)
    url: https://arxiv.org/pdf/1901.05534
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: tensorflow-cvae
    publisher: TensorFlow
    title: 'TensorFlow Core tutorials: Convolutional Variational Autoencoder'
    url: https://www.tensorflow.org/tutorials/generative/cvae
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: pyro-vae
    publisher: Pyro Contributors
    title: 'Pyro Tutorials 1.9.3 documentation: Variational Autoencoders'
    url: https://pyro.ai/examples/vae.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: dehaene-2021
    publisher: arXiv
    title: Re-parameterizing VAEs for stability (arXiv:2106.13739)
    url: https://arxiv.org/pdf/2106.13739
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.1 Problem analysis"
  - id: d2l-latent-diffusion
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 17.7: Latent Diffusion and Transformers'
    url: https://d2l.ai/chapter_diffusion-models/latent-diffusion.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "17.7.1 Perceptual Compression"
---

# Autoencoders and variational autoencoders

## In plain words

A deterministic **autoencoder** pairs an encoder `z = f_enc(x)` that compresses an input `x` into a lower-dimensional bottleneck vector `z` with a decoder `x_hat = f_dec(z)` trained to minimize reconstruction error such as `||x - x_hat||^2`. [src:bank-2020] Because no distribution constraint shapes the bottleneck, a plain autoencoder can pack training examples onto isolated islands in latent space, leaving large regions that decode to arbitrary outputs when sampled directly. [src:bowman-2016] [src:d2l-latent-diffusion]

A **Variational Autoencoder (VAE)** defines a probabilistic latent-variable model with prior `p(z) = N(0, I)` and an encoder network `q_phi(z | x) = N(z; mu(x), diag(sigma^2(x)))` that predicts a mean vector `mu` and log-variance vector `logvar = log(sigma^2)`. Exact marginal likelihood `log p_theta(x) = log integral p_theta(x | z) p(z) dz` is intractable for deep decoders, so VAE training maximizes the **Evidence Lower Bound (ELBO)**: `ELBO(x) = E_(z ~ q_phi(z|x))[log p_theta(x | z)] - D_KL(q_phi(z | x) || p(z))`. Minimizing `-ELBO` balances reconstruction fidelity against pulling `q_phi(z | x)` toward `N(0, I)`. For a diagonal Gaussian posterior against `N(0, I)`, the KL term evaluates in closed form as `D_KL = -0.5 * sum_j (1 + logvar_j - mu_j^2 - exp(logvar_j))`. [src:kingma-2013] [src:kingma-welling-2019] Predicting `logvar = log(sigma^2)` lets an unconstrained linear layer output any real value while `sigma = exp(0.5 * logvar)` remains strictly positive and enters the closed-form KL directly without taking `log` of tiny variances (parameterizing `sigma` directly through a strictly positive map is also valid). [src:tensorflow-cvae] [src:kingma-2013] [src:pyro-vae] When an expressive decoder models `p(x)` without using `z`, optimization can drive `q_phi(z | x) ~= N(0, I)` across inputs so `D_KL` approaches `0` and the decoder ignores the latent code (**posterior collapse**). [src:he-2019]

Treating the draw `z ~ N(mu, diag(sigma^2))` as an opaque random step leaves backpropagation no path to `mu` and `sigma`, because nothing says how the drawn value moves with them. The **reparameterization trick** moves randomness into an auxiliary parameter-free draw `eps ~ N(0, I)` and computes `z = mu + sigma * eps` (`sigma = exp(0.5 * logvar)`). Now, for each coordinate, `dz / dmu = 1` and `dz / dsigma = eps` pass gradients directly through the latent bottleneck into the encoder weights during standard backpropagation. [src:kingma-welling-2019] [src:kingma-2013]

## Picture

```quarry-visual
caption: Reparameterization isolates stochastic noise eps so gradients flow directly into encoder outputs mu and logvar. [src:kingma-2013]
alt: 'A left-to-right flowchart: Input x enters Encoder producing mu and logvar; a separate KL branch computes KL(q || N(0,I)), while mu, sigma=exp(0.5*logvar), and external noise eps combine at z = mu + sigma * eps, which feeds Decoder to yield x_hat; Reconstruction loss compares x_hat with x.'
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
        LV --> Sig[sigma = exp of 0.5 * logvar]
        Sig --> Rep
        Eps((eps ~ N 0 I)) --> Rep
        Rep --> Dec[Decoder]
        Dec --> Xhat((x_hat))
        Xhat --> Rec[Recon loss]
        X --> Rec
    title: VAE forward graph with reparameterization and ELBO terms
  alt: 'A left-to-right flowchart: Input x enters Encoder producing mu and logvar; a separate KL branch computes KL(q || N(0,I)), while mu, sigma=exp(0.5*logvar), and external noise eps combine at z = mu + sigma * eps, which feeds Decoder to yield x_hat; Reconstruction loss compares x_hat with x.'
```

![A left-to-right flowchart: Input x enters Encoder producing mu and logvar; a separate KL branch computes KL(q || N(0,I)), while mu, sigma=exp(0.5*logvar), and external noise eps combine at z = mu + sigma * eps, which feeds Decoder to yield x_hat; Reconstruction loss compares x_hat with x.](./assets/diagrams/autoencoders-and-variational-autoencoders-picture-1.svg)

## Why it works

Deterministic bottlenecks compress data for dimensionality reduction or anomaly scoring, whereas VAEs provide a structured, sampleable latent space used directly in latent diffusion models and representation learning. [src:bank-2020] [src:d2l-latent-diffusion] [src:kingma-welling-2019] How heavily the KL term is weighted decides how regular the latent space becomes: with a very small weight, reconstruction stays in charge. [src:d2l-latent-diffusion]

## The rule

Have the VAE encoder predict `mu` and either `logvar` (with `sigma = exp(0.5 * logvar)`) or a strictly positive scale `sigma`, sample via `z = mu + sigma * eps`, and minimize `loss = recon_loss + kl_loss` while logging both terms separately to detect posterior collapse. [src:kingma-2013] [src:bowman-2016]

## How to do it

1. Split the encoder output head into two unconstrained linear layers producing `mu` and `logvar` of shape `(B, d_z)`. [src:kingma-2013]
2. Compute `sigma = exp(0.5 * logvar)`, draw `eps ~ N(0, I)` of shape `(B, d_z)`, and form `z = mu + sigma * eps`. [src:kingma-2013] [src:tensorflow-cvae]
3. Evaluate the closed-form per-example KL divergence `-0.5 * sum(1 + logvar - mu^2 - exp(logvar), axis=-1)` and average over the batch. [src:kingma-2013]
4. Pass `z` through the decoder to obtain the reconstruction `x_hat`, compute per-example reconstruction negative log-likelihood (summed across feature dimensions so its scale matches the summed KL term), average it over the batch as you did the KL term, and minimize `recon + kl`. [src:kingma-2013]
5. Monitor `kl` across training epochs; if `kl` collapses near `0` while reconstruction stagnates, inspect decoder capacity or KL warmup scheduling. [src:bowman-2016]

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

    # Squared error: Gaussian negative log-likelihood up to a constant, for output variance 0.5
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
  text: From `logvar = [0, -ln(2)]`, `sigma` evaluates to `[1.0, 0.7071]` and reparameterization produces `z = [0.9, -1.0657]` with exact pathwise derivatives `dz/dmu = [1.0, 1.0]` and `dz/dsigma = [0.4, -0.8]`. Combining reconstruction error `0.0900` with closed-form Gaussian KL `0.3466` gives estimated `ELBO = -0.4366` (up to an additive constant, for a Gaussian decoder with variance `0.5` per dimension) and training loss `-ELBO = 0.4366`.
```

## Trace

```quarry-trace
caption: Compare deterministic autoencoders against variational autoencoders
columns:
- Property
- Deterministic Autoencoder
- Variational Autoencoder (VAE)
rows:
- cells:
  - Encoder output
  - Single point z = f_enc(x)
  - Distribution parameters (mu(x), logvar(x))
  text: 'With a two-dimensional latent space, the encoder gives four numbers per input: two means and two log-variances. [src:kingma-2013]'
- cells:
  - Training objective
  - Reconstruction loss only
  - Reconstruction loss + D_KL(q(z|x) || N(0, I))
  text: With a reconstruction loss of `0.0900` and a KL term of `0.3466`, the VAE's loss is `0.4366`.
- cells:
  - New sample generation
  - Latent space may contain unmapped gaps
  - Sample z ~ N(0, I) and run decoder f_dec(z)
  text: Prior matching defines a direct sampling distribution at inference time. [src:bowman-2016] [src:tensorflow-cvae]
```

## The trap

Because `ELBO = -recon_loss - kl_loss` is *maximized*, gradient descent minimizes `-ELBO = recon_loss + kl_loss`. [src:kingma-2013] [src:tensorflow-cvae] Writing `loss = recon_loss - kl_loss` by copying the minus sign from the ELBO equation rewards an ever larger `D_KL`, which has no upper bound, so the loss has no minimum. [src:dehaene-2021] Also avoid averaging `recon_loss` across pixels while summing `kl_loss` across latent dimensions, which silently multiplies the relative KL weight by the number of pixels.

## Quick checks

```quarry-quick
- id: deep-learning/generative-models-and-training-at-scale/autoencoders-and-variational-autoencoders/reparameterization-gradient-path
  q: Why does writing `z = mu + sigma * eps` with `eps ~ N(0, I)` allow backpropagation into a VAE encoder?
  a: It moves the stochastic sampling step into an external parameter-free input `eps`, making `z` a deterministic differentiable function of `mu` and `sigma` with `dz/dmu = 1` and `dz/dsigma = eps` for each coordinate.
  why: An opaque random draw gives reverse-mode autodiff no rule for how `z` changes when `mu` or `sigma` change; the formula gives it one.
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
  cite: he-2019
```
