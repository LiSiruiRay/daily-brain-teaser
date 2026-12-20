---
name: "The Lasso Fit Is Unique Even When the Lasso Isn't"
type: "ML/Stats"
tags: ["lasso", "convexity", "KKT conditions", "uniqueness", "subgradient"]
date: "2026-12-20"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Inspired by Hastie, Tibshirani & Friedman, The Elements of Statistical Learning (2nd ed.), §3.4 and §3.8 (lasso, LAR, path algorithms); see also R. J. Tibshirani (2013), 'The Lasso Problem and Uniqueness', Electronic Journal of Statistics."
---
# The Lasso Fit Is Unique Even When the Lasso Isn't

Let $X \in \mathbb{R}^{N\times p}$ be any design matrix. We allow $p > N$ and collinear columns. Let $y \in \mathbb{R}^N$ and $\lambda > 0$. The lasso solves

$$
\min_{\beta\in\mathbb{R}^p} \; f(\beta) \;=\; \tfrac12\|y - X\beta\|_2^2 \;+\; \lambda\|\beta\|_1 .
$$

When $X$ has a nontrivial null space, the squared-error term no longer pins down $\beta$. So one might expect the set of lasso solutions to be hard to describe.

1. Show that a minimizer always exists. Then give a simple example where the minimizer is **not** unique.
2. Prove that **all** minimizers $\hat\beta$ share
   - the same fitted vector $X\hat\beta$, and
   - the same $\ell_1$ norm $\|\hat\beta\|_1$.
3. Deduce two consequences. Let $\hat r = y - X\hat\beta$ be the common residual and let $x_j$ be the $j$-th column of $X$.
   - (a) No coordinate $j$ can be strictly positive in one lasso solution and strictly negative in another.
   - (b) If $|x_j^\top \hat r| < \lambda$, then $\hat\beta_j = 0$ in **every** lasso solution.

*(Field: ML / Statistics, convex analysis. Aim to find the one-line argument for part 2.)*
