---
aliases:
  - "label co-guessing"
isA:
  - "[[noisy label learning]]"
Created: "[[25-03-2026]]"
---

Label co-refinement and label co-guessing are two complementary strategies introduced in [[DivideMix Learning with Noisy Labels as Semi-supervised Learning|DivideMix]] for improving supervision quality when learning with noisy labels.

**Label co-refinement** applies to samples classified as clean by the GMM-based division. For each clean sample $(x_b, y_b)$ with clean probability $w_b$, the ground-truth label $y_b$ is linearly interpolated with the network's own prediction $p_b$ (averaged over multiple augmentations):

$$\bar{y}_b = w_b y_b + (1 - w_b) p_b$$

This softens potentially incorrect labels while preserving high-confidence correct ones. Temperature sharpening is then applied: $\hat{y}_b = \text{Sharpen}(\bar{y}_b, T)$.

**Label co-guessing** applies to samples classified as noisy (unlabeled). Since no ground-truth is available, labels are guessed by averaging predictions from *both* networks across augmentations:

$$\bar{q}_b = \frac{1}{2M} \sum_m \left( p_{\text{model}}(\hat{u}_{b,m}; \theta^{(1)}) + p_{\text{model}}(\hat{u}_{b,m}; \theta^{(2)}) \right)$$

The ensemble provides more reliable guessed labels than either network alone.

## Key Properties

- Co-refinement preserves the teacher signal for high-confidence clean samples ($w_b \approx 1$) while correcting low-confidence ones
- Co-guessing leverages network diversity — two diverged networks with different error patterns produce complementary predictions
- Both strategies feed into a MixMatch-style training loop with MixUp augmentation

---
#method
