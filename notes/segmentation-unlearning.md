---
aliases: []
subset:
  - "[[machine-unlearning]]"
project: ["[[Segmentation Unlearning]]"]
Created: "[[22-03-2026]]"
---

Application of machine unlearning to image segmentation tasks, particularly in medical imaging. Addresses the problem of models learning spurious correlations (shortcuts) from coarse segmentation masks by formally connecting mask refinement to the "forgetting" of dilation artefacts. Extends certified unlearning from classification to pixel-level predictions, enabling provable reduction of shortcut learning without expensive fine-grained annotations.

## Papers Analyzed

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| [[Towards Certified Shortcut Unlearning in Medical Imaging]] | 2026 | First bridge between segmentation refinement and certified unlearning; [[certified pixel-level unlearning]], [[global spurious mutual information]] |
| [[Certified Unlearning for Neural Networks]] | 2025 | $(\varepsilon,\delta)$-certified [[gradient clipping for unlearning]] and [[model clipping for unlearning]] algorithms via [[privacy amplification by iteration]] |
| [[Reducing Reliance on Spurious Features in Medical Image Classification with Spatial Specificity]] | 2022 | [[spatial specificity]] framework showing finer annotations reduce shortcut reliance |
| [[A Case for Reframing Automated Medical Image Classification as Segmentation]] | 2023 | [[segmentation-for-classification]] with information-theoretic justification |
| [[A Survey of Machine Unlearning]] | 2025 | Comprehensive taxonomy of [[exact unlearning]] and [[approximate unlearning]] methods |
| [[Remember What You Want to Forget Algorithms for Machine Unlearning]] | 2021 | Foundational [[certified approximate unlearning]] definition, [[deletion capacity]], [[Newton-step unlearning]] |
| [[Towards Unbounded Machine Unlearning]] | 2023 | [[SCRUB]] and [[NegGrad+]] algorithms for practical unlearning |
| [[Towards Certified Unlearning for Deep Neural Networks]] | 2024 | [[local convex approximation for certified unlearning]] + [[LiSSA for inverse Hessian approximation]] for DNNs |
| [[Certified Machine Unlearning with Randomized Gradient Smoothing and Quantization]] | 2022 | [[randomized gradient smoothing]] for Hessian-free certified unlearning |
| [[Certified Machine Unlearning via Noisy Stochastic Gradient Descent]] | 2024 | [[PNSGD for certified unlearning]] with [[W-infinity distance tracking for unlearning]] |
| [[Debiasing Skin Lesion Datasets and Models Not So Fast]] | 2020 | Systematic analysis of artefact biases in dermoscopy datasets |
| [[A Fine-Grain Error Map Prediction and Segmentation Quality Assessment Framework]] | 2019 | [[error map prediction]] baseline: learns residual (XOR) between mask and GT; diagnostic only, no model correction or certified guarantees |
| [[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation]] | 2024 | Two-stage [[discriminative-diffusion pipeline]]: discriminative segmentor + [[binary Bernoulli diffusion model]] refiner; SOTA on 6 datasets but non-selective refinement with no shortcut-targeting mechanism |
| [[Negative Preference Optimization From Catastrophic Collapse to Effective Unlearning]] | 2024 | Proves [[catastrophic collapse in gradient ascent unlearning]] is inevitable (Theorem 2: unbounded GA loss → linear parameter divergence); proposes NPO with bounded loss |
| [[Model Collapse Is Not a Bug but a Feature in Machine Unlearning for LLMs]] | 2025 | [[Partial Model Collapse]] framework; shows collapse failure modes persist even with NPO at scale; token probability distortion bleeds into unrelated tasks |
| [[Kvasir-SEG A Segmented Polyp Dataset]] | 2020 | GI polyp segmentation benchmark with extreme [[foreground-background similarity in medical imaging]]; 1000 images, much harder than ISIC2018 |
| [[Unleashing the Strengths of Unlabelled Data in Pan-cancer Abdominal Organ Quantification the FLARE22 Challenge]] | 2024 | Multi-organ 3D CT benchmark; 13 organs, 50 labelled + 2000 unlabelled; [[organ segmentation difficulty hierarchy]] spans 84-98% DSC |
| [[BoxTeacher Exploring High-Quality Pseudo Labels for Weakly Supervised Instance Segmentation]] | 2023 | CVPR; [[box-supervised instance segmentation]] achieves within 2.6 AP of full supervision; justifies bounding-box annotation paradigm |

## Key Concepts and Connections

The central theoretical chain is:
1. **[[spatial specificity]]** (Saab 2022): Finer annotations reduce $I(S; Y \mid \tilde{Y})$ -- but requires expensive masks
2. **[[unlearning isomorphism]]** (main paper): Mask refinement = forgetting dilation artefacts -- no new annotations needed beyond a small retain set
3. **[[certified pixel-level unlearning]]** (main paper): Projects $(\varepsilon,\delta)$-indistinguishability to pixel-wise conditional output space
4. **[[global spurious mutual information]]** (main paper): Certified unlearning provably upper-bounds this metric, formally guaranteeing shortcut reduction

The certified unlearning algorithms form a progression:
- **[[Newton-step unlearning]]** (Sekhari 2021): Exact Hessian-based, convex losses only
- **[[randomized gradient smoothing]]** (Zhang Z. 2022): Hessian-free via noise smoothing
- **[[local convex approximation for certified unlearning]]** (Zhang B. 2024): Extends to non-convex DNNs via $\ell_2$ regularization
- **[[gradient clipping for unlearning]] / [[model clipping for unlearning]]** (Koloskova 2025): Handles non-convex losses with DP-style privacy amplification
- **[[PNSGD for certified unlearning]]** (Chien 2024): Unified SGD-based approach with sequential unlearning

## Rebuttal-Relevant Connections (March 2026)

### Baselines vs. Unlearning-as-Refinement
- **Error prediction** ([[A Fine-Grain Error Map Prediction and Segmentation Quality Assessment Framework|Zhang & Chung 2019]]): Diagnostic only — identifies misclassified pixels but cannot correct model weights or provide certified guarantees. Requires GT supervision. Error map Dice only 0.626.
- **Two-stage refinement** ([[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|HiDiff 2024]]): Non-selective refinement — corrects all errors uniformly without distinguishing shortcut-driven vs. genuine errors. No $(\varepsilon,\delta)$ guarantees on shortcut reduction.

### Model Collapse Evidence
- **Koloskova 2025** (own paper): Admits "curse of dimensionality" limits scaling to large models. Experiments only on tiny networks (4k-20k params) or frozen-backbone transfer learning.
- **Zhang et al. 2024 (NPO)**: Proves GA loss is unbounded from below → linear parameter divergence → collapse inevitable (Theorem 2). GA peaks at step 6 then collapses on TOFU.
- **Scholten et al. 2025 (PMC)**: Even NPO exhibits token distortion at scale; probability suppression enables adversarial extraction.

### Box Supervision Justification
- **BoxTeacher (CVPR 2023)**: Box-supervised segmentation achieves within 2.6 AP of full supervision (36.5 vs 39.1). 10.3x cheaper annotation. Well-established paradigm with 8+ published methods at top venues.
- Using boxes is deliberate: systematic dilation artefacts make the [[unlearning isomorphism]] well-defined. Irregular masks would undermine the theoretical foundation.

## Open Questions

- **Model collapse**: Certified operators can collapse large models (observed on melanoma detection). Now theoretically grounded: [[catastrophic collapse in gradient ascent unlearning]] (Zhang et al. 2024) + dimensionality curse (Koloskova 2025). Mitigations: bounded losses (NPO), self-generated data (PMC), subspace noise injection.
- **Assumption relaxation**: The disjoint support assumption (spurious features don't overlap with pathology) fails for some artefacts (e.g., hair overlapping with lesions)
- **Multi-class scaling**: Performance degrades in the 3-class (background/benign/malignant) setting with aggressive unlearning (90%)
- **Harder datasets**: Kvasir-SEG and FLARE22 present qualitatively different challenges (FG-BG similarity, multi-class 3D, label scarcity) that warrant evaluation

---
#topic
