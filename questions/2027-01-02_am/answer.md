# Answer: Fast Wiggles Become Their Average

## Key Idea / Intuition

A rapidly oscillating periodic factor $g(nx)$ behaves, against any slowly varying weight $f(x)$, like the constant $\bar g$, its average over one period. On each tiny period-cell, $f$ is essentially constant, and $g(nx)$ runs through exactly one full cycle. This is the "weak limit equals the mean" principle, and the Riemann–Lebesgue lemma is the special case $\bar g=0$. So the limit equals $\bar g\cdot\int_0^\pi\sin x\,dx = 2\bar g$.

The trap is that we must average the whole function $\frac{1}{1+\cos^2 t}$, not plug in the average of $\cos^2 t$. Since $u\mapsto \frac1{1+u}$ is convex, Jensen's inequality says the true average is *larger* than $\frac1{1+1/2}=\frac23$.

---

## Formal Proof / Solution

**Step 1: The averaging lemma.**

Let $g(t)=\dfrac{1}{1+\cos^2 t}$. It is continuous and has period $\pi$, so $g(nx)$ has period $\pi/n$. Split $[0,\pi]$ into the $n$ cells

$$
I_k=\left[\tfrac{k\pi}{n},\tfrac{(k+1)\pi}{n}\right],\qquad k=0,\dots,n-1.
$$

On each cell $g(nx)$ completes exactly one period. Substituting $t=nx$ gives

$$
\int_{I_k} g(nx)\,dx=\frac1n\int_0^{\pi}g(t)\,dt=\frac{\pi}{n}\,\bar g,
\qquad \bar g:=\frac1\pi\int_0^\pi g(t)\,dt .
$$

Now let $f(x)=\sin x$ and pick any point $x_k\in I_k$. Let $\omega(\delta)$ be the modulus of continuity of $f$ (for $\sin$, we can take $\omega(\delta)\le\delta$). Since $0<g\le 1$,

$$
\left|\int_0^\pi f(x)g(nx)\,dx-\sum_{k=0}^{n-1} f(x_k)\int_{I_k}g(nx)\,dx\right|
\le \sum_k \int_{I_k}|f(x)-f(x_k)|\,dx\le \pi\,\omega(\pi/n)\to0 .
$$

The remaining sum is a Riemann sum:

$$
\sum_{k=0}^{n-1} f(x_k)\,\frac{\pi}{n}\,\bar g \;\longrightarrow\; \bar g\int_0^\pi f(x)\,dx .
$$

Therefore

$$
L=\bar g\int_0^\pi \sin x\,dx = 2\bar g .
$$

**Step 2: Compute the average $\bar g$.**

The function $g$ is symmetric about $t=\pi/2$, so

$$
\int_0^\pi\frac{dt}{1+\cos^2 t}=2\int_0^{\pi/2}\frac{dt}{1+\cos^2 t}.
$$

Divide the numerator and denominator by $\cos^2 t$, and use $\sec^2 t = 1+\tan^2 t$:

$$
\frac{1}{1+\cos^2 t}=\frac{\sec^2 t}{\sec^2 t+1}=\frac{\sec^2 t}{\tan^2 t+2}.
$$

Substituting $u=\tan t$:

$$
2\int_0^{\infty}\frac{du}{u^2+2}=2\cdot\frac{1}{\sqrt2}\cdot\frac{\pi}{2}=\frac{\pi}{\sqrt2}.
$$

Hence $\bar g=\dfrac{1}{\pi}\cdot\dfrac{\pi}{\sqrt2}=\dfrac1{\sqrt2}$.

**Step 3: Conclude.**

$$
\boxed{L=\frac{2}{\sqrt2}=\sqrt2\approx1.414}
$$

**About the trap.** The shortcut computes $\dfrac{1}{1+\overline{\cos^2}}=\dfrac23$. However, averaging does not commute with the nonlinear map $u\mapsto\frac1{1+u}$. Because this map is convex, Jensen's inequality gives

$$
\overline{\left(\tfrac{1}{1+\cos^2}\right)}\;\ge\;\tfrac{1}{1+\overline{\cos^2}}.
$$

Indeed $\tfrac1{\sqrt2}\approx0.707>\tfrac23\approx0.667$, so the true answer $\sqrt2$ exceeds the naive $\tfrac43$, as predicted.

This is exactly the subtlety behind homogenization theory: weak limits commute with linear operations but not with nonlinear ones.

**General statement.** If $f\in L^1[a,b]$ and $g$ is bounded, measurable, and $T$-periodic, then

$$
\int_a^b f(x)\,g(nx)\,dx\;\to\;\left(\frac1T\int_0^T g\right)\int_a^b f .
$$

Taking $g(t)=\sin t$ recovers the Riemann–Lebesgue lemma.
