---
aliases:
  - CHEN2024HIDIFF
year: 2024
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[diffusion models]]"
author:
  - "[[Tao Chen]]"
  - "[[Chenhui Wang]]"
  - "[[Zhihao Chen]]"
  - "[[Yiming Lei]]"
  - "[[Hongming Shan]]"
project: []
publishedIn: "[[IEEE Transactions on Medical Imaging]]"
citeKey: CHEN2024HIDIFF
url: https://www.semanticscholar.org/paper/24b3c20edc0b2c413d0f6698f355c0e7d5c0aa79
semantic_scholar_id: "24b3c20edc0b2c413d0f6698f355c0e7d5c0aa79"
citation_count: 46
influential_citation_count: 4
tldr: "Proposes HiDiff, a two-stage hybrid framework that pairs any discriminative segmentor with a binary Bernoulli diffusion refiner trained in an alternate-collaborative manner, achieving SOTA on abdomen organ, brain tumor, polyp, and retinal vessel segmentation across four modalities."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Medical image segmentation has been significantly advanced with the rapid development of deep learning (DL) techniques. Existing DL-based segmentation models are typically discriminative; i.e., they aim to learn a mapping from the input image to segmentation masks. However, these discriminative methods neglect the underlying data distribution and intrinsic class characteristics, suffering from unstable feature space. In this work, we propose to complement discriminative segmentation methods with the knowledge of underlying data distribution from generative models. To that end, we propose a novel hybrid diffusion framework for medical image segmentation, termed HiDiff, which can synergize the strengths of existing discriminative segmentation models and new generative diffusion models. HiDiff comprises two key components: discriminative segmentor and diffusion refiner. First, we utilize any conventional trained segmentation models as discriminative segmentor, which can provide a segmentation mask prior for diffusion refiner. Second, we propose a novel binary Bernoulli diffusion model (BBDM) as the diffusion refiner, which can effectively, efficiently, and interactively refine the segmentation mask by modeling the underlying data distribution. Third, we train the segmentor and BBDM in an alternate-collaborative manner to mutually boost each other. Extensive experimental results on abdomen organ, brain tumor, polyps, and retinal vessels segmentation datasets, covering four widely-used modalities, demonstrate the superior performance of HiDiff over existing medical segmentation algorithms, including the state-of-the-art transformer- and diffusion-based ones. In addition, HiDiff excels at segmenting small objects and generalizing to new datasets.

## Summary

HiDiff is the clearest published instantiation of a **two-stage discriminative-then-generative refinement pipeline** for medical image segmentation. It is directly relevant to our rebuttal because a reviewer asks for comparison against two-stage baselines that predict and then correct errors. HiDiff's architecture -- a frozen discriminative segmentor whose output is refined by a diffusion model -- is structurally analogous to an "unlearning-as-refinement" approach: Stage 1 produces a prior mask that implicitly encodes learned errors/shortcuts, and Stage 2 uses a generative model to refine (i.e., correct) those errors by modeling the true data distribution.

**Key differences from an unlearning-as-refinement approach:**
1. **Objective**: HiDiff refines to improve overall segmentation quality (boundary precision, small object detection), not to selectively remove the influence of specific training biases or shortcuts. It has no mechanism to *target* specific error patterns for removal.
2. **Error awareness**: The diffusion refiner receives the raw prior mask, not an explicit error map. It must implicitly learn where the prior is wrong. An error-prediction baseline (e.g., predicting the XOR between prior and ground truth) would provide explicit error localization.
3. **Training signal**: The alternate-collaborative training strategy mutually improves both stages, meaning Stage 1 is also updated. In an unlearning framework, Stage 1 is typically frozen or fine-tuned with a specific forget objective.
4. **Generative vs. corrective**: The Bernoulli diffusion refiner models the full conditional distribution of masks given the image and prior. An unlearning approach would instead model only the *correction* needed.

**Rebuttal utility:** HiDiff provides strong evidence that two-stage refinement pipelines improve segmentation metrics (Dice, HD95) across diverse medical imaging tasks. However, HiDiff does not address the *selectivity* of error correction -- it cannot distinguish between errors arising from spurious correlations vs. genuine difficulty. This is the gap that an unlearning-as-refinement approach fills: targeted removal of shortcut-driven errors while preserving performance on non-shortcut cases.

## Key Contributions

- **[[hybrid diffusion refinement]]**: A modular two-stage framework pairing any discriminative segmentor (Stage 1) with a binary Bernoulli diffusion model refiner (Stage 2)
- **[[binary Bernoulli diffusion model]]**: Replaces Gaussian noise with Bernoulli noise for the diffusion kernel, matching the discrete binary nature of segmentation masks, with binarized computation for efficiency
- **[[alternate-collaborative training]]**: A training strategy where the segmentor and refiner are alternately frozen/updated so that improvements in one stage feed back to the other
- **[[binarized cross transformer]]**: A cross-attention module (X-Former / BX-Former) enabling bidirectional feature exchange between the discriminative and generative branches with minimal computational overhead
- **Comprehensive evaluation**: SOTA results on Synapse (abdomen CT), BraTS-2021 (brain MRI), Kvasir-SEG/CVC-ClinicDB (endoscopic polyps), and DRIVE/CHASE_DB1 (retinal fundus)

## Methodology

- **Stage 1 -- Discriminative Segmentor**: Any standard segmentation network (default: MERIT) trained with cross-entropy + Dice loss to produce prior mask f(x)
- **Stage 2 -- Diffusion Refiner**: Binary Bernoulli diffusion model (BBDM) based on U-Net variant g(.), using Bernoulli noise schedule with T=10 timesteps. Diffusion forward process adds Bernoulli noise conditioned on prior mask. Reverse process iteratively refines via calibration function F_C
- **Diffusion loss**: KL divergence between true and estimated Bernoulli posteriors + focal loss for class imbalance
- **Binarization**: Time-dependent binarization (TB) and activation (TA) modules reduce FLOPs of diffusion refiner by ~22x with negligible accuracy loss
- **Cross Transformer**: Two binarized cross transformer blocks (BCTB) exchange features bidirectionally between segmentor bottleneck and refiner
- **Inference**: DDIM-style sampling with T=10 steps for acceleration
- **Metrics**: Dice coefficient, 95% Hausdorff distance (HD95), IoU, Recall, Accuracy

## Key Findings

- **Synapse (abdomen CT)**: Dice 84.94, HD95 13.42 -- best among all discriminative, generative, and integrated methods
- **BraTS-2021 (brain MRI)**: Dice 85.80, HD95 3.14 -- best overall; +2.77 Dice over discriminative MERIT baseline
- **Kvasir-SEG**: Dice 96.29, HD95 11.08 -- best on all metrics
- **CVC-ClinicDB**: Dice 96.21, HD95 5.36 -- best on all metrics
- **DRIVE (retinal)**: Dice 81.72, HD95 4.33 -- best overall
- **CHASE_DB1 (retinal)**: Dice 82.13, HD95 13.18 -- best overall
- **Small objects**: On small organ subset of Synapse (pixel size < 500), HiDiff Dice 44.70 vs. MERIT 29.44 and BerDiff 44.18. On small tumors in BraTS (pixel size < 100), HiDiff Dice 51.77 vs. MERIT 31.91
- **Cross-dataset generalization**: Synapse-trained HiDiff evaluated on MSD achieves Dice 84.19, HD95 8.58 -- best generalization among integrated methods
- **Ablation -- diffusion refinement**: Discriminative refinement (U-Net refiner) yields Dice 83.82 vs. diffusion refinement Dice 84.94, confirming diffusion modeling is key
- **Ablation -- alternate-collaborative training**: Without it, Dice drops from 84.54 to 84.02
- **Ablation -- Bernoulli vs. Gaussian kernel**: Bernoulli diffusion consistently outperforms Gaussian (BerDiff > DiffEnsemble on both Synapse and BraTS)
- **Computational cost**: Binarized HiDiff achieves 22x speedup in diffusion refiner FLOPs; total storage 563.4+18.6 MB

## Important References

- [[Per-Pixel Classification is Not All You Need for Semantic Segmentation]] -- MaskFormer; influential discriminative baseline using per-pixel classification with mask prediction
- [[Structured Denoising Diffusion Models in Discrete State-Spaces]] -- D3PM; foundational work on discrete diffusion that inspired the category-based diffusion kernel used in comparison
- [[Polyp-PVT Polyp Segmentation with Pyramid Vision Transformers]] -- Polyp-PVT; representative polyp segmentation baseline

## Atomic Notes

- [[hybrid diffusion refinement]]
- [[binary Bernoulli diffusion model]]
- [[alternate-collaborative training]]
- [[binarized cross transformer]]
- [[discriminative-diffusion pipeline]]

---
#source/paper
