# Overtopping Discharge Volume (Q_vol)

**Source:** `chess.ProtectionSystem.overtopping_volume` (a method of the protection system, not a separate `chess.Equations` function; called from `chess.Model.compute_hydraulic_responses`) — it is the time-integral of [[EurOtop Overtopping Discharge q]].
**Applies to:** all structure types, **Timeseries datasets only**. In every workflow (PROS `1`, DET `2`, LCS `3`) `Q_vol` is a running total of `q*dt` over the hourly Timeseries rows that restarts at 0 for each storm; a storm's volume is its last value. Peaks datasets (PROS-RB, DET, LCS) produce no `Q_vol` / `Q_vol_wave_ot` (they still get the rate `q`). `config.compute_q_vol` is forced to `0` when the run uses no Timeseries (`use_timeseries ~= 1`) and for PROS-FB (`4`), because a hazard curve cannot be integrated over time.
**Enable flag:** `config.compute_q_vol`

## What it models

`Q_vol` is the cumulative overtopping volume per unit crest length that passes over a structure during a single storm/timeseries realization — the time-integral of the instantaneous discharge rate `q` over the storm hydrograph. It is stored as a **running total**: one value per time step, restarting at 0 at the start of each storm, so the last value of a storm is that storm's total volume (the value `Max` and `get_max` report). In LCS Timeseries life cycles the running total restarts at each storm start (`step == 0`); every other cell (PROS, DET) is one storm. Peaks storms have no time history, so no volume is computed for them.

This is not an independent empirical formulation from the coastal engineering literature — it is a direct numerical integration of the EurOtop discharge equation already computed for `q`, so there is no separate literature citation to attribute beyond the [[EurOtop Overtopping Discharge q]] page it depends on.

### Conceptual model

- **Rate versus volume.** `q` is a rate at one moment of the storm; what floods the area behind the structure, fills drainage or erodes the crest is the **volume** delivered over the whole storm. `Q_vol` integrates `q` over the hydrograph (hourly time steps for Timeseries), so a long storm with moderate overtopping can deliver more water than a short storm with a higher peak.
- **Timeseries only.** The volume comes from the actual hydrograph, with `dt` = 1 h per Timeseries row. A Peaks record has a single time step and no hydrograph, so it gets no volume: the Peaks calls run with `compute_q_vol = 0`. Q never depends on the forcing `storm_duration` (the event length, from `config.storm_duration` or, with `compute_storm_duration = 1`, the per-storm SWL duration), which only sets the Dn50 ANN number of waves and the LCS Peaks reliability ([Storm duration and time step](Model-Conventions#storm-duration-and-time-step)).
- **Two components.** `Q_vol` includes weir overflow when the crest is submerged; `Q_vol_wave_ot` is the wave-driven part only.
- **Missing steps.** Time steps where `q` is NaN (e.g. a dry toe) add nothing to the sum.

## Conceptual diagram

![Schematic q(t) storm hydrograph curve with the area under the curve shaded to represent Q_vol as the time-integral of discharge, with a dt per-timestep marker](images/q-vol-time-integral.png)

## The equation

```
Q_vol(t)         = Σ_{τ ≤ t} [ q(τ) · dt(τ) ]              (overtopping caused by waves + overflow)
Q_vol_wave_ot(t) = Σ_{τ ≤ t} [ q_wave_ot(τ) · dt(τ) ]       (wave-driven overtopping component only, excluding weir overflow)
storm total      = last value of the storm (= its maximum)
```

where the running sum restarts at 0 at the first time step of each storm (a cumulative sum that counts NaN steps as 0).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `q(t)` | Total instantaneous overtopping discharge rate at timestep t (wave-driven + overflow) | m³/s per m | Computed response, `Resp.q` |
| `q_wave_ot(t)` | Wave-driven overtopping discharge only (excludes weir overflow for submerged crests) | m³/s per m | Computed response, `Resp.q_wave_ot` |
| `dt(t)` | Row time step, converted from days to seconds (`dt * 24 * 3600`) | s | Timeseries project forcing: PROS/DET field `project_forcing.dt`, LCS Timeseries life-cycle column 10 |

## Notes

- `Q_vol` is the time integral of `q` (m³/s per m) over the storm time steps, so it is a volume per metre of crest, **m³/m**.
- Produced for Timeseries datasets only. A run that also uses Peaks runs its Peaks datasets with `compute_q_vol = 0` (the Peaks datasets of `chess.Model.Pros`, `chess.Model.Deterministic` and `chess.Model.LifeCycle`); an LCS call with no Timeseries life cycle gets no `Q_vol` even if the switch arrives on. Peaks results therefore have no `Q_vol*` fields, hazard curves, plots or table columns, and the GUI results controls do not offer them for a Peaks dataset.
- `dt` always comes from the Timeseries forcing (`project_forcing.dt` or LCS column 10, 1 h per row), never from `storm_duration`. Peaks forcing has no `dt`; a PROS/DET dataset without `dt` gets no volume.

## References

`Q_vol` has no independent literature citation of its own — it is computed by `chess.ProtectionSystem.overtopping_volume` as a direct numerical time-integral of `q`, with no separate formula or reference cited at that computation site. Its governing physics is entirely inherited from the discharge formula it integrates; see the References section on [[EurOtop Overtopping Discharge q]] (EurOtop 2018 manual).
