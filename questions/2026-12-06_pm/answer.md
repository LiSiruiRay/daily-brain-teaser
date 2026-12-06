# Answer: Gradient Descent Secretly Chooses the Smallest Solution

## Key Idea / Intuition

Every gradient $X^\top(\cdots)$ is a combination of the rows of $X$. Gradient descent therefore **can only move inside the row space** of $X$. It never touches the null-space directions, which are exactly the directions along which the data cannot distinguish one solution from another.

Starting from $0$, the iterates stay in the row space forever. There is exactly one interpolating solution in the row space, and it is orthogonal to all the "wasted" null-space components. That solution is the shortest one.

In short, the regularization is implicit: it comes from the geometry of the algorithm and its initialization, not from any penalty term. This is a toy version of why over-parameterized models trained by gradient methods can still generalize.

---

## Formal Proof / Solution

**Notation.** Let $\mathcal{R} = \operatorname{range}(X^\top) \subseteq \mathbb{R}^p$ be the row space and $\mathcal{N} = \ker X$ the null space. We have the orthogonal decomposition $\mathbb{R}^p = \mathcal{R} \oplus \mathcal{N}$.

Let $P = X^\top (XX^\top)^{-1} X$. This is the orthogonal projector onto $\mathcal{R}$. Note that $XX^\top$ is invertible because $\operatorname{rank} X = N$.

### Step 1: Iterates stay in an affine copy of the row space

Each update adds $-\eta X^\top(X\beta_t - y) \in \mathcal{R}$. By induction,

$$
\beta_t \in \beta_0 + \mathcal{R} \quad \text{for all } t, \qquad\text{equivalently}\qquad (I-P)\beta_t = (I-P)\beta_0 .
$$

So the null-space component of $\beta_t$ is frozen at its initial value.

### Step 2: The residual converges to zero

Let $r_t = X\beta_t - y \in \mathbb{R}^N$. Multiplying the update by $X$ gives

$$
r_{t+1} = (I - \eta\, XX^\top)\, r_t .
$$

The matrix $XX^\top$ is symmetric positive definite, with eigenvalues $\sigma_1^2, \dots, \sigma_N^2 \in (0, \sigma_{\max}^2]$. Hence the eigenvalues $1 - \eta\sigma_i^2$ of $I - \eta XX^\top$ satisfy

$$
|1 - \eta \sigma_i^2| < 1 \quad \text{when } 0 < \eta < 2/\sigma_{\max}^2 .
$$

Therefore $r_t \to 0$ geometrically, which means $X\beta_t \to y$.

### Step 3: The iterates themselves converge

Write $\beta_t - \beta_0 \in \mathcal{R}$. On $\mathcal{R}$ the projector $P$ acts as the identity, so

$$
\beta_t - \beta_0 = P(\beta_t - \beta_0) = X^\top (XX^\top)^{-1}\, X(\beta_t - \beta_0) \;\longrightarrow\; X^\top (XX^\top)^{-1}(y - X\beta_0).
$$

Hence

$$
\boxed{\;\lim_{t\to\infty} \beta_t = \beta_0 + X^\top (XX^\top)^{-1}(y - X\beta_0) = (I-P)\beta_0 + \beta^\star\;}
$$

### Step 4: $\beta^\star$ is the minimum-norm interpolant

The vector $\beta^\star = X^\top(XX^\top)^{-1}y$ lies in $\mathcal{R}$ and satisfies $X\beta^\star = y$.

Every interpolant has the form $\beta = \beta^\star + n$ with $n \in \mathcal{N}$. Since $\mathcal{R} \perp \mathcal{N}$, Pythagoras gives

$$
\|\beta\|^2 = \|\beta^\star\|^2 + \|n\|^2 \ \ge\ \|\beta^\star\|^2 ,
$$

with equality iff $n = 0$. So $\beta^\star$ is the unique minimum-norm interpolant. It is also the only interpolant lying in $\mathcal{R}$.

### Answers

**(a)** With $\beta_0 = 0$, Step 3 gives $\beta_t \to \beta^\star$, the minimum-norm interpolant.

For the ridge connection, use the identity $(X^\top X + \lambda I)^{-1}X^\top = X^\top (XX^\top + \lambda I)^{-1}$. This is the "$p \gg N$ shortcut". It gives

$$
\hat\beta_\lambda = X^\top (XX^\top + \lambda I)^{-1} y \;\xrightarrow{\lambda\to 0^+}\; X^\top (XX^\top)^{-1} y = \beta^\star .
$$

**(b)** In general the limit is $(I-P)\beta_0 + \beta^\star$. This is the interpolant closest to $\beta_0$, i.e., the orthogonal projection of $\beta_0$ onto the affine solution set $\{X\beta = y\}$. The null-space part of the initialization is never forgotten, which is why initialization matters in over-parameterized models.

### Bonus: early stopping behaves like ridge

Let $X = UDV^\top$ be the SVD, with left singular vectors $u_i$, right singular vectors $v_i$, and singular values $\sigma_i$. Start at $\beta_0 = 0$ and compare the coefficients along each $v_i$:

$$
\text{GD after } t \text{ steps: } \Big(1 - (1-\eta\sigma_i^2)^t\Big)\frac{u_i^\top y}{\sigma_i},
\qquad
\text{ridge: } \frac{\sigma_i^2}{\sigma_i^2+\lambda}\,\frac{u_i^\top y}{\sigma_i}.
$$

Both formulas fill in large-$\sigma_i$ directions first and small-$\sigma_i$ directions last. So stopping gradient descent at iteration $t$ acts roughly like ridge with $\lambda \sim 1/(\eta t)$.
