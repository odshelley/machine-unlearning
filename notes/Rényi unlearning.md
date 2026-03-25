---
aliases:
  - "Rényi Unlearning"
  - "(α,ε)-RU"
  - "Rényi difference unlearning"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[approximate unlearning]]"
Created: "[[22-03-2026]]"
---
Rényi unlearning is a formal definition of approximate machine unlearning that uses Rényi divergence to measure the statistical indistinguishability between the unlearned model and a model retrained from scratch. It provides a natural bridge between differential privacy and certified unlearning.

Given a randomized learning algorithm $M$ and unlearning algorithm $U$, the pair $(M, U)$ achieves $(\alpha, \varepsilon)$-Rényi Unlearning if for any $\alpha > 1$ and any adjacent datasets $D, D'$, the $\alpha$ Rényi difference $d_\alpha(\rho, \nu') \leq \varepsilon$, where $U(M(D), D') \sim \rho$ and $M(D') \sim \nu'$. The Rényi difference is defined as $d_\alpha(\nu, \nu') = \max(D_\alpha(\nu||\nu'), D_\alpha(\nu'||\nu))$, where $D_\alpha$ is the $\alpha$-Rényi divergence.

## Key Details
- **Rényi divergence**: $D_\alpha(\nu||\nu') = \frac{1}{\alpha-1} \log \mathbb{E}_{x\sim\nu'}\left[\left(\frac{\nu(x)}{\nu'(x)}\right)^\alpha\right]$
- **Rényi difference**: $d_\alpha(\nu, \nu') = \max(D_\alpha(\nu||\nu'), D_\alpha(\nu'||\nu))$ — symmetrized version
- **Conversion to $(\varepsilon,\delta)$-DP**: Standard RDP-to-DP conversion applies, giving $(\varepsilon,\delta)$-unlearning
- **Weak triangle inequality**: $d_\alpha(P,R) \leq \frac{\alpha-1/2}{\alpha-1} \cdot (d_{2\alpha}(P,Q) + d_{2\alpha}(Q,R))$ — doubles the order $\alpha$ each application
- **Advantage over $(\varepsilon,\delta)$**: Tighter composition, more natural for iterative algorithms
- Adjacent datasets $D, D'$ differ by replacing (not just removing) one data point

---
#concept
