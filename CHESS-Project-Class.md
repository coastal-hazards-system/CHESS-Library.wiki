# CHESS Project Class (chessProject)

**File:** `CHESS_Library/GUI/chessProject.m`
**Class:** `chessProject < handle`

`chessProject` holds one GUI project: its PSEs and their alternatives, the storm databases, the tide files, the project's `CHS_Dependencies` folder and the **simulation registry**, an index of every run bundle on disk. The app keeps every loaded project in memory as a `chessProject` object and saves each one to its project file:

```
<path>\<name>\CHESS_project_<name>.mat     (variable: chess_project)
```

Only the GUI uses this class. Script runs build their `config` from a `CHESS_*_inputs.xlsx` file instead ([[Model Inputs]], [[config_reference]]) and never create a `chessProject`. Both write the same output folders ([[Model Outputs]]).

It is a **handle** class. The app, the wizards (`ProjectCreationUI`, `PSECreationUI`, `NOAATidesPredictionsUI`) and the Project Tree all work on the same object, so a change made in a wizard shows up in the app without being copied back.

For the user-facing steps (create, add PSE, import storm DB, rename, export), see [[GUI Walkthrough]]. This page is for engineers who use or extend the GUI code.

## Contents

- [Hierarchy and on-disk layout](#hierarchy-and-on-disk-layout)
- [Properties](#properties)
- [Simulation registry](#simulation-registry)
- [Storm database records](#storm-database-records)
- [Methods](#methods)
- [Lifecycle](#lifecycle)
- [Project lock](#project-lock)
- [CHS_Dependencies region lock](#chs_dependencies-region-lock)
- [Notes for developers](#notes-for-developers)

## Hierarchy and on-disk layout

A project holds PSEs, and each PSE holds one or more alternatives (design options) of one structure type. The exception is a multi-line PSE: one `_stage_1` rubble mound and any number of `_stage_2` alternatives of any type ([multi-line transects](GUI-Walkthrough#multi-line-transects)). Storm databases and tide files belong to the project and are shared by every alternative.

```
<path>\<name>\                          project folder (path + name)
├── CHESS_project_<name>.mat            the saved chessProject (-v7.3)
├── .chess_lock                         session lock (project lock), not project data
├── Event_Database\
│   ├── <db>.mat                        storm, prob_mass, db_info
│   └── <db>_raw_files.mat              CHS_Data
├── Tides\                              NOAA tide prediction files
├── CHS_Dependencies\                   only in an imported project archive
└── PSE\
    └── <pse>\
        └── <alt>\                      created by the first run
            └── <wf_folder>\            PROS | DET | LCS
                ├── <db>_<wflow_name>_config_file.mat
                ├── <db>_<wflow_name>_project_responses.mat
                ├── <db>_<wflow_name>_project_forcing.mat
                └── <db>_LCS_sampling_seed.mat            LCS only
```

The folder and file names come from the library function `chess_paths`, which the library and the GUI share:

| `config.workflow` | `wf_folder` | `wflow_name` |
|---|---|---|
| 1 | `PROS` | `PROS-RB` |
| 2 | `DET` | `DET` |
| 3 | `LCS` | `LCS` |
| 4 | `PROS` | `PROS-FB` |

Every run file starts with `<db>_<wflow_name>`, so runs with different storm databases never share a file. The files of one storm database + workflow in one alternative are a **bundle** (a simulation); the registry has one row per bundle. Every `.mat` here is saved `-v7.3` ([File format](Model-Outputs#file-format--v73)).

## Properties

All properties are public.

**Identity and paths**

| Property | Type | Content |
|---|---|---|
| `name` | char | Project name; also the project folder name |
| `path` | char | Folder that holds the project folder |
| `vdatum` | char | Vertical datum label (e.g. `NAVD88`) |
| `CLs` | double (1×4) | Confidence levels (%) for hazard curves; 0 = unused |
| `unitsys` | char | `SI` or `Imperial`; the project creation wizard offers `SI` only (v2.1.0) |

**PSEs and alternatives.** These are cell arrays indexed by PSE. The per-alternative fields hold one cell array per PSE, indexed by alternative.

| Property | Indexed by | Content |
|---|---|---|
| `pse_list` | PSE | PSE names |
| `alternative_list` | PSE → alternative | Alternative names |
| `pse_tables` | PSE → alternative | PSE input table (N×4 cell: symbol, description, units, value, as in the library template) |
| `pse_geometry` | PSE → alternative | Structure from `create_geometry` (library geometry plus `add_toe_berm`, `pse_type` and, when present, `offshore_elevation`) |
| `sims` | PSE → alternative | The simulation registry: a struct array per alternative, one row per bundle ([Simulation registry](#simulation-registry)). Same shape as `alternative_list` |
| `sim_record` | – | Table; declared but not used by the GUI at present |

**Storm databases and tides**

| Property | Type | Content |
|---|---|---|
| `stormDB_list` | struct array (records) | One record per storm database ([Storm database records](#storm-database-records)); no wizard objects |
| `tide_files_list` | cell | Paths of the tide files under `<project>\Tides` |

**CHS_Dependencies**

| Property | Type | Content |
|---|---|---|
| `chs_dependencies` | char | The project's `CHS_Dependencies` folder. Set by the first CHS storm database; `''` when the project has no region ([region lock](#chs_dependencies-region-lock)) |

**Multi-line transects**

| Property | Type | Content |
|---|---|---|
| `multiline` | struct array (`pse`, `stage1`, `stage2`) | One entry per multi-line PSE: the PSE name, its stage 1 alternative name and a cell column of its stage 2 alternative names. Names, not indices; saved with the project. Empty for a project without multi-line PSEs |

**Working indices**

| Property | Content |
|---|---|
| `pse_indx`, `alt_indx`, `db_indx` | Indices set by `set_working_pse`, `set_working_alt` and `set_working_db`, used by the field accessors |

## Simulation registry

The project is the index of every simulation bundle, so the app does not scan folders or reload run configs to draw the Project Tree, fill the Run tab or build its dialogs. `sims{pse}{alt}` is a struct array with one row per (storm database, workflow) bundle that has a responses file. Rows hold **names only, never paths**: the files are always found with the library `chess_paths`, so a moved or renamed project needs nothing.

| Row field | Content |
|---|---|
| `db` | Storm database name (`<db>` of the file names) |
| `workflow` | `wflow_name`: `PROS-RB`, `PROS-FB`, `DET` or `LCS` |
| `data_types` | Run tab data type symbols of the run (`peaks_default`, `create_wlp`, `create_whp`, `use_timeseries`) |
| `storm_type` | `config.storm_sampling` |
| `run_date` | `'yyyy-MM-dd HH:mm'` of `resp_file_date` |
| `resp_file_date` | OS modified date (datenum) of `<db>_<WF>_project_responses.mat` |
| `forcing_stamp` | The run's `config.forcing_stamp` (`''` if none; [[config_reference]]) |
| `structure_kt` | Crest elevation, crest width, seaside slope, offshore slope and toe elevation of the run's `structure` (NaN when absent). Read for a multi-line stage 1: stage 2 Kt and offshore end |
| `inherited` | The run's `multiline_inherited_fields` values without the tide start hours and the LCS convergence results; `tide_file` as a file name. Read for a multi-line stage 1: the stage 2 inputs it locks |
| `stage1_stamp` | Multi-line stage 2 rows: `config.multiline.stage1_stamp`, the stage 1 `forcing_stamp` its forcing came from; else `''` |

A row is written from the run's config by `sim_row_from_config`, both on a successful run and by a sync from disk. A row's label is `'<db> | <workflow>'` (`sim_label`).

**How the registry stays true to disk.**

- **Every use checks the file.** Each read (`sim_rows`) does one `isfile` per row on `<db>_<WF>_project_responses.mat`, which `call_project_response` writes last: if it exists, the run completed. No folder listing and no `.mat` load. For a stage 2, stage 1's matching row is checked too. There is no per-use date check.
- **Targeted repair.** In the active project, a row whose responses file is gone is dropped, only that alternative is re-synced (`sync_sims({pse, alt}, 'sync')`), the project is saved and the status bar says so ("Results no longer on disk, removed from the project: ..."). In other loaded projects (not locked by this session) such rows are only left out; nothing is saved.
- **Sync on import.** Importing a project runs `sync_sims('project', 'sync')`, then saves. This picks up bundles written by script runs (scripts never touch the project), copied results, a project save that failed before closing, and older projects without a registry (converted once, together with their storm database objects: [Storm database records](#storm-database-records)).
- **Rebuild on request.** The project node's right-click item **Rebuild simulations from disk** runs `sync_sims('project', 'full')` on the active project ([GUI Walkthrough](GUI-Walkthrough#simulation-registry-and-sync)).
- Nothing rebuilds on a timer or on every refresh. A bundle rewritten on disk while the project is open is picked up by the next import sync or rebuild.

**Default storm database.** `default_db(pse, alt)` is the storm database of the alternative's newest row (largest `resp_file_date`) that is still in the project; the Run tab and the Storm DB tab start on it.

**What stays file based.** The Results tab (`sim_key`), the saved-simulation input comparison, the results data and `multiline_stage2_config` at run time still read the run files: stage 1's config file stays the source of truth for a stage 2 run.

## Storm database records

`stormDB_list` is a struct array of **records**, not `CHSStormDBImportUI` wizard objects, so the project file holds no UI handles, wizard state or cached storm data. The wizard produces a record with `to_record()`; the fields are `CHSStormDBImportUI.record_fields()`:

| Field | Content |
|---|---|
| `db_name` | Storm database name |
| `output_paths`, `outpath` | Storm DB files (`<db>.mat`, `<db>_raw_files.mat`) and their folder |
| `source_paths` | The CHS input files the database was built from |
| `study`, `study_datum` | CHS study (region) and its datum |
| `db_info` | Storm database details ([Model Outputs](Model-Outputs#storm-database-details-db_info)) |
| `sp_coords`, `sp_ids` | Savepoint coordinates and IDs |
| `create_wlp`, `create_whp` | WLP / WHP peaks built |
| `gravity_constant` | Build setting |
| `db_created` | Creation flag |
| `layout` | Storm types, data types and match types, with counts ([Layout](#layout)) |

**Static helpers on a record** (`CHSStormDBImportUI`): `get_db_info(rec)` (the record's `db_info`; an error asking to re-import when it has none), `get_savepoint_id(rec)` (ADCIRC savepoint ID, `[]` if unknown), `empty_records()` and `storm_layout(storm)`.

A re-import or overwrite always opens a **new** wizard; the project keeps only the record it returns. A stored record is never turned back into a wizard.

### Layout

`layout` is computed by `storm_layout(storm)` when the storm database is created, while `storm` is already in memory:

| Field | Content |
|---|---|
| `storm_types` | `XC` / `TC`, in storm database order |
| `data_types.(st)` | `Peaks` / `Timeseries` per storm type |
| `match_types.(st).(dt)` | `Default` / `WLP` / `WHP` per storm type and data type |
| `counts.(st).(dt).(mt)` | Number of storms |
| `qc_removed.(st)` | Storms removed by the library quality check (0 if not recorded) |

There are no event IDs. The Run tab storm type and data type lists and the results storm type lists read `layout`, so switching the Run tab storm database loads no storm data. An older project's records get their layout during the import sync (one storm database load each).

## Methods

**Creation and geometry**

| Method | Description |
|---|---|
| `chessProject(name, path, vdatum, CLs, unitsys)` | Constructor. Starts with empty PSE, alternative, table and geometry lists |
| `create_geometry(pse_name, alt_name, pse_type)` | Builds the structure from the alternative's PSE table with the library rules (`finalize_structure_config`, `create_structure_geometry`) and stores it in `pse_geometry` |
| `plot_geometry(pse_name, alt_name, ax, ...)` | Draws the alternative's transect into `ax` with the library plotting class ([[Visualization]]; private `plot_single`). A multi-line stage 2 is drawn with `plot_multiline` |
| `plot_multiline(pse_name, stage1_alt, stage2_alt, ax, ...)` | Draws a multi-line transect: the stage 1 transect (text box = its offshore end), a display gap, a sand strip from the stage 1 toe to the stage 2 toe, the stage 2 transect, and a label per stage. The gap is display only. Also used by `PSECreationUI` to preview a stage 2 before it is linked |
| `get_struc_type(pse_type)` *(static)* | GUI PSE label → structure type: Levee 1, Floodwall 2 (also the former label 'Vertical Wall'), Rubble Mound 3. Any other label, including the removed 'Low Crested Breakwater', raises an "Unsupported PSE type" error |
| `get_library_template(pse_type)` *(static)* | Reads the PSE template for the type from `CHESS_Library/PSE_Templates` (`.csv`, else `.xlsx`), cached until the file changes |
| `convert_units(val, dim, src, trg)` *(static)* | SI ↔ Imperial for length, mass, density, force and pressure; also returns the unit labels |

**Field access and sync**

| Method | Description |
|---|---|
| `set_working_pse`, `set_working_alt`, `set_working_db` | Set the working indices by name |
| `add_project_field(field, item, pse, alt, dtype)` | Appends `item` at PSE (`'pse'`) or alternative (`'alt'`) level |
| `set_project_field(field, item, pse, alt, dtype)` | Sets a value at project (`'proj'`), storm DB (`'db'`, `pse` holds the DB name), PSE or alternative level |
| `get_project_field(field, pse, alt, dtype)` | Reads at the same levels; returns `[]` when the item is not found |
| `leftover = remove_pse(pse, delete_files = false)` | Removes a PSE from every per-PSE field, keeping them aligned. With `delete_files`, its folder `PSE\<pse>` is deleted first (`delete_folder`), so a failed deletion leaves the project unchanged; `leftover` is a folder that was moved aside but not fully deleted (`''` if none) |
| `leftover = remove_alternative(pse, alt, delete_files = false)` | Removes an alternative from every per-alternative field; removes the PSE if it was the last one or the alternative is a multi-line stage 1 (`remove_pse`; a stage 2 is dropped from `multiline`). With `delete_files`, its folder `PSE\<pse>\<alt>` (the PSE folder for a last alternative) is deleted first, as for `remove_pse` |
| `copy_pse(pse_name, new_name)` | Appends a copy of a PSE as `new_name` (end of `pse_list`): its alternatives (same names), `pse_tables`, `pse_geometry` and `multiline` entry. No simulation rows and nothing on disk. Clears the working indices. The caller checks `new_name` (`name_problem`); an unknown PSE raises `CHESS:copyPseMissing`. In the app, `chessController.copy_pse` checks the name and the run refusal, then selects the copy and saves the project |
| `sync_alt_fields()` | Sizes `sims` to match `alternative_list` (alternatives without an entry get no rows) |

**Simulations (registry)**

A simulation is the bundle of run files one storm database and one workflow left in an alternative's folder ([Simulation registry](#simulation-registry)). The app shows them in the Project Tree and removes them with **Remove Alternative Simulation** ([GUI Walkthrough](GUI-Walkthrough#removing-simulations)).

| Method | Description |
|---|---|
| `[rows, dropped] = sim_rows(pse, alt, repair = true)` | The alternative's rows whose responses file exists (one `isfile` each), sorted by label. `repair`: missing rows are dropped (`dropped`) and only that alternative is re-synced; `false`: they are only left out. Unknown names give no rows |
| `upsert_sim(pse, alt, row)` | Adds a row, or replaces the row of the same storm DB + workflow (case-insensitive). Called on run success |
| `drop_sim(pse, alt, db_name, workflow)` | Drops one row; files are not touched |
| `failed = delete_sim(pse, alt, db_name, workflow)` | Deletes the bundle's files (`<db>_<WF>_{config_file,project_forcing,project_responses,sampling_seed}[_prev].mat`, the responses file first so a partial delete never leaves a saved simulation behind), then drops its row once the responses file is gone. Returns `'<file> (<reason>)'` for each file not deleted |
| `db_name = default_db(pse, alt)` | Storm DB of the newest row still in the project, as named in `stormDB_list` (`''` if none) |
| `info = sync_sims(scope, mode)` | Rebuilds rows from disk. `scope`: `'project'` or `{pse, alt}`. `mode` `'sync'`: keep rows whose responses file date is unchanged, drop rows whose bundle is gone, reload rows whose date changed, add bundles without a row (only changed or new bundles load a config). `'full'`: ignore existing rows and reload every bundle. A config that fails to load is skipped. Scope `'project'` also converts older wizard objects to records. `info`: `added`, `refreshed`, `dropped`, `skipped`, `converted` counts, plus `stage1_changed` / `stage1_dropped` (`{pse, alt, db, workflow}` of multi-line stage 1 bundles reloaded with another `forcing_stamp` or `structure_kt`, or dropped) |
| `row = sim_row_from_config(config, structure, resp_file_date)` *(static)* | The row of a completed run (fields above). Shared by run success and sync |
| `rows = empty_sim_rows()` *(static)* | 0×1 rows with every field |
| `label = sim_label(row)` *(static)* | `'<db> \| <workflow>'` |
| `wf = workflow_number(wflow_name)` *(static)* | `PROS-RB` 1, `DET` 2, `LCS` 3, `PROS-FB` 4 |

Removed with the registry: `stormDB_assignment`, `project_response_files`, `alt_sims`, `repoint_sims`, `clear_stormdb_links`, and the index shifting and path remapping that kept them aligned.

**Multi-line transects**

The link between the stages is the `multiline` property; names are the only key. The app's wizards and Run tab read it through these methods ([GUI Walkthrough](GUI-Walkthrough#multi-line-transects)).

| Method | Description |
|---|---|
| `tf = is_multiline(pse)` | The PSE is a multi-line PSE |
| `stage = alt_stage(pse, alt)` | `1` (stage 1), `2` (stage 2) or `0` (not a multi-line alternative) |
| `s1 = stage1_alt(pse)` | The stage 1 alternative of a multi-line PSE (`''` if the PSE is not one) |
| `stage2 = multiline_stage2(pse, alt)` | The stage 2 alternatives coupled to `alt` when it is the stage 1 of a multi-line PSE; otherwise empty. Used to find the matching stage 2 rows of a stage 1 bundle |
| `names = multiline_pses()` | The multi-line PSE names, in project order |
| `link_multiline(pse, alt, stage)` | Records a created alternative: stage 1 starts a new `multiline` entry, stage 2 joins the PSE's entry. The app calls it only after the wizard created the alternative |
| `suffix = stage_suffix(stage)` *(static)* | `'_stage_1'`, `'_stage_2'`, or `''` for stage 0 |
| `msg = stage_name_problem(new_name, stage)` *(static)* | `''` when the name keeps its stage suffix (and is more than the suffix), else a short message |

`remove_pse` drops the PSE's entry. `rename` keeps the entry in step with PSE and alternative renames, refuses a multi-line alternative name without its suffix (`CHESS:renameInvalid`), and, for a renamed stage 1, rewrites `config.multiline.stage1_alt` in its stage 2 run configs ([[config_reference]]).

**Storm databases**

| Method | Description |
|---|---|
| `stormdb_usage(db_name)` | Number of alternatives with a registry row of the database (case-insensitive) |
| `remove_stormdb(db_name)` | Removes the database record and its registry rows (`drop_db_sims`). Its run files are not touched |
| `drop_db_sims(db_name)` | Drops the database's rows in every alternative; the record stays. Used by `remove_stormdb` and by a storm DB overwrite in the app |
| `files = stormdb_run_files(db_name)` | The run files of every registry bundle of the database (all `<db>_<WF>_*` run files of each bundle, `_prev` backups included). Exact match ignoring case, so a database whose name only starts with `db_name` is not matched |
| `lines = stormdb_tied_sims(db_name)` | The simulations tied to the database, one line per alternative with rows of it: `'<pse> / <alt>  (<workflows>)'`, e.g. `PROS-RB, LCS`. Empty if none. Used by the app's Remove Storm Database dialog |
| `project_region()` | The CHS study of the storm databases (e.g. `CHS-NA`), `''` if none. `Custom_Modeling` databases give no region |

**Paths, relocate and remap**

| Method | Description |
|---|---|
| `relocate(new_root)` | The project folder now lives in `new_root`: remaps stored paths from `<path>\<name>` to `<new_root>\<name>` and sets `path` |
| `remap_paths(old_dir, new_dir)` | Moves stored paths under `old_dir` to the same subpath under `new_dir`: tide files, storm DB record `outpath` and `output_paths`, and `chs_dependencies`. CHS source paths outside the project are left as they are; registry rows hold no paths |
| `relocate_path(p, old_dir, new_dir)` *(static)* | One path. Matches on whole folder names, accepts `\` or `/`, ignores case on Windows. Anything else (another folder, empty, not text) is returned unchanged |
| `same_path(a, b)` *(static)* | Same folder or file, ignoring separators, trailing separators and (on Windows) case |

**Rename**

| Method | Description |
|---|---|
| `info = rename(level, new_name, pse, alt, project_names)` | Renames the project (`'proj'`), a PSE (`'pse'`) or an alternative (`'alt'`). `project_names` lists the other loaded projects (project level). Returns `info.old_dir`, `info.new_dir`, `info.rewritten` (config files rewritten) and `info.failed` (`'<file>: <error>'`). See [Rename](#rename) |

**Export**

| Method | Description |
|---|---|
| `note = export_archive(zip_file)` | Writes the project archive and returns a status line for the Run tab. See [Export](#export) |

**Validators** *(static)*

| Method | Description |
|---|---|
| `msg = name_problem(new_name, sibling_names, current_name, parent_dir)` | `''` when `new_name` is a valid new name, else a short message for the dialog. The wizards pass `current_name = ''`. Optional `parent_dir`: a folder or file of that name there is a clash too, except for a case-only change |
| `msg = db_name_problem(name)` | Storm DB name: the `name_problem` rules, plus the name must not end with `_raw_files` (it would collide with `<db>_raw_files.mat`). A clash with an existing database is not a problem here (it is an overwrite, confirmed at import) |
| `msg = chs_dependencies_problem(chs_dir, region)` | `''` when `chs_dir` is a valid `CHS_Dependencies` folder that holds the `region`'s study grid and both bias and uncertainty files (found by `chs_dependency_files`), else the message shown to the user |

**File helpers** *(static)*

| Method | Description |
|---|---|
| `move_item(src, dst, case_only = false)` | Atomic rename of a folder or file (`java.nio`); fails with the reason and changes nothing. Used by `rename` and the storm DB import commit |
| `leftover = delete_folder(folder)` | Moves the folder to a temporary name next to it in one step (fails with `CHESS:deleteFailed` and the reason, for example a file open in another program, and changes nothing), then deletes it best effort. Returns the temporary folder if it could not be fully removed (`''` if none) |

**Project lock** *(static)*

| Method | Description |
|---|---|
| `[lock, holder] = acquire_lock(proj_dir)` | Takes an exclusive OS lock on `<proj_dir>\.chess_lock` ([Project lock](#project-lock)). Locked: `lock` is a struct for `release_lock` and the file holds `'<user>, <open time>'`. Held elsewhere: `lock = []` and `holder` is that text |
| `release_lock(lock)` | Releases the lock (nothing for `[]` or an already released lock). The file stays |

**Private helpers:** `alt_position`, `sim_file` (a row's responses file), `bundle_files` (a bundle's run files, responses first), `disk_bundles` (bundles on disk of one alternative), `sync_alt` (sync of one alternative), `convert_stormdb_records` (older wizard objects → records).

**Private static helpers:** `nio_move`, `nio_reason` and `folder_name` (the move and its error text), `folder_entries` (zip entry list of a folder), `write_zip` (writes the archive), `norm_path` (comparison form of a path).

## Lifecycle

### Create

`ProjectCreationUI` calls the constructor, creates `<path>\<name>` and hands the object to the app, which adds it to its list of loaded projects (`append_project`). `PSECreationUI` adds PSEs and alternatives with `add_project_field` / `set_project_field` and builds the geometry with `create_geometry`. The storm database import adds the wizard's record (`to_record`) to `stormDB_list`. Each successful run adds or replaces its registry row (`upsert_sim(sim_row_from_config(...))`); if the following project save fails even after a retry, the row lives in memory only and the next import sync restores it from disk.

### Save

The app saves the object as `chess_project` in `<path>\<name>\CHESS_project_<name>.mat` (`save_project`, `-v7.3`) after changes such as runs, storm database imports and removals, renames, registry repairs, imports and exports.

### Load and import

**Project Management → Import/Export Project** accepts either the project file or an exported `.zip`.

- **Project file.** The file must sit inside a folder named after the project. If that folder is no longer under the saved `path` (moved, copied or extracted), `relocate` points the stored paths at the new place. If the folder holds a `CHS_Dependencies` subfolder (a bundled copy from an export), `chs_dependencies` is set to it. The project is then locked ([Project lock](#project-lock); held by another session: notice, not imported), its registry is synced with disk (`sync_sims('project', 'sync')`, which also converts an older project's storm database objects to records), and it is added and saved in its new place. Multi-line stage 1 bundles the sync found dropped or changed ask about their stage 2 rows ([GUI Walkthrough](GUI-Walkthrough#simulation-registry-and-sync)). The sync counts go to the status bar.
- **Archive.** The zip must hold exactly one top-level folder `<name>/` containing `<name>/CHESS_project_<name>.mat`. The user picks a folder to extract into (it must not already hold `<name>`), and the extracted project file is then imported as above.

A project with the same name as a loaded project is rejected.

### Rename

`rename` runs these steps in order:

1. **Name check** (`name_problem`). The new name is a folder name: not empty, no spaces, none of `\ / : * ? " < > |` and no control characters, not ending with a dot, not a Windows reserved name (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, also with an extension), different from the current name, and unique among its siblings ignoring case. A case-only change is allowed.
2. **Target check.** Unless only the case changes, the target folder or file must not already exist on disk.
3. **Folder move.** The item's folder (`<path>\<name>`, `<project>\PSE\<pse>` or `<project>\PSE\<pse>\<alt>`) is moved as one file system operation (`java.nio` atomic move). It either works or changes nothing. A case-only rename goes through a temporary name. An alternative that has never been run has no folder, and this step is skipped.
4. **Names and paths.** The name is updated and `remap_paths(old_dir, new_dir)` updates the stored paths.
5. **Saved run configs.** Every `*_config_file.mat` under the moved folder is rewritten: the name field (`project_name`, `struc_id` or `case_name`), `out_files` and `tide_file`. Run backups (`*_config_file_prev.mat`) are not touched. Files that cannot be rewritten go to `info.failed`, and the rename still completes.
6. **Project file** (project level). `CHESS_project_<old>.mat` is renamed to `CHESS_project_<new>.mat`; the caller then saves the updated object over it.

In the app, `rename_tree_node` (Project Tree right-click) runs the dialog with `name_problem` as its live check (with `parent_dir`, so a clash on disk shows while typing), calls `rename`, remaps its own cached paths with `relocate_path(…, info.old_dir, info.new_dir)`, saves the project and warns if `info.failed` is not empty. Rename is blocked while a run is in progress.

### Export

`export_archive(zip_file)` writes the archive with `java.util.zip`. Nothing is copied into the project folder.

- The archive always holds the project folder as `<name>/...`, without the session lock file `.chess_lock`.
- If the project has a region (`project_region`) and `chs_dependencies` is a valid folder for it, the archive also holds `<name>/CHS_Dependencies/` with only the files CHESS reads for that region, as listed by the CHS dependency registry (`chs_dependency_files`, [[config_reference]]), not whole folders:
  - `Grid_Files/<region>/`: the study grid (and, for CHS-LA, the savepoint node map)
  - `Bias_and_Uncertainty/<region>/`: the water level and wave height bias and uncertainty files
  - `Probability_Masses/<region>/`: the TC discrete storm weights and storm parameters, when the region has them (Great Lakes studies have none)
  - `Probability_Masses/*.mat`: the shared coastal reference locations and storm recurrence rate files, when present
- If `chs_dependencies` already is the project's own bundled folder, it goes in as part of the project folder.
- A `CHS_Dependencies` subfolder left in the project while `chs_dependencies` points elsewhere is replaced by the region subset from the current folder.
- With no region, or no valid folder, the archive holds the project folder only, and the returned note says so.

If writing the archive fails, the partial zip is deleted.

## Project lock

One CHESS session per project. While a project is the active project, the app holds an exclusive OS file lock on `<project>\.chess_lock` (`acquire_lock`: `java.nio` `FileChannel.tryLock` on one byte past the text, so other sessions can still read the file). The file holds only the user name and the time the project was opened, shown to whoever is refused.

- **Taken** when a project is imported, created, or switched to (Project dropdown or Project Tree). A project rename releases it for the folder move and takes it again.
- **Released** when another project becomes active and when the app closes (`UIFigureCloseRequest`).
- **Refused** when another MATLAB session holds it: a modal "Project `<name>` is open in another CHESS session (`<user>`, `<time>`)." with a single **OK** button. The GUI waits for it, then keeps the previous project/PSE/alternative (or no project); the locked project is not opened.
- **Crashes.** The OS releases the lock when the holding MATLAB process ends, even on a crash or a kill, so a lock is never left behind. The `.chess_lock` file itself may stay on disk; it is harmless, because only a held lock blocks.
- `export_archive` leaves `.chess_lock` out.

Within one MATLAB session there is only one CHESS window: starting the app again brings the open window to the front and closes the new one.

## CHS_Dependencies region lock

The project's **region** is `project_region()`: the CHS study of its storm databases. Storm databases from a prepared `storm` + `prob_mass` `.mat` (`Custom_Modeling`) give no region.

| Situation | Rule |
|---|---|
| First CHS storm database imported | `chs_dependencies` is set to the folder used by the import wizard |
| Project has a region and a valid folder | The import wizard opens with the folder filled in and **Browse** disabled |
| Stored folder missing or invalid | **Browse** stays enabled; the new folder must contain the project's region. The folder used by the next CHS import replaces the stored one |
| CHS data from another region | Rejected by the import wizard |
| Last CHS storm database removed (or overwritten by a `Custom_Modeling` one) | `chs_dependencies` is cleared and the folder is free again |

`chs_dependencies_problem(chs_dir, region)` defines a valid folder, from the files found by the CHS dependency registry (`chs_dependency_files`). `chs_dir` must contain `Bias_and_Uncertainty`, `Grid_Files` and `Probability_Masses`. For a non-empty `region`, it must also hold the region's study grid file and both bias and uncertainty files. The TC probability mass files are not required, because Great Lakes studies have none.

The app passes `chs_dependencies` and `project_region()` to `CHSStormDBImportUI` when it opens the import wizard.

## Notes for developers

- **No handles in the project file.** The project file stores the whole object. `stormDB_list` holds plain records for this reason (wizard objects carried deleted UI handles and cached storm data). A property that holds a figure, an app handle or large data does not belong on `chessProject`; a class stored in it must declare such a property `Transient`.
- **No backward compatibility.** Projects saved by older GUI versions are not migrated, apart from the one import sync that builds the registry and converts storm database objects to records. Add new properties with a default value (like `chs_dependencies = ''`) rather than writing conversion code. A geometry without `struc_type` makes `plot_geometry` ask the user to recreate the alternative.
- **Keep per-PSE and per-alternative fields aligned.** Use `remove_pse`, `remove_alternative` and `sync_alt_fields` rather than editing the cell arrays directly; `sims` must keep the shape of `alternative_list`. Change rows only through `upsert_sim`, `drop_sim`, `delete_sim`, `drop_db_sims` and `sync_sims`, and remove storm databases through `remove_stormdb`.
- **Registry rows hold names only.** Never add a path to a row; build it with `chess_paths`.
- **Stored paths.** Any new property that holds a path inside the project folder must be added to `remap_paths`. Otherwise it will point at the old place after a relocate or rename.
