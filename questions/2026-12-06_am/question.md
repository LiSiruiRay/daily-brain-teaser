---
name: "Indicator Regression: Fitted Probabilities Sum to One"
type: "ML/Stats"
tags: ["linear regression", "classification", "indicator matrix", "least squares linearity", "masking", "ESL"]
date: "2026-12-06"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Hastie, Tibshirani & Friedman, The Elements of Statistical Learning (2nd ed.), Section 4.2: Linear Regression of an Indicator Matrix"
---
# Indicator Regression: Why the Fitted "Probabilities" Always Sum to One

You have $N$ training points $x_1,\dots,x_N\in\mathbb{R}^p$, each labelled with one of $K$ classes. Encode the labels as an $N\times K$ **indicator response matrix** $\mathbf{Y}$, where row $i$ is the one-hot vector of the class of $x_i$.

Let $\mathbf{X}$ be the $N\times(p+1)$ design matrix whose **first column is all ones** (an intercept), and assume $\mathbf{X}^\top\mathbf{X}$ is invertible. Fit all $K$ columns of $\mathbf{Y}$ simultaneously by least squares:
$$
\hat{\mathbf{B}}=(\mathbf{X}^\top\mathbf{X})^{-1}\mathbf{X}^\top\mathbf{Y}\in\mathbb{R}^{(p+1)\times K},
\qquad
\hat f(x)^\top=(1,\;x^\top)\,\hat{\mathbf{B}}\in\mathbb{R}^{1\times K}.
$$

1. Prove that for **every** $x\in\mathbb{R}^p$, not only the training points,
$$\sum_{k=1}^K \hat f_k(x)=1.$$
2. Show that the intercept matters: give a small example *without* an intercept column where the sum is not identically $1$.
3. Even with an intercept, can some $\hat f_k(x)$ be negative, or larger than $1$, at a **training point**? Give an example or prove it cannot happen.

*(Try to answer part 1 in one line.)*
