# Answer: Limits of Injective Holomorphic Maps Stay Injective

## Key Idea / Intuition

Zeros of holomorphic functions are **stable** under uniform perturbation: the argument principle counts them by an integer-valued contour integral, and an integer that depends continuously on $n$ cannot jump. If the limit $f$ took a value twice, at $a$ and $b$, then the second zero of $f - f(a)$ near $b$ would survive in $f_n - f_n(a)$ for large $n$. That would give a second preimage of $f_n(a)$, contradicting injectivity of $f_n$. Real functions have no such rigidity: a zero of $h - c$ can appear out of nothing, for example along a flat piece, so injectivity is easily lost in the limit.

---

## Formal Proof / Solution

### (a) Hurwitz-type argument

Suppose $f$ is not constant, and suppose for contradiction that $f(a) = f(b)$ for some $a \neq b$ in $\Omega$.

**Step 1: Set up functions with a zero at $b$.** Define
$$g(z) = f(z) - f(a), \qquad g_n(z) = f_n(z) - f_n(a).$$
Then $g_n \to g$ uniformly on compact subsets of $\Omega$, since $f_n(a) \to f(a)$.

**Step 2: Isolate the zero at $b$.** The function $g$ is holomorphic and non-constant on the connected set $\Omega$, so its zeros are isolated. Choose a closed disk $\overline{D} = \overline{D(b,r)} \subset \Omega$ such that:
- $a \notin \overline{D}$, and
- $g \neq 0$ on $\partial D$.

Let $\delta = \min_{\partial D} |g| > 0$.

**Step 3: Apply Rouché.** By uniform convergence on the compact set $\partial D$, for large $n$
$$|g_n(z) - g(z)| < \delta \le |g(z)| \qquad (z \in \partial D).$$
By Rouché's theorem, $g_n$ and $g$ have the same number of zeros in $D$. Since $g(b) = 0$, this number is at least $1$. So there is $z_n \in D$ with $g_n(z_n) = 0$, that is,
$$f_n(z_n) = f_n(a).$$

**Step 4: Contradiction.** Since $a \notin \overline{D}$, we have $z_n \neq a$. This contradicts the injectivity of $f_n$. Hence $f$ is injective. $\blacksquare$

(Equivalently, without Rouché: $g_n' \to g'$ uniformly on $\partial D$ by Weierstrass's theorem. So $\frac{1}{2\pi i}\oint_{\partial D} \frac{g_n'}{g_n}\,dz \to \frac{1}{2\pi i}\oint_{\partial D}\frac{g'}{g}\,dz \ge 1$. These are integers, so they eventually agree.)

### (b) Both alternatives occur, and the real analogue fails

- **Constant limit:** $f_n(z) = z/n$ is injective and converges uniformly on compacts to $0$.
- **Injective limit:** $f_n(z) = z + 1/n$ converges to $z$.

**Real counterexample.** Let
$$\varphi(x) = \begin{cases} 0, & x \le 0,\\ e^{-1/x}, & x > 0,\end{cases}$$
which is $C^\infty$ and nondecreasing. Set $h_n(x) = \varphi(x) + x/n$.

- Each $h_n$ is smooth with $h_n' \ge 1/n > 0$, so $h_n$ is strictly increasing and hence injective.
- $h_n \to \varphi$ uniformly on compact sets.
- The limit $\varphi$ is smooth and nonconstant, but it is not injective, since it vanishes on all of $(-\infty, 0]$.

What fails in the real case is the counting step. Real zeros are not counted by any integer-valued continuous invariant, so they can be created or destroyed under small perturbations.

### (c) $z^2$ is not such a limit

On the unit disk, $z^2$ is non-constant but not injective, since $(\tfrac12)^2 = (-\tfrac12)^2$. By (a), it cannot be a locally uniform limit of injective holomorphic maps.

A complementary view: injective holomorphic $f_n$ have $f_n' \neq 0$ everywhere, and $f_n' \to f'$ locally uniformly. By Hurwitz's theorem a limit of nowhere-vanishing holomorphic functions is either nowhere vanishing or identically zero. For $z^2$, however, $f'(z) = 2z$ has an isolated zero at $0$, which is impossible.

**Why this matters:** This is exactly the step in the proof of the **Riemann Mapping Theorem** that ensures the extremal function, obtained via Montel's theorem as a limit of injective maps, is still injective.
