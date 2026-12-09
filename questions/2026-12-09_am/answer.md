# Answer: Waiting for e: Two Stopping Rules, One Answer

## Key Idea / Intuition

Do not compute $\Pr(N=n)$ directly. Instead ask: "What is the chance we are *still going* after $n$ draws?"

- For rule (b), still going means $U_1 > U_2 > \cdots > U_n$. This is one specific ordering out of $n!$ equally likely ones, so the probability is $1/n!$.
- For rule (a), still going means $U_1+\cdots+U_n<1$. Switch to the partial sums $S_k=U_1+\cdots+U_k$. In those coordinates the condition becomes $0<S_1<S_2<\cdots<S_n<1$, which is again "one ordering out of $n!$". So this probability is also $1/n!$.

Adding the tail probabilities gives $\sum 1/n! = e$.

---

## Formal Proof / Solution

**Step 1: Tail-sum formula.** For a random variable $N$ taking values in $\{0,1,2,\dots\}$,
$$\mathbb{E}[N]=\sum_{n=0}^{\infty}\Pr(N>n).$$

**Step 2: Rule (b).** For $n\ge 1$, the process has not stopped after $n$ draws exactly when the first $n$ draws are strictly decreasing:
$$\{N_b>n\}=\{U_1>U_2>\cdots>U_n\}.$$
For $n=0,1$ this event is everything, which matches $N_b\ge 2$.

Ties have probability $0$. The joint law is exchangeable, so all $n!$ orderings of $(U_1,\dots,U_n)$ are equally likely. Therefore
$$\Pr(N_b>n)=\frac{1}{n!}.$$

**Step 3: Rule (a).** For $n\ge 1$,
$$\{N_a>n\}=\{U_1+\cdots+U_n\le 1\}.$$
For $n=0$ the event is everything. For $n=1$ it holds almost surely. Both agree with $1/0!=1/1!=1$.

So we need the volume of the region
$$\Delta_n=\{u\in(0,1)^n : u_1+\cdots+u_n<1\}.$$

Apply the linear map $T(u)=s$ with $s_k=u_1+\cdots+u_k$. This map is lower-triangular with $1$'s on the diagonal, so $\det T=1$ and volume is preserved.

Now find the image. For $u\in\Delta_n$, all $u_k>0$ and the total sum is below $1$. That means exactly
$$0<s_1<s_2<\cdots<s_n<1.$$
Conversely, any such $s$ comes from $u_k=s_k-s_{k-1}\in(0,1)$, with $s_0=0$. Hence
$$T(\Delta_n)=\{0<s_1<\cdots<s_n<1\}.$$

This is the set of points in the cube $(0,1)^n$ whose coordinates appear in one fixed order. It is one of $n!$ congruent pieces that tile the cube up to measure zero, so its volume is $1/n!$. Therefore
$$\Pr(N_a>n)=\operatorname{vol}(\Delta_n)=\frac{1}{n!}.$$

**Step 4: Conclude.**
$$\mathbb{E}[N_a]=\mathbb{E}[N_b]=\sum_{n=0}^{\infty}\frac{1}{n!}=e\approx 2.718.$$

**Bonus: identical distributions.** Two random variables with the same tail function $\Pr(N>n)$ for all $n$ have the same distribution. Explicitly, for $n\ge 2$,
$$\Pr(N_a=n)=\Pr(N_b=n)=\frac{1}{(n-1)!}-\frac{1}{n!}=\frac{n-1}{n!}.$$

The map $T$ explains *why* they agree. "The sum stays below $1$" in the $u$-coordinates is the same event as "a sequence is sorted" in the $s$-coordinates. Rule (b) asks for a sorted sequence of the $U$'s directly, in decreasing order rather than increasing. Reversing the order does not change the probability.

**Remarks.**
- For a threshold $t\in(0,1]$ in rule (a), the same argument gives $\Pr(N>n)=t^n/n!$, so $\mathbb{E}[N]=e^t$.
- Rule (b) is a cousin of the "expected length of the initial decreasing run" in random permutations. The answer $e$ appears there for the same reason: one ordering out of $n!$.
