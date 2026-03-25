---
aliases:
  - NPO adaptive weight
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[gradient weighting mechanism]]"
Created: "[[25-03-2026]]"
---

The **adaptive smoothing weight** in [[Negative Preference Optimization]] is the key mechanism that prevents catastrophic collapse. It appears in the NPO gradient:

$$\nabla_\theta \mathcal{L}_{\text{NPO},\beta} = \mathbb{E}_{\mathcal{D}_{\text{FG}}}[W_\theta(x,y) \nabla_\theta \log \pi_\theta(y|x)]$$

where

$$W_\theta(x,y) = \frac{2\pi_\theta^\beta(y|x)}{\pi_\theta^\beta(y|x) + \pi_{\text{ref}}^\beta(y|x)}$$

## Behavior

- When a sample is **already unlearned** ($\pi_\theta(y|x) \ll \pi_{\text{ref}}(y|x)$): $W_\theta \approx 0$, so the gradient contribution vanishes. The method naturally stops pushing on forgotten data.
- When a sample is **not yet unlearned** ($\pi_\theta(y|x) \approx \pi_{\text{ref}}(y|x)$): $W_\theta \approx 1$, so the full gradient is applied.

This contrasts with GA where $\nabla_\theta \mathcal{L}_{\text{GA}} = \mathbb{E}[\nabla_\theta \log \pi_\theta(y|x)]$ has **no such damping** -- gradients maintain constant scale regardless of unlearning progress, driving [[catastrophic collapse in gradient ascent unlearning|catastrophic collapse]].

---
#concept
