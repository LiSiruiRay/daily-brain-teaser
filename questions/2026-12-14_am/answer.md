# Answer: Steinhaus's Theorem: Differences of a Fat Set Fill an Interval

## Key Idea / Intuition

Slide a copy of $A$ against itself and track the overlap $\varphi(t) = m\big(A \cap (A+t)\big)$.

- At $t = 0$ the overlap is all of $A$, so it is positive.
- Translation is continuous in $L^1$, so the overlap cannot collapse to zero instantly. It stays positive for all small shifts $t$.
- If $A$ and $A + t$ overlap, then some point is both $a$ and $b + t$ with $a, b \in A$. Hence $t = a - b \in A - A$.

For part (b), a subgroup is closed under differences, so $H - H = H$. Once $H$ contains a small interval around $0$, adding that interval to itself repeatedly covers all of $\mathbb{R}$.

---

## Formal Proof / Solution

### Part (a)

**Step 0: Reduce to finite measure.** Since $m(A) = \lim_N m(A \cap [-N, N])$, some $A_N = A \cap [-N,N]$ has $0 < m(A_N) < \infty$. Because $A_N - A_N \subset A - A$, we may assume $0 < m(A) < \infty$. Then $\mathbf 1_A \in L^1(\mathbb{R})$.

**Step 1: The overlap function.** Define
$$\varphi(t) = m\big(A \cap (A+t)\big) = \int_{\mathbb{R}} \mathbf 1_A(x)\,\mathbf 1_A(x - t)\,dx .$$
Then $\varphi(0) = m(A) > 0$.

**Step 2: $\varphi$ is continuous.** Write $\tau_t g(x) = g(x - t)$. Since $0 \le \mathbf 1_A \le 1$,
$$|\varphi(t) - \varphi(s)| \le \int \big|\tau_t \mathbf 1_A - \tau_s \mathbf 1_A\big|\,dx = \|\tau_{t-s}\mathbf 1_A - \mathbf 1_A\|_{L^1}.$$

Translation is continuous in $L^1$, so this tends to $0$ as $t \to s$. To see why, take $\varepsilon > 0$ and choose a continuous, compactly supported $g$ with $\|\mathbf 1_A - g\|_1 < \varepsilon$. Then
$$\|\tau_h \mathbf 1_A - \mathbf 1_A\|_1 \le 2\varepsilon + \|\tau_h g - g\|_1 .$$
The last term tends to $0$ as $h \to 0$ because $g$ is uniformly continuous with compact support.

**Step 3: Conclude.** By continuity, there is $\delta > 0$ with $\varphi(t) > 0$ for all $|t| < \delta$. For such $t$, the set $A \cap (A+t)$ is non-empty. Pick $x$ in it. Then $x = a \in A$ and $x = b + t$ with $b \in A$, so
$$t = a - b \in A - A.$$
Hence $(-\delta, \delta) \subset A - A$. $\blacksquare$

---

#### Alternative elementary proof (density / regularity)

**Find a dense interval.** By outer regularity, choose an open $U \supset A$ with $m(U) < \tfrac43 m(A)$. Write $U = \bigsqcup_k I_k$ as a disjoint union of open intervals. Then
$$\sum_k m(A \cap I_k) = m(A) > \tfrac34 \sum_k |I_k|.$$
So at least one interval $I$ satisfies
$$m(A \cap I) > \tfrac34 |I|.$$

**Overlap by counting measure.** Let $|t| < \tfrac12 |I|$. Both $A \cap I$ and $(A \cap I) + t$ lie inside $I \cup (I + t)$. That union has length $|I| + |t| < \tfrac32 |I|$. Their measures sum to more than $\tfrac32|I|$, so they cannot be disjoint. Therefore $t \in A - A$, which gives $\delta = |I|/2$.

---

### Part (b)

Let $H$ be a measurable subgroup with $m(H) > 0$. Since $H$ is a subgroup, $H - H = H$. By part (a), $(-\delta, \delta) \subset H$ for some $\delta > 0$.

Now take any $x \in \mathbb{R}$. Choose $n \in \mathbb{N}$ with $|x|/n < \delta$. Then $x/n \in H$, and closure under addition gives
$$x = \underbrace{\tfrac{x}{n} + \cdots + \tfrac{x}{n}}_{n} \in H.$$
So $H = \mathbb{R}$. Contrapositively, every measurable proper subgroup has measure zero. $\blacksquare$

---

### Remarks

- **Sharpness.** The analogous statement for $A$ alone is false. A fat Cantor set has positive measure but contains no interval. Only the *difference* set is forced to contain one.
- **A famous corollary.** Let $f$ be additive and measurable. Choose $M$ so that $A = \{\,|f| < M\,\}$ has positive measure. Then $A - A \subset \{\,|f| < 2M\,\}$, so $f$ is bounded near $0$. An additive function bounded near $0$ is continuous, hence $f(x) = cx$.
- **Generalization.** The same convolution argument works verbatim on any locally compact group with Haar measure.
