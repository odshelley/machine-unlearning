---
aliases:
  - "low foreground-background contrast"
  - "FG-BG similarity"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
isA:
  - "[[segmentation difficulty factor]]"
Created: "[[25-03-2026]]"
---

Foreground-background similarity refers to the degree of visual overlap between the target region and its surrounding context in medical images. It is one of the primary factors that determines segmentation difficulty.

**Spectrum of FG-BG contrast in medical imaging:**

| Dataset/Task | Contrast Level | Reason |
|-------------|---------------|--------|
| ISIC2018 (melanoma) | High | Dark lesion on lighter skin; strong chromatic boundary |
| Kvasir-SEG (polyps) | Low | Polyp and mucosa share same tissue type and color |
| FLARE22 (pancreas) | Very low | Pancreas boundaries overlap with surrounding organs, similar CT attenuation |
| FLARE22 (adrenal glands) | Very low | Tiny organs embedded in similar-density retroperitoneal fat |
| FLARE22 (liver/kidney) | Moderate-High | Large organs with relatively clear boundaries after contrast enhancement |

When FG-BG similarity is high (low contrast), models cannot rely on simple appearance features and must instead learn shape priors, contextual relationships, and boundary-specific cues. This fundamentally changes the segmentation problem from one of "detecting a visually distinct region" to one of "delineating a structurally distinct but visually camouflaged region."

**Relevance to shortcut learning:** High FG-BG contrast (as in ISIC2018) makes it easier for models to develop shortcuts based on simple color/intensity thresholding. When these shortcuts correlate with spurious features (e.g., surgical ink marks, ruler artifacts), they can inflate performance metrics without genuine segmentation learning. Low FG-BG contrast (as in Kvasir-SEG and FLARE22) forces models to learn more robust representations, making shortcut-based performance inflation less likely -- and thus providing a harder test of genuine segmentation ability.

---
#concept
