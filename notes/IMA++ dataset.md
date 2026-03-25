---
aliases:
  - "ISIC MultiAnnot++"
isA:
  - "[[dermoscopy dataset]]"
Created: "[[25-03-2026]]"
---

IMA++ (ISIC MultiAnnot++) is the largest publicly available multi-annotator skin lesion segmentation dataset, curated by [[Kumar Abhishek|Abhishek et al.]] from the ISIC Archive and introduced in [[What Can We Learn from Inter-Annotator Variability in Skin Lesion Segmentation]].

The dataset contains 2,394 dermoscopic images segmented by 15 unique annotators, yielding 5,111 total segmentation masks. Each mask includes metadata on:
- **Annotation tool**: (T1) manual polygon tracing, (T2) semi-automated flood-fill, (T3) fully-automated segmentation reviewed by expert
- **Annotator skill**: (S1) expert, (S2) novice

Distribution: 2130 images with 2 masks, 209 with 3, 51 with 4, 4 with 5 masks. All images and masks are resized to 256 × 256 for IAA computation.

## Key Properties

- Largest multi-annotator SLS dataset by both image count and annotator count
- Includes expert/novice stratification — enabling experiments where novice annotations serve as proxy for coarse labels
- IAA scores range widely: [344, 818] of 2394 images have Dice > [0.95, 0.90]; 23 images have 0 Dice (complete disagreement)
- Publicly available at https://github.com/sfu-mial/skin-IAV

---
#concept
