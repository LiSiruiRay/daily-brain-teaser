---
name: "The Staircase Polynomial Avoids the Unit Disk"
type: "Putnam"
tags: ["polynomials", "roots", "triangle inequality", "Eneström–Kakeya", "complex numbers", "telescoping"]
date: "2026-12-18"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Putnam 2018 B2; solutions by K. Kedlaya and L. Ng (materials/putnam/2018s.pdf)"
---
# The Staircase Polynomial Avoids the Unit Disk

Let $n$ be a positive integer, and let

$$
f_n(z) = n + (n-1)z + (n-2)z^2 + \cdots + 2z^{n-2} + z^{n-1}.
$$

Prove that $f_n$ has **no roots** in the closed unit disk $\{z \in \mathbb{C} : |z| \le 1\}$.

*(Putnam 2018, B2)*

---

**Field:** Complex analysis / algebra (polynomials)

**Why it's interesting:** The coefficients form a descending staircase $n, n-1, \dots, 1$. That decreasing shape alone keeps every root outside the unit disk. Direct estimates on $f_n$ fail, because the constant term $n$ is far smaller than the sum of the other coefficients, $\tfrac{n(n-1)}{2}$. One algebraic move removes the difficulty. This is a special case of the **Eneström–Kakeya theorem**.

**Hint (if you want one):** What happens to a staircase of coefficients when you multiply by $(1-z)$?

**Estimated difficulty:** 2 / 5

**Source:** Putnam 2018 B2. Solutions by Kiran Kedlaya and Lenny Ng (`materials/putnam/2018s.pdf`).
