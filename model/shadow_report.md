# Shadow report

Rules were frozen on 4 Nov 2026 and aren't tuned here. No pick, weight or stake depends on this file. Bets use morning prices. The money test needs a lower CI above zero on at least 250 games.

Settled slates: 24 (2026-11-05 to 2026-11-29)

## Frozen rules: flat stakes, ROI

| Rule | Bets | Games | Hit % | Avg odds | ROI % | 95% CI by game | Money test |
|---|---|---|---|---|---|---|---|
| R0 every Under at best AU price | 9407 | 177 | 50.9 | 1.91 | -3.8 | -6.1 to -1.5 | Not met |
| R1 Under above bias-adjusted AU consensus | 3358 | 177 | 47.6 | 2.02 | -4.5 | -8.0 to -1.2 | Not met |
| R2 R1 and the model agrees | 1105 | 174 | 49.0 | 2.00 | -2.7 | -8.1 to +3.0 | Not met |
| R2 capped, 1 per player, 2 per game | 338 | 174 | 51.8 | 2.09 | +7.6 | -3.6 to +19.1 | Not met |
| S1 best AU price above reference price by 2%+ | 1039 | 175 | 49.4 | 1.99 | -3.4 | -9.3 to +2.7 | Not met |
| S1 capped, 1 per player, 2 per game | 341 | 175 | 49.9 | 2.03 | -0.8 | -11.1 to +9.5 | Not met |

Under hit rate minus de-vigged AU market: +0.35 points (2025-26: +3.05 train, +2.27 holdout).

## Forecasts: log-loss on Overs (lower is better)

Same 7635 props across 177 games for every forecast.

| Forecast | Log-loss | Difference from AU consensus | 95% CI by game |
|---|---|---|---|
| AU consensus | 0.68749 | | |
| AU minus Over bias | 0.68923 | +0.00174 | +0.00025 to +0.00323 |
| Reference, all | 0.68794 | +0.00044 | -0.00050 to +0.00128 |
| AU and reference, 50/50 | 0.68754 | +0.00004 | -0.00043 to +0.00046 |
| Same blend + 5% model | 0.68750 | +0.00001 | -0.00050 to +0.00047 |

| Reference group | Props | Log-loss | AU log-loss on same props |
|---|---|---|---|
| FanDuel, DraftKings, BetOnline | 8840 | 0.68724 | 0.68707 |
| Novig, ProphetX, Polymarket | 9176 | 0.68791 | 0.68717 |

## Paper bets: market move, morning median to closing median

Beat-CLV counts line shopping, so this is the figure that shows the market agreeing.

| Tier | Bets | Moved our way | Flat | Moved against | Avg move |
|---|---|---|---|---|---|
| Diff 4 | 79 | 18 | 50 | 11 | +0.03 |
| Diff 3 | 194 | 31 | 138 | 25 | +0.02 |
