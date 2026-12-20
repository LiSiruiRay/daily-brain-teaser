---
name: "Data Piling: When Every Class Collapses to a Single Point"
type: "ML/Stats"
tags: ["high-dimensional", "p >> N", "minimum-norm solution", "SVM margin", "overfitting", "LDA"]
date: "2026-12-20"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Hastie, Tibshirani & Friedman, The Elements of Statistical Learning (2nd ed.), Exercises 18.8–18.9"
---
# Data Piling: When Every Class Collapses to a Single Point

You have $N$ training points $x_1,\dots,x_N \in \mathbb{R}^p$ with binary labels $y_i \in \{-1,+1\}$. Both classes occur. Assume we are in the high-dimensional regime $p \ge N$, and that the points are **affinely independent**. Generic data, such as i.i.d. Gaussian noise, satisfies this with probability 1.

For a unit vector $u \in \mathbb{R}^p$, project the data onto $u$: $\;x_i \mapsto u^\top x_i$.

Call $u$ a **data piling direction** if the projections take **exactly two values**: every $+1$ point lands on one value and every $-1$ point lands on another.

**(a)** Show that there are infinitely many data piling directions.

**(b)** Show that, up to sign, exactly one data piling direction maximizes the gap between the two piles. Identify it as the solution of a natural minimum-norm problem.

**(c)** Compare this maximal piling gap with the margin of the hard-margin SVM, defined as the gap between its two supporting hyperplanes. Which is larger, and when are they equal?

---

**Field:** Statistics / Machine Learning (high-dimensional classification, linear algebra)

**Why it's interesting:** Take pure noise features with coin-flip labels. If $p \ge N$, you can still find directions in which the training data look perfectly, almost absurdly, separated: each class collapses to a single dot. On new data the same projection gives an unstructured blur. This is a vivid picture of what overfitting means geometrically when $p \gg N$.

The phenomenon also explains a known limiting fact. Ridge-regularized LDA, in the limit $\lambda \downarrow 0$, converges exactly to the maximal piling direction (ESL Ex. 18.10). Finally, part (c) relates data piling to the SVM in a single line.

**Estimated difficulty:** 2.5 / 5
