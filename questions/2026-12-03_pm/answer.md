# Answer: Hadamard's Three Circles via a Powers Trick

## Key Idea / Intuition

The model functions are the powers $z^\alpha$. For these, $\log|z^\alpha|=\alpha\log|z|$ is exactly linear in $\log|z|$, so they are the borderline case.

The plan is to divide $f$ by the right power of $z$. This makes the boundary bounds on the two circles equal, and then the maximum principle squeezes the middle. Here the right power is $z^{3/2}$, which is not single-valued on the annulus. The fix is to raise $f$ to a power first: $f(z)^2/z^3$ is a genuine holomorphic function. In general, $f^q/z^p$ handles every rational exponent $p/q$, and continuity handles the irrational ones.

---

## Formal Proof / Solution

### (a) The concrete bound

Set
$$g(z)=\frac{f(z)^2}{z^3}.$$
Since $0\notin A$, $g$ is holomorphic on a neighborhood of $A$. Check the two boundary circles:

- On $|z|=1$: $\;|g(z)|=|f(z)|^2\le 1$.
- On $|z|=4$: $\;|g(z)|=\dfrac{|f(z)|^2}{64}\le \dfrac{64}{64}=1$.

By the maximum modulus principle on the compact annulus, $|g|\le 1$ throughout $A$. Hence
$$|f(z)|^2\le |z|^3 \quad\text{on } A,$$
so on $|z|=2$:
$$|f(z)|\le 2^{3/2}=2\sqrt2 .$$

The exponent $3/2$ was chosen to balance the two circles: $\dfrac{1}{1^{\alpha}}=\dfrac{8}{4^{\alpha}}$ forces $4^\alpha=8$, so $\alpha=\tfrac32$.

**Sanity check.** If the outer bound were $16$ instead of $8$, the same argument with $f(z)/z^2$ gives $|f|\le 4$ on $|z|=2$. This bound is attained by $f(z)=z^2$, so the method is sharp there.

### (b) The general three circles theorem

Write $M_1=M(r_1)$ and $M_2=M(r_2)$. If $f\equiv 0$ there is nothing to prove, so assume $M_1,M_2>0$. (If $M_1=0$, then $f\equiv0$ by the identity theorem.)

**Step 1: rational exponents.** Let $\beta=p/q$ with $p\in\mathbb Z$ and $q\in\mathbb Z_{>0}$. Then
$$g(z)=\frac{f(z)^q}{z^p}$$
is single-valued and holomorphic near the closed annulus. The maximum principle gives, for $r_1\le|z|\le r_2$,
$$\frac{|f(z)|^q}{|z|^p}\le \max\!\left(\frac{M_1^q}{r_1^{p}},\ \frac{M_2^q}{r_2^{p}}\right).$$
Taking $q$-th roots:
$$|f(z)|\le |z|^{\beta}\max\!\left(M_1 r_1^{-\beta},\ M_2 r_2^{-\beta}\right). \tag{$*$}$$

**Step 2: all real exponents.** For fixed $z$, both sides of $(*)$ are continuous in $\beta$. Since $(*)$ holds for all rational $\beta$, it holds for all real $\beta$.

**Step 3: balance the circles.** Choose
$$\alpha=\frac{\log(M_2/M_1)}{\log(r_2/r_1)},$$
so that $M_1r_1^{-\alpha}=M_2r_2^{-\alpha}$. Then $(*)$ becomes
$$|f(z)|\le M_1\left(\frac{|z|}{r_1}\right)^{\alpha}.$$

**Step 4: rewrite as convexity.** Let $|z|=r$ with $\log r=(1-t)\log r_1+t\log r_2$. Then $\log(r/r_1)=t\log(r_2/r_1)$, so
$$\log M(r)\le \log M_1+\alpha\, t\log\frac{r_2}{r_1}=\log M_1+t\log\frac{M_2}{M_1}=(1-t)\log M_1+t\log M_2 .$$
That is,
$$M(r)\le M_1^{1-t}M_2^{t}.$$

Applying this to any sub-annulus $[\rho_1,\rho_2]\subseteq[r_1,r_2]$ shows that $\log M$ lies below its chords as a function of $\log r$. So $\log M(r)$ is convex in $\log r$. $\blacksquare$

**Check against (a).** With $r_1=1$, $r_2=4$, $r=2$ we get $t=\tfrac12$, so
$$M(2)\le 1^{1/2}\cdot 8^{1/2}=2\sqrt2 .$$

### Remarks

- **Conceptual reformulation.** $\log|f|$ is subharmonic, and $\alpha\log|z|$ is harmonic on the annulus. So $\log|f(z)|-\alpha\log|z|$ obeys the maximum principle. This is the "real-exponent" version of the trick, with no rational approximation needed.
- **Relatives.** The same idea gives Hadamard's three lines theorem on a strip, which is the engine behind Riesz–Thorin interpolation.
