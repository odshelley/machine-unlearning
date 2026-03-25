---
aliases:
  - Renyi Unlearning
  - (alpha, epsilon)-RU
Created: "[[22-03-2026]]"
---
A formal definition of approximate [[machine-unlearning]] based on Renyi divergence, introduced in [[Certified Machine Unlearning via Noisy Stochastic Gradient Descent|CHIEN2024]] as an alternative to the standard $(\epsilon, \delta)$-unlearning definition.

**Definition (Renyi Unlearning)**: Consider a randomized learning algorithm $M$ and a randomized unlearning algorithm $U$. We say $(M, U)$ achieves $(\alpha, \epsilon)$-RU if for any $\alpha > 1$ and any adjacent datasets $D, D'$ (differing in one data point), the $\alpha$ Renyi difference satisfies:

$$d_\alpha(\rho, \nu') \leq \epsilon$$

where $U(M(D), D') \sim \rho$ and $M(D') \sim \nu'$. The $\alpha$ Renyi difference is defined as:

$$d_\alpha(\nu, \nu') = \max(D_\alpha(\nu \| \nu'), D_\alpha(\nu' \| \nu))$$

where $D_\alpha$ is the $\alpha$ [[Renyi divergence]]: $D_\alpha(\nu \| \nu') = \frac{1}{\alpha - 1} \log(\mathbb{E}_{x \sim \nu'}\left[\left(\frac{\nu(x)}{\nu'(x)}\right)^\alpha\right])$. See [[Renyi Differential Privacy|MIRONOV2017]] for the original RDP definition and properties.

This definition relates to standard $(\epsilon, \delta)$-unlearning via the [[RDP to epsilon-delta DP conversion]] lemma (Proposition 3 in MIRONOV2017), making it interchangeable with the definition used in [[Towards Certified Unlearning for Deep Neural Networks|ZHANGB2024]] and other works. The Renyi divergence formulation is particularly natural for the PNSGD-based analysis because the [[privacy amplification by iteration]] framework (Lemma 2.6) directly produces Renyi divergence bounds from [[W-infinity distance tracking for unlearning|W-infinity distance]] bounds.

A key advantage of working with Renyi divergence is that it provides tighter composition guarantees for sequential operations compared to $(\epsilon, \delta)$-DP composition. However, a disadvantage is that its weak triangle inequality (which doubles the order $\alpha$) can lead to degraded bounds for [[sequential certified unlearning]], motivating the W-infinity-based analysis in CHIEN2024.

---
#concept
