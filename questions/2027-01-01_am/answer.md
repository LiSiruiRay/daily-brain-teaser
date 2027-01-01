# Answer: Functions That Preserve Denominators

## Key Idea / Intuition

Near a rational $q = a/b$, pick rationals whose denominators are exact multiples of $b$, such as $r = q + \frac{1}{Nb}$ in lowest terms. Both $f(q)$ and $f(r)$ are fractions with denominators dividing $Nb$, and the step $r-q$ is exactly $\frac{1}{Nb}$. So the difference quotient is an integer. Letting $N\to\infty$ shows that $f'(q)$ is an integer. Since $f'$ is continuous and integer-valued, it is a constant $k$, so $f(x) = kx + m$. Checking a few specific denominators then forces $m\in\mathbb{Z}$ and $k=\pm1$.

**Answer:** $f(x) = x + n$ or $f(x) = -x + n$, where $n \in \mathbb{Z}$.

---

## Formal Proof / Solution

### Step 1: $f'(q)\in\mathbb{Z}$ for every rational $q$.

Let $q = a/b$ in lowest terms, and write $f(q) = c/b$ with $c\in\mathbb{Z}$.

For a positive integer $m$, define
$$
r_m = q + \frac{1}{mb^2} = \frac{mab+1}{mb^2}.
$$

This fraction is in lowest terms. The numerator $mab+1$ is $\equiv 1 \pmod m$ and $\equiv 1 \pmod b$. So it shares no prime factor with $m$ or with $b$, and hence none with $mb^2$.

Therefore $r_m$ has denominator $mb^2$, and by hypothesis $f(r_m) = d_m/(mb^2)$ for some integer $d_m$.

Now compute the difference quotient:
$$
\frac{f(r_m)-f(q)}{r_m - q}
= \frac{\dfrac{d_m}{mb^2} - \dfrac{cmb}{mb^2}}{\dfrac{1}{mb^2}}
= d_m - cmb \in \mathbb{Z}.
$$

As $m\to\infty$, we have $r_m\to q$, so these integers converge to $f'(q)$. A convergent sequence of integers is eventually constant, so its limit is an integer. Hence $f'(q)\in\mathbb{Z}$.

### Step 2: $f' \equiv k$ is a constant integer.

For any real $x$, choose rationals $q_j \to x$. By continuity of $f'$, we get $f'(x) = \lim f'(q_j)$, a limit of integers. So $f'(x)\in\mathbb{Z}$ for every $x$.

Thus $f'$ is a continuous map from the connected space $\mathbb{R}$ into the discrete set $\mathbb{Z}$, so it is constant, say $f'\equiv k\in\mathbb{Z}$. Therefore
$$
f(x) = kx + m \quad \text{for some } m \in \mathbb{R}.
$$

### Step 3: Pin down $m$ and $k$.

- **$m$ is an integer.** The number $0 = 0/1$ has denominator $1$, so $f(0) = m$ must have denominator $1$. Hence $m\in\mathbb{Z}$.
- **$k \neq 0$.** If $k=0$, then $f(1/2) = m$ has denominator $1$, not $2$.
- **$|k| = 1$.** Suppose instead $|k|\ge 2$, and let $p$ be a prime dividing $k$. Then
  $$
  f\!\left(\tfrac1p\right) = \frac{k + mp}{p},
  $$
  and $p$ divides the numerator $k+mp$. So the fraction reduces, and its denominator is not $p$. This is a contradiction. Hence $k=\pm1$.

### Step 4: Verification.

Let $f(x) = \pm x + n$ with $n\in\mathbb{Z}$, and let $a/b$ be in lowest terms. Then
$$
f(a/b) = \frac{\pm a + nb}{b}, \qquad \gcd(\pm a + nb,\, b) = \gcd(a,b) = 1.
$$
So the denominator is exactly $b$, as required.

$$
\boxed{f(x) = \pm x + n,\quad n\in\mathbb{Z}}
$$

**Remark.** The $C^1$ hypothesis is essential. Step 1 only needs differentiability at rational points, but Step 2 uses continuity of $f'$ to pass from "integer at rationals" to "constant everywhere."
