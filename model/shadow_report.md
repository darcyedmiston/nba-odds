# Shadow report

Rules were frozen on 4 Nov 2026 and aren't tuned here. No pick, weight or stake depends on this file. Bets use morning prices. The money test needs a lower CI above zero on at least 250 games.

Settled slates: 25 (2026-11-05 to 2026-11-30)

## Frozen rules: flat stakes, ROI

| Rule | Bets | Games | Hit % | Avg odds | ROI % | 95% CI by game | Money test |
|---|---|---|---|---|---|---|---|
| R0 every Under at best AU price | 9964 | 187 | 50.7 | 1.91 | -4.2 | -6.5 to -1.9 | Not met |
| R1 Under above bias-adjusted AU consensus | 3538 | 187 | 47.5 | 2.02 | -4.7 | -8.1 to -1.5 | Not met |
| R2 R1 and the model agrees | 1155 | 184 | 48.6 | 2.00 | -3.6 | -8.8 to +2.0 | Not met |
| R2 capped, 1 per player, 2 per game | 356 | 184 | 50.8 | 2.09 | +5.4 | -5.9 to +16.4 | Not met |
| S1 best AU price above reference price by 2%+ | 1105 | 185 | 49.4 | 1.99 | -3.3 | -9.1 to +2.9 | Not met |
| S1 capped, 1 per player, 2 per game | 361 | 185 | 50.1 | 2.03 | +0.0 | -10.1 to +9.9 | Not met |

Under hit rate minus de-vigged AU market: +0.13 points (2025-26: +3.05 train, +2.27 holdout).

## Forecasts: log-loss on Overs (lower is better)

Same 8106 props across 187 games for every forecast.

| Forecast | Log-loss | Difference from AU consensus | 95% CI by game |
|---|---|---|---|
| AU consensus | 0.68719 | | |
| AU minus Over bias | 0.68922 | +0.00203 | +0.00054 to +0.00351 |
| Reference, all | 0.68769 | +0.00050 | -0.00036 to +0.00131 |
| AU and reference, 50/50 | 0.68726 | +0.00006 | -0.00036 to +0.00047 |
| Same blend + 5% model | 0.68719 | +0.00000 | -0.00047 to +0.00042 |

| Reference group | Props | Log-loss | AU log-loss on same props |
|---|---|---|---|
| FanDuel, DraftKings, BetOnline | 9351 | 0.68686 | 0.68675 |
| Novig, ProphetX, Polymarket | 9717 | 0.68793 | 0.68701 |

## Paper bets: market move, morning median to closing median

Beat-CLV counts line shopping, so this is the figure that shows the market agreeing.

| Tier | Bets | Moved our way | Flat | Moved against | Avg move |
|---|---|---|---|---|---|
| Diff 4 | 80 | 18 | 51 | 11 | +0.03 |
| Diff 3 | 196 | 31 | 140 | 25 | +0.02 |
