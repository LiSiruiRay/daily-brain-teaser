---
name: "Two Random Integers Are Coprime with Probability 6/π²"
type: "Probability"
tags: ["probabilistic number theory", "Möbius inversion", "zeta function", "self-similarity", "visible lattice points"]
date: "2026-12-23"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# Two Random Integers Are Coprime with Probability $6/\pi^2$

Choose two integers $a, b$ independently and uniformly at random from $\{1, 2, \dots, n\}$. Let $P_n$ be the probability that $\gcd(a,b) = 1$.

Show that
$$\lim_{n\to\infty} P_n = \frac{6}{\pi^2} \approx 0.6079.$$

You may use $\zeta(2) = \sum_{m\ge 1} \frac{1}{m^2} = \frac{\pi^2}{6}$.

**Geometric reformulation.** Stand at the origin of the integer lattice $\mathbb{Z}^2$. The lattice point $(a,b)$ is *visible* (no other lattice point blocks the line of sight) exactly when $\gcd(a,b)=1$. So the problem asks what fraction of lattice points you can see. The answer is about $61\%$.

**Warm-up (5 minutes).** Find a one-line heuristic for the value $1/\zeta(2)$. Hint: how is the event "$\gcd(a,b) = d$" related to the event "$\gcd(a,b) = 1$"?

**Follow-up.** What is the analogous probability that $k$ random integers have no common factor?

---

**Field:** Probability / Number theory

**Why it's interesting:** A purely arithmetic question about divisibility has an answer involving $\pi$. The constant $\pi$ enters only because $\zeta(2) = \pi^2/6$. This is a standard first example of how probabilistic heuristics about "random integers" lead to correct theorems in analytic number theory. The result is due to Dirichlet and Cesàro.

**Difficulty:** 2 / 5

**Tags:** probabilistic number theory, Möbius inversion, zeta function, self-similarity

**Source:** Classical folklore (Dirichlet 1849; Cesàro 1881). Not taken from the reference materials.
