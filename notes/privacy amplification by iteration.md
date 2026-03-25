---
aliases:
  - "PABI"
  - "metric-aware privacy amplification"
hasTopic:
  - "[[machine-unlearning]]"
  - "[[differential privacy]]"
isA:
  - "[[privacy amplification]]"
Created: "[[22-03-2026]]"
---
Privacy amplification by iteration (PABI) is a technique showing that iterative noisy algorithms become more private as they run longer, because each contractive noisy iteration brings the process closer to its stationary distribution, amplifying the privacy guarantee beyond what composition theorems yield.

The key result (Feldman, Mironov, Talwar & Thakurta, 2018; refined by Altschuler & Talwar, 2022) states: for two contractive noisy iteration processes $X_K$ and $X_K'$ with $c$-contractive updates, Gaussian noise $\zeta_k \sim N(0, \sigma^2 I_d)$, and initial $W_\infty$ distance $Z$, the Rényi divergence satisfies $D_\alpha(X_K \| X_K') \leq \alpha Z^2/(2\sigma^2) \cdot c^{2K}$ when $c < 1$.

## Key Details
- **Contractive Noisy Iteration (c-CNI)**: $X_{k+1} = \psi_{k+1}(X_k) + W_{k+1}$ where $\psi_k$ is $c$-Lipschitz and $W_k \sim \zeta_k$
- **Strong convexity ($c < 1$)**: Exponential decay $c^{2K}$ in Rényi divergence
- **Convexity ($c = 1$)**: Linear decay $1/K$ in Rényi divergence
- **Metric-aware**: Uses $W_\infty$ distance as the initial divergence measure, not total variation or KL
- **Connection to mixing time**: Closely related to convergence analysis of Langevin Monte Carlo
- Critical for machine unlearning: converts geometric proximity of adjacent processes into Rényi privacy loss

---
#concept
