# Answer: Cutting an Interval into Countably Many Closed Pieces

## Key Idea / Intuition

Collect all the boundary points of all the pieces into a set $B$, the "seams." This set is closed, so it is a complete metric space. It is also a countable union of closed sets, namely the individual boundaries.

The Baire category theorem then says that one piece $F_n$ must own a whole open chunk of the seams. Zoom in on that chunk. No other piece can appear there, because entering another piece would require crossing one of *its* seams. So the chunk lies inside $F_n$. But then it is interior to $F_n$ and contains no seams at all, which is a contradiction.

---

## Formal Proof / Solution

Throughout, interiors $\operatorname{int}$ and boundaries $\partial$ are taken relative to $[0,1]$. Suppose, for contradiction, that at least two of the $F_n$ are nonempty.

**Step 1: The seam set.** Define
$$B=\bigcup_{n}\partial F_n .$$
Since $F_n$ is closed, $\partial F_n\subseteq F_n$. Because the $F_n$ are disjoint, this gives
$$B\cap F_n=\partial F_n \quad\text{for every } n. \tag{$*$}$$

**Step 2: $B$ is closed.** We show that
$$[0,1]\setminus B=\bigcup_n \operatorname{int}F_n .$$

- Let $x\notin B$. Then $x$ lies in a unique $F_n$ and $x\notin\partial F_n$, so $x\in\operatorname{int}F_n$.
- Conversely, let $x\in\operatorname{int}F_n$. Then $x\notin\partial F_n$. Also $x\notin F_m\supseteq\partial F_m$ for every $m\neq n$. Hence $x\notin B$.

The right-hand side is a union of open sets, so it is open, and therefore $B$ is closed.

**Step 3: $B\neq\varnothing$.** If $B=\varnothing$, then every $F_n=\operatorname{int}F_n$ is open. That would split $[0,1]$ into at least two disjoint nonempty open sets, contradicting connectedness.

**Step 4: Baire.** $B$ is a nonempty closed subset of $[0,1]$, so it is a complete metric space. It is the countable union of the closed sets $\partial F_n$. By the Baire category theorem, some $\partial F_n$ has nonempty interior in $B$.

Concretely, there is a relatively open interval $I\subseteq[0,1]$ such that
$$\varnothing\neq I\cap B\subseteq \partial F_n .$$

**Step 5: No other piece meets $I$.** Fix $m\neq n$.

1. By $(*)$, $I\cap\partial F_m\subseteq I\cap B\cap F_m\subseteq F_n\cap F_m=\varnothing$. So $I$ contains no seam of $F_m$.
2. Recall a basic fact: a connected set that meets both $A$ and its complement must meet $\partial A$.
3. Suppose $I$ met $F_m$. Since $I$ also contains a point of $\partial F_n\subseteq F_n$, which is not in $F_m$, it would meet the complement of $F_m$ too. As $I$ is connected, $I$ would then meet $\partial F_m$. This contradicts point 1.
4. Hence $I\cap F_m=\varnothing$.

**Step 6: Contradiction.** Since $I$ misses every $F_m$ with $m\ne n$, we get $I\subseteq F_n$. Because $I$ is open, $I\subseteq\operatorname{int}F_n$, so $I\cap\partial F_n=\varnothing$. But Step 4 says $I\cap B\subseteq \partial F_n$ is nonempty. This contradiction shows at most one $F_n$ is nonempty. $\blacksquare$

---

### Remarks

- This is **Sierpiński's theorem (1918)**. The same proof works for any compact connected Hausdorff space: no such space can be written as a countable disjoint union of two or more nonempty closed sets. For example, the circle and the square cannot be cut this way.
- The argument is a template worth remembering: **pass to the closed set of "bad points" and apply Baire there, not in the whole space.**
- **Why the naive argument fails.** A countable union of closed sets need not be closed. So the union of all the other $F_m$ need not be closed, and $F_n$ need not be open. The seam set $B$ is exactly what repairs this.
- **The analogous statement for $\mathbb R$.** It also holds, but it is not a direct copy of the proof above, since $\mathbb R$ is not compact. The fix is to intersect each $F_n$ with a closed interval $[a,b]$ and apply the theorem to that interval. If two pieces met $\mathbb R$, some $[a,b]$ would meet both of them.
