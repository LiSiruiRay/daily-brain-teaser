---
name: "Kempner's Series: Deleting the 9s"
type: "analysis"
tags: ["series convergence", "comparison test", "geometric series", "digit counting", "density"]
date: "2026-12-07"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "A. J. Kempner, 'A Curious Convergent Series', American Mathematical Monthly 21 (1914); see also Schmelzer & Baillon (2008)"
---
# Kempner's Series: Deleting the 9s Makes the Harmonic Series Converge

The harmonic series $\sum_{n\ge 1} \frac{1}{n}$ diverges. Now delete every term whose denominator contains the digit $9$ in base 10. So $\frac{1}{9}, \frac{1}{19}, \frac{1}{90}, \frac{1}{91}, \dots, \frac{1}{1294}, \dots$ are removed, while $\frac{1}{8}, \frac{1}{10}, \frac{1}{88}, \dots$ are kept.

Let
$$
K \;=\; \sum_{\substack{n \ge 1 \\ n \text{ has no digit } 9}} \frac{1}{n}.
$$

**(a)** Prove that $K$ converges, and give an explicit numerical upper bound.

**(b)** Removing one digit out of ten seems like a mild change. Explain why it is enough to tame a divergent series. What fraction of the integers in $[1, 10^k)$ survive the deletion?

**(c) (Bonus)** Improve your bound from (a) to $K < 28$.
