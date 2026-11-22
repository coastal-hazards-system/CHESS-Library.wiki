# Goda Vertical Wall Pressures (P1, P2, P3) and Uplift (Pu)

**Source:** `chess.Equations.goda_vertical_wall_pressure_distribution` (one entry point for P1, P2, P3 and Pu) and `chess.Equations.goda_Hmax` (breaker-limited design wave height). Called by `chess.ProtectionSystem.Floodwall.wall_pressures`, which `chess.Model` uses in PROS, DET, LCS and PROS-FB and, in given-p1 mode, for the secondary pressures of PROS-RB (EB1: p2/p3 from the p1 hazard curve).
**Applies to:** `struc_type = 2` (Floodwall) only.
**Enable flags:** `config.compute_p1` (P1) and `config.compute_p2_p3` (P2, P3, Pu; forces `compute_p1 = 1`, since P2/P3 scale P1).

## What it models

Goda's method gives the wave pressure distribution on the seaward face of a vertical wall under irregular, non-breaking or near-breaking waves (CEM Tables VI-5-53 and VI-5-55, full-height wall, irregular waves). The pressure diagram has four control points: `P1` at SWL, `P2` at the top of the wall, `P3` at the base of the wall, and the uplift `Pu` at the seaward heel.

## Calling the function

```matlab
[P, eta_star] = chess.Equations.goda_vertical_wall_pressure_distribution(Hm0, Ts, hs, d, hc, wall, units)
[P, eta_star] = chess.Equations.goda_vertical_wall_pressure_distribution(..., p1 = p1)
[P, eta_star] = chess.Equations.goda_vertical_wall_pressure_distribution(..., distribution = false)
```

`Hm0`, `Ts`, `hs`, `d`, `hc` (and `p1` when given) have the same size; one call handles every forcing element of one array.

### Caller mapping

The function uses the CEM variable names internally. Callers pass the CHESS forcing variables as follows.

| Function input | CEM meaning | CHESS forcing variable |
|---|---|---|
| `Hm0` | Wave height paired with the wall | `Hm0_offshore` |
| `Ts` | Significant wave period | `Tp` |
| `hs` | Water depth at the toe, SWL − toe elevation | `h` |
| `d` | Water depth over the toe berm crest (`= hs` without a berm) | `hb` |
| `hc` | Crest freeboard, crest elevation − SWL | `Rc` |

`hc` here is the crest freeboard (CHESS `Rc`). It is not the CHESS `hc` (crest minus toe elevation) used by the ANN and Dn50 equations. The function's own `hb` is the depth at the breaker point returned by `chess.Equations.goda_Hmax`, not the forcing `hb`.

### The `wall` struct

| Field | Meaning | CHESS value |
|---|---|---|
| `hw` | Wall height, crest − wall bottom elevation | `structure.crest_elevation − structure.wall_bottom_elevation` |
| `Bm` | Toe berm crest width (0 = no berm) | `0` (berms hidden) |
| `berm_slope_tana` | Seaward slope of the toe berm, tan α | structure berm slope |
| `offshore_slope_tana` | Offshore (seabed) slope, tan β | `1/structure.offshore_slope` |
| `rho_w`, `g` | Water density, gravitational acceleration | `config.water_density`, `config.gravity_constant` |
| `design_scale` | Ratio of the design wave height to `Hm0` | `1.8` |
| `beta` | Wave obliquity (rad) | `0` |

A missing field raises `chess:Equations:goda_vertical_wall_pressure_distribution:missingWallField`.

### Options

| Option | Default | Meaning |
|---|---|---|
| `p1` | `[]` (compute it) | Given `p1` (pressure, same unit system as the inputs), used instead of the computed value. The design wave, `hb`, `k`, the alphas and `η*` still come from the forcing inputs. PROS-RB uses this in EB1: the secondary pressures are computed from the `p1` hazard curve with `Hm0_offshore` |
| `distribution` | `true` | `true` returns every pressure; `false` returns `p1` only (used when only `compute_p1` is on) |

### Outputs

`P` is a 1×1 struct whose fields are arrays the size of `Hm0`, named like the response registry rows and in the unit system of `units`. The compute pipeline uses SI (Pa).

| Field | Meaning |
|---|---|
| `p1` | Dynamic pressure at SWL (the given `p1`, with the NaN rules below, in given-p1 mode) |
| `p2dyn`, `p2sta`, `p2total` | Dynamic, static and total pressure at the top of the wall |
| `p3dyn`, `p3sta`, `p3total` | Dynamic, static and total pressure at the base of the wall |
| `pu` | Uplift pressure at the seaward heel |

With `distribution = false` only `p1` is returned in `P`.

The second output is the wave run-up height:

| Output | Meaning |
|---|---|
| `eta_star` | Wave run-up height `η* = 0.75·(1 + cos β)·λ1·H_design`, in the project length unit, same size as `Hm0`. NaN wherever `p1` is NaN. Returned also with `distribution = false` and in given-p1 mode (always from the breaker-limited `H_design`) |

## Unit path

1. The inputs come in the project unit system (`units = chess.Common.chess_units('system', 'SI' | 'Imperial')`; see "Unit systems" below; `chess.ProtectionSystem.Floodwall.wall_pressures` always passes SI, because `config` and the forcing are SI) and are converted to SI.
2. `chess.Equations.goda_Hmax` runs in SI and returns the **breaker-limited design wave** `H_design` and the breaker-point depth `hb`. This breaker-limited `H_design` drives every wave term (`p1`, `η*`, `p2dyn`, `pu`).
3. The Goda core runs in SI as well (m, s, Pa): its coefficients (the alphas, the lambdas, 0.75, 0.5) are dimensionless, so the result does not depend on the unit system the core runs in.
4. The pressures and `η*` are converted back to the unit system of the caller (Pa for SI).

`γw = ρw·g` [N/m³] in SI.

## Conceptual model and assumptions

1. **Landside is always dry; the protected area filling is not modelled.** The still-water (water weight) load acts on the seaward face only. `P3_static = γw·hs` at the wall bottom whenever the seaward toe is wet, and `P2_static = γw·max(−hc, 0) = 0` for `hc ≥ 0`. Once SWL is above the crest (`hc < 0`) the wall overflows and the protected area (landside) would fill; CHESS does not model that, so no pressure of any kind is computed for `hc < 0` (every output is NaN). With water on both sides at the same level (the CEM caisson case) the still-water terms would cancel; CHESS does not model landside water or overflow ponding.
2. **Wave and water-weight loads are separate.** The wave (dynamic) loading is Goda's method: `P1`, `P2_dyn`, `P3_dyn` and `Pu` are wave terms. `P2_static` and `P3_static` are still-water terms only; they use neither `η*` nor `H_design`. `P2_total` and `P3_total` are the sums of the two. The uplift `Pu` is wave-only; there is no still-water uplift.
3. **The mound is ignored.** The CEM Goda figure is a caisson on a rubble-mound breakwater (`h' < d < hs`, berm width `Bm`). CHESS ignores the mound for now: the wall stands on the seabed, the toe is the wall bottom, and toe berms are hidden (`chess.Config.apply_rules` sets `add_toe_berm = 0`). Hence `h' = d = hs`, and `P3` acts at the seabed. The wave number is computed at depth `d`, as before.
4. **`hs` is the depth at the wall toe**, `SWL − toe elevation`, not the save-point depth where the wave conditions are defined. Caveat: the wave paired with this depth is not a toe wave. Goda uses the project forcing `Hm0_offshore`, never `Hm0_toe`. In a single-line run that is the save-point Hm0 (with uncertainty), and `apply_depth_limitation` does not change it. In a multi-line stage 2 it is the wave transmitted past stage 1, computed from stage 1's `Hm0_toe`, so it is depth-limited or not depending on the user's `apply_depth_limitation`. In both cases `chess.Equations.goda_Hmax` applies its own breaker limit at `5·Hm0` seaward of the wall.
5. **Head-on waves.** `β = 0` at the call sites; `λ1 = λ2 = λ3 = 1` (vertical wall).
6. **Period.** `Ts = Tp` in every path (compute pipeline and PROS-RB EB1): the narrow-spectrum assumption. See the open items below.

### Model rules

No depth clipping is applied. The rules, in order of effect:

| Condition | `p1`, `p3dyn`, `pu`, `eta_star` | `p2dyn` | `p2sta` | `p3sta` | `p2total` | `p3total` |
|---|---|---|---|---|---|---|
| Dry toe (`hs ≤ 0`) | NaN | NaN | NaN | NaN | NaN | NaN |
| Submerged crest (`hc < 0`), wet toe | NaN | NaN | NaN | NaN | NaN | NaN |
| SWL at the crest (`hc = 0`), wet toe | Computed | NaN | 0 | `γw·hs` | NaN | Computed |
| Emergent crest (`hc > 0`), wet toe | Computed | Computed | 0 | `γw·hs` | Computed | Computed |

- **Overflow restriction.** `p1`, `p3dyn` and `pu` are computed up to and including `hc = 0` (SWL at the crest) and are NaN for `hc < 0`: the conceptual model does not model the filling of the protected area (landside) once the wall overflows. For `hc < 0` every output is NaN: `p1`, `p2dyn`, `p2sta`, `p2total`, `p3dyn`, `p3sta`, `p3total`, `pu` and `eta_star`. The still-water terms are not computed above the crest.
- **Top of the wall.** `p2dyn` is NaN for `hc ≤ 0` (the pressure at the top of the wall is not defined at or below SWL), so `p2total` is NaN for `hc ≤ 0`; at `hc = 0` it is not `p1`. At `hc = 0`, `p2sta = 0`.
- The wave number `k` is computed only where `hs > 0`, `d > 0` and `Ts > 0`; elsewhere the wave terms are NaN.
- A NaN `p1` (undefined) gives NaN `p2dyn`, `p3dyn`, `pu`, `eta_star` and totals. In given-p1 mode the same NaN rules are applied to the given `p1`.
- `P2_dyn = 0` when `η* ≤ hc` (crest above the reach of the wave pressure), for `hc > 0`.

### Known issues (open team items)

- **Period.** Goda's method and the breaker height expect the significant wave period Ts (about T1/3, `0.93·Tp` for JONSWAP with γ = 3.3). All paths pass `Ts = Tp`.
- **Submerged events in PROS-RB.** Events with `hc < 0` (SWL above the crest) have NaN `p1`, so they drop out of the PROS-RB `p1` fit.

## Conceptual diagram

![Vertical wall pressure diagram showing the P2/P1/P3 pressure trapezoid on the seaward wall face, uplift pressure Pu at the seaward heel, the berm in front of the wall, and SWL, d, hs, Bm, and eta-star labels](images/goda-pressure-diagram.png)

## The equations

CEM variable names (`hs`, `d`, `hc`, `hw`); all lengths in the Goda core are in metres (SI, see "Unit path").

**Design wave height (`chess.Equations.goda_Hmax`):**

```
Lo = g·Ts² / (2π)                                     Ts = Tp (narrow spectrum)
hb = depth 5·Hm0 seaward of the wall (on the offshore slope; on the berm if one exists)
Hb = 0.12·Lo·(1 − exp(−1.5π·hb/Lo·(1 + 11·tanα^(4/3))))     Goda breaker index
H_design = min(Hb , design_scale·Hm0)                 design_scale = 1.8
```

**Wave number and α coefficients:**

```
k  = wave number from linear dispersion at depth d (`chess.BoundaryConditions.waves.wave_number`)
α1 = 0.6 + 0.5·[ 2·k·hs / sinh(2·k·hs) ]²
α2 = min[ (hb − d)/(3·hb)·(H_design/d)² , 2·d/H_design ]
α3 = 1 − [h'/hs]·(1 − 1/cosh(k·hs)),   h' = hw − hc
```

**P1, dynamic pressure at SWL:**

```
P1 = 0.5·(1 + cos β)·(λ1·α1 + λ2·α2·cos²β)·γw·H_design
```

**P2, top of wall:**

```
η*        = 0.75·(1 + cos β)·λ1·H_design
P2_dyn    = (1 − hc/η*)·P1        if η* > hc > 0, 0 if η* ≤ hc; NaN for hc ≤ 0
P2_static = γw·max(−hc, 0)
P2_total  = P2_dyn + P2_static
```

**P3, base of wall:**

```
P3_dyn    = α3·P1
P3_static = γw·hs
P3_total  = P3_dyn + P3_static
```

**Pu, uplift at the seaward heel:**

```
Pu = 0.5·(1 + cos β)·λ3·α1·α3·γw·H_design
```

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Significant wave height offshore, before depth limitation | m | Project forcing `Hm0_offshore` |
| `Ts` | Wave period, `Ts = Tp` | s | Project forcing |
| `β` | Wave obliquity | rad | `0` (call site) |
| `hs` | Water depth at the toe, `SWL − toe_elevation` (= wall bottom) | m | Forcing `h` |
| `d` | Water depth on the berm crest (`= hs`, berms hidden) | m | Forcing `hb` |
| `hc` | Freeboard, `crest_elevation − SWL` | m | Forcing `Rc` |
| `hw` | Wall height, `crest_elevation − wall_bottom_elevation` | m | `structure.crest_elevation`, `structure.wall_bottom_elevation` |
| `Bm` | Berm crest width (0, berms hidden) | m | `berm_crest_width` of the structure (0: `chess.Config.apply_rules` hides berms) |
| `tanα` | Offshore slope `1/offshore_slope` (berm slope when the breaker point is on a berm) | — | `structure.offshore_slope` |
| `γw` | Specific weight of water, `ρw·g` | N/m³ | `config.water_density`, `config.gravity_constant` |
| `design_scale` | Multiplier on Hm0 | — | `1.8` (call site) |

## Unit systems (`chess.Common.chess_units('system', ...)`)

`chess.Common.chess_units('system', name)` returns the unit system the function works in, for `name` = `'SI'` or `'Imperial'` (other names raise `chess:Common:chess_units:unknownSystem`). The returned struct has:

| Field | Content |
|---|---|
| `name` | `'SI'` or `'Imperial'` |
| `symbol` | One symbol per unit kind (length, mass, density, force, pressure, time, angle, velocity, discharge_per_length, volume_per_length, force_per_length, dimensionless, plus acceleration) |
| `to_SI` | One factor per unit kind; a value in the unit system times `to_SI.<kind>` is the SI value (all SI factors are 1) |

Imperial fundamentals are exact: length ft = 0.3048 m, mass lbm = 0.45359237 kg, time s = 1 s, force lbf = 4.4482216152605 N (imperial force is lbf, not lbm·ft/s²), pressure psf = 47.880258980335 Pa. Derived kinds follow from these (density lbm/ft³ = mass/length³, velocity = length/time, acceleration ft/s² = length/time², force_per_length lbf/ft = force/length). The no-argument and single-kind forms of `chess.Common.chess_units` still return the SI symbols.

## Notes / limitations

- `p1` is the dynamic component only; no hydrostatic term is added at SWL.
- Assumes a full-height wall under irregular waves; only depth-induced breaking is represented.
- Static pressure on the seaward face only (no water behind the wall).
- Uplift assumes the wall sits on a permeable (gravel) base; this is unverified for pile-founded I-walls and T-walls.
- The breaker index and the 1.8 design factor are hard-coded (the factor at the call site).

## References

- U.S. Army Corps of Engineers. *Coastal Engineering Manual*, EM 1110-2-1100, Part VI, Chapter 5, Tables VI-5-53 and VI-5-55 (the edition is not stated in the source).
- Goda, Y. Depth-limited breaker height, cited in-code as "Goda, 1995" in `chess.Equations.goda_Hmax` (no title given in the source).
