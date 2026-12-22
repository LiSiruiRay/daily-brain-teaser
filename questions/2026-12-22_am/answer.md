# Answer: Punching Countably Many Holes in the Plane

## Key Idea / Intuition

A countable set is too small to block uncountably many routes that do not overlap. Between two points $x$ and $y$ there is a whole continuum of "bent" paths $x \to p \to y$. Any two of them share only their endpoints. Each removed point can lie on at most one of these paths, so countably many holes ruin at most countably many paths, and uncountably many paths remain intact. Density does not matter, only cardinality.

---

## Formal Proof / Solution

**(a) Setup.** Let $x \neq y$ be points of $\mathbb{R}^2 \setminus A$. Let $L$ be the perpendicular bisector of the segment $\overline{xy}$. Neither $x$ nor $y$ lies on $L$. The line $L$ splits the plane into two open half-planes:

- $H_x$, which contains $x$;
- $H_y$, which contains $y$.

For each $p \in L$, define the broken-line path
$$
\gamma_p = \overline{xp} \cup \overline{py}.
$$
This is a path from $x$ to $y$.

**Claim.** If $p \neq q$ are points of $L$, then $\gamma_p \cap \gamma_q = \{x, y\}$.

*Proof of claim.*

- **Segments on opposite sides.** Apart from its endpoint $p$, the segment $\overline{xp}$ lies in $H_x$. Apart from its endpoint $q$, the segment $\overline{qy}$ lies in $H_y$. So the two segments could only meet on $L$. But $\overline{xp} \cap L = \{p\}$ and $\overline{qy} \cap L = \{q\}$, and $p \neq q$. Hence $\overline{xp} \cap \overline{qy} = \varnothing$. By symmetry, $\overline{px'}$-type pairs behave the same way, so $\overline{yp} \cap \overline{xq} = \varnothing$.
- **Segments on the same side.** The segments $\overline{xp}$ and $\overline{xq}$ lie on two rays from $x$. Since $x \notin L$ and $p \neq q$ are both on $L$, the points $x, p, q$ are not collinear, so the rays are different. Two different rays from $x$ meet only at $x$. Hence $\overline{xp} \cap \overline{xq} = \{x\}$. Likewise $\overline{yp} \cap \overline{yq} = \{y\}$.

This proves the claim. $\square$

**Counting argument.** The points $x$ and $y$ are not in $A$. By the claim, any point $a \in A$ lies on at most one path $\gamma_p$. So the set
$$
B = \{\, p \in L : \gamma_p \cap A \neq \varnothing \,\}
$$
is countable. But $L \cong \mathbb{R}$ is uncountable, so we can pick some $p \in L \setminus B$. The path $\gamma_p$ joins $x$ to $y$ inside $\mathbb{R}^2 \setminus A$. Hence $\mathbb{R}^2 \setminus A$ is path-connected. $\blacksquare$

*(The same argument works in $\mathbb{R}^n$ for every $n \ge 2$, with $L$ replaced by the bisecting hyperplane.)*

**(b) $\mathbb{R}^2 \not\cong \mathbb{R}$.** Suppose $h : \mathbb{R}^2 \to \mathbb{R}$ were a homeomorphism. Then it would restrict to a homeomorphism
$$
\mathbb{R}^2 \setminus \{0\} \;\cong\; \mathbb{R} \setminus \{h(0)\}.
$$
The left side is connected, by (a) with $A = \{0\}$. The right side is disconnected: it is the union of two disjoint open rays. This is a contradiction. $\blacksquare$

**Remark.** The answer is counterintuitive. The set $\mathbb{R}^2 \setminus \mathbb{Q}^2$ is "porous everywhere", since it contains no open disk at all. Yet any two of its points can be joined by a path made of just two straight segments. In $\mathbb{R}$, by contrast, removing a single point already disconnects the space.
