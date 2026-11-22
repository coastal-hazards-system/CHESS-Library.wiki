# Van Gent Leeside (Rear-Side) Armor Stone Stability (Dn50)

> **Legacy option.** By default (`dn50_use_legacy_model = 0`) rubble mound `Dn50` and `Dn50_Lee` come from the [[Rubblemound Stability ANN]]. With `dn50_use_legacy_model = 1` CHESS computes the leeside `Dn50_Lee` with this equation instead (seaside: [[Melby Seaside Armor Stone Stability Dn50]]), with the coefficients `k_ls1`/`k_ls2` from `CHESS_empirical_coefficients.txt` (read by `chess.ProtectionSystem.RubbleMound`) and the number of waves from the per-storm `storm_duration` (never `dt`). The function is `chess.Equations.van_gent_Dn50_leeside_stability`. The LCS leeside damage progression, [[Leeside Armor Damage Progression LCS CSR]], uses the same rear-side load.

**Source:** `chess.Equations.van_gent_Dn50_leeside_stability`, called by `chess.Equations.legacy_rubblemound_stability` (from `chess.ProtectionSystem.RubbleMound.stone_sizes`) when `dn50_use_legacy_model = 1`. Depends on [[Wave Runup Exceedance z1p]] and [[Crest Velocity Exceedance u1p]] (`chess.Equations.z1p_calc` and `chess.Equations.u1p_calc`).
**Applied to:** `struc_type = 3` (Rubblemound).
**Enable flag:** `config.compute_dn50_leeside` together with `config.dn50_use_legacy_model = 1` (with `0` the switch runs the leeside ANN, which gives NaN where there is no overtopping). NaN rules are those of the equation (NaN when `z1p < Rc`, `u1p <= 0` or `Rc <= 0`), plus the shared validity rules of `chess.Equations.stone_size_validity` that `chess.Equations.legacy_rubblemound_stability` applies to the legacy results: a dry toe (`h <= 0`, rule 0), `Hs <= 0.1 m` and `Rc/Hs` outside [0.3, 6] (rule 5). See [[Rubblemound Stability ANN]].

## What it models

This equation estimates the required nominal armor stone diameter (Dn50) on the **landward (rear/lee) side** of a rubblemound structure, sized against the overtopping-driven flow that runs across the crest and down the leeside slope. It is the PROS/RB-workflow counterpart to the LCS-CSR leeside damage-progression calculation on [[Leeside Armor Damage Progression LCS CSR]] — both use the same crest run-up/velocity and rear-side stability formulation, but this one solves for the required stone size at a target damage level, while the CSR version accumulates damage on a fixed stone size over a life cycle.

### Conceptual model

- **The rear side is loaded by overtopping, not by incident waves.** Water that runs up past the crest flows across it and down the landward slope; that flow, not the waves themselves, moves the rear-side stones.
- **The chain:** run-up exceeded by 1% of waves ([[Wave Runup Exceedance z1p]]) → how far it overshoots the crest (`z1% − Rc`) → the flow velocity at the landward edge of the crest ([[Crest Velocity Exceedance u1p]]) → the stone size that resists that velocity.
- **Resistance** grows with `√Δ·Dn50`; a gentler leeside slope (larger `cot β`) needs smaller stones.
- **Low crests are worse.** The `(1 + 10·exp(−Rc/Hm0))` term increases the required stone size as the freeboard shrinks relative to the waves.
- **Storm length.** As on the seaside, more waves (`Nz`) mean more damage for the same stone.
- **When it does not apply** the result is NaN: no run-up reaching the crest (`z1% < Rc`, so no rear-side load), no crest velocity, or a submerged crest (`Rc ≤ 0`), which is handled by [[Submerged Armor Stone Stability Dn50]] when `dn50_legacy_submerged_correction = 1`.

## Conceptual diagram

![Full cross-section of a rubblemound structure showing the seaside slope, crest with z1% run-up and u1% crest velocity, overtopping flow across the crest, Rc freeboard, and the leeside slope armored with Dn50_Lee](images/van-gent-leeside-cross-section.png)

## The equation

Source: the function header credits Jeffrey A. Melby (the v2 header read: Jeff Melby, May 2012, modified by Abigail Stehno, Dec 2020 / Nov 2021). The function name and formulation (crest velocity `u1p`, empirical coefficients `K_ls1`/`K_ls2`, exponent `r`) match the **Van Gent & Pozueta rear-side stability method**, which is explicitly cited by name in the companion function `chess.Equations.leeside_armor_stone_damage` ("Armor damage based on Melby revision of van Gent, M., and Pozueta, B. (2004)...") and in the reference list of the v2.1.0 damage progression code: *Van Gent, M. R. A., and B. Pozueta. 2005. "Rear-Side Stability of Rubble Mound Structures." Coastal Engineering 2004, 3481–93.* Note: this function's own header credits Jeffrey A. Melby (the v2 header was a verbatim copy of the seaside Dn50 file's header) and does not itself name Van Gent — the Van Gent/Pozueta attribution is inferred from the matching formulation and explicit citations in the sibling files described above, not from this file's own header.

**1%-exceedance run-up and crest velocity** (see [[Wave Runup Exceedance z1p]] / [[Crest Velocity Exceedance u1p]]; the same helper functions, called with the same seaside-slope argument, are also used by [[Leeside Armor Damage Progression LCS CSR]] — see its equation section):

```
z1% = chess.Equations.z1p_calc(Hsig, Tm-1,0, Rc, cot(seaside_slope), g)
u1% = chess.Equations.u1p_calc(crest_width, Rc, z1%, Tm-1,0, Hsig, cot(seaside_slope), g)
```

**Leeside stone size:**

```
r = 6                                                  (fixed constant wave-condition exponent)
Nz = duration / Tm

a_ls = cot(β_lee)^(-2.5/r) · (1 + 10·exp(-Rc/Hsig))^(1/r)
term1 = (S_lee / (K_ls2 · √Nz))^(-1/r)
term2 = (u1% · Tm-1,0) / (K_ls1 · √Δ)

Dn50_Lee = a_ls · term1 · term2
```

Result is set to `NaN` where `z1% − Rc < 0` (no overtopping reaching the crest), where `u1% ≤ 0`, where `Rc/Hsig` is outside [0.3, 6] (applied through `chess.Equations.stone_size_validity`), or where `Rc ≤ 0` (submerged/zero-freeboard crest — outside this equation's validity, handled instead by [[Submerged Armor Stone Stability Dn50]] when `config.dn50_legacy_submerged_correction = 1`).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hsig` (Hm0) | Zero-moment significant wave height | m | Project forcing |
| `Tm-1,0` | Spectral mean wave period (`Tp/1.1`) | s | Derived from `project_forcing.Tp` |
| `Tm` | Mean wave period (`Tp/1.2`), used only for `Nz` | s | Derived from `project_forcing.Tp` |
| `Rc` | Freeboard: `crest_elevation − SWL` | m | `structure.crest_elevation`, forcing SWL |
| `crest_width` | Structure crest width | m | `structure.crest_width` |
| `cot(seaside_slope)` (`Sslp`) | Cotangent of seaward slope, used in the run-up/velocity calc | — | `structure.seaside_slope` |
| `cot(leeside_slope)` (`Lslp`, `β_lee`) | Cotangent of landward slope | — | `structure.leeside_slope` |
| `duration` | Storm duration (event length; element-wise, `Nz = storm_duration./Tm`) | s | Forcing `storm_duration` (days converted to s): `config.storm_duration`, or the Timeseries storm's SWL duration with `compute_storm_duration = 1` |
| `Δ` (`delta`) | Armor stone immersed relative density | — | `structure.armor_delta` |
| `S_lee` | Target/design leeside damage level | — | `structure.leeside_design_S` (from `config.leeside_design_S`) |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `K_ls1`, `K_ls2` | Empirical leeside stability coefficients | — | `emp_coeff.k_ls1` (default 125), `emp_coeff.k_ls2` (default 1), from `CHESS_empirical_coefficients.txt` |
| `γf` | Roughness influence factor (passed in but not used in the active `Dn50_Lee` formula — see notes) | — | `chess.Equations.surface_roughness_influence_factor`, from `roughness_ifactor` |

## Notes / limitations (from in-code comments)

- **Storm duration, not time step.** The number of waves uses the event length `storm_duration`, never the Timeseries row time step `dt` ([Storm duration and time step](Model-Conventions#storm-duration-and-time-step)). This page's equation is the legacy option (`dn50_use_legacy_model = 1`); for the default ANN, see [[Rubblemound Stability ANN]].

- Of the paper's test ranges, only `0.3 ≤ Rc/Hsig ≤ 6` is enforced (by `chess.Equations.stone_size_validity`, outside the equation). The others are not applied: `Nz ≥ 4000`, `1.3 ≤ crest_width/Hsig ≤ 1.6`, a stability-number bound on `Hsig/(Δ·Dn50_Lee)`, a relative run-up bound involving `γf` (rule 7, too restrictive for now), the wave steepness and the leeside slope. The equation's own commented-out checks stay inactive, so `γf` is passed into the function but does not affect the computed `Dn50_Lee`.

## References

- **Attribution is inferred, not confirmed from this file's own text.** The header of `chess.Equations.van_gent_Dn50_leeside_stability` credits "Jeffrey A. Melby (JAM)" (the v2 header, a verbatim copy of the seaside Dn50 file's header, read Jeff Melby, May 2012, modified by Abigail Stehno, Dec 2020/Nov 2021) and does not itself name Van Gent, Pozueta, or any specific rear-side-stability publication anywhere in the file. The Van Gent & Pozueta attribution below is inferred from the matching formulation (crest velocity `u1p`, coefficients `K_ls1`/`K_ls2`, exponent `r`) and from explicit citations found in this function's *sibling* files, not from this file's own header or comments:
  - Van Gent, M., and B. Pozueta. 2004. Cited by title *"?"* — the literal title field is left as an unfilled placeholder (`"?"`), as is the page range (`?`) — in the header of `chess.Equations.leeside_armor_stone_damage`: *"Armor damage based on Melby revision of van Gent, M., and Pozueta, B. (2004). '?,' Proc. of Coastal Structures 2003, ASCE, Reston, VA, ?."* This citation is genuinely incomplete in the source itself, not just abbreviated here.
  - Van Gent, M. R. A., and B. Pozueta. 2005. "Rear-Side Stability of Rubble Mound Structures." *Coastal Engineering 2004*, 3481–93. World Scientific Publishing Company. — a complete citation, transcribed from the "RELEVANT PUBLICATIONS" list of the v2.1.0 damage progression code.
- Given the above, treat the Van Gent/Pozueta attribution for `chess.Equations.van_gent_Dn50_leeside_stability` specifically (as opposed to its sibling damage progression function) as a well-supported inference rather than an in-file-confirmed citation.
