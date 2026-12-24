# Answer: An Elliptic Function Cannot Have Just One Simple Pole

## Key Idea / Intuition

Integrate $f$ around the boundary of a period parallelogram. Opposite sides are translates of each other by a period, and they are traversed in opposite directions. Since $f$ takes identical values on them, the contributions cancel and the whole contour integral is $0$. By the residue theorem, the residues inside must therefore sum to zero.

A single simple pole has a nonzero residue, so it cannot sum to zero by itself. The answer is **no**.

Conceptually, $f$ is a meromorphic function on the compact torus $\mathbb{C}/\Lambda$, which has no boundary. Residues of a meromorphic $1$-form on a compact surface always sum to zero.

---

## Formal Proof / Solution

**Step 1: Choose a good parallelogram.**
For $a \in \mathbb{C}$, let
$$
P_a = \{\, a + s\omega_1 + t\omega_2 : 0 \le s, t \le 1 \,\}.
$$
The poles of $f$ form a discrete set. Hence we can shift $a$ slightly so that no pole lies on $\partial P_a$. Every point of $\mathbb{C}$ is congruent mod $\Lambda$ to exactly one point of the half-open version of $P_a$. So "poles modulo $\Lambda$" means the same as "poles in $P_a$".

**Step 2: The boundary integral vanishes.**
Orient $\partial P_a$ counterclockwise. It consists of four sides:
- $\gamma_1$ from $a$ to $a+\omega_1$;
- $\gamma_2$ from $a+\omega_1$ to $a+\omega_1+\omega_2$;
- $\gamma_3$ from $a+\omega_1+\omega_2$ to $a+\omega_2$;
- $\gamma_4$ from $a+\omega_2$ to $a$.

The side $\gamma_3$ is $\gamma_1$ translated by $\omega_2$ and traversed backwards. Using $f(z+\omega_2) = f(z)$:
$$
\int_{\gamma_3} f(z)\,dz = -\int_{\gamma_1} f(z+\omega_2)\,dz = -\int_{\gamma_1} f(z)\,dz.
$$
Similarly, $\gamma_2$ is $\gamma_4$ reversed and translated by $\omega_1$, so $\int_{\gamma_2} f = -\int_{\gamma_4} f$. Therefore
$$
\oint_{\partial P_a} f(z)\,dz = 0.
$$

**Step 3: Apply the residue theorem.**
$$
0 = \oint_{\partial P_a} f(z)\,dz = 2\pi i \sum_{p \in P_a} \operatorname{Res}_{z=p} f.
$$
So the residues of $f$ in a period parallelogram sum to zero.

**Step 4: Conclude.**
Suppose $f$ had exactly one pole $p$ in $P_a$, and that it were simple. Then near $p$,
$$
f(z) = \frac{c}{z-p} + (\text{holomorphic}), \qquad c \neq 0,
$$
so the residue sum would be $c \neq 0$. This contradicts Step 3. Hence **no such elliptic function exists.**

**Remark.** A nonconstant elliptic function must have at least one pole. Otherwise it would be continuous on the compact set $P_a$, hence bounded. By periodicity it would then be a bounded entire function, which is constant by Liouville.

Combined with the result above, every nonconstant elliptic function has total pole order at least $2$ per period parallelogram. The Weierstrass function $\wp$, with a single double pole, shows that $2$ is achieved.

---

### Bonus: every value is taken equally often

Fix $c \in \mathbb{C}$ and set
$$
g(z) = \frac{f'(z)}{f(z) - c}.
$$
Then $g$ is again elliptic, since $f'$ is periodic. Choose $a$ so that no zeros or poles of $f - c$ lie on $\partial P_a$.

By the argument principle, the residues of $g$ in $P_a$ are:
- $+m$ at each zero of $f - c$ of multiplicity $m$;
- $-k$ at each pole of $f$ of order $k$.

By Step 3 applied to $g$, these residues sum to zero:
$$
\#\{z \in P_a : f(z) = c\} \;=\; \#\{\text{poles of } f \text{ in } P_a\},
$$
with both sides counted with multiplicity. The right side does not depend on $c$. This common number is called the **order** of $f$, and we just showed it is at least $2$.

---

### Geometric reformulation

An elliptic function of order $1$ would be a degree-one holomorphic map from the torus $\mathbb{C}/\Lambda$ to the Riemann sphere $\widehat{\mathbb{C}}$, that is, a biholomorphism. This is impossible because the torus and the sphere are not even homeomorphic: they have genus $1$ and genus $0$, and fundamental groups $\mathbb{Z}^2$ and trivial.

The cancellation of opposite sides in Step 2 is exactly the gluing that turns the parallelogram into a torus with no boundary.
