# Model Conventions

Rules that apply across the whole library. Most "unexpected" results trace back to one of these. Class and function names are those of the `chess` package ([[Class Reference]]).

## Elevations and datums

- **Elevations are signed**, positive up, in the project datum: crest, toe, wall bottom, berm crest. A toe 1 m below datum zero is entered as `-1.0`, never as a depth of `1.0`. The code applies no `abs()`.
- **Depths are derived**: toe depth `h = SWL − toe_elevation`, freeboard `Rc = crest_elevation − SWL`. `h ≤ 0` is a dry toe; `Rc < 0` is a submerged crest.
- **Floodwall toe.** Without a toe berm (the current case: berms are hidden for levees, floodwalls and rubble mounds), the floodwall toe is `wall_bottom_elevation` (`chess.Config.apply_rules`; `chess.ProtectionSystem.Floodwall` sets `toe_elevation` to it). Wall height is `hw = crest_elevation − wall_bottom_elevation`.
- **Offshore elevation** (`offshore_elevation`) is the bed elevation offshore of the structure, positive up, in the CHS study datum. It comes from the CHS study grid point nearest the savepoint (stored in the storm database) or, when the database has none, from the PSE file. Every run stops early without one: `chess.Model.check_offshore_elevation` raises `chess:Model:missingOffshoreElevation`. It is used by [[Damaging Depth]] (`chess.ProtectionSystem.damaging_depth`) and shown on the PSE transect plot.
- **Datum consistency.** Storm water levels, tide predictions, sea level change and structure elevations must all be in the same datum; CHESS adds them directly.

## Slopes

Input slopes are **cot(α)** (horizontal / vertical): `seaside_slope`, `leeside_slope`, `offshore_slope`, `nearshore_slope` (rubble mound), `berm_seaward_slope`. The equations use `tan(α) = 1/cot(α)`. The two seabed slopes have separate roles: `offshore_slope` feeds the damaging depth and the Goda breaking height; `nearshore_slope` (the slope in front of the toe) is the approach slope `tan m` of the rubble mound stone size ANN (`chess.ProtectionSystem.RubbleMound.stone_sizes`).

## Units

`config`, the project forcing, the responses and every saved `.mat` are **SI**. The input file and the exported results are in `unit_system` (`SI` or `Imperial`, [Input validation](config_reference#input-validation)): the dimensional inputs are converted to SI when the file is read (`chess.Config.read`, `chess.Config.to_SI`) and the exported tables and plots are converted back (`chess.Config.from_SI`, `chess.Common.chess_units`). The table below is the SI base.

| Quantity | Unit |
|---|---|
| Lengths, elevations, wave heights | m |
| Wave periods | s |
| `storm_duration` | **hours** in the config (the forcing is in days, converted where needed) |
| Forcing `storm_duration`, `dt` | **days** (datenum), converted to seconds by the response computation |
| Overtopping rate `q` | m³/s per m of crest |
| Overtopping volume `Q_vol` | m³ per m of crest |
| Pressures (Goda) | Pa (the whole Goda method runs in SI; see [[Goda Vertical Wall Pressures P1 P2 P3 Pu]]) |
| Nappe force | N/m |
| Nappe angles | degrees |

## Storm duration and time step

The forcing keeps two durations apart:

| Quantity | Meaning | Carried by | Used by |
|---|---|---|---|
| `dt` | Time step of one Timeseries row (1 h) | Timeseries only (PROS/DET field `dt`; LCS Timeseries column 10). Peaks have no `dt` | Overtopping volumes `Q_vol` / `Q_vol_wave_ot` (`q·dt`, `chess.ProtectionSystem.overtopping_volume`), the LCS damage progression (waves per step) |
| `storm_duration` | Length of the whole event, one value per storm (repeated on every row of a Timeseries storm) | Peaks and Timeseries (PROS/DET field `storm_duration`; LCS Peaks column 10, Timeseries column 12; PROS-FB samples) | Dn50 ANN number of waves `storm_duration / Tm`, LCS Peaks reliability `Nz` |

The value of `storm_duration` is set when the forcing is built: `config.storm_duration` for Peaks, PROS-FB samples and Timeseries with `compute_storm_duration = 0` (default); with `compute_storm_duration = 1`, each Timeseries storm gets the SWL-hydrograph duration of its own storm database record (`chess.Model.storm_durations`, which calls `chess.BoundaryConditions.storm_duration` with 98 percent of the amplitude, a shifted threshold and a 1 h minimum), the same in every PROS replicate and every LCS life cycle ([Storm duration](Rubblemound-Stability-ANN#storm-duration-compute_storm_duration)). The storm database holds no storm duration: the PROS and DET forcing builders (`format_storm_forcing` of `chess.Model`) and the LCS samplers attach it.

## Forcing adjustments

The adjustment step of `chess.Model.build_forcing` (step 3, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)) runs per dataset right after the uncertainty step, in `apply_adjustments` of `chess.Model`, in this order:

1. **Random tide** (`apply_random_tides = 1` and an existing `tide_file`): each storm gets a random start hour in the hourly tide record (`chess.BoundaryConditions.tides.start_hours`), and the tide is added to its SWL (`chess.BoundaryConditions.tides.random_tide`). Peaks and Timeseries of the same storm get the same start hour (`shared_tide_start_hours`; the hours are kept in `config.tide_indx_<type>`).
2. **Sea level change** (`swl_slr`): added to every SWL (`chess.BoundaryConditions.water_levels.sea_level_change`).
3. **Depth limitation** (`apply_depth_limitation`): at the toe depth `h` (from the SWL of steps 1 and 2), `Hm0_toe` is `Hm0_offshore` capped at `0.1·L·tanh(k·h)` (linear dispersion at `Tp`, `chess.BoundaryConditions.waves.depth_limitation`).
4. **Dry toe**: where `h ≤ 0`, `Hm0_toe` is **NaN** (not 0) when depth limitation is on. With `apply_depth_limitation = 0` `Hm0_toe` is left as it is (equal to `Hm0_offshore`) and the responses themselves return NaN for `h ≤ 0`, so the outcome is the same.

`Hm0_offshore` itself is not changed by these steps. A multi-line stage 2 skips steps 1 and 2 (its forcing already holds stage 1's tides and sea level change) and gets steps 3 and 4 at its own toe ([Multi-line transects](#multi-line-transects)).

## Offshore and toe wave heights

Every workflow carries two wave heights in its project forcing:

| Field | Depth limitation | Used by |
|---|---|---|
| `Hm0_offshore` | **No**: the storm database wave height, with forcing uncertainty applied | [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] (P1, P2, P3, pu, `chess.ProtectionSystem.Floodwall.wall_pressures`) and [[Damaging Depth]], which apply their own Goda breaker limit |
| `Hm0_toe` | **Yes**, at the toe (steps 3 and 4 above) | Every other response: run-up, overtopping, armor stability (Dn50), wave transmission (`Kt`, `Hm0t`), z1%/u1%, nappe flow, LCS damage progression |

With `apply_depth_limitation = 0`, `Hm0_toe` equals `Hm0_offshore` (a dry toe is caught by the responses, rule 4 above). SWL and Tp keep a single field each, because depth limitation does not change them. In PROS, PROS-FB and DET the two heights are the fields `Hm0_offshore` and `Hm0_toe`; in LCS they are columns 7 and 6 of the life-cycle matrices ([[CHESS LCS]]).

## Storms without waves

A storm has no waves at the toe because its toe is dry (rule 4 above, `h ≤ 0`: `Hm0_toe` is NaN). The database itself never holds `Hm0 = 0`: the storm database curation floors every `Hm0 ≤ 0.01 m` to 0.01 m with the Wilson wind-sea period of that height (`Tp = 1.1·3.3·Hm0^0.63`, about 0.2 s; `chess.CoastalHazardSystem.curate_storm_forcing`, `floor_wave_height`), and the forcing uncertainty step applies the same floor after perturbing `Hm0_offshore` ([[Model Inputs]]).

In both cases the storm is **kept**:

- **Wave-driven responses** (run-up, overtopping, pressures, armor stability, nappe, and the transmission `Kt` / `Hm0t` of a dry toe) are **NaN**. A dry toe is `h = SWL − toe_elevation ≤ 0`, applied by every equation that takes the depth or by the `chess.ProtectionSystem` method that calls it: `R2p`, `R2p_SWL`, `q`, `q_wave_ot` (so the nappe, and `Q_vol`, which adds nothing for those rows), `Kt`, the Goda pressures, the Dn50 sizes, the leeside crest velocity and the damaging depth.
- **Surge-only responses are still computed** for a wet toe, for example the SWL hazard curve and the forcing curves. The damaging depth is a wave-driven response (`DamDepthElev = SWL + 0.7·Ks·Hc`) and is NaN for a dry toe ([[Damaging Depth]]).
- Floodwall Goda pressures: every output (including the still-water terms) is NaN for a dry toe and for `Rc < 0` (SWL above the crest; the protected area filling is not modelled); P2dyn and P2total are also NaN at `Rc = 0`; see [[Goda Vertical Wall Pressures P1 P2 P3 Pu]]; nappe outputs are NaN wherever `q` is NaN (`chess.ProtectionSystem.Floodwall.nappe_jet`).

## Forcing uncertainty

The uncertainty step of `chess.Model.build_forcing` (step 2), run per dataset before the adjustments. Only PROS (RB and FB) applies one: `chess.Model.Pros.apply_forcing_uncertainty`, through `chess.ExtremeValueAnalysis.apply_uncertainty`.

- SWL and `Hm0_offshore` get absolute (`_u_a`) and relative (`_u_r`) uncertainty from the storm database's `db_info` (from `CHS_Dependencies` or entered manually). Tp gets a relative uncertainty derived from Hm0's: `√(1 + Hm0_u_r) − 1`.
- **Combined standard deviation.** The two terms are combined by `chess.ExtremeValueAnalysis.combined_uncertainty` (one function for the PROS replicates, the PROS-FB samples and the JPM confidence limits): with only the absolute term (`u_r = 0`) `σ = U_a`; with only the relative term (`u_a = 0`) `σ = |U_r·value|`; with both, `σ = 1/√(1/U_a² + 1/(U_r·value)²)`. A zero term means "not given": it does not collapse the band. The absolute term is `U_a` itself, not `U_a + value`, and `σ` is never negative.
- **Hm0 floor.** After the perturbation `Hm0_offshore ≤ 0.01 m` is set to 0.01 m with the Wilson period of that height (`chess.CoastalHazardSystem.floor_wave_height`), the same floor the storm database curation applies. NaN stays NaN.
- **Great Lakes (CHS-GLM, CHS-GLH):** the mean lake level (176.45 m, `chess.Common.mean_lake_level`) is removed before SWL uncertainty is applied and restored afterwards, so the uncertainty applies to the **surge**, not to the total water level. This holds in `Pros.apply_forcing_uncertainty` and in the PROS-FB Monte Carlo. The same level is removed before PROS fits the SWL, `R2p_SWL` and `DamDepthElev` hazard curves ([[CHESS PROS]]).
- `Hm0_toe` gets no uncertainty of its own in the per-storm forcing: it is derived afterwards from the perturbed `Hm0_offshore` by the forcing adjustments.
- **DET** applies no uncertainty: it uses the forcing as recorded.
- **LCS** applies none yet: there is no LCS forcing uncertainty scheme.
- A **multi-line stage 2** adds none: its forcing already holds stage 1's.

### PROS replicates and the z = 0 column

PROS does not draw random numbers for the forcing uncertainty. Each storm is copied into one column per z-score of a fixed standard-normal table, and every column gets the same z-score across all storms:

| Storm type | File | Columns | z = 0 column |
|---|---|---|---|
| XC | `discrete_norm_20.txt` | 21 | 11 |
| TC | `discrete_norm_444.txt` | 445 | 223 |

Both files are in `+chess/+Common/` and are read only through `chess.Common.discrete_standard_normal_scores(storm_type)`.

The z-scores are sorted with **z = 0 in the middle**. The z = 0 column has no uncertainty (the database values, after the forcing adjustments):

- It is **excluded from all statistics**: hazard curve fits, JPM's internal discretization and the Run Sample overlay see 20 (XC) or 444 (TC) replicates.
- It provides the **deterministic values**: the forcing hazard curves, the transmitted wave height `Hm0t` in PROS-RB and the Storm Values overlay read it. The four forcing hazard curves (`SWL`, `Tp`, `Hm0_offshore`, `Hm0_toe`) are all built from the z = 0 replicate (the TC curves with the first uncertainty partition, [Forcing hazard curves](CHESS-PROS#forcing-hazard-curves)); the hydraulic replicates are not used for them.

`chess.Common.replicate_z0_col` gives the index of the z = 0 column and `chess.Common.drop_z0` removes it; no other code knows where it is. An even column count raises `chess:Common:replicate_z0_col:evenReplicates` ([[CHESS PROS]]).

## Multi-line transects

A **multi-line transect** is two structures in line on one profile: a **stage 1** rubble mound facing the sea and a **stage 2** structure of any type (levee, floodwall or rubble mound) behind it. Stage 2 is forced by what passes stage 1, not by the storm database directly. Multi-line transects are set up in the GUI ([GUI Walkthrough](GUI-Walkthrough#multi-line-transects)) or with `chess.Project` ([below](#running-a-multi-line-stage-2-from-scripts)); the config fields are in [config_reference](config_reference#multi-line-transect-stage-2).

**Stage 2 forcing.** Stage 2 starts from stage 1's saved, adjusted project forcing for the same storm database, workflow, data types and storm type (`stage1_forcing` of `chess.Model`, the stage 2 branch of step 1 of `chess.Model.build_forcing`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)):

| Stage 2 field | Value |
|---|---|
| `Hm0_offshore` | Stage 1 `Hm0_toe` × `Kt`, with `Kt` from the EurOtop transmission formula (eq. 4.7, [[EurOtop Wave Transmission Kt]], `chess.ProtectionSystem.transmitted_wave_height` of the stage 1 structure) and stage 1's saved geometry: `Rc` = stage 1 crest − SWL, `B` = stage 1 crest width, tan α = 1 / stage 1 seaside slope. This is stage 1's transmitted wave height `Hm0t`, computed for every replicate (z = 0 included), every life-cycle row and every time step from that replicate's own `Hm0_toe` |
| `Hm0_toe` | Stage 2 `Hm0_offshore` after depth limitation at the stage 2 toe (`toe_wave_height`; floodwall without a toe berm: the wall bottom), following stage 2's `apply_depth_limitation`; NaN where the stage 2 toe is dry |
| `SWL`, `Tp`, `wDir`, `dt`, `storm_duration` | Stage 1's values, unchanged |
| Storms, life cycles, replicates | Stage 1's, unchanged |

Stage 1's forcing already holds its forcing uncertainty, random tides and sea level change, so stage 2 **samples nothing and adds nothing**: the build step does no sampling, and the uncertainty and adjustment steps do nothing for a stage 2. The stage 2 inputs that describe that forcing (`chess.Model.multiline_inherited_fields`: `storm_duration`, `compute_storm_duration`, `mcs_nYears`, `mcs_nLC`, the LCS sampling mode and convergence results, `swl_slr`, the tide settings and tide start hours) are copied from the stage 1 run.

**Stage 2 offshore end.** The offshore end of the stage 2 transect is the stage 1 toe: `offshore_elevation` is stage 1's `toe_elevation` (`offshore_elevation_source = 'stage 1 toe'`) and `offshore_slope` is stage 1's `offshore_slope`. They are never taken from the storm database grid. They feed the stage 2 damaging depth and the Goda breaker limit, as for a single-line PSE. `nearshore_slope` is not inherited: it is stage 2's own input.

**Workflows.** Every workflow works on a stage 2: PROS-RB, PROS-FB, DET and LCS (Peaks and Timeseries). In PROS the stage 2 forcing hazard curves describe the waves reaching stage 2 (the `Hm0_offshore` curve is labelled "Hm0 (offshore, behind `<stage 1>`)"); the open-sea forcing curves stay with stage 1. PROS-FB builds its stage 2 responses from these curves.

**Run order.** Stage 2 needs a completed stage 1 run of the same storm database and workflow, with the storm type and every data type stage 2 asks for; otherwise the coupling stops (`chess:Model:noStage1Run` / `chess:Model:stage1Mismatch` from `chess.Model.couple_to_stage1`; a project run reports `chess:Project:noStage1Run`). Stage 2 records the build stamp of stage 1's forcing (`config.multiline.stage1_stamp`), so re-running stage 1 (or changing its geometry) marks stage 2's inputs as changed (`multiline` is a hotstart dependency), and the next stage 2 run rebuilds its forcing from the new stage 1 forcing ([[Hotstart Levels]]). In the GUI, a stage 1 re-run that changes what stage 2 is built from asks first and deletes the stage 2 results of the same storm database and workflow ([Re-running stage 1](GUI-Walkthrough#re-running-stage-1)); from a script, `project.run` for stage 1 returns the stale stage 2 runs in `info.stale_stage2_runs` and `project.stale_stage2_runs(pse)` lists them.

**Limits of the coupling:**

- **No ponding or setup** between the stages: stage 2 sees stage 1's SWL.
- **No distance** between the stages: the waves reach stage 2 as they leave stage 1. The gap in the GUI's in-line plot is for display only.
- **Tp and wave direction are unchanged** by the transmission (open item for the team).
- **`Hm0t = 0` is a valid result**: the waves are fully dissipated (`Kt = 0`). Stage 2 then gets `Hm0 = 0`: its wave-driven responses are NaN. A dry stage 1 toe gives `Kt = NaN`, so stage 2 `Hm0_offshore` and `Hm0_toe` are NaN on those rows ([Storms without waves](#storms-without-waves)).
- No check that the stage 2 toe is deeper than the stage 1 toe.

### Running a multi-line stage 2 from scripts

The coupling is made by `chess.Project`: a stage 1 and a stage 2 alternative in the same PSE, and `project.run` (or `project.run_config`) of stage 2 calls `chess.Model.couple_to_stage1` for you. `chess.Model.create` on an input file always returns a single-line run (`config.multiline = []`), so a stage 2 is not run from an input file.

> **Warning:** The library does not stop you from changing stage 1 behind stage 2's back. Re-running stage 1 with changed forcing or geometry makes the stage 2 results stale: `project.run` returns them in `info.stale_stage2_runs`, and they are re-run or deleted (`project.delete_run`) by you ([Re-running stage 1](GUI-Walkthrough#re-running-stage-1)).

1. **Add the alternatives.** The PSE needs its stage 1 alternative first, a rubble mound whose name ends with `_stage_1`; each stage 2 alternative (any structure type) ends with `_stage_2`. The stage argument of `add_alternative` is 1 or 2. A multi-line PSE holds no single-line alternatives.
2. **Run stage 1** for the storm database and workflow stage 2 will use, with the storm type and every data type stage 2 will request. `project.run_config` forces `compute_wave_transmission = 1` on stage 1, so its own results include the transmitted wave height `Hm0t`; the coupling itself computes `Kt` from stage 1's saved geometry and does not need that switch.
3. **Run stage 2** with the same storm database and workflow. `chess.Model.couple_to_stage1` locates stage 1's run files with `chess.ProjectPaths.build` (same project, PSE, storm database and workflow; only the alternative differs), checks that stage 1 is a rubble mound with the storm type and data types stage 2 requests, copies the inherited fields, sets the offshore end to the stage 1 toe, and stores `config.multiline.stage1_stamp` and `config.multiline.stage1_structure` (stage 1's crest elevation, crest width, seaside slope, toe elevation and offshore slope). The model then builds the forcing from stage 1's saved `<db>_<WF>_project_forcing.mat`: `Hm0_offshore` = stage 1 `Hm0_toe` × `Kt`, then depth limitation at the stage 2 toe for `Hm0_toe`.

```matlab
% Stage 2 of the PSE 'Jetty' (stage 1 alternative 'Offshore_stage_1', stage 2 alternative 'Behind_stage_2')
project.add_alternative('Jetty', 'Offshore_stage_1', 3, inputs_stage_1, 1);
project.add_alternative('Jetty', 'Behind_stage_2',  1, inputs_stage_2, 2);
settings = project.run_settings('Jetty', 'Offshore_stage_1', 1, 'SP01234');
project.run('Jetty', 'Offshore_stage_1', settings);                      % stage 1 first
settings = project.run_settings('Jetty', 'Behind_stage_2', 1, 'SP01234');
[responses, info] = project.run('Jetty', 'Behind_stage_2', settings);    % forcing = stage 1 forcing, transmitted
```

#### Hotstart

`multiline` is a hotstart dependency (`forcing_build_fields` of `chess.Hotstart.dependency_fields`): a changed stage 1 stamp or geometry rebuilds the stage 2 forcing. A stage 2 run of a project plans its hotstart against the saved config of the same storm database and workflow (`'auto'`); `info.hotstart_level` tells what was reused (`'full'`, `'reuse_sampling'` or `'cold'`).

## Storm types and probabilities

- **XC** (extratropical): equally likely historical storms; the annual rate is `Nstm_XC / Nyrs_XC`.
- **TC** (tropical): synthetic storms with discrete storm weights (`prob_mass.TC_Freq`) from `CHS_Dependencies`.
- **CC**: both. Without `CHS_Dependencies` for the region, only XC runs.
