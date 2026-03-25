---
aliases:
  - "IAA in skin lesion segmentation"
  - "annotation variability in dermoscopy"
hasTopic:
  - "[[segmentation-unlearning]]"
isA:
  - "[[annotation variability]]"
Created: "[[25-03-2026]]"
---

Inter-annotator agreement (IAA) in dermoscopic image segmentation quantifies the consistency of lesion boundary delineation across different annotators. This is a fundamental challenge because skin lesion boundaries are inherently ambiguous — irregular borders, spiculated margins, and pseudopods are clinical features associated with malignancy but are also the hardest regions to annotate consistently.

[[What Can We Learn from Inter-Annotator Variability in Skin Lesion Segmentation|Abhishek et al. (2025)]] conducted the largest study of IAA in skin lesion segmentation using the IMA++ dataset (2394 images, 5111 masks, 15 annotators). Their key findings:

1. **IAA is significantly associated with malignancy** (p < 0.001): Benign lesions have higher Dice agreement (0.791 ± 0.215) than malignant lesions (0.753 ± 0.207), confirmed by first-order stochastic dominance testing
2. **Annotator factors matter**: Intra-annotator agreement > inter-annotator agreement (Cohen's d = 2.714); same-tool and same-skill annotations show higher consistency
3. **IAA is predictable from images alone**: Deep regression models achieve MAE of 0.108 without requiring multiple segmentations at inference time
4. **IAA as auxiliary task improves diagnosis**: Multi-task learning (diagnosis + IAA regression) yields 4.2% improvement in balanced accuracy

This is directly relevant to the [[segmentation-unlearning]] framework because it demonstrates that annotation noise in dermoscopy is *systematic* (boundary-dependent, malignancy-correlated), not random — exactly the type of structured noise that certified unlearning can address but generic noisy label methods cannot.

## Key Properties

- The IMA++ dataset provides expert/novice metadata, enabling experiments where novice masks serve as "coarse" annotations
- Boundary ambiguity in malignant lesions means coarse annotations will systematically over-segment (dilate) in regions where clinical features are hardest to delineate
- This provides an ideal testbed for certified shortcut unlearning with real (not synthetic) annotation noise

---
#concept
