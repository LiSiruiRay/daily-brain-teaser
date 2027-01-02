---
name: "Fast Wiggles Become Their Average"
type: "Integration"
tags: ["limit of integrals", "weak convergence", "periodic averaging", "Jensen inequality", "tangent substitution"]
date: "2027-01-02"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# Fast Wiggles Become Their Average

Evaluate

$$
L \;=\; \lim_{n\to\infty}\int_0^{\pi}\frac{\sin x}{1+\cos^2(nx)}\,dx .
$$

*(Hint: as $n$ grows, the factor $\frac{1}{1+\cos^2(nx)}$ oscillates faster and faster, while $\sin x$ changes slowly. What does the slow factor actually "see"?)*

**Bonus trap.** A tempting shortcut is to replace $\cos^2(nx)$ by its average value $\tfrac12$, which gives $\dfrac{1}{1+1/2}\displaystyle\int_0^\pi \sin x\,dx=\tfrac43$. Why is this wrong, and in which direction must the true answer differ?
