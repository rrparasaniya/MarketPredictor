## Direction: sensex (evening run)

Out-of-sample 2011-06-24 to 2026-12-24: 3804 sessions, 61 walk-forward folds. Up-rate 0.528.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3804 | 0.521 | 0.530 | 0.822 | 0.503 | 0.251 | 0.695 | 0.025 |
| model_lightgbm | 3804 | 0.523 | 0.532 | 0.809 | 0.520 | 0.250 | 0.693 | 0.023 |
| model_xgboost | 3804 | 0.531 | 0.536 | 0.827 | 0.517 | 0.250 | 0.693 | 0.014 |
| baseline_always_up | 3804 | 0.528 | 0.528 | 1.000 | 0.494 | 0.249 | 0.692 | 0.009 |
| baseline_previous_day | 3804 | 0.530 | 0.552 | 0.586 | 0.521 | 0.249 | 0.690 | 0.009 |
| baseline_ema_20_50 | 3804 | 0.523 | 0.527 | 0.953 | 0.495 | 0.249 | 0.692 | 0.009 |

Best baseline (log loss): `baseline_previous_day`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=no (-0.0046, t=-2.92), `model_lightgbm`=no (-0.0025, t=-1.67), `model_xgboost`=no (-0.0024, t=-1.68)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | model_xgboost | baseline_always_up | baseline_previous_day | baseline_ema_20_50 |
|---|---|---|---|---|---|---|---|
| vix_low | 711 | 0.536 / 0.549 | 0.529 / 0.543 | 0.537 / 0.542 | 0.533 / 0.489 | 0.537 / 0.536 | 0.533 / 0.470 |
| vix_normal | 2280 | 0.514 / 0.492 | 0.513 / 0.516 | 0.524 / 0.518 | 0.522 / 0.491 | 0.530 / 0.515 | 0.522 / 0.496 |
| vix_high | 813 | 0.528 / 0.500 | 0.544 / 0.521 | 0.545 / 0.511 | 0.542 / 0.496 | 0.525 / 0.527 | 0.519 / 0.504 |
| is_expiry | 331 | 0.529 / 0.481 | 0.541 / 0.536 | 0.565 / 0.531 | 0.541 / 0.480 | 0.523 / 0.503 | 0.544 / 0.486 |
| not_is_expiry | 3473 | 0.521 / 0.504 | 0.521 / 0.518 | 0.527 / 0.515 | 0.527 / 0.495 | 0.531 / 0.523 | 0.521 / 0.495 |
| is_monthly_expiry | 186 | 0.538 / 0.481 | 0.543 / 0.509 | 0.586 / 0.501 | 0.543 / 0.466 | 0.538 / 0.519 | 0.548 / 0.453 |
| not_is_monthly_expiry | 3618 | 0.520 / 0.503 | 0.522 / 0.520 | 0.528 / 0.518 | 0.528 / 0.495 | 0.530 / 0.522 | 0.522 / 0.497 |
| is_rbi_policy | 25 | 0.560 / 0.397 | 0.440 / 0.532 | 0.520 / 0.538 | 0.520 / 0.349 | 0.560 / 0.458 | 0.520 / 0.465 |
| not_is_rbi_policy | 959 | 0.523 / 0.529 | 0.525 / 0.543 | 0.539 / 0.544 | 0.525 / 0.484 | 0.546 / 0.531 | 0.525 / 0.492 |
| is_union_budget | 16 | 0.688 / 0.635 | 0.500 / 0.730 | 0.500 / 0.746 | 0.438 / 0.540 | 0.688 / 0.667 | 0.562 / 0.492 |
| not_is_union_budget | 3788 | 0.521 / 0.502 | 0.523 / 0.519 | 0.531 / 0.516 | 0.529 / 0.494 | 0.530 / 0.521 | 0.523 / 0.495 |
| is_election_results | 3 | — | — | — | — | — | — |
| not_is_election_results | 3801 | 0.521 / 0.503 | 0.523 / 0.520 | 0.531 / 0.517 | 0.529 / 0.494 | 0.530 / 0.522 | 0.524 / 0.495 |

### Warnings

- model_logistic: does not clearly beat the best baseline (baseline_previous_day): log-loss gain -0.0046, t=-2.92 (needs > 0 and t >= 2.0).
- model_lightgbm: does not clearly beat the best baseline (baseline_previous_day): log-loss gain -0.0025, t=-1.67 (needs > 0 and t >= 2.0).
- model_xgboost: does not clearly beat the best baseline (baseline_previous_day): log-loss gain -0.0024, t=-1.68 (needs > 0 and t >= 2.0).

### Top features (final model)

- `tnx_ret_20`: 0.060
- `idx_gap`: 0.043
- `idx_rsi_14`: 0.034
- `nsebank_ret1_z`: 0.034
- `gspc_ret_5`: 0.032
- `bz_f_ret1_z`: 0.031
- `bz_f_ret_5`: 0.029
- `inr_x_ret_1`: 0.026
- `dx_y_nyb_ret_20`: 0.026
- `ixic_ret_5`: 0.025
- `nsei_ret_1`: 0.025
- `nsei_ret1_z`: 0.025
- `dx_y_nyb_ret_5`: 0.024
- `inr_x_ret1_z`: 0.023
- `gc_f_ret_20`: 0.023
