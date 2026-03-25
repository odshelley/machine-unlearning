---
aliases:
  - GUO2020
  - "Certified Removal"
  - "Newton Update Removal"
year: 2020
hasTopic:
  - "[[machine-unlearning]]"
author:
  - "[[Chuan Guo]]"
  - "[[Tom Goldstein]]"
  - "[[Awni Hannun]]"
  - "[[Laurens van der Maaten]]"
project: []
publishedIn: "[[ICML]]"
citeKey: GUO2020
url: https://arxiv.org/abs/1911.03030
semantic_scholar_id: ""
citation_count: 0
influential_citation_count: 0
tldr: "Defines certified removal as a strong guarantee that a model after data removal is indistinguishable from one that never saw the data, and develops a Newton-step removal mechanism for L2-regularized linear models with loss perturbation."
Created: "[[22-03-2026]]"
---

> [!abstract]-
> Good data stewardship requires removal of data at the request of the data's owner. This raises the question if and how a trained machine-learning model, which implicitly stores information about its training data, should be affected by such a removal request. Is it possible to "remove" data from a machine-learning model? We study this problem by defining certified removal: a very strong theoretical guarantee that a model from which data is removed cannot be distinguished from a model that never observed the data to begin with. We develop a certified-removal mechanism for linear classifiers and empirically study learning settings in which this mechanism is practical.

## Summary
This paper establishes the theoretical framework for certified data removal from machine learning models, providing the formal definition of $\varepsilon$-certified removal and $(\varepsilon,\delta)$-certified removal inspired by differential privacy. The central mechanism is the Newton update: given trained parameters $w^* = \arg\min L(w; D)$, removing sample $(x_n, y_n)$ yields $w^- = w^* + H_{w^*}^{-1} \Delta$, where $\Delta = \lambda w^* + \nabla \ell(w^{*\top} x_n, y_n)$ is the loss gradient at the removed point and $H_{w^*}$ is the Hessian.

The key insight is that this Newton step alone does not guarantee certified removal because the gradient residual $\|\nabla L(w^-; D')\|_2$ leaks information about the removed point. To mask this residual, the authors add a random perturbation $b^\top w$ to the training loss (loss perturbation), where $b \sim \mathcal{N}(0, \sigma I)^d$. The noise masks the residual, and the density ratio between the perturbed and retrained model is bounded by $e^\varepsilon$.

## Key Contributions
- Formal definition of $\varepsilon$-certified removal and $(\varepsilon,\delta)$-certified removal inspired by DP
- Newton update removal mechanism $w^- = w^* + H^{-1}\Delta$ for strongly convex $L_2$-regularized losses
- Gradient residual bound: $\|\nabla L(w^-; D')\|_2 \leq 4\gamma C^2 / (\lambda^2(n-1))$ (Theorem 1)
- Loss perturbation technique for masking residual information
- Data-dependent bounds (Corollary 1) that are orders of magnitude tighter than worst-case
- Extension to deep networks via public/private feature extractors

## Methodology
Two-phase approach: (1) **Training**: Minimize $L_b(w; D) = \sum \ell(w^\top x_i, y_i) + (\lambda n / 2)\|w\|_2^2 + b^\top w$, where $b \sim \mathcal{N}(0, c\varepsilon'/\sigma)^d$ provides the noise. (2) **Removal**: Apply Newton update $w^- = w^* + H_{w^*}^{-1} \Delta$. Track gradient residual norm $\beta$, and retrain from scratch if $\beta$ exceeds the budget $\sigma\varepsilon/c$. The [[Newton update removal mechanism]] requires computing and inverting the Hessian ($O(d^2 n)$ offline, $O(d^3)$ online).

## Key Findings
- For least-squares regression, the Newton update is exact (zero gradient residual)
- For logistic regression, gradient residual is non-zero but bounded by $O(1/\lambda^2 n)$
- Data-dependent bounds are orders of magnitude tighter than worst-case bounds
- Removal time is 250x+ faster than retraining on LSUN (0.48s vs 124s)
- Combining with DP feature extractors enables removal from non-linear models
- High-influence outliers are harder to remove (higher $\|H^{-1}\Delta\|_2$)

## Important References
1. [[Towards Making Systems Forget with Machine Unlearning]] — Cao & Yang (2015), introduced machine unlearning
2. [[Deep Learning with Differential Privacy]] — Abadi et al. (2016), DP-SGD training
3. [[Understanding Black-box Predictions via Influence Functions]] — Koh & Liang (2017), influence function framework

## Atomic Notes
- [[Newton update removal mechanism]]
- [[statistical indistinguishability]]
- [[gradient residual]]
- [[loss perturbation]]

---
#source/paper
