# EurOtop Wave Transmission (Kt)

**Source:** `chess.Equations.eurotop_wave_transmission`, called by `chess.ProtectionSystem.transmitted_wave_height`.
**Applies to:** all structure types. The seaward slope `tan α` is `1/seaside_slope` for levees and rubble mounds; floodwalls have no mound slope, so the hidden-berm value `tan α = 1` is used.
**Enable flag:** `config.compute_wave_transmission`

## What it models

The wave transmission coefficient `Kt` is the ratio of the transmitted wave height (behind/over the structure) to the incident wave height in front of the structure, capturing energy that passes over/through the crest via overtopping (rather than reflecting or breaking on the seaward face). It is most physically meaningful for low-crested or submerged structures where significant wave energy transmits across the crest, with `compute_wave_transmission = 1` it is evaluated for levees and rubble mounds; the response registry (`structure_types [1 3]`) switches it off for floodwalls.

### Conceptual model

- **Energy over the crest.** Waves that are not reflected or broken on the seaward face pass over (and through) the crest and re-form behind it. `Kt = H_transmitted / H_incident`.
- **Freeboard dominates.** `Kt` falls linearly with the relative freeboard `Rc / Hm0`: a high crest transmits little; a crest at or below SWL (`Rc ≤ 0`) transmits a lot.
- **A wide crest dissipates.** The `(B / Hm0)^−0.31` term reduces transmission as the crest gets wider relative to the waves.
- **Surging waves transmit more.** The `1 − exp(−0.5·ξ)` term grows with the breaker parameter: long, surging waves on a steep face carry more energy across than short waves breaking on a gentle face.
- **Bounded** to 0 ≤ Kt ≤ 0.8, and `Kt = 0` when there are no waves.
- **One rough-slope formula for every structure type.** For floodwalls `B` is the wall thickness and `tan α = 1`, so `Kt` there is an approximation from a rubble mound formula, not a vertical wall formulation.
- **Output.** `Hm0t = Kt · Hm0`, the wave height behind the structure, which is what matters for a harbour, a marsh or a shoreline in its lee.

## Conceptual diagram

![Cross-section of a structure with incident wave Hm0 on the seaside, Rc freeboard, crest width B, and the transmitted wave Hm0t on the landward side equal to Hm0 times Kt](images/wave-transmission-cross-section.png)

## The equation

Source: the function header lists three candidate reference formulations — (1) CEM Table VI-5-15, p. VI-5-47; (2) EurOtop II Manual, p. 65, Eq. 4.7; (3) Goda/Ahrens LCS formula, *Random Seas and Design of Maritime Structures*, pp. 150, Eq. 3.60–3.62 — and states that after comparing them against Midbay project data, "Goda and EurOtop seem reasonable, CEM not," and that the code was ultimately reduced to using **only the EurOtop equation**; the CEM, Goda/Ahrens, and several structure-type-specific EurOtop sub-cases remain in the file but are commented out.

**Active formula (general/rough-armored slope form, EurOtop II Eq. 4.7):**

```
L0p = g·Tp² / (2π)
s0p = Hm0 / L0p
ξ   = tan(α) / √(s0p)              (surf similarity parameter; tan α = 1 for Type 2)

RonH = Rc / Hm0
BonH = B / Hm0

Kt = -0.4·RonH + 0.64·BonH^-0.31 · (1 - exp(-0.5·ξ))
```

**Bounds applied after evaluation:**

```
Kt = 0.80   if Kt > 0.80
Kt = 0.00   if Kt < 0
```

With no waves (`Hm0 = 0`, so `s0p = 0`), ξ is left undefined (NaN) rather than divided by zero, and `Kt` is then set to **0** (nothing is transmitted), so `Hm0t = 0`. This is the one wave-driven response that is 0 rather than NaN for a storm without waves ([[Model Conventions]]). With a **dry toe** (`h = SWL − toe_elevation ≤ 0`) `Kt` and `Hm0t` are NaN. In a multi-line transect a dry stage 1 toe gives `Kt = NaN` for stage 2, so stage 2 `Hm0_offshore` and `Hm0_toe` are NaN on those rows.

**Transmitted wave height**, computed by `chess.ProtectionSystem.transmitted_wave_height` (`Hm0_toe.*Kt`; `chess.Model.compute_hydraulic_responses` applies the PROS-RB rule below):

```
Hm0t = Hm0_toe(z = 0) · Kt    (PROS-RB, workflow 1: the no-uncertainty replicate's incident height, times Kt of each replicate)
Hm0t = Hm0_toe · Kt            (DET, LCS, PROS-FB: workflows 2, 3, 4; Hm0_toe is the storm's or the Monte Carlo sample's forcing)
```

`Hm0_toe` is the incident wave height depth limited at the toe ([[Model Conventions]]); `Kt` is also computed from `Hm0_toe`. In PROS-RB the z = 0 column replaces the former `Hm0_no_rep` field, which was the offshore height, not depth limited. The PROS-RB `SWL`, `Tp` and `Hm0_offshore` forcing hazard curves use the same z = 0 column; the `Hm0_toe` forcing curve, like `Hm0t`, is fitted from its replicates ([[CHESS PROS]]).

`compute_wave_transmission = 1` works on its own: a PSE with wave transmission as its only response returns `Kt`/`Hm0t` (earlier versions returned no responses in that case).

**Multi-line transects.** The same formula couples a multi-line transect: the waves reaching a stage 2 structure are `Hm0_toe × Kt` of the stage 1 rubble mound, computed with stage 1's geometry for every replicate, life-cycle row and time step (the stage 1 forcing of `chess.Model`, built with the stage 1 `transmitted_wave_height`; `chess.Model.couple_to_stage1` links the two runs). The stage 1 alternative always computes `Kt`/`Hm0t`. See [Multi-line transects](Model-Conventions#multi-line-transects).

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Incident zero-moment significant wave height at the toe (depth limited) | m | Project forcing `Hm0_toe` |
| `Tp` | Peak wave period | s | Project forcing |
| `Rc` | Freeboard: `crest_elevation − SWL` | m | `structure.crest_elevation`, forcing SWL |
| `B` | Crest width | m | `structure.crest_width` |
| `tan(α)` | Tangent of seaward slope (`1/seaside_slope`); `1` for floodwalls (Type 2, no mound slope; the hidden-berm value) | — | `structure.seaside_slope` |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |

## Notes / limitations (from in-code comments)

- The commented-out alternative branches (vertical wall via Goda/Alberti et al.; conventional rubblemound and reef forms per CEM; Goda LCS effective-width form) are documented in the file but **not active** in the current dispatch — only the general EurOtop rough-slope formula runs.
- The commented-out code also notes an oblique-wave attenuation term (`Kt = 0` for `|β| > 0.70` rad) that is likewise inactive; wave obliquity is not applied to the active `Kt` calculation.
- No structure-type switch is exercised at runtime — the same formula is applied regardless of `struc_type`, aside from the `tan α = 1` used for floodwalls, which have no mound slope.

## References

The function header lists three candidate formulations that were compared during development; only the second is active in the current dispatch (see The equation), but all three are recorded here since the file cites them as the basis for the comparison:

- EurOtop. Cited in-code as "**EurOtop II Manual** pg 65, Eq 4.7" — this is presumed to be the same document cited elsewhere in this library as *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual* (2018) — see the References section on [[EurOtop Wave Runup R2p]] — but this file refers to it as "EurOtop II" without restating the year, so the exact edition intended is not independently confirmed to be the 2018 manual from this file alone.
- U.S. Army Corps of Engineers (USACE). *Coastal Engineering Manual (CEM)*, EM 1110-2-1100. Washington, DC: USACE. Cited in-code as "CEM Table VI-5-15, pg VI-5-47." Per the file's own comparison notes, the developer found this formulation "not reasonable" against Midbay project data and it is not active in the current dispatch. No specific CEM publication date/part printing is stated in-file.
- Goda, Y. *Random Seas and Design of Maritime Structures.* Cited in-code as "Goda LCS (originally from Goda and Ahrens) pg 150, Eq 3.60–3.62, Random Seas and Design of Maritime Structures" — no year or publisher given in this file. This book is commonly published by World Scientific (originally 1985, revised 2000 2nd edition); the specific edition/year is not stated in-file and is not confirmed here. Not active in the current dispatch. See also the related, separately-sourced "Goda, 1995" breaker-formula citation discussed on [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] and [[Damaging Depth]] — the file does not tie these two Goda citations together, so they are documented as distinct, unconfirmed-to-be-identical sources.
