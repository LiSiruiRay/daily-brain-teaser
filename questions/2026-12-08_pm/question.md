---
name: "Sperner's Lemma: A Rainbow Triangle Must Exist"
type: "topology"
tags: ["Sperner's lemma", "simplicial complex", "parity / double counting", "Brouwer fixed point", "combinatorial topology"]
date: "2026-12-08"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Standard result (Sperner, 1928); simplicial-complex setting as in J. M. Lee, Introduction to Topological Manifolds, Ch. 5; Sperner's Lemma and Brouwer are also treated in Aigner & Ziegler, Proofs from THE BOOK"
---
# Sperner's Lemma: A Rainbow Triangle Must Exist

Let $\Delta$ be a closed triangle with vertices $A, B, C$. Triangulate $\Delta$ into finitely many small triangles. Here a triangulation means a Euclidean simplicial complex whose polyhedron is $\Delta$: any two small triangles meet in a common edge, a common vertex, or not at all.

Color every vertex of the triangulation with one of the colors $1, 2, 3$, subject to these **boundary rules**:

- $A$ has color $1$, $B$ has color $2$, and $C$ has color $3$.
- Every vertex on the side $AB$ has color $1$ or $2$.
- Every vertex on the side $BC$ has color $2$ or $3$.
- Every vertex on the side $CA$ has color $1$ or $3$.
- Interior vertices may be colored arbitrarily.

Call a small triangle **rainbow** if its three vertices carry all three colors $1, 2, 3$.

**Prove that there is at least one rainbow triangle. In fact, prove that the number of rainbow triangles is odd.**

*Warm-up (1D version):* A segment from a point colored $1$ to a point colored $2$ is subdivided, and each subdivision point is colored $1$ or $2$. Show that the number of small segments with endpoints of different colors is odd.

*Bonus thought:* How does this combinatorial statement imply the Brouwer fixed point theorem for the triangle?
