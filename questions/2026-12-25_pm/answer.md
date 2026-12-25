# Answer: Power Sums That Grow Too Slowly

## Key Idea / Intuition

The even power sums $\sum a_i^{2k}$ behave like **moments of a positive measure**: they are sums of nonnegative terms weighted by $a_i^2$. Moments of a positive measure are log-convex, which is another way of saying that a variance cannot be negative. The values $2, 4, 6$ for $m = 2, 4, 6$ grow linearly, so they are "too concave" to be moments. In fact the three conditions for $m=2,4,6$ already contradict each other, and the conditions for $m=1$ and all odd $m$ are never used.

---

## Formal Solution

**Answer: No.**

**Step 0: Convergence.** Suppose such a sequence exists. Since $\sum a_i^2 = 2$ converges, $a_i \to 0$. So all the even-power series are series of nonnegative terms, and they converge (to $4$ and $6$ for $m=4,6$). This means we may manipulate them freely.

**Step 1: Cauchy–Schwarz.** Write $a_i^4 = |a_i|\cdot|a_i|^3$. Then

$$\Big(\sum_i a_i^4\Big)^2 = \Big(\sum_i |a_i|\,|a_i|^3\Big)^2 \le \Big(\sum_i a_i^2\Big)\Big(\sum_i a_i^6\Big).$$

**Step 2: Plug in.** The hypothesis for $m = 2, 4, 6$ gives

$$4^2 = 16 \le 2 \cdot 6 = 12,$$

which is a contradiction. Hence no such sequence exists. $\blacksquare$

---

## The Same Argument as "Variance Cannot Be Negative"

Put weights $w_i = a_i^2/2$. These are nonnegative and satisfy $\sum w_i = 1$, so they define a probability distribution. Let $X$ take the value $a_i^2$ with probability $w_i$. Then

$$\mathbb{E}[X] = \tfrac12\sum a_i^4 = 2, \qquad \mathbb{E}[X^2] = \tfrac12 \sum a_i^6 = 3,$$

so

$$\operatorname{Var}(X) = 3 - 2^2 = -1 < 0,$$

which is impossible.

---

## Remarks

- **General principle.** For any nonnegative weights, $k \mapsto \log \sum a_i^{2k}$ is convex. This is Hölder's inequality, or equivalently log-convexity of moments. The sequence $\log(2k)$ is strictly concave, so it fails this test. The conditions $\sum a_i^{2k} = 2k$ are inconsistent for *any* three consecutive values of $k$, since $(2k)^2 > (2k-2)(2k+2)$.
- **What would be possible.** Power sums that grow at least exponentially, such as $\sum a_i^m = c^m$, are easy to realize: take $a_1 = c$ and all other terms $0$. The obstruction here is the *slow, sub-exponential* growth of the prescribed values.
- **Moment problems.** This is a baby case of the Hamburger/Stieltjes moment problem. A sequence is a moment sequence only if certain Hankel matrices are positive semidefinite. Here the $2\times 2$ minor $\begin{vmatrix} 2 & 4 \\ 4 & 6\end{vmatrix} = -4 < 0$ already fails.
