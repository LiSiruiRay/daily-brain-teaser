---
name: "Rotations of Space Form a Projective Space"
type: "topology"
tags: ["SO(3)", "real projective space", "fundamental group", "covering spaces", "belt trick", "compact-Hausdorff homeomorphism"]
date: "2026-12-29"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Mathematical folklore (Dirac's belt trick)"
---
# Rotations of Space Form a Projective Space

Let $SO(3)$ be the group of $3\times 3$ real orthogonal matrices with determinant $1$, topologized as a subset of $\mathbb{R}^9$.

**(a)** Prove that $SO(3)$ is homeomorphic to real projective space $\mathbb{RP}^3$.

**(b)** Deduce that $\pi_1(SO(3))\cong \mathbb{Z}/2$. Specifically, show that the loop
$$\gamma(t) = \text{rotation by angle } 2\pi t \text{ about the } z\text{-axis},\qquad t\in[0,1],$$
is **not** null-homotopic, but the loop that traverses $\gamma$ twice (a $4\pi$ rotation) **is** null-homotopic.

*Hint for getting started:* A rotation is determined by an axis and an angle. Try to encode both in a single vector.
