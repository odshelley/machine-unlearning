---
aliases:
  - PMC
  - Partial Model Collapse method
hasTopic:
  - "[[machine-unlearning]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[unlearning method]]"
Created: "[[25-03-2026]]"
---

**Partial Model Collapse (PMC)** is a machine unlearning method that deliberately triggers the [[iterative relearning and information loss|model collapse]] phenomenon on forget queries to achieve unlearning, while preserving utility on retain queries. Proposed in [[Model Collapse Is Not a Bug but a Feature in Machine Unlearning for LLMs|Scholten et al. 2025]] (ICLR 2026).

## Algorithm

1. For each forget query $q_i \in D_f$, sample $n$ responses $x_1, \ldots, x_n \sim f_\theta(x|q_i)$ from the model's own output distribution
2. Select the preferred response $\hat{x}_1 \sim \mathcal{BT}_\tau(x_1, \ldots, x_n)$ using a Bradley-Terry preference model with reward $r(x)$
3. Compute forget loss: $\ell_f = -\frac{1}{|\mathcal{B}_f|} \sum_{q_i \in \mathcal{B}_f} \log f_\theta(\hat{x}_i | q_i)$
4. Compute retain loss: $\ell_r = -\frac{1}{|\mathcal{B}_r|} \sum_{(q_i,x_i) \in \mathcal{B}_r} \log f_\theta(x_i | q_i)$
5. Minimize $\lambda \ell_r + \ell_f$ where $\lambda$ balances utility and unlearning

## Key Distinction from Prior Methods

PMC **never optimizes against ground-truth forget sequences**. Unlike GA (which maximizes loss on ground-truth), NPO (which minimizes likelihood ratio against ground-truth via reference model), and IDK (which fine-tunes on fixed refusal responses), PMC fine-tunes on the model's own generations. This has three advantages:

1. **Privacy**: Does not require access to or optimization against sensitive data during unlearning
2. **Robustness**: More resistant to sampling and prefilling attacks because the model's output distribution genuinely diverges rather than being artificially suppressed
3. **No token distortion**: Does not unnaturally suppress token probabilities in unrelated contexts

## Theoretical Guarantee

**Theorem 1**: The iterative process converges so that for forget queries $q \in \text{supp}(p_f)$, the expected reward approaches $r^*$ (maximum) and the variance of $e^{r(x)}$ vanishes to 0. Intuitively, the model's response distribution collapses onto responses maximally different from the original answers.

## Reward Function

$r(x) = 1 - \text{ROUGE-L}(x, y)$ where $y$ is the model's original greedy-decoding answer. This incentivizes generation of responses that are maximally dissimilar from the pre-unlearning output.

---
#concept
