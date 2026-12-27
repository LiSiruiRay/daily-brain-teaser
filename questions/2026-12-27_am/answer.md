# Answer: Why Benjamini–Hochberg Controls the False Discovery Rate Exactly

## Key Idea / Intuition

The BH threshold $\alpha k/M$ grows linearly in the number of rejections $k$. This linear growth exactly cancels the $1/k$ in the ratio $V/R$.

To use this, look at a single true null $j$ and ask: "how many rejections would there be if $p_j$ were set to $0$?" Call that number $k$. It depends only on the *other* p-values, so it is independent of $p_j$. Once $k$ is frozen:
- $p_j$ is rejected exactly when $p_j\le \alpha k/M$, which happens with probability $\alpha k/M$;
- dividing by $R=k$ gives a contribution of $\alpha/M$, regardless of $k$.

Each true null therefore contributes $\alpha/M$ to the FDR, and summing over the $M_0$ true nulls gives $\alpha M_0/M$. This is a leave-one-out (or "freeze the rest") argument.

---

## Formal Proof / Solution

**Warm-up.** We have $V/\max(R,1)\le \mathbf 1\{V\ge1\}$, because $V\le R$. Taking expectations gives $\mathrm{FDR}\le\mathrm{FWER}$. If all nulls are true, then $V=R$, so $V/\max(R,1)=\mathbf 1\{V\ge1\}$ and the two rates are equal.

**Step 1: Counting reformulation.** Let $N(t)=\#\{i: p_i\le t\}$. Then $p_{(k)}\le t$ if and only if $N(t)\ge k$. Hence
$$
R=\max\{k\ge 1:\ N(\alpha k/M)\ge k\}\quad(\text{or }0).
$$
Hypothesis $i$ is rejected if and only if $p_i\le \alpha R/M$.

**Step 2: Leave-one-out count.** Fix a true null $j\in\mathcal H_0$. Let $N^{(j)}$ and $R^{(j)}$ be the same quantities computed after replacing $p_j$ by $0$. Two facts follow:
- $R^{(j)}$ is a function of $(p_i)_{i\ne j}$ only, so it is independent of $p_j$.
- $R^{(j)}\ge1$, since $N^{(j)}(\alpha/M)\ge1$.

Also, $N^{(j)}(t)=N(t)$ whenever $t\ge p_j$.

**Claim.** For each $k\ge1$,
$$
\{\,j\text{ rejected},\ R=k\,\}=\{\,p_j\le \alpha k/M,\ R^{(j)}=k\,\}.
$$

*Proof of the claim.* Suppose $p_j\le\alpha k/M$, where $k$ is either $R$ (for $\subseteq$) or $R^{(j)}$ (for $\supseteq$). For every $k'\ge k$ we have $\alpha k'/M\ge p_j$, so
$$
N(\alpha k'/M)=N^{(j)}(\alpha k'/M)\quad\text{for all }k'\ge k.
$$
So the conditions "$N(\alpha k'/M)\ge k'$" and "$N^{(j)}(\alpha k'/M)\ge k'$" agree for every $k'\ge k$.

Since both $R$ and $R^{(j)}$ are defined as the *largest* index satisfying the condition:
- if $R=k$, then $R^{(j)}=k$;
- if $R^{(j)}=k$, then $R=k$.

Finally, $j$ is rejected exactly when $p_j\le \alpha R/M=\alpha k/M$. $\square$

**Step 3: Compute each null's contribution.** On the event $\{V\ge1\}$ we have $R\ge1$, so
$$
\frac{V}{\max(R,1)}=\sum_{j\in\mathcal H_0}\frac{\mathbf 1\{j\text{ rejected}\}}{R}.
$$
For a fixed $j\in\mathcal H_0$, apply the claim, then use the independence of $p_j$ and $R^{(j)}$ and the fact that $p_j\sim U(0,1)$:
$$
\mathbb E\!\left[\frac{\mathbf 1\{j\text{ rej.}\}}{R}\right]
=\sum_{k=1}^{M}\frac1k\Pr\!\big(p_j\le \tfrac{\alpha k}{M},\,R^{(j)}=k\big)
=\sum_{k=1}^{M}\frac1k\cdot\frac{\alpha k}{M}\cdot\Pr(R^{(j)}=k).
$$
The factor $k$ cancels, leaving
$$
\frac{\alpha}{M}\sum_{k=1}^{M}\Pr(R^{(j)}=k)=\frac{\alpha}{M}.
$$
The last sum equals $1$ because $R^{(j)}\ge1$ always.

**Step 4: Sum over true nulls.**
$$
\mathrm{FDR}=\sum_{j\in\mathcal H_0}\frac{\alpha}{M}=\frac{M_0}{M}\,\alpha\le\alpha. \qquad\blacksquare
$$

**Remarks.**
- The non-null p-values never entered the computation beyond being frozen inside $R^{(j)}$. This is why signal strength and their mutual dependence are irrelevant.
- The exact factor $M_0/M$ motivates "adaptive BH", which estimates $\pi_0=M_0/M$ and runs BH at level $\alpha/\hat\pi_0$ to regain power.
- Compare with Bonferroni, which controls FWER using the threshold $\alpha/M$. BH instead uses the threshold $\alpha k/M$, which rises with $k$. This is far more permissive when there are many true signals, yet it still controls the proportion of false discoveries.
