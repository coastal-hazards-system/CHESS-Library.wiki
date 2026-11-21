# Model Inputs

A CHESS run needs a **PSE input file**, a **storm database source** and, optionally, a **tide file** and the **CHS_Dependencies** folder. Field-by-field details are in [[config_reference]].

## 1. PSE input file

One file describes the project, the PSE (structure transect) and the run settings. There is one template per structure type:

| Structure type | `struc_type` | Library template | Excel template |
|---|---|---|---|
| Levee | 1 | `PSE_Templates/levee_pse.csv` | `CHESS_levee_inputs.xlsx` |
| Floodwall | 2 | `PSE_Templates/floodwall_pse.csv` | `CHESS_floodwall_inputs.xlsx` |
| Rubble mound | 3 | `PSE_Templates/rubble_mound_pse.csv` | `CHESS_rubble_mound_inputs.xlsx` |

The rubble mound template has a required `nearshore_slope` row (cot α of the seabed in front of the toe, template value 50) next to `offshore_slope`. The `offshore_slope` row is labelled with its uses: the damaging depth (all structures) and, for the floodwall, the Goda breaking height. The inputs of every run are checked up front ([Input validation](config_reference#input-validation)).

- **Format.** `.csv` or `.xlsx`. The `.csv` files need no Excel; the GUI reads them first and falls back to the `.xlsx` copy.
- **`.xlsx` and `.csv` templates agree.** The three `.csv` templates and the six `.xlsx` copies (`*_pse.xlsx`, `CHESS_*_inputs.xlsx`) hold the same rows: `compute_storm_duration` ("CHESS Project Forcing Data" section, right after `storm_duration`) is in all of them, the `workflow` description lists all four workflows (`2 - CHESS: DET` included), and the removed `compute_dn50_submerged` / `csr_compute_S_submerged` rows are gone. The low-crested breakwater type (formerly 4) was removed; its templates are no longer used.
- **Layout.** `read_chess_input.m` finds every section by its **"Model Variable Symbol"** header, in any column and any order, and reads each section to the next title. Only the symbol and the value matter; do not rename symbols.
- **Hidden fields.** A few advanced fields (e.g. the LCS sampling switches) are not in the templates. Add their row with the symbol and value to use them; otherwise defaults apply.
- **Elevations are signed**, in the project datum. Enter a toe below datum zero as a negative elevation, not as a positive depth ([[Model Conventions]]).

The file is read into `config` and `structure` by `call_input_parser.m`. Structure rules (berms hidden, floodwall toe) and run rules (response restrictions per structure type, defaults, output files) are applied by `finalize_structure_config.m` and `finalize_config.m`.

## 2. Storm database

The storm database `<db>.mat` holds `storm` (every storm, by storm type, data type and dataset), `prob_mass` (TC storm weights and intensity bins) and `db_info` (bias, uncertainty, offshore elevation, build date). It is built once per project and shared by every PSE and alternative ([[Model Outputs]]).

### Sources (`chs_zip` in the input file)

| Source | What it contains | Notes |
|---|---|---|
| **CHS `.zip` or `.h5` files** | Savepoint files downloaded from the [Coastal Hazards System](https://chs.erdc.dren.mil) | Converted by `convert_chs_zip.m` (it unzips the `.zip` into a temporary folder that is always removed and converts each file with `chs_h5_converter.m` through its local function `convert_h5_files`). The `.zip` is read without unzipping until the build |
| **`CHS_Data` `.mat`** | Already converted CHS files | Skips the HDF5 conversion |
| **`storm` + `prob_mass` `.mat`** | A prepared storm database (e.g. custom modelling) | No CHS file checks; the request must be in the provided data |

For a storm `.mat` (`storm_data` input), the library (`call_input_parser.m`) and the GUI storm database wizard read the savepoint and region from the file name with one shared rule (`storm_mat_name_parts.m`). The name, without folders and extension, is split at `_`: the savepoint ID is the first part that is exactly `SP` followed by digits (e.g. `SP05572`), and the region is the first part that starts with `CHS-`. A name without such a part gives no value; the library then uses savepoint ID 1 and region `Custom_Modeling`, and the wizard leaves the savepoint blank and presets `Custom_Modeling`.

**Storm `.mat` validation.** Both the library and the wizard check the file before it is used (`storm_validation.m`, `prob_mass_validation.m`):

- `storm` keeps only the supported fields, by exact name: storm types `XC`, `TC`; data types `Peaks`, `Timeseries` (plus `Nyrs_XC`, `Nstm_XC` and `removed_storms` for XC; `removed_storms` for TC); match types `Default`, `WLP`, `WHP` for Peaks and `Default` for Timeseries. Other fields are dropped, then the shapes are checked (N x 2 cell datasets, Peaks rows 1 x 5, Timeseries M x 6).
- `prob_mass` (TC only) needs `TC_SRR` (exactly 1 x 4), `TC_Freq` (N x 1, N = the TC storms); `TotalFreq` is optional and always set to `sum(TC_Freq)`. `Param` is optional; when present it must have one row per `TC_Freq` value. `smpl1`, `smpl2` and `smpl3` (the storm IDs of the low, mid and high intensity bins) must be column vectors of TC storm IDs; a missing bin is added as an empty column. An empty bin whose `TC_SRR` rate is above zero gives a warning, because the sampler moves that share to the other bins; all three bins empty is an error.

### CHS file rules

Checked by file name before anything is unzipped or converted (`chs_storm_file_names.m`, `chs_study_identity.m` (in `CHS/IO_Validation/private/`), `chs_storm_file_slots.m`):

- Only `.h5` files with a `Peaks` or `Timeseries` data type token are read. Other files (HC, AEP, AEF) are ignored.
- One CHS study: one region, one simulation, one post type, one water level (ADCIRC) savepoint and one wave savepoint.
- Each **storm type × data type** slot is empty or holds exactly one water level file and one wave file (e.g. `XC Peaks` = ADCIRC + SWAN).
- The run's request must be covered: `CC` needs TC and XC; `use_timeseries` needs Timeseries for every requested storm type; WLP/WHP need both Peaks and Timeseries.

File names follow `<region>_<storm type>_<simulation>_<post type>_SP<id>_<model>_<data type>.h5`, for example `CHS-NA_XH_SimB_Post0_SP05572_ADCIRC01_Peaks.h5`. The storm flag is `XC` or `XH` for extratropical and `TC` or `TS` for tropical files; the model is the second-to-last token (a water level file is one whose model starts with `ADCIRC`) and a storm file is a `.h5` file whose data type is `Peaks` or `Timeseries`. The one rule that reads these names is `chs_file_name_parts.m` (`CHS/IO_Validation/`), shared by the parser, the converter, the quality check and the storm database wizard.

### Datasets

| Dataset | Meaning |
|---|---|
| Peaks `Default` | The peak SWL and the peak wave conditions of each storm, as in the CHS Peaks files |
| Peaks `WLP` | Water Level Priority: wave conditions taken at the time of the peak water level (needs Timeseries) |
| Peaks `WHP` | Wave Height Priority: water level taken at the time of the peak wave height (needs Timeseries) |
| Timeseries `Default` | The full hourly hydrograph of each storm |

Each Peaks storm is one row, `[SWL Hm0 Tp wDir peak date]`; each Timeseries storm is a matrix with the columns `[SWL Hm0 Tp wDir date dt]`. The database holds no storm duration: every run attaches `storm_duration` when the forcing is built ([[config_reference]]). The library and the GUI wizard build the database with the same code (`build_storm_database.m`).

**Storm quality rules (CHS input).** The build screens each storm type and removes bad storms from the database only (never from a project forcing):

- Storm IDs are sorted numerically (`9` before `10`) in every dataset. At the end of the build every dataset of a storm type must hold the same IDs in the same order (and, for TC, `prob_mass.Param` column 1 and `TC_Freq` must match), else the build stops with `build_storm_database:stormIdMismatch`.
- **Peaks:** a storm with NaN or flagged values (a 0 peak included) is removed.
- **Timeseries wave flags:** the raw wave records are filled before they are interpolated to the hourly step. Hm0 that is NaN or at most 0 (flags and exactly 0 included) becomes 0.01 m. Tp that is NaN or at most 0 becomes the nearest valid Tp of the same storm, whatever Hm0 is. A wave direction that is NaN or flagged becomes the nearest valid direction of the same storm; the direction never drops a step or removes a storm. A storm with no valid Tp is removed. Ice cover in the Great Lakes (GLM) flags Hm0, Tp and direction together, so an iced period is kept as small waves instead of opening a gap.
- **Timeseries water levels:** steps with an SWL flag or NaN are dropped. Dropped steps at the start or end of the record are trimmed; a dropped step inside the record (an interior gap) removes the storm, as does a storm with a single water level value or no common ADCIRC/wave time range.
- **WLP and WHP:** the same fill rules apply, and storms without a match are removed.

**Forcing curation (every source).** The last step of the build (`build_storm_database.m`), and the first step of a storm `.mat` import (library `call_input_parser.m` and the GUI storm database wizard), curates every dataset (Peaks, Timeseries, WLP, WHP; `curate_storm_database.m`), row by row:

- **Wave height floor:** `Hm0 ≤ 0.01 m` becomes 0.01 m, and `Tp` of those rows becomes the Wilson wind-sea period of that height, `1.1·3.3·Hm0^0.63` (about 0.2 s). The database holds no `Hm0 = 0`.
- **Water level fill values:** `SWL ≤ -100 m` becomes NaN (no forcing). The equations no longer test for it themselves.
- **Storm .mat import only:** every storm whose curated Peaks SWL is NaN is removed from every dataset of its storm type (Peaks and Timeseries) and, for TC, from the probability masses, with `TC_Freq` rescaled to `TotalFreq` (`remove_storms_without_water_level.m`). A warning lists the removed IDs; an error stops the import if a storm type keeps no storm. The removed IDs are added to `storm.<type>.removed_storms`.

A storm database built before v2.1.0 is not curated: rebuild it ([[Release v2.1.0]]).


### Storm types

| Code | Storm type | Probability model |
|---|---|---|
| `XC` | Extratropical | Record length: `Nstm_XC` storms in `Nyrs_XC` years |
| `TC` | Tropical | Discrete storm weights from `CHS_Dependencies` (needs the region's probability masses) |
| `CC` | Combined | TC and XC together |

Without the region's TC statistics in `CHS_Dependencies`, CHESS runs **XC only**; a TC or CC request stops the run with an explanation. The Great Lakes studies (`CHS-GLM`, `CHS-GLH`) and `CHS-S2G` have no TC statistics, so they are XC only.

## 3. CHS_Dependencies (regional data)

A read-only folder (`config.chs_dependencies`) with, per CHS region:

- **Probability masses** for TC sampling and hazard curves.
- **Study grid**, used for the savepoint's offshore elevation (`offshore_elevation`, the grid point nearest the savepoint).
- **Bias and uncertainty** for SWL and Hm0.

CHESS finds these files by name pattern through one registry, `chs_dependency_files.m` ([[config_reference]]); the config keeps only the folder path and the region.

These values are written into the storm database's `db_info` when it is built. Without them, bias and uncertainty are entered manually and the offshore elevation comes from the PSE file.

**GUI:** each project stores its own CHS_Dependencies folder. You pick it on the first CHS storm DB import, and after that the folder is locked to the project's region (Browse is disabled). It unlocks when the last CHS storm DB is removed. Exported projects include a copy of that region's files and use the copy once imported. See [[GUI Walkthrough]] and [[CHESS Project Class]].

## 4. Tide file (optional)

Needed only when `apply_random_tides = 1`. An **hourly** two-column `.csv` (`Date`, `Prediction` [m]) of NOAA tide predictions, at least as long as the longest storm hydrograph. Each storm gets a random tide start hour; the tide is added to its SWL.

Create one with:

```matlab
create_tide_file('8423898', 'MSL', '20260101', 'chess_tidal_file.csv');
```

- The datum must match the storm data datum, because the tide is added directly to the storm water levels.
- `create_tide_file.m` is in `External_API/NOAA_COOPS/` ([[NOAA CO-OPS Water Levels]]). It writes one year of hourly predictions from one request, for harmonic (`R`) prediction stations only; subordinate stations are not offered. NOAA's message is shown when a request fails, and a reply that misses any hour of the year stops the function with `create_tide_file:missingHours` (no file is written).
- To find stations and the datums a station accepts, use the Tides window of the app ([[GUI Walkthrough]]) or `noaa_station_catalog.m` and `noaa_station_details.m`. The datums are listed in meters.
- Tide files made by older versions hold 6-minute data and should be recreated.
- Station list: [NOAA Tides & Currents](https://tidesandcurrents.noaa.gov/stations.html?type=Water+Levels).
