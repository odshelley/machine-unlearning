---
aliases:
  - "SQA"
  - "segmentation quality estimation"
hasTopic:
  - "[[segmentation-unlearning]]"
isA: []
Created: "[[25-03-2026]]"
---
Segmentation quality assessment (SQA) refers to methods that evaluate the reliability of automatically generated segmentation masks without access to expert ground truth annotations. This is critical for deploying segmentation algorithms in clinical pipelines where failure cases must be identified before downstream analysis.

## Approaches

- **Unsupervised methods**: Low-level features (colour error, texture, entropy) to measure visual consistency with human observers. Unclear applicability to medical images.
- **[[reverse classification accuracy]]** (Valindria et al., 2017): Train classifiers on pseudo labels; per-case quality only, high computational cost.
- **Dice regression** (Robinson et al., 2017): DL model directly regresses DSC of a segmentation mask; image-level only, requires large-scale training data.
- **[[error map prediction]]** (Zhang & Chung, 2019): Pixel-wise error detection via a second DL network; derives [[segmentation quality indicator|QI]] for per-case assessment.

## Distinction from Mask Refinement

SQA methods are **diagnostic**: they identify errors but do not correct the segmentation model or its outputs. This is fundamentally different from [[unlearning isomorphism]]-based approaches that modify the segmentor's weights to eliminate shortcut dependence, or from active learning methods that use quality estimates to select which cases need re-annotation.

---
#concept
