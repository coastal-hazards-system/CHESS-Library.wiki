# EurOtop Wave Transmission (Kt)

**Source:** `StormSim_Library/Structure_Reponses/Equations/eurotop_wave_transmission.m`, dispatched from `compute_structure_response.m`.
**Applies to:** All structure types where the `slope` variable is defined (`struc_type` 1, 3, 4); for Type 2 (Floodwall) the seaward slope term `tan α` is forced to `0` because no `slope` variable exists for a vertical wall.
**Enable flag:** `config.compute_wave_transmission`

## What it models

The wave transmission coefficient `Kt` is the ratio of the transmitted wave height (behind/over the structure) to the incident wave height in front of the structure, capturing energy that passes over/through the crest via overtopping (rather than reflecting or breaking on the seaward face). It is most physically meaningful for low-crested or submerged structures where significant wave energy transmits across the crest, but as implemented it is evaluated generally for any structure type with `compute_wave_transmission = 1`.

## Conceptual diagram

```
      Hm0 (incident)  ▶▶▶▶▶▶▶
                             ╲
                              ╲          Rc (freeboard)
                               ╲        ▲
      SWL ══════════════════════╪════════╪══════════            Hm0t (transmitted)
      ~~~~~~~~~~~~~~~~~~~~~~~~╲          │                       ▶▶▶▶▶▶
                                ╲ tan α   ▼         B (crest width)
       toe ──────────────────────■───────┴────────────■───────
                            seaside slope        crest        Hm0t = Hm0 · Kt
```

## The equation

Source: the function header lists three candidate reference formulations — (1) CEM Table VI-5-15, p. VI-5-47; (2) EurOtop II Manual, p. 65, Eq. 4.7; (3) Goda/Ahrens LCS formula, *Random Seas and Design of Maritime Structures*, pp. 150, Eq. 3.60–3.62 — and states that after comparing them against Midbay project data, "Goda and EurOtop seem reasonable, CEM not," and that the code was ultimately reduced to using **only the EurOtop equation**; the CEM, Goda/Ahrens, and several structure-type-specific EurOtop sub-cases remain in the file but are commented out.

**Active formula (general/rough-armored slope form, EurOtop II Eq. 4.7):**

```
L0p = g·Tp² / (2π)
s0p = Hm0 / L0p
ξ   = tan(α) / √(s0p)              (surf similarity parameter; tan α = 0 forced for Type 2)

RonH = Rc / Hm0
BonH = B / Hm0

Kt = -0.4·RonH + 0.64·BonH^-0.31 · (1 - exp(-0.5·ξ))
```

**Bounds applied after evaluation:**

```
Kt = 0.80   if Kt > 0.80
Kt = 0.00   if Kt < 0
```

**Transmitted wave height**, computed back in `compute_structure_response.m` after `Kt`:

```
Hm0t = Hm0_no_rep · Kt        (PROS/RB workflows 1, 2, 4 — Hm0 before storm replication/expansion)
Hm0t = Hm0 · Kt                (LCS workflow 3, deterministic single-realization calculation)
```

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Incident zero-moment significant wave height | m | Project forcing |
| `Tp` | Peak wave period | s | Project forcing |
| `Rc` | Freeboard: `crest_elevation − SWL` | m | `structure.crest_elevation`, forcing SWL |
| `B` | Crest width | m | `structure.crest_width` |
| `tan(α)` | Tangent of seaward slope (`1/seaside_slope`); forced to `0` if no slope is defined (Type 2) | — | `structure.seaside_slope` |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |

## Notes / limitations (from in-code comments)

- The commented-out alternative branches (vertical wall via Goda/Alberti et al.; conventional rubblemound and reef forms per CEM; Goda LCS effective-width form) are documented in the file but **not active** in the current dispatch — only the general EurOtop rough-slope formula runs.
- The commented-out code also notes an oblique-wave attenuation term (`Kt = 0` for `|β| > 0.70` rad) that is likewise inactive; wave obliquity is not applied to the active `Kt` calculation.
- No structure-type switch is exercised at runtime — the same formula is applied regardless of `struc_type`, aside from the `tan α = 0` fallback for structures without a defined slope.
