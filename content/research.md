+++
draft = false
title = 'Research'
+++

> "I regard as quite useless the reading of large treatises of pure analysis: too large a number of methods pass at once before the eyes. It is in the works of applications that one must study them; one judges their ability there and one apprises the manner of making use of them."
> — J.-L. Lagrange

My research interests lie at the interface of partial differential equations (PDEs) and probability, with a focus on **interacting particle systems (IPS)**. A central theme of my research is understanding how microscopic interactions give rise to macroscopic behavior and, conversely, how these interactions can be designed to produce desired collective dynamics. I investigate these questions from two complementary perspectives: the design of particle-based algorithms for optimization and sampling, and the analysis of interacting stochastic systems on sparse networks.

As a representative example, consider a collection of diffusive particles $\{X_v^{G,\xi}\}_{v\in V}$ indexed by the vertices of a finite graph $G=(V,E)$, with square-integrable initial conditions $\{\xi_v\}_{v\in V}$, evolving according to the coupled system of SDEs
$$
\mathrm{d}X_v^{G,\xi}(t) = b\left(t,X_v^{G,\xi}(t),\mu_v^{G,\xi}(t)\right)\mathrm{d}t + \sigma\left(t,X_v^{G,\xi}(t),\mu_v^{G,\xi}(t)\right)\mathrm{d}W_v(t), \qquad X_v^{G,\xi}(0)=\xi_v,
$$
where $\{W_v\}_{v\in V}$ are independent standard $d$-dimensional Brownian motions, independent of the initial conditions, and $b$ and $\sigma$ are sufficiently regular coefficient functions on $\mathbb{R}_+\times\mathbb{R}^d\times\mathcal{P}_2(\mathbb{R}^d)$, taking values in $\mathbb{R}^d$ and $\mathbb{R}^{d\times d}$, respectively. Here, $\mathcal{P}_2(\mathbb{R}^d)$ denotes the space of probability measures with finite second moments, and $\mu_v^{G,\xi}(t)$ is the local empirical measure at $v$:
$$
\mu_v^{G,\xi}(t):=\frac{1}{|\partial_G(v)|}\sum_{u\in\partial_G(v)}\delta_{X_u^{G,\xi}(t)},
$$
where $\partial_G(v)$ denotes the neighborhood of $v$. One can formulate analogous models in discrete time and for interacting jump processes.

The choice of graph $G$ distinguishes my two research directions: when $G=K_N$ is the **complete graph**, particles interact through the ensemble, and their collective dynamics can be harnessed as a computational tool for optimization and sampling; when $G$ belongs to a sequence of **sparse graphs**, whose average degree remains bounded as the system grows, persistent local correlations and graph topology play a fundamental role in determining the macroscopic behavior.

<figure style="text-align: center; margin: 2em auto; max-width: 700px;">
<img src="/graphs.png" alt="Comparison of complete, dense, and sparse interaction graphs" style="width: 100%; border-radius: 6px;">
<figcaption style="margin-top: 0.6em; color: #888; font-style: italic; font-size: 0.9em;">
Complete graph and examples of dense and sparse Erdős–Rényi graphs. (<a href="https://arxiv.org/abs/2401.00082" target="_blank" rel="noopener noreferrer">Ramanan (arXiv:2401.00082)</a>)
</figcaption>
</figure>

---

## IPS for Optimization and Sampling

Optimization and sampling are quintessential tasks in applied mathematics that arise naturally in inverse problems. A central difficulty is that the forward model $\mathcal{G}$ is often **expensive** to evaluate (e.g., when each evaluation requires solving a PDE), and its derivatives may be **unavailable** or costly to compute, making classical gradient-based optimization and sampling methods impractical. Concretely, one wishes to recover a parameter $\theta\in\mathbb{R}^d$ from data $y\in\mathbb{R}^m$ via the observation model
$$
y=\mathcal{G}(\theta)+\eta, \qquad \eta\sim\mathcal{N}(0,\Gamma).
$$
For a Gaussian prior $\theta\sim\mathcal{N}(\theta_0,\Sigma)$, with independent observation noise and positive definite covariance matrices $\Gamma$ and $\Sigma$, the posterior density takes the form
$$
\pi(\theta\mid y)\propto\exp\!\left(-\tfrac12\lVert y-\mathcal{G}(\theta)\rVert_\Gamma^2-\tfrac12\lVert\theta-\theta_0\rVert_\Sigma^2\right)=:\exp\big(-\Phi(\theta)\big),
$$
where $\lVert x\rVert_A^2:=\langle x,A^{-1}x\rangle$. This immediately raises two tasks:

1. **Optimization:** Find a maximum a posteriori (MAP) estimate, i.e., a minimizer of $\Phi$.
2. **Uncertainty quantification:** Sample from the posterior distribution $\pi(\theta\mid y)$.

Particle-based methods offer an attractive approach to both tasks, since ensemble statistics can be used to construct derivative-free algorithms, forward model evaluations can be performed in parallel, and mean-field analysis provides a framework for understanding their collective behavior. Two prominent examples are **ensemble Kalman inversion (EKI)** and the **ensemble Kalman sampler (EKS)**. Their underlying principles can be understood through the following idealized, gradient-based dynamics for an ensemble of $N$ particles $\{\theta_t^i\}_{i=1}^N$:

$$
\mathrm{d}\theta_t^i=-\mathcal{C}[\mu_t^N]\nabla\Phi(\theta_t^i)\,\mathrm{d}t+
\begin{cases}
0 & \text{(optimization)}, \\
\sqrt{2\mathcal{C}[\mu_t^N]}\,\mathrm{d}W_t^i & \text{(sampling)},
\end{cases}
$$

where $\mu_t^N:=\frac1N\sum_{i=1}^N\delta_{\theta_t^i}$ is the full empirical measure of the ensemble (including the particle itself), and $\mathcal{C}[\mu]$ denotes the covariance matrix of a probability measure $\mu$:

$$
\mathcal{C}[\mu]:=\int_{\mathbb{R}^d}(\theta-m[\mu])(\theta-m[\mu])^\top\,\mathrm{d}\mu(\theta), \qquad m[\mu]:=\int_{\mathbb{R}^d}\theta\,\mathrm{d}\mu(\theta).
$$

The covariance provides an adaptive preconditioner that reflects the geometry of the ensemble. Practical ensemble Kalman methods replace the derivative-dependent term $\mathcal{C}[\mu_t^N]D\mathcal{G}(\theta_t^i)^\top$ with the empirical cross-covariance between the parameters and their forward model evaluations. This approximation is exact for affine forward models and avoids explicit differentiation for nonlinear models. The resulting deterministic methods aim to solve the inverse problem by optimization, while stochastic variants aim to explore the posterior distribution. See [Garbuno-Inigo, Hoffmann, Li and Stuart (2020)](https://doi.org/10.1137/19M1251655) for the connection between these idealized dynamics and the derivative-free EKS.

Under suitable assumptions, the mean-field ($N\to\infty$) limit of the idealized sampling dynamics satisfies the covariance-modulated Fokker–Planck PDE

$$
\partial_t\rho=\nabla\cdot\left(\rho\,\mathcal{C}[\rho]\nabla\Phi\right)+\mathcal{C}[\rho]:D^2\rho.
$$

Writing $\pi(\theta)\propto\exp(-\Phi(\theta))$ for the target density, the equation can equivalently be expressed, for smooth positive densities, as

$$
\partial_t\rho=\nabla\cdot\left(\rho\,\mathcal{C}[\rho]\nabla\log\frac{\rho}{\pi}\right).
$$

This reveals its gradient flow structure for the relative entropy with respect to $\pi$ in a covariance-modulated Wasserstein geometry. The posterior is a stationary solution of this mean-field PDE, and a central analytical question is to establish convergence to it, especially in view of the potential degeneracy of the covariance. These statements concern the idealized mean-field model and do not imply exact posterior sampling by the finite-particle, derivative-free algorithm.

My research in this direction focuses on the **algorithmic design and convergence analysis** of interacting particle methods, drawing upon tools from optimal transport, nonlinear PDEs, and probability. One direction concerns nonlocal regularizations of covariance-modulated gradient flows that enable deterministic particle approximations of nonlinear diffusion equations. I am also interested in the convergence properties of consensus-based optimization and sampling methods, which constitute another class of derivative-free particle algorithms.

<figure style="text-align: center; margin: 2em auto; max-width: 500px;">
<img src="/CBORastrigin.gif" alt="Consensus-based optimization of the Rastrigin function" style="width: 100%; border-radius: 6px;">
<figcaption style="margin-top: 0.6em; color: #888; font-style: italic; font-size: 0.9em;">
Simulation of consensus-based optimization. (<a href="https://en.wikipedia.org/wiki/Consensus_based_optimization" target="_blank" rel="noopener noreferrer">Wikipedia</a>)
</figcaption>
</figure>

---

## IPS on Sparse Graphs

In a **mean-field** system, each particle interacts with a large number of other particles, with individual interactions appropriately scaled. Under suitable assumptions, these interactions average out as the number of particles grows. On the complete graph $K_N$, the global empirical measure

$$
\mu_t^N:=\frac1N\sum_{v\in V_N}\delta_{X_v^{G_N,\xi}(t)}
$$

converges in probability, as $N\to\infty$, to a deterministic probability measure $\mu_t$, given by the law of a representative particle whose dynamics are described by a McKean–Vlasov equation. For diffusions, the evolution of this law is governed by a nonlinear Fokker–Planck PDE.

Real-world networks, however, are often sparse: individuals in contact networks, neurons in neural circuits, and devices in communication networks interact directly with only a small fraction of the system. For sparse graph sequences $\{G_N\}$, such as Erdős–Rényi graphs $G(N,c/N)$ with fixed $c>0$, the degree of a typical vertex remains of order one. Consequently, the local empirical measure at a typical vertex generally **remains random** even as $N\to\infty$, and correlations between neighboring particles can persist.

Importantly, this does not preclude concentration of the global empirical measure. Under appropriate assumptions on the dynamics and the initial conditions, and for graph sequences converging locally weakly in probability to a law on rooted graphs represented by $(G_\infty,o)$, one can obtain

$$
\mu_t^N\xrightarrow[N\to\infty]{\mathbb{P}}\operatorname{Law}\left(X_o^{G_\infty,\xi}(t)\right),
$$

where the law on the right averages over the rooted graph and the particle randomness. The limiting object is an interacting stochastic process on the rooted local weak limit of the graph sequence, which is often a random tree for common sparse random graph models. Unlike in the mean-field setting, however, the law of a representative particle does not generally satisfy a closed McKean–Vlasov equation: its evolution depends on correlations with neighboring particles, which can introduce memory into the marginal dynamics. See [Lacker, Ramanan and Wu (2023)](https://arxiv.org/abs/1904.02585) for the local weak convergence framework and [Ramanan](https://arxiv.org/abs/2401.00082) for a survey of the sparse regime.

This raises two natural questions that motivate my research:

1. **Long-time asymptotics:** Under what conditions does the limiting interacting system admit a unique invariant measure, and at what rate does it approach equilibrium? While coupling, entropy methods, and functional inequalities have proven effective for many mean-field models, their extension to sparse systems must account for local correlations and, when the limit graph is infinite, the infinite-dimensional nature of the limiting dynamics. I am particularly interested in how graph topology influences ergodicity, convergence rates, and the interchange of the large-system and long-time limits.

2. **Large deviations:** What is the exponential cost of observing atypical collective behavior in a large interacting particle system? In the mean-field setting, dynamic large deviations of empirical path measures can often be characterized through relative entropy and stochastic control. On sparse graphs, a natural object is the empirical neighborhood distribution, where $[G_N,v,\mathbf{X}_{[0,T]}]$ denotes the isomorphism class of the connected component rooted at $v$, with vertices marked by their particle trajectories over $[0,T]$. 
$$
U_N:=\frac1N\sum_{v\in V_N}\delta_{[G_N,v,\mathbf{X}_{[0,T]}]},
$$
This object encodes both the interaction topology and the dynamics, and can be projected to recover the global empirical path measure. The challenge is to understand how geometry and dynamics jointly determine the structure of large deviation rate functions. See [Fischer (2014)](https://arxiv.org/abs/1208.0472) for the relative entropy formulation in the mean-field setting and [Baldasso, Oliveira, Pereira and Reis (2026)](https://doi.org/10.1007/s10955-025-03565-z) for large deviations of marked sparse random graphs and applications to interacting diffusions.

These two questions are deeply intertwined: large deviation theory provides a framework for studying transitions between metastable states and, under suitable additional hypotheses, quantifying the associated transition times. Beyond their mathematical interest, such estimates are important for understanding rare but consequential collective events in physical, biological, and engineered systems, including epidemic outbreaks and cascading failures.

<figure style="text-align: center; margin: 2em auto; max-width: 500px;">
<img src="/sis_graph.gif" alt="Susceptible-infected-susceptible dynamics on a regular graph" style="width: 100%; border-radius: 6px;">
<figcaption style="margin-top: 0.6em; color: #888; font-style: italic; font-size: 0.9em;">
Simulation of SIS dynamics on a regular graph. (Credit to <a href="https://dannychen0830.github.io" target="_blank" rel="noopener noreferrer">Danny Chen</a>.)
</figcaption>
</figure>

