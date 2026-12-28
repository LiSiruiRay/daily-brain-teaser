# Answer: Strict Peaks Are Countable

## Key Idea / Intuition

A strict local maximum at $x$ is witnessed by a small interval in which $x$ is the unique "king." We may shrink that interval so its endpoints are rational, and there are only countably many such intervals. Two different points cannot be kings of the same interval, since each would have to beat the other. So $x\mapsto$ (its rational interval) is injective into a countable set. No regularity of $f$ is needed: the argument is pure counting.

---

## Formal Proof / Solution

**(a)** For each $x\in M$, choose $\delta_x>0$ such that $f(y)<f(x)$ whenever $0<|y-x|<\delta_x$.

Because $\mathbb{Q}$ is dense, we can choose rationals $a_x, b_x$ with
$$x-\delta_x < a_x < x < b_x < x+\delta_x .$$
Then $x$ is the unique maximizer of $f$ on $(a_x,b_x)$:
$$f(y) < f(x)\quad \text{for all } y\in(a_x,b_x),\ y\neq x. \tag{$*$}$$

Define the map
$$\Phi: M\to \mathbb{Q}\times\mathbb{Q},\qquad \Phi(x)=(a_x,b_x).$$

**Claim: $\Phi$ is injective.** Suppose $x\neq x'$ in $M$ with $(a_x,b_x)=(a_{x'},b_{x'})=:(a,b)$.

- Both $x$ and $x'$ lie in $(a,b)$.
- Applying $(*)$ for $x$ with $y=x'$ gives $f(x')<f(x)$.
- Applying $(*)$ for $x'$ with $y=x$ gives $f(x)<f(x')$.

These two inequalities contradict each other, which proves the claim.

Hence $M$ injects into the countable set $\mathbb{Q}\times\mathbb{Q}$, so $M$ is countable. Since $\mathbb{R}$ is uncountable, $M\ne\mathbb{R}$. $\blacksquare$

*Remark.* The same argument applied to $-f$ shows that strict local minima are also countable. So every function, however wild, has only countably many strict local extrema. This holds even for continuous nowhere-differentiable functions, whose local extrema can be dense.

**(b)** Take the floor function $f(x)=\lfloor x\rfloor$.

- If $x\notin\mathbb{Z}$, then $f$ is constant near $x$, so $x$ is a (non-strict) local maximum.
- If $x=n\in\mathbb{Z}$, then $f(n)=n$. Just to the right $f=n$, and just to the left $f=n-1$. So $f(y)\le f(n)$ for all $y$ near $n$.

Thus $f$ has a local maximum at every point, yet it is non-constant. Indeed, its set of distinct values $\mathbb{Z}$ is infinite.

This shows strictness is exactly what makes the injectivity argument work. With non-strict maxima, many points can share the same witnessing interval and tie for the top value.
