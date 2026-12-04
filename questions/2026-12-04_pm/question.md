---
name: "A Division That Always Comes Out Even"
type: "Putnam"
tags: ["recurrence", "determinant invariant", "Chebyshev polynomials", "Cassini identity", "integer polynomials"]
date: "2026-12-04"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Putnam 2017 A2 (Kedlaya & Ng solutions, materials/putnam/2017s.pdf)"
---
# A Division That Always Comes Out Even

Define rational functions $Q_n(x)$ by
$$
Q_0(x) = 1,\qquad Q_1(x) = x,\qquad Q_n(x) = \frac{Q_{n-1}(x)^2 - 1}{Q_{n-2}(x)}\quad (n \ge 2).
$$

Show that for every positive integer $n$, $Q_n(x)$ is a polynomial with **integer coefficients**.

For example, $Q_2 = x^2 - 1$ and
$$
Q_3 = \frac{(x^2-1)^2 - 1}{x} = x^3 - 2x.
$$
A priori there is no reason the division should be exact at every step.

*Hint (only if stuck):* Compute $Q_4$. Then look for a much simpler recurrence that does not divide.
