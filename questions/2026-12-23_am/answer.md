# Answer: The Bug on the Cube

## Key Idea / Intuition

The only thing that matters is the bug's **distance** from $A$, which is $0,1,2,$ or $3$. So the 8-vertex walk collapses to a walk on a line of 4 states. To reach distance 3, the bug must cross from distance 0 to 1, then 1 to 2, then 2 to 3, and each crossing time can be computed on its own.

For the return time, the walk is symmetric, so in the long run it spends $1/8$ of its time at each vertex. If visits to $A$ happen once every $m$ steps on average, then $m = 8$.

Part (3) then follows from part (2) for free. A return to $A$ consists of one step to a neighbor plus the time to get back, and by symmetry "back to $A$ from a neighbor" takes as long as "from $A$ to a neighbor $C$." The answer is $8-1 = 7$. A random walk is very bad at hitting one specific nearby target, because it keeps wandering off in the wrong direction.

---

## Formal Proof / Solution

### Setup: lumping by distance

Let $D_t \in \{0,1,2,3\}$ be the Hamming distance from $A$ (identify vertices with $\{0,1\}^3$ and $A = 000$). Each step flips one coordinate chosen uniformly at random. So from distance $d$:

- with probability $\frac{3-d}{3}$, the distance becomes $d+1$;
- with probability $\frac{d}{3}$, the distance becomes $d-1$.

$D_t$ is itself a Markov chain, the Ehrenfest chain with 3 balls.

### Part 1: Expected time to reach $B$

Let $T_d$ be the expected time to go from distance $d$ to distance $d+1$ for the first time. First-step analysis: from level $d$, one step is used. With probability $\frac{d}{3}$ the bug falls back to $d-1$. It must then climb back to $d$ (expected $T_{d-1}$) and then up to $d+1$ (expected $T_d$). So
$$
T_d = 1 + \frac{d}{3}\left(T_{d-1} + T_d\right).
$$

- $d=0$: $T_0 = 1$.
- $d=1$: $T_1 = 1 + \tfrac13(1 + T_1)$, so $\tfrac23 T_1 = \tfrac43$, giving $T_1 = 2$.
- $d=2$: $T_2 = 1 + \tfrac23(2 + T_2)$, so $\tfrac13 T_2 = \tfrac73$, giving $T_2 = 7$.

Hence
$$
\mathbb{E}[\text{time } A \to B] = T_0 + T_1 + T_2 = 1 + 2 + 7 = \boxed{10}.
$$

The last step dominates. Near $B$, two of the three edges point backward.

### Part 2: Expected return time to $A$

The cube graph is 3-regular, so the uniform distribution $\pi(v) = \frac18$ is stationary. For each vertex, the incoming probability is $3 \cdot \frac18 \cdot \frac13 = \frac18$.

**Kac's formula.** For an irreducible finite Markov chain, $\mathbb{E}_A[\tau_A^+] = 1/\pi(A)$, where $\tau_A^+$ is the first return time.

*Sketch:* The successive return times to $A$ are i.i.d. with mean $m$ (strong Markov property). By the law of large numbers, after $N$ returns about $Nm$ steps have elapsed. So the long-run fraction of time spent at $A$ is $1/m$. By the ergodic theorem, this fraction is also $\pi(A)$.

Therefore
$$
\mathbb{E}[\text{return time to } A] = \frac{1}{1/8} = \boxed{8}.
$$

### Part 3: Expected time to reach an adjacent vertex $C$

Let $F_1$ be the expected time to hit $A$ starting from a neighbor of $A$. By the symmetry of the cube this does not depend on which neighbor. The first step from $A$ always lands on some neighbor, so
$$
\mathbb{E}[\text{return to } A] = 1 + F_1 \quad\Longrightarrow\quad F_1 = 8 - 1 = 7.
$$
There is an automorphism of the cube swapping $A$ and $C$ (reflect across the plane bisecting the edge $AC$). So the expected time from $A$ to hit $C$ also equals $F_1$:
$$
\mathbb{E}[\text{time } A \to C] = \boxed{7}.
$$

### Sanity check (direct computation)

Let $F_d$ be the expected time to hit $A$ from distance $d$:
$$
F_1 = 1 + \tfrac23 F_2,\qquad F_2 = 1 + \tfrac23 F_1 + \tfrac13 F_3,\qquad F_3 = 1 + F_2.
$$
Substituting $F_3$ gives $F_2 = 2 + F_1$. Then $F_1 = 1 + \tfrac23(2+F_1)$, so $F_1 = 7$, $F_2 = 9$, $F_3 = 10$.

This confirms both $F_1 = 7$ and $F_3 = 10$, which matches Part 1 by the symmetry $A \leftrightarrow B$.

### Remarks

- **The surprise:** the neighbor $C$ takes $7$ expected steps and the far corner $B$ takes $10$. Distance in the graph is a poor predictor of hitting time. On the $n$-cube both quantities grow like $2^n$, so the difference becomes negligible in relative terms.
- **Commute time:** $\mathbb{E}[A\to C] + \mathbb{E}[C \to A] = 14 = 2|E| \cdot R_{\text{eff}}(A,C)$, where the cube has $|E| = 12$ edges and $R_{\text{eff}}(A,C) = \frac{7}{12}$. This is an instance of the electrical-network interpretation of random walks.
