---
aliases:
  - "I_up,bias"
  - "influence function on bias"
hasTopic:
  - "[[fairness-unlearning]]"
isA:
  - "[[influence functions]]"
Created: "[[22-03-2026]]"
---
The influence on bias ($I_{\text{up,bias}}$) is an extension of classical influence functions that measures how each training sample contributes to a model's bias rather than its overall loss. It enables identifying which specific training examples are responsible for learned biases, providing both interpretability and a principled selection mechanism for debiasing via unlearning.

Given a bias measurement $B(\hat{\theta})$ (e.g., counterfactual bias, demographic parity gap), the influence of removing training sample $z_k$ on the bias is: 

$$I_{\text{up,bias}}(z_k, B(\hat{\theta})) = \frac{dB(\hat{\theta}_{\varepsilon,z_k})}{d\varepsilon} \bigg|_{\varepsilon=0} = -\nabla_\theta B(\hat{\theta}) H_{\hat{\theta}}^{-1} \nabla_\theta L(z_k, \hat{\theta})$$

where $\hat{\theta}_{\varepsilon,z_k}$ are the parameters after upweighting $z_k$ by $\varepsilon$, and $H_{\hat{\theta}}$ is the Hessian.

## Key Details
- **Decomposition**: Product of (bias sensitivity to parameters) × (parameter sensitivity to sample)
- **Sign interpretation**: Positive $I_{\text{up,bias}}$ → removing $z_k$ decreases bias ($z_k$ is harmful); negative → helpful
- **Extensible**: $B(\hat{\theta})$ can be counterfactual bias, demographic parity gap, or equal opportunity difference
- **Computational cost**: Requires one Hessian-vector product per sample via implicit HVPs, avoidable with pre-computation
- **Deep networks**: Applied to last classifier layer where $\hat{\theta}$ is approximately a local optimum
- The formula shares computation with standard influence functions $I_{\text{up,params}}(z_k) = H_{\hat{\theta}}^{-1} \nabla_\theta L(z_k, \hat{\theta})$

---
#concept
