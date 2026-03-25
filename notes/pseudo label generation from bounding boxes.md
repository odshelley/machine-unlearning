---
aliases:
  - "pseudo mask generation"
  - "box-to-mask pseudo labeling"
hasTopic:
  - "[[weakly-supervised-segmentation]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[pseudo labeling]]"
Created: "[[25-03-2026]]"
---

The technique of generating pixel-level segmentation masks (pseudo labels) from bounding box annotations, without access to ground-truth masks. A box-supervised detector trained with heuristic losses (MIL, pairwise relations) first predicts instance masks, and these predicted masks are then assigned to ground-truth boxes and used as supervision for further training.

## Mechanism in BoxTeacher

In [[BoxTeacher Exploring High-Quality Pseudo Labels for Weakly Supervised Instance Segmentation|BoxTeacher]], pseudo label generation follows a specific pipeline:

1. **Box-supervised pre-training**: A detector (BoxInst/CondInst) is trained using only bounding box annotations with MIL loss and pairwise relation loss
2. **Pseudo mask prediction**: The trained model generates predicted bounding boxes $\mathcal{B}^p$, masks $\mathcal{M}^p$, and confidence scores $\mathcal{C}^p$ for each image
3. **Box-based pseudo mask assignment** (Algorithm 1):
   - Filter predictions by confidence threshold $\tau_c = 0.05$
   - Sort remaining predictions by confidence (descending)
   - Match each prediction to the ground-truth box with highest IoU, subject to $\tau_{\text{iou}} = 0.5$
   - Clip assigned masks to ground-truth box boundaries
4. **Quality scoring**: Each pseudo mask receives a mask-aware confidence score $s_i$ that measures the average probability of positive pixels inside the box

## Quality Control

The critical challenge is that pseudo masks are inherently noisy. BoxTeacher addresses this through:
- **Confidence-based filtering**: Discard low-confidence predictions ($\tau_c = 0.05$)
- **Mask-aware confidence weighting**: Scale the pseudo mask loss by $s_i$ per mask, so high-quality masks contribute more
- **Dice loss instead of BCE**: Dice loss is robust to foreground/background imbalance in pseudo masks
- **Noise-reduced affinity loss**: Local pixel neighbourhood averaging suppresses point-wise label noise

## Historical Approaches

- **GrabCut-based** (Khoreva et al., CVPR 2017): Use GrabCut algorithm with box as initialisation
- **Saliency-based** (BoxCaseg, CVPR 2021): Saliency model generates pseudo masks for Mask R-CNN
- **Self-training** (BoxTeacher, CVPR 2023): End-to-end teacher-student with EMA updates

---
#concept
