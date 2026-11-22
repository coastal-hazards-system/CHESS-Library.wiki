# 1%-Exceedance Crest Overtopping Velocity (u1%)

**Source:** `chess.Equations.u1p_calc`, called from `chess.Equations.leeside_armor_stone_damage` ([[Leeside Armor Damage Progression LCS CSR]]) and `chess.ProtectionSystem.RubbleMound.leeside_crest_velocity` (the diagnostic crest velocity of the LCS life cycles). `chess.Equations.van_gent_Dn50_leeside_stability` ([[Van Gent Leeside Armor Stone Stability Dn50]]) also calls it (legacy Dn50 option, `dn50_use_legacy_model = 1`), as does `chess.Equations.leeside_stability_margin` (LCS Peaks leeside limit state). `chess.Equations.stone_size_validity` uses it for the leeside Dn50 validity rule `u1% ≤ 0`, for the [[Rubblemound Stability ANN]] and the legacy equations alike.
**Applies to:** `struc_type = 3` (Rubblemound) only — this is a helper function used exclusively within the leeside/LCS-CSR family of equations, not a response of its own in `chess.Model.compute_hydraulic_responses`.
**Enable flag:** None of its own; it runs whenever its caller runs (`config.csr_call_dpa = 1` for the CSR-DPA path; it defaults to `0`, and the DPA runs only for LCS Rubble Mound Timeseries runs).

## What it models

`chess.Equations.u1p_calc` computes the flow velocity across the structure crest, exceeded by only 1% of the incident waves, given the 1%-exceedance run-up elevation from [[Wave Runup Exceedance z1p]]. Physically, it represents how fast the overtopping "sheet" of water is moving as it crosses the crest — the excess of run-up above the freeboard (`z1% − Rc`) drives the flow, while a wider crest attenuates it. This crest velocity is the direct forcing term for the leeside/rear-side armor stability and damage equations ([[Van Gent Leeside Armor Stone Stability Dn50]], [[Leeside Armor Damage Progression LCS CSR]]), since it is the velocity of water descending the leeside slope that determines whether the rear-side armor stones are dislodged.

As with [[Wave Runup Exceedance z1p]], the slope argument this function's surf-similarity/friction-factor calculation depends on is supplied by the caller — every call site (leeside damage progression, the diagnostic crest velocity, the Peaks limit state and the legacy Van Gent Dn50) supplies the seaside slope; see that page's "What it models" section for the full breakdown.

### Conceptual model

- **Velocity from the overshoot.** The water that runs up past the crest (`z1% − Rc`) falls across it; the higher it overshoots, the faster it flows: `u ∝ √(g·H)·√((z1% − Rc)/(γf·H))`.
- **A wide crest slows it down.** The `1 + 0.1·B/H` term reduces the velocity at the landward edge as the flow loses energy crossing the crest.
- **Roughness** uses the same built-in rock factor `γf` as [[Wave Runup Exceedance z1p]].
- **No flow** (`u1% = 0`) when the run-up does not reach the crest, when `z1% = 0` (low freeboard), or when the relative freeboard `Rc/H < 0.3` (outside the Van Gent and Pozueta range, added 2026-02-23).

## Conceptual diagram

![Cross-section of a sloped structure with a crest, showing the u1% velocity arrow across the crest, the z1%-Rc excess run-up above the crest that drives it, crest width (which attenuates u1%), and the validity restrictions under which u1% is forced to zero](images/u1p-crest-velocity-cross-section.png)

## The equation

Source: the header of `chess.Equations.u1p_calc` gives no literature citation (the v2.1.0 file had no header block at all). One inline comment ties a specific restriction to the Van Gent & Pozueta paper — see below and References.

**Local wave conditions and surf similarity parameter**, computed the same way as in [[Wave Runup Exceedance z1p]] (spectral mean period `Tm-1,0`, here named `Tmm1`):

```
L_m-1,0 = grav · Tmm1² / (2π)
som     = H / L_m-1,0
SSPm    = 1 / Sslp / √som                (surf-similarity parameter)
```

**Friction factor** (same piecewise form as `chess.Equations.z1p_calc`, both call the one shared function `chess.Equations.rock_roughness_influence_factor`):

```
γf = 0.55                              if SSPm ≤ 2
γf = 0.05625·(SSPm − 2) + 0.55         if 2 < SSPm < 10
γf = 1                                  if SSPm ≥ 10

gam_crest = γf                          (duplicate of γf, used as-is in the velocity formula)
```

**Crest velocity:**

```
u1pNum   = √((z1% − Rc) / γf / H)
u1pNum   = 0                            where z1% = 0   (no run-up ⇒ no overtopping flow)

u1pDenom = 1 + 0.1 · wdth / H            (crest-width attenuation term; wdth = crest_width)

u1% = √(grav · H) · 1.7 · √(gam_crest) · u1pNum / u1pDenom
```

**Validity restrictions applied after the fact:**

```
u1% = 0   where (z1% − Rc) < 0            (no overtopping reaching the crest)
u1% = 0   where Rc / H < 0.3              (JAM in-code comment: "from v&P paper" — see References)
u1% = NaN where H < 0                     (applied after the zero rules)
```

The square roots are taken after setting `z1% − Rc < 0` and `H < 0` to NaN, so the output is always real: those entries used to be complex before the zero rules overwrote them.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `wdth` | Structure crest width | m | `structure.crest_width` |
| `Rc` | Freeboard: `crest_elevation − SWL` (or an artificially raised freeboard under a caller's cutoff correction) | m | Passed in by the caller |
| `z1p` (`z1%`) | 1%-exceedance run-up elevation | m | Output of [[Wave Runup Exceedance z1p]], computed immediately before this call |
| `Tmm1` | Spectral mean wave period (`Tm-1,0`) | s | Passed in by the caller |
| `H` | Significant wave height at the structure toe | m | Passed in by the caller |
| `Sslp` | Cotangent of the slope used in the surf-similarity/friction-factor calculation — the seaside slope, at every current call site | — | `structure.seaside_slope` |
| `grav` | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `γf` (`gam_crest`) | Friction factor, computed internally from `SSPm` (same formula as in `chess.Equations.z1p_calc`, from the shared `chess.Equations.rock_roughness_influence_factor`) | — | Computed internally |

## Notes / limitations

- The v3 header documents inputs, outputs and the zero/NaN rules, but still has no author line or citation of its own; the v2.1.0 file had no header at all. Independent verification of authorship is therefore harder than for its sibling `chess.Equations.z1p_calc`.
- The `Rc/H < 0.3` restriction carries an explicit in-code attribution: `%JAM added on 2/23/26 from v&P paper` — i.e., a developer (JAM) added this specific validity guard citing the Van Gent & Pozueta paper. This is the strongest direct evidence in either `chess.Equations.z1p_calc` or `chess.Equations.u1p_calc` tying the run-up/velocity formulation to that source (see References).
- `gam_crest` is set equal to `γf` with no further transformation — the duplicate variable name suggests the code may once have distinguished a separate "crest" friction factor from a general one, but in the current implementation they are identical.
- This function has no independent `config.compute_*` enable flag; it always runs as part of whichever caller invokes it, immediately after that caller's own `chess.Equations.z1p_calc` call.

## References

- No title, author, or year is stated anywhere in `chess.Equations.u1p_calc` itself beyond the inline initialed comment described above.
- Van Gent, M. R. A., and B. Pozueta. 2005. "Rear-Side Stability of Rubble Mound Structures." *Coastal Engineering 2004*, 3481–93. World Scientific Publishing Company. — cited in full by the "RELEVANT PUBLICATIONS" list of the v2.1.0 damage progression code (see [[Leeside Armor Damage Progression LCS CSR]]) and independently corroborated for this specific function by the in-code comment `% from v&P paper` attached to the `Rc/H < 0.3` restriction. This is the best-supported attribution available for `chess.Equations.u1p_calc`, but note it confirms only that one restriction line, not the full velocity formula, as sourced from that paper.
- Van Gent, M., and B. Pozueta. 2004. Cited by title in the header of `chess.Equations.leeside_armor_stone_damage` as *Proc. of Coastal Structures 2003, ASCE, Reston, VA* (see [[Leeside Armor Damage Progression LCS CSR]]) — the same likely lineage, not independently confirmed within `chess.Equations.u1p_calc`.
