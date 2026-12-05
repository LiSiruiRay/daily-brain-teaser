---
name: "The Integral That Is Secretly a Quotient Rule"
type: "Integration"
tags: ["integration bee", "reverse product rule", "substitution", "hidden antiderivative", "parametric family"]
date: "2026-12-05"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# The Integral That Is Secretly a Quotient Rule

Let $n \ge 1$ be a real number. Evaluate

$$
I_n \;=\; \int_0^1 \frac{dx}{(1+x^n)\,\sqrt[n]{1+x^n}} \;=\; \int_0^1 (1+x^n)^{-1-\frac1n}\,dx .
$$

As a bonus, evaluate the same integral over $[0,\infty)$:

$$
J_n \;=\; \int_0^\infty (1+x^n)^{-1-\frac1n}\,dx .
$$

*Sanity checks:* for $n=1$ the integrand is $\frac{1}{(1+x)^2}$, and for $n=2$ it is $\frac{1}{(1+x^2)^{3/2}}$, the classic trig-substitution integral. Your answer should hold for every $n$ at once, and should take one line once you see the trick.
