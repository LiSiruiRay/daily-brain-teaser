---
name: "The Integral That Factors Out Its Own Power"
type: "Integration"
tags: ["substitution", "dominant power", "binomial differential", "integration bee"]
date: "2026-12-26"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# The Integral That Factors Out Its Own Power

Evaluate

$$
I \;=\; \int_0^1 \frac{dx}{\left(1+x^{2026}\right)^{2027/2026}} .
$$

**Bonus.** Show that for every $n \ge 1$

$$
\int_0^\infty \frac{dx}{(1+x^n)^{1+1/n}} \;=\; 1 .
$$

*(Hint-free attempt: about 5 minutes. A huge exponent is usually a sign that a clean idea is waiting.)*

---

**Field:** Integration (calculus)

**Why it is interesting.** For $n=2$ this is the familiar $\int dx/(1+x^2)^{3/2} = x/\sqrt{1+x^2}$. That result is usually derived with $x=\tan\theta$, a substitution that does not generalize. Here a single algebraic move handles every exponent $n$ at once. The antiderivative $x/(1+x^n)^{1/n}$ is the $\ell^n$ analogue of $\sin\theta$. The bonus answer of exactly $1$ for every $n$ says that the integrand is a probability density on $(0,\infty)$.

**Difficulty:** 2 / 5

**Tags:** substitution, factoring the dominant power, hidden derivative
