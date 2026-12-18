# Answer: The Staircase Polynomial Avoids the Unit Disk

## Key Idea / Intuition

Multiplying by $(1-z)$ takes "differences" of consecutive coefficients. A staircase with step $1$ turns into a flat polynomial: a big constant term $n$ followed by $-1$'s. Now the constant term $n$ matches the total weight of the remaining $n$ terms, each of modulus at most $1$ on the disk. They can cancel $n$ only if every one of them equals $1$ exactly, which forces $z = 1$. At $z=1$, $f_n$ is obviously positive.

---

## Formal Proof / Solution

**Step 1: Multiply by $(1-z)$.** Write $f_n(z) = \sum_{k=0}^{n-1} (n-k) z^k$. Then

$$
(1-z) f_n(z) = \sum_{k=0}^{n-1} (n-k) z^k - \sum_{k=1}^{n} (n-k+1) z^k .
$$

The coefficient of $z^0$ is $n$. For $1 \le k \le n-1$, the coefficient of $z^k$ is $(n-k) - (n-k+1) = -1$. The coefficient of $z^n$ is $-1$. Hence

$$
(1-z) f_n(z) = n - \left(z + z^2 + \cdots + z^n\right).
$$

**Step 2: Suppose a root lies in the closed disk.** Let $|z_0| \le 1$ with $f_n(z_0) = 0$.

First, $z_0 \neq 1$, because $f_n(1) = n + (n-1) + \cdots + 1 = \frac{n(n+1)}{2} > 0$.

Since $f_n(z_0) = 0$, Step 1 gives

$$
n = z_0 + z_0^2 + \cdots + z_0^n.
$$

**Step 3: Use the triangle inequality.** Taking moduli,

$$
n = \left| \sum_{k=1}^n z_0^k \right| \le \sum_{k=1}^n |z_0|^k \le \sum_{k=1}^n 1 = n.
$$

So equality holds throughout, which forces two things:

- $|z_0|^k = 1$ for every $k$, so $|z_0| = 1$.
- Equality in the triangle inequality: all the $z_0^k$ point in the same direction. Their sum is the positive real number $n$, so each $z_0^k$ is a positive real of modulus $1$. That is, $z_0^k = 1$ for all $k$.

Taking $k = 1$ gives $z_0 = 1$, which contradicts Step 2.

**Conclusion.** $f_n$ has no zeros with $|z| \le 1$. $\blacksquare$

---

### Remarks

- **Generalization (Eneström–Kakeya).** Suppose $a_0 \ge a_1 \ge \cdots \ge a_{m} > 0$. Then every root of $p(z) = \sum a_k z^k$ satisfies $|z| \ge 1$. The proof is the same. Multiplying by $(1-z)$ gives
$$(1-z)p(z) = a_0 - \sum_{k=1}^{m} (a_{k-1} - a_k) z^k - a_m z^{m+1}.$$
All the subtracted coefficients are nonnegative, and they sum to exactly $a_0$. So for $|z| < 1$ the constant term strictly dominates.
- **Why the direct approach fails.** On $|z| = 1$, the bound $|f_n(z) - n| \le \tfrac{n(n-1)}{2}$ is useless once $n \ge 3$. The factor $(1-z)$ redistributes the coefficient mass so that the constant term exactly balances everything else. This shows how the right auxiliary multiplier can turn a hopeless estimate into a tight one.
