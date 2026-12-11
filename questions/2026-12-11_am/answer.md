# Answer: How Negative Can a Square Be?

## Key Idea / Intuition

The two end coefficients $b_0 = a_0^2$ and $b_{2n} = a_n^2$ are squares, so they are never negative. That gives an upper bound of $2n-1$, and the question is whether every middle coefficient can be negative.

The answer is no. Suppose the low-order coefficients $b_1, b_2, \dots$ are all negative. Reading them from the bottom up forces a rigid sign pattern on $p$: the constant term has one sign and every other coefficient has the opposite sign. But then the two top coefficients $a_{n-1}$ and $a_n$ have the same sign, so $b_{2n-1} = 2a_{n-1}a_n > 0$. Making the bottom of the square negative necessarily makes the top positive.

Losing exactly one coefficient is the only cost. Taking $p$ to be "big ends, small negative middle" achieves $2n-2$.

**Answer: $2n-2$.**

---

## Formal Proof / Solution

Write $p(x) = a_n x^n + \cdots + a_1 x + a_0$ with $a_n \neq 0$. Then

$$b_k = \sum_{i+j=k} a_i a_j .$$

In particular:

- $b_0 = a_0^2 \ge 0$,
- $b_{2n} = a_n^2 > 0$,
- $b_1 = 2a_0a_1$,
- $b_{2n-1} = 2a_{n-1}a_n$.

### Upper bound: at most $2n-2$

Since $b_0$ and $b_{2n}$ are nonnegative, at most the $2n-1$ coefficients $b_1, \dots, b_{2n-1}$ can be negative. Suppose, for contradiction, that all of them are negative.

From $b_1 = 2a_0a_1 < 0$ we get $a_0 \ne 0$. Replacing $p$ by $-p$ does not change $p^2$, so we may assume $a_0 > 0$.

**Claim.** $a_k < 0$ for every $1 \le k \le n$.

We prove this by induction on $k$.

- **Base case.** For $k = 1$, the inequality $2a_0a_1 = b_1 < 0$ together with $a_0 > 0$ gives $a_1 < 0$.
- **Inductive step.** Assume $a_1, \dots, a_{k-1} < 0$, where $k \le n$. Separate the terms of $b_k$ that involve $a_0$:
$$b_k = 2a_0a_k + \sum_{i=1}^{k-1} a_i a_{k-i}.$$
Each product $a_i a_{k-i}$ in the sum multiplies two negative numbers, so it is positive. Hence
$$2a_0 a_k = b_k - \sum_{i=1}^{k-1} a_i a_{k-i} < b_k < 0.$$
Since $a_0 > 0$, this gives $a_k < 0$.

Now use $n \ge 2$, which guarantees $n-1 \ge 1$. Both $a_{n-1}$ and $a_n$ are negative by the claim, so

$$b_{2n-1} = 2a_{n-1}a_n > 0.$$

This contradicts the assumption that $b_{2n-1} < 0$. Therefore at most $2n-2$ coefficients are negative.

### Construction: exactly $2n-2$

Let $S(x) = x + x^2 + \cdots + x^{n-1}$ and take

$$p(x) = n(x^n + 1) - 2S(x).$$

Expanding the square gives

$$p(x)^2 = n^2(x^{2n} + 2x^n + 1) \;-\; 4n\,(x^n+1)S(x) \;+\; 4S(x)^2 .$$

Look at the three pieces separately:

- $(x^n+1)S(x) = (x + \cdots + x^{n-1}) + (x^{n+1} + \cdots + x^{2n-1})$. Every exponent $k \in \{1,\dots,n-1\} \cup \{n+1,\dots,2n-1\}$ appears with coefficient exactly $1$, and $x^n$ does not appear.
- The coefficient of $x^k$ in $S(x)^2$ counts the pairs $(i,j)$ with $1 \le i,j \le n-1$ and $i+j=k$. That count is at most $n-1$.

So for each of these $2n-2$ exponents $k \neq n$ with $1 \le k \le 2n-1$,

$$b_k \le -4n + 4(n-1) = -4 < 0 .$$

The remaining coefficients are positive:

- $b_0 = b_{2n} = n^2$,
- $b_n = 2n^2 + 4(n-1)$.

Hence $p(x)^2$ has exactly $2n-2$ negative coefficients, and the maximum is attained.

**Example ($n=2$).** $p(x) = 2x^2 - 2x + 2$ gives
$$p(x)^2 = 4x^4 - 8x^3 + 12x^2 - 8x + 4,$$
which has two negative coefficients. By the argument above, three is impossible.

$$\boxed{2n-2}$$
