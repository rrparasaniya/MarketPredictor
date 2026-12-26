## Range: sensex (morning run)

Out-of-sample 2014-01-20 to 2026-12-24: 3173 sessions, 26 walk-forward folds. Widths are average band width in % of price; nominal coverage is the band level.

### open  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.650 | 0.941 | 0.59 | 1.57 | 0.825 | 0.18 |
| baseline_vix_normal | 3173 | 0.959 | 0.994 | 2.08 | 4.09 | 1.303 | 0.25 |
| baseline_vix_empirical | 3173 | 0.635 | 0.931 | 0.62 | 1.66 | 0.963 | 0.20 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.606 / 0.952 | 0.930 / 0.999 |
| vix_normal | 1935 | 0.669 / 0.966 | 0.947 / 0.992 |
| vix_high | 527 | 0.639 / 0.939 | 0.935 / 0.994 |
| is_expiry | 300 | 0.643 / 0.960 | 0.947 / 0.990 |
| not_is_expiry | 2873 | 0.651 / 0.959 | 0.941 / 0.994 |
| is_monthly_expiry | 155 | 0.723 / 0.981 | 0.968 / 0.994 |
| not_is_monthly_expiry | 3018 | 0.646 / 0.958 | 0.940 / 0.994 |
| is_rbi_policy | 25 | 0.840 / 1.000 | 1.000 / 1.000 |
| not_is_rbi_policy | 959 | 0.651 / 0.947 | 0.943 / 0.993 |
| not_is_union_budget | 3159 | 0.650 / 0.959 | 0.941 / 0.994 |
| not_is_election_results | 3170 | 0.650 / 0.959 | 0.942 / 0.994 |

### high  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.673 | 0.945 | 0.97 | 2.30 | 1.134 | 0.28 |
| baseline_vix_normal | 3173 | 0.793 | 0.981 | 2.08 | 4.09 | 1.777 | 0.54 |
| baseline_vix_empirical | 3173 | 0.673 | 0.947 | 1.02 | 2.44 | 1.238 | 0.32 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.641 / 0.795 | 0.955 / 0.985 |
| vix_normal | 1935 | 0.683 / 0.805 | 0.943 / 0.981 |
| vix_high | 527 | 0.677 / 0.748 | 0.935 / 0.975 |
| is_expiry | 300 | 0.620 / 0.740 | 0.917 / 0.960 |
| not_is_expiry | 2873 | 0.678 / 0.798 | 0.947 / 0.983 |
| is_monthly_expiry | 155 | 0.626 / 0.755 | 0.935 / 0.974 |
| not_is_monthly_expiry | 3018 | 0.675 / 0.795 | 0.945 / 0.981 |
| is_rbi_policy | 25 | 0.840 / 0.800 | 0.960 / 0.960 |
| not_is_rbi_policy | 959 | 0.633 / 0.797 | 0.941 / 0.977 |
| not_is_union_budget | 3159 | 0.674 / 0.794 | 0.945 / 0.981 |
| not_is_election_results | 3170 | 0.674 / 0.793 | 0.945 / 0.981 |

### low  (shown: ML model)

| source | n | cov68 | cov95 | width68% | width95% | pinball×1e3 | med abs err% |
|---|---|---|---|---|---|---|---|
| model | 3173 | 0.677 | 0.946 | 1.16 | 2.62 | 1.361 | 0.36 |
| baseline_vix_normal | 3173 | 0.807 | 0.968 | 2.08 | 4.09 | 1.835 | 0.45 |
| baseline_vix_empirical | 3173 | 0.663 | 0.946 | 1.21 | 2.73 | 1.472 | 0.38 |

Coverage by subset (model / VIX baseline):

| subset | n | cov68 | cov95 |
|---|---|---|---|
| vix_low | 711 | 0.660 / 0.807 | 0.947 / 0.976 |
| vix_normal | 1935 | 0.678 / 0.804 | 0.945 / 0.965 |
| vix_high | 527 | 0.696 / 0.820 | 0.949 / 0.964 |
| is_expiry | 300 | 0.630 / 0.783 | 0.923 / 0.963 |
| not_is_expiry | 2873 | 0.682 / 0.810 | 0.948 / 0.968 |
| is_monthly_expiry | 155 | 0.658 / 0.781 | 0.948 / 0.961 |
| not_is_monthly_expiry | 3018 | 0.678 / 0.809 | 0.946 / 0.968 |
| is_rbi_policy | 25 | 0.840 / 0.880 | 1.000 / 0.960 |
| not_is_rbi_policy | 959 | 0.681 / 0.801 | 0.956 / 0.974 |
| not_is_union_budget | 3159 | 0.678 / 0.808 | 0.947 / 0.968 |
| not_is_election_results | 3170 | 0.677 / 0.808 | 0.946 / 0.968 |

