---
aliases:
  - VANERVEN2014
  - "Renyi Divergence and KL Divergence"
year: 2014
hasTopic:
  - "[[information theory]]"
author:
  - "[[Tim van Erven]]"
  - "[[Peter Harremos]]"
project: []
publishedIn: "[[IEEE Transactions on Information Theory]]"
citeKey: VANERVEN2014
url: https://arxiv.org/abs/1206.2459
semantic_scholar_id: "5dd170f0705f0e1a657021b5427ca983cccd7a59"
citation_count: 1506
influential_citation_count:
tldr: "A comprehensive reference on Renyi divergence establishing its key properties including convexity, continuity, data processing inequality for all orders, the Pythagorean inequality generalized beyond KL divergence, limits of sigma-algebras, additivity for product distributions, and the equivalence of channel capacity and minimax redundancy for all orders."
Created: "[[22-03-2026]]"
---

> [!abstract]-
> Renyi divergence is related to Renyi entropy much like Kullback-Leibler divergence is related to Shannon's entropy, and comes up in many settings. It was introduced by Renyi as a measure of information that satisfies almost the same axioms as Kullback-Leibler divergence, and depends on a parameter that is called its order. In particular, the Renyi divergence of order 1 equals the Kullback-Leibler divergence. We review and extend the most important properties of Renyi divergence and Kullback-Leibler divergence, including convexity, continuity, limits of sigma-algebras and the relation of the special order 0 to the Gaussian dichotomy and contiguity. We also show how to generalize the Pythagorean inequality to orders different from 1, and we extend the known equivalence between channel capacity and minimax redundancy to continuous channel inputs (for all orders) and present several other minimax results.

## Summary

This paper is the definitive reference on [[Renyi divergence]], providing a unified and rigorous treatment of its properties for all orders $\alpha \in [0, \infty]$ on general measurable spaces. It is the primary source for the Renyi divergence properties used throughout the machine unlearning literature, particularly in Koloskova et al. (2025) and Chien et al. (2024).

The paper begins by extending the definition of Renyi divergence from finite alphabets to arbitrary measurable spaces via two equivalent routes: the integral formula and the discretization supremum. For simple orders $\alpha \in (0, \infty) \setminus \{1\}$, the Renyi divergence of $P$ from $Q$ is:

$$D_\alpha(P \| Q) = \frac{1}{\alpha - 1} \ln\left(\int p^\alpha \, q^{1-\alpha} \, d\mu\right)$$

where $p$ and $q$ are densities with respect to any common dominating measure $\mu$. The extended orders $0, 1$, and $\infty$ are defined by limits: $D_1(P \| Q) = D(P \| Q)$ (the [[Renyi divergence and KL relationship|KL divergence]]), $D_0(P \| Q) = -\ln Q(p > 0)$, and $D_\infty(P \| Q) = \ln \operatorname{ess\,sup} (p/q)$.

Key properties established include: Renyi divergence is nondecreasing in $\alpha$ (Theorem 3), nonnegative for all orders (Theorem 8), and satisfies the [[data processing inequality for Renyi divergence]] for all orders $\alpha \in [0, \infty]$ (Theorems 1 and 9). The paper proves joint convexity of $D_\alpha$ in $(P, Q)$ for $\alpha \in [0, 1]$ (Theorem 11), convexity in $Q$ for all $\alpha \in [0, \infty]$ (Theorem 12), and joint quasi-convexity for all $\alpha$ (Theorem 13). The skew symmetry relation $D_\alpha(P \| Q) = \frac{\alpha}{1 - \alpha} D_{1-\alpha}(Q \| P)$ for $\alpha \in (0, 1)$ (Proposition 2) connects different orders.

For Gaussian distributions, the Renyi divergence between $\mathcal{N}(\mu_0, \sigma_0^2)$ and $\mathcal{N}(\mu_1, \sigma_1^2)$ has the explicit formula: $D_\alpha = \frac{\alpha (\mu_1 - \mu_0)^2}{2 \sigma_\alpha^2} + \frac{1}{1 - \alpha} \ln\!\left(\frac{\sigma_\alpha}{\sigma_0^{1-\alpha} \sigma_1^\alpha}\right)$, where $\sigma_\alpha^2 = (1 - \alpha)\sigma_0^2 + \alpha \sigma_1^2$ (eq. 10).

The Pythagorean inequality is generalized from KL divergence to all $\alpha \in (0, \infty)$ (Theorem 14): for any $\alpha$-convex set $\mathcal{P}$ and the $\alpha$-information projection $P^*$, $D_\alpha(P \| Q) \geq D_\alpha(P \| P^*) + D_\alpha(P^* \| Q)$.

The paper also establishes Pinsker's inequality generalized to all orders $\alpha \in (0, 1]$: $\frac{\alpha}{2} V^2(P, Q) \leq D_\alpha(P \| Q)$, and the relation between Renyi divergence and Chernoff information (Theorem 30, 32).

## Relevance to Koloskova et al. (2025)

This paper provides the theoretical foundations for the Renyi divergence tools used in Koloskova et al.'s unlearning analysis:

1. **Lemma A.7 (Koloskova)** uses the [[data processing inequality for Renyi divergence]] (Theorem 9 here): $D_\alpha(P_Y \| Q_Y) \leq D_\alpha(P_X \| Q_X)$ when $Y$ is obtained by processing $X$ through a Markov kernel. This is applied to show that each noisy SGD iteration does not increase the Renyi divergence between adjacent model distributions.

2. The [[Renyi divergence and KL relationship]] (Theorem 5 here, $D_1$ = KL divergence) underpins the conversion from Renyi divergence bounds to $(\epsilon, \delta)$-DP guarantees via standard RDP-to-DP conversion.

3. The Gaussian Renyi divergence formula (eq. 10) is used when analyzing the noise addition steps in the gradient clipping algorithm.

4. The [[Renyi unlearning definition]] used in Chien et al. (2024) and related works is built directly on the Renyi divergence as defined here.

---
#source/paper
