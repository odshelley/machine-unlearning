---
aliases:
  - "perfect unlearning"
  - "exact machine unlearning"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[unlearning definition]]"
Created: "[[22-03-2026]]"
---
Exact unlearning (also called perfect unlearning) is the strongest formal definition of machine unlearning, requiring that the distribution of the unlearned model is identical to that of a model retrained from scratch on the remaining data. It is formalised in [[A Survey of Machine Unlearning|Nguyen et al. (2025)]] as follows.

**Special case (Definition 1):** Given a learning algorithm $A(.)$, a dataset $D$, and a forget set $D_f$, the process $U(.)$ is an exact unlearning process iff:

$$\text{Pr}(A(D \setminus D_f)) = \text{Pr}(U(D, D_f, A(D)))$$

**General case (Definition 2):** The process $U(.)$ is exact iff for all hypothesis sets $T$:

$$\text{Pr}(A(D \setminus D_f) \in T) = \text{Pr}(U(D, D_f, A(D)) \in T)$$

This definition leads to two notions depending on which space indistinguishability is measured in:
- **Distribution of weights**: $\text{Pr}(w_r) = \text{Pr}(w_u)$, where $w_r$ and $w_u$ are the retrained and unlearned model parameters
- **Distribution of outputs**: $\text{Pr}(M(X; w_r)) = \text{Pr}(M(X; w_u))$ for all inputs $X$ (sometimes called "weak unlearning")

## Key Details

- Retraining from scratch is the only method considered to be truly exact unlearning, since it trivially satisfies the distributional equality
- Retraining is computationally expensive and cannot handle batch removal requests efficiently
- The SISA framework (Bourtoule et al.) approximates exact unlearning via data partitioning into shards and slices, enabling efficient partial retraining
- Statistical query learning supports exact unlearning by recomputing statistical queries over remaining data, but does not scale to complex models (deep networks)
- Exact unlearning is contrasted with [[approximate unlearning]], which relaxes the distributional equality to bounded divergence
- [[certified pixel-level unlearning]] extends the approximate unlearning framework (not exact) to the pixel-level segmentation setting

---
#concept
