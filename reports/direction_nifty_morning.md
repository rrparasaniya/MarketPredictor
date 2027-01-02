## Direction: nifty (morning run)

Out-of-sample 2011-06-27 to 2027-01-01: 3804 sessions, 61 walk-forward folds. Up-rate 0.532.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3804 | 0.587 | 0.592 | 0.722 | 0.602 | 0.241 | 0.677 | 0.020 |
| model_lightgbm | 3804 | 0.590 | 0.595 | 0.712 | 0.611 | 0.240 | 0.674 | 0.014 |
| model_xgboost | 3804 | 0.592 | 0.597 | 0.718 | 0.612 | 0.240 | 0.673 | 0.018 |
| baseline_always_up | 3804 | 0.532 | 0.532 | 1.000 | 0.497 | 0.249 | 0.692 | 0.010 |
| baseline_previous_day | 3804 | 0.522 | 0.533 | 0.798 | 0.526 | 0.248 | 0.690 | 0.009 |
| baseline_ema_20_50 | 3804 | 0.529 | 0.531 | 0.986 | 0.500 | 0.249 | 0.692 | 0.010 |

Best baseline (log loss): `baseline_previous_day`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0132, t=3.73), `model_lightgbm`=yes (+0.0162, t=4.27), `model_xgboost`=yes (+0.0167, t=4.39)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | model_xgboost | baseline_always_up | baseline_previous_day | baseline_ema_20_50 |
|---|---|---|---|---|---|---|---|
| vix_low | 713 | 0.602 / 0.635 | 0.590 / 0.638 | 0.595 / 0.642 | 0.539 / 0.488 | 0.541 / 0.538 | 0.539 / 0.476 |
| vix_normal | 2280 | 0.583 / 0.595 | 0.596 / 0.605 | 0.594 / 0.605 | 0.524 / 0.494 | 0.514 / 0.526 | 0.524 / 0.505 |
| vix_high | 811 | 0.587 / 0.599 | 0.572 / 0.610 | 0.583 / 0.611 | 0.546 / 0.505 | 0.524 / 0.512 | 0.536 / 0.494 |
| is_expiry | 504 | 0.589 / 0.646 | 0.615 / 0.665 | 0.621 / 0.663 | 0.496 / 0.474 | 0.524 / 0.541 | 0.498 / 0.474 |
| not_is_expiry | 3300 | 0.587 / 0.597 | 0.586 / 0.603 | 0.588 / 0.604 | 0.537 / 0.505 | 0.521 / 0.525 | 0.534 / 0.506 |
| is_monthly_expiry | 187 | 0.551 / 0.614 | 0.594 / 0.627 | 0.594 / 0.634 | 0.487 / 0.435 | 0.519 / 0.537 | 0.492 / 0.492 |
| not_is_monthly_expiry | 3617 | 0.589 / 0.603 | 0.589 / 0.609 | 0.592 / 0.610 | 0.534 / 0.500 | 0.522 / 0.526 | 0.531 / 0.501 |
| is_rbi_policy | 25 | 0.560 / 0.564 | 0.720 / 0.686 | 0.720 / 0.686 | 0.480 / 0.317 | 0.360 / 0.372 | 0.480 / 0.561 |
| not_is_rbi_policy | 961 | 0.600 / 0.637 | 0.604 / 0.639 | 0.610 / 0.643 | 0.532 / 0.477 | 0.524 / 0.539 | 0.532 / 0.511 |
| is_union_budget | 17 | 0.529 / 0.500 | 0.529 / 0.606 | 0.471 / 0.576 | 0.353 / 0.500 | 0.353 / 0.515 | 0.412 / 0.561 |
| not_is_union_budget | 3786 | 0.587 / 0.602 | 0.590 / 0.611 | 0.592 / 0.612 | 0.532 / 0.497 | 0.522 / 0.527 | 0.530 / 0.500 |
| is_election_results | 3 | — | — | — | — | — | — |
| not_is_election_results | 3800 | 0.587 / 0.602 | 0.590 / 0.611 | 0.592 / 0.612 | 0.532 / 0.498 | 0.522 / 0.527 | 0.530 / 0.501 |

### Top features (final model)

- `gspc_ret1_z`: 0.164
- `gspc_ret_1`: 0.070
- `ixic_ret1_z`: 0.065
- `ixic_ret_1`: 0.046
- `tnx_ret1_z`: 0.046
- `dx_y_nyb_ret_5`: 0.037
- `hsi_ret_20`: 0.032
- `idx_gap`: 0.028
- `idx_ret1_z`: 0.021
- `idx_rsi_14`: 0.021
- `gspc_ret_5`: 0.020
- `dx_y_nyb_ret_20`: 0.019
- `bsesn_ret1_z`: 0.018
- `tnx_ret_5`: 0.018
- `dx_y_nyb_ret1_z`: 0.017
