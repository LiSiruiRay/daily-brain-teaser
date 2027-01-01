# Answer: How Fast Can f Reach Zero?

## Key Idea / Intuition

Think of $(f, g)$ as a point in the plane that starts on the positive $x$-axis at $(f(0), 0)$. Condition 3 says $f$ can shrink only as fast as $g$ is large. Condition 4 says $g$ can grow only as fast as $f$ is large. Together, these say the point's **angle can increase at a rate of at most 1**.

For $f$ to reach $0$, the point must swing from angle $0$ to angle $\pi/2$, which takes time at least $\pi/2$. Pure rotation, $(\cos x, \sin x)$, achieves exactly this, so the answer is $r = \pi/2$.

The absolute values make the angle messy to work with directly. The technical trick is to replace $|g|$ by the smooth, nonnegative majorant $G(x) = \int_0^x f$.

---

## Formal Proof / Solution

**Answer:** $r = \pi/2$.

**Achievability.** Take $f = \cos$ and $g = \sin$. Then $|f'| = |\sin x| = |g|$ and $|g'| = |\cos x| = |f|$. Also $f(0) = 1 > 0$, $g(0) = 0$, and $f(\pi/2) = 0$.

**Lower bound.** Suppose $f, g$ satisfy all five conditions for some $r > 0$.

*Step 1: reduce to the first zero.* Let $r_0 = \inf\{x \in (0, r] : f(x) = 0\}$.

- Since $f$ is continuous and $f(0) > 0$, we have $r_0 > 0$.
- Also $f(r_0) = 0$, $f > 0$ on $[0, r_0)$, and $r_0 \le r$.

It therefore suffices to show $r_0 \ge \pi/2$.

*Step 2: remove the absolute values.* For $x \in [0, r_0]$, define
$$G(x) = \int_0^x f(t)\,dt.$$
Then $G$ has the following properties on $[0, r_0]$:

- $G$ is $C^1$ with $G' = f$.
- $G \ge 0$ and $G(0) = 0$.
- $G(r_0) > 0$, because $f > 0$ on $[0, r_0)$.

By condition 4, for $x \in [0, r_0]$,
$$|g(x)| = \left|\int_0^x g'(t)\,dt\right| \le \int_0^x |f(t)|\,dt = G(x).$$
Combining this with condition 3 gives
$$f'(x) \ge -|f'(x)| \ge -|g(x)| \ge -G(x).$$
So the pair $(f, G)$ satisfies
$$G' = f, \qquad f' \ge -G, \qquad G \ge 0.$$

*Step 3: track the angle.* On $[0, r_0)$ we have $f > 0$, so we may define
$$\varphi(x) = \arctan\frac{G(x)}{f(x)} \in \left[0, \tfrac{\pi}{2}\right).$$
This is the polar angle of the point $(f, G)$. It is differentiable, with
$$\varphi' = \frac{G' f - G f'}{f^2 + G^2} = \frac{f^2 - G f'}{f^2 + G^2}.$$
Since $G \ge 0$ and $-f' \le G$, we get $-G f' \le G^2$. Hence
$$\varphi'(x) \le \frac{f^2 + G^2}{f^2 + G^2} = 1.$$
We have $\varphi(0) = \arctan(0/f(0)) = 0$. By the mean value theorem, $\varphi(x) \le x$ for all $x \in [0, r_0)$.

*Step 4: the angle must reach $\pi/2$.* As $x \to r_0^-$:

- $f(x) \to 0^+$,
- $G(x) \to G(r_0) > 0$.

So $G/f \to +\infty$ and $\varphi(x) \to \pi/2$. Letting $x \to r_0^-$ in $\varphi(x) \le x$ gives
$$\frac{\pi}{2} \le r_0 \le r.$$

Combined with the example $(\cos, \sin)$, the smallest possible value is
$$\boxed{r = \dfrac{\pi}{2}}.$$

---

**Remarks.**

- The obvious alternative is to prove $f(x) \ge f(0)\cos x$ directly from the integral inequality $f(x) \ge f(0) - \int_0^x (x-s) f(s)\,ds$. That comparison does not work, because the negative sign in front of the positive kernel reverses the usual monotonicity. The polar-angle substitution avoids this problem entirely.
- The same idea, writing $(y, y') = \rho(\cos\theta, \sin\theta)$ and bounding $\theta'$, is the **Prüfer transformation**. It is the standard route to the Sturm comparison theorem, which bounds the spacing between zeros of solutions of $y'' + q(x)y = 0$.
