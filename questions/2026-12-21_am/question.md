---
name: "Half of a Reflection: f(f(x)) = −x"
type: "analysis"
tags: ["functional equations", "monotonicity", "intermediate value theorem", "orientation", "construction"]
date: "2026-12-21"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# Half of a Reflection

Call $f:\mathbb{R}\to\mathbb{R}$ a **functional square root of negation** if

$$f(f(x)) = -x \qquad \text{for all } x\in\mathbb{R}.$$

1. Prove that no **continuous** such $f$ exists.
2. Show that such an $f$ does exist if continuity is dropped, by constructing one explicitly.

*(Bonus thought: on $\mathbb{C}\cong\mathbb{R}^2$ the map $z\mapsto iz$ is a perfectly continuous, even linear, "square root of negation". What is different about $\mathbb{R}$?)*

---

**Field:** Real analysis (continuity, monotonicity, functional equations)

**Why it's interesting:** The equation looks harmless, and in two dimensions a rotation by $90^\circ$ solves it at once. On the line, continuity makes it impossible, because a continuous injective map of $\mathbb{R}$ must preserve or reverse order, and either way its square preserves order. Dropping continuity, the problem becomes a pleasant combinatorial puzzle: the real line has to be partitioned into 4-cycles.

**Difficulty:** 2 / 5

**Tags:** functional equations, monotonicity, intermediate value theorem, orientation, construction
