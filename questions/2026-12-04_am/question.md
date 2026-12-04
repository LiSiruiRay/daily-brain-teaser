---
name: "Squares That Stay Squares After Adding One"
type: "Putnam"
tags: ["finite fields", "quadratic residues", "counting points on conics", "double counting"]
date: "2026-12-04"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "52nd Putnam Competition 1991, B5 (materials/putnam/1991.pdf)"
---
# Squares That Stay Squares After Adding One

Let $p$ be an odd prime and let $\mathbb{Z}_p$ be the field of integers modulo $p$. How many elements are in the set

$$\{x^2 : x \in \mathbb{Z}_p\} \;\cap\; \{y^2 + 1 : y \in \mathbb{Z}_p\}\ ?$$

Equivalently: for how many residues $a$ are both $a$ and $a-1$ perfect squares mod $p$? Here $0$ counts as a square.

*Warm-up check:* for $p = 5$ the squares are $\{0,1,4\}$ and the shifted squares are $\{1,2,0\}$. Their intersection $\{0,1\}$ has 2 elements.

---

**Field:** Number theory / finite fields

**Why it's interesting:** You could attack this with Legendre symbols and character sums, but there is a much shorter route. Count the points on the "hyperbola" $x^2 - y^2 = 1$ over $\mathbb{F}_p$. That count is trivial once you factor the equation. The answer then follows from careful bookkeeping of multiplicities.

**Difficulty:** 2/5

**Source:** 52nd William Lowell Putnam Competition (1991), Problem B5 (`materials/putnam/1991.pdf`)
