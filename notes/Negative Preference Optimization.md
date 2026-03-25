---
aliases:
  - NPO
  - NPO loss
hasTopic:
  - "[[machine-unlearning]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[unlearning method]]"
Created: "[[25-03-2026]]"
---

**Negative Preference Optimization (NPO)** is an alignment-inspired loss function for machine unlearning that adapts Direct Preference Optimization (DPO) to use only negative (undesirable) examples, without requiring positive/preferred responses.

## Definition

$$\mathcal{L}_{\text{NPO},\beta}(\theta) = \frac{2}{\beta}\mathbb{E}_{\mathcal{D}_{\text{FG}}}\left[\log\sigma\left(-\beta\log\frac{\pi_\theta(y|x)}{\pi_{\text{ref}}(y|x)}\right)\right]$$

where $\sigma$ is the sigmoid function, $\beta > 0$ is an inverse temperature, and $\pi_{\text{ref}}$ is the reference (initial) model.

## Key Properties

1. **Lower-bounded**: Unlike the GA loss, NPO loss remains bounded for any finite $\beta > 0$, preventing unbounded parameter divergence
2. **Adaptive weighting**: The gradient $\nabla_\theta \mathcal{L}_{\text{NPO}} = \mathbb{E}[W_\theta(x,y) \nabla_\theta \log \pi_\theta(y|x)]$ includes weight $W_\theta = 2\pi_\theta^\beta / [\pi_\theta^\beta + \pi_{\text{ref}}^\beta]$ that vanishes for already-unlearned samples
3. **Generalizes GA**: In the limit $\beta \to 0$, NPO reduces exactly to gradient ascent (Proposition 1)
4. **Logarithmic divergence**: Parameters diverge as $O(\log t)$ vs. $O(t)$ for GA (Theorem 2)

## Connection to DPO

NPO is DPO with only "losing" (negative) responses. Starting from the DPO loss:

$$\mathcal{L}_{\text{DPO},\beta} = -\frac{1}{\beta}\mathbb{E}\left[\log\sigma\left(\beta\log\frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \beta\log\frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)}\right)\right]$$

Dropping the $y_w$ (winning/positive) term yields the NPO loss.

## Practical Use

NPO is typically combined with a retain loss ($\mathcal{L}_{\text{RT}}$) as NPO+RT. The retain loss preserves answer templates and linguistic structure while NPO drives forgetting of specific facts. Weight ratio of ~2:1 (retain:NPO) empirically optimal on TOFU.

---
#concept
