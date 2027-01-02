## Range: sensex (evening run)

Out-of-sample 2014-01-20 to 2027-01-01: 3178 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3178 | 0.658 | 0.946 | 0.67 | 1.79 | 0.943 | 0.21 |
| baseline_vix_normal | 3178 | 0.959 | 0.994 | 2.08 | 4.09 | 1.302 | 0.25 |
| baseline_vix_empirical | 3178 | 0.636 | 0.931 | 0.62 | 1.66 | 0.962 | 0.20 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 713 | 0.651 / 0.952 | 0.952 / 0.999 |
| vix_normal | 1938 | 0.674 / 0.966 | 0.946 / 0.992 |
| vix_high | 527 | 0.607 / 0.939 | 0.935 / 0.994 |
| is_expiry | 301 | 0.654 / 0.960 | 0.953 / 0.990 |
| not_is_expiry | 2877 | 0.658 / 0.959 | 0.945 / 0.994 |
| is_monthly_expiry | 156 | 0.705 / 0.981 | 0.962 / 0.994 |
| not_is_monthly_expiry | 3022 | 0.656 / 0.958 | 0.945 / 0.994 |
| is_rbi_policy | 25 | 0.880 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 959 | 0.690 / 0.947 | 0.946 / 0.993 |
| not_is_union_budget | 3163 | 0.658 / 0.959 | 0.946 / 0.994 |
| not_is_election_results | 3174 | 0.658 / 0.959 | 0.946 / 0.994 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3178 | 0.671 | 0.950 | 1.02 | 2.51 | 1.231 | 0.32 |
| baseline_vix_normal | 3178 | 0.793 | 0.981 | 2.08 | 4.09 | 1.776 | 0.54 |
| baseline_vix_empirical | 3178 | 0.674 | 0.947 | 1.02 | 2.43 | 1.237 | 0.32 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 713 | 0.668 / 0.795 | 0.954 / 0.985 |
| vix_normal | 1938 | 0.682 / 0.804 | 0.951 / 0.981 |
| vix_high | 527 | 0.638 / 0.750 | 0.941 / 0.975 |
| is_expiry | 301 | 0.631 / 0.738 | 0.927 / 0.960 |
| not_is_expiry | 2877 | 0.675 / 0.799 | 0.953 / 0.983 |
| is_monthly_expiry | 156 | 0.641 / 0.750 | 0.942 / 0.974 |
| not_is_monthly_expiry | 3022 | 0.673 / 0.795 | 0.951 / 0.981 |
| is_rbi_policy | 25 | 0.760 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 959 | 0.659 / 0.797 | 0.949 / 0.977 |
| not_is_union_budget | 3163 | 0.672 / 0.794 | 0.951 / 0.981 |
| not_is_election_results | 3174 | 0.672 / 0.793 | 0.951 / 0.981 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3178 | 0.684 | 0.945 | 1.28 | 2.74 | 1.460 | 0.39 |
| baseline_vix_normal | 3178 | 0.807 | 0.968 | 2.08 | 4.09 | 1.835 | 0.45 |
| baseline_vix_empirical | 3178 | 0.664 | 0.946 | 1.21 | 2.73 | 1.471 | 0.38 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 713 | 0.680 / 0.806 | 0.954 / 0.976 |
| vix_normal | 1938 | 0.688 / 0.804 | 0.943 / 0.965 |
| vix_high | 527 | 0.674 / 0.820 | 0.937 / 0.964 |
| is_expiry | 301 | 0.664 / 0.784 | 0.927 / 0.963 |
| not_is_expiry | 2877 | 0.686 / 0.810 | 0.946 / 0.968 |
| is_monthly_expiry | 156 | 0.686 / 0.782 | 0.923 / 0.962 |
| not_is_monthly_expiry | 3022 | 0.684 / 0.808 | 0.946 / 0.968 |
| is_rbi_policy | 25 | 0.920 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 959 | 0.704 / 0.801 | 0.957 / 0.974 |
| not_is_union_budget | 3163 | 0.685 / 0.808 | 0.945 / 0.968 |
| not_is_election_results | 3174 | 0.684 / 0.807 | 0.945 / 0.968 |

