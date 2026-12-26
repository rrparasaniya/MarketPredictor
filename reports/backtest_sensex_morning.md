## Backtest: sensex (morning run)

Out-of-sample 2011-06-24 to 2026-12-24 (3804 sessions). Trades enter at the target session's open and exit at its close, on index prices as a stand-in for futures. Net of brokerage, STT, exchange charges, SEBI fee, GST, stamp duty and slippage. Sharpe uses a 6.5% risk-free rate; 'idle cash 0' assumes unused capital earns nothing (conservative), 'idle cash rf' assumes it earns the risk-free rate.

| strategy | trades | exposure | hit rate | avg trade bps | total return | CAGR | ann vol | Sharpe (idle cash 0) | Sharpe (idle cash rf) | max DD |
|---|---|---|---|---|---|---|---|---|---|---|
| model | 2680 | 70.5% | 46.7% | -5.7 | -80.3% | -10.2% | 11.4% | -1.46 | -0.89 | -81.0% |
| model_gross | 2680 | 70.5% | 50.2% | -0.4 | -19.2% | -1.4% | 11.3% | -0.64 | -0.07 | -43.2% |
| baseline_always_up | 0 | 0.0% | — | — | 0.0% | 0.0% | 0.0% | — | — | 0.0% |
| baseline_previous_day | 736 | 19.3% | 43.1% | -9.3 | -50.5% | -4.5% | 4.7% | -2.33 | -0.96 | -50.9% |
| baseline_ema_20_50 | 0 | 0.0% | — | — | 0.0% | 0.0% | 0.0% | — | — | 0.0% |
| always_long_intraday | 3804 | 100.0% | 42.9% | -13.8 | -99.5% | -30.0% | 13.7% | -3.01 | -2.54 | -99.6% |
| buy_and_hold | — | — | — | — | 361.3% | 10.7% | 16.3% | 0.30 | 0.70 | -38.1% |
| model_prev_close_entry ⚠ | 2680 | 70.5% | 60.4% | 23.2 | 42863.6% | 49.4% | 13.7% | 2.53 | 3.00 | -16.5% |

- `model`: p_model_lightgbm: long >= 0.55, short <= 0.45
- `model_gross`: same trades, no costs
- `always_long_intraday`: long every session open -> close
- `buy_and_hold`: index close to close, no costs
- `model_prev_close_entry`: NOT EXECUTABLE: enters at the previous close, before the forecast exists. Shows how much of the edge is the overnight gap.

### Threshold sensitivity (model, net)

| long ≥ / short ≤ | trades | hit rate | avg trade bps | CAGR | Sharpe (idle cash 0) | max DD |
|---|---|---|---|---|---|---|
| 0.50 / 0.50 | 3804 | 46.4% | -6.3 | -15.5% | -1.62 | -92.4% |
| 0.52 / 0.48 | 3327 | 46.7% | -5.5 | -12.2% | -1.45 | -86.7% |
| 0.55 / 0.45 | 2680 | 46.7% | -5.7 | -10.2% | -1.46 | -81.0% |
| 0.60 / 0.40 | 1702 | 46.1% | -6.4 | -7.4% | -1.59 | -70.8% |

### Model trades by regime and event

| subset | sessions | trades | hit rate | avg net bps | avg gross bps |
|---|---|---|---|---|---|
| vix_low | 711 | 556 | 48.4% | -3.2 | 1.8 |
| vix_normal | 2280 | 1569 | 45.1% | -7.0 | -1.7 |
| vix_high | 813 | 555 | 49.5% | -4.5 | 1.0 |
| is_expiry | 331 | 243 | 46.9% | -4.5 | 0.6 |
| not_is_expiry | 3473 | 2437 | 46.7% | -5.8 | -0.5 |
| is_monthly_expiry | 186 | 122 | 45.9% | -2.2 | 3.1 |
| not_is_monthly_expiry | 3618 | 2558 | 46.7% | -5.9 | -0.6 |
| is_rbi_policy | 25 | 21 | 66.7% | -5.7 | -0.7 |
| not_is_rbi_policy | 959 | 811 | 46.4% | -7.7 | -2.7 |
| is_union_budget | 16 | 12 | 33.3% | -66.1 | -60.8 |
| not_is_union_budget | 3788 | 2668 | 46.7% | -5.4 | -0.2 |
| is_election_results | 3 | 1 | 0.0% | -556.2 | -551.4 |
| not_is_election_results | 3801 | 2679 | 46.7% | -5.5 | -0.2 |

### Return by year

| year | model | model_gross | always_long_intraday | buy_and_hold |
|---|---|---|---|---|
| 2011 | 1.3% | 6.1% | -28.9% | -12.8% |
| 2012 | -10.2% | -3.4% | -17.5% | 25.7% |
| 2013 | -19.1% | -14.2% | -30.5% | 9.0% |
| 2014 | 8.0% | 14.5% | -21.9% | 29.9% |
| 2015 | -4.3% | 6.3% | -45.5% | -5.0% |
| 2016 | 6.4% | 16.8% | -35.6% | 1.9% |
| 2017 | 1.6% | 10.3% | -26.6% | 27.9% |
| 2018 | -26.2% | -18.1% | -37.3% | 5.9% |
| 2019 | -17.2% | -8.9% | -39.3% | 14.4% |
| 2020 | 10.9% | 22.4% | -42.0% | 15.8% |
| 2021 | -18.4% | -9.8% | -35.3% | 22.0% |
| 2022 | -14.0% | -4.5% | -9.9% | 4.4% |
| 2023 | -0.3% | 10.7% | -15.7% | 18.7% |
| 2024 | -21.5% | -13.0% | -25.7% | 7.7% |
| 2025 | -22.7% | -14.6% | -10.5% | 9.0% |
| 2026 | -16.6% | -9.5% | -23.2% | -3.6% |

### Warnings

- The model strategy loses money after costs over the test period.
