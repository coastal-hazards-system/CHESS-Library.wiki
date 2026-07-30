# Goda Vertical Wall Pressures (P1, P2, P3) and Uplift (Pu)

**Source:** `StormSim_Library/Structure_Reponses/Equations/goda_forces_on_vertical_p1.m` (P1) and `StormSim_Library/Structure_Reponses/Equations/goda_forces_on_vertical_p2p3.m` (P2, P3, Pu), dispatched from `compute_structure_response.m`.
**Applies to:** `struc_type = 2` (Floodwall) only.
**Enable flags:** `config.compute_p1` (P1) and `config.compute_p2_p3` (P2, P3, Pu — automatically forces `compute_p1 = 1` since P2/P3 depend on the P1 result).

## What it models

Goda's pressure formula estimates the wave-induced hydrodynamic and hydrostatic pressure distribution acting on a vertical (caisson-type or I/T-wall) structure face, for irregular, non-breaking (or near-breaking) waves. Both functions' headers cite: *"This script computes Goda pressures, forces, and moments on a vertical wall using methods from Table VI-5-53 and Table VI-5-55 in the CEM"* (the Coastal Engineering Manual). The resulting trapezoidal pressure diagram has four control points: `P1` at the still water level, `P2` at the top of the wall, `P3` at the base/toe of the wall, and an uplift pressure `Pu` acting at the seaward heel of the structure base.

## Conceptual diagram

![Vertical wall pressure diagram showing the P2/P1/P3 pressure trapezoid on the seaward wall face, uplift pressure Pu at the seaward heel, the berm in front of the wall, and SWL, d, hs, Bm, and eta-star labels](images/goda-pressure-diagram.png)

## The equation

Source: CEM (Coastal Engineering Manual), Table VI-5-53 and Table VI-5-55, as stated directly in both function headers. (Goda's original pressure formula, on which the CEM tables are based, is not itself named/cited in the source files — the in-code attribution is to the CEM tables specifically.)

**Design wave height (depth-limited), common to P1:**

```
Lo = g·Ts² / (2π)                       (Ts ≈ Tp, narrow-spectrum/JONSWAP assumption)
Hb/Lo = 0.17·(1 − exp(−1.5π·SPdepth/Lo·(1 + 15·tanβ^(4/3))))     [Goda, 1995 — cited in-code]
Hb = (Hb/Lo)·Lo
H_design = min(Hb , design_scale·Hm0)          design_scale = 1.8 (hard-coded at call site)
```

**Wave number and alpha coefficients:**

```
k_p = wave number from linear dispersion relation, solved by wavnum1_VG(Tp, d, g)
α1 = 0.6 + 0.5·[ 2·kp·hs / sinh(2·kp·hs) ]²
α2 = min[ (hb − d)/(3·hb)·(H_design/d)² , 2·d/H_design ]      (α* = α2 in P1)
α3 = 1 − [(hw − Rc)/hs]·(1 − 1/cosh(kp·hs))                    (used in P3)
```

**P1 — dynamic pressure at SWL:**

```
p1 = 0.5·(1 + cos β)·(λ1·α1 + λ2·α*·cos²β)·γw·H_design
```

**η\* (elevation of maximum wave pressure above SWL) and P2 (top of wall):**

```
η* = 0.75·(1 + cos β)·H_design·λ1
p2 = (1 − Rc/η*)·p1                    if η* > Rc  (else p2_dynamic = 0)
p2_static = max( γw·(d − hw) , 0 )     (hydrostatic component)
p2_total = p2_dynamic + p2_static
```

**P3 — pressure at the base/toe of the wall:**

```
p3_dynamic = α3 · p1
p3_static  = max( γw·d , 0 )
p3_total   = p3_dynamic + p3_static
```

**Pu — uplift pressure at the seaward heel:**

```
pu = 0.5·(1 + cos β)·λ3·α1·α3·γw·H_design
```

where `γw = ρw·g` is the specific weight of water, and `λ1, λ2, λ3` are load-distribution coefficients (all set to `1` in the current implementation — the code comments note "More cases will be added in the future" for non-vertical-wall configurations).

**Wave obliquity `β` is currently hard-coded to `0` at the call site** in `compute_structure_response.m` (perpendicular wave attack assumed for both P1 and P2/P3/Pu calls).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Zero-moment significant wave height at the structure toe | m | Project forcing |
| `Tp` | Peak wave period (code comment flags that Goda's formula technically wants `Tm-1,0`, `1.1·Tm`, or `Tp/1.1`, but `Tm-1,0` is what is actually passed at the call site) | s | Derived from `project_forcing.Tp` |
| `β` | Wave obliquity | degrees | Hard-coded to `0` |
| `hs` | Seaward (toe) water depth | m (converted to ft internally) | `h = SWL − structure.toe_elevation` |
| `d` | Water depth at the wall base / top of berm | m | `hb = SWL − structure.berm_elevation` |
| `Rc` | Freeboard: `crest_elevation − SWL` | m | `structure.crest_elevation`, forcing SWL |
| `hw` | Wall height, toe to crest: `wall_bottom_elevation + crest_elevation` | m | `structure.wall_bottom_elevation`, `structure.crest_elevation` |
| `Bm` | Berm width | m | `structure.berm_width` |
| `m` | Cotangent of berm slope | — | `structure.berm_slope` |
| `SPdepth` | CHS savepoint depth (used for depth-limited breaking) | m | `config.chs_sp_depth` |
| `tanβ` (`tanbeta`) | Seabed slope (also reused by [[Damaging Depth]]) | — | `config.compute_damaging_depth_slope` (note: despite the `compute_` prefix, this config field holds a numeric slope value, not a boolean switch) |
| `ρw` | Water density | kg/m³ | `config.water_density` |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `design_scale` | Design wave height multiplier applied to Hm0 | — | Hard-coded `1.8` at the call site |

## Notes / limitations (from in-code comments)

- Assumes a full wall (not a partial-height wall) under irregular, non-breaking waves; depth-induced breaking is accounted for via `H_design`, but breaking driven purely by severe wave conditions (white-capping) is not.
- Assumes hydrostatic pressure only on the seaward face (no water column modeled behind the wall).
- Uplift pressure assumes the wall/caisson sits on a permeable (gravel) base; the developer comments explicitly flag this as an unverified assumption for pile-founded I-walls/T-walls.
- Moments are computed about the heel of the caisson in the underlying formulation; the code comments flag that this simplification may not be appropriate for a floodwall whose actual rotation point depends on geotechnical failure geometry.
- The breaker index (0.6, embedded in the `Hb/Lo` Goda 1995 formula) and the design wave height factor (1.8) are hard-coded rather than exposed as user inputs — flagged as a known limitation in developer comments in the source.
- The P1 function's own output variable is named `p1dyn` (dynamic pressure), but its header comment labels it "total pressure at still water level." No separate hydrostatic term is added to P1 anywhere in the code, so despite the "total" label, `Resp.p1` as computed is the dynamic component only.

## References

- U.S. Army Corps of Engineers (USACE). *Coastal Engineering Manual (CEM)*, EM 1110-2-1100. Washington, DC: USACE. Cited in-code (both `goda_forces_on_vertical_p1.m` and `goda_forces_on_vertical_p2p3.m`) as "Table VI-5-53 and Table VI-5-55 in the CEM," identifying Part VI, Chapter 5 ("Fundamentals of Design"). **Incomplete citation:** neither file states a specific publication/revision date for the CEM edition used — the CEM was issued in parts between 2002 and 2008 and has been reprinted since; the source does not indicate which printing these table numbers were verified against.
- Goda, Y. 1995. Cited in-code only as the inline comment `%Goda, 1995` attached to the depth-limited breaking wave height formula (`HbonLo`) shared by this function and [[Damaging Depth]]. **Incomplete citation:** no title, journal, or publisher is given in either source file. This is very likely (but not confirmed in-file) the same breaker-depth relation published in Goda's book *Random Seas and Design of Maritime Structures* (World Scientific), which is cited by title (without a year) elsewhere in the library — see the References section on [[EurOtop Wave Transmission Kt]] — but the two in-code citations are never explicitly tied together, so treat the "1995" date and the book title as unconfirmed to belong to the same edition.
