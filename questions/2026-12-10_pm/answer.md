# Answer: The Bernoulli Numbers Only Look Small

## Key Idea / Intuition

A power series converges in the largest disk where the function stays holomorphic. Its coefficients therefore decay exactly like $R^{-n}$, where $R$ is the distance to the nearest singularity.

The function $\frac{z}{e^z-1}$ looks innocent on $\mathbb{R}$, but $e^z=1$ at $z=2\pi i k$. The nearest bad points are $\pm 2\pi i$, so $\frac{B_n}{n!}$ shrinks only like $(2\pi)^{-n}$.

Multiplying back by $n!$, which beats every exponential, forces $B_{2m}$ to blow up. If you subtract the two nearest poles explicitly, what remains is holomorphic on a bigger disk. Its contribution is negligible, so the poles alone give the leading term.

---

## Formal Proof / Solution

**Step 1: Locate the singularities.**

Let $f(z)=\dfrac{z}{e^z-1}$. The zeros of $e^z-1$ are $z_k=2\pi i k$ for $k\in\mathbb{Z}$, and they are all simple since $(e^z)'=e^z\neq 0$.

- At $z=0$ the numerator also vanishes. Hence $f$ has a removable singularity there, with $f(0)=1$.
- For $k\ne 0$, $f$ has a genuine simple pole at $z_k$, with residue

$$
\operatorname{Res}_{z_k} f=\frac{z_k}{e^{z_k}}=z_k=2\pi i k\neq 0 .
$$

So $f$ is holomorphic on $|z|<2\pi$, and it has poles on the circle $|z|=2\pi$.

**Step 2: Part (a).**

The Taylor series of a holomorphic function converges on the largest open disk about $0$ on which the function is holomorphic. It cannot converge on any larger disk, because a power series converging there would define a function that is bounded near $\pm 2\pi i$. That is impossible at a pole.

So the radius of convergence is exactly $R=2\pi$. By Cauchy–Hadamard,

$$
\limsup_{n\to\infty}\left|\frac{B_n}{n!}\right|^{1/n}=\frac{1}{2\pi}.
$$

**Step 3: Part (b), the quick version.**

The odd coefficients vanish for $n\ge 3$, because $f(z)+\tfrac z2=\tfrac z2\coth\tfrac z2$ is even. So the limsup in (a) is attained along even indices.

Fix $0<r<\frac1{2\pi}$. Then $|B_{2m}|\ge (2m)!\,r^{2m}$ for infinitely many $m$. Since $n!\,r^n\to\infty$ faster than any exponential, $|B_{2m}|$ is unbounded and super-exponential along a subsequence. Step 4 upgrades this to *all* $m$.

**Step 4: Part (c), subtracting the nearest poles.**

The principal parts of $f$ at $\pm 2\pi i$ are

$$
\frac{2\pi i}{z-2\pi i}\quad\text{and}\quad \frac{-2\pi i}{z+2\pi i}.
$$

Define

$$
g(z)=f(z)-\frac{2\pi i}{z-2\pi i}+\frac{2\pi i}{z+2\pi i}.
$$

The poles at $\pm 2\pi i$ are now removed. The next singularities are at $\pm 4\pi i$, so $g$ is holomorphic on $|z|<4\pi$. Cauchy's estimates on the circle $|z|=3\pi$ show that the Taylor coefficients of $g$ satisfy

$$
|c_n|\le \frac{C}{(3\pi)^n}.
$$

Now expand the two pole terms as geometric series:

$$
\frac{2\pi i}{z-2\pi i}=-\frac{1}{1-\frac{z}{2\pi i}}=-\sum_{n\ge0}\Big(\frac{z}{2\pi i}\Big)^n,
\qquad
\frac{-2\pi i}{z+2\pi i}=-\sum_{n\ge0}\Big(\frac{-z}{2\pi i}\Big)^n.
$$

Adding them, the odd powers cancel. For the even powers $z^{2m}$ we get the coefficient

$$
-2\Big(\frac{1}{2\pi i}\Big)^{2m}=\frac{2(-1)^{m+1}}{(2\pi)^{2m}}.
$$

Therefore

$$
\frac{B_{2m}}{(2m)!}=\frac{2(-1)^{m+1}}{(2\pi)^{2m}}+O\!\left(\frac{1}{(3\pi)^{2m}}\right),
$$

and the error is relatively negligible because $(2/3)^{2m}\to 0$. Hence

$$
\boxed{\,B_{2m}\sim (-1)^{m+1}\,\frac{2\,(2m)!}{(2\pi)^{2m}}\,}
$$

In particular:

- The signs strictly alternate.
- By Stirling, $|B_{2m}|\sim 4\sqrt{\pi m}\,\big(\tfrac{m}{\pi e}\big)^{2m}$, which tends to $\infty$ super-exponentially. This settles (b) for all $m$.

**Sanity check:** for $m=10$, the formula gives $2\cdot 20!/(2\pi)^{20}\approx 529.1$. The true value is $|B_{20}|=\tfrac{174611}{330}\approx 529.1$.

---

## Remark: All Poles at Once Give Euler's Formula

Subtract *all* principal parts $\frac{2\pi i k}{z-2\pi i k}$ for $k\neq 0$. Combined with the fact that $f(z)+\frac z2$ is bounded on suitable large contours avoiding the poles, this yields the exact identity

$$
\frac{B_{2m}}{(2m)!}=\frac{2(-1)^{m+1}}{(2\pi)^{2m}}\sum_{k\ge1}\frac1{k^{2m}}
\quad\Longleftrightarrow\quad
\zeta(2m)=\frac{(-1)^{m+1}(2\pi)^{2m}B_{2m}}{2\,(2m)!}.
$$

With $B_2=\tfrac16$ this gives $\zeta(2)=\frac{\pi^2}{6}$.

Each pole $2\pi i k$ contributes exactly the term $k^{-2m}$. The nearest pair contributes $k=1$, which is the dominant term found in Step 4.
