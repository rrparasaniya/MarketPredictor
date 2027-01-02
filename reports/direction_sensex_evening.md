## Direction: sensex (evening run)

Out-of-sample 2011-06-24 to 2027-01-01: 3809 sessions, 61 walk-forward folds. Up-rate 0.528.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3809 | 0.521 | 0.530 | 0.821 | 0.503 | 0.251 | 0.695 | 0.025 |
| model_lightgbm | 3809 | 0.522 | 0.531 | 0.809 | 0.520 | 0.250 | 0.693 | 0.024 |
| model_xgboost | 3809 | 0.530 | 0.536 | 0.827 | 0.517 | 0.250 | 0.693 | 0.015 |
| baseline_always_up | 3809 | 0.528 | 0.528 | 1.000 | 0.494 | 0.249 | 0.692 | 0.009 |
| baseline_previous_day | 3809 | 0.530 | 0.552 | 0.585 | 0.521 | 0.249 | 0.690 | 0.009 |
| baseline_ema_20_50 | 3809 | 0.523 | 0.527 | 0.953 | 0.494 | 0.250 | 0.692 | 0.009 |

Best baseline (log loss): `baseline_previous_day`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=no (-0.0046, t=-2.89), `model_lightgbm`=no (-0.0024, t=-1.65), `model_xgboost`=no (-0.0023, t=-1.67)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | model_xgboost | baseline_always_up | baseline_previous_day | baseline_ema_20_50 |
|---|---|---|---|---|---|---|---|
| vix_low | 713 | 0.536 / 0.549 | 0.527 / 0.542 | 0.536 / 0.541 | 0.533 / 0.489 | 0.536 / 0.535 | 0.533 / 0.470 |
| vix_normal | 2283 | 0.514 / 0.492 | 0.513 / 0.516 | 0.523 / 0.518 | 0.522 / 0.490 | 0.530 / 0.515 | 0.522 / 0.496 |
| vix_high | 813 | 0.528 / 0.500 | 0.544 / 0.521 | 0.545 / 0.511 | 0.542 / 0.496 | 0.525 / 0.527 | 0.519 / 0.504 |
| is_expiry | 332 | 0.527 / 0.479 | 0.542 / 0.535 | 0.566 / 0.529 | 0.542 / 0.480 | 0.521 / 0.501 | 0.545 / 0.486 |
| not_is_expiry | 3477 | 0.521 / 0.505 | 0.520 / 0.518 | 0.527 / 0.515 | 0.527 / 0.495 | 0.531 / 0.523 | 0.521 / 0.495 |
| is_monthly_expiry | 187 | 0.535 / 0.478 | 0.545 / 0.507 | 0.588 / 0.498 | 0.545 / 0.468 | 0.535 / 0.516 | 0.551 / 0.456 |
| not_is_monthly_expiry | 3622 | 0.520 / 0.503 | 0.521 / 0.520 | 0.527 / 0.518 | 0.527 / 0.495 | 0.530 / 0.521 | 0.522 / 0.496 |
| is_rbi_policy | 25 | 0.560 / 0.397 | 0.440 / 0.532 | 0.520 / 0.538 | 0.520 / 0.349 | 0.560 / 0.458 | 0.520 / 0.465 |
| not_is_rbi_policy | 959 | 0.523 / 0.529 | 0.525 / 0.543 | 0.539 / 0.544 | 0.525 / 0.484 | 0.546 / 0.531 | 0.525 / 0.492 |
| is_union_budget | 16 | 0.688 / 0.635 | 0.500 / 0.730 | 0.500 / 0.746 | 0.438 / 0.540 | 0.688 / 0.667 | 0.562 / 0.492 |
| not_is_union_budget | 3792 | 0.521 / 0.502 | 0.522 / 0.519 | 0.531 / 0.516 | 0.529 / 0.494 | 0.529 / 0.521 | 0.523 / 0.495 |
| is_election_results | 3 | — | — | — | — | — | — |
| not_is_election_results | 3805 | 0.521 / 0.503 | 0.522 / 0.520 | 0.531 / 0.517 | 0.529 / 0.494 | 0.530 / 0.521 | 0.524 / 0.495 |

### Warnings

- model_logistic: does not clearly beat the best baseline (baseline_previous_day): log-loss gain -0.0046, t=-2.89 (needs > 0 and t >= 2.0).
- model_lightgbm: does not clearly beat the best baseline (baseline_previous_day): log-loss gain -0.0024, t=-1.65 (needs > 0 and t >= 2.0).
- model_xgboost: does not clearly beat the best baseline (baseline_previous_day): log-loss gain -0.0023, t=-1.67 (needs > 0 and t >= 2.0).

### Top features (final model)

- `tnx_ret_20`: 0.056
- `idx_rsi_14`: 0.038
- `idx_gap`: 0.038
- `nsebank_ret1_z`: 0.033
- `nsei_ret_1`: 0.030
- `bz_f_ret1_z`: 0.029
- `dx_y_nyb_ret_5`: 0.027
- `inr_x_ret_1`: 0.027
- `gspc_ret_5`: 0.026
- `bz_f_ret_5`: 0.026
- `gc_f_ret_20`: 0.024
- `nsebank_ret_5`: 0.023
- `indiavix_chg_1`: 0.023
- `nsei_ret1_z`: 0.022
- `idx_close_pos`: 0.021
