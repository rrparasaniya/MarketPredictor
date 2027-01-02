## Range: nifty (evening run)

Out-of-sample 2014-01-29 to 2027-01-01: 3173 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.669 | 0.946 | 0.79 | 1.95 | 1.017 | 0.24 |
| baseline_vix_normal | 3173 | 0.955 | 0.993 | 2.08 | 4.09 | 1.329 | 0.27 |
| baseline_vix_empirical | 3173 | 0.662 | 0.945 | 0.75 | 1.92 | 1.030 | 0.23 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 714 | 0.668 / 0.957 | 0.955 / 0.999 |
| vix_normal | 1931 | 0.685 / 0.960 | 0.948 / 0.993 |
| vix_high | 528 | 0.612 / 0.932 | 0.926 / 0.985 |
| is_expiry | 473 | 0.674 / 0.964 | 0.962 / 0.992 |
| not_is_expiry | 2700 | 0.668 / 0.953 | 0.943 / 0.993 |
| is_monthly_expiry | 156 | 0.737 / 0.974 | 0.987 / 0.994 |
| not_is_monthly_expiry | 3017 | 0.666 / 0.954 | 0.944 / 0.993 |
| is_rbi_policy | 25 | 0.920 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 961 | 0.712 / 0.950 | 0.951 / 0.995 |
| not_is_union_budget | 3157 | 0.669 / 0.955 | 0.946 / 0.993 |
| not_is_election_results | 3169 | 0.670 / 0.955 | 0.946 / 0.993 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.684 | 0.951 | 1.05 | 2.53 | 1.238 | 0.31 |
| baseline_vix_normal | 3173 | 0.800 | 0.982 | 2.08 | 4.09 | 1.756 | 0.53 |
| baseline_vix_empirical | 3173 | 0.685 | 0.951 | 1.06 | 2.52 | 1.246 | 0.31 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 714 | 0.685 / 0.810 | 0.955 / 0.986 |
| vix_normal | 1931 | 0.689 / 0.808 | 0.953 / 0.983 |
| vix_high | 528 | 0.663 / 0.754 | 0.941 / 0.975 |
| is_expiry | 473 | 0.666 / 0.818 | 0.962 / 0.987 |
| not_is_expiry | 2700 | 0.687 / 0.796 | 0.950 / 0.981 |
| is_monthly_expiry | 156 | 0.660 / 0.821 | 0.968 / 0.987 |
| not_is_monthly_expiry | 3017 | 0.685 / 0.798 | 0.951 / 0.982 |
| is_rbi_policy | 25 | 0.760 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 961 | 0.669 / 0.797 | 0.955 / 0.980 |
| not_is_union_budget | 3157 | 0.685 / 0.801 | 0.952 / 0.983 |
| not_is_election_results | 3169 | 0.684 / 0.800 | 0.952 / 0.983 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.685 | 0.948 | 1.31 | 2.83 | 1.468 | 0.38 |
| baseline_vix_normal | 3173 | 0.802 | 0.965 | 2.08 | 4.09 | 1.848 | 0.45 |
| baseline_vix_empirical | 3173 | 0.665 | 0.947 | 1.25 | 2.83 | 1.480 | 0.39 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 714 | 0.690 / 0.811 | 0.961 / 0.976 |
| vix_normal | 1931 | 0.687 / 0.795 | 0.944 / 0.961 |
| vix_high | 528 | 0.669 / 0.816 | 0.949 / 0.962 |
| is_expiry | 473 | 0.717 / 0.789 | 0.958 / 0.968 |
| not_is_expiry | 2700 | 0.679 / 0.804 | 0.947 / 0.964 |
| is_monthly_expiry | 156 | 0.699 / 0.769 | 0.936 / 0.955 |
| not_is_monthly_expiry | 3017 | 0.684 / 0.804 | 0.949 / 0.965 |
| is_rbi_policy | 25 | 0.880 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 961 | 0.701 / 0.800 | 0.957 / 0.973 |
| not_is_union_budget | 3157 | 0.685 / 0.803 | 0.949 / 0.965 |
| not_is_election_results | 3169 | 0.684 / 0.802 | 0.949 / 0.965 |

