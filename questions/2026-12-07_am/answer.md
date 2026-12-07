# Answer: Two Steps Forward, One Step Back: Rearranging the Alternating Harmonic Series

## Key Idea / Intuition

The series converges only conditionally. The positive terms alone diverge, and so do the negative terms alone. Rearranging does not change which terms are summed. It changes how fast we use up the positive terms compared with the negative ones.

If we take $p$ positive terms for every $q$ negative terms, then after $m$ blocks we have used the odd reciprocals up to index about $2pm$ and the even reciprocals up to index about $2qm$. Compared with the balanced ordering, we have eaten an "extra" stretch of positive terms $1/(2k-1)$ for $qm < k \le pm$. That stretch behaves like $\tfrac12\int_{qm}^{pm}\frac{dx}{x} = \tfrac12\ln\frac pq$, a constant that does not vanish. The divergent $\ln m$ parts and Euler's $\gamma$ cancel, and only this ratio survives.

---

## Formal Proof / Solution

We work directly with the general case $(p, q)$. Part (a) is the special case $p=2$, $q=1$.

### Step 1: Partial sums at the end of each block

Let $S_N$ be the $N$-th partial sum of the rearranged series. After $m$ complete blocks, $N = (p+q)m$, and

$$S_{(p+q)m} = \sum_{k=1}^{pm}\frac{1}{2k-1} \;-\; \sum_{k=1}^{qm}\frac{1}{2k}.$$

### Step 2: Express both sums with harmonic numbers

The even part is simple:

$$\sum_{k=1}^{n}\frac{1}{2k} = \tfrac12 H_n.$$

The odd part equals all reciprocals up to $2n$ minus the even ones:

$$\sum_{k=1}^{n}\frac{1}{2k-1} = H_{2n} - \tfrac12 H_n.$$

Therefore

$$S_{(p+q)m} = H_{2pm} - \tfrac12 H_{pm} - \tfrac12 H_{qm}.$$

### Step 3: Apply the asymptotics $H_n = \ln n + \gamma + o(1)$

$$
\begin{aligned}
S_{(p+q)m} &= \big(\ln(2pm) + \gamma\big) - \tfrac12\big(\ln(pm)+\gamma\big) - \tfrac12\big(\ln(qm)+\gamma\big) + o(1)\\
&= \ln 2 + \ln p + \ln m - \tfrac12\ln p - \tfrac12 \ln m - \tfrac12 \ln q - \tfrac12\ln m + o(1)\\
&= \ln 2 + \tfrac12\ln\frac{p}{q} + o(1).
\end{aligned}
$$

The $\ln m$ terms cancel, since $1 - \tfrac12 - \tfrac12 = 0$. The $\gamma$ terms cancel for the same reason.

### Step 4: The whole sequence of partial sums converges

For general $N$, choose $m$ with $(p+q)m \le N < (p+q)(m+1)$. Then $S_N$ differs from $S_{(p+q)m}$ by at most $p+q$ terms. Each of those terms has absolute value at most $1/(2\min(pm,qm)) \to 0$, so

$$|S_N - S_{(p+q)m}| \le \frac{p+q}{2\min(p,q)\,m} \to 0.$$

Hence $S_N \to \ln 2 + \tfrac12 \ln\frac pq$. This proves **(b)**.

### Step 5: The special case

For $p = 2$, $q = 1$:

$$1 + \frac13 - \frac12 + \frac15 + \frac17 - \frac14 + \cdots = \ln 2 + \tfrac12\ln 2 = \boxed{\tfrac32\ln 2}.$$

This proves **(a)**.

### Remarks

- **Sanity check.** Rudin shows directly that this particular rearrangement has sum strictly greater than $5/6$, while $\ln 2 \approx 0.693 < 5/6$. So the sum has genuinely changed.
- **Connection to Riemann's theorem.** By choosing densities $p/q$, or more generally any limiting ratio $\rho$ of positive to negative terms used, we get $\ln 2 + \tfrac12\ln\rho$. As $\rho$ ranges over $(0,\infty)$, this covers every real number. This gives a concrete, quantitative version of the Riemann rearrangement theorem for this series.
- **Taking one negative term for every four positive terms** gives $\ln 2 + \tfrac12 \ln 4 = 2\ln 2 = \ln 4$.
