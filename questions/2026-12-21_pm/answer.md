# Answer: Derivatives Cannot Jump: Darboux's Theorem

## Key Idea / Intuition

Subtract the line $cx$ from $f$. The new function $g(x)=f(x)-cx$ starts out going downhill at $a$ and ends going uphill at $b$, so its graph looks like a valley. A continuous function on $[a,b]$ attains a minimum. That minimum cannot sit at either endpoint, because near each endpoint there are lower points. So the minimum is in the interior, where the slope must be $0$, which means $f'=c$ there.

The point is that we never use continuity of $f'$. We only use continuity of $f$ (through the extreme value theorem) and the fact that the derivative vanishes at an interior minimum. A jump in $f'$ would require the slope to skip values, but this argument forces every intermediate slope to occur.

---

## Formal Proof / Solution

### (a) Darboux's theorem

Set $g(x)=f(x)-cx$. Then $g$ is differentiable on $[a,b]$ and
$$g'(a)=f'(a)-c<0,\qquad g'(b)=f'(b)-c>0.$$

**Step 1: $g$ has a minimum.** Since $g$ is differentiable, it is continuous on the compact interval $[a,b]$. So $g$ attains its minimum at some $x_0\in[a,b]$.

**Step 2: the minimum is not at $a$.** We have
$$g'(a)=\lim_{h\to0^+}\frac{g(a+h)-g(a)}{h}<0.$$
So for all sufficiently small $h>0$, $g(a+h)<g(a)$. Hence $g(a)$ is not the minimum.

**Step 3: the minimum is not at $b$.** Similarly,
$$g'(b)=\lim_{h\to0^+}\frac{g(b-h)-g(b)}{-h}>0.$$
So $g(b-h)<g(b)$ for all sufficiently small $h>0$. Hence $g(b)$ is not the minimum.

**Step 4: conclude.** Therefore $x_0\in(a,b)$ is an interior minimum of a differentiable function. By Fermat's theorem, $g'(x_0)=0$, that is,
$$f'(x_0)=c.$$

If instead $f'(a)>c>f'(b)$, apply the same argument to $-f$ and $-c$. $\blacksquare$

*Alternative proof (via the mean value theorem).* Consider the secant slope $\varphi(x,y)=\dfrac{f(y)-f(x)}{y-x}$ on the triangle $\{a\le x<y\le b\}$.

- The set $\{(x,y): a\le x<y\le b\}$ is connected and $\varphi$ is continuous on it, so the image of $\varphi$ is an interval.
- Points with $y\to x$ give values of $\varphi$ approaching $f'(x)$. Hence the closure of this interval contains every derivative value; in particular it contains $f'(a)$ and $f'(b)$.
- So for $c$ strictly between $f'(a)$ and $f'(b)$, some secant has slope $c$.
- By the mean value theorem, that secant slope equals $f'(\xi)$ for some $\xi$ between its endpoints.

### (b) Consequences

1. Suppose $f'(x)=\lfloor x\rfloor$. On $[0,1]$ we would have $f'(0)=0$ and $f'(1)=1$. By (a), $f'$ would take the value $\tfrac12$ somewhere in $(0,1)$. But $\lfloor x\rfloor\in\mathbb{Z}$, so this is impossible. The same argument rules out any function with a jump discontinuity as a derivative.

2. Suppose $f'=\mathbf 1_{\mathbb Q}$. On $[0,\sqrt2]$ we have $f'(0)=1$ and $f'(\sqrt2)=0$. Then (a) says $f'$ takes the value $\tfrac12$, but $\mathbf 1_{\mathbb Q}$ only takes the values $0$ and $1$. Contradiction.

A useful corollary: if $f'$ never vanishes on an interval, then $f'$ has constant sign there, so $f$ is strictly monotone. Continuity of $f'$ is not needed.

### (c) A discontinuous derivative

Let
$$f(x)=\begin{cases}x^2\sin(1/x), & x\neq0,\\ 0,& x=0.\end{cases}$$

Then $f'(0)=\lim_{h\to0}h\sin(1/h)=0$. For $x\ne0$,
$$f'(x)=2x\sin(1/x)-\cos(1/x).$$
As $x\to0$, this oscillates through all of $[-1,1]$ and has no limit. So $f'$ is discontinuous at $0$.

This does not contradict (a), because the discontinuity is an *oscillation*, not a *jump*. In every neighborhood of $0$, $f'$ takes all values between $-1$ and $1$. Darboux's theorem says this is essentially the only kind of discontinuity a derivative can have: it has no jump discontinuities and no removable discontinuities.
