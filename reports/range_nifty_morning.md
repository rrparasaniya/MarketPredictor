## Range: nifty (morning run)

Out-of-sample 2014-01-29 to 2027-01-01: 3173 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.668 | 0.946 | 0.67 | 1.74 | 0.880 | 0.20 |
| baseline_vix_normal | 3173 | 0.955 | 0.993 | 2.08 | 4.09 | 1.329 | 0.27 |
| baseline_vix_empirical | 3173 | 0.662 | 0.945 | 0.75 | 1.92 | 1.030 | 0.23 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 713 | 0.651 / 0.957 | 0.934 / 0.999 |
| vix_normal | 1932 | 0.681 / 0.960 | 0.953 / 0.993 |
| vix_high | 528 | 0.644 / 0.932 | 0.936 / 0.985 |
| is_expiry | 473 | 0.719 / 0.964 | 0.960 / 0.992 |
| not_is_expiry | 2700 | 0.659 / 0.953 | 0.943 / 0.993 |
| is_monthly_expiry | 156 | 0.808 / 0.974 | 0.987 / 0.994 |
| not_is_monthly_expiry | 3017 | 0.661 / 0.954 | 0.944 / 0.993 |
| is_rbi_policy | 25 | 0.920 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 961 | 0.693 / 0.950 | 0.951 / 0.995 |
| not_is_union_budget | 3157 | 0.668 / 0.955 | 0.946 / 0.993 |
| not_is_election_results | 3169 | 0.669 / 0.955 | 0.946 / 0.993 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.673 | 0.950 | 0.99 | 2.33 | 1.143 | 0.29 |
| baseline_vix_normal | 3173 | 0.800 | 0.982 | 2.08 | 4.09 | 1.756 | 0.53 |
| baseline_vix_empirical | 3173 | 0.685 | 0.951 | 1.06 | 2.52 | 1.246 | 0.31 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 713 | 0.656 / 0.809 | 0.950 / 0.986 |
| vix_normal | 1932 | 0.679 / 0.808 | 0.951 / 0.983 |
| vix_high | 528 | 0.672 / 0.754 | 0.945 / 0.975 |
| is_expiry | 473 | 0.655 / 0.818 | 0.960 / 0.987 |
| not_is_expiry | 2700 | 0.676 / 0.796 | 0.948 / 0.981 |
| is_monthly_expiry | 156 | 0.667 / 0.821 | 0.962 / 0.987 |
| not_is_monthly_expiry | 3017 | 0.673 / 0.798 | 0.949 / 0.982 |
| is_rbi_policy | 25 | 0.800 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 961 | 0.651 / 0.797 | 0.947 / 0.980 |
| not_is_union_budget | 3157 | 0.674 / 0.801 | 0.950 / 0.983 |
| not_is_election_results | 3169 | 0.673 / 0.800 | 0.950 / 0.983 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.680 | 0.947 | 1.19 | 2.72 | 1.370 | 0.35 |
| baseline_vix_normal | 3173 | 0.802 | 0.965 | 2.08 | 4.09 | 1.848 | 0.45 |
| baseline_vix_empirical | 3173 | 0.665 | 0.946 | 1.25 | 2.83 | 1.480 | 0.39 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 713 | 0.670 / 0.812 | 0.947 / 0.976 |
| vix_normal | 1932 | 0.685 / 0.795 | 0.947 / 0.961 |
| vix_high | 528 | 0.676 / 0.816 | 0.951 / 0.962 |
| is_expiry | 473 | 0.712 / 0.789 | 0.958 / 0.968 |
| not_is_expiry | 2700 | 0.674 / 0.804 | 0.946 / 0.964 |
| is_monthly_expiry | 156 | 0.705 / 0.769 | 0.955 / 0.955 |
| not_is_monthly_expiry | 3017 | 0.679 / 0.804 | 0.947 / 0.965 |
| is_rbi_policy | 25 | 0.880 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 961 | 0.693 / 0.800 | 0.955 / 0.973 |
| not_is_union_budget | 3157 | 0.682 / 0.803 | 0.948 / 0.965 |
| not_is_election_results | 3169 | 0.680 / 0.802 | 0.948 / 0.965 |

