---
name: "Two Steps Forward, One Step Back: Rearranging the Alternating Harmonic Series"
type: "analysis"
tags: ["rearrangement", "conditional convergence", "harmonic numbers", "Euler-Mascheroni constant", "Riemann rearrangement theorem"]
date: "2026-12-07"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Rudin, Principles of Mathematical Analysis, 3rd ed., Example 3.53 (extended to general p, q)"
---
# Two Steps Forward, One Step Back: Rearranging the Alternating Harmonic Series

The alternating harmonic series converges:

$$1 - \frac12 + \frac13 - \frac14 + \frac15 - \cdots = \ln 2.$$

Now rearrange the same terms so that **two positive (odd) terms** are followed by **one negative (even) term**, keeping each sign class in its original order:

$$1 + \frac13 - \frac12 + \frac15 + \frac17 - \frac14 + \frac19 + \frac1{11} - \frac16 + \cdots$$

Every term of the original series appears exactly once.

**(a)** Show that this rearranged series converges, and find its sum.

**(b)** More generally, suppose we repeatedly take $p$ positive terms followed by $q$ negative terms, with each sign class in its original order. Show that the sum is

$$\ln 2 + \frac12 \ln\frac{p}{q}.$$

*Hint:* You may use $H_n = 1 + \tfrac12 + \cdots + \tfrac1n = \ln n + \gamma + o(1)$.
