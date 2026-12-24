# Answer: Homeomorphic but Not Conformal: Punctured Disk vs Annulus

## Key Idea / Intuition

A biholomorphism $f:\mathbb{D}^*\to A$ would be bounded, since $|f|<2$. Riemann's removable singularity theorem then fills in the puncture: $f$ extends holomorphically to the whole disk. The extension is an open map, so the filled-in point must land *inside* $A$. But every point of $A$ is already hit by some point of $\mathbb{D}^*$. So two different points would map to the same place, which breaks injectivity. In short, the puncture is "too small" to be the image of the inner boundary circle. Topology cannot see this difference, but holomorphy can.

---

## Formal Proof / Solution

### Part 1: Homeomorphism

Use a radial map that keeps the angle and stretches the radius:
$$h(re^{i\theta}) = (1+r)\,e^{i\theta}, \qquad 0<r<1.$$
This map is continuous and bijective from $\mathbb{D}^*$ onto $A$. Its inverse $\rho e^{i\theta}\mapsto(\rho-1)e^{i\theta}$ is also continuous. So $\mathbb{D}^*\cong A$ topologically.

### Part 2: No biholomorphism

Suppose, for contradiction, that $f:\mathbb{D}^*\to A$ is a holomorphic bijection.

**Step 1: Remove the singularity.**
We have $|f(z)|<2$ on $\mathbb{D}^*$, so $f$ is bounded near $0$. By Riemann's removable singularity theorem, $f$ extends to a holomorphic function $F:\mathbb{D}\to\mathbb{C}$. By continuity,
$$F(0)=\lim_{z\to 0}f(z)\in \overline{A}=\{1\le |z|\le 2\}.$$

**Step 2: $F(0)$ lies in the open annulus $A$.**
$F$ is nonconstant, because $f$ is injective. By the open mapping theorem, $F(\mathbb{D})$ is an open set. We also have $F(\mathbb{D}) = f(\mathbb{D}^*)\cup\{F(0)\}\subset \overline{A}$. An open subset of $\overline A$ lies in the interior of $\overline A$, which is $A$. Hence
$$F(0)\in A.$$

**Step 3: Contradiction with injectivity.**
Since $f$ is surjective onto $A$, there is some $w\in\mathbb{D}^*$ with $f(w)=F(0)$. Choose disjoint open disks $U\ni 0$ and $V\ni w$ inside $\mathbb{D}$, with $0\notin V$.

- By the open mapping theorem, $F(U)$ and $F(V)$ are open, and both contain the point $F(0)=F(w)$.
- So $W:=F(U)\cap F(V)$ is a nonempty open set. Removing one point leaves it nonempty: $W\setminus\{F(0)\}\neq\varnothing$.
- Pick $q\in W\setminus\{F(0)\}$. Then $q=F(a)$ for some $a\in U$, and $a\neq 0$ because $q\ne F(0)$. Also $q=F(b)=f(b)$ for some $b\in V$.
- Since $U\cap V=\varnothing$, we get $a\neq b$. Both lie in $\mathbb{D}^*$, and $f(a)=f(b)=q$.

This contradicts the injectivity of $f$. Hence no biholomorphism $\mathbb{D}^*\to A$ exists. Since inverses of biholomorphisms are biholomorphisms, none exists $A\to\mathbb{D}^*$ either. $\blacksquare$

---

### Remarks

- **Where surjectivity was used.** Surjectivity is essential in Step 3. For example, $z\mapsto 1.5+z/10$ is an injective holomorphic map $\mathbb{D}^*\to A$. Its extension sends $0$ to $1.5$, which is a point of $A$ *not* in the image of $\mathbb{D}^*$. That causes no contradiction.
- **The general picture.** Two annuli $\{r_1<|z|<R_1\}$ and $\{r_2<|z|<R_2\}$ are conformally equivalent if and only if $R_1/r_1=R_2/r_2$. The punctured disk is the case $r=0$, with infinite modulus. The argument above shows directly that it is not equivalent to any finite-modulus annulus.
- **The lesson.** Bounded holomorphic functions cannot detect an isolated point. That is exactly the content of the removable singularity theorem. A conformal map must therefore send "point-like" boundary pieces to point-like boundary pieces, and a circle is not point-like.
