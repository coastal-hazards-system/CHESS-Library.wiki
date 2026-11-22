# CHESS: DET Workflow

**Class:** `chess.Model.Deterministic` ([Class Reference](Class-Reference#chessmodeldeterministic)).
**Workflow selector:** `config.workflow = 2` (Deterministic). `chess.Model.create` returns this class for it.

```matlab
model = chess.Model.create('CHESS_rubble_mound_inputs.xlsx');   % workflow = 2
[responses, forcing] = model.run();                              % or the four steps of Getting Started
```

`run` does `prepare_storm_database`, `build_forcing` and `compute_responses` ([[Getting Started]], [[Model Architecture]]). `chess.Model.Deterministic` has no public methods of its own beyond those of `chess.Model`.

## What question DET answers

DET is a **calculator**: *"what does each storm in the database do to this structure?"* Every storm of the requested storm type and datasets is used **once, as recorded**. There are no replicates, no forcing uncertainty, no sampling and no hazard curves.

Use it to:

- Inspect individual storms (which storms overtop, and by how much).
- Check a PSE before running PROS or LCS.
- Compare Peaks with Timeseries for the same storm.
- Trace a hazard curve value back to the storms behind it.

## Pipeline

DET runs the same boundary-condition steps as the other workflows (`chess.Model.build_forcing`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)):

| Step | DET behaviour |
|---|---|
| Build | `Deterministic.build_storm_forcing`: every storm once (one column), with its storm ID and time |
| Uncertainty | None: only `chess.Model.Pros` supplies a forcing uncertainty step, so DET keeps the storm values. `chess.Model.create` sets the four forcing uncertainty fields (`chs_swl_u_a`, `chs_swl_u_r`, `chs_hm0_u_a`, `chs_hm0_u_r`) to 0 when the input does not give them |
| Adjustments | As configured: sea level change, random tides, depth limitation, dry toe. Depth limitation and the dry toe set `Hm0_toe`; `Hm0_offshore` keeps the database value ([[Model Conventions]]) |
| Responses | `Deterministic.dataset_responses`: the `chess.ProtectionSystem` methods on the adjusted forcing (`model.compute_hydraulic_responses`) |

`chess.Config.apply_rules` switches `pros_compute_forcing_HC` off for DET: it computes every response (the floodwall pressures P2, P3, Pu and the nappe included) straight from the equations, with no hazard curve and no frequency-base step.

**Multi-line stage 2.** The build step loads stage 1's DET forcing instead and replaces its wave heights with the waves transmitted over stage 1; the adjustment step does nothing, because stage 1's tides and sea level change are already in it ([Multi-line transects](Model-Conventions#multi-line-transects)).

**Tides.** `apply_random_tides = 1` is allowed. The start hours drawn for each storm are saved in the config (`tide_indx_xc`, `tide_indx_tc`) and shared by the Peaks and Timeseries versions of a storm. Peaks get the tide at the start hour, while Timeseries get the tide series from that hour on, so the tide at the storm peak differs between the two. The Peaks vs Timeseries plot shows this on purpose.

## Outputs

`PSE/<struc_id>/<case_name>/DET/<db>_DET_{config_file,project_forcing,project_responses}.mat` ([[Model Outputs]]). Both data files are `-v7.3` (HDF5). `model.export_results` also writes `<db>_DET_<dataset>_<storm>_storm_maxima.csv` (one row per storm, every maximum with its own date) and the config as JSON to the `Export` folder next to them.

The responses and the forcing they were computed from are kept in two files with the same layout and the same row order. `Resp` does not repeat the forcing histories.

`Resp.(Peaks|Timeseries).(Default|WLP|WHP).(XC|TC)` holds, one row per storm (Timeseries: `Default` only):

| Field | Meaning |
|---|---|
| `storm_id` | Storm IDs (the join key with `project_forcing`) |
| `h`, `Rc` | Toe depth `SWL − toe_elevation` and freeboard `crest_elevation − SWL`, full histories |
| every computed response | Full history: one value per time step (Peaks have one step). `Q_vol` and `Q_vol_wave_ot` (Timeseries only; a Peaks dataset has none) are running totals of `q*dt` restarting at 0 for each storm |
| `Max` | One value per storm for `storm_id`, the forcing (`SWL`, `Hm0_offshore`, `Hm0_toe`, `Tp`), `h`, `Rc` and every response: the maximum of each field independently (`Rc` uses the minimum; for Timeseries, `Q_vol` and `Q_vol_wave_ot` therefore hold the storm total, the last value of the running total), plus `time`, the time of the peak SWL |
| `Max_time` | The time of each maximum, per variable (a storm total such as `Q_vol` has none) |

The forcing histories are in `project_forcing.(Peaks|Timeseries).(Default|WLP|WHP).(XC|TC)` of `<db>_DET_project_forcing.mat`, same data type, match type and storm type, same rows:

| Field | Meaning |
|---|---|
| `storm_id`, `time` | Storm identity and time stamps |
| `storm_duration` | Event length [days], one value per storm (Timeseries: repeated on every row). `config.storm_duration`, or with `compute_storm_duration = 1` the storm's SWL-hydrograph duration (Timeseries only). Used by the Dn50 ANN number of waves |
| `dt` | Timeseries only: row time step [days], used by `Q_vol`. Peaks have no `dt` |
| `SWL`, `Tp` | Forcing after adjustments (tides, sea level change) |
| `Hm0_offshore` | Database wave height, no depth limitation. Used by the Goda pressures and the damaging depth |
| `Hm0_toe` | Wave height depth limited at the toe (NaN where the toe is dry, with `apply_depth_limitation = 1`). Used by every other response |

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

Run-up (`R2p`) is only present when it was computed for the run; use any response field of `Resp`.

## Plots

From `chess.Visualization.det_methods`, created by `chess.Visualization.CHESSPlots` for `workflow = 2`:

- `response_vs_forcing_plot`: any response against any forcing, coloured by a third field.
- `response_table` (shared, `chess.Visualization.CHESSPlotsBase`): a table window of the saved storm values, with the same in-figure selectors as the Storm Event Viewer (storm, "Swap to peaks view").
- `storm_event_viewer` (shared): one storm (Timeseries) or the per-storm maxima (peaks view), read from the saved `Resp`, `project_forcing` and `Max` with no recompute.
- `peaks_vs_timeseries_plot`: the same response from Peaks and from Timeseries, storm by storm.

See [[Visualization]] for examples.

## Inputs

DET reads the same input file as PROS ([[Model Inputs]]). It has no inputs of its own (`chess.Model.Deterministic.workflow_input_rules` is empty): the `pros_*`, `mcs_*` and `csr_*` fields are not required and not used. Rubble mound `Dn50` / `Dn50_Lee` come from the component-stability ANN ([[Rubblemound Stability ANN]]); their number of waves uses the forcing `storm_duration`: `config.storm_duration`, or with `compute_storm_duration = 1` each Timeseries storm's duration from its SWL hydrograph (Peaks unchanged). See [[config_reference]].
