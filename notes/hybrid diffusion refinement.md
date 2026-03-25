---
aliases:
  - "hybrid diffusion framework"
  - "discriminative-generative hybrid"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[diffusion models]]"
isA:
  - "[[segmentation framework]]"
Created: "[[25-03-2026]]"
---

Hybrid diffusion refinement is a two-stage approach to medical image segmentation introduced in [[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|Chen et al. (2024)]]. The core idea is to pair a standard discriminative segmentation network (Stage 1) with a generative diffusion model (Stage 2) that refines the initial segmentation mask by modeling the underlying data distribution.

The discriminative segmentor produces a prior mask f(x), which serves as both the conditioning signal and the starting point for the diffusion reverse process. The diffusion refiner then iteratively corrects errors in this prior mask, improving boundary precision and small object detection.

## Key Properties

- **Modularity**: Any discriminative segmentor can serve as Stage 1 (demonstrated with U-Net, SwinU-Net, MERIT)
- **Complementarity**: The discriminative stage provides a strong structural prior; the generative stage captures the data distribution that discriminative models miss
- **Mutual improvement**: Via [[alternate-collaborative training]], both stages co-improve during training
- **Error correction is implicit**: The refiner has no explicit error map; it learns to correct the prior mask by modeling the full conditional mask distribution

## Relevance to Unlearning-as-Refinement

This framework is structurally analogous to unlearning-as-refinement, where Stage 1 encodes learned shortcuts and Stage 2 corrects them. However, hybrid diffusion refinement is *non-selective*: it refines all errors uniformly rather than targeting shortcut-driven errors specifically. An unlearning-aware variant would condition the refiner on an explicit error/shortcut map.

---
#concept
