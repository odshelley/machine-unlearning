---
aliases:
  - "contraction coefficient under E_gamma"
  - "strong data processing inequality for hockey-stick divergence"
  - "eta_gamma"
hasTopic:
  - "[[differential privacy]]"
  - "[[information theory]]"
isA:
  - "[[contraction coefficient]]"
Created: "[[22-03-2026]]"
---
The $E_\gamma$-divergence contraction coefficient quantifies the maximum ratio by which a Markov kernel $K$ can preserve [[hockey-stick divergence]] between its input distributions. It is the central quantity in the analysis of [[privacy amplification by iteration]] for non-convex machine unlearning in [[Certified Unlearning for Neural Networks|KOLOSKOVA2025]].

## Formal Definition

Given a Markov kernel $K : D \to P(W)$ and $\gamma \geq 1$, the contraction coefficient under $E_\gamma$-divergence is defined as:

$$\eta_\gamma(K) := \sup_{\mu, \nu \in P(D), D_f(\mu\|\nu) \neq 0} \frac{D_f(\mu K \| \nu K)}{D_f(\mu \| \nu)}$$

where $D_f$ is the $f$-divergence with $f(t) = (t - \gamma)^+ - (1 - \gamma)^+$. This is the strong data processing coefficient: it measures the worst-case fraction of $E_\gamma$-divergence that survives passage through $K$.

## Dobrushin-type Formula (Theorem 2 in Asoodeh et al.)

The key result of [[Contraction of E-gamma Divergence and Its Applications to Privacy|ASOODEH2020]] is that this contraction coefficient admits a remarkably simple two-point characterization:

$$\eta_\gamma(K) = \sup_{x_1, x_2 \in D} E_\gamma(K(\cdot|x_1) \| K(\cdot|x_2))$$

for all $\gamma \geq 1$. This generalizes Dobrushin's classical formula for total variation (the $\gamma = 1$ case) to all $\gamma \geq 1$. The reciprocity relation $\eta_\gamma(K) = \eta_{1/\gamma}(K)$ extends this to $\gamma < 1$.

## Contraction for Amplitude-Constrained Gaussian Kernels

For the $D$-constrained additive Gaussian kernel $K(\cdot|x) = N(x, \sigma^2 I_d)$ with bounded domain $D \subset \mathbb{R}^d$, the contraction coefficient is:

$$\eta_\gamma(K) = \theta_\gamma(\text{dia}(D) / \sigma)$$

where $\text{dia}(D) = \sup_{x_1, x_2 \in D} \|x_2 - x_1\|$ is the diameter of $D$, and $\theta_\gamma(r) = Q(\log(\gamma)/r - r/2) - \gamma \cdot Q(\log(\gamma)/r + r/2)$ with $Q(a) = \frac{1}{\sqrt{2\pi}} \int_a^\infty e^{-u^2/2} du$.

The function $\theta_\gamma$ is non-decreasing in $r$, so smaller $\text{dia}(D)/\sigma$ ratios yield smaller contraction coefficients (better privacy amplification). This is why model clipping (which constrains $\text{dia}(D)$) and large noise variance $\sigma^2$ both improve privacy.

## Role in Koloskova et al. (2025)

In [[Certified Unlearning for Neural Networks|KOLOSKOVA2025]], the model clipping algorithm projects model parameters onto a ball of radius $C_2$ after each noisy SGD step. The resulting Markov kernel at step $t$ has:
- Domain diameter: $\text{dia}(D) = 2 C_2$ (the diameter of the ball)
- Noise variance: $\sigma_t^2$
- Contraction coefficient: $\theta_{e^\epsilon}(2 C_2 / \sigma_t)$

Theorem 4.2 then applies the product bound from Theorem 1 of Asoodeh et al.:

$$E_{e^\epsilon}(\mu_{T+1} \| \mu'_{T+1}) \leq E_{e^\epsilon}(\mu_1 \| \mu'_1) \cdot \prod_{t=1}^{T} \theta_{e^\epsilon}(2 C_2 / \sigma_t)$$

Since $\theta_{e^\epsilon}(2 C_2 / \sigma_t) < 1$ for finite $C_2 / \sigma_t$, the $E_\gamma$-divergence contracts exponentially across iterations, yielding the $(\epsilon, \delta)$-unlearning guarantee.

---
#concept
