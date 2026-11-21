# Getting Started

The Coastal Hazards, Engineering and Structures System (CHESS) runs in MATLAB, either as a script (the library) or through the CHESS app (the GUI). Both use the same functions and write the same output folders.

## What you need

1. **MATLAB** with the Statistics and Machine Learning Toolbox (copulas, distributions).
2. **The CHESS library** on the MATLAB path: `addpath('CHESS_Library'); chess_setup_path;`. `chess_setup_path.m` adds every subfolder of `CHESS_Library` except those inside `Tools/` (stand-alone utilities) and any `Retired/` folder (such as `Structure_Responses/Equations/Retired/`, retired equations), which stay off the path. The GUI and `CHESS_Usage_Example.m` call it for you.
3. **Storm data** for your site: CHS savepoint files from the [Coastal Hazards System](https://chs.erdc.dren.mil) (Peaks and/or Timeseries, water level and wave files), or a prepared storm database ([[Model Inputs]]).
4. **CHS_Dependencies** for the CHS region, needed for tropical storms (TC/CC), bias and uncertainty, and the savepoint's offshore elevation. Without it CHESS runs extratropical storms only.
5. **Optional:** a NOAA tide prediction file, for random tides ([[Model Inputs]], [[NOAA CO-OPS Water Levels]]).

### Downloading CHS data

On the CHS site: choose a regional study, apply the **Base Modeling** filter, and pick the savepoint for your project. Download the Peaks and/or Timeseries files of **both** models of the savepoint (ADCIRC for water level, plus the wave model: STWAVE, WAM or SWAN), for the storm types you need (XC, TC or both). The CHS [quick guide](https://chs.erdc.dren.mil/Content/documents/CHSQuickGuide.pdf) walks through the site.

## Running with the library

1. Copy the template for your structure type from `PSE_Templates/` (or a `CHESS_*_inputs.xlsx`) and fill it in ([[config_reference]]). Every input is SI (m, s, kg); Imperial inputs are not converted. `call_input_parser` checks the inputs of the workflow and of the structure up front and stops with one error listing every problem ([Input validation](config_reference#input-validation)).
2. Point `chs_zip` at the CHS `.zip`, `.h5` or `.mat` file, and `chs_dependencies` at the CHS_Dependencies folder.
3. Run the four steps of `CHESS_Usage_Example.m`:

```matlab
[config, structure]            = call_input_parser(chess_input_file);                    % 1. setup
[storm, ~, prob_mass, config]  = call_chs_data_formatter(config);                            % 2. storm database
[project_forcing, config]      = call_chess_boundary_conditions(config, storm, prob_mass, structure); % 3. boundary conditions
Resp = call_project_response(config, project_forcing, structure);                          % 4. responses
```

Step 3 builds the project forcing, applies the forcing uncertainty (PROS) and the adjustments (sea level rise, random tides, depth limitation), and saves it once ([Boundary conditions](Model-Architecture#boundary-conditions-step-3)). An optional fifth input, `progress_fcn(step, message)`, receives its progress; by default the messages are printed to the command window.

Results go to `<outfolder>/<project_name>/PSE/<struc_id>/<case_name>/<workflow>/` ([[Model Outputs]]). Run the same case again and CHESS reuses what has not changed ([[Hotstart Levels]]). After upgrading to v2.1.0, rebuild the storm databases and delete cached `project_forcing.mat` files first ([[Release v2.1.0]]). A multi-line transect stage 2 needs a few extra steps between 1 and 2 ([Running a multi-line stage 2 from scripts](Model-Conventions#running-a-multi-line-stage-2-from-scripts)).

## Running with the GUI

Quick start and a tour of every part of the app: [[GUI Walkthrough]].

Open `CHESS_Library/GUI/CHESS_UI_canvas.mlapp` in MATLAB and run it.

1. **Project:** create a project (or import one from a project `.mat` or an exported `.zip`).
2. **Storm database:** import CHS `.zip`/`.h5`, a `CHS_Data` `.mat` or a storm + prob_mass `.mat`. The same file checks, forcing curation (Hm0 floor, water level fill values, storms without a water level), bias and uncertainty lookup and offshore elevation as the library are applied ([[Model Inputs]]). Projects are created in SI.
3. **Tides (optional):** pick a NOAA harmonic prediction station (filter the list by state or territory) and download a year of hourly predictions ([[NOAA CO-OPS Water Levels]]).
4. **PSEs:** create PSEs from the library templates and edit their values in the PSE Viewer.
5. **Run:** pick the PSE, alternative, workflow and storm database, then press Run. A case that already has results offers Hotstart, Coldstart or Load existing.
6. **Results:** hazard curves, life-cycle dashboards or per-storm plots, with pop-out figures and tables.

## Choosing a workflow

| You want to know | Workflow |
|---|---|
| The response at a given annual exceedance probability (design) | [[CHESS PROS]] (`workflow = 1`; `4` for PROS-FB) |
| How the structure performs and degrades over its service life | [[CHESS LCS]] (`workflow = 3`) |
| What each storm does to the structure | [[CHESS DET]] (`workflow = 2`) |

## Reporting a bug

Open an issue with:

- The error message from the command window (red text).
- The input file (config).
- The CHS savepoint: latitude, longitude, ADCIRC and wave savepoint IDs.
