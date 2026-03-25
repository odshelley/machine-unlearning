---
aliases:
  - "gradient residual norm"
  - "removal error"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[approximation error]]"
Created: "[[22-03-2026]]"
---
The gradient residual is the norm of the gradient of the loss function evaluated at the approximately unlearned model parameters $w^-$ on the remaining dataset $D'$: $\|\nabla L(w^-; D')\|_2$. It is the primary measure of approximation quality for Newton-step-based certified removal mechanisms. A zero gradient residual means $w^-$ is exactly the minimizer of $L(\cdot; D')$, i.e., the unlearning is exact.

The gradient residual controls the certified removal guarantee: given a loss perturbation vector $b \sim N(0, \sigma I)^d$ and a removal mechanism producing $w^-$ with $\|\nabla L(w^-; D')\|_2 \leq \varepsilon'$, the mechanism achieves $(\varepsilon, \delta)$-certified removal with $\delta = 1.5 \cdot \exp(-c^2/2)$ when $b \sim N(0, c\varepsilon'/\varepsilon)^d$.

## Key Details
- **Worst-case bound** (Theorem 1, Guo et al.): $\|\nabla L(w^-; D')\|_2 \leq 4\gamma C^2/(\lambda^2(n-1))$
- **Data-dependent bound** (Corollary 1): $\|\nabla L(w^-; D')\|_2 \leq \gamma\|X^-\|_2 \cdot \|H^{-1}\Delta\|_2 \cdot \|X^-H^{-1}\Delta\|_2$ — orders of magnitude tighter
- **Multiple removals**: Scales linearly ($T \cdot \varepsilon'$) for sequential single removals, quadratically for batch
- **Removal budget**: Total $\beta = \sum$ gradient residuals; if $\beta > \sigma\varepsilon/c$, must retrain from scratch
- **For least squares**: Gradient residual is exactly zero (Newton step is exact)
- **For logistic regression**: Bounded by $O(1/\lambda^2 n)$ with Lipschitz constant $\gamma = 1/4$

---
#concept
