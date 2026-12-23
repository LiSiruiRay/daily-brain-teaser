---
name: "The Bug on the Cube"
type: "Probability"
tags: ["random walk", "Markov chain", "hitting time", "Kac's formula", "symmetry lumping", "stationary distribution"]
date: "2026-12-23"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
---
# The Bug on the Cube

A bug sits at a vertex $A$ of a cube. Every second it walks along one of the three edges at its current vertex, chosen uniformly at random and independently of the past.

1. What is the expected number of steps until the bug first reaches the vertex $B$ diametrically opposite $A$?
2. What is the expected number of steps until the bug first **returns** to $A$?
3. Let $C$ be a vertex adjacent to $A$. Starting from $A$, what is the expected number of steps until the bug first reaches $C$?

Before computing, guess the answer to (3). Is it closer to $1$ or to the answer of (1)?

---

**Field:** Probability (Markov chains, random walks on graphs)

**Why it's interesting:** The cube has $8$ vertices, but symmetry reduces the walk to a chain on $4$ states. Part (2) can be answered with no equations at all, using the stationary distribution. Part (3) is the surprise. $C$ is one edge away, yet the expected time to reach it is $7$, which is almost as long as the $10$ steps needed to reach the far corner $B$.

**Key techniques:** lumping states by symmetry, first-step analysis on "level-crossing" times, and Kac's return-time formula $\mathbb{E}[\text{return}] = 1/\pi(A)$.

**Difficulty:** 2 / 5
