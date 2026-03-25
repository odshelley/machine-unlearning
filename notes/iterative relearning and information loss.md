---
aliases:
  - model collapse in iterative retraining
  - self-consuming generative models
  - information loss in iterative relearning
hasTopic:
  - "[[machine-unlearning]]"
  - "[[generative models]]"
isA:
  - "[[phenomenon]]"
Created: "[[25-03-2026]]"
---

**Iterative relearning** refers to sequentially fine-tuning generative models on data sampled from their own output distribution. This process causes **model collapse** -- a progressive loss of information where the model's output distribution variance vanishes over time.

## Mechanism

Given an initial model $f^{(0)}$ fitted on dataset $D^{(0)}$, iterative relearning generates training data $\{x_i \mid x_i \sim f^{(t)}\}_{i=1}^n$ to produce $f^{(t+1)}$. As $t \to \infty$:

$$\text{Var}_{y \sim f^{(t)}}[y] \xrightarrow{t \to \infty} 0$$

The main reason is **statistical approximation errors** in maximum likelihood estimation. With finite samples, each iteration introduces small estimation errors that accumulate. The iterative process describes an **absorbing Markov chain** that converges to a state where all probability mass concentrates on a single mode (Shumailov et al. 2023, 2024).

## Categorical Case (Lemma 1, Scholten et al. 2025)

For categorical distributions, iteratively relearning $\pi_t$ on target data $\mathcal{D}_C$ augmented with self-generated samples causes information loss for all non-target categories:

$$\pi_t(i) \xrightarrow{t \to \infty} 0 \quad \text{for all non-target categories } i$$

The probability mass of non-target categories is redistributed to target categories, resulting in "partial" collapse.

## Connection to Unlearning

- **Uncontrolled collapse** (the "bug"): GA-based methods inadvertently cause collapse across ALL model capabilities, destroying utility ([[catastrophic collapse in gradient ascent unlearning]])
- **Controlled collapse** (the "feature"): [[Partial Model Collapse]] deliberately triggers collapse only on forget queries while anchoring retain queries, achieving selective information removal

## Key References

- Shumailov et al. (2023) "The curse of recursion" -- first identified model collapse in self-consuming generative models
- Shumailov et al. (2024, Nature) -- showed AI models collapse when trained on recursively generated data
- Dohmatob et al. (2024) -- derived conditions under which collapse occurs
- Bertrand et al. (2024) -- showed mixing synthetic with original data prevents collapse

---
#concept
