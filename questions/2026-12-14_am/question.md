---
name: "Steinhaus's Theorem: Differences of a Fat Set Fill an Interval"
type: "analysis"
tags: ["measure theory", "Steinhaus theorem", "continuity of translation", "convolution", "subgroups of R"]
date: "2026-12-14"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Classical (H. Steinhaus, 1920); cf. Stein & Shakarchi, Real Analysis, Ch. 1 exercises"
---
# Steinhaus's Theorem: Differences of a Fat Set Fill an Interval

Let $A \subset \mathbb{R}$ be a Lebesgue measurable set with $m(A) > 0$. The set may be very irregular. For example, it could be a fat Cantor set that contains no interval at all.

**(a)** Prove that the difference set
$$A - A = \{\, a - b : a, b \in A \,\}$$
contains an open interval $(-\delta, \delta)$ for some $\delta > 0$.

**(b)** Deduce that if $H$ is a measurable **proper** subgroup of $(\mathbb{R}, +)$, then $m(H) = 0$. Examples of such subgroups are $\mathbb{Q}$ and $\mathbb{Z} + \sqrt{2}\,\mathbb{Z}$.

*Hint to think about:* what happens to the overlap $A \cap (A + t)$ as $t \to 0$?

---

**Field:** Real analysis / measure theory

**Why it's interesting:** Positive measure is a "size" condition, not a "shape" condition. A set of positive measure can have empty interior. Even so, its difference set must contain an honest interval. The measure-theoretic size is converted into topological structure. This is the classical engine behind facts such as:
- every measurable solution of Cauchy's equation $f(x+y) = f(x) + f(y)$ is linear;
- measurable homomorphisms between locally compact groups are continuous.

**Difficulty:** 3 / 5
