---
name: "Cutting an Interval into Countably Many Closed Pieces"
type: "topology"
tags: ["connectedness", "Baire category theorem", "Sierpinski theorem", "closed sets", "boundary"]
date: "2026-12-29"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "W. Sierpiński (1918), 'Un théorème sur les continus'; folklore"
---
# Cutting an Interval into Countably Many Closed Pieces

Write the interval as a disjoint union
$$[0,1]=\bigsqcup_{n=1}^{\infty} F_n ,$$
where each $F_n$ is closed and the $F_n$ are pairwise disjoint.

**Prove that at most one $F_n$ is nonempty.**

**Context.**

- With **finitely many** pieces, this is just the connectedness of $[0,1]$. Each $F_n$ is then the complement of a finite union of closed sets, so it is also open.
- With **uncountably many** pieces the statement is false. Take the singletons $\{x\}$, $x\in[0,1]$.
- So the content is in the countable case. Here a single $F_n$ is no longer open in general, so connectedness alone does not settle the question.

*Hint:* look at the set of "seams" where pieces meet.
