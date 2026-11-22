# Visualization (CHESSPlots)

**Package:** `chess.Visualization` (`CHESS_Library/+chess/+Visualization/`, [Class Reference](Class-Reference#chessvisualization))
**Entry point:** `chess.Visualization.CHESSPlots`, a factory function that returns the plotting object for the run's workflow.

The plotting classes draw CHESS inputs and results: the PSE profile, storm database contents, hazard curves, life-cycle damage and deterministic storm-by-storm results. The GUI Results, PSE and Storm DB tabs call these same methods, so a plot made from a script looks like the plot in the app.

All example images on this page come from the code as it stands. They use the Chicago GRR storm database (CHS-GLM savepoint 2984, XC storms, IGLD85 datum) and an example rubble mound PSE (crest 179.6 m, toe 175.5 m, 2 m crest width, 1:2 slopes, 400 kg armor, roughness factor 0.4). PROS, LCS (300 life cycles × 50 years) and DET were each run on it.

## Class layout

| Name | Kind | Use |
|---|---|---|
| `chess.Visualization.CHESSPlots` | factory function | Returns the object for `config.workflow` |
| `chess.Visualization.CHESSPlotsBase` | class | Shared properties and the input-screening plots (PSE, storms, single events). Every workflow class inherits these |
| `chess.Visualization.pros_methods` | `< CHESSPlotsBase` | PROS hazard curves (`workflow = 1` or `4`) |
| `chess.Visualization.lcs_methods` | `< CHESSPlotsBase` | Life-cycle plots and dashboards (`workflow = 3`) |
| `chess.Visualization.det_methods` | `< CHESSPlotsBase` | Deterministic storm-by-storm plots (`workflow = 2`) |
| `chess.Visualization.aux_methods` | class (static only) | Data access, axes set-up, LaTeX escaping |
| `chess_colormap` | private function | `chess_colormap(target)` (in `+chess/+Visualization/private/`, an internal helper of the plot classes) applies the CHESS colormap (magenta-blue transition into jet) to a figure or axes. Used by the LCS annual distribution plots and the DET response vs forcing scatter |

`CHESSPlots` picks the class:

| `config.workflow` | Returned object |
|---|---|
| `1` (PROS), `4` (PROS-FB) | `pros_methods` |
| `2` (DET) | `det_methods` |
| `3` (LCS) | `lcs_methods` |
| anything else | error `chess:Visualization:CHESSPlots:unsupportedWorkflow` |

## Creating a plotting object

```matlab
sp = chess.Visualization.CHESSPlots(config, Resp, storm, project_forcing, dsw, structure, base_fnt, unit_system);
```

| Input | Content | Where it comes from |
|---|---|---|
| `config` | Run configuration | `<db>_<workflow>_config_file.mat` (`config`) |
| `Resp` | Project responses | `<db>_<workflow>_project_responses.mat` (`Resp`) |
| `storm` | Storm database storms | Storm DB `.mat` (`storm`) |
| `project_forcing` | Replicates (PROS), life cycles (LCS) or storms (DET) | `<db>_<workflow>_project_forcing.mat` |
| `dsw` | Storm probability masses (TC) | Storm DB `.mat` (`prob_mass`) |
| `structure` | PSE geometry and properties | `<db>_<workflow>_config_file.mat` (`structure`) |
| `base_fnt` | Base font size (titles are `base_fnt + 2`, ticks `base_fnt − 2`) | e.g. `12` |
| `unit_system` | `'SI'` or `'Imperial'`: the unit system of the plots, tables and labels (symbols from `chess.Common.chess_units`). The other inputs are SI and are shown through display copies (config and structure through `chess.Config.from_SI`, results, forcing and storm data scaled by unit kind); the SI inputs are kept for the computations (PROS-RB replicate responses, frequency-based curves). Any other value raises `chess:Visualization:CHESSPlotsBase:unknownUnitSystem` | e.g. `config.unit_system` of the run |

File locations are listed in [[Model Outputs]]. Pass `[]` for any input a plot does not use. For example, the Storm DB tab builds a `chess.Visualization.CHESSPlotsBase` with only `config` and `storm`. The model object (`chess.Model`) does not hold a plot object: build it from the saved files, as the GUI does.

Most methods also take a **dataset query**:

```matlab
ds_query = struct('storm_type', 'XC', 'data_type', 'Peaks', 'match_type', 'Default');
```

| Field | Values |
|---|---|
| `storm_type` | `'XC'`, `'TC'` or `'CC'` |
| `data_type` | `'Peaks'` or `'Timeseries'` |
| `match_type` | `'Default'`, `'WLP'` or `'WHP'` (Timeseries always reads `'Default'`) |

### Where plots are drawn

The first input of a plot method is its target:

- **Single-panel plots** take an axes (`axes`, `uiaxes`), a figure or a grid layout. An empty or deleted target opens a new 1000 × 600 `uifigure`.
- **Multi-panel plots** (`storm_event_viewer`, `mound_damage_dashboard`, `sampling_scheme_dashboard`) take a figure, a grid layout or an axes. `subplot_manager` builds the panels: a `tiledlayout` in a classic figure, a `uigridlayout` in a `uifigure`. `storm_event_viewer` takes an empty target (it then opens its own `uifigure`, because its selectors are `uifigure` controls) or a `uifigure`, `uipanel` or `uigridlayout`; a classic figure or axes is not supported.

```matlab
f  = figure('Color', 'w');
ax = axes(f);
sp.hc_plot(ax, ds_query, 'R2p', 0);
exportgraphics(f, 'hc_r2p.png', 'Resolution', 150);
```

Titles and axis labels use the LaTeX interpreter. Labels, units and log scaling for each field come from `chess.Common.response_library_headers`. That function reads them from the response registry (`chess.Common.response_registry`, [[Model Architecture]]), which is also the source of the response lists the plots accept: the per-event responses of the Storm Event Viewer and Annual Response Distribution, the forcing fields of the deterministic plots, the datum elevation fields and the armor damage fields. Unit brackets read `[unit]` with no space after the bracket (`SWL [m, IGLD85]`, `$P_1$ [Pa]`), and the three Goda P3 components are labelled `$P_3$ (Dynamic)`, `(Static)` and `(Total)`. Response dropdowns follow the registry order.

---

## Shared plots (`CHESSPlotsBase`)

Available from every workflow object.

### `pse_transect_plot`

```matlab
[ax, Geo] = sp.pse_transect_plot(ax)
```

Draws the PSE cross-section from `structure`: the bed (yellow), the structure (grey) and the toe berm when `add_toe_berm = 1`. Elevations are drawn signed, in the project datum. The box at the top left shows the offshore slope and the offshore elevation with its source (for example `Storm DB grid`), or `n/a` when none is set. Levees and rubble mounds use their seaside and leeside slopes; floodwalls are drawn as a vertical block. `Geo` is the structure `polyshape`.

![PSE transect of the example rubble mound: grey trapezoid from the 175.5 m toe to the 179.6 m crest with 1:2 slopes and a 2 m crest, yellow bed below the toe, and a box giving the offshore slope (tan 0.12, 7.13°) and offshore elevation 173.79 m from the Storm DB grid](images/visualization/base_pse_transect.png)

### `storm_data_space_plot`

```matlab
ax = sp.storm_data_space_plot(ax, ds_query, var_left, var_right)
```

Scatter of storm peaks from the storm database: `var_left` (y axis) against `var_right` (x axis), one point per storm. Both are `"SWL"`, `"Hm0"` or `"Tp"`; `Hm0` is the storm database wave height, labelled as offshore Hm0. Each storm's peak is the maximum of its record, so for Timeseries the two values can come from different hours. The title adds the PSE line only when `config.struc_id` is set.

![Storm data space: Hm0 against SWL for the 232 XC storms of savepoint 2984, one blue circle per storm, SWL from 175.7 to 177.8 m IGLD85 and Hm0 up to about 2.1 m](images/visualization/base_storm_data_space.png)

### `event_hydrograph_plot`

```matlab
ax = sp.event_hydrograph_plot(ax, ds_query, event_id, field_to_plot, chs_data)
```

One storm's hydrograph from the storm database (red, interpolated to the CHESS time step). `field_to_plot` is `"SWL"`, `"Hm0"` or `"Tp"`. `data_type` is forced to Timeseries. When `chs_data` is given (the `CHS_Data` variable of the storm database `_raw_files.mat`), the raw CHS signal is drawn in black over the same window: ADCIRC for SWL, the wave model for Hm0 and Tp. For TC storms with `tc_bias_corrected = 1`, the raw SWL is bias-corrected the same way as in the storm database build (`chess.CoastalHazardSystem.swl_bias_correction`), and the legend says so. The x axis is elapsed hours.

![Event hydrograph of XC storm 4282: SWL over about 240 hours, flat near 177.1 m and then a surge peak of 177.76 m around hour 158, with the interpolated storm signal in red over the raw CHS data in black](images/visualization/base_event_hydrograph.png)

### `storm_event_viewer`

```matlab
fig = sp.storm_event_viewer(parent, ds_query, response_to_view, sel, datum_offset, on_change)
```

Two-panel view of a workflow's **saved** results: forcing on top, one response below. Nothing is recomputed: the viewer reads the run's own `Resp`, `project_forcing` and config, so it matches the PROS, DET, LCS or PROS-FB run (it no longer forces workflow 2 or depth limitation, and the SWL is the run's adjusted SWL, with sea level rise and tides).

- **Top:** SWL, PSE crest, Hm0 offshore (dashed, legend `Hm0 (offshore)`) and at the toe after depth limitation (solid, `Hm0 (at toe)`), toe depth `h`, freeboard `Rc`, and the berm depth when there is a toe berm. Click a legend entry to hide or show its line. For a multi-line stage 2 run the saved forcing is already transmitted over stage 1; the offshore line is labelled `Hm0 (offshore, behind <stage 1>)` ([Multi-line transects](Model-Conventions#multi-line-transects)).
- **Bottom:** the requested response, or for PROS-FB the hazard curve overlay (below).
- **Controls inside the figure.** The selectors sit in a control row above the axes (the viewer opens its own `uifigure` when `parent` is empty, or builds inside a `uifigure`, `uipanel` or `uigridlayout`; classic figures are not supported). `sel` is the selection struct (`storm_id`, `peaks_view`, `lake_removed`, `z_col`, `lc`, `year`, `aef`, `cl`; missing fields get defaults from the data). `on_change` is a function handle called with the new `sel` when a control changes, so the caller can store it and redraw; without it the viewer redraws itself.

| Workflow | Controls | What is drawn |
|---|---|---|
| DET | Storm ID, **Swap to peaks view** | Timeseries view: the storm's saved `project_forcing` and `Resp` rows. Peaks view: the saved `Max` |
| PROS-RB | Storm ID, z-score slider (snaps to the discrete z of the replicates; label shows z and the replicate number), **Swap to peaks view** | The saved forcing column of the chosen replicate (default z = 0); responses recomputed from that column only with `chess.Model.compute_hydraulic_responses` (the forcing adjustments are not re-run) |
| LCS | Life cycle, year (`All` or a year with storms), **Swap to peaks view** | One year: x = storm hours, one colour per storm. `All`: one style, thin vertical lines at each storm start and end, x ticks labelled with the year. Armor damage series `S_*` only when they are in the saved results |
| PROS-FB | Storm ID, AEF (or AEP) dropdown from the run's hazard curve table, CL (`All` or one) | The storm's saved forcing, and the response axis shows the hazard curve values at the chosen AEF/AEP as horizontal lines per confidence level. No peaks view |

**Peaks view** (Timeseries data only; DET, PROS-RB and LCS): the checkbox reads "Swap to peaks view" / "Swap to timeseries view". It shows the per-storm maxima of all storms with **markers only**, and every data tip carries the Storm ID. For `Q_vol` / `Q_vol_wave_ot` the maximum is the storm total. The Storm ID dropdown is greyed out while it is on. With a Peaks dataset the viewer always shows the per-storm values this way. For LCS the markers are one per storm, grouped by simulation year and storm order within the life cycle.

**Great Lakes.** Right-click the plot and choose the mean lake level option to remove the mean lake level from SWL and the crest (`sel.lake_removed`).

`datum_offset` is subtracted from SWL and the crest only. Use it when the datum puts water levels far from zero (Great Lakes IGLD85 here), or SWL and the crest flatten the other lines. A non-zero offset is shown in the y-axis label next to the project datum, e.g. `Elevation [m, IGLD85 - 176.45]` (a negative offset shows as `+`). Pass `0` (or `[]`) for no offset.

![Storm event viewer for XC storm 4282 with datum_offset = 176: the top y axis reads Elevation [m, IGLD85 - 176]; SWL sits near 1.1 and rises to 1.75 during the surge, crest at 3.6, Hm0 raw and depth-limited, toe depth h and freeboard Rc dropping to 1.85 at the peak; bottom panel shows R2% over the storm with a 3.2 m peak on 9 February 1987](images/visualization/base_storm_event_viewer_ts.png)

With `data_type = 'Peaks'` (or the peaks view), the x axis is the storm number and the response is drawn as one marker per storm, with the Storm ID in every data tip:

![Storm event viewer in Peaks mode with datum_offset = 176 (y axis Elevation [m, IGLD85 - 176]): top panel shows the forcing peak values of all 232 storms, bottom panel shows overtopping discharge q on a log axis, one marker per storm, values between 1e-6 and 4e-3 m3/s per m](images/visualization/base_storm_event_viewer_peaks.png)

*Screenshot note: the two viewer images above show the older viewer that recomputed its data. They show neither the in-figure control row nor the saved-results data; the layout of the axes is otherwise as described.*

### Event selection helpers

The Storm Event Viewer and the Response Table share one selection struct `sel` and are fed by per-workflow methods that `pros_methods`, `det_methods` and `lcs_methods` each implement: `event_choices(ds_query)` (what the selectors offer), `refine_selection(sel, choices)` (workflow-specific defaults such as the replicate, the AEF/AEP and CL, or the life cycle and year), `event_controls(parent, row, sel, choices, emit)` (the in-figure control row), `event_series(ds_query, response_to_view, sel)` (the series of the viewer) and `event_table(ds_query, sel)` (the rows of the table). `chess.Visualization.CHESSPlotsBase` supplies `event_selection(sel, choices)` (defaults from the data) and the static `display_hazard_curves(hazard_curves, unit_system, config)` (PROS hazard curve entries in a unit system).

### `subplot_manager`

```matlab
[gl, subplot_flag] = sp.subplot_manager(parent, nRows, nCols)
```

Helper used by the multi-panel plots. With a classic figure or an axes it builds a `tiledlayout` and returns an array of axes (`subplot_flag = true`). With a `uifigure`, a grid layout or a `uiaxes` it returns a `uigridlayout` (`subplot_flag = false`), and the caller places each axes by row and column.

---

## PROS plots (`pros_methods`)

PROS `Resp` holds, per dataset and storm type, a struct array with one element per hazard curve (`var` = field name, `x_plot`/`y_plot` for drawing, `x_table`/`y_table` for tables, `CL`, `title`, `y_label`, `y_log_scale`, plus the fit counts `n_events`, `n_dropped` and `lake_offset`, and `x_grid` / `y_grid` for the response grid; the fields are listed on [[CHESS PROS]]). The forcing curves are `SWL`, `Hm0_offshore`, `Hm0_toe` and `Tp` when `pros_compute_forcing_HC = 1` ([[CHESS PROS]]).

### `hc_plot`

```matlab
ax = sp.hc_plot(ax, ds_query, field_to_plot, add_events)
```

The hazard curve of `field_to_plot`: best estimate (solid black) and up to four confidence levels from `project_CLs` (dashed). The x axis is AEF (`10^1` to `10^-3`) or AEP (`10^0` to `10^-3`) as set by `pros_use_aep`, drawn in reverse. The y axis is log when the field's `y_log_scale = 1` (e.g. `q`). A field that is not in `Resp` gives an empty axes with the "No data available" note.

![PROS hazard curve of R2% for the example rubble mound (XC Peaks, title ending in 4 of 4640 events not fitted): best estimate from 2.2 m at AEF 1 to 4.3 m at AEF 0.001, with 16 % and 84 % confidence levels spreading apart toward rare events](images/visualization/pros_hc_r2p.png)

The first title line names the workflow as `CHESS: PROS-RB | <case> | <PSE>` (or `PROS-FB`); the forcing curves of a PROS-FB run are built with the RB step and read `PROS-RB`. When values were left out of the fit (NaN, Inf or `<= 0`), the curve's title says so: `k of n events not fitted`, or `XC k/n, TC k/n not fitted` for CC curves. On Great Lakes regions (`CHS-GLM`, `CHS-GLH`), `SWL`, `R2p_SWL` and `DamDepthElev` are fitted as surge: the mean lake level (176.45 m, `chess.Common.mean_lake_level`) is removed before the fit and added back to the curve, so events below the mean lake level are not fitted ([[CHESS PROS]]).

**`add_events`** picks an overlay of green markers (`'o'`, size 5, black edge), drawn over the confidence-level curves. The legend lists the curves first, then the overlay.

| `add_events` | Overlay | Legend |
|---|---|---|
| `0` | Off | — |
| `1` | **Run Sample**: the POT sample the curve was fitted from (`Resp` `POT`, all replicates except z = 0 pooled), at its empirical AEF. XC: `rank/(n+1) · n/(Nyrs_XC · nReps)`. TC: running sum of `TC_Freq/nReps`, largest value first. Only finite values `> 0` are drawn | `Run sample (n=.., k not fitted)` |
| `2` | **Storm Values**: one deterministic value per storm, the z = 0 replicate of the run, placed on the best estimate with `get_aef`. Values outside the curve's response range are dropped and counted | `CHESS: DET (n=.., k outside curve)` |

Both overlays read the stored `POT` of the curve; nothing is recomputed. The POT of a response keeps all replicate columns (21 XC, 445 TC), including the z = 0 column that the fit excludes ([[CHESS PROS]]):

- **Run Sample** drops the z = 0 column (`chess.Common.drop_z0`) and pools the rest (20 XC, 444 TC replicates, `nReps` above).
- **Storm Values** take only the z = 0 column (`chess.Common.replicate_z0_col`): each storm's response with no forcing uncertainty, after the forcing adjustments of the run (tides, sea level rise, depth limitation per `apply_depth_limitation`). The XC forcing curves (`SWL`, `Tp`, `Hm0_offshore`, `Hm0_toe`) are fitted from the z = 0 column alone, so their single column is used for both overlays. The TC forcing curves keep the 445 columns (the z = 0 values and the replicates of the first uncertainty partition): Run Sample pools the 444 partition replicates, Storm Values take the z = 0 column.

Run Sample on TC needs `dsw` (`TC_Freq`). CC curves take no overlay (`add_events` is treated as `0`). Responses computed by PROS-FB have no stored POT sample, so no overlay applies to them. In a PROS-FB run, the curves built in its RB step (the four forcing curves) keep their sample and take both overlays.

The R2% and SWL examples below use Run Sample, which shows how the curve fits its sample. The q example uses Storm Values. Storm Values sit on the best estimate by construction, and in this example they stop near AEF 0.05 for R2% and 0.08 for q: the record's storms without uncertainty replicates do not reach the replicate tail.

![PROS hazard curve of R2% with the Run Sample overlay (legend Run sample (n=4636, 4 not fitted)): the green markers follow the best estimate down to AEF 0.1 and rise toward the 84 % curve in the tail, the largest near 4.3 m at AEF 0.002](images/visualization/pros_hc_r2p_events.png)

![PROS hazard curve of overtopping discharge q on a log y axis from 1e-6 to about 0.1 m3/s per m, title ending in 3795 of 4640 events not fitted (no overtopping), with the Storm Values overlay (legend CHESS: DET (n=42, 3 outside curve)): the markers sit on the best estimate between AEF 1 and about 0.08](images/visualization/pros_hc_q_events.png)

![PROS forcing hazard curve of SWL (y axis SWL [m, IGLD85]) fitted as surge above the 176.45 m mean lake level: best estimate from 177.2 m at AEF 1 to 177.9 m at AEF 0.001, title ending in 69 of 232 events not fitted, with the Run Sample overlay (legend Run sample (n=232, 69 not fitted)) close to the curve and slightly below it between AEF 0.3 and 0.03](images/visualization/pros_hc_swl.png)

In the GUI Results tab, the hazard curve's **Add Events** dropdown offers `Off`, `Run Sample` and `Storm Values` for curves with a run sample: curves built in a PROS-RB run, and the four forcing curves of a PROS-FB run (built in its RB step). For curves without a run sample (CC, and responses computed by PROS-FB) it is `Off` only and disabled.

### `frequency_based_comparison_plot`

```matlab
ax = sp.frequency_based_comparison_plot(ax, ds_query, response_name, fb_curve)
```

Draws the response-based (RB) hazard curve with `hc_plot` and overlays the frequency-based (FB) curve of the same response as dotted lines, one colour per confidence level, with the best estimate. The legend has an RB row and an FB row. `fb_curve` is the output of `chess.Model.Pros.frequency_based_hazard_curves`; when it is omitted the method computes it, and an empty `fb_curve` gives the RB curve with a note "Frequency-based (FB) curve not available". The y limits are widened to fit both curves. The method returns the axes and writes no files.

`model.frequency_based_hazard_curves(hazard_curves, storm_type, response_name)` (`chess.Model.Pros`, on a model made with `chess.Model.for_workflow(config, structure)`) does not refit anything. It takes the forcing hazard curves already saved in the run (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`), pairs their best estimates at equal AEP/AEF and runs the PROS-FB Monte Carlo ([[CHESS PROS]] describes the sampling) for the one requested response, with the run's own uncertainties. The draws are not seeded, so repeated calls differ slightly. It stops with `chess:Model:Pros:missingForcingCurves` when any of the four forcing curves is absent (the run needs `pros_compute_forcing_HC = 1`) and with `chess:Model:Pros:notEligible` for responses without an FB curve: those not fitted by PROS-RB for this structure type, and the overtopping volumes `Q_vol` and `Q_vol_wave_ot`.

FB assumes the water level and wave height of a given frequency happen together, so it is usually above RB, as here. The GUI offers this plot as "Hazard Curve: RB vs Frequency-Based" ([[GUI Walkthrough]]). The plot draws one response; there is no method that runs PROS-FB for every enabled response.

![RB vs FB comparison for R2%: RB best estimate and confidence levels as solid and dashed lines; FB best estimate (dotted black) from 3.1 to 4.5 m sits well above RB; FB 16 % (dotted blue, 2.4 to 3.6 m) crosses RB near AEF 0.1; FB 84 % (dotted red, 3.7 to 5.5 m) is the top curve, and the y axis extends to 5.5 m so every curve stays in view](images/visualization/pros_fb_comparison_r2p.png)

### `get_aef`

```matlab
[data_out, idx] = sp.get_aef(response_vector, benchmark_aef, benchmark_hc, dsw, resp_indx)
```

Gives each storm response an AEF. The Storm Values overlay calls it with `dsw` empty (XC rule below) for every storm type, then drops values outside the curve instead of keeping the clamped end values.

- **XC** (`dsw` empty): log(AEF) is interpolated on the hazard curve (`benchmark_hc` against `benchmark_aef`). Responses outside the curve take the end values. Non-finite and repeated curve points are dropped first.
- **TC** (`dsw` = one probability mass per storm, same size as `response_vector`): storms are sorted by response, largest first, and AEF is the running sum of their masses.

`data_out` has `aef`, `response` (sorted, largest first) and `resp_indx`; `idx` is the sort order.

---

## LCS plots (`lcs_methods`)

LCS `project_forcing` holds one array per life cycle; LCS `Resp` holds one response series per life cycle, plus `S` (damage progression, `chess.Model.LifeCycle.damage_progression`, rubble mounds only) for Timeseries runs with `csr_call_dpa = 1` ([[CHESS LCS]]). The armor damage plots need `structure.struc_type = 3` and a Timeseries run with seaside or leeside Dn50 switched on.

The example run is XC only, 300 life cycles of 50 years, full Poisson sampling.

### `slope_armor_damage_plot`

```matlab
ax = sp.slope_armor_damage_plot(ax, ds_query, field_to_plot, lc_index)
```

Cumulative armor damage `S` from `Resp.Timeseries.Default.<storm_type>.S`. `data_type` is forced to Timeseries. The armor damage fields are listed everywhere in one order: seaside without repairs, seaside with repairs, leeside without repairs, leeside with repairs.

| `field_to_plot` | Draws |
|---|---|
| `S_seaside_no_repairs`, `S_seaside_with_repairs`, `S_leeside_no_repairs`, `S_leeside_with_repairs` | One line per life cycle against the time step of the life cycle. `lc_index` picks life cycles (`[]` = all) |
| `Smax`, `LSmax` | Mean damage across life cycles against simulation year (dashed black). `lc_index` does not apply |

The method sets up the axes with `initiate_axes`, which clears them and holds them for the life-cycle lines. The x label is `Simulation Year` for `Smax`/`LSmax` and `Cumulative Storm Hours` for the `S_*` series (one value per storm time step; calm time between storms is not counted), the y label comes from `response_library_headers`, and the title is `CHESS: LCS Slope Armor Damage | <var>`; when `lc_index` is given, a second title line lists the life cycles (`Life Cycle 1, 2, ...`). A PSE that is not a rubble mound raises an error.

![Seaside damage without repairs for life cycles 1 to 10: each life cycle is a step line that jumps when a damaging storm hits, ending between 1.8 and 18.4 after 54,000 to 69,000 cumulative storm hours; x label Cumulative Storm Hours, y label Mean Cumulative Damage S-bar, title CHESS: LCS Slope Armor Damage with a second line listing life cycles 1 to 10](images/visualization/lcs_armor_damage_all.png)

![Mean seaside damage Smax against simulation year: rises from 0 to about 7 in the first 6 years, then stays between 6.7 and 7.5; dashed black line, x label Simulation Year, y label Yearly Mean Maximum Cumulative Damage (S-double-bar max), title CHESS: LCS Slope Armor Damage](images/visualization/lcs_armor_damage_smax.png)

### `plot_mound_final_damage_state`

```matlab
ax = sp.plot_mound_final_damage_state(ax, ds_query, field_to_plot)
```

Final damage of each life cycle (red) and its mean (dashed black, value in the legend). `field_to_plot` is `S_seaside_no_repairs` or `S_leeside_no_repairs`; without repairs, damage only grows, so the last value is the maximum. Life cycles with no storms keep `S = 0`. The y label is `Final Cumulative Damage` followed by the series name from `response_library_headers`. Timeseries only.

![Final seaside damage per life cycle for 300 life cycles, varying from 0.7 to 23.5, with mean S-bar final = 7.166 as a dashed line; legend S-bar final per LC and Mean S-bar final = 7.166; x label Life Cycle, y label Final Cumulative Damage S-bar no repairs (seaside)](images/visualization/lcs_final_damage_state.png)

### `plot_mound_damaging_instances_distribution`

```matlab
ax = sp.plot_mound_damaging_instances_distribution(ax, ds_query, field_to_plot)
```

For each life cycle, the share of time steps in which damage grew, split by structure state: emergent (blue bars) or submerged (red line, SWL above the crest). `field_to_plot` is any of the four `S_*` series. For the `*_with_repairs` series, damaging steps are found storm by storm, comparing with the damage at the end of the previous storm.

![Share of time steps that caused seaside damage per life cycle: blue bars up to 0.077 % for 300 life cycles; the submerged line stays at zero because the crest is never overtopped by still water](images/visualization/lcs_damaging_instances.png)

### `plot_pse_submergance_distribution`

```matlab
ax = sp.plot_pse_submergance_distribution(ax, ds_query, use_log_x, is_count, cb_log, cb_lim)
```

How long the structure is submerged (SWL above the crest) per storm, binned by simulation year. Hours under water per storm are counted, then binned with `compute_annual_distribution` and drawn with `plot_annual_distribution` (see below). `use_log_x` sets a log x axis, `is_count` shows counts instead of percentages, `cb_log` and `cb_lim` set the colour scale.

If the SWL never rises above the crest in any life cycle, there is nothing to bin: the method draws empty axes with the red message "No submergence in simulation" (`display_no_data`) instead of the heat map. This is the case for the example PSE: at its 179.6 m crest no storm submerges it (the highest SWL is 177.76 m), as the dashboard below shows.

![Submergence time distribution by simulation year: about 90 % of storms fall in the 0 to 60 hour bin each year and the rest spread over the 60 to 301 hour bins](images/visualization/lcs_submergence_distribution.png)

*For this image the example crest was lowered to 177.2 m and 100 life cycles were run, so that some storms submerge it.*

### `annual_response_distribution`

```matlab
[ax, bin_data] = sp.annual_response_distribution(ax, ds_query, field_to_plot, bin_edges, norm_type, cb_lim, grid_on, cb_log)
```

Distribution of storm peak responses by simulation year. For each storm in every life cycle, the maximum response is taken and assigned to the year the storm falls in (`compute_lcs_yearly_curve`). Each year's values are binned:

| Input | Use |
|---|---|
| `field_to_plot` | Any response computed by the run (`R2p`, `q`, `Dn50`, `p1`, ...) or an `S_*` damage series |
| `bin_edges` | Inner bin edges. `[]` makes 5 edges between the minimum and maximum (`generate_bin_guess`; log spacing for log-scale fields) |
| `norm_type` | `"percent"` (share of the year's storms) or `"count"` |
| `cb_lim` | Colour limits (`[]` = data range) |
| `grid_on` | Kept in the signature; not used by the method |
| `cb_log` | Log colour scale |

Two extra bins catch values below the first edge and above the last (`x <= ...`, `x >= ...`). Empty bins are blank. `bin_data` returns the plotted values (one row per year). A field that is all NaN gives an axes with "No finite response values to plot".

![Annual distribution of R2% for 50 simulation years: most storms fall in the 0.8 to 1.6 m bin (about 50 %), then 1.6 to 2.4 m (about 35 %), with a few percent in 3.2 to 4.0 m](images/visualization/lcs_annual_r2p.png)

![Annual distribution of seaside damage S: year 1 is mostly in the 0 to 5.87 bin (about 85 %), shifting toward higher damage bins in later years](images/visualization/lcs_annual_s.png)

The building blocks are public:

| Method | Use |
|---|---|
| `generate_bin_guess(resp_vector, n_bins, use_log)` | Evenly spaced (or log-spaced) edges from the global minimum to maximum. A constant response is padded so there are always two edges |
| `compute_annual_distribution(stm_data, resp_vector, nYears, x_scale_log, is_count, bin_edges)` | Bins the yearly values and returns `bin_data` and the plotted edges |
| `plot_annual_distribution(ax, bin_data, bin_edges, use_log_x, is_count, cb_log, cb_lim)` | Draws the `pcolor` grid with the `chess_colormap` colours and the colourbar |

### `event_sampling_distribution`

```matlab
ax = sp.event_sampling_distribution(ax, ds_query, lc_index)
```

Share of sampled storms by type over all life cycles, or over the life cycles in `lc_index`. The bars are in the order XC, TC Low, TC Mid, TC High, the same as the legend. The legend gives each type's mean storm recurrence rate (storms per year), and the title gives the total number of storms and the mean per life cycle. The y limit is set to 1.15 times the tallest bar (at least 1) so the bar labels stay clear of the title.

![Event sampling distribution with bars in the order XC, TC Low, TC Mid, TC High: 100 % XC storms and 0.00 % for each TC bin, 82,797 storms in total, 276 per life cycle on average; the legend at the top right gives the XC rate 5.5198 storms per year and zero for the TC bins; the y axis runs to 115 %](images/visualization/lcs_event_sampling.png)

### `mound_damage_dashboard`

```matlab
sp.mound_damage_dashboard(parent, ds_query, field_to_plot, s_bin_edges, s_cb_lim)
```

Five panels for one damage series (`S_seaside_*` or `S_leeside_*`):

| Panel | Plot |
|---|---|
| Top left | `plot_mound_damaging_instances_distribution` |
| Top right | `plot_pse_submergance_distribution` (percent, linear) |
| Bottom left | `slope_armor_damage_plot` with `Smax` (seaside) or `LSmax` (leeside) |
| Bottom middle | `plot_mound_final_damage_state` (no-repairs series of the same side) |
| Bottom right | `annual_response_distribution` of `field_to_plot` with `s_bin_edges` and `s_cb_lim` |

The bottom-left and bottom-middle panels get shorter labels than the standalone plots, which would be clipped in the dashboard tiles, and the title names the quantity and side (`Seaside` or `Leeside`):

| Panel | y label | Title |
|---|---|---|
| Bottom left | `Damage $\bar{\bar{S}}_{max}$` | `Yearly Mean Maximum Cumulative Damage (Seaside)` |
| Bottom middle | `Final Damage $\bar{S}$` | `Final Damage Per Life Cycle (Seaside)` |

![Mound damage dashboard for S seaside without repairs: top left, damaging time-step shares per life cycle (blue bars up to 0.077 %, submerged line at zero); top right, empty axes with the red message No submergence in simulation, because the example crest is never under water; bottom left, Yearly Mean Maximum Cumulative Damage (Seaside) rising to about 7 by year 6; bottom middle, Final Damage Per Life Cycle (Seaside) with mean 7.166; bottom right, the annual damage distribution by simulation year](images/visualization/lcs_mound_damage_dashboard.png)

### `sampling_scheme_dashboard`

```matlab
sp.sampling_scheme_dashboard(parent, ds_query)
```

Six panels that check the LCS storm sampling for one storm type:

1. **Storms per life cycle** against Poisson(λN). With rate-matched sampling (`lcs_restrict_sampling_rate = 1`), the λN ± 1 window is shaded.
2. **Storms per simulation year**, all life cycles together, against Poisson(λ).
3. **Event type mix** (`event_sampling_distribution`).
4. **Mean storms by simulation year**, against λ. Shows whether storms are spread evenly through the life cycle.
5. **Storm selection**: share of samples for each storm against the expected share. XC storms are drawn evenly from the screened storm database, so the expected share is 1 over the number of unique XC storms in `storm` (falling back to `1/Nstm_XC` when `storm` is missing; `Nstm_XC` counts storms before bad-storm removal). For TC it is the intensity bin rate times the storm's frequency within the bin, which needs `dsw` and `storm`.
6. **Convergence** over the number of life cycles: running mean (with the confidence band of the mean at `lcs_convergence_confidence`, default 95%) and running percentiles (`project_CLs`) of storms per life cycle. With full Poisson sampling, this also shows the targets of `chess.Model.LifeCycle.convergence_check` (λN within the tolerance, Poisson percentiles), the required number of life cycles `nLC_req` and the verdict. The stored result `config.lcs_convergence_results` is used when present. Rate-matched sampling has no targets and no check.

λ is `Nstm_XC/Nyrs_XC` for XC, and `dsw.TC_SRR(end)` for TC (or the sample mean when `dsw` is missing). The sampling mode comes from `chess.Model.LifeCycle.sampling_mode(config)`.

![Sampling scheme dashboard for the XC run: storms per life cycle match Poisson with lambda N = 275.6; storms per year match Poisson(5.51); event type mix 100 % XC with bars ordered XC, TC Low, TC Mid, TC High; mean storms by year scatter around 5.5; all 232 storms sampled, with sampled shares from 0.0037 to 0.0050 spread evenly around the 1:1 line at the expected share 1/232 = 0.0043; convergence panel says converged, mcs_nLC = 300 ≥ nLC_req = 25](images/visualization/lcs_sampling_scheme_dashboard.png)

### Other public helpers

| Method | Use |
|---|---|
| `split_into_events(ds_query, value_in)` | Splits each life cycle's series into one cell per storm (Timeseries: storms start where the step counter, column 11 of `chess.Common.lcs_columns`, is 0) |
| `get_damaging_instances(ds_query, field_to_plot)` | Damage values and time-step indices where an `S_*` series grows |

---

## DET plots (`det_methods`)

DET `Resp` holds `storm_id`, `h`, `Rc` and the full history of every response for each storm, plus a `Max` table with one value per storm that includes the forcing maxima ([[CHESS DET]]). The forcing histories (`time`, `SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`) are not copied into `Resp`: they come from `project_forcing` (same dataset, same row order), so pass `project_forcing` to `CHESSPlots` for DET; the Storm Event Viewer and the `response_table` read it (they read the saved forcing of every workflow). Any forcing field (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`, `h`, `Rc`) or computed response can go on any axis.

### `available_fields`

```matlab
fields = sp.available_fields(ds_query)
```

Names that can be plotted for the dataset: forcing first, then responses. Overtopping volumes (`Q_vol`, `Q_vol_wave_ot`) exist for Timeseries datasets only; a Peaks dataset has none, and its PROS-RB viewer/table recompute also runs with `compute_q_vol = 0`. For the example run: `SWL, Hm0_offshore, Hm0_toe, Tp, h, Rc, R2p, R2p_SWL, q, q_wave_ot, Dn50, Dn50_Lee, Hm0t`.

### `response_vs_forcing_plot`

```matlab
ax = sp.response_vs_forcing_plot(ax, ds_query, x_field, y_field, c_field)
```

One point per storm: `x_field` against `y_field`, coloured by `c_field`. Peaks use each storm's single value. Timeseries use the storm maxima, taken field by field, so the x and y values can come from different hours; `Rc` uses its minimum. Storms with a NaN in any of the three fields are dropped. Log scales follow `response_library_headers`, for the colour scale too. On a log scale a value of zero or less cannot be drawn: those storms still count as valid but are hidden. The count at the top left reads `<valid> of <total> storms`, plus `(<n> hidden, <fields> ≤ 0)` when some are hidden. The colour field is named in the subtitle (`Color: <label>`), not on the colourbar, so a long label stays inside the panel. An unknown field raises `chess:Visualization:det_methods:unknownField` with the list of available fields.

![Response vs forcing: R2% against Hm0 at the toe for 100 XC Peaks storms of a CHS-NA rubble mound DET run, coloured by SWL with the CHESS colormap (subtitle "Color: SWL [m, MSL]") from about 0.2 to 1.15 m; run-up rises from 2.5 to 5.2 m with Hm0 (1.0 to 1.7 m) and the highest points have the highest water levels](images/visualization/det_response_vs_forcing.png)

### `peaks_vs_timeseries_plot`

```matlab
ax = sp.peaks_vs_timeseries_plot(ax, ds_query, field)
```

The same field from the Peaks run (x) and the Timeseries run (y), matched by storm ID, with a dashed 1:1 line. Peaks use `ds_query.match_type`. The run needs both datasets (`use_peaks = 1` and `use_timeseries = 1`), otherwise `chess:Visualization:det_methods:missingDataset` is raised. Points below the line mean the time-varying storm gives a smaller peak than the single Peaks record, for example because the SWL and Hm0 peaks do not happen at the same hour.

![Peaks vs Timeseries: R2% from the Peaks dataset against the peak of the hourly Timeseries R2% for 232 matched storms; most points fall just below the dashed 1:1 line](images/visualization/det_peaks_vs_timeseries.png)

### `response_table`

```matlab
fig = sp.response_table(ds_query, sel, on_change)
```

Opens a `uifigure` with a label row, the control row, a plot and a table. It is the tabular twin of the Storm Event Viewer: the same selection struct, the same in-figure controls (storm, z-score, life cycle and year, AEF/CL, **Swap to peaks view**) and the same workflows (PROS-RB, DET, LCS, PROS-FB), reading the saved results. `on_change` works as for the viewer.

- **Peaks (or the peaks view):** one row per storm. Select one column to plot it against the event table row, or two columns: the first click sets the x axis, the second the y axis. In the peaks view the storm dropdown is greyed out.
- **Timeseries:** pick a storm in the **Storm ID** list (or pass `sel.storm_id`); for LCS the rows are those of the chosen life cycle and year. The table shows its hourly rows, and the selected columns are drawn as hydrographs. Datum elevations (`SWL`, `R2p_SWL`, `DamDepthElev`) and other fields are grouped by unit; at most two groups can be shown (left and right y axes). When only one group is selected, the right y axis is hidden.
- **PROS-FB:** the table adds the hazard curve value of each response and CL at the chosen AEF/AEP as constant columns.

The table shows values rounded to 4 decimals, except log-scale fields (e.g. `q`, `q_wave_ot`), which are shown as text in scientific notation (`%.2e`) so small overtopping rates do not show as `0`. For scripts and tests, `fig.UserData` holds `select(names)`, `set_storm(id)`, `set_peaks_view(flag)`, `set_selection(field, value)`, `axes` and `table`:

```matlab
f = sp.response_table(ds_query, []);
f.UserData.select({'Hm0_toe', 'q'});
```

![Response table for XC Peaks: q on a log axis against depth-limited Hm0 above a table of every storm with columns StormID, Time, SWL, Hm0, Hm0_DL, Tp, h, Rc, R2p, R2p_SWL, q, q_wave_ot, Dn50 and Dn50_Lee; the Hm0_DL and q columns are selected; q and q_wave_ot are shown in scientific notation, e.g. 2.11e-06](images/visualization/det_response_table_peaks.png)

![Response table for XC Timeseries storm 4282: hourly SWL and R2% + SWL elevations plotted over the 240-hour storm on one left axis, SWL [m, IGLD85], R2% + SWL [m]; both columns are one unit group, so the right axis is hidden; the hourly table is below with the SWL and R2p_SWL columns selected](images/visualization/det_response_table_timeseries.png)

*Screenshot note: the two response table images show the older window without the control row. `response_table` is a method of `chess.Visualization.CHESSPlotsBase` and covers every workflow.*

---

## Helpers (`aux_methods`)

Static methods, called as `chess.Visualization.aux_methods.<name>(...)`.

| Method | Use |
|---|---|
| `pull_data(ds_query, ds)` | Returns one dataset from `storm` (`storm.(storm_type).(data_type).(match_type)`) or from `Resp` / `project_forcing` (`.(data_type).(match_type).(storm_type)`). Timeseries always reads `Default` |
| `initiate_axes(parent, x_label, y_label, title, base_fnt, row, col)` | Creates or clears the axes and applies the CHESS style: grid, minor ticks, bold fonts, box, LaTeX title and labels, `Tag = 'chess_fig'`. `row`/`col` place it in a grid layout |
| `latex_escape(str)` | Escapes `# % & _ $ ^ \` outside `$...$` math so text is valid LaTeX, and writes `\|` as `$\|$` (a plain `\|` in LaTeX text mode prints as an em dash). Already escaped text is unchanged |
| `display_no_data(ax, base_fnt, msg)` | Red "No data available" box (or `msg`) in the centre of the axes |
| `pad_limits(ax, 'X'/'Y', data, frac)` | Sets the axis limits to the data range plus a margin (5 % per side by default; decades on log axes) |
| `tern(cond, a, b)` | Returns `a` if `cond`, else `b` |

## Related pages

- [[Model Outputs]]: the files these plots read.
- [[CHESS PROS]], [[CHESS LCS]], [[CHESS DET]]: the workflows behind each plot class.
- [[GUI Walkthrough]]: the same plots in the Results, PSE and Storm DB tabs.
