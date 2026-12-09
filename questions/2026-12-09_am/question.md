---
name: "Waiting for e: Two Stopping Rules, One Answer"
type: "Probability"
tags: ["tail-sum formula", "simplex volume", "symmetry of orderings", "number e", "change of variables"]
date: "2026-12-09"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Mathematical folklore"
---
# Waiting for e: Two Stopping Rules, One Answer

Let $U_1, U_2, U_3, \dots$ be i.i.d. $\mathrm{Uniform}(0,1)$ random variables.

**(a) The overflow rule.** Keep drawing until the running total first exceeds $1$:
$$N_a = \min\{\, n : U_1 + U_2 + \cdots + U_n > 1 \,\}.$$

**(b) The descent rule.** Keep drawing as long as each new number is smaller than the previous one. Stop at the first draw that is larger than its predecessor:
$$N_b = \min\{\, n \ge 2 : U_n > U_{n-1} \,\}.$$

Compute $\mathbb{E}[N_a]$ and $\mathbb{E}[N_b]$.

*Bonus:* Show that $N_a$ and $N_b$ have exactly the same distribution, and explain why using a volume-preserving change of variables.

---

**Field:** Probability / geometric probability

**Why it's interesting:** Both answers are $e$. The constant comes from the volume $1/n!$ of a simplex, which is itself a symmetry argument in disguise. The two rules look unrelated: one is additive and the other is about order. A one-line linear map shows that they are the same event in different coordinates.

**Key trick:** Use the tail-sum formula $\mathbb{E}[N]=\sum_{n\ge 0}\Pr(N>n)$. Then show that $\Pr(N>n)=1/n!$ in both cases.

**Difficulty:** 2/5

**Tags:** expectation via tail sums, simplex volume, symmetry of orderings, the number $e$
