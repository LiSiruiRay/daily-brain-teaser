---
name: "The Infinite-Dimensional Sphere Is Contractible"
type: "topology"
tags: ["contractibility", "Hilbert space", "shift operator", "Brouwer fixed point", "retraction", "Kakutani"]
date: "2026-12-15"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
---
# The Infinite-Dimensional Sphere Is Contractible

Let $\ell^2$ be the Hilbert space of square-summable real sequences $x=(x_1,x_2,\dots)$, and let
$$S=\{x\in\ell^2:\ \|x\|=1\}$$
be its unit sphere.

**(a)** Prove that $S$ is **contractible**. That is, the identity map of $S$ is homotopic, through continuous maps $S\to S$, to a constant map.

**(b)** Deduce that the closed unit ball $B\subset\ell^2$ has a continuous self-map with **no fixed point**. So Brouwer's fixed point theorem fails in infinite dimensions.

*Hint for (a):* Use the right shift $T(x_1,x_2,\dots)=(0,x_1,x_2,\dots)$, which is an isometry of $\ell^2$ but is not surjective.

---

**Field:** Topology (with a little functional analysis)

**Why it's interesting:** Every finite-dimensional sphere $S^{n}$ is non-contractible. This is the content of the hairy ball, Brouwer and degree theorems. Yet "$S^\infty$" in Hilbert space is contractible, and the proof is a few lines. The obstruction in finite dimensions comes from the lack of "spare room." The shift operator manufactures spare room out of nothing, in the spirit of Hilbert's hotel. The result is due to Kakutani (1943).

**Difficulty:** 2.5 / 5
