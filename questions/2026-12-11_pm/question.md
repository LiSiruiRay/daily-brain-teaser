---
name: "Four Points, All Odd Distances"
type: "Putnam"
tags: ["Gram matrix", "determinant mod 8", "odd squares", "law of cosines", "linear dependence"]
date: "2026-12-11"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Putnam 1993, Problem B5 (materials/putnam/1993.pdf)"
---
# Four Points, All Odd Distances

Show that there do **not** exist four points in the Euclidean plane whose six pairwise distances are all **odd integers**.

*(For comparison, three such points do exist: an equilateral triangle of side $1$.)*

---

**Field:** Geometry / Number theory (linear algebra mod 8)

**Why it's interesting:** The statement is purely metric, but the proof uses no geometry beyond the law of cosines. Planarity becomes one algebraic fact: three vectors in $\mathbb{R}^2$ are linearly dependent, so their Gram determinant is $0$. The odd distances then force that determinant to be nonzero modulo $8$. The argument mixes linear algebra and arithmetic, and the modulus has to be chosen correctly: working mod $4$ fails.

**Difficulty:** 3 / 5

**Source:** Putnam 1993, Problem B5.
