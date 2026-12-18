# Answer: Four Derivatives Can't All Conspire

## Key Idea / Intuition

Suppose the product is negative everywhere. Then none of $f, f', f'', f'''$ ever vanishes, so each has a fixed sign on all of $\mathbb{R}$. Flipping $f\mapsto -f$ or $x\mapsto -x$ does not change the sign of the product, so we may assume $f>0$ and $f'>0$. The remaining sign patterns all force some function to be **positive, increasing and concave on all of $\mathbb{R}$**. That is impossible: concavity means the function lies below its tangent line, and a line with positive slope goes to $-\infty$ on the left.

---

## Formal Proof / Solution

**Lemma.** There is no $C^2$ function $g:\mathbb{R}\to\mathbb{R}$ with $g>0$, $g'>0$ and $g''<0$ everywhere.

*Proof.* Since $g''<0$, $g$ is concave, so it lies below its tangent line at $0$:
$$
g(x)\le g(0)+g'(0)\,x\qquad\text{for all }x\in\mathbb{R}.
$$
Because $g'(0)>0$, the right-hand side tends to $-\infty$ as $x\to-\infty$. This contradicts $g>0$. $\blacksquare$

**Main proof.** Assume for contradiction that
$$
P(x):=f(x)f'(x)f''(x)f'''(x)<0\quad\text{for all }x.
$$

*Step 1: constant signs.* None of $f,f',f'',f'''$ ever vanishes. Each is continuous, so by the intermediate value theorem each has a constant sign on $\mathbb{R}$.

*Step 2: normalize the signs.* Two operations preserve the hypothesis:

- **Replace $f$ by $-f$.** All four factors change sign, and $(-1)^4=1$, so $P$ is unchanged.
- **Replace $f$ by $h(x)=f(-x)$.** Then $h=f(-x)$, $h'=-f'(-x)$, $h''=f''(-x)$, $h'''=-f'''(-x)$. Two sign changes leave the product unchanged: $h h' h'' h'''(x)=P(-x)<0$.

The first operation lets us assume $f>0$. The second keeps $f>0$ and flips the sign of $f'$, so we may also assume $f'>0$.

With $f>0$ and $f'>0$, the condition $P<0$ becomes
$$
f''\cdot f'''<0 .
$$
So exactly one of two cases holds.

*Case 1: $f''<0$ (and $f'''>0$).* Then $g=f$ satisfies $g>0$, $g'>0$, $g''<0$. This contradicts the Lemma.

*Case 2: $f''>0$ (and $f'''<0$).* Then $g=f'$ satisfies $g=f'>0$, $g'=f''>0$, $g''=f'''<0$. This also contradicts the Lemma.

Both cases are impossible. Hence $P(a)\ge 0$ for some $a\in\mathbb{R}$. $\blacksquare$

---

**Remarks.**
- The argument is sharp in the sense that it needs all of $\mathbb{R}$. On a half-line the conclusion can fail. For example, $f(x)=-e^{-x}$ gives $f f' f'' f''' = -e^{-4x}\cdot(-1)^{2}\cdot\ldots$; checking signs, $f<0,\ f'>0,\ f''<0,\ f'''>0$, so the product is negative everywhere. This is consistent with the theorem because, after flipping $f\mapsto -f$, the function is positive but decreasing, and decreasing concave functions *can* stay positive. The real content is the one-sided escape to $-\infty$ in the Lemma.
- The same idea shows more generally that a function on $\mathbb{R}$ cannot have its first few derivatives locked into certain "non-oscillating" sign patterns.
