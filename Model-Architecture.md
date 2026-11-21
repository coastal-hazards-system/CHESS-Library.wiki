# Model Architecture

CHESS turns a population of coastal storms into the probabilistic response of one coastal structure transect, a **Protective System Element (PSE)**. The exception is a **multi-line transect**: two structures in line, where the second (stage 2) is forced by the waves transmitted over the first (stage 1) instead of by the storm database ([Multi-line transects](Model-Conventions#multi-line-transects)). Every run follows the same four steps. The library script (`CHESS_Usage_Example.m`) and the GUI call the same functions; only the input screens differ.

## The four building blocks

| Block | What it is | Where it comes from |
|---|---|---|
| **Configuration (`config`)** | Project details, the PSE, the workflow and every switch | A PSE input file: `CHESS_*_inputs.xlsx` or `PSE_Templates/*.csv`. See [[Model Inputs]] and [[config_reference]] |
| **PSE (`structure`)** | The 1-D cross-section: structure type, crest, toe, slopes, armor | The geometry rows of the input file (`create_structure_geometry.m`) |
| **Storm database (`storm`, `prob_mass`, `db_info`)** | Every storm at the savepoint (water level and waves, Peaks and/or Timeseries), TC storm weights, bias and uncertainty | CHS savepoint files, or a prepared `.mat`. See [[Model Inputs]] |
| **Uncertainty** | Forcing uncertainty (SWL, Hm0) and response uncertainty (q, R2%, Dn50, P1) | `CHS_Dependencies` (by region) or manual values, and `primary_responses_epistemic_uncertainties.txt` |

## Pipeline

```
 PSE input file ──► 1. SETUP                call_input_parser.m
                        │                  read_chess_input → finalize_structure_config → finalize_config
                        │                  call_environment_setup.m (output paths, hotstart level)
                        ▼
 CHS .zip/.h5/.mat ─► 2. STORM DATABASE      call_chs_data_formatter.m
                        │                  convert + build_storm_database → <db>.mat (storm, prob_mass, db_info)
                        ▼
                     3. BOUNDARY CONDITIONS  call_chess_boundary_conditions.m
                        │   step 0  cache    complete cached project forcing (forcing_stamp) → loaded, done
                        │   step 1  build    build_boundary_conditions.m
                        │                    PROS: 21/445 replicates (z = 0 in the middle)   LCS: life cycles   DET: every storm once
                        │   tide set-up      tide start hours shared across datasets
                        │   per dataset (data type × match type × storm type):
                        │     step 2  uncertainty  boundary_conditions_uncertainty.m (PROS only)
                        │     step 3  adjust       boundary_conditions_adjust.m
                        │                          sea level rise, random tides; Hm0_toe = depth limited Hm0_offshore (dry toe: NaN)
                        │   step 4  save     forcing_stamp + the only project_forcing save (-v7.3)
                        ▼
                     4. RESPONSES            call_project_response.m
                                           PROS: chess_pros → hazard curves (PST / JPM)
                                           LCS:  chess_csr  → life-cycle reliability, damage
                                           DET:  chess_det  → response per storm
                        ▼
                     Results + plots       <db>_<wflow>_project_responses.mat, CHESSPlots
```

| Step | Main function | Output | Details |
|---|---|---|---|
| 1. Setup | `call_input_parser.m` | `config`, `structure` | [[config_reference]], [[Hotstart Levels]] |
| 2. Storm database | `call_chs_data_formatter.m` | `storm`, `prob_mass`, `db_info` | [[Model Inputs]] |
| 3. Boundary conditions | `call_chess_boundary_conditions.m` | `project_forcing` (built, perturbed, adjusted) | [Boundary conditions](#boundary-conditions-step-3) below |
| 4. Responses | `call_project_response.m` | `Resp` | [[PSE Hydraulic Responses]] |

### Storm database (step 2)

`call_chs_data_formatter.m` turns the CHS input into `<db>.mat`. The library and the GUI storm database wizard share the build code, so the same input gives the same database:

| Piece | Function | What it does |
|---|---|---|
| Convert | `convert_chs_zip.m`, `strip_chs_data_folders.m` | Unzips the CHS `.zip` into a temporary folder that is always removed, converts the named `.h5` files and keeps bare file names in `CHS_Data` |
| Build | `build_storm_database.m` | TC probability masses, the quality check per storm type (`call_chs_storm_quality_check.m`), the Timeseries peak replacer (`chs_timeseries_peak_replacer.m`, one storm type's struct in and out), `db_info` |
| CHS_Dependencies | `chs_dependency_files.m` | The one registry of the CHS_Dependencies layout: file paths and availability flags (`tropical_statistics_available`, `bias_uncertainty_available`, ...) for every reader |

The callers keep the CHS_Dependencies decision (a TC or CC request needs the region's TC statistics, else CHESS builds XC only), the bias and uncertainty lookup, the forcing cache reset and the saves. The database holds no storm duration: Peaks rows are `[SWL Hm0 Tp wDir peak_datenum]` and Timeseries rows `[SWL Hm0 Tp wDir datenum dt]` ([config_reference](config_reference#storm-database-layout)).

### Boundary conditions (step 3)

```matlab
[project_forcing, config] = call_chess_boundary_conditions(config, storm, prob_mass, structure, progress_fcn)
```

One entry point builds the project forcing (the boundary conditions of the structure). Build, uncertainty and adjustments are three self-contained sub-functions, each with its own workflow switch, so one can change without touching the others.

| Step | Function | What it does |
|---|---|---|
| 0. Cache | `call_chess_boundary_conditions.m` | A cached `project_forcing.mat` is reused only when the config carries `forcing_stamp` (a `full` hotstart, [[Hotstart Levels]]) and the file covers the request. It is loaded and returned: no rebuild, no save. LCS reads the sampling mode of the cached life cycles back from the sampling seed file. Any other cached forcing file is deleted |
| 1. Build | `build_boundary_conditions.m` | The whole request, per workflow. PROS (RB/FB) and DET: `chess_forcing_formatter.m` (`with_replicates = true`: replicates per storm; `false`: storms as recorded). LCS: `chess_lcs.m` (samples the life cycles; writes the sampling seed file). The formatters and the LCS samplers attach `storm_duration` (from `config.storm_duration`, or the computed SWL duration for Timeseries); the storm database holds none. Multi-line stage 2: `apply_stage1_transmission.m` (`Setup/Multiline/`). PROS and DET check that Peaks and Timeseries hold the same storm IDs in the same order |
| Tide set-up | `load_reference_tide_indices.m`, `draw_tide_indices.m` | Tide start hours shared by every dataset of a storm type are drawn once, before the dataset loop (multi-line stage 2: none) |
| 2. Uncertainty | `boundary_conditions_uncertainty.m` | PROS: discrete normal z-scores (XC 20, TC 444) applied by `apply_uncertainty.m`. LCS: none yet; the step is a placeholder hook that returns the life cycles untouched (there is no LCS uncertainty scheme). DET and multi-line stage 2: none |
| 3. Adjust | `boundary_conditions_adjust.m` | `adjust_project_forcing.m`: random tides, sea level rise, depth limitation → `Hm0_toe`. Multi-line stage 2: none |
| 4. Save | `call_chess_boundary_conditions.m` | Sets `config.forcing_stamp`, saves `project_forcing` once (`-v7.3`) and appends the config to the run's config file |

Steps 2 and 3 run inside one loop over the datasets (data type × match type × storm type). `project_forcing.mat` is written once per run, at step 4, so a forcing file on disk is always complete. LCS life cycles stay in memory from step 1 to the end; the sampling seed file still backs a `reuse_sampling` hotstart.

**Progress.** The optional `progress_fcn(step, message)` is called with the step number (0-4) and a message; without it the messages go to the command window. The GUI maps the steps to its progress bar.

Callers must keep both outputs: the responses step reads the config fields added here (`forcing_stamp`, tide start hours, `lcs_effective_sampling_rate`).

**Multi-line stage 2.** Step 1 loads stage 1's saved, adjusted forcing and replaces the wave heights with the waves transmitted over stage 1 (`apply_stage1_transmission.m`: `Hm0_offshore` = stage 1 `Hm0_toe` × Kt, then `Hm0_toe` depth limited at the stage 2 toe). Steps 2 and 3 do nothing, because stage 1's uncertainty, tides and sea level rise are already in that forcing ([[Model Conventions]]).

The storm database, the run config and the complete project forcing are saved, so a rerun of the same case can skip what did not change ([[Hotstart Levels]]). File locations are on [[Model Outputs]].

## What each workflow does with the forcing

| `workflow` | Name | Forcing (step 3) | Responses (step 4) | Answers |
|---|---|---|---|---|
| 1 | [[CHESS PROS]] | Every storm, with uncertainty replicates | Response per replicate → hazard curve with confidence limits | What response has a 1% annual chance of being exceeded? |
| 4 | PROS-FB | As PROS | Forcing hazard curves → responses from them | Same, for responses built from forcing hazard curves |
| 3 | [[CHESS LCS]] | Monte Carlo life cycles of Poisson-sampled storms | Response per storm per life cycle → reliability, damage progression | How does the structure perform over a 50-year life? |
| 2 | [[CHESS DET]] | Every storm once, as recorded | Response per storm, no statistics | What does each storm do to this structure? |

## Code map

| Folder | Holds |
|---|---|
| `chess_setup_path.m` | Puts the library on the MATLAB path: every subfolder except those with a path segment named `Tools` or `Retired` (this includes `Structure_Responses/Equations/Retired/`) |
| `Common/` | Shared helpers and constants: `chess_workflows`, `standard_gravity`, `discrete_standard_normal_scores` (with `discrete_norm_20.txt` / `discrete_norm_444.txt`), `drop_z0`, `replicate_z0_col`, `lcs_columns`, `storm_types_for_sampling` (the storm types a `storm_sampling` value stands for; the caller states the order for `CC`, which drives the random number sequence), `haversine_km` (great-circle distance, R = 6371 km), `mean_lake_level`, `pros_forcing_curves`, `response_registry`, `response_library_headers`, `wavnum1_VG` |
| `Setup/` | Input reading, config rules, output paths (`chess_paths.m`; `private/call_environment_setup.m`); `Hotstart/` (levels and caches), `Multiline/` (stage 2 coupling) |
| `CHS/` | `CHS_HDF5_Converter/` (HDF5 conversion, `convert_chs_zip.m`), `CHS_Data_Prep/` (formatters, quality check, probability masses; `private/`: `create_priority_dataset.m`, `chs_peaks_formatter.m`), `IO_Validation/` (`private/chs_study_identity.m`; `zip_h5_attributes.m study datum and savepoint coordinates of a CHS zip, used by the input parser and the storm database wizard; `chs_file_name_parts.m` CHS `.h5` file name rule, `storm_mat_name_parts.m` storm `.mat` name rule shared by the input parser and the storm database wizard, slots, storm validation, zip listing and entry extraction), `Storm_Database/` (`build_storm_database.m`, `chs_dependency_files.m`, `storm_db_info.m`, `savepoint_grid_row.m` savepoint study grid row, bias and uncertainty lookup) |
| `Forcing_Generation/` | Boundary conditions (`call_chess_boundary_conditions.m` and its three steps); `chess_forcing_formatter.m` (PROS and DET forcing) and the `LCS/` forcing builder (`private/copula_sampler.m`); `Adjustments/` (depth limitation, wave height; `private/apply_depth_limitation.m`), `Tides/`, `Uncertainty/` (forcing uncertainty; `private/pcha_forcing_uncertainty.m`), `Storm_Duration/` |
| `Structure_Responses/` | `call_project_response.m`, `compute_structure_response.m`; `PROS/`, `DET/` and `LCS/` drivers; `ANN/`; `Equations/` with `Overtopping/`, `Vertical_Wall/`, `Damage_Progression/`, `Stability/` (legacy Dn50 equations) and `Retired/` |
| `External_API/` | `NOAA_COOPS/`: NOAA CO-OPS station catalog, water level and tide prediction downloads, `create_tide_file.m` ([[NOAA CO-OPS Water Levels]]). On the MATLAB path; `private/noaa_endpoints.m` holds the base URLs |
| `Extreme_Value_Analysis/` | PST (XC) and JPM (TC) hazard curve engines; `private/combine_hazard_curves.m`; `PST/private/` holds the PST helpers |
| `Visualization/` | Plot classes (`CHESSPlots` → `pros_methods`, `lcs_methods`, `det_methods`); `private/chess_colormap.m` |
| `PSE_Templates/` | One input template per structure type |
| `Tools/` | Stand-alone utilities, off the MATLAB path (storm duration scripts, normal curve discretizer) |
| `GUI/` | The CHESS app. `chessController` holds the project state and delegates to two static-helper classes: `chessRunPlanner.m` (run configuration, `plan_run` / `execute_run`, hotstart dialogs, backups) and `chessResults.m` (results loading, plot catalog, field and auxiliary items, frequency-base curve cache and table, and `draw_results_plot`, which draws one Results plot and its table data into handles passed by the app; the app's `plot_project_responses` is a thin wrapper around it). One-line facades on the controller keep the app's calls unchanged |

## Public and internal functions

Every function in the library is either public or internal.

- **Public** functions are the entry points a user or script calls and the documented API: the pipeline steps, the public tools, the structure response equations and the plot classes.
- **Internal** functions are everything else. They support the public functions and may change without notice.
- The **GUI** app code (`GUI/`) is separate from both tiers.

| Tier | Functions |
|---|---|
| Pipeline steps | `chess_setup_path`, `call_input_parser`, `call_chs_data_formatter`, `call_chess_boundary_conditions`, `call_project_response` |
| Tools | `chs_h5_converter`; `chess_paths`, `read_chess_input`; `aef2aep`, `aep2aef`, `CHESS_PST`, `CHESS_JPM`; the plot factory `CHESSPlots`; the NOAA CO-OPS tools `noaa_station_catalog`, `noaa_station_details`, `noaa_station_list`, `select_noaa_stations`, `plot_noaa_stations`, `download_noaa_water_levels`, `download_noaa_tide_predictions`, `noaa_water_level_downloader`, `create_tide_file` ([[NOAA CO-OPS Water Levels]]) |
| Equations (15) | `ann_rubblemound_stability`; `damaging_depth`; `leeside_armor_stone_damage`, `seaside_armor_stone_damage`; `Eurotop_r2p_q_Final`, `eurotop_wave_transmission`, `floodwall_nappe_response`, `u1p_calc`, `z1p_calc`; the influence factors `berm_influence_factor`, `oblique_waves_influence_factor`, `surface_roughness_influence_factor`, `wall_influence_factor`; `goda_vertical_wall_pressure_distribution`, `goda_Hmax` ([[Structure Response Equations]]; the former `goda_forces_on_vertical_p1` and `goda_forces_on_vertical_p2p3` are in `Equations/Vertical_Wall/Retired/`) |
| Plot classes | `CHESSPlotsBase`, `pros_methods`, `lcs_methods`, `det_methods` ([[Visualization]]) |

**Private folders.** 14 internal helpers live in a MATLAB `private/` subfolder of their own folder. They can be called only from files in the parent folder, and they are not on the path for users or tests. Each is reached through its public caller.

| Folder | Helpers in `private/` |
|---|---|
| `CHS/CHS_Data_Prep/` | `create_priority_dataset`, `chs_peaks_formatter` |
| `CHS/IO_Validation/` | `chs_study_identity` |
| `External_API/NOAA_COOPS/` | `noaa_endpoints` |
| `Extreme_Value_Analysis/` | `combine_hazard_curves` |
| `Extreme_Value_Analysis/PST/` | `CHESS_MRL`, `ecdf_boot`, `KernReg_LocalMean`, `Monotonic_adjustment` |
| `Forcing_Generation/LCS/` | `copula_sampler` |
| `Forcing_Generation/Uncertainty/` | `pcha_forcing_uncertainty` |
| `Forcing_Generation/Adjustments/` | `apply_depth_limitation` (the `config` field of the same name is unchanged) |
| `Setup/` | `call_environment_setup` |
| `Visualization/` | `chess_colormap` |

## Help and argument hints

**Help headers.** Every library function outside `GUI/` and `Retired/` has a `%` comment help header directly after its declaration, so `help <name>` and F1 show it. The header has the H1 line (`name  Summary.`), the syntax lines, the Inputs and Outputs with units, a `Tier: public` or `Tier: internal` line matching the tiers above, See also and Developed by. License and history text sit after a blank line and do not show in the help. Functions in `private/` folders are not on the path: use `help(fullfile(path, 'name.m'))` or open the file.

**Argument hints.** One `functionSignatures.json` per folder gives Tab completion for file inputs and fixed choices, for example the file filters of `read_chess_input` and `call_input_parser`, the forms of `chess_paths`, the actions of `storm_db_info`, the NOAA products and intervals, and the `unit_system` of `CHESSPlots`. The folders with one are `Setup/`, `Common/`, `CHS/IO_Validation/`, `CHS/Storm_Database/`, `CHS/CHS_HDF5_Converter/`, `Forcing_Generation/Tides/`, `Forcing_Generation/LCS/`, `External_API/NOAA_COOPS/` and `Visualization/`. In MATLAB R2022b the editor popup shows argument names only; the units and meanings are in the help. No `arguments` blocks are added (they cost call overhead); the few existing ones (`response_registry`, `CHESSPlotsBase`, the `lcs_methods` methods) stay.

## Response registry (`Common/response_registry.m`)

The registry is the single list of the forcing variables, structure responses and armor damage measures that CHESS stores. One row describes one variable; the compute switches, plot lists, labels and hazard curve rules all read it instead of keeping their own lists. Lists that depend on position, such as the output order of the Goda and nappe equations, stay written by hand.

```matlab
rows     = response_registry('structure_type', 3, 'kind', 'response');
names    = response_registry('output', 'names', 'per_event', true);
switches = response_registry('output', 'switches', 'structure_type', 2);
```

**Outputs.** `'rows'` (default) returns an N x 1 struct array of the matching rows, `'names'` a 1 x N cell array of names and `'switches'` a 1 x M cell array of the distinct, non-empty `compute_switch` values, in first-appearance order. Rows are always in registry order, which is the dropdown order; no match gives an empty result. The table is built once and held between calls.

**Filters** (name-value pairs, combined with AND; an omitted filter does not filter): `name` (unknown names are dropped without error), `kind` (`forcing`, `response`, `armor_damage`), `structure_type` (1 to 3), `data_type` (`Peaks` or `Timeseries`), `compute_switch`, the logical flags `datum_elevation`, `pros_forcing_curve`, `fitted_by_pros_rb`, `pros_secondary_eb1`, `per_event`, `with_repairs`, and the text fields `cc_rule`, `cc_confidence_limit_method`, `armor_side`, `damage_summary`.

**Row fields.**

| Field | Content |
|---|---|
| `name`, `kind` | Field name in `project_forcing` / `Resp`; `forcing`, `response` or `armor_damage` |
| `compute_switch` | The `config` switch that computes it (empty for forcing and armor damage; damage is gated by `csr_call_dpa`) |
| `display_name`, `axis_label` | LaTeX legend and axis labels; `{datum}` in the axis label is replaced by `config.project_datum` |
| `unit_label`, `unit_kind` | SI unit text and its dimension (`length`, `time`, `pressure`, `discharge_per_length`, `volume_per_length`, `angle`, `velocity`, `force_per_length`, `dimensionless`), taken from `Common/chess_units.m`, the single source of SI symbols per unit kind (`mass`, `density` and `force` kinds also exist there) |
| `log_scale` | `1` for a log axis |
| `structure_types`, `data_types` | Structure types (1 to 3) and data types the variable is computed for |
| `datum_elevation` | The value is an elevation relative to the datum |
| `pros_forcing_curve` | One of the four PROS forcing hazard curves (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`) |
| `fitted_by_pros_rb` | PROS-RB fits a hazard curve to it |
| `pros_secondary_eb1` | Floodwall secondary response computed from the EB1 forcing ([[CHESS PROS]]) |
| `cc_rule` | `combine` or `skip` in the XC/TC combiner |
| `cc_confidence_limit_method` | `tropical_only` or `als_relative` (the `q` family, which uses `config.q_u`) |
| `absolute_uncertainty`, `relative_uncertainty`, `relative_uncertainty_rule`, `jpm_uncertainty_treatment` | The `config` fields of `U_a` and `U_r` (empty = 0), the `tp_from_hm0` rule (`U_r = sqrt(1 + U) - 1`) and the JPM treatment (`combined`, `relative`, `none`) |
| `per_event` | One value per storm event (offered by the Storm Event Viewer and the annual distributions) |
| `armor_side`, `with_repairs`, `damage_summary` | Armor damage measures: `seaside` / `leeside`, with or without repairs, `series` or `yearly_mean_max` |

**Use in code.** The registry validates inputs where a name must come from a list. `arguments` validators cannot call functions, so the argument is declared `x string` and the first statement of the body is `mustBeMember(x, response_registry('output','names','per_event',true))`. The compute switch lists follow from it: structure types zero the switches of rows that do not apply (`setdiff` of all switches and the switches of the structure type), PROS-FB switches the registry switches off for its RB section, and `compute_storm_duration` is not a registry switch, so that step no longer touches it. Not in the registry: storm database columns, id columns (`storm_id`, `time`, `Year`, `Order`), `compute_damaging_depth_Ks`, `compute_storm_duration`, `q_overflow` and `Q_vol_overflow`.
