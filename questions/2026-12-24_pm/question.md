---
name: "Homeomorphic but Not Conformal: Punctured Disk vs Annulus"
type: "Complex Analysis"
tags: ["conformal equivalence", "removable singularity", "open mapping theorem", "annulus", "rigidity"]
date: "2026-12-24"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Classical folklore (cf. Stein & Shakarchi, Complex Analysis, Ch. 8 on conformal mappings)"
---
# Homeomorphic but Not Conformal: The Punctured Disk vs. the Annulus

Let
$$\mathbb{D}^* = \{z : 0 < |z| < 1\}, \qquad A = \{z : 1 < |z| < 2\}.$$

1. Show that $\mathbb{D}^*$ and $A$ are **homeomorphic**.
2. Show that there is **no biholomorphism** (holomorphic bijection) $f : \mathbb{D}^* \to A$.

---

**Field:** Complex Analysis (conformal mapping / singularities)

**Why it's interesting:** Topologically the two domains are the same: each is "a disk with a hole". Complex structure is much more rigid than topology, though. A puncture is a *removable* hole for bounded holomorphic functions, while the inner circle of an annulus is a genuine boundary. This is the simplest case of the phenomenon behind the conformal classification of annuli by their modulus $R_2/R_1$. In that classification the punctured disk is the degenerate case of "infinite modulus", and no honest annulus can match it.

**Difficulty:** 2 / 5

**Hint (try without it first):** Suppose $f$ exists. It is bounded near $0$. What does that tell you?
