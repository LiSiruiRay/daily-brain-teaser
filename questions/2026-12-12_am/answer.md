# Answer: The Integral That Swallows Its Own Square Root

## Key Idea / Intuition

The quantity $x+\sqrt{1+x^2}$ is $e^{\operatorname{arsinh} x}$. Substituting for it directly linearizes the problem: if $u = x+\sqrt{1+x^2}$, then $1/u = \sqrt{1+x^2}-x$. Subtracting gives $x = \tfrac12(u - 1/u)$ with no square root left. In the new variable the integrand becomes a sum of two powers of $u$, and the answer is the average of two elementary power integrals.

---

## Formal Proof / Solution

**Step 1: The substitution.** Let $u = x + \sqrt{1+x^2}$. This map is increasing from $[0,\infty)$ onto $[1,\infty)$. Rationalizing gives
$$
\frac1u = \frac{1}{x+\sqrt{1+x^2}} = \sqrt{1+x^2} - x .
$$
Subtracting this from $u$:
$$
u - \frac1u = 2x \quad\Longrightarrow\quad x = \frac12\left(u - \frac1u\right), \qquad dx = \frac12\left(1 + \frac{1}{u^2}\right)du .
$$

**Step 2: Transform the integral.**
$$
I_n = \int_1^\infty u^{-n}\cdot \frac12\left(1+u^{-2}\right)du
= \frac12\int_1^\infty \left(u^{-n} + u^{-n-2}\right)du .
$$

**Step 3: Evaluate.** For $n>1$ both pieces converge:
$$
I_n = \frac12\left(\frac{1}{n-1} + \frac{1}{n+1}\right) = \frac12\cdot\frac{2n}{n^2-1} = \boxed{\dfrac{n}{n^2-1}}.
$$

**Check ($n=2$):** $I_2 = 2/3$. This is consistent with the tail behaviour: for large $x$ the integrand is about $(2x)^{-2}$, which is integrable. For $n\le 1$ the integrand decays no faster than $(2x)^{-1}$, so the integral diverges, matching the pole at $n=1$.

**Hyperbolic viewpoint.** Put $x=\sinh t$. Then $x+\sqrt{1+x^2}=e^{t}$ and $dx=\cosh t\,dt$, so
$$
I_n=\int_0^\infty e^{-nt}\cosh t\,dt=\frac12\left(\frac{1}{n-1}+\frac{1}{n+1}\right).
$$
This is the same computation, since $u=e^t$.

**Moral.** When an integrand contains $x+\sqrt{x^2\pm 1}$, substitute for the whole expression rather than for $x$. Its reciprocal is its conjugate, so the inverse map is rational and the square root disappears. This is Euler's substitution in disguise.
