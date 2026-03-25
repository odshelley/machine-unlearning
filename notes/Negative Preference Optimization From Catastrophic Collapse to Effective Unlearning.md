---
aliases:
  - ZHANG2024NPO
  - NPO
author:
  - "[[Ruiqi Zhang]]"
  - "[[Licong Lin]]"
  - "[[Yu Bai]]"
  - "[[Song Mei]]"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[machine-unlearning]]"
project: []
publishedIn: "[[arXiv preprint]]"
year: 2024
citeKey: ZHANG2024NPO
url: https://arxiv.org/abs/2404.05868
semantic_scholar_id: "6dc1bb04eb0df303b1820ff1de15ab78f554cfff"
citation_count: 360
influential_citation_count: 78
tldr: "Proposes Negative Preference Optimization (NPO), a DPO-inspired unlearning loss that replaces gradient ascent for LLM unlearning. Proves theoretically that GA diverges linearly (causing catastrophic collapse) while NPO diverges only logarithmically, providing exponentially slower progression toward collapse."
Created: "[[25-03-2026]]"
---
> [!abstract]-
> Large Language Models (LLMs) often memorize sensitive, private, or copyrighted data during pre-training. LLM unlearning aims to eliminate the influence of undesirable data from the pre-trained model while preserving the model's utilities on other tasks. Several practical methods have recently been proposed for LLM unlearning, mostly based on gradient ascent (GA) on the loss of undesirable data. However, on certain unlearning tasks, these methods either fail to effectively unlearn the target data or suffer from catastrophic collapse -- a drastic degradation of the model's utilities. In this paper, we propose Negative Preference Optimization (NPO), a simple alignment-inspired method that could efficiently and effectively unlearn a target dataset. We theoretically show that the progression toward catastrophic collapse by minimizing the NPO loss is exponentially slower than GA. Through experiments on synthetic data and the benchmark TOFU dataset, we demonstrate that NPO-based methods achieve a better balance between unlearning the undesirable data and maintaining the model's utilities. We also observe that NPO-based methods generate more sensible outputs than GA-based methods, whose outputs are often gibberish. Remarkably, on TOFU, NPO-based methods are the first to achieve reasonable unlearning results in forgetting 50% (or more) of the training data, whereas existing methods already struggle with forgetting 10% of training data.

## Summary

This paper identifies **catastrophic collapse** as a central failure mode of gradient ascent (GA)-based machine unlearning for LLMs, provides the first formal theoretical analysis of *why* it occurs, and proposes Negative Preference Optimization (NPO) as a principled fix.

**The core problem**: GA-based unlearning maximizes the prediction loss on the forget set to "reverse" the original training. The GA loss $\mathcal{L}_{\text{GA}}(\theta) = \mathbb{E}_{\mathcal{D}_{\text{FG}}}[\log(\pi_\theta(y|x))]$ is unbounded from below (as the negation of cross-entropy). This means the gradient has constant scale regardless of how much the model has already diverged from the original, causing **linear divergence** in parameter space. The model quickly overshoots: model utility drops to zero, KL divergence explodes, and outputs become gibberish -- all within a few gradient steps.

**NPO solution**: Inspired by Direct Preference Optimization (DPO), NPO treats unlearning as preference optimization with only negative examples (no positive/preferred responses needed). The NPO loss is:

$$\mathcal{L}_{\text{NPO},\beta}(\theta) = \frac{2}{\beta}\mathbb{E}_{\mathcal{D}_{\text{FG}}}\left[\log\sigma\left(-\beta\log\frac{\pi_\theta(y|x)}{\pi_{\text{ref}}(y|x)}\right)\right]$$

This loss is **lower-bounded** for any finite $\beta > 0$, preventing unbounded divergence. The gradient includes an adaptive weight $W_\theta(x,y) = 2\pi_\theta^\beta / [\pi_\theta^\beta + \pi_{\text{ref}}^\beta]$ that vanishes for already-unlearned samples ($\pi_\theta \ll \pi_{\text{ref}}$), naturally stopping optimization on forgotten data.

**Theoretical result (Theorem 2)**: In a logistic regression setting, GA diverges linearly: $\|\theta_{\text{GA}}^{(t)} - \theta_{\text{init}}\| \in [C_1 t, C_2 t]$, while NPO diverges logarithmically: $\|\theta_{\text{NPO}}^{(t)} - \theta_{\text{init}}\| \in [C_1 \log(t+1), C_2 \log(t+1)]$. This is an **exponential** difference in divergence speed.

## Key Contributions

- **Formal identification of catastrophic collapse**: First paper to rigorously define and theoretically analyze why GA-based unlearning causes model collapse -- the divergent nature of the GA loss (unbounded from below) drives linear parameter divergence
- **NPO loss function**: A drop-in replacement for GA that is lower-bounded and uses adaptive weighting to slow divergence on already-unlearned samples
- **Theorem 2 (linear vs. logarithmic divergence)**: Proves GA diverges linearly while NPO diverges logarithmically in the logistic regression setting
- **TOFU SOTA**: First method to achieve meaningful unlearning for forgetting 50-90% of training data, where all GA-based baselines fail even at 10%
- **Gibberish prevention**: NPO produces fluent, coherent outputs while GA produces "narr narr narr..." gibberish after collapse

## Methodology

- **Synthetic experiments**: Binary classification with Gaussian-logistic models, random feature model with 128-dimensional features, comparing Pareto frontiers of forget distance vs. retain distance
- **TOFU benchmark**: Llama-2-7B-chat on the Task of Fictitious Unlearning dataset (200 fictional author biographies), evaluating Forget01/05/10/20/30/50 splits
- **Metrics**: Forget Quality (KS test p-value > 0.05 = meaningful forgetting), Model Utility (general knowledge + retain set performance), Forget KL, Retain Distance
- **Baselines**: GA, GA+RT, GA+KL, IDK+RT, DPO, DPO+RT, DPO+KL, KTO, KTO+RT

## Key Findings

- **GA collapse is fast and unavoidable**: On TOFU Forget01, GA and GA+RT peak at gradient step 6 then collapse; on Forget05/10, forget quality never exceeds 0.05 before collapse
- **NPO+RT is the only method that works at scale**: Sole method achieving forget quality > 0.05 on Forget10, Forget20, Forget30; achieves > 0.55 forget quality on Forget50 and Forget90
- **Moderate Forget KL is preferable**: GA induces explosively large Forget KL; NPO stabilizes at moderate levels. A larger Forget KL is *not* better -- moderate KL ensures fluent outputs with incorrect content
- **Retain loss improves both utility AND forget quality**: Adding retain loss to NPO increases forget quality (from 0 to 2 weight) by preserving answer templates while replacing specific facts
- **GA outputs are gibberish**: After collapse, GA models output repeated tokens ("narr narr narr...") on ALL queries including retain set and real-world questions
- **NPO outputs are sensible**: NPO+RT generates incorrect but fluent answers for forget set, correct answers for retain/real-world

## Important References

- [[Direct preference optimization]] -- NPO derives from DPO by dropping the positive (winning) response term
- [[A Survey of Machine Unlearning]] -- provides the broader context and taxonomy
- TOFU benchmark (Maini et al., 2024) -- primary evaluation benchmark

## Atomic Notes

- [[catastrophic collapse in gradient ascent unlearning]]
- [[Negative Preference Optimization]]
- [[adaptive smoothing weight in NPO]]
- [[forget quality vs model utility tradeoff]]

---
#source/paper
