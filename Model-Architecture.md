# Model Architecture

CHESS turns a population of coastal storms into the probabilistic response of one coastal structure transect, a **Protective System Element (PSE)**. The exception is a **multi-line transect**: two structures in line, where the second (stage 2) is forced by the waves transmitted over the first (stage 1) instead of by the storm database ([Multi-line transects](Model-Conventions#multi-line-transects)). Every run follows the same four steps. The library script (`CHESS_Usage_Example.m`) and the GUI call the same functions; only the input screens differ.

## The four building blocks

| Block | What it is | Where it comes from |
|---|---|---|
| **Configuration (`config`)** | Project details, the PSE, the workflow and every switch | A PSE input file: `CHESS_*_inputs.xlsx` or `PSE_Templates/*.csv`. See [[Model Inputs]] and [[config_reference]] |
| **PSE (`structure`)** | The 1-D cross-section: structure type, crest, toe, slopes, armor | The geometry rows of the input file (`create_structure_geometry.m`) |
| **Storm database (`storm`, `prob_mass`, `db_info`)** | Every storm at the savepoint (water level and waves, Peaks and/or Timeseries), TC storm weights, bias and uncertainty | CHS savepoint files, or a prepared `.mat`. See [[Model Inputs]] |
| **Uncertainty** | Forcing uncertainty (SWL, Hm0) and response uncertainty (q, R2%, Dn50, P1) | `CHS_Dependencies` (by region) or manual values, and `primary_responses_epistemic_uncertainties.txt` |

## Pipeline

```
 PSE input file ──► 1. SETUP                call_input_parser.m
                        │                  read_chess_input → finalize_structure_config → finalize_config
                        │                  call_environment_setup.m (output paths, hotstart level)
                        ▼
 CHS .zip/.h5/.mat ─► 2. STORM DATABASE      call_chs_data_formater.m
                        │                  convert + quality check → <db>.mat (storm, prob_mass, db_info)
                        ▼
                     3. BOUNDARY CONDITIONS  call_chess_boundary_conditions.m
                        │   step 0  cache    complete cached project forcing (forcing_stamp) → loaded, done
                        │   step 1  build    build_boundary_conditions.m
                        │                    PROS: 21/445 replicates (z = 0 in the middle)   LCS: life cycles   DET: every storm once
                        │   tide set-up      tide start hours shared across datasets
                        │   per dataset (data type × match type × storm type):
                        │     step 2  uncertainty  boundary_conditions_uncertainty.m (PROS only)
                        │     step 3  adjust       boundary_conditions_adjust.m
                        │                          sea level rise, random tides; Hm0_toe = depth limited Hm0_offshore (dry toe: 0)
                        │   step 4  save     forcing_stamp + the only project_forcing save (-v7.3)
                        ▼
                     4. RESPONSES            call_project_response.m
                                           PROS: chess_pros → hazard curves (PST / JPM)
                                           LCS:  chess_csr  → life-cycle reliability, damage
                                           DET:  chess_det  → response per storm
                        ▼
                     Results + plots       <db>_<wflow>_project_responses.mat, CHESSPlots
```

| Step | Main function | Output | Details |
|---|---|---|---|
| 1. Setup | `call_input_parser.m` | `config`, `structure` | [[config_reference]], [[Hotstart Levels]] |
| 2. Storm database | `call_chs_data_formater.m` | `storm`, `prob_mass`, `db_info` | [[Model Inputs]] |
| 3. Boundary conditions | `call_chess_boundary_conditions.m` | `project_forcing` (built, perturbed, adjusted) | [Boundary conditions](#boundary-conditions-step-3) below |
| 4. Responses | `call_project_response.m` | `Resp` | [[PSE Hydraulic Responses]] |

### Boundary conditions (step 3)

```matlab
[project_forcing, config] = call_chess_boundary_conditions(config, storm, prob_mass, structure, progress_fcn)
```

One entry point builds the project forcing (the boundary conditions of the structure). Build, uncertainty and adjustments are three self-contained sub-functions, each with its own workflow switch, so one can change without touching the others.

| Step | Function | What it does |
|---|---|---|
| 0. Cache | `call_chess_boundary_conditions.m` | A cached `project_forcing.mat` is reused only when the config carries `forcing_stamp` (a `full` hotstart, [[Hotstart Levels]]) and the file covers the request. It is loaded and returned: no rebuild, no save. LCS reads the sampling mode of the cached life cycles back from the sampling seed file. Any other cached forcing file is deleted |
| 1. Build | `build_boundary_conditions.m` | The whole request, per workflow. PROS (RB/FB): `chess_pros_formater.m` (replicates per storm). DET: `chess_det_formater.m` (storms as recorded). LCS: `chess_lcs.m` (samples the life cycles; writes the sampling seed file). Multi-line stage 2: `apply_stage1_transmission.m`. PROS and DET check that Peaks and Timeseries hold the same storm IDs in the same order |
| Tide set-up | `load_reference_tide_indices.m`, `draw_tide_indices.m` | Tide start hours shared by every dataset of a storm type are drawn once, before the dataset loop (multi-line stage 2: none) |
| 2. Uncertainty | `boundary_conditions_uncertainty.m` | PROS: discrete normal z-scores (XC 20, TC 444) applied by `apply_uncertainty.m`. LCS: none yet; the step is a placeholder hook that returns the life cycles untouched (there is no LCS uncertainty scheme). DET and multi-line stage 2: none |
| 3. Adjust | `boundary_conditions_adjust.m` | `adjust_project_forcing.m`: random tides, sea level rise, depth limitation → `Hm0_toe`. Multi-line stage 2: none |
| 4. Save | `call_chess_boundary_conditions.m` | Sets `config.forcing_stamp`, saves `project_forcing` once (`-v7.3`) and appends the config to the run's config file |

Steps 2 and 3 run inside one loop over the datasets (data type × match type × storm type). `project_forcing.mat` is written once per run, at step 4, so a forcing file on disk is always complete. LCS life cycles stay in memory from step 1 to the end; the sampling seed file still backs a `reuse_sampling` hotstart.

**Progress.** The optional `progress_fcn(step, message)` is called with the step number (0-4) and a message; without it the messages go to the command window. The GUI maps the steps to its progress bar.

Callers must keep both outputs: the responses step reads the config fields added here (`forcing_stamp`, tide start hours, `lcs_effective_sampling_rate`).

**Multi-line stage 2.** Step 1 loads stage 1's saved, adjusted forcing and replaces the wave heights with the waves transmitted over stage 1 (`apply_stage1_transmission.m`: `Hm0_offshore` = stage 1 `Hm0_toe` × Kt, then `Hm0_toe` depth limited at the stage 2 toe). Steps 2 and 3 do nothing, because stage 1's uncertainty, tides and sea level rise are already in that forcing ([[Model Conventions]]).

The storm database, the run config and the complete project forcing are saved, so a rerun of the same case can skip what did not change ([[Hotstart Levels]]). File locations are on [[Model Outputs]].

## What each workflow does with the forcing

| `workflow` | Name | Forcing (step 3) | Responses (step 4) | Answers |
|---|---|---|---|---|
| 1 | [[CHESS PROS]] | Every storm, with uncertainty replicates | Response per replicate → hazard curve with confidence limits | What response has a 1% annual chance of being exceeded? |
| 4 | PROS-FB | As PROS | Forcing hazard curves → responses from them | Same, for responses built from forcing hazard curves |
| 3 | [[CHESS LCS]] | Monte Carlo life cycles of Poisson-sampled storms | Response per storm per life cycle → reliability, damage progression | How does the structure perform over a 50-year life? |
| 2 | [[CHESS DET]] | Every storm once, as recorded | Response per storm, no statistics | What does each storm do to this structure? |

## Code map

| Folder | Holds |
|---|---|
| `Setup/` | Input reading, config rules, output paths, hotstart, storm database info |
| `CHS/` | CHS HDF5 conversion, storm preparation and quality checks |
| `Forcing_Generation/` | Boundary conditions (`call_chess_boundary_conditions.m` and its three steps), per-workflow formatters, LCS sampling, tides, adjustments |
| `Uncertainty/` | Forcing uncertainty |
| `Structure_Reponses/` | Response equations, PROS, LCS-CSR and DET drivers |
| `Extreme_Value_Analysis/` | PST (XC) and JPM (TC) hazard curve engines |
| `Visualization/` | Plot classes (`CHESSPlots` → `pros_methods`, `lcs_methods`, `det_methods`) |
| `PSE_Templates/` | One input template per structure type |
| `GUI/` | The CHESS app |
