# Answer: The Integral That Picks Out 1/n!

## Key Idea / Intuition

The combination $e^{\cos\theta}$ together with $\pm\sin\theta$ inside a trigonometric function is the signature of $e^{e^{\pm i\theta}} = e^{\cos\theta}\,e^{\pm i\sin\theta}$. So the integrand is the real part of $e^{in\theta}\,e^{e^{-i\theta}}$. That is a power series in $e^{-i\theta}$, multiplied by the single Fourier mode $e^{in\theta}$. Integrating over a full period keeps only the constant Fourier mode, so the integral picks out exactly one Taylor coefficient of $e^z$, namely $1/n!$.

In (c), flipping the sign gives $e^{e^{+i\theta}}$, which has only *nonnegative* frequencies. Multiplying by $e^{in\theta}$ with $n \ge 1$ pushes every frequency strictly above $0$, so nothing survives and the integral is $0$.

---

## Formal Proof / Solution

**Step 1: Rewrite as the real part of a complex exponential.**

Since $\cos(n\theta - \sin\theta) = \operatorname{Re}\, e^{i(n\theta - \sin\theta)}$, we have

$$
e^{\cos\theta}\cos(n\theta - \sin\theta)
= \operatorname{Re}\!\left[e^{in\theta}\, e^{\cos\theta - i\sin\theta}\right]
= \operatorname{Re}\!\left[e^{in\theta}\, e^{e^{-i\theta}}\right].
$$

**Step 2: Expand in a series.**

Apply $e^{w} = \sum_{k\ge 0} w^k/k!$ with $w = e^{-i\theta}$:

$$
e^{in\theta}\, e^{e^{-i\theta}} = \sum_{k=0}^{\infty} \frac{e^{i(n-k)\theta}}{k!}.
$$

Each term has modulus at most $1/k!$, so the series converges uniformly on $[0,2\pi]$ (Weierstrass M-test). We may therefore integrate term by term.

**Step 3: Use orthogonality of Fourier modes.**

For an integer $m$,

$$
\int_0^{2\pi} e^{im\theta}\,d\theta =
\begin{cases} 2\pi, & m = 0,\\ 0, & m \neq 0. \end{cases}
$$

Only the term with $k = n$ survives:

$$
\int_0^{2\pi} e^{in\theta}\, e^{e^{-i\theta}}\,d\theta = \frac{2\pi}{n!}.
$$

This value is already real. Taking real parts gives

$$
\boxed{\,I_n = \frac{2\pi}{n!}\,}.
$$

**(a)** In particular, $I_3 = \dfrac{2\pi}{3!} = \dfrac{\pi}{3}$.

As a sanity check, the case $n=0$ gives $I_0 = \int_0^{2\pi} e^{\cos\theta}\cos(\sin\theta)\,d\theta = 2\pi$. This is the mean value property: $e^z$ averaged over the unit circle equals its value at the center, $e^0 = 1$.

**(c)** With the plus sign,

$$
e^{\cos\theta}\cos(n\theta + \sin\theta)
= \operatorname{Re}\!\left[e^{in\theta}\, e^{e^{i\theta}}\right]
= \operatorname{Re}\sum_{k=0}^{\infty} \frac{e^{i(n+k)\theta}}{k!}.
$$

For $n \ge 1$, every exponent satisfies $n + k \ge 1$, so every term integrates to $0$:

$$
\boxed{\,J_n = 0 \quad (n \ge 1).\,}
$$

---

### Alternative view: a residue computation

Set $z = e^{i\theta}$, so $d\theta = \dfrac{dz}{iz}$. Then

$$
\int_0^{2\pi} e^{in\theta} e^{e^{-i\theta}}\,d\theta
= \oint_{|z|=1} z^{n}\, e^{1/z}\,\frac{dz}{iz}
= \frac{1}{i}\oint_{|z|=1} z^{n-1} e^{1/z}\,dz.
$$

The function $e^{1/z}$ has an essential singularity at $0$. To find the residue, we need the coefficient of $z^{-1}$ in

$$
z^{n-1}\sum_{k\ge0}\frac{z^{-k}}{k!}.
$$

That coefficient comes from $k = n$ and equals $1/n!$. Hence the contour integral is $\dfrac{1}{i}\cdot 2\pi i\cdot\dfrac{1}{n!} = \dfrac{2\pi}{n!}$, as before.

For $J_n$, the integrand becomes $z^{n-1}e^{z}$, which is entire when $n \ge 1$. Cauchy's theorem then gives $0$ immediately.

**Moral:** $\displaystyle \frac{1}{2\pi}\int_0^{2\pi} e^{\cos\theta}\cos(n\theta - \sin\theta)\,d\theta$ is a "Fourier-coefficient extractor" for $e^z$. The same trick reads off the $n$-th Taylor coefficient of any entire function $f$ via $\dfrac{1}{2\pi}\displaystyle\int_0^{2\pi} \operatorname{Re}\!\left[e^{in\theta} f(e^{-i\theta})\right]d\theta$, when the coefficients are real.
