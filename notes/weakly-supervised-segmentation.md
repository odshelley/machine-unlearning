---
aliases: []
subset:
  - "[[weakly supervised learning]]"
project: ["[[Segmentation Unlearning]]"]
Created: "[[25-03-2026]]"
---

Weakly supervised segmentation methods produce pixel-level instance or semantic masks from cheaper annotations -- typically bounding boxes or image-level class labels -- rather than expensive polygon or pixel-wise annotations.

## Box-Supervised Instance Segmentation

The dominant sub-field uses bounding box annotations to train instance segmentation models. Key methods:

| Paper | Year | Venue | Key Contribution |
|-------|------|-------|-----------------|
| SDI (Khoreva et al.) | 2017 | CVPR | GrabCut-based pseudo masks from boxes |
| BBTP (Hsu et al.) | 2019 | NeurIPS | Bounding box tightness prior |
| BoxInst (Tian et al.) | 2021 | CVPR | Colour pairwise affinity + projection loss |
| DiscoBox (Lan et al.) | 2021 | ICCV | Semantic correspondence from box supervision |
| BoxLevelSet (Li et al.) | 2022 | ECCV | Level set evolution with box supervision |
| [[BoxTeacher Exploring High-Quality Pseudo Labels for Weakly Supervised Instance Segmentation\|BoxTeacher]] | 2023 | CVPR | Teacher-student pseudo label framework |

See [[box-supervised instance segmentation]] for detailed concept note.

## Image-Level Supervised Methods

- Ahn et al. (CVPR 2019): Inter-pixel relations from class activation maps
- Zhou et al. (CVPR 2018): Class peak response for instance segmentation
- Zhu et al. (CVPR 2019): Instance activation maps

## Connection to Segmentation Unlearning

In the [[segmentation-unlearning]] framework, models are initially trained on coarse annotations (bounding boxes). The quality of box-supervised segmentation directly determines the nature of "dilation artefacts" that the unlearning operator must remove.

---
#topic
