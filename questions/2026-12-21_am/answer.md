# Answer: Half of a Reflection: f(f(x)) = −x

## Key Idea / Intuition

Negation flips the orientation of the line. A continuous bijection of $\mathbb{R}$ either keeps the orientation (increasing) or flips it (decreasing). Applying it twice flips the orientation an even number of times, so $f\circ f$ always preserves it. "Half a flip" is therefore impossible on a 1-dimensional line. In the plane you can rotate halfway, which is exactly what $z\mapsto iz$ does.

Without continuity, $f$ only has to move points around in orbits of the form
$$x \to f(x) \to -x \to -f(x) \to x.$$
So the task is to split $\mathbb{R}\setminus\{0\}$ into such 4-cycles. Pairing the intervals $(0,1]$ with $(1,2]$, $(2,3]$ with $(3,4]$, and so on does the job.

---

## Formal Proof / Solution

### Part 1: No continuous solution

**Step 1: $f$ is injective.** If $f(x)=f(y)$, then $-x = f(f(x)) = f(f(y)) = -y$, so $x=y$.

**Step 2: $f$ is strictly monotone.** A continuous injective function on an interval is strictly monotone.

To see this, suppose it is not. Then there are $a<b<c$ with $f(b)$ not strictly between $f(a)$ and $f(c)$. Say $f(b) > \max(f(a),f(c))$; the other case is symmetric. Pick any value $v$ with $\max(f(a),f(c)) < v < f(b)$. By the intermediate value theorem, $v$ is attained once in $(a,b)$ and once in $(b,c)$. This contradicts injectivity.

**Step 3: $f\circ f$ is strictly increasing.**
- If $f$ is increasing, then $x<y \Rightarrow f(x)<f(y) \Rightarrow f(f(x))<f(f(y))$.
- If $f$ is decreasing, then $x<y \Rightarrow f(x)>f(y) \Rightarrow f(f(x))<f(f(y))$.

Either way, $f\circ f$ is strictly increasing.

**Step 4: Contradiction.** The map $x\mapsto -x$ is strictly decreasing, so it cannot equal $f\circ f$. Hence no continuous solution exists. $\blacksquare$

*Remark.* The same argument shows that no continuous $f:\mathbb{R}\to\mathbb{R}$ satisfies $f\circ f = g$ for any strictly decreasing $g$.

### Part 2: A discontinuous solution

**Two consequences of the equation.**
- **$f$ is odd:** $f(-x) = f(f(f(x))) = -f(x)$. The first equality uses $-x = f(f(x))$. The second applies the equation at the point $f(x)$.
- **$f(0)=0$:** Oddness gives $f(0)=-f(0)$.

So it suffices to define $f$ on $(0,\infty)$ and then extend by oddness.

**Definition.** For each integer $k\ge 0$, set

$$
f(x) =
\begin{cases}
x+1, & x\in(2k,\,2k+1],\\[2pt]
-(x-1), & x\in(2k+1,\,2k+2],
\end{cases}
\qquad f(0)=0,\qquad f(-x)=-f(x).
$$

**Verification for $x>0$.**
- **If $x\in(2k,2k+1]$:** $f(x)=x+1\in(2k+1,2k+2]$. Then $f(f(x)) = -\big((x+1)-1\big) = -x$. ✓
- **If $x\in(2k+1,2k+2]$:** $f(x) = -(x-1)$, and $x-1\in(2k,2k+1]$. By oddness,
$$f(f(x)) = f\big(-(x-1)\big) = -f(x-1) = -\big((x-1)+1\big) = -x. \checkmark$$

**Verification for $x\le 0$.** At $x=0$ we have $f(f(0))=0$. For $x<0$, write $x=-y$ with $y>0$. Using oddness twice,
$$f(f(-y)) = f(-f(y)) = -f(f(y)) = -(-y) = y = -x. \checkmark$$

**The orbit picture.** For $x\in(0,1]$ the 4-cycle is
$$x \;\mapsto\; x+1 \;\mapsto\; -x \;\mapsto\; -x-1 \;\mapsto\; x.$$
The function jumps at every positive integer and at every negative integer, as Part 1 says it must.

### Bonus: why the plane is different

In $\mathbb{R}^2$, rotation by $90^\circ$ is continuous and its square is rotation by $180^\circ$, which is $-\mathrm{id}$. A $180^\circ$ rotation of the plane preserves orientation ($\det(-I_2)=+1$), so it can have a square root that is continuous.

On $\mathbb{R}$, $-\mathrm{id}$ reverses orientation, while every continuous injective map composed with itself preserves it. The linear-algebra version of this obstruction: for an $n\times n$ real matrix $A$ with $A^2=-I_n$, we get $\det(A)^2 = (-1)^n$. So $n$ must be even.
