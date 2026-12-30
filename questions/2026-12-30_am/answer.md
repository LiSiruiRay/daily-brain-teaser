# Answer: Are 1 and 2 in the Same Cycle?

## Key Idea / Intuition

Trace the cycle of $1$ by following arrows: $1 \to \pi(1) \to \pi(\pi(1)) \to \cdots$. At each step, the next element is equally likely to be any value not yet used as an image. That set always contains $1$ itself, which closes the cycle, together with every unvisited element. So exploring the cycle is the same as drawing balls from an urn without replacement until ball $1$ comes out. With this picture, both parts follow by symmetry:

* Element $2$ joins the cycle exactly when ball $2$ is drawn before ball $1$. That happens with probability $\tfrac12$.
* The cycle length is the position of ball $1$ in a random ordering of the balls. That position is uniform on $\{1,\dots,n\}$.

---

## Formal Proof / Solution

**Step 1: Revealing $\pi$ along the cycle of $1$.**

Set $x_0 = 1$. Reveal $x_1 = \pi(x_0)$, then $x_2 = \pi(x_1)$, and so on, stopping the first time some $x_k = 1$.

Suppose we have revealed $\pi(x_0)=x_1, \dots, \pi(x_{k-1}) = x_k$, where $x_1,\dots,x_k$ are distinct and all differ from $1$. We ask which values $\pi(x_k)$ can take.

* It cannot be any of $x_1,\dots,x_k$, since those are already images of other points.
* Every other value is possible. This includes $1$, which closes the cycle, and every element not yet seen.

Fix any one allowed value $v \in \{1,\dots,n\}\setminus\{x_1,\dots,x_k\}$. The permutations consistent with the revealed data and with $\pi(x_k)=v$ are obtained by matching the remaining $n-k-1$ points bijectively to the remaining $n-k-1$ values. There are $(n-k-1)!$ such permutations, whichever $v$ we chose. Hence, conditionally on the past,
$$\pi(x_k) \ \text{is uniform on } \{1,\dots,n\}\setminus\{x_1,\dots,x_k\}.$$

**Step 2: The urn picture.**

Step 1 says that $x_1, x_2, \dots$ has exactly the law of successive draws without replacement from an urn holding balls $1,\dots,n$. The process stops at the moment ball $1$ is drawn. Equivalently:

> Take a uniformly random ordering $(b_1,\dots,b_n)$ of $\{1,\dots,n\}$. The cycle of $1$ is $(1\ b_1\ b_2 \cdots b_{T-1})$, where $T$ is the position of ball $1$, i.e. $b_T = 1$.

**Step 3: Part (b).**

The cycle containing $1$ has length $T$, the position of ball $1$ in a uniformly random ordering. By symmetry,
$$\Pr(\text{cycle of } 1 \text{ has length } k) = \Pr(T = k) = \frac1n, \qquad k = 1,\dots,n.$$

**Step 4: Part (a).**

Element $2$ lies in the cycle of $1$ exactly when ball $2$ appears before ball $1$ in the ordering. Swapping the labels $1$ and $2$ is a measure-preserving bijection on orderings. Therefore
$$\Pr(1 \text{ and } 2 \text{ in the same cycle}) = \Pr(\text{ball } 2 \text{ before ball } 1) = \frac12.$$

*Check using (b):* condition on the cycle length $T=k$. The other $k-1$ members of the cycle form a uniform subset of the remaining $n-1$ elements, so
$$\sum_{k=1}^n \frac1n\cdot\frac{k-1}{n-1} = \frac{1}{n(n-1)}\cdot\frac{(n-1)n}{2} = \frac12.$$

*Sanity check for $n=3$:* three of the six permutations put $1$ and $2$ together, namely $(1\,2)$, $(1\,2\,3)$ and $(1\,3\,2)$. That gives $3/6 = \tfrac12$.

**Bonus.**

The elements $2,\dots,m$ all lie in the cycle of $1$ exactly when they are all drawn before ball $1$. In other words, ball $1$ must come last among the balls $\{1,\dots,m\}$. By symmetry,
$$\Pr(1,2,\dots,m \text{ in the same cycle}) = \frac1m,$$
independent of $n$.

**Remark.** The same urn exploration, repeated cycle after cycle, is the "Chinese restaurant process". It also gives a quick proof that the expected number of cycles is $H_n = 1 + \tfrac12 + \cdots + \tfrac1n$.
