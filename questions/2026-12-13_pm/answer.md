# Answer: Why Spectral Clustering Works: Counting Components with the Laplacian

## Key Idea / Intuition

The quadratic form of $L$ is a "roughness penalty": $f^\top L f$ adds up the squared differences of $f$ across edges. A vector has zero roughness exactly when it is constant on every connected piece, so $\ker L$ is spanned by the component indicators.

Any orthonormal basis of that kernel is just a rotation of the normalized indicators. Rotating cannot mix points that started out identical, and it cannot destroy orthogonality. So every vertex in component $k$ is sent to the same point, and different components are sent to orthogonal points.

---

## Formal Proof / Solution

**Step 1: The quadratic form.** For any $f\in\mathbb{R}^N$, we use the symmetry of $W$ to expand:

$$
f^\top L f=\sum_i g_i f_i^2-\sum_{i,j} w_{ij}f_if_j
=\tfrac12\sum_{i,j} w_{ij}\,(f_i^2+f_j^2-2f_if_j)
=\tfrac12\sum_{i,j} w_{ij}(f_i-f_j)^2 .
$$

Every weight is nonnegative, so $f^\top L f\ge 0$. Hence **$L$ is positive semidefinite**.

**Step 2: The kernel.** For a PSD matrix, $Lf=0 \iff f^\top L f=0$.

- The forward direction is trivial.
- For the converse, write $f^\top L f=\|L^{1/2}f\|^2=0$. This gives $L^{1/2}f=0$, and therefore $Lf=0$.

By Step 1, $f^\top Lf=0$ holds iff $f_i=f_j$ whenever $w_{ij}>0$, that is, iff $f$ agrees across every edge.

Now suppose $i$ and $j$ lie in the same component. Then there is a path $i=v_0,v_1,\dots,v_r=j$ along edges, and $f_{v_0}=f_{v_1}=\cdots=f_{v_r}$. So $f$ is constant on each component $C_1,\dots,C_m$. Conversely, any such $f$ is in the kernel, because no edge joins two different components. Therefore

$$
\ker L=\operatorname{span}\{\mathbf 1_{C_1},\dots,\mathbf 1_{C_m}\}.
$$

The indicator vectors have disjoint supports, so they are linearly independent. Since $L$ is symmetric, its algebraic and geometric multiplicities agree. So **eigenvalue $0$ has multiplicity exactly $m$**. In particular, a connected graph has only the constant vector in its kernel.

**Step 3: The canonical basis.** Let $n_k=|C_k|$ and define

$$
U=\Big[\tfrac{\mathbf 1_{C_1}}{\sqrt{n_1}}\ \cdots\ \tfrac{\mathbf 1_{C_m}}{\sqrt{n_m}}\Big]\in\mathbb R^{N\times m}.
$$

The columns of $U$ form an orthonormal basis of $\ker L$. If $i\in C_k$, then row $i$ of $U$ is $e_k^\top/\sqrt{n_k}$.

**Step 4: Any other basis is a rotation.** Let $Z$ have orthonormal columns spanning $\ker L$. Then $UU^\top$ is the orthogonal projection onto $\ker L$, so $UU^\top Z=Z$. Set $Q=U^\top Z\in\mathbb R^{m\times m}$. Then

$$
Z = UQ, \qquad Q^\top Q = Z^\top U U^\top Z = Z^\top Z = I_m ,
$$

so $Q$ is orthogonal. Let $q_k^\top$ denote the $k$-th row of $Q$. For $i\in C_k$,

$$
\text{row}_i(Z)=\text{row}_i(U)\,Q=\frac{e_k^\top Q}{\sqrt{n_k}}=\frac{q_k^\top}{\sqrt{n_k}} .
$$

**Step 5: Conclusion.** Every vertex of $C_k$ is mapped to the same point $q_k/\sqrt{n_k}$. The rows of an orthogonal matrix are orthonormal, so these $m$ points satisfy

$$
\Big\langle \tfrac{q_k}{\sqrt{n_k}},\tfrac{q_l}{\sqrt{n_l}}\Big\rangle=\frac{\delta_{kl}}{n_k}.
$$

They are therefore nonzero, mutually orthogonal, and in particular distinct. So the rows of $Z$ form exactly $m$ distinct, orthogonal "super-points", one per component. Any reasonable $k$-means run with $k=m$ separates them perfectly. $\blacksquare$

---

**Remarks.**

- In practice the similarity graph is only *nearly* disconnected: a few weak edges join the clusters. Then $\ker L$ is replaced by the span of the $m$ smallest eigenvectors. Matrix perturbation theory (Davis–Kahan) says this span is close to the ideal one, so the rows of $Z$ sit in $m$ tight, nearly orthogonal clumps.
- This is why spectral clustering can separate the concentric rings in ESL's Figure 14.29, where plain $k$-means on the raw coordinates struggles.
- The "ignore the trivial constant eigenvector" convention corresponds to the connected case, where the kernel is just $\operatorname{span}\{\mathbf 1\}$.
