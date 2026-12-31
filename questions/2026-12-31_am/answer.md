# Answer: Holomorphic Functions with Finite Energy on the Plane

## Key Idea / Intuition

For a holomorphic function, the value at a point equals its average over any disk centred there. If the total $L^2$ mass is finite, then averaging over a disk of radius $R$ spreads a fixed amount of mass over area $\pi R^2$. Letting $R \to \infty$ forces every value to be $0$. This is part (a).

On the punctured plane, write $f$ as a Laurent series. Each mode $z^n$ contributes its own nonnegative mass, because the angular parts $e^{in\theta}$ are orthogonal.
- Modes with $n \ge 0$ carry infinite mass near $\infty$.
- Modes with $n \le -2$ carry infinite mass near $0$.
- The borderline mode $1/z$ is scale-invariant: every dyadic annulus $2^k<|z|<2^{k+1}$ contributes the same amount $2\pi\log 2$. Infinitely many annuli give infinite mass.

So again $f \equiv 0$, and $1/z$ fails, but only logarithmically.

---

## Formal Proof / Solution

Write $\|f\|^2 := \iint |f|^2\,dA$ over the relevant domain.

### (a) Area mean value plus Cauchy–Schwarz

**Step 1: area mean value.** For $f$ holomorphic on a neighbourhood of the closed disk $\overline{D(z_0,R)}$, the circle mean value property gives
$$f(z_0)=\frac{1}{2\pi}\int_0^{2\pi} f(z_0+\rho e^{i\theta})\,d\theta \quad\text{for every } 0<\rho\le R.$$
Multiply by $2\pi\rho$ and integrate over $\rho\in[0,R]$:
$$\pi R^2 f(z_0)=\iint_{D(z_0,R)} f\,dA, \qquad\text{so}\qquad f(z_0)=\frac{1}{\pi R^2}\iint_{D(z_0,R)} f\,dA .$$

**Step 2: Cauchy–Schwarz.**
$$|f(z_0)|\le \frac{1}{\pi R^2}\Big(\iint_{D(z_0,R)}1\,dA\Big)^{1/2}\Big(\iint_{D(z_0,R)}|f|^2\,dA\Big)^{1/2}\le \frac{(\pi R^2)^{1/2}\,\|f\|}{\pi R^2}=\frac{\|f\|}{\sqrt{\pi}\,R}.$$

**Step 3: let $R\to\infty$.** Since $f$ is entire, every $R$ is allowed. Hence $f(z_0)=0$. As $z_0$ was arbitrary, $f\equiv 0$. $\blacksquare$

### (b) Laurent modes are orthogonal

**Step 1: expand.** Write $f(z)=\sum_{n\in\mathbb{Z}} a_n z^n$ on $\mathbb{C}\setminus\{0\}$. The series converges uniformly on each circle $|z|=\rho$.

**Step 2: mass on a circle.** By orthogonality of $\{e^{in\theta}\}$ (Parseval),
$$\int_0^{2\pi}|f(\rho e^{i\theta})|^2\,d\theta = 2\pi\sum_{n}|a_n|^2\rho^{2n}.$$

**Step 3: mass on an annulus.** Integrate against $\rho\,d\rho$ over $r<\rho<R$. All terms are nonnegative, so Tonelli applies:
$$\iint_{r<|z|<R}|f|^2\,dA = 2\pi\sum_{n\in\mathbb{Z}}|a_n|^2\int_r^R \rho^{2n+1}\,d\rho .$$

**Step 4: each term must stay bounded.** The left side is at most $\|f\|^2<\infty$ for all $0<r<R$. Since every term is nonnegative, each single term must stay bounded as $r\to 0$ and $R\to\infty$.
- **$n\ge 0$:** $\int_r^R\rho^{2n+1}\,d\rho\ge \frac{R^{2n+2}-1}{2n+2}\to\infty$. Hence $a_n=0$.
- **$n\le -2$:** $\int_r^R\rho^{2n+1}\,d\rho\ge \frac{r^{2n+2}-1}{|2n+2|}\to\infty$ as $r\to 0$. Hence $a_n=0$.
- **$n=-1$:** $\int_r^R \rho^{-1}\,d\rho=\log(R/r)\to\infty$ at both ends. Hence $a_{-1}=0$.

So $f\equiv 0$. In particular, $1/z$ is **not** in $L^2$:
$$\iint_{r<|z|<R}\frac{dA}{|z|^2}=2\pi\log\frac{R}{r},$$
which diverges logarithmically at both $0$ and $\infty$. $\blacksquare$

### Alternative proof of (b), reusing the idea of (a)

**Step 1: pointwise bound.** At $z_0\ne 0$, apply the area mean value on the largest allowed disk, of radius $R=|z_0|$:
$$|f(z_0)|\le \frac{\|f\|}{\sqrt{\pi}\,|z_0|}.$$

**Step 2: behaviour near $0$.** By Step 1, $z f(z)$ is bounded near $0$. Riemann's removable singularity theorem then says $g(z):=zf(z)$ extends to an entire function.

**Step 3: behaviour near $\infty$.** By Step 1, $g$ is bounded, so $g$ is constant by Liouville. Thus $f=c/z$.

**Step 4: conclude.** The computation above shows $c/z\notin L^2$ unless $c=0$.

### Remark

These results say the Bergman space of square-integrable holomorphic functions on $\mathbb{C}$, or on $\mathbb{C}^*$, is trivial. On the unit disk, by contrast, the same Laurent and Parseval computation shows it is a rich Hilbert space with orthogonal basis $\{z^n\}_{n\ge0}$.
