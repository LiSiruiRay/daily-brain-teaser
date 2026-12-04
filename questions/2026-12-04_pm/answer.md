# Answer: A Division That Always Comes Out Even

## Key Idea / Intuition

A nonlinear recurrence that keeps dividing is suspicious. The divisions come out exact because the sequence secretly satisfies a **linear** recurrence, $Q_n = xQ_{n-1} - Q_{n-2}$, which plainly has integer coefficients. The given quadratic relation $Q_{n-1}^2 - Q_nQ_{n-2} = 1$ is just a "Cassini identity" for that linear recurrence. Identities of this kind come for free from a determinant: each step multiplies a $2\times 2$ matrix by a matrix of determinant $1$.

Trigonometrically, these are Chebyshev polynomials. With $x = 2\cos\theta$, we have $Q_n = \dfrac{\sin((n+1)\theta)}{\sin\theta}$, and the identity $\sin^2(n\theta) - \sin((n+1)\theta)\sin((n-1)\theta) = \sin^2\theta$ is exactly the given recurrence.

---

## Formal Proof / Solution

**Step 1: Define the candidate.** Let
$$
P_{-1} = 0,\quad P_0 = 1,\quad P_1 = x,\quad P_n = xP_{n-1} - P_{n-2}\ \ (n\ge 1).
$$
Clearly each $P_n \in \mathbb{Z}[x]$. By induction, $P_n$ is monic of degree $n$, so $P_n \neq 0$ for $n \ge 0$.

**Step 2: The Cassini-type identity via determinants.** For $n \ge 1$, set
$$
M_n = \begin{pmatrix} P_{n-1} & P_n \\ P_{n-2} & P_{n-1}\end{pmatrix},\qquad T = \begin{pmatrix} x & -1 \\ 1 & 0\end{pmatrix}.
$$
Using the linear recurrence,
$$
T M_n = \begin{pmatrix} xP_{n-1} - P_{n-2} & xP_n - P_{n-1} \\ P_{n-1} & P_n\end{pmatrix} = \begin{pmatrix} P_n & P_{n+1} \\ P_{n-1} & P_n\end{pmatrix} = M_{n+1}.
$$
Since $\det T = 1$, we get $\det M_{n+1} = \det M_n = \cdots = \det M_1$. Here
$$
\det M_1 = P_0^2 - P_1P_{-1} = 1.
$$
Hence for all $n \ge 1$:
$$
P_{n-1}^2 - P_nP_{n-2} = 1.
$$

**Step 3: $P_n$ obeys the original recurrence.** For $n \ge 2$, $P_{n-2} \ne 0$. So the identity above can be rewritten as
$$
P_n = \frac{P_{n-1}^2 - 1}{P_{n-2}}.
$$

**Step 4: Conclude by induction.** We have $Q_0 = P_0$ and $Q_1 = P_1$. Suppose $Q_k = P_k$ for all $k < n$. Then
$$
Q_n = \frac{Q_{n-1}^2 - 1}{Q_{n-2}} = \frac{P_{n-1}^2 - 1}{P_{n-2}} = P_n.
$$
Thus $Q_n = P_n \in \mathbb{Z}[x]$ for all $n$. $\blacksquare$

**Sanity check:** $P_2 = x^2 - 1$, $P_3 = x^3 - 2x$, $P_4 = x^4 - 3x^2 + 1$. These match $Q_2$, $Q_3$, $Q_4$.

---

## Alternative Route: Finding the Linear Recurrence Directly

This route starts from the $Q_n$ and discovers the linear recurrence. Subtract consecutive instances of the defining relation:
$$
Q_{n-1}^2 - Q_nQ_{n-2} = 1 = Q_n^2 - Q_{n+1}Q_{n-1}.
$$
Rearranging gives
$$
Q_{n-1}\big(Q_{n-1} + Q_{n+1}\big) = Q_n\big(Q_n + Q_{n-2}\big).
$$
Dividing by $Q_nQ_{n-1}$ shows that
$$
\frac{Q_{n+1} + Q_{n-1}}{Q_n} = \frac{Q_n + Q_{n-2}}{Q_{n-1}}.
$$
So this ratio is the same rational function for every $n$. At $n = 2$ it equals $\dfrac{(x^2-1) + 1}{x} = x$. Hence $Q_{n+1} = xQ_n - Q_{n-1}$.

---

## Why It's Beautiful

- **Hidden linearity:** a nonlinear, division-based recurrence has integer outputs because it is a disguised linear one.
- **Determinants give Cassini identities:** the same argument gives $F_{n-1}F_{n+1} - F_n^2 = (-1)^n$ for Fibonacci numbers. In general, every second-order linear recurrence satisfies a quadratic "conserved quantity."
- **Laurent phenomenon:** this is a gentle first example of the phenomenon behind Somos sequences and cluster algebras, where divisions mysteriously keep coming out exact.

**Difficulty:** 2/5. The main step is guessing the linear recurrence from $Q_2, Q_3, Q_4$, or recognizing Chebyshev polynomials.

**Source:** Putnam 2017, Problem A2 (solutions by Kiran Kedlaya and Lenny Ng, `materials/putnam/2017s.pdf`).
