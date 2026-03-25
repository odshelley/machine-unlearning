---
aliases:
  - "semi-supervised organ segmentation"
  - "FLARE semi-supervised setting"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
isA:
  - "[[semi-supervised learning]]"
Created: "[[25-03-2026]]"
---

Semi-supervised abdominal organ segmentation is the task of training models to segment multiple abdominal organs from CT scans using a small number of labelled volumes supplemented by a large pool of unlabelled volumes. The [[Unleashing the Strengths of Unlabelled Data in Pan-cancer Abdominal Organ Quantification the FLARE22 Challenge|FLARE22 Challenge]] is the definitive benchmark, providing 50 labelled + 2000 unlabelled cases to segment 13 organs.

**Why it is harder than fully-supervised 2D segmentation (e.g., ISIC2018):**

1. **Label scarcity**: 50 labelled 3D volumes vs. 2594 labelled 2D images in ISIC2018. Each 3D volume requires slice-by-slice annotation by radiologists (5 juniors + 2 seniors in FLARE22), making annotation orders of magnitude more expensive.

2. **Pseudo-label reliance**: All top-performing FLARE22 methods used pseudo-labelling -- training on labelled data first, then predicting labels for unlabelled data and iteratively refining. The quality of pseudo-labels is critical: team blackbean used uncertainty-based filtering, team aladdin5 used model ensembles, team fosun_aitrox used curriculum learning. Average DSC improvement from unlabelled data: 9.8%.

3. **Multi-organ complexity**: Simultaneous segmentation of 13 organs with vastly different sizes (liver ~1500 cm3 vs. adrenal gland ~5 cm3), shapes (tubular aorta vs. irregular pancreas), and contrasts. Some organs may be surgically absent.

4. **Domain shift**: Training on data from 22 sources, validated on cohorts from different continents with different CT manufacturers and imaging protocols.

**Key result from FLARE22:** Best-performing team (blackbean) achieved median DSC 90.0% overall using pseudo-label learning with nnU-Net, but challenging organs like pancreas, duodenum, and esophagus remain at 83.7-94.4% even with the best methods.

---
#concept
