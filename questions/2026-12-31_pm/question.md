---
name: "When |f| Only Sees |z|"
type: "Complex Analysis"
tags: ["power series", "Fourier coefficients", "identity theorem", "radial harmonic functions", "monomials"]
date: "2026-12-31"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# When $|f|$ Only Sees $|z|$

**Field:** Complex Analysis
**Estimated difficulty:** 2 / 5

Let $0 < R \le \infty$ and let $f$ be holomorphic on the disk $D(0,R)=\{|z|<R\}$. Suppose the modulus of $f$ is **rotationally symmetric**:

$$
|z| = |w| < R \quad\Longrightarrow\quad |f(z)| = |f(w)|.
$$

Prove that $f$ is a monomial:

$$
f(z) = c\,z^{N} \qquad \text{for some } c\in\mathbb{C},\ N\in\{0,1,2,\dots\}.
$$

**Follow-up questions (try them after the main problem):**

1. Is it enough to assume that $|f|$ is constant on a **single** circle $|z| = r_0$?
2. Is it enough to assume that $|f|$ is constant on each circle $|z| = r_j$ for a sequence of radii $r_j \to 0$?
3. What happens if instead $\operatorname{Re} f$ depends only on $|z|$?

---

**Why it is interesting.**
The monomials $z^N$ obviously have this property. The surprise is that nothing else does. Even $1+z$, which is about as tame as a function can be, fails: on each circle its modulus "beats" as two rotating terms drift in and out of phase. The cleanest proof reads $|f|^2$ on a circle as a Fourier series. Two different powers of $z$ always leave a nonzero oscillating cross term, and a power-series identity argument shows these cross terms can never cancel each other out.
