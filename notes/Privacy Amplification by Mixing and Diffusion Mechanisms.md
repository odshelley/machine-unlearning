---
aliases:
  - BALLE2019
year: 2019
hasTopic:
  - "[[machine-unlearning]]"
  - "[[differential privacy]]"
author:
  - "[[Borja Balle]]"
  - "[[Gilles Barthe]]"
  - "[[Marco Gaboardi]]"
  - "[[Joseph Geumlek]]"
project: []
publishedIn: "[[NeurIPS]]"
citeKey: BALLE2019
url: https://arxiv.org/abs/1905.12264
semantic_scholar_id: "497ee61377433584c8b5d45d04024dc49653413e"
citation_count: 49
influential_citation_count:
tldr: "Provides a systematic study of privacy amplification by stochastic post-processing, introducing contraction coefficients for Markov operators under hockey-stick divergence and establishing amplification results via uniform mixing conditions, coupling arguments, and diffusion mechanisms."
Created: "[[22-03-2026]]"
---

> [!abstract]-
> A fundamental result in differential privacy states that the privacy guarantees of a mechanism are preserved by any post-processing of its output. In this paper we investigate under what conditions stochastic post-processing can amplify the privacy of a mechanism. By interpreting post-processing as the application of a Markov operator, we first give a series of amplification results in terms of uniform mixing properties of the Markov process defined by said operator. Next we provide amplification bounds in terms of coupling arguments which can be applied in cases where uniform mixing is not available. Finally, we introduce a new family of mechanisms based on diffusion processes which are closed under post-processing, and analyze their privacy via a novel heat flow argument.

## Summary

This paper initiates a systematic study of **privacy amplification by stochastic post-processing**. Given a DP mechanism $M$ producing outputs in $\mathcal{X}$ and a Markov operator $K$ defining a stochastic transition from $\mathcal{X}$ to $\mathcal{Y}$, the goal is to understand when the post-processed mechanism $K \circ M$ is *strictly more private* than $M$ alone. The standard post-processing property of DP guarantees $K \circ M$ is at least as private as $M$; this paper identifies conditions under which privacy strictly improves.

The paper provides three types of amplification results, each associated with a different analytical approach:

**1. Amplification from uniform mixing (Section 3).** The authors define a hierarchy of mixing conditions for Markov operators -- $\gamma$-Dobrushin, $(\gamma, \varepsilon)$-Dobrushin, $\gamma$-Doeblin, and $\gamma$-ultra-mixing -- ordered by increasing strength. Theorem 1 establishes that if $M$ is $(\varepsilon, \delta)$-DP and $K$ satisfies these conditions, then $K \circ M$ satisfies improved $(\varepsilon', \delta')$-DP guarantees. For example, if $K$ is $\gamma$-Dobrushin, then $\delta' = \gamma \cdot \delta$ (the $\delta$ parameter contracts by the Dobrushin coefficient). The $(\gamma, \varepsilon)$-Dobrushin condition, which bounds the supremum of the [[hockey-stick divergence]] $\sup_{x,x'} D_{e^\varepsilon}(K(x) \| K(x')) \leq \gamma$, provides finer control by also amplifying $\varepsilon$. These mixing conditions correspond to local DP properties of the kernel $K$ itself.

**2. Amplification from couplings (Section 4).** This approach generalizes the [[shifted Renyi divergence]] technique from [[Privacy Amplification by Iteration]] (Feldman et al., 2018) to a general measure-theoretic setting using explicit couplings instead of $W_\infty$ distance. The key result (Theorem 2) states: for $\mu, \nu \in \mathcal{P}(\mathcal{X})$, $K \in \mathcal{K}(\mathcal{X}, \mathcal{Y})$, $\omega \in \mathcal{P}(\mathcal{X})$, and $\pi \in C(\omega, \mu)$, $R_\alpha(\mu K \| \nu K) \leq R_\alpha(\omega \| \nu) + \sup_{x \in \operatorname{supp}(\nu)} R_\alpha((H_\pi K)(x) \| K(x))$. This is a measure-theoretic generalization of the shift-reduction lemma. The authors apply this to iterated Gaussian and Laplace mechanisms, and to noisy projected SGD with strongly convex losses, obtaining exponential improvement over Feldman et al.'s $O(1/r)$ rate: the per-index RDP bound becomes $\varepsilon_i = \frac{2C^2}{(n-i)\sigma^2} \left(1 - \frac{2\eta\beta\rho}{\beta+\rho}\right)^{(n-i+1)/2}$.

**3. Diffusion mechanisms (Section 5).** A family of mechanisms based on Markov semigroups $(P_t)_{t\geq 0}$ that are closed under post-processing: $P_s \circ M_t^f = M_{t+s}^f$. The main result (Theorem 6) provides generic Renyi DP guarantees via the "intrinsic sensitivity" $\Lambda(t)$, computed from the carre du champ operator of the semigroup's generator. The Gaussian mechanism and the Ornstein-Uhlenbeck mechanism are shown to belong to this family.

## Key Contributions

- Systematic framework for [[amplification by mixing]] via Markov operators, unifying several mixing conditions (Dobrushin, Doeblin, ultra-mixing) with their implications for privacy amplification.
- Definition of the [[contraction coefficient]] for [[hockey-stick divergence]]: $\alpha_\varepsilon(K) = \sup_{x_1,x_2} D_{e^\varepsilon}(K(x_1) \| K(x_2))$, the key quantity controlling divergence contraction under Markov kernels.
- Measure-theoretic generalization of the shift-reduction lemma from Feldman et al. (2018) via transport operators and couplings (Theorem 2).
- Exponential improvement in privacy amplification by iteration for strongly convex losses, via strict contraction analysis.
- Introduction of diffusion mechanisms closed under post-processing, with the Ornstein-Uhlenbeck mechanism shown to match the optimally post-processed Gaussian mechanism.

## Connection to Unlearning

This paper provides two key technical tools used in [[Certified Unlearning for Neural Networks]] (Koloskova et al., 2025):

1. **[[hockey-stick divergence]] contraction under Markov kernels**: The data processing inequality $D_{e^\varepsilon}(\mu K \| \nu K) \leq \alpha_\varepsilon(K) \cdot D_{e^\varepsilon}(\mu \| \nu)$, where $\alpha_\varepsilon(K) = \sup_{x_1,x_2} D_{e^\varepsilon}(K(x_1) \| K(x_2))$ is the [[contraction coefficient]], is exactly the mechanism used in Koloskova's Lemma A.2 and Theorem 4.2 for [[model clipping for unlearning]].

2. **Generalized shift-reduction lemma**: Theorem 2 provides the coupling-based generalization of Feldman et al.'s shift-reduction lemma that Koloskova et al. adapt for the non-convex [[gradient clipping for unlearning]] analysis.

---
#paper
