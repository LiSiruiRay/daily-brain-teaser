# Answer: Squares That Stay Squares After Adding One

## Key Idea / Intuition

Count *pairs* $(x,y)$ with $x^2 = y^2 + 1$ instead of counting the values $a = x^2$ directly. The pair count is easy because $x^2 - y^2 = (x-y)(x+y)$. Substituting $u = x-y$ and $v = x+y$ turns the hyperbola into $uv = 1$, which has exactly $p-1$ points. Each value $a$ in the intersection is hit by 4 pairs ($\pm x$, $\pm y$), except when $x = 0$ or $y = 0$, where some of those signs collapse. So the answer is roughly $(p-1)/4$, plus a small correction from the degenerate values $a = 0$ and $a = 1$.

---

## Formal Proof / Solution

**Step 1: Count points on the hyperbola.**
Let
$$N = \#\{(x,y) \in \mathbb{Z}_p^2 : x^2 - y^2 = 1\}.$$
Since $p$ is odd, $2$ is invertible mod $p$. So the map $(x,y) \mapsto (u,v) = (x-y,\; x+y)$ is a bijection of $\mathbb{Z}_p^2$, with inverse $x = \tfrac{u+v}{2}$, $y = \tfrac{v-u}{2}$. The equation becomes $uv = 1$. It has exactly one solution $v = u^{-1}$ for each $u \neq 0$, so
$$N = p - 1.$$

**Step 2: Group the pairs by the value $a = x^2 = y^2+1$.**
Let $S$ be the intersection. Each pair $(x,y)$ counted by $N$ gives an $a \in S$. Conversely, the number of pairs giving $a$ is
$$(\#\text{square roots of } a)\cdot(\#\text{square roots of } a-1).$$
A nonzero square has exactly 2 square roots, and $0$ has exactly 1. This gives three cases:

- **$a = 1$:** We have $1 = 1^2$ and $1 - 1 = 0 = 0^2$, so $1 \in S$ always. It contributes $2 \cdot 1 = 2$ pairs.
- **$a = 0$:** Then $0 \in S$ iff $-1$ is a square mod $p$, which happens iff $p \equiv 1 \pmod 4$. If so, it contributes $1 \cdot 2 = 2$ pairs.
- **$a \notin \{0,1\}$:** Each such $a \in S$ contributes $2 \cdot 2 = 4$ pairs.

Let $k$ be the number of elements of $S$ other than $0$ and $1$.

**Step 3: Solve for $|S|$.**

*Case $p \equiv 1 \pmod 4$.* Here $p - 1 = 2 + 2 + 4k$, so $k = \frac{p-5}{4}$ and
$$|S| = 2 + \frac{p-5}{4} = \frac{p+3}{4}.$$

*Case $p \equiv 3 \pmod 4$.* Here $p - 1 = 2 + 4k$, so $k = \frac{p-3}{4}$ and
$$|S| = 1 + \frac{p-3}{4} = \frac{p+1}{4}.$$

**Answer.**
$$|S| = \begin{cases} \dfrac{p+3}{4}, & p \equiv 1 \pmod 4,\\[2mm] \dfrac{p+1}{4}, & p \equiv 3 \pmod 4,\end{cases} \qquad\text{i.e. } |S| = \left\lfloor \frac{p+3}{4} \right\rfloor.$$

**Sanity checks.**
- $p = 3$: the squares are $\{0,1\}$ and the shifted squares are $\{1,2\}$, so $S = \{1\}$. The formula gives $(3+1)/4 = 1$. ✓
- $p = 5$: $S = \{0,1\}$. The formula gives $(5+3)/4 = 2$. ✓
- $p = 13$: the squares are $\{0,1,3,4,9,10,12\}$. The squares whose predecessor is also a square are $1, 4, 10, 0$ (note $0 - 1 \equiv 12$ is a square). That gives $|S| = 4$, and the formula gives $(13+3)/4 = 4$. ✓

**Remark.** The trick is the "conic has $p\pm1$ points" principle. A smooth conic over $\mathbb{F}_p$ with a rational point is a projective line, so it has $p+1$ projective points. The hyperbola $x^2 - y^2 = 1$ is split: its two points at infinity, $[1:\pm1:0]$, are rational. That leaves $p - 1$ affine points. The factorization $uv = 1$ makes this concrete without any machinery.
