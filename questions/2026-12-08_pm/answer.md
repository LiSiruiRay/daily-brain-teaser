# Answer: Sperner's Lemma: A Rainbow Triangle Must Exist

## Key Idea / Intuition

Think of every edge with endpoints colored $\{1,2\}$ as a **door**. A rainbow triangle has exactly one door. A non-rainbow triangle has either zero doors or two doors, so you can enter and leave it. Counting (triangle, door) pairs in two ways turns the 2D problem into the 1D problem on the side $AB$. There, walking from color $1$ to color $2$ forces an odd number of color changes. Parity carries the whole argument: no geometry, no limits, just double counting mod 2.

---

## Formal Proof / Solution

**Step 0: The 1D warm-up.**
Walk along the subdivided segment from the endpoint colored $1$ to the endpoint colored $2$. Each small segment with differently colored endpoints is one switch of color. You start at $1$ and end at $2$, so the number of switches is odd. (An even number of switches would bring you back to color $1$.)

**Step 1: Define the count.**
Call an edge of the triangulation a *door* if its two endpoints have colors $1$ and $2$. Let
$$
N = \#\{(T, e) : T \text{ is a small triangle},\ e \text{ is an edge of } T,\ e \text{ is a door}\}.
$$

**Step 2: Count by triangles.**
For each small triangle $T$, count its doors according to its multiset of vertex colors:

- $\{1,2,3\}$ (rainbow): exactly **one** door.
- $\{1,1,2\}$ or $\{1,2,2\}$: exactly **two** doors.
- Any other color pattern (for example $\{1,1,3\}$, $\{2,3,3\}$, or $\{1,1,1\}$): **zero** doors.

Therefore
$$
N \equiv \#\{\text{rainbow triangles}\} \pmod 2.
$$

**Step 3: Count by edges.**
In a triangulation of the disk $\Delta$:

- every interior edge lies in exactly two small triangles;
- every boundary edge lies in exactly one.

So interior doors contribute an even amount to $N$, and
$$
N \equiv \#\{\text{doors on } \partial\Delta\} \pmod 2.
$$

**Step 4: Locate the boundary doors.**
By the boundary rules:

- edges on $BC$ have colors in $\{2,3\}$;
- edges on $CA$ have colors in $\{1,3\}$.

Neither kind can have endpoints $\{1,2\}$, so all boundary doors lie on $AB$. Along $AB$ only colors $1$ and $2$ occur, starting with $1$ at $A$ and ending with $2$ at $B$. By Step 0, the number of doors on $AB$ is **odd**.

**Step 5: Conclude.**
Combining the steps,
$$
\#\{\text{rainbow triangles}\} \equiv N \equiv \#\{\text{doors on } AB\} \equiv 1 \pmod 2.
$$
The number of rainbow triangles is odd, and in particular at least one exists. $\blacksquare$

**A constructive reading (the "door-walk").**
Enter $\Delta$ through a door on $AB$ and keep passing through doors. Each triangle you enter is either rainbow (one door, so you stop) or has a second door to leave by. The walk cannot revisit a triangle. It must therefore end either in a rainbow triangle or back out through another door on $AB$. Boundary doors pair up this way, and an odd number of them leaves one unpaired, which leads to a rainbow triangle. This is the idea behind path-following algorithms for computing fixed points and economic equilibria.

---

## Bonus: Sperner $\Rightarrow$ Brouwer (sketch)

1. Write points of $\Delta$ in barycentric coordinates $x = (x_1, x_2, x_3)$, with $x_i \ge 0$ and $\sum_i x_i = 1$.
2. Let $f:\Delta\to\Delta$ be continuous with no fixed point.
3. At each vertex $v$, the coordinates of $f(v)$ and of $v$ both sum to $1$, and $f(v) \ne v$. So some coordinate strictly decreases: $f(v)_i < v_i$. Color $v$ with such an $i$.
4. This coloring obeys the Sperner rules. If $v_i = 0$, then $f(v)_i < v_i$ is impossible, so color $i$ cannot appear where $v_i = 0$. In particular, vertices on side $AB$ (where $x_3 = 0$) get only colors $1$ or $2$, and similarly for the other sides.
5. Take finer and finer triangulations. Each has a rainbow triangle, and by compactness these triangles shrink to a single point $p$.
6. By continuity, $f(p)_i \le p_i$ for all three $i$. Both coordinate vectors sum to $1$, so equality holds for every $i$. Hence $f(p) = p$, a contradiction.

So a parity count on a finite graph proves a fixed-point theorem that is usually done with homology.
