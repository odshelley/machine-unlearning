---
aliases:
  - IZZO2021
  - "PRU"
  - "Projective Residual Update"
year: 2021
hasTopic:
  - "[[machine-unlearning]]"
author:
  - "[[Zachary Izzo]]"
  - "[[Mary Anne Smart]]"
  - "[[Kamalika Chaudhuri]]"
  - "[[James Zou]]"
project: []
publishedIn: "[[AISTATS]]"
citeKey: IZZO2021
url: https://arxiv.org/abs/2002.10077
semantic_scholar_id: ""
citation_count: 0
influential_citation_count: 0
tldr: "Proposes the projective residual update (PRU), the first approximate deletion method with O(k²d) computational cost linear in dimension d and independent of dataset size n, along with the feature injection test for evaluating data removal."
Created: "[[22-03-2026]]"
---

> [!abstract]-
> Deleting data from a trained machine learning (ML) model is a critical task in many applications. We propose a new approximate deletion method for linear and logistic models whose computational cost is linear in the feature dimension d and independent of the number of training data n. This is a significant gain over all existing methods, which all have superlinear time dependence on the dimension. We also develop a new feature-injection test to evaluate the thoroughness of data deletion from ML models.

## Summary
This paper introduces the Projective Residual Update (PRU), an approximate data deletion method that achieves $O(k^2 d)$ computational cost — linear in dimension $d$ and independent of dataset size $n$. This is a significant improvement over Newton's method ($O(kd^2)$) and influence functions ($O(d^2)$), which have superlinear dependence on dimension.

The key idea is to compute the projection of the exact parameter update ($\theta^{\setminus k} - \theta^{\text{full}}$) onto the subspace spanned by the deleted data points $\{x_1, \ldots, x_k\}$. This projection captures the most improvement possible for any gradient-based update in that subspace. The method leverages "synthetic data" — computing leave-$k$-out predictions $\hat{y}_i^{\setminus k}$ without explicitly computing the LKO model, using a generalization of the hat matrix from statistics.

## Key Contributions
- PRU algorithm with $O(k^2 d)$ cost, linear in $d$ and independent of $n$
- Optimality proof: PRU achieves the maximum improvement in the span of deleted points among all gradient-based updates (Corollary 3)
- Feature Injection Test (FIT): new evaluation metric measuring removal of sensitive features
- Extension to logistic regression via iteratively reweighted least squares
- Theoretical analysis of outlier deletion scenarios

## Methodology
The PRU algorithm: (1) Compute leave-$k$-out predictions $\hat{y}'_1, \ldots, \hat{y}'_k$ using the hat matrix $H = X(X^\top X + \lambda I)^{-1} X^\top$, (2) Compute $S^{-1} = \text{PseudoInverse}(\sum x_i x_i^\top)$, (3) Compute $\nabla L = \sum(\theta^{\text{full}^\top} x_i - \hat{y}'_i) x_i$, (4) Return $\theta^{\text{full}} - \text{FastMult}(S^{-1}, \nabla L)$. For logistic regression, the same approach applies through an IRLS reformulation.

## Key Findings
- PRU is 3000x+ faster than retraining for $d=3000$, $k=1$
- PRU outperforms influence method on FIT for larger group sizes and sparse data
- Influence method performs better on $L^2$ distance for typical (non-outlier) deletions with small $k$
- PRU is more numerically stable than influence functions
- FIT reveals that $L^2$ distance alone is insufficient for evaluating deletion quality — a method can have small $L^2$ but fail to remove sensitive features

## Important References
1. [[Certified Data Removal from Machine Learning Models]] — Guo et al. (2020), Newton-step certified removal
2. [[Understanding Black-box Predictions via Influence Functions]] — Koh & Liang (2017), influence function approach
3. [[Towards Making Systems Forget with Machine Unlearning]] — Cao & Yang (2015), SQ-based unlearning

## Atomic Notes
- [[projective residual update]]
- [[feature injection test]]
- [[Newton update removal mechanism]]

---
#source/paper
