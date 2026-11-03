# Goda Vertical Wall Pressures (P1, P2, P3) and Uplift (Pu)

**Source:** `CHESS_Library/Structure_Responses/Equations/Vertical_Wall/goda_forces_on_vertical_p1.m` (P1), `goda_forces_on_vertical_p2p3.m` (P2, P3, Pu) and `goda_Hmax.m` (design wave height). Called from `compute_structure_response.m` (PROS, DET, LCS); in PROS-FB, P2/P3/Pu come from the P1 hazard curve (`chess_pros_frequency_base.m`).
**Applies to:** `struc_type = 2` (Floodwall) only.
**Enable flags:** `config.compute_p1` (P1) and `config.compute_p2_p3` (P2, P3, Pu; forces `compute_p1 = 1`, since P2/P3 scale P1).

## What it models

Goda's method gives the wave pressure distribution on the seaward face of a vertical wall under irregular, non-breaking or near-breaking waves. Both function headers cite *"methods from Table VI-5-53 and Table VI-5-55 in the CEM"*. The pressure diagram has four control points: `P1` at SWL, `P2` at the top of the wall, `P3` at the base of the wall, and the uplift `Pu` at the seaward heel.

### Conceptual model

- **The wall.** Floodwalls are modelled as a full-height vertical wall from `wall_bottom_elevation` to `crest_elevation`. Toe berms are hidden for floodwalls (`finalize_structure_config.m`), so the toe is the wall bottom and the berm depth equals the toe depth (`d = hs`).
- **Wave height.** `Hm0` is the **offshore** wave height, `Hm0_offshore`: forcing uncertainty applied, but no depth limitation at the toe ([[Model Conventions]]). This holds in every workflow (PROS, PROS-FB, DET, LCS); the Goda breaker limit below is the only depth limitation applied to it.
- **Design wave.** P1 uses `H_design = min(Hb, 1.8·Hm0)`: 1.8·Hm0 approximates the highest wave, capped by the depth-limited breaker height `Hb` evaluated `5·Hm0` seaward of the wall on the offshore slope (`goda_Hmax.m`, see [[Damaging Depth]] for the breaker equations).
- **Dry toe.** Depths are clipped at 0. When the toe is dry (`h < 0`) the forcing sets `Hm0_toe = 0`, but Goda reads `Hm0_offshore`, which is not zeroed; the clipped zero depth makes `α1` undefined, so P1 is NaN; then P2, P3 and Pu are set to NaN wherever P1 is NaN (undefined, not zero).
- **Wave angle.** Perpendicular attack: `β = 0` at the call site.
- **Units.** Inputs are converted to feet and pounds inside the functions (as in the CEM tables) and the outputs are converted back to Pa.

## Conceptual diagram

![Vertical wall pressure diagram showing the P2/P1/P3 pressure trapezoid on the seaward wall face, uplift pressure Pu at the seaward heel, the berm in front of the wall, and SWL, d, hs, Bm, and eta-star labels](images/goda-pressure-diagram.png)

## The equations

**Design wave height (P1, `goda_Hmax.m`):**

```
Lo = g·Ts² / (2π)                                     Ts = Tp (narrow spectrum)
hb_5H = depth 5·Hm0 seaward of the wall (on the offshore slope; on the berm if one exists)
Hb = 0.12·Lo·(1 − exp(−1.5π·hb_5H/Lo·(1 + 11·tanα^(4/3))))     Goda breaker index
H_design = min(Hb , 1.8·Hm0)
```

**Wave number and α coefficients:**

```
kp = wave number from linear dispersion at depth d (wavnum1_VG)
α1 = 0.6 + 0.5·[ 2·kp·hs / sinh(2·kp·hs) ]²
α* = α2 = min[ (hb_5H − d)/(3·hb_5H)·(H_design/d)² , 2·d/H_design ]
α3 = 1 − [(hw − Rc)/hs]·(1 − 1/cosh(kp·hs))
```

**P1, dynamic pressure at SWL:**

```
P1 = 0.5·(1 + cos β)·(λ1·α1 + λ2·α*·cos²β)·γw·H_design
```

**P2, top of wall:**

```
η*        = 0.75·(1 + cos β)·λ1·H_design
P2_dyn    = (1 − Rc/η*)·P1        if η* > Rc, else 0
P2_static = max( γw·(d − hw) , 0 )
P2_total  = P2_dyn + P2_static
```

**P3, base of wall:**

```
P3_dyn    = α3·P1
P3_static = max( γw·d , 0 )
P3_total  = P3_dyn + P3_static
```

**Pu, uplift at the seaward heel:**

```
Pu = 0.5·(1 + cos β)·λ3·α1·α3·γw·H_design
```

`λ1 = λ2 = λ3 = 1` (vertical wall; "More cases will be added in the future").

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Significant wave height offshore, before depth limitation | m | Project forcing `Hm0_offshore` |
| `Ts` | Wave period, `Ts = Tp` | s | Project forcing |
| `β` | Wave obliquity | deg | `0` (call site) |
| `hs` | Water depth at the toe, `SWL − toe_elevation` (= wall bottom) | m | Forcing, `structure.wall_bottom_elevation` |
| `d` | Water depth on the berm crest (`= hs`, berms hidden) | m | Forcing, `structure.berm_crest_elevation` |
| `Rc` | Freeboard, `crest_elevation − SWL` | m | `structure.crest_elevation`, forcing |
| `hw` | Wall height, `crest_elevation − wall_bottom_elevation` | m | `structure.crest_elevation`, `structure.wall_bottom_elevation` |
| `Bm` | Berm crest width (0, berms hidden) | m | `structure.berm_crest_width` |
| `tanα` | Offshore slope `1/offshore_slope` (berm slope when the breaker point is on a berm) | — | `structure.offshore_slope` |
| `γw` | Specific weight of water, `ρw·g` | N/m³ | `config.water_density`, `config.gravity_constant` |
| design factor | Multiplier on Hm0 | — | `1.8` (call site) |

## Outputs

| Field | Meaning | Units |
|---|---|---|
| `p1` | Dynamic pressure at SWL | Pa |
| `p2dyn`, `p2sta`, `p2total` | Dynamic, hydrostatic and total pressure at the top of the wall | Pa |
| `p3dyn`, `p3sta`, `p3total` | Dynamic, hydrostatic and total pressure at the base of the wall | Pa |
| `pu` | Uplift pressure at the seaward heel | Pa |

## Notes / limitations

- **P2/P3 design wave differs from P1.** `goda_forces_on_vertical_p2p3.m` uses `H_design = 1.8·Hm0` with no depth limitation (for η* and Pu), while P1 uses the depth-limited `min(Hb, 1.8·Hm0)`.
- `p1` is the dynamic component only; no hydrostatic term is added at SWL.
- Assumes a full-height wall under irregular waves; only depth-induced breaking is represented.
- Hydrostatic pressure on the seaward face only (no water behind the wall).
- Uplift assumes the wall sits on a permeable (gravel) base; the developer comments flag this as unverified for pile-founded I-walls and T-walls.
- The breaker index and the 1.8 design factor are hard-coded.
- **Unit factor in P2/P3 (open item for the team).** In `goda_forces_on_vertical_p2p3.m` the unit weight `gamma_w` is built without the lbm-to-lbf factor that `goda_forces_on_vertical_p1.m` applies, which affects the hydrostatic terms (`p2sta`, `p3sta`, the hydrostatic part of the totals) and `pu`. Treat the Pa values of those outputs with caution until the team decides; see the Note in the function help (`help goda_forces_on_vertical_p2p3`).

## References

- U.S. Army Corps of Engineers. *Coastal Engineering Manual*, EM 1110-2-1100, Part VI, Chapter 5, Tables VI-5-53 and VI-5-55 (cited in both function headers; the edition is not stated).
- Goda, Y. Depth-limited breaker height, cited in-code as "Goda, 1995" in `goda_Hmax.m` (no title given in the source).
