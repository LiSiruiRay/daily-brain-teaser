# Answer: The Integral Fourier Hands You for Free

## Key Idea / Intuition

The function $\frac{1}{1+x^2}$ is, up to a constant, the Fourier transform of the two-sided exponential $e^{-|t|}$. That transform is very easy to compute, since it reduces to integrating two exponentials. Fourier inversion says the transform runs in both directions. So the hard integral, the Fourier transform of $\frac1{1+x^2}$, follows from the easy one by reading the identity backwards.

In probability language, the Laplace density $\tfrac12 e^{-|t|}$ has characteristic function $\frac1{1+x^2}$. Duality then gives the characteristic function of the Cauchy distribution: $e^{-|t|}$.

---

## Formal Proof / Solution

**Step 1: The easy direction.**
Let $f(t)=e^{-|t|}$. It is continuous and lies in $L^1(\mathbb R)$. Its Fourier transform is

$$
\hat f(\xi)=\int_{-\infty}^{\infty} e^{-|t|}e^{-i\xi t}\,dt
=\int_0^\infty e^{-(1+i\xi)t}\,dt+\int_0^\infty e^{-(1-i\xi)t}\,dt.
$$

Evaluating each piece gives

$$
\hat f(\xi)=\frac{1}{1+i\xi}+\frac{1}{1-i\xi}
=\frac{2}{1+\xi^{2}}.
$$

**Step 2: Run it backwards.**
Both $f$ and $\hat f$ are in $L^1$, and $f$ is continuous. So the Fourier inversion formula holds at every point $t$:

$$
e^{-|t|}=\frac{1}{2\pi}\int_{-\infty}^{\infty}\hat f(\xi)\,e^{i\xi t}\,d\xi
=\frac{1}{\pi}\int_{-\infty}^{\infty}\frac{e^{i\xi t}}{1+\xi^{2}}\,d\xi .
$$

The weight $\frac1{1+\xi^2}$ is even and $\sin(\xi t)$ is odd in $\xi$, so the sine part integrates to zero. What remains is

$$
J(t)=\int_{-\infty}^{\infty}\frac{\cos(t\xi)}{1+\xi^{2}}\,d\xi=\pi e^{-|t|}.
$$

**Step 3: Specialize.**
Put $t=1$ and use evenness of the integrand to halve the range:

$$
\boxed{\displaystyle\int_0^\infty\frac{\cos x}{1+x^2}\,dx=\frac{\pi}{2e}}.
$$

**Cross-check by residues.**
Integrate $\frac{e^{iz}}{1+z^2}$ over a large upper semicircle. On the arc, $|e^{iz}|\le 1$ and the integrand is $O(R^{-2})$, so the arc contributes nothing in the limit. The only enclosed pole is at $z=i$, so

$$
\int_{-\infty}^{\infty}\frac{e^{ix}}{1+x^2}\,dx = 2\pi i\cdot\frac{e^{-1}}{2i}=\frac{\pi}{e}.
$$

This agrees with Step 3.

**Bonus: why the corner at $t=0$?**
We found $J(t)=\pi e^{-|t|}$, which is not differentiable at $0$. If we tried to differentiate under the integral sign, we would get

$$
J'(t)=-\int_{-\infty}^{\infty}\frac{x\sin(tx)}{1+x^2}\,dx .
$$

The factor $\frac{x}{1+x^2}\sim\frac1x$ is not absolutely integrable, so the interchange is not justified.

In fact, this integral behaves like the Dirichlet integral $\int\frac{\sin(tx)}{x}\,dx=\pi\,\mathrm{sgn}(t)$. It therefore jumps from $+\pi$ to $-\pi$ as $t$ crosses $0$. That jump is exactly the jump of $J'(t)=-\pi\,\mathrm{sgn}(t)\,e^{-|t|}$.

The general principle is that smoothness and decay trade places under the Fourier transform. The integrand decays only like $x^{-2}$, which permits roughly one derivative of $J$, but not two. The kink in $J$ is the shadow of the slow decay of $\frac1{1+x^2}$.

**A probabilistic bonus.**
The result says the standard Cauchy distribution has characteristic function $\varphi(t)=e^{-|t|}$. It follows that the average of $n$ i.i.d. Cauchy variables has characteristic function

$$
\varphi(t/n)^n=e^{-|t|},
$$

so the average is again standard Cauchy. Averaging Cauchy samples gains nothing, and the law of large numbers fails.
