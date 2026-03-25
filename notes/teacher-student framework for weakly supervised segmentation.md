---
aliases:
  - "mean teacher for segmentation"
  - "teacher-student weak supervision"
hasTopic:
  - "[[weakly-supervised-segmentation]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[semi-supervised learning]]"
Created: "[[25-03-2026]]"
---

Application of the mean teacher paradigm (Tarvainen & Valpola, NeurIPS 2017) to weakly supervised instance segmentation, where a teacher model generates pseudo labels and a student model learns from both the pseudo labels and weak (box) annotations.

## Architecture in BoxTeacher

In [[BoxTeacher Exploring High-Quality Pseudo Labels for Weakly Supervised Instance Segmentation|BoxTeacher]], the teacher-student framework operates as follows:

- **Teacher** $f_\theta$: Receives clean (unperturbed) images at resolution $800 \times 1333$. Generates pseudo instance masks and mask-aware confidence scores. Updated via **Exponential Moving Average (EMA)**: $f_\theta \leftarrow \alpha \cdot f_\theta + (1-\alpha) \cdot f_\xi$, with $\alpha = 0.999$
- **Student** $f_\xi$: Receives strongly augmented images (colour jittering, random scale, Gaussian blur). Optimised via gradient descent with three losses: detection loss $\mathcal{L}_{\text{det}}$, box-supervised loss $\mathcal{L}_{\text{box-sup}}$, and noise-aware pseudo mask loss $\mathcal{L}_{\text{mask-sup}}$

The key advantage over naive multi-stage self-training is that the teacher and student co-evolve: as the student improves, the teacher (via EMA) generates progressively higher-quality pseudo masks, creating a virtuous cycle.

## Why Teacher-Student Works for Box Supervision

1. **Pseudo labels improve over time**: The EMA teacher produces increasingly refined masks as training progresses
2. **Strong augmentation**: Applied only to the student, enforcing consistency regularisation that helps the model generalise beyond box boundaries
3. **End-to-end training**: Unlike multi-stage approaches (train labeller $\to$ generate pseudo masks $\to$ retrain), BoxTeacher is a single-stage framework
4. **Robustness to noise**: The mask-aware confidence score and noise-reduced affinity loss prevent the student from overfitting to noisy pseudo labels

## Connection to Semi-supervised Learning

The approach draws from successful semi-supervised methods:
- **Mean Teacher** (Tarvainen & Valpola, NeurIPS 2017): EMA-based teacher for consistency regularisation
- **FixMatch** (Sohn et al., NeurIPS 2020): Pseudo labeling with confidence thresholding + strong augmentation
- **Unbiased Teacher** (Liu et al., ICLR 2021): Mean teacher for semi-supervised object detection

BoxTeacher adapts these ideas to the weakly supervised setting by replacing unlabelled data with box-annotated data and introducing box-specific losses alongside pseudo mask supervision.

---
#method
