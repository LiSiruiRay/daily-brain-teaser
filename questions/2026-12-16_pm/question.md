---
name: "The 100 Prisoners and the Cycle-Following Strategy"
type: "Probability"
tags: ["random permutations", "cycle structure", "correlation", "harmonic numbers", "puzzle"]
date: "2026-12-16"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Folklore; Gál & Miltersen (2003), popularized by Peter Winkler"
---
# The 100 Prisoners and the Cycle-Following Strategy

A prison director gives 100 prisoners, numbered $1,\dots,100$, one last chance.

In a closed room there are 100 boxes, labelled $1,\dots,100$. Inside them the director has placed 100 slips bearing the numbers $1,\dots,100$, one slip per box. The arrangement is a **uniformly random permutation**.

The prisoners enter the room one at a time, and each prisoner may open **at most 50 boxes**. A prisoner succeeds if they find the slip with their own number. Each prisoner leaves the room exactly as they found it. After the game begins, the prisoners cannot communicate in any way.

**All prisoners are freed if every one of them succeeds. If even one fails, all are executed.** The prisoners may agree on a strategy beforehand.

If each prisoner opens 50 boxes at random, the success probability is $(1/2)^{100} \approx 10^{-30}$.

**(a)** Find a strategy whose probability that *all* prisoners succeed is greater than $30\%$.

**(b)** Compute the success probability of your strategy exactly. Show that for $2n$ prisoners who may each open $n$ boxes, it stays above $1-\ln 2 \approx 0.307$ for **every** $n$.

*(Hint: think of the arrangement as a permutation $\sigma$, where $\sigma(b)$ is the number written inside box $b$.)*
