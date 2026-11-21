# Model Conventions

Rules that apply across the whole library. Most "unexpected" results trace back to one of these.

## Elevations and datums

- **Elevations are signed**, positive up, in the project datum: crest, toe, wall bottom, berm crest. A toe 1 m below datum zero is entered as `-1.0`, never as a depth of `1.0`. The code applies no `abs()`.
- **Depths are derived**: toe depth `h = SWL − toe_elevation`, freeboard `Rc = crest_elevation − SWL`. `h ≤ 0` is a dry toe; `Rc < 0` is a submerged crest.
- **Floodwall toe.** Without a toe berm (the current case: berms are hidden for levees, floodwalls and rubble mounds), the floodwall toe is `wall_bottom_elevation`. Wall height is `hw = crest_elevation − wall_bottom_elevation`.
- **Offshore elevation** (`offshore_elevation`) is the bed elevation offshore of the structure, positive up, in the CHS study datum. It comes from the CHS study grid point nearest the savepoint (stored in the storm database) or, when the database has none, from the PSE file. Every run stops early without one (`check_offshore_elevation.m`). It is used by [[Damaging Depth]] and shown on the PSE transect plot.
- **Datum consistency.** Storm water levels, tide predictions, sea level rise and structure elevations must all be in the same datum; CHESS adds them directly.

## Slopes

Input slopes are **cot(α)** (horizontal / vertical): `seaside_slope`, `leeside_slope`, `offshore_slope`, `nearshore_slope` (rubble mound), `berm_seaward_slope`. The equations use `tan(α) = 1/cot(α)`. The two seabed slopes have separate roles: `offshore_slope` feeds the damaging depth and the Goda breaking height; `nearshore_slope` (the slope in front of the toe) is the approach slope `tan m` of the rubble mound stone size ANN.

## Units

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
| `dt` | Time step of one Timeseries row (1 h) | Timeseries only (PROS/DET field `dt`; LCS Timeseries column 10). Peaks have no `dt` | Overtopping volumes `Q_vol` / `Q_vol_wave_ot` (`q·dt`), the LCS damage progression (waves per step) |
| `storm_duration` | Length of the whole event, one value per storm (repeated on every row of a Timeseries storm) | Peaks and Timeseries (PROS/DET field `storm_duration`; LCS Peaks column 10, Timeseries column 12; PROS-FB samples) | Dn50 ANN number of waves `storm_duration / Tm`, LCS Peaks reliability `Nz` |

The value of `storm_duration` is set when the forcing is built: `config.storm_duration` for Peaks, PROS-FB samples and Timeseries with `compute_storm_duration = 0` (default); with `compute_storm_duration = 1`, each Timeseries storm gets the SWL-hydrograph duration of its own storm database record (`timeseries_storm_durations.m`), the same in every PROS replicate and every LCS life cycle ([Storm duration](Rubblemound-Stability-ANN#storm-duration-compute_storm_duration)). The storm database holds no storm duration: the PROS and DET formatters and the LCS samplers attach it.

## Forcing adjustments

The adjustment step of the boundary conditions (`boundary_conditions_adjust.m`, step 3 of `call_chess_boundary_conditions.m`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)), run per dataset right after the uncertainty step. Applied by `adjust_project_forcing.m` in this order:

1. **Random tide** (`apply_random_tides`): each storm gets a random start hour in the hourly tide record, and the tide is added to its SWL. Peaks and Timeseries of the same storm get the same start hour.
2. **Sea level rise** (`swl_slr`): added to every SWL.
3. **Depth limitation** (`apply_depth_limitation`): at the toe depth `h` (from the SWL of steps 1 and 2), `Hm0_toe` is `Hm0_offshore` capped at `0.1·L·tanh(k·h)` (linear dispersion at `Tp`).
4. **Dry toe**: where `h ≤ 0`, `Hm0_toe` is **NaN** (not 0) when depth limitation is on. With `apply_depth_limitation = 0` `Hm0_toe` is left as it is and the responses themselves return NaN for `h ≤ 0`, so the outcome is the same.

`Hm0_offshore` itself is not changed by these steps. A multi-line stage 2 skips steps 1 and 2 (its forcing already holds stage 1's tides and sea level rise) and gets steps 3 and 4 at its own toe ([Multi-line transects](#multi-line-transects)).

## Offshore and toe wave heights

Every workflow carries two wave heights in its project forcing:

| Field | Depth limitation | Used by |
|---|---|---|
| `Hm0_offshore` | **No**: the storm database wave height, with forcing uncertainty applied | [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] (P1, P2, P3, pu) and [[Damaging Depth]], which apply their own Goda breaker limit |
| `Hm0_toe` | **Yes**, at the toe (steps 3 and 4 above) | Every other response: run-up, overtopping, armor stability (Dn50), wave transmission (`Kt`, `Hm0t`), z1%/u1%, nappe flow, LCS damage progression |

With `apply_depth_limitation = 0`, `Hm0_toe` equals `Hm0_offshore` (a dry toe is caught by the responses, rule 4 above). SWL and Tp keep a single field each, because depth limitation does not change them. In PROS, PROS-FB and DET the two heights are the fields `Hm0_offshore` and `Hm0_toe`; in LCS they are columns 7 and 6 of the life-cycle matrices ([[CHESS LCS]]).

## Storms without waves

A storm has no waves at the toe because its toe is dry (rule 4 above, `h ≤ 0`: `Hm0_toe` is NaN). The database itself never holds `Hm0 = 0`: the storm database curation floors every `Hm0 ≤ 0.01 m` to 0.01 m with the Wilson wind-sea period of that height (`Tp = 1.1·3.3·Hm0^0.63`, about 0.2 s), and the forcing uncertainty step applies the same floor after perturbing `Hm0_offshore` ([[Model Inputs]]).

In both cases the storm is **kept**:

- **Wave-driven responses** (run-up, overtopping, pressures, armor stability, nappe, and the transmission `Kt` / `Hm0t` of a dry toe) are **NaN**. A dry toe is `h = SWL − toe_elevation ≤ 0`, applied by every equation that takes the depth or by `compute_structure_response.m`: `R2p`, `R2p_SWL`, `q`, `q_wave_ot` (so the nappe, and `Q_vol`, which adds nothing for those rows), `Kt`, the Goda pressures, the Dn50 sizes and the damaging depth. The one wave response that is 0 rather than NaN is `Kt` for a wet toe without waves (`Hm0 = 0`).
- **Surge-only responses are still computed** for a wet toe, for example the SWL hazard curve and the forcing curves. The damaging depth is a wave-driven response (`DamDepthElev = SWL + 0.7·Ks·Hc`) and is NaN for a dry toe ([[Damaging Depth]]).
- Floodwall Goda pressures: every output (including the still-water terms) is NaN for a dry toe and for `Rc < 0` (SWL above the crest; the protected area filling is not modelled); P2dyn and P2total are also NaN at `Rc = 0`; see [[Goda Vertical Wall Pressures P1 P2 P3 Pu]]; nappe outputs are NaN wherever `q` is NaN.

## Forcing uncertainty

The uncertainty step of the boundary conditions (`boundary_conditions_uncertainty.m`, step 2 of `call_chess_boundary_conditions.m`), run per dataset before the adjustments. Only PROS (RB and FB) applies one, through `apply_uncertainty.m`.

- SWL and `Hm0_offshore` get absolute (`_u_a`) and relative (`_u_r`) uncertainty from the storm database's `db_info` (from `CHS_Dependencies` or entered manually). Tp gets a relative uncertainty derived from Hm0's: `√(1 + Hm0_u_r) − 1`.
- **Combined standard deviation.** The two terms are combined by `combined_uncertainty.m` (one function for the PROS replicates, the PROS-FB samples and the JPM confidence limits): with only the absolute term (`u_r = 0`) `σ = U_a`; with only the relative term (`u_a = 0`) `σ = |U_r·value|`; with both, `σ = 1/√(1/U_a² + 1/(U_r·value)²)`. A zero term means "not given": it does not collapse the band. The absolute term is `U_a` itself, not `U_a + value`, and `σ` is never negative.
- **Hm0 floor.** After the perturbation `Hm0_offshore ≤ 0.01 m` is set to 0.01 m with the Wilson period of that height (`floor_wave_height.m`), the same floor the storm database curation applies. NaN stays NaN.
- **Great Lakes (CHS-GLM, CHS-GLH):** the mean lake level (176.45 m, from `mean_lake_level.m` in `Common/`) is removed before SWL uncertainty is applied and restored afterwards, so the uncertainty applies to the **surge**, not to the total water level. This holds in `apply_uncertainty.m` and in the PROS-FB Monte Carlo. The same level is removed before PROS fits the SWL, `R2p_SWL` and `DamDepthElev` hazard curves ([[CHESS PROS]]).
- `Hm0_toe` gets no uncertainty of its own in the per-storm forcing: it is derived afterwards from the perturbed `Hm0_offshore` by the forcing adjustments.
- **DET** applies no uncertainty: it uses the forcing as recorded.
- **LCS** applies none yet: there is no LCS forcing uncertainty scheme. The uncertainty step is a placeholder hook for one and returns the life cycles untouched.
- A **multi-line stage 2** adds none: its forcing already holds stage 1's.

### PROS replicates and the z = 0 column

PROS does not draw random numbers for the forcing uncertainty. Each storm is copied into one column per z-score of a fixed standard-normal table, and every column gets the same z-score across all storms:

| Storm type | File | Columns | z = 0 column |
|---|---|---|---|
| XC | `discrete_norm_20.txt` | 21 | 11 |
| TC | `discrete_norm_444.txt` | 445 | 223 |

Both files are in `Common/` and are read only through `discrete_standard_normal_scores(storm_type)`.

The z-scores are sorted with **z = 0 in the middle**. The z = 0 column has no uncertainty (the database values, after the forcing adjustments):

- It is **excluded from all statistics**: hazard curve fits, JPM's internal discretization and the Run Sample overlay see 20 (XC) or 444 (TC) replicates.
- It provides the **deterministic values**: the `SWL`, `Tp` and `Hm0_offshore` forcing hazard curves, the transmitted wave height `Hm0t` in PROS-RB and the Storm Values overlay read it. It replaces the former `SWL_no_rep`, `Hm0_no_rep` and `Tp_no_rep` fields, which were removed. The `Hm0_toe` forcing hazard curve is the exception: like a toe response, it is fitted from the replicates, with the z = 0 column dropped.

`replicate_z0_col.m` gives the index of the z = 0 column and `drop_z0.m` removes it (both in `Common/`); no other code knows where it is. An even column count is an error, so PROS results saved with the older 20/444 columns must be re-run ([[CHESS PROS]]).

## Multi-line transects

A **multi-line transect** is two structures in line on one profile: a **stage 1** rubble mound facing the sea and a **stage 2** structure of any type (levee, floodwall or rubble mound) behind it. Stage 2 is forced by what passes stage 1, not by the storm database directly. Multi-line transects are set up in the GUI ([GUI Walkthrough](GUI-Walkthrough#multi-line-transects)); the config fields are in [config_reference](config_reference#multi-line-transect-stage-2).

**Stage 2 forcing.** Stage 2 starts from stage 1's saved, adjusted project forcing for the same storm database, workflow, data types and storm type (`apply_stage1_transmission.m`, the stage 2 branch of the build step of `call_chess_boundary_conditions.m`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)):

| Stage 2 field | Value |
|---|---|
| `Hm0_offshore` | Stage 1 `Hm0_toe` × `Kt`, with `Kt` from the EurOtop transmission formula (eq. 4.7, [[EurOtop Wave Transmission Kt]]) and stage 1's saved geometry: `Rc` = stage 1 crest − SWL, `B` = stage 1 crest width, tan α = 1 / stage 1 seaside slope. This is stage 1's transmitted wave height `Hm0t`, computed for every replicate (z = 0 included), every life-cycle row and every time step from that replicate's own `Hm0_toe` |
| `Hm0_toe` | Stage 2 `Hm0_offshore` after depth limitation at the stage 2 toe (`adjust_wave_height.m`; floodwall without a toe berm: the wall bottom), following stage 2's `apply_depth_limitation`; NaN where the stage 2 toe is dry |
| `SWL`, `Tp`, `wDir`, `dt`, `storm_duration` | Stage 1's values, unchanged |
| Storms, life cycles, replicates | Stage 1's, unchanged |

Stage 1's forcing already holds its forcing uncertainty, random tides and sea level rise, so stage 2 **samples nothing and adds nothing**: the build step does no sampling, and the uncertainty and adjustment steps (random tides, sea level rise) do nothing for a stage 2. The stage 2 inputs that describe that forcing (`storm_duration`, the LCS life-cycle settings, `swl_slr`, the tide settings) are copied from the stage 1 run.

**Stage 2 offshore end.** The offshore end of the stage 2 transect is the stage 1 toe: `offshore_elevation` is stage 1's `toe_elevation` (`offshore_elevation_source = 'stage 1 toe'`) and `offshore_slope` is stage 1's `offshore_slope`. They are never taken from the storm database grid. They feed the stage 2 damaging depth and the Goda breaker limit, as for a single-line PSE.

**Workflows.** Every workflow works on a stage 2: PROS-RB, PROS-FB, DET and LCS (Peaks and Timeseries). In PROS the stage 2 forcing hazard curves describe the waves reaching stage 2 (the `Hm0_offshore` curve is labelled "Hm0 (offshore, behind `<stage 1>`)"); the open-sea forcing curves stay with stage 1. PROS-FB builds its stage 2 responses from these curves.

**Run order.** Stage 2 needs a completed stage 1 run of the same storm database and workflow, with the storm type and every data type stage 2 asks for; otherwise the run stops (`multiline_stage2_config:noStage1Run` / `stage1Mismatch`). Stage 2 records the build stamp of stage 1's forcing, so re-running stage 1 (or changing its geometry) marks stage 2's inputs as changed, and the next stage 2 run rebuilds its forcing from the new stage 1 forcing ([[Hotstart Levels]]). In the GUI, a stage 1 re-run that changes what stage 2 is built from asks first and deletes the stage 2 results of the same storm database and workflow ([Re-running stage 1](GUI-Walkthrough#re-running-stage-1)).

**Limits of the coupling:**

- **No ponding or setup** between the stages: stage 2 sees stage 1's SWL.
- **No distance** between the stages: the waves reach stage 2 as they leave stage 1. The gap in the GUI's in-line plot is for display only.
- **Tp and wave direction are unchanged** by the transmission (open item for the team).
- **`Hm0t = 0` is a valid result**: the waves are fully dissipated (`Kt = 0`). Stage 2 then gets `Hm0 = 0`: its wave-driven responses are NaN. A dry stage 1 toe gives `Kt = NaN`, so stage 2 `Hm0_offshore` and `Hm0_toe` are NaN on those rows ([Storms without waves](#storms-without-waves)).
- No check that the stage 2 toe is deeper than the stage 1 toe.

### Running a multi-line stage 2 from scripts

The coupling is set up by the GUI only: `call_input_parser.m` always returns a single-line run (`config.multiline = []`). A script can run a stage 2 by doing by hand what the GUI does:

> **Warning:** In scripts, following these steps and cautions is the user's responsibility; the library does not check them for you.
> - **Use a fresh `case_name` for stage 2,** or delete that case's earlier single-line run files first. Otherwise a `full` hotstart can silently reuse uncoupled forcing and skip the wave transmission ([Hotstart in scripts](#hotstart-in-scripts)).
> - **If `call_chs_data_formatter` builds or rebuilds the storm database** in the stage 2 script, call `multiline_stage2_config` again afterwards. The rebuild resets `offshore_elevation` to the study grid value.
> - **Stale stage 2 results are not detected or deleted for you.** When stage 1 is re-run with changed forcing or geometry, re-run or delete the stage 2 results yourself (same rules as [Re-running stage 1](GUI-Walkthrough#re-running-stage-1)).

1. **Run stage 1** as usual ([Getting Started](Getting-Started#running-with-the-library)) for the storm database and workflow stage 2 will use. Stage 1 must be a rubble mound (structure type 3), run with the storm type and every data type stage 2 will request. The GUI also forces `compute_wave_transmission = 1` on stage 1, so its own results include the transmitted wave height `Hm0t`; the coupling itself computes `Kt` from stage 1's saved geometry and does not need that switch.
2. **Point stage 2 at stage 1.** Stage 2 must share stage 1's `outfolder`, `project_name`, `struc_id` (PSE), `workflow` and storm database (`storm_db`, or `region` + `sp_ID`), so that `chess_paths.m` finds stage 1's run files; only `case_name` differs. After `call_input_parser`, set `config.multiline = struct('stage1_alt', '<stage 1 case_name>')`.
3. **Couple** with `[config, structure] = multiline_stage2_config(config, structure)`. It must come after `finalize_config.m` and the storm database details (both run inside `call_input_parser`) and before `check_offshore_elevation.m` (run inside `call_chs_data_formatter`). It replaces:
   - the fields of `multiline_inherited_fields.m` (`storm_duration`, `compute_storm_duration`, `mcs_nYears`, `mcs_nLC`, `lcs_restrict_sampling_rate`, `lcs_effective_sampling_rate`, `lcs_convergence_results`, `swl_slr`, `apply_random_tides`, `tide_file`, `tide_indx_xc`, `tide_indx_tc`, `tide_indx_cc`) with stage 1's values; fields stage 1's config lacks are skipped;
   - `offshore_elevation` with stage 1's `toe_elevation` (`offshore_elevation_source = 'stage 1 toe'`), and `offshore_slope` with stage 1's `offshore_slope`, on `config` and (slope) on `structure`;
   - `config.multiline.stage1_stamp` (stage 1's `forcing_stamp`) and `config.multiline.stage1_structure` (stage 1's crest elevation, crest width, seaside slope, toe elevation, offshore slope).

   It stops with `multiline_stage2_config:noStage1Run` when stage 1 has no completed run for this storm database and workflow, and with `multiline_stage2_config:stage1Mismatch` when that run is not a rubble mound, used another storm type or lacks a requested data type.
4. **Run the usual pipeline.** `call_chess_boundary_conditions` sees `config.multiline` and its build step (step 1) builds the forcing from stage 1's saved `<db>_<WF>_project_forcing.mat`: `Hm0_offshore` = stage 1 `Hm0_toe` × `Kt`, then depth limitation at the stage 2 toe for `Hm0_toe`. Its uncertainty and adjustment steps (2 and 3) do nothing for a stage 2, and step 4 stamps and saves the stage 2 forcing as usual.
5. **Keep stage 2 current yourself.** Nothing deletes stage 2 results when stage 1 is re-run from a script. The rule the GUI applies tells when they are stale ([Re-running stage 1](GUI-Walkthrough#re-running-stage-1)): a stage 1 re-run whose forcing is rebuilt (coldstart or any hotstart level but `full`), or a `full` re-run with a changed crest elevation, crest width, seaside slope, offshore slope or toe elevation. Delete or re-run those stage 2 results.

```matlab
% Stage 2 of stage 1 'Jetty_stage_1' (same outfolder, project, PSE, workflow and storm DB)
[config, structure]            = call_input_parser(stage2_input_file);
config.multiline               = struct('stage1_alt', 'Jetty_stage_1');
[config, structure]            = multiline_stage2_config(config, structure);
[storm, ~, prob_mass, config]  = call_chs_data_formatter(config);                            % loads the storm DB
[project_forcing, config]      = call_chess_boundary_conditions(config, storm, prob_mass, structure); % stage 1 forcing, transmitted
Resp = call_project_response(config, project_forcing, structure);
```

#### Hotstart in scripts

`multiline` is a hotstart dependency (`forcing_build_fields` in `hotstart_dependency_fields.m`): a changed stage 1 stamp or geometry rebuilds the stage 2 forcing. In a script, though, the hotstart level is resolved inside `call_input_parser`, before step 3, while `config.multiline` is still `[]`. It then differs from the coupled `multiline` saved with the previous stage 2 run, so a script stage 2 rebuilds its forcing from stage 1's on every run (level `reuse_sampling`). The exception is a case folder whose saved run is single-line (for example, the same `case_name` first run without coupling): both sides are `[]`, a `full` hotstart can reuse that single-line forcing and the transmission is skipped. Use a fresh `case_name`, or delete that run's files, before coupling it.

If step 2 has to build or rebuild the storm database (it does not when stage 1 used it), the database details are applied again and `offshore_elevation` returns to the study grid value; call `multiline_stage2_config` again after `call_chs_data_formatter` in that case.

## Storm types and probabilities

- **XC** (extratropical): equally likely historical storms; the annual rate is `Nstm_XC / Nyrs_XC`.
- **TC** (tropical): synthetic storms with discrete storm weights (`prob_mass.TC_Freq`) from `CHS_Dependencies`.
- **CC**: both. Without `CHS_Dependencies` for the region, only XC runs.
