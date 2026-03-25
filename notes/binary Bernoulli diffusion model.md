---
aliases:
  - "BBDM"
  - "Bernoulli diffusion"
  - "BerDiff"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[diffusion models]]"
isA:
  - "[[diffusion model]]"
Created: "[[25-03-2026]]"
---

The binary Bernoulli diffusion model (BBDM) is a diffusion model variant introduced in [[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|Chen et al. (2024)]] that replaces Gaussian noise with Bernoulli noise as the diffusion kernel. This design choice matches the inherently discrete, binary nature of segmentation masks, where each pixel belongs to one of C classes represented as binary indicators.

## Forward Process

The forward process gradually corrupts the ground-truth binary mask y_0 by interpolating with the prior mask f(x) via a Bernoulli distribution:

q(y_t | y_{t-1}, f(x)) = B((1 - beta_t) y_{t-1} + beta_t f(x))

The noise schedule uses a cosine schedule with T=10 timesteps. The Bernoulli-sampled noise epsilon can be computed as y_0 XOR epsilon, where epsilon ~ B((1 - alpha_bar_t) |f(x) - y_0|).

## Reverse Process

The reverse process starts from y_T ~ B(f(x)) (the prior mask) and iteratively estimates the Bernoulli noise to recover a cleaner mask at each step, using a calibration function F_C that estimates the posterior q(y_{t-1} | y_t, y_0, f(x)).

## Advantages over Gaussian Diffusion

- **Discrete targets**: Segmentation masks are binary; Bernoulli noise naturally preserves this structure, unlike Gaussian noise which produces continuous intermediate states
- **Efficiency**: Only T=10 steps needed (vs. T=1000 for Gaussian diffusion models like DiffEnsemble)
- **Better performance**: Bernoulli diffusion (BerDiff) consistently outperforms Gaussian-based DiffEnsemble on both Synapse and BraTS datasets

---
#concept
