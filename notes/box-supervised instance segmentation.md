---
aliases:
  - "box-supervised segmentation"
  - "weakly supervised instance segmentation with boxes"
hasTopic:
  - "[[weakly-supervised-segmentation]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[weakly supervised learning]]"
Created: "[[25-03-2026]]"
---

Instance segmentation using only bounding box annotations instead of pixel-level masks during training. The core insight is that bounding boxes implicitly define positive (inside) and negative (outside) pixel regions, enabling segmentation through principled losses such as multiple instance learning (MIL) and pairwise relation losses without requiring expensive polygon or pixel-wise labels.

## Why Box Supervision is Legitimate

Box-supervised instance segmentation is a well-studied paradigm with a substantial body of work at top venues:

| Method | Venue | Year | COCO Mask AP (R-101) | Key Mechanism |
|--------|-------|------|---------------------|---------------|
| SDI (Khoreva et al.) | CVPR | 2017 | - | GrabCut pseudo masks |
| BoxCaseg | CVPR | 2021 | 30.8 | Saliency model + MIL |
| BBTP (Hsu et al.) | NeurIPS | 2019 | 17.2 | Bounding box tightness prior |
| BBAM (Lee et al.) | CVPR | 2021 | 23.3 | Box attribution maps |
| BoxInst (Tian et al.) | CVPR | 2021 | 33.6 | Colour pairwise affinity + projection loss |
| DiscoBox (Lan et al.) | ICCV | 2021 | 36.4 | Semantic correspondence from box supervision |
| BoxLevelSet (Li et al.) | ECCV | 2022 | 36.7 | Level set evolution |
| **BoxTeacher** (Cheng et al.) | CVPR | 2023 | **36.5** | Teacher-student pseudo label framework |

## Annotation Cost Advantage

Labeling an object with a polygon-based mask requires **10.3x more time** than drawing a 4-point bounding box (Cheng et al. 2022, citing Pointly-supervised instance segmentation). This makes box supervision essential for:
- Large-scale datasets where annotation budgets are limited
- Medical imaging settings where expert annotators are expensive
- Rapid prototyping of segmentation systems

## How It Works

Box-supervised methods leverage two key insights:
1. **Multiple Instance Learning (MIL) loss**: The bounding box defines a "bag" of pixels; at least some pixels inside the box must be positive (foreground), while pixels outside must be negative (background). This provides a weak supervision signal for segmentation.
2. **Pairwise relation loss**: Neighbouring pixels with similar colour or low-level features should have similar segmentation probabilities. This encourages spatial coherence without per-pixel labels.

Advanced methods like [[BoxTeacher Exploring High-Quality Pseudo Labels for Weakly Supervised Instance Segmentation|BoxTeacher]] further exploit the observation that these heuristic losses already produce some high-quality masks, which can be used as pseudo labels for self-training.

## Performance Gap with Full Supervision

The gap between box-supervised and mask-supervised methods has narrowed dramatically:
- **2019** (BBTP): ~22 AP gap on COCO
- **2021** (BoxInst): ~5.5 AP gap (33.6 vs 39.1)
- **2023** (BoxTeacher): **2.6 AP gap** (36.5 vs 39.1), and with Swin Transformer the box-supervised result reaches **40.6 AP**

## Connection to Segmentation Unlearning

In the [[segmentation-unlearning]] framework, models are initially trained on coarse (bounding box) masks. The fact that box-supervised methods produce reasonably good segmentation masks is precisely what enables the unlearning pipeline: the "dilation artefacts" from coarse training are systematic and structured, and certified unlearning operators can provably remove their influence.

---
#concept
