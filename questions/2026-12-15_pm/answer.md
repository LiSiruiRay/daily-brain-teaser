# Answer: The Infinite-Dimensional Sphere Is Contractible

## Key Idea / Intuition

In $S^n$ you cannot slide every point to one spot, because there is no room to move points out of the way. In $\ell^2$ the shift $T$ is Hilbert's hotel. It moves everything one slot to the right and frees up the first coordinate $e_1$. The proof has two steps:

1. Slide the identity to $T$ along straight lines. The segment from $x$ to $Tx$ never passes through $0$, so we can renormalize back onto the sphere.
2. Every $Tx$ is orthogonal to $e_1$. So slide all of them to $e_1$ along great-circle arcs, which also never pass through $0$.

For (b), the contraction lets us retract the ball onto its boundary sphere. Composing with the antipodal map gives a map with no fixed point.

---

## Formal Proof / Solution

### (a) $S$ is contractible

Let $T$ be the right shift. It is linear and satisfies $\|Tx\|=\|x\|$. Let $e_1=(1,0,0,\dots)$.

**Step 1: identity $\simeq T$.**

First we show that $(1-t)x+tTx\neq 0$ for every $x\in S$ and $t\in[0,1]$. Suppose instead that $(1-t)x=-tTx$.

- Taking norms gives $1-t=t$, so $t=\tfrac12$.
- Then $x=-Tx$, which reads $(x_1,x_2,x_3,\dots)=(0,-x_1,-x_2,\dots)$.
- Hence $x_1=0$ and $x_{n+1}=-x_n$ for all $n$, so $x=0$.

This contradicts $\|x\|=1$. Therefore
$$H_1(x,t)=\frac{(1-t)x+tTx}{\|(1-t)x+tTx\|}$$
is a continuous map $S\times[0,1]\to S$. It satisfies $H_1(x,0)=x$ and $H_1(x,1)=Tx$.

**Step 2: $T\simeq$ constant $e_1$.**

Since $Tx$ has first coordinate $0$, we have $Tx\perp e_1$, and both are unit vectors. By Pythagoras,
$$\|(1-t)Tx+te_1\|^2=(1-t)^2+t^2\ \ge \tfrac12>0 .$$
So
$$H_2(x,t)=\frac{(1-t)Tx+te_1}{\sqrt{(1-t)^2+t^2}}$$
is a continuous map $S\times[0,1]\to S$. It satisfies $H_2(x,0)=Tx$ and $H_2(x,1)=e_1$.

**Conclusion.** Concatenate the two homotopies:
$$G(x,t)=\begin{cases}H_1(x,2t), & 0\le t\le \tfrac12,\\ H_2(x,2t-1), & \tfrac12\le t\le 1.\end{cases}$$
This is a homotopy from $\mathrm{id}_S$ to the constant map $e_1$. So $S$ is contractible. $\blacksquare$

*(Contrast: in $\mathbb R^{n}$ no linear isometry plays the role of $T$. An injective linear map of $\mathbb R^n$ is surjective, so it frees up no room.)*

### (b) A fixed-point-free self-map of the ball

**A uniformity property of $G$.** For $t\in[\tfrac12,1]$, the distance $\|G(x,t)-e_1\|$ depends only on $t$, not on $x$. Indeed, set $s=2t-1$ and $N=\sqrt{(1-s)^2+s^2}$. Since $Tx\perp e_1$ and $\|Tx\|=1$,
$$\|G(x,t)-e_1\|^2=\frac{(1-s)^2+(s-N)^2}{N^2}.$$
This tends to $0$ as $t\to1$, uniformly in $x$.

**The retraction.** Define $r:B\to S$ by
$$r(y)=G\!\left(\frac{y}{\|y\|},\,1-\|y\|\right)\quad (y\ne0),\qquad r(0)=e_1 .$$

- $r$ is continuous on $B\setminus\{0\}$, as a composition of continuous maps.
- $r$ is continuous at $0$: as $y\to0$, the time parameter $1-\|y\|$ tends to $1$, and the uniformity property gives $r(y)\to e_1$.
- For $\|y\|=1$ we get $r(y)=G(y,0)=y$.

So $r$ is a retraction of $B$ onto $S$.

**The fixed-point-free map.** Set $f=-r:B\to B$. Suppose $f(y)=y$.

- Then $y=-r(y)$ lies on $S$.
- Since $r$ fixes points of $S$, we get $r(y)=y$, hence $y=-y$, so $y=0$.
- This contradicts $y\in S$.

So $f$ is a continuous self-map of the closed unit ball with no fixed point. $\blacksquare$

**Moral.** Brouwer's theorem is really the statement "$S^{n-1}$ is not a retract of $D^n$," and it relies on finite-dimensionality. Schauder's fixed point theorem rescues the infinite-dimensional case only by adding a compactness hypothesis on the map. Our $f$ is not compact.
