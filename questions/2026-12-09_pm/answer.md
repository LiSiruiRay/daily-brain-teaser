# Answer: Birthday Holidays in Erewhon

## Key Idea / Intuition

There are two competing forces. More workers means more people working on each working day. But more workers also means more birthdays, so fewer working days. The trick is to ignore the messy question of how many distinct birthdays occur. Instead, ask about one fixed day: what is the chance that it survives as a working day? By linearity of expectation, every day contributes the same amount. That reduces the problem to maximizing a one-variable function $n(1-1/N)^n$. Heuristically this behaves like $n e^{-n/N}$, which peaks at $n = N$: about **one worker per day of the year**.

---

## Formal Proof / Solution

**Setup.** Let there be $N$ days in the year ($N=365$) and $n$ workers. Their birthdays are i.i.d. uniform on the $N$ days.

**Step 1: probability that a fixed day is a working day.**
Fix day $d$. It is a working day exactly when no worker has a birthday on $d$. Each worker misses $d$ with probability $1 - 1/N$, and the workers are independent, so
$$
\Pr(\text{day } d \text{ is worked}) = \left(1 - \frac{1}{N}\right)^{n}.
$$

**Step 2: linearity of expectation.**
A working day yields $n$ man-days, and a holiday yields $0$. Let $I_d$ be the indicator that day $d$ is worked. Then
$$
\mathbb{E}[\text{man-days}] = \sum_{d=1}^{N} n\,\mathbb{E}[I_d] = nN\left(1-\frac{1}{N}\right)^{n} =: f(n).
$$
We never needed the distribution of the number of distinct birthdays, which is the hard part if you attack the problem head-on.

**Step 3: maximize over integers $n$.**
Look at the ratio of consecutive values:
$$
\frac{f(n+1)}{f(n)} = \frac{n+1}{n}\cdot\frac{N-1}{N}.
$$
This ratio is $\ge 1$ exactly when $(n+1)(N-1) \ge nN$. Expanding the left side gives $nN - n + N - 1 \ge nN$, which simplifies to $n \le N-1$.

Hence $f$ increases strictly for $n < N-1$. At $n = N-1$ the ratio equals exactly $1$, so
$$
f(N-1) = f(N),
$$
and $f$ decreases strictly afterwards.

**Answer.** The expected number of man-days is maximized at $n = N-1 = 364$ or $n = N = 365$ workers; the two tie exactly.

**Bonus: efficiency.**
At $n = N$, the expected number of man-days is $N^2\left(1-\frac1N\right)^N$. Compared with the ideal $N^2$, the fraction obtained is
$$
\left(1-\frac{1}{N}\right)^{N} \approx \frac{1}{e} \approx 0.367.
$$
So the optimal factory works only about $134$ days a year. It still achieves about $365 \times 134 \approx 4.9\times 10^{4}$ expected man-days.

**Continuous sanity check.** Write $(1-1/N)^n \approx e^{-n/N}$. Then $g(x) = x e^{-x/N}$ has $g'(x) = e^{-x/N}(1 - x/N)$, which vanishes at $x = N$. This confirms the "one worker per day" answer.

*Reference:* F. Mosteller, *Fifty Challenging Problems in Probability with Solutions*, Problem 34 ("Birthday Holidays").
