# Submerged Armor Stone Stability (Dn50)

**Source:** `StormSim_Library/Structure_Reponses/Equations/submerged_stone_armor_stability.m`, dispatched from `compute_structure_response.m` as a correction step applied after [[Melby Seaside Armor Stone Stability Dn50]] and [[Van Gent Leeside Armor Stone Stability Dn50]].
**Applies to:** `struc_type = 3` (Rubblemound). Called for both the seaside and leeside Dn50 responses whenever the crest is submerged.
**Enable flag:** `config.compute_dn50_submerged` (applies the correction only where `Rc < 0` — the emergent-crest Dn50 from the Melby/Van Gent equations is left unchanged elsewhere).

## What it models

The seaside (Melby) and leeside (Van Gent) armor stability formulas are only valid for an **emergent** crest (positive freeboard). When the crest is submerged (`Rc < 0`), armor stones on top of and immediately behind the crest experience a fundamentally different, depth-limited flow regime (a spectral/overflow-driven stability problem), and typically require **larger** stone sizes than the emergent formulas would predict. This equation replaces the emergent-crest Dn50 with a submerged-crest estimate wherever `Rc < 0`, following the spectral stability number (Ahrens) approach referenced in CEM Table VI-5-25.

## Conceptual diagram

![Cross-section of a fully submerged rubblemound crest below SWL, showing overflow across the crest, Rc less than zero, total water depth h, crest height hc above the seabed, and armor sized for depth-limited submerged flow](images/submerged-armor-cross-section.png)

## The equation

Source: in-code comments state the routine "follows the vdM [van der Meer] and Daemen 1994 paper" for a "spatially continuous computational approach for leeside and low-crested-submerged armor," and that the submerged-armor sizing "comes from the so-called spectral stability number (Ahrens) ... CEM Table VI-5-25." A revision note (JAM, 2/18/26 and 4/9/26) records that an earlier low-crested formula from CEM Table VI-5-24 was deliberately removed because it produced a large discontinuity in stone size at SWL.

**Local wave conditions (from linear dispersion relation, `wavnum1_VG`):**

```
kp = wave number at Tp
Lp = 2π / kp
sp = Hs / Lp                      (local wave steepness based on Tp)
```

**Submerged stone size (rearranged spectral-stability-number relation, CEM Table VI-5-25):**

```
aux1 = min( hc / (h · (2.1 + 0.1·S)) , 1 )        (capped so ln(aux1) stays ≤ 0)

Dn50_sub = -0.14 · Hs / Δ / sp^(1/3) / ln(aux1)
```

The submerged value `Dn50_sub` replaces the emergent-crest `Dn50` (passed in from the Melby or Van Gent equation) only where `Rc < 0`; a companion flag `Dn50_tag = (Rc < 0)` records which entries were overridden.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hs` (Hm0) | Zero-moment significant wave height (values below 0.1 m are set to NaN to avoid errant spikes) | m | Project forcing |
| `Tp` | Peak wave period | s | Project forcing |
| `h` | Total water depth (used as `depth` in the call, i.e. water depth referenced to the structure toe) | m | Forcing SWL minus `structure.toe_elevation` |
| `hc` | Structure crest height above the seabed (passed as `crest_elev` at the call site) | m | `structure.crest_elevation` |
| `Rc` | Freeboard: `crest_elevation − SWL` — determines which entries get the submerged correction | m | `structure.crest_elevation`, forcing SWL |
| `S` | Damage limit state (seaside `structure.seaside_design_S` or leeside `structure.leeside_design_S`, depending on which Dn50 is being corrected) | — | `config.seaside_design_S` / `config.leeside_design_S` |
| `Δ` (`delta`) | Armor stone immersed relative density | — | `structure.armor_delta` |
| `Dn50` (input) | Emergent-crest stone size to be overridden where submerged | m | Output of [[Melby Seaside Armor Stone Stability Dn50]] or [[Van Gent Leeside Armor Stone Stability Dn50]] |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |

## Notes / limitations (from in-code comments)

- An "emergent but low-crested" adjustment (Van der Meer & Daemen Eq. 8/10, reduction factor `fi`) is present in the file but commented out — "This didn't work well so it is not implemented."
- The 2/18/26 revision explicitly removed a previously-implemented CEM Table VI-5-24 low-crested formula due to a discontinuity artifact at SWL — flagged here as a recent, deliberate change to the stability approach for submerged/low-crested armor.
- This function is the same one invoked from within the [[Melby Seaside Armor Stone Stability Dn50]] and [[Van Gent Leeside Armor Stone Stability Dn50]] response chains in `compute_structure_response.m` — it does not have its own standalone `config.compute_*` flag beyond `compute_dn50_submerged`, which gates both seaside and leeside submerged corrections.

## References

- van der Meer, J. W., and I. F. R. Daemen. 1994. Cited in-code only as "the vdM and Daemen 1994 paper" (and, per-equation, "Equation 8/10/11 in v&D paper") — no title or journal is given anywhere in `submerged_stone_armor_stability.m`. The submerged-stone-size formula (`Dn50_sub`) is stated in-code to be a rearrangement of that paper's Equation 11. The commonly cited paper matching this description and date is "Stability and Wave Transmission at Low-Crested Rubble-Mound Structures," *Journal of Waterway, Port, Coastal, and Ocean Engineering* (ASCE) 120(1): 1–19 — supplied here from general literature knowledge, **not confirmed by the source file itself**, which gives only the author-abbreviation-plus-year shorthand.
- U.S. Army Corps of Engineers (USACE). *Coastal Engineering Manual (CEM)*, EM 1110-2-1100. Washington, DC: USACE. In-code comments cite the active submerged-armor formula to "CEM Table VI-5-25" (spectral/Ahrens stability number) and note that a previously active **CEM Table VI-5-24** low-crested formula was deliberately removed (JAM revision, 2/18/26–4/9/26) due to a discontinuity artifact at SWL. No specific CEM publication date/part printing is stated in-file — see the same caveat on [[Goda Vertical Wall Pressures P1 P2 P3 Pu]].
