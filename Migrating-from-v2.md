# Migrating from v2

How to move scripts, projects and results from CHESS v2 (the function-based library of v2.0.0 and v2.1.0, branch `main`) to CHESS v3.0.0 (the `chess` package, branch `main-oop`). What v3 brings: [[Release v3.0.0]]. The classes and functions named below: [[Class Reference]].

## Contents

1. [What changed](#what-changed)
2. [Old function to new class and method](#old-function-to-new-class-and-method)
3. [Converting v2 projects](#converting-v2-projects)
4. [What you must redo](#what-you-must-redo)
5. [Removed, with no v3 equivalent](#removed-with-no-v3-equivalent)

## What changed

v2 was a folder of functions that passed the `config`, `structure`, `storm`, `project_forcing` and `Resp` structs from one `call_*` function to the next. v3 keeps the same computations and the same input files, output files and folders, but puts them in the `chess` package: `chess.Model.create(input_file)` returns one model object (`chess.Model.Pros`, `Deterministic` or `LifeCycle`) that owns `config`, the protection system (`chess.ProtectionSystem.Levee`, `Floodwall` or `RubbleMound`), the storm database (`chess.CoastalHazardSystem`) and the hotstart (`chess.Hotstart`), and its methods are the steps of the pipeline. The hazard-curve fits are objects (`chess.ExtremeValueAnalysis.JointProbabilityMethod`, `ProbabilisticSimulationTechnique`), the equations are `chess.Equations.*`, and a project (the record the GUI keeps) is `chess.Project`. Nothing outside `+chess` is called by name any more: after `addpath('CHESS_Library'); chess_setup_path;` every call is `chess.<name>`. The results of the 13 reference cases are bit-identical between v2.1.0 and v3 ([[Release v3.0.0]]), so a v2.1.0 run and a v3 run of the same case agree.

The four steps of the script example map one to one:

| Step | v2 | v3 |
|---|---|---|
| 1. Set-up | `[config, structure] = call_input_parser(file)` | `model = chess.Model.create(file)` (`model.config`, `model.protection_system`) |
| 2. Storm database | `[storm, ~, prob_mass, config] = call_chs_data_formatter(config)` | `model.prepare_storm_database()` (the data: `[storm, prob_mass] = model.storm_database.read()`) |
| 3. Project forcing | `[project_forcing, config] = call_chess_boundary_conditions(config, storm, prob_mass, structure)` | `forcing = model.build_forcing()` |
| 4. Responses | `Resp = call_project_response(config, project_forcing, structure)` | `responses = model.compute_responses(forcing)` |
| 2 to 4 together | (no equivalent) | `[responses, forcing] = model.run()` |

## Old function to new class and method

Scripts and functions a v2 user called. The v3 names were checked against the code of the `chess` package. Internal helpers (the protected and private methods of the classes, and the local functions of the old files) are not listed; they are not part of the public API.

### Run script and set-up

| v2 | v3 |
|---|---|
| `CHESS_Usage_Example.m` | `CHESS_Usage_Example.m` (same file name, rewritten to `chess.Model.create` and its methods; its commented block shows `chess.Project`) |
| `CHESS_UI_Call.m` | `CHESS_UI_Call.m` (unchanged call: `ui = CHESS_UI_canvas_exported;`) |
| `chess_setup_path` | `chess_setup_path` (unchanged; it now finds the `chess` package through the `CHESS_Library` path entry, and still keeps `Tools` and `Retired` folders off the path) |
| `call_input_parser` | `chess.Model.create` (reads, validates, applies the rules, builds the protection system, saves the config file). The pieces: `chess.Config.read`, `chess.Config.apply_rules`, `chess.Config.validate`, `chess.ProtectionSystem.create` |
| `read_chess_input` | `chess.Config.read_sections` |
| `validate_config` | `chess.Config.validate` (errors `chess:Config:validate:invalidInputs`) |
| `finalize_config`, `finalize_structure_config` | `chess.Config.apply_rules` |
| `create_structure_geometry` | `chess.ProtectionSystem.create` (returns the `Levee`, `Floodwall` or `RubbleMound` object; `pse.to_struct()` gives the old `structure` struct) |
| `chess_paths` | `chess.ProjectPaths.build` (also `model.paths`) |
| `chess_workflows` | `chess.Model.workflows` |
| `check_offshore_elevation` | `chess.Model.check_offshore_elevation` |
| `multiline_stage2_config` | `chess.Model.couple_to_stage1` |
| `multiline_inherited_fields` | `chess.Model.multiline_inherited_fields` |
| `apply_stage1_transmission` | none public; the stage 2 forcing is built inside `model.build_forcing` |
| `storm_db_info` (`'apply'`) | `chess.Model.apply_storm_database_info` |
| `chess_units`, `disp_toggle`, `lcs_columns`, `response_registry`, `response_library_headers`, `response_hazard_grid`, `pros_forcing_curves`, `storm_types_for_sampling`, `discrete_standard_normal_scores`, `drop_z0`, `replicate_z0_col`, `mean_lake_level`, `haversine_km` | the same names in `chess.Common` (for example `chess.Common.chess_units`) |
| `standard_gravity` | `chess.Common.physical_constants().gravity` |
| `wavnum1_VG` | `chess.BoundaryConditions.waves.wave_number` |

### Hotstart

| v2 | v3 |
|---|---|
| `resolve_hotstart_state` | `chess.Hotstart.resolve` (the model does it in `chess.Model.create`) |
| `hotstart_level`, `hotstart_plan` | `chess.Hotstart.plan` |
| `apply_hotstart_level` | `chess.Hotstart.apply` |
| `hotstart_dependency_fields` | `chess.Hotstart.dependency_fields` |
| `project_forcing_cache_hit` | `chess.Hotstart.forcing_covers` |
| `project_forcing_coverage` | `chess.Hotstart.forcing_coverage` |
| `any_field_changed` | `chess.Hotstart.any_field_changed` |

### CHS data and storm database

| v2 | v3 |
|---|---|
| `call_chs_data_formatter` | `model.prepare_storm_database()`; on its own `chs.build(...)` of a `chess.CoastalHazardSystem` (`chs = chess.CoastalHazardSystem(source, chs_dependencies, database_file)`) |
| `build_storm_database` | `chess.CoastalHazardSystem.build_storm_database` (static; `chs.build` calls it) |
| (storm `.mat` import in `call_chs_data_formatter`) | `chs.import_user_storm` |
| `convert_chs_zip`, `chs_h5_converter` | `chess.CoastalHazardSystem.convert_zip`, `chess.CoastalHazardSystem.convert_h5` |
| `strip_chs_data_folders` | `chess.CoastalHazardSystem.strip_data_folders` |
| `chs_data_attributes`, `zip_h5_attributes`, `zip_h5_names` | `chess.CoastalHazardSystem.data_attributes`, `zip_h5_attributes`, `zip_h5_names` |
| `chs_storm_file_names`, `chs_storm_file_slots`, `chs_file_name_parts`, `storm_mat_name_parts` | `chess.CoastalHazardSystem.storm_file_names`, `storm_file_slots`, `file_name_parts`, `storm_mat_name_parts` |
| `storm_validation`, `prob_mass_validation` | `chess.CoastalHazardSystem.validate_user_storm`, `validate_user_prob_mass` |
| `storm_db_check` | `chess.CoastalHazardSystem.storm_data_covers`; for a database object `chs.covers(...)` |
| `storm_db_info` (`'create'`, `'valid'`) | `chess.CoastalHazardSystem.create_db_info`, `is_valid_db_info` |
| `storm_db_bias_uncertainty` | `chess.CoastalHazardSystem.bias_and_uncertainty` |
| `chs_dependency_files`, `chs_dependencies_message` | `chess.CoastalHazardSystem.dependency_files`, `dependencies_message` |
| `savepoint_grid_row` | `chess.CoastalHazardSystem.savepoint_grid_row` |
| `curate_storm_forcing`, `floor_wave_height` | `chess.CoastalHazardSystem.curate_storm_forcing`, `floor_wave_height` |
| `curate_storm_database`, `remove_storms_without_water_level` | none public; applied inside `build` and `import_user_storm` |

### Project forcing (boundary conditions)

| v2 | v3 |
|---|---|
| `call_chess_boundary_conditions` | `model.build_forcing` |
| `build_boundary_conditions`, `chess_forcing_formatter`, `chess_lcs` | none public; each model child lays out the storms for its workflow inside `build_forcing` (`chess.Model.Pros`, `Deterministic`, `LifeCycle`) |
| `boundary_conditions_uncertainty`, `apply_uncertainty` | none public at the struct level (PROS applies the forcing uncertainty inside `build_forcing`); the value-level helper is `chess.ExtremeValueAnalysis.apply_uncertainty` |
| `boundary_conditions_adjust`, `adjust_project_forcing`, `adjust_wave_height` | none public; the adjustments (random tide, sea level change, toe wave height) are step 3 of `build_forcing` |
| `apply_depth_limitation` | `chess.BoundaryConditions.waves.depth_limitation` |
| `apply_random_tide` | `chess.BoundaryConditions.tides.random_tide` |
| `read_tide_series` | `chess.BoundaryConditions.tides.read_series` |
| `tide_start_hours` | `chess.BoundaryConditions.tides.start_hours` |
| `estimate_storm_durations` | `chess.BoundaryConditions.storm_duration` (one storm at a time; returns a struct, not a table: loop over the storms) |
| `lcs_convergence_check`, `lcs_convergence_checks` | `chess.Model.LifeCycle.convergence_check`, `convergence_checks` |
| `lcs_reference_reuse`, `lcs_sampling_mode` | `chess.Model.LifeCycle.reference_reuse`, `sampling_mode` |
| `lcs_sampling_seed_file` | `chess.ProjectPaths.sampling_seed_file` |

### Responses

| v2 | v3 |
|---|---|
| `call_project_response` | `model.compute_responses(forcing)` |
| `compute_structure_response` | `model.compute_hydraulic_responses(forcing, storm_maxima)`, which calls the protection system methods (below) |
| `chess_pros` | `model.compute_responses` of `chess.Model.Pros` (workflows 1 and 4); `model.response_based_hazard_curves` |
| `chess_pros_frequency_base`, `frequency_based_hazard_curve` | `model.compute_responses` of workflow 4; `model.frequency_based_hazard_curves` |
| `chess_det` | `model.compute_responses` of `chess.Model.Deterministic` (workflow 2) |
| `chess_csr`, `chess_csr_dpa` | `model.damage_progression` of `chess.Model.LifeCycle` (workflow 3) |
| `chess_csr_peaks` | `model.armor_reliability` of `chess.Model.LifeCycle` |
| `compute_lcs_yearly_curve` | `chess.Model.LifeCycle.yearly_curve` |
| `call_eurotop_ifactors` | none public; the influence factors are computed inside `chess.ProtectionSystem` |
| `load_empirical_coefficients` | none public; `chess.ProtectionSystem.RubbleMound` reads `CHESS_empirical_coefficients.txt` (now in `+chess/+ProtectionSystem`) |
| (export of the result tables) | `model.export_results`, `chess.Export.results` (new in v3; `compute_responses` calls it) |

### Hazard curves

| v2 | v3 |
|---|---|
| `CHESS_JPM(response_data, jpm_options, plot_options)` | `[hazard, jpm] = chess.ExtremeValueAnalysis.JointProbabilityMethod(name, value, ...).compute_hazard(response, probability_mass, absolute_uncertainty, relative_uncertainty, skew_tides, label)` |
| `CHESS_PST(response_data, pst_options, plot_options)` | `[hazard, pst] = chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique(name, value, ...).compute_hazard(response, time, response_with_tides, label)` |
| `CHESS_POT` | `chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique.peaks_over_threshold` |
| `CHESS_JPM_plot`, `CHESS_PST_plot` | `jpm.plot_hazard_curve(hazard)`, `pst.plot_hazard_curve(hazard)` (also `create_plots = 1` in the settings) |
| `call_hazard_curve_builder` | `model.response_based_hazard_curves` of `chess.Model.Pros` |
| `call_hazard_curve_combiner` | `model.combine_hazard_curves` of `chess.Model.Pros` |
| (CC combination inside the combiner) | `chess.ExtremeValueAnalysis.combine_storm_hazards` |
| `combined_uncertainty`, `uncertainty_after_partition`, `exceedance_at_response`, `hazard_table_probabilities`, `hazard_plot_frequencies` | the same names as static methods of `chess.ExtremeValueAnalysis` |
| `partitioned_replicates` | `chess.ExtremeValueAnalysis.apply_uncertainty` with its `partition` input |
| `aep2aef`, `aef2aep` | `chess.ExtremeValueAnalysis.aep_to_aef`, `aef_to_aep` |

The options struct fields of the two fits are now properties of the objects, set by name-value pairs. JPM: `use_AEP` is `use_aep`, `prc` is `confidence_limits`, `ind_Skew` is `use_skew_tides`, `tide_application`, `tide_std`, `integration_method` and `uncertainty_treatment` keep their names, `SLC` is `sea_level_change`, `stat_print` is `print_progress`, and `Ua` and `Ur` are the `absolute_uncertainty` and `relative_uncertainty` inputs of `compute_hazard`. PST: `GPD_TH_crit` is `threshold_criterion`, `apply_GPD_to_SS` is `apply_gpd_to_small_sample`, `bootstrap_sims` is `bootstrap_simulations`, `tLag` is `time_lag_hours`, `lambda` is `event_rate`, `Nyrs` is `record_years`, `DataType` is `data_type`, `gprMdl` is `skew_tide_model`. Plot settings (`create_plots`, `yaxis_Label`, `yaxis_Limits`, `y_log`) are `create_plots`, `y_axis_label`, `y_axis_limits`, `y_log_scale`, plus `output_folder`. See [[CHESS JPM]] and [[CHESS PST]].

### Structure response equations

The equation functions keep their names and move into `chess.Equations`: `Eurotop_r2p_q_Final`, `eurotop_wave_transmission`, `wall_influence_factor`, `surface_roughness_influence_factor`, `oblique_waves_influence_factor`, `berm_influence_factor`, `floodwall_nappe_response`, `goda_vertical_wall_pressure_distribution`, `goda_Hmax`, `damaging_depth`, `z1p_calc`, `u1p_calc`, `ann_rubblemound_stability` (with its two weight files), `melby_Dn50_seaside_stability`, `van_gent_Dn50_leeside_stability`, `submerged_stone_armor_stability`, `stone_size_validity`, `seaside_armor_stone_damage`, `leeside_armor_stone_damage`. The new ones are `legacy_rubblemound_stability`, `rock_roughness_influence_factor`, `van_gent_leeside_slope_factor`, `melby_momentum_flux`, `seaside_stability_margin` and `leeside_stability_margin`.

A script that called an equation directly for a structure now usually calls the protection system method instead, which holds the geometry and the dry-toe rule:

| Response | v3 |
|---|---|
| `R2p`, `q`, `q_wave_ot` | `pse.runup_and_overtopping` |
| `Q_vol` | `pse.overtopping_volume` |
| `Kt`, `Hm0t` | `pse.transmitted_wave_height` |
| damaging depth | `pse.damaging_depth` |
| floodwall Goda pressures, nappe | `pse.wall_pressures`, `pse.nappe_jet` (`chess.ProtectionSystem.Floodwall`) |
| `Dn50`, `Dn50_Lee` | `pse.stone_sizes` (or `seaside_stone_size`, `leeside_stone_size`) of `chess.ProtectionSystem.RubbleMound` |
| armor damage, run-up and crest velocity, stability margins | `pse.seaside_armor_damage`, `leeside_armor_damage`, `leeside_crest_velocity`, `seaside_stability_margin`, `leeside_stability_margin` |

### Plots and exports

| v2 | v3 |
|---|---|
| `CHESSPlots(config, Resp, storm, project_forcing, dsw, structure, base_fnt, unit_system)` | `chess.Visualization.CHESSPlots(...)` (same inputs; returns `chess.Visualization.pros_methods`, `det_methods` or `lcs_methods`) |
| `CHESSPlotsBase`, `pros_methods`, `det_methods`, `lcs_methods`, `aux_methods` | the same class names in `chess.Visualization` ([[Visualization]]) |

### NOAA CO-OPS tools

All functions keep their names and signatures and move to `chess.NOAA` (call as `chess.NOAA.noaa_station_catalog(...)`): `noaa_station_catalog`, `select_noaa_stations`, `noaa_station_details`, `noaa_station_list`, `download_noaa_water_levels`, `download_noaa_tide_predictions`, `noaa_water_level_downloader`, `create_tide_file`, `plot_noaa_stations`, and the helpers `noaa_datum_code`, `noaa_request_chunks`, `noaa_web_request`, `parse_noaa_csv`, `parse_noaa_data_inventory`. The error identifiers changed: `noaa:noConnection` is `chess:NOAA:noConnection`, and so on ([[NOAA CO-OPS Water Levels]]).

### GUI project object

| v2 | v3 |
|---|---|
| `chessProject` (GUI project object, variable `chess_project` in `CHESS_project_<name>.mat`) | `chess.Project` (`create`, `open`, `add_alternative`, `run_settings`, `run`, ...; [[CHESS Project Class]]). The GUI reads the project through `chessProjectView` |

### Tools

`Tools/normal_curve_discretizer.m`, `Tools/main_storm_duration.m` and `Tools/plot_storm_duration.m` stay in `Tools`, which `chess_setup_path` keeps off the path (add the folder yourself to run a tool). `main_storm_duration.m` uses `chess.BoundaryConditions.storm_duration`. `Tools/convert_v2_project` is new (next section).

## Converting v2 projects

The v2 GUI saved `CHESS_project_<name>.mat` with a `chessProject` object. `chess.Project.open` and the v3 GUI refuse such a file with the error `chess:Project:oldProjectFormat`. Convert every project once with `CHESS_Library/Tools/convert_v2_project`:

```matlab
addpath('CHESS_Library'); chess_setup_path;
addpath('CHESS_Library/Tools/convert_v2_project');
convert_v2_project('D:\Projects\My_Project');   % project folder, or its CHESS_project_<name>.mat
project = chess.Project.open('D:\Projects\My_Project');
```

What the tool does:

- It copies the original file, unchanged, to `CHESS_project_<name>_before_conversion.mat` and then overwrites `CHESS_project_<name>.mat` with the converted project: PSEs, alternatives and their inputs, multi-line stages (the stage 1 alternative first), runs, storm database records, tide files, the CHS_Dependencies folder and the unit system. Paths saved under the old project folder point into the folder the file is in now, so a moved or copied project folder converts where it is.
- It stops with an error and writes nothing when the backup file already exists (`convert_v2_project:backupExists`), when the file is already in the new format (`:alreadyConverted`), when the file is not a v2 project file (`:notV2ProjectFile`), when the file is not inside the project folder named like the project (`:folderName`), and for files that hold their storm databases as import window objects, written before storm database records (`:unsupportedFormat`).
- Nothing else in the project folder is touched: the storm databases, results and run files stay where they are. The converted file cannot be opened by the v2 GUI; keep the backup if you still need it there.
- The alternative inputs are kept as saved, without building the structure. Alternatives whose inputs do not build their structure with v3 (for example an input added after v2.0.0, such as `nearshore_slope`) are listed in the warning `convert_v2_project:incompleteInputs`. Complete them in the PSE Viewer table of the GUI or with `project.set_inputs(pse, alternative, inputs)` before running them.
- The class `chessProject` exists in that folder only so MATLAB can load the old object. The tool puts the folder on the path while it runs; `chess_setup_path` never adds it.

Projects that were never opened in the GUI (script runs from an input file) have no project file and need no conversion: the same input files and output folders work with `chess.Model.create`.

## What you must redo

1. **Convert the GUI projects** ([above](#converting-v2-projects)).
2. **Rebuild every storm database.** Import the CHS files or the storm `.mat` again for each project ([[Model Inputs]]). v2.1.0 started curating the storm database when it is built (Hm0 floor, water level fill values, storms without a water level); rebuilding all of them makes sure every database carries that curation and a complete `db_info`.
3. **Delete the cached project forcing, or run every case as a Coldstart.** v3 keeps no library version in the cache. A `<db>_<workflow>_project_forcing.mat` written by v2 is accepted as a `full` hotstart when the config has not changed, and its forcing is reused silently ([[Hotstart Levels]]). Delete the file (an LCS case then samples new life cycles, unless it is rebuilt from a reference case), or choose Coldstart in the GUI run dialog. This matters most for forcing written before v2.1.0, which lacks the Hm0 floor, the dry-toe NaN, the corrected uncertainty and the forcing-curve partition.
4. **Add `nearshore_slope` to every rubble mound PSE and input file.** It is required (cot of the seabed slope in front of the toe, template value 50); without it the input check stops the run. The templates in `PSE_Templates/` and `CHESS_rubble_mound_inputs.xlsx` have the row. `offshore_slope` no longer feeds the stone size ANN ([[config_reference]]).
5. **Check the `unit_system` row of the input files.** It is new in v3 (the v2.1.0 templates have no such row): `SI` (the default when the row is missing or blank) or `Imperial`, the units the dimensional inputs are entered in. v3 converts them to SI when the file is read; saved `.mat` files stay SI, and plots and exported tables use the `unit_system` of the run. A v2 input file without the row is read as SI, which is what v2 did.
6. **Update scripts** that call v2 functions by name: replace each with the v3 call of the tables above. Scripts that passed `config` and `structure` structs between functions use `model.config` and `model.protection_system.to_struct()`.
7. **Error identifiers** changed with the package: `validate_config:invalidInputs` is now `chess:Config:validate:invalidInputs`, `check_offshore_elevation:missing` is `chess:Model:missingOffshoreElevation`, the NOAA identifiers are `chess:NOAA:...`, and so on. Update any `try ... catch` that tests an identifier.

## Removed, with no v3 equivalent

- **The `call_*` stage functions** (`call_input_parser`, `call_chs_data_formatter`, `call_chess_boundary_conditions`, `call_project_response`) and the struct-passing functions behind them (`finalize_config`, `build_boundary_conditions`, `adjust_project_forcing`, `call_eurotop_ifactors`, ...). Their work is done by the model methods and the protection system; their structs are `model.config`, the `forcing` and the `responses` the methods return.
- **The retired equations of v2**: `melby_low_crested_stability` (low crested breakwater, removed with structure type 4 in v2.0.0, [[Melby Low Crested Breakwater Stability]]), `submerged_armor_stone_damage`, `goda_forces_on_vertical_p1` and `goda_forces_on_vertical_p2p3` (replaced in v2.1.0 by `goda_vertical_wall_pressure_distribution`). They were off the path in v2 and are not in v3.
- **The `response_grid` option** of `CHESS_JPM` and `CHESS_PST`. The hazard tables use the fixed grid of each response (`chess.Common.response_hazard_grid`).
- **`estimate_storm_durations`, `timeseries_storm_durations` and `storm_duration_event`** (storm durations of many storms in one table). v3 has `chess.BoundaryConditions.storm_duration` for one storm.
- **`wavnum1_VG` and `standard_gravity` under their old names** (now `chess.BoundaryConditions.waves.wave_number` and `chess.Common.physical_constants`).
- **The `chessProject` GUI object as a project format.** It survives only inside `Tools/convert_v2_project`, to load old files.
- **The `Imperial projects are not supported` limitation of v2.1.0.** It no longer applies: `unit_system` supports Imperial, converted to SI at the input.
- **Public access to the old internal helpers**: the empirical coefficient reader (`load_empirical_coefficients`), the storm database curation functions (`curate_storm_database`, `remove_storms_without_water_level`), the stage 1 transmission (`apply_stage1_transmission`) and the other local steps of the pipeline. They run inside the classes.
