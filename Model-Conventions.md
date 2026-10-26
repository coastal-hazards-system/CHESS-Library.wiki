# Model Conventions

Rules that apply across the whole library. Most "unexpected" results trace back to one of these.

## Elevations and datums

- **Elevations are signed**, positive up, in the project datum: crest, toe, wall bottom, berm crest. A toe 1 m below datum zero is entered as `-1.0`, never as a depth of `1.0`. The code applies no `abs()`.
- **Depths are derived**: toe depth `h = SWL − toe_elevation`, freeboard `Rc = crest_elevation − SWL`. `h < 0` is a dry toe; `Rc < 0` is a submerged crest.
- **Floodwall toe.** Without a toe berm (the current case: berms are hidden for levees, floodwalls and rubble mounds), the floodwall toe is `wall_bottom_elevation`. Wall height is `hw = crest_elevation − wall_bottom_elevation`.
- **Offshore elevation** (`offshore_elevation`) is the bed elevation offshore of the structure, positive up, in the CHS study datum. It comes from the CHS study grid point nearest the savepoint (stored in the storm database) or, when the database has none, from the PSE file. Every run stops early without one (`check_offshore_elevation.m`). It is used by [[Damaging Depth]] and shown on the PSE transect plot.
- **Datum consistency.** Storm water levels, tide predictions, sea level rise and structure elevations must all be in the same datum; CHESS adds them directly.

## Slopes

Input slopes are **cot(α)** (horizontal / vertical): `seaside_slope`, `leeside_slope`, `offshore_slope`, `berm_seaward_slope`. The equations use `tan(α) = 1/cot(α)`.

## Units

| Quantity | Unit |
|---|---|
| Lengths, elevations, wave heights | m |
| Wave periods | s |
| `storm_duration` | **hours** (the storm database duration column is in days, converted where needed) |
| Overtopping rate `q` | m³/s per m of crest |
| Overtopping volume `Q_vol` | m³ per m of crest |
| Pressures (Goda) | Pa (computed internally in ft and lb, as in the CEM tables) |
| Nappe force | N/m |
| Nappe angles | degrees |

## Forcing adjustments (step 5)

Applied by `adjust_project_forcing.m` in this order, after uncertainty:

1. **Random tide** (`apply_random_tides`): each storm gets a random start hour in the hourly tide record, and the tide is added to its SWL. Peaks and Timeseries of the same storm get the same start hour.
2. **Sea level rise** (`swl_slr`): added to every SWL.
3. **Depth limitation** (`apply_depth_limitation`): at the toe depth `h`, `Hm0` is capped at `Hm0_DL = 0.1·L·tanh(k·h)` (linear dispersion at `Tp`).
4. **Dry toe**: where `h < 0`, `Hm0 = 0` in every workflow, whatever the depth limitation switch.

## Storms without waves

A storm has no waves either because its toe is dry (rule 4 above) or because the database itself records `Hm0 = 0`. Database storms with `Hm0 = 0` are excluded from forcing uncertainty and stay at 0.

In both cases the storm is **kept**:

- **Wave-driven responses** (run-up, overtopping, pressures, armor stability, nappe) are **NaN**. The exception is wave transmission: `Kt = 0` and `Hm0t = 0`.
- **Surge-only responses are still computed**: for example `DamDepthElev = SWL`.
- Floodwall P2, P3 and Pu are NaN wherever P1 is NaN; nappe outputs are NaN wherever `q` is NaN.

## Forcing uncertainty

- SWL and Hm0 get absolute (`_u_a`) and relative (`_u_r`) uncertainty from the storm database's `db_info` (from `CHS_Dependencies` or entered manually). Tp gets a relative uncertainty derived from Hm0's: `√(1 + Hm0_u_r) − 1`.
- **Great Lakes (CHS-GLM, CHS-GLH):** the mean lake level (176.45 m, from `mean_lake_level.m`) is removed before SWL uncertainty is applied and restored afterwards, so the uncertainty applies to the **surge**, not to the total water level. This holds in `apply_uncertainty.m` and in the PROS-FB Monte Carlo. The same level is removed before PROS fits the SWL, `R2p_SWL` and `DamDepthElev` hazard curves ([[CHESS PROS]]).
- **DET** applies no uncertainty: it uses the forcing as recorded.

## Storm types and probabilities

- **XC** (extratropical): equally likely historical storms; the annual rate is `Nstm_XC / Nyrs_XC`.
- **TC** (tropical): synthetic storms with discrete storm weights (`prob_mass.TC_Freq`) from `CHS_Dependencies`.
- **CC**: both. Without `CHS_Dependencies` for the region, only XC runs.
