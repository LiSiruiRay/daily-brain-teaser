---
name: "Hadamard's Three Circles via a Powers Trick"
type: "Complex Analysis"
tags: ["maximum modulus principle", "three circles theorem", "log-convexity", "branch avoidance", "interpolation"]
date: "2026-12-03"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Classical (Hadamard's three circles theorem)"
---
# Hadamard's Three Circles via a Powers Trick

Let $f$ be holomorphic on a neighborhood of the closed annulus
$$A=\{\,z: 1\le |z|\le 4\,\}.$$
Suppose
$$|f(z)|\le 1 \ \text{ on } |z|=1, \qquad |f(z)|\le 8 \ \text{ on } |z|=4 .$$

**(a)** The maximum modulus principle only gives $|f(z)|\le 8$ on the middle circle $|z|=2$. Show the much better bound
$$|f(z)|\le 2\sqrt2 \qquad\text{for } |z|=2 .$$

**(b)** Prove the general statement, **Hadamard's three circles theorem**. Let $f$ be holomorphic near $r_1\le |z|\le r_2$, where $0<r_1<r_2$. Set $M(r)=\max_{|z|=r}|f(z)|$. Then
$$\log M(r)\ \text{ is a convex function of } \log r .$$
Equivalently, if $\log r=(1-t)\log r_1+t\log r_2$ with $t\in[0,1]$, then
$$M(r)\le M(r_1)^{1-t}\,M(r_2)^{t}.$$

*Hint-free challenge:* the natural idea is to divide by $z^{3/2}$. That function is not single-valued on the annulus. How can you get around this?
