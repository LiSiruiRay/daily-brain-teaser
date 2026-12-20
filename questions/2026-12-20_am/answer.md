# Answer: The Lasso Fit Is Unique Even When the Lasso Isn't

## Key Idea / Intuition

The loss depends on $\beta$ only through the fit $u = X\beta$, and as a function of $u$ it is a strictly convex bowl. The penalty is convex, though not strictly.

Suppose two solutions had different fits. Averaging them would strictly lower the loss, because the bowl is strictly convex. It would not raise the penalty, because the penalty is convex. The average would then beat the optimum, which is impossible. So the fit is forced to be unique, even when $\beta$ is not.

Once the fit, and hence the residual, is unique, everything that depends only on the residual is unique too. This includes the KKT "correlations" $x_j^\top \hat r$, and those correlations dictate the signs.

---

## Formal Proof / Solution

### 1. Existence and non-uniqueness

**Existence.** We have $f(\beta) \ge \lambda\|\beta\|_1$, so $f(\beta)\to\infty$ as $\|\beta\|\to\infty$. The function $f$ is also continuous. Therefore $f$ attains its minimum on a large enough closed ball, and that minimum is global.

**Non-uniqueness example.** Duplicate a column: let $X = [\,x \;\; x\,]$ with $\|x\|_2 = 1$.

- The fit is $X\beta = (\beta_1+\beta_2)\,x$.
- The penalty satisfies $|\beta_1|+|\beta_2| \ge |\beta_1+\beta_2|$, with equality iff $\beta_1, \beta_2$ do not have opposite signs.

So for a fixed sum $b = \beta_1 + \beta_2$, the best we can do is take same-sign splits. The problem then reduces to the one-dimensional problem $\min_b \tfrac12\|y - b x\|^2 + \lambda |b|$. Its solution is the soft threshold

$$
\hat b = \operatorname{sign}(x^\top y)\,\big(|x^\top y| - \lambda\big)_+ .
$$

Every split $\hat\beta = (t\hat b,\,(1-t)\hat b)$ with $t \in [0,1]$ is a minimizer. When $\hat b \neq 0$, this is a whole segment of solutions.

(Contrast: ridge would pick the single symmetric split $t = 1/2$, because its penalty is strictly convex.)

### 2. Uniqueness of the fit and of the $\ell_1$ norm

Let $\beta^{(1)}, \beta^{(2)}$ both be minimizers with value $f^\star$. Suppose, for contradiction, that $u_1 = X\beta^{(1)} \ne X\beta^{(2)} = u_2$. Set $\bar\beta = \tfrac12(\beta^{(1)} + \beta^{(2)})$.

- **Loss term.** The map $u \mapsto \tfrac12\|y-u\|^2$ is strictly convex, and $u_1 \neq u_2$. Hence
$$
\tfrac12\|y - X\bar\beta\|^2 \;<\; \tfrac12\cdot\tfrac12\|y-u_1\|^2 + \tfrac12\cdot\tfrac12\|y-u_2\|^2 .
$$
- **Penalty term.** By convexity (the triangle inequality),
$$
\|\bar\beta\|_1 \le \tfrac12\|\beta^{(1)}\|_1 + \tfrac12\|\beta^{(2)}\|_1 .
$$

Adding these gives $f(\bar\beta) < \tfrac12 f^\star + \tfrac12 f^\star = f^\star$. This contradicts optimality. Hence $X\beta^{(1)} = X\beta^{(2)}$.

The two solutions therefore have the same squared-error term. They also have the same total value $f^\star$. So their penalties agree, giving $\lambda\|\beta^{(1)}\|_1 = \lambda\|\beta^{(2)}\|_1$. Since $\lambda>0$, the $\ell_1$ norms are equal. $\blacksquare$

(Also, the solution set is convex, since it is the set of minimizers of a convex function.)

### 3. Consequences via the KKT conditions

The optimality condition for the lasso is $0 \in \partial f(\hat\beta)$. Written out, this says

$$
X^\top (y - X\hat\beta) = \lambda\, s, \qquad s_j \in
\begin{cases}
\{\operatorname{sign}(\hat\beta_j)\} & \hat\beta_j \neq 0,\\
[-1,1] & \hat\beta_j = 0.
\end{cases}
$$

By part 2, the residual $\hat r = y - X\hat\beta$ is the same for every solution. So the vector $c = X^\top \hat r$ is also solution-independent.

**(a) Signs are consistent.** If some solution has $\hat\beta_j \neq 0$, the KKT condition gives $\operatorname{sign}(\hat\beta_j) = c_j/\lambda$, a fixed number that is $\pm 1$. Every solution that is nonzero in coordinate $j$ must therefore carry the same sign, namely $\operatorname{sign}(c_j)$. A coordinate cannot be positive in one solution and negative in another.

**(b) Strictly-inside correlations kill coordinates.** If $|c_j| < \lambda$, then $|s_j| < 1$. This is impossible when $\hat\beta_j \ne 0$, since then $|s_j| = 1$. Hence $\hat\beta_j = 0$ in every solution.

The only coordinates that can vary across solutions are those in the "equicorrelation set" $\{j : |x_j^\top \hat r| = \lambda\}$. Even there, they can only vary among values of a single fixed sign. $\blacksquare$

---

### Why this is interesting

- It cleanly separates **prediction** from **interpretation**. The lasso's predictions are always well defined, but which variables it "selects" can be ambiguous, as with duplicated or collinear features.
- The core argument (strict convexity in $X\beta$ plus convexity in $\beta$) is short. It applies to any strictly convex loss composed with a linear map plus a convex penalty.
- This is the starting point for results on when the lasso solution is unique. One sufficient condition is that the columns of $X$ are in general position (Tibshirani, 2013). It is also why LARS and path algorithms track a well-defined residual and equicorrelation set (ESL §3.4.4, §3.8).
