# GUI Walkthrough

**App:** started by `CHESS_UI_Call.m` (repository root), which opens `CHESS_Library/GUI/CHESS_UI_canvas_exported.m` (source: `CHESS_Library/GUI/CHESS_UI_canvas.mlapp`)
**Wizards and helpers:** `ProjectCreationUI`, `PSECreationUI`, `CHSStormDBImportUI`, `NOAATidesPredictionsUI`, `auxUIFunctions`, `chessController`, `chessProjectView`, `chessRunPlanner`, `chessResults` (all in `CHESS_Library/GUI/`; the project record itself is the class `chess.Project`)

The CHESS app builds a project (PSEs, alternatives, storm databases, tide files), runs the library workflows on it and plots the results. It calls the same `chess` classes as `CHESS_Usage_Example.m` (`chess.Project`, `chess.Model`, `chess.CoastalHazardSystem`, `chess.Visualization.CHESSPlots`) and writes the same output folders ([[Model Outputs]]). For requirements and CHS downloads, see [[Getting Started]]. For the project object behind the app, see [[CHESS Project Class]].

The page starts with a short quick start, then covers each part of the app in the order you meet it. The screenshots come from the CHS-NA test savepoint that ships with the library (`CHESS_Library/GUI/test_CHS-NA_data.zip`, extratropical Peaks) and a sample rubble mound breakwater (crest +3 m, toe −3.5 m), taken with CHESS v2.0.0 (the window layout is unchanged in v3).

## Contents

- [Quick start](#quick-start)
- [Launching the app](#launching-the-app)
- [Window layout](#window-layout)
- [Menus](#menus)
- [Project panel](#project-panel)
- [Creating a project](#creating-a-project)
- [Adding PSEs and alternatives](#adding-pses-and-alternatives)
- [Multi-line transects](#multi-line-transects)
- [PSE Viewer tab](#pse-viewer-tab)
- [Importing a storm database](#importing-a-storm-database)
- [Storm DB Viewer tab](#storm-db-viewer-tab)
- [Tides (NOAA predictions)](#tides-noaa-predictions)
- [CHESS Run tab](#chess-run-tab)
- [Results Viewer tab](#results-viewer-tab)
- [Pop-out buttons](#pop-out-buttons)
- [Removing project elements](#removing-project-elements)
  - [Removing simulations](#removing-simulations)
- [Simulation registry and sync](#simulation-registry-and-sync)
- [One session per project](#one-session-per-project)
- [Renaming](#renaming)
- [Export and import](#export-and-import)
- [Project files on disk](#project-files-on-disk)
- [Dialogs and progress](#dialogs-and-progress)
- [Notes](#notes)

## Quick start

From an empty app to a hazard curve:

1. **Open the app.** Run `CHESS_UI_Call.m` from the repository root ([Launching the app](#launching-the-app)).
2. **Create a project.** **Project Management → Create New Project**: name, folder, unit system, vertical datum and confidence levels ([Creating a project](#creating-a-project)).
3. **Add a PSE.** **Project Management → Add Project Element → PSE →** structure type. Enter a PSE name and an alternative name, edit the values, press **Create PSE** ([Adding PSEs and alternatives](#adding-pses-and-alternatives)).
4. **Import a storm database.** **Storm Database Management → Add Storm Database → Import CHS Study (HDF5)**. Pick the `CHS_Dependencies` folder, then the CHS `.zip`, name the database, press **Create Storm DB**, then **Import to Project** ([Importing a storm database](#importing-a-storm-database)).
5. **Tides (optional).** **Project Management → Add Project Element → Tides** downloads a year of NOAA predictions ([Tides](#tides-noaa-predictions)).
6. **Set up the run.** Select the alternative in the Project Tree and open the **CHESS Run** tab. Pick the storm database, storm type, workflow, responses and data types ([CHESS Run tab](#chess-run-tab)).
7. **Run.** Press **Run Simulation**. When it finishes, the results load into the Results Viewer; the app stays on the CHESS Run tab ([Running](#running)).
8. **Results.** Pick a plot type and a field ([Results Viewer tab](#results-viewer-tab)).

## Launching the app

Run `CHESS_UI_Call.m` from the repository root: it puts the library on the path (`addpath('CHESS_Library'); chess_setup_path`) and starts the app (`ui = CHESS_UI_canvas_exported;`). The app source `CHESS_Library/GUI/CHESS_UI_canvas.mlapp` can also be opened in MATLAB (App Designer) and run from there. The app must stay in `CHESS_Library/GUI`: at startup it adds its parent folder, `CHESS_Library`, to the MATLAB path with `chess_setup_path`. If it cannot find the library there, it shows "CHESS_Library not found. The app must be located in CHESS_Library\GUI."

The app opens empty. Load a project with **Create New Project** or **Import Project**; nothing is reloaded from the previous session.

**Projects of v2.** A project file saved by the v2 GUI is refused (`chess:Project:oldProjectFormat`). Convert it once with `CHESS_Library/Tools/convert_v2_project` ([[Migrating from v2]]).

**One window.** Only one CHESS window runs per MATLAB session: starting the app while one is open brings the open window to the front and closes the new one. A project is also open in only one CHESS session at a time ([One session per project](#one-session-per-project)).

![CHESS app at startup: Project Tree, Project Navigation and Constants on the left; PSE Viewer, Storm DB Viewer, CHESS Run and Results Viewer tabs on the right](images/gui/01_startup.png)

## Window layout

- **Left: project panel.** The **Project Tree**, the **Project Navigation** dropdowns and the **Constants** table ([Project panel](#project-panel)).
- **Right: four tabs.**

| Tab | Shows |
|---|---|
| **PSE Viewer** | The active alternative's transect and its input table ([PSE Viewer tab](#pse-viewer-tab)) |
| **Storm DB Viewer** | Any storm database of the project: peaks or hydrographs, with a table ([Storm DB Viewer tab](#storm-db-viewer-tab)) |
| **CHESS Run** | Forcing, workflow, responses and data types for the active alternative, and the **Run Simulation** button ([CHESS Run tab](#chess-run-tab)) |
| **Results Viewer** | Plots and tables of the loaded run ([Results Viewer tab](#results-viewer-tab)) |

Every tab follows the active project, PSE and alternative. Changing the selection refreshes the project panel, then the PSE Viewer, Storm DB Viewer, CHESS Run and Results Viewer tabs in that order. While they redraw after a change of project, PSE, alternative or simulation, an **Updating view...** dialog blocks the window, so clicks made meanwhile are not queued up behind the redraw. Edits on the CHESS Run tab redraw without it.

## Menus

The menu bar has two menus. Items that need a project do nothing until one is loaded.

### Project Management

| Item | What it does |
|---|---|
| **Create New Project** | Opens the Project Creation Wizard ([Creating a project](#creating-a-project)) |
| **Import/Export Project → Import Project** | Loads a project file (`CHESS_project_<name>.mat`) or an exported `.zip` ([Export and import](#export-and-import)) |
| **Import/Export Project → Export Project** | Writes the active project to a `.zip` ([Export and import](#export-and-import)) |
| **Add Project Element → PSE → Levee / Rubble Mound / Floodwall** | Opens the PSE wizard for that structure type. Enabled once a project is loaded |
| **Add Project Element → PSE → Multi-line Transect** | Creates a multi-line PSE (its `_stage_1` rubble mound) or adds a `_stage_2` alternative to one ([Multi-line transects](#multi-line-transects)) |
| **Add Project Element → PSE → Copy Existing PSE** | Copies a PSE of the active project under a new name ([Copying a PSE](#copying-a-pse)) |
| **Add Project Element → Alternative** | Adds an alternative to an existing PSE. Enabled once the project has a PSE. Not for multi-line PSEs ([Multi-line transects](#multi-line-transects)) |
| **Add Project Element → Tides** | Opens the NOAA tide predictions window ([Tides](#tides-noaa-predictions)) |
| **Remove Project Element → PSE / Alternative / Tides** | Removes an item from the active project ([Removing project elements](#removing-project-elements)) |
| **Remove Alternative Simulation** | Deletes one or more saved simulations (storm database and workflow) of an alternative of the active PSE, with their run files ([Removing simulations](#removing-simulations)) |

### Storm Database Management

| Item | What it does |
|---|---|
| **Add Storm Database → Import CHS Study (HDF5)** | Opens the CHS Storm Database Import Wizard ([Importing a storm database](#importing-a-storm-database)) |
| **Remove Storm Database** | Removes a storm database from the active project, optionally with its files. A database tied to simulations is removed only together with its files and those simulations' run files ([Removing a storm database](#removing-a-storm-database)) |

There is no menu item to close or unload a project.

## Project panel

### Project Tree

The tree lists every loaded project, with its PSEs under it, each PSE's alternatives under the PSE, and each alternative's saved simulations under the alternative. Projects, PSEs and alternatives are listed alphabetically (case-insensitive); simulations in registry order. The sorting is for display only: the project file keeps the creation order. A simulation node reads `<storm DB> | <workflow>` (for example `Juneway_XC | PROS-RB`), one per row of the project's simulation registry: a storm database and workflow whose responses file exists in the alternative's folder ([Simulation registry and sync](#simulation-registry-and-sync)). The tree does not scan folders: drawing it costs one file check per simulation. A multi-line stage 2 simulation whose stage 1 run is gone or has changed since it was built is marked `<storm DB> | <workflow>  [stale]`; its results stay viewable. The active item is highlighted. The tree is rebuilt only when its content changes: a run added or removed, a rename, a PSE, alternative or project added or removed, or a `[stale]` marker change; so a new simulation still shows up after a run. Otherwise the tree keeps your scroll position and the nodes you expanded or collapsed, and only the highlight moves. A rebuild keeps the nodes you had open open and the others closed, and opens the active item too, so a new simulation under it shows; only the first drawing of the tree expands everything. The active item is scrolled into view. Alternatives of a multi-line PSE carry a stage marker, for example `Jetty_stage_1  [multi-line stage 1]` ([Multi-line transects](#multi-line-transects)); the marker is not part of the name.

Clicking a node makes it active:

| Clicked node | Active selection |
|---|---|
| Project | That project, its first PSE and that PSE's first alternative |
| PSE | That PSE and its first alternative |
| Alternative | That alternative |
| Simulation | Its alternative. The CHESS Run tab storm database and workflow are set to the simulation's, and the simulation is loaded without asking: also after an earlier **Keep current inputs**, and after you changed Run tab inputs (the simulation's saved inputs are restored). If the simulation is no longer in the registry (gone from disk), the previous selection stays |

Right-click a node for its menu:

| Node | Right-click menu |
|---|---|
| Project | **Rename...** ([Renaming](#renaming)); **Rebuild simulations from disk** ([Simulation registry and sync](#simulation-registry-and-sync)); **Expand all**; **Collapse to projects**, **Collapse to PSEs** (the whole tree is shown down to that level); **Focus PSE** (collapsed to PSEs, then the active PSE opened to its alternatives) |
| PSE | **Rename...**; **Expand all**, the **Collapse** items and **Focus PSE** |
| Alternative | **Rename...**; **Remove simulations...** (the [Remove Alternative Simulation](#removing-simulations) dialog, starting on that alternative) |
| Simulation | **Remove simulation...** (that simulation, after a confirmation) |

Rename, Remove and Rebuild act on the **active project** only (the one this session holds the lock of); for another loaded project, select it first.

A simulation node click always loads that simulation. For a project, PSE or alternative click, when the new selection has a saved simulation, the app may load it or ask first ([Saved simulations](#saved-simulations)).

### Project Navigation

The **Project**, **PSE** and **Alternative** dropdowns show the active selection and follow the tree. Their items are alphabetical (case-insensitive), as in the tree. Picking a project selects its first PSE and alternative; picking a PSE selects its first alternative. **Project Path** shows the folder that holds the project folder (read only).

### Constants

| Row | Value |
|---|---|
| Water Density | The active alternative's `water_density` (PSE table value and units) |
| Gravity Constant | 9.80665 m/s² (the library value, shown in ft/s² for an Imperial project). Passed to every run (`gravity_constant`) and to the storm database import |
| Offshore Elevation (Storm DB / PSE) | Filled in once the active alternative has a storm database on the Run tab: the storm database's study grid value when it has one, else the PSE's own `offshore_elevation` value. For a multi-line stage 2 the row reads **Offshore Elevation (From Stage 1 Toe)** and shows the toe elevation of stage 1's saved run for the Run tab storm database and workflow; "Run stage 1 first" without that run, "No storm DB in project" without any storm database ([Stage 1 as seen from stage 2](#stage-1-as-seen-from-stage-2)) |
| Multi-Line Transect | `-` for an ordinary alternative; `Stage 1 (<n> coupled)` for a multi-line stage 1 (`n` = its stage 2 alternatives); `Stage 2 of <pse>/<stage 1>` for a stage 2 |
| Offshore Slope (From Stage 1) | Stage 2 only: the `offshore_slope` of the same stage 1 run, used as the stage 2 offshore slope. Same notes as the elevation row without that run |
| SWL Ua, SWL Ur, Hm0 Ua, Hm0 Ur, Tp Ur (From Hm0 Ur) | The Run tab storm database's forcing uncertainty (`db_info`; Tp Ur = `√(1 + Hm0 Ur) − 1`). Marked "(Not Used By DET)" when the workflow is Deterministic |
| SWL Ba, SWL Br (Applied To TC At DB Build), TC Bias Corrected, B&U Source (SWL / Hm0) | The storm database's bias, whether the TC bias correction was applied, and where the values came from |

The table is read only. Storm database rows read `-` without a Run tab storm database, and "n/a (re-import DB)" for a database whose details are incomplete.

## Creating a project

**Project Management → Create New Project** opens the Project Creation Wizard.

![Project Creation Wizard with project name, path, unit system, vertical datum and four confidence-level boxes](images/gui/02_project_wizard.png)

| Field | Default | What to enter |
|---|---|---|
| Project Name | `New_project` | Becomes the project folder name. It follows the same rules as **Rename** ([Renaming](#renaming)) and must differ from the loaded projects' names |
| Project Path | empty | The folder the project is created in. Pick it with the folder button, which is enabled while the name is valid. It must be picked before **Create Project** is enabled |
| Unit System | `SI` | `SI` or `Imperial`: the units the alternative inputs and run settings are entered in, and the units of displayed and exported results (`chess.Project.unit_system`). The library computes in SI and converts Imperial inputs (`chess.Config.to_SI`, [[config_reference]]). The setting is fixed when the project is created |
| Vertical Datum | `NAVD88` | A label for plots and tables. A blank entry goes back to `NAVD88` |
| Project CLs (%) | `100 0 84 0` | Up to four confidence levels for hazard curves, whole numbers from 0 to 100. Leave unused boxes at 0 |

The lamps next to the name and path show the state of each field. The name is checked as you type and again when the folder changes; a one-line message under the name explains a red or yellow lamp.

| Lamp | Meaning |
|---|---|
| Red (name) | Invalid, the name of a loaded project, or the folder already holds a file of that name or a folder of that name that is not a CHESS project |
| Yellow (name) | The folder already holds a CHESS project of that name (a `<name>` folder with `CHESS_project_<name>.mat` inside): "you will be asked to overwrite it" |
| Green (name) | Valid and free |
| Red / green (path) | No folder picked yet / an existing folder |

The match against the folder is exact and ignores case, like Windows folder names. **Create Project** is enabled once a folder is picked and the name is green or yellow; both are checked again when you press it.

Press **Create Project**. The app creates `<Project Path>\<Project Name>\` and saves the project there as `CHESS_project_<Project Name>.mat` ([CHESS Project Class](CHESS-Project-Class)). It becomes the active project.

- **Existing project (yellow).** **Create Project** asks for confirmation with the full path: 'Project folder "<path>\<name>" already exists. Overwrite it? The folder and everything in it will be deleted.' **Overwrite** deletes that folder and creates a new, empty project; **Cancel** returns to the wizard. Only a CHESS project folder can be overwritten; any other folder of that name is red. If the folder cannot be deleted (for example, a file inside is open in another program), an error says why and nothing is created. If the old folder was moved aside but not fully deleted, the app names the leftover folder so you can delete it by hand.
- **Long paths.** If the longest expected output path under the new folder would exceed the Windows 260-character limit, the app warns ("Long Project Path"). The project is still created. The estimate allows 32 characters each for the PSE, alternative and storm database names.

## Adding PSEs and alternatives

### New PSE

**Project Management → Add Project Element → PSE →** pick the structure type. The `<type> Creation Wizard` opens with the library template for that type ([[Model Inputs]]).

![Rubble Mound Creation Wizard: transect preview at the top; Alternative Name, PSE Name and Create PSE; the geometry and property table below](images/gui/03_pse_wizard.png)

1. Enter a **PSE Name** (the structure or transect) and an **Alternative Name** (a design option, e.g. `Existing`). Both are folder names and follow the same rules as **Rename** ([Renaming](#renaming)). The PSE name must be new in the project, and the alternative name new in the PSE, ignoring case. A folder or file of that name already on disk (under `<project>\PSE\`, or `<project>\PSE\<pse>\` for a new alternative) also blocks the name, for example a folder left behind outside the app. The names are checked as you type; the first problem shows in red under the fields ("PSE name: ..." or "Alternative name: ...").
2. Edit the **Value** column. The transect preview redraws after each edit. Elevations are signed and slopes are cot(α) ([[Model Conventions]]); each field is described in [[config_reference]].
3. **Add Berm** adds the template's `berm_*` rows (and removes them when cleared). It is hidden for floodwalls.
4. Press **Create PSE**. It is enabled only while both names are valid, and the names are checked again when you press it.

The library templates are in SI (lengths in m, masses in kg); a new alternative of an Imperial project gets the template values converted to the project units. The rubble mound template has a `nearshore_slope` row next to `offshore_slope`; the template descriptions say what each seabed slope is used for ([[Model Inputs]]).

Closing the wizard without **Create PSE** discards the PSE. A created PSE becomes the active selection and the project is saved.

### New alternative

**Project Management → Add Project Element → Alternative** first asks which PSE to add to ("Choose PSE to use as template for alternative."). The wizard then opens with the PSE name filled in and locked, and the values copied from that PSE's **first** alternative. Enter a new **Alternative Name**, change the values and press **Create PSE**.

A multi-line PSE takes no ordinary alternatives: choosing one shows 'PSE "X" is a multi-line transect. Add a second-stage alternative with Add Project Element > PSE > Multi-line Transect.' and nothing is added.

To compare designs, run each alternative separately.

### Copying a PSE

**Project Management → Add Project Element → PSE → Copy Existing PSE** asks which PSE to copy ("Choose PSE to copy (all alternatives; simulation results are not copied)."), then for the name of the copy (default `<pse>_copy`). The name follows the **New PSE** rules and is checked as you type: new in the project ignoring case, and no folder or file of that name under `<project>\PSE\`.

The copy gets every alternative of the PSE, with the same names, their PSE tables and geometry, and, for a multi-line PSE, the stage 1/stage 2 link. Simulation results are not copied: the copy has no saved simulations and no folder on disk until its first run. It goes to the end of the PSE list, its first alternative becomes the active selection and the project is saved. Copying is refused while a run is in progress.

Use it to start a new set of alternatives (for example other stage 2 designs behind the same stage 1) without entering the geometry again.

## Multi-line transects

A **multi-line transect** is two structures in line on one profile: a **stage 1** rubble mound facing the sea and one or more **stage 2** structures behind it, each forced by the waves stage 1 transmits. How the coupling works, and its limits, is on [Model Conventions](Model-Conventions#multi-line-transects).

A multi-line PSE holds only multi-line alternatives:

- exactly one `<name>_stage_1` alternative, always a **Rubble Mound**, always created with a new PSE;
- any number of `<name>_stage_2` alternatives, of any structure type. This is the one case where a PSE holds alternatives of different structure types; the Run tab, the Responses tree and the inputs follow the active alternative's type.

To change stage 1, create a new multi-line PSE.

### Creating a multi-line PSE or a stage 2

**Project Management → Add Project Element → PSE → Multi-line Transect** asks "Choose multi-line transect first stage PSE":

| Choice | What follows |
|---|---|
| **New multi-line PSE** | The Rubble Mound wizard opens, titled "Multi-line Transect Stage 1: ...". Enter the PSE name and the alternative name; the `_stage_1` suffix is shown after the name field and added for you |
| An existing multi-line PSE | Pick the stage 2 structure type (Levee, Rubble Mound, Floodwall), then the wizard for that type opens with the PSE name locked and the `_stage_2` suffix after the name field. The values are copied from the PSE's first alternative of that type, else from the template. The preview draws stage 2 in line behind stage 1 |

The full name (name + suffix) is checked like any alternative name ([Renaming](#renaming)); the suffix alone is not a name. The PSE is marked as multi-line only once the wizard has created the alternative; closing the wizard leaves nothing behind.

### Running stage 1 and stage 2

- **Stage 1.** Runs like any rubble mound. The wave transmission response is always on: the Responses tree shows it as "Compute wave transmission (eurotop) (Multi-Line Stage 1: Always On)" and keeps it checked, because stage 2 is forced by its transmitted waves.
- **Stage 2 needs a stage 1 run first.** Stage 2 runs only when stage 1 has a completed run with the Run tab storm database and workflow (a registry row whose responses file exists). Otherwise **Run Simulation** is disabled and the status bar names the run needed, for example "Run Jetty/Jetty_stage_1 with PROS-RB, Peaks, XC first."
- **Stage 2 locks.** With that stage 1 run present, the Storm Type, the Data Types To Process, the Sea Level Change and the Tide File are set to the stage 1 run's values and locked. The inputs table shows the inputs that describe stage 1's forcing (storm duration, the LCS life-cycle inputs, sea level rise and tides) from the stage 1 run; editing them is refused ("Multi-line stage 2: `<field>` is taken from the stage 1 run (`<pse>/<stage 1>`)."). The storm database and the workflow pick which stage 1 run is used.
- **Stage 2 offshore end.** The PSE Viewer hides the stage 2 `offshore_elevation` and `offshore_slope` rows: the run takes them from the stage 1 toe and offshore slope (see [Constants](#constants)).
- **Running stage 2.** The progress bar reads "Transmitting Stage 1 Waves" and "Uncertainty From Stage 1" instead of the replicate and uncertainty steps. No LCS convergence dialog opens, because stage 2 reuses stage 1's life cycles.
- **Stage 1 re-run.** A stage 1 run that changes what stage 2 is built from asks first and then deletes the stage 2 results of the same storm database and workflow ([Re-running stage 1](#re-running-stage-1)). Stage 2 also records which stage 1 forcing it used (`stage1_stamp`, stage 1's `forcing_stamp`): if stage 1 changes in any other way (for example a stage 2 result kept stale), the stage 2 status reports its inputs as changed, the tree marks it `[stale]`, and the next stage 2 run rebuilds its forcing from the new stage 1 run ([[Hotstart Levels]]). Stage 1 results removed or changed outside CHESS are handled in [Simulation registry and sync](#simulation-registry-and-sync).

### Stage 1 as seen from stage 2

Everything a stage 2 shows about its stage 1 comes from stage 1's **saved run** for the Run tab storm database and workflow, never from stage 1's current PSE table. The app reads it from stage 1's registry row (`structure_kt`, `inherited`), so no stage 1 config file is loaded to refresh the tab. That run holds the geometry and forcing stage 2 is actually computed from. This applies to:

- the in-line transect plot in the PSE Viewer and its pop-out;
- the Constants rows **Offshore Elevation (From Stage 1 Toe)** and **Offshore Slope (From Stage 1)** ([Constants](#constants));
- the pop-out offshore text box, which describes the offshore end of that stage 1 run.

When stage 1 has no completed run for that storm database and workflow:

- the plot draws stage 2 alone with the note "Stage 1 not run for `<DB>` | `<WF>`" (no offshore text box). Without any Run tab storm database the note reads "Stage 1 not shown: no Run tab storm DB";
- the two Constants rows read "Run stage 1 first", or "No storm DB in project" when the project has no storm database.

The plot is redrawn when the Run tab storm database or workflow changes, so it always shows the stage 1 run that pair would use. Editing stage 1's PSE table therefore does not move the stage 1 drawn behind a stage 2 until stage 1 is run again.

The PSE creation wizard is the exception: it has no Run tab storm database or workflow, so a stage 2 preview draws stage 1 from its current PSE geometry.

### Re-running stage 1

Stage 2 is computed from stage 1's saved forcing and geometry for the same storm database and workflow. An alternative keeps one result per storm database + workflow, so a stage 1 re-run overwrites that forcing (its `_prev` backup is removed once the run succeeds). Stage 2 results built from the old forcing would then describe a stage 1 that no longer exists. When a re-run changes what stage 2 is built from, the app therefore asks before running, and then deletes the stage 2 results of that pair.

The prompt appears only on an actual run (not **Load existing**) when **both** of these hold. They are read from the project's simulation registry:

1. a stage 2 alternative of the PSE has a registry row for the same storm database + workflow (stale rows included);
2. stage 2's inputs from stage 1 change: either
   - **stage 1's forcing will be rebuilt**: stage 1 has no row for that pair, a coldstart, or any hotstart level other than `full` ([[Hotstart Levels]]). This is what a change of the tides, sea level rise, depth limitation, storm duration or LCS settings leads to, as does a storm type or data type the saved forcing does not cover; or
   - the hotstart level is `full` but stage 1's **crest elevation, crest width, seaside slope, offshore slope or toe elevation** differ from its row's `structure_kt` (the geometry saved with its run). The first three set the stage 1 transmission coefficient Kt; the slope and the toe are stage 2's offshore end.

The prompt no longer requires stage 1 to have a result already: stage 2 results kept stale, or left behind when stage 1's results were removed outside CHESS, are offered for deletion again on the next stage 1 run, so they are never silently left behind.

```
Run Simulation on stage 1 (storm DB D, workflow W)
|
+-- "Load existing" or Cancel in the run dialog ............ nothing happens
+-- no stage 2 row for D + W ............................... no prompt
+-- stage 1 has no row for D + W ........................... -> prompt
+-- forcing rebuilt (coldstart, or hotstart level not 'full')  -> prompt
+-- level 'full':
    +-- crest elevation / crest width / seaside slope /
    |   offshore slope / toe elevation changed ............. -> prompt
    +-- otherwise (responses toggled, coefficients edited) . no prompt, stage 2 kept
```

| Stage 1 change before the run | Hotstart level | Stage 2 results of D + W |
|---|---|---|
| Tide file or sea level rise changed | `reuse_sampling` | Deleted (after a prompt) |
| Toe elevation changed | `reuse_sampling` (the toe is a forcing adjustment) | Deleted (after a prompt) |
| Crest elevation +0.5 m | `full` | Deleted (after a prompt) |
| Seaside armor Dn50 response turned on or off | `full` | Kept, no prompt |
| A response coefficient edited | `full` | Kept, no prompt |
| Coldstart chosen in the run dialog | `cold` | Deleted (after a prompt) |

The **Run Multi-Line Stage 1** prompt lists each affected stage 2 result as `<stage 2 alt> | <db> | <WF>`, followed by the reason ("Stage 1 forcing will be rebuilt." or "Stage 1 crest, crest width, seaside slope, offshore slope or toe changed (stage 2 waves / offshore end)."). It offers **Continue** and **Cancel**; Cancel is the default.

- **Cancel** stops before anything is touched: no file changes, no run.
- **Continue** runs stage 1. The listed stage 2 results are deleted (files and registry rows) only once stage 1's results are saved ([Removing simulations](#removing-simulations)).
- **A failed stage 1 run** restores stage 1's previous files and leaves the stage 2 results as they were ([Running](#running)).
- Stage 2 files that cannot be deleted (for example, one open in another program) are listed in a warning after the run.

Results of other storm database + workflow pairs are not affected: each stage 2 result uses the stage 1 run of its own pair.

### Display and removal

- **Tree.** Each alternative of a multi-line PSE carries `[multi-line stage 1]` or `[multi-line stage 2]` after its name.
- **Geometry plot.** A stage 2 is drawn in line behind its stage 1 as saved by stage 1's run ([Stage 1 as seen from stage 2](#stage-1-as-seen-from-stage-2)): the stage 1 transect, a gap, a sand strip, then the stage 2 transect, each labelled with its alternative name. The sand strip joins the drawn toes of both stages, where each transect sits on its sand; for a floodwall without a toe berm that is the wall bottom (the same toe the forcing uses). The title reads "PSE ID: `<pse>` | Multi-Line: `<stage 1>` -> `<stage 2>`" and the offshore text box describes the stage 1 offshore end. **The gap is for display only**: the analysis puts no distance between the stages.
- **Results.** The stage 2 `Hm0_offshore` curves and plots are labelled "Hm0 (offshore, behind `<stage 1>`)".
- **Removing stage 1** removes the **whole multi-line PSE**, files included, after a confirmation ([Removing project elements](#removing-project-elements)). Removing a stage 2 removes only that alternative.
- **Removing a stage 1 simulation** also removes the stage 2 simulations of the same storm database and workflow ([Removing simulations](#removing-simulations)).
- **Renaming** keeps the `_stage_1` / `_stage_2` ending ([Renaming](#renaming)).

## PSE Viewer tab

The PSE Viewer shows the active alternative.

![PSE Viewer tab: rubble mound transect with crest at +3 m and toe at -3.5 m, and the property table below](images/gui/04_pse_viewer.png)

- **Transect plot.** Drawn with the library plotting class ([[Visualization]], `pse_transect_plot`). The offshore slope/elevation text box is left out in the tab and shown in the pop-out. A multi-line stage 2 is drawn in line behind its stage 1 ([Multi-line transects](#display-and-removal)).
- **Table.** Description, units and value of each geometry and property row. Only **Value** can be edited.

Editing a value:

- The value must be a finite number; anything else is refused ("... must be a finite number.").
- The geometry is rebuilt with the library rules. If the library rejects the new value, the edit is undone and the reason is shown ("Could not rebuild the PSE geometry: ...").
- The plot redraws, the project is saved and the Constants offshore elevation updates. If results are loaded, the Run tab status bar says whether the geometry now differs from them.

Rows can only be added or removed in the PSE wizard (for example with **Add Berm**).

The `offshore_elevation` row is hidden while the Run tab's storm database supplies a study grid value, because that value wins in a run. The row is kept in the stored table and reappears when the storm database has no grid value. For a multi-line stage 2, the `offshore_elevation` and `offshore_slope` rows are always hidden (taken from stage 1).

The two buttons between the plot and the table open the table and the figure in their own windows ([Pop-out buttons](#pop-out-buttons)).

## Importing a storm database

**Storm Database Management → Add Storm Database → Import CHS Study (HDF5)** opens the CHS Storm Database Import Wizard.

![CHS Storm Database Import Wizard: CHS zip and dependency folders, storm DB name, study preview table, plot controls and a scatter of storm water levels](images/gui/05_storm_db_wizard.png)

### 1. Define CHS Study Files

1. **CHS Study Dependencies Folder.** Pick the `CHS_Dependencies` folder first: the CHS file button stays disabled until this folder is valid. It must contain `Bias_and_Uncertainty`, `Grid_Files` and `Probability_Masses`. It supplies the bias and uncertainty values, the probability masses for tropical storms and the savepoint's offshore elevation. For a project that already has a region, the folder is set for you ([CHS_Dependencies per project](#chs_dependencies-per-project)).
2. **CHS Zip Folder.** Pick one of:
   - a CHS download: a `.zip` of Peaks and/or Timeseries `.h5` files for the ADCIRC and wave savepoints;
   - a converted `CHS_Data` `.mat`;
   - a `.mat` with `storm` and `prob_mass` (not together with `CHS_Data`).

   The globe button opens the CHS website.

The wizard checks the file names (one ADCIRC and one wave file per storm type and data type) without unzipping, and reads the study datum and savepoint coordinates from the first ADCIRC file. **Preview Study Details** lists the CHS study, study vertical datum, savepoint latitude and longitude, and whether Peaks and Timeseries are included.

**storm + prob_mass `.mat`.** The data are validated and curated with the library rules (Hm0 floor of 0.01 m with the Wilson period, `SWL ≤ -100 m` set to NaN, and storms without a water level removed with the `TC_Freq` rescaled; [[Model Inputs]]), then a **Storm Database Details** dialog asks for what the file does not hold:

| Field | Content |
|---|---|
| Region | The regions of the `CHS_Dependencies` folder that have a study grid and both bias and uncertainty files, plus `Custom_Modeling`. Preset from a `CHS-…` part of the file name |
| Savepoint ID | A positive integer. Preset from the first part of the file name that is exactly `SP<n>` (`chess.CoastalHazardSystem.storm_mat_name_parts`, the same rule as the library). For `Custom_Modeling`, blank means 1 |
| SWL / Hm0 absolute (Ua, m) and relative (Ur, –) uncertainty | `Custom_Modeling` only; non-negative numbers |

A CHS region takes its bias and uncertainty from `CHS_Dependencies`; `Custom_Modeling` uses the values entered, with no model bias and no study grid. The WLP/WHP check boxes are disabled and show the datasets the file already contains. **Enter** presses **OK** and **Esc** cancels.

### 2. Import CHS Study

3. **Optional Storm DB:** **Create WHP Storm DB** and **Create WLP Storm DB** (wave height or water level priority peaks). They are enabled only when the chosen CHS `.zip` or `CHS_Data` `.mat` has both Peaks and Timeseries files. Otherwise they are unticked and disabled, with the tooltip "Requires Peaks and Timeseries files". For a storm + prob_mass `.mat` they are disabled and show which datasets the file already holds. The default peaks always come from the Peaks files: no peaks dataset (default, WLP or WHP) can be built from Timeseries alone.
4. **Storm DB Name.** Checked as you type, with a lamp and a one-line message; no dialog opens here. It follows the same rules as **Rename** ([Renaming](#renaming)) and must not end with `_raw_files` (it would collide with another database's `<name>_raw_files.mat`). Red is invalid. Yellow means the name is taken, by a storm database of the project or by `<name>.mat` / `<name>_raw_files.mat` files in `Event_Database` (ignoring case): you will be asked to overwrite it at import ([Name clashes](#name-clashes)). **Create Storm DB** and **Import to Project** stay disabled while the name is red.
5. **Vertical offset** (`<study datum> To <project datum> Vertical Offset:`). **Disabled** and fixed at 0, with the tooltip "Not available yet: requires a project datum". No storm database gets a water level shift.
6. Press **Create Storm DB**. For a CHS `.zip`, the files are unzipped and converted, and the raw data are written to the raw file; a `CHS_Data` `.mat` is written there directly. The bias and uncertainty values and the offshore elevation are then looked up in `CHS_Dependencies` (the study grid point nearest the savepoint). The storm database is built and saved. Both files are written to a staging folder, `Event_Database\_import_staging\`, not under their final names, so an existing database is not touched yet. A tropical (TC) database needs the region's TC statistics files in `CHS_Dependencies`; without them an error dialog explains what is missing and no database is created. The database holds no storm duration: Peaks rows are `[SWL Hm0 Tp wDir peak date]`, and every run attaches its own `storm_duration` when the forcing is built ([[config_reference]]). The wizard and the library script build the database with the same code (`chess.CoastalHazardSystem.build_storm_database`), so the same input gives the same database.
7. **Plot Controls** let you browse the new database: storm type, data type, match type, field to plot (water level, Hm0, peak period) and, for Timeseries, the storm ID. Peaks are plotted per event; a Timeseries storm is plotted against its time steps. The eye and table buttons open the plot and the table in their own windows.
8. Press **Import to Project**. This is the only point where files under `Event_Database` change: the staged files are moved to `<name>.mat` and `<name>_raw_files.mat` (a storm + prob_mass `.mat` import has no raw file, and an old `<name>_raw_files.mat` is removed). If a move fails, everything is put back and the error is shown.

The name can be changed after **Create Storm DB**; the files are only named at import. Closing the wizard without **Import to Project** adds nothing to the project and deletes the staging folder; nothing in `Event_Database` changes. The staging folder is also cleared when the wizard opens.

The new database is shown in the Storm DB Viewer and the project is saved. The project keeps a **record** of the database, not the wizard: its names, paths, details and a **layout** (storm types, data types, match types and storm counts, recorded while the storm data are in memory). The Run tab lists and the results storm type lists read that layout, so switching the Run tab storm database loads no storm data ([CHESS Project Class](CHESS-Project-Class#storm-database-records)). A record without a layout (an older project whose storm database file could not be read) shows a note asking to re-import the storm database instead of its lists. Every import opens a new wizard; re-importing over a name seeds nothing from the old record.

### Progress and cancel

While a CHS `.zip` is imported, a progress bar inside the wizard shows the unzip, each `.h5` file as it is converted ("Converting CHS .h5 files (2 of 4): ..."), and the writing of the raw file. **Cancel** stops the import between files; the wizard then reports "Import cancelled." The unzip goes to a temporary folder that is removed on every exit.

Building the database shows a second progress bar, "Storm Database Creation Progress" (TC regional statistics, matching surge and waves per storm type, adjusting hydrograph peaks when both Peaks and Timeseries are present, writing). **Cancel** stops the build between steps; the wizard then shows "Storm database creation cancelled." and no database is created. Any other failure shows the error dialog "Could not create the storm database: ..." with the reason, and no database is created.

### Name clashes

A yellow name is decided when you press **Import to Project**, which asks 'Storm DB "<name>" already exists. Overwrite?'. The message adds what the overwrite does:

- **A storm database of the project.** If alternatives have simulations with it: "N alternative(s) have simulations with it. Its M run file(s) will be deleted and those simulations removed."
- **Files in `Event_Database` that are not part of the project:** "Its files in Event_Database are not part of the project; they will be replaced."

**Cancel** returns to the wizard with the created database still staged, so you can change the name and import again. The existing database is untouched.

**Overwrite** replaces the database files. For a storm database of the project, the app also:

- deletes that database's run files in every alternative (config, project forcing, responses, LCS sampling seed and their `_prev` backups, for all workflows). Files that cannot be deleted are listed in a warning;
- drops those simulations from the registry, so they show no results until run again;
- replaces the project's entry in place (same position in the lists) and drops the loaded results.

A name that differs only in case counts as the same database and is overwritten. A new database never gets a numbered copy such as `<name> (2)`.

### CHS_Dependencies per project

A project's **region** is the CHS study of its storm databases (for example `CHS-NA`). Storm databases imported from a `storm` + `prob_mass` `.mat` as `Custom_Modeling` do not count.

- The first CHS storm database sets the project's `CHS_Dependencies` folder. From then on the wizard opens with the folder filled in and **Browse** locked ("CHS_Dependencies is fixed for this project. Create a new project to use a different source."). To use a different source, create a new project.
- If the stored folder has gone missing, Browse stays open and the field asks for a folder containing the project's region ("CHS_Dependencies not found. Select a folder containing region CHS-NA."). The folder used by the next CHS import replaces the stored one.
- CHS data from another region is rejected: "This project uses region CHS-NA; the selected CHS data is CHS-SA. Create a new project for another region."
- Removing the last CHS storm database ([Removing a storm database](#removing-a-storm-database)) clears the region, and Browse is unlocked again.

The full rule set is in [CHESS Project Class](CHESS-Project-Class#chs_dependencies-region-lock).

### Removing a storm database

**Storm Database Management → Remove Storm Database** asks which database to remove. What happens next depends on whether the database is tied to simulations. A database is tied to simulations if any alternative of the project has a registry row for it (any workflow).

**Tied to simulations.** A **Remove Storm Database** dialog lists the alternatives involved, one line each:

- `<pse> / <alt>  (<workflows>)`, for example `PSE1 / Alt1  (PROS-RB, LCS)`

Up to 15 lines are shown. After that the last line reads "…and N more". The dialog warns that deleting the storm DB removes these alternatives' simulation results. The buttons are:

| Button | Effect |
|---|---|
| **Cancel** | Nothing changes (same as closing the window) |
| **Delete** | Removes the database from the project, deletes its files in `Event_Database` (`<name>.mat`, `<name>_raw_files.mat`) and the run files of the listed simulations (including `_prev` backups), and drops their registry rows. The loaded results are cleared. Any file that could not be deleted (for example, one open in another program) is named in a warning |

Results from a removed database could not be shown or rerun, so in this case you cannot remove it and keep its results.

**Not tied to simulations.** The dialog asks to confirm:

- **Remove** takes the database out of the project and keeps its files.
- **Remove & Delete Files** also deletes `<name>.mat` and `<name>_raw_files.mat` from `Event_Database`. It is offered only when those files exist.
- **Cancel** does nothing.

In both cases removing is refused while a run is in progress. If the last CHS storm database is removed, the project's region is cleared ([CHS_Dependencies per project](#chs_dependencies-per-project)). The project is then saved.

## Storm DB Viewer tab

The Storm DB Viewer plots any storm database of the active project with the library plotting class ([[Visualization]]). It opens on the storm database of the active alternative's newest simulation (`default_db`), else the first one.

![Storm DB Viewer: water level against Hm0 for every extratropical storm, with the storm table below](images/gui/06_storm_db_viewer.png)

| Control | Content |
|---|---|
| Storm DB | The project's storm databases |
| Storm Type | Storm types in the database (`XC`, `TC`) |
| Data Type | `Peaks` and/or `Timeseries` |
| Match Type | `Default`, plus `WLP` / `WHP` when built |
| Field To Plot | Water Level, Wave Height (Hm0) or Peak Period |
| X Field (Peaks) / Storm ID (Timeseries) | The second dropdown changes with the data type |

| Data type | Plot | Table |
|---|---|---|
| Peaks | Storm data space: Field To Plot against X Field (`storm_data_space_plot`). Default: water level against Hm0 | Storm ID and the peak of each field |
| Timeseries | Event hydrograph of one storm, the database values with the raw CHS signal (`event_hydrograph_plot`) | Event duration (hours) and the field |

Raw TC water levels are bias-corrected the same way as the imported database.

A storm database built with an older CHESS version has no database details (`db_info`). The tab then shows "This storm database was built with an older CHESS version and must be re-imported." once per session and plots nothing.

## Tides (NOAA predictions)

**Project Management → Add Project Element → Tides** opens the **NOAA Tide Predictions** window, which downloads one year of hourly NOAA tidal predictions (`chess.NOAA.create_tide_file`, [[NOAA CO-OPS Water Levels]]). Use it when you want random tides added to the storm water levels.

![NOAA tidal prediction window: Filter by (State / territory, NY - New York), station, vertical datum, one-year date range, output file and Get Data](images/gui/07_tides.png)

1. **Filter by and Station.** The list of NOAA harmonic (`R`) prediction stations is downloaded when the window opens (this needs an internet connection), shown as `<state> - <name> (<id>)`, sorted by state then name. Stations outside US states and territories are listed last as `Other - <name> (<id>)`. Subordinate stations are not offered. **Filter by** narrows the list: **All stations**, or **State / territory**, whose second dropdown lists each state or territory with its station count (for example `NY - New York (61 stations)`) and **Other (outside US states)** last. A counter shows how many stations are listed (for example `61 of 1260 stations`).
2. **Vertical Datum.** The datums NOAA lists for the selected station, with their values in meters. `MSL` is preselected when available; switching stations keeps the datum when the new station has it.
3. **Start Date.** Defaults to 1 January of the current year. The end date is set for you to one year minus one day later (UTC).
4. **Output File.** Defaults to `<station>_<datum>_<start year>.csv`. A name you type is kept.
5. Press **Get Data**. The bar shows the download progress. A failed request is shown in a message box with NOAA's text.

The file is saved in `<project>\Tides\`. If it already exists, the window asks before overwriting. On success the window closes, the file is added to the project and it appears in the Run tab's **Tide File** list.

The app does not check that the tide datum matches the storm data datum; pick the datum that does.

## CHESS Run tab

The Run tab sets up a run for the **active alternative**. It is empty until the project has an alternative and a storm database.

![CHESS Run tab: storm DB, storm type, tide file, depth limitation and sea level change; workflow dropdown and its inputs; response and data type check boxes; Run Simulation button and status bar](images/gui/08_run_tab.png)

### 1. Define Project Forcing

| Control | Content | `config` field |
|---|---|---|
| Storm DB | The project's storm databases. On a new alternative, the storm database of its newest simulation (`default_db`) | `storm_db` |
| Storm Type | Storm types in the database (from its record's layout, no storm data loaded); `CC` is added first when it holds both `XC` and `TC` | `storm_sampling` |
| Tide File | `None` or one of the project's tide files | `tide_file`; `apply_random_tides = 1` unless `None` |
| Apply Depth Limitation | Check box | `apply_depth_limitation` |
| Sea Level Change | Number | `swl_slr` |

Changing the storm database rebuilds the data types and responses and may load a saved simulation ([Saved simulations](#saved-simulations)).

### 2. Define CHESS Workflow

| Dropdown item | `workflow` | Inputs table rows | Page |
|---|---|---|---|
| CHESS: PROS-RB | 1 | Forcing rows, PROS inputs | [[CHESS PROS]] |
| CHESS: Deterministic | 2 | Forcing rows only | [[CHESS DET]] |
| CHESS: LCS | 3 | Forcing rows, life-cycle (`mcs_*`) inputs and, for a Rubble Mound PSE with Timeseries checked, damage progression (`csr_*`) inputs (see below) | [[CHESS LCS]] |
| CHESS: PROS-FB | 4 | Forcing rows, PROS inputs except `pros_compute_forcing_HC` (PROS-FB always computes forcing hazard curves) | [[CHESS PROS]] |

**Forcing rows**, shown first for every PSE type and workflow: **Storm duration** (`storm_duration`) and, right after it, **Storm Duration From The SWL Hydrograph For Timeseries Storms** (`compute_storm_duration`, check box, default off). The second is a forcing setting, not a response: with it checked, each Timeseries storm gets one duration from its SWL hydrograph. Only the rubble mound Dn50 number of waves uses it today; levee and floodwall runs accept it with no effect ([[Rubblemound Stability ANN]]).

The table also lists response parameters (template rows that extend a response, such as `compute_damaging_depth_Ks`) while their response is checked. Only the **Value** column can be edited. Rows, descriptions, units and defaults come from the PSE template; each field is described in [[config_reference]].

**LCS damage progression rows.** The `csr_*` rows appear only for a Rubble Mound PSE with **Timeseries** checked under Data Types To Process, since the damage progression analysis (DPA) runs only for those runs:

- **Call CHESS: CSR-DPA** (`csr_call_dpa`, default off) is always shown. The DPA runs only when it is checked.
- **Structure Repair** (`csr_apply_structure_repair`), **Apply Cutoff Correction** (`csr_apply_cutoff_correction`) and **Cutoff Elevation Delta** (`csr_cutoff_offset`) are shown only while `csr_call_dpa` is checked. Checking or clearing it redraws the table.

- **Dn50 From Legacy Empirical Equations** (`dn50_use_legacy_model`, check box, default off) is shown for a Rubble Mound PSE only while a Dn50 response (seaside or leeside) is checked. Checked, the run uses the Melby seaside and Van Gent leeside equations instead of the ANN ([[Rubblemound Stability ANN]]).
- **Submerged Crest Correction For The Legacy Dn50 Equations** (`dn50_legacy_submerged_correction`, check box, default off) is shown only while the legacy row is also checked. Checking or clearing the legacy row redraws the table.

Hidden rows keep their values and are still saved in the run's configuration.

**Switches as check boxes.** Rows whose template description marks them as 0/1 switches (`(0/1)` or `(0 - Off / 1 - On)`), currently `compute_storm_duration`, `csr_call_dpa`, `csr_apply_cutoff_correction`, `dn50_use_legacy_model` and `dn50_legacy_submerged_correction`, show a check box in the Value column. The configuration stores them as `0`/`1`.

**Structure Repair validation.** `csr_apply_structure_repair` accepts only `0` (None), `1` (Above SLS), `2` (Above ULS) or `3` (Above SLS Or ULS). Any other entry reverts to the previous value and shows an **Inputs: Invalid Value** warning.

Values entered for one workflow are kept when you switch to another, and every run saves the inputs of all workflows in its configuration.

### 3. Define Project Responses & Data Types To Compute

- **PSE Responses.** The response switches of the PSE template ("Compute ..." rows), so only responses valid for the structure type are listed ([[PSE Hydraulic Responses]]). The overtopping volume response is listed only when the storm database has Timeseries; it is computed for the Timeseries data type only, so a run's Peaks datasets get no volume ([[EurOtop Overtopping Discharge Volume Q vol]]).
- **Data Types To Process.** **Peaks** (expand it for `Default` and, when the database has them, `WLP` and `WHP`) and **Timeseries**. Any checked Peaks dataset turns `use_peaks` on.

### 4. Run Simulation

**Run Simulation** is enabled when at least one response and one data type are checked (for LCS, the inputs table must also hold the life-cycle inputs) and, for a multi-line stage 2, when its stage 1 has a matching run. The status bar next to it reports the state of the run:

| Status | Meaning |
|---|---|
| No saved simulation for `<alt> / <workflow> / <db>`. | Nothing has been run for this alternative, workflow and storm database |
| Saved simulation loaded (`<db>_<workflow>`, run `<date>`). | The loaded results match the current inputs |
| Run tab inputs changed since the loaded results (`<field>`). Press Run to update. | An input differs from the loaded run; the first differing field is named |
| PSE geometry differs from the loaded results (`<field>`). Press Run to update. | The PSE was edited after the run (both messages can be combined) |
| Current simulation already exists. Load declined. | You chose **Keep current inputs** ([Saved simulations](#saved-simulations)) |
| Coldstart / Hotstart lines | How the last run obtained its forcing ([Running](#running)) |
| Project exported to ... | Result of **Export Project** ([Export and import](#export-and-import)) |
| Run `<pse>`/`<stage 1>` with `<workflow>`, `<data types>`, `<storm type>` first. | Multi-line stage 2 without a matching stage 1 run; shown instead of any other status ([Multi-line transects](#running-stage-1-and-stage-2)) |

The status updates as you edit the Run tab or the PSE.

### Saved simulations

A saved simulation is identified by **alternative + workflow + Run tab storm database**: its run folder holds `<db>_<workflow>_config_file.mat` and `<db>_<workflow>_project_responses.mat` ([Project files on disk](#project-files-on-disk)).

When you switch alternative (tree or dropdowns), workflow or Run tab storm database, the app looks for a saved simulation of the new combination:

- **None:** your current inputs stay, and the status says so.
- **Same inputs:** it is loaded without asking.
- **Different inputs:** a **Saved Simulation Found** dialog asks "A simulation for `<alt / workflow / db>` already exists. Load it?".
  - **Load** restores the saved Run tab inputs and loads the results.
  - **Keep current inputs** (or closing the dialog) keeps your inputs and leaves the Results Viewer empty until you switch to another combination, choose **Load existing** in the run dialog, or run.

When you move to another alternative, the Run tab keeps your current inputs, mapped to the new PSE's template: responses and data types the previous state did not have start at their template defaults.

Switching alternative sets the Run tab storm database as before: the storm database of the alternative's newest simulation (an alternative without simulations keeps the current one). The workflow stays as it is on the dropdown. So an alternative whose runs use another workflow shows "No saved simulation for ..." until you pick that workflow, or click its simulation node in the tree, which loads it directly ([Project Tree](#project-tree)).

### Running

Pressing **Run Simulation**:

1. **Leftover backups.** If a previous run never finished (for example MATLAB was closed), its backups are put back first.
2. **Input check.** The run inputs are checked against the library rules (`chess.Config.validate`: the inputs of the workflow and of the structure, and combined checks such as the tide file existing when random tides are on and the crest being above the toe). If any is missing or invalid the run stops with one error message that lists every problem ("The run inputs have N problem(s)"), before any question and before anything is changed ([Input validation](config_reference#input-validation)).
3. **Offshore elevation check.** Every run needs an offshore elevation: the storm database's study grid value, else the PSE's `offshore_elevation`. If neither is available, the run stops with an error before anything is changed.
4. **Existing simulation.** If this combination already has results, the **Existing Simulation** dialog opens. It says when the saved run was made and what a hotstart would do ([[Hotstart Levels]]):

   ![Existing Simulation dialog: "Hotstart rebuilds the forcing because 'swl_slr' changed." with Hotstart, Coldstart, Load existing and Cancel](images/gui/11_existing_simulation.png)

   | Button | Effect |
   |---|---|
   | **Hotstart** | Reuses what has not changed. Hidden when a hotstart is not possible (a change that needs new sampling, a missing cache, a saved run without a complete forcing ("the saved run has no complete forcing"), or a change in the storm database's region or uncertainties) |
   | **Coldstart** | Recomputes everything |
   | **Load existing** | Shows the saved results without running |
   | **Cancel** | Does nothing |

5. **LCS convergence.** For an LCS coldstart, the app checks whether `mcs_nLC` is enough for convergence. If not, the **LCS Convergence Check** dialog lists what each storm type needs and offers **Set mcs_nLC to `<n>` and run** (also writes it into the inputs table), **Run anyway** or **Cancel** ([[CHESS LCS]]).
6. **Backup.** The run's config, project forcing and LCS sampling seed files are backed up (`*_prev.mat`) before they are touched.
7. **Progress.** A progress bar over the CHESS window follows the steps of the library's single forcing build (`chess.Model.build_forcing`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)): "Loading Project Forcing" (a complete cached forcing is reused), creating replicates (PROS), formatting storms (Deterministic) or creating life cycles (LCS); applying uncertainty (none for Deterministic); adjusting project forcing; "Saving Project Forcing"; then computing project responses. The bar never moves back.
8. **Result.**
   - **Success.** The backups are deleted, the simulation's registry row is added or replaced and the project saved, the results load into the **Results Viewer** (the app stays on the CHESS Run tab). The status bar says how the forcing was obtained: "Coldstart: forcing regenerated.", "Hotstart (full): reused cached forcing.", "Hotstart: forcing rebuilt (`<field>`)." or, for LCS, "Hotstart: same life cycles, forcing rebuilt (`<field>`)."
   - **Failure.** See [Run failures](#run-failures).

![Run tab after the run: the status bar reads "Coldstart: forcing regenerated."](images/gui/09_run_done.png)

While a run is in progress, the progress bar blocks the CHESS window (other MATLAB windows stay usable) and **Rename** is refused.

### Run failures

A run has two phases, split at the moment its results are saved (the responses file is written and the `_prev` backups are deleted).

- **Error before the results are saved** (forcing, uncertainty, adjustments, responses): the run failed. The previous run's files are restored and "CHESS run failed: ..." is shown; anything that could not be restored is listed in the same message. A confirmed multi-line stage 2 deletion does not happen ([Re-running stage 1](#re-running-stage-1)).
- **Error after the results are saved** (adding the registry row, saving the project, refreshing the tree): this is **not** a failed run. Nothing is restored, and:
  - a confirmed stage 2 deletion still happens (it is the first step after the results are saved);
  - the project save is retried once and the tree is refreshed if possible;
  - the results are shown as after a success (Results Viewer, status bar);
  - one warning says "The results were saved, but updating the project failed: ..." ("Stage 1 results ..." for a multi-line stage 1), plus "The project is not saved: save it before closing." when the retry failed too. Stage 2 files that could not be deleted are listed in the same warning.

The app finds results by file name (alternative + storm database + workflow: `<db>_<workflow>_config_file.mat` and `<db>_<workflow>_project_responses.mat`, [Saved simulations](#saved-simulations)), not through the project file, so saved results load even when the project save failed. The registry row of such a run lives in memory only; the next import sync adds it back from disk ([Simulation registry and sync](#simulation-registry-and-sync)).

## Results Viewer tab

The Results Viewer plots the loaded run with the library plotting classes ([[Visualization]] covers each plot in detail). Results are loaded for the active alternative, the Run tab workflow and the Run tab storm database ([Saved simulations](#saved-simulations)). The project object that tracks which results belong to which alternative (the simulation registry) is described in [[CHESS Project Class]]. Deterministic results load the run's project forcing too: the DET responses file does not repeat the forcing histories ([[CHESS DET]]).

![Results Viewer: R2% hazard curve against annual exceedance frequency with best estimate, 84% and 100% confidence levels, and the hazard curve table](images/gui/10_results_hazard_curve.png)

### Plot types

The **Plot Type** list holds only the plots that apply to the loaded run:

| Plot type | Workflows | Data types | Also needs | Library method |
|---|---|---|---|---|
| Hazard Curve | PROS-RB, PROS-FB | Peaks, Timeseries | | `hc_plot` |
| Hazard Curve: RB vs Frequency-Based | PROS-RB | Peaks, Timeseries | Forcing hazard curves saved (`pros_compute_forcing_HC = 1`) | `frequency_based_comparison_plot` |
| Response vs Forcing | Deterministic | Peaks, Timeseries | | `response_vs_forcing_plot` |
| Response Table | all | Peaks, Timeseries | | `response_table` (own window) |
| Peaks vs Timeseries | Deterministic | Peaks | Timeseries results too | `peaks_vs_timeseries_plot` |
| Storm Event Viewer | all | Peaks, Timeseries | | `storm_event_viewer` (two panels, controls in the figure) |
| Annual Response Distribution | LCS | Peaks, Timeseries | | `annual_response_distribution` |
| Event Sampling Distribution | LCS | Peaks, Timeseries | | `event_sampling_distribution` |
| Sampling Scheme Dashboard | LCS | Peaks, Timeseries | | `sampling_scheme_dashboard` (multi-panel) |
| Damaging Instances Distribution | LCS | Peaks, Timeseries | Armor damage results | `plot_mound_damaging_instances_distribution` |
| PSE Submergence Distribution | LCS | Timeseries | | `plot_pse_submergance_distribution` |
| Final Damage State | LCS | Timeseries | Armor damage results | `plot_mound_final_damage_state` |
| Slope Armor Damage | LCS | Timeseries | Armor damage results, rubble mound | `slope_armor_damage_plot` |
| Mound Damage Dashboard | LCS | Timeseries | Armor damage results, rubble mound | `mound_damage_dashboard` (multi-panel) |

### Controls

<!-- screenshot: Results Viewer controls with an LCS plot type -->

Pick the **Plot Type** first; the dropdowns below it follow: **Data Type** → **Match Type** → **Storm Type** → **Field To Plot** → the last dropdown. A changed dropdown refreshes the ones after it and keeps their values when still valid. The last two dropdowns are relabelled per plot type:

| Plot type | Field To Plot | Last dropdown |
|---|---|---|
| Hazard Curve | The fitted curves (responses, and the forcing curves `SWL`, `Tp`, `Hm0_offshore`, `Hm0_toe` when computed) | **Add Events:** `Off`, `Run Sample`, `Storm Values` for curves built in the PROS-RB step (in a PROS-FB run: the four forcing curves). CC and responses computed by PROS-FB: `Off` only, disabled |
| Hazard Curve: RB vs Frequency-Based | The responses of the loaded hazard curves that have a frequency-based curve (fitted by PROS-RB and computed for Peaks: not `Q_vol` or `Q_vol_wave_ot`). `CC` entries are offered when they hold the combined forcing curves | – |
| Response vs Forcing | **Y Axis:** forcing (SWL, Hm0_offshore, Hm0_toe, Tp, h, Rc) and responses | **X Axis:** same list. Colour: [Plot options](#plot-options) |
| Response Table | (columns are picked in its window) | – (selectors are in the table window, see [Storm Event Viewer and Response Table](#storm-event-viewer-and-response-table)) |
| Peaks vs Timeseries | Forcing and responses | – |
| Storm Event Viewer | Responses of the saved run for the structure type (including saved `S_*` damage series) | – (selectors are in the figure) |
| Annual Response Distribution | LCS responses and damage series | **Normalize:** `percent`, `count` |
| Slope Armor Damage | `Smax`, `LSmax` and the damage series | **Life Cycle:** `All` or one (damage series only) |
| Event Sampling Distribution | – | **Life Cycle:** `All` or one |
| Damaging Instances Distribution, Mound Damage Dashboard | Damage series (`S_seaside_*`, `S_leeside_*`) | – |
| Final Damage State | `S_seaside_no_repairs`, `S_leeside_no_repairs` | – |
| PSE Submergence Distribution | **Normalize:** `percent`, `count` | **X Scale:** `Linear`, `Log` |
| Sampling Scheme Dashboard | – | – |

The **Add Events** overlays (Run Sample: the fitted sample, every replicate except z = 0; Storm Values: one deterministic value per storm, the z = 0 replicate of the run; not available for CC or for responses computed by PROS-FB) are described under `hc_plot` in [[Visualization]].

The Storm Event Viewer and Response Table list the storm types present in the saved results (`CC` is not offered for PROS), and damage plots list only storm types whose results hold armor damage. When no storm type has data for the plot, the storm type shows `-` and the axes read "No storm type with data for this plot". A plot the library cannot draw for the selection shows "Plot not available for this selection" and the library message. Overtopping volumes (`Q_vol`, `Q_vol_wave_ot`) are offered only when the Data Type is Timeseries: with Peaks they are left out of Field To Plot and of the Response vs Forcing X Axis, since Peaks runs do not compute them.

### Hazard Curve: RB vs Frequency-Based

This plot type compares the response-based (RB) hazard curve of the run with the frequency-based (FB) curve of the same response ([[Visualization]], [[CHESS PROS]]).

- **When it appears.** Only for a loaded PROS-RB run whose hazard curves hold the four forcing curves (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`), that is, a run made with `pros_compute_forcing_HC = 1`. Otherwise the plot type is not in the list. PROS-FB results do not offer it.
- **Plot.** The RB best estimate and confidence levels (solid and dashed) with the FB best estimate and confidence levels as dotted lines. When no response of the selected storm type has an FB curve, the axes read "No response with a frequency-based curve for this storm type".
- **Table.** AEP/AEF, the RB best estimate and confidence limits, then the FB best estimate and confidence limits ([Results table](#results-table)).
- **Cost.** The FB curve of a response is a Monte Carlo of 10,000 draws. It is computed once per response when first selected, with a "Frequency-Based Curve" busy dialog, and kept until the results are reloaded, so selecting the same response again, or changing the table or plot options, does not recompute it. Only the selected response is computed.

### Results table

The table under the plot holds the plotted values for these plot types (it is empty for the others):

| Plot type | Columns |
|---|---|
| Hazard Curve | `AEP` or `AEF [1/yr]`, then `BE` (best estimate) and one column per confidence level |
| Hazard Curve: RB vs Frequency-Based | `AEP` or `AEF [1/yr]`, then the RB columns (`RB BE`, `RB CL<n>` per confidence level), then the FB columns (`FB BE`, `FB CL<n>`). One row per AEP/AEF of either curve; a curve with no value at a row shows NaN |
| Response vs Forcing | Storm ID, X axis field, Y axis field, colour field (Timeseries: storm maxima) |
| Peaks vs Timeseries | Storm ID, Peaks value, Timeseries value (storms in both) |
| Annual Response Distribution | Sim Year, then one column per bin |

### Multi-panel plots

Storm Event Viewer, Sampling Scheme Dashboard and Mound Damage Dashboard have several panels. Selecting one, or changing a dropdown while one is selected, opens (or refreshes) a pop-out figure, "CHESS Results", which is reused.

The plot is also drawn in the tab when the plot area is large enough (Storm Event Viewer 560 × 420 px; dashboards 1000 × 600 px). Otherwise the tab shows a grey note: "Multi-panel plot / Shown in the pop-out window / Enlarge the CHESS window to show it here". Resizing the window redraws the tab only when the plot starts or stops fitting.

The **Response Table** opens in its own table window, centred on the CHESS window, which replaces the previous one.

### Storm Event Viewer and Response Table

Both plot each workflow's own saved results (no recompute with forced settings), and their selectors are inside the figure instead of the main window's dropdowns:

| Workflow | In-figure controls |
|---|---|
| DET | Storm ID, **Swap to peaks view** |
| PROS-RB | Storm ID, z-score slider (snaps to the replicates; shows z and replicate number), **Swap to peaks view** |
| LCS | Life cycle, year (`All` or one year; one year colours each storm, `All` shows all years with storm start and end lines), **Swap to peaks view** |
| PROS-FB | Storm ID, AEF/AEP (from the run's hazard curve table), CL overlay (`All` or one) |

The peaks view shows the per-storm maxima as markers; each data tip carries the Storm ID, and the Storm ID dropdown is greyed out while it is on. For Great Lakes runs, right-click the plot to remove the mean lake level. The selection is stored by the GUI and shared by the Results tab and the pop-out: changing a control in either redraws both, and the selection survives redraws such as field changes. The pop-out keeps the query and field it was drawn with, whatever the tab shows. Details: [[Visualization]].

*Screenshot note: the Results Viewer images that show the Storm Event Viewer or the Response Table (and any mention of a Storm ID dropdown in the main window for them) predate Step 30 and are outdated.*

### Plot options

<!-- screenshot: Plot Options dialog for Annual Response Distribution -->

Right-click the results plot and choose **Plot Options...** to set library plot arguments that have no dropdown. Options are kept per plot type for the session only.

| Plot type | Options |
|---|---|
| Response vs Forcing | **Color By** (default `Hm0_toe` when present) |
| Annual Response Distribution | **Bin Edges**, **Colorbar Limits**, **Grid**, **Log Colorbar** |
| PSE Submergence Distribution | **Colorbar Limits**, **Log Colorbar** |
| Mound Damage Dashboard | **Bin Edges**, **Colorbar Limits** |

Other plot types report that they have no plot options.

- **Bin Edges** (blank = automatic): increasing numbers, as `0 0.5 1 2`, `0, 0.5, 1`, `[0 1 2]` or `start:step:end` such as `0:0.5:5`.
- **Colorbar Limits** (blank = automatic): `min max` with min < max.

**OK** (or **Enter**) applies the options and redraws, **Reset To Defaults** clears them for the plot type, **Cancel** (or **Esc**, or closing the window) keeps the old ones. Invalid entries are refused with a message.

## Pop-out buttons

The PSE Viewer, Storm DB Viewer and Results Viewer tabs each have a **table** button and a **plot** button.

| Button | Effect |
|---|---|
| Table | Opens a copy of the tab's table in a new window |
| Plot | Redraws the tab's plot with the same library method in a new MATLAB figure. The PSE pop-out adds the offshore slope/elevation text box, with the elevation from the Run tab's storm database (study grid value) or else the PSE value. For a multi-line stage 2 the text box is the offshore end of stage 1's saved run (none without that run). Multi-panel results plots use the "CHESS Results" figure |

With nothing to plot, the app says "There is nothing to plot on this tab yet."

## Removing project elements

**Project Management → Remove Project Element**:

| Item | Dialog | Effect |
|---|---|---|
| **PSE** | Pick the PSE, then confirm: 'Remove PSE "X" and delete its folder (all alternatives and run results)?' | Removed from the project with all its alternatives; its folder `PSE\<pse>` is deleted |
| **Alternative** | Pick the PSE, then the alternative, then confirm: 'Remove alternative "A" of PSE "X" and delete its folder (all run results)?' | Removed from the PSE; its folder `PSE\<pse>\<alt>` is deleted |
| **Tides** | Pick the tide file | Removed from the project's tide file list. The file stays on disk |

- **Multi-line stage 1.** Removing the `_stage_1` alternative of a multi-line PSE removes the **whole multi-line PSE**: every alternative, its run results and its folder `PSE\<pse>`. The confirmation says so ('"A" is the first stage of multi-line PSE "X": its second stages use its results. Removing it deletes the WHOLE multi-line PSE "X" (all its alternatives and run results, files included). Remove PSE "X"?'). Removing a `_stage_2` alternative removes only that alternative.
- **Last alternative.** Removing a PSE's last alternative removes the PSE too. The confirmation says so ('"A" is the last alternative of PSE "X", so the PSE is removed too. ...') and the whole PSE folder is deleted.
- **Deletion first.** The folder is deleted before the project changes. If it cannot be deleted (for example, a file inside is open in another program), an error says why and nothing is removed. If the folder was moved aside but not fully deleted, the item is removed and the app names the leftover folder so you can delete it by hand.
- **During a run.** Removing is refused while a run is in progress.

After a removal the loaded results are cleared, the selection is refreshed and the project is saved. Because the folders are deleted, a new PSE or alternative given the name of a removed one starts without saved runs.

Storm databases are removed from the other menu ([Removing a storm database](#removing-a-storm-database)).

### Removing simulations

A **simulation** is everything one storm database and one workflow left in an alternative's folder: every `<db>_<workflow>_*` run file in `PSE\<pse>\<alt>\<PROS|DET|LCS>\` (config, project forcing, project responses, the LCS sampling seed, and all their `_prev` backups). File names are matched exactly, ignoring case, so `DB1_2` is never taken for `DB1`. The dialogs list the simulations of the project's registry ([Simulation registry and sync](#simulation-registry-and-sync)), including those of a storm database no longer in the project. These are the nodes under each alternative in the [Project Tree](#project-tree).

**Project Management → Remove Alternative Simulation** opens the **Remove Alternative Simulation** dialog for the active PSE:

1. **Alternative:** a dropdown of the PSE's alternatives, starting on the active one.
2. A list of that alternative's simulations (`<storm DB> | <workflow>`). Ctrl+click selects several.
3. **Delete** (enabled once a simulation is selected) or **Cancel**. Cancel is the default.

The alternative's **Remove simulations...** right-click menu opens the same dialog on that alternative; a simulation's **Remove simulation...** asks 'Delete simulation "<label>" of alternative "<alt>" (PSE <pse>) with all its run files?' (Delete / Cancel, Cancel default).

What happens:

- **During a run.** Removing is refused while a run is in progress.
- **Files.** All run files of each selected simulation are deleted, the responses file first, so a partial delete never leaves something that looks like a saved simulation.
- **Registry.** Each simulation's registry row is dropped once its responses file is gone. The alternative's default storm database becomes that of its newest remaining simulation; with none left, the Results tab is empty and the next run starts cold.
- **Refresh.** The loaded results are cleared, the active selection stays, the tabs and tree are refreshed and the project is saved.
- **Undeletable files.** Files that could not be deleted (for example, one open in another program) are listed in a warning ('Deleted, but these files could not be deleted ...'); close the file and remove the simulation again.
- **Multi-line transects.** Deleting a simulation of a `_stage_1` alternative also deletes the simulations of its `_stage_2` alternatives with the same storm database and workflow, because they use its results. A warning lists them first ('"A" is the first stage of a multi-line transect. These second-stage simulations use its results and are deleted too: ...', Delete / Cancel). Deleting a stage 2 simulation affects nothing else.

## Simulation registry and sync

The project keeps an index of its simulations, the **simulation registry**: one row per alternative, storm database and workflow with a saved responses file ([CHESS Project Class](CHESS-Project-Class#simulation-registry)). The Project Tree, the Run tab defaults, the multi-line stage 2 lookups and the remove dialogs read the registry instead of scanning folders or loading run configs. Every use checks that the row's responses file still exists.

**Default storm database.** When you select an alternative, the Run tab and the Storm DB Viewer start on the storm database of its newest simulation.

**Import sync.** Importing a project (project file or `.zip`) compares the registry with the files on disk, then saves the project:

- simulations found on disk without a row are added (script runs, which never touch the project file, and copied results);
- rows whose files are gone are dropped;
- rows whose responses file has a new date are reloaded from their config.

The status bar reports the counts, for example "Simulations synced from disk: 2 added, 0 refreshed, 1 dropped.", plus storm database records converted and config files that could not be read; it says nothing when nothing changed. An older project without a registry gets one at its first import, and its storm databases are converted to records with their layout (one storm database load each).

**Rebuild simulations from disk.** Right-click the project node. The registry of the active project is rebuilt from every simulation on disk, ignoring the existing rows. An info message reports the rows added, refreshed and dropped (and any skipped because their config file could not be read). Not available during a run. Use it after copying or deleting run files by hand while the project is open: a run file rewritten outside CHESS while the project is open is not noticed until the next import or rebuild.

**Missing files while the project is open.** When a simulation's responses file has disappeared, its row is dropped, only that alternative is re-synced, the project is saved and the status bar says "Results no longer on disk, removed from the project: `<pse>/<alt>` `<db> | <workflow>`."

**Multi-line stage 1 changed outside CHESS.** When a sync or a missing file shows that a stage 1 simulation was removed or rewritten outside CHESS (rewritten: a new `forcing_stamp` or a changed stage 1 geometry), and stage 2 alternatives have simulations of the same storm database + workflow, a **Multi-Line Stage 1 Results** dialog lists them:

- removed: "Stage 1 results for `<db> | <WF>` (`<pse>/<stage 1>`) were removed outside CHESS. These stage 2 results depend on them: ..."
- changed: "Stage 1 results for `<db> | <WF>` (`<pse>/<stage 1>`) changed outside CHESS; these stage 2 results are stale: ..."

| Button | Effect |
|---|---|
| **Delete** | The listed stage 2 simulations are deleted (files and rows), those alternatives are re-synced and the project is saved |
| **Keep** (default) | Files and rows stay. The simulations are **stale**: the tree marks them `[stale]`, the Run tab reports their inputs as changed (or "Run ... first" when stage 1 has no run), and their results can still be viewed. The next stage 1 run offers them for deletion again ([Re-running stage 1](#re-running-stage-1)) |

## One session per project

A project can be open in only one CHESS session at a time. While a project is active, the app holds an operating-system lock on the file `<project>\.chess_lock`, which records the user name and the time it was opened.

- **Opening a project that is in use** (import, or switching to it with the Project dropdown or the tree) shows a modal **Project In Use** notice, "Project `<name>` is open in another CHESS session (`<user>`, `<time>`).", with a single **OK** button. After OK the app goes back to the previous project, PSE and alternative (or no project); the locked project is not opened.
- **Released** when you switch to another project, when the app window closes, and when the window is deleted. A project rename releases it for the folder move and takes it again.
- **After a crash** the operating system releases the lock when MATLAB ends, so nothing has to be cleaned up. A `.chess_lock` file left on disk is harmless: only a held lock blocks.
- **Export** leaves `.chess_lock` out of the archive.

## Renaming

Right-click a project, PSE or alternative of the **active project** in the Project Tree and choose **Rename...**. The dialog opens with the current name.

The new name must:

- not be empty, and have no spaces and none of `\ / : * ? " < > |` (or control characters);
- not end with a dot;
- not be a Windows reserved name (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, also with an extension such as `CON.txt`);
- differ from the current name;
- for an alternative of a multi-line PSE, keep its `_stage_1` or `_stage_2` ending ('A multi-line stage 1 alternative name must end with "_stage_1".');
- be unique among its siblings (the other loaded projects, the other PSEs of the project, or the other alternatives of the PSE), ignoring case. A case-only change (`breakwater` → `Breakwater`) is allowed;
- not clash with a folder or file of that name already on disk next to the item ('A folder named "X" already exists on disk (folder ...)'), except for a case-only change.

Problems show in red under the field as you type, and **Rename** stays disabled until the name is valid.

What a rename changes:

- The item's folder is moved in one step. If it cannot be moved (for example, a file inside is open in another program), nothing changes and the app says so. An alternative that has never been run has no folder yet.
- Saved run configs under the folder are rewritten to the new name and paths. Saved simulations still load, and Run still offers them. If some files cannot be rewritten, the rename still completes and the app lists them.
- For a project, the project file is renamed to `CHESS_project_<new name>.mat`.
- For a multi-line stage 1, the saved run configs of its stage 2 alternatives are rewritten to the new stage 1 name, so their results stay current.
- The active selection stays where it was, under the new name.

Rename is not available while a run is in progress. The steps behind it are in [CHESS Project Class](CHESS-Project-Class#rename).

## Export and import

### Export

**Project Management → Import/Export Project → Export Project** asks for a file name (default `CHESS_project_<name>_archive.zip`), saves the project and writes the archive:

- The archive always holds the project folder as `<project>/...`, without the session lock file `.chess_lock`. The project folder itself is not changed.
- When the project has a CHS region and a valid `CHS_Dependencies` folder, the archive also holds `<project>/CHS_Dependencies/` with only the CHS_Dependencies files CHESS reads for that region: the study grid (and, for CHS-LA, the savepoint node map) in `Grid_Files/<region>`, the bias and uncertainty files in `Bias_and_Uncertainty/<region>`, the TC files in `Probability_Masses/<region>` when the region has them, plus the shared coastal reference location and storm recurrence rate files in `Probability_Masses`.

The Run tab status bar reports the result:

| Status | Case |
|---|---|
| Project exported to ... with CHS_Dependencies (region `<region>` files). | Region subset added |
| Project exported to ... with its CHS_Dependencies folder (region `<region>`). | The project already uses a bundled copy inside its folder |
| Project exported to ... without CHS_Dependencies: the project has no CHS region. | No CHS storm database |
| Project exported to ... without CHS_Dependencies: no valid `<region>` folder found at "...". | The stored folder is missing or incomplete |

### Import

**Project Management → Import/Export Project → Import Project** accepts:

- **A project file** (`CHESS_project_<name>.mat`). It must be inside a folder named after the project. If the folder has moved since it was saved, the stored paths are updated to the new place. If the folder holds a `CHS_Dependencies` subfolder, the project uses it.
- **An exported `.zip`.** It must hold exactly one top-level folder `<name>/` with `<name>/CHESS_project_<name>.mat`. The app asks for a folder to extract into (it must not already contain `<name>`), extracts the archive and imports the project file from there.

A project with the same name as a loaded project is refused, and so is a project open in another CHESS session ([One session per project](#one-session-per-project)). The registry is synced with the files on disk ([Simulation registry and sync](#simulation-registry-and-sync)). The imported project becomes the active one and is saved in its new place.

## Project files on disk

```
<path>\<project>\
├── CHESS_project_<project>.mat      the saved project
├── .chess_lock                      session lock (One session per project)
├── Event_Database\                  <db>.mat, <db>_raw_files.mat
├── Tides\                           NOAA tide prediction files
├── CHS_Dependencies\                only in an imported project archive
└── PSE\<pse>\<alt>\<PROS|DET|LCS>\  run files, created by the first run:
    ├── <db>_<workflow>_config_file.mat
    ├── <db>_<workflow>_project_forcing.mat
    ├── <db>_<workflow>_project_responses.mat
    ├── <db>_LCS_sampling_seed.mat         LCS only
    └── *_prev.mat                          backups of the previous run
```

All the run files of one storm database and workflow make up one simulation, shown in the Project Tree and removed together ([Removing simulations](#removing-simulations)). Every `.mat` here, the project file included, is saved `-v7.3` (HDF5; [File format](Model-Outputs#file-format--v73)).

`<workflow>` is `PROS-RB`, `DET`, `LCS` or `PROS-FB`. Because every run file starts with the storm database name, runs with different storm databases never share a file. The full layout, and the folder and file names for each workflow, are in [CHESS Project Class](CHESS-Project-Class#hierarchy-and-on-disk-layout) and [[Model Outputs]].

The app saves the project file after creating or importing a project, adding or removing PSEs, alternatives, tide files and storm databases, editing PSE values, runs, renames and exports.

## Dialogs and progress

- **Placement.** Dialogs and sub-windows (wizards, confirmations, the tides window) open centred on the window they belong to and are kept on that window's monitor. Dialogs raised by a wizard centre on the wizard.
- **Keys.** In the app's message, choice, confirmation, pick-from-list and rename dialogs, the last button is the default (bold): **Enter** presses it (when it is enabled), and **Esc** or the window's close button cancels. The Plot Options and Storm Database Details dialogs work the same way: **OK** is bold, **Enter** presses it while it is enabled, and **Esc** cancels.
- **Progress.** The storm database import shows its progress inside the import wizard ([Progress and cancel](#progress-and-cancel)), and a run shows its progress over the CHESS window ([Running](#running)). For script users, the library converter takes the same hook: `chess.CoastalHazardSystem.convert_zip(chs_zip, h5_names, print_progress, progress_fcn)` (which unzips to a temporary folder and converts each file with `chess.CoastalHazardSystem.convert_h5`) calls the optional `progress_fcn(jj, n, file_name)` before each file; without it, progress is printed to the command window. `chess.CoastalHazardSystem.build_storm_database(CHS_Data, options)` takes an optional `options.progress_fcn(fraction, message)` that the wizard uses for the second bar.

## Notes

Behaviour found in the code that may surprise users:

- The main window is titled "MATLAB App".
- The Constants table's gravity row is the library value (9.80665 m/s²) shown in the units of the project (m/s² for SI, ft/s² for Imperial) ([Constants](#constants)).
