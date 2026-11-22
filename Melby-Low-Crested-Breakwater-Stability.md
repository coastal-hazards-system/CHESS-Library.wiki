# Low-Crested Breakwater Stability (Dn50_LCBW / Stability Factor FS_LCBW)

> **Retired (2026-10-30).** The low-crested breakwater structure type (formerly `struc_type = 4`) was removed, together with the `compute_dn50_lcbw` switch and the `Dn50_LCBW` / `FS_LCBW` outputs. A project that still uses the 'Low Crested Breakwater' PSE type stops with an "Unsupported PSE type" error. Low and submerged rubble mound crests are sized by the [[Rubblemound Stability ANN]]. The function file (`melby_low_crested_stability.m`) is not part of the v3 `chess` package; it lives only in the v2 function library (`Structure_Responses/Equations/Retired/`, branch `main`, up to v2.1.0). This page is kept as reference for those versions ([[Migrating from v2]]).

**Source:** `melby_low_crested_stability.m` of the v2 function library (formerly dispatched from the v2 `compute_structure_response.m`); no equivalent in the v3 `chess` package.
**Applied to:** the removed `struc_type = 4` (Low-Crested Breakwater). PROS and DET computed the stone size `Dn50_LCBW`; LCS computed the stability factor `FS_LCBW` for the existing stone.
**Enable flag:** formerly `config.compute_dn50_lcbw` (removed)

## What it models

This is a dual-purpose stability check for a low-crested breakwater (LCBW) crest: given the incident wave height and freeboard, it either (a) estimates the required armor **Dn50** for a design condition (used for PROS/RB sizing, `workflow ≠ 3`), or (b) computes a **stability factor / stability number ratio (FS_LCBW)** for an already-specified stone size, used as a life-cycle stability check when running under the LCS workflow (`workflow = 3`). The function name attributes this to "Melby" via the surrounding code comments in `compute_structure_response.m` ("Melby addition for LCBW"), but the equation file itself carries no header, author, date, or literature citation — the specific academic source (paper/report) for this exact empirical fit could not be confirmed from the code and should be verified independently before being cited externally.

### Conceptual model

- **A crest near the water line.** A low-crested breakwater's crest sits close to SWL, so waves break over and through it instead of running up a tall face. The run-up-based seaside formulas do not apply; the stone size depends on the wave height and on how far the crest is above or below the water.
- **Emergent crest** (`Rc ≥ 0`): a fixed stability number `Ns = Hs/(Δ·Dn50) = 1.5`, so the stone size scales with the wave height only.
- **Submerged crest** (`Rc < 0`): the water over the crest shelters the armor. The `+0.567·Rc` term (negative) reduces the required size the deeper the crest is.
- **Two questions.** PROS and DET ask what stone is needed (`Dn50_LCBW`). LCS asks whether the existing stone (from `seaside_mass`) is enough: `FS_LCBW = Dn50_existing / Dn50_needed`, so `FS > 1` means the stone is larger than needed.
- **Validity.** Only for relative freeboards `−3 ≤ Rc/Dn50 < 2.4` and waves of at least 0.1 m; outside that the result is NaN.

## Conceptual diagram

![Cross-section of a low-crested breakwater with the crest near or below SWL, showing Rc freeboard (which can be negative) and the crest armored/checked with Dn50_LCBW or FS_LCBW](images/lcbw-cross-section.png)

## The equation

Source: no in-file citation; empirical mean-fit coefficients `a = 0.567`, `b = 1.5` are hard-coded with no derivation shown.

**Case 1 — solving for required Dn50 (design/PROS mode, when no existing Dn50 is supplied):**

```
Dn50_0 = (Hsig/Δ + a·Rc) / b                a = 0.567, b = 1.5   (first estimate)
NFB    = Rc / Dn50_0                        (normalized freeboard)

emergent crest  (NFB ≥ 0):  Ns = b              →  Dn50_LCBW = Hsig / (1.5·Δ)
submerged crest (NFB < 0):  Ns = Hsig/(Δ·Dn50_0) →  Dn50_LCBW = Dn50_0 = (Hsig/Δ + 0.567·Rc) / 1.5

Dn50_LCBW is NaN where NFB < -3 or NFB ≥ 2.4, or where Hsig ≤ 0.1
```

**Case 2 — solving for the stability factor (life-cycle/LCS mode, when an existing Dn50 is supplied):**

```
NFB = Rc / Dn50_LCBW
Ns  = Hsig / Δ / Dn50_LCBW                  (stability number for the given stone size)
Ns  = b                                     if NFB ≥ 0 (constrained)

FS_LCBW = Dn50 / (Hsig / Ns / Δ)            (stability factor: ratio of provided stone size
                                              to the size implied by the stability-number relation)
```

In `compute_structure_response.m`, the dispatch logic explicitly distinguishes these two modes:

```
if workflow == 3   % LCS — compute stability factor
    FS_LCBW = melby_low_crested_stability(Hm0, Rc, delta, SDn)     % SDn = existing seaside Dn50, from structure.seaside_mass
else                % PROS/RB — compute required Dn50
    Dn50_LCBW = melby_low_crested_stability(Hm0, Rc, delta, [])
end
```

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hsig` (Hm0) | Zero-moment significant wave height (values below 0.1 m set to NaN) | m | Project forcing |
| `Rc` | Freeboard: `crest_elevation − SWL`, may be negative for a submerged/low crest | m | `structure.crest_elevation`, forcing SWL |
| `Δ` (`delta`) | Armor stone immersed relative density | — | `structure.armor_delta` |
| `Dn50` (input, LCS mode only) | Existing/design seaside armor stone nominal diameter, back-computed from stone mass: `SDn = (seaside_mass / ((1+Δ)·ρw))^(1/3)` | m | `structure.seaside_mass`, `structure.armor_delta`, `config.water_density` |
| `a`, `b` | Empirical mean-fit coefficients | — | Hard-coded in-file: `a = 0.567`, `b = 1.5` |

## Notes / limitations

- **LCS stability factor on a submerged crest.** In LCS mode the stability number for `NFB < 0` is computed from the existing stone itself (`Ns = Hs/(Δ·Dn50)`), so the size it implies equals the existing stone and `FS_LCBW = 1` for every submerged time step. Only emergent time steps give a factor other than 1. Whether this is intended is **under review** with the CHESS team.

- The academic/technical source of this specific empirical fit (the `a = 0.567`, `b = 1.5` coefficients and the Dn50/stability-number relation) is **not identified anywhere in the source file**. It is attributed informally to "Melby" only through comments in the calling function (`compute_structure_response.m`), which describe it as a project-specific ("Midbay") addition rather than citing a publication. Treat the specific literature source as unconfirmed.
- A related, explicitly-cited low-crested formula (Burcharth et al. 2006, Eq. 5, CEM-referenced) exists in a commented-out block inside [[Melby Seaside Armor Stone Stability Dn50]] but is not the active LCBW path — it is not wired into the current dispatch logic.

## References

**No citation found in source.** `melby_low_crested_stability.m` carries no header, license-style comment block, author line, date, or literature reference of any kind — it is the only equation file surveyed across this wiki with zero in-file attribution. The only indication of provenance anywhere in the codebase is informal: `compute_structure_response.m` labels the call site "Melby addition for LCBW" in a code comment, and describes it as a project-specific ("Midbay") fix rather than citing a publication. No author, title, or year can be honestly attributed to this equation from the source alone. If a literature source exists for the `a = 0.567`, `b = 1.5` coefficients, it has not been located in this codebase and should be confirmed independently (e.g., with the original developer) before being cited externally.
