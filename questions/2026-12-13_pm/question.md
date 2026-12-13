---
name: "Why Spectral Clustering Works: Counting Components with the Laplacian"
type: "ML/Stats"
tags: ["spectral clustering", "graph Laplacian", "linear algebra", "unsupervised learning", "rotation invariance"]
date: "2026-12-13"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Hastie, Tibshirani, Friedman — The Elements of Statistical Learning (2nd ed.), Section 14.5.3, eqs. (14.63)–(14.64) and Exercise 14.21"
---
# Why Spectral Clustering Works: Counting Components with the Laplacian

Let $W = (w_{ij})$ be a symmetric $N\times N$ matrix of nonnegative edge weights on a graph with vertices $\{1,\dots,N\}$. Vertices $i$ and $j$ are joined by an edge when $w_{ij}>0$. Let $g_i=\sum_j w_{ij}$ be the degree of vertex $i$, let $G=\operatorname{diag}(g_1,\dots,g_N)$, and define the (unnormalized) **graph Laplacian**

$$
L = G - W .
$$

Spectral clustering takes the eigenvectors of $L$ belonging to the smallest eigenvalues, stacks them as the columns of a matrix $Z$, and runs $k$-means on the **rows** of $Z$.

**(a)** Show that $L$ is positive semidefinite. Show also that the multiplicity of the eigenvalue $0$ equals the number $m$ of connected components of the graph.

**(b)** Here is the subtle part. An eigen-solver does not return any particular basis of $\ker L$. It returns *some* orthonormal basis, and that basis can be an arbitrary rotation of the "nice" one. Let $Z\in\mathbb{R}^{N\times m}$ be **any** matrix whose columns form an orthonormal basis of $\ker L$. Prove the following:

- The $N$ rows of $Z$ take exactly $m$ distinct values, one value per connected component.
- These $m$ points in $\mathbb{R}^m$ are nonzero and mutually orthogonal.

Together, these facts mean that $k$-means on the rows of $Z$ recovers the components perfectly, whatever rotation the solver happened to return.
