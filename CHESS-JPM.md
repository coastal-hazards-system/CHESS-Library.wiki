# CHESS: JPM (Joint Probability Method) Engine

**Class:** `chess.ExtremeValueAnalysis.JointProbabilityMethod` ([Class Reference](Class-Reference#chessextremevalueanalysisjointprobabilitymethod)), a child of `chess.ExtremeValueAnalysis`.
**Called from:** `chess.Model.Pros.response_based_hazard_curves`, for the TC branch of the PROS workflow (`config.workflow ∈ {1,4}`, `config.storm_sampling` `'TC'` or `'CC'`) — see [[CHESS PROS]] for the workflow context.
**Sibling engine:** [[CHESS PST]] (`chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique`), the Stochastic Simulation Technique (SST) that plays the same hazard-curve-building role for extratropical (XC) storms. This page assumes familiarity with the "two storm populations, two statistical engines" framing already introduced on [[CHESS PROS]].

```matlab
jpm = chess.ExtremeValueAnalysis.JointProbabilityMethod('use_aep', 1, 'confidence_limits', [16 84]);
[hazard, jpm] = jpm.compute_hazard(response, probability_mass, absolute_uncertainty, relative_uncertainty);
x_grid = jpm.exceedance_at_grid((0:0.01:5)');        % AEP of response levels on the fitted curve
```

The settings are properties, given as name-value pairs; the inputs and outputs of `compute_hazard` are on [Class Reference](Class-Reference#chessextremevalueanalysisjointprobabilitymethod).

## What JPM is

Tropical cyclones are comparatively rare at any single site: a hurricane making a damaging, close pass to a given project location may only have happened a handful of times — or never — in the actual historical/hindcast record. That sparsity is exactly what makes SST's resampling approach (build a longer synthetic record by bootstrapping the historical one) impractical for TC. There simply isn't enough historical signal at a point to resample from.

JPM solves this differently. Instead of resampling a short observed record, it works from a large **synthetic storm suite** that spans the plausible TC parameter space directly — track, central pressure deficit, radius of maximum winds, translation speed, heading, and so on — as already constructed upstream by CHS's storm climatology and hydrodynamic modeling. Each synthetic storm in that suite is assigned a **discrete probability-of-occurrence weight** representing its climatological annual rate, rather than being treated as one draw from an observed sequence. The hazard curve is then built by integrating response magnitude against those weights directly, rather than by counting how often a given magnitude was empirically observed.

## Theory: the JPM integral

The published form of the integral JPM implements (Melby et al. 2021, Appendix A/G — see References) is:

```
P(R>r) = ∫∫ P[R(θ)+ε>r | i,θ] f(θ) p(θ) dθ
```

where `θ` is the storm parameter vector (distance to the reference location, central pressure deficit, radius of maximum winds, translation speed, heading direction, and secondary parameters such as Holland B and tide), `f(θ)` is the joint probability density of those parameters, `p(θ)` is the annual rate of storm occurrence, and `ε` is a residual/uncertainty term. Conceptually, `f(θ)p(θ)dθ` says: take a slice of the storm-parameter space, weight it by how likely a storm with those characteristics is to occur *and* by how often storms occur at all, and integrate the response over every such slice.

CHESS implements this as a **discrete** integral rather than a continuous one: the synthetic storm suite already samples the parameter space at a finite set of points, so each synthetic storm stands in for one slice `dθ` of that space, carrying its own precomputed weight instead of a density function to be integrated analytically. "Synthetic storm suite weighted by climatological annual rate" means exactly this — each storm is not a historical event being counted, but a representative point in parameter space whose associated weight already encodes how often storms with roughly those characteristics occur per year.

## Algorithm walkthrough

### The discrete summation

`compute_hazard` receives a response population and a matching per-storm (or per-storm-replicate) probability weight, removes values that are NaN, Inf or `<= 0` (and the `flag_value`, if set), and builds the exceedance curve as a direct discrete summation — no bootstrap, no Monte Carlo resampling at this stage:

```matlab
pass_indx = ~isnan(Resp) & Resp>0;
Resp = Resp(pass_indx,1); ProbMass = ProbMass(pass_indx,1);
[y, I] = sort(Resp, 'descend');            % sort response high to low
x = cumsum(ProbMass(I,1));                 % x = P(R>r): cumulative discrete storm weight
```

If nothing is left after the removal, the call stops with `chess:ExtremeValueAnalysis:JointProbabilityMethod:emptyResponseData`.

On the Great Lakes (`CHS-GLM`, `CHS-GLH`), `chess.Model.Pros.response_based_hazard_curves` passes the elevation responses `SWL`, `R2p_SWL` and `DamDepthElev` as surge (mean lake level 176.45 m removed, added back to the curve); see [[CHESS PROS]].

Sorting every storm/replicate's response from largest to smallest and cumulatively summing its probability weight directly produces `P(R>r)` at every observed response level — the discretized analog of `∫∫f(θ)p(θ)dθ`. The result is then log-transformed, de-duplicated, and interpolated onto standard AEF/AEP grids (`HC_plt_x`, `HC_tbl_x`) to produce the plotting curve and summary hazard table. The integrated storm points are kept on the fitted object, so `exceedance_at_grid` can invert the curve at any response levels.

**Where the weights come from.** The probability weight consumed here is the `probability_mass` input: the discrete storm weight (DSW) of each storm. It is not an empirical count of how often a storm was observed. It traces back to `chess.CoastalHazardSystem.load_probability_masses`, which loads the regional CHS discrete storm weights file's `DSW_ITCS` field (`Probability_Masses/<region>/<region>_ITCS_DSW_*.mat`): the loader takes every CHS_Dependencies path from the CHS dependency registry (`chess.CoastalHazardSystem.dependency_files`, [[config_reference]]) and returns empty masses when the region has no TC statistics. The weights are a genuine climatological annual-frequency table (storms/year) computed upstream as part of CHS's PCHA framework. That value is saved in the storm database as `prob_mass.TC_Freq`, flows through the forcing as `project_forcing.TC.TC_Prob`, and `Pros.response_based_hazard_curves` splits it evenly across the uncertainty-replicate columns of a response (`repmat(probability_mass./dcols, 1, dcols)`) before calling `compute_hazard`.

**This is the key structural asymmetry with the sibling PST/SST engine, worth understanding explicitly.** Because CHS's DSW/TC_Freq values are already annual rates, JPM never needs a record-length ("Nyrs") normalization step anywhere in its code. PST, by contrast, works from a finite historical-plus-synthetic record and has to convert an empirical or bootstrapped event count into a rate using `config.Nyrs_XC` (see [[CHESS PST]]) — a real, confirmed methodological difference between the two engines, not an implementation detail that happens to differ.

### The two-layer uncertainty mechanism

JPM uses a 444-point standard-normal discretization table as a deterministic stand-in for Monte Carlo sampling of assigned uncertainty. The file `discrete_norm_444.txt` (in `+chess/+Common/`, read only through `chess.Common.discrete_standard_normal_scores('TC')`) holds 445 sorted z-scores, spanning roughly −3.00 to +3.00, with **z = 0 inserted in the middle (column 223)**. That z = 0 entry is the no-uncertainty replicate: it carries the storm database values and is excluded from every statistic through `chess.Common.drop_z0` ([[Model Conventions]]), so the statistics always see 444 z-scores. Critically, **which of two structurally different places that discretization is applied depends on which response variable is being processed** — this is call-site-dependent, not a single fixed mechanism, and is the most important subtlety in how JPM actually works:

1. **Derived structure-response variables (R2%, Dn50, q, P1, etc.).** For these, the discretization happens *upstream of JPM entirely*, inside the forcing itself. `Pros.build_storm_forcing` replicates each storm's SWL/Hm0_offshore/Tp into 445 columns, and `Pros.apply_forcing_uncertainty` applies the *same* z-score vector identically across every storm: an epistemic/system-wide uncertainty model, not per-storm aleatory noise. The perturbation is the combined standard deviation of `chess.ExtremeValueAnalysis.combined_uncertainty` (a zero uncertainty term means "not given"), applied to SWL/Hm0 before the structure responses are computed. `Pros.response_based_hazard_curves` drops the z = 0 column, so JPM receives 444 replicates per storm, each weighted by the storm's DSW divided by 444. JPM's own internal discretization block (`integration_method = 2`) is skipped: JPM treats the already-perturbed, flattened response population as final discrete atoms and runs the plain discrete summation described above.

2. **The four forcing hazard curves (`SWL`, `Tp`, `Hm0_offshore`, `Hm0_toe`).** Every variable the PROS fit passes to JPM uses `integration_method = 1`. The forcing curves are built by `Pros.forcing_curve_values` from the **z = 0 replicate** and, for TC, carry the same variance-partition trick that JPM method 2 applies: `chess.ExtremeValueAnalysis.apply_uncertainty(..., 'partition', true)` perturbs the per-storm values across the 445 columns with a fixed 0.1-unit (absolute) / 0.1-fraction (relative) "first partition" (`value + z·(0.1 + 0.1·value)/2`), shaping the central/mean curve. The *residual* uncertainty left after the partition (`chess.ExtremeValueAnalysis.uncertainty_after_partition`: `sqrt(U² − 0.1²)` per term when `U² ≥ 0.1²`) is what feeds the analytic confidence-limit formula below, not the discrete perturbation. (`integration_method = 2` applies the same partition inside `compute_hazard`, using the same two functions; with no tide application the two routes give the same curve.) The XC forcing curves are one z = 0 column fitted by PST with the full uncertainty. The assigned uncertainty and treatment of each forcing curve come from `chess.Common.response_library_headers`, which reads them from the response registry (`chess.Common.response_registry`, the single source of every response's `U_a`, `U_r` and JPM treatment):

   | Curve | `U_a` | `U_r` | Treatment |
   |---|---|---|---|
   | `SWL` | `chs_swl_u_a` | `chs_swl_u_r` | `'combined'` |
   | `Tp` | 0 | `sqrt(1 + chs_hm0_u_r) − 1` | `'relative'` |
   | `Hm0_offshore` | `chs_hm0_u_a` | `chs_hm0_u_r` | `'combined'` |
   | `Hm0_toe` | `chs_hm0_u_a` | `chs_hm0_u_r` | `'combined'` |

   The SWL curve is built from the adjusted SWL, which already includes `swl_slr`, so the fit passes no sea level change to JPM (`sea_level_change = 0`).

The practical takeaway: **the answer to "what does the 444-point discretization actually perturb?" depends on the variable.** For derived responses it perturbs the forcing (SWL/Hm0) upstream of JPM; for the four forcing hazard curves it perturbs the per-storm forcing value with the first partition, built in `Pros.forcing_curve_values`. Both paths draw from the same table but combine it with the uncertainty differently.

### Confidence limits: analytic, not bootstrap

Once the discrete hazard curve `y` (response) vs. `x` (cumulative exceedance) is built, JPM computes confidence-limit bands with a **closed-form Gaussian-percentile formula** applied directly to that curve, selected by the `uncertainty_treatment` property:

- `'absolute'`: `y + z·√(U_a² + U_t²)`
- `'relative'`: `y + z·√((y·U_r)² + U_t²)`
- `'combined'`: `y + z/√(1/U_a² + 1/(y·U_r)² [+ 1/U_t²])`

where `z = norminv(prc/100)` and `U_t` is tide uncertainty (see "Tide handling" below). The standard deviation is `chess.ExtremeValueAnalysis.combined_uncertainty` (shared with the PROS replicates and the PROS-FB samples): the relative term is `y·U_r`, not `y²·U_r`, and in `'combined'` a zero `U_a` or `U_r` means "not given" (it is treated as `'relative'` or `'absolute'` instead of collapsing the band to zero).

**This is not resampling.** Contrast this explicitly with PST/SST, which derives its confidence limits from genuine bootstrap resampling (on the order of 100 replicates, empirical-record resampling with jitter — see [[CHESS PST]]). JPM's percentile bands come from a single analytic formula evaluated at each point on the already-computed best-estimate curve, with no repeated resampling involved.

The percentiles are the `confidence_limits` property (1 to 4 values in [0, 100]; empty gives the defaults `[2.28 15.87 84.13 97.72]`, the ±1σ/±2σ Gaussian quantiles).

**The "50" label caveat.** `Pros.response_based_hazard_curves` labels the output columns of every curve `CL = [50, prc]`. The "50" here is just a label attached to JPM's raw, discretely-integrated central curve (`hazard.HC_plt(:, 1)`) — it is not a literal 50th percentile computed via the analytic CL formula above. Only the columns for the percentiles in `prc` are true analytic-CL values. (The PST page covers this same "50" labeling nuance in more depth, since it applies identically there.)

### Tide handling (present but dormant)

`compute_hazard` implements a complete `tide_application ∈ {0,1,2}` branch: `0` = no tide, `1` = tide folded into the confidence-limit formula as an added variance term (`tide_std`), `2` = tide added directly to the response (as a random draw, a discrete-Gaussian draw, or literal skew-tide values, depending on `use_skew_tides`). In practice, however, `Pros.response_based_hazard_curves` never sets `tide_application`, so it stays at its default `0` — this branch is real, complete code but it is never exercised by the PROS workflow. Random-tide sampling for PROS instead happens earlier in the pipeline, via `config.apply_random_tides` in the adjustment step of `chess.Model.build_forcing` (`chess.BoundaryConditions.tides.random_tide`), entirely outside JPM.

## Config fields

JPM itself takes no config directly — `Pros.response_based_hazard_curves` translates a handful of `config` fields into the settings and inputs of `compute_hazard`. Full field-by-field definitions live in [[config_reference]]; this table only maps which fields feed JPM and how.

| Field | Effect |
|---|---|
| `config.storm_sampling` | Gates whether the `'TC'`/`'CC'` branch (and therefore JPM) runs at all |
| `config.pros_use_aep` | Sets `use_aep`: AEP vs. AEF convention for the hazard curve |
| `config.project_CLs` | Percentile list for `confidence_limits` (max 4, plus the "50" central curve) |
| `config.chs_swl_u_a/u_r`, `config.chs_hm0_u_a/u_r` | Feed `U_a`/`U_r` for the SWL, Tp, Hm0_offshore and Hm0_toe forcing hazard curves, and (via `chess.Common.response_library_headers` and the response registry) several derived responses |
| `config.r2p_u`, `config.q_u`, `config.dn50_u`, `config.p1_u` | Feed `U_a`/`U_r` for the respective structure responses |

**Not configurable:** the 444-point discretization table itself (`discrete_norm_444.txt`, 445 entries with the excluded z = 0 in the middle), and the 0.1 variance-partition constants (`PARTITION_ABSOLUTE_UNCERTAINTY`, `PARTITION_RELATIVE_UNCERTAINTY` of `chess.ExtremeValueAnalysis`). PROS always uses `integration_method = 1`.

## Implementation reference

- **Call:** `[hazard, jpm] = jpm.compute_hazard(response, probability_mass, absolute_uncertainty, relative_uncertainty, skew_tides, label)`. `response` and `probability_mass` are vectors of the same size (the probability mass of each storm or storm replicate), the two uncertainties are scalars (response units, -), `skew_tides` [m] and `label` are optional.
- **Properties** (name-value pairs of the constructor): `integration_method` (`1` = "PCHA ATCS" — Probabilistic Coastal Hazard Analysis with Gaussian-process-metamodel-Augmented Tropical Cyclone Suite, responses as given; `2` = "PCHA ITCS" — standard suite used as-is, the 444 replicates of the first uncertainty partition are added here), `uncertainty_treatment` (`'combined'`, `'relative'`, `'absolute'`), `tide_application` (`0`/`1`/`2`, dormant per above), `use_skew_tides`, `tide_std`, and the settings shared with PST: `use_aep`, `confidence_limits`, `sea_level_change`, `flag_value`, `print_progress`, `create_plots`, `output_folder`, `y_axis_label`, `y_axis_limits`, `y_log_scale`. An unknown setting raises `chess:ExtremeValueAnalysis:unknownSetting`.
- **Tables.** `compute_hazard` interpolates the curve onto the plot grid (`chess.ExtremeValueAnalysis.hazard_plot_frequencies`, 90 points per decade from 1e-6 to 10) and the frequency table (`hazard_table_probabilities`, down to 1e-6: AEF 22 rows, AEP 18 rows). `exceedance_at_grid(levels)` inverts the integrated storm points (best estimate and CLs) at response levels with extrapolation (`chess.ExtremeValueAnalysis.exceedance_at_response`); PROS calls it with the response grid of the response (`chess.Common.response_hazard_grid`, [[CHESS PROS]]). The JPM plots start at 1e-6.
- **Output:** `hazard` has `staID`, `HC_plt`, `HC_tbl`, `HC_plt_x`, `HC_tbl_x`. `Pros.response_based_hazard_curves` maps it onto the same hazard curve entry used for PST (`x_plot`, `y_plot`, `x_table`, `y_table`, `x_grid`, ...), so downstream consumers (documented on [[CHESS PROS]]) don't need to distinguish which engine produced a given result.
- **Plot:** `jpm.plot_hazard_curve(hazard)` saves `JPM_HC_<label>_<PCHA_ATCS|PCHA_ITCS>.png` under `<output_folder>/JPM_outputs`; with `create_plots = 1` `compute_hazard` also saves the output `.mat` there. PROS leaves `create_plots` at 0 and draws its own figures.
- **Entry chain:** `chess.Model.Pros.response_based_hazard_curves` (TC branch of `fit_hazard_curve`) → `JointProbabilityMethod.compute_hazard`.

## Naming and terminology notes

- **Alpha-version banner.** The progress banner printed with `print_progress = 1` reads `*** CHESS-JPM Tool Alpha Version 0.3 *** Release 1 - 20210831 *** FOR TESTING ONLY ***` — still labeled alpha/testing-only despite being live in the production PROS pipeline. It never prints in the PROS workflow, which leaves `print_progress` at 0, but the alpha-version status is worth surfacing regardless.
- **`integration_method` naming is real, deliberate terminology — not an inconsistency.** "PCHA ATCS" and "PCHA ITCS" are genuine, documented methodology names, each citing real prior USACE studies as provenance (ATCS: South Atlantic Coast Study, Louisiana Coast Protection and Restoration Study, Coastal Texas Study revision; ITCS: North Atlantic Coast Comprehensive Study, Coastal Texas Study initial study). Treat this as a legitimate, deliberate toggle between two established methodologies, not documentation drift.
- **Open question: combining JPM and PST curves by percentile label.** When PROS combines the XC (PST/bootstrap-derived) and TC (JPM/analytic-Gaussian-derived) hazard curves into the "CC" combined curve, `Pros.combine_hazard_curves` (which skips the responses whose registry `cc_rule` is `skip`, the Goda pressures and nappe quantities, and passes the relative uncertainty `config.q_u` only for the `q` family, `q`, `q_wave_ot`, `Q_vol` and `Q_vol_wave_ot`, whose confidence limits come from it) treats both engines' percentile-labeled output columns (`CL = [50, prc]`) as directly comparable/combinable by label alone — even though the two curves were derived by genuinely different statistical mechanisms (bootstrap resampling vs. a closed-form Gaussian formula). Whether this is a real accuracy concern or an accepted simplification within the CHS/PCHA methodology could not be determined from the code alone. This is flagged here as an open question, not an asserted bug.

## References

- Nadal-Caraballo, N.C., Campbell, M.O., Gonzalez, V.M., Torres, M.J., Melby, J.A., and Taflanidis, A.A. (2020). "Coastal Hazards System: A Probabilistic Coastal Hazard Analysis Framework." *Journal of Coastal Research*, Vol. 95, No. sp1. DOI: [10.2112/SI95-235.1](https://doi.org/10.2112/SI95-235.1).
- Melby, J.A., Massey, T.C., Stehno, A.L., Nadal-Caraballo, N.C., Misra, S., and Gonzalez, V.M. (2021). "Sabine Pass to Galveston Bay, TX Pre-construction, Engineering and Design (PED): Coastal Storm Surge and Wave Hazard Assessment. Report 1 – Background and Approach." ERDC/CHL TR-21-15, Report 1. US Army Engineer Research and Development Center. Appendix G, "Stochastic Structure Response Simulations," pp. 190-206. DOI: [10.21079/11681/41820](https://doi.org/10.21079/11681/41820).
