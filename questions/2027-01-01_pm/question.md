---
name: "How Fast Can f Reach Zero?"
type: "Putnam"
tags: ["differential inequalities", "polar angle", "Prüfer transformation", "comparison", "Putnam 2023"]
date: "2027-01-01"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Putnam 2023, Problem A3 (materials/putnam/2023.pdf)"
---
# How Fast Can f Reach Zero?

Determine the smallest positive real number $r$ such that there exist differentiable functions $f:\mathbb{R}\to\mathbb{R}$ and $g:\mathbb{R}\to\mathbb{R}$ satisfying

1. $f(0) > 0$,
2. $g(0) = 0$,
3. $|f'(x)| \le |g(x)|$ for all $x$,
4. $|g'(x)| \le |f(x)|$ for all $x$,
5. $f(r) = 0$.

---

**Field:** Analysis (differential inequalities)

**Why it is interesting:** The conditions look like a loosened version of the system $f' = -g$, $g' = f$. That system describes rotation, with solution $(\cos x, \sin x)$. The question asks whether slack in the inequalities can let $f$ hit zero faster than cosine does. One natural approach is to rewrite the conditions as an integral inequality and compare it with $\cos x$. That comparison fails, because the kernel has the wrong sign. The argument that does work treats $(f,g)$ as a moving point and tracks its *angle*. This is the Prüfer-angle idea from Sturm–Liouville theory, reduced to a few lines.

**Difficulty:** 3/5

**Source:** Putnam 2023, Problem A3.
