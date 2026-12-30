# Answer: Bold Play Beats Cautious Play, and Nothing Beats Bold Play

## Key Idea / Intuition

A subfair game takes a small expected cut on every bet. Cautious play makes hundreds of bets, so the house's cut compounds. Bold play exposes the money to the house edge only once.

For optimality, reinterpret red-and-black as a fair game in which the croupier takes a tax $t$ on the winnings of each gamble. Paying the tax gamble by gamble is never better than paying it once on your total net profit at the end. A single end-of-night tax just makes the target harder, and in a fair game the best you can do is $\frac{\text{fortune}}{\text{target}}$. Working out the numbers gives exactly $p$, which is what bold play achieves.

---

## Formal Proof / Solution

### (a) Bold vs. cautious

**Bold play** wins with probability $p = 9/19 \approx 0.474$.

**Cautious play** is the gambler's ruin problem: start at $20$, absorb at $0$ and $40$, step $\pm 1$. With $r = q/p = 10/9$,
$$P(\text{reach } 40) = \frac{r^{20}-1}{r^{40}-1} = \frac{1}{r^{20}+1} \approx \frac{1}{8.23+1} \approx 0.108.$$

Cautious play cuts his chance to less than a quarter of the bold-play chance.

### (b) No strategy beats $p$

**Step 1 (Golden Paradise: fair gambles).** Suppose every available gamble is fair. Then the fortune $F_n$ is a nonnegative martingale, since you cannot stake more than you have. Let $\tau$ be the first time $F_n \ge x+y$, or the stopping time of the strategy. Optional stopping for nonnegative supermartingales (via Fatou's lemma) gives $E[F_\tau] \le x$. Therefore
$$(x+y)\,P(F_\tau \ge x+y) \le E[F_\tau] \le x \quad\Longrightarrow\quad P(\text{success}) \le \frac{x}{x+y}.$$

**Step 2 (Lesser Paradise: one tax at the end).** Now let gambles be fair, but suppose a tax of $t$ (with $0<t<1$) is levied on total net positive income when you leave. Netting $y$ after tax means netting $y/(1-t)$ before tax. By Step 1,
$$P(\text{success}) \le \frac{x}{x + y/(1-t)} = \frac{(1-t)x}{(1-t)x + y}. \tag{1}$$

**Step 3 (Paradise Lost: tax on each winning gamble).** Here the croupier takes $t$ times the winnings of every individual winning gamble. Let $W_1, W_2, \dots$ be the gross winnings of the winning gambles and $N$ the net pre-tax income.

- The Paradise Lost gambler pays total tax $t\sum W_i$.
- Since $\sum W_i \ge N^+$, this is at least the single tax $t N^+$.

So a Lesser Paradise gambler can copy any Paradise Lost strategy stake for stake. He always has at least as much money (he just sets aside the difference), so every stake is affordable, and he ends at least as rich. Hence (1) also bounds success in Paradise Lost.

**Step 4 (Red-and-black is a Paradise Lost).** A fair gamble with win probability $p$ and stake $s$ pays $s\cdot\frac{q}{p}$ on a win. Red-and-black pays only $s$. This is exactly a fair gamble taxed at rate $t$, where
$$(1-t)\frac{q}{p} = 1 \quad\Longrightarrow\quad 1-t = \frac{p}{q} = \frac{9}{10}.$$

Plug $x = y = 20$ into (1):
$$P(\text{reach } 40) \le \frac{0.9\cdot 20}{0.9\cdot 20 + 20} = \frac{0.9}{1.9} = \frac{9}{19} = p.$$

Bold play attains this bound, so it is optimal. $\blacksquare$

**Remark.** Equality in Step 3 requires never winning a small taxed prize along the way. Equality in Step 1 requires ending exactly at $0$ or at $x+y$. Bold play is the strategy that does both: one gamble, after which you either have \$40 or nothing.
