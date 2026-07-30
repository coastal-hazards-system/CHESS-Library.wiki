# Melby Seaside Armor Stone Stability (Dn50)

**Source:** `StormSim_Library/Structure_Reponses/Equations/melby_Dn50_seaside_stability.m`, dispatched from `compute_structure_response.m`.
**Applies to:** `struc_type = 3` (Rubblemound), `struc_type = 4` (Low-Crested Breakwater, when using the general armor-sizing path rather than [[Melby Low Crested Breakwater Stability]]).
**Enable flag:** `config.compute_dn50_seaside`

## What it models

This equation estimates the required nominal armor stone diameter (Dn50) on the seaward face of a rubblemound/breakwater structure to achieve a target damage level S under given wave momentum flux forcing. It is the PROS/RB-workflow counterpart to the LCS-CSR seaside damage-progression calculation on [[Seaside Armor Damage Progression LCS CSR]] — both share the same underlying momentum-flux stability physics, but this equation solves for the stone size needed to satisfy a design damage limit, whereas the CSR version tracks accumulated damage for a fixed, already-specified stone size over a simulated life cycle.

## Conceptual diagram

```
        Hm0, Tm  ▶▶▶▶▶▶▶
                        ╲
                         ╲     Rc (freeboard)
                          ╲   ▲
                           ╲  │
      SWL ═══════════════════╪══════   ▲
      ~~~~~~~~~~~~~~~~~~~~~~~╲          │ h (water depth at toe)
                               ╲ cot(α) │  = SWL − toe_elevation
                                ╲=slope │
                                 ╲      │
       toe_elevation ─────────────■────▼──── crest (crest_elevation)
                          seaside armor layer, stone size Dn50 (this page solves for it)
```

## The equation

Source: header comment attributes authorship to Jeff Melby (May 2012), later modified by Abigail Stehno (Dec 2020, Nov 2021) to add low-crested-breakwater handling. The critical wave steepness term is explicitly annotated in-code as **"Melby & Kobayashi (2011)"**, matching the publication *Melby, J. A., and N. K. Kobayashi. 2011. "Stone Armor Damage Initiation and Progression." Journal of Coastal Research 27(1): 110–119* (cited in the "RELEVANT PUBLICATIONS" list of `stormsim_csr_dpa.m`, which documents the same underlying methodology family). The momentum-flux formulation (`Mf`, `A0`, `A1`) matches the approach also referenced there as *Melby, J. A., and S. A. Hughes. 2004. "Armor Stability Based on Wave Momentum Flux." Proc. of Coastal Structures 2003, 53–65*.

**Momentum flux:**

```
A0 = 0.639 · (Hsig/h)^2.026
A1 = 0.180 · (Hsig/h)^-0.391
Mf = A0 · (h / (g·Tm²))^(-A1)
```

**Local wave steepness (from linear dispersion relation, `wavnum1_VG`):**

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

The result is set to `NaN` where `Hsig ≤ 0.1` or `h < 0` (invalid forcing), and where the relative freeboard `Rc/Dn50 < 1` (outside the equation's validity range — i.e., stone size larger than the available freeboard).

If `config.compute_dn50_submerged = 1`, this Dn50 is subsequently overridden for timesteps with `Rc < 0` by the [[Submerged Armor Stone Stability Dn50]] equation.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hsig` (Hm0) | Zero-moment significant wave height at the structure toe | m | Project forcing |
| `Tm` | Mean wave period, `Tp/1.2` | s | Derived from `project_forcing.Tp` |
| `h` | Water depth at the toe: `SWL − toe_elevation` | m | Forcing SWL, `structure.toe_elevation` |
| `duration` | Storm duration, used to compute number of waves `Nz` | s | `config.storm_duration` (days, converted to s) |
| `cot(α)` (`Sslp`) | Cotangent of the seaward slope | — | `structure.seaside_slope` |
| `Δ` (`delta`) | Armor stone immersed relative density | — | `structure.armor_delta` (from `config.armor_delta`) |
| `P` | Notional permeability coefficient | — | `structure.cem_P` (from `config.cem_P`, CEM Fig. VI-5-11) |
| `S` | Target/design seaside damage level | — | `structure.seaside_design_S` (from `config.seaside_design_S`) |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `km1`, `km2` | Empirical stability coefficients (plunging/surging) | — | `emp_coeff.km1` (default 5.06, σ=0.4), `emp_coeff.km2` (default 4.87, σ=0.6), from `StormSim_empirical_coefficients.txt` |
| `Rc` | Freeboard: `crest_elevation − SWL`, used only for the post-hoc validity check | m | `structure.crest_elevation`, forcing SWL |

## Notes

- A commented-out "Low Crested" block (Burcharth et al. 2006, Eq. 5, valid for `-3 ≤ Rc/Dn50 < 2`) is present in the file but inactive; the active LCBW path in the current codebase is [[Melby Low Crested Breakwater Stability]] instead.
