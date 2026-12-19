## Direction: nifty (morning run)

Out-of-sample 2011-06-27 to 2026-12-18: 3795 sessions, 61 walk-forward folds. Up-rate 0.532.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3795 | 0.588 | 0.592 | 0.722 | 0.602 | 0.241 | 0.676 | 0.020 |
| model_lightgbm | 3795 | 0.591 | 0.596 | 0.712 | 0.611 | 0.240 | 0.673 | 0.014 |
| model_xgboost | 3795 | 0.593 | 0.598 | 0.718 | 0.612 | 0.240 | 0.673 | 0.018 |
| baseline_always_up | 3795 | 0.532 | 0.532 | 1.000 | 0.498 | 0.249 | 0.692 | 0.010 |
| baseline_previous_day | 3795 | 0.522 | 0.534 | 0.799 | 0.527 | 0.248 | 0.690 | 0.010 |
| baseline_ema_20_50 | 3795 | 0.530 | 0.531 | 0.986 | 0.501 | 0.249 | 0.692 | 0.011 |

Best baseline (log loss): `baseline_previous_day`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0132, t=3.73), `model_lightgbm`=yes (+0.0163, t=4.29), `model_xgboost`=yes (+0.0168, t=4.40)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | model_xgboost | baseline_always_up | baseline_previous_day | baseline_ema_20_50 |
|---|---|---|---|---|---|---|---|
| vix_low | 711 | 0.602 / 0.635 | 0.591 / 0.639 | 0.595 / 0.642 | 0.539 / 0.488 | 0.543 / 0.540 | 0.539 / 0.476 |
| vix_normal | 2273 | 0.583 / 0.595 | 0.597 / 0.605 | 0.596 / 0.606 | 0.525 / 0.495 | 0.515 / 0.527 | 0.525 / 0.506 |
| vix_high | 811 | 0.587 / 0.599 | 0.572 / 0.610 | 0.583 / 0.611 | 0.546 / 0.505 | 0.524 / 0.512 | 0.536 / 0.494 |
| is_expiry | 502 | 0.592 / 0.646 | 0.618 / 0.666 | 0.624 / 0.664 | 0.498 / 0.475 | 0.524 / 0.541 | 0.500 / 0.477 |
| not_is_expiry | 3293 | 0.587 / 0.597 | 0.586 / 0.603 | 0.588 / 0.605 | 0.537 / 0.505 | 0.522 / 0.526 | 0.534 / 0.507 |
| is_monthly_expiry | 186 | 0.554 / 0.613 | 0.597 / 0.629 | 0.597 / 0.635 | 0.489 / 0.437 | 0.522 / 0.542 | 0.495 / 0.496 |
| not_is_monthly_expiry | 3609 | 0.589 / 0.603 | 0.590 / 0.610 | 0.593 / 0.611 | 0.534 / 0.501 | 0.522 / 0.527 | 0.532 / 0.501 |
| is_rbi_policy | 25 | 0.560 / 0.564 | 0.720 / 0.686 | 0.720 / 0.686 | 0.480 / 0.317 | 0.360 / 0.372 | 0.480 / 0.561 |
| not_is_rbi_policy | 961 | 0.600 / 0.637 | 0.604 / 0.639 | 0.610 / 0.643 | 0.532 / 0.477 | 0.524 / 0.539 | 0.532 / 0.511 |
| is_union_budget | 17 | 0.529 / 0.500 | 0.529 / 0.606 | 0.471 / 0.576 | 0.353 / 0.500 | 0.353 / 0.515 | 0.412 / 0.561 |
| not_is_union_budget | 3778 | 0.588 / 0.602 | 0.591 / 0.612 | 0.593 / 0.613 | 0.533 / 0.498 | 0.523 / 0.527 | 0.530 / 0.500 |
| is_election_results | 3 | — | — | — | — | — | — |
| not_is_election_results | 3792 | 0.588 / 0.603 | 0.591 / 0.612 | 0.593 / 0.613 | 0.532 / 0.498 | 0.522 / 0.528 | 0.530 / 0.501 |

### Top features (final model)

- `gspc_ret1_z`: 0.164
- `ixic_ret1_z`: 0.068
- `gspc_ret_1`: 0.064
- `tnx_ret1_z`: 0.048
- `ixic_ret_1`: 0.047
- `dx_y_nyb_ret_5`: 0.040
- `hsi_ret_20`: 0.033
- `idx_gap`: 0.028
- `gspc_ret_5`: 0.026
- `idx_rsi_14`: 0.022
- `bsesn_ret1_z`: 0.022
- `dx_y_nyb_ret1_z`: 0.021
- `inr_x_ret_20`: 0.020
- `dx_y_nyb_ret_20`: 0.018
- `tnx_ret_5`: 0.018
