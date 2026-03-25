---
aliases:
  - ASOODEH2020
  - "Contraction of E_gamma-Divergence"
year: 2020
hasTopic:
  - "[[differential privacy]]"
  - "[[information theory]]"
author:
  - "[[Shahab Asoodeh]]"
  - "[[Mario Diaz]]"
  - "[[Flavio du Pin Calmon]]"
project: []
publishedIn: "[[ISIT]]"
citeKey: ASOODEH2020
url: https://arxiv.org/abs/2012.11035
semantic_scholar_id: "f945cc091303001ead54088d52a654f87ec9397b"
citation_count:
influential_citation_count:
tldr: "Derives a closed-form expression for the contraction coefficient of Markov kernels under E_gamma-divergence (hockey-stick divergence), generalizing Dobrushin's formula from total variation to any gamma >= 1, with applications to local and central differential privacy guarantees for iterative algorithms."
Created: "[[22-03-2026]]"
---

> [!abstract]-
> We investigate the contraction coefficients derived from strong data processing inequalities for the E_gamma-divergence. By generalizing the celebrated Dobrushin's coefficient from total variation distance to E_gamma-divergence, we derive a closed-form expression for the contraction of E_gamma-divergence. This result has fundamental consequences in two privacy settings. First, it implies that local differential privacy can be equivalently expressed in terms of the contraction of E_gamma-divergence. Second, it leads to a new information-theoretic technique for analyzing privacy guarantees of online algorithms. In this technique, we view such algorithms as a composition of amplitude-constrained Gaussian channels and then relate their contraction coefficients under E_gamma-divergence to the overall differential privacy guarantees.

## Summary

This paper establishes the contraction theory for $E_\gamma$-divergence (the [[hockey-stick divergence]]), which is central to Koloskova et al.'s (2025) analysis of [[certified approximate unlearning]] for non-convex models. The key contribution is a closed-form formula for the contraction coefficient of a Markov kernel $K$ under $E_\gamma$-divergence, directly generalizing Dobrushin's classical result for total variation (the $\gamma = 1$ case).

The main result (Theorem 2) shows that for any $\gamma \geq 1$, the contraction coefficient under $E_\gamma$-divergence equals the supremum of $E_\gamma$ between point-mass outputs of the kernel:

$$\eta_\gamma(K) = \sup_{x_1, x_2 \in \mathcal{D}} E_\gamma(K(\cdot|x_1) \| K(\cdot|x_2))$$

This formula reduces the computation of the contraction coefficient to evaluating $E_\gamma$ between pairs of output distributions. For the amplitude-constrained additive Gaussian kernel $K(\cdot|x) = \mathcal{N}(x, \sigma^2 I_d)$ with domain $\mathcal{D}$, the contraction coefficient is given by:

$$\eta_\gamma(K) = \theta_\gamma(\operatorname{dia}(\mathcal{D}) / \sigma)$$

where $\theta_\gamma(r) = Q(\log(\gamma)/r - r/2) - \gamma \cdot Q(\log(\gamma)/r + r/2)$, with $Q$ being the Gaussian tail probability function. This is the explicit formula used in Koloskova et al.'s Lemma A.3 for bounding [[hockey-stick divergence for Gaussians]].

A critical consequence is Theorem 1: for a Markov chain with $n$ Gaussian-noise-plus-projection steps, the $E_\gamma$-divergence between output distributions starting from different inputs satisfies a product bound over the contraction coefficients of each step. This directly enables [[privacy amplification by iteration]] for non-convex unlearning, where each noisy SGD step followed by model clipping acts as a bounded-domain Gaussian kernel whose contraction coefficient is strictly less than 1.

## Key Contributions

- Closed-form expression for the [[E-gamma divergence contraction]] coefficient $\eta_\gamma(K)$ generalizing Dobrushin's formula (Theorem 2), with the reciprocity relation $\eta_\gamma(K) = \eta_{1/\gamma}(K)$ for $\gamma < 1$.
- Explicit computation of $\eta_\gamma$ for the amplitude-constrained additive Gaussian kernel via the $\theta_\gamma$ function (Proposition 1).
- Product bound for the contraction across $n$ composed Markov kernels (Theorem 1), enabling iterative privacy analysis.
- Equivalence between $(\epsilon, \delta)$-LDP and contraction under $E_{e^\epsilon}$-divergence (Theorem 3): a mechanism $K$ is $(\epsilon, \delta)$-LDP if and only if $\eta_{e^\epsilon}(K) \leq \delta$.
- Improved bounds for output $f$-divergence via integral representation against $E_\gamma$ contraction coefficients (Corollary 1), provably tighter than the standard $\eta_{TV}$-based bound.
- Application to central differential privacy of iterative online learning algorithms (Theorem 6), providing privacy guarantees for one-pass SGD and online gradient descent.

## Relevance to Koloskova et al. (2025)

This paper provides the mathematical foundation for the model clipping analysis in [[Certified Unlearning for Neural Networks]]:

1. **Lemma A.3 (Koloskova)** directly uses the Gaussian $E_\gamma$ formula from Lemma 3 / Remark 1 here: $E_\gamma(\mathcal{N}(m_1, \sigma^2 I) \| \mathcal{N}(m_2, \sigma^2 I)) = \theta_\gamma(\|m_2 - m_1\| / \sigma)$.

2. **Theorem 4.2 (Koloskova)** applies Theorem 1 here to bound the hockey-stick divergence after $T$ iterations of model clipping + Gaussian noise, with each step's contraction coefficient given by $\theta_{e^\epsilon}(2C_2 / \sigma_t)$.

3. The product structure of contraction coefficients across iterations is precisely what enables privacy amplification by iteration in the non-convex setting.

---
#source/paper
