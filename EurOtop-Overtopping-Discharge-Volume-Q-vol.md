# Overtopping Discharge Volume (Q_vol)

**Source:** computed inline in `StormSim_Library/Structure_Reponses/compute_structure_response.m` (not a separate `Equations/` file) — it is the time-integral of [[EurOtop Overtopping Discharge q]].
**Applies to:** All structure types, RB workflows only (`workflow` 1, 2, 4). Not computed for LCS (`workflow = 3`), and `config.compute_q_vol` is forced to `0` at runtime for PROS-FB (`workflow = 4`).
**Enable flag:** `config.compute_q_vol`

## What it models

`Q_vol` is the cumulative overtopping volume per unit crest length that passes over a structure during a single storm/timeseries realization — the time-integral of the instantaneous discharge rate `q` over the whole storm hydrograph. It is only meaningful when the forcing data is a storm **timeseries** (multiple timesteps per storm), not a single peak value; the code explicitly checks `length(Resp.q{1}(:,1)) > 1` before computing it.

This is not an independent empirical formulation from the coastal engineering literature — it is a direct numerical integration of the EurOtop discharge equation already computed for `q`, so there is no separate literature citation to attribute beyond the [[EurOtop Overtopping Discharge q]] page it depends on.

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
| `q(t)` | Total instantaneous overtopping discharge rate at timestep t (wave-driven + overflow) | see unit note on [[EurOtop Overtopping Discharge q]] | Computed response, `Resp.q` |
| `q_wave_ot(t)` | Wave-driven overtopping discharge only (excludes weir overflow for submerged crests) | same as `q` | Computed response, `Resp.q_wave_ot` |
| `dt(t)` | Timestep duration, converted from days to seconds (`project_forcing.dt * 24 * 3600`) | s | Project forcing timeseries |

## Notes

- Because `Q_vol` is a straightforward numerical integral of `q`, the same output-unit ambiguity noted on the [[EurOtop Overtopping Discharge q]] page (L/s/m vs. m³/s/m) propagates directly into `Q_vol`'s units (volume per unit crest length, either L/m or m³/m depending on which convention `q` is actually in).
- Only produced for response-based (RB) workflows operating on storm timeseries data; peak-only forcing datasets will not trigger this calculation.

## References

`Q_vol` has no independent literature citation of its own — it is computed inline in `compute_structure_response.m` as a direct numerical time-integral of `q`, with no separate formula or reference cited at that computation site. Its governing physics is entirely inherited from the discharge formula it integrates; see the References section on [[EurOtop Overtopping Discharge q]] (EurOtop 2018 manual).
