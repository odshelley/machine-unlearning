---
aliases:
  - "E-divergence"
  - "epsilon-hockey-stick divergence"
hasTopic:
  - "[[machine-unlearning]]"
  - "[[differential privacy]]"
  - "[[information theory]]"
isA:
  - "[[statistical divergence]]"
Created: "[[22-03-2026]]"
---
The hockey-stick divergence (also called E-divergence or $\epsilon$-hockey-stick divergence) is a statistical divergence measure between probability distributions that plays a central role in the analysis of differential privacy and [[certified approximate unlearning]]. For $\epsilon \geq 0$ and two probability measures $\mu$ and $\nu$ defined over $\mathbb{R}^d$, the hockey-stick divergence is defined as:

$$E_\epsilon(\mu \| \nu) := \int_{\mathbb{R}^d} [d\mu - e^\epsilon \cdot d\nu]_+$$

where $[x]_+ := \max\{0, x\}$. Equivalently, it can be expressed as: $E_\epsilon(\mu \| \nu) = \sup_{\text{measurable sets } A} (\mu(A) - e^\epsilon \cdot \nu(A))$.

The hockey-stick divergence directly characterizes $(\epsilon, \delta)$-differential privacy (and by extension, $(\epsilon, \delta)$-unlearning): a mechanism $M$ satisfies $(\epsilon, \delta)$-DP if and only if $E_\epsilon(M(x) \| M(x')) \leq \delta$ for all neighboring inputs $x, x'$. This makes it a natural tool for proving unlearning guarantees, as controlling $E_\epsilon$ directly translates to bounding the $\delta$ parameter.

In [[Certified Unlearning for Neural Networks]], the hockey-stick divergence is used to analyze the [[model clipping for unlearning]] algorithm. The proof of Theorem 4.2 tracks how $E_\epsilon$ between the unlearned model distribution and the reference (retrain) distribution contracts across iterations of the clipping-plus-noise Markov kernel. A key property exploited is the data processing inequality for hockey-stick divergence: $E_\epsilon(\mu K \| \nu K) \leq E_\epsilon(\mu \| \nu) \cdot \sup_{x_1,x_2} E_\epsilon(K(x_1) \| K(x_2))$, which enables recursive bounding of the divergence across $T$ iterations.

## Key Details

- At $\epsilon = 0$, $E_0(\mu \| \nu)$ reduces to the total variation distance: $\text{TV}(\mu, \nu) = \frac{1}{2} \int |d\mu - d\nu|$.
- The hockey-stick divergence is related to [[Renyi divergence]] through conversion lemmas (e.g., Balle et al., 2020), allowing proofs that work with Renyi divergence to be converted to $(\epsilon, \delta)$-guarantees. The [[RDP to epsilon-delta DP conversion]] from [[Renyi Differential Privacy|MIRONOV2017]] provides the standard bridge.
- Directly characterizes [[epsilon-delta differential privacy]]: a mechanism $M$ is $(\epsilon, \delta)$-DP iff $E_\epsilon(M(x) \| M(x')) \leq \delta$ for all neighboring $x, x'$ (see [[The Algorithmic Foundations of Differential Privacy|DWORK2014]], Remark 3.2).
- For Gaussian distributions $\mathcal{N}(\mu_1, \sigma^2 I)$ and $\mathcal{N}(\mu_2, \sigma^2 I)$, the hockey-stick divergence has an explicit expression involving the Q-function (Gaussian tail probability): $E_\epsilon = Q(\epsilon\sigma/\|\mu_1 - \mu_2\| - \|\mu_1 - \mu_2\|/(2\sigma)) - e^\epsilon \cdot Q(\epsilon\sigma/\|\mu_1 - \mu_2\| + \|\mu_1 - \mu_2\|/(2\sigma))$. See [[hockey-stick divergence for Gaussians]] for the full derivation.
- A simpler upper bound (Lemma A.4 in Koloskova et al.): $E_\epsilon(\mathcal{N}(\mu_1, \sigma^2 I) \| \mathcal{N}(\mu_2, \sigma^2 I)) \leq 1.25 \cdot \exp(-\sigma^2 \epsilon^2 / (2 \|\mu_1 - \mu_2\|^2))$.

## Contraction Under Markov Kernels

The hockey-stick divergence satisfies a strong data processing inequality with an explicit [[contraction coefficient]]. For any Markov operator $K$, the standard data processing inequality gives $D_{e^\epsilon}(\mu K \| \nu K) \leq D_{e^\epsilon}(\mu \| \nu)$. Balle et al. (2019) in [[Privacy Amplification by Mixing and Diffusion Mechanisms]] sharpen this to a *multiplicative* contraction:

$$D_{e^\epsilon}(\mu K \| \nu K) \leq \alpha_\epsilon(K) \cdot D_{e^\epsilon}(\mu \| \nu)$$

where $\alpha_\epsilon(K) = \sup_{x_1, x_2} D_{e^\epsilon}(K(x_1) \| K(x_2))$ is the [[contraction coefficient]] (equivalently, the $(\gamma, \epsilon)$-Dobrushin coefficient with $\gamma = \alpha_\epsilon(K)$). When $\alpha_\epsilon(K) < 1$, each application of $K$ strictly reduces the hockey-stick divergence.

The hockey-stick divergence belongs to the family of Csiszar $f$-divergences with the choice $\phi(u) = [u - e^\epsilon]_+$. All Csiszar divergences satisfy joint convexity: $D((1-\gamma)\mu_1 + \gamma\mu_2 \| (1-\gamma)\nu_1 + \gamma\nu_2) \leq (1-\gamma)D(\mu_1 \| \nu_1) + \gamma D(\mu_2 \| \nu_2)$, and the standard data processing inequality $D(\mu K \| \nu K) \leq D(\mu \| \nu)$. The $\epsilon \mapsto D_{e^\epsilon}$ map is monotonically decreasing, and $D_1 = \text{TV}$ (total variation).

[[Contraction of E-gamma Divergence and Its Applications to Privacy|ASOODEH2020]] proved that the contraction coefficient $\eta_\gamma(K) = \sup_{x_1, x_2} E_\gamma(K(\cdot|x_1) \| K(\cdot|x_2))$ (generalizing Dobrushin's formula). For bounded-domain Gaussian kernels, this yields the explicit [[E-gamma divergence contraction]] coefficient $\theta_\gamma(\text{dia}(D)/\sigma)$, which is strictly less than 1 when the domain is bounded and noise is present.

These contraction results are used in two key ways in [[Certified Unlearning for Neural Networks]] (Koloskova et al., 2025): (1) the multiplicative DPI for hockey-stick divergence is the core of the [[model clipping for unlearning]] proof (Lemma A.2, Theorem 4.2), where the contraction coefficient of the clipping-plus-noise kernel determines the per-iteration privacy gain; (2) the connection between hockey-stick and Renyi divergences provides the bridge for converting the [[gradient clipping for unlearning]] Renyi-based analysis to $(\epsilon, \delta)$-guarantees.

---
#concept
