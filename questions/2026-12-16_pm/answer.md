# Answer: The 100 Prisoners and the Cycle-Following Strategy

## Key Idea / Intuition

No strategy can push any *individual* prisoner's chance above $1/2$: they see only half the boxes. The prisoners can instead control how their fates are **correlated**. They want a strategy where all succeed together or many fail together, so that the failures pile up in the same unlucky permutations.

The strategy is to follow the cycles of the permutation. Prisoner $i$ starts at box $i$ and keeps going to the box named by the slip just found. Then prisoner $i$ succeeds exactly when the cycle of $\sigma$ through $i$ has length at most 50. Everyone succeeds exactly when the random permutation has **no cycle longer than 50**, and that event is surprisingly likely.

---

## Formal Proof / Solution

**Setup.** Let $\sigma$ be the random permutation of $\{1,\dots,2n\}$, where box $b$ contains slip $\sigma(b)$. Here $2n=100$.

**The strategy.** Prisoner $i$ opens box $i$ and reads $\sigma(i)$. If this is not $i$, they open box $\sigma(i)$ and read $\sigma^2(i)$. They continue in this way, opening boxes $i, \sigma(i), \sigma^2(i), \dots$ until they find slip $i$ or run out of their $n$ openings.

**Step 1: When does prisoner $i$ succeed?**
- The boxes visited, $i, \sigma(i), \sigma^2(i),\dots$, trace out the cycle of $\sigma$ containing $i$.
- Suppose this cycle has length $L$, so that $\sigma^L(i)=i$.
- Then slip $i$ sits in box $\sigma^{L-1}(i)$, which is the $L$-th box opened. The walk can never wander off the cycle, and it returns to its start precisely there.
- So prisoner $i$ succeeds if and only if $L \le n$.

**Step 2: When does everyone succeed?**
All prisoners succeed if and only if **every cycle of $\sigma$ has length $\le n$**. Prisoners on a long cycle all fail together, which is exactly the correlation we wanted.

**Step 3: Probability of a long cycle.** Fix $k>n$ and count the permutations of $[2n]$ that have a cycle of length exactly $k$. Since $k > n = \tfrac{2n}{2}$, there can be at most one such cycle.
- Choose its elements: $\binom{2n}{k}$ ways.
- Arrange them in a cycle: $(k-1)!$ ways.
- Permute the remaining elements arbitrarily: $(2n-k)!$ ways.

The total count is
$$\binom{2n}{k}(k-1)!\,(2n-k)! = \frac{(2n)!}{k}.$$
So
$$\Pr(\sigma \text{ has a cycle of length } k) = \frac{1}{k}\qquad (k>n).$$

For different $k>n$ these events are disjoint, again because two cycles longer than $n$ cannot fit inside $2n$ elements. Hence
$$\Pr(\text{failure}) = \sum_{k=n+1}^{2n}\frac1k = H_{2n}-H_n .$$

**Step 4: The answer.** For $2n=100$:
$$\Pr(\text{all succeed}) = 1-\left(\frac1{51}+\frac1{52}+\cdots+\frac1{100}\right) \approx 1-0.6882 = 0.3118 .$$

**Step 5: A uniform bound.** Since $1/x$ is decreasing, $\frac1k < \int_{k-1}^{k}\frac{dx}{x}$. Summing over $k = n+1,\dots,2n$ gives
$$H_{2n}-H_n=\sum_{k=n+1}^{2n}\frac1k < \int_n^{2n}\frac{dx}{x} = \ln 2.$$
Therefore
$$\Pr(\text{all succeed}) > 1-\ln 2 \approx 0.3069 \quad\text{for every } n.$$

The success probability does not decay to zero as the prison grows. It decreases to $1-\ln 2$. Compare this with $2^{-2n}$ for independent random guessing.

**Remarks.**
- Each prisoner's individual success probability is still exactly $1/2$. That is $\Pr(\text{cycle through } i \text{ has length} \le n)$, since the cycle length through a fixed element is uniform on $\{1,\dots,2n\}$. The entire gain comes from correlation.
- This strategy is in fact **optimal** (Curtin–Warshauer, 2006).
- A clever guard could defeat it by choosing a permutation containing a single 100-cycle. The prisoners can defend against this by first relabelling the boxes with a secret random permutation agreed in advance.
