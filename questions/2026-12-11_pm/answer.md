# Answer: Four Points, All Odd Distances

## Key Idea / Intuition

Put one point at the origin. The other three points give three vectors in a $2$-dimensional space, so they are linearly dependent and their Gram matrix (the matrix of dot products) has determinant $0$. The law of cosines writes each dot product in terms of squared distances. Every odd square is $\equiv 1 \pmod 8$, so twice the Gram matrix is congruent mod $8$ to a fixed matrix: $2$ on the diagonal and $1$ off it. That fixed matrix has determinant $4$, which is not $0 \pmod 8$. This contradicts the determinant being $0$.

---

## Formal Proof / Solution

**Setup.** Suppose $P_0, P_1, P_2, P_3$ are points in $\mathbb{R}^2$ with all distances $d_{ij} = |P_i P_j|$ odd integers. Define
$$v_i = P_i - P_0, \qquad i = 1,2,3.$$

**Step 1: The Gram determinant vanishes.** Let $G$ be the $3\times 3$ Gram matrix $G_{ij} = v_i \cdot v_j$. Write $V$ for the $2\times 3$ matrix with columns $v_1, v_2, v_3$. Then $G = V^{\mathsf T} V$, which has rank at most $2$. Hence
$$\det G = 0.$$

**Step 2: Express $G$ through the distances.** By the law of cosines,
$$d_{ij}^2 = |v_i - v_j|^2 = |v_i|^2 + |v_j|^2 - 2\, v_i\cdot v_j.$$
Since $|v_i| = d_{0i}$, we get
$$2G_{ii} = 2d_{0i}^2, \qquad 2G_{ij} = d_{0i}^2 + d_{0j}^2 - d_{ij}^2 \quad (i\neq j).$$
So $M := 2G$ is an **integer** matrix.

**Step 3: Reduce mod 8.** Every odd square satisfies
$$(2k+1)^2 = 4k(k+1) + 1 \equiv 1 \pmod 8,$$
because $k(k+1)$ is even. Applying this to each entry of $M$:
- each diagonal entry is $2d_{0i}^2 \equiv 2 \pmod 8$;
- each off-diagonal entry is $d_{0i}^2 + d_{0j}^2 - d_{ij}^2 \equiv 1 + 1 - 1 = 1 \pmod 8$.

Therefore
$$M \equiv \begin{pmatrix} 2 & 1 & 1\\ 1 & 2 & 1 \\ 1 & 1 & 2\end{pmatrix} = I + J \pmod 8,$$
where $J$ is the all-ones matrix.

**Step 4: Compare determinants.** The determinant is a polynomial with integer coefficients in the entries. So integer matrices that agree entrywise mod $8$ have determinants that agree mod $8$.

The eigenvalues of $I + J$ are $1, 1, 1+3 = 4$, so
$$\det M \equiv \det(I+J) = 4 \pmod 8.$$

On the other hand, by Step 1,
$$\det M = \det(2G) = 2^3 \det G = 0.$$

This gives $0 \equiv 4 \pmod 8$, a contradiction. Hence no such four points exist. $\blacksquare$

---

### Remarks

- **Why mod 8 and not mod 4?** Modulo $4$, $\det(I+J) = 4 \equiv 0$, so there is no contradiction. The argument needs the fact that odd squares are $1 \bmod 8$, not merely $1 \bmod 4$.
- **The real content.** The "plane" hypothesis enters only through $\operatorname{rank} G \le 2$. In $\mathbb{R}^3$ the same Gram matrix may be nonsingular. For example, the regular tetrahedron with side $1$ has four points with all distances odd.
- **The general picture.** Graham, Rothschild and Straus (1974) showed that $n+2$ points in $\mathbb{R}^n$ with all mutual distances odd integers exist **if and only if $n \equiv 14 \pmod{16}$**. The proof uses the same Gram-matrix-mod-$8$ idea with $(n+1)\times(n+1)$ matrices.
