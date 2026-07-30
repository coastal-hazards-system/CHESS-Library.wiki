# Damaging Depth

**Source:** `StormSim_Library/Structure_Reponses/Equations/damaging_depth.m` (file marked "ALPHA VERSION — FOR INTERNAL TESTING ONLY" in its own header), dispatched from `compute_structure_response.m`.
**Applies to:** All structure types.
**Enable flag:** `config.compute_damaging_depth`

## What it models

Damaging depth is the total water column height, from the topographic/ground surface up to the peak of the "controlling" (depth-limited, highest 1%) wave crest, used as a proxy hazard metric for shoreline/inland flood damage potential independent of any specific structure's crest or slope geometry. Per the in-file description: *"Damaging depth = SWL + 0.7·Hc. The controlling wave height, Hc, is defined as the average height of the highest 1-percent of waves during storm conditions. It is limited to the theoretical breaker limit using Goda's breaker equation. 70 percent of the controlling wave height is assumed to lie above the SWL."*

## Conceptual diagram

```
                       ▲  Hc (controlling/highest-1% wave height,
                       │   depth-limited by Goda's breaker equation)
                     0.7·Hc
                       │
      DamDepthElev ────┤ ◄── top of controlling wave crest above datum
                       │
      SWL ═════════════╪═══════════════
      ~~~~~~~~~~~~~~~~~│
                        │
      SPdepth ──────────┴──────────────  savepoint / topographic reference depth (datum)

      DamDepth = DamDepthElev + SPdepth   (damaging depth measured from grade)
```

Note: this response is computed independent of `structure.*` geometry (no crest elevation or slope is used) — it characterizes the forcing/environment at the CHS save point, not a specific structure's response to it.

## The equation

Source: header cites **Goda, 1995** for the depth-limited breaking wave height formula (`HbonLo`), and attributes overall authorship to Jeffrey A. Melby (JAM).

```
Lo = g·Ts² / (2π)                                             Ts = Tp (narrow-spectrum/JONSWAP assumption)

Hb/Lo = 0.17·(1 - exp(-1.5π·SPdepth/Lo·(1 + 15·tanβ^(4/3))))    [Goda, 1995]
Hb = (Hb/Lo)·Lo

DamDepthElev = SWL + 0.7 · Ks · min(Hb , 1.6·Hm0)
DamDepth     = DamDepthElev + SPdepth
```

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `SWL` | Storm water level (assumed inclusive of surge, tide, and wave setup) | m, datum | Project forcing |
| `Hm0` | Zero-moment significant wave height | m | Project forcing |
| `Tp` (`Ts`) | Peak wave period | s | Project forcing |
| `SPdepth` | CHS savepoint depth | m | `config.chs_sp_depth` |
| `g` (`grav`) | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `Ks` | Sheltering coefficient: `1` for 0–1 rows of buildings, `0.7` for 2–3 rows, `0.5` for 4–5 rows, `0.3` for ≥6 rows | — | `config.compute_damaging_depth_Ks` |
| `tanβ` (`tanbeta`) | Bottom/seabed slope (also reused by the [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] P1 computation) | — | `config.compute_damaging_depth_slope` (note: despite the `compute_` prefix, this field holds a numeric slope value, not a boolean) |

## Notes / limitations

- The file is explicitly labeled `***ALPHA VERSION ** FOR INTERNAL TESTING ONLY***` in its own header — treat outputs as provisional pending further validation.
- Unlike every other response on this wiki, damaging depth does not reference any `structure.*` geometry field — it is purely a forcing/bathymetry-derived hazard, not a structure performance metric.
