# CHESS: LCS Workflow

**Workflow selector:** `config.workflow = 3` (Life Cycle Simulation, with Coastal Structure Reliability, CSR).
**Main functions:** `chess_lcs.m` (sampling), `chess_csr.m` (responses and reliability), `chess_csr_dpa.m` (damage progression).

## What question LCS answers

[[CHESS PROS]] asks *"what response level has a given annual chance of being exceeded?"* and treats the structure as unchanging. LCS asks *"how does this structure perform over its service life?"* It simulates many possible futures, **life cycles** of `mcs_nYears` years each, built from storms drawn at their natural rates. Each storm is run through the structure response equations, and the results are summarised across life cycles:

- Response per storm and per year (e.g. the expected yearly maximum overtopping).
- **Reliability and probability of failure** of rubble mound armor (CSR Peaks).
- **Damage progression**: how armor damage `S` accumulates storm by storm, with optional repair (CSR DPA).

The spread across life cycles is the aleatory variability: which storms arrive, when and in what order.

**No forcing uncertainty.** LCS applies no forcing uncertainty to its life cycles: there is no LCS uncertainty scheme yet. In the boundary-condition pipeline ([Boundary conditions](Model-Architecture#boundary-conditions-step-3)) the LCS branch of the uncertainty step is a placeholder hook that returns the life cycles untouched; the life cycles are built by `chess_lcs.m` (build step) and adjusted (tides, sea level rise, depth limitation) by the adjustment step.

## Building a life cycle

For each life cycle and each simulated year:

1. **Storm count.** A Poisson draw with the storm type's annual rate λ: XC `Nstm_XC / Nyrs_XC` (record length); TC `prob_mass.TC_SRR(end)` (CHS storm recurrence rate).
2. **Which storms.**
   - **TC:** an intensity bin is drawn from the bin rates (`TC_SRR(1:3)`), then a storm from that bin, weighted by its discrete storm weight (`TC_Freq`).
   - **XC:** storms are drawn from the record, and (with `use_peaks = 1`) their peak values (SWL, Hm0, Tp, direction) are **resampled from a Gaussian copula** fitted to the record (kernel marginals, Kendall's τ). This gives new, statistically consistent combinations instead of repeating the record. Each column is scaled so its mean equals the record mean, and any sampled storm with `Hm0` below 0.1 m is drawn again from the copula (same scale factors) until none remains, so the sampler holds no near-zero wave heights; the run stops with `copula_sampler:copulaResampleLimit` if rows are still below 0.1 m after 100 redraw rounds.
3. **CC** combines the TC and XC life cycles.
4. **`use_peaks = 0` (Timeseries only).** No Peaks life cycles are built or stored: XC sampling draws the storm IDs only (no copula) and TC sampling is unchanged. The sampling seed then holds no `xc_peaks`. With `use_peaks = 1` the Peaks life cycles are built as described above.
5. **Timeseries life cycles** use each sampled storm's full hydrograph from the storm database. **WLP/WHP** life cycles hold the same sampled storms with their WLP/WHP values (for XC they are copies of the copula values).

Each life cycle is a matrix with one row per storm (Peaks) or per hourly time step (Timeseries). Storm hydrographs are not strided to hourly when the life cycles are created (`timeseries_lc_creation`): the CHS formatter already interpolates the Timeseries to hourly. Every read and write goes through the named column map `lcs_columns.m`:

| Column | Name | Content |
|---|---|---|
| 1 | `id` | Storm ID |
| 2 | `bin` | Storm type or intensity bin (0 = XC; 1, 2, 3 = TC low, mid, high) |
| 3 | `year` | Simulation year |
| 4 | `order` | Order of the storm in its year |
| 5 | `SWL` | Still water level (tides and sea level rise added by the adjustment step) |
| 6 | `Hm0_toe` | Wave height depth limited at the toe |
| 7 | `Hm0_offshore` | Wave height before depth limitation |
| 8 | `Tp` | Peak wave period |
| 9 | `wDir` | Wave direction |
| 10 | `storm_duration` (Peaks) / `dt` (Timeseries) | Peaks: storm duration, the event length [days]. Timeseries: row time step [days] |
| 11 | `step` | Timeseries only: time step counter within the storm (0 to n−1) |
| 12 | `storm_duration` | Timeseries only: storm duration, the event length [days], one value per storm repeated on every row of that storm |

Peaks matrices have 10 columns (`n_peaks`) and Timeseries matrices 12 (`n_timeseries`). `lcs_columns()` (in `Common/`; or `lcs_columns('Peaks')`) gives `storm_duration` = 10; `lcs_columns('Timeseries')` gives 12; every other index is the same in both. Peaks have no time step: `dt` and `step` exist only in Timeseries life cycles.

The two durations are different quantities. `dt` is the length of one Timeseries row (1 h) and is used only by the overtopping volume and the damage progression. `storm_duration` is the length of the whole event and is used by the Dn50 ANN number of waves and the Peaks reliability. Its value is set when the life cycles are built: `config.storm_duration` for Peaks, and for Timeseries `config.storm_duration` when `compute_storm_duration = 0` (default) or, with `compute_storm_duration = 1`, the SWL-hydrograph duration of the storm's own storm database record, computed once per sampled storm ID so the storm has the same duration in every life cycle ([Storm duration](Rubblemound-Stability-ANN#storm-duration-compute_storm_duration)). When a life cycle is built, columns 6 and 7 both hold the storm database (or copula) wave height; the adjustment step (`adjust_project_forcing.m`) then overwrites column 6 with the depth limited height ([[Model Conventions]]). The Goda pressures and the damaging depth read column 7; every other response, including the CSR damage progression, reads column 6.

### Sampling modes (`lcs_restrict_sampling_rate`, hidden field)

| Mode | Storm counts | Use |
|---|---|---|
| `0`, full Poisson (default) | Each year's count is a Poisson draw, kept as drawn. A life cycle can have **no storms** (reliability 1, no damage) | Captures storm-count variability. Needs enough life cycles to converge |
| `1`, rate matched (ERDC/CHL TR-20-5) | Yearly counts are redrawn until the life-cycle total is within λ·N ± 1 | The previous behaviour. Percentiles exclude storm-count variability, and a notice says so |

### Convergence check (mode 0)

Before sampling, `lcs_convergence_check.m` computes how many life cycles a full Poisson run needs for stable storm-count statistics: the mean rate and the Poisson(λ·N) percentiles in `project_CLs`, within `lcs_convergence_tol` (default 5%) at `lcs_convergence_confidence` (default 95%). When `mcs_nLC` is lower, the library asks to proceed or cancel (`lcs_convergence_prompt`); the GUI shows its own dialog. Mode 1 runs no check.

### Reproducibility and reuse

Every run saves `<db>_LCS_sampling_seed.mat`: the effective sampling mode, the sampled storm IDs per life cycle (including empty life cycles) and, with `use_peaks = 1`, the raw XC copula samples. Like every `.mat` CHESS writes, the seed, project forcing and responses files are `-v7.3` (HDF5), so large LCS runs are not limited to 2 GB per variable ([File format](Model-Outputs#file-format--v73)).

- **Hotstart.** A rerun that changes only geometry, adjustments, `storm_duration` or `compute_storm_duration` keeps the same life cycles and rebuilds their forcing columns ([[Hotstart Levels]]). A cached forcing in the older 11-column Timeseries layout is not reused: it is rebuilt.
- **Multi-line stage 2.** A stage 2 samples nothing: it uses the life cycles of its stage 1 LCS run, with the waves transmitted over stage 1, so both stages see the same storms in the same years. No convergence check runs, and `mcs_nYears`, `mcs_nLC`, the sampling mode, `storm_duration`, `compute_storm_duration` and the tide settings are taken from the stage 1 run ([Multi-line transects](Model-Conventions#multi-line-transects)).
- **Reference case.** `load_project_forcing = 1` with `ref_case_name` reuses another alternative's life cycles, so alternatives are compared under the **same storms**. The reference's sampling mode takes priority.

## Responses

Each storm of each life cycle goes through `compute_structure_response.m` with the same equations as PROS ([[PSE Hydraulic Responses]]). Durations come from the life-cycle columns (days, converted to seconds), never from `config.storm_duration` directly: the event length from `storm_duration` (column 10 for Peaks, 12 for Timeseries) and the row time step from `dt` (column 10, Timeseries only). Overtopping volumes `Q_vol` / `Q_vol_wave_ot` are computed for Timeseries life cycles only: running totals of `q*dt` that restart at 0 at the first row of each storm (`step == 0`). The Peaks call runs with `compute_q_vol = 0`, so Peaks life cycles get `q` but no volume. A storm's volume is its last value, which the maximum reports. The CSR Peaks number of waves uses the `storm_duration` column.

Rubble mound stone sizes `Dn50` / `Dn50_Lee` come from the component-stability ANN, as in PROS and DET ([[Rubblemound Stability ANN]]). Their number of waves is `storm_duration / Tm`, from the `storm_duration` column (Peaks 10, Timeseries 12), not the time step `dt`. The ANN only sizes stone; the reliability and damage progression below are unchanged.

**Yearly curves** (`compute_lcs_yearly_curve.m`): for each simulated year, the maximum response of every storm in that year across all life cycles gives the mean and the `project_CLs` percentiles (one curve per percentile). Years without storms have no value.

## CSR: reliability (Peaks, rubble mound)

`chess_csr_peaks.m`, for `struc_type = 3`. For each storm, two limit states compare the resistance of the existing armor (from `seaside_mass` / `leeside_mass` and the design damage levels) with the storm load:

- **Seaside** (Melby and Kobayashi 2011, momentum flux): `G_ss = R_ss − F_ss`.
- **Leeside** (Van Gent and Pozueta 2004; Melby 2009): `G_ls = R_ls − F_ls`, using z1% and u1%. They come from [[Wave Runup Exceedance z1p]] and [[Crest Velocity Exceedance u1p]] with the **seaward** slope (the leeside slope enters only the slope factor `a_ls`), the same functions as the damage progression and the Dn50 validity rules.
- **Overall:** `G = min(G_ss, G_ls)`.

The seaside load uses the number of waves of the whole storm, `Nz = storm_duration / Tm`, from the life-cycle `storm_duration` column (column 10, the event length).

With a dry toe (`h = SWL − toe_elevation ≤ 0`) `G_ss` and `G_ls` are NaN: no wave attack is not a failure, and the storm still counts in the life cycle. A storm fails when `G < 0`. The reliability of a life cycle is the fraction of its storms that do not fail; a life cycle without storms has reliability 1. `Reliab_Summary` and `PF_Summary` (PF = 1 − reliability) report the mean, the `project_CLs` percentiles and the standard deviation across life cycles, for overall, seaside and leeside.

## CSR: damage progression (Timeseries, rubble mound)

`chess_csr_dpa.m` runs only when `csr_call_dpa = 1` (default `0`), for the `storm_sampling` storm type; its results go in `Resp.Timeseries.Default.<storm type>.S`. It follows the armor damage number `S` through each life cycle, time step by time step, for the existing stone size. Each step adds `Nz = dt / Tm` waves, with `dt` the row time step (column 10 of the Timeseries life cycle), not the storm duration. Damage accumulates storm after storm. With repairs on, the structure is repaired at the end of the storm in which `S` exceeds the repair limit: `csr_apply_structure_repair = 1` repairs at the service limit (`seaside_design_S`, `leeside_design_S`), `2` at the ultimate limit (`seaside_S_uls`, `leeside_S_uls`), `3` at either. Reliability is the share of life cycles without a repair (repairs on) or that never reach the ultimate limit (repairs off). A row without wave attack adds no damage and `S` keeps the value of the previous row: seaside for `Hm0_toe ≤ 0.1 m`, NaN or a dry toe; leeside for a dry toe (the previous `S` and `u1%` are kept) or when the run-up does not reach the crest. Life cycles without storms keep their initial damage. The final-damage statistics, the repair statistics and the yearly curves use the `project_CLs` percentiles: the `stats` table has one row per percentile, `Repairs_Stats` has the columns `Total_<Side>_Repairs`, `Mean_<Side>_Repairs` and `<Side>_Repair_<p>_Percentile` (`<Side>` = `Seaside` or `Leeside`, a `.` in `<p>` written `p`), and `SPcurves` / `LSPcurves` hold one column per percentile. Equations: [[Seaside Armor Damage Progression LCS CSR]] and [[Leeside Armor Damage Progression LCS CSR]].

## Inputs

| Field | Meaning |
|---|---|
| `mcs_nLC` | Number of life cycles |
| `mcs_nYears` | Years per life cycle |
| `storm_sampling` | `XC`, `TC` or `CC` |
| `use_peaks`, `use_timeseries`, `create_wlp`, `create_whp` | Datasets to build life cycles for |
| `csr_call_dpa`, `csr_apply_structure_repair`, `csr_apply_cutoff_correction`, `csr_cutoff_offset` | Damage progression (rubble mound, Timeseries) |
| `seaside_S_uls`, `leeside_S_uls`, `seaside_mass`, `leeside_mass` | Rubble mound limit states and existing armor |
| `load_project_forcing`, `ref_case_name` | Reuse another alternative's life cycles |
| `lcs_restrict_sampling_rate`, `lcs_convergence_*` | Hidden sampling settings |

Details: [[config_reference]].

## Outputs and plots

Files are in `PSE/<struc_id>/<case_name>/LCS/` ([[Model Outputs]]). Plots come from `Visualization/lcs_methods.m`: armor damage, event sampling distribution, annual response distribution, the sampling scheme dashboard (with the convergence panel) and the damage dashboard. The Storm Event Viewer and Response Table show one life cycle: a chosen simulation year with one colour per storm, or all years, plus a peaks view with one marker per storm ([[Visualization]]). See [[Visualization]] for each plot with an example.

## References

- Gonzalez, V. M., et al. 2020. *Alabama Barrier Island Restoration Assessment life-cycle structure response modeling.* ERDC/CHL TR-20-5. Vicksburg, MS: U.S. Army Engineer Research and Development Center.
- Melby, J. A., and N. K. Kobayashi. 2011. "Stone Armor Damage Initiation and Progression." *Journal of Coastal Research* 27(1): 110–119 (as listed in `chess_csr_dpa.m`).
- Van Gent and Pozueta (2004); Melby (2009): leeside limit state, cited in-code in `chess_csr_peaks.m` without full titles. See [[Van Gent Leeside Armor Stone Stability Dn50]] (the design equation, no longer used for Dn50).
