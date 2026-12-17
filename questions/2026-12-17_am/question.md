---
name: "Real Only on the Real Line"
type: "Complex Analysis"
tags: ["local normal form z^k", "critical points", "conformality", "monotonicity", "preimage of the real line"]
date: "2026-12-17"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Mathematical folklore (classic qualifying-exam problem)"
---
# Real Only on the Real Line

Let $f$ be an entire function such that

$$
f(z) \in \mathbb{R} \iff z \in \mathbb{R}.
$$

That is, $f$ is real on the real axis and takes non-real values everywhere else.

**Prove that $f$ has at most one zero in $\mathbb{C}$, and that such a zero is simple.**

*(Sanity check: $f(z)=z^2$ fails the hypothesis because it is also real on the imaginary axis. $f(z)=z^3+z$ fails as well. Why?)*

---

**Field:** Complex Analysis

**Why it's interesting:** The hypothesis is a purely *set-theoretic* condition: $f^{-1}(\mathbb{R}) = \mathbb{R}$. The conclusion is about zeros, which seem unrelated. The link is the local picture of a holomorphic map near a critical point. Near a point where $f' = 0$, the map looks like $z \mapsto z^k$ with $k \ge 2$. Such a map pulls a line back to a *star* of $2k$ rays, and a star with at least four arms cannot hide inside the real line. So $f'$ never vanishes on $\mathbb{R}$. The rest is first-year calculus.

**Key idea (brief):** Local normal form $f(z) - f(x_0) = g(z)^k$ near a critical point. The preimage of $\mathbb{R}$ is then $k$ curves crossing at angle $\pi/k$, which forces non-real points into $f^{-1}(\mathbb{R})$. Hence $f'|_{\mathbb{R}} \neq 0$, so $f|_{\mathbb{R}}$ is strictly monotone.

**Difficulty:** 2.5 / 5

**Tags:** local normal form, critical points, conformality, monotonicity
