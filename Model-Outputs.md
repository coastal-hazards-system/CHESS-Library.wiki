# Model Outputs

Every output folder and file name comes from one function, `chess.ProjectPaths.build`, so the library and the GUI write the same layout. The workflow folder and name come from the single workflow table `chess.Model.workflows`. `chess.ProjectPaths.parse_run_file(file_name)` reads a run file name (`<db>_<workflow>_config_file`, `_project_forcing`, `_project_responses` or `_sampling_seed`, with an optional `_prev` backup suffix) back into its storm database, workflow and file type. A model holds the paths of its run as `model.paths` ([[Class Reference]]).

## Folder layout

```
<outfolder>/<project_name>/
    Event_Database/
        <db>.mat                              storm + prob_mass + db_info (shared by every PSE)
        <db>_raw_files.mat                    raw converted CHS files (CHS_Data)
    Tides/                                    tide files of a chess.Project (project.download_tide_file)
    CHESS_project_<project_name>.mat          chess.Project only (script projects and GUI)
    PSE/<struc_id>/<case_name>/<WF>/
        <db>_<wflow>_config_file.mat          config of the run
        <db>_<wflow>_project_forcing.mat      project forcing (cache for hotstart)
        <db>_<wflow>_project_responses.mat    responses (Resp)
        <db>_<wflow>_sampling_seed.mat        LCS only: sampled life cycles
        RB1_<dataset>/  RB3/  FB1_<dataset>/  FB3/            PROS: plots and per-dataset outputs
        Export/                               CSV result tables and the config as JSON
```

| Level | Meaning |
|---|---|
| `project_name` | The project. One storm database per savepoint, shared by everything below |
| `struc_id` | The PSE (structure transect) |
| `case_name` | An alternative of that PSE (e.g. existing vs. raised crest) |
| `<WF>` | The workflow folder |

| `workflow` | `<WF>` | `<wflow>` |
|---|---|---|
| 1 | `PROS` | `PROS-RB` |
| 2 | `DET` | `DET` |
| 3 | `LCS` | `LCS` |
| 4 | `PROS` | `PROS-FB` |

`<db>` is the storm database name: `config.storm_db` when set, else `<region>_SP<id>` for CHS input (e.g. `CHS-NA_SP05572`), or the file name of a `storm` + `prob_mass` `.mat`. The PROS plot folders are `RB1_<dataset>` (Peaks: `Default`, `WLP`, `WHP`) and `RB3` (Timeseries) for PROS-RB, `FB1_<dataset>` and `FB3` for PROS-FB ([[CHESS PROS]]). There is no other per-workflow subfolder: the LCS damage progression is part of `Resp` (`Resp.Timeseries.Default.<storm type>.S`).

## Files

| File | Written by | Holds |
|---|---|---|
| `<db>_raw_files.mat` | `chess.CoastalHazardSystem.build` | `CHS_Data`: every converted CHS storm file (data, attributes, headers, units) |
| `<db>.mat` | `chess.CoastalHazardSystem.build` (CHS input) or `import_user_storm` (storm `.mat`) | `storm` (by storm type → data type → dataset; Peaks rows `[SWL Hm0 Tp wDir peak date]`, Timeseries `[SWL Hm0 Tp wDir date dt]`, no storm duration), `prob_mass`, `db_info` |
| `*_config_file.mat` | `chess.Model.create`, updated through the run | `config` and the PSE geometry (`structure`) |
| `*_project_forcing.mat` | `model.build_forcing` (once per run, at its last step) | `project_forcing`: replicates (PROS), life cycles (LCS) or storms (DET), complete (uncertainty and adjustments applied) |
| `*_project_responses.mat` | `model.compute_responses` | `Resp`: responses, hazard curves or life-cycle summaries |
| `*_sampling_seed.mat` | `chess.Model.LifeCycle` | Sampling mode, sampled storm IDs per life cycle, raw XC copula samples |
| `Export/` files | `model.export_results` (`chess.Export.results`) | The tables of `Resp` as CSV and the config as JSON, in the `unit_system` of the run |
| `CHESS_project_<project_name>.mat` | `project.save` | `project`: the project struct ([[CHESS Project Class]]) |

A `project_forcing.mat` on disk is always complete: it is written once, after the uncertainty and adjustment steps, together with `config.forcing_stamp` in the config file. Only a forcing with that stamp is reused by a hotstart ([[Hotstart Levels]]).

The `Export` files start with `<db>_<wflow>`. PROS: per dataset and storm type, one hazard curve file per response (`..._hazard_curve_<response>.csv`), one summary file per confidence limit (`..._summary_CL<p>.csv`), the exceedance at the response grid (`..._exceedance_at_response_<response>.csv`) and `..._variables.csv`. DET: `..._storm_maxima.csv`. LCS: the reliability, probability of failure, damage and repair summaries ([`chess.Export.results`](Class-Reference#chessexport)). Values are in `config.unit_system`; the `.mat` results stay SI.

### File format (`-v7.3`)

Every `.mat` CHESS writes is saved with `-v7.3` (HDF5): the run config, the storm database `<db>.mat`, the raw `<db>_raw_files.mat`, the project file, `project_forcing`, `project_responses` and the LCS sampling seed. Later `-append` saves keep the file's format. This means:

- **One reader in Python.** Every output opens with `h5py`, or with `mat73` (`mat73.loadmat(file)`), which returns MATLAB structs and cells as nested dicts and lists. `scipy.io.loadmat` does not read `-v7.3` files.
- **No 2 GB limit.** `-v7` caps each variable at 2 GB; HDF5 does not, so large LCS forcing and responses save.

### Project forcing fields

All workflows store two wave heights: `Hm0_offshore` (no depth limitation, used by the Goda pressures and the damaging depth) and `Hm0_toe` (depth limited at the toe, used by every other response). See [[Model Conventions]].

| Workflow | `project_forcing` layout (per data type, dataset and storm type) |
|---|---|
| PROS-RB / PROS-FB | `SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`, `storm_duration` (event length [days], one value per storm), `dt` (Timeseries only: row time step [days]), plus `storm_id` and `time` (one entry per storm, in the same row order; used by the Storm Event Viewer and Response Table): one cell per storm, each `[nSteps × 21]` (XC) or `[nSteps × 445]` (TC), one column per replicate with the z = 0 replicate in column 11 / 223 ([[CHESS PROS]]); plus `TC_Prob` for TC |
| DET | `SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`, `storm_duration`, `dt` (Timeseries only), `storm_id`, `time`: one cell per storm, a single column. The DET `Resp` does not repeat these histories: read them here, same rows ([[CHESS DET]]) |
| LCS | One matrix per life cycle: Peaks `[nEvents × 10]` (column 10 `storm_duration`), Timeseries `[nHours × 12]` (column 10 `dt`, 11 `step`, 12 `storm_duration`), columns named by `chess.Common.lcs_columns` ([[CHESS LCS]]) |

The deterministic PROS values are the z = 0 column. A multi-line stage 2 forcing has the same layout, with the wave heights transmitted over stage 1 ([Multi-line transects](Model-Conventions#multi-line-transects)).

### Response names, labels and units

The fields stored in `project_forcing` and in the responses file are the rows of the response registry (`chess.Common.response_registry`, [[Model Architecture]]); labels, units and log scaling are read from it by `chess.Common.response_library_headers`. Registry order is the dropdown order of the GUI and the plots.

| Group | Names (registry order) | Structure types |
|---|---|---|
| Forcing | `SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`, `h`, `Rc` | all |
| Wave and runup | `Hm0t`, `R2p`, `R2p_SWL` | Levee, Rubblemound |
| Armor stone | `Dn50`, `Dn50_Lee` | Rubblemound |
| Pressure | `p1` | Floodwall |
| Overtopping | `q`, `q_wave_ot`, `Q_vol`, `Q_vol_wave_ot` (`Q_vol*` for Timeseries only) | all |
| Damaging depth | `DamDepthElev`, `DamDepth` | all |
| Goda pressures | `p2dyn`, `p2sta`, `p2total`, `p3dyn`, `p3sta`, `p3total`, `pu` | Floodwall |
| Nappe flow | `X_low`, `X_up`, `X_c_surge`, `Bx`, `theta_low`, `theta_up`, `theta_center`, `Bjet`, `Vjet`, `Fjet` | Floodwall |
| Armor damage (Timeseries, Rubblemound) | `S_seaside_no_repairs`, `S_seaside_with_repairs`, `S_leeside_no_repairs`, `S_leeside_with_repairs`, `Smax`, `LSmax` | Rubblemound |

Axis labels use LaTeX and write the unit as `[unit]`, with no space after the bracket: `SWL [m, IGLD85]`, `$P_1$ [Pa]`, `q [$m^3$/s per m]`. The saved results are SI; plots and exports convert to the `unit_system` of the run (`chess.Common.chess_units`). Units by group (SI): m for lengths and elevations, s for `Tp`, Pa for pressures, `$m^3$/s per m` for `q` and `q_wave_ot`, `$m^3$ per m` for `Q_vol` and `Q_vol_wave_ot`, deg for the `theta_*` angles, m/s for `Vjet`, N/m for `Fjet`, none for the damage measures. The Goda components are labelled `$P_2$ (Dynamic)`, `(Static)`, `(Total)` and `$P_3$ (Dynamic)`, `(Static)`, `(Total)`; `pu` is `$P_u$`.

`q_overflow` and `Q_vol_overflow` are **not outputs**. `q_overflow` is an internal term of the EurOtop discharge (`q = q_wave_ot + q_overflow`, [[EurOtop Overtopping Discharge q]]); only `q` and `q_wave_ot` are stored. Storm database columns and id columns (`storm_id`, `time`) are not registry rows either.

### Storm database details (`db_info`)

Set when the database is built and applied to `config` on every run (`chess.Model.apply_storm_database_info`):

- **Bias and uncertainty** for SWL and Hm0, and where they came from (`chs_dependencies` or `manual`).
- **Offshore elevation** of the savepoint (study grid, positive up), its source and the distance to the grid point.
- **Savepoint coordinates**, `Nyrs_XC` / `Nstm_XC`, the source file and the **build date**. A rebuilt database has a new build date, which makes later runs resample ([[Hotstart Levels]]).

## Sharing and reuse

- The storm database is built once and **always holds the whole CHS input**: every complete storm type and data type present, whatever the first run asked for. Each run selects what it needs.
- A run asking for something the database lacks (e.g. WLP) rebuilds `<db>.mat` from `<db>_raw_files.mat` without converting the HDF5 files again.
- A different savepoint or region writes a different `<db>`; nothing is overwritten.
- An LCS reference case (`ref_case_name`) is looked up in the same project and PSE, with the same `<db>`.
- Paths stored inside saved files are not used to find them, so a moved or renamed project folder still works.
