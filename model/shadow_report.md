# Shadow report

Rules were frozen on 4 Nov 2026 and aren't tuned here. No pick, weight or stake depends on this file. Bets use morning prices. The money test needs a lower CI above zero on at least 250 games.

Settled slates: 26 (2026-11-05 to 2026-12-01)

## Frozen rules: flat stakes, ROI

| Rule | Bets | Games | Hit % | Avg odds | ROI % | 95% CI by game | Money test |
|---|---|---|---|---|---|---|---|
| R0 every Under at best AU price | 10263 | 194 | 50.7 | 1.91 | -4.0 | -6.3 to -1.8 | Not met |
| R1 Under above bias-adjusted AU consensus | 3619 | 194 | 47.6 | 2.02 | -4.4 | -7.8 to -1.1 | Not met |
| R2 R1 and the model agrees | 1181 | 191 | 48.9 | 2.00 | -2.8 | -8.1 to +2.8 | Not met |
| R2 capped, 1 per player, 2 per game | 368 | 191 | 50.8 | 2.09 | +5.4 | -4.9 to +16.5 | Not met |
| S1 best AU price above reference price by 2%+ | 1134 | 192 | 49.5 | 1.99 | -3.1 | -8.8 to +2.9 | Not met |
| S1 capped, 1 per player, 2 per game | 375 | 192 | 49.9 | 2.03 | -0.5 | -10.4 to +9.2 | Not met |

Under hit rate minus de-vigged AU market: +0.24 points (2025-26: +3.05 train, +2.27 holdout).

## Forecasts: log-loss on Overs (lower is better)

Same 8369 props across 194 games for every forecast.

| Forecast | Log-loss | Difference from AU consensus | 95% CI by game |
|---|---|---|---|
| AU consensus | 0.68745 | | |
| AU minus Over bias | 0.68935 | +0.00190 | +0.00047 to +0.00343 |
| Reference, all | 0.68802 | +0.00057 | -0.00027 to +0.00135 |
| AU and reference, 50/50 | 0.68755 | +0.00010 | -0.00032 to +0.00049 |
| Same blend + 5% model | 0.68750 | +0.00005 | -0.00042 to +0.00049 |

| Reference group | Props | Log-loss | AU log-loss on same props |
|---|---|---|---|
| FanDuel, DraftKings, BetOnline | 9614 | 0.68701 | 0.68692 |
| Novig, ProphetX, Polymarket | 10008 | 0.68808 | 0.68716 |

## Paper bets: market move, morning median to closing median

Beat-CLV counts line shopping, so this is the figure that shows the market agreeing.

| Tier | Bets | Moved our way | Flat | Moved against | Avg move |
|---|---|---|---|---|---|
| Diff 4 | 81 | 19 | 51 | 11 | +0.04 |
| Diff 3 | 203 | 33 | 144 | 26 | +0.03 |
