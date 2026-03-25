---
aliases:
  - W-infinity distance tracking
  - infinite Wasserstein distance tracking
Created: "[[22-03-2026]]"
---
A theoretical technique introduced in [[Certified Machine Unlearning via Noisy Stochastic Gradient Descent|CHIEN2024]] for establishing tight certified [[machine-unlearning|unlearning]] guarantees. The key idea is to track the infinite Wasserstein distance ($W_\infty$) between the distributions of two [[PNSGD for certified unlearning|PNSGD]] processes running on adjacent datasets (differing in one data point) as they evolve over training iterations.

The $W_\infty$ distance between distributions $\mu$ and $\nu$ on $(\mathbb{R}^d, \| \cdot \|)$ is defined as:

$$W_\infty(\mu, \nu) = \inf_{\gamma \in \Gamma(\mu, \nu)} \text{ess sup}_{(x,y) \sim \gamma} \|x - y\|$$

where $\Gamma(\mu, \nu)$ is the set of all couplings. This is a true metric (satisfying the standard triangle inequality), unlike Renyi divergence which only satisfies a weak triangle inequality that doubles the divergence order $\alpha$.

The central result (Lemma 3.3 in CHIEN2024) bounds the $W_\infty$ distance between adjacent PNSGD learning processes for a fixed mini-batch sequence $B$:

$$W_\infty(\nu_{T|B}^0, \nu_{T|B}^{0,\prime}) \leq \min\left(\frac{1 - c^{Tn/b}}{1 - c^{n/b}} \cdot c^{n/b - j_0 - 1} \cdot \frac{2\eta M}{b}, 2R\right)$$

where $c = 1 - \eta m$ is the contraction rate, $M$ is the Lipschitz constant, $b$ is the mini-batch size, and $j_0$ identifies which mini-batch contains the differing data point. This is substantially tighter than the naive bound of $2R$ (the projection set diameter) used in prior work.

The tighter $W_\infty$ bound has two critical consequences:

1. **Better single-request unlearning**: Through [[privacy amplification by iteration]] (Lemma 2.6), a tighter $Z_B$ leads to exponentially smaller Renyi divergence bounds, making the unlearning guarantee non-vacuous.

2. **Better sequential unlearning**: Because $W_\infty$ satisfies the standard triangle inequality, the bound for $s$ sequential unlearning requests grows as $Z_B^{(s+1)} = \min(c^{K_s n/b} \cdot Z_B^{(s)} + Z_B, 2R)$, which is linear in the number of requests. This contrasts with Langevin-dynamics-based analyses that use the weak triangle inequality of Renyi divergence, doubling the order $\alpha$ at each step and leading to exponential degradation.

This technique is also noted to be of independent interest for tightening differential privacy guarantees of PNSGD more broadly.

---
#concept
