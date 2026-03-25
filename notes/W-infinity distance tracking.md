---
aliases:
  - "W∞ distance tracking"
  - "infinite Wasserstein distance tracking"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[optimal transport]]"
Created: "[[22-03-2026]]"
---
W∞ distance tracking is a technique for bounding the initial distance between adjacent PNSGD learning processes, which is crucial for establishing tight certified unlearning guarantees. The $W_\infty$ (infinite Wasserstein) distance between distributions $\mu$ and $\nu$ is defined as $W_\infty(\mu,\nu) = \inf_{\gamma\in\Gamma(\mu,\nu)} \text{ess sup}_{(x,y)\sim\gamma} \|x-y\|$.

The key result is that for adjacent datasets $D$, $D'$ differing in one point belonging to mini-batch $B^{j_0}$, the $W_\infty$ distance between their stationary distributions satisfies: $W_\infty(\nu_{D|B}, \nu_{D'|B}) \leq \min(2\eta M/(b(1-c^{n/b})), 2R)$, where $c = 1-\eta m$, $M$ is the gradient difference bound, and $b$ is the mini-batch size.

## Key Details
- **Naive bound**: $W_\infty \leq 2R$ (projection set diameter) — vacuous for unlearning
- **Tight bound**: $Z_B = O(\eta M/b)$ when $c^{n/b}$ is small — dramatically tighter
- **Per-iteration tracking**: Within each epoch, only the mini-batch containing the differing point causes divergence of $2\eta M/b$
- **Cross-epoch contraction**: The gradient map contracts by factor $c = 1-\eta m$ each iteration under strong convexity
- **Sequential unlearning**: $W_\infty$ is a metric, so triangle inequality gives linear accumulation across multiple unlearning requests
- Converts to Rényi divergence bounds via privacy amplification by iteration (Lemma 2.6)

---
#concept
