## Gap up: nifty (morning run)

Out-of-sample 2014-01-29 to 2026-12-24: 3168 sessions, 51 walk-forward folds. Up-rate 0.428.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3168 | 0.687 | 0.638 | 0.621 | 0.746 | 0.202 | 0.592 | 0.033 |
| model_lightgbm | 3168 | 0.696 | 0.654 | 0.616 | 0.745 | 0.202 | 0.591 | 0.029 |
| baseline_base_rate | 3168 | 0.572 | 0.000 | 0.000 | 0.495 | 0.245 | 0.684 | 0.001 |
| baseline_previous_gap | 3168 | 0.572 | 0.000 | 0.000 | 0.491 | 0.245 | 0.684 | 0.004 |
| baseline_us_overnight | 3168 | 0.651 | 0.573 | 0.726 | 0.652 | 0.221 | 0.633 | 0.009 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0410, t=6.16), `model_lightgbm`=yes (+0.0420, t=7.15)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 711 | 0.678 / 0.732 | 0.684 / 0.718 | 0.644 / 0.489 | 0.644 / 0.489 | 0.601 / 0.630 |
| vix_normal | 1929 | 0.699 / 0.753 | 0.714 / 0.753 | 0.579 / 0.492 | 0.579 / 0.486 | 0.666 / 0.668 |
| vix_high | 528 | 0.655 / 0.701 | 0.648 / 0.709 | 0.451 / 0.505 | 0.451 / 0.484 | 0.663 / 0.652 |
| is_expiry | 472 | 0.727 / 0.784 | 0.731 / 0.787 | 0.625 / 0.559 | 0.625 / 0.545 | 0.672 / 0.717 |
| not_is_expiry | 2696 | 0.680 / 0.739 | 0.690 / 0.738 | 0.563 / 0.490 | 0.563 / 0.487 | 0.647 / 0.645 |
| is_monthly_expiry | 155 | 0.710 / 0.744 | 0.716 / 0.765 | 0.690 / 0.555 | 0.690 / 0.520 | 0.645 / 0.678 |
| not_is_monthly_expiry | 3013 | 0.686 / 0.745 | 0.695 / 0.744 | 0.566 / 0.492 | 0.566 / 0.490 | 0.651 / 0.651 |
| is_rbi_policy | 25 | 0.880 / 0.849 | 0.800 / 0.849 | 0.720 / 0.746 | 0.720 / 0.575 | 0.680 / 0.734 |
| not_is_rbi_policy | 961 | 0.724 / 0.789 | 0.741 / 0.784 | 0.615 / 0.557 | 0.615 / 0.551 | 0.670 / 0.701 |
| is_union_budget | 15 | 0.333 / 0.500 | 0.467 / 0.589 | 0.467 / 0.643 | 0.467 / 0.536 | 0.467 / 0.536 |
| not_is_union_budget | 3153 | 0.689 / 0.747 | 0.697 / 0.746 | 0.572 / 0.494 | 0.572 / 0.491 | 0.652 / 0.653 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3165 | 0.687 / 0.747 | 0.697 / 0.745 | 0.572 / 0.495 | 0.572 / 0.491 | 0.652 / 0.653 |

## Gap down: nifty (morning run)

Out-of-sample 2014-01-29 to 2026-12-24: 3168 sessions, 51 walk-forward folds. Up-rate 0.185.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3168 | 0.836 | 0.644 | 0.247 | 0.781 | 0.121 | 0.398 | 0.020 |
| model_lightgbm | 3168 | 0.834 | 0.604 | 0.297 | 0.781 | 0.121 | 0.394 | 0.026 |
| baseline_base_rate | 3168 | 0.815 | 0.000 | 0.000 | 0.442 | 0.153 | 0.485 | 0.037 |
| baseline_previous_gap | 3168 | 0.815 | 0.000 | 0.000 | 0.470 | 0.153 | 0.485 | 0.030 |
| baseline_us_overnight | 3168 | 0.815 | 0.000 | 0.000 | 0.671 | 0.139 | 0.437 | 0.028 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0389, t=5.61), `model_lightgbm`=yes (+0.0430, t=7.08)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 711 | 0.869 / 0.769 | 0.866 / 0.765 | 0.851 / 0.433 | 0.851 / 0.454 | 0.851 / 0.651 |
| vix_normal | 1929 | 0.831 / 0.788 | 0.827 / 0.786 | 0.811 / 0.461 | 0.811 / 0.485 | 0.811 / 0.681 |
| vix_high | 528 | 0.807 / 0.767 | 0.814 / 0.769 | 0.780 / 0.389 | 0.780 / 0.413 | 0.780 / 0.659 |
| is_expiry | 472 | 0.820 / 0.802 | 0.843 / 0.803 | 0.788 / 0.469 | 0.788 / 0.479 | 0.788 / 0.691 |
| not_is_expiry | 2696 | 0.838 / 0.777 | 0.832 / 0.777 | 0.820 / 0.443 | 0.820 / 0.473 | 0.820 / 0.669 |
| is_monthly_expiry | 155 | 0.858 / 0.871 | 0.890 / 0.849 | 0.826 / 0.435 | 0.826 / 0.448 | 0.826 / 0.657 |
| not_is_monthly_expiry | 3013 | 0.834 / 0.777 | 0.831 / 0.778 | 0.814 / 0.442 | 0.814 / 0.471 | 0.814 / 0.672 |
| is_rbi_policy | 25 | 0.920 / 0.717 | 0.840 / 0.870 | 0.920 / 0.315 | 0.920 / 0.120 | 0.920 / 0.554 |
| not_is_rbi_policy | 961 | 0.824 / 0.801 | 0.839 / 0.807 | 0.786 / 0.424 | 0.786 / 0.473 | 0.786 / 0.677 |
| is_union_budget | 15 | 0.933 / 0.714 | 0.867 / 0.929 | 0.933 / 0.071 | 0.933 / 0.000 | 0.933 / 0.571 |
| not_is_union_budget | 3153 | 0.835 / 0.782 | 0.834 / 0.781 | 0.814 / 0.443 | 0.814 / 0.471 | 0.814 / 0.671 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3165 | 0.836 / 0.783 | 0.834 / 0.782 | 0.815 / 0.442 | 0.815 / 0.470 | 0.815 / 0.672 |

