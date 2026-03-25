---
aliases:
  - catastrophic collapse
  - GA collapse
  - unlearning collapse
hasTopic:
  - "[[machine-unlearning]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[failure mode]]"
Created: "[[25-03-2026]]"
---

**Catastrophic collapse** is a failure mode of gradient ascent (GA)-based machine unlearning where the model's overall utility is drastically and irrecoverably degraded during the unlearning process.

## Mechanism

The root cause is the **divergent nature** of the GA loss function. GA maximizes prediction loss on the forget set:

$$\mathcal{L}_{\text{GA}}(\theta) = \mathbb{E}_{\mathcal{D}_{\text{FG}}}[\log(\pi_\theta(y|x))]$$

This loss is **unbounded from below** (as the negation of cross-entropy, which is unbounded from above). Consequently:

1. **Constant-scale gradients**: For already-unlearned samples where $\pi_\theta$ no longer predicts the correct label, the gradient $\nabla_\theta \mathcal{L}_{\text{GA}} \approx x_i$ has constant magnitude -- it does not diminish as unlearning progresses
2. **Linear divergence**: Parameter distance from the initial model grows linearly: $\|\theta^{(t)} - \theta_{\text{init}}\| \in [C_1 t, C_2 t]$ ([[Negative Preference Optimization From Catastrophic Collapse to Effective Unlearning|Zhang et al. 2024, Theorem 2]])
3. **Overshoot**: The model initially moves toward the retrained model but then continues diverging past it into a region of complete model breakdown

## Observable Symptoms

- Model utility drops to zero within a few gradient steps
- Forget quality briefly improves then collapses as the model produces gibberish for ALL inputs
- KL divergence from the initial model explodes
- Output degenerates to repeated tokens (e.g., "narr narr narr...")
- On TOFU: GA peaks at gradient step 6 for Forget01, then collapses; for Forget05/10, forget quality never exceeds the 0.05 threshold

## Significance for Segmentation Unlearning

This is directly relevant to explaining why certified unlearning methods (e.g., Koloskova et al. 2025) cause model collapse in large models: these methods typically rely on GA-based loss functions or Newton-step approximations that inherit the same unbounded divergence problem. The collapse is **more severe at scale** because larger models have more parameters that can diverge.

## Mitigations

- [[Negative Preference Optimization]] -- replaces GA with a bounded loss, slowing divergence to logarithmic
- [[Partial Model Collapse]] -- avoids optimizing against forget data entirely, using self-generated data instead
- Early stopping -- impractical because optimal stopping time is instance-dependent and unpredictable
- Retain loss regularization -- helps but does not eliminate the fundamental divergence problem

---
#concept
