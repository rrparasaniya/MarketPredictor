## Gap up: sensex (evening run)

Out-of-sample 2014-01-20 to 2026-12-18: 3169 sessions, 51 walk-forward folds. Up-rate 0.437.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3169 | 0.591 | 0.540 | 0.431 | 0.608 | 0.238 | 0.670 | 0.021 |
| model_lightgbm | 3169 | 0.587 | 0.534 | 0.439 | 0.611 | 0.238 | 0.668 | 0.029 |
| baseline_base_rate | 3169 | 0.563 | 0.000 | 0.000 | 0.493 | 0.247 | 0.686 | 0.002 |
| baseline_previous_gap | 3169 | 0.563 | 0.000 | 0.000 | 0.497 | 0.247 | 0.686 | 0.002 |
| baseline_us_overnight | 3169 | 0.563 | 0.000 | 0.000 | 0.521 | 0.246 | 0.685 | 0.005 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0150, t=3.67), `model_lightgbm`=yes (+0.0172, t=4.19)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 711 | 0.646 / 0.600 | 0.650 / 0.619 | 0.650 / 0.462 | 0.650 / 0.473 | 0.650 / 0.506 |
| vix_normal | 1931 | 0.586 / 0.592 | 0.568 / 0.587 | 0.568 / 0.487 | 0.568 / 0.489 | 0.568 / 0.509 |
| vix_high | 527 | 0.535 / 0.520 | 0.573 / 0.537 | 0.425 / 0.506 | 0.425 / 0.484 | 0.425 / 0.541 |
| is_expiry | 299 | 0.629 / 0.594 | 0.605 / 0.633 | 0.622 / 0.553 | 0.622 / 0.554 | 0.622 / 0.553 |
| not_is_expiry | 2870 | 0.587 / 0.606 | 0.585 / 0.608 | 0.556 / 0.489 | 0.556 / 0.493 | 0.556 / 0.519 |
| is_monthly_expiry | 155 | 0.587 / 0.566 | 0.581 / 0.616 | 0.613 / 0.609 | 0.613 / 0.610 | 0.613 / 0.593 |
| not_is_monthly_expiry | 3014 | 0.591 / 0.609 | 0.587 / 0.611 | 0.560 / 0.488 | 0.560 / 0.491 | 0.560 / 0.518 |
| is_rbi_policy | 25 | 0.600 / 0.674 | 0.720 / 0.708 | 0.640 / 0.750 | 0.640 / 0.660 | 0.640 / 0.708 |
| not_is_rbi_policy | 959 | 0.638 / 0.626 | 0.627 / 0.622 | 0.636 / 0.553 | 0.636 / 0.560 | 0.636 / 0.576 |
| is_union_budget | 14 | 0.714 / 0.455 | 0.357 / 0.515 | 0.214 / 0.545 | 0.214 / 0.636 | 0.214 / 0.667 |
| not_is_union_budget | 3155 | 0.590 / 0.606 | 0.588 / 0.611 | 0.564 / 0.494 | 0.564 / 0.497 | 0.564 / 0.521 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3166 | 0.591 / 0.608 | 0.587 / 0.611 | 0.563 / 0.494 | 0.563 / 0.497 | 0.563 / 0.521 |

## Gap down: sensex (evening run)

Out-of-sample 2014-01-20 to 2026-12-18: 3169 sessions, 51 walk-forward folds. Up-rate 0.149.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3169 | 0.848 | 0.286 | 0.013 | 0.632 | 0.126 | 0.414 | 0.027 |
| model_lightgbm | 3169 | 0.850 | 0.250 | 0.002 | 0.625 | 0.127 | 0.416 | 0.035 |
| baseline_base_rate | 3169 | 0.851 | 0.000 | 0.000 | 0.470 | 0.128 | 0.425 | 0.005 |
| baseline_previous_gap | 3169 | 0.851 | 0.000 | 0.000 | 0.484 | 0.128 | 0.425 | 0.006 |
| baseline_us_overnight | 3169 | 0.851 | 0.000 | 0.000 | 0.465 | 0.128 | 0.426 | 0.006 |

Best baseline (log loss): `baseline_previous_gap`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0115, t=2.52), `model_lightgbm`=yes (+0.0091, t=2.02)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 711 | 0.866 / 0.665 | 0.866 / 0.616 | 0.866 / 0.558 | 0.866 / 0.556 | 0.866 / 0.519 |
| vix_normal | 1931 | 0.857 / 0.631 | 0.858 / 0.624 | 0.858 / 0.480 | 0.858 / 0.484 | 0.858 / 0.479 |
| vix_high | 527 | 0.789 / 0.594 | 0.801 / 0.608 | 0.805 / 0.429 | 0.805 / 0.446 | 0.805 / 0.420 |
| is_expiry | 299 | 0.823 / 0.636 | 0.823 / 0.571 | 0.826 / 0.514 | 0.826 / 0.507 | 0.826 / 0.486 |
| not_is_expiry | 2870 | 0.851 / 0.629 | 0.853 / 0.628 | 0.853 / 0.464 | 0.853 / 0.482 | 0.853 / 0.462 |
| is_monthly_expiry | 155 | 0.858 / 0.639 | 0.865 / 0.606 | 0.865 / 0.488 | 0.865 / 0.473 | 0.865 / 0.467 |
| not_is_monthly_expiry | 3014 | 0.847 / 0.632 | 0.849 / 0.626 | 0.850 / 0.469 | 0.850 / 0.485 | 0.850 / 0.465 |
| is_rbi_policy | 25 | 0.960 / 0.292 | 0.960 / 0.958 | 0.960 / 0.188 | 0.960 / 0.062 | 0.960 / 0.104 |
| not_is_rbi_policy | 959 | 0.790 / 0.529 | 0.790 / 0.515 | 0.792 / 0.390 | 0.792 / 0.450 | 0.792 / 0.387 |
| is_union_budget | 14 | 0.929 / 0.231 | 0.929 / 0.231 | 0.929 / 0.000 | 0.929 / 0.000 | 0.929 / 0.000 |
| not_is_union_budget | 3155 | 0.848 / 0.632 | 0.850 / 0.626 | 0.850 / 0.471 | 0.850 / 0.486 | 0.850 / 0.467 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3166 | 0.848 / 0.633 | 0.850 / 0.625 | 0.851 / 0.470 | 0.851 / 0.485 | 0.851 / 0.466 |

