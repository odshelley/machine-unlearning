---
aliases:
  - "co-divide"
  - "GMM-based sample division"
isA:
  - "[[noisy label learning]]"
Created: "[[25-03-2026]]"
---

Co-divide is a technique for separating clean and noisy samples in a training dataset by fitting a two-component Gaussian Mixture Model (GMM) to the per-sample loss distribution. The key observation is that deep networks learn clean samples faster than noisy ones, so clean samples accumulate lower loss values over training epochs.

In [[DivideMix Learning with Noisy Labels as Semi-supervised Learning|DivideMix]], two networks are trained simultaneously, and each network's GMM is used to divide data for the *other* network. This cross-network division avoids confirmation bias: if a single network both divides and trains on its own division, noisy samples that happen to have low loss (due to memorization) would remain in the clean set indefinitely. By using two diverged networks with different random initializations, mini-batch orderings, and training targets, each network filters different types of errors.

## Algorithm

1. After each epoch, compute per-sample losses $\ell_i$ for all training samples
2. Fit a 2-component GMM to the loss distribution $\ell$
3. For each sample, compute clean probability $w_i = p(g | \ell_i)$ where $g$ is the Gaussian component with smaller mean
4. Divide: samples with $w_i \geq \tau$ form the labeled (clean) set; the rest form the unlabeled (noisy) set
5. Use network A's division to train network B, and vice versa

## Key Properties

- GMM is more flexible than Beta Mixture Model (BMM) for asymmetric noise distributions
- Confidence penalty (negative entropy) during warm-up prevents premature overconfident predictions that would collapse the bimodal loss distribution
- The threshold $\tau$ controls the clean/noisy boundary; higher $\tau$ means stricter filtering

---
#method
