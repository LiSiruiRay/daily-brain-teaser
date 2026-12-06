---
name: "Gradient Descent Secretly Chooses the Smallest Solution"
type: "ML/Stats"
tags: ["implicit regularization", "p >> N", "minimum-norm interpolant", "ridge regression", "gradient descent", "row space"]
date: "2026-12-06"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Inspired by Hastie, Tibshirani & Friedman, The Elements of Statistical Learning (2nd ed.), §18.3.5 'Computational Shortcuts When p ≫ N' (ridge solutions lie in the row space of X)"
---
# Gradient Descent Secretly Chooses the Smallest Solution

Let $X \in \mathbb{R}^{N\times p}$ with $p > N$ (the "$p \gg N$" regime) and $\operatorname{rank}(X) = N$. Let $y \in \mathbb{R}^N$. Because there are more unknowns than equations, the least-squares problem

$$
L(\beta) = \tfrac12 \|y - X\beta\|^2
$$

has **infinitely many** minimizers. Each of them interpolates the data: $X\beta = y$, so $L = 0$.

Run plain gradient descent from the origin:

$$
\beta_0 = 0, \qquad \beta_{t+1} = \beta_t - \eta\, X^\top (X\beta_t - y),
$$

with a step size satisfying $0 < \eta < 2/\sigma_{\max}^2$, where $\sigma_{\max}$ is the largest singular value of $X$.

**(a)** Show that $\beta_t$ converges. Show also that its limit is the **minimum-$\ell_2$-norm interpolant**

$$
\beta^\star = X^\top (XX^\top)^{-1} y ,
$$

which is also the limit of ridge regression as $\lambda \to 0^+$. No penalty appears anywhere in the algorithm.

**(b)** What is the limit if gradient descent is started at an arbitrary $\beta_0 \neq 0$?

*(Hint: where do the gradients live?)*
