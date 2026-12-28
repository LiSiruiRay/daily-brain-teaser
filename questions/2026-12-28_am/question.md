---
name: "Landau's Inequality: A Bounded Function Cannot Have a Wild Slope"
type: "analysis"
tags: ["Landau-Kolmogorov inequality", "Taylor's theorem", "interpolation inequality", "scaling", "sharp constant"]
date: "2026-12-28"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "W. Rudin, Principles of Mathematical Analysis, 3rd ed., Chapter 5, Exercise 15 (Landau's inequality)"
---
# Landau's Inequality: A Bounded Function Cannot Have a Wild Slope

Let $f:(0,\infty)\to\mathbb{R}$ be twice differentiable, and put

$$M_0=\sup_{x>0}|f(x)|,\qquad M_1=\sup_{x>0}|f'(x)|,\qquad M_2=\sup_{x>0}|f''(x)|,$$

where $M_0$ and $M_2$ are assumed finite.

**(a)** Prove that
$$M_1^2\le 4\,M_0\,M_2 .$$
In particular, $f'$ is automatically bounded.

**(b)** Show that if $f$ is defined on all of $\mathbb{R}$, the constant improves to
$$M_1^2\le 2\,M_0\,M_2 .$$

**(c) (Corollary).** Suppose $f$ is twice differentiable on $(0,\infty)$, $f''$ is bounded, and $f(x)\to 0$ as $x\to\infty$. Show that $f'(x)\to 0$.

*Hint, if wanted:* ask how long a large slope must persist when $f''$ is bounded.

---

**Field:** Real analysis (derivatives, Taylor's theorem)

**Why it's interesting:** A bound on a function and a bound on its curvature together control the slope, with no assumption on $f'$ at all. This is the simplest case of the Landau–Kolmogorov inequalities. These interpolation inequalities, $\|f^{(k)}\|\lesssim \|f\|^{1-k/n}\|f^{(n)}\|^{k/n}$, appear throughout PDE and approximation theory. The exponents are forced by scaling, and the constant $4$ on a half-line is sharp.

**Difficulty:** 2 / 5
