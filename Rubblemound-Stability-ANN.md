# Rubblemound Stability ANN (Dn50, Dn50_Lee)

**Source:** `chess.Equations.ann_rubblemound_stability`, called by `chess.ProtectionSystem.RubbleMound.stone_sizes` (once per forcing cell, from `chess.Model.compute_hydraulic_responses`). Weights: `ann_weights_Ns_component_GS_seaside_full_data_screened_SS.mat` (seaside) and `..._LS.mat` (leeside), in the same folder (`CHESS_Library/+chess/+Equations`).
**Applies to:** `struc_type = 3` (Rubblemound) only, in every workflow: PROS-RB, DET, LCS and PROS-FB.
**Enable flags:** `config.compute_dn50_seaside` (→ `Resp.Dn50`), `config.compute_dn50_leeside` (→ `Resp.Dn50_Lee`). The number of waves uses the forcing `storm_duration` (the event length), set when the forcing is built from `config.storm_duration` or, with `config.compute_storm_duration = 1`, from each Timeseries storm's SWL hydrograph ([below](#storm-duration-compute_storm_duration)).

## Contents

1. [What it models](#what-it-models)
2. [Provenance](#provenance)
3. [Predictors](#predictors)
4. [Network architecture](#network-architecture)
5. [Validity rules](#validity-rules)
6. [Training ranges (not enforced)](#training-ranges-not-enforced)
7. [Storm duration (`compute_storm_duration`)](#storm-duration-compute_storm_duration)
8. [Notes](#notes)

## What it models

The required median nominal diameter of the armor stone on the seaside (`Dn50`) and on the leeside (`Dn50_Lee`) of a rubble mound, for a design damage level, from two component-stability artificial neural networks (ANN). Each network predicts the stability number `Ns` directly, and the stone size follows from it:

```
Dn50 = Hs / Ns / Δ
```

The networks replace the empirical equations CHESS used before (by default; the equations can still be selected, see below): Melby seaside ([[Melby Seaside Armor Stone Stability Dn50]]), Van Gent leeside ([[Van Gent Leeside Armor Stone Stability Dn50]]) and the submerged-crest correction ([[Submerged Armor Stone Stability Dn50]]). Those functions are in `chess.Equations` and are called only when `dn50_use_legacy_model = 1` (through `chess.Equations.legacy_rubblemound_stability`). One network pair covers emergent, low and submerged crests, so there is no separate submerged switch.

The ANN only sizes stone. LCS damage accumulation is unchanged: the damage progression analysis ([[Seaside Armor Damage Progression LCS CSR]], [[Leeside Armor Damage Progression LCS CSR]]), repairs and the Peaks reliability limit states (`chess.Model.LifeCycle.armor_reliability`, with `chess.Equations.seaside_stability_margin` and `leeside_stability_margin`) do not use the ANN ([[CHESS LCS]]).

## Provenance

- **Networks:** J. A. Melby (JAM), trained 2026-10-29.
- **Data:** the full Scaravaglione et al. (2026) data set plus the DELOS data, screened to `0.2 < S < 2·Smax`: **1338 seaside** and **200 leeside** observations.
- **Toolbox-free.** The trained networks were exported once (2026-10-30) to plain numeric arrays: every layer's properties (`layers`), the layer graph (`connections`), and a check set (`X_test`, 10 or 12 × 1000 predictors, and `Y_test`, the toolbox prediction). CHESS runs the forward pass in plain MATLAB, so no Deep Learning Toolbox is needed. The plain forward pass reproduces the toolbox prediction to within about 1e-6 in `Ns`.
- The weights are loaded once per MATLAB session and kept in memory.

## Predictors

The order is the network input order and must not change. `Nwaves = duration / Tm` and the deep-water wave steepness `s_om = Hs / (g·Tm²/(2π))`.

**Seaside network (10):** `[P, cot_a, tan_m, gamma_f, Nwaves, hc/Hs, Rc/Hs, s_om, Hs/d, S_SS]`

**Leeside network (12):** `[P, cot_a, cot_b, tan_m, gamma_f, Nwaves, B/Hs, hc/Hs, Rc/Hs, s_om, Hs/d, S_LS]`

| Symbol | Meaning | Units | CHESS source |
|---|---|---|---|
| `Hs` | Spectral wave height at the toe | m | `project_forcing.Hm0_toe` (depth limited; [[Model Conventions]]) |
| `Tm` | Mean wave period, `Tp / 1.2` | s | Forcing `Tp` |
| `Tm-1,0` | Spectral period, `Tp / 1.1` (run-up `z1%` and crest velocity `u1%` of the validity rules only) | s | Forcing `Tp` |
| `d` | Water depth at the toe, `SWL − toe_elevation` | m | Forcing SWL, `structure.toe_elevation` |
| `Rc` | Freeboard, `crest_elevation − SWL` (negative when submerged) | m | Forcing SWL, `structure.crest_elevation` |
| `hc` | Crest height above the toe, `crest_elevation − toe_elevation` | m | `structure` |
| `B` | Crest width | m | `structure.crest_width` |
| `cot_a` | Seaside slope (cotangent) | — | `structure.seaside_slope` |
| `cot_b` | Leeside slope (cotangent) | — | `structure.leeside_slope` |
| `tan_m` | Nearshore (approach) slope in front of the toe, `1 / nearshore_slope` | — | `structure.nearshore_slope` (the `offshore_slope` input no longer enters the ANN; it is used by the damaging depth and the floodwall Goda breaking height) |
| `P` | Notional permeability | — | `structure.cem_P` (`config.cem_P`) |
| `gamma_f` | Roughness influence factor | — | `gamma_f` of `chess.Equations.surface_roughness_influence_factor` (from `roughness_ifactor`) |
| `Nwaves` | Number of waves, `storm_duration / Tm` | — | `storm_duration` = forcing event length of the storm (days converted to s), repeated on every row of a Timeseries storm ([below](#storm-duration-compute_storm_duration)); never the row time step `dt` |
| `S_SS` | Seaside design damage level | — | `config.seaside_design_S` |
| `S_LS` | Leeside design damage level | — | `config.leeside_design_S` (separate from the seaside value) |
| `Δ` | Armor immersed relative density | — | `structure.armor_delta` (`config.armor_delta`) |
| `g` | Gravity | m/s² | `config.gravity_constant` |

All inputs except `g` are element-wise: forcing arrays (rows × replicates), per-row durations and scalar structure properties are expanded to a common size, and both outputs have that size.

## Network architecture

Both networks have the same layers:

| Layer | Operation |
|---|---|
| Feature input | z-score normalization, `(x − Mean) / StandardDeviation`, per predictor |
| Fully connected | 32 units |
| ReLU | `max(x, 0)` (NaN inputs stay NaN) |
| Dropout | Inactive at prediction (skipped) |
| Fully connected | 16 units |
| ReLU | `max(x, 0)` |
| Fully connected | 1 unit |
| Softplus | `log(1 + exp(x))` = `Ns` (positive; no output denormalization) |

## Validity rules

The stone sizes are checked by `chess.Equations.stone_size_validity`, the one place of these rules, shared by the ANN and the legacy equations ([below](#legacy-switch)). Every rule gives `NaN` for the stone size of that side. The rule numbers are those of the function (the Van Gent and Pozueta 2004 test ranges for the leeside):

| Rule | Side | Condition for NaN |
|---|---|---|
| 0 | Both | `Hs ≤ 0.1 m`, or a dry toe (`d = SWL − toe_elevation ≤ 0`) |
| 1 | Leeside | No overtopping: `z1% − Rc < 0`, with z1% from [[Wave Runup Exceedance z1p]] (`Tm-1,0`, seaside slope) |
| 2 | Leeside | No crest velocity: `u1% ≤ 0`, with u1% from [[Crest Velocity Exceedance u1p]] |
| 3 | Leeside | Crest not emergent: `Rc ≤ 0` |
| 5 | Leeside | Relative freeboard `Rc/Hs` outside [0.3, 6] |
| 11 | Seaside | Low freeboard: `Rc/Dn50 < 1` (also where `Rc < 0`: the ANN has no submerged correction) |

Because `chess.Equations.z1p_calc` sets `z1% = 0` for `Rc < 0.6 m`, an emergent crest with `0 < Rc < 0.6 m` also gets no leeside stone size, and a submerged crest (`Rc < 0`) gets no leeside size either (rule 3). A leeside size is NaN, not 0, where there is no overtopping.

The other test ranges of the leeside paper (number of waves, `Hs/(Δ·Dn50)`, `(z1% − Rc)/(γf·Hs)` (rule 7), `B/Hs`, the wave steepness and the leeside slope) are in the code but **not applied**; rule 7 is too restrictive for now. The training ranges below are not applied either.

## Training ranges (not enforced)

The ranges of the training data, listed in the function header for reference. Inputs outside them are passed to the network as they are (extrapolation).

| Predictor | Seaside | Leeside |
|---|---|---|
| `P` | 0.1 – 0.64 | 0.4 – 0.64 |
| `cot_a` | 1.5 – 6 | 1.5 – 3 |
| `cot_b` | — | 1.25 – 2 |
| `tan_m` | 0 – 0.05 | 0 – 0.05 |
| `gamma_f` | 0.55 – 1 | 0.56 – 0.91 |
| `Nwaves` | 698 – 9456 | 972 – 9456 |
| `B/Hs` | — | 0.4 – 7 |
| `hc/Hs` | 1.2 – 59 | 1.2 – 12 |
| `Rc/Hs` | −6.7 – 44 | −0.87 – 3.4 |
| `s_om` | 5e-4 – 0.07 | 6e-3 – 0.06 |
| `Hs/d` | 0.038 – 1.1 | 0.08 – 0.79 |

## Storm duration (`compute_storm_duration`)

The number of waves is `Nwaves = storm_duration / Tm`, where `storm_duration` is the length of the whole event, one value per storm. It is not the forcing time step `dt`: `dt` is the length of one Timeseries row and is used only by the overtopping volume and the LCS damage progression. Peaks forcing carries `storm_duration` and no `dt`; Timeseries forcing carries both, with `storm_duration` repeated on every row of its storm.

`storm_duration` is set when the project forcing is built, not in the response computation. `config.compute_storm_duration` (default `0`; a missing or empty value is `0`) chooses it for Timeseries storms. It is a forcing setting, in the "CHESS Project Forcing Data" section of every PSE template right after `storm_duration`, and is accepted for every structure type, but only this rubble mound ANN uses it today:

| Data type | `compute_storm_duration` | `storm_duration` of the storm |
|---|---|---|
| Peaks (incl. PROS-FB samples) | any | `config.storm_duration` |
| Timeseries | `0` | `config.storm_duration` (the fixed event length, not the 1 h row time step) |
| Timeseries | `1` | The SWL-hydrograph duration of the storm, computed below |

With `compute_storm_duration = 1`, the duration is computed by `chess.BoundaryConditions.storm_duration` (called by `chess.Model` for each storm) with fixed settings (98% threshold, threshold shift on, 1 h minimum), one storm at a time, from the storm's own storm database record (SWL and time stamps, before sea level rise, tides and uncertainty):

1. **Threshold.** `Z_th = min(SWL) + 0.98 · (max(SWL) − min(SWL))`.
2. **Crossings.** The crossings of `Z_th` are found by linear interpolation between samples. The start `t1` is the nearest up-crossing before the peak; the end `t2` is the nearest down-crossing after it. A side with no crossing uses the record start or end.
3. **Threshold shift.** When the record starts or ends above `Z_th`, the threshold is raised for that storm to just above the lowest SWL on that side of the peak, so the crossings bracket the peak instead of running to the record edge. A peak on the first or last sample keeps the record edge on that side.
4. **Minimum.** `duration = max(t2 − t1, 1 h)`.
5. **Flat record.** A storm whose SWL is constant has no crossing: both record edges are used and the storm is flagged `flat_signal`.

**Flag report.** With `compute_storm_duration = 1`, each forcing build prints the count of flagged storms and, for each flag with storms, the storm IDs: `edge_start`, `edge_end`, `threshold_shifted`, `min_applied` and `flat_signal` (once per storm type; the report header names the type, e.g. `TC storm durations (...)`). The result of `chess.BoundaryConditions.storm_duration` carries one logical field per flag, including `flat_signal`.

Where it is computed:

- **PROS-RB and DET Timeseries:** by the forcing build of `chess.Model` (`build_forcing`), one value per storm, stored as `project_forcing.storm_duration` (one cell per storm, the value repeated on every row). A PROS-RB storm has the same duration in every replicate. The PROS Storm Event Viewer recompute reads the stored value.
- **LCS Timeseries:** by `chess.Model.LifeCycle` when the life cycles are built, once per sampled storm ID, and written to life-cycle column 12 (`storm_duration`) on every row of the storm, so a storm has the same duration in every life cycle it appears in ([[CHESS LCS]]).
- **Peaks** (one row per storm) and **PROS-FB** always use `config.storm_duration`.

`storm_duration` and `compute_storm_duration` are forcing-build dependencies: changing either rebuilds the forcing on the next run ([[Hotstart Levels]]). The switch changes the Dn50 number of waves only. The forcing `dt` is not changed, so overtopping volumes (`Q_vol`, Timeseries only, [[EurOtop Overtopping Discharge Volume Q vol]]) still integrate `q·dt` over the hourly rows. In the GUI the switch is a check box in the Run tab Inputs table, right after Storm duration, shown for every PSE type ([[GUI Walkthrough]]).

## Legacy switch

`dn50_use_legacy_model` (rubble mound only, `0`/`1`, default `0`) replaces the ANN with the legacy empirical equations: seaside `Dn50` from [[Melby Seaside Armor Stone Stability Dn50]] and leeside `Dn50_Lee` from [[Van Gent Leeside Armor Stone Stability Dn50]], with the number of waves from the same per-storm `storm_duration`. The enable flags `compute_dn50_seaside` / `compute_dn50_leeside` still decide which of the two is computed. With the second switch `dn50_legacy_submerged_correction = 1`, [[Submerged Armor Stone Stability Dn50]] is applied where `Rc < 0`. The legacy results go through the same validity rules as the ANN (`chess.Equations.stone_size_validity`, both sides computed, NaN outside the rules). With the submerged correction on, rules 1 to 11 apply only where `Rc ≥ 0`, because the submerged stone size governs `Rc < 0` on both sides; rule 0 applies everywhere. See [[config_reference]].

## Notes

- **Number of waves below the training range.** With `compute_storm_duration = 0` and the template `storm_duration` of 1 h, a storm gets about 360 to 1,200 waves for `Tm` of 3 to 10 s, often below the training minimum (698 seaside, 972 leeside). This extrapolation is accepted for now and is an open item for the team, as is whether the training ranges should be enforced.
- **Design damage levels.** `seaside_design_S` and `leeside_design_S` (template default 2) are predictors; the training data were screened to `0.2 < S < 2·Smax`, so values outside that range are extrapolation.
- **Low-crested breakwaters.** The former low-crested breakwater structure type (and its `Dn50_LCBW` / `FS_LCBW` outputs) was removed; low and submerged rubble mound crests are covered by this ANN. See [[Melby Low Crested Breakwater Stability]] for the retired equation (it stays retired).

## References

- Scaravaglione et al. (2026): component-stability data set used for training (as cited by the network author; full citation pending).
- DELOS data set: rubble mound stability tests used for training.
