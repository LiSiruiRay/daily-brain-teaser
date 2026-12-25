---
name: "A Rotation That Steers Itself Toward π"
type: "Putnam"
tags: ["fixed-point iteration", "rotation", "monotone sequence", "geometric reinterpretation", "cubic convergence"]
date: "2026-12-25"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Putnam 1987, Problem B-4 (materials/putnam/1987.pdf)"
---
# A Rotation That Steers Itself Toward π

Let $(x_1, y_1) = (0.8,\ 0.6)$, and for $n \ge 1$ define

$$
x_{n+1} = x_n \cos y_n - y_n \sin y_n, \qquad
y_{n+1} = x_n \sin y_n + y_n \cos y_n .
$$

For each of $\displaystyle\lim_{n\to\infty} x_n$ and $\displaystyle\lim_{n\to\infty} y_n$, prove that the limit exists and find it, or prove that it does not exist.

---

**Field:** Analysis / dynamical systems (fixed-point iteration)

**Why it's interesting:** The recursion looks messy, with a nonlinear coupling of $x$ and $y$. Once you read it geometrically, it collapses to a one-dimensional iteration on an angle. The limit turns out to be a famous constant, and the convergence is extremely fast. This iteration is a known (if impractical) way to compute $\pi$.

**Difficulty:** 2 / 5

**Source:** 48th William Lowell Putnam Competition (1987), Problem B-4 (`materials/putnam/1987.pdf`).
