---
name: "Smooth the Smooth, or Smooth the Residuals?"
type: "ML/Stats"
tags: ["smoothing splines", "eigen-decomposition", "shrinking smoother", "boosting", "twicing", "degrees of freedom"]
date: "2026-12-27"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Hastie, Tibshirani, Friedman — The Elements of Statistical Learning (2nd ed.), §5.4.1 (smoother matrices, eigen-decomposition) and §5.5"
---
# Smooth the Smooth, or Smooth the Residuals?

Let $x_1<x_2<\dots<x_n$ be distinct inputs with $n\ge 3$, and let $y\in\mathbb R^n$ be the responses. The cubic smoothing spline with penalty $\lambda>0$ minimizes

$$\sum_{i=1}^n \big(y_i-g(x_i)\big)^2+\lambda\int \big(g''(t)\big)^2\,dt .$$

Its vector of fitted values is linear in $y$: $\hat y = S_\lambda y$. You may use the following standard fact (ESL §5.4.1). One can write

$$S_\lambda=(I+\lambda K)^{-1},$$

where $K$ is symmetric positive semidefinite and

$$f^\top K f=\int (g_f'')^2 .$$

Here $g_f$ is the unique natural cubic spline that interpolates the values $f_i$ at the points $x_i$.

Consider two ways of applying the smoother repeatedly.

**(a) Smooth the smooth.** Set $\hat y^{(0)}=y$ and $\hat y^{(k)}=S_\lambda\,\hat y^{(k-1)}$, so that $\hat y^{(k)}=S_\lambda^k y$. What is $\lim_{k\to\infty}\hat y^{(k)}$?

**(b) Smooth the residuals.** This is Tukey's "twicing", or $L_2$-boosting with a spline base learner. Set $f^{(0)}=0$ and

$$f^{(k)}=f^{(k-1)}+S_\lambda\big(y-f^{(k-1)}\big).$$

What is $\lim_{k\to\infty} f^{(k)}$?

**Bonus.** Show that every iterate $\hat y^{(k)}$ in (a) has exactly the same least-squares regression line as the raw data $y$.
