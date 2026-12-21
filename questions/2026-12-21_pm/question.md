---
name: "Derivatives Cannot Jump: Darboux's Theorem"
type: "analysis"
tags: ["Darboux theorem", "intermediate value property", "derivatives", "extreme value theorem", "Fermat's theorem"]
date: "2026-12-21"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Classic; cf. Rudin, Principles of Mathematical Analysis, Theorem 5.12"
---
# Derivatives Cannot Jump: Darboux's Theorem

Let $f:[a,b]\to\mathbb{R}$ be differentiable at every point of $[a,b]$, with one-sided derivatives at the endpoints. Do **not** assume that $f'$ is continuous.

**(a)** Suppose $f'(a) < c < f'(b)$. Prove that there exists $x_0\in(a,b)$ with $f'(x_0)=c$.

In other words, every derivative has the intermediate value property, even when it is discontinuous.

**(b)** Deduce the following two consequences.

1. There is no differentiable $f:\mathbb{R}\to\mathbb{R}$ with $f'(x)=\lfloor x\rfloor$ for all $x$.
2. There is no differentiable $f:\mathbb{R}\to\mathbb{R}$ with $f'=\mathbf 1_{\mathbb{Q}}$, the indicator function of the rationals.

**(c)** *(Sanity check.)* Derivatives can be discontinuous. Recall an example, and explain why it does not contradict (a).

---

**Field:** Real analysis (differentiation)

**Why it's classic:** Students often assume a function with the intermediate value property must be continuous. Derivatives show that this is false. A derivative may be discontinuous, but it can never have a jump. The proof needs only one idea: tilt the function, then look at where its minimum occurs.

**Difficulty:** 2 / 5
