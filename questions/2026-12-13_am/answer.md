# Answer: The Correlations That Fall in Lockstep

## Key Idea / Intuition

The least-squares residual $y-\hat y$ is orthogonal to **every** predictor. So the residual $y - \alpha\hat y$ is $(1-\alpha)$ parts of $y$ plus $\alpha$ parts of something every $x_j$ is blind to. From each predictor's point of view, the residual is simply $(1-\alpha)y$. All the tied inner products therefore shrink by the same factor at the same rate.

Geometrically, the least-squares direction makes the **same angle** with every active predictor. Walking along it keeps every predictor equally "interesting." This is exactly the equiangular move that LAR makes at each step.

---

## Formal Proof / Solution

**Step 1: the inner products.** The normal equations say $X^\top(y - X\hat\beta) = 0$, that is, $\langle x_j, y-\hat y\rangle = 0$ for all $j$. Decompose the residual as
$$
y - u(\alpha) = y - \alpha \hat y = (1-\alpha)\,y + \alpha\,(y-\hat y).
$$
Taking the inner product with $x_j$ kills the second term:
$$
\langle x_j, y-u(\alpha)\rangle = (1-\alpha)\langle x_j, y\rangle .
$$
Hence
$$
\frac1N\,|\langle x_j, y-u(\alpha)\rangle| = (1-\alpha)\lambda \quad \text{for all } j.
$$

**Step 2: the correlations.** All vectors involved have mean zero, so correlation is the cosine of the angle. Since $\|x_j\| = \sqrt N$,
$$
\operatorname{corr}\bigl(x_j, y-u(\alpha)\bigr) = \frac{\langle x_j, y-u(\alpha)\rangle}{\sqrt N\,\|y-u(\alpha)\|}.
$$

To compute the norm, use the other decomposition $y-\alpha\hat y = (y-\hat y) + (1-\alpha)\hat y$. Its two pieces are orthogonal, because $\hat y \in \operatorname{col}(X)$ and $y - \hat y \perp \operatorname{col}(X)$. By Pythagoras,
$$
\|y-\alpha\hat y\|^2 = \mathrm{RSS} + (1-\alpha)^2\|\hat y\|^2 .
$$
Also $\|\hat y\|^2 = \|y\|^2 - \mathrm{RSS} = N - \mathrm{RSS}$. Substituting,
$$
\|y-\alpha\hat y\|^2 = (1-\alpha)^2 N + \bigl(1-(1-\alpha)^2\bigr)\mathrm{RSS}
= (1-\alpha)^2 N + \alpha(2-\alpha)\,\mathrm{RSS}.
$$
Therefore
$$
|\operatorname{corr}| = \frac{(1-\alpha)N\lambda}{\sqrt N\sqrt{(1-\alpha)^2 N + \alpha(2-\alpha)\mathrm{RSS}}}
= \frac{(1-\alpha)\lambda}{\sqrt{(1-\alpha)^2 + \frac{\alpha(2-\alpha)}{N}\mathrm{RSS}}} = \lambda(\alpha).
$$
This value is the same for all $j$.

**Step 3: monotonicity.** Put $t = 1-\alpha\in(0,1]$ and $c = \mathrm{RSS}/N \in [0,1]$. Then $\alpha(2-\alpha) = 1-t^2$, and
$$
\frac{\lambda(\alpha)}{\lambda} = \frac{t}{\sqrt{t^2 + c(1-t^2)}} = \frac{1}{\sqrt{1 + c\left(\frac{1}{t^2}-1\right)}} .
$$
Consider the two cases:
- **If $c>0$:** the ratio is strictly increasing in $t$. So $\lambda(\alpha)$ is strictly decreasing in $\alpha$, and it tends to $0$ as $t\to 0$, i.e. $\alpha \to 1$.
- **If $c=0$ (a perfect fit):** the correlation stays at $\lambda$ until the residual vanishes at $\alpha=1$.

**Step 4: the name.** Moving along the least-squares direction of the active set changes the angle between the residual and each active predictor at exactly the same rate. All active predictors stay tied for the "least angle" with the residual. LAR moves along this direction until some inactive predictor catches up in correlation, then adds it and repeats. The piecewise-linear structure follows from the linearity of $u(\alpha)$ above.

$\blacksquare$
