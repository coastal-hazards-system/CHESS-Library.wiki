# EurOtop Overtopping Discharge (q)

**Source:** `CHESS_Library/Structure_Responses/Equations/Overtopping/Eurotop_r2p_q_Final.m` (dispatched from `compute_structure_response.m`)
**Applies to:** All structure types — `struc_type` 1 (Levee), 2 (Floodwall), 3 (Rubblemound), each with a different sub-formula.
**Enable flag:** `config.compute_q` (forced to `1` at runtime whenever `config.compute_nappe = 1` or `config.compute_q_vol = 1`, since the nappe response and the volume both need a discharge rate to work with — see [[Floodwall Nappe Flow Response]])

## What it models

The mean overtopping discharge rate per unit crest length (`q`) quantifies the average volume of water passing over a structure crest per second, per meter of crest length, under a given quasi-stationary sea state. It is the primary overtopping hazard metric and also the input needed to compute cumulative overtopping volume (see [[EurOtop Overtopping Discharge Volume Q vol]]) and the floodwall nappe jet response (see [[Floodwall Nappe Flow Response]]).

### Conceptual model

- **Two sources of water.** `q = q_wave + q_overflow`. Wave overtopping happens whenever run-up reaches past the crest, and decays exponentially with the relative freeboard `Rc / Hm0`. Overflow happens only when the SWL is above the crest (`Rc < 0`); the crest then acts as a broad-crested weir.
- **Submerged crest.** For `Rc < 0` the wave term uses `Rc = 0` (the most overtopping waves can produce) and the overflow term is added on top.
- **The face decides the formula.** Sloping faces (levee, rubble mound) use the run-up-based EurOtop slope formulas; floodwalls use the vertical wall formulas, choosing between deep water at the wall (`h/Hm0 > 4`, Eq. 7.1) and an influencing foreshore (Eq. 7.5), with `h = SWL − wall_bottom_elevation`.
- **Rough, permeable mounds overtop less.** For rubble mounds the roughness factor in the overtopping formula is `γf_orBB`: 0.6 for a permeable core (`cem_P > 0.1`), 1 for an impermeable one, blended towards 1 for surging waves (5 < ξ < 10). The roughness input `roughness_ifactor` does not enter the rubble mound overtopping rate outside that ξ range.
- **Very small rates are zero.** `q_wave < 10⁻⁶ m³/s per m` is set to 0.
- **No waves.** With `Hm0 = 0`, `q` is NaN unless the crest is overflowing, where `q = q_overflow`. With a dry toe `q` is NaN.
- **What `q` means.** A mean rate over the sea state: individual waves deliver far larger volumes in a few seconds.

## Conceptual diagram

![Cross-section of a sloped structure showing SWL, Rc freeboard, toe and crest elevations, incident wave forcing, and the overtopping jet arcing over the crest to the landward side with discharge rate q](images/eurotop-q-cross-section.png)

For a negative freeboard (submerged crest, `Rc < 0`) the structure is treated as a broad-crested weir and an unconditional overflow discharge is added regardless of wave action.

## The equation

Source: EurOtop — *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual*, August 2018 (cited in the function header).

**Overflow term (all structure types), for Rc < 0 — EurOtop Eq. 5.20 (weir formula):**

```
q_overflow = 0.54 · √(g · |Rc|³)          (Rc < 0 only; else 0)
```

**Levee / embankment (`struc_type = 1`), gentle slopes (2 ≤ cot α ≤ 9.99)** — EurOtop Eq. 5.10/5.11:

```
q_a   = √(g·Hm0³) · 0.023 / √(1/cot α) · γb · ξ_m-1,0 · exp( −(2.70 · Rc / (ξ_m-1,0 · Hm0 · γb · γf · γβ · γv))^1.3 )
q_max = √(g·Hm0³) · 0.090 · exp( −(1.50 · Rc / (Hm0 · γf · γβ · γ*))^1.3 )
q_wave = min(q_a, q_max)
```

**Levee / embankment, steep slopes (0.1 < cot α < 2)** — EurOtop Eq. 5.18 (smooth slopes only; empirical coefficients `a`, `b` include a Monte-Carlo perturbation term drawn from a normal distribution, `randn`, representing model uncertainty on the coefficients):

```
a = (0.09 − 0.01·(2 − cot α)^2.1) · (1 + 0.15·N(0,1))
b = min(1.5 + 0.42·(2 − cot α)^1.5 , 2.35) · (1 + 0.10·N(0,1))
q_wave = √(g·Hm0³) · a · exp( −(b · Rc / (Hm0 · γβ))^1.3 )
```

**Floodwall / vertical wall (`struc_type = 2`)** — EurOtop Eq. 7.1 (non-impulsive, no foreshore influence, when submergence ratio `(SWL − wall_toe)/Hm0 > 4`) or Eq. 7.5 (impulsive/foreshore-affected conditions otherwise):

```
q_wave = √(g·Hm0³) · 0.047 · exp( −(2.35 · Rc / Hm0)^1.3 )              [Eq. 7.1, deep toe]
q_wave = √(g·Hm0³) · 0.050 · exp( −2.78 · Rc / Hm0 )                    [Eq. 7.5, shallow/impulsive toe]
```

**Rubblemound (`struc_type = 3`)** — EurOtop Eq. 6.5, with the roughness/berm influence factor `γf_orBB` adjusted for berm width (Eq. 6.11) and surf similarity (Eq. 6.7), and capped at 0.6 for permeable structures (`P > 0.1`):

```
q_wave = √(g·Hm0³) · 0.090 · exp( −(1.50 · Rc / (Hm0 · γf_orBB · γβ))^1.3 )
```

**Total discharge (all types):**

```
q = q_wave + q_overflow
```

Values below 10⁻⁶ or NaN are floored to 0; the response is set to NaN wherever the forcing is invalid (`Hm0 ≤ 0`, `Tm-1,0 ≤ 0`, or NaN inputs), except where an overflow-only discharge still applies. A storm without a water level carries `SWL = NaN` from the storm database curation (SWL ≤ -100 m, [[Model Inputs]]). A dry toe (`SWL − toe_elevation ≤ 0`, for a floodwall the wall toe) sets `q` and `q_wave_ot` to NaN.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Hm0` | Zero-moment significant wave height at the structure toe | m | Project forcing |
| `Tm-1,0` | Spectral mean wave period (`Tp/1.1`) | s | Derived from `project_forcing.Tp` |
| `Rc` | Freeboard: `crest_elevation − SWL`, the same for every structure type. For Type 2 the wall bottom enters only through the toe depth `SWL − wall_bottom_elevation` (choice between Eq. 7.1 and 7.5) | m | `structure.crest_elevation`, forcing SWL |
| `cot(α)` | Cotangent of seaward slope (not used for Type 2) | — | `structure.seaside_slope` |
| `γf`, `γβ`, `γb`, `γv`, `γ*` | EurOtop influence factors (roughness, obliquity, berm, wall-on-slope, wall-on-levee). `γv` and `γ*` enter only the levee branch (Eqs. 5.10 and 5.11), where they are ones; they do not affect floodwall results | — | `call_eurotop_ifactors.m`, seeded from `config.roughness_ifactor` and geometry |
| `P` | Notional permeability coefficient (caps `γf_orBB` at 0.6 when `P > 0.1`) | — | `structure.cem_P` (from `config.cem_P`), Type 3 only |
| `wall_bottom_elev` / `wall_toe` | Elevation of the floodwall base | m, datum | `structure.wall_bottom_elevation` (Type 2 only) |
| `g` | Gravitational acceleration | m/s² | `config.gravity_constant` |

## Output units

`q` is in **m³/s per m** of crest. The EurOtop formulas (`√(g·Hm0³)·coefficient`) give SI units directly and no conversion is applied anywhere downstream: the hazard curve labels use m³/s per m (`response_library_headers.m`, which reads the label and unit from the response registry, [[Model Architecture]]; the axis label reads `q [$m^3$/s per m]`), and [[Floodwall Nappe Flow Response]] uses `q` as m³/s per m. The `[cm./s./m]` in the `Eurotop_r2p_q_Final.m` header docstring is out of date.

## Stored outputs

Only `q` (total) and `q_wave_ot` (wave overtopping only, `q_wave` above) are stored responses. `q_overflow` is an internal term of `Eurotop_r2p_q_Final.m` (`q = q_wave_ot + q_overflow`): it is not a response, has no label, hazard curve or plot, and `response_library_headers('q_overflow')` returns the `'nan'` defaults. The same holds for the volume overflow term, `Q_vol_overflow`: only `Q_vol` and `Q_vol_wave_ot` are stored ([[EurOtop Overtopping Discharge Volume Q vol]]).

## References

- EurOtop. 2018. *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual.* www.overtopping-manual.com/eurotop.pdf — cited exactly by this title, date, and URL in the function header of `Eurotop_r2p_q_Final.m`. (The manual's widely-known author team — Van der Meer, J.W., Allsop, N.W.H., Bruce, T., De Rouck, J., Kortenhaus, A., Pullen, T., Schüttrumpf, H., Troch, P., and Zanuttigh, B. — is not itself listed in the in-code citation; it is supplied here as commonly known bibliographic detail for the same document, not something transcribed from the source file.)
