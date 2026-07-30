# Structure Response Equations

StormSim computes coastal structure responses (run-up, overtopping, wall pressures, armor stone stability, damage progression, etc.) from two distinct code paths:

1. **`compute_structure_response.m`** — the per-timestep/per-storm response dispatcher used by the **PROS** (workflow 1/2), **PROS-FB** (workflow 4), and **LCS** (workflow 3, hydrodynamic response step) workflows. It is gated by `config.struc_type` (`1`=Levee, `2`=Floodwall, `3`=Rubblemound, `4`=Low-Crested Breakwater) and by a set of per-equation `config.compute_*` boolean switches.
2. **`stormsim_csr_dpa.m`** (StormSim Coastal Structure Reliability — Damage Progression Analysis) — the LCS life-cycle armor damage accumulation path for Type 3 (Rubblemound) structures, activated by `config.csr_call_dpa`. This is a distinct workflow from (1): it tracks cumulative armor damage number `S` storm-by-storm across simulated life cycles rather than computing a single-storm/single-timestep response.

Each equation below has its own page with a conceptual diagram, the governing formula(s) as implemented in the source, and a parameter table tracing each symbol back to `config`/`structure`/forcing data.

## PROS / RB Response Dispatch (`compute_structure_response.m`)

| Page | Response | Applies to (`struc_type`) | Enable flag |
|---|---|---|---|
| [[EurOtop Wave Runup R2p]] | 2% wave run-up height (R2%) | 1 (Levee), 3 (Rubblemound), 4 (LCBW) | `config.compute_r2p` |
| [[EurOtop Overtopping Discharge q]] | Mean overtopping discharge rate per unit crest length | 1, 2 (Floodwall), 3, 4 | `config.compute_q` (also forced on by `compute_nappe`) |
| [[EurOtop Overtopping Discharge Volume Q vol]] | Cumulative overtopping volume per unit crest length over a storm/timeseries | 1, 2, 3, 4 (RB workflows only) | `config.compute_q_vol` |
| [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] | Wave-induced hydrodynamic/hydrostatic pressure distribution on a vertical wall (P1, P2, P3) and uplift (Pu) | 2 (Floodwall) | `config.compute_p1`, `config.compute_p2_p3` |
| [[Floodwall Nappe Flow Response]] | Geometry, velocity, and impact force of the overtopping jet ("nappe") landing behind a floodwall | 2 (Floodwall) | `config.compute_nappe` |
| [[Melby Seaside Armor Stone Stability Dn50]] | Required seaside armor stone nominal diameter (Dn50) for a target damage level S | 3, 4 | `config.compute_dn50_seaside` |
| [[Van Gent Leeside Armor Stone Stability Dn50]] | Required leeside (rear-side) armor stone nominal diameter (Dn50) | 3 | `config.compute_dn50_leeside` |
| [[Submerged Armor Stone Stability Dn50]] | Armor stone sizing correction when the structure crest is submerged (Rc < 0) | 3, 4 | `config.compute_dn50_submerged` |
| [[Melby Low Crested Breakwater Stability]] | Low-crested breakwater (LCBW) armor stone size or stability factor (FS) | 4 (and Type 3 toe berms when `compute_dn50_lcbw=1`) | `config.compute_dn50_lcbw` |
| [[EurOtop Wave Transmission Kt]] | Wave transmission coefficient (Kt) and transmitted wave height behind the structure | 1, 3, 4 (and 2 with tan α = 0) | `config.compute_wave_transmission` |
| [[Damaging Depth]] | Damaging depth: total water column from grade to the controlling wave crest | All | `config.compute_damaging_depth` |

## LCS Coastal Structure Reliability — Damage Progression (`stormsim_csr_dpa.m`)

| Page | Response | Applies to | Enable flag |
|---|---|---|---|
| [[Seaside Armor Damage Progression LCS CSR]] | Incremental/cumulative seaside armor damage number S(t) across a simulated life cycle | 3 (Rubblemound) | `config.csr_call_dpa` |
| [[Leeside Armor Damage Progression LCS CSR]] | Incremental/cumulative leeside (rear-side) armor damage number S(t) across a simulated life cycle | 3 (Rubblemound) | `config.csr_call_dpa` |

These two damage-progression equations reuse the same underlying Melby momentum-flux (seaside) and Van Gent & Pozueta rear-side (leeside) stability formulations as the PROS Dn50 pages above, but solve them "in reverse" — given a fixed existing stone size (`structure.seaside_mass` / `structure.leeside_mass`), they solve for the damage number S produced by each storm and accumulate it, timestep by timestep, life cycle by life cycle, optionally applying structure repairs (`config.csr_apply_structure_repair`) when a limit state is exceeded.

## Leeside helper equations (shared by both dispatch paths)

These two functions have no `config.compute_*` enable flag of their own — they run as helper building blocks wherever their caller runs — but each has its own page because both the Van Gent Dn50 equation and the CSR-DPA leeside damage equation depend on them. All current callers pass the **seaside slope** into these helpers (an earlier version of the CSR-DPA leeside damage function passed the leeside slope here instead; that inconsistency was fixed in commit `c639475`, "Fixed missing seaward slope input for z1% & u1%"):

| Page | Response | Applies to | Called from |
|---|---|---|---|
| [[Wave Runup Exceedance z1p]] | 1%-exceedance run-up elevation (z1%) | 3 (Rubblemound) | [[Van Gent Leeside Armor Stone Stability Dn50]], [[Leeside Armor Damage Progression LCS CSR]], `stormsim_csr_dpa.m`'s own diagnostic-only pre-loop computation — all three pass the seaside slope |
| [[Crest Velocity Exceedance u1p]] | 1%-exceedance crest overtopping velocity (u1%) | 3 (Rubblemound) | Same three call sites as z1p, immediately after each one's `z1p_calc` call |

## Shared building blocks

A few other helper routines are reused across nearly all of the pages above and are noted on each page rather than documented separately:

- **`wavnum1_VG.m`** — solves the linear (Airy) wave theory dispersion relation for wave number `k`, with an explicit estimate per Guo (2002), *"Simple and explicit solution of wave dispersion equation,"* Coastal Engineering, Vol 45, No. 2, pp 71–74. Used wherever a local wavelength/wave number is needed (Melby stability equations, Goda pressures).
- **`call_eurotop_ifactors.m`** — computes the EurOtop influence factors (`gamma_f` roughness, `gamma_beta` obliquity, `gamma_b` berm, `gamma_v`/`gamma_star` wall-on-slope) consumed by the run-up/overtopping equations.
