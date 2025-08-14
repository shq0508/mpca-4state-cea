# mpca-4state-cea

R code for a four-state oncology cohort model (PFS → PD1 → PD2 → Death) with cost/QALY decomposition, PSA, and DSA.

## Features
- Deterministic cohort evaluation using per-cycle transition probabilities (p01, p03, p12, p13, p23)
- Cost and QALY breakdown by health state and by events (Prog1, Prog2, Death)
- Half-cycle correction and annual discounting
- PSA (robust sampling) and DSA (one-way, Tornado-ready)
- Plots for traces and cumulative discounted costs/QALYs

## Folder structure
- R/: core functions (cohort_eval_4state, PSA, DSA)
- data/: input CSVs (e.g., four_state_per_cycle_probs.csv)
- scripts/: run_base.R, run_psa.R, run_dsa.R
- output/: figures and result tables
- LICENSE, CITATION.cff

## Quick start
```r
source("R/4state_core.R")
probs_df <- read_trans_probs("data/four_state_per_cycle_probs.csv")

# Base case
res <- cohort_eval_4state(probs_df, cost_par_base, util_par_base,
                          cycle_len_years, disc_cost, disc_qaly, half_cycle_correction, verbose = TRUE)

# PSA
psa_out <- run_PSA(N = 1000, probs_df,
                   cost_par_base, util_par_base,
                   cycle_len_years, disc_cost, disc_qaly, half_cycle_correction,
                   psa_spec = NULL, wtp = 100000)

# DSA
dsa_ranges <- list(c_PFS=c(1200,2000), c_PD1=c(2000,3500), c_PD2=c(800,2000),
                   u_PFS=c(0.70,0.90), u_PD1=c(0.60,0.80), u_PD2=c(0.50,0.70))
dsa_df <- run_DSA(dsa_ranges, probs_df,
                  cost_par_base, util_par_base,
                  cycle_len_years, disc_cost, disc_qaly, half_cycle_correction,
                  wtp = 100000)
