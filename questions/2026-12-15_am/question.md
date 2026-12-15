---
name: "GL_n(C) Is Connected, but GL_n(R) Is Not"
type: "topology"
tags: ["connectedness", "matrix groups", "codimension two", "polynomials", "path-connected"]
date: "2026-12-15"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Folklore"
---
# $GL_n(\mathbb{C})$ Is Connected, but $GL_n(\mathbb{R})$ Is Not

Give $GL_n(\mathbb{R})\subset \mathbb{R}^{n^2}$ and $GL_n(\mathbb{C})\subset \mathbb{C}^{n^2}$ the subspace topologies.

1. Show that $GL_n(\mathbb{R})$ is **not** connected.
2. Show that $GL_n(\mathbb{C})$ **is** path-connected.

**Constraint for part 2:** use only that $\det$ is a polynomial. Do not use Jordan form, polar decomposition, or row reduction.

*Bonus:* Explain exactly where your argument for part 2 breaks down over $\mathbb{R}$.

---

**Field:** Topology / Algebra

**Why it's interesting:** The two groups are defined by the same equation, $\det \neq 0$, but they behave differently. The reason is a codimension count. Over $\mathbb{R}$, the singular matrices form a real hypersurface, which has real codimension 1 and can cut space in two. Over $\mathbb{C}$, the singular matrices form a complex hypersurface, which has *real* codimension 2. Removing it disconnects nothing, in the same way that removing a point from the plane leaves the plane connected. The proof uses a single complex line.

**Difficulty:** 2 / 5
