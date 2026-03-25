---
aliases:
  - "polyp segmentation difficulty"
  - "colonoscopy segmentation challenges"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
isA:
  - "[[segmentation benchmark]]"
Created: "[[25-03-2026]]"
---

Polyp segmentation in colonoscopy is substantially harder than dermoscopic lesion segmentation (e.g., ISIC2018) due to inherent properties of the imaging domain and pathology:

**1. Foreground-background similarity.** Polyps are abnormal mucosal tissue protruding from normal mucosal lining -- both share the same pink/red color palette and mucosal texture. Unlike melanoma (dark lesion on lighter skin), there is no reliable chromatic boundary. This is why color-based methods like Fuzzy C-means clustering achieve only Dice 0.239 on [[Kvasir-SEG A Segmented Polyp Dataset|Kvasir-SEG]] ([[Kvasir-SEG A Segmented Polyp Dataset|Jha et al. 2020]]).

**2. Ill-defined boundaries.** Polyp margins often blend gradually into surrounding mucosa, particularly for flat/sessile polyps. The transition zone makes precise boundary delineation difficult even for expert gastroenterologists.

**3. Extreme size variability.** Polyps range from tiny flat lesions occupying <5% of the image to large pedunculated growths covering >50%, creating severe class imbalance for small polyps.

**4. Imaging artifacts.** Colonoscopy introduces specular highlights (from the endoscope light), motion blur (from bowel peristalsis and scope movement), and device overlays (ScopeGuide position markers), all of which create confounds.

**5. High clinical miss rates.** Polyp miss rates during colonoscopy range from 14-30% depending on polyp type and size, underscoring the difficulty of even human-level detection and delineation.

**Performance landscape:**
- Baseline (ResUNet, 2020): Dice 0.788 ([[Kvasir-SEG A Segmented Polyp Dataset|Jha et al. 2020]])
- SOTA (HiDiff, 2024): Dice 0.9629 ([[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|Chen et al. 2024]])
- Compare to ISIC2018 where standard U-Net baselines achieve Dice >0.90

---
#concept
