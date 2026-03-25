---
aliases:
  - "counterfactual-based debiasing"
  - "counterfactual unlearning"
hasTopic:
  - "[[fairness-unlearning]]"
isA:
  - "[[debiasing]]"
Created: "[[22-03-2026]]"
---
Counterfactual debiasing is a post-hoc model debiasing technique that uses machine unlearning to remove learned biases by replacing the influence of bias-aligned training samples with their counterfactual versions. Instead of simply forgetting harmful samples, this approach substitutes them with bias-conflicting alternatives, actively promoting fairness.

The method operates in three stages: (1) construct counterfactual pairs by flipping the protected attribute while keeping other features fixed, (2) identify harmful samples whose removal would decrease bias via an influence-on-bias function $I_{up,bias}(z_k, B(\hat{\theta}))$, and (3) perform Newton-step unlearning that simultaneously removes the harmful sample and introduces its counterfactual.

## Key Details
- **Counterfactual bias metric**: $B(c_i, A, \hat{\theta}) = |P(\hat{Y} = f_\theta(X,A) | X=x_i, A=a_i) - P(\hat{Y} = f_\theta(X,A) | X=x_i, A=\bar{a}_i)|$
- **Influence on bias**: $I_{up,bias}(z_k, B) = -\nabla_\theta B(\hat{\theta}) H_{\hat{\theta}}^{-1} \nabla_\theta L(z_k, \hat{\theta})$ measures each sample's contribution to bias
- **Unlearning with replacement**: $\theta_{new} = \hat{\theta} + \sum_k H_{\hat{\theta}}^{-1}(\nabla_\theta L(z_k, \hat{\theta}) - \nabla_\theta L(\tilde{z}_k, \hat{\theta}))$
- **External dataset variant**: When training data is unavailable, use $D_{ex}$ to construct counterfactual pairs for unlearning
- **Key observation**: Harmful samples are bias-aligned (e.g., <blonde, female>), helpful samples are bias-conflicting
- Works on deep networks by applying unlearning only to the last classifier layer(s)

---
#method
