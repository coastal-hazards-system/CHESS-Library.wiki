# CHESS Project Class (chess.Project)

**Class:** `chess.Project < handle` ([Class Reference](Class-Reference#chessproject)), file `CHESS_Library/+chess/Project.m`.

`chess.Project` holds one CHESS project: its PSEs and their alternatives, the storm databases, the tide files, the project's `CHS_Dependencies` folder and the **runs** of every alternative (an index of the run files on disk). It is one record for script runs and for the GUI: a project built from a script opens in the app, and a project made in the app runs from a script. The app keeps every loaded project in memory as a `chess.Project` object and saves each one to its project file:

```
<root_folder>\<name>\CHESS_project_<name>.mat     (variable: project, a plain struct)
```

```matlab
project = chess.Project.create('My_Project', 'CHESS_Outputs', 'NAVD88', [5 50 95]);   % name, root folder, vertical datum, confidence limits
project.import_storm_database('SP01234', 'CHS_files.zip');                           % storm database of the project
template = chess.Project.structure_template(3);                                       % input rows of a rubble mound
inputs   = cell2struct([template.geometry(:, 4); template.properties(:, 4)], [template.geometry(:, 1); template.properties(:, 1)], 1);
project.add_alternative('Breakwater', 'Existing', 3, inputs);                         % PSE, alternative, structure type, inputs
project.save();
settings = project.run_settings('Breakwater', 'Existing', 1, 'SP01234');              % defaults of a PROS-RB run
[responses, info] = project.run('Breakwater', 'Existing', settings);                  % the run is recorded in the project
```

`CHESS_Usage_Example.m` ends with the same walk-through ([[Getting Started]]). A project run and a run from `chess.Model.create` write the same output folders ([[Model Outputs]]). For the user-facing steps (create, add PSE, import storm DB, rename, export), see [[GUI Walkthrough]]. This page is for engineers who script with the project or extend the GUI code.

It is a **handle** class. The app, the wizards (`ProjectCreationUI`, `PSECreationUI`, `CHSStormDBImportUI`, `NOAATidesPredictionsUI`) and the Project Tree all work on the same object, so a change made in a wizard shows up in the app without being copied back. The class holds the project record and the run logic; what only the GUI needs (PSE tables, geometry plots, unit-converted display rows) lives in `chessProjectView` ([The GUI view](#the-gui-view-chessprojectview)).

## Contents

- [Hierarchy and on-disk layout](#hierarchy-and-on-disk-layout)
- [Properties](#properties)
- [Simulation registry](#simulation-registry)
- [Storm database records](#storm-database-records)
- [Methods](#methods)
- [Running from a project](#running-from-a-project)
- [Lifecycle](#lifecycle)
- [Project lock](#project-lock)
- [CHS_Dependencies region lock](#chs_dependencies-region-lock)
- [The GUI view (chessProjectView)](#the-gui-view-chessprojectview)
- [Notes for developers](#notes-for-developers)

## Hierarchy and on-disk layout

A project holds PSEs, and each PSE holds one or more alternatives (design options) of one structure type. The exception is a multi-line PSE: one `_stage_1` rubble mound and any number of `_stage_2` alternatives of any type ([multi-line transects](GUI-Walkthrough#multi-line-transects)). Storm databases and tide files belong to the project and are shared by every alternative.

```
<root_folder>\<name>\                   project folder (root folder + name)
├── CHESS_project_<name>.mat            the saved project (-v7.3)
├── .chess_lock                         session lock (project lock), not project data
├── Event_Database\
│   ├── <db>.mat                        storm, prob_mass, db_info
│   ├── <db>_raw_files.mat              CHS_Data
│   └── _import_staging\                a storm database built but not yet added (temporary)
├── Tides\                              NOAA tide prediction files
├── CHS_Dependencies\                   only in an imported project archive
└── PSE\
    └── <pse>\
        └── <alt>\                      created by the first run
            └── <wf_folder>\            PROS | DET | LCS
                ├── <db>_<wflow_name>_config_file.mat
                ├── <db>_<wflow_name>_project_responses.mat
                ├── <db>_<wflow_name>_project_forcing.mat
                ├── <db>_LCS_sampling_seed.mat            LCS only
                └── Export\                               CSV tables and config JSON
```

The folder and file names come from `chess.ProjectPaths.build`, which the library and the GUI share:

| `config.workflow` | `wf_folder` | `wflow_name` |
|---|---|---|
| 1 | `PROS` | `PROS-RB` |
| 2 | `DET` | `DET` |
| 3 | `LCS` | `LCS` |
| 4 | `PROS` | `PROS-FB` |

Every run file starts with `<db>_<wflow_name>`, so runs with different storm databases never share a file. The files of one storm database + workflow in one alternative are a **run** (a simulation); the project keeps one row per run. Every `.mat` here is saved `-v7.3` ([File format](Model-Outputs#file-format--v73)). Paths inside the project folder are saved relative to it, so a project folder can be moved or copied and opened where it is (`chess.Project.open`).

## Properties

| Property | Content |
|---|---|
| `name`, `root_folder` | Project name (also its folder name) and the folder that holds the project folder |
| `vertical_datum` | Vertical datum label (e.g. `NAVD88`) |
| `confidence_limits` | Percentiles of the confidence limits for hazard curves (1 x 4; 0 = not used) |
| `unit_system` (read-only) | `'SI'` or `'Imperial'`: unit system of the alternative inputs and run settings as entered, and of displayed and exported results; set by `create` |
| `chs_dependencies` | The project's `CHS_Dependencies` folder; `''` when the project has no region ([region lock](#chs_dependencies-region-lock)) |
| `pses` | PSEs, `n x 1` struct: `name` and `alternatives` (`n x 1` struct: `name`, `structure_type`, `inputs`, `stage`, `runs`) |
| `storm_databases` | Storm database records, `n x 1` struct ([Storm database records](#storm-database-records)) |
| `tide_files` | Tide files of the project, `n x 1` cell of char |
| `folder`, `project_file` (dependent) | `<root_folder>\<name>` and `<folder>\CHESS_project_<name>.mat` |

An **alternative** record holds `structure_type` (1 levee, 2 floodwall, 3 rubble mound), `inputs` (one field per geometry and property input, in the project unit system), `stage` (0 single line, 1 offshore line of a multi-line PSE, 2 line behind it) and `runs`. The names are the only key between PSEs, alternatives and runs: there are no indices to keep aligned.

## Simulation registry

A project is the index of every run, so the app does not scan folders or reload run configs to draw the Project Tree, fill the Run tab or build its dialogs. `alternative.runs` is a struct array (`chess.Project.empty_runs`) with one row per (storm database, workflow) run that has a responses file. Rows hold **names only, never paths**: the files are always found with `chess.ProjectPaths.build`, so a moved or renamed project needs nothing.

| Row field | Content |
|---|---|
| `db` | Storm database name (`<db>` of the file names) |
| `workflow` | `wflow_name`: `PROS-RB`, `PROS-FB`, `DET` or `LCS` |
| `data_types` | Data type symbols of the run (`peaks_default`, `create_wlp`, `create_whp`, `use_timeseries`) |
| `storm_type` | `config.storm_sampling` |
| `run_date` | `'yyyy-MM-dd HH:mm'` of `resp_file_date` |
| `resp_file_date` | OS modified date (datenum) of `<db>_<WF>_project_responses.mat` |
| `forcing_stamp` | The run's `config.forcing_stamp` (`''` if none; [[config_reference]]) |
| `structure_kt` | Crest elevation, crest width, seaside slope, offshore slope and toe elevation of the run's `structure` (NaN when absent), SI. Read for a multi-line stage 1: stage 2 Kt and offshore end |
| `inherited` | The run's `chess.Model.multiline_inherited_fields` values without the tide start hours and the LCS convergence results; `tide_file` as a file name. Read for a multi-line stage 1: the stage 2 inputs it locks |
| `stage1_stamp` | Multi-line stage 2 rows: `config.multiline.stage1_stamp`, the stage 1 `forcing_stamp` its forcing came from; else `''` |

`chess.Project.run_from_config(config, structure, resp_file_date)` writes a row from the run's config, both when a run succeeds (`run`) and in a sync from disk. A row's label is `'<db> | <workflow>'` (`chess.Project.run_label`).

**How the registry stays true to disk.**

- **Every use checks the file.** `project.runs(pse, alternative)` returns the rows whose `<db>_<WF>_project_responses.mat` exists (one `isfile` each; `chess.Model.compute_responses` writes it last, so if it exists the run completed), sorted by label. No folder listing and no `.mat` load. The record itself is not changed.
- **Sync.** `project.sync_runs(scope, mode)` brings the record in line with the run files. `scope` is `'project'` (default) or `{pse, alternative}`. Mode `'sync'` drops the rows whose responses file is gone, reloads the rows whose responses file date changed and adds the runs on disk that have no row (only changed or new runs load a config file); mode `'full'` rebuilds every row. A config that fails to load is skipped. The whole-project sync also computes the layout of storm database records that have none. The result `info` has the counts `added`, `refreshed`, `dropped`, `skipped` and, for multi-line stage 1 runs reloaded with another `forcing_stamp` or `structure_kt`, or dropped, `stage1_changed` / `stage1_dropped` (`{pse, alternative, db, workflow}`).
- **Sync on open in the app.** Importing a project in the app runs `sync_runs('project', 'sync')`, then saves. This picks up runs written by script runs that did not go through the project, copied results and a project save that failed before closing. `chess.Project.open` itself syncs nothing.
- **Rebuild on request.** The project node's right-click item **Rebuild simulations from disk** runs `sync_runs('project', 'full')` on the active project ([GUI Walkthrough](GUI-Walkthrough#simulation-registry-and-sync)).
- Nothing rebuilds on a timer or on every refresh.

**Default storm database.** `project.default_storm_database(pse, alternative)` is the storm database of the alternative's newest run (largest `resp_file_date`) that is still in the project (`''` when it has none); the Run tab and the Storm DB tab start on it.

**What stays file based.** The Results tab, the saved-simulation input comparison and the results data read the run files: stage 1's config file stays the source of truth for a stage 2 run.

## Storm database records

`storm_databases` is a struct array of **records**, so the project file holds no UI handles, wizard state or cached storm data. The fields are `chess.Project.storm_database_fields()`:

| Field | Content |
|---|---|
| `db_name` | Storm database name |
| `output_paths`, `outpath` | Storm DB files (`storm_db`, `chs_data`: `<db>.mat`, `<db>_raw_files.mat`) and their folder |
| `source_paths` | The CHS input the database was built from (`chs_zip`) and the `chs_dependencies_path` |
| `study`, `study_datum` | CHS study (region) and its datum |
| `db_info` | Storm database details ([Model Outputs](Model-Outputs#storm-database-details-db_info)) |
| `sp_coords`, `sp_ids` | Savepoint coordinates and IDs (`adcirc`, `wave`) |
| `create_wlp`, `create_whp` | WLP / WHP peaks built |
| `gravity_constant` | Build setting |
| `db_created` | Creation flag |
| `layout` | Storm types, data types and match types, with counts ([Layout](#layout)) |

`chess.Project.empty_storm_databases()` gives the empty array. **Importing** a storm database is `project.import_storm_database(name, source, create_wlp, create_whp, datum_offset, replace)`: `source` is a CHS `.zip`, a `CHS_Data` `.mat` or a `storm` + `prob_mass` `.mat` ([[Model Inputs]]). It runs the three steps the GUI wizard runs one by one:

1. `database = project.inspect_storm_data(source, chs_dependencies)`: a `chess.CoastalHazardSystem` describing the source (nothing is converted or built); its database file is in the holding folder `Event_Database\_import_staging`. Storm data of another region than the project's is an error (`chess:Project:otherRegion`, `project.storm_data_region_problem`).
2. `project.build_storm_database(database, create_wlp, create_whp, datum_offset, progress_function)`: builds it in the holding folder (`chess.CoastalHazardSystem.build`, or `import_user_storm` for a storm `.mat`) and applies the datum offset [m].
3. `project.add_built_storm_database(name, database, replace)`: moves the built files to `Event_Database\<name>.mat` and `<name>_raw_files.mat` and adds the record. `project.discard_built_storm_database()` removes the holding folder.

`project.storm_database_clash(name)` tells whether a name is in use in the project or on disk. With `replace = false` (default) a name already in the project keeps its storm database as is and nothing is built (asking for WLP / WHP it does not hold is an error, `chess:Project:notCovered`); files in `Event_Database` that are not in the project are added to it. With `replace = true` the storm database is built again and its runs are deleted. The project is not saved by any of these (`project.save`).

### Layout

`layout` is computed by `chess.Project.storm_layout(storm)` when the storm database is added, while `storm` is in memory:

| Field | Content |
|---|---|
| `storm_types` | `XC` / `TC`, in storm database order |
| `data_types.(st)` | `Peaks` / `Timeseries` per storm type |
| `match_types.(st).(dt)` | `Default` / `WLP` / `WHP` per storm type and data type |
| `counts.(st).(dt).(mt)` | Number of storms |
| `qc_removed.(st)` | Storms removed by the library quality check (0 if not recorded) |

There are no event IDs. The Run tab storm type and data type lists and the results storm type lists read `layout`, so switching the Run tab storm database loads no storm data. A whole-project sync computes the layout of records that have none (one storm database load each).

## Methods

**Create, open, save** (see [Lifecycle](#lifecycle))

| Method | Description |
|---|---|
| `project = chess.Project.create(name, root_folder, vertical_datum, confidence_limits, unit_system)` (static) | A new, empty project; nothing is written until `save`. `confidence_limits`: up to 4 percentiles, the missing ones are 0; `unit_system`: `'SI'` (default) or `'Imperial'`. An invalid name raises `chess:Project:invalidName` |
| `project = chess.Project.open(project_folder_or_file)` (static) | Opens a project where it is: `root_folder` is the folder that holds the project folder. A project file of the v2.0.0 GUI errors with `chess:Project:oldProjectFormat` ([[Migrating from v2]]). Nothing is locked and the runs are not synced |
| `project.save()` | Writes the project file |

**PSEs and alternatives**

| Method | Description |
|---|---|
| `pse_names()`, `alternative_names(pse)`, `has_alternative(pse, alternative)`, `alternative(pse, alternative)` | Names and the record of one alternative |
| `add_pse(pse)` | Adds a PSE without alternatives |
| `add_alternative(pse, alternative, structure_type, inputs, stage, check_inputs)` | Adds an alternative (the PSE is added when new). The inputs must build the protection system (`chess.ProtectionSystem.create`) unless `check_inputs` is false (inputs saved by an earlier version, completed with `set_inputs`). `stage` 0 (default) single line; 1 offshore line and 2 line behind it of a multi-line PSE (`chess:Project:invalidStage`; the name must end with `_stage_1` / `_stage_2`) |
| `set_inputs(pse, alternative, inputs)` | Replaces the inputs of an alternative (they must build the protection system); saved runs are not touched |
| `protection_system(pse, alternative)`, `structure(pse, alternative)` | The `chess.ProtectionSystem` of the alternative (`multiline_stage` set from its stage), or its plain struct (SI) |
| `copy_pse(pse, new_name)` | Appends a copy of a PSE (alternatives, inputs and stages) as `new_name`; no runs are copied and nothing is written on disk |
| `rename(level, new_name, pse, alternative)` | Renames the project (`'project'`), a PSE (`'pse'`) or an alternative (`'alternative'`) ([Rename](#rename)) |
| `leftover = remove_pse(pse, delete_files)`, `leftover = remove_alternative(pse, alternative, delete_files)` | Removes a PSE or an alternative. With `delete_files` its folder is deleted first, so a failed deletion leaves the project unchanged; `leftover` is a folder that was moved aside but not fully deleted (`''` if none). Removing the last alternative, or the stage 1 alternative of a multi-line PSE, removes the PSE. The project is not saved |

**Multi-line transects**

| Method | Description |
|---|---|
| `stage(pse, alternative)` | `0`, `1` or `2` |
| `is_multiline(pse)` | The PSE has a stage 1 alternative |
| `stage1_alternative(pse)`, `stage2_alternatives(pse)` | Names of the stage 1 alternative (`''` for a PSE that is not multi-line) and of the stage 2 alternatives |
| `multiline_pse_names()` | The multi-line PSE names |
| `stale_stage2_runs(pse)` | Stage 2 runs whose forcing is not from the current stage 1 run: `{alternative, storm database, workflow}` |
| `chess.Project.stage_suffix(stage)`, `stage_name_problem(name, stage)` (static) | `'_stage_1'`, `'_stage_2'` (`''` for stage 0); `''` when a name carries the ending of its stage |

**Storm databases and tides**

| Method | Description |
|---|---|
| `storm_database_names()`, `storm_database(name)`, `add_storm_database(record)` | The records ([Storm database records](#storm-database-records)) |
| `import_storm_database`, `inspect_storm_data`, `build_storm_database`, `add_built_storm_database`, `discard_built_storm_database`, `storm_database_clash`, `storm_data_region_problem` | Importing a storm database |
| `remove_storm_database(name)` | Removes the record and the rows of its runs; no file is deleted |
| `drop_storm_database_runs(name)` | Drops the rows of the runs made with the database; the record stays |
| `storm_database_runs(name)`, `storm_database_usage(name)`, `storm_database_run_files(name)` | The runs tied to a database (`{pse, alternative, workflow}`, runs on disk without a row included), the number of alternatives with runs of it, and its run files on disk (backups included) |
| `region()` | The CHS study of the storm databases (e.g. `CHS-NA`), `''` if none; `Custom_Modeling` databases give no region |
| `download_tide_file(station, datum, start_date, file_name, progress_function)` | One year of NOAA tide predictions (harmonic stations, `chess.NOAA.create_tide_file`) into `Tides\<file_name>.csv`, added to the project |
| `add_tide_file(file)`, `tide_file_path(file_name)`, `remove_tide_file(file_name)` | The tide file list (the file stays on disk when removed) |

**Runs** ([Running from a project](#running-from-a-project))

| Method | Description |
|---|---|
| `run_settings`, `run_config`, `model`, `run` | Settings, configuration, model and execution of a run |
| `runs(pse, alternative)`, `record_run(pse, alternative, row)`, `sync_runs(scope, mode)` | The run rows ([Simulation registry](#simulation-registry)) |
| `delete_run(pse, alternative, storm_database, workflow)` | Deletes the run files (responses file first) and the files of the run in its `Export` folder, drops the row once the responses file is gone, then saves the project. Returns the files that could not be deleted |
| `restore_interrupted_run(pse, alternative, workflow, storm_database)` | Puts back the `_prev.mat` files of a run that never finished (`model` and `run` do this first) |

**Export**

| Method | Description |
|---|---|
| `note = export_archive(zip_file)` | Writes the project archive and returns a status line ([Export](#export)) |

**Static helpers**

| Method | Description |
|---|---|
| `template = chess.Project.structure_template(structure_type)` | Input template of a structure type: the sections `general`, `forcing`, `geometry`, `properties`, `responses`, `mcs`, `csr`, `pros` of `PSE_Templates\<levee\|floodwall\|rubble_mound>_pse.csv` (`.xlsx` without a `.csv`), each an `n x 4` cell `{symbol, description, units, value}` (`chess.Config.read_sections`) |
| `chess.Project.name_problem(name, sibling_names, current_name, parent_folder)` | `''` when `name` is a valid new name, else a short message. A name is a folder name: not blank, no spaces, none of `\ / : * ? " < > \|`, no trailing dot, not a reserved Windows name (`CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9`, also with an extension) and not one of the siblings (ignoring case). `current_name` (rename): the name must differ from it, a change of case only is allowed; `parent_folder`: a file or folder of that name there is a clash too |
| `chess.Project.storm_database_name_problem(name)` | The `name_problem` rules, plus the name must not end with `_raw_files` (it would collide with `<db>_raw_files.mat`) |
| `chess.Project.chs_dependencies_problem(chs_dependencies, region)` | `''` when the folder is a usable `CHS_Dependencies` folder ([region lock](#chs_dependencies-region-lock)) |
| `chess.Project.workflow_number(workflow_name)`, `run_label(row)`, `run_from_config`, `empty_runs`, `storm_layout(storm)` | Record layouts and run row helpers |
| `chess.Project.move_item(source, target, case_only)` | Atomic rename of a folder or file (`java.nio`); fails with the reason and changes nothing |
| `leftover = chess.Project.delete_folder(folder)` | Moves the folder to a temporary name next to it in one step (fails and changes nothing when for example a file is open in another program), then deletes it best effort. Returns the temporary folder if it could not be fully removed |
| `chess.Project.replace_path_start(value, old_start, new_start)` | Replaces the start of the paths inside a value (cell, struct or text) |
| `[lock, holder, problem] = chess.Project.acquire_lock(project_folder)`, `chess.Project.release_lock(lock)` | The session lock ([Project lock](#project-lock)) |

## Running from a project

A run of an alternative takes four steps, each usable on its own:

| Step | Method | Does |
|---|---|---|
| Settings | `settings = project.run_settings(pse, alternative, workflow, storm_database)` | The defaults of a run: the input template of the structure type, with `storm_sampling`, the data types and the other run inputs a storm database holds (`workflow` 1 PROS-RB, 2 DET, 3 LCS, 4 PROS-FB). Change the fields the run needs (`swl_slr`, `tide_file`, `apply_depth_limitation`, `storm_duration`, `lcs_convergence_prompt`, the workflow inputs, the response switches). A stage 1 alternative always computes the wave transmission. Dimensional settings are in the project unit system; `tide_file` is `'None'` for no random tide; `lcs_convergence_prompt` defaults to 0, so a project run does not stop to ask |
| Configuration | `[config, structure] = project.run_config(pse, alternative, settings)` | The `config` of the run (SI): the settings, the project (output folder, names, confidence limits, datum), the inputs of the alternative and the details of the storm database, with `chess.Config.apply_rules` applied. A stage 2 alternative records its stage 1 alternative and, once stage 1 has a run of the same storm database and workflow, is coupled to it (`chess.Model.couple_to_stage1`). Nothing is written. Unknown settings raise `chess:Project:unknownSetting` |
| Model | `model = project.model(pse, alternative, settings, hotstart)` | The configuration is checked (`chess.Config.validate`, the offshore elevation, the storm database holds the request, a stage 2 has its stage 1 run), the hotstart level is resolved and applied and the configuration and structure are saved in the run folder. Returns a `chess.Model` with the storm database of the project, ready for `build_forcing` |
| Run | `[responses, info] = project.run(pse, alternative, settings, hotstart, progress_function)` | `model`, then `build_forcing` and `compute_responses`; the run is recorded and the project saved |

`hotstart` is `'auto'` (default: reuse what the saved run of this storm database and workflow still covers, [[Hotstart Levels]]) or `'cold'` (build everything again). `progress_function(step, message)` receives the steps 0-4 of `chess.Model.build_forcing`, then 5 (responses) and 6 (run recorded); the default prints the message. `info` has `hotstart_level` (`'cold'`, `'reuse_sampling'` or `'full'`), `hotstart_reason`, `run` (the row), `config`, `project_saved` and, for a stage 1 run, `stale_stage2_runs` (the stage 2 runs that took their forcing from the replaced stage 1 run; nothing is deleted: run them again or `delete_run` them).

`run` first puts back the files of an unfinished earlier run, then backs up the configuration, forcing and sampling seed of the previous run of this storm database and workflow as `<file>_prev.mat`. A run that fails puts them back and rethrows the error (`chess:Project:runFailed` when files cannot be restored); a run that succeeds removes the backups, records the run (`record_run`) and saves the project. A failed save does not undo the results: `info.project_saved` is false and the warning `chess:Project:notSaved` is raised.

Step by step, as the steps of `CHESS_Usage_Example.m` (the project is not updated: `run` does that):

```matlab
model = project.model('Breakwater', 'Existing', settings);
[storm, prob_mass] = model.storm_database.read();
forcing   = model.build_forcing(storm, prob_mass);
responses = model.compute_responses(forcing);
```

### Multi-line transects

The link between the stages is the `stage` of each alternative; names are the only key. A multi-line PSE holds one stage 1 alternative (a rubble mound, added first) and its stage 2 alternatives (any structure type). The coupling of a stage 2 run to the stage 1 run happens in `run_config` through `chess.Model.couple_to_stage1`, which inherits the fields of `chess.Model.multiline_inherited_fields` and sets the stage 2 offshore end to the stage 1 toe ([Multi-line transects](Model-Conventions#multi-line-transects)). Stage 2 needs a stage 1 run of the same storm database and workflow, else `chess:Project:noStage1Run`. This is the way to run a stage 2 from a script: add the stage 1 and stage 2 alternatives to a project, run stage 1, then run stage 2 ([Running a multi-line stage 2 from scripts](Model-Conventions#running-a-multi-line-stage-2-from-scripts)).

`rename` keeps a multi-line alternative name with its `_stage_1` / `_stage_2` ending and, for a renamed stage 1, rewrites `config.multiline.stage1_alt` in the config files of its stage 2 runs.

## Lifecycle

### Create

`ProjectCreationUI` calls `chess.Project.create` and hands the object to the app, which adds it to its list of loaded projects. `PSECreationUI` adds PSEs and alternatives with `add_alternative` (or `set_inputs`); the storm database import adds the record of the built database. Each successful run adds or replaces its row (`record_run`); if the project save that follows fails, the row lives in memory only and the next sync restores it from disk.

### Save

The project is saved with `save()` (`-v7.3`, variable `project`) after changes such as runs, storm database imports and removals, renames, imports and exports. Paths inside the project folder are saved relative to it (`<project>` stands for the project folder).

### Open and import

`chess.Project.open(folder_or_file)` reads the project file. The file must sit inside a folder named after the project (`chess:Project:folderName`); `root_folder` is set to the folder that holds it, so a moved, copied or extracted project folder just opens. A `CHS_Dependencies` folder inside the project folder (a bundled copy from an export) is used as `chs_dependencies`. A project file written by a newer version errors (`chess:Project:unknownFormat`).

**Project Management → Import/Export Project** accepts either the project file or an exported `.zip`.

- **Project file.** The file is opened with `chess.Project.open`. The project is then locked ([Project lock](#project-lock); held by another session: notice, not imported), its runs are synced with disk (`sync_runs('project', 'sync')`), and it is added and saved in its new place. Multi-line stage 1 runs the sync found dropped or changed ask about their stage 2 rows ([GUI Walkthrough](GUI-Walkthrough#simulation-registry-and-sync)). The sync counts go to the status bar.
- **Archive.** The zip must hold exactly one top-level folder `<name>/` containing `<name>/CHESS_project_<name>.mat`. The user picks a folder to extract into (it must not already hold `<name>`), and the extracted project file is then imported as above.

A project with the same name as a loaded project is rejected. A project file of the v2.0.0 GUI is converted once with `CHESS_Library/Tools/convert_v2_project` ([[Migrating from v2]]).

### Rename

`rename(level, new_name, pse, alternative)` runs these steps in order:

1. **Name check** (`chess.Project.name_problem`; for an alternative of a multi-line PSE also `stage_name_problem`). The new name is a folder name (rules in [Methods](#methods)), different from the current name and unique among its siblings ignoring case. A case-only change is allowed. A problem raises `chess:Project:invalidName`; `level` other than `'project'`, `'pse'`, `'alternative'` raises `chess:Project:invalidLevel`.
2. **Target check.** Unless only the case changes, the target folder or file must not already exist on disk (`chess:Project:nameOnDisk`).
3. **Folder move.** The item's folder (`<root_folder>\<name>`, `<project>\PSE\<pse>` or `<project>\PSE\<pse>\<alt>`) is moved as one file system operation (`java.nio` atomic move). It either works or changes nothing. A case-only rename goes through a temporary name. An alternative that has never been run has no folder, and this step is skipped.
4. **Names and paths.** The name is updated and the stored paths (`storm_databases`, `tide_files`, `chs_dependencies`) are moved from the old folder to the new one.
5. **Saved run configs.** Every `*_config_file.mat` under the moved folder is rewritten: the name field (`project_name`, `struc_id` or `case_name`), `out_files` and `tide_file`. Run backups (`*_config_file_prev.mat`) are not touched. Files that cannot be rewritten go to `info.failed`, and the rename still completes.
6. **Project file** (project level). `CHESS_project_<old>.mat` is renamed to `CHESS_project_<new>.mat`, then the project is saved.

`info` has `old_folder`, `new_folder`, `rewritten` (config files rewritten) and `failed` (`'<file>: <error>'`). In the app, `rename_tree_node` (Project Tree right-click) runs the dialog with `name_problem` as its live check (with `parent_folder`, so a clash on disk shows while typing), calls `rename`, remaps its own cached paths, saves the project and warns if `info.failed` is not empty. Rename is blocked while a run is in progress.

### Export

`export_archive(zip_file)` writes the archive with `java.util.zip`. Nothing is copied into the project folder.

- The archive always holds the project folder as `<name>/...`, without the session lock file `.chess_lock`.
- If the project has a region (`region()`) and `chs_dependencies` is a valid folder for it, the archive also holds `<name>/CHS_Dependencies/` with only the files CHESS reads for that region, as listed by the CHS dependency registry (`chess.CoastalHazardSystem.dependency_files`, [[config_reference]]), not whole folders:
  - `Grid_Files/<region>/`: the study grid (and, for CHS-LA, the savepoint node map)
  - `Bias_and_Uncertainty/<region>/`: the water level and wave height bias and uncertainty files
  - `Probability_Masses/<region>/`: the TC discrete storm weights and storm parameters, when the region has them (Great Lakes studies have none)
  - `Probability_Masses/*.mat`: the shared coastal reference locations and storm recurrence rate files, when present
- If `chs_dependencies` already is the project's own bundled folder, it goes in as part of the project folder.
- A `CHS_Dependencies` subfolder left in the project while `chs_dependencies` points elsewhere is replaced by the region subset from the current folder.
- With no region, or no valid folder, the archive holds the project folder only, and the returned note says so.

An extracted archive opens with `chess.Project.open`.

## Project lock

One CHESS session per project. While a project is the active project, the app holds an exclusive OS file lock on `<project>\.chess_lock` (`chess.Project.acquire_lock`: `java.nio` `FileChannel.tryLock` on one byte past the text, so other sessions can still read the file). The file holds only the user name and the time the project was opened, shown to whoever is refused. The lock is a courtesy between sessions: `open`, `save` and `run` do not check it.

- **Taken** by the app (`chessController.lock_project`) when a project is imported, created, or switched to (Project dropdown or Project Tree). A project rename releases it for the folder move and takes it again.
- **Released** (`chess.Project.release_lock`) when another project becomes active and when the app closes.
- **Refused** when another MATLAB session holds it: a modal "Project `<name>` is open in another CHESS session (`<user>`, `<time>`)." with a single **OK** button. The GUI waits for it, then keeps the previous project/PSE/alternative (or no project); the locked project is not opened. `acquire_lock` returns `lock = []` and the holder text; when the lock file cannot be used (folder missing, read-only) the third output `problem` gives the reason.
- **Crashes.** The OS releases the lock when the holding MATLAB process ends, even on a crash or a kill, so a lock is never left behind. The `.chess_lock` file itself may stay on disk; it is harmless, because only a held lock blocks.
- `export_archive` leaves `.chess_lock` out.

Within one MATLAB session there is only one CHESS window: starting the app again brings the open window to the front and closes the new one.

## CHS_Dependencies region lock

The project's **region** is `project.region()`: the CHS study of its storm databases. Storm databases from a prepared `storm` + `prob_mass` `.mat` (`Custom_Modeling`) give no region. The library enforces the region where storm data is imported (`storm_data_region_problem`); the folder rules are applied by the app's import wizard:

| Situation | Rule |
|---|---|
| First CHS storm database imported | `chs_dependencies` is set to the folder used by the import (`add_built_storm_database`: when the project has no usable folder) |
| Project has a region and a valid folder | The import wizard opens with the folder filled in and **Browse** disabled |
| Stored folder missing or invalid | **Browse** stays enabled; the new folder must contain the project's region. The folder used by the next CHS import replaces the stored one |
| CHS data from another region | Rejected (`chess:Project:otherRegion`) |
| Last CHS storm database removed (or overwritten by a `Custom_Modeling` one) | The app clears `chs_dependencies` and the folder is free again |

`chess.Project.chs_dependencies_problem(chs_dir, region)` defines a valid folder, from the files found by `chess.CoastalHazardSystem.dependency_files`. `chs_dir` must contain `Bias_and_Uncertainty`, `Grid_Files` and `Probability_Masses` (message "Selected CHS_Dependencies folder does not meet required folder structure."). For a non-empty `region`, it must also hold the region's study grid file and both bias and uncertainty files. The TC probability mass files are not required, because Great Lakes studies have none.

The app passes `chs_dependencies` and `project.region()` to `CHSStormDBImportUI` when it opens the import wizard.

## The GUI view (chessProjectView)

`chess.Project` holds the library record only. What the GUI shows of an alternative that the record does not hold is in `chessProjectView` (`CHESS_Library/GUI/chessProjectView.m`, static helpers, no state): the PSE table (`{symbol, description, units, value}` rows of the inputs from the library template: `input_table`, `table_inputs`, `template_rows`), the geometry with the GUI fields `pse_type` and `add_toe_berm` (`geometry`, `table_geometry`), the transect plots (`plot_geometry`, `plot_structure` and, for a multi-line transect, `plot_multiline`: stage 1, a display gap, a sand strip from the stage 1 toe to the stage 2 toe, stage 2 and a label per stage; the gap is display only) and the unit-converted rows (`convert_rows`). `chessProjectView.structure_type(pse_type)` maps the GUI label to the structure type (Levee 1, Floodwall 2 and the former label 'Vertical Wall', Rubble Mound 3); any other label, including the removed 'Low Crested Breakwater', raises an "Unsupported PSE type" error. The plots are drawn by the library transect plot ([[Visualization]]).

## Notes for developers

- **No handles in the project file.** The project file stores a plain struct. Storm database records hold plain data for this reason (no wizard objects, UI handles or cached storm data). A property that holds a figure, an app handle or large data does not belong on `chess.Project`.
- **No migration of older project files.** A v2.0.0 project is converted once by `Tools/convert_v2_project`; `chess.Project.open` does nothing else for older files. Add new properties with a default value (like `chs_dependencies = ''`) rather than writing conversion code.
- **Change rows only through the project methods:** `record_run`, `sync_runs`, `delete_run`, `drop_storm_database_runs` and `remove_storm_database`; remove PSEs and alternatives through `remove_pse` and `remove_alternative`.
- **Registry rows hold names only.** Never add a path to a row; build it with `chess.ProjectPaths.build`.
- **Stored paths.** Paths inside the project folder are saved relative to it (`replace_path_start`); any new property that holds a path must be added to `save` and to the open step, and to the path moves of `rename`. Otherwise it will point at the old place after a move or rename.
