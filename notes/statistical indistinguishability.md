---
aliases:
  - "(ε,δ)-statistical indistinguishability"
  - "certified removal"
  - "ε-certified removal"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[differential privacy]]"
Created: "[[22-03-2026]]"
---
Statistical indistinguishability is the formal guarantee that an unlearned model cannot be distinguished from a model retrained from scratch, analogous to differential privacy but applied to the unlearning setting. It is the gold standard for certified machine unlearning.

An unlearning mechanism $M$ achieves $(\varepsilon,\delta)$-statistical indistinguishability with respect to learning algorithm $A$ if for all model sets $M \subseteq H_\Theta$, datasets $D \in \mathcal{D}$, and removal sets $R \subseteq D$ with $|R| = 1$: 
$$\Pr(M(A(D), D, R) \in M) \leq e^\varepsilon \Pr(A(D \setminus R) \in M) + \delta$$
and symmetrically in the other direction.

## Key Details
- **$\varepsilon$-certified removal** (Guo et al., 2020): Stronger version with $\delta = 0$, requiring $e^{-\varepsilon} \leq P(M(...)\in T)/P(A(D\setminus x)\in T) \leq e^\varepsilon$ for all measurable $T$
- **Relationship to DP**: DP of learning algorithm $A$ is sufficient but not necessary for certified removal
- **Newton update mechanism**: $w^- = w^* + H_{w^*}^{-1} \Delta$ approximates retraining; gradient residual controls $\varepsilon$
- **Loss perturbation**: Adding $b^T \theta$ noise term ($b \sim \mathcal{N}(0, \sigma I)^d$) masks residual information, achieving $(\varepsilon,\delta)$-CR
- **Rényi unlearning**: Alternative formulation using Rényi divergence, convertible to $(\varepsilon,\delta)$ via standard conversion
- **Multiple removals**: Gradient residual scales linearly with $T$ single removals, quadratically with batch of $m$

---
#concept
