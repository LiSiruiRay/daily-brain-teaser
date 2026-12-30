---
name: "Are 1 and 2 in the Same Cycle?"
type: "Probability"
tags: ["random permutations", "cycle structure", "symmetry", "urn coupling"]
date: "2026-12-30"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# Are 1 and 2 in the Same Cycle?

Let $\pi$ be a uniformly random permutation of $\{1,2,\dots,n\}$, where $n \ge 2$. Every permutation splits into disjoint cycles. For example, for $n=6$,
$$\pi = \begin{pmatrix}1&2&3&4&5&6\\ 4&6&3&1&2&5\end{pmatrix} = (1\,4)(2\,6\,5)(3).$$

**(a)** What is the probability that $1$ and $2$ lie in the **same** cycle of $\pi$?

**(b)** Show that the length of the cycle containing $1$ is **uniformly distributed** on $\{1,2,\dots,n\}$.

*Bonus:* What is the probability that $1,2,\dots,m$ all lie in the same cycle?

---

**Field:** Probability / Combinatorics

**Why it's interesting:** You might expect the answer to depend on $n$. For large $n$ a random permutation has about $\ln n$ cycles, and almost all of them are tiny. Yet the answer to (a) is exactly $\tfrac12$ for every $n$. The reason is that a random permutation, explored one step at a time, behaves exactly like drawing balls from an urn.

**Difficulty:** 2 / 5

**Tags:** random permutations, cycle structure, symmetry, urn coupling
