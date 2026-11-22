# 1%-Exceedance Wave Run-up (z1%)

**Source:** `chess.Equations.z1p_calc`, called from `chess.Equations.stone_size_validity` ([[Rubblemound Stability ANN]]: the leeside no-overtopping rule, for the ANN and the legacy equations), `chess.Equations.leeside_armor_stone_damage` ([[Leeside Armor Damage Progression LCS CSR]]), `chess.Equations.leeside_stability_margin` (LCS Peaks leeside limit state) and `chess.ProtectionSystem.RubbleMound.leeside_crest_velocity` (the run-up and crest velocity reported in the LCS diagnostics, a separate computation per life cycle row).
**Applies to:** `struc_type = 3` (Rubblemound) only — this is a helper function used exclusively within the leeside/LCS-CSR family of equations, not a response of its own in `chess.Model.compute_hydraulic_responses`. (`chess.Equations.van_gent_Dn50_leeside_stability` also calls it when `dn50_use_legacy_model = 1`.)
**Enable flag:** None of its own; it runs whenever its caller runs (`config.compute_dn50_leeside` for the ANN leeside cut-off, or `config.csr_call_dpa = 1` for the CSR-DPA path; it defaults to `0`, and the DPA runs only for LCS Rubble Mound Timeseries runs).

## What it models

`chess.Equations.z1p_calc` computes the run-up elevation exceeded by only 1% of the incident wave crests climbing a structure slope — a stricter (higher, less frequently exceeded) exceedance level than the 2%-exceedance run-up computed by [[EurOtop Wave Runup R2p]]. It is not dispatched as a stand-alone structure response; it exists purely as a shared building block feeding the leeside stability/damage equations, which need the 1%-exceedance run-up (and, downstream, the 1%-exceedance crest velocity from [[Crest Velocity Exceedance u1p]]) to determine whether overtopping flow reaches far enough up the slope to cross the crest and attack the leeside armor.

**All callers pass the seaside slope.** The function itself takes a single generic slope argument (`Sslp` in its own signature) and has no opinion on which physical slope that represents — it is the caller's responsibility to supply the right one, and all call sites in the library supply the **seaside** slope (`seaside_slope`), consistent with the run-up physically occurring on the wave-facing side of the structure:

- `chess.Equations.stone_size_validity` (the Dn50 validity rules of the ANN and of the legacy equations, [[Rubblemound Stability ANN]]) passes the seaside slope (`seaside_slope`, with `Tm-1,0`); the leeside Dn50 is NaN where `z1% − Rc < 0`.
- `chess.Equations.leeside_stability_margin` (the LCS Peaks leeside limit state, from `chess.Model.LifeCycle.armor_reliability`) passes the seaside slope; it carries no copy of the run-up.
- `chess.Equations.van_gent_Dn50_leeside_stability` (legacy Dn50 option, `dn50_use_legacy_model = 1`) passes the seaside slope.
- `chess.Equations.leeside_armor_stone_damage` passes the seaside slope (fixed in commit `c639475`, "Fixed missing seaward slope input for z1% & u1%" — an earlier version of this function passed the leeside slope here instead, which was inconsistent with the other two callers; see [[Leeside Armor Damage Progression LCS CSR]]).
- `chess.ProtectionSystem.RubbleMound.leeside_crest_velocity` (the diagnostic-only run-up and crest velocity of the LCS life cycles) passes the seaside slope.

### Conceptual model

- **A rarer run-up for a harder load.** Rear-side damage is driven by the few largest overtopping waves, so the leeside equations use the run-up exceeded by 1% of waves rather than the 2% of [[EurOtop Wave Runup R2p]].
- **Breaking type sets the run-up.** It grows linearly with the Iribarren number `ξ` for breaking waves (`ξ ≤ 1.76`) and levels off towards `5.1·H` for surging waves.
- **Rough slopes.** A built-in roughness factor for rock (`γf` from 0.55 for breaking waves to 1.0 for `ξ ≥ 10`) replaces the input `roughness_ifactor`, because rock armor dissipates breaking waves much more than surging ones.
- **Low freeboard.** For `Rc < 0.6 m` the run-up is set to 0, outside the formula's range; the rear-side load then comes from the overflow regime, which these equations do not model.

## Conceptual diagram

![Cross-section of a sloped structure showing SWL, Rc freeboard, toe and crest elevations, crest width, incident wave forcing, and the z1% run-up point on the slope (with the Rc < 0.6 freeboard restriction noted)](images/z1p-runup-cross-section.png)

## The equation

Source: the function header attributes original authorship to Jeff Melby (April 2009), "updated by JAM on 2-10-12 to use van Gent equations." No specific paper title or year is given in the file itself for the run-up formulation — see References for what can and cannot be confirmed.

**Local wave conditions and surf similarity parameter**, based on the spectral mean period `Tm-1,0` (input `Tmm1`; every call site passes the spectral period `Tp/1.1`):

```
L_m-1,0 = g · Tm-1,0² / (2π)
s_m-1,0 = H / L_m-1,0
SSPm    = 1 / Sslp / √(s_m-1,0)          (Iribarren / surf-similarity parameter)
```

**Empirical constants:**

```
c0 = 1.45
c1 = 5.1
c2 = 0.25 · c1² / c0
pR = 0.5 · c1 / c0
```

**Roughness/friction coefficient** (rubble-mound specific, piecewise in the surf-similarity parameter; computed by `chess.Equations.rock_roughness_influence_factor`, the single source shared with [[Crest Velocity Exceedance u1p]]):

```
γf = 0.55                              if SSPm ≤ 2
γf = 0.05625·(SSPm − 2) + 0.55         if 2 < SSPm < 10
γf = 1.0                               if SSPm ≥ 10

γβ = 1.0                                (wave-obliquity reduction factor — hard-coded to no reduction)
γ  = γf · γβ
```

**Run-up (piecewise in the surf-similarity parameter relative to `pR`):**

```
z1% = γ · H · (c1 − c2 / SSPm)          if SSPm > pR
z1% = γ · H · c0 · SSPm                  if SSPm ≤ pR
```

**Freeboard restriction:**

```
z1% = 0   where Rc < 0.6
z1% = NaN where H < 0           (set before the square root, so the output is always real)
```

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `H` | Significant wave height at the structure toe | m | Passed in by the caller (`Hsig`/`Hm0`/`H` depending on the caller) |
| `Tmm1` (`Tm-1,0`) | Spectral mean wave period | s | Passed in by the caller, already converted to `Tm-1,0` before this call |
| `Rc` | Freeboard: `crest_elevation − SWL` (or an artificially raised freeboard if the caller applies a cutoff correction) | m | Passed in by the caller |
| `Sslp` | Cotangent of the slope used in the surf-similarity parameter — the seaside slope, at every current call site (see What it models) | — | `structure.seaside_slope` |
| `grav` | Gravitational acceleration | m/s² | `config.gravity_constant` |
| `γf` | Roughness/friction coefficient (rubble-mound specific, computed internally from `SSPm`) | — | `chess.Equations.rock_roughness_influence_factor` — **not** the same `chess.Equations.surface_roughness_influence_factor` roughness factor used by the EurOtop run-up/overtopping pages |
| `γβ` | Wave-obliquity reduction factor | — | Hard-coded to `1.0` (no reduction) inside this function |

## Notes / limitations

- **Header.** The v2.1.0 header of this function was stale (it called the period input `Tp`, the output `z2` and listed a `gamma_R` input that does not exist). The v3 header documents the real inputs: `Tmm1` is the spectral period `Tm-1,0`, the output is the 1% run-up.
- The roughness coefficient `γf` computed here is specific to this function (piecewise-linear in the surf-similarity parameter) and is a separate code path from the EurOtop influence factors (`chess.Equations.*_influence_factor`) used elsewhere in the library (e.g., [[EurOtop Wave Runup R2p]], [[EurOtop Overtopping Discharge q]]) — the two should not be assumed to produce the same value for the same physical slope.
- This function has no independent `config.compute_*` enable flag; it always runs as part of whichever caller invokes it.

## References

- Melby, J. A. Author attribution and April 2009 date per the in-code header of `chess.Equations.z1p_calc`. Title/publication not stated in the file.
- **Attribution gap:** the file's only indication of a literature source is the header comment "updated by JAM on 2-10-12 to use van Gent equations" — no specific Van Gent paper (title or year) is named. Given that this function is used exclusively by the leeside/Van Gent & Pozueta family of equations elsewhere in the library (see [[Van Gent Leeside Armor Stone Stability Dn50]] and [[Leeside Armor Damage Progression LCS CSR]], which cite Van Gent, M. R. A., and B. Pozueta. 2004/2005 by title), it is plausible the run-up formulation here originates from the same Van Gent body of work, but this is inference from context, not a confirmed in-file citation — treat any specific paper attribution for this function's run-up formula as unconfirmed.
