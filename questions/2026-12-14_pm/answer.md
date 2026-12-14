# Answer: Small Steps Fill the Gap: The Limit Points of sin√n

## Key Idea / Intuition

Think of the sequence as a walker whose steps shrink to zero. If the walker keeps returning both near the bottom value $L=\liminf x_n$ and near the top value $U=\limsup x_n$, it must travel between them infinitely often. With tiny steps it cannot jump over any level $c$ in between. It has to land within $\varepsilon$ of $c$ each time it crosses. This is a discrete intermediate value theorem. For $\sin\sqrt n$, the steps of $\sqrt n$ shrink like $1/(2\sqrt n)$ while $\sqrt n\to\infty$, so the angle sweeps around the circle forever with ever finer resolution.

---

## Formal Proof / Solution

**(a)** Since the sequence is bounded, $L=\liminf x_n$ and $U=\limsup x_n$ are finite. Let $S$ denote the set of subsequential limits.

*Inclusion $S\subseteq[L,U]$.* Every subsequential limit lies between $\liminf$ and $\limsup$. Moreover, $L$ and $U$ themselves belong to $S$, by the characterization of $\liminf$ and $\limsup$ as the smallest and largest subsequential limits.

*Inclusion $(L,U)\subseteq S$.* Fix $c$ with $L<c<U$, and fix $\varepsilon>0$. Choose $N$ such that $|x_{n+1}-x_n|<\varepsilon$ for all $n\ge N$.

Because $\liminf x_n<c$, there are infinitely many $n$ with $x_n<c$. Because $\limsup x_n>c$, there are infinitely many $n$ with $x_n>c$.

Now take any $M\ge N$:
- Choose $m\ge M$ with $x_m<c$.
- Some later index has $x_k>c$. Let $j>m$ be the **first** index after $m$ with $x_j\ge c$.
- Then $x_{j-1}<c\le x_j$, so
$$0\le x_j-c < x_j-x_{j-1}<\varepsilon .$$

Since $M$ was arbitrary, there are infinitely many indices $j$ with $|x_j-c|<\varepsilon$. As $\varepsilon$ was arbitrary, we can extract a subsequence converging to $c$, so $c\in S$.

Hence $S=[L,U]$. $\blacksquare$

**(b)** Let $x_n=\sin\sqrt n$. The sine function is 1-Lipschitz, so
$$|x_{n+1}-x_n|\le \sqrt{n+1}-\sqrt n=\frac{1}{\sqrt{n+1}+\sqrt n}\to 0 .$$

Next we show $\limsup x_n=1$. Fix $\delta>0$. For large $n$, the steps of $\sqrt n$ are smaller than $2\delta$. Since $\sqrt n\to\infty$, for every large $k$ some $\sqrt n$ lands in the interval
$$\bigl[\,2\pi k+\tfrac{\pi}{2}-\delta,\ 2\pi k+\tfrac{\pi}{2}+\delta\,\bigr],$$
where $\sin\sqrt n\ge\cos\delta$. Hence $\limsup x_n=1$.

The same argument with $2\pi k-\tfrac{\pi}{2}$ shows $\liminf x_n=-1$.

By (a), every $c\in[-1,1]$ is a subsequential limit. $\blacksquare$

**(c)** Take $x_n=(-1)^n$. This sequence is bounded, with $\liminf=-1$ and $\limsup=1$. Its limit set is $\{-1,1\}$, not $[-1,1]$, because each step has size $2$ and jumps straight over every intermediate level.

For $\sin n$, the steps $|\sin(n+1)-\sin n|$ do **not** tend to $0$, so (a) gives nothing. The needed fact is different and arithmetic: since $\pi$ is irrational, the multiples $n \bmod 2\pi$ are dense in $[0,2\pi)$ (Kronecker/Dirichlet). The mechanism is genuinely different:
- for $\sin\sqrt n$, the angle moves *slowly and continuously*;
- for $\sin n$, the angle moves by a *fixed jump* and only fills the circle because of irrationality.

**Remark (generalization).** The same argument shows that in a compact metric space, if $d(x_n,x_{n+1})\to 0$, then the set of limit points is **connected**. The interval in (a) is the one-dimensional shadow of this fact.
