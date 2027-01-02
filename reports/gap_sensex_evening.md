## Gap up: sensex (evening run)

Out-of-sample 2014-01-20 to 2027-01-01: 3178 sessions, 51 walk-forward folds. Up-rate 0.437.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3178 | 0.591 | 0.540 | 0.431 | 0.607 | 0.238 | 0.670 | 0.020 |
| model_lightgbm | 3178 | 0.587 | 0.534 | 0.438 | 0.611 | 0.238 | 0.668 | 0.030 |
| baseline_base_rate | 3178 | 0.563 | 0.000 | 0.000 | 0.494 | 0.247 | 0.686 | 0.002 |
| baseline_previous_gap | 3178 | 0.563 | 0.000 | 0.000 | 0.498 | 0.246 | 0.686 | 0.002 |
| baseline_us_overnight | 3178 | 0.563 | 0.000 | 0.000 | 0.522 | 0.246 | 0.685 | 0.005 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0147, t=3.61), `model_lightgbm`=yes (+0.0170, t=4.16)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 713 | 0.645 / 0.599 | 0.649 / 0.618 | 0.649 / 0.461 | 0.649 / 0.472 | 0.649 / 0.505 |
| vix_normal | 1938 | 0.586 / 0.592 | 0.568 / 0.587 | 0.569 / 0.487 | 0.569 / 0.490 | 0.569 / 0.510 |
| vix_high | 527 | 0.535 / 0.520 | 0.573 / 0.537 | 0.425 / 0.506 | 0.425 / 0.484 | 0.425 / 0.541 |
| is_expiry | 301 | 0.628 / 0.590 | 0.605 / 0.630 | 0.621 / 0.552 | 0.621 / 0.556 | 0.621 / 0.553 |
| not_is_expiry | 2877 | 0.587 / 0.606 | 0.585 / 0.608 | 0.557 / 0.489 | 0.557 / 0.493 | 0.557 / 0.519 |
| is_monthly_expiry | 156 | 0.583 / 0.558 | 0.577 / 0.607 | 0.609 / 0.606 | 0.609 / 0.610 | 0.609 / 0.596 |
| not_is_monthly_expiry | 3022 | 0.591 / 0.609 | 0.588 / 0.611 | 0.561 / 0.488 | 0.561 / 0.492 | 0.561 / 0.518 |
| is_rbi_policy | 25 | 0.600 / 0.674 | 0.720 / 0.708 | 0.640 / 0.750 | 0.640 / 0.660 | 0.640 / 0.708 |
| not_is_rbi_policy | 959 | 0.638 / 0.626 | 0.627 / 0.622 | 0.636 / 0.553 | 0.636 / 0.560 | 0.636 / 0.576 |
| is_union_budget | 14 | 0.714 / 0.455 | 0.357 / 0.515 | 0.214 / 0.545 | 0.214 / 0.636 | 0.214 / 0.667 |
| not_is_union_budget | 3163 | 0.590 / 0.606 | 0.588 / 0.611 | 0.564 / 0.494 | 0.564 / 0.497 | 0.564 / 0.522 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3174 | 0.591 / 0.607 | 0.587 / 0.611 | 0.563 / 0.494 | 0.563 / 0.498 | 0.563 / 0.522 |

## Gap down: sensex (evening run)

Out-of-sample 2014-01-20 to 2027-01-01: 3178 sessions, 51 walk-forward folds. Up-rate 0.149.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3178 | 0.848 | 0.286 | 0.013 | 0.631 | 0.126 | 0.414 | 0.027 |
| model_lightgbm | 3178 | 0.850 | 0.250 | 0.002 | 0.624 | 0.127 | 0.416 | 0.035 |
| baseline_base_rate | 3178 | 0.851 | 0.000 | 0.000 | 0.469 | 0.128 | 0.425 | 0.005 |
| baseline_previous_gap | 3178 | 0.851 | 0.000 | 0.000 | 0.484 | 0.128 | 0.425 | 0.006 |
| baseline_us_overnight | 3178 | 0.851 | 0.000 | 0.000 | 0.465 | 0.128 | 0.425 | 0.006 |

Best baseline (log loss): `baseline_previous_gap`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0112, t=2.47), `model_lightgbm`=no (+0.0090, t=1.99)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 713 | 0.867 / 0.664 | 0.867 / 0.616 | 0.867 / 0.557 | 0.867 / 0.555 | 0.867 / 0.518 |
| vix_normal | 1938 | 0.857 / 0.630 | 0.858 / 0.623 | 0.858 / 0.480 | 0.858 / 0.484 | 0.858 / 0.478 |
| vix_high | 527 | 0.789 / 0.594 | 0.801 / 0.608 | 0.805 / 0.429 | 0.805 / 0.446 | 0.805 / 0.420 |
| is_expiry | 301 | 0.824 / 0.636 | 0.824 / 0.572 | 0.827 / 0.512 | 0.827 / 0.504 | 0.827 / 0.483 |
| not_is_expiry | 2877 | 0.851 / 0.628 | 0.853 / 0.627 | 0.853 / 0.464 | 0.853 / 0.482 | 0.853 / 0.462 |
| is_monthly_expiry | 156 | 0.859 / 0.635 | 0.865 / 0.604 | 0.865 / 0.486 | 0.865 / 0.472 | 0.865 / 0.465 |
| not_is_monthly_expiry | 3022 | 0.847 / 0.631 | 0.849 / 0.625 | 0.850 / 0.469 | 0.850 / 0.485 | 0.850 / 0.465 |
| is_rbi_policy | 25 | 0.960 / 0.292 | 0.960 / 0.958 | 0.960 / 0.188 | 0.960 / 0.062 | 0.960 / 0.104 |
| not_is_rbi_policy | 959 | 0.790 / 0.529 | 0.790 / 0.515 | 0.792 / 0.390 | 0.792 / 0.450 | 0.792 / 0.387 |
| is_union_budget | 14 | 0.929 / 0.231 | 0.929 / 0.231 | 0.929 / 0.000 | 0.929 / 0.000 | 0.929 / 0.000 |
| not_is_union_budget | 3163 | 0.848 / 0.632 | 0.850 / 0.626 | 0.851 / 0.470 | 0.851 / 0.485 | 0.851 / 0.466 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3174 | 0.848 / 0.632 | 0.851 / 0.624 | 0.851 / 0.469 | 0.851 / 0.484 | 0.851 / 0.465 |

### Warnings

- model_lightgbm: does not clearly beat the best baseline (baseline_previous_gap): log-loss gain +0.0090, t=1.99 (needs > 0 and t >= 2.0).

