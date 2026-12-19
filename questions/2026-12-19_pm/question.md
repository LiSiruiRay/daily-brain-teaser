---
name: "Two Cylinders, No π"
type: "Integration"
tags: ["volume by slicing", "Cavalieri principle", "Steinmetz solid", "Archimedes", "choice of coordinates"]
date: "2026-12-19"
solved: false
comments: ""
related: []
redo: 0
difficulty: 2
source: "Classical: Archimedes, The Method; Liu Hui / Zu Chongzhi & Zu Geng (mouhefanggai)"
---
# Two Cylinders, No π

Two solid circular cylinders of radius $1$ have perpendicular axes that intersect:

$$
C_1=\{(x,y,z): x^2+z^2\le 1\},\qquad C_2=\{(x,y,z): y^2+z^2\le 1\}.
$$

Their intersection $S = C_1\cap C_2$ is the **Steinmetz solid**. It looks like a rounded, pillow-shaped dome with a curved surface.

1. Compute $\operatorname{vol}(S)$.
2. The answer contains **no $\pi$**, even though $S$ is bounded entirely by round surfaces. Explain why.
3. Use this to recover the volume of the unit ball, $\tfrac{4}{3}\pi$, without integrating anything round.

*(Aim: find the right way to slice. Once you do, the computation is one line.)*
