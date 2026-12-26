## Range: nifty (morning run)

Out-of-sample 2014-01-29 to 2026-12-24: 3168 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3168 | 0.668 | 0.946 | 0.67 | 1.74 | 0.881 | 0.20 |
| baseline_vix_normal | 3168 | 0.955 | 0.993 | 2.08 | 4.10 | 1.330 | 0.27 |
| baseline_vix_empirical | 3168 | 0.662 | 0.945 | 0.75 | 1.92 | 1.031 | 0.23 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.650 / 0.956 | 0.934 / 0.999 |
| vix_normal | 1929 | 0.681 / 0.960 | 0.953 / 0.993 |
| vix_high | 528 | 0.644 / 0.932 | 0.936 / 0.985 |
| is_expiry | 472 | 0.718 / 0.964 | 0.960 / 0.992 |
| not_is_expiry | 2696 | 0.659 / 0.953 | 0.943 / 0.993 |
| is_monthly_expiry | 155 | 0.806 / 0.974 | 0.987 / 0.994 |
| not_is_monthly_expiry | 3013 | 0.660 / 0.954 | 0.944 / 0.993 |
| is_rbi_policy | 25 | 0.920 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 961 | 0.693 / 0.950 | 0.951 / 0.995 |
| not_is_union_budget | 3153 | 0.668 / 0.955 | 0.946 / 0.993 |
| not_is_election_results | 3165 | 0.668 / 0.955 | 0.946 / 0.993 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3168 | 0.673 | 0.949 | 0.99 | 2.33 | 1.144 | 0.29 |
| baseline_vix_normal | 3168 | 0.800 | 0.982 | 2.08 | 4.10 | 1.756 | 0.53 |
| baseline_vix_empirical | 3168 | 0.685 | 0.951 | 1.06 | 2.52 | 1.247 | 0.31 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.655 / 0.809 | 0.949 / 0.986 |
| vix_normal | 1929 | 0.680 / 0.809 | 0.951 / 0.983 |
| vix_high | 528 | 0.672 / 0.754 | 0.945 / 0.975 |
| is_expiry | 472 | 0.655 / 0.818 | 0.960 / 0.987 |
| not_is_expiry | 2696 | 0.676 / 0.797 | 0.948 / 0.981 |
| is_monthly_expiry | 155 | 0.665 / 0.819 | 0.961 / 0.987 |
| not_is_monthly_expiry | 3013 | 0.673 / 0.799 | 0.949 / 0.982 |
| is_rbi_policy | 25 | 0.800 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 961 | 0.651 / 0.797 | 0.947 / 0.980 |
| not_is_union_budget | 3153 | 0.674 / 0.802 | 0.950 / 0.983 |
| not_is_election_results | 3165 | 0.674 / 0.800 | 0.950 / 0.983 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3168 | 0.680 | 0.947 | 1.19 | 2.72 | 1.371 | 0.35 |
| baseline_vix_normal | 3168 | 0.802 | 0.965 | 2.08 | 4.10 | 1.849 | 0.45 |
| baseline_vix_empirical | 3168 | 0.665 | 0.946 | 1.25 | 2.83 | 1.480 | 0.39 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.671 / 0.813 | 0.947 / 0.976 |
| vix_normal | 1929 | 0.685 / 0.795 | 0.947 / 0.961 |
| vix_high | 528 | 0.676 / 0.816 | 0.951 / 0.962 |
| is_expiry | 472 | 0.714 / 0.790 | 0.958 / 0.968 |
| not_is_expiry | 2696 | 0.674 / 0.805 | 0.945 / 0.964 |
| is_monthly_expiry | 155 | 0.710 / 0.774 | 0.955 / 0.955 |
| not_is_monthly_expiry | 3013 | 0.679 / 0.804 | 0.947 / 0.965 |
| is_rbi_policy | 25 | 0.880 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 961 | 0.693 / 0.800 | 0.955 / 0.973 |
| not_is_union_budget | 3153 | 0.682 / 0.804 | 0.948 / 0.965 |
| not_is_election_results | 3165 | 0.681 / 0.803 | 0.948 / 0.965 |

