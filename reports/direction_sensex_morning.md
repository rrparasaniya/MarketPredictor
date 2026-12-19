## Direction: sensex (morning run)

Out-of-sample 2011-06-24 to 2026-12-18: 3800 sessions, 61 walk-forward folds. Up-rate 0.529.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3800 | 0.577 | 0.583 | 0.704 | 0.599 | 0.242 | 0.678 | 0.018 |
| model_lightgbm | 3800 | 0.582 | 0.586 | 0.708 | 0.605 | 0.241 | 0.675 | 0.018 |
| model_xgboost | 3800 | 0.580 | 0.584 | 0.715 | 0.607 | 0.241 | 0.674 | 0.022 |
| baseline_always_up | 3800 | 0.529 | 0.529 | 1.000 | 0.494 | 0.249 | 0.692 | 0.010 |
| baseline_previous_day | 3800 | 0.531 | 0.553 | 0.586 | 0.522 | 0.249 | 0.690 | 0.009 |
| baseline_ema_20_50 | 3800 | 0.524 | 0.527 | 0.953 | 0.495 | 0.249 | 0.692 | 0.009 |

Best baseline (log loss): `baseline_previous_day`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0118, t=3.14), `model_lightgbm`=yes (+0.0157, t=4.19), `model_xgboost`=yes (+0.0162, t=4.26)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | model_xgboost | baseline_always_up | baseline_previous_day | baseline_ema_20_50 |
|---|---|---|---|---|---|---|---|
| vix_low | 711 | 0.588 / 0.624 | 0.586 / 0.630 | 0.585 / 0.626 | 0.533 / 0.489 | 0.537 / 0.536 | 0.533 / 0.470 |
| vix_normal | 2276 | 0.574 / 0.594 | 0.581 / 0.597 | 0.584 / 0.602 | 0.522 / 0.491 | 0.530 / 0.516 | 0.522 / 0.496 |
| vix_high | 813 | 0.578 / 0.594 | 0.578 / 0.612 | 0.565 / 0.610 | 0.542 / 0.496 | 0.525 / 0.527 | 0.519 / 0.504 |
| is_expiry | 330 | 0.576 / 0.590 | 0.588 / 0.610 | 0.585 / 0.616 | 0.542 / 0.480 | 0.524 / 0.504 | 0.545 / 0.486 |
| not_is_expiry | 3470 | 0.578 / 0.600 | 0.581 / 0.605 | 0.580 / 0.605 | 0.527 / 0.495 | 0.531 / 0.523 | 0.522 / 0.495 |
| is_monthly_expiry | 186 | 0.597 / 0.611 | 0.608 / 0.629 | 0.602 / 0.633 | 0.543 / 0.466 | 0.538 / 0.519 | 0.548 / 0.453 |
| not_is_monthly_expiry | 3614 | 0.576 / 0.599 | 0.580 / 0.604 | 0.579 / 0.605 | 0.528 / 0.496 | 0.530 / 0.522 | 0.522 / 0.497 |
| is_rbi_policy | 25 | 0.600 / 0.538 | 0.640 / 0.660 | 0.640 / 0.660 | 0.520 / 0.349 | 0.560 / 0.458 | 0.520 / 0.465 |
| not_is_rbi_policy | 959 | 0.588 / 0.639 | 0.597 / 0.646 | 0.595 / 0.644 | 0.525 / 0.484 | 0.546 / 0.531 | 0.525 / 0.492 |
| is_union_budget | 16 | 0.625 / 0.571 | 0.562 / 0.651 | 0.562 / 0.635 | 0.438 / 0.540 | 0.688 / 0.667 | 0.562 / 0.492 |
| not_is_union_budget | 3784 | 0.577 / 0.599 | 0.582 / 0.605 | 0.580 / 0.607 | 0.529 / 0.494 | 0.530 / 0.521 | 0.524 / 0.495 |
| is_election_results | 3 | — | — | — | — | — | — |
| not_is_election_results | 3797 | 0.578 / 0.600 | 0.582 / 0.605 | 0.581 / 0.607 | 0.529 / 0.495 | 0.531 / 0.522 | 0.524 / 0.495 |

### Top features (final model)

- `gspc_ret1_z`: 0.161
- `ixic_ret1_z`: 0.084
- `gspc_ret_1`: 0.062
- `ixic_ret_1`: 0.060
- `tnx_ret1_z`: 0.055
- `dx_y_nyb_ret_5`: 0.036
- `idx_gap`: 0.032
- `hsi_ret_20`: 0.028
- `idx_rsi_14`: 0.022
- `nsei_ret1_z`: 0.020
- `hsi_ret_5`: 0.018
- `indiavix_chg_1`: 0.016
- `gspc_ret_5`: 0.016
- `inr_x_ret_5`: 0.015
- `dx_y_nyb_ret1_z`: 0.015
