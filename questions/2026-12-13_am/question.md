---
name: "The Correlations That Fall in Lockstep"
type: "ML/Stats"
tags: ["least angle regression", "least squares geometry", "orthogonality of residuals", "lasso path"]
date: "2026-12-13"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Hastie, Tibshirani, Friedman — The Elements of Statistical Learning (2nd ed.), Section 3.4.4, Exercise 3.23"
---
# The Correlations That Fall in Lockstep

**Setting.** Consider a regression problem with $N$ observations and $p$ predictors $x_1,\dots,x_p \in \mathbb{R}^N$, which are the columns of $X \in \mathbb{R}^{N\times p}$. Assume $X$ has full column rank. The response $y\in\mathbb{R}^N$ and every predictor are **standardized**, meaning each has mean $0$ and $\frac1N\|\cdot\|^2 = 1$.

Suppose that, at the start, **every predictor is equally correlated with the response** in absolute value:
$$
\frac{1}{N}\,\bigl|\langle x_j, y\rangle\bigr| = \lambda \qquad \text{for all } j=1,\dots,p .
$$

Let $\hat\beta$ be the ordinary least-squares coefficient vector, and let $\hat y = X\hat\beta$. Write $\mathrm{RSS} = \|y-\hat y\|^2$. Now move the fit **linearly toward the least-squares fit**:
$$
u(\alpha) = \alpha\, X\hat\beta, \qquad \alpha \in [0,1].
$$

1. Show that for every $j$,
$$
\frac1N\,\bigl|\langle x_j,\; y-u(\alpha)\rangle\bigr| = (1-\alpha)\,\lambda .
$$
So the inner products with the residual stay **tied** and shrink linearly to zero.

2. Show that the **correlations** between each $x_j$ and the residual $y-u(\alpha)$ are also all equal, with common value
$$
\lambda(\alpha) = \frac{(1-\alpha)}{\sqrt{(1-\alpha)^2 + \dfrac{\alpha(2-\alpha)}{N}\,\mathrm{RSS}}}\;\lambda ,
$$
and that $\lambda(\alpha)$ decreases monotonically to $0$ as $\alpha \to 1$.

3. Explain in one sentence why this justifies the name *Least Angle Regression*.

*(Hint: what does the least-squares residual know about every column of $X$?)*
