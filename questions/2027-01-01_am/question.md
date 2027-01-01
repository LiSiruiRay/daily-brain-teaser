---
name: "Functions That Preserve Denominators"
type: "Putnam"
tags: ["difference quotient", "denominators", "integer-valued derivative", "continuity and connectedness", "number theory meets analysis"]
date: "2027-01-01"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Putnam 2008, Problem B5 (materials: putnam/2008.pdf)"
---
# Functions That Preserve Denominators

Find all **continuously differentiable** functions $f:\mathbb{R}\to\mathbb{R}$ such that for every rational number $q$, the number $f(q)$ is rational and has the **same denominator** as $q$.

The denominator of a rational $q$ is the unique positive integer $b$ such that $q = a/b$ with $\gcd(a,b)=1$. For example, $0 = 0/1$ has denominator $1$, and $-6/4 = -3/2$ has denominator $2$.

*Hint to think about (optional):* What can you say about $f'(q)$ at a rational point $q$?

---

**Field:** Analysis / Number Theory

**Why it's interesting:** The hypothesis mixes two very different kinds of information. Smoothness is a local, continuous condition. "Same denominator" is a rigid arithmetic condition. One well-chosen difference quotient links them. It shows that $f'$ can take only integer values, so smoothness forces $f$ to be linear. Arithmetic then leaves only a handful of functions.

**Difficulty:** 3 / 5

**Source:** Putnam 2008, Problem B5 (materials: `putnam/2008.pdf`)
