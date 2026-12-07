# Answer: Kempner's Series: Deleting the 9s

## Key Idea / Intuition

Group the integers by their number of digits. Among the $k$-digit numbers, only about $(9/10)^k$ of them avoid the digit 9, and each surviving term is still at most $10^{-(k-1)}$. Each digit block therefore contributes a geometrically shrinking amount, so the whole series is dominated by a geometric series.

The surprise in the problem is a statement about density. "Having no 9" sounds typical, but a long random string of digits almost surely contains a 9. So almost all integers are deleted. The harmonic series diverges only very slowly (like $\log N$), so it cannot survive losing almost all of its terms in this geometric fashion.

---

## Formal Proof / Solution

### (a) Convergence and a bound

For $k \ge 1$, let $B_k$ be the set of $k$-digit positive integers (those in $[10^{k-1}, 10^k)$) that contain no digit 9.

**Counting.** The leading digit can be $1,\dots,8$, which gives $8$ choices. Each of the other $k-1$ digits can be $0,\dots,8$, which gives $9$ choices each. Hence
$$
|B_k| = 8 \cdot 9^{k-1}.
$$

**Bounding each block.** Every $n \in B_k$ satisfies $n \ge 10^{k-1}$, so
$$
\sum_{n \in B_k} \frac{1}{n} \;\le\; \frac{8\cdot 9^{k-1}}{10^{k-1}} \;=\; 8\left(\frac{9}{10}\right)^{k-1}.
$$

**Summing the blocks.** All terms are positive, so we may regroup freely:
$$
K = \sum_{k\ge1} \sum_{n\in B_k}\frac1n \;\le\; 8\sum_{k\ge 1}\left(\frac{9}{10}\right)^{k-1} = \frac{8}{1 - 9/10} = 80.
$$
The partial sums are increasing and bounded, so $K$ converges and $K \le 80$. $\blacksquare$

### (b) Why deleting one digit is so drastic

The integers in $[0, 10^k)$ with no digit 9 correspond to strings of $k$ digits from $\{0,\dots,8\}$ (allowing leading zeros). There are $9^k$ such strings. Excluding $0$, the fraction of survivors in $[1, 10^k)$ is
$$
\frac{9^k - 1}{10^k - 1} \;\approx\; \left(\frac{9}{10}\right)^k \;\longrightarrow\; 0.
$$
So almost every integer contains a 9.

Compare this with how each block contributes to the harmonic series. The full block $[10^{k-1}, 10^k)$ contributes roughly $\ln 10$, a constant independent of $k$. That is why the harmonic series diverges: you get infinitely many equal contributions. After deletion, block $k$ keeps only a fraction $\approx (0.9)^{k-1}$ of its terms. The constant contributions therefore become geometrically decaying ones.

The same argument works for any forbidden finite digit pattern, such as "42" or "2025". Split the digits into consecutive chunks of length $m$. Each chunk avoids the pattern with probability less than $1$, so the survivors in each scale again thin out geometrically. The series converges.

### (c) Sharper bound

Refine the estimate using the leading digit $d \in \{1,\dots,8\}$. A number in $B_k$ with leading digit $d$ satisfies $n \ge d\cdot 10^{k-1}$, and there are $9^{k-1}$ such numbers. Hence
$$
\sum_{n\in B_k}\frac1n \;\le\; \sum_{d=1}^{8}\frac{9^{k-1}}{d\cdot 10^{k-1}} = H_8\left(\frac{9}{10}\right)^{k-1},
\qquad H_8 = 1+\tfrac12+\cdots+\tfrac18 = \tfrac{761}{280}.
$$
Summing over $k$:
$$
K \;\le\; 10\,H_8 = \frac{761}{28} \approx 27.18 < 28. \qquad\blacksquare
$$

**Remark.** The true value is $K \approx 22.92067661926415\ldots$. It is notoriously hard to compute directly, because the series converges extremely slowly. You would need astronomically many terms to get even the first digit right. Baillon and Schmelzer (2008) computed it using a clever recursive acceleration scheme.
