# Model Outputs

Every output folder and file name comes from one function, `Setup/chess_paths.m`, so the library and the GUI write the same layout.

## Folder layout

```
<outfolder>/<project_name>/
    Event_Database/
        <db>.mat                              storm + prob_mass + db_info (shared by every PSE)
        <db>_raw_files.mat                    raw converted CHS files (CHS_Data)
    Tides/                                    GUI only
    CHESS_project_<project_name>.mat       GUI only
    PSE/<struc_id>/<case_name>/<WF>/
        <db>_<wflow>_config_file.mat          config of the run
        <db>_<wflow>_project_forcing.mat      project forcing (cache for hotstart)
        <db>_<wflow>_project_responses.mat    responses (Resp)
        <db>_<wflow>_sampling_seed.mat        LCS only: sampled life cycles
        RB1_<dataset>/  RB3/  FB1_<dataset>/  FB3/  LCS_DPA/     plots and per-dataset outputs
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

`<db>` is the storm database name: `config.storm_db` when set, else `<region>_SP<id>` for CHS input (e.g. `CHS-NA_SP05572`), or the file name of a `storm` + `prob_mass` `.mat`.

## Files

| File | Written by | Holds |
|---|---|---|
| `<db>_raw_files.mat` | `call_chs_data_formater.m` | `CHS_Data`: every converted CHS storm file (data, attributes, headers, units) |
| `<db>.mat` | `call_chs_data_formater.m` | `storm` (by storm type → data type → dataset), `prob_mass`, `db_info` |
| `*_config_file.mat` | `call_environment_setup.m`, updated through the run | `config` and the PSE geometry (`structure`) |
| `*_project_forcing.mat` | `call_chess_boundary_conditions.m` (once per run, at its last step) | `project_forcing`: replicates (PROS), life cycles (LCS) or storms (DET), complete (uncertainty and adjustments applied) |
| `*_project_responses.mat` | `call_project_response.m` | `Resp`: responses, hazard curves or life-cycle summaries |
| `*_sampling_seed.mat` | `chess_lcs.m` | Sampling mode, sampled storm IDs per life cycle, raw XC copula samples |
| `CHESS_project_<project_name>.mat` | GUI (`save_project`) | `chess_project`: the project object ([[CHESS Project Class]]) |

A `project_forcing.mat` on disk is always complete: it is written once, after the uncertainty and adjustment steps, together with `config.forcing_stamp` in the config file. Only a forcing with that stamp is reused by a hotstart ([[Hotstart Levels]]).

### File format (`-v7.3`)

Every `.mat` CHESS writes is saved with `-v7.3` (HDF5): the run config, the storm database `<db>.mat`, the raw `<db>_raw_files.mat`, the GUI project file, `project_forcing`, `project_responses` and the LCS sampling seed. Later `-append` saves keep the file's format. This means:

- **One reader in Python.** Every output opens with `h5py`, or with `mat73` (`mat73.loadmat(file)`), which returns MATLAB structs and cells as nested dicts and lists. `scipy.io.loadmat` does not read `-v7.3` files.
- **No 2 GB limit.** `-v7` caps each variable at 2 GB; HDF5 does not, so large LCS forcing and responses save.
- MATLAB reads both formats, so older `-v7` files still load in MATLAB. Python users need files saved by the current version (re-run the case).

### Project forcing fields

All workflows store two wave heights: `Hm0_offshore` (no depth limitation, used by the Goda pressures and the damaging depth) and `Hm0_toe` (depth limited at the toe, used by every other response). See [[Model Conventions]].

| Workflow | `project_forcing` layout (per data type, dataset and storm type) |
|---|---|
| PROS-RB / PROS-FB | `SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`, `storm_duration` (event length [days], one value per storm), `dt` (Timeseries only: row time step [days]), plus `storm_id` and `time` (one entry per storm, in the same row order; used by the Storm Event Viewer and Response Table): one cell per storm, each `[nSteps × 21]` (XC) or `[nSteps × 445]` (TC), one column per replicate with the z = 0 replicate in column 11 / 223 ([[CHESS PROS]]); plus `TC_Prob` for TC |
| DET | `SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`, `storm_duration`, `dt` (Timeseries only), `storm_id`, `time`: one cell per storm, a single column. The DET `Resp` does not repeat these histories: read them here, same rows ([[CHESS DET]]) |
| LCS | One matrix per life cycle: Peaks `[nEvents × 10]` (column 10 `storm_duration`), Timeseries `[nHours × 12]` (column 10 `dt`, 11 `step`, 12 `storm_duration`), columns named by `lcs_columns.m` ([[CHESS LCS]]) |

There are no `SWL_no_rep`, `Hm0_no_rep` or `Tp_no_rep` fields: the deterministic PROS values are the z = 0 column. Results saved with the old layout (20/444 PROS columns, `Hm0`/`Hm0_DL` DET fields, 9/10-column LCS matrices) must be re-run. A cached project forcing without `storm_duration` (PROS/DET) or with 11-column LCS Timeseries life cycles is not reused: the next run rebuilds it.

### Storm database details (`db_info`)

Set when the database is built and applied to `config` on every run:

- **Bias and uncertainty** for SWL and Hm0, and where they came from (`chs_dependencies` or `manual`).
- **Offshore elevation** of the savepoint (study grid, positive up), its source and the distance to the grid point.
- **Savepoint coordinates**, `Nyrs_XC` / `Nstm_XC`, the source file and the **build date**. A rebuilt database has a new build date, which makes later runs resample ([[Hotstart Levels]]).

## Sharing and reuse

- The storm database is built once and **always holds the whole CHS input**: every storm type and data type present, whatever the first run asked for. Each run selects what it needs.
- A run asking for something the database lacks (e.g. WLP) rebuilds `<db>.mat` from `<db>_raw_files.mat` without converting the HDF5 files again.
- A different savepoint or region writes a different `<db>`; nothing is overwritten.
- An LCS reference case (`ref_case_name`) is looked up in the same project and PSE, with the same `<db>`.
- Paths stored inside saved files are not used to find them, so a moved or renamed project folder still works.
