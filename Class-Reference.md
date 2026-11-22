# Class Reference

The public API of the `chess` package (`CHESS_Library/+chess`) of CHESS v3. Every class and function is called as `chess.<name>` after `addpath('CHESS_Library'); chess_setup_path;` ([[Getting Started]]). `help chess.<name>` shows the same help in MATLAB. How the classes work together: [[Model Architecture]]. Fields of `config`: [[config_reference]].

Only public properties and methods are listed. Protected and private members are named only where they explain a behavior (for example `build_storm_forcing`, which each model child supplies).

## Contents

- [chess.Model](#chessmodel) and its children [chess.Model.Pros](#chessmodelpros), [chess.Model.Deterministic](#chessmodeldeterministic), [chess.Model.LifeCycle](#chessmodellifecycle)
- [chess.ProtectionSystem](#chessprotectionsystem) and its children [Levee](#chessprotectionsystemlevee), [Floodwall](#chessprotectionsystemfloodwall), [RubbleMound](#chessprotectionsystemrubblemound)
- [chess.ExtremeValueAnalysis](#chessextremevalueanalysis) and its children [JointProbabilityMethod](#chessextremevalueanalysisjointprobabilitymethod), [ProbabilisticSimulationTechnique](#chessextremevalueanalysisprobabilisticsimulationtechnique)
- [chess.CoastalHazardSystem](#chesscoastalhazardsystem)
- [chess.Hotstart](#chesshotstart)
- [chess.Project](#chessproject)
- [Function packages](#function-packages)

Conventions: `Hm0_toe` is the significant wave height at the structure toe, `Hm0_offshore` the height before depth limitation, `Tp` the peak period, `SWL` the still water level. Lengths are in metres, elevations in the study datum (positive up), times in seconds unless a method says days. `config`, the forcing, the responses and every saved `.mat` are SI ([`unit_system`](config_reference#input-validation)).

---

## chess.Model

Abstract handle class: one CHESS run. It owns the pipeline (storm database, forcing, responses) and the order of the steps; the calculations are done by the objects it holds and by the function packages. Do not construct it directly: `chess.Model.create` returns the child of the workflow.

`model = chess.Model.create(input_file)` then `model.run()`, or step by step ([[Getting Started]]).

**Properties**

| Property | Meaning |
|---|---|
| `config` | Run configuration, plain struct ([[config_reference]]) |
| `protection_system` | A `chess.ProtectionSystem` child (geometry and responses) |
| `storm_database` | A `chess.CoastalHazardSystem` (`[]` when the storm data is passed to `build_forcing`) |
| `hotstart` | The `chess.Hotstart` of the run |
| `paths` | Dependent, read-only: output folders and files from `chess.ProjectPaths.build(config)` |

**Static methods**

| Method | Does | Output |
|---|---|---|
| `model = chess.Model.create(source)` | Sets up a run. `source`: input file (`.xlsx`/`.csv`), config struct (SI) or a saved run file (`<db>_<workflow>_config_file.mat`). Reads and validates the inputs, checks the storm data given in `chs_zip`, prepares the folders, applies the configuration rules, resolves the hotstart level, builds the protection system, saves the config file | The model of `config.workflow` |
| `model = chess.Model.for_workflow(config, protection_system, storm_database)` | The model of a ready config (no parsing, no disk writes). `protection_system` may be a `chess.ProtectionSystem` or a structure struct; `storm_database` is optional | `Pros`, `Deterministic` or `LifeCycle` |
| `workflows = chess.Model.workflows(workflow_number)` | Table of the workflows: `number`, `folder`, `wflow_name` (1 `PROS`/`PROS-RB`, 2 `DET`/`DET`, 3 `LCS`/`LCS`, 4 `PROS`/`PROS-FB`). Without input the 4x1 table; an unknown number raises `chess:Model:unknownWorkflow` | struct array |
| `rules = chess.Model.input_rules(workflow)` | Input rules (`chess.Config.input_rule`) of the run settings and of the workflow, checked by `chess.Config.validate` | struct array |
| `config = chess.Model.apply_storm_database_info(db_info, config)` | Copies the storm database details (bias and uncertainty, XC record, build date, offshore elevation) into `config` | config |
| `chess.Model.check_offshore_elevation(config)` | Returns when `offshore_elevation` is a finite scalar; else raises `chess:Model:missingOffshoreElevation` | none |
| `[config, structure] = chess.Model.couple_to_stage1(config, structure)` | Couples a multi-line stage 2 run to its stage 1 run (errors `chess:Model:noStage1Run`, `chess:Model:stage1Mismatch`) | config, structure |
| `fields = chess.Model.multiline_inherited_fields()` | Config fields stage 2 takes from stage 1 | cellstr |

**Methods**

| Method | Does | Output |
|---|---|---|
| `[responses, forcing] = model.run()` | `prepare_storm_database`, `build_forcing`, `compute_responses` in this order | responses, forcing |
| `model.prepare_storm_database()` | Keeps a storm database that covers the request, else builds it from the CHS input (`chess.CoastalHazardSystem.build`), discards the saved forcing of the run and copies the database details into `config`; then checks the offshore elevation | none |
| `forcing = model.build_forcing(storm, prob_mass, progress_function)` | Step 0 saved forcing (hotstart), 1 build, 2 uncertainty (PROS), 3 adjustments (random tide, sea level change, toe wave height), 4 stamp and save. All inputs optional: `storm`, `prob_mass` replace the storm database; `progress_function(step, message)` receives steps 0-4 | `forcing.<Peaks\|Timeseries>.<Default\|WLP\|WHP>.<XC\|TC\|CC>` |
| `responses = model.compute_responses(forcing)` | Computes the responses of every requested dataset with the workflow of the model, saves them (`Resp`) and exports the tables | `responses.<Peaks\|Timeseries>.<dataset>...` |
| `export_folder = model.export_results(responses)` | Writes the result tables as CSV and the config as JSON to `<workflow folder>\Export` (`chess.Export.results`); without `responses` the saved responses file is used; a failure warns (`chess:Model:exportFailed`) | folder (char) |
| `responses = model.compute_hydraulic_responses(forcing, storm_maxima)` | Structure responses of one forcing dataset with the protection system and the switches of `config`. `storm_maxima = true` keeps only the PROS-fitted responses as per-storm maxima | struct |

Each child supplies `build_storm_forcing(storm, prob_mass)` (lay out the storms for the workflow) and `dataset_responses(forcing, data_type, dataset_name)` (responses of one dataset); both are protected and called by the methods above. The children also have the static `workflow_input_rules()`.

### chess.Model.Pros

`chess.Model.Pros(config, protection_system, storm_database)`; created by `chess.Model.create` for `workflow` 1 (PROS-RB, response based) and 4 (PROS-FB, frequency based). Forcing: replicates per storm (XC 21 columns, TC 445, z = 0 in the middle) with forcing uncertainty applied (`chess.ExtremeValueAnalysis.apply_uncertainty`). Responses: hazard curves with confidence limits ([[CHESS PROS]]).

| Method | Does | Output |
|---|---|---|
| `hazard_curves = model.response_based_hazard_curves(responses, probability_mass, outPath)` | Fits the hazard curve of every response, storm type by storm type: XC with `chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique`, TC with `JointProbabilityMethod`, then CC (`combine_hazard_curves`) when both are given. `responses.<XC\|TC>.<response>`: storms x replicates of per-storm maxima; `probability_mass`: TC probability masses (`[]` without TC); `outPath` optional | struct with fields `XC`, `TC`, `CC`, each a struct array with one entry per response (`var`, `CL`, `x_plot`, `y_plot`, `x_table`, `y_table`, `x_table_ARI`, `POT`, `x_grid`, `y_grid`, ...) |
| `cc_curves = model.combine_hazard_curves(tc_curves, xc_curves)` | Combines the TC and XC curve entries of each response (`chess.ExtremeValueAnalysis.combine_storm_hazards`) | CC entries |
| `fb_curve = model.frequency_based_hazard_curves(hazard_curves, storm_type, response_name)` | Frequency-based hazard curve of one response from saved forcing hazard curves | curve entry |

### chess.Model.Deterministic

`chess.Model.Deterministic(config, protection_system, storm_database)`; `workflow` 2. No replicates, no uncertainty, no hazard curves ([[CHESS DET]]). It has no public methods beyond `chess.Model`. Responses per storm type: `storm_id`, `h`, `Rc`, every response as a full history, `Max` (one value per storm) and `Max_time`.

### chess.Model.LifeCycle

`chess.Model.LifeCycle(config, protection_system, storm_database)`; `workflow` 3. The forcing is a set of Monte Carlo life cycles (XC by record rate and Gaussian copula, TC by probability masses). For a rubble mound the responses add armor reliability (Peaks) and damage progression (Timeseries) ([[CHESS LCS]]).

| Method | Does | Output |
|---|---|---|
| `[PF_Summary, Reliab_Summary] = model.armor_reliability(life_cycles)` | Reliability and probability of failure of the armor over Peaks life cycles of one storm type (`nLC x 1` cell of matrices, columns by `chess.Common.lcs_columns`). A storm fails when its stability margin is negative; a dry toe is not a failure | tables (mean, confidence limits, standard deviation; Overall, Seaside, Leeside) |
| `results = model.damage_progression(life_cycles)` | Armor damage accumulated row by row over Timeseries life cycles, with and without repairs (`csr_*` inputs) | struct: `S_seaside_no_repairs`, `S_leeside_no_repairs`, `S_seaside_with_repairs`, `S_leeside_with_repairs`, `Seaside_Repair_Indexes`, `Leeside_Repair_Indexes`, `stats`, `Repairs_Stats` (or the repair counts when `csr_apply_structure_repair` is 0), `Reliability_Seaside`, `Reliability_Leeside`, `Smax`, `LSmax`, `SPcurves`, `LSPcurves`, `diagnostics` |
| `reuse = chess.Model.LifeCycle.reference_reuse(config)` (static) | Which storm types reuse the sampling seed of a reference case or of the case itself | struct |
| `mode = chess.Model.LifeCycle.sampling_mode(config)` (static) | Effective sampling mode of a run (`lcs_effective_sampling_rate`, else `lcs_restrict_sampling_rate`) | 0 or 1 |
| `checks = chess.Model.LifeCycle.convergence_checks(config, prob_mass, stm_types, quiet)` (static) | Convergence check of the number of life cycles per storm type | struct per storm type |
| `res = chess.Model.LifeCycle.convergence_check(lambda, N, nLC, tol, c, p, stm_type, quiet)` (static) | Life cycles needed for converged storm counts | struct |
| `[Smax, SPcurves, yBox] = chess.Model.LifeCycle.yearly_curve(data, resp_vec, nYears, p)` (static) | Yearly mean and percentiles of life-cycle storm maxima | arrays |

---

## chess.ProtectionSystem

Abstract class (value class): the protection system element (PSE), a 1-D transect. The object holds the geometry; every response method takes forcing arrays of one size and returns arrays of that size. A dry toe (`SWL - toe_elevation <= 0`) gives NaN for every wave-driven response.

`pse = chess.ProtectionSystem.create(pse_inputs)` builds the child of `pse_inputs.struc_type` (1 levee, 2 floodwall, 3 rubble mound) from a config or a saved structure struct (`to_struct`).

**Properties (all children)**

| Property | Meaning | Units |
|---|---|---|
| `crest_elevation` | Crest elevation (floodwall: top of wall) | m |
| `crest_width` | Crest width (floodwall: wall thickness) | m |
| `toe_elevation` | Toe elevation | m |
| `roughness_ifactor` | Surface roughness influence factor (`> 1` = grass) | - |
| `water_density` | Water density | kg/m^3 |
| `gravity_constant` | Gravity | m/s^2 |
| `offshore_slope` | Offshore slope, cot(alpha): damaging depth, floodwall Goda breaking height | - |
| `offshore_elevation` | Elevation of the offshore end of the transect (set by the model; `[]` until then) | m |
| `offshore_elevation_source` | Where `offshore_elevation` comes from (`'Storm DB grid'`, `'config'`, `'stage 1 toe'`) | text |
| `multiline_stage` | 0 single line, 1 offshore line (stage 1), 2 line behind (stage 2) | - |
| `structure_type` (constant) | 1 levee, 2 floodwall, 3 rubble mound | - |
| `structure_name` (constant) | `'levee'`, `'floodwall'`, `'rubblemound'` | text |

**Methods (all children)**

| Method | Does | Output |
|---|---|---|
| `rules = chess.ProtectionSystem.input_rules(struc_type)` (static) | Input rules of the structure type (geometry, properties, response switches) for `chess.Config.validate` | struct array |
| `pse = chess.ProtectionSystem.create(pse_inputs)` (static) | See above; errors `chess:ProtectionSystem:unsupportedStructureType`, `chess:ProtectionSystem:missingInput` | child object |
| `[R2p, R2p_SWL, q, q_overflow, q_wave_ot] = pse.runup_and_overtopping(Hm0_toe, Tp, SWL)` | EurOtop 2% run-up and mean overtopping discharge. `R2p` elevation [m], `R2p_SWL` above SWL [m], `q` total, `q_overflow`, `q_wave_ot` [m^3/s/m] | arrays |
| `Q_vol = pse.overtopping_volume(q, dt, step)` | Running overtopping volume of a hydrograph: sum of `q*dt` down the rows, restarting where `step == 0`. `dt` [days] | [m^3/m] |
| `[Hm0_transmitted, Kt] = pse.transmitted_wave_height(Hm0_toe, Tp, SWL)` | Wave height behind the structure and transmission coefficient (EurOtop) | [m], [-] |
| `[damaging_depth_elevation, depth_above_offshore] = pse.damaging_depth(Hm0_offshore, Tp, SWL, Ks)` | Damaging depth elevation and depth above the offshore end; needs `offshore_elevation` (`Ks` = `compute_damaging_depth_Ks`) | [m] |
| `ax = pse.plot_geometry(ax)` | Draws the transect (SI) | axes |
| `structure = pse.to_struct()` | Geometry as the plain struct saved with a run (`chess.ProtectionSystem.create(structure)` rebuilds the object) | struct |

### chess.ProtectionSystem.Levee

`chess.ProtectionSystem.Levee(pse_inputs)`; `structure_type = 1`. Extra properties: `seaside_slope`, `leeside_slope` (cot(alpha), -). No further methods.

### chess.ProtectionSystem.Floodwall

`chess.ProtectionSystem.Floodwall(pse_inputs)`; `structure_type = 2`. Extra property: `wall_bottom_elevation` [m] (the wall sits on it: `toe_elevation` is set to it).

| Method | Does | Output |
|---|---|---|
| `[pressures, eta_star] = pse.wall_pressures(Hm0_offshore, Tp, SWL, p1, distribution)` | Goda wave pressures (design wave `1.8*Hm0_offshore`, normal incidence). `p1` optional (given `p1` [Pa], e.g. a hazard curve; default `[]` computes it); `distribution` optional (`true`: every pressure, `false`: `p1` only) | `pressures` struct [Pa]: `p1`, `p2dyn`, `p2sta`, `p2total`, `p3dyn`, `p3sta`, `p3total`, `pu`; `eta_star` run-up height on the wall [m] |
| `nappe = pse.nappe_jet(Hm0_toe, SWL, q)` | Overtopping nappe geometry and jet behind the wall; NaN where `q` is NaN | struct: `X_low`, `theta_low`, `X_up`, `theta_up`, `Bx`, `X_c_surge`, `theta_center`, `Bjet`, `Vjet`, `Fjet` |

### chess.ProtectionSystem.RubbleMound

`chess.ProtectionSystem.RubbleMound(pse_inputs)`; `structure_type = 3`. Reads the empirical armor coefficients from `CHESS_empirical_coefficients.txt` (next to the class file). Armor periods come from `Tp`: `Tm = Tp/1.2`, `T_m-1,0 = Tp/1.1`.

| Extra property | Meaning | Units |
|---|---|---|
| `seaside_slope`, `leeside_slope` | Slopes, cot(alpha) | - |
| `nearshore_slope` | Nearshore slope in front of the toe, cot(alpha); the approach slope of the stone size ANN is `tan_m = 1/nearshore_slope` | - |
| `armor_delta` | Relative buoyant density of the armor stone | - |
| `seaside_mass`, `leeside_mass` | Median armor stone mass | kg |
| `cem_P` | Notional permeability | - |
| `seaside_design_S`, `leeside_design_S` | Design (service limit) damage | - |
| `seaside_S_uls`, `leeside_S_uls` | Ultimate limit damage | - |
| `dn50_use_legacy_model` | 1 = legacy Melby (seaside) / Van Gent (leeside) equations instead of the ANN (default 0) | 0/1 |
| `dn50_legacy_submerged_correction` | 1 = submerged crest correction of the legacy equations (default 0) | 0/1 |

| Method | Does | Output |
|---|---|---|
| `[Dn50_seaside, Dn50_leeside] = pse.stone_sizes(Hm0_toe, Tp, SWL, storm_duration)` | Armor stone size for the design damage; ANN (`chess.Equations.ann_rubblemound_stability`) or legacy equations; NaN outside the validity rules. `storm_duration` [days] | [m] |
| `Dn50 = pse.seaside_stone_size(Hm0_toe, Tp, SWL, storm_duration)`, `pse.leeside_stone_size(...)` | One side of `stone_sizes` | [m] |
| `[S, S_zero] = pse.seaside_armor_damage(Hm0_toe, Tp, SWL, dt, previous_damage, first_damaging_storm, cutoff_offset)` | Seaside damage after one forcing row (Melby). `dt` [days]; `first_damaging_storm` true selects the initiation coefficient; `cutoff_offset` `[]` = no cutoff correction | S [-], damage of the row from zero |
| `[S, crest_velocity] = pse.leeside_armor_damage(Hm0_toe, Tp, SWL, dt, previous_damage, previous_crest_velocity, cutoff_offset)` | Leeside damage after one row | S [-], u1% [m/s] |
| `[runup, crest_velocity] = pse.leeside_crest_velocity(Hm0_toe, Tp, SWL)` | Run-up z1% and crest velocity u1% exceeded by 1 percent of the waves | [m], [m/s] |
| `margin = pse.seaside_stability_margin(Hm0_toe, Tp, SWL, storm_duration)`, `pse.leeside_stability_margin(...)` | Armor stability limit state (resistance - loading); `margin < 0` is a failure; NaN on a dry toe | [-] |

---

## chess.ExtremeValueAnalysis

Abstract class (value class): hazard curves of a response. The object holds the settings, given as name-value pairs of the property names: `jpm = chess.ExtremeValueAnalysis.JointProbabilityMethod('use_aep', 1, 'confidence_limits', [16 84])`. `compute_hazard` returns the hazard struct and, as second output, the fitted object, whose `exceedance_at_grid` inverts the curve at given response levels. An unknown setting raises `chess:ExtremeValueAnalysis:unknownSetting`.

**Properties (all children)**

| Property | Meaning | Default |
|---|---|---|
| `use_aep` | 1 = annual exceedance probability, 0 = annual exceedance frequency | 0 |
| `confidence_limits` | Confidence limits [percent], 1 to 4 values | `[]` (`DEFAULT_CONFIDENCE_LIMITS`, `[2.28 15.87 84.13 97.72]`) |
| `sea_level_change` | Sea level change already inside the response [m] | 0 |
| `flag_value` | Response value marking invalid records | `[]` |
| `print_progress` | 1 = print the steps | 0 |
| `create_plots`, `output_folder` | 1 = save the figure and output `.mat` to `output_folder` | 0, `''` |
| `y_axis_label`, `y_axis_limits`, `y_log_scale` | Figure settings | `''`, `[]`, 0 |

| Method | Does | Output |
|---|---|---|
| `x_grid = fitted.exceedance_at_grid(levels)` | Exceedance of response levels on the fitted curve (use the second output of `compute_hazard`) | AEF (AEP when `use_aep = 1`), `numel(levels) x number_of_CLs` |
| `[hazard, fitted] = obj.compute_hazard(response, ...)` (abstract) | Hazard curve; see the children | struct, object |
| `obj.plot_hazard_curve(hazard)` (abstract) | Saves the figure of a hazard curve | none |
| `[aep_out, combined_aep] = chess.ExtremeValueAnalysis.combine_storm_hazards(tc_prob, xc_prob, xc_resp_vector, aep_list, log_scale, prc, u_a, resp_var)` (static) | Combined (CC) response at given AEPs from TC and XC | arrays |
| `sigma = chess.ExtremeValueAnalysis.combined_uncertainty(value, absolute_uncertainty, relative_uncertainty, treatment, tide_uncertainty)` (static) | Standard deviation of a value from its absolute, relative and tide uncertainty | array |
| `value = chess.ExtremeValueAnalysis.apply_uncertainty(value, absolute_uncertainty, relative_uncertainty, z_scores, option_name, partition)` (static) | Adds the combined uncertainty to a value, scaled by z-scores | array |
| `[absolute_uncertainty, relative_uncertainty] = chess.ExtremeValueAnalysis.uncertainty_after_partition(absolute_uncertainty, relative_uncertainty)` (static) | Uncertainty left after the first uncertainty partition (`sqrt(U^2 - p^2)`) | scalars |
| `aef = chess.ExtremeValueAnalysis.aep_to_aef(aep)`, `aep = chess.ExtremeValueAnalysis.aef_to_aep(aef)` (static) | Probability / frequency conversion | array |
| `table_x = chess.ExtremeValueAnalysis.hazard_table_probabilities(use_aep)` (static) | Probability list of the hazard tables | array |
| `aef = chess.ExtremeValueAnalysis.hazard_plot_frequencies()` (static) | AEFs of the plotted hazard curves | array |
| `aef = chess.ExtremeValueAnalysis.exceedance_at_response(curve_aef, curve_response, levels)` (static) | Exceedance of response levels on hazard curves (curve inversion) | array |

### chess.ExtremeValueAnalysis.JointProbabilityMethod

`chess.ExtremeValueAnalysis.JointProbabilityMethod(name, value, ...)`. Tropical storms: the hazard curve is the cumulative sum of the storm probability masses over the responses sorted from largest to smallest ([[CHESS JPM]]).

| Extra property | Meaning | Default |
|---|---|---|
| `integration_method` | 1 = responses as given (PCHA ATCS), 2 = replicates of the first uncertainty partition added here (PCHA ITCS) | 1 |
| `uncertainty_treatment` | `'combined'`, `'relative'` or `'absolute'` | `'combined'` |
| `tide_application` | 0 no tides, 1 tide in the confidence limits, 2 tide added to the response | 0 |
| `use_skew_tides` | 1 = skew tides per storm (`tide_application` 2) | 0 |
| `tide_std` | Tide standard deviation [m] | 0 |

| Method | Does | Output |
|---|---|---|
| `[hazard, jpm] = jpm.compute_hazard(response, probability_mass, absolute_uncertainty, relative_uncertainty, skew_tides, label)` | `response`: response of each storm; `probability_mass`: discrete storm weight of each storm; the uncertainties are scalars (response units, -); `skew_tides` [m] and `label` optional | `hazard`: `staID`, `HC_plt`, `HC_tbl`, `HC_plt_x`, `HC_tbl_x`; `jpm`: the fitted method |
| `jpm.plot_hazard_curve(hazard)` | Saves `JPM_HC_<label>_<method>.png` under `<output_folder>/JPM_outputs` | none |

### chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique

`chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique(name, value, ...)`. Extratropical storms: a generalized Pareto distribution above a threshold chosen on the mean residual life, bootstrapped; empirical below the threshold ([[CHESS PST]]).

| Extra property | Meaning | Default |
|---|---|---|
| `data_type` | `'POT'` (response = peaks over threshold) or `'Timeseries'` | `'POT'` |
| `record_years` | Record length [years] (`'POT'`) | `[]` |
| `event_rate` | Target events per year (`'Timeseries'`) | `[]` |
| `time_lag_hours` | Inter-event time [hours] (`'Timeseries'`) | 0 |
| `threshold_criterion` | GPD threshold selection: 1 sample intensity, 2 weighted mean square error | 2 |
| `apply_gpd_to_small_sample` | 1 = force the GPD fit, 0 = empirical curve for small samples | 1 |
| `bootstrap_simulations` | Bootstrap simulations (at least 100) | 100 |
| `use_skew_tides`, `skew_tide_model` | 1 = skew tides through the regression model | 0, `[]` |

| Method | Does | Output |
|---|---|---|
| `[hazard, pst] = pst.compute_hazard(response, time, response_with_tides, label)` | `response`: peaks over threshold or the response series; `time` [datenum, days] needed for `'Timeseries'`; `response_with_tides` (`use_skew_tides`) and `label` optional | `hazard`: `staID`, `RL`, `POT`, `MRL_output`, `HC_plt`, `HC_tbl`, `HC_emp`, `Warning`, `ME`, `HC_plt_x`, `HC_tbl_x`; `pst`: the fitted method |
| `pst.plot_hazard_curve(hazard)` | Saves the figures under `<output_folder>/PST_outputs` | none |
| `[POTout, Threshold] = chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique.peaks_over_threshold(time, response, time_lag_hours, event_rate, record_years)` (static) | Peaks over threshold of a response time series | peaks, threshold |

---

## chess.CoastalHazardSystem

Handle class: the storm database of a Coastal Hazards System (CHS) savepoint. The object is a light description of the storm data input and its database file; the data itself (`storm`, `prob_mass`) is saved to `database_file` by `build` and returned by `read`, never kept on the object.

`chs = chess.CoastalHazardSystem(source, chs_dependencies, database_file)`: `source` is a CHS `.zip` (HDF5 storm files), a `CHS_Data` `.mat` (converted files) or a storm `.mat` (`storm` + `prob_mass`); `chs_dependencies` the CHS_Dependencies folder; `database_file` the storm database `.mat` (`<db>.mat`). Reads file names and attributes only. `chs = chess.CoastalHazardSystem.load(database_file, chs_dependencies)` describes an existing database file.

**Properties (read-only unless noted)**

| Property | Meaning |
|---|---|
| `source` | Storm data input |
| `source_kind` | `'chs_zip'`, `'chs_data_mat'` or `'storm_mat'` |
| `storm_files` | CHS storm file names of the source (`.h5`) |
| `chs_dependencies` | CHS_Dependencies folder |
| `region` | CHS region, e.g. `'CHS-NA'` |
| `savepoint_id`, `wave_savepoint_id` | ADCIRC and wave model savepoint IDs |
| `savepoint_latitude`, `savepoint_longitude` | Savepoint coordinates [deg] (NaN when not found) |
| `vertical_datum` | Vertical datum of the storm data (`''` when the input does not state it) |
| `database_file` | Storm database `.mat` (`storm`, `prob_mass`, `db_info`) |
| `raw_file` | Converted CHS files `.mat` (`CHS_Data`), `<db>_raw_files.mat` next to `database_file` |
| `db_info` | Database details: bias and uncertainty, XC record, offshore elevation, build date |
| `available_datasets` | Datasets in the database per storm type and data type |
| `prompt_for_uncertainty` (settable) | `true` (default): ask in the command window for bias and uncertainty CHS_Dependencies does not hold; `false`: error |

**Methods**

| Method | Does | Output |
|---|---|---|
| `chs.build(storm_sampling, use_peaks, use_timeseries, create_wlp, create_whp, print_progress, progress_function)` | Converts the CHS storm files once (saved to `raw_file`), screens and formats them and saves `storm`, `prob_mass`, `db_info` to `database_file`. Every complete storm type of the input is built; the request is checked against the input. `progress_function(fraction, message)` optional. Not for a storm `.mat` (`chess:CoastalHazardSystem:noRebuild`) | none |
| `chs.import_user_storm(storm_sampling, use_peaks, use_timeseries, create_wlp, create_whp)` | Validates a storm `.mat` input and saves it as the storm database | none |
| `chs.set_study(region, savepoint_id, swl_uncertainty, hm0_uncertainty)` | States the study of a storm `.mat` (it does not hold it); `[absolute (m), relative (-)]` uncertainties for a study without CHS_Dependencies | none |
| `contents = chs.source_contents()` | What the input holds: `storm_types`, `storm_sampling`, `has_peaks`, `has_timeseries`, `has_wlp`, `has_whp` | struct |
| `chs.apply_datum_offset(offset)` | Adds `offset` [m] to the water levels of every storm of the database file | none |
| `chs.delete_database()` | Deletes the database file (the raw file is kept) | none |
| `[storm, prob_mass] = chs.read()` | Storm data and probability masses of the database file | structs |
| `[covered, storm_type_ok, data_type_ok, datasets_ok] = chs.covers(storm_sampling, use_peaks, use_timeseries, create_wlp, create_whp)` | True when the database holds what a run requests (and a valid `db_info`), checked on the light details | logicals |

**Static methods**

| Method | Does |
|---|---|
| `info = chess.CoastalHazardSystem.inspect(source)` | What a storm data input holds, by file names only (`kind`, `storm_files`, `slots`, `region`, `savepoint_id`, ...) |
| `db_info = chess.CoastalHazardSystem.create_db_info(bnu, tc_bias_corrected, Nyrs_XC, Nstm_XC, source_file)`, `valid = chess.CoastalHazardSystem.is_valid_db_info(db_info)` | Create / check the details stored with a database |
| `datasets = chess.CoastalHazardSystem.summarize_datasets(storm, prob_mass)` | Dataset names per storm type and data type |
| `dataset = chess.CoastalHazardSystem.curate_storm_forcing(dataset)`, `[Hm0, Tp] = chess.CoastalHazardSystem.floor_wave_height(Hm0, Tp)` | Forcing curation of one dataset; Hm0 floor (`Hm0 <= 0.01 m` becomes 0.01 m with the Wilson Tp) |
| `files = chess.CoastalHazardSystem.dependency_files(chs_dependencies_folder, region)`, `msg = chess.CoastalHazardSystem.dependencies_message(storm_sampling, region)` | Paths and availability flags of the CHS_Dependencies files ([registry](config_reference#chs_dependencies-registry)); the error message for TC/CC without them |
| `bnu = chess.CoastalHazardSystem.bias_and_uncertainty(chs_dependencies, region, sp_ID, sp_coords, prev_info, prompt)` | SWL and Hm0 bias and uncertainty and the offshore elevation at the savepoint's study grid row |
| `loc = chess.CoastalHazardSystem.savepoint_grid_row(files, sp_ID, sp_coords)` | Study grid row of a savepoint (ID match, else nearest) |
| `[stm_type_chk, data_type_chk, alt_chk] = chess.CoastalHazardSystem.storm_data_covers(storm, prob_mass, storm_sampling, ...)` | Whether storm data covers a request |
| `chess.CoastalHazardSystem.storm_file_names`, `storm_file_slots`, `study_identity`, `file_name_parts`, `storm_mat_name_parts` | CHS storm file name rules: keep storm files, sort into slots and check a request, study identity (region, savepoints), name tokens |
| `chess.CoastalHazardSystem.zip_h5_names`, `zip_h5_attributes`, `data_attributes`, `strip_data_folders` | `.h5` names in a zip without decompressing; datum and savepoint coordinates; keep only file names in `CHS_Data` |
| `storm = chess.CoastalHazardSystem.validate_user_storm(config, storm)`, `prob_mass = chess.CoastalHazardSystem.validate_user_prob_mass(config, prob_mass, storm)` | Layout checks of a user storm `.mat` |
| `[storm, prob_mass, db_info] = chess.CoastalHazardSystem.build_storm_database(CHS_Data, options)` | Builds the storm database from converted CHS files (probability masses, quality check, formatting, `db_info`); used by `build` and the GUI wizard |
| `CHS_Data = chess.CoastalHazardSystem.convert_zip(chs_zip, h5_names, print_progress, progress_fcn)`, `cData = chess.CoastalHazardSystem.convert_h5(Filein)` | HDF5 conversion (function files of the class package) |

---

## chess.Hotstart

Handle class: decides how much of a saved run of the same alternative, workflow and storm database can be reused ([[Hotstart Levels]]). Levels: `'full'` (saved forcing reused), `'reuse_sampling'` (forcing rebuilt, LCS keeps its life cycles), `'resample'` (forcing rebuilt, new life cycles), `'cold'` (no saved run).

`hotstart = chess.Hotstart(config, saved_config)`: compares `config` with `saved_config`, or, without it, with the config saved in `config.out_files.config`.

| Property (read-only) | Meaning |
|---|---|
| `config` | Configuration of this run |
| `saved_config` | Configuration saved by the last run (`[]` = none) |
| `load_error` | Why the saved configuration could not be read |

| Method | Does | Output |
|---|---|---|
| `[level, reason, why] = hotstart.plan(is_life_cycle)` | Level of this run, no disk writes. `reason`: the config field that changed; `why`: why LCS life cycles cannot be reused. `is_life_cycle` defaults to `workflow == 3` | level, reason, why |
| `config = hotstart.apply(level, is_life_cycle)` | Acts on a level: deletes stale files, carries the forcing stamp and tide start hours, sets `config.hotstart_level` | config |
| `config = hotstart.resolve()` | Plans, prints the level and applies it | config |
| `[covers, project_forcing, missing] = hotstart.forcing_covers()` | True when the saved project forcing holds what the run requests | logical, struct, text |
| `[changed, changed_field] = chess.Hotstart.any_field_changed(a, b, field_names)` (static) | True if a named field differs between two structs | logical, text |
| `[covers, missing] = chess.Hotstart.forcing_coverage(config, project_forcing)` (static) | Checks a project forcing against a run request | logical, text |
| `dependency_fields = chess.Hotstart.dependency_fields()` (static) | Config fields each level depends on (`lcs_sampling_fields`, `dataset_coverage_fields`, `forcing_build_fields`, `forcing_adjustment_fields`, `forcing_uncertainty_fields`) | struct |

---

## chess.Project

Handle class: a CHESS project, the same record for script runs and the GUI. A project holds PSEs; a PSE holds alternatives (structure type, inputs, runs); a multi-line PSE holds one stage 1 alternative and its stage 2 alternatives. The project file `CHESS_project_<name>.mat` holds a plain struct; paths inside the project folder are saved relative to it. Details and the GUI view: [[CHESS Project Class]].

`project = chess.Project.create(name, root_folder, vertical_datum, confidence_limits, unit_system)` (nothing is written until `save`); `project = chess.Project.open(project_folder_or_file)`. A v2.0.0 project file errors (`chess:Project:oldProjectFormat`): convert it once with `CHESS_Library/Tools/convert_v2_project` ([[Migrating from v2]]).

**Properties**

| Property | Meaning |
|---|---|
| `name`, `root_folder` | Project name (also its folder name) and the folder that holds the project folder |
| `vertical_datum` | Vertical datum label |
| `confidence_limits` | Percentiles of the confidence limits (0 = not used), 1 x 4 |
| `chs_dependencies` | CHS_Dependencies folder of the project region |
| `pses` | PSEs, `n x 1` struct: `name`, `alternatives` (`name`, `structure_type`, `inputs`, `stage`, `runs`) |
| `storm_databases` | Storm database records (`chess.Project.storm_database_fields`) |
| `tide_files` | Tide files of the project, `n x 1` cell of char |
| `unit_system` (read-only) | `'SI'` or `'Imperial'`: unit system of the alternative inputs and run settings as entered, and of displayed and exported results |
| `folder`, `project_file` (dependent) | `<root_folder>\<name>` and `<folder>\CHESS_project_<name>.mat` |

**Methods**

| Group | Methods |
|---|---|
| Save | `save()` |
| PSEs and alternatives | `pse_names()`, `alternative_names(pse)`, `has_alternative(pse, alternative)`, `alternative(pse, alternative)`, `add_pse(pse)`, `add_alternative(pse, alternative, structure_type, inputs, stage, check_inputs)`, `set_inputs(pse, alternative, inputs)`, `protection_system(pse, alternative)` (a `chess.ProtectionSystem`), `structure(pse, alternative)` (struct), `copy_pse(pse, new_name)`, `rename(level, new_name, pse, alternative)`, `remove_pse(pse, delete_files)`, `remove_alternative(pse, alternative, delete_files)` |
| Multi-line | `stage(pse, alternative)`, `is_multiline(pse)`, `stage1_alternative(pse)`, `stage2_alternatives(pse)`, `multiline_pse_names()`, `stale_stage2_runs(pse)` |
| Storm databases | `storm_database_names()`, `storm_database(name)`, `add_storm_database(record)`, `import_storm_database(name, source, create_wlp, create_whp, datum_offset, replace)`, `inspect_storm_data(source, chs_dependencies)`, `build_storm_database(database, create_wlp, create_whp, datum_offset, progress_function)`, `add_built_storm_database(name, database, replace)`, `discard_built_storm_database()`, `storm_database_clash(name)`, `storm_data_region_problem(database)`, `remove_storm_database(name)`, `drop_storm_database_runs(name)`, `storm_database_runs(name)`, `storm_database_usage(name)`, `storm_database_run_files(name)`, `default_storm_database(pse, alternative)`, `region()` |
| Tides | `download_tide_file(station, datum, start_date, file_name, progress_function)`, `add_tide_file(file)`, `tide_file_path(file_name)`, `remove_tide_file(file_name)` |
| Runs | `run_settings(pse, alternative, workflow, storm_database)` (defaults of a run), `run_config(pse, alternative, settings)` (`[config, structure]`, nothing written), `model(pse, alternative, settings, hotstart)` (a `chess.Model` ready for `build_forcing`), `run(pse, alternative, settings, hotstart, progress_function)` (`[responses, info]`; backs up the previous run, records the run, saves the project; `hotstart` is `'auto'` or `'cold'`), `runs(pse, alternative)`, `record_run(pse, alternative, row)`, `sync_runs(scope, mode)`, `restore_interrupted_run(pse, alternative, workflow, storm_database)`, `delete_run(pse, alternative, storm_database, workflow)` |
| Export | `export_archive(zip_file)` (project folder plus the CHS_Dependencies of its region) |

**Static methods**

| Method | Does |
|---|---|
| `template = chess.Project.structure_template(structure_type)` | Input template of a structure type (`geometry`, `properties`, `responses` as `{symbol, description, units, value}` rows) |
| `chess.Project.storm_database_fields()`, `empty_storm_databases()`, `empty_runs()`, `run_from_config(config, structure, resp_file_date)`, `run_label(row)`, `workflow_number(workflow_name)`, `storm_layout(storm)` | Record layouts and helpers for storm database records and runs |
| `chess.Project.name_problem(name, ...)`, `stage_name_problem(name, stage)`, `storm_database_name_problem(name)`, `chs_dependencies_problem(chs_dependencies, region)`, `stage_suffix(stage)` | Name and folder checks (`''` when fine) |
| `chess.Project.acquire_lock(project_folder)`, `release_lock(lock)` | Session lock: one session works on a project at a time |
| `chess.Project.delete_folder(folder)`, `move_item(source, target, case_only)`, `replace_path_start(value, old_start, new_start)` | File helpers |

---

## Function packages

Plain functions: numbers in, numbers out. Called as `chess.<Package>.<function>`; nested packages as `chess.BoundaryConditions.tides.random_tide`.

### chess.Config

| Function | Does |
|---|---|
| `config = chess.Config.read(input_file)` | Reads a CHESS input file (`.xlsx`/`.csv`) into a config struct; sets `gravity_constant`; converts the dimensional inputs from `unit_system` to SI |
| `[sections, rows] = chess.Config.read_sections(file)` | Reads the sections of an input file or PSE template (layout independent) |
| `config = chess.Config.apply_rules(config)` | Applies the structure and run rules (berms off, floodwall toe, response restrictions and dependencies, defaults, confidence limits, response uncertainties, output file paths) |
| `problems = chess.Config.validate(config)` | Checks a config against the rules of its workflow and structure; raises `chess:Config:validate:invalidInputs` with every problem unless an output is requested |
| `rule = chess.Config.input_rule(name, kind, option, value, ...)` | One input rule (`switch`, `number`, `integer`, `text`, `choice`; options `optional`, `required_if`, `allow_blank`, `minimum`, `exclusive_minimum`, `maximum`, `choices`, `unit_kind`) |
| `s = chess.Config.to_SI(s, unit_system)`, `s = chess.Config.from_SI(s, unit_system)` | Convert the dimensional inputs of a struct to / from SI |
| `[names, kinds] = chess.Config.unit_fields()` | The inputs that carry a unit and their unit kind |

### chess.ProjectPaths

| Function | Does |
|---|---|
| `paths = chess.ProjectPaths.build(config)` or `(outfolder, project_name, pse, alt, workflow, db)` | Output folders and run file names (shared by library and GUI); shorter forms return the project, PSE or alternative folders only |
| `run_file = chess.ProjectPaths.parse_run_file(file_name)` | Storm database, workflow and file type of a run file name |
| `seed_file = chess.ProjectPaths.sampling_seed_file(pf_file)` | Sampling seed file name of a project forcing file |

### chess.BoundaryConditions

| Function | Does |
|---|---|
| `r = chess.BoundaryConditions.storm_duration(x, t, frac, shift_threshold, min_duration_hr)` | Storm duration [h] of one storm from one signal (threshold crossings around the peak) |
| `chess.BoundaryConditions.waves.depth_limitation(Hm0, Tp, h, g)` | Limits wave heights to the depth-limited height; NaN where `h <= 0` |
| `chess.BoundaryConditions.waves.wave_number(T, depth, grav)` | Wave number from the linear dispersion relation |
| `T = chess.BoundaryConditions.waves.period_from_peak(T_in, kind)` | Period conversions from `Tp`: `'mean'` (`Tp/1.2`), `'spectral'` (`Tp/1.1`), `'peak_from_mean'` |
| `SWL = chess.BoundaryConditions.water_levels.sea_level_change(SWL, sea_level_change)` | Adds a sea level change to the still water level |
| `tide = chess.BoundaryConditions.tides.read_series(tide_file)` | Reads the tide record (cached per session) |
| `tide_indx = chess.BoundaryConditions.tides.start_hours(n_tide, t_size, tide_indx)` | Random tide start hours that fit the tide record |
| `SWL = chess.BoundaryConditions.tides.random_tide(tide, SWL, start_hours, storm_lengths)` | Adds the tide record to the SWL of a storm or life cycle |

### chess.Equations

Response equations, called by the `chess.ProtectionSystem` methods. Formulas and symbols: [[Structure Response Equations]].

| Function | Does |
|---|---|
| `Eurotop_r2p_q_Final` | EurOtop wave run-up and overtopping discharge |
| `eurotop_wave_transmission` | Wave transmission coefficient over a crest |
| `wall_influence_factor`, `surface_roughness_influence_factor`, `oblique_waves_influence_factor`, `berm_influence_factor`, `rock_roughness_influence_factor` | EurOtop influence factors (wall, roughness, obliquity, berm) and the rubble mound roughness factor |
| `damaging_depth` | Damaging depth from the water level and the controlling wave |
| `goda_Hmax` | Depth-limited design wave height `5*Hm0` seaward of a structure |
| `goda_vertical_wall_pressure_distribution` | Goda pressure distribution on a vertical wall |
| `floodwall_nappe_response` | Floodwall overtopping nappe geometry and jet force |
| `ann_rubblemound_stability` | Rubble mound armor stone size from the ANNs |
| `legacy_rubblemound_stability`, `melby_Dn50_seaside_stability`, `van_gent_Dn50_leeside_stability`, `van_gent_leeside_slope_factor`, `submerged_stone_armor_stability`, `melby_momentum_flux` | Legacy armor stone size equations and their parts |
| `stone_size_validity` | Validity rules of the armor stone sizes (ANN and legacy) |
| `seaside_armor_stone_damage`, `leeside_armor_stone_damage` | Armor damage after one forcing row |
| `seaside_stability_margin`, `leeside_stability_margin` | Armor stability limit states (resistance - loading) |
| `z1p_calc`, `u1p_calc` | Run-up and crest flow velocity exceeded by 1 percent of the waves |

### chess.Common

| Function | Does |
|---|---|
| `rows = chess.Common.response_registry(...)` | Registry of the forcing variables, responses and armor damage measures, filtered by name-value pairs ([[Model Architecture]]) |
| `chess.Common.response_library_headers(config, staID, unit_system)` | Plot labels and uncertainty of a variable, from its registry row |
| `chess.Common.response_hazard_grid(name, response_values)` | Fixed response grid of the PROS hazard curves of one response |
| `names = chess.Common.pros_forcing_curves()` | Names of the PROS forcing hazard curves |
| `c = chess.Common.physical_constants()` | Physical constants (`gravity` = 9.80665 m/s^2) |
| `out = chess.Common.chess_units(...)` | SI unit symbols per unit kind, the `'system'` factors of `'SI'`/`'Imperial'`, and time conversions (`'convert'`) |
| `C = chess.Common.lcs_columns(data_type)` | Column map of the LCS life-cycle matrices |
| `storm_types = chess.Common.storm_types_for_sampling(storm_sampling, order)` | Storm types a `storm_sampling` value stands for |
| `z_scores = chess.Common.discrete_standard_normal_scores(storm_type)` | Discrete standard normal z-scores of the PROS replicates (TC 445, XC 21) |
| `data = chess.Common.drop_z0(data)`, `z0 = chess.Common.replicate_z0_col(n_cols)` | Remove / locate the z = 0 replicate column |
| `lake_level = chess.Common.mean_lake_level(config)` | Mean lake level of the Great Lakes regions (176.45 m; 0 elsewhere) |
| `d_km = chess.Common.haversine_km(lat1, lon1, lat2, lon2)` | Great-circle distance |
| `chess.Common.disp_toggle(response, prompt)` | Displays a message when progress printing is on |

### chess.Export

| Function | Does |
|---|---|
| `export_folder = chess.Export.results(responses, config, paths)` | Writes the result tables of a run as CSV files and its config as JSON to `<workflow folder>\Export`, in `config.unit_system` |

### chess.NOAA

NOAA CO-OPS station catalog and downloads ([[NOAA CO-OPS Water Levels]]).

| Function | Does |
|---|---|
| `catalog = chess.NOAA.noaa_station_catalog(options)` | Station catalog, fetched live |
| `details = chess.NOAA.noaa_station_details(station_id, options)` | Datums and data inventory of one station |
| `[StationList, not_found] = chess.NOAA.noaa_station_list(ids, options)` | Station list for `noaa_water_level_downloader` |
| `[selected, selected_rows] = chess.NOAA.select_noaa_stations(catalog, selection)` | Selects stations of a catalog |
| `map_axes = chess.NOAA.plot_noaa_stations(catalog, polygon, parent)` | Maps stations on geographic axes |
| `[water_levels, windows] = chess.NOAA.download_noaa_water_levels(station_id, api_product, datum, first, last, options)` | Downloads measured water levels |
| `predictions = chess.NOAA.download_noaa_tide_predictions(station_id, datum, first, last, interval, options)` | Downloads harmonic tide predictions |
| `[Sdata, notFound] = chess.NOAA.noaa_water_level_downloader(idList, StationList, requested_datum, products, opMode, dBeg, dEnd)` | Downloads water levels of many stations |
| `[data_table] = chess.NOAA.create_tide_file(station, datum, start_date, outName, progress_fcn, options)` | Writes a CHESS tide file from NOAA tide predictions |
| `chess.NOAA.noaa_datum_code`, `noaa_request_chunks`, `noaa_web_request`, `parse_noaa_csv`, `parse_noaa_data_inventory` | Request and parsing helpers |

### chess.Visualization

Plot classes ([[Visualization]]). `sp = chess.Visualization.CHESSPlots(config, Resp, storm, project_forcing, dsw, structure, base_fnt, unit_system)` is the factory: it returns `chess.Visualization.pros_methods` (workflow 1, 4), `det_methods` (2) or `lcs_methods` (3), all derived from `chess.Visualization.CHESSPlotsBase`. `unit_system` (`'SI'` or `'Imperial'`) sets the units of the plots and tables.

| Class | Public methods |
|---|---|
| `CHESSPlotsBase` | `pse_transect_plot`, `storm_data_space_plot`, `event_hydrograph_plot`, `storm_event_viewer`, `response_table` |
| `pros_methods` | `hc_plot`, `frequency_based_comparison_plot`, `get_aef`, `event_choices`, `event_series`, `event_table`, `refine_selection`, `event_controls` |
| `det_methods` | `available_fields`, `response_vs_forcing_plot`, `peaks_vs_timeseries_plot`, `event_choices`, `event_series`, `event_table` |
| `lcs_methods` | `slope_armor_damage_plot`, `event_sampling_distribution`, `mound_damage_dashboard`, `sampling_scheme_dashboard`, `split_into_events`, `get_damaging_instances`, `plot_mound_damaging_instances_distribution`, `plot_pse_submergance_distribution`, `plot_mound_final_damage_state`, `annual_response_distribution`, `generate_bin_guess`, `compute_annual_distribution`, `plot_annual_distribution`, `event_choices`, `refine_selection`, `event_controls` |
| `aux_methods` (static) | `pull_data`, `initiate_axes`, `latex_escape`, `display_no_data`, `pad_limits`, `tern` |
