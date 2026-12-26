## Range: nifty (evening run)

Out-of-sample 2014-01-29 to 2026-12-24: 3168 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3168 | 0.669 | 0.946 | 0.79 | 1.95 | 1.018 | 0.24 |
| baseline_vix_normal | 3168 | 0.955 | 0.993 | 2.08 | 4.10 | 1.330 | 0.27 |
| baseline_vix_empirical | 3168 | 0.662 | 0.945 | 0.75 | 1.92 | 1.031 | 0.23 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 712 | 0.667 / 0.956 | 0.955 / 0.999 |
| vix_normal | 1928 | 0.685 / 0.960 | 0.948 / 0.993 |
| vix_high | 528 | 0.612 / 0.932 | 0.926 / 0.985 |
| is_expiry | 472 | 0.674 / 0.964 | 0.962 / 0.992 |
| not_is_expiry | 2696 | 0.668 / 0.953 | 0.943 / 0.993 |
| is_monthly_expiry | 155 | 0.735 / 0.974 | 0.987 / 0.994 |
| not_is_monthly_expiry | 3013 | 0.665 / 0.954 | 0.944 / 0.993 |
| is_rbi_policy | 25 | 0.920 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 961 | 0.712 / 0.950 | 0.951 / 0.995 |
| not_is_union_budget | 3153 | 0.669 / 0.955 | 0.946 / 0.993 |
| not_is_election_results | 3165 | 0.670 / 0.955 | 0.946 / 0.993 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3168 | 0.683 | 0.951 | 1.05 | 2.53 | 1.238 | 0.31 |
| baseline_vix_normal | 3168 | 0.800 | 0.982 | 2.08 | 4.10 | 1.756 | 0.53 |
| baseline_vix_empirical | 3168 | 0.684 | 0.951 | 1.06 | 2.52 | 1.247 | 0.31 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 712 | 0.684 / 0.809 | 0.955 / 0.986 |
| vix_normal | 1928 | 0.689 / 0.809 | 0.953 / 0.983 |
| vix_high | 528 | 0.663 / 0.754 | 0.941 / 0.975 |
| is_expiry | 472 | 0.665 / 0.818 | 0.962 / 0.987 |
| not_is_expiry | 2696 | 0.687 / 0.797 | 0.950 / 0.981 |
| is_monthly_expiry | 155 | 0.658 / 0.819 | 0.968 / 0.987 |
| not_is_monthly_expiry | 3013 | 0.685 / 0.799 | 0.951 / 0.982 |
| is_rbi_policy | 25 | 0.760 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 961 | 0.669 / 0.797 | 0.955 / 0.980 |
| not_is_union_budget | 3153 | 0.685 / 0.802 | 0.952 / 0.983 |
| not_is_election_results | 3165 | 0.684 / 0.800 | 0.952 / 0.983 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3168 | 0.684 | 0.948 | 1.31 | 2.83 | 1.469 | 0.38 |
| baseline_vix_normal | 3168 | 0.802 | 0.965 | 2.08 | 4.10 | 1.849 | 0.45 |
| baseline_vix_empirical | 3168 | 0.665 | 0.947 | 1.25 | 2.83 | 1.481 | 0.39 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 712 | 0.691 / 0.812 | 0.961 / 0.976 |
| vix_normal | 1928 | 0.686 / 0.795 | 0.943 / 0.961 |
| vix_high | 528 | 0.669 / 0.816 | 0.949 / 0.962 |
| is_expiry | 472 | 0.718 / 0.790 | 0.958 / 0.968 |
| not_is_expiry | 2696 | 0.678 / 0.805 | 0.947 / 0.964 |
| is_monthly_expiry | 155 | 0.703 / 0.774 | 0.935 / 0.955 |
| not_is_monthly_expiry | 3013 | 0.683 / 0.804 | 0.949 / 0.965 |
| is_rbi_policy | 25 | 0.880 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 961 | 0.701 / 0.800 | 0.957 / 0.973 |
| not_is_union_budget | 3153 | 0.685 / 0.804 | 0.949 / 0.965 |
| not_is_election_results | 3165 | 0.684 / 0.803 | 0.948 / 0.965 |

