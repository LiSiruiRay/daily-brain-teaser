# Answer: The Little End of the Stick

## Key Idea / Intuition

By symmetry, the smaller piece is just a uniform random variable on $[0,\tfrac12]$, so its average is $\tfrac14$ and the larger piece averages $\tfrac34$.

The ratio $S/(1-S)$ is a **convex** function of $S$. When the small piece is near $\tfrac12$, the ratio shoots up toward $1$ faster than linearly, and those cases pull the average up. So by Jensen's inequality, $\mathbb E[S/L]$ must exceed $\tfrac{1/4}{3/4} = \tfrac13$.

For the bonus, the event "every piece is longer than $t$" turns out to be a scaled-down copy of the whole space of break points. That makes its probability a perfect square, $(1-3t)^2$, and the expectation follows by integrating this tail probability.

---

## Formal Proof / Solution

### (a) Expected smaller piece

Let $U \sim \text{Unif}[0,1]$ be the break point. The smaller piece is
$$
S = \min(U, 1-U).
$$
For $0 \le s \le \tfrac12$, we have $S \le s$ exactly when $U \le s$ or $U \ge 1-s$, so
$$
P(S \le s) = 2s.
$$
Hence $S \sim \text{Unif}[0,\tfrac12]$, and
$$
\mathbb E[S] = \tfrac14, \qquad \mathbb E[L] = \mathbb E[1-S] = \tfrac34.
$$

### (b) Expected ratio

Since $S$ has density $2$ on $[0,\tfrac12]$,
$$
\mathbb E\!\left[\frac{S}{1-S}\right] = 2\int_0^{1/2} \frac{x}{1-x}\,dx .
$$
Write $\dfrac{x}{1-x} = -1 + \dfrac{1}{1-x}$. Then
$$
2\int_0^{1/2}\left(-1 + \frac{1}{1-x}\right)dx
= 2\Big[-x - \ln(1-x)\Big]_0^{1/2}
= 2\left(-\tfrac12 + \ln 2\right).
$$
Therefore
$$
\boxed{\mathbb E\!\left[\frac{S}{L}\right] = 2\ln 2 - 1 \approx 0.386.}
$$

**Comparison with the naive guess.** The naive guess was $\tfrac{\mathbb E[S]}{\mathbb E[L]} = \tfrac13 \approx 0.333$. The true answer is larger. This is Jensen's inequality: $g(x) = \dfrac{x}{1-x}$ satisfies
$$
g''(x) = \frac{2}{(1-x)^3} > 0 \quad \text{on } [0,\tfrac12],
$$
so $g$ is convex, and
$$
\mathbb E[g(S)] > g(\mathbb E[S]) = g(\tfrac14) = \tfrac13 .
$$
The moral: an average of ratios is not a ratio of averages.

### Bonus: shortest of three pieces

Let the two break points be i.i.d. uniform on $[0,1]$, and let the pieces have lengths $X_1, X_2, X_3$ with $X_1 + X_2 + X_3 = 1$. The vector $(X_1, X_2, X_3)$ is uniformly distributed on the simplex $\{x_i \ge 0,\ \sum x_i = 1\}$.

**Tail probability.** For $0 \le t \le \tfrac13$, the event $\{\min_i X_i > t\}$ is the smaller simplex $\{x_i > t,\ \sum x_i = 1\}$.

- Substitute $y_i = x_i - t$. This becomes $\{y_i > 0,\ \sum y_i = 1-3t\}$.
- That is a copy of the original simplex scaled by the factor $1-3t$.
- The simplex is $2$-dimensional, so areas scale by $(1-3t)^2$.

Hence
$$
P(\min X_i > t) = (1-3t)^2, \qquad 0 \le t \le \tfrac13 .
$$

**Expectation.** For a nonnegative random variable, $\mathbb E[M] = \int_0^\infty P(M > t)\,dt$. So
$$
\mathbb E[\min X_i] = \int_0^{1/3} (1-3t)^2\,dt
= \left[-\frac{(1-3t)^3}{9}\right]_0^{1/3}
= \boxed{\tfrac19}.
$$

**Sanity check.** With $n$ pieces, the same argument gives
$$
P(\min > t) = (1-nt)^{n-1}, \qquad \mathbb E[\min] = \frac{1}{n^2}.
$$
For $n = 2$ this gives $\tfrac14$, matching part (a).
