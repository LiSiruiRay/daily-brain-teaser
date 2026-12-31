# Answer: When |f| Only Sees |z|

## Key Idea / Intuition

On the circle $|z|=r$, write $f(re^{i\theta}) = \sum_n a_n r^n e^{in\theta}$. This is a superposition of "rotating vectors", one for each frequency $n$.

Squaring the modulus produces cross terms $a_{n+k}\overline{a_n}\,r^{2n+k}e^{ik\theta}$ at frequency $k$. These cross terms are exactly the wobbling of $|f|$ around the circle.

Rotational symmetry says every frequency-$k$ Fourier coefficient ($k\ge1$) vanishes on every circle. As $r$ varies, each such coefficient is a power series in $r$. A power series that vanishes identically has all coefficients zero, so every product $a_{n+k}\overline{a_n}$ is zero. Hence at most one Taylor coefficient of $f$ is nonzero, and $f$ is a single monomial.

---

## Formal Proof / Solution

**Step 1: Expand $|f|^2$ on a circle.**
Let $f(z)=\sum_{n\ge0} a_n z^n$ on $D(0,R)$, and fix $0<r<R$. Since $\sum_n |a_n| r^n<\infty$, the double series

$$
|f(re^{i\theta})|^2 = f\,\overline{f} = \sum_{n,m\ge 0} a_n\overline{a_m}\, r^{n+m} e^{i(n-m)\theta}
$$

converges absolutely and uniformly in $\theta$. We may therefore integrate term by term.

**Step 2: Compute the Fourier coefficients.**
For an integer $k\ge 1$, only the terms with $n-m=k$ survive integration against $e^{-ik\theta}$. Writing $n=m+k$ gives

$$
c_k(r) := \frac{1}{2\pi}\int_0^{2\pi} |f(re^{i\theta})|^2 e^{-ik\theta}\,d\theta
= \sum_{m\ge 0} a_{m+k}\,\overline{a_m}\; r^{2m+k}.
$$

**Step 3: Use the hypothesis.**
By assumption, $\theta\mapsto |f(re^{i\theta})|^2$ is constant. Every nonzero-frequency Fourier coefficient of a constant function vanishes, so

$$
c_k(r)=0 \qquad \text{for all } k\ge1,\ 0<r<R.
$$

**Step 4: Apply the identity theorem for power series.**
Fix $k \ge 1$ and set

$$
g_k(s) := \sum_{m\ge0} a_{m+k}\overline{a_m}\, s^{m}, \qquad\text{so that}\qquad c_k(r) = r^k\, g_k(r^2).
$$

The coefficients satisfy $|a_{m+k}\overline{a_m}|\le \big(\sum_j |a_j|\rho^j\big)^2\rho^{-2m-k}$ for any $\rho<R$. Hence $g_k$ converges on $|s|<R^2$. It vanishes for all $s\in(0,R^2)$, so all its Taylor coefficients are zero:

$$
a_{m+k}\,\overline{a_m} = 0 \qquad\text{for all } m\ge 0,\ k\ge 1.
$$

**Step 5: Conclude.**
Step 4 says that no two distinct indices $m < m+k$ can both carry nonzero coefficients. So either $f\equiv 0$ (take $c=0$), or exactly one coefficient $a_N$ is nonzero. Therefore

$$
f(z) = a_N z^N. \qquad\blacksquare
$$

---

## Alternative Proof (via harmonic functions)

Assume $f \not\equiv 0$. Write $f(z)=z^N g(z)$ with $g(0)\neq 0$. Since $|z^N|$ is itself radial, $|g|$ also depends only on $|z|$.

- **$g$ has no zeros.** If $g(z_0)=0$ with $z_0\ne0$, then $|g|=0$ on the whole circle $|z|=|z_0|$. That is a non-discrete zero set, which would force $g\equiv0$.
- **$\log|g|$ is radial and harmonic.** Since $g$ is zero-free on the simply connected disk, $\log|g|$ is harmonic there, and by assumption it is radial.
- **Radial harmonic functions are explicit.** In polar coordinates the Laplace equation for $u(r)$ reads $u''+u'/r=0$. Its solutions on $0<r<R$ are $u = \alpha+\beta\log r$.
- **Pin down the constants.** $\log|g|$ is continuous at $0$ with value $\log|g(0)|$, which is finite. So $\beta=0$ and $|g|$ is constant.
- **Finish.** By the open mapping theorem (or maximum modulus), $g$ is constant, and so $f = c z^N$.

---

## Answers to the Follow-ups

1. **One circle is not enough.** The Blaschke factor $B(z)=\dfrac{z-a}{1-\bar a z}$ with $0<|a|<1$ is holomorphic near $\overline{\mathbb D}$ and has $|B|=1$ on $|z|=1$, but it is not a monomial.

2. **A sequence $r_j\to0$ is enough.** In Step 4, $g_k$ vanishes at the points $s_j=r_j^2\to 0$. Since $0$ is an interior point of the disk of convergence, the identity theorem still forces $g_k\equiv 0$.
   So infinitely many symmetric circles shrinking to the center already force a monomial, while one circle does not.

3. **If $\operatorname{Re} f$ is radial, $f$ is constant.** $\operatorname{Re}f$ is a radial harmonic function, hence of the form $\alpha+\beta\log r$. Boundedness at $0$ gives $\beta=0$, so $\operatorname{Re} f$ is constant, and the open mapping theorem forces $f$ to be constant.
   The difference from the main problem: $\log|z^N| = N\log r$ is allowed to blow up at $0$ precisely because $|f|$ may vanish there, whereas $\operatorname{Re} f$ stays finite.
