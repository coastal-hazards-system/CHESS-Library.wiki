# Melby Seaside Armor Stone Stability (Dn50)

> **Legacy option.** By default (`dn50_use_legacy_model = 0`) rubble mound `Dn50` and `Dn50_Lee` come from the [[Rubblemound Stability ANN]]. With `dn50_use_legacy_model = 1` CHESS computes the seaside `Dn50` with this equation instead (leeside: [[Van Gent Leeside Armor Stone Stability Dn50]]), with the coefficients `km1`/`km2` from `CHESS_empirical_coefficients.txt` (read by `chess.ProtectionSystem.RubbleMound`) and the number of waves from the per-storm `storm_duration` (never `dt`). The function is `chess.Equations.melby_Dn50_seaside_stability`. The same momentum-flux load is used by the LCS seaside damage progression, [[Seaside Armor Damage Progression LCS CSR]].

**Source:** `chess.Equations.melby_Dn50_seaside_stability`, called by `chess.Equations.legacy_rubblemound_stability` (from `chess.ProtectionSystem.RubbleMound.stone_sizes`) when `dn50_use_legacy_model = 1`.
**Applied to:** `struc_type = 3` (Rubblemound).
**Enable flag:** `config.compute_dn50_seaside` together with `config.dn50_use_legacy_model = 1` (with `0` the switch runs the seaside ANN). NaN rules are those of the equation: `Hs <= 0.1`, a dry toe (`h <= 0`) or `Rc/Dn50 < 1` give NaN. `chess.Equations.legacy_rubblemound_stability` applies the same rules to the result through `chess.Equations.stone_size_validity` ([[Rubblemound Stability ANN]]: seaside rules 0 and 11), also where the submerged correction is on.

## What it models

This equation estimates the required nominal armor stone diameter (Dn50) on the seaward face of a rubblemound/breakwater structure to achieve a target damage level S under given wave momentum flux forcing. It is the PROS/RB-workflow counterpart to the LCS-CSR seaside damage-progression calculation on [[Seaside Armor Damage Progression LCS CSR]] — both share the same underlying momentum-flux stability physics, but this equation solves for the stone size needed to satisfy a design damage limit, whereas the CSR version tracks accumulated damage for a fixed, already-specified stone size over a simulated life cycle.

### Conceptual model

- **Load = wave momentum flux.** Instead of the wave height alone, the load on the armor is the depth-integrated momentum flux of the waves at the toe, `Mf`. It captures how shallow, steep, nearly breaking waves hit harder than the wave height suggests.
- **Resistance = stone weight.** A stone resists in proportion to its immersed weight, through `Δ·Dn50`.
- **Two breaking regimes.** Plunging waves (steep waves, `sm ≥ smc`) and surging waves (`sm < smc`) load the slope differently; the switch is the critical steepness `smc = cot(α)^−3`. Permeability `P` lets the core absorb part of the wave, so a permeable mound needs smaller stones.
- **Damage grows with storm length.** Damage `S` grows with the number of waves `Nz = duration / Tm` (as `Nz^0.5`), so a longer duration needs a larger stone for the same `S`. In CHESS the duration is the forcing `storm_duration` (the event length of the storm, not the Timeseries row time step `dt`): `config.storm_duration`, or with `compute_storm_duration = 1` the SWL-hydrograph duration of each Timeseries storm.
- **Design question.** Given a target damage `S` (`seaside_design_S`), what stone size is needed? The LCS counterpart, [[Seaside Armor Damage Progression LCS CSR]], asks the reverse: given the stone, how much damage accumulates?
- **When it is not valid** the result is NaN: small waves (`Hm0 ≤ 0.1 m`), a dry toe, or a crest too low for the stone (`Rc / Dn50 < 1`, low-crested or submerged). A submerged crest is handled by [[Submerged Armor Stone Stability Dn50]] when `dn50_legacy_submerged_correction = 1`.

## Conceptual diagram

![Cross-section of a rubblemound structure's seaside armor slope showing SWL, Rc freeboard, h water depth at the toe, toe and crest elevations, incident wave forcing, and the seaside armor layer sized for Dn50](images/melby-seaside-cross-section.png)

## The equation

Source: the function header credits Jeffrey A. Melby (the v2 header read: Jeff Melby, May 2012, later modified by Abigail Stehno, Dec 2020 and Nov 2021). The critical wave steepness term is explicitly annotated in-code as **"Melby & Kobayashi (2011)"**, matching the publication *Melby, J. A., and N. K. Kobayashi. 2011. "Stone Armor Damage Initiation and Progression." Journal of Coastal Research 27(1): 110–119* (cited in the "RELEVANT PUBLICATIONS" list of the v2.1.0 damage progression code, which documents the same underlying methodology family). The momentum-flux formulation (`Mf`, `A0`, `A1`) matches the approach also referenced there as *Melby, J. A., and S. A. Hughes. 2004. "Armor Stability Based on Wave Momentum Flux." Proc. of Coastal Structures 2003, 53–65*.

**Momentum flux:**

```
A0 = 0.639 · (Hsig/h)^2.026
A1 = 0.180 · (Hsig/h)^-0.391
Mf = A0 · (h / (g·Tm²))^(-A1)
```

**Local wave steepness (from linear dispersion relation, `chess.BoundaryConditions.waves.wave_number`):**

```
km = wave number at Tm
Lm = 2π / km
sm = Hsig / Lm
```

**Critical wave steepness (Melby & Kobayashi 2011):**

```
smc = cot(α)^-3
```

**Stability coefficient `am` (plunging vs. surging regime):**

```
am = 1 / (km1 · P^0.18 · √(cot α))                                   if sm ≥ smc   (plunging)
am = 1 / (km2 · P^0.18 · cot(α)^(0.5-P) · sm^(-P/3))                  if sm < smc   (surging)
```

**Required nominal stone diameter for target damage S:**

```
Nm   = √(Mf / Δ) · h / SDn                (used only as an intermediate in the S-based formulation)
Dn50 = √(Mf/Δ) · h · am · [ (ks·√Nz) / S ]^0.2         with  ks = 1  (hard-coded),  Nz = duration / Tm
```

The result is set to `NaN` where `Hsig ≤ 0.1` or `h ≤ 0` (dry toe: invalid forcing), and where the relative freeboard `Rc/Dn50 < 1` (outside the equation's validity range — i.e., stone size larger than the available freeboard).

When it was called, with the (now removed) `config.compute_dn50_submerged = 1`, this Dn50 was subsequently overridden for timesteps with `Rc < 0` by the [[Submerged Armor Stone Stability Dn50]] equation.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hsig` (Hm0) | Zero-moment significant wave height at the structure toe | m | Project forcing |
| `Tm` | Mean wave period, `Tp/1.2` | s | Derived from `project_forcing.Tp` |
| `h` | Water depth at the toe: `SWL − toe_elevation` | m | Forcing SWL, `structure.toe_elevation` |
| `duration` | Storm duration (event length), used to compute number of waves `Nz` (element-wise, `Nz = storm_duration./Tm`) | s | Forcing `storm_duration` (days converted to s): `config.storm_duration`, or the Timeseries storm's SWL duration with `compute_storm_duration = 1` |
| `cot(α)` (`Sslp`) | Cotangent of the seaward slope | — | `structure.seaside_slope` |
| `Δ` (`delta`) | Armor stone immersed relative density | — | `structure.armor_delta` (from `config.armor_delta`) |
| `P` | Notional permeability coefficient | — | `structure.cem_P` (from `config.cem_P`, CEM Fig. VI-5-11) |
| `S` | Target/design seaside damage level | — | `structure.seaside_design_S` (from `config.seaside_design_S`) |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `km1`, `km2` | Empirical stability coefficients (plunging/surging) | — | `emp_coeff.km1` (default 5.06, σ=0.4), `emp_coeff.km2` (default 4.87, σ=0.6), from `CHESS_empirical_coefficients.txt` |
| `Rc` | Freeboard: `crest_elevation − SWL`, used only for the post-hoc validity check | m | `structure.crest_elevation`, forcing SWL |

## Notes

- **Storm duration, not time step.** The number of waves uses the event length `storm_duration`, never the Timeseries row time step `dt` ([Storm duration and time step](Model-Conventions#storm-duration-and-time-step)). This page's equation is the legacy option (`dn50_use_legacy_model = 1`); for the default ANN, see [[Rubblemound Stability ANN]].

- A commented-out "Low Crested" block (Burcharth et al. 2006, Eq. 5, valid for `-3 ≤ Rc/Dn50 < 2`) is present in the file but inactive; the separate LCBW path, [[Melby Low Crested Breakwater Stability]], was removed with the low-crested breakwater type.

## References

- Melby, J. A., and N. K. Kobayashi. 2011. "Stone Armor Damage Initiation and Progression." *Journal of Coastal Research* 27(1): 110–119. — the critical wave steepness term (`smc = cot(α)^-3`) is explicitly annotated in-code as "Melby & Kobayashi (2011)"; the full citation is transcribed from the "RELEVANT PUBLICATIONS" list of the v2.1.0 damage progression code (now `chess.Equations.seaside_armor_stone_damage`), which documents the same underlying momentum-flux/damage methodology family.
- Melby, J. A., and S. A. Hughes. 2004. "Armor Stability Based on Wave Momentum Flux." *Proceedings of Coastal Structures 2003*, 53–65. Reston, VA: ASCE. — the momentum-flux formulation (`Mf`, `A0`, `A1`) matches the approach cited under this title/venue in the reference list of the v2.1.0 damage progression code; not independently re-cited inside `chess.Equations.melby_Dn50_seaside_stability` itself.
- Melby, J. A. Author attribution ("Written by Jeff Melby May 2012") per this file's own header, modified by Abigail Stehno (Dec 2020, Nov 2021) to add low-crested-breakwater handling. No specific paper title is attached to this authorship credit in the file itself — it is a general authorship/revision-history note, not a citation to a specific publication.
- A commented-out, inactive alternative low-crested block in this same file cites **Burcharth et al. 2006, Eq. 5** (per CEM) by author/year only — no full title given in-code; not used by the active dispatch (see [[Melby Low Crested Breakwater Stability]] for the active LCBW path) and not independently verified here.
