## Range: nifty (morning run)

Out-of-sample 2014-01-29 to 2026-12-04: 3154 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3154 | 0.668 | 0.945 | 0.67 | 1.74 | 0.882 | 0.20 |
| baseline_vix_normal | 3154 | 0.954 | 0.993 | 2.08 | 4.10 | 1.332 | 0.27 |
| baseline_vix_empirical | 3154 | 0.661 | 0.945 | 0.75 | 1.92 | 1.033 | 0.23 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.650 / 0.956 | 0.934 / 0.999 |
| vix_normal | 1915 | 0.681 / 0.960 | 0.952 / 0.993 |
| vix_high | 528 | 0.644 / 0.932 | 0.936 / 0.985 |
| is_expiry | 469 | 0.719 / 0.964 | 0.959 / 0.991 |
| not_is_expiry | 2685 | 0.659 / 0.953 | 0.943 / 0.993 |
| is_monthly_expiry | 155 | 0.806 / 0.974 | 0.987 / 0.994 |
| not_is_monthly_expiry | 2999 | 0.661 / 0.953 | 0.943 / 0.993 |
| is_rbi_policy | 25 | 0.920 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 961 | 0.693 / 0.950 | 0.951 / 0.995 |
| not_is_union_budget | 3139 | 0.668 / 0.955 | 0.946 / 0.993 |
| not_is_election_results | 3151 | 0.669 / 0.954 | 0.946 / 0.993 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3154 | 0.673 | 0.949 | 0.99 | 2.33 | 1.145 | 0.29 |
| baseline_vix_normal | 3154 | 0.799 | 0.982 | 2.08 | 4.10 | 1.759 | 0.53 |
| baseline_vix_empirical | 3154 | 0.685 | 0.951 | 1.06 | 2.52 | 1.249 | 0.31 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.655 / 0.809 | 0.949 / 0.986 |
| vix_normal | 1915 | 0.680 / 0.808 | 0.950 / 0.983 |
| vix_high | 528 | 0.672 / 0.754 | 0.945 / 0.975 |
| is_expiry | 469 | 0.655 / 0.817 | 0.959 / 0.987 |
| not_is_expiry | 2685 | 0.676 / 0.796 | 0.947 / 0.981 |
| is_monthly_expiry | 155 | 0.665 / 0.819 | 0.961 / 0.987 |
| not_is_monthly_expiry | 2999 | 0.674 / 0.798 | 0.949 / 0.982 |
| is_rbi_policy | 25 | 0.800 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 961 | 0.651 / 0.797 | 0.947 / 0.980 |
| not_is_union_budget | 3139 | 0.674 / 0.801 | 0.950 / 0.982 |
| not_is_election_results | 3151 | 0.674 / 0.799 | 0.950 / 0.983 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3154 | 0.680 | 0.947 | 1.19 | 2.72 | 1.372 | 0.35 |
| baseline_vix_normal | 3154 | 0.803 | 0.964 | 2.08 | 4.10 | 1.850 | 0.45 |
| baseline_vix_empirical | 3154 | 0.664 | 0.946 | 1.25 | 2.83 | 1.483 | 0.39 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.671 / 0.813 | 0.947 / 0.976 |
| vix_normal | 1915 | 0.685 / 0.795 | 0.946 / 0.961 |
| vix_high | 528 | 0.676 / 0.816 | 0.951 / 0.962 |
| is_expiry | 469 | 0.714 / 0.791 | 0.957 / 0.968 |
| not_is_expiry | 2685 | 0.674 / 0.805 | 0.945 / 0.964 |
| is_monthly_expiry | 155 | 0.710 / 0.774 | 0.955 / 0.955 |
| not_is_monthly_expiry | 2999 | 0.679 / 0.804 | 0.947 / 0.965 |
| is_rbi_policy | 25 | 0.880 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 961 | 0.693 / 0.800 | 0.955 / 0.973 |
| not_is_union_budget | 3139 | 0.682 / 0.804 | 0.947 / 0.965 |
| not_is_election_results | 3151 | 0.680 / 0.803 | 0.947 / 0.965 |

