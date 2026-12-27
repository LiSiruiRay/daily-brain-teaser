---
name: "Why Benjamini–Hochberg Controls the False Discovery Rate Exactly"
type: "ML/Stats"
tags: ["multiple testing", "false discovery rate", "Benjamini-Hochberg", "leave-one-out", "conditioning"]
date: "2026-12-27"
solved: false
comments: ""
related: []
redo: 0
difficulty: 4
source: "Hastie, Tibshirani, Friedman — The Elements of Statistical Learning (2nd ed.), Section 18.7.1 (The False Discovery Rate, Benjamini–Hochberg procedure)"
---
# Why Benjamini–Hochberg Controls the False Discovery Rate *Exactly*

You test $M$ null hypotheses $H_{01},\dots,H_{0M}$ with p-values $p_1,\dots,p_M$. Of these, $M_0$ nulls are true. The set of true nulls is $\mathcal H_0$.

**Benjamini–Hochberg (BH) procedure at level $\alpha$.** Sort the p-values $p_{(1)}\le\cdots\le p_{(M)}$ and let
$$
R=\max\Bigl\{k:\ p_{(k)}\le \tfrac{\alpha k}{M}\Bigr\}\qquad(R=0 \text{ if no such }k).
$$
Reject the $R$ hypotheses with the smallest p-values.

Let $V$ be the number of true nulls that are rejected. The **false discovery rate** is
$$
\mathrm{FDR}=\mathbb E\!\left[\frac{V}{\max(R,1)}\right].
$$

**Assume:**
- each true-null p-value is $\mathrm{Uniform}(0,1)$;
- the true-null p-values are independent of each other and of the non-null p-values.

The non-null p-values may be arbitrary and dependent among themselves.

**Prove:**
$$
\mathrm{FDR}=\frac{M_0}{M}\,\alpha \quad\text{exactly}.
$$
In particular, $\mathrm{FDR}\le\alpha$, no matter how strong the real signals are.

*(Warm-up, 30 seconds: show that $\mathrm{FDR}\le \mathrm{FWER}=\Pr(V\ge1)$ always, with equality when all nulls are true.)*
