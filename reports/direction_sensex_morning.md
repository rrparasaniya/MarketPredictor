## Direction: sensex (morning run)

Out-of-sample 2011-06-24 to 2027-01-01: 3809 sessions, 61 walk-forward folds. Up-rate 0.528.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3809 | 0.577 | 0.582 | 0.704 | 0.599 | 0.242 | 0.679 | 0.017 |
| model_lightgbm | 3809 | 0.581 | 0.586 | 0.708 | 0.605 | 0.241 | 0.675 | 0.019 |
| model_xgboost | 3809 | 0.579 | 0.583 | 0.715 | 0.606 | 0.241 | 0.674 | 0.023 |
| baseline_always_up | 3809 | 0.528 | 0.528 | 1.000 | 0.494 | 0.249 | 0.692 | 0.009 |
| baseline_previous_day | 3809 | 0.530 | 0.552 | 0.585 | 0.521 | 0.249 | 0.690 | 0.009 |
| baseline_ema_20_50 | 3809 | 0.523 | 0.527 | 0.953 | 0.494 | 0.250 | 0.692 | 0.009 |

Best baseline (log loss): `baseline_previous_day`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0119, t=3.15), `model_lightgbm`=yes (+0.0156, t=4.19), `model_xgboost`=yes (+0.0161, t=4.25)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | model_xgboost | baseline_always_up | baseline_previous_day | baseline_ema_20_50 |
|---|---|---|---|---|---|---|---|
| vix_low | 713 | 0.588 / 0.625 | 0.586 / 0.630 | 0.585 / 0.626 | 0.533 / 0.489 | 0.536 / 0.535 | 0.533 / 0.470 |
| vix_normal | 2283 | 0.573 / 0.594 | 0.580 / 0.596 | 0.583 / 0.601 | 0.522 / 0.490 | 0.530 / 0.515 | 0.522 / 0.496 |
| vix_high | 813 | 0.578 / 0.594 | 0.578 / 0.612 | 0.565 / 0.610 | 0.542 / 0.496 | 0.525 / 0.527 | 0.519 / 0.504 |
| is_expiry | 332 | 0.572 / 0.587 | 0.584 / 0.606 | 0.581 / 0.612 | 0.542 / 0.480 | 0.521 / 0.501 | 0.545 / 0.486 |
| not_is_expiry | 3477 | 0.577 / 0.600 | 0.581 / 0.605 | 0.579 / 0.605 | 0.527 / 0.495 | 0.531 / 0.523 | 0.521 / 0.495 |
| is_monthly_expiry | 187 | 0.594 / 0.607 | 0.604 / 0.626 | 0.599 / 0.630 | 0.545 / 0.468 | 0.535 / 0.516 | 0.551 / 0.456 |
| not_is_monthly_expiry | 3622 | 0.576 / 0.599 | 0.580 / 0.604 | 0.578 / 0.605 | 0.527 / 0.495 | 0.530 / 0.521 | 0.522 / 0.496 |
| is_rbi_policy | 25 | 0.600 / 0.538 | 0.640 / 0.660 | 0.640 / 0.660 | 0.520 / 0.349 | 0.560 / 0.458 | 0.520 / 0.465 |
| not_is_rbi_policy | 959 | 0.588 / 0.639 | 0.597 / 0.646 | 0.595 / 0.644 | 0.525 / 0.484 | 0.546 / 0.531 | 0.525 / 0.492 |
| is_union_budget | 16 | 0.625 / 0.571 | 0.562 / 0.651 | 0.562 / 0.635 | 0.438 / 0.540 | 0.688 / 0.667 | 0.562 / 0.492 |
| not_is_union_budget | 3792 | 0.576 / 0.599 | 0.581 / 0.604 | 0.579 / 0.606 | 0.529 / 0.494 | 0.529 / 0.521 | 0.523 / 0.495 |
| is_election_results | 3 | — | — | — | — | — | — |
| not_is_election_results | 3805 | 0.577 / 0.599 | 0.581 / 0.605 | 0.580 / 0.606 | 0.529 / 0.494 | 0.530 / 0.521 | 0.524 / 0.495 |

### Top features (final model)

- `gspc_ret1_z`: 0.152
- `ixic_ret1_z`: 0.084
- `gspc_ret_1`: 0.069
- `ixic_ret_1`: 0.057
- `tnx_ret1_z`: 0.053
- `dx_y_nyb_ret_5`: 0.035
- `hsi_ret_20`: 0.029
- `idx_gap`: 0.028
- `nsei_ret1_z`: 0.027
- `idx_rsi_14`: 0.022
- `hsi_ret_5`: 0.017
- `dx_y_nyb_ret1_z`: 0.016
- `inr_x_ret_5`: 0.015
- `gspc_ret_5`: 0.015
- `nsebank_ret1_z`: 0.014
