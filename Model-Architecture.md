# Model Architecture

CHESS turns a population of coastal storms into the probabilistic response of one coastal structure transect, a **Protective System Element (PSE)**. The exception is a **multi-line transect**: two structures in line, where the second (stage 2) is forced by the waves transmitted over the first (stage 1) instead of by the storm database ([Multi-line transects](Model-Conventions#multi-line-transects)). Every run follows the same steps. The library script (`CHESS_Usage_Example.m`) and the GUI call the same classes; only the input screens differ. Every class and function named here is listed with its inputs and outputs on [[Class Reference]].

## The building blocks

| Block | What it is | Class or source |
|---|---|---|
| **Configuration (`config`)** | Project details, the PSE, the workflow and every switch. A plain struct, saved with the run | A PSE input file (`CHESS_*_inputs.xlsx` or `PSE_Templates/*.csv`) read by `chess.Config.read`. See [[Model Inputs]] and [[config_reference]] |
| **Protection system (PSE)** | The 1-D cross-section and the structure responses computed on it | `chess.ProtectionSystem` and its children `.Levee`, `.Floodwall`, `.RubbleMound` |
| **Storm database** | Every storm at the savepoint (water level and waves, Peaks and/or Timeseries), TC storm weights, bias and uncertainty | `chess.CoastalHazardSystem`: a light description of the data; the data (`storm`, `prob_mass`) is returned by `read()` and never kept on the object. Built from CHS savepoint files or a prepared `.mat` ([[Model Inputs]]) |
| **Hotstart** | What of a saved run of the same case can be reused | `chess.Hotstart` ([[Hotstart Levels]]) |
| **Hazard curve methods** | Hazard curves of a response with confidence limits | `chess.ExtremeValueAnalysis.JointProbabilityMethod` (TC) and `.ProbabilisticSimulationTechnique` (XC) |
| **Uncertainty** | Forcing uncertainty (SWL, Hm0) and response uncertainty (q, R2%, Dn50, P1) | `CHS_Dependencies` (by region) or manual values, and `primary_responses_epistemic_uncertainties.txt` |

## Class hierarchy

`chess.Model` is the only class that knows the pipeline. The other classes are calculators: they take plain arrays (or, for the storm database, file names) and do not call `chess.Model` or each other, with two exceptions: `chess.ProtectionSystem.plot_geometry` uses the transect plot of `chess.Visualization`, and `chess.Hotstart` uses `chess.ProjectPaths`.

```
chess.Model (abstract, handle)                  the run: create, prepare_storm_database, build_forcing, compute_responses
├── chess.Model.Pros                            workflow 1 (PROS-RB) and 4 (PROS-FB)
├── chess.Model.Deterministic                   workflow 2 (DET)
└── chess.Model.LifeCycle                       workflow 3 (LCS)

chess.ProtectionSystem (abstract)               geometry + structure responses
├── chess.ProtectionSystem.Levee                struc_type 1
├── chess.ProtectionSystem.Floodwall            struc_type 2
└── chess.ProtectionSystem.RubbleMound          struc_type 3

chess.ExtremeValueAnalysis (abstract)           hazard curve settings and shared tools
├── chess.ExtremeValueAnalysis.JointProbabilityMethod                TC
└── chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique      XC

chess.CoastalHazardSystem (handle)              storm database of a CHS savepoint
chess.Hotstart (handle)                         reuse of a saved run
chess.Project (handle)                          PSEs, alternatives, storm databases and runs (GUI and scripts)
```

The function packages `chess.BoundaryConditions`, `chess.Config`, `chess.Common`, `chess.Equations`, `chess.Export`, `chess.NOAA`, `chess.ProjectPaths` and `chess.Visualization` hold the numbers-in, numbers-out code ([Function packages](Class-Reference#function-packages)).

`chess.Model.create` returns the child of `config.workflow`. The model holds:

| Property | Content |
|---|---|
| `config` | Parsed inputs plus the derived fields, 1x1 struct |
| `protection_system` | A `chess.ProtectionSystem` child |
| `storm_database` | A `chess.CoastalHazardSystem` (`[]` when the storm data is given to `build_forcing`) |
| `hotstart` | The `chess.Hotstart` of the run |
| `paths` | Dependent: output folders and files, from `chess.ProjectPaths.build` |

Forcing and responses are returned and saved to file; they are not kept as properties of the model.

## Pipeline

```
 PSE input file ──► 1. SETUP                chess.Model.create
                        │                  chess.Config.read → chess.Config.validate → chess.Config.apply_rules
                        │                  chess.ProjectPaths.build, chess.Hotstart.resolve,
                        │                  chess.ProtectionSystem.create → chess.Model.for_workflow
                        ▼
 CHS .zip/.h5/.mat ─► 2. STORM DATABASE      model.prepare_storm_database
                        │                  chess.CoastalHazardSystem.build → <db>.mat (storm, prob_mass, db_info)
                        ▼
                     3. BOUNDARY CONDITIONS  model.build_forcing
                        │   step 0  cache    complete saved project forcing (forcing_stamp) → loaded, done
                        │   step 1  build    build_storm_forcing (per child)
                        │                    PROS: 21/445 replicates (z = 0 in the middle)   LCS: life cycles   DET: every storm once
                        │   tide set-up      tide start hours shared across datasets
                        │   per dataset (data type × match type × storm type):
                        │     step 2  uncertainty  apply_forcing_uncertainty (PROS only)
                        │     step 3  adjust       apply_adjustments
                        │                          sea level change, random tides; Hm0_toe = depth limited Hm0_offshore (dry toe: NaN)
                        │   step 4  save     forcing_stamp + the only project_forcing save (-v7.3)
                        ▼
                     4. RESPONSES            model.compute_responses
                                           PROS: Pros.response_based_hazard_curves → hazard curves (PST / JPM)
                                           LCS:  LifeCycle.armor_reliability, damage_progression
                                           DET:  per-storm responses and maxima
                        ▼
                     Results + export      <db>_<wflow>_project_responses.mat, Export folder (CSV, JSON), chess.Visualization.CHESSPlots
```

`model.run()` calls `prepare_storm_database`, `build_forcing` and `compute_responses` in this order, with no extra logic, and returns `[responses, forcing]`.

| Step | Method | Output | Details |
|---|---|---|---|
| 1. Setup | `chess.Model.create` (static) | the model | [[config_reference]], [[Hotstart Levels]] |
| 2. Storm database | `model.prepare_storm_database` | `<db>.mat`: `storm`, `prob_mass`, `db_info` | [[Model Inputs]] |
| 3. Boundary conditions | `model.build_forcing` | `project_forcing` (built, perturbed, adjusted) | [Boundary conditions](#boundary-conditions-step-3) below |
| 4. Responses | `model.compute_responses` | `Resp` | [[PSE Hydraulic Responses]] |

### Setup (step 1): `chess.Model.create`

`chess.Model.create(source)` takes an input file (`.xlsx` or `.csv`), a config struct (already SI) or a saved run (`<db>_<workflow>_config_file.mat`; the model is rebuilt as saved and nothing is written). For an input file or a config struct it does, in order:

1. `chess.Config.read` (input file only): reads every section row, converts the dimensional inputs from `unit_system` to SI.
2. `chess.Config.validate`: every missing or invalid input of the workflow and of the structure, reported in one error ([Input validation](config_reference#input-validation)).
3. When `chs_zip` is given: the storm data is checked by file name (`chess.CoastalHazardSystem.inspect`, `storm_file_slots`) and the `chess.CoastalHazardSystem` object is created; a storm `.mat` input is validated and imported (`import_user_storm`). Without `chs_zip` the run folder is created and the storm data is passed to `build_forcing`.
4. `chess.Config.apply_rules`: structure rules, response restrictions and dependencies, defaults, confidence limit format, response uncertainties, output file paths.
5. `chess.Hotstart.resolve`: plans the reuse level against the saved config of the same case, prints it and applies it ([[Hotstart Levels]]).
6. `chess.ProtectionSystem.create`: the `Levee`, `Floodwall` or `RubbleMound` of `struc_type`. A multi-line stage 2 (`config.multiline` not empty) gets `multiline_stage = 2`.
7. `chess.Model.for_workflow`: the child class of `config.workflow`; the config file `<db>_<wflow>_config_file.mat` is saved (`config`, `structure`).

### Storm database (step 2): `prepare_storm_database`

An existing database that covers the request (storm types, Peaks/Timeseries, WLP/WHP, a valid `db_info`; `chess.CoastalHazardSystem.covers`) is kept. Otherwise it is built from the CHS input with `chess.CoastalHazardSystem.build`, the saved forcing of the run is discarded, `chess.Model.apply_storm_database_info` copies the database details (bias and uncertainty, XC record, offshore elevation) into `config`, and `chess.Model.check_offshore_elevation` stops a run that has no usable offshore elevation. A storm `.mat` input cannot be rebuilt (`chess:CoastalHazardSystem:noRebuild`): the request must be in the provided data.

`chess.CoastalHazardSystem.build` is the same code the GUI storm database wizard uses, so the same input gives the same database:

| Piece | Function | What it does |
|---|---|---|
| Convert | `chess.CoastalHazardSystem.convert_zip`, `convert_h5`, `strip_data_folders` | Unzips the CHS `.zip` into a temporary folder that is always removed, converts the named `.h5` files and keeps bare file names in `CHS_Data`; saved once to `<db>_raw_files.mat` |
| Build | `chess.CoastalHazardSystem.build_storm_database` | TC probability masses, the quality check per storm type, WLP/WHP priority datasets, the Timeseries peak replacer, forcing curation (`curate_storm_forcing`), `db_info` |
| CHS_Dependencies | `chess.CoastalHazardSystem.dependency_files` | The one registry of the CHS_Dependencies layout: file paths and availability flags (`tropical_statistics_available`, `bias_uncertainty_available`, ...) for every reader |
| Bias and uncertainty | `chess.CoastalHazardSystem.bias_and_uncertainty`, `savepoint_grid_row` | SWL and Hm0 bias and uncertainty and the offshore elevation, at the savepoint's row of the study grid |

A TC or CC request needs the region's TC statistics, else CHESS builds XC only. The database holds no storm duration: Peaks rows are `[SWL Hm0 Tp wDir peak_datenum]` and Timeseries rows `[SWL Hm0 Tp wDir datenum dt]` ([config_reference](config_reference#storm-database-layout)).

### Boundary conditions (step 3)

```matlab
forcing = model.build_forcing();                              % storm data from model.storm_database
forcing = model.build_forcing(storm, prob_mass);              % storm data given
forcing = model.build_forcing(storm, prob_mass, progress_function);
```

One method builds the project forcing (the boundary conditions of the structure). The result is `forcing.<Peaks|Timeseries>.<Default|WLP|WHP>.<XC|TC|CC>` ([Forcing datasets](#forcing-datasets)).

| Step | Method | What it does |
|---|---|---|
| 0. Cache | `build_forcing` with `chess.Hotstart.forcing_covers` | A saved `project_forcing.mat` is reused only when the config carries `forcing_stamp` (a `full` hotstart, [[Hotstart Levels]]) and the file covers the request. It is loaded and returned: no rebuild, no save. LCS reads the sampling mode of the saved life cycles back from the sampling seed file. Any other saved forcing file is deleted |
| 1. Build | `build_storm_forcing` (protected, one per child) | The whole request, per workflow. `Pros` and `Deterministic`: `format_storm_forcing` (with replicates for PROS: XC 21, TC 445 columns with z = 0 in the middle; one column for DET). `LifeCycle`: Monte Carlo sampling of storms into life cycles (writes the sampling seed file). The forcing builders attach `storm_duration` (from `config.storm_duration`, or the computed SWL duration for Timeseries, `chess.Model.storm_durations` → `chess.BoundaryConditions.storm_duration`); the storm database holds none. Multi-line stage 2: `stage1_forcing`. PROS and DET check that Peaks and Timeseries hold the same storm IDs in the same order |
| Tide set-up | `shared_tide_start_hours` (protected) | Tide start hours shared by every dataset of a storm type are drawn once, before the dataset loop (multi-line stage 2: none). `chess.BoundaryConditions.tides.read_series`, `start_hours` |
| 2. Uncertainty | `apply_forcing_uncertainty` (protected; `Pros` only) | Discrete normal z-scores applied with `chess.ExtremeValueAnalysis.apply_uncertainty`, then the Hm0 floor (`chess.CoastalHazardSystem.floor_wave_height`). LCS, DET and multi-line stage 2: none |
| 3. Adjust | `apply_adjustments` (protected) | Random tides (`chess.BoundaryConditions.tides.random_tide`), sea level change (`chess.BoundaryConditions.water_levels.sea_level_change`), depth limitation to `Hm0_toe` (`toe_wave_height` → `chess.BoundaryConditions.waves.depth_limitation`). Multi-line stage 2: none |
| 4. Save | `build_forcing` | Sets `config.forcing_stamp`, saves `project_forcing` once (`-v7.3`) and appends the config to the run's config file |

Steps 2 and 3 run inside one loop over the datasets (data type × match type × storm type). `project_forcing.mat` is written once per run, at step 4, so a forcing file on disk is always complete. The optional `progress_function(step, message)` is called with the step number (0-4) and a message; without it the messages go to the command window. The GUI maps the steps to its progress bar.

**Multi-line stage 2.** Step 1 loads stage 1's saved, adjusted forcing and replaces the wave heights with the waves transmitted over stage 1 (`stage1_forcing`: `chess.ProtectionSystem.transmitted_wave_height` of the stage 1 structure, then `Hm0_toe` depth limited at the stage 2 toe). Steps 2 and 3 do nothing, because stage 1's uncertainty, tides and sea level change are already in that forcing. The coupling to the stage 1 run is made by `chess.Model.couple_to_stage1` ([[Model Conventions]]).

The storm database, the run config and the complete project forcing are saved, so a rerun of the same case can skip what did not change ([[Hotstart Levels]]). File locations are on [[Model Outputs]].

### Responses (step 4): `compute_responses`

`compute_responses(forcing)` puts the resolved `offshore_elevation` into the protection system, saves the structure next to the config, then calls `dataset_responses` (protected, one per child) once per requested dataset: every Peaks dataset (`Default`, `WLP`, `WHP`, as requested) and the Timeseries `Default` dataset. The result is saved to the project responses file (variable `Resp`) and `export_results` writes the CSV tables and the config JSON. The structure responses of one dataset come from `hydraulic_responses` (also public as `model.compute_hydraulic_responses(forcing, storm_maxima)`), which calls the `chess.ProtectionSystem` methods.

## Which class owns which step

| Step | Owner | Calls |
|---|---|---|
| Create | `chess.Model.create` (static) | `chess.Config.read`, `validate`, `apply_rules`; `chess.CoastalHazardSystem.inspect` and the constructor; `chess.Hotstart`; `chess.ProjectPaths.build`; `chess.ProtectionSystem.create`; `chess.Model.for_workflow` |
| Prepare storm database | `chess.Model.prepare_storm_database` | `chess.CoastalHazardSystem.covers`, `build`; `chess.Model.apply_storm_database_info`, `check_offshore_elevation` |
| Build forcing | `chess.Model.build_forcing`; `build_storm_forcing` is supplied by the child | `chess.CoastalHazardSystem.read`; `chess.Hotstart.forcing_covers`; `chess.BoundaryConditions.*`; `chess.ExtremeValueAnalysis.apply_uncertainty` (PROS) |
| Compute responses | `chess.Model.compute_responses`; `dataset_responses` is supplied by the child | `chess.Model.hydraulic_responses` → `chess.ProtectionSystem` methods → `chess.Equations.*` |
| Hazard curves (PROS) | `chess.Model.Pros.response_based_hazard_curves`, `frequency_based_hazard_curves`, `combine_hazard_curves` | `chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique.compute_hazard` (XC), `JointProbabilityMethod.compute_hazard` (TC), `chess.ExtremeValueAnalysis.combine_storm_hazards` (CC) |
| Armor reliability and damage progression (LCS) | `chess.Model.LifeCycle.armor_reliability` (Peaks), `damage_progression` (Timeseries) | `chess.ProtectionSystem.RubbleMound.seaside_stability_margin`, `leeside_stability_margin`; `seaside_armor_damage`, `leeside_armor_damage`, `leeside_crest_velocity` |
| Export | `chess.Model.export_results` | `chess.Export.results` |
| Plots | `chess.Visualization.CHESSPlots` (factory) | Reads the saved run; [[Visualization]] |

## What each workflow does with the forcing

| `workflow` | Name | Class | Forcing (step 3) | Responses (step 4) | Answers |
|---|---|---|---|---|---|
| 1 | [[CHESS PROS]] (PROS-RB, response based) | `chess.Model.Pros` | Every storm, with uncertainty replicates | Response per replicate, then per storm type the hazard curve with confidence limits (`response_based_hazard_curves`), then CC (`combine_hazard_curves`) | What response has a 1% annual chance of being exceeded? |
| 4 | PROS-FB (frequency based) | `chess.Model.Pros` | As PROS | Forcing hazard curves first; `frequency_based` evaluates the responses on those curves | Same, for responses built from forcing hazard curves |
| 3 | [[CHESS LCS]] | `chess.Model.LifeCycle` | Monte Carlo life cycles of Poisson-sampled storms | Per-storm responses per life cycle; rubble mound only: `armor_reliability` on Peaks, `damage_progression` on Timeseries | How does the structure perform over a 50-year life? |
| 2 | [[CHESS DET]] | `chess.Model.Deterministic` | Every storm once, as recorded | Response per storm and the maximum of each response per storm, no statistics | What does each storm do to this structure? |

`chess.Model.workflows` is the table of workflow number, output folder and name used in file names: 1 `PROS` / `PROS-RB`, 2 `DET` / `DET`, 3 `LCS` / `LCS`, 4 `PROS` / `PROS-FB`.

## Storm type to hazard method (PROS)

| Storm sampling | Hazard method | Called from |
|---|---|---|
| XC (extratropical) | `chess.ExtremeValueAnalysis.ProbabilisticSimulationTechnique.compute_hazard` ([[CHESS PST]]) | `Pros.response_based_hazard_curves` |
| TC (tropical) | `chess.ExtremeValueAnalysis.JointProbabilityMethod.compute_hazard`, with the TC storm probability masses (`TC_Prob`) ([[CHESS JPM]]) | `Pros.response_based_hazard_curves` |
| CC (combined) | `chess.ExtremeValueAnalysis.combine_storm_hazards` on the XC and TC curves | `Pros.combine_hazard_curves` |

Forcing uncertainty of the PROS replicates is applied in `Pros.apply_forcing_uncertainty` through `chess.ExtremeValueAnalysis.apply_uncertainty`. In the LCS workflow XC storms are sampled by the record rate and a Gaussian copula of the peaks, TC storms by their probability masses ([[CHESS LCS]]).

## Forcing datasets

`build_forcing` loops over every dataset of the forcing struct and `compute_responses` calls `dataset_responses` once per dataset:

```
forcing.<data type>.<match type>.<storm type>
          Peaks        Default        XC
          Timeseries   WLP            TC
                       WHP            CC
```

Timeseries responses use the `Default` dataset only. `WLP` and `WHP` (water level and wave height priority Peaks) need both Peaks and Timeseries. PROS and DET forcing holds `XC` and/or `TC` (the `CC` hazard curves are made from them in the response step); LCS forcing also holds `CC`, the combined life cycles.

## Response, structure method and equation

All structure responses go through `hydraulic_responses`, which calls these `chess.ProtectionSystem` methods:

| Response | Method | Structures | Equation files (`chess.Equations`) |
|---|---|---|---|
| Runup (R2p), overtopping (q), overflow | `runup_and_overtopping` | all | `Eurotop_r2p_q_Final`; influence factors `wall_influence_factor`, `surface_roughness_influence_factor`, `oblique_waves_influence_factor` |
| Overtopping volume | `overtopping_volume` | all | none (integrates q over the time step) |
| Transmitted wave height, Kt | `transmitted_wave_height` | levee, rubble mound (the method exists on every structure; the registry switches it off for floodwalls) | `eurotop_wave_transmission` |
| Damaging depth | `damaging_depth` | all | `damaging_depth` |
| Armor stone size (Dn50), seaside and leeside | `RubbleMound.stone_sizes` | rubble mound | `ann_rubblemound_stability`; legacy switch: `legacy_rubblemound_stability` (`melby_Dn50_seaside_stability`, `van_gent_Dn50_leeside_stability`, `submerged_stone_armor_stability`); validity: `stone_size_validity` |
| Wall pressures | `Floodwall.wall_pressures` | floodwall | `goda_vertical_wall_pressure_distribution` |
| Nappe jet | `Floodwall.nappe_jet` | floodwall | `floodwall_nappe_response` |
| Armor reliability (LCS Peaks) | `RubbleMound.seaside_stability_margin`, `leeside_stability_margin` | rubble mound | `seaside_stability_margin`, `leeside_stability_margin` |
| Damage progression (LCS Timeseries) | `RubbleMound.seaside_armor_damage`, `leeside_armor_damage`, `leeside_crest_velocity` | rubble mound | `seaside_armor_stone_damage`, `leeside_armor_stone_damage`, `z1p_calc`, `u1p_calc` |

In the frequency-based workflow `Pros.frequency_based` also calls `wall_pressures` and `nappe_jet` directly. Every wave-driven response is NaN on a dry toe (`SWL - toe_elevation <= 0`).

## Forcing adjustments

| Adjustment | Model method | Function (`chess.BoundaryConditions`) |
|---|---|---|
| Random tides | `apply_adjustments`, `shared_tide_start_hours` | `tides.read_series`, `tides.start_hours`, `tides.random_tide` |
| Sea level change | `apply_adjustments` | `water_levels.sea_level_change` |
| Toe wave height (depth = SWL - toe; with `apply_depth_limitation = 1` the wave height is depth limited and a dry toe gives NaN; with 0, `Hm0_toe = Hm0_offshore` and the response rules catch the dry toe) | `toe_wave_height` | `waves.depth_limitation` (which uses `waves.wave_number`) |
| Storm duration | `chess.Model.storm_durations` | `storm_duration` |
| Multi-line stage 2 | `stage1_forcing` | none; uses `chess.ProtectionSystem.transmitted_wave_height` of the stage 1 structure |

## Files written by a run

All paths come from `chess.ProjectPaths.build` (see [[Model Outputs]]). `<db>` is the storm database name, `<wflow>` the workflow name.

| File | Written by | Content |
|---|---|---|
| `Event_Database/<db>.mat` | `chess.CoastalHazardSystem.build` or `import_user_storm` | `storm`, `prob_mass`, `db_info` |
| `Event_Database/<db>_raw_files.mat` | `chess.CoastalHazardSystem.build` | `CHS_Data` (converted CHS files) |
| `<wf folder>/<db>_<wflow>_config_file.mat` | `chess.Model.create`, updated by each step | `config`, `structure` |
| `<wf folder>/<db>_<wflow>_project_forcing.mat` | `model.build_forcing` | `project_forcing` |
| `<wf folder>/<db>_<wflow>_project_responses.mat` | `model.compute_responses` | `Resp` |
| `<wf folder>/<db>_<wflow>_sampling_seed.mat` | `chess.Model.LifeCycle` (workflow 3) | sampled storms, for reference-case reuse and `reuse_sampling` |
| `<wf folder>/Export/` | `model.export_results` (`chess.Export.results`) | CSV result tables and the config as JSON |

## Code map

| Package or file | Holds |
|---|---|
| `chess_setup_path.m` | Puts the library on the MATLAB path: every subfolder except those with a path segment named `Tools` or `Retired` |
| `+chess/Model.m`, `+Model/` | `chess.Model` and the children `Pros`, `Deterministic`, `LifeCycle` |
| `+chess/ProtectionSystem.m`, `+ProtectionSystem/` | `chess.ProtectionSystem` and the children `Levee`, `Floodwall`, `RubbleMound` (`CHESS_empirical_coefficients.txt`) |
| `+chess/ExtremeValueAnalysis.m`, `+ExtremeValueAnalysis/` | Hazard curve parent class, `JointProbabilityMethod`, `ProbabilisticSimulationTechnique` |
| `+chess/CoastalHazardSystem.m`, `+CoastalHazardSystem/` | The storm database class and the HDF5 converters `convert_h5`, `convert_zip` |
| `+chess/Hotstart.m`, `+chess/Project.m` | Reuse of a saved run; the project record shared by scripts and the GUI |
| `+Config/` | `read`, `read_sections`, `apply_rules`, `validate`, `input_rule`, `to_SI`, `from_SI`, `unit_fields`; `primary_responses_epistemic_uncertainties.txt` |
| `+ProjectPaths/` | `build`, `parse_run_file`, `sampling_seed_file` |
| `+BoundaryConditions/` | `storm_duration`; `+waves`, `+water_levels`, `+tides` |
| `+Equations/` | The response equations and influence factors ([[Structure Response Equations]]) |
| `+Common/` | Shared helpers: the response registry, units and constants, replicate and life-cycle column helpers, `mean_lake_level`, `haversine_km`, `pros_forcing_curves`, `discrete_standard_normal_scores` (with `discrete_norm_20.txt` / `discrete_norm_444.txt`) |
| `+Export/` | `results`: the CSV and JSON export |
| `+NOAA/` | NOAA CO-OPS station catalog, water level and tide prediction downloads, `create_tide_file` ([[NOAA CO-OPS Water Levels]]); `private/noaa_endpoints.m` holds the base URLs |
| `+Visualization/` | `CHESSPlots` (factory) and the plot classes `CHESSPlotsBase`, `pros_methods`, `det_methods`, `lcs_methods`, `aux_methods` ([[Visualization]]) |
| `PSE_Templates/` | One input template per structure type (`.csv`, `.xlsx`) |
| `Tools/` | Stand-alone utilities, off the MATLAB path: storm duration scripts, the normal curve discretizer, `convert_v2_project` ([[Migrating from v2]]) |
| `GUI/` | The CHESS app. `chessController` holds the app state; `chessProjectView` presents a `chess.Project` to the app; `chessRunPlanner` (run planning and execution) and `chessResults` (results loading and plot catalog) are helper classes. The GUI calls the library classes: it holds no second implementation |
| `CHESS_Usage_Example.m`, `CHESS_UI_Call.m` | Repository root: the script example and the GUI launcher |

## Help and argument hints

`help chess.Model`, `help chess.Model.create`, `help chess.ProtectionSystem.RubbleMound` and so on show the class and method help; `help chess.Equations.damaging_depth` shows a function's. The headers give the syntax, the inputs and outputs with units, and See also. `CHESS_Library/functionSignatures.json` provides Tab completion hints.

## Response registry (`chess.Common.response_registry`)

The registry is the single list of the forcing variables, structure responses and armor damage measures that CHESS stores. One row describes one variable; the compute switches, plot lists, labels and hazard curve rules all read it instead of keeping their own lists. Lists that depend on position, such as the output order of the Goda and nappe equations, stay written by hand.

```matlab
rows     = chess.Common.response_registry('structure_type', 3, 'kind', 'response');
names    = chess.Common.response_registry('output', 'names', 'per_event', true);
switches = chess.Common.response_registry('output', 'switches', 'structure_type', 2);
```

**Outputs.** `'rows'` (default) returns an N x 1 struct array of the matching rows, `'names'` a 1 x N cell array of names and `'switches'` a 1 x M cell array of the distinct, non-empty `compute_switch` values, in first-appearance order. Rows are always in registry order, which is the dropdown order; no match gives an empty result. The table is built once and held between calls.

**Filters** (name-value pairs, combined with AND; an omitted filter does not filter): `name` (unknown names are dropped without error), `kind` (`forcing`, `response`, `armor_damage`), `structure_type` (1 to 3), `data_type` (`Peaks` or `Timeseries`), `compute_switch`, the logical flags `datum_elevation`, `pros_forcing_curve`, `partition_uncertainty`, `fitted_by_pros_rb`, `pros_secondary_eb1`, `per_event`, `with_repairs`, and the text fields `cc_rule`, `cc_confidence_limit_method`, `armor_side`, `damage_summary`.

**Row fields.**

| Field | Content |
|---|---|
| `name`, `kind` | Field name in `project_forcing` / `Resp`; `forcing`, `response` or `armor_damage` |
| `compute_switch` | The `config` switch that computes it (empty for forcing and armor damage; damage is gated by `csr_call_dpa`) |
| `display_name`, `axis_label` | LaTeX legend and axis labels; `{datum}` in the axis label is replaced by `config.project_datum`, `{unit}` by the unit symbol of the display unit system |
| `unit_label`, `unit_kind` | SI unit text and its dimension (`length`, `time`, `pressure`, `discharge_per_length`, `volume_per_length`, `angle`, `velocity`, `force_per_length`, `dimensionless`), taken from `chess.Common.chess_units`, the single source of SI symbols per unit kind (`mass`, `density` and `force` kinds also exist there) |
| `log_scale` | `1` for a log axis |
| `structure_types`, `data_types` | Structure types (1 to 3) and data types the variable is computed for |
| `datum_elevation` | The value is an elevation relative to the datum |
| `pros_forcing_curve` | One of the four PROS forcing hazard curves (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`) |
| `partition_uncertainty` | PROS-RB TC forcing curve built from the z = 0 values with the first uncertainty partition and fitted with the uncertainty left after it |
| `fitted_by_pros_rb` | PROS-RB fits a hazard curve to it |
| `pros_secondary_eb1` | Floodwall secondary response computed from the EB1 forcing ([[CHESS PROS]]) |
| `cc_rule` | `combine` or `skip` in the XC/TC combiner |
| `cc_confidence_limit_method` | `tropical_only` or `als_relative` (the `q` family, which uses `config.q_u`) |
| `absolute_uncertainty`, `relative_uncertainty`, `relative_uncertainty_rule`, `jpm_uncertainty_treatment` | The `config` fields of `U_a` and `U_r` (empty = 0), the `tp_from_hm0` rule (`U_r = sqrt(1 + U) - 1`) and the JPM treatment (`combined`, `relative`, `none`) |
| `per_event` | One value per storm event (offered by the Storm Event Viewer and the annual distributions) |
| `armor_side`, `with_repairs`, `damage_summary` | Armor damage measures: `seaside` / `leeside`, with or without repairs, `series` or `yearly_mean_max` |
| `hazard_grid` | Response grid of the PROS hazard curves (`chess.Common.response_hazard_grid`): empty = the default of `unit_kind`, or a struct overriding it |

**Use in code.** The registry validates inputs where a name must come from a list: `mustBeMember(x, chess.Common.response_registry('output','names','per_event',true))`. The compute switch lists follow from it: `chess.Config.apply_rules` zeroes the switches of rows that do not apply to the structure type (`setdiff` of all switches and the switches of the structure type), PROS-FB switches the registry switches off for its RB section, and `compute_storm_duration` is not a registry switch. Not in the registry: storm database columns, id columns (`storm_id`, `time`, `Year`, `Order`), `compute_damaging_depth_Ks`, `compute_storm_duration`, `q_overflow` and `Q_vol_overflow`.
