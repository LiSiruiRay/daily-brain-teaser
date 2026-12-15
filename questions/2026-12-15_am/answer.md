# Answer: GL_n(C) Is Connected, but GL_n(R) Is Not

## Key Idea / Intuition

Over $\mathbb{R}$, the sign of the determinant separates the group into two pieces.

Over $\mathbb{C}$, join two invertible matrices $A$ and $B$ by the whole *complex line* $\{(1-z)A+zB : z\in\mathbb{C}\}$, not just a segment. On this line, the determinant is a one-variable polynomial in $z$. It is not identically zero, so it vanishes at only finitely many points. A plane with finitely many points removed is still path-connected, so we can walk from $z=0$ to $z=1$ around the bad points.

Over $\mathbb{R}$, the same line is a real line. A real line minus finitely many points falls apart, so the detour is not available.

---

## Formal Proof / Solution

### Part 1: $GL_n(\mathbb{R})$ is disconnected

The map $\det: GL_n(\mathbb{R}) \to \mathbb{R}\setminus\{0\}$ is continuous, because it is a polynomial in the entries.

It is also surjective, since
$$\operatorname{diag}(t,1,\dots,1)\mapsto t \quad\text{for every } t \neq 0.$$

A continuous image of a connected space is connected. But $\mathbb{R}\setminus\{0\} = (-\infty,0)\sqcup(0,\infty)$ is disconnected. Hence $GL_n(\mathbb{R})$ is disconnected.

Explicitly, it splits into the two disjoint nonempty open sets $\{\det>0\}$ and $\{\det<0\}$.

### Part 2: $GL_n(\mathbb{C})$ is path-connected

**Step 1: reduce to a one-variable polynomial.** Fix $A, B \in GL_n(\mathbb{C})$ and define
$$p(z) = \det\big((1-z)A + zB\big), \qquad z\in\mathbb{C}.$$
Each entry of $(1-z)A+zB$ is affine in $z$, so $p$ is a polynomial in $z$ of degree at most $n$.

Moreover, $p(0)=\det A\neq 0$ and $p(1)=\det B \neq 0$. So $p \not\equiv 0$, and its zero set $Z = \{z_1,\dots,z_k\}$ is finite with $0,1\notin Z$.

**Step 2: find a path from $0$ to $1$ avoiding $Z$.** For $s\in\mathbb{R}$, consider the parabolic arcs
$$\gamma_s(t) = t + i\,s\,t(1-t), \qquad t\in[0,1].$$
Each $\gamma_s$ runs from $0$ to $1$.

Two different arcs share only their endpoints. Indeed, if $\gamma_s(t)=\gamma_{s'}(t')$, then comparing real parts gives $t=t'$. Comparing imaginary parts then gives $s\,t(1-t)=s'\,t(1-t)$, which forces $t\in\{0,1\}$ or $s=s'$.

So each $z_j$ (which is not an endpoint) lies on at most one arc. Since $Z$ is finite, all but finitely many values of $s$ give an arc avoiding $Z$. Pick such an $s$ and write $\gamma = \gamma_s$.

**Step 3: lift the path to matrices.** Define
$$\Gamma(t) = \big(1-\gamma(t)\big)A + \gamma(t)\,B, \qquad t \in [0,1].$$
This map is continuous, with $\Gamma(0)=A$ and $\Gamma(1)=B$. For every $t$,
$$\det \Gamma(t) = p(\gamma(t)) \neq 0,$$
so $\Gamma(t)\in GL_n(\mathbb{C})$ for all $t$.

Since $A$ and $B$ were arbitrary, $GL_n(\mathbb{C})$ is path-connected. $\blacksquare$

### Bonus: where the argument fails over $\mathbb{R}$

The algebra in Step 1 still works over $\mathbb{R}$. The line $\{(1-x)A+xB : x \in \mathbb{R}\}$ meets the singular matrices in finitely many points.

The failure is in Step 2. For a path to stay among matrices of the form $(1-x)A + xB$, the parameter $x$ must stay real, and $\mathbb{R}$ minus a point is disconnected. If $\det A>0>\det B$, then $p$ changes sign on $[0,1]$, and the intermediate value theorem forces the path through a zero. There is no room to go around it.

This is the codimension picture again. $\{\det=0\}$ has real codimension $1$ in $\mathbb{R}^{n^2}$, which is enough to separate space. It has real codimension $2$ in $\mathbb{C}^{n^2}=\mathbb{R}^{2n^2}$, which is not.

*Remark:* $GL_n(\mathbb{R})$ has exactly two components, $\{\det>0\}$ and $\{\det<0\}$. Proving that $\{\det > 0\}$ is connected needs a bit more, for example Gram–Schmidt or polar decomposition. The complex-line trick alone does not do it.
