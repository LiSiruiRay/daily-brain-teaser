# Answer: The Integral That Undoes Its Own Square Root

## Key Idea / Intuition

The expression $u = x+\sqrt{1+x^2}$ has a conjugate, $\sqrt{1+x^2}-x$, and the product of the two is exactly $1$. So the conjugate is just $1/u$, and $x$ can be solved for without any square roots: $x=\tfrac12(u-u^{-1})$. Another way to say this is that $x+\sqrt{1+x^2}=e^{t}$ when $x=\sinh t$. In that language the problem is a Laplace transform of $\cosh t$, which gives the answer $\dfrac{n}{n^2-1}$.

---

## Formal Proof / Solution

**Step 1: The substitution.**
Let $u = x+\sqrt{1+x^2}$. Then
$$
\left(\sqrt{1+x^2}+x\right)\left(\sqrt{1+x^2}-x\right) = (1+x^2)-x^2 = 1,
$$
so $\sqrt{1+x^2}-x = \dfrac1u$.

Subtracting the two expressions gives
$$
x=\frac12\left(u-\frac1u\right),\qquad dx = \frac12\left(1+\frac1{u^2}\right)du.
$$

The map $x\mapsto u$ is increasing. It sends $x=0$ to $u=1$, and $u\to\infty$ as $x\to\infty$.

**Step 2: Integrate.**
For $n>1$,
$$
I_n=\int_1^\infty u^{-n}\cdot \frac12\left(1+u^{-2}\right)du
=\frac12\int_1^\infty \left(u^{-n}+u^{-n-2}\right)du.
$$

Both integrals converge because $n>1$:
$$
I_n=\frac12\left(\frac{1}{n-1}+\frac{1}{n+1}\right)=\frac{n}{n^2-1}.
$$

**Step 3: The case $n=2$.**
$$
\boxed{I_2=\frac{2}{3}},\qquad \boxed{I_n=\frac{n}{n^2-1}\ \ (n>1).}
$$

**Alternative view (hyperbolic).**
Put $x=\sinh t$. Then $\sqrt{1+x^2}=\cosh t$ and $x+\sqrt{1+x^2}=\sinh t+\cosh t=e^{t}$. Also $dx=\cosh t\,dt$, so
$$
I_n=\int_0^\infty e^{-nt}\cosh t\,dt = \mathcal{L}\{\cosh t\}(n) = \frac{n}{n^2-1}.
$$
This is the Laplace transform of $\cosh$ evaluated at $s=n$.

**Sanity checks.**
- As $n\to1^+$, $I_n\to\infty$. This is expected: for large $x$ the integrand behaves like $(2x)^{-1}$, which is not integrable.
- As $n\to\infty$, $I_n\sim 1/n$. This is also expected: near $x=0$ we have $(x+\sqrt{1+x^2})^{-n}\approx e^{-nx}$, whose integral is $1/n$.
