# Machine Unlearning Research Notes

Structured research notes on machine unlearning, covering certified unlearning methods, fairness-aware unlearning, segmentation unlearning, and the differential privacy foundations that underpin them.

## Structure

- **notes/** — Obsidian markdown notes (paper summaries, concept definitions, author pages)
- **papers/** — Source PDFs organised by research thread
  - `segmentation-unlearning/` — Medical image segmentation and certified pixel-level unlearning
  - `fairness-unlearning/` — Fairness-aware unlearning and debiasing

## Topics Covered

- Certified unlearning (Newton-step, PNSGD, Langevin, gradient smoothing)
- Approximate and exact unlearning frameworks
- Algorithms: NegGrad, SCRUB, NPO, projected noisy gradient descent
- Fairness-aware unlearning and counterfactual debiasing
- Segmentation unlearning and shortcut learning in medical imaging
- Differential privacy foundations (Renyi DP, privacy amplification, divergence measures)
- Failure modes: catastrophic collapse, model collapse, relearning attacks
