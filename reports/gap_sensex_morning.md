## Gap up: sensex (morning run)

Out-of-sample 2014-01-20 to 2026-12-18: 3169 sessions, 51 walk-forward folds. Up-rate 0.437.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3169 | 0.678 | 0.634 | 0.627 | 0.743 | 0.203 | 0.592 | 0.023 |
| model_lightgbm | 3169 | 0.697 | 0.664 | 0.623 | 0.747 | 0.202 | 0.591 | 0.026 |
| baseline_base_rate | 3169 | 0.563 | 0.000 | 0.000 | 0.493 | 0.247 | 0.686 | 0.002 |
| baseline_previous_gap | 3169 | 0.563 | 0.000 | 0.000 | 0.497 | 0.247 | 0.686 | 0.002 |
| baseline_us_overnight | 3169 | 0.653 | 0.584 | 0.723 | 0.655 | 0.222 | 0.635 | 0.013 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0425, t=6.16), `model_lightgbm`=yes (+0.0438, t=6.94)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 711 | 0.686 / 0.731 | 0.689 / 0.721 | 0.650 / 0.462 | 0.650 / 0.473 | 0.613 / 0.625 |
| vix_normal | 1931 | 0.679 / 0.738 | 0.700 / 0.741 | 0.568 / 0.487 | 0.568 / 0.489 | 0.657 / 0.656 |
| vix_high | 527 | 0.664 / 0.719 | 0.698 / 0.746 | 0.425 / 0.506 | 0.425 / 0.484 | 0.693 / 0.694 |
| is_expiry | 299 | 0.702 / 0.730 | 0.706 / 0.732 | 0.622 / 0.553 | 0.622 / 0.554 | 0.629 / 0.661 |
| not_is_expiry | 2870 | 0.676 / 0.743 | 0.696 / 0.747 | 0.556 / 0.489 | 0.556 / 0.493 | 0.656 / 0.655 |
| is_monthly_expiry | 155 | 0.723 / 0.741 | 0.735 / 0.762 | 0.613 / 0.609 | 0.613 / 0.610 | 0.652 / 0.696 |
| not_is_monthly_expiry | 3014 | 0.676 / 0.742 | 0.695 / 0.746 | 0.560 / 0.488 | 0.560 / 0.491 | 0.653 / 0.653 |
| is_rbi_policy | 25 | 0.760 / 0.875 | 0.880 / 0.938 | 0.640 / 0.750 | 0.640 / 0.660 | 0.760 / 0.861 |
| not_is_rbi_policy | 959 | 0.728 / 0.786 | 0.732 / 0.769 | 0.636 / 0.553 | 0.636 / 0.560 | 0.654 / 0.707 |
| is_union_budget | 14 | 0.714 / 0.515 | 0.500 / 0.697 | 0.214 / 0.545 | 0.214 / 0.636 | 0.643 / 0.606 |
| not_is_union_budget | 3155 | 0.678 / 0.743 | 0.698 / 0.747 | 0.564 / 0.494 | 0.564 / 0.497 | 0.653 / 0.655 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3166 | 0.679 / 0.743 | 0.698 / 0.747 | 0.563 / 0.494 | 0.563 / 0.497 | 0.654 / 0.656 |

## Gap down: sensex (morning run)

Out-of-sample 2014-01-20 to 2026-12-18: 3169 sessions, 51 walk-forward folds. Up-rate 0.149.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3169 | 0.861 | 0.598 | 0.220 | 0.802 | 0.103 | 0.345 | 0.018 |
| model_lightgbm | 3169 | 0.866 | 0.605 | 0.285 | 0.813 | 0.099 | 0.330 | 0.016 |
| baseline_base_rate | 3169 | 0.851 | 0.000 | 0.000 | 0.470 | 0.128 | 0.425 | 0.005 |
| baseline_previous_gap | 3169 | 0.851 | 0.000 | 0.000 | 0.484 | 0.128 | 0.425 | 0.006 |
| baseline_us_overnight | 3169 | 0.851 | 0.000 | 0.000 | 0.677 | 0.119 | 0.385 | 0.014 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0400, t=5.65), `model_lightgbm`=yes (+0.0552, t=8.84)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 711 | 0.873 / 0.789 | 0.876 / 0.796 | 0.866 / 0.558 | 0.866 / 0.556 | 0.866 / 0.682 |
| vix_normal | 1931 | 0.868 / 0.817 | 0.869 / 0.827 | 0.858 / 0.480 | 0.858 / 0.484 | 0.858 / 0.691 |
| vix_high | 527 | 0.820 / 0.773 | 0.837 / 0.780 | 0.805 / 0.429 | 0.805 / 0.446 | 0.805 / 0.666 |
| is_expiry | 299 | 0.809 / 0.792 | 0.833 / 0.797 | 0.826 / 0.514 | 0.826 / 0.507 | 0.826 / 0.672 |
| not_is_expiry | 2870 | 0.867 / 0.801 | 0.869 / 0.814 | 0.853 / 0.464 | 0.853 / 0.482 | 0.853 / 0.677 |
| is_monthly_expiry | 155 | 0.852 / 0.880 | 0.903 / 0.873 | 0.865 / 0.488 | 0.865 / 0.473 | 0.865 / 0.713 |
| not_is_monthly_expiry | 3014 | 0.862 / 0.798 | 0.864 / 0.810 | 0.850 / 0.469 | 0.850 / 0.485 | 0.850 / 0.675 |
| is_rbi_policy | 25 | 0.920 / 0.792 | 0.840 / 0.958 | 0.960 / 0.188 | 0.960 / 0.062 | 0.960 / 0.479 |
| not_is_rbi_policy | 959 | 0.819 / 0.779 | 0.835 / 0.810 | 0.792 / 0.390 | 0.792 / 0.450 | 0.792 / 0.666 |
| is_union_budget | 14 | 0.929 / 0.769 | 0.857 / 0.846 | 0.929 / 0.000 | 0.929 / 0.000 | 0.929 / 0.615 |
| not_is_union_budget | 3155 | 0.861 / 0.802 | 0.866 / 0.813 | 0.850 / 0.471 | 0.850 / 0.486 | 0.850 / 0.677 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3166 | 0.862 / 0.803 | 0.866 / 0.814 | 0.851 / 0.470 | 0.851 / 0.485 | 0.851 / 0.678 |

