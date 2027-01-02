## Gap up: nifty (evening run)

Out-of-sample 2014-01-29 to 2027-01-01: 3173 sessions, 51 walk-forward folds. Up-rate 0.427.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3173 | 0.588 | 0.528 | 0.339 | 0.594 | 0.239 | 0.672 | 0.020 |
| model_lightgbm | 3173 | 0.581 | 0.514 | 0.342 | 0.585 | 0.240 | 0.672 | 0.017 |
| baseline_base_rate | 3173 | 0.573 | 0.000 | 0.000 | 0.495 | 0.245 | 0.683 | 0.001 |
| baseline_previous_gap | 3173 | 0.573 | 0.000 | 0.000 | 0.492 | 0.245 | 0.684 | 0.005 |
| baseline_us_overnight | 3173 | 0.573 | 0.000 | 0.000 | 0.519 | 0.245 | 0.682 | 0.015 |

Best baseline (log loss): `baseline_us_overnight`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=yes (+0.0106, t=2.84), `model_lightgbm`=yes (+0.0102, t=3.41)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 714 | 0.648 / 0.614 | 0.637 / 0.599 | 0.646 / 0.490 | 0.646 / 0.491 | 0.646 / 0.512 |
| vix_normal | 1931 | 0.586 / 0.574 | 0.580 / 0.566 | 0.579 / 0.492 | 0.579 / 0.487 | 0.579 / 0.512 |
| vix_high | 528 | 0.511 / 0.523 | 0.508 / 0.520 | 0.451 / 0.505 | 0.451 / 0.484 | 0.451 / 0.528 |
| is_expiry | 473 | 0.624 / 0.624 | 0.600 / 0.626 | 0.626 / 0.560 | 0.626 / 0.547 | 0.626 / 0.570 |
| not_is_expiry | 2700 | 0.581 / 0.587 | 0.577 / 0.579 | 0.563 / 0.490 | 0.563 / 0.488 | 0.563 / 0.513 |
| is_monthly_expiry | 156 | 0.667 / 0.576 | 0.635 / 0.615 | 0.692 / 0.555 | 0.692 / 0.522 | 0.692 / 0.557 |
| not_is_monthly_expiry | 3017 | 0.584 / 0.592 | 0.578 / 0.584 | 0.566 / 0.492 | 0.566 / 0.490 | 0.566 / 0.516 |
| is_rbi_policy | 25 | 0.720 / 0.698 | 0.720 / 0.683 | 0.720 / 0.746 | 0.720 / 0.575 | 0.720 / 0.627 |
| not_is_rbi_policy | 961 | 0.612 / 0.595 | 0.601 / 0.583 | 0.615 / 0.557 | 0.615 / 0.551 | 0.615 / 0.559 |
| is_union_budget | 15 | 0.600 / 0.554 | 0.600 / 0.643 | 0.467 / 0.643 | 0.467 / 0.536 | 0.467 / 0.571 |
| not_is_union_budget | 3157 | 0.588 / 0.593 | 0.581 / 0.585 | 0.573 / 0.494 | 0.573 / 0.491 | 0.573 / 0.518 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3169 | 0.588 / 0.594 | 0.581 / 0.585 | 0.573 / 0.495 | 0.573 / 0.492 | 0.573 / 0.519 |

## Gap down: nifty (evening run)

Out-of-sample 2014-01-29 to 2027-01-01: 3173 sessions, 51 walk-forward folds. Up-rate 0.185.

| model | n | accuracy | precision | recall | roc_auc | brier | log_loss | ece |
|---|---|---|---|---|---|---|---|---|
| model_logistic | 3173 | 0.814 | 0.167 | 0.002 | 0.574 | 0.150 | 0.478 | 0.024 |
| model_lightgbm | 3173 | 0.815 | 0.000 | 0.000 | 0.570 | 0.150 | 0.477 | 0.025 |
| baseline_base_rate | 3173 | 0.815 | 0.000 | 0.000 | 0.442 | 0.153 | 0.485 | 0.037 |
| baseline_previous_gap | 3173 | 0.815 | 0.000 | 0.000 | 0.470 | 0.153 | 0.485 | 0.030 |
| baseline_us_overnight | 3173 | 0.815 | 0.000 | 0.000 | 0.452 | 0.153 | 0.485 | 0.044 |

Best baseline (log loss): `baseline_previous_gap`. Clearly beats it (paired log-loss gain, t-stat): `model_logistic`=no (+0.0064, t=1.70), `model_lightgbm`=yes (+0.0074, t=2.27)

### Accuracy / ROC-AUC by regime and event

| subset | n | model_logistic | model_lightgbm | baseline_base_rate | baseline_previous_gap | baseline_us_overnight |
|---|---|---|---|---|---|---|
| vix_low | 714 | 0.850 / 0.615 | 0.850 / 0.584 | 0.850 / 0.435 | 0.850 / 0.456 | 0.850 / 0.420 |
| vix_normal | 1931 | 0.811 / 0.568 | 0.811 / 0.560 | 0.811 / 0.460 | 0.811 / 0.485 | 0.811 / 0.472 |
| vix_high | 528 | 0.773 / 0.546 | 0.780 / 0.555 | 0.780 / 0.389 | 0.780 / 0.413 | 0.780 / 0.403 |
| is_expiry | 473 | 0.786 / 0.580 | 0.789 / 0.573 | 0.789 / 0.468 | 0.789 / 0.478 | 0.789 / 0.452 |
| not_is_expiry | 2700 | 0.819 / 0.571 | 0.820 / 0.568 | 0.820 / 0.443 | 0.820 / 0.473 | 0.820 / 0.456 |
| is_monthly_expiry | 156 | 0.827 / 0.618 | 0.827 / 0.591 | 0.827 / 0.434 | 0.827 / 0.448 | 0.827 / 0.440 |
| not_is_monthly_expiry | 3017 | 0.813 / 0.573 | 0.814 / 0.570 | 0.814 / 0.442 | 0.814 / 0.471 | 0.814 / 0.453 |
| is_rbi_policy | 25 | 0.920 / 0.304 | 0.920 / 0.587 | 0.920 / 0.315 | 0.920 / 0.120 | 0.920 / 0.489 |
| not_is_rbi_policy | 961 | 0.785 / 0.569 | 0.786 / 0.573 | 0.786 / 0.424 | 0.786 / 0.473 | 0.786 / 0.439 |
| is_union_budget | 15 | 0.933 / 0.000 | 0.933 / 0.357 | 0.933 / 0.071 | 0.933 / 0.000 | 0.933 / 0.000 |
| not_is_union_budget | 3157 | 0.813 / 0.574 | 0.815 / 0.571 | 0.815 / 0.443 | 0.815 / 0.471 | 0.815 / 0.453 |
| is_election_results | 3 | — | — | — | — | — |
| not_is_election_results | 3169 | 0.814 / 0.575 | 0.815 / 0.570 | 0.815 / 0.442 | 0.815 / 0.470 | 0.815 / 0.453 |

### Warnings

- model_logistic: does not clearly beat the best baseline (baseline_previous_gap): log-loss gain +0.0064, t=1.70 (needs > 0 and t >= 2.0).

