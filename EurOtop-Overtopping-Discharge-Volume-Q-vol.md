# Overtopping Discharge Volume (Q_vol)

**Source:** computed inline in `StormSim_Library/Structure_Reponses/compute_structure_response.m` (not a separate `Equations/` file) — it is the time-integral of [[EurOtop Overtopping Discharge q]].
**Applies to:** all structure types, Timeseries datasets only. PROS (`workflow = 1`) and DET (`2`) give one volume per storm; LCS (`3`) integrates over each life cycle's Timeseries. `config.compute_q_vol` is forced to `0` for PROS-FB (`4`), because a hazard curve cannot be integrated over time.
**Enable flag:** `config.compute_q_vol`

## What it models

`Q_vol` is the cumulative overtopping volume per unit crest length that passes over a structure during a single storm/timeseries realization — the time-integral of the instantaneous discharge rate `q` over the whole storm hydrograph. It is only meaningful when the forcing data is a storm **timeseries** (multiple timesteps per storm), not a single peak value; the code explicitly checks `length(Resp.q{1}(:,1)) > 1` before computing it.

This is not an independent empirical formulation from the coastal engineering literature — it is a direct numerical integration of the EurOtop discharge equation already computed for `q`, so there is no separate literature citation to attribute beyond the [[EurOtop Overtopping Discharge q]] page it depends on.

### Conceptual model

- **Rate versus volume.** `q` is a rate at one moment of the storm; what floods the area behind the structure, fills drainage or erodes the crest is the **volume** delivered over the whole storm. `Q_vol` integrates `q` over the hourly hydrograph, so a long storm with moderate overtopping can deliver more water than a short storm with a higher peak.
- **Why Timeseries.** A Peaks record has one time step and no duration, so no volume can be integrated from it.
- **Two components.** `Q_vol` includes weir overflow when the crest is submerged; `Q_vol_wave_ot` is the wave-driven part only.
- **Missing steps.** Time steps where `q` is NaN (e.g. a dry toe) add nothing to the sum.

## Conceptual diagram

![Schematic q(t) storm hydrograph curve with the area under the curve shaded to represent Q_vol as the time-integral of discharge, with a dt per-timestep marker](images/q-vol-time-integral.png)

## The equation

```
Q_vol         = Σ_t [ q(t) · dt(t) ]              (overtopping caused by waves + overflow)
Q_vol_wave_ot = Σ_t [ q_wave_ot(t) · dt(t) ]       (wave-driven overtopping component only, excluding weir overflow)
```

where the sum is taken over all timesteps of a given storm/life-cycle realization, omitting NaNs (`sum(..., "omitnan")`).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `q(t)` | Total instantaneous overtopping discharge rate at timestep t (wave-driven + overflow) | m³/s per m | Computed response, `Resp.q` |
| `q_wave_ot(t)` | Wave-driven overtopping discharge only (excludes weir overflow for submerged crests) | m³/s per m | Computed response, `Resp.q_wave_ot` |
| `dt(t)` | Timestep duration, converted from days to seconds (`project_forcing.dt * 24 * 3600`) | s | Project forcing timeseries |

## Notes

- `Q_vol` is the time integral of `q` (m³/s per m) over the storm time steps, so it is a volume per metre of crest, **m³/m**.
- Only produced for Timeseries datasets; the code checks that the forcing has more than one time step.

## References

`Q_vol` has no independent literature citation of its own — it is computed inline in `compute_structure_response.m` as a direct numerical time-integral of `q`, with no separate formula or reference cited at that computation site. Its governing physics is entirely inherited from the discharge formula it integrates; see the References section on [[EurOtop Overtopping Discharge q]] (EurOtop 2018 manual).
