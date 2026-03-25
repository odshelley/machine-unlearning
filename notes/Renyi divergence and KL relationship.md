---
aliases:
  - "Renyi divergence order 1"
  - "D_1 equals KL divergence"
  - "limit of Renyi divergence as alpha approaches 1"
hasTopic:
  - "[[information theory]]"
isA:
  - "[[divergence relationship]]"
Created: "[[22-03-2026]]"
---
The Kullback-Leibler (KL) divergence is the [[Renyi divergence]] of order $\alpha = 1$. This relationship, established rigorously in [[Renyi Divergence and Kullback-Leibler Divergence|VANERVEN2014]] (Theorem 5), is the bridge that connects Renyi differential privacy (RDP) guarantees to standard $(\epsilon, \delta)$-DP and $(\epsilon, \delta)$-unlearning guarantees.

## Formal Statement

**Theorem 5 (Van Erven & Harremos, 2014):** Let $P$ and $Q$ be probability distributions on $(X, F)$. Then:

$$D_1(P \| Q) = D(P \| Q) = \int p \ln\left(\frac{p}{q}\right) d\mu$$

where $D(P \| Q)$ is the Kullback-Leibler divergence. Moreover, if $D(P \| Q) = \infty$, or there exists $\beta > 1$ such that $D_\beta(P \| Q) < \infty$, then:

$$\lim_{\alpha \to 1} D_\alpha(P \| Q) = D(P \| Q)$$

The limit is taken from both sides: both $\lim_{\alpha \to 1^-}$ and $\lim_{\alpha \to 1^+}$ converge to $D(P \| Q)$ under the stated conditions.

## Intuition

For simple orders $\alpha \neq 1$, the Renyi divergence is:

$$D_\alpha(P \| Q) = \frac{1}{\alpha - 1} \ln\left(\int p^\alpha q^{1-\alpha} d\mu\right)$$

As $\alpha \to 1$, both the numerator $\ln\left(\int p^\alpha q^{1-\alpha} d\mu\right) \to 0$ and the denominator $(\alpha - 1) \to 0$. By L'Hopital's rule (or a direct dominated convergence argument as in the proof), this ratio converges to $\int p \ln\left(\frac{p}{q}\right) d\mu$, which is exactly the KL divergence.

For Gaussians with equal variance $\sigma^2$, this is particularly transparent:
- $D_\alpha(\mathcal{N}(\mu_0, \sigma^2) \| \mathcal{N}(\mu_1, \sigma^2)) = \frac{\alpha (\mu_1 - \mu_0)^2}{2\sigma^2}$ for all $\alpha$
- $D_1(\mathcal{N}(\mu_0, \sigma^2) \| \mathcal{N}(\mu_1, \sigma^2)) = \frac{(\mu_1 - \mu_0)^2}{2\sigma^2} = D_{KL}$

## Monotonicity Context

Since Renyi divergence is nondecreasing in $\alpha$ (Theorem 3 in Van Erven & Harremos), and $D_1$ is the KL divergence, we have the chain of inequalities:

$$D_0(P \| Q) \leq D_{1/2}(P \| Q) \leq D_1(P \| Q) = D_{KL}(P \| Q) \leq D_2(P \| Q) \leq \ldots \leq D_\infty(P \| Q)$$

This means any bound on $D_\alpha$ for $\alpha > 1$ automatically provides an upper bound on the KL divergence, and by Pinsker's inequality, on total variation distance.

## Role in Machine Unlearning

This relationship is critical for converting Renyi divergence bounds to practical unlearning guarantees:

1. **RDP-to-DP conversion:** If a mechanism satisfies $(\alpha, \epsilon)$-RDP (i.e., $D_\alpha(M(x) \| M(x')) \leq \epsilon$), then it satisfies $(\epsilon + \ln(1/\delta)/(\alpha-1), \delta)$-DP for any $\delta > 0$. This conversion relies on the ordering $D_1 \leq D_\alpha$ combined with tail probability bounds.

2. **In Koloskova et al. (2025):** The gradient clipping analysis produces bounds on Renyi divergence $D_\alpha$ between adjacent model distributions. These are converted to $(\epsilon, \delta)$-unlearning guarantees via the standard RDP-to-DP conversion, which fundamentally relies on the relationship between $D_\alpha$ and $D_1 = D_{KL}$.

3. **In Chien et al. (2024):** The [[Renyi unlearning definition]] directly uses $D_\alpha$, and the practical interpretation of the guarantee comes through conversion to $(\epsilon, \delta)$ form using this relationship.

---
#concept
