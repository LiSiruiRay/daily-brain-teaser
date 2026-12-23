# Answer: Two Random Integers Are Coprime with Probability 6/π²

## Key Idea / Intuition

The problem is **self-similar**. Saying $\gcd(a,b) = d$ is the same as saying "$d$ divides both" (chance about $1/d^2$) and "$a/d, b/d$ are coprime" (chance about $P$, the same unknown). So $\Pr[\gcd = d] \approx P/d^2$. These probabilities over all $d$ must sum to $1$:
$$1 = \sum_{d\ge1} \frac{P}{d^2} = P\,\zeta(2) \quad\Longrightarrow\quad P = \frac{1}{\zeta(2)} = \frac{6}{\pi^2}.$$

An equivalent heuristic uses the primes. A prime $p$ divides both numbers with chance $1/p^2$, and different primes behave "independently". This gives $P = \prod_p (1 - p^{-2})$, which equals $1/\zeta(2)$ by the Euler product. The rigorous proof below makes these heuristics exact by counting, using the Möbius function.

---

## Formal Proof / Solution

Let $C(n) = \#\{(a,b) \in [1,n]^2 : \gcd(a,b) = 1\}$, so that $P_n = C(n)/n^2$.

### Step 1: An exact identity (the self-similarity, made precise)

The pairs with $\gcd(a,b) = d$ are exactly $(a,b) = (d a', d b')$ with $a', b' \le \lfloor n/d \rfloor$ and $\gcd(a',b') = 1$. There are $C(\lfloor n/d\rfloor)$ such pairs. Sorting all $n^2$ pairs by their gcd gives
$$n^2 = \sum_{d=1}^{n} C\!\left(\lfloor n/d \rfloor\right).$$

Dividing by $n^2$ gives the exact form of the heuristic "$1 = \sum_d P/d^2$". To pass to the limit we still need to know that $\lim P_n$ exists, so we invert the identity explicitly.

### Step 2: Möbius inversion

Recall the basic property of the Möbius function: $\sum_{d \mid g} \mu(d) = [g = 1]$. Apply it to $g = \gcd(a,b)$ and swap the order of summation:
$$C(n) = \sum_{a,b \le n} \sum_{d \mid \gcd(a,b)} \mu(d) = \sum_{d=1}^{n} \mu(d)\,\#\{(a,b) \le n : d \mid a,\ d \mid b\} = \sum_{d=1}^{n} \mu(d) \left\lfloor \frac{n}{d} \right\rfloor^2.$$

This is the precise version of inclusion–exclusion over the primes.

### Step 3: Asymptotics

Write $\lfloor n/d \rfloor = n/d - \theta_d$ with $0 \le \theta_d < 1$. Then
$$\left\lfloor \frac nd\right\rfloor^2 = \frac{n^2}{d^2} + O\!\left(\frac nd\right).$$

Since $|\mu(d)| \le 1$,
$$\frac{C(n)}{n^2} = \sum_{d=1}^{n} \frac{\mu(d)}{d^2} + O\!\left(\frac1n \sum_{d\le n} \frac1d\right) = \sum_{d=1}^{n} \frac{\mu(d)}{d^2} + O\!\left(\frac{\log n}{n}\right).$$

The series $\sum_d \mu(d)/d^2$ converges absolutely, and its tail beyond $n$ is $O(1/n)$. Hence
$$\lim_{n\to\infty} P_n = \sum_{d=1}^\infty \frac{\mu(d)}{d^2}.$$

### Step 4: Identify the constant

Both series below converge absolutely, so we may multiply them and regroup by $N = dm$:
$$\left(\sum_{d\ge1} \frac{\mu(d)}{d^2}\right)\left(\sum_{m\ge1}\frac{1}{m^2}\right) = \sum_{N\ge1} \frac{1}{N^2} \sum_{d \mid N} \mu(d) = \sum_{N \ge 1} \frac{[N=1]}{N^2} = 1.$$

Therefore $\sum_d \mu(d)/d^2 = 1/\zeta(2) = 6/\pi^2$, and so
$$\boxed{\lim_{n\to\infty} P_n = \frac{6}{\pi^2}.}$$

### Remark: the slick heuristic is now rigorous

Once we know $c = \lim P_n$ exists, Step 1 gives the answer directly. We have
$$1 = \sum_{d \le n} \frac{C(\lfloor n/d\rfloor)}{n^2},$$
and each term tends to $c/d^2$. Each term is also bounded by $1/d^2$, which is summable. By dominated convergence, $1 = c\,\zeta(2)$.

### Follow-up: $k$ integers

The same argument with $k$ coordinates gives
$$C_k(n) = \sum_{d} \mu(d)\lfloor n/d\rfloor^k,$$
so the probability that $k$ random integers have no common factor tends to
$$\frac{1}{\zeta(k)} = \prod_p \left(1 - p^{-k}\right) \qquad (k \ge 2).$$

For example, for $k=3$ this is $1/\zeta(3) \approx 0.832$.

**Why the prime heuristic needs care:** there is no uniform probability measure on $\mathbb{N}$. The statement "divisibility by different primes is independent" is only true asymptotically, in the sense of densities. The Möbius computation is exactly what turns that independence heuristic into a theorem.
