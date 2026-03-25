---
aliases:
  - SCHOLTEN2025PMC
  - PMC
author:
  - "[[Yan Scholten]]"
  - "[[Sophie Xhonneux]]"
  - "[[Leo Schwinn]]"
  - "[[Stephan Gunnemann]]"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[machine-unlearning]]"
project: []
publishedIn: "[[ICLR]]"
year: 2026
citeKey: SCHOLTEN2025PMC
url: https://arxiv.org/abs/2507.04219
semantic_scholar_id: "2bc3cbc06ff8ecec33e42970dc53dc5a851414b7"
citation_count: 3
influential_citation_count: 1
tldr: "Proposes Partial Model Collapse (PMC), which deliberately triggers model collapse on forget queries by iteratively fine-tuning LLMs on their own generated responses. Shows theoretically and empirically that controlled model collapse achieves unlearning while preserving utility, and identifies four key failure modes of target-dependent methods (GA, NPO, DPO)."
Created: "[[25-03-2026]]"
---
> [!abstract]-
> Current unlearning methods for LLMs optimize on the private information they seek to remove by incorporating it into their fine-tuning data. We argue this not only risks reinforcing exposure to sensitive data, but also fundamentally contradicts the principle of minimizing its use. As a remedy, we propose a novel unlearning method -- Partial Model Collapse (PMC), which does not require unlearning targets in the unlearning objective. Our approach is inspired by recent observations that training generative models on their own generations leads to distribution collapse, effectively removing information from model outputs. Our central insight is that model collapse can be leveraged for machine unlearning by deliberately triggering it for data we aim to remove. We theoretically analyze that our approach converges to the desired outcome, i.e. the model unlearns the data targeted for removal. We empirically demonstrate that PMC overcomes four key limitations of existing unlearning methods that explicitly optimize on unlearning targets, and more effectively removes private information from model outputs while preserving general model utility. Overall, our contributions represent an important step toward more comprehensive unlearning that better aligns with real-world privacy constraints.

## Summary

This paper reframes model collapse -- typically viewed as a failure mode -- as a **deliberate mechanism for machine unlearning**. Where Zhang et al. (NPO) showed that GA-based unlearning causes *uncontrolled* catastrophic collapse, Scholten et al. show that *controlled, partial* model collapse can be harnessed as a feature.

**Core insight**: Iterative relearning on self-generated data causes information loss (model collapse) because statistical approximation errors in MLE accumulate across iterations, concentrating probability mass on fewer categories. The iterative relearning process describes an absorbing Markov chain. By anchoring certain categories (the "target" or retain data) while allowing others (forget data) to collapse, you achieve selective unlearning.

**Partial Model Collapse (PMC)**: Instead of optimizing against ground-truth forget sequences (like GA/NPO/DPO), PMC:
1. Samples $n$ responses from the model's own output distribution for each forget query
2. Selects the best response according to a preference model (Bradley-Terry with reward $r(x) = 1 - \text{ROUGE-L}(x, y_{\text{original}})$)
3. Fine-tunes on the selected response, driving the output distribution to collapse on forget queries
4. Simultaneously fine-tunes on retain data to preserve utility

**Theoretical grounding (Theorem 1)**: The iterative process converges to the maximum reward for forget queries, meaning the model's output distribution variance vanishes ($\text{Var}[e^{r(x)}] \to 0$), achieving unlearning. This is formalized via a generalized Bradley-Terry preference model.

**Four failure modes of target-dependent methods** that PMC avoids:
1. **Vulnerability to sampling/prefilling attacks**: GA/NPO models still leak information when sampled multiple times or when prefilled with "The answer is:"
2. **Loss of generation coherence**: GA causes gibberish; NPO/DPO distort token probabilities even in unrelated contexts
3. **Information leakage via probability suppression**: NPO unnaturally suppresses correct answer probabilities, making the correct answer identifiable as the *least* likely option in multiple-choice settings
4. **Distorted token probabilities out of context**: NPO reduces probability of forget-set tokens even in completely unrelated wikitext contexts

## Key Contributions

- **Reframing model collapse**: First to show that the model collapse phenomenon (Shumailov et al. 2023, 2024) can be deliberately leveraged for unlearning
- **Lemma 1 (categorical collapse)**: Proves that iterative MLE-relearning on target data augmented with self-generated data causes information loss for all non-target categories ($\pi_t(i) \to 0$)
- **Theorem 1 (convergence to maximum reward)**: Shows PMC converges so expected reward approaches $r^*$ and variance vanishes for forget queries
- **Four failure modes identified**: Sampling vulnerability, coherence loss, probability leakage, out-of-context distortion in target-dependent methods
- **Scale demonstration**: Evaluated on Phi-1.5, Llama-3.2-3B-Instruct, and Gemma-3-12b-it -- PMC dominates Pareto front across all model scales
- **Privacy advantage**: PMC never optimizes against ground-truth forget sequences, reducing risk of reinforcing memorization

## Methodology

- **TOFU benchmark**: Forget10 split (hardest), evaluated on Phi-1.5, Llama-3.2-3B-Instruct, Gemma-3-12b-it
- **Baselines**: GA, GD (gradient difference), NPO, SimNPO, IDK, DPO
- **Metrics**: Unlearn quality (ROUGE-L on forget + paraphrased-forget), Utility (ROUGE-L on retain + world facts + real authors)
- **Reward function**: $r(x) = 1 - \text{ROUGE-L}(x, y_{\text{original}})$ -- incentivizes divergence from original output
- **100 hyperparameter configurations** per method, 5 random seeds each
- **Attack evaluation**: Sampling attacks (100 draws, max ROUGE-L) and prefilling attacks ("The answer is:" prefix)

## Key Findings

- **PMC significantly dominates the Pareto front** of utility vs. unlearn quality across all three model scales (Figure 3)
- **Existing methods cannot deviate much from fine-tuned model**: GA, GD, DPO, NPO, SimNPO, IDK all cluster near the fine-tuned model's performance, unable to achieve high unlearn quality without sacrificing utility
- **PMC is robust to attacks**: Substantially lower worst-case ROUGE-L leakage under both sampling and prefilling attacks compared to all baselines (Figure 4)
- **NPO distorts token probabilities**: Tokens from the forget set get probability $\approx 0$ even in completely unrelated wikitext contexts (Figure 5a)
- **NPO leaks via probability suppression**: In multiple-choice format, correct answers become the least likely option, enabling adversarial extraction (Figure 5b)
- **Utility dip and recovery**: PMC shows temporary utility loss at the point of distribution collapse but recovers afterwards
- **Model scale matters**: For Gemma-3-12b-it, DPO/NPO scalability is limited due to dependence on reference model (memory cost)

## Important References

- [[Negative Preference Optimization From Catastrophic Collapse to Effective Unlearning]] -- NPO is a primary baseline; PMC addresses NPO's residual failure modes
- Shumailov et al. (2023, 2024) -- foundational work on model collapse in iterative retraining
- Ferbach et al. (2024) -- curated self-generated data with preference models avoids collapse

## Atomic Notes

- [[Partial Model Collapse]]
- [[iterative relearning and information loss]]
- [[target-dependent unlearning failure modes]]
- [[Bradley-Terry preference model for unlearning]]
- [[sampling and prefilling attacks on unlearned models]]

---
#source/paper
