---
name: "Can the Möbius Band Retract onto Its Edge?"
type: "topology"
tags: ["fundamental group", "retraction", "Möbius band", "functoriality", "obstruction"]
date: "2026-12-08"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Hatcher, Algebraic Topology, Exercise 1.1.16(f)"
---
# Can the Möbius Band Retract onto Its Edge?

Let $M$ be the Möbius band, and let $\partial M$ be its boundary. Recall that $\partial M$ is a **single** circle, and that $M$ itself deformation retracts onto its core circle, so
$$\pi_1(M)\cong \mathbb Z \cong \pi_1(\partial M).$$

A **retraction** $r: M \to \partial M$ is a continuous map with $r(x)=x$ for every $x\in\partial M$.

**Question.** Does there exist a retraction $r: M\to \partial M$?

*(For comparison: the annulus $S^1\times[0,1]$ does retract onto the boundary circle $S^1\times\{0\}$, via $(z,t)\mapsto (z,0)$.)*

The fundamental groups of $M$ and $\partial M$ are both $\mathbb Z$, so a comparison of the groups alone cannot rule out a retraction. Is there still an obstruction?
