# Answer: The Integral That Is Secretly a Quotient Rule

## Key Idea / Intuition

The odd exponent $-1-\tfrac1n$ is the clue. Differentiating $(1+x^n)^{-1/n}$ raises the exponent by exactly $-1$. So the integrand looks like something left over after the quotient rule. Indeed, $\dfrac{x}{(1+x^n)^{1/n}}$ differentiates to exactly the integrand, because the two quotient-rule terms combine as $(1+x^n) - x^n = 1$.

A second way to see it: factor out $x^n$. Then the integrand becomes a pure power of $1 + x^{-n}$ times the derivative of $x^{-n}$, which integrates instantly.

Either way the answers are $I_n = 2^{-1/n}$ and $J_n = 1$, for every $n$.

---

## Formal Proof / Solution

**Method 1: Guess the antiderivative.**

Let $F(x) = \dfrac{x}{(1+x^n)^{1/n}} = x\,(1+x^n)^{-1/n}$. By the product rule,

$$
F'(x) = (1+x^n)^{-1/n} + x\cdot\left(-\tfrac1n\right)(1+x^n)^{-1/n-1}\cdot n x^{n-1}.
$$

Factor out $(1+x^n)^{-1-1/n}$:

$$
F'(x) = (1+x^n)^{-1-\frac1n}\Big[(1+x^n) - x^n\Big] = (1+x^n)^{-1-\frac1n}.
$$

So $F$ is an antiderivative of the integrand. Therefore

$$
I_n = F(1) - F(0) = \frac{1}{2^{1/n}} - 0 = 2^{-1/n}.
$$

For the bonus, note $F(x) = \left(\dfrac{x^n}{1+x^n}\right)^{1/n} \to 1$ as $x \to \infty$. Hence

$$
J_n = \lim_{x\to\infty} F(x) - F(0) = 1.
$$

**Method 2: Substitution (how one might discover it).**

For $x>0$, write $1+x^n = x^n(1+x^{-n})$. Then

$$
(1+x^n)^{-1-\frac1n} = x^{-n-1}\,(1+x^{-n})^{-1-\frac1n}.
$$

Substitute $u = 1 + x^{-n}$, so $du = -n\,x^{-n-1}\,dx$. When $x$ runs from $0$ to $1$, $u$ runs from $\infty$ down to $2$. This gives

$$
I_n = \frac1n\int_2^\infty u^{-1-\frac1n}\,du = \frac1n\cdot\Big[-n\,u^{-1/n}\Big]_2^\infty = 2^{-1/n}.
$$

Over $[0,\infty)$, $u$ runs from $\infty$ down to $1$, which gives $J_n = 1^{-1/n} = 1$.

**Checks.**
- $n=1$: $\int_0^1 (1+x)^{-2}\,dx = 1 - \tfrac12 = \tfrac12 = 2^{-1}$. ✓
- $n=2$: $\int_0^1 (1+x^2)^{-3/2}\,dx = \Big[\tfrac{x}{\sqrt{1+x^2}}\Big]_0^1 = \tfrac{1}{\sqrt2}$. ✓
- $n\to\infty$: the integrand tends to $1$ on $[0,1)$, and $2^{-1/n}\to 1$. ✓

**Remark.** The fact that $J_n = 1$ for every $n$ has a probabilistic reading. The function $G(x) = F(x) = \left(\frac{x^n}{1+x^n}\right)^{1/n}$ increases from $0$ to $1$ on $[0,\infty)$. So it is a cumulative distribution function, and the integrand is its density. Seen this way, $J_n = 1$ just says the density integrates to $1$.

$$
\boxed{I_n = 2^{-1/n}, \qquad J_n = 1.}
$$
