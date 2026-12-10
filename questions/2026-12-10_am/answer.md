# Answer: The Cotangent That Counts the Integers

## Key Idea / Intuition

The function $\pi\cot(\pi z)$ acts as an integer detector: it has a simple pole of residue exactly $1$ at each $n\in\mathbb{Z}$. So $\pi\cot(\pi z)\,g(z)$ has residue $g(n)$ at each integer $n$. If the contour integral over huge contours vanishes, the sum $\sum g(n)$ is minus the residues at the poles of $g$ itself. Here $g(z) = 1/(u+z)^2$ has one double pole at $z=-u$. Its residue is minus the derivative of $\pi\cot$ there, which is where $\pi^2/\sin^2$ comes from. Basel then falls out by comparing Laurent expansions at $u=0$.

---

## Formal Proof / Solution

**Setup.** Fix $u\notin\mathbb{Z}$ and let
$$f(z) = \frac{\pi\cot(\pi z)}{(u+z)^2}.$$

**Step 1: Residues.**

- At $z=n\in\mathbb{Z}$: since $\sin(\pi z)$ has a simple zero with derivative $\pi\cos(\pi n)$, the function $\pi\cot(\pi z)$ has residue $\pi\cos(\pi n)/(\pi\cos(\pi n)) = 1$. Hence
$$\operatorname{Res}_{z=n} f = \frac{1}{(u+n)^2}.$$
- At $z=-u$: there is a double pole. For $h(z)=\pi\cot(\pi z)$ holomorphic near $-u$, we have
$$\operatorname{Res}_{z=-u}\frac{h(z)}{(z+u)^2} = h'(-u) = -\frac{\pi^2}{\sin^2(-\pi u)} = -\frac{\pi^2}{\sin^2(\pi u)}.$$

**Step 2: The contour.** Let $Q_N$ be the square with vertices $\pm(N+\tfrac12)\pm i(N+\tfrac12)$. Its sides pass halfway between consecutive integers. We claim $|\cot(\pi z)|\le B$ on every $Q_N$, with $B$ independent of $N$:

- **Vertical sides**, $z = \pm(N+\tfrac12)+iy$: by $\pi$-periodicity,
$$\cot(\pi z)=\cot\!\left(\tfrac{\pi}{2}+i\pi y\right) = -\tan(i\pi y) = -i\tanh(\pi y),$$
which has modulus $\le 1$.
- **Horizontal sides**, $|y| = N+\tfrac12\ge \tfrac12$: writing $\cot(\pi z) = i\,\dfrac{e^{2\pi i z}+1}{e^{2\pi i z}-1}$ gives
$$|\cot(\pi z)| \le \frac{1+e^{-2\pi|y|}}{1-e^{-2\pi|y|}} = \coth(\pi|y|)\le \coth(\pi/2).$$

So $B=\coth(\pi/2)$ works.

**Step 3: The integral vanishes.** Every $z\in Q_N$ has $|z|\ge N+\tfrac12$, so for large $N$ we get $|u+z|\ge N+\tfrac12-|u|$. The perimeter of $Q_N$ is $8(N+\tfrac12)$. Therefore
$$\left|\oint_{Q_N} f\,dz\right| \le \frac{\pi B\cdot 8(N+\tfrac12)}{(N+\tfrac12-|u|)^2}\xrightarrow[N\to\infty]{}0.$$

**Step 4: Residue theorem.** For $N>|u|$, the poles inside $Q_N$ are $n=-N,\dots,N$ and $-u$. Hence
$$\frac{1}{2\pi i}\oint_{Q_N} f\,dz = \sum_{n=-N}^{N}\frac{1}{(u+n)^2} - \frac{\pi^2}{\sin^2(\pi u)}.$$
Letting $N\to\infty$, the left side tends to $0$. This proves
$$\boxed{\sum_{n\in\mathbb{Z}}\frac{1}{(u+n)^2} = \frac{\pi^2}{\sin^2(\pi u)}}.$$

**Step 5: Basel.** Split off the $n=0$ term:
$$\frac{1}{u^2} + \sum_{n\neq 0}\frac{1}{(u+n)^2} = \frac{\pi^2}{\sin^2(\pi u)}.$$

*Right side near $0$.* From $\sin(\pi u) = \pi u\left(1-\frac{\pi^2u^2}{6}+O(u^4)\right)$ we get
$$\sin^2(\pi u) = \pi^2u^2\left(1-\tfrac{\pi^2u^2}{3}+O(u^4)\right),$$
so
$$\frac{\pi^2}{\sin^2(\pi u)} = \frac{1}{u^2}\left(1+\frac{\pi^2u^2}{3}+O(u^4)\right) = \frac{1}{u^2}+\frac{\pi^2}{3}+O(u^2).$$

*Left side near $0$.* For $|u|\le\tfrac12$ and $n\ne0$ we have $|u+n|\ge |n|/2$. So the series $\sum_{n\neq0}(u+n)^{-2}$ is dominated by $\sum 4/n^2$. By the Weierstrass M-test it converges uniformly, hence is continuous at $u=0$.

*Comparison.* Cancel $1/u^2$ on both sides and let $u\to0$:
$$\sum_{n\neq 0}\frac{1}{n^2} = \frac{\pi^2}{3}\quad\Longrightarrow\quad \sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}. \qquad\blacksquare$$

**Bonus.** Keeping the next term of the expansion gives $\zeta(4)=\pi^4/90$. Differentiating the identity in $u$ gives $\sum (u+n)^{-k}$ for every $k\ge 2$, and hence $\zeta(2m)$ for all $m$.
