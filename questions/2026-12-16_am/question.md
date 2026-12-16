---
name: "The Little End of the Stick"
type: "Probability"
tags: ["geometric probability", "Jensen's inequality", "expectation of ratio", "random spacings", "tail integral"]
date: "2026-12-16"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Mosteller, Fifty Challenging Problems in Probability with Solutions — 'The Little End of the Stick'"
---
# The Little End of the Stick

A stick of length $1$ is broken at a point chosen uniformly at random.

**(a)** What is the expected length of the **smaller** piece?

**(b)** What is the expected value of the **ratio** $\dfrac{\text{smaller piece}}{\text{larger piece}}$?

Before you compute (b), guess. Part (a) gives an average small piece of length $s$ and an average large piece of length $1-s$. Is the answer to (b) equal to $\dfrac{s}{1-s}$? If not, is it larger or smaller, and why?

**Bonus.** Now break the stick at **two** independent uniform points, giving three pieces. What is the expected length of the **shortest** piece?

---

**Field:** Probability (geometric probability, expectation)

**Why it's interesting:** Part (a) takes a few seconds. Part (b) catches almost everyone, because the tempting answer "ratio of the averages" is wrong. The gap between $\mathbb E[S/L]$ and $\mathbb E[S]/\mathbb E[L]$ is a compact example of Jensen's inequality, and the answer involves $\ln 2$, which is a nice surprise. The bonus shows a clean "survival function" trick for the minimum of random spacings.

**Difficulty:** 2 / 5

**Source:** Mosteller, *Fifty Challenging Problems in Probability with Solutions*, "The Little End of the Stick." The bonus is a standard extension.
