# Answer: Landau's Inequality: A Bounded Function Cannot Have a Wild Slope

## Key Idea / Intuition

Suppose the slope at some point is a large number $s$. Since $|f''|\le M_2$, the slope cannot change quickly: it needs time at least $s/M_2$ to drop from $s$ to $0$. During that time $f$ keeps climbing, gaining roughly the area of a triangle with height $s$ and base $s/M_2$, which is $s^2/(2M_2)$. But $f$ is trapped in the band $[-M_0,M_0]$, so it cannot climb more than $2M_0$. Comparing the two gives $s^2\le 4M_0M_2$.

On the whole line the same triangle can be built on both sides of the point, so the gain doubles. That is why the constant improves to $2$. The inequality is also forced by scaling: replacing $f(x)$ by $A f(\lambda x)$ multiplies $M_0, M_1, M_2$ by $A$, $A\lambda$, $A\lambda^2$, so only $M_1^2/(M_0M_2)$ is scale-free.

---

## Formal Proof / Solution

### (a) Half-line: $M_1^2\le 4M_0M_2$

Fix $x>0$ and let $s=f'(x)$. Replacing $f$ by $-f$ if necessary, we may assume $s>0$. We show $s^2\le 4M_0M_2$.

**Case $M_2=0$.** Then $f'\equiv s$, so $f(x+t)=f(x)+st$. This is unbounded as $t\to\infty$ unless $s=0$. So $s=0$ and the inequality holds.

**Case $M_2>0$.** By the mean value theorem applied to $f'$, for $t\ge 0$:
$$f'(x+t)\ \ge\ f'(x)-M_2 t\ =\ s-M_2t .$$
Set $T=s/M_2$. Then $f'(x+t)\ge s-M_2t\ge 0$ on $[0,T]$. Integrating over this interval (which lies inside $(0,\infty)$):
$$f(x+T)-f(x)=\int_0^T f'(x+t)\,dt\ \ge\ \int_0^T (s-M_2t)\,dt=\frac{s^2}{2M_2}.$$
The left side is at most $|f(x+T)|+|f(x)|\le 2M_0$. Therefore
$$\frac{s^2}{2M_2}\le 2M_0\quad\Longrightarrow\quad f'(x)^2\le 4M_0M_2 .$$
Taking the supremum over $x$ gives $M_1^2\le 4M_0M_2$. In particular, $M_1<\infty$.

*(Rudin's route.)* Alternatively, Taylor's theorem gives $f(x+2h)=f(x)+2hf'(x)+2h^2f''(\xi)$ for some $\xi$. Hence
$$|f'(x)|\le \frac{M_0}{h}+hM_2 \quad\text{for every } h>0 .$$
Choosing $h=\sqrt{M_0/M_2}$ gives $|f'(x)|\le 2\sqrt{M_0M_2}$, the same bound.

**Sharpness.** On $(-1,\infty)$, a half-line just like $(0,\infty)$, take
$$f(x)=\begin{cases}2x^2-1, & -1<x<0,\\[2pt] \dfrac{x^2-1}{x^2+1}, & x\ge 0.\end{cases}$$
This function is twice differentiable, with $M_0=1$, $M_2=4$, and $M_1=4$ (approached as $x\to-1^+$). So $M_1^2=16=4M_0M_2$, and the constant $4$ cannot be improved.

### (b) Whole line: $M_1^2\le 2M_0M_2$

Again let $s=f'(x)>0$ and $M_2>0$; the case $M_2=0$ works as before. Now the triangle can be built in both directions:
$$f'(x+t)\ge s-M_2|t| \quad\text{for } |t|\le T=s/M_2 .$$
Therefore
$$f(x+T)-f(x-T)=\int_{-T}^{T} f'(x+t)\,dt\ \ge\ \int_{-T}^{T}(s-M_2|t|)\,dt=\frac{s^2}{M_2}.$$
The left side is at most $2M_0$, so $s^2\le 2M_0M_2$.

The Taylor-based version subtracts the expansions of $f(x\pm h)$:
$$2hf'(x)=f(x+h)-f(x-h)-\tfrac{h^2}{2}\bigl(f''(\xi_1)-f''(\xi_2)\bigr).$$
This gives $|f'(x)|\le \frac{M_0}{h}+\frac{hM_2}{2}$, and $h=\sqrt{2M_0/M_2}$ yields $|f'(x)|\le\sqrt{2M_0M_2}$.

### (c) Corollary: $f\to 0$ and $f''$ bounded imply $f'\to 0$

Let $M_2=\sup|f''|$. For $a>0$, apply (a) to $f$ restricted to $(a,\infty)$:
$$\sup_{x>a}|f'(x)|^2\ \le\ 4\Big(\sup_{x>a}|f(x)|\Big)M_2 .$$
As $a\to\infty$, $\sup_{x>a}|f(x)|\to 0$. Hence $\sup_{x>a}|f'(x)|\to 0$, that is, $f'(x)\to 0$.

The hypothesis on $f''$ is essential. For example, $f(x)=\frac{\sin(x^2)}{x}$ tends to $0$, but $f'(x)=2\cos(x^2)-\frac{\sin(x^2)}{x^2}$ does not tend to $0$.
