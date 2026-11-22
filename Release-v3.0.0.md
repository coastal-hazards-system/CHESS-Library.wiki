# Release v3.0.0

Release v3.0.0 moves the CHESS library from folders of functions (v2.0.0 and v2.1.0, the `CHESS_Library` folder of the `main` branch) to an object-oriented library, the `chess` package (`CHESS_Library/+chess`). It is a breaking release for scripts and for GUI project files; the input files, the output folders and the numbers are not changed. Read [Upgrading](#upgrading) before you open an existing project or re-run a script.

## Contents

1. [Upgrading](#upgrading)
2. [Breaking changes](#breaking-changes)
3. [Results](#results)
4. [New in v3](#new-in-v3)
5. [Requirements](#requirements)
6. [Not changed](#not-changed)

## Upgrading

The full guide is [[Migrating from v2]]: the table of every v2 function and script and its v3 class or method, the conversion of v2 projects, what to redo and what was removed. The short version:

1. **Convert each GUI project once** with `CHESS_Library/Tools/convert_v2_project`. `chess.Project.open` and the v3 GUI refuse a v2 project file (`chess:Project:oldProjectFormat`). The tool keeps a backup of the original file.
2. **Rewrite scripts** that call v2 functions by name. A run is `model = chess.Model.create(input_file)` followed by `model.run()`, or the four steps `prepare_storm_database`, `build_forcing`, `compute_responses` ([[Getting Started]]). `CHESS_Usage_Example.m` shows both.
3. **Rebuild every storm database**, and delete the cached `project_forcing.mat` files (or run every case as a Coldstart): the cache holds no library version, so a forcing written by v2 is reused silently when the config is unchanged ([[Hotstart Levels]]).
4. **Add `nearshore_slope` to every rubble mound PSE and input file** if it is not there yet (required since v2.1.0).

## Breaking changes

- **Everything is called as `chess.<name>`.** The functions of v2 (`call_input_parser`, `call_chs_data_formatter`, `call_chess_boundary_conditions`, `call_project_response`, `chess_pros`, `chess_det`, `CHESS_JPM`, `CHESS_PST`, the equation functions, the NOAA tools, ...) no longer exist under those names. The `config`, `structure`, `storm`, `project_forcing` and `Resp` structs are still there, but they are held by the model and returned by its methods instead of being passed from function to function. The old and the new names are in [[Migrating from v2]]; the new API is in [[Class Reference]].
- **The project file format changed.** The v2 GUI saved a `chessProject` object; v3 saves the plain struct of `chess.Project` ([[CHESS Project Class]]).
- **Error identifiers changed** with the package (`validate_config:invalidInputs` is `chess:Config:validate:invalidInputs`, `noaa:noConnection` is `chess:NOAA:noConnection`, and so on).
- **The hazard-curve fits are objects.** The options structs of `CHESS_JPM` and `CHESS_PST` are now properties set by name-value pairs, and the `response_grid` option is gone (each response has a fixed grid).
- **Removed** (no v3 equivalent): the retired equation files of v2, the multi-storm `estimate_storm_durations` table (use `chess.BoundaryConditions.storm_duration` per storm) and the public access to the internal pipeline helpers. The list is in [Removed](Migrating-from-v2#removed-with-no-v3-equivalent).

## Results

The results are the same as v2.1.0. Thirteen reference cases were run with both libraries and are **bit-identical** between v2.1.0 and v3: DET (2 cases), LCS (2), PROS response based, frequency based, AEP and time series on a rubble mound, levee (2) and floodwall (3). Not covered by that comparison: multi-line stage 2, LCS reference-case reuse and the storm database build from a CHS zip. Every change of [[Release v2.1.0]] (dry toe NaN, stone size validity, Hm0 floor, forcing uncertainty, fixed hazard grids, `nearshore_slope`) is in v3 unchanged. Rule 7 of the leeside stone size validity (the relative run-up range of the leeside paper) is not applied in v2.1.0 and is not applied in v3 ([[Rubblemound Stability ANN]]).

A v2.0.0 or older result is not comparable with v3, for the reasons listed in [[Release v2.1.0]].

## New in v3

- **The `chess` package.** Classes: `chess.Model` (children `Pros`, `Deterministic`, `LifeCycle`), `chess.ProtectionSystem` (children `Levee`, `Floodwall`, `RubbleMound`), `chess.ExtremeValueAnalysis` (children `JointProbabilityMethod`, `ProbabilisticSimulationTechnique`), `chess.CoastalHazardSystem`, `chess.Hotstart` and `chess.Project`; function packages `chess.Config`, `chess.ProjectPaths`, `chess.BoundaryConditions`, `chess.Equations`, `chess.Common`, `chess.Export`, `chess.NOAA` and `chess.Visualization`. Every public member is listed on [[Class Reference]], and how the classes work together on [[Model Architecture]]. `help chess.<name>` shows the same help in MATLAB.
- **`unit_system` (SI or Imperial).** The input files and the PSE templates have a `unit_system` row. Imperial dimensional inputs are converted to SI when the file is read (`chess.Config.to_SI`); `config`, the forcing, the responses and every saved `.mat` are SI, and the exported tables and plots use the unit system of the run. The GUI Project Creation Wizard offers SI and Imperial ([[config_reference]]).
- **`chess.Project`.** The project record behind the GUI is a class with a script API: a project built from a script opens in the GUI and a GUI project runs from a script (`chess.Project.create`, `import_storm_database`, `add_alternative`, `run_settings`, `run`, `chess.Project.open`; [[CHESS Project Class]]).
- **Protection system objects.** The geometry and the response methods of a structure live in one object (`pse.runup_and_overtopping`, `pse.wall_pressures`, `pse.stone_sizes`, ...); the dry-toe NaN rule is applied in one place.
- **Result export.** `compute_responses` writes the result tables as CSV files and the config as JSON to an `Export` folder next to the results; `model.export_results()` writes them again from a saved run ([[Model Outputs]]).
- **ANN weights in the package.** The rubble mound stone size networks and their two weight files are in `CHESS_Library/+chess/+Equations` ([[Rubblemound Stability ANN]]); the empirical coefficient file is in `+chess/+ProtectionSystem`.
- **`Tools/convert_v2_project`.** The one-time converter of v2 GUI project files.
- **PROS hazard curve plots.** The AEF axis runs from 10 to 1e-3 (it ran to 1e-4), the range of the stored `x_plot` curves; the AEP axis stays 1 to 1e-3 ([[Visualization]]).
- **Documentation.** This wiki is rewritten for the classes: the workflow pages ([[CHESS PROS]], [[CHESS LCS]], [[CHESS DET]]), [[Model Architecture]], [[Class Reference]] and [[Migrating from v2]] are new or rewritten, and the equation pages name the `chess.Equations` and `chess.ProtectionSystem` functions.

## Requirements

- MATLAB with the Statistics and Machine Learning Toolbox ([[Getting Started]]).
- MATLAB R2022b or later.
- The library on the path: `addpath('CHESS_Library'); chess_setup_path;`. `chess_setup_path` keeps the `Tools` folders off the path; add `CHESS_Library/Tools/convert_v2_project` yourself to convert a project.
- The CHS_Dependencies folder of the study region for tropical storms, bias and uncertainty, and the offshore elevation, as in v2.

## Not changed

- The input files, the PSE templates (apart from the new `unit_system` row), the storm database file layout (`storm`, `prob_mass`, `db_info`) and the output folder layout ([[Model Inputs]], [[Model Outputs]]).
- The workflows and their numbers: workflow 1 PROS (response based), 2 DET, 3 LCS, 4 PROS-FB.
- The open items noted on [[Release v2.1.0]] (overtopping Eq. 5.18 random draw, the damaging depth uncertainty treatment) stay open.
- The GUI entry point (`CHESS_UI_Call.m`) and the window layout ([[GUI Walkthrough]]).
