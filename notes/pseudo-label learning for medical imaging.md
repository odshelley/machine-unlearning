---
aliases:
  - "pseudo-labelling"
  - "pseudo-label training"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
isA:
  - "[[semi-supervised learning]]"
Created: "[[25-03-2026]]"
---

Pseudo-label learning is the dominant strategy for leveraging unlabelled data in medical image segmentation, where annotation is prohibitively expensive (e.g., 3D CT volumes requiring expert radiologist annotation). The approach involves training an initial model on a small labelled set, using it to predict labels for unlabelled data, and iteratively refining both predictions and model weights.

**Key findings from [[Unleashing the Strengths of Unlabelled Data in Pan-cancer Abdominal Organ Quantification the FLARE22 Challenge|FLARE22]]:**
- All top-performing teams used pseudo-label learning
- Average DSC improvement from unlabelled data: 9.8% (up to 26.8% for team hmi306)
- Quality control strategies vary:
  - **Uncertainty filtering** (team blackbean): Define uncertainty score based on pseudo-label changes across iterations; filter low-quality predictions
  - **Model ensembles** (team aladdin5): Generate pseudo-labels from ensemble of multiple U-Net models to incorporate diverse knowledge
  - **Curriculum learning** (team fosun_aitrox): Easy-to-hard ordering of pseudo-labelled samples

---
#concept
