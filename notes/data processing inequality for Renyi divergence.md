---
aliases:
  - "DPI for Renyi divergence"
  - "Renyi data processing inequality"
hasTopic:
  - "[[information theory]]"
  - "[[differential privacy]]"
isA:
  - "[[data processing inequality]]"
Created: "[[22-03-2026]]"
---
The data processing inequality (DPI) for [[Renyi divergence]] states that processing data through a Markov kernel (channel) can never increase the Renyi divergence between distributions. This is the fundamental monotonicity property that enables privacy amplification arguments in [[certified approximate unlearning]] and differential privacy.

## Formal Statement

**Theorem 1 (Van Erven & Harremos, 2014, for simple orders):** For any simple order $\alpha$ (i.e., $\alpha > 0$, $\alpha \neq 1$) and any sub-sigma-algebra $\mathcal{G} \subset \mathcal{F}$:

$$D_\alpha(P|_\mathcal{G} \| Q|_\mathcal{G}) \leq D_\alpha(P \| Q)$$

**Theorem 9 (Van Erven & Harremos, 2014, for all orders):** For any order $\alpha \in [0, \infty]$ and any sub-sigma-algebra $\mathcal{G} \subset \mathcal{F}$:

$$D_\alpha(P|_\mathcal{G} \| Q|_\mathcal{G}) \leq D_\alpha(P \| Q)$$

Equivalently, if $X \to Y$ is a Markov chain with transition probabilities $A(Y|X)$, then:

$$D_\alpha(P_Y \| Q_Y) \leq D_\alpha(P_X \| Q_X)$$

for all $\alpha \in [0, \infty]$.

## Proof Sketch

The proof for simple orders (Theorem 1 in [[Renyi Divergence and Kullback-Leibler Divergence|VANERVEN2014]]) follows from the interpretation of conditioning on $\mathcal{G}$ as coarsening the partition of the sample space, together with Proposition 1 (relating conditional densities to conditional expectations). The key steps are:

1. For $\alpha > 1$, by Jensen's inequality applied to the conditional expectation: $\frac{1}{\alpha-1} \ln\left(\int \left(\frac{d\tilde{P}}{dQ}\right)^\alpha dQ\right) \geq \frac{1}{\alpha-1} \ln\left(\int \left(\mathbb{E}\left[\frac{d\tilde{P}}{dQ} \mid \mathcal{G}\right]\right)^\alpha dQ\right)$, using the convexity of $x \mapsto x^\alpha$.

2. The extension to all orders $\alpha \in [0, \infty]$ (Theorem 9) uses the monotonicity of $D_\alpha$ in $\alpha$ (Theorem 3), continuity at the extended orders, and the fact that the DPI holds for all simple orders.

The name "data processing inequality" comes from the information-theoretic interpretation: if $Y = f(X)$ is any deterministic or randomized function of $X$, then $Y$ carries at most as much information about the distinction between $P$ and $Q$ as $X$ does. "Processing" the data can only destroy information.

## Role in Koloskova et al. (2025)

In [[Certified Unlearning for Neural Networks|KOLOSKOVA2025]], the DPI for Renyi divergence is used in the gradient clipping analysis (Lemma A.7 and surrounding arguments):

1. **Noise addition step:** When Gaussian noise $Z_t$ is added to the clipped gradient, the resulting model distribution at step $t+1$ satisfies $D_\alpha(\mu_{t+1} \| \mu'_{t+1}) \leq D_\alpha(\mu_t K_t \| \mu'_t K_t)$, where $K_t$ is the Gaussian noise kernel. The DPI ensures this does not increase divergence.

2. **Projection step:** When model parameters are projected onto a convex set $W$ (e.g., via model clipping), this is a deterministic post-processing step. By the DPI, $D_\alpha(\Pi_W(\mu) \| \Pi_W(\mu')) \leq D_\alpha(\mu \| \mu')$, so projection cannot increase divergence.

3. **Composition across iterations:** The DPI is applied iteratively across $T$ SGD steps, combined with the shift-reduction lemma that controls how much the gradient clipping or model clipping reduces the divergence at each step.

The DPI for Renyi divergence is also the foundation of Renyi differential privacy (RDP): any post-processing of an $(\alpha, \epsilon)$-RDP mechanism preserves the $(\alpha, \epsilon)$-RDP guarantee, which follows directly from the DPI.

## Relation to DPI for Other Divergences

The data processing inequality holds for all f-divergences (including KL divergence, total variation, chi-squared divergence, and [[hockey-stick divergence]]). For hockey-stick divergence, a stronger "contraction" version is available: the [[E-gamma divergence contraction]] coefficient gives a multiplicative bound on how much $E_\gamma$ can decrease under a kernel, which is strictly less than 1 for bounded-domain Gaussian kernels.

---
#concept
