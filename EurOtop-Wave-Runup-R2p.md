# EurOtop Wave Run-up (R2%)

**Source:** `StormSim_Library/Structure_Reponses/Equations/Eurotop_r2p_q_Final.m` (dispatched from `compute_structure_response.m`)
**Applies to:** `struc_type` 1 (Levee), 3 (Rubblemound), 4 (Low-Crested Breakwater). Not computed for Type 2 (Floodwall) — `calc_r2p` is forced to `0` for floodwalls inside `compute_structure_response.m`.
**Enable flag:** `config.compute_r2p`

## What it models

The 2% run-up height (R2%) is the vertical elevation, above the still water level (SWL), that is exceeded by the run-up of only 2% of the incident wave crests climbing a sloped structure face (embankment, levee, or rubblemound armor slope). It is used both as a stand-alone hazard (freeboard/crest design against wave run-up) and, in the LCS-CSR damage-progression module, as an input to the leeside overtopping-velocity calculation (see [[Van Gent Leeside Armor Stone Stability Dn50]]).

## Conceptual diagram

```
                                   R2% ▲  (2% run-up elevation,
                                       |   exceeded by only 2% of waves)
                                     . '
                                   .   '
                    Hm0, Tm-1,0  .     '
                    (incident   .      '
                     wave)     .       '   cot(α) = seaside_slope
                               .        '
      SWL ══════════════════.═══════════'══════════════  (still water level)
      ~~~~~~~~~~~~~~~~~~~~~.             '
                           .              '
                          .    Rc (freeboard = crest_elevation - SWL)
                         .                 '
                        .                   ▼
       toe_elevation ──┴────────────────────■───── crest_elevation, crest_width
                          seaward slope     (structure crest)
```

## The equation

Source: EurOtop — *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual*, August 2018 (cited directly in the function header, `http://www.overtopping-manual.com/eurotop.pdf`).

Breaker parameter (surf similarity parameter) based on the spectral mean period Tm-1,0:

```
L_m-1,0 = g · Tm-1,0² / (2π)
s_m-1,0 = Hm0 / L_m-1,0
ξ_m-1,0 = cot(α) / √(s_m-1,0)
```

**Levee / embankment (`struc_type = 1`), gentle slopes (2 ≤ cot α ≤ 9.99)** — EurOtop Eq. 5.1/5.2:

```
R2%_a   = Hm0 · 1.65 · γb · γf · γβ · ξ_m-1,0
R2%_max = Hm0 · 1.00 · γf · γβ · (4 − 1.5 / √(γb · ξ_m-1,0))
R2%     = min(R2%_a , R2%_max)         if R2%_max > 0
        = R2%_a                        otherwise
```

**Levee / embankment, steep slopes (0.1 < cot α < 2)** — EurOtop Eq. 5.6:

```
R2%_a = min( Hm0 · 0.80 / cot(α) + 1.6,  3 · Hm0 )
R2%   = max( 0,  max(R2%_a , 1.8 · Hm0) )
```

**Rubblemound / LCBW (`struc_type = 3, 4`)** — EurOtop Eq. 6.1, using a roughness factor `γf_surge` adjusted for the surf-similarity range 1.8 < ξ_m-1,0 < 10:

```
γf_surge = γf                                                    if ξ_m-1,0 ≤ 1.8
γf_surge = γf + (ξ_m-1,0 − 1.8) · (1 − γf) / 8.2                 if 1.8 < ξ_m-1,0 < 10

R2%_a   = Hm0 · 1.65 · γb · γf_surge · γβ · ξ_m-1,0
R2%_max = Hm0 · 1.00 · γf_surge · γβ · (4 − 1.5 / √(γb · ξ_m-1,0))
R2%     = min(R2%_a , R2%_max)          if R2%_max > 0
        = R2%_a                         otherwise
```

R2% is also reported as an elevation, `R2p_SWL = R2% + SWL`.

**Validity note in-code:** for slopes flatter than 1:10 (`cot α < 0.1`), R2% is not computed and the routine leaves the response undefined for that case ("1:10 is outside the range of validity for the EurOtop equations," per in-code comment).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Zero-moment significant wave height at the structure toe | m | Project forcing (`project_forcing.Hm0`, or LCS forcing column 6) |
| `Tm-1,0` (`T_m10`) | Spectral mean wave period, computed in `compute_structure_response.m` as `Tp / 1.1` | s | Derived from `project_forcing.Tp` |
| `SWL` | Storm water level | m, datum | Project forcing (`project_forcing.SWL`, or LCS forcing column 5) |
| `Rc` | Freeboard = `structure.crest_elevation − SWL` | m | `structure.crest_elevation` (from `config.crest_elevation`) minus forcing SWL |
| `cot(α)` (`slope`) | Cotangent of the seaward structure slope | — | `structure.seaside_slope` (from `config.seaside_slope`) |
| `γf` | Influence factor for surface roughness | — | `call_eurotop_ifactors.m`, seeded by `config.roughness_ifactor` |
| `γβ` (`gamma_beta_r2p`) | Influence factor for oblique wave attack (run-up-specific) | — | `call_eurotop_ifactors.m` |
| `γb` | Influence factor for a berm | — | `call_eurotop_ifactors.m`; forced to a non-zero, no-berm-equivalent value when `config.add_berm = 0` |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |

## Notes / limitations (from in-code documentation)

- Assumes no significant foreshore, non-impulsive breaking, and no composite (berm + wall) structures unless otherwise modeled through the influence factors.
- Does not model battered (sloped-face) walls.
- Wave characteristics are assumed to be measured/transformed to the structure toe.
- Thin run-up layers (below ~2 cm thickness) are not counted toward R2%.
