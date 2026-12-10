---
name: "The Cotangent That Counts the Integers"
type: "Complex Analysis"
tags: ["residue theorem", "cotangent trick", "series summation", "Basel problem", "Laurent expansion"]
date: "2026-12-10"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Stein & Shakarchi, Complex Analysis, Chapter 3, Exercise 12"
---
# The Cotangent That Counts the Integers

Let $u \in \mathbb{C}\setminus\mathbb{Z}$. Prove that

$$\sum_{n=-\infty}^{\infty} \frac{1}{(u+n)^2} \;=\; \frac{\pi^2}{\sin^2(\pi u)} .$$

Then let $u \to 0$ to deduce Euler's identity

$$\sum_{n=1}^{\infty}\frac{1}{n^2} = \frac{\pi^2}{6}.$$

*Hint:* The function $\pi\cot(\pi z)$ has a simple pole with residue $1$ at every integer. Use it as a weight in a contour integral.

---

**Field:** Complex Analysis (residue calculus)

**Why it is interesting:** The same trick sums many series in closed form. Multiply the function you want to sum by $\pi\cot \pi z$, integrate over a large contour, and read off the answer from the residues. It turns the Basel problem into a two-line Taylor expansion. It also shows that $\pi^2/\sin^2(\pi u)$ is the periodized version of $1/u^2$.

**Key trick:** Integrate $\dfrac{\pi\cot(\pi z)}{(u+z)^2}$ over squares that pass between the integers. The integral tends to $0$, so the residues sum to zero.

**Difficulty:** 2 / 5

**Source:** Stein & Shakarchi, *Complex Analysis*, Chapter 3, Exercise 12 (the deduction of $\zeta(2)$ is classical, going back to Euler).
