# Answer: Smooth the Smooth, or Smooth the Residuals?

## Key Idea / Intuition

A smoothing spline is a *shrinking* smoother, not a projection. In a suitable orthonormal basis of $\mathbb R^n$, it multiplies each "wiggliness mode" by a factor $1/(1+\lambda d_j)$.

The penalty $\int (g'')^2$ is blind to straight lines. So the constant and linear modes have $d_j=0$ and are passed through untouched, while every other mode is shrunk by a factor strictly less than 1.

- If you keep smoothing the fit, everything except the linear part decays geometrically. The fit straightens into the OLS line.
- If you keep smoothing the residuals, you keep adding back what was removed. The fit climbs all the way back to the raw data, i.e. interpolation.

The same eigenvectors serve both procedures; only the multipliers differ: $\theta^k$ in (a) versus $1-(1-\theta)^k$ in (b).

---

## Formal Proof / Solution

**Step 1: Eigen-decomposition.** Since $K$ is symmetric positive semidefinite, write

$$K=\sum_{j=1}^n d_j u_ju_j^\top, \qquad d_j\ge 0,$$

with $\{u_j\}$ orthonormal. Then

$$S_\lambda=\sum_{j=1}^n \theta_j\,u_ju_j^\top, \qquad \theta_j=\frac{1}{1+\lambda d_j}\in(0,1].$$

So $\theta_j=1$ exactly when $d_j=0$.

**Step 2: The null space of $K$ is $\mathcal L=\operatorname{span}\{\mathbf 1,\mathbf x\}$.**

- Suppose $f_i=a+bx_i$. The line $g(t)=a+bt$ is a natural cubic spline that interpolates $f$, and by uniqueness of the interpolant it equals $g_f$. Hence $f^\top Kf=\int 0=0$.
- Conversely, suppose $f^\top Kf=0$. Then $g_f''\equiv 0$, so $g_f$ is linear and $f\in\mathcal L$.
- For a positive semidefinite $K$, $f^\top Kf=0$ if and only if $Kf=0$.

Because the $x_i$ are distinct, $\dim\mathcal L=2$. Therefore exactly two eigenvalues satisfy $\theta_j=1$, and their eigenvectors span $\mathcal L$. The remaining $n-2$ eigenvalues satisfy $0<\theta_j<1$.

**(a) Smoothing the smooth.** We have

$$S_\lambda^k=\sum_j \theta_j^k\,u_ju_j^\top \;\xrightarrow[k\to\infty]{}\; \sum_{j:\,d_j=0}u_ju_j^\top = P_{\mathcal L}.$$

Here $P_{\mathcal L}$ is the orthogonal projection onto $\operatorname{span}\{\mathbf 1,\mathbf x\}$. This is precisely the OLS hat matrix $H=X(X^\top X)^{-1}X^\top$ with $X=[\mathbf 1\ \mathbf x]$. So

$$\lim_{k\to\infty} S_\lambda^k\,y = Hy,$$

the fitted values of the least-squares straight line.

- Convergence is geometric, with rate $\max_{d_j>0}\theta_j=1/(1+\lambda d_{\min}^+)$, where $d_{\min}^+$ is the smallest positive $d_j$.
- In degrees-of-freedom language, $\operatorname{tr}(S_\lambda^k)\downarrow 2$.

**(b) Smoothing the residuals.** Let $r^{(k)}=y-f^{(k)}$. Then

$$r^{(k)}=r^{(k-1)}-S_\lambda r^{(k-1)}=(I-S_\lambda)\,r^{(k-1)}.$$

Since $r^{(0)}=y$, this gives

$$f^{(k)}=\big(I-(I-S_\lambda)^k\big)y.$$

Now $I-S_\lambda=\sum_j(1-\theta_j)\,u_ju_j^\top$ with

$$1-\theta_j=\frac{\lambda d_j}{1+\lambda d_j}\in[0,1).$$

Hence $(I-S_\lambda)^k\to 0$, and

$$\lim_{k\to\infty} f^{(k)} = y .$$

The boosted fit interpolates the data, and $\operatorname{tr}\big(I-(I-S_\lambda)^k\big)\uparrow n$. In practice this is why boosting must be stopped early: the iteration count $k$ plays the role of the regularization parameter.

**Bonus: the regression line never changes.**

1. $S_\lambda$ fixes $\mathcal L$, so $S_\lambda H=H$.
2. Both $S_\lambda$ and $H$ are symmetric, so transposing gives $HS_\lambda=(S_\lambda H)^\top=H^\top=H$.
3. By induction, $HS_\lambda^k=H$, so $H\hat y^{(k)}=Hy$.

Equivalently, $\sum_i(\hat y^{(k)}_i-y_i)=0$ and $\sum_i x_i(\hat y^{(k)}_i-y_i)=0$. Every smoothed curve has the same mean and the same OLS slope as the data. Smoothing only shrinks the non-linear components, which is exactly why the limit in (a) is the OLS line.
