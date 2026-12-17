---
name: "The Logarithm That Won't Go Away"
type: "Complex Analysis"
tags: ["harmonic conjugate", "punctured plane", "residue", "flux", "logarithmic conjugation"]
date: "2026-12-17"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Folklore; cf. Axler–Bourdon–Ramey, Harmonic Function Theory (Logarithmic Conjugation Theorem)"
---
# The Logarithm That Won't Go Away

Let $\Omega = \mathbb{C}\setminus\{0\}$.

**(a)** Show that $u(z) = \log|z|$ is harmonic on $\Omega$ but is **not** the real part of any holomorphic function on $\Omega$.

**(b)** Show that $\log|z|$ is the *only* obstruction. Every real harmonic function $u$ on $\Omega$ can be written as

$$u(z) = c\,\log|z| + \operatorname{Re} F(z)$$

for some real constant $c$ and some holomorphic $F$ on $\Omega$.

*Hint:* For a real $C^2$ function $u$, look at $g = u_x - i\,u_y$.

---

**Field:** Complex Analysis (harmonic functions)

**Why it's interesting:** On a simply connected domain every harmonic function is the real part of a holomorphic function. Puncture the plane once and this fails, but only by exactly one function, $\log|z|$. That single number $c$ measures the hole in the domain. It is the first cohomology of the punctured plane, seen through complex analysis. The same statement holds for any annulus. It is known as the *Logarithmic Conjugation Theorem*.

**Estimated difficulty:** 3/5
