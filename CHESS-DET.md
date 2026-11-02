# CHESS: DET Workflow

**Workflow selector:** `config.workflow = 2` (Deterministic). It replaces the former EVA alias.
**Main functions:** `chess_forcing_formatter.m` (forcing, `with_replicates = false`), `Structure_Responses/DET/chess_det.m` (responses).

## What question DET answers

DET is a **calculator**: *"what does each storm in the database do to this structure?"* Every storm of the requested storm type and datasets is used **once, as recorded**. There are no replicates, no forcing uncertainty, no sampling and no hazard curves.

Use it to:

- Inspect individual storms (which storms overtop, and by how much).
- Check a PSE before running PROS or LCS.
- Compare Peaks with Timeseries for the same storm.
- Trace a hazard curve value back to the storms behind it.

## Pipeline

DET runs the same boundary-condition pipeline as the other workflows (`call_chess_boundary_conditions.m`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)):

| Step | DET behaviour |
|---|---|
| Build | `chess_forcing_formatter.m` (`with_replicates = false`): every storm once, with its storm ID and time |
| Uncertainty | None: the uncertainty step does nothing for DET. The manual uncertainty prompts are skipped and missing values set to 0. Bias prompts are unchanged |
| Adjustments | As configured: sea level rise, random tides, depth limitation, dry toe. Depth limitation and the dry toe set `Hm0_toe`; `Hm0_offshore` keeps the database value ([[Model Conventions]]) |
| Responses | `chess_det.m`: `compute_structure_response.m` on the adjusted forcing |

**Multi-line stage 2.** The build step loads stage 1's DET forcing instead and replaces its wave heights with the waves transmitted over stage 1; the adjustment step does nothing, because stage 1's tides and sea level rise are already in it ([Multi-line transects](Model-Conventions#multi-line-transects)).

**Tides.** `apply_random_tides = 1` is allowed. The start hours drawn for each storm are saved in the config (`tide_indx_xc`, `tide_indx_tc`) and shared by the Peaks and Timeseries versions of a storm. Peaks get the tide at the start hour, while Timeseries get the tide series from that hour on, so the tide at the storm peak differs between the two. The Peaks vs Timeseries plot shows this on purpose.

**Floodwall responses** (P2, P3, Pu, nappe) are computed directly from the equations for each storm. There is no frequency-base step.

## Outputs

`PSE/<struc_id>/<case_name>/DET/<db>_DET_{config_file,project_forcing,project_responses}.mat` ([[Model Outputs]]). Both data files are `-v7.3` (HDF5).

The responses and the forcing they were computed from are kept in two files with the same layout and the same row order. `Resp` does not repeat the forcing histories.

`Resp.(Peaks|Timeseries).(Default|WLP|WHP).(XC|TC)` holds, one row per storm (Timeseries: `Default` only):

| Field | Meaning |
|---|---|
| `storm_id` | Storm IDs (the join key with `project_forcing`) |
| `h`, `Rc` | Toe depth `SWL − toe_elevation` and freeboard `crest_elevation − SWL`, full histories |
| every computed response | Full history: one value per time step (Peaks have one step). `Q_vol` and `Q_vol_wave_ot` (Timeseries only; a Peaks dataset has none) are running totals of `q*dt` restarting at 0 for each storm |
| `Max` | One value per storm for `storm_id`, the forcing (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`), `h`, `Rc` and every response: the maximum of each field independently (`Rc` uses the minimum; for Timeseries, `Q_vol` and `Q_vol_wave_ot` therefore hold the storm total, the last value of the running total), plus `time`, the time of the peak SWL |

The forcing histories are in `project_forcing.(Peaks|Timeseries).(Default|WLP|WHP).(XC|TC)` of `<db>_DET_project_forcing.mat`, same data type, match type and storm type, same rows:

| Field | Meaning |
|---|---|
| `storm_id`, `time` | Storm identity and time stamps |
| `storm_duration` | Event length [days], one value per storm (Timeseries: repeated on every row). `config.storm_duration`, or with `compute_storm_duration = 1` the storm's SWL-hydrograph duration (Timeseries only). Used by the Dn50 ANN number of waves |
| `dt` | Timeseries only: row time step [days], used by `Q_vol`. Peaks have no `dt` |
| `SWL`, `Tp` | Forcing after adjustments (tides, sea level rise) |
| `Hm0_offshore` | Database wave height, no depth limitation. Used by the Goda pressures and the damaging depth |
| `Hm0_toe` | Wave height depth limited at the toe (0 where the toe is dry). Used by every other response |

Row *i* of every `Resp` field and row *i* of every `project_forcing` field are the same storm, so the two join by row, or by `storm_id` to be safe. The DET plots and the GUI load both files.

### Joining responses and forcing

MATLAB:

```matlab
F = load('<db>_DET_project_forcing.mat', 'project_forcing');
R = load('<db>_DET_project_responses.mat', 'Resp');
f = F.project_forcing.Timeseries.Default.XC;
r = R.Resp.Timeseries.Default.XC;
assert(isequal(f.storm_id, r.storm_id))          % same storms, same order
k = 5;                                            % one storm
plot(f.time{k}, f.SWL{k}, f.time{k}, r.R2p{k})    % its SWL and run-up histories
```

Python (every CHESS `.mat` is `-v7.3`, so `mat73` or `h5py` reads it):

```python
import mat73
f = mat73.loadmat('<db>_DET_project_forcing.mat')['project_forcing']['Timeseries']['Default']['XC']
r = mat73.loadmat('<db>_DET_project_responses.mat')['Resp']['Timeseries']['Default']['XC']
assert (f['storm_id'] == r['storm_id']).all()   # same storms, same order
k = 4                                           # one storm (0-based)
swl, r2p = f['SWL'][k], r['R2p'][k]             # its SWL and run-up histories
```

Run-up (`R2p`) is only present when it was computed for the run; use any response field of `Resp`. Results saved before this layout still carry the forcing copies in `Resp`; re-run them to get the new layout.

## Plots

From `Visualization/det_methods.m` via `CHESSPlots`:

- `response_vs_forcing_plot`: any response against any forcing, coloured by a third field.
- `response_table`: a table window of the saved storm values, with the same in-figure selectors as the Storm Event Viewer (storm, "Swap to peaks view").
- `storm_event_viewer`: one storm (Timeseries) or the per-storm maxima (peaks view), read from the saved `Resp`, `project_forcing` and `Max` with no recompute.
- `peaks_vs_timeseries_plot`: the same response from Peaks and from Timeseries, storm by storm.

See [[Visualization]] for examples.

## Inputs

DET reads the same input file as PROS. The `pros_*`, `mcs_*` and `csr_*` fields are ignored. Rubble mound `Dn50` / `Dn50_Lee` come from the component-stability ANN ([[Rubblemound Stability ANN]]); their number of waves uses the forcing `storm_duration`: `config.storm_duration`, or with `compute_storm_duration = 1` each Timeseries storm's duration from its SWL hydrograph (Peaks unchanged). See [[config_reference]].
