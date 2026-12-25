# Trust the reference book more, and trade small changes less

The head layers several opinions: the anchor and primary sleeves, the
challenger, the execution layer's repricing, and the joint book's forecast.
Each layer after the sleeves tilts the book away from the reference the
sleeves built. On the public samples those tilts, taken together, give back
more than they earn: the reference book is the stronger opinion, and the
small hourly trades that chase the tilts do not pay their costs.

This change moves six dials in that one direction, nothing else:

- `ANCHOR_W` 0.35 → 0.5: the anchor sleeve carries half the baseline book.
- `OUTER_HEAD_W` 0.3 → 0.6: the daily reference leans on the baseline book
  rather than the challenger.
- `CHAL_GAMMA` 3.5 → 2.5: the challenger that remains is sized a little
  larger, so its share of the blend keeps its weight.
- `HEAD_ANCHOR` 0.2 → 0.3: the execution layer's output stays closer to
  the raw head book.
- `REFERENCE` 55 → 70: the joint book keeps its result closer to the
  reference book than to its own forecast.
- `BAND` 1.4 → 2.8: the execution layer ignores target changes smaller
  than 2.8× the symbol's trading cost instead of 1.4×.

Public samples (tools/backtest.mjs, 32 paths): Sharpe 6.906 against the
head's 6.700, Δ +0.206 (SE 0.087, ρ 0.995), mean gross 0.562, invested
99.4% of hours, turnover 0.00292 against the head's 0.00297, and Δ +0.255
with every cost doubled. The gain is positive on both 16-path halves
(+0.189 / +0.237), on the samples started 72 hours later (+0.033), on the
samples mirrored (+0.096), and on both together (+0.025).
