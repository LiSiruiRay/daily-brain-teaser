---
name: "Bold Play Beats Cautious Play, and Nothing Beats Bold Play"
type: "Probability"
tags: ["gambler's ruin", "martingale", "optional stopping", "Dubins-Savage", "subfair games", "optimal strategy"]
date: "2026-12-30"
solved: false
comments: ""
related: []
redo: 0
difficulty: 3
source: "Mosteller, Fifty Challenging Problems in Probability with Solutions, 'Bold Play vs. Cautious Play' (solution includes Savage's Golden Paradise / Lesser Paradise / Paradise Lost argument); Dubins & Savage, How to Gamble If You Must"
---
# Bold Play Beats Cautious Play, and Nothing Beats Bold Play

A gambler has \$20 and needs \$40 by morning. The only game available is **red-and-black** at American roulette. A bet of any amount $s$, up to his current fortune, wins $s$ with probability $p = \tfrac{18}{38} = \tfrac{9}{19}$ and loses $s$ with probability $q = \tfrac{10}{19}$.

**(a)** Compare two strategies:
- **Bold play:** stake all \$20 on a single spin.
- **Cautious play:** bet \$1 at a time until he reaches \$40 or goes broke.

**(b)** Show that **no strategy** gives a success probability above $p = 9/19$. A strategy may use any stakes, including fractional ones, may depend on the history, and may stop at any time, but it can never stake more than the current fortune. So bold play is optimal.

*Hint for (b):* In a fair casino, where every gamble has expected gain $0$, the best probability of turning $x$ into $x+y$ is $\frac{x}{x+y}$. Try to view red-and-black as a fair casino that taxes your winnings.
