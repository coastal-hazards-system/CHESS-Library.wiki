# GUI Quick Start

This page goes from an empty app to a hazard curve in eight steps. The screenshots come from the CHS-NA test savepoint that ships with the library (`StormSim_Library/GUI/test_CHS-NA_data.zip`, extratropical Peaks) and a sample rubble mound breakwater.

The GUI runs the same library functions as `StormSim_Usage_Example.m` and writes the same output folders ([[Model Outputs]]). For requirements and CHS downloads, see [[Getting Started]].

## 1. Open the app

In MATLAB, open `StormSim_Library/GUI/StormSim_UI_canvas.mlapp` and press **Run**. The app adds the library to the MATLAB path.

![StormSim app at startup: Project Tree, Project Navigation and Constants on the left; PSE Viewer, Storm DB Viewer, StormSim Run and Results Viewer tabs on the right](images/gui/01_startup.png)

The window has two parts:

- **Left panel.** The **Project Tree** (project → PSE → alternative), the **Project Navigation** dropdowns, which follow the tree, and the **Constants** table (water density, gravity, and the offshore elevation once a storm database is loaded).
- **Tabs.** **PSE Viewer**, **Storm DB Viewer**, **StormSim Run** and **Results Viewer**.

The two menus do everything else:

| Menu | Items |
|---|---|
| **Project Management** | Create New Project · Import/Export Project · Add Project Element (PSE: Levee, Rubble Mound, Floodwall, Low Crested Breakwater; Alternative; Tides) · Remove Project Element |
| **Storm Database Management** | Add Storm Database (Import CHS Study (HDF5)) · Remove Storm Database |

## 2. Create a project

**Project Management → Create New Project.**

![Project Creation Wizard with project name, path, unit system, vertical datum and four confidence-level boxes](images/gui/02_project_wizard.png)

| Field | What to enter |
|---|---|
| Project Name | Becomes the project folder name. |
| Project Path | The folder the project is created in. |
| Unit System | `SI` or `Imperial`. |
| Vertical Datum | A label for plots and tables, e.g. `NAVD88`. |
| Project CLs (%) | Up to four confidence levels for hazard curves (e.g. `100 0 84 0` gives the 84% and 100% curves). Leave unused boxes at 0. |

The green lights turn on when a field is valid. Press **Create Project**. To share a project, use **Import/Export Project**: it reads or writes a project `.mat` or an exported `.zip`.

## 3. Add a PSE

**Project Management → Add Project Element → PSE →** pick the structure type. The wizard opens with the library template for that type.

![Rubble Mound Creation Wizard: transect preview at the top; Alternative Name, PSE Name and Create PSE; the geometry and property table below](images/gui/03_pse_wizard.png)

1. Enter a **PSE Name** (the structure or transect) and an **Alternative Name** (a design option, e.g. `Existing`).
2. Edit the **Value** column. The transect preview redraws after each edit. Elevations are signed and slopes are cot(α) ([[Model Conventions]]); each field is described in [[config_reference]].
3. Press **Create PSE**.

Add more design options with **Add Project Element → Alternative**. To compare designs, run each alternative separately.

Select an alternative in the Project Tree to see it in the **PSE Viewer** tab. The values can still be edited there.

![PSE Viewer tab: rubble mound transect with crest at +3 m and toe at -3.5 m, and the property table below](images/gui/04_pse_viewer.png)

The two buttons between the plot and the table open the table and the figure in their own windows.

## 4. Import a storm database

**Storm Database Management → Add Storm Database → Import CHS Study (HDF5).**

![CHS Storm Database Import Wizard: CHS zip and dependency folders, storm DB name, study preview table, plot controls and a scatter of storm water levels](images/gui/05_storm_db_wizard.png)

1. **CHS Zip Folder:** the CHS download (`.zip` of Peaks and/or Timeseries `.h5` files for the ADCIRC and wave savepoints). It also accepts a converted `CHS_Data` `.mat`, or a storm + prob_mass `.mat` (the wizard then asks for the region, savepoint and uncertainties). The globe button opens the CHS website.
2. **CHS Study Dependencies Folder:** the `CHS_Dependencies` folder. It supplies the bias and uncertainty values, the probability masses for tropical storms, and the savepoint's offshore elevation.
3. Optional: **Create WHP / WLP Storm DB** (wave height or water level priority peaks; these need Timeseries).
4. Enter a **Storm DB Name** and, if needed, a vertical offset to the project datum.
5. Press **Create Storm DB**. **Preview Study Details** shows the study, datum and savepoint, and **Plot Controls** let you browse the storms.
6. Press **Import to Project**.

The **Storm DB Viewer** tab shows any field of the database against another, and a table of the storms.

![Storm DB Viewer: water level against Hm0 for every extratropical storm, with the storm table below](images/gui/06_storm_db_viewer.png)

## 5. Tides (optional)

**Project Management → Add Project Element → Tides** downloads one year of NOAA tide predictions for a station. Use it when you want random tides added to the storm water levels.

![NOAA tidal prediction window: station, vertical datum, start date, output file and Get Data](images/gui/07_tides.png)

Pick the station and datum and a start date. The end date is set for you (one year). Then press **Get Data**. The file is saved in the project's `Tides` folder, and you choose it as the **Tide File** on the Run tab.

## 6. Set up the run

Select the alternative in the Project Tree, then open the **StormSim Run** tab.

![StormSim Run tab: storm DB, storm type, tide file, depth limitation and sea level change; workflow dropdown and its inputs; response and data type check boxes; Run Simulation button and status bar](images/gui/08_run_tab.png)

1. **Define Project Forcing:** the storm database, the storm type (XC, TC or CC), the tide file, **Apply Depth Limitation** and **Sea Level Change**.
2. **Define StormSim Workflow:** **PROS-RB**, **Deterministic**, **LCS** or **PROS-FB** ([[StormSim PROS]], [[StormSim DET]], [[StormSim LCS]]). The table below lists that workflow's own inputs (storm duration, AEP or AEF, life cycles, and so on).
3. **Define Project Responses & Data Types:** tick the responses to compute. Only those valid for the PSE type are listed ([[PSE Hydraulic Responses]]). Also tick the data types: Peaks (expand it for the WLP/WHP datasets, when the database has them) and/or Timeseries.
4. The status bar says whether a saved simulation exists for this alternative, workflow and storm database.

## 7. Run

Press **Run Simulation**. A progress bar follows the library steps. When the run finishes, the status bar reports how it ran, and the results load into the Results Viewer.

![Run tab after the run: the status bar reads "Coldstart: forcing regenerated."](images/gui/09_run_done.png)

If a simulation already exists for the same alternative, workflow and storm database, the app asks what to do:

![Existing Simulation dialog: "Hotstart rebuilds the forcing because 'swl_slr' changed." with Hotstart, Coldstart, Load existing and Cancel](images/gui/11_existing_simulation.png)

| Button | Effect |
|---|---|
| **Hotstart** | Reuses what has not changed. The message says what is reused and why ([[Hotstart Levels]]). Hidden when a hotstart is not possible. |
| **Coldstart** | Recomputes everything. |
| **Load existing** | Shows the saved results without running. |
| **Cancel** | Does nothing. |

When you switch to an alternative that has saved results, the app loads them. If your current inputs differ from the saved ones, it first asks **Load** or **Keep current inputs**.

## 8. Results

The **Results Viewer** tab plots the loaded run.

![Results Viewer: R2% hazard curve against annual exceedance frequency with best estimate, 84% and 100% confidence levels, and the hazard curve table](images/gui/10_results_hazard_curve.png)

Pick the **Plot Type**, then the storm type, data type, match type and **Field To Plot** (any computed response or forcing). Which plot types are offered depends on the workflow:

| Workflow | Plot types |
|---|---|
| PROS-RB, PROS-FB | Hazard Curve, Storm Event Viewer |
| Deterministic | Response vs Forcing, Response Table, Peaks vs Timeseries, Storm Event Viewer |
| LCS | Annual Response Distribution, Event Sampling Distribution, PSE Submergence Distribution, Sampling Scheme Dashboard, Storm Event Viewer; with armor damage: Slope Armor Damage, Damaging Instances Distribution, Final Damage State, Mound Damage Dashboard |

The two buttons under the plot open the table and the figure in their own windows.

The results are also saved on disk under `<project>/PSE/<PSE>/<alternative>/<workflow>/` ([[Model Outputs]]), so the library and the visualization classes can read them.
