# Wall Influence Factor (gamma_v, gamma_star)

**Source:** `chess.Equations.wall_influence_factor` (called by the influence factor step of `chess.ProtectionSystem`, used by `runup_and_overtopping`)
**Applies to:** computed for `struc_type` 2 (Floodwall); the factors are 1 for other structure types. In effect the factors have no influence on any result (see below)
**Enable flag:** none of its own. It runs wherever the influence factor step of `chess.ProtectionSystem` runs ([[EurOtop Overtopping Discharge q]])

## What it models

`gamma_v` and `gamma_star` are the EurOtop (2018) wall factors for a levee with a vertical wall, used in the levee overtopping Eqs. 5.10 (`gamma_v`) and 5.11 (`gamma_star`). The function evaluates them from the wall height for floodwalls only, and returns ones for every other structure type.

## The equation

With the wall height `h_wall = crest_elevation - toe_elevation` (CHESS passes the wall bottom elevation as the toe elevation for floodwalls) and the freeboard `Rc = crest_elevation - SWL`:

```
strucType = 2 (floodwall):
    gamma_v    = exp(-0.56 * h_wall / Rc)
    gamma_star = gamma_v

other structure types:
    gamma_v    = 1
    gamma_star = 1
```

Both outputs have the size of `Rc`. `h_wall` is a scalar and `Rc` varies per forcing row, so the floodwall factor varies with the water level. No limits are applied in the function.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `crest_elevation` | Wall crest elevation, scalar | m, datum | `structure.crest_elevation` |
| `toe_elevation` | Wall toe elevation, scalar. For floodwalls the influence factor step of `chess.ProtectionSystem` passes the wall bottom elevation | m, datum | `wall_bottom_elevation` (floodwall); `toe_elevation` otherwise (`chess.ProtectionSystem.Floodwall` supplies the wall bottom) |
| `Rc` | Freeboard, `crest_elevation - SWL`, per forcing row | m | Computed in the influence factor step of `chess.ProtectionSystem` |
| `strucType` | Structure type: 1 levee, 2 floodwall, 3 rubble mound | — | `config.struc_type` |
| `gamma_v` (output) | Wall influence factor (Eq. 5.10) | — | Stored in `gammas.gamma_v` |
| `gamma_star` (output) | Wall influence factor (Eq. 5.11) | — | Stored in `gammas.gamma_star` |

## How CHESS applies it

The influence factor step of `chess.ProtectionSystem` calls `chess.Equations.wall_influence_factor(crest_ele, wall_bottom_elev, Rc, strucType)`, and `chess.ProtectionSystem.runup_and_overtopping` passes `gamma_v` and `gamma_star` to `chess.Equations.Eurotop_r2p_q_Final`. That function uses them only in the levee branch (`struc_type` 1, 2 <= cot(alpha) <= 9.99), where the factors are ones. The floodwall branch (Eqs. 7.1 and 7.5) does not use `gamma_v`, `gamma_star` or any other gamma factor, and the rubble mound branch does not use them either. The floodwall values are therefore computed but have no influence on any result.

## Notes / limitations

- The floodwall overtopping discharge depends on the wall through the toe depth `SWL - wall_bottom_elevation` and the freeboard, not through these factors ([[EurOtop Overtopping Discharge q]]).
- Levees always receive ones, so the wall factors never reduce levee overtopping in CHESS.

## See also

[[Structure Response Equations]], [[Surface Roughness Influence Factor]], [[Oblique Waves Influence Factor]], [[Floodwall Nappe Flow Response]]

## References

- EurOtop. 2018. *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual.* www.overtopping-manual.com/eurotop.pdf (Eqs. 5.10 and 5.11 are the equations the factors are labelled for in the code).
