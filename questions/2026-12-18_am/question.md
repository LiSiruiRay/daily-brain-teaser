---
name: "Four Derivatives Can't All Conspire"
type: "Putnam"
tags: ["real analysis", "concavity", "sign arguments", "symmetry reduction", "Putnam 1998"]
date: "2026-12-18"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Putnam 1998 A3 (materials/putnam/1998.pdf)"
---
# Four Derivatives Can't All Conspire

Let $f:\mathbb{R}\to\mathbb{R}$ have a continuous third derivative. Prove that there is a point $a$ with

$$
f(a)\cdot f'(a)\cdot f''(a)\cdot f'''(a)\;\ge\;0 .
$$

In other words, the product of $f$ and its first three derivatives cannot be strictly negative on the whole real line.

*Try for 5 minutes. As a hint for where to look, ask what a positive, increasing, concave function on all of $\mathbb{R}$ would have to look like far to the left.*

---

**Field:** Real analysis (Putnam)

**Why it's interesting:** The statement looks like a messy sign condition on four functions at once. The proof never computes anything. You use symmetries to normalize the signs, and then one fact finishes it: *a concave function cannot stay above zero forever while increasing.* The same lemma is applied twice, once to $f$ and once to $f'$. The problem trains a useful reflex: when a hypothesis forces something to be nonzero everywhere, its sign is constant, and constant-sign derivatives severely restrict global behaviour.

**Estimated difficulty:** 2.5 / 5

**Source:** Putnam 1998, Problem A3 (materials: `putnam/1998.pdf`)
