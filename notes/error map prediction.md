---
aliases:
  - "pixel-wise error prediction"
  - "segmentation error map"
hasTopic:
  - "[[segmentation-unlearning]]"
isA:
  - "[[segmentation quality assessment]]"
Created: "[[25-03-2026]]"
---
Error map prediction is the task of predicting, for each pixel in a segmentation mask, whether that pixel is correctly or incorrectly classified -- without access to ground truth at test time. Formalised in [[A Fine-Grain Error Map Prediction and Segmentation Quality Assessment Framework|Zhang & Chung (2019)]].

Given a segmentation mask $S$ and ground truth $GT$, the error map is defined as:

$$\mathcal{E}(i) = \begin{cases} 1, & S(i) \neq GT(i) \\ 0, & S(i) = GT(i) \end{cases}$$

This is equivalent to $\text{XOR}(S, GT)$ -- precisely the residual between fine and coarse labels. A model $M(I, S; \theta)$ is trained to estimate $\hat{\mathcal{E}}$ from the image $I$ and mask $S$ using cross-entropy and binary Dice loss.

## Relationship to Unlearning-Based Mask Refinement

Error map prediction and [[unlearning isomorphism]]-based mask refinement both address the gap between coarse and fine segmentation masks, but they are fundamentally different:

| Property | Error Map Prediction | Unlearning-Based Refinement |
|----------|---------------------|-----------------------------|
| Modifies segmentor | No (separate predictor) | Yes (updates model weights) |
| Output | Binary error/correct map | Refined segmentation mask |
| Corrects errors | No (identifies but does not fix) | Yes (via weight adjustment) |
| Requires GT for training | Yes (supervised on XOR labels) | Only small retain set of fine masks |
| Certified guarantees | None | $(\epsilon, \delta)$-certified shortcut reduction |
| Addresses shortcuts | No (post-hoc detection) | Yes (removes shortcut dependence from model) |

The key distinction is that error prediction is a **diagnostic** tool (tells you what is wrong), while unlearning is a **corrective** tool (fixes the model so it stops relying on spurious features).

---
#concept
