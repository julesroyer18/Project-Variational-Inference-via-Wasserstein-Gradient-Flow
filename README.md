# Variational Inference via Wasserstein Gradient Flows

**MVA — Computational Statistics | January 2026**

Jules Royer & Tristan Montalbetti

A mathematical and numerical study of variational inference through optimal transport, based on the paper:

Lambert, M., Chewi, S., Bach, F. R., Bonnabel, S., & Rigollet, P. (2022). *Variational Inference via Wasserstein Gradient Flows*. Advances in Neural Information Processing Systems, 35.  
[Paper](https://arxiv.org/abs/2205.15902) ·
[NeurIPS proceedings](https://proceedings.neurips.cc/paper_files/paper/2022/hash/5d087955ee13fe9a7402eedec879b9c3-Abstract.html) ·
[Official implementation (GitHub)](https://github.com/marc-h-lambert/W-VI)

The project investigates how the geometry of probability distributions provides a principled framework for Bayesian inference, connecting Langevin dynamics, Gaussian variational inference and Wasserstein gradient flows.

**[Scientific presentation (PDF)](report/presentation.pdf)**

## 1. Mathematical Framework

Variational inference approximates a target distribution $\pi(x)\propto e^{-V(x)}$ by minimizing the Kullback–Leibler divergence over a tractable family of distributions.

The central result studied in this project is the equivalence between Särkkä's Gaussian moment equations and the gradient flow of the KL divergence on the Bures–Wasserstein manifold of Gaussian distributions.

For a Gaussian approximation $p_t=\mathcal{N}(m_t,\Sigma_t)$, the resulting dynamics are

$$
\begin{aligned}
\dot{m}_t &= -\mathbb{E}_{p_t}[\nabla V], \\
\dot{\Sigma}_t &= 2I
-\Sigma_t\mathbb{E}_{p_t}[\nabla^2 V]
-\mathbb{E}_{p_t}[\nabla^2 V]\Sigma_t.
\end{aligned}
$$

Here, $m_t$ and $\Sigma_t$ denote the evolving mean and covariance, $V$ is the target potential, $I$ is the identity matrix and $t$ is continuous time.

These equations describe how the Gaussian approximation changes its location, shape and orientation to approach a stationary point of the variational objective.

<!-- ![Bures–Wasserstein geodesic](report/figures/bures_wasserstein_geodesic.png)

*Displacement interpolation between Gaussian distributions along a Bures–Wasserstein geodesic.* -->

## 2. Scientific Investigations

### Mathematical analysis

- Reconstruction of the variational derivation of Gaussian moment dynamics through the Jordan–Kinderlehrer–Otto (JKO) scheme.
- Study of continuous-time convergence and Bures–Wasserstein stochastic gradient descent.
- Analysis of the extension to Gaussian mixtures and the role of Wasserstein–Fisher–Rao geometry in adapting mixture weights.

### Numerical methods

- Computation of Gaussian Wasserstein distances and geodesics.
- Sigma-point quadrature for Gaussian expectations.
- Euler and Runge–Kutta integration of mean and covariance dynamics.
- Exploration of covariance-factor parameterizations and numerical stability.

### Geometric interpretation

<!-- ![Wasserstein gradient flow](report/figures/wasserstein_flow_schematic.png) -->

Geometric illustrations in the presentation provide intuition for the evolution of probability distributions and the distinction between unconstrained Wasserstein flows and flows restricted to Gaussian distributions.

## 3. Numerical Experiments

The numerical investigations consider several synthetic inference problems and discretization settings.

| Experiment | Scientific objective |
|---|---|
| Quadratic potential | Compare moment dynamics with an analytically known Gaussian target. |
| Bimodal distribution | Investigate Gaussian approximation of a multimodal target. |
| Bayesian logistic regression | Explore moment dynamics for a non-quadratic potential. |
| Step-size sensitivity | Investigate covariance positivity and numerical stability. |
| Stochastic discretization | Explore the effect of noisy gradient updates. |
| Gaussian particles | Investigate sensitivity to particle count and initialization. |

The experiments are exploratory rather than a complete reproduction of Lambert et al. The stochastic discretization and particle dynamics use simplified schemes. The fixed-weight and Fisher-weight mixture comparison discussed in the presentation is not reproduced by the accompanying notebooks.

## 4. Repository Structure and Usage

```text
.
├── numerical_experiments.ipynb
├── geometric_visualizations.ipynb
├── requirements.txt
└── report/
    ├── presentation.pdf
    ├── presentation.tex
    └── figures/
        └── numerical_experiments/
```

- [Numerical experiments](numerical_experiments.ipynb) — numerical methods and exploratory investigations.
- [Geometric visualizations](geometric_visualizations.ipynb) — optimal transport geometry and scientific illustrations.
- [Presentation](report/presentation.pdf) — mathematical analysis, proof sketches and experimental discussion.

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Open the notebooks from the repository root using Jupyter or VS Code.

A LaTeX installation is required to regenerate the numbered numerical figures and compile the Beamer presentation, which uses the Metropolis theme.

```bash
cd report
latexmk -pdf presentation.tex
```
