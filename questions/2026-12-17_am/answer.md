# Answer: Real Only on the Real Line

## Key Idea / Intuition

All zeros of $f$ are real, because $0 \in \mathbb{R}$ and only real $z$ are sent to real values. So the question reduces to the real function $x \mapsto f(x)$. If it had two zeros, Rolle's theorem would give a real critical point $x_0$.

At a critical point, a holomorphic map behaves like $w \mapsto w^k$ with $k \ge 2$. That map sends $k$ different lines through the origin into $\mathbb{R}$, at angles $\pi/k$ apart. Pulled back through $f$, this means *several* curves through $x_0$ are mapped into $\mathbb{R}$, not just the real axis. That contradicts $f^{-1}(\mathbb{R}) = \mathbb{R}$. So $f'$ has no real zeros, $f$ is strictly monotone on $\mathbb{R}$, and it crosses $0$ at most once, transversally.

---

## Formal Proof / Solution

**Step 1: All zeros are real.**
If $f(z_0) = 0$, then $f(z_0) \in \mathbb{R}$, so $z_0 \in \mathbb{R}$ by hypothesis.

**Step 2: $f'(x) \neq 0$ for every real $x$.**
Suppose $x_0 \in \mathbb{R}$ with $f'(x_0) = 0$. Since $f$ is real on $\mathbb{R}$, it is not constant (it takes non-real values off $\mathbb{R}$). So $f(z) - f(x_0)$ has a zero of some finite order $k \ge 2$ at $x_0$:

$$
f(z) - f(x_0) = (z - x_0)^k h(z), \qquad h(x_0) = c \neq 0.
$$

Near $x_0$, the function $h/c$ is close to $1$, so it has a holomorphic $k$-th root. Hence

$$
f(z) - f(x_0) = c\, g(z)^k, \qquad g(z) = (z - x_0)\big(h(z)/c\big)^{1/k},
$$

with $g(x_0) = 0$ and $g'(x_0) \neq 0$. By the inverse function theorem, $g$ is a biholomorphism from a small disk $U \ni x_0$ onto a neighborhood $V$ of $0$.

Now $f(x_0) \in \mathbb{R}$, so

$$
f(z) \in \mathbb{R} \iff c\, g(z)^k \in \mathbb{R} \iff g(z) \in L := \{ w : c\,w^k \in \mathbb{R} \}.
$$

The set $L$ is a union of $k$ distinct lines through $0$, with consecutive lines meeting at angle $\pi/k$. Hence

$$
f^{-1}(\mathbb{R}) \cap U = g^{-1}(L \cap V).
$$

Since $g$ is conformal at $x_0$, this preimage consists of $k \ge 2$ smooth curves through $x_0$ with $k$ *distinct* tangent directions there. The set $\mathbb{R} \cap U$ is a single curve with a single tangent direction. So at least one of these curves leaves the real axis.

(Topological version: removing $x_0$ from $g^{-1}(L \cap V)$ leaves $2k \ge 4$ arms. Removing $x_0$ from an interval leaves only $2$ pieces. So the star cannot sit inside $\mathbb{R}$.)

Therefore there exist non-real $z$ with $f(z) \in \mathbb{R}$, a contradiction. So $f'(x) \neq 0$ for all $x \in \mathbb{R}$.

**Step 3: Conclude.**
The restriction $\varphi(x) = f(x)$ is a real-valued $C^\infty$ function on $\mathbb{R}$ with $\varphi'(x) = f'(x) \neq 0$. By the intermediate value theorem applied to $\varphi'$, $\varphi'$ has constant sign, so $\varphi$ is strictly monotone. Hence $\varphi$ has at most one zero.

By Step 1, this zero is the only possible zero of $f$ in $\mathbb{C}$. At that zero $f' \neq 0$, so it is simple. $\blacksquare$

---

### Remarks

* **The sanity checks.** For $z^2$, the critical point at $0$ has $k = 2$, so $f^{-1}(\mathbb{R})$ near $0$ is the cross $\mathbb{R} \cup i\mathbb{R}$. For $z^3 + z$, there are no real critical points, but
$$
\operatorname{Im}(z^3 + z) = y\,(3x^2 - y^2 + 1)
$$
vanishes on the hyperbola $y^2 = 3x^2 + 1$. The global hypothesis fails even though the local argument has nothing to say.
* **The truth is much stronger.** Since $f$ avoids $\mathbb{R}$ on the connected upper half-plane $\mathbb{H}$, it maps $\mathbb{H}$ into one of the two half-planes; replace $f$ by $-f$ if necessary so that $f(\mathbb{H}) \subset \mathbb{H}$. Then $f$ is an entire Pick (Nevanlinna) function. The Nevanlinna representation forces its measure to vanish, so in fact
$$
f(z) = az + b, \qquad a, b \in \mathbb{R},\ a \neq 0.
$$
The problem above extracts the part of this rigidity that follows from one local idea.
