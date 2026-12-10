---
name: "The Bernoulli Numbers Only Look Small"
type: "Complex Analysis"
tags: ["radius of convergence", "singularity analysis", "Bernoulli numbers", "principal parts", "Cauchy estimates", "zeta values"]
date: "2026-12-10"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Classical folklore (Euler's formula for ζ(2m); singularity analysis of generating functions)"
---
# The Bernoulli Numbers Only Look Small

The **Bernoulli numbers** $B_n$ are defined by the generating function

$$
\frac{z}{e^z-1}=\sum_{n\ge 0}\frac{B_n}{n!}\,z^n .
$$

The first few even-index values look harmless:

$$
B_2=\tfrac16,\quad B_4=-\tfrac1{30},\quad B_6=\tfrac1{42},\quad B_8=-\tfrac1{30},\quad B_{10}=\tfrac5{66},\quad B_{12}=-\tfrac{691}{2730}.
$$

They are all smaller than $1$ in absolute value. The odd ones vanish for $n\ge 3$.

**(a)** Without computing any further Bernoulli numbers, determine

$$
\limsup_{n\to\infty}\left|\frac{B_n}{n!}\right|^{1/n}.
$$

**(b)** Deduce that $|B_{2m}|\to\infty$, and in fact that it grows faster than any exponential.

**(c) (Bonus)** Find the precise asymptotics of $B_{2m}$ using only the two singularities of $\frac{z}{e^z-1}$ nearest the origin.

---

**Field:** Complex Analysis

**Why it's interesting:** This is a striking example of the principle "the singularities in $\mathbb{C}$ control the coefficients." The function $\frac{x}{e^x-1}$ is perfectly smooth and harmless on the real line. Yet its poles on the *imaginary* axis, at distance $2\pi$ from the origin, dictate the growth of the Bernoulli numbers. That growth is explosive: $B_{20}\approx -529$ and $B_{30}\approx 6\times 10^{8}$. The constant $2\pi$ appears for a reason you can see in one line. Pushing the idea to *all* the poles recovers Euler's evaluation of $\zeta(2m)$.

**Key idea (brief):** The radius of convergence of a Taylor series equals the distance to the nearest singularity. Subtracting the principal parts at the nearest poles gives exact asymptotics.

**Difficulty:** 2/5
