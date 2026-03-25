---
aliases:
  - "organ-wise segmentation difficulty"
  - "abdominal organ difficulty ranking"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
isA:
  - "[[segmentation difficulty factor]]"
Created: "[[25-03-2026]]"
---

The [[Unleashing the Strengths of Unlabelled Data in Pan-cancer Abdominal Organ Quantification the FLARE22 Challenge|FLARE22 Challenge]] reveals a clear difficulty hierarchy among abdominal organs, with SOTA DSC scores varying by >15 percentage points across organ classes. This hierarchy is determined by organ size, shape regularity, boundary contrast, and potential surgical absence.

**Organ difficulty tiers (based on best-accuracy team aladdin5):**

| Tier | Organs | Median DSC | Difficulty Drivers |
|------|--------|-----------|-------------------|
| Easy | Liver, right kidney, left kidney, spleen | 98.2-98.6% | Large volume, simple shape, clear boundaries after contrast |
| Medium | Aorta, IVC | ~95-97% | Tubular but well-defined; esophagus harder due to thin caliber |
| Hard | Pancreas, stomach, duodenum, esophagus | 83.7-94.4% | Irregular shapes, overlapping boundaries, low contrast |
| Very Hard | Adrenal glands, gallbladder | ~70-90% | Very small, low contrast, may be surgically absent |

**Why this matters for the rebuttal:** ISIC2018 is a binary segmentation task with a single class where SOTA consistently achieves Dice >94%. FLARE22 demonstrates that even with the most advanced methods (nnU-Net + pseudo-labelling + ensembles), certain organ classes remain fundamentally challenging due to inherent anatomical properties -- not just data or model limitations. The per-organ performance spread (70% to 99%) is far wider than anything seen in dermoscopy benchmarks.

---
#concept
