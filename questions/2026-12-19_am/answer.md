# Answer: The Cube That Splits Itself in Half

## Key Idea / Intuition

On $(0,\infty)$, the substitution $x\mapsto 1/x$ swaps "small $x$" with "large $x$." Applied to this integral, it changes the numerator $1$ into $x$ and leaves the value unchanged. So $I$ equals both $\int \frac{1}{1+x^3}$ and $\int\frac{x}{1+x^3}$. Adding the two gives the numerator $1+x$, which is a factor of $1+x^3$. After cancelling it, only a quadratic is left in the denominator, and that integrates to a single arctangent. The logarithm terms from partial fractions never appear.

---

## Formal Proof / Solution

**Step 1: The substitution $x = 1/t$.** We have $dx = -dt/t^2$, and the limits $0,\infty$ swap, which absorbs the minus sign:

$$I=\int_0^\infty \frac{1}{1+t^{-3}}\cdot\frac{dt}{t^2}
=\int_0^\infty \frac{t^3}{t^3+1}\cdot\frac{dt}{t^2}
=\int_0^\infty \frac{t\,dt}{1+t^3}.$$

**Step 2: Average the two forms.**

$$2I=\int_0^\infty \frac{1+x}{1+x^3}\,dx.$$

**Step 3: Factor and cancel.** Since $1+x^3=(1+x)(x^2-x+1)$,

$$2I=\int_0^\infty \frac{dx}{x^2-x+1}=\int_0^\infty\frac{dx}{\left(x-\tfrac12\right)^2+\tfrac34}.$$

**Step 4: One arctangent.**

$$2I=\frac{2}{\sqrt3}\left[\arctan\frac{2x-1}{\sqrt3}\right]_0^\infty
=\frac{2}{\sqrt3}\left(\frac{\pi}{2}+\frac{\pi}{6}\right)=\frac{4\pi}{3\sqrt3}.$$

Therefore

$$\boxed{I=\frac{2\pi}{3\sqrt3}=\frac{2\sqrt3\,\pi}{9}\approx 1.2092.}$$

**Sanity check.** The general formula is $\displaystyle\int_0^\infty\frac{dx}{1+x^n}=\frac{\pi/n}{\sin(\pi/n)}$, obtained from the Beta function or a keyhole contour. For $n=3$ it gives $\dfrac{\pi/3}{\sqrt3/2}=\dfrac{2\pi}{3\sqrt3}$. ✓

---

### Bonus: $n=4$

The substitution $x\mapsto 1/x$ now turns the numerator $1$ into $x^2$. Averaging gives

$$2J=\int_0^\infty\frac{1+x^2}{1+x^4}\,dx=\int_0^\infty\frac{1+x^{-2}}{x^2+x^{-2}}\,dx.$$

Write the denominator as $x^2+x^{-2}=(x-x^{-1})^2+2$, and set $u=x-1/x$. Then $du=(1+x^{-2})\,dx$, and $u$ runs over all of $(-\infty,\infty)$:

$$2J=\int_{-\infty}^{\infty}\frac{du}{u^2+2}=\frac{\pi}{\sqrt2}\quad\Longrightarrow\quad J=\frac{\pi}{2\sqrt2}.$$

This matches $\dfrac{\pi/4}{\sin(\pi/4)}$.

**Moral.** On $(0,\infty)$, the substitution $x\mapsto 1/x$ often produces a second expression for the same integral. Adding the two expressions can create a numerator that cancels with the denominator.
