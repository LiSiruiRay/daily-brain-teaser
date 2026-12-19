# Answer: Two Cylinders, No π

## Key Idea / Intuition

Slice the solid by planes perpendicular to the $z$-axis, the one axis that appears in both cylinder equations. Each cylinder then constrains only one of $x$ or $y$, and only by an interval. So every cross-section is a **square**, and squares have no $\pi$.

The unit ball fits inside $S$. At every height, the ball's circular slice is exactly the circle inscribed in $S$'s square slice. Every disk-to-square area ratio is $\pi/4$, so by Cavalieri's principle the volumes have the same ratio. The $\pi$ enters only through this comparison.

---

## Formal Proof / Solution

**1. The cross-sections are squares.**

Fix a height $z\in[-1,1]$ and set $r(z)=\sqrt{1-z^2}$.

- The condition $x^2+z^2\le 1$ becomes $|x|\le r(z)$.
- The condition $y^2+z^2\le 1$ becomes $|y|\le r(z)$.

So the slice of $S$ at height $z$ is the square $[-r,r]\times[-r,r]$. Its area is

$$
A(z) = \bigl(2r(z)\bigr)^2 = 4(1-z^2).
$$

**2. Integrate.**

$$
\operatorname{vol}(S)=\int_{-1}^{1}4(1-z^2)\,dz = 4\left(2-\frac{2}{3}\right)=\frac{16}{3}.
$$

For cylinders of radius $a$, scaling gives $\operatorname{vol}(S)=\tfrac{16}{3}a^3$.

*Why the other slicings fail.* If you slice at $x=\text{const}$, you get the intersection of a disk $y^2+z^2\le1$ with a slab $|z|\le\sqrt{1-x^2}$. That region has circular arcs, so its area involves $\arcsin$ and the integral becomes messy. Choosing the slicing direction is the whole trick.

**3. Why there is no $\pi$.**

Every slice is a polygon (a square) whose side length is algebraic in $z$. Integrating a polynomial in $z$ over $[-1,1]$ gives a rational number. The curvature of $S$ lives entirely in how the squares shrink as $|z|$ grows, and $1-z^2$ is a polynomial.

**4. The volume of the ball for free (Archimedes; Liu Hui and Zu Chongzhi).**

Let $B=\{x^2+y^2+z^2\le1\}$. If $(x,y,z)\in B$, then $x^2+z^2\le 1$ and $y^2+z^2\le1$, so $B\subseteq S$.

At height $z$, the slice of $B$ is the disk $x^2+y^2\le r(z)^2$. This is exactly the disk inscribed in the square slice of $S$, so

$$
\frac{\text{area}(B\text{-slice})}{\text{area}(S\text{-slice})}=\frac{\pi r^2}{4r^2}=\frac{\pi}{4}\quad\text{for every } z.
$$

By Cavalieri's principle (or by integrating the ratio of the areas),

$$
\operatorname{vol}(B)=\frac{\pi}{4}\cdot\frac{16}{3}=\frac{4\pi}{3}.
$$

**Bonus: computing $\operatorname{vol}(S)$ with no calculus at all (Zu Geng's argument).**

Place $S$ inside the cube $[-1,1]^3$. At height $z$, the part of the cube outside $S$ has area

$$
4 - 4(1-z^2) = 4z^2.
$$

This is exactly the slice area of the double square pyramid with apex at the origin and bases equal to the top and bottom faces of the cube. By Cavalieri's principle, that pyramid pair has volume

$$
2\cdot\tfrac13\cdot 4\cdot 1=\tfrac83.
$$

Hence

$$
\operatorname{vol}(S)=8-\tfrac83=\tfrac{16}{3}.
$$

Zu Geng (5th–6th century) used this argument together with the $\pi/4$ comparison above to obtain the volume of the sphere. Archimedes had found the same result earlier in *The Method*.
