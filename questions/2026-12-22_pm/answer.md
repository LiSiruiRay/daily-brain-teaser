# Answer: Even Spheres Are Almost Rigid: Free Group Actions on S^{2n}

## Key Idea / Intuition

A map of a sphere with no fixed points never sends $x$ to $x$. So you can always slide $f(x)$ straight to $-x$, which shows that $f$ is homotopic to the antipodal map. On $S^{2n}$ the antipodal map has degree $-1$, so **every** non-identity element of $G$ has degree $-1$. Degree is multiplicative, so it defines a homomorphism $G \to \{\pm 1\}$, and this homomorphism is injective: if two elements had the same degree, the "quotient" element would have degree $+1$, hence a fixed point, hence be the identity. An injective map into a 2-element group forces $|G| \le 2$. On odd spheres the antipodal map has degree $+1$, the obstruction disappears, and rotations give free actions of every cyclic group.

---

## Formal Proof / Solution

### Step 1: A fixed-point-free map of $S^k$ is homotopic to the antipodal map

Let $f : S^k \to S^k$ have no fixed points. Define
$$F_t(x) = \frac{(1-t)f(x) - t\,x}{\|(1-t)f(x) - t\,x\|}, \qquad t \in [0,1].$$

We check that the denominator never vanishes. Suppose $(1-t)f(x) = t\,x$.
- Taking norms gives $1-t = t$, so $t = \tfrac12$.
- Then $f(x) = x$, which contradicts the assumption that $f$ has no fixed point.

So $F$ is a homotopy from $F_0 = f$ to $F_1 = -\mathrm{id}$. The antipodal map is a composition of $k+1$ reflections, each of degree $-1$. Therefore
$$\deg f = \deg(-\mathrm{id}) = (-1)^{k+1}.$$

For $k = 2n$ this gives $\deg f = -1$.

### Step 2: Degree is a homomorphism on $G$

Degree is multiplicative: $\deg(g\circ h) = \deg g \cdot \deg h$. Each $g \in G$ acts by a homeomorphism, so $\deg g = \pm 1$. Hence
$$d : G \to \{\pm 1\}, \qquad g \mapsto \deg g$$
is a group homomorphism.

### Step 3: $d$ is injective

Let $g \in \ker d$, so $\deg g = +1$. If $g \neq e$, then $g$ has no fixed point by freeness. Step 1 then gives $\deg g = (-1)^{2n+1} = -1$, a contradiction. Hence $\ker d = \{e\}$.

So $G$ embeds in $\{\pm 1\}$, which gives $|G| \le 2$. This proves **(a)**. Note that we never used finiteness of $G$; it is a consequence.

### Part (b): free cyclic actions on odd spheres

Write $S^{2n-1} = \{z \in \mathbb{C}^n : |z| = 1\}$ and let $\zeta = e^{2\pi i/m}$. Let the generator of $\mathbb{Z}/m$ act by
$$z \mapsto \zeta z.$$

Suppose $\zeta^j z = z$ for some $0 < j < m$. Then $(\zeta^j - 1)z = 0$. Since $\zeta^j \neq 1$, this forces $z = 0 \notin S^{2n-1}$. So the action is free.

This is consistent with Step 1: on $S^{2n-1}$, fixed-point-free maps have degree $(-1)^{2n} = +1$. Indeed, each map $z\mapsto \zeta^j z$ is homotopic to the identity, by rotating back along the circle. So there is no obstruction.

For $n = 2$, using the weights $(z_1, z_2) \mapsto (\zeta z_1, \zeta^k z_2)$ instead gives the lens spaces $L(m,k)$ from Munkres §81.

### Part (c)

If $p : S^{2n} \to M$ is a universal cover, then $\pi_1(M)$ is isomorphic to the deck transformation group. Deck transformations act on $S^{2n}$ by homeomorphisms. A non-identity deck transformation has no fixed points, because a deck transformation fixing one point is the identity. So the action is free, and by (a), $|\pi_1(M)| \le 2$. $\blacksquare$

---

### Remark: an Euler characteristic proof for finite $G$

If $G$ is finite and acts freely and nicely (for example, cellularly), then $S^{2n} \to S^{2n}/G$ is a $|G|$-sheeted cover. Euler characteristic is multiplicative in finite covers, so
$$2 = \chi(S^{2n}) = |G|\cdot \chi(S^{2n}/G).$$
Hence $|G|$ divides $2$. On odd spheres $\chi = 0$, and this equation places no restriction on $|G|$, matching part (b).
