---
aliases:
  - "alternate collaborative training"
  - "alternating training strategy"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[diffusion models]]"
isA:
  - "[[training strategy]]"
Created: "[[25-03-2026]]"
---

Alternate-collaborative training is a training strategy introduced in [[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|Chen et al. (2024)]] for jointly optimizing a discriminative segmentor and a diffusion refiner in a two-stage segmentation pipeline.

## Procedure

Within each training iteration:
1. **Optimize diffusion refiner**: Freeze the discriminative segmentor f(.) and update the diffusion refiner g(.) using the diffusion objective L_Diff = L_KL + lambda_Focal * L_Focal
2. **Optimize discriminative segmentor**: Freeze the diffusion refiner g(.) and update f(.) using the hybrid objective L_Hybrid = L_Disc + lambda_Diff * L_Diff

This alternating scheme enables bidirectional knowledge distillation: the refiner learns to correct the segmentor's errors, while the segmentor learns from the diffusion loss to produce priors that are easier for the refiner to process.

## Ablation Evidence

On the Synapse dataset, alternate-collaborative training improves Dice from 84.02 to 84.54 (without X-Former) compared to training without it. The improvement is attributed to the mutual bootstrapping effect between the two stages.

## Relation to Unlearning

In an unlearning context, this strategy is analogous to iterative refinement where the "forget" objective (correcting errors) and the "retain" objective (preserving performance) are alternated. The key difference is that alternate-collaborative training does not distinguish between error types -- all errors are treated equally.

---
#concept
