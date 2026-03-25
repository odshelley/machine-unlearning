---
aliases:
  - BoxTeacher
  - chengBoxTeacher2023
author:
  - "[[Tianheng Cheng]]"
  - "[[Xinggang Wang]]"
  - "[[Shaoyu Chen]]"
  - "[[Qian Zhang]]"
  - "[[Wenyu Liu]]"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[weakly-supervised-segmentation]]"
project: []
publishedIn: "[[CVPR]]"
year: 2023
citeKey: chengBoxTeacher2023
url: "https://www.semanticscholar.org/paper/de529d9fe4a7a7817815070fa69e033e9ed713a6"
pdfPath: "[[Files/segmentation-unlearning/BoxTeacher.pdf]]"
semantic_scholar_id: "de529d9fe4a7a7817815070fa69e033e9ed713a6"
citation_count: 63
influential_citation_count: 12
tldr: "Proposes BoxTeacher, a teacher-student framework that generates high-quality pseudo masks from box-only annotations and trains with noise-aware losses, achieving 35.0/36.5 mask AP on COCO (ResNet-50/101) and substantially closing the gap between box-supervised and mask-supervised instance segmentation."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Labeling objects with pixel-wise segmentation requires a huge amount of human labor compared to bounding boxes. Most existing methods for weakly supervised instance segmentation focus on designing heuristic losses with priors from bounding boxes. While, we find that box-supervised methods can produce some fine segmentation masks and we wonder whether the detectors could learn from these fine masks while ignoring low-quality masks. To answer this question, we present BoxTeacher, an efficient and end-to-end training framework for high-performance weakly supervised instance segmentation, which leverages a sophisticated teacher to generate high-quality masks as pseudo labels. Considering the massive noisy masks hurt the training, we present a mask-aware confidence score to estimate the quality of pseudo masks, and propose the noise-aware pixel loss and noise-reduced affinity loss to adaptively optimize the student with pseudo masks. Extensive experiments can demonstrate effectiveness of the proposed BoxTeacher. Without bells and whistles, BoxTeacher remarkably achieves 35.0 mask AP and 36.5 mask AP with ResNet-50 and ResNet-101 respectively on the challenging COCO dataset, which outperforms the previous state-of-the-art methods by a significant margin and bridges the gap between box-supervised and mask-supervised methods.

## Summary

BoxTeacher is an end-to-end teacher-student framework for **box-supervised instance segmentation** -- the task of producing pixel-level instance masks using only bounding box annotations during training. The key insight is that existing box-supervised detectors (e.g., BoxInst) already produce some high-quality masks among many noisy ones, and a well-designed training scheme can exploit the good masks while suppressing the noisy ones.

The framework consists of a **Teacher** (updated via Exponential Moving Average) that generates pseudo instance masks and scores their quality, and a **Student** (trained with gradient descent on augmented images) that learns from both the box annotations and the teacher's pseudo masks. A **box-based pseudo mask assignment** algorithm matches predicted masks to ground-truth boxes via IoU and confidence thresholds.

## Key Contributions

- **Box-supervised segmentation from pseudo labels**: Reframes box-supervised instance segmentation as a self-training problem with noisy pseudo masks, rather than designing heuristic loss functions from box priors
- **Mask-aware confidence score**: Quality estimator for pseudo masks that measures the average probability of positive pixels inside the ground-truth box, enabling adaptive weighting of the pseudo mask loss
- **Noise-aware pseudo mask loss**: Combines dice loss (robust to foreground/background imbalance) with a novel noise-reduced mask affinity loss that exploits local pixel-to-pixel consistency to suppress label noise
- **Box-based pseudo mask assignment**: Simple algorithm that assigns predicted masks to ground-truth boxes via IoU and confidence thresholds, clipping masks to box boundaries
- **State-of-the-art performance**: Achieves 35.0 (R-50) and 36.5 (R-101) mask AP on COCO, outperforming all prior box-supervised methods by >2.0 AP; with Swin Transformer reaches 40.6 AP, highly competitive with fully-supervised methods

## Methodology

1. **Teacher generates pseudo masks**: Given an input image, the teacher $f_\theta$ predicts bounding boxes, segmentation masks, and mask-aware confidence scores
2. **Box-based pseudo mask assignment** (Algorithm 1): Assigns predicted masks to ground-truth boxes based on IoU overlap and confidence thresholds ($\tau_{\text{iou}} = 0.5$, $\tau_c = 0.05$), clipping masks to box boundaries
3. **Student trains on augmented images**: The student $f_\xi$ receives strongly augmented images (color jittering, random scale) and is trained with three losses:
   - $\mathcal{L}_{\text{det}}$: Standard detection loss (from FCOS)
   - $\mathcal{L}_{\text{box-sup}}$: Box-supervised loss (max-projection + colour pairwise relation, from BoxInst)
   - $\mathcal{L}_{\text{mask-sup}}$: Noise-aware pseudo mask loss, weighted by mask-aware confidence scores
4. **Teacher updates via EMA**: $f_\theta \leftarrow \alpha \cdot f_\theta + (1 - \alpha) \cdot f_\xi$ with $\alpha = 0.999$

The noise-reduced mask affinity loss exploits local context by averaging each pixel's prediction with its $3 \times 3$ neighbourhood, then computing affinities between pixel pairs to guide consistency.

## Key Findings

- **BoxTeacher vs. box-supervised SOTA**: On COCO with R-101 3x, BoxTeacher (36.5 AP) outperforms BoxInst (33.6), BoxLevelSet (34.1), DiscoBox (36.4) and all prior methods
- **Closing the gap with full supervision**: On R-101, the gap between BoxTeacher (36.5) and CondInst (39.1 with 3x schedule) is only 2.6 AP -- remarkably small given box annotations are 10.3x cheaper to collect
- **Swin Transformer achieves 40.6 AP**: With stronger backbones, BoxTeacher reaches 40.6 mask AP, which is highly competitive with fully-supervised methods
- **Cross-dataset generalization**: Consistent improvements on PASCAL VOC (40.3 AP with R-101) and Cityscapes (26.8 AP with COCO pre-training)
- **Dice loss is critical**: Binary cross-entropy fails due to foreground/background imbalance in pseudo masks; dice loss is far more robust
- **Mask-aware score outperforms alternatives**: Compared to classification score, IoU, or mean-entropy, the proposed mask-aware confidence yields the best results
- **Naive self-training is insufficient**: Simply using pseudo masks in a standard supervised pipeline fails because it cannot filter low-quality masks or handle noise

## Relevance to Rebuttal: Why Box Supervision is Legitimate

This paper provides strong evidence for a rebuttal defending the use of bounding box supervision in segmentation tasks:

1. **Box supervision is a well-established paradigm**: The paper cites and builds on an extensive lineage of box-supervised methods (BoxInst, DiscoBox, BoxLevelSet, BoxCaseg, BBTP, BBAM, SDI) published at top venues (CVPR, ICCV, ECCV, NeurIPS)
2. **Annotation cost**: Labeling objects with polygon masks requires 10.3x more time than drawing bounding boxes (Section 1), making box supervision practically essential at scale
3. **Performance gap is closing**: BoxTeacher reduces the gap between box-supervised and fully-supervised methods to only 2.6 AP on COCO (36.5 vs 39.1), and with strong backbones the box-supervised result (40.6) approaches standard fully-supervised baselines
4. **Theoretical grounding via MIL and pairwise losses**: Box-supervised methods leverage multiple instance learning (positive/negative pixel bags defined by the box) and colour/feature pairwise relation losses -- these are principled, not ad hoc
5. **High-quality masks emerge from box supervision**: BoxInst can already produce fine segmentation masks with only box annotations (Figure 1a), some even better than ground-truth masks on specific objects

## Important References

1. [[box-supervised instance segmentation]] -- the broader paradigm this paper advances
2. [[pseudo label generation from bounding boxes]] -- the specific technique of generating and refining pseudo masks from box-only annotations
3. [[teacher-student framework for weakly supervised segmentation]] -- the mean-teacher training paradigm adapted for box-supervised segmentation

## Atomic Notes

- [[box-supervised instance segmentation]]
- [[pseudo label generation from bounding boxes]]
- [[teacher-student framework for weakly supervised segmentation]]

---
#source/paper
