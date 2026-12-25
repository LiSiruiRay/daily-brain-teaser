# Answer: A Rotation That Steers Itself Toward π

## Key Idea / Intuition

The formula is the matrix of a rotation by angle $y_n$ applied to the vector $(x_n, y_n)$. So the point stays on the unit circle, where $(0.8)^2 + (0.6)^2 = 1$. Write it as $(\cos\theta_n, \sin\theta_n)$. Then the rule says "rotate by your own height," which gives

$$\theta_{n+1} = \theta_n + \sin\theta_n.$$

The height $\sin\theta$ stays positive while you are in the upper half-plane, so the angle keeps increasing. As $\theta \to \pi$ the height dies off, so the point creeps toward $(-1, 0)$ and never overshoots. The limits are therefore $x_n \to -1$ and $y_n \to 0$.

---

## Formal Proof / Solution

**Step 1: The recursion is a rotation.** In matrix form,

$$
\begin{pmatrix} x_{n+1} \\ y_{n+1} \end{pmatrix}
=
\begin{pmatrix} \cos y_n & -\sin y_n \\ \sin y_n & \cos y_n \end{pmatrix}
\begin{pmatrix} x_n \\ y_n \end{pmatrix}.
$$

Rotations preserve length, so $x_n^2 + y_n^2 = x_1^2 + y_1^2 = 1$ for all $n$.

**Step 2: Reduce to an angle iteration.** Write $(x_n, y_n) = (\cos\theta_n, \sin\theta_n)$. Start from $\theta_1 = \arcsin(0.6) \in (0, \pi/2)$. Rotating by $y_n = \sin\theta_n$ adds that amount to the angle. So we may take

$$
\theta_{n+1} = g(\theta_n), \qquad g(\theta) = \theta + \sin\theta .
$$

**Step 3: $\theta_n$ increases and stays below $\pi$.** We have $g'(\theta) = 1 + \cos\theta \ge 0$, so $g$ is nondecreasing. Also $g(\pi) = \pi$.

If $0 < \theta < \pi$, two facts hold:
- $g(\theta) > \theta$, because $\sin\theta > 0$.
- $g(\theta) < g(\pi) = \pi$. Here $g$ is strictly increasing on $[0, \pi]$, since $g' > 0$ except at the single point $\theta = \pi$.

By induction from $\theta_1 \in (0, \pi)$, the sequence satisfies

$$0 < \theta_1 < \theta_2 < \cdots < \pi.$$

**Step 4: Identify the limit.** A bounded increasing sequence converges, so $\theta_n \to L \in (0, \pi]$. By continuity of $g$, we get $L = L + \sin L$. Hence $\sin L = 0$, and the only option in $(0, \pi]$ is $L = \pi$.

**Step 5: Conclude.** By continuity of $\cos$ and $\sin$,

$$
\lim_{n\to\infty} x_n = \cos\pi = -1, \qquad \lim_{n\to\infty} y_n = \sin\pi = 0 .
$$

Both limits exist.

---

## Bonus: Cubic Convergence to π

Write $\theta_n = \pi - \varepsilon_n$. Then

$$
\varepsilon_{n+1} = \pi - g(\pi - \varepsilon_n) = \varepsilon_n - \sin\varepsilon_n = \frac{\varepsilon_n^3}{6} - \cdots,
$$

so the error is roughly cubed at each step. This happens because $g'(\pi) = g''(\pi) = 0$.

Starting from $\theta = 3$, the first step gives an error of about $5 \times 10^{-4}$. The next step gives about $2 \times 10^{-11}$. The catch is that computing $\sin$ to high precision already requires knowing $\pi$, which is why the method is impractical.
