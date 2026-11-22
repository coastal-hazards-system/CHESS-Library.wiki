# Getting Started

The Coastal Hazards, Engineering and Structures System (CHESS) runs in MATLAB, either from a script (the library) or through the CHESS app (the GUI). Both call the same classes of the `chess` package and write the same output folders. The classes are listed on [[Class Reference]]. Coming from v2? See [[Migrating from v2]] and [[Release v3.0.0]].

## What you need

1. **MATLAB R2022b or later** with the Statistics and Machine Learning Toolbox (copulas, distributions).
2. **The CHESS library** on the MATLAB path: `addpath('CHESS_Library'); chess_setup_path;`. `chess_setup_path.m` adds `CHESS_Library` and every subfolder of it, then removes every folder with a path segment named `Tools` (stand-alone utilities) or `Retired`. The library itself is the `chess` package (`CHESS_Library/+chess`): MATLAB finds it through the path entry for `CHESS_Library`, and its classes and functions are called as `chess.<name>`, for example `chess.Model.create`. The GUI launcher and `CHESS_Usage_Example.m` call `chess_setup_path` for you.
3. **Storm data** for your site: CHS savepoint files from the [Coastal Hazards System](https://chs.erdc.dren.mil) (Peaks and/or Timeseries, water level and wave files), or a prepared storm database ([[Model Inputs]]).
4. **CHS_Dependencies** for the CHS region, needed for tropical storms (TC/CC), bias and uncertainty, and the savepoint's offshore elevation. Without it CHESS runs extratropical storms only.
5. **Optional:** a NOAA tide prediction file, for random tides ([[Model Inputs]], [[NOAA CO-OPS Water Levels]]).

### Downloading CHS data

On the CHS site: choose a regional study, apply the **Base Modeling** filter, and pick the savepoint for your project. Download the Peaks and/or Timeseries files of **both** models of the savepoint (ADCIRC for water level, plus the wave model: STWAVE, WAM or SWAN), for the storm types you need (XC, TC or both). The CHS [quick guide](https://chs.erdc.dren.mil/Content/documents/CHSQuickGuide.pdf) walks through the site.

## Running with the library

1. Copy the template for your structure type from `PSE_Templates/` (or a `CHESS_*_inputs.xlsx` from the repository root) and fill it in ([[config_reference]]). The `unit_system` row (`SI` or `Imperial`) states the units the dimensional inputs are entered in; they are converted to SI when the file is read. `chess.Model.create` checks every input of the workflow and of the structure up front and stops with one error that lists every problem ([Input validation](config_reference#input-validation)).
2. Point `chs_zip` at the CHS `.zip`, `.h5` or `.mat` file, and `chs_dependencies` at the CHS_Dependencies folder.
3. Run the four steps of `CHESS_Usage_Example.m`:

```matlab
model     = chess.Model.create(chess_input_file);   % 1. set-up: read, validate, build the model of the workflow
            model.prepare_storm_database();         % 2. storm database (built from the CHS files, or an existing one kept)
forcing   = model.build_forcing();                  % 3. boundary conditions (project forcing)
responses = model.compute_responses(forcing);       % 4. responses
```

`model.run()` does steps 2 to 4 in one call and returns `[responses, forcing]`.

`chess.Model.create` returns the model of the requested workflow: `chess.Model.Pros` (`workflow` 1 and 4), `chess.Model.Deterministic` (2) or `chess.Model.LifeCycle` (3). The model holds `config` (the parsed inputs plus the derived fields), `protection_system` (a `chess.ProtectionSystem.Levee`, `.Floodwall` or `.RubbleMound`), `storm_database` (a `chess.CoastalHazardSystem`), `hotstart` (a `chess.Hotstart`) and `paths` (output folders and files). [[Model Architecture]] says which class owns which step.

Step 3 builds the project forcing, applies the forcing uncertainty (PROS) and the adjustments (sea level change, random tides, depth limitation), and saves it once ([Boundary conditions](Model-Architecture#boundary-conditions-step-3)). An optional third input of `build_forcing`, `progress_function(step, message)`, receives its progress; by default the messages are printed to the command window. The storm data can also be read and passed in directly: `[storm, prob_mass] = model.storm_database.read(); forcing = model.build_forcing(storm, prob_mass);`.

Results go to `<outfolder>/<project_name>/PSE/<struc_id>/<case_name>/<workflow>/` ([[Model Outputs]]). `compute_responses` also writes the result tables as CSV files (and the config as JSON) to the `Export` folder next to the results; `model.export_results()` writes them again from a saved run. Run the same case again and CHESS reuses what has not changed ([[Hotstart Levels]]). Saved `.mat` results are always SI; the exported tables and plots use the `unit_system` of the run. A multi-line transect stage 2 runs through `chess.Project` instead ([Running a multi-line stage 2 from scripts](Model-Conventions#running-a-multi-line-stage-2-from-scripts)).

### Projects from a script

`chess.Project` keeps PSEs, alternatives, storm databases and runs in one record, the same one the GUI opens: a project built from a script opens in the GUI, and a GUI project runs from a script. The commented block at the end of `CHESS_Usage_Example.m` shows it end to end (`chess.Project.create`, `import_storm_database`, `add_alternative`, `run_settings`, `run`, `chess.Project.open`). See [[CHESS Project Class]].

## Running with the GUI

Quick start and a tour of every part of the app: [[GUI Walkthrough]].

Run `CHESS_UI_Call.m` from the repository root: it puts the library on the path (`chess_setup_path`) and opens the app (`CHESS_UI_canvas_exported`). The app source is `CHESS_Library/GUI/CHESS_UI_canvas.mlapp`.

1. **Project:** create a project (or open an existing one, or import an exported `.zip`).
2. **Storm database:** import CHS `.zip`/`.h5`, a `CHS_Data` `.mat` or a storm + prob_mass `.mat`. The same file checks, forcing curation (Hm0 floor, water level fill values, storms without a water level), bias and uncertainty lookup and offshore elevation as the library are applied ([[Model Inputs]]).
3. **Tides (optional):** pick a NOAA harmonic prediction station (filter the list by state or territory) and download a year of hourly predictions ([[NOAA CO-OPS Water Levels]]).
4. **PSEs:** create PSEs from the library templates and edit their values in the PSE Viewer.
5. **Run:** pick the PSE, alternative, workflow and storm database, then press Run. A case that already has results offers Hotstart, Coldstart or Load existing.
6. **Results:** hazard curves, life-cycle dashboards or per-storm plots, with pop-out figures and tables.

## Choosing a workflow

| You want to know | Workflow | Model class |
|---|---|---|
| The response at a given annual exceedance probability (design) | [[CHESS PROS]] (`workflow = 1`; `4` for PROS-FB) | `chess.Model.Pros` |
| How the structure performs and degrades over its service life | [[CHESS LCS]] (`workflow = 3`) | `chess.Model.LifeCycle` |
| What each storm does to the structure | [[CHESS DET]] (`workflow = 2`) | `chess.Model.Deterministic` |

## Reporting a bug

Open an issue with:

- The error message from the command window (red text).
- The input file (config).
- The CHS savepoint: latitude, longitude, ADCIRC and wave savepoint IDs.
