---
aliases:
  - "BX-Former"
  - "X-Former"
  - "binarized cross transformer block"
  - "BCTB"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[diffusion models]]"
isA:
  - "[[attention mechanism]]"
Created: "[[25-03-2026]]"
---

The binarized cross transformer (BX-Former) is an efficient cross-attention module introduced in [[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|Chen et al. (2024)]] that enables bidirectional feature exchange between the discriminative segmentor and the diffusion refiner in the HiDiff framework.

## Architecture

The BX-Former consists of two binarized cross transformer blocks (BCTBs):
1. **Generative-to-discriminative**: Encodes the diffusion refiner's bottleneck features into the segmentor's middle position (f_d -> f_p')
2. **Discriminative-to-generative**: Injects the segmentor's features into the diffusion refiner (f_p' -> f_d')

Each BCTB contains:
- **Bi-CMHA** (Binarized Cross Multi-Head Attention): Cross-attention with time-dependent binarization (TB) and activation (TA) modules
- **Bi-FFN** (Binarized Feed-Forward Network): Feed-forward layer with the same binarization scheme

## Binarization

The TB module uses channel-wise time-dependent binary thresholds alpha_i to convert real-valued tensors to binary (+1/-1), enabling XNOR and popcount operations that replace expensive floating-point matrix multiplications. The TA module uses learnable shift parameters conditioned on the diffusion timestep t.

## Ablation Evidence

On the Synapse dataset, adding X-Former improves Dice from 84.73 to 85.11 (V3 vs. V4 in Table X), confirming the value of bidirectional feature injection. Binarization of the X-Former (V4 vs. V5) has negligible impact on accuracy (85.11 vs. 84.94) while substantially reducing FLOPs.

---
#concept
