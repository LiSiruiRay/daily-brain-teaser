---
name: "An Elliptic Function Cannot Have Just One Simple Pole"
type: "Complex Analysis"
tags: ["elliptic functions", "residue theorem", "double periodicity", "contour integration", "complex torus"]
date: "2026-12-24"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Stein & Shakarchi, Complex Analysis, Chapter 9 (Elliptic Functions), §1"
---
# An Elliptic Function Cannot Have Just One Simple Pole

Let $\omega_1, \omega_2 \in \mathbb{C}$ be linearly independent over $\mathbb{R}$, and let $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ be the lattice they generate.

A function $f$ is **elliptic** with respect to $\Lambda$ if it is meromorphic on $\mathbb{C}$ and doubly periodic:
$$
f(z+\omega_1) = f(z), \qquad f(z+\omega_2) = f(z) \qquad \text{for all } z.
$$

**Question.** Does there exist an elliptic function that has exactly one pole modulo $\Lambda$, and whose pole is simple? Equivalently, can such a function have exactly one simple pole in each period parallelogram?

**Bonus.** Let $f$ be a nonconstant elliptic function. Show that every value $c \in \mathbb{C}$ is taken the same number of times in a period parallelogram, counted with multiplicity. That number is the number of poles of $f$, again counted with multiplicity.

*(Hint-free attempt: about 5 minutes. Think about what happens on the boundary of a period parallelogram.)*

---

**Field:** Complex Analysis (elliptic functions)

**Why it's interesting:** This is the first structural fact in the theory of elliptic functions. It explains why the Weierstrass function $\wp$ must have a double pole: nothing simpler can exist. Geometrically, it says a complex torus cannot be mapped biholomorphically onto the Riemann sphere. A one-line contour argument here encodes a topological obstruction (genus $1$ versus genus $0$).

**Key technique:** Integrate around a period parallelogram. Opposite sides cancel by periodicity.

**Difficulty:** 2 / 5

**Source:** Stein & Shakarchi, *Complex Analysis*, Chapter 9 (Elliptic Functions), §1.
