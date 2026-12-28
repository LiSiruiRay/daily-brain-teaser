---
name: "Strict Peaks Are Countable"
type: "analysis"
tags: ["local extrema", "countability", "rational intervals", "counterexample", "real analysis"]
date: "2026-12-28"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# Strict Peaks Are Countable

Let $f:\mathbb{R}\to\mathbb{R}$ be **any** function. It need not be continuous, measurable, or nice in any way.

Say $f$ has a **strict local maximum** at $x$ if there is $\delta>0$ such that
$$f(y) < f(x)\quad\text{for all } y \text{ with } 0<|y-x|<\delta .$$

**(a)** Prove that the set
$$M=\{x\in\mathbb{R} : f \text{ has a strict local maximum at } x\}$$
is countable. In particular, no function $\mathbb{R}\to\mathbb{R}$ has a strict local maximum at every point.

**(b)** Show that the word *strict* matters. Give a non-constant function $f:\mathbb{R}\to\mathbb{R}$ that has a (non-strict) local maximum at **every** point, meaning that for each $x$ we have $f(y)\le f(x)$ for all $y$ near $x$.
