# Answer: Data Piling: When Every Class Collapses to a Single Point

## Key Idea / Intuition

Asking every point of a class to land at one value is a system of $N$ **linear equations**, $\alpha + \beta^\top x_i = y_i$. The unknowns $(\alpha,\beta)$ number $p+1 > N$. So the system is underdetermined and has a whole affine family of exact solutions.

Rescaling the solution shows the gap between the piles is $2/\|\beta\|$. Maximizing the gap is therefore the same as finding the **minimum-norm interpolating solution**.

The SVM solves the same problem with the equalities $y_i(\alpha+\beta^\top x_i)=1$ relaxed to inequalities $\ge 1$. Relaxing constraints can only help, so the SVM margin is at least as large.

---

## Formal Proof / Solution

**Step 0: Piling directions are exactly interpolating linear fits.**

Suppose $u$ is a piling direction, with $u^\top x_i = a$ on class $+1$ and $u^\top x_i = b$ on class $-1$, where $a \ne b$. Set
$$\beta = \frac{2u}{a-b}, \qquad \alpha = 1 - \frac{2a}{a-b}.$$
Then $\alpha + \beta^\top x_i = y_i$ for every $i$.

Conversely, suppose $(\alpha,\beta)$ solves
$$\alpha + \beta^\top x_i = y_i \quad (i=1,\dots,N). \tag{$*$}$$
Then $u = \beta/\|\beta\|$ gives $u^\top x_i = (y_i-\alpha)/\|\beta\|$, which takes exactly two values. Here $\beta \neq 0$, because $\beta=0$ would force $\alpha = +1$ and $\alpha=-1$ simultaneously.

The gap between the two piles is
$$\frac{(1-\alpha)-(-1-\alpha)}{\|\beta\|} = \frac{2}{\|\beta\|}.$$

**(a) Infinitely many directions.**

Write $(*)$ as $A\binom{\alpha}{\beta} = y$ with $A = [\mathbf 1 \;\; X] \in \mathbb{R}^{N\times(p+1)}$.

Affine independence of the $x_i$ means exactly that $A$ has rank $N$. Hence $(*)$ is solvable, and its solution set $S$ is an affine subspace of dimension $p+1-N \ge 1$.

Next, the map $(\alpha,\beta)\mapsto\beta$ is injective on $S$. Indeed, if two solutions shared the same $\beta$, their difference would be $(\alpha_1 - \alpha_2,\,0)$ with $(\alpha_1-\alpha_2)\mathbf 1 = 0$, so $\alpha_1 = \alpha_2$.

So the set $B$ of feasible $\beta$'s is an affine subspace of dimension $\ge 1$ that does not contain $0$. Any affine line not through the origin meets infinitely many rays from the origin. This gives infinitely many directions $u=\beta/\|\beta\|$.

(When $p = N-1$, the set $S$ is a single point, so there is only one direction up to sign.)

**(b) The maximal piling direction.**

By Step 0, maximizing the gap $2/\|\beta\|$ means solving
$$\min \|\beta\| \quad \text{subject to} \quad \alpha\mathbf 1 + X\beta = y.$$

To eliminate $\alpha$, center the data. Let $X_c = X - \mathbf 1\bar x^\top$ and $\gamma = \alpha + \bar x^\top\beta$. The constraint becomes $X_c\beta + \gamma \mathbf 1 = y$.

Since $\mathbf 1^\top X_c = 0$, summing the equations gives $\gamma = \bar y$. The constraint therefore reduces to
$$X_c\beta = y - \bar y\mathbf 1.$$

This system is consistent. The matrix $X_c$ has rank $N-1$, so its column space is all of $\mathbf 1^\perp$, which contains $y-\bar y \mathbf 1$.

The minimum-norm solution is unique, being the projection of $0$ onto a nonempty affine subspace. It is
$$\hat\beta_{\text{MDP}} = X_c^{+}(y-\bar y\mathbf 1),$$
where $X_c^{+}$ is the Moore–Penrose pseudoinverse. This is the least-squares fit with the smallest norm among all zero-residual fits.

Its direction $\hat u = \hat\beta_{\text{MDP}}/\|\hat\beta_{\text{MDP}}\|$ is the unique (up to sign) **maximal data piling direction**. The maximal gap is $2/\|\hat\beta_{\text{MDP}}\|$.

**(c) Comparison with the SVM.**

The hard-margin SVM solves
$$\min \|\beta\| \quad\text{s.t.}\quad y_i(\alpha+\beta^\top x_i) \ge 1 \;\;\forall i,$$
and its margin (the gap between the two supporting hyperplanes) is $2/\|\hat\beta_{\text{SVM}}\|$.

Because $y_i^2 = 1$, the constraint $(*)$ is equivalent to $y_i(\alpha+\beta^\top x_i) = 1$ for all $i$. So the data piling problem is the SVM problem with every inequality forced to be an equality. Its feasible set is a subset of the SVM's feasible set, which gives
$$\|\hat\beta_{\text{SVM}}\| \le \|\hat\beta_{\text{MDP}}\| \quad\Longrightarrow\quad \text{SVM margin} \;\ge\; \text{maximal piling gap}.$$

The SVM optimum is unique. So equality holds iff $\hat\beta_{\text{MDP}}$ is itself SVM-optimal, that is, iff the SVM solution has **all** constraints active (every training point is a support vector).

Geometrically, the SVM only needs the extreme points of each class to sit on the boundary. Data piling insists that every point does, which wastes room.

**Moral.** With $p \ge N$, perfect training separation is automatic. It holds even for coin-flip labels on noise features, so on its own it says nothing about generalization. The minimum-norm interpolant, which is also the $\lambda\downarrow 0$ limit of ridge-regularized LDA, is the most "spread out" of these degenerate solutions. The SVM does strictly better unless every point is a support vector.

**Source:** Hastie, Tibshirani & Friedman, *The Elements of Statistical Learning*, 2nd ed., Exercises 18.8–18.9 (data piling, after Ahn & Marron, 2005).
