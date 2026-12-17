# Answer: The Logarithm That Won't Go Away

## Key Idea / Intuition

A harmonic $u$ always has a holomorphic "complex gradient" $g = u_x - i u_y$. The function $u$ is the real part of a holomorphic $F$ exactly when $g$ has a holomorphic antiderivative $F$.

On the punctured plane, the only thing that can stop $g$ from having an antiderivative is its residue at $0$. That residue turns out to be a real multiple of the outward *flux* of $u$ through a circle. Subtracting the right multiple of $\log|z|$, whose complex gradient is exactly $1/z$, removes the residue and leaves a function that does have a harmonic conjugate.

---

## Formal Proof / Solution

**Step 1: The complex gradient is holomorphic.**

Let $u$ be real and $C^2$, and set $g = P + iQ$ with $P = u_x$ and $Q = -u_y$. The Cauchy–Riemann equations for $g$ read:

- $P_x = Q_y$, which is $u_{xx} = -u_{yy}$, i.e. $\Delta u = 0$;
- $P_y = -Q_x$, which is $u_{xy} = u_{yx}$, and this always holds.

So $g$ is holomorphic if and only if $u$ is harmonic.

Conversely, suppose $F = U + iV$ is holomorphic. By Cauchy–Riemann,

$$F' = U_x + iV_x = U_x - iU_y.$$

So the complex gradient of $\operatorname{Re}F$ is $F'$.

**Step 2: Part (a).**

The function $\log|z| = \tfrac12\log(x^2+y^2)$ is harmonic. Its complex gradient is

$$\frac{x}{|z|^2} - i\frac{y}{|z|^2} = \frac{\bar z}{|z|^2} = \frac1z.$$

Suppose $\log|z| = \operatorname{Re}F$ with $F$ holomorphic on $\Omega$. By Step 1, $F' = 1/z$ on $\Omega$. Then

$$0 = \oint_{|z|=1} F'(z)\,dz = \oint_{|z|=1}\frac{dz}{z} = 2\pi i,$$

which is a contradiction. (Equivalently, $F$ would be a single-valued branch of $\log z$ on all of $\Omega$, which cannot exist.)

**Step 3: The period of $g$ is purely imaginary.**

Let $u$ be harmonic on $\Omega$ and $g = u_x - iu_y$. Integrate counterclockwise over $|z| = r$, writing $dz = dx + i\,dy$:

$$\oint g\,dz = \oint (u_x\,dx + u_y\,dy) + i\oint (u_x\,dy - u_y\,dx).$$

- The first integral is $\oint du = 0$, because $u$ is single-valued.
- The second integral is the outward flux $\Phi = \oint \partial u/\partial n\,ds$, because $n\,ds = (dy, -dx)$ for a counterclockwise circle.

So $\oint g\,dz = i\Phi$ with $\Phi$ real. By Cauchy's theorem this value does not depend on $r$.

**Step 4: Remove the residue.**

Let $c = \Phi/(2\pi) \in \mathbb{R}$. Then

$$\oint_{|z|=r}\Big(g(z) - \frac{c}{z}\Big)dz = i\Phi - 2\pi i c = 0.$$

A holomorphic function on $\Omega$ whose integral around the unit circle vanishes has a primitive. Every closed curve in $\Omega$ is homologous to a multiple of that circle, so all its periods vanish. Hence there is a holomorphic $F$ on $\Omega$ with

$$F' = g - \frac{c}{z}.$$

**Step 5: Conclude.**

Let $h = u - c\log|z| - \operatorname{Re}F$. By Steps 1 and 2, its complex gradient is

$$g - \frac{c}{z} - F' = 0.$$

So $h_x = h_y = 0$ on the connected set $\Omega$, and $h$ is a real constant $k$. Replacing $F$ by $F + k$ gives

$$u = c\log|z| + \operatorname{Re}F.$$

**Remark.** The constant is determined by the flux:

$$c = \frac{1}{2\pi}\oint_{|z|=r}\frac{\partial u}{\partial n}\,ds.$$

It vanishes exactly when $u$ has a harmonic conjugate on $\Omega$. The same proof works verbatim on any annulus $\{r_1 < |z| < r_2\}$.
