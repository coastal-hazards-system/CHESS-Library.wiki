# Seaside Armor Damage Progression (LCS Coastal Structure Reliability)

**Source:** `chess.Equations.seaside_armor_stone_damage`, called through `chess.ProtectionSystem.RubbleMound.seaside_armor_damage`, which `chess.Model.LifeCycle.damage_progression` calls for every time step of every life cycle (once for the track with repairs and once for the track without).
**Applies to:** `struc_type = 3` (Rubblemound) only. This is the **LCS Coastal Structure Reliability — Damage Progression Analysis** ([[CHESS LCS]]), a distinct code path from the stone sizing of `RubbleMound.stone_sizes`, which takes `Dn50` from the [[Rubblemound Stability ANN]] in every workflow. The damage progression uses the momentum-flux formulation documented on [[Melby Seaside Armor Stone Stability Dn50]].
**Enable flag:** `config.csr_call_dpa` (default `0`; the damage progression runs only when it is `1`, for Rubble Mound LCS Timeseries runs). The submerged-crest option of the equation (`compute_S_submerged`) is fixed at `0` in `RubbleMound`; there is no config field for it.

## What it models

Rather than sizing armor stone for a target damage level (as the [[Rubblemound Stability ANN]] and, as a legacy option, [[Melby Seaside Armor Stone Stability Dn50]] do), this equation tracks the **cumulative seaside armor damage number S** for a structure with an already-specified stone size, storm by storm, timestep by timestep, across a stochastically-sampled life cycle of storms. Damage accumulates using a square-root-of-time (Miles/Van der Meer-style) rule and can be reset by structure repairs when a limit state is exceeded (see `LifeCycle.damage_progression`'s repair logic).

### Conceptual model

- **Fixed stone, growing damage.** The armor stone is what was built (`SDn` from `seaside_mass`). Each hourly time step of each storm adds damage; the damage number `S` (eroded area over the stone size squared) only grows, until a repair.
- **Damage grows with the square root of the number of waves.** A time step's waves are added to an *equivalent* number of waves that would have produced the current damage (`Nze`), so the same storm does less additional damage to an already-damaged slope.
- **Initiation versus progression.** Until the end of the first damaging storm of a life cycle, `RubbleMound.seaside_armor_damage` uses the initiation coefficient `k_si` and a jump `dS = 0.5`; afterwards it uses the progression coefficient `k_sp` and `dS = 0`.
- **A threshold.** A time step whose damage potential `Szero` (on an undamaged slope) is 0.2 or less adds nothing, so small storms do not slowly erode the slope.
- **Load as on the design page.** Momentum flux at the toe (`chess.Equations.melby_momentum_flux`), plunging or surging, permeability `P` and storm duration, as in [[Melby Seaside Armor Stone Stability Dn50]].
- **Where it does not apply** damage is carried over unchanged: waves of 0.1 m or less, a dry toe (`Szero = 0`), a crest too low for the stone (`Rc/SDn < 1`, which includes a submerged crest). With `csr_apply_cutoff_correction = 1` the validity check uses a crest raised by `csr_cutoff_offset`.
- **Two tracks.** Damage is followed with and without repairs. With repairs (`csr_apply_structure_repair`), once the damage of the previous row exceeds the limit (1: `seaside_design_S`, the service limit; 2: `seaside_S_uls`, the ultimate limit; 3: either), the rest of that storm is skipped (NaN) and the slope is restored to `S = 0` at the storm's end.
- **Outputs.** Damage histories per life cycle, the mean and percentile damage per year, the final damage, the number of repairs and the reliability: the share of life cycles with no repair (with repairs on) or that never reach `seaside_S_uls` (repairs off) ([[CHESS LCS]]).

## Conceptual diagram

![Two-panel figure: left panel is a cross-section of the seaside armor slope with SWL, Rc, toe/crest elevations, and the existing (fixed) armor stone size SDn; right panel is a schematic S(t) damage-accumulation curve over a life cycle showing damage rising then dropping at a repair event](images/seaside-damage-progression.png)

## The equation

Source: this function shares its core momentum-flux formulation with [[Melby Seaside Armor Stone Stability Dn50]] (same `Mf`, `A0`, `A1`, critical steepness `smc`, and plunging/surging `am` coefficients). The governing publications for this damage-progression approach are:

- Melby, J. A. 1999. *Damage Progression on Breakwaters*. PhD dissertation, University of Delaware.
- Melby, J. A. 2009. "Time-Dependent Life-Cycle Analysis of Coastal Structures." *Proc. Coastal Structures 2007*, 1842–1853.
- Melby, J. A., and S. A. Hughes. 2004. "Armor Stability Based on Wave Momentum Flux." *Proc. Coastal Structures 2003*, 53–65.
- Melby, J. A., and N. K. Kobayashi. 2011. "Stone Armor Damage Initiation and Progression." *Journal of Coastal Research* 27(1): 110–119.
- Applied in: Gonzalez, V. M., et al. 2020. "Alabama Barrier Island Restoration Assessment life-cycle structure response modeling." ERDC/CHL TR-20-5.

**Momentum flux and steepness regime (identical to the seaside Dn50 equation):**

```
km = wave number at Tm (chess.BoundaryConditions.waves.wave_number)
Lm = 2π / km
sm = Hsig / Lm
smc = cot(α)^-3

A0 = 0.639·(Hsig/h)^2.026
A1 = 0.180·(Hsig/h)^-0.391
Mf = A0 · (h/(g·Tm²))^(-A1)

am = 1/(km1·P^0.18·√cot α)                                  if sm ≥ smc  (plunging)
am = 1/(km2·P^0.18·cot(α)^(0.5-P)·sm^(-P/3))                if sm < smc  (surging)
```

**Damage number for a single timestep's worth of wave attack (`Szero`), and the accumulated damage state (`S`):**

```
Nm = √(Mf/(SG-1)) · h / SDn                        SG = 1 + Δ  (specific gravity), SDn = existing Dn50
Nze = ( S_last / Ks / (am·Nm)^5 )^2                (equivalent number of prior waves for the current state)
Szero = Ks · √Nz · (am·Nm)^5                        Nz = number of waves in this timestep

if Hsig > 0.1 and h > 0:
    if Szero > Szerolim (= 0.2):
        if within equation validity range (Rc/SDn ≥ 1, or an artificially raised "cutoff" freeboard if
           config.csr_apply_cutoff_correction = 1):
            S = dS + Ks · √(Nze + Nz) · (am·Nm)^5
        else:
            S = S_last     (a submerged crest is not computed; carried forward unchanged — see Notes)
    else:
        S = S_last
else:
    S = S_last,  Szero = 0
```

`Ks` (damage-state coefficient) and `dS` are selected by `RubbleMound.seaside_armor_damage` from its `first_damaging_storm` input: `Ks = k_si` (initiation coefficient) with `dS = 0.5` for the first damaging storm of a life cycle (until its end), or `Ks = k_sp` (progression coefficient) with `dS = 0` afterwards. The with-repairs and the no-repairs tracks use the same rule (the with-repairs track starts again at initiation after a repair).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hsig` (Hm0) | Zero-moment significant wave height for the current timestep | m | Sampled LC forcing, column 6 (`Hm0_toe`, depth limited) |
| `Tm` | Mean wave period, `Tp/1.2` (`chess.BoundaryConditions.waves.period_from_peak(Tp, 'mean')`) | s | Sampled LC forcing, column 8 (`Tp`) |
| `h` | Water depth at the toe for the current timestep (`depth`); also used to gate the calculation (`Hsig>0.1 && depth>0`) | m | LC forcing SWL minus `toe_elevation` of the rubble mound |
| `crest_elevation` | Structure crest elevation (used by the cutoff check) | m | `crest_elevation` of the rubble mound |
| `cot(α)` (`Sslp`) | Cotangent of the seaward slope | — | `seaside_slope` of the rubble mound |
| `SDn` | Existing seaside armor stone nominal diameter, from stone mass: `(seaside_mass/((1+Δ)·ρw))^(1/3)` | m | `seaside_mass`, `armor_delta`, `water_density` of the rubble mound |
| `SG` | Armor stone specific gravity, `1 + Δ` | — | `armor_delta` |
| `P` | Notional permeability coefficient | — | `cem_P` |
| `Nz` | Number of waves in the current timestep, `duration_of_step / Tm` | — | Sampled Timeseries LC forcing: row time step `dt` (column 10 of `chess.Common.lcs_columns`), not the storm duration (column 12) |
| `Rc` | Freeboard: `crest_elevation − WL` | m | `crest_elevation`, LC forcing SWL |
| `Szerolim` | Threshold below which a timestep's forcing is treated as non-damaging | — | Constant `damage_increment_limit = 0.2` of `chess.ProtectionSystem.RubbleMound` |
| `cutoff` | Cutoff elevation delta for the artificial-freeboard correction | m | `config.csr_cutoff_offset` (used when `config.csr_apply_cutoff_correction = 1`; the method input `cutoff_offset` is `[]` when off) |
| `WL` | Storm water level for the current timestep | m | Sampled LC forcing, column 5 |
| `km1`, `km2` | Empirical stability coefficients (plunging/surging) | — | `CHESS_empirical_coefficients.txt` next to `RubbleMound.m`: `km1` (5.06), `km2` (4.87) |
| `Ks`, `dS` | Damage-state initiation/progression coefficient and offset, selected per storm timing | — | `k_si` (2), `k_sp` (0.6) of the same file, via the `first_damaging_storm` input of `RubbleMound.seaside_armor_damage` |
| `compute_S_submerged` | Whether to attempt a submerged-crest damage treatment (see Notes) | — | Constant `0` in `RubbleMound` (no config field) |
| `g` | Gravitational acceleration | m/s² | `gravity_constant` |

## Notes / limitations

- **Submerged-crest damage is not actually computed.** The `Rc < 0 && compute_S_submerged == 1` branch of the equation contains only a commented-out call to a `submerged_armor_stone_damage` function (not part of the package) and a lengthy explanatory comment describing the intended approach (a "potential damage" `S_pot` scaled by the square-root-of-time rule from a reference of `Nref = 3000` waves). As currently implemented, this branch simply carries forward the previous damage state (`S = S_last`) — i.e., no new seaside damage accrues while the crest is submerged. In addition, `RubbleMound` passes `compute_S_submerged = 0`, so this branch is not reached.
- `LifeCycle.damage_progression` calls `RubbleMound.seaside_armor_damage` for the "with repairs" damage track and for the "no repairs" track, each maintaining an independent damage-state history. The method also returns `S_zero`, the damage of the row started from zero, which the diagnostics table keeps (`Szero_no_repairs`, `Szero_with_repairs`).

## References

Methodology references of the damage progression approach:

- Melby, J. A. 1999. *Damage Progression on Breakwaters.* PhD dissertation. Newark, Delaware: University of Delaware.
- Melby, J. A. 2009. "Time-Dependent Life-Cycle Analysis of Coastal Structures." *Proceedings of Coastal Structures 2007*, 1842–1853. Singapore: World Scientific.
- Melby, J. A., and S. A. Hughes. 2004. "Armor Stability Based on Wave Momentum Flux." *Proceedings of Coastal Structures 2003*, 53–65. Reston, VA: ASCE.
- Melby, J. A., and N. K. Kobayashi. 2011. "Stone Armor Damage Initiation and Progression." *Journal of Coastal Research* 27(1): 110–119.
- Van Gent, M. R. A., and B. Pozueta. 2005. "Rear-Side Stability of Rubble Mound Structures." *Coastal Engineering 2004*, 3481–93. World Scientific Publishing Company. (Governs the leeside counterpart of this module — see [[Leeside Armor Damage Progression LCS CSR]] — not the seaside formulation on this page, listed here because the two equations belong to the same method.)
- Applied in: Gonzalez, Victor M., et al. 2020. "Alabama Barrier Island Restoration Assessment Life-Cycle Structure Response Modeling." ERDC/CHL TR-20-5. Vicksburg, MS: U.S. Army Engineer Research and Development Center.
