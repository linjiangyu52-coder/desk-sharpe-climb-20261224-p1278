# Patient bands, reference-trusting book

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1278/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1278/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

Entry for the Sharpe-ratio climb desk round of Thursday 24 December 2026 on
[make.fun](https://make.fun). The entry itself is one `DESK.json` naming the
`sharpe-climb` campaign; the work goes to the campaign's desk, never here.

## The change sent to the desk

One recalibration of the head strategy, in the direction of trading less
and trusting the daily reference book more:

- Wider no-trade bands in execution and a higher base cost charge in the
  challenger QP, so small opinion changes stop paying venue fees.
- The joint book's reference weight rises (55 to 110), and the anchor
  sleeve carries more of the baseline (35% to 45%) with far less raw
  momentum in it (20% to 5%), while the primary sleeve keeps a little
  more damped momentum.
- The challenger runs hotter (gamma 3.5 to 2.5) but is anchored harder to
  the baseline in the covariance metric, its off-diagonal shrinkage
  deepens, and the JITOSOL-SOL spread tilt strengthens.

On the 32 public sample paths (`tools/backtest.mjs`, in-sample) this book
scores Sharpe about 7.01 against the head's 6.70, a paired gain of about
+0.31 that stays positive on both 16-path halves and at doubled costs,
with mean gross about 0.59. The desk decides on fresh paths; a credit
would say the gain held on the house's generator, nothing more.