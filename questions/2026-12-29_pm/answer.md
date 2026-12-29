# Answer: Rotations of Space Form a Projective Space

## Key Idea / Intuition

Encode a rotation by the vector $v$ that points along its axis and has length equal to the rotation angle $\theta\in[0,\pi]$. This fills the closed ball of radius $\pi$. The encoding is one-to-one except on the boundary sphere. There a rotation by $\pi$ about $u$ is the same as a rotation by $\pi$ about $-u$, so antipodal boundary points must be glued. A ball with antipodal boundary points identified is exactly $\mathbb{RP}^3$: it is a closed hemisphere of $S^3$ with antipodal points of the equator glued.

For part (b), a $2\pi$ spin travels from the center of the ball out to the boundary, jumps to the antipodal point, and returns. That loop cannot be shrunk. Going around twice can be, which is Dirac's "belt trick".

---

## Formal Proof / Solution

### Step 1: Every rotation has an axis and an angle

Let $R\in SO(3)$. Using $\det R=1$ and $R^T R=I$,
$$\det(R-I)=\det\big(R(I-R^T)\big)=\det(I-R^T)=\det\big((I-R)^T\big)=\det(I-R)=(-1)^3\det(R-I).$$
Hence $\det(R-I)=0$, so $R$ fixes some unit vector $u$.

Since $R$ is orthogonal, it preserves the plane $u^\perp$. It acts there with determinant $1$, so it acts as a planar rotation. After possibly replacing $u$ by $-u$ (which reverses the orientation of $u^\perp$), $R$ is the right-handed rotation by some angle $\theta\in[0,\pi]$ about $u$.

### Step 2: The parametrization map

Let $B=\{v\in\mathbb{R}^3: |v|\le\pi\}$. Define $\Phi:B\to SO(3)$ by setting $\Phi(0)=I$ and, for $v\neq 0$, letting $\Phi(v)$ be the right-handed rotation by angle $|v|$ about $v/|v|$.

**Continuity.** Let $K_v$ be the matrix of $x\mapsto v\times x$. Rodrigues' formula gives, with $\theta=|v|$,
$$\Phi(v)=I+\frac{\sin\theta}{\theta}K_v+\frac{1-\cos\theta}{\theta^2}K_v^2 .$$
Both coefficients are power series in $\theta^2=|v|^2$. They are therefore continuous (indeed smooth) functions of $v$, including at $v=0$. So $\Phi$ is continuous.

**Surjectivity.** This follows from Step 1.

**Fibers.** Suppose $\Phi(v)=R$, and write $\theta=|v|$.
- The trace satisfies $\operatorname{tr}R=1+2\cos\theta$. Since $\theta\in[0,\pi]$, the angle $\theta$ is determined by $R$.
- If $0<\theta<\pi$, then $R-R^T=2\frac{\sin\theta}{\theta}K_v$ with $\sin\theta>0$. This determines $K_v$, hence $v$. So $\Phi$ is injective on the open ball.
- If $\theta=\pi$, the axis line is the fixed line of $R$, so $v$ is determined up to sign. Both signs occur, because a rotation by $\pi$ about $u$ equals a rotation by $\pi$ about $-u$.

Hence $\Phi(v)=\Phi(w)$ if and only if $v=w$, or $|v|=|w|=\pi$ and $w=-v$.

### Step 3: Pass to the quotient

Let $X=B/\!\sim$, where $v\sim -v$ for $|v|=\pi$. Then $\Phi$ induces a continuous bijection $\bar\Phi:X\to SO(3)$. The space $X$ is compact, being a quotient of a compact ball. The space $SO(3)\subset\mathbb{R}^9$ is Hausdorff. A continuous bijection from a compact space to a Hausdorff space is a homeomorphism, so $SO(3)\cong X$.

### Step 4: $X\cong\mathbb{RP}^3$

Recall $\mathbb{RP}^3=S^3/(x\sim -x)$. Every pair $\{x,-x\}$ has a representative in the closed upper hemisphere $H=\{x\in S^3: x_4\ge 0\}$. That representative is unique unless $x_4=0$, in which case both $x$ and $-x$ lie on the equator.

So $\mathbb{RP}^3$ is $H$ with antipodal equatorial points identified. Again this uses the fact that a continuous bijection from a compact space to a Hausdorff space is a homeomorphism.

Finally, the projection $(x_1,x_2,x_3,x_4)\mapsto \pi\,(x_1,x_2,x_3)$ is a homeomorphism $H\to B$. It sends the equator to $\partial B$ and commutes with $x\mapsto -x$ there. Therefore $X\cong\mathbb{RP}^3$, and so
$$SO(3)\cong\mathbb{RP}^3.\qquad\blacksquare$$

### Part (b): $\pi_1(SO(3))=\mathbb{Z}/2$

The quotient map $p:S^3\to\mathbb{RP}^3$ is a 2-sheeted covering, and $S^3$ is simply connected. Therefore $\pi_1(\mathbb{RP}^3)\cong\mathbb{Z}/2$. A loop is trivial exactly when its lift starting at a point $x$ ends at $x$, and nontrivial exactly when the lift ends at $-x$.

**Tracing $\gamma$ in the ball model.** Let $e_3=(0,0,1)$.
- For $t\in[0,\tfrac12]$, $\gamma(t)$ is the rotation by $2\pi t$ about $e_3$. It corresponds to $v=2\pi t\,e_3$, which runs from $0$ to $\pi e_3$.
- For $t\in[\tfrac12,1]$, $\gamma(t)$ is the rotation by $2\pi(1-t)$ about $-e_3$. It corresponds to $v=-2\pi(1-t)\,e_3$, which runs from $-\pi e_3$ back to $0$.

**Lifting to $S^3$.** Use the inverse of the hemisphere map, $v\mapsto\big(\tfrac{v}{\pi}\cos\tfrac{\pi}{2}\,?\big)$; it is cleaner to write the lift explicitly:
$$\tilde\gamma(t)=\big(0,0,\sin(\pi t),\cos(\pi t)\big),\qquad t\in[0,1].$$
- At $t=0$ it starts at $(0,0,0,1)$, the preimage of $v=0$.
- At $t=\tfrac12$ it passes through $(0,0,1,0)$ on the equator, the preimage of $\pi e_3$.
- At $t=1$ it ends at $(0,0,0,-1)$, the antipode of the start.

This is a continuous lift of $\gamma$, since $p\circ\tilde\gamma$ traces exactly the path described above. Its endpoints differ, so $\gamma$ is **not** null-homotopic.

**Traversing twice.** The doubled loop $\gamma*\gamma$ lifts to $\tilde\gamma$ followed by $-\tilde\gamma$. This path ends at $(0,0,0,1)$, where it started, so the lift is a closed loop. A closed loop in the simply connected $S^3$ is null-homotopic, and projecting that null-homotopy down by $p$ shows that $\gamma*\gamma$ is null-homotopic. Hence $[\gamma]$ has order exactly $2$.

In quaternion language, the lift is $t\mapsto e^{\pi t\,\mathbf{k}}$, which runs from $1$ to $-1$. This is the unit-quaternion double cover $S^3=SU(2)\to SO(3)$ in disguise.

**Physical meaning (Dirac's belt trick).** Hold a belt fixed at one end and give the other end a full $2\pi$ twist. It cannot be untwisted without rotating the end. After a $4\pi$ twist, it can be untangled by looping the belt around the free end while keeping that end's orientation fixed.
