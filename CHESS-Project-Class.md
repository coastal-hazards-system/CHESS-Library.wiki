# CHESS Project Class (chessProject)

**File:** `CHESS_Library/GUI/chessProject.m`
**Class:** `chessProject < handle`

`chessProject` holds one GUI project: its PSEs and their alternatives, the storm databases, the tide files and the project's `CHS_Dependencies` folder. The app keeps every loaded project in memory as a `chessProject` object and saves each one to its project file:

```
<path>\<name>\CHESS_project_<name>.mat     (variable: chess_project)
```

Only the GUI uses this class. Script runs build their `config` from a `CHESS_*_inputs.xlsx` file instead ([[Model Inputs]], [[config_reference]]) and never create a `chessProject`. Both write the same output folders ([[Model Outputs]]).

It is a **handle** class. The app, the wizards (`ProjectCreationUI`, `PSECreationUI`, `NOAATidesPredictionsUI`) and the Project Tree all work on the same object, so a change made in a wizard shows up in the app without being copied back.

For the user-facing steps (create, add PSE, import storm DB, rename, export), see [[GUI Walkthrough]]. This page is for engineers who use or extend the GUI code.

## Contents

- [Hierarchy and on-disk layout](#hierarchy-and-on-disk-layout)
- [Properties](#properties)
- [Methods](#methods)
- [Lifecycle](#lifecycle)
- [CHS_Dependencies region lock](#chs_dependencies-region-lock)
- [Notes for developers](#notes-for-developers)

## Hierarchy and on-disk layout

A project holds PSEs, and each PSE holds one or more alternatives (design options). Storm databases and tide files belong to the project and are shared by every alternative.

```
<path>\<name>\                          project folder (path + name)
├── CHESS_project_<name>.mat            the saved chessProject
├── Event_Database\
│   ├── <db>.mat                        storm, prob_mass
│   └── <db>_raw_files.mat              CHS_Data
├── Tides\                              NOAA tide prediction files
├── CHS_Dependencies\                   only in an imported project archive
└── PSE\
    └── <pse>\
        └── <alt>\                      created by the first run
            └── <wf_folder>\            PROS | DET | LCS
                ├── <db>_<wflow_name>_config_file.mat
                ├── <db>_<wflow_name>_project_responses.mat
                └── <db>_<wflow_name>_project_forcing.mat
```

The folder and file names come from the library function `chess_paths`, which the library and the GUI share:

| `config.workflow` | `wf_folder` | `wflow_name` |
|---|---|---|
| 1 | `PROS` | `PROS-RB` |
| 2 | `DET` | `DET` |
| 3 | `LCS` | `LCS` |
| 4 | `PROS` | `PROS-FB` |

Every run file starts with `<db>_<wflow_name>`, so runs with different storm databases never share a file.

## Properties

All properties are public.

**Identity and paths**

| Property | Type | Content |
|---|---|---|
| `name` | char | Project name; also the project folder name |
| `path` | char | Folder that holds the project folder |
| `vdatum` | char | Vertical datum label (e.g. `NAVD88`) |
| `CLs` | double (1×4) | Confidence levels (%) for hazard curves; 0 = unused |
| `unitsys` | char | `SI` or `Imperial` |

**PSEs and alternatives.** These are cell arrays indexed by PSE. The per-alternative fields hold one cell array per PSE, indexed by alternative.

| Property | Indexed by | Content |
|---|---|---|
| `pse_list` | PSE | PSE names |
| `alternative_list` | PSE → alternative | Alternative names |
| `pse_tables` | PSE → alternative | PSE input table (N×4 cell: symbol, description, units, value, as in the library template) |
| `pse_geometry` | PSE → alternative | Structure from `create_geometry` (library geometry plus `add_toe_berm`, `pse_type` and, when present, `offshore_elevation`) |
| `stormDB_assignment` | PSE → alternative | Index into `stormDB_list` of the storm database the alternative last ran with |
| `project_response_files` | PSE → alternative | `*_project_responses.mat` path of that last run |
| `sim_record` | – | Table; declared but not used by the GUI at present |

**Storm databases and tides**

| Property | Type | Content |
|---|---|---|
| `stormDB_list` | `CHSStormDBImportUI` array | One object per storm database (`db_name`, `study`, `outpath`, `output_paths`, `source_paths`, ...) |
| `tide_files_list` | cell | Paths of the tide files under `<project>\Tides` |

**CHS_Dependencies**

| Property | Type | Content |
|---|---|---|
| `chs_dependencies` | char | The project's `CHS_Dependencies` folder. Set by the first CHS storm database; `''` when the project has no region ([region lock](#chs_dependencies-region-lock)) |

**Working indices**

| Property | Content |
|---|---|
| `pse_indx`, `alt_indx`, `db_indx` | Indices set by `set_working_pse`, `set_working_alt` and `set_working_db`, used by the field accessors |

## Methods

**Creation and geometry**

| Method | Description |
|---|---|
| `chessProject(name, path, vdatum, CLs, unitsys)` | Constructor. Starts with empty PSE, alternative, table and geometry lists |
| `create_geometry(pse_name, alt_name, pse_type)` | Builds the structure from the alternative's PSE table with the library rules (`finalize_structure_config`, `create_structure_geometry`) and stores it in `pse_geometry` |
| `plot_geometry(pse_name, alt_name, ax, ...)` | Draws the alternative's transect into `ax` with the library plotting class ([[Visualization]]) |
| `get_struc_type(pse_type)` *(static)* | GUI PSE label → structure type: Levee 1, Floodwall 2, Rubble Mound 3, Low Crested Breakwater 4 |
| `get_library_template(pse_type)` *(static)* | Reads the PSE template for the type from `CHESS_Library/PSE_Templates` (`.csv`, else `.xlsx`), cached until the file changes |
| `convert_units(val, dim, src, trg)` *(static)* | SI ↔ Imperial for length, mass, density, force and pressure; also returns the unit labels |

**Field access and sync**

| Method | Description |
|---|---|
| `set_working_pse`, `set_working_alt`, `set_working_db` | Set the working indices by name |
| `add_project_field(field, item, pse, alt, dtype)` | Appends `item` at PSE (`'pse'`) or alternative (`'alt'`) level |
| `set_project_field(field, item, pse, alt, dtype)` | Sets a value at project (`'proj'`), storm DB (`'db'`, `pse` holds the DB name), PSE or alternative level |
| `get_project_field(field, pse, alt, dtype)` | Reads at the same levels; returns `[]` when the item is not found |
| `delete_project_field(field, pse, alt, dtype)` | Deletes at project, PSE or alternative level |
| `leftover = remove_pse(pse, delete_files = false)` | Removes a PSE from every per-PSE field, keeping them aligned. With `delete_files`, its folder `PSE\<pse>` is deleted first (`delete_folder`), so a failed deletion leaves the project unchanged; `leftover` is a folder that was moved aside but not fully deleted (`''` if none) |
| `leftover = remove_alternative(pse, alt, delete_files = false)` | Removes an alternative from every per-alternative field; removes the PSE if it was the last one. With `delete_files`, its folder `PSE\<pse>\<alt>` (the PSE folder for a last alternative) is deleted first, as for `remove_pse` |
| `sync_alt_fields()` | Sizes `stormDB_assignment` and `project_response_files` to match `alternative_list` |
| `reset_project()` | Clears the PSE, alternative, table, geometry, assignment and response lists |

**Storm databases**

| Method | Description |
|---|---|
| `stormdb_usage(db_name)` | Number of alternatives whose last run used the database |
| `remove_stormdb(db_name)` | Removes the database. Alternatives assigned to it lose their assignment and results pointer (`clear_stormdb_links`); higher indices in `stormDB_assignment` shift down by one |
| `clear_stormdb_links(db_name)` | Alternatives assigned to the database lose `stormDB_assignment` and `project_response_files`; the database entry stays. Used by `remove_stormdb` and by a storm DB overwrite in the app |
| `files = stormdb_run_files(db_name)` | The database's run files in every alternative: `PSE\*\*\{PROS,DET,LCS}\<db>_<PROS-RB\|PROS-FB\|DET\|LCS>_<config_file\|project_forcing\|project_responses\|sampling_seed>[_prev].mat`. Exact match ignoring case, so a database whose name only starts with `db_name` is not matched |
| `lines = stormdb_tied_sims(db_name)` | The simulations tied to the database, one line per alternative: `'<pse> / <alt>  (<workflows>)'` for an alternative with run files (`stormdb_run_files`; workflows from the file names, e.g. `PROS-RB, LCS`), or `'<pse> / <alt>  (linked, no saved results)'` for an alternative assigned to it in `stormDB_assignment` without run files. Empty if none. Used by the app's Remove Storm Database dialog |
| `project_region()` | The CHS study of the storm databases (e.g. `CHS-NA`), `''` if none. `Custom_Modeling` databases give no region |

**Paths, relocate and remap**

| Method | Description |
|---|---|
| `relocate(new_root)` | The project folder now lives in `new_root`: remaps stored paths from `<path>\<name>` to `<new_root>\<name>` and sets `path` |
| `remap_paths(old_dir, new_dir)` | Moves stored paths under `old_dir` to the same subpath under `new_dir`: tide files, response files, storm DB `outpath` and `output_paths`, and `chs_dependencies`. CHS source paths outside the project are left as they are |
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
| `msg = chs_dependencies_problem(chs_dir, region)` | `''` when `chs_dir` is a valid `CHS_Dependencies` folder that holds `region`, else the message shown to the user |

**File helpers** *(static)*

| Method | Description |
|---|---|
| `move_item(src, dst, case_only = false)` | Atomic rename of a folder or file (`java.nio`); fails with the reason and changes nothing. Used by `rename` and the storm DB import commit |
| `leftover = delete_folder(folder)` | Moves the folder to a temporary name next to it in one step (fails with `CHESS:deleteFailed` and the reason, for example a file open in another program, and changes nothing), then deletes it best effort. Returns the temporary folder if it could not be fully removed (`''` if none) |

**Private static helpers:** `nio_move`, `nio_reason` and `folder_name` (the move and its error text), `folder_entries` (zip entry list of a folder), `write_zip` (writes the archive), `norm_path` (comparison form of a path).

## Lifecycle

### Create

`ProjectCreationUI` calls the constructor, creates `<path>\<name>` and hands the object to the app, which adds it to its list of loaded projects (`append_project`). `PSECreationUI` adds PSEs and alternatives with `add_project_field` / `set_project_field` and builds the geometry with `create_geometry`. The storm database import adds a `CHSStormDBImportUI` object to `stormDB_list`. Each run stores its storm database index and response file in `stormDB_assignment` and `project_response_files`.

### Save

The app saves the object as `chess_project` in `<path>\<name>\CHESS_project_<name>.mat` (`save_project`) after changes such as storm database imports and removals, renames, imports and exports.

### Load and import

**Project Management → Import/Export Project** accepts either the project file or an exported `.zip`.

- **Project file.** The file must sit inside a folder named after the project. If that folder is no longer under the saved `path` (moved, copied or extracted), `relocate` points the stored paths at the new place. If the folder holds a `CHS_Dependencies` subfolder (a bundled copy from an export), `chs_dependencies` is set to it. The project is then added and saved in its new place.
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

- The archive always holds the project folder as `<name>/...`.
- If the project has a region (`project_region`) and `chs_dependencies` is a valid folder for it, the archive also holds `<name>/CHS_Dependencies/` with only that region's files:
  - `Grid_Files/<region>/`
  - `Bias_and_Uncertainty/<region>/`
  - `Probability_Masses/<region>/`, when it exists (Great Lakes studies have none)
  - `Probability_Masses/*.mat`, the shared files at the top of `Probability_Masses`
- If `chs_dependencies` already is the project's own bundled folder, it goes in as part of the project folder.
- A `CHS_Dependencies` subfolder left in the project while `chs_dependencies` points elsewhere is replaced by the region subset from the current folder.
- With no region, or no valid folder, the archive holds the project folder only, and the returned note says so.

If writing the archive fails, the partial zip is deleted.

## CHS_Dependencies region lock

The project's **region** is `project_region()`: the CHS study of its storm databases. Storm databases from a prepared `storm` + `prob_mass` `.mat` (`Custom_Modeling`) give no region.

| Situation | Rule |
|---|---|
| First CHS storm database imported | `chs_dependencies` is set to the folder used by the import wizard |
| Project has a region and a valid folder | The import wizard opens with the folder filled in and **Browse** disabled |
| Stored folder missing or invalid | **Browse** stays enabled; the new folder must contain the project's region. The folder used by the next CHS import replaces the stored one |
| CHS data from another region | Rejected by the import wizard |
| Last CHS storm database removed (or overwritten by a `Custom_Modeling` one) | `chs_dependencies` is cleared and the folder is free again |

`chs_dependencies_problem(chs_dir, region)` defines a valid folder. `chs_dir` must contain `Bias_and_Uncertainty`, `Grid_Files` and `Probability_Masses`. For a non-empty `region`, it must also contain `Grid_Files\<region>` and `Bias_and_Uncertainty\<region>`. `Probability_Masses\<region>` is not required, because Great Lakes studies have none.

The app passes `chs_dependencies` and `project_region()` to `CHSStormDBImportUI` when it opens the import wizard.

## Notes for developers

- **Saved handle properties must be `Transient`.** The project file stores the whole object, including the `CHSStormDBImportUI` objects in `stormDB_list`. A property that holds a figure or app handle would save the window with the project. For example, `CHSStormDBImportUI.parent_fig` (the window the wizard opens centered on) is declared `Transient`. Do the same for any new property of this kind on `chessProject` or on the classes it stores.
- **No backward compatibility.** Projects saved by older GUI versions are not migrated. Add new properties with a default value (like `chs_dependencies = ''`) rather than writing conversion code. A geometry without `struc_type` makes `plot_geometry` ask the user to recreate the alternative.
- **Keep per-PSE and per-alternative fields aligned.** Use `remove_pse`, `remove_alternative` and `sync_alt_fields` rather than editing the cell arrays directly. `stormDB_assignment` holds indices into `stormDB_list`, so remove storm databases only through `remove_stormdb`.
- **Stored paths.** Any new property that holds a path inside the project folder must be added to `remap_paths`. Otherwise it will point at the old place after a relocate or rename.
