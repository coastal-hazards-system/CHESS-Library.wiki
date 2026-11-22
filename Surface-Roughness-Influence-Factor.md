# Surface Roughness Influence Factor (gamma_f)

**Source:** `chess.Equations.surface_roughness_influence_factor` (called by the influence factor step of `chess.ProtectionSystem`, used by `runup_and_overtopping`)
**Applies to:** `struc_type` 1 (Levee) and 3 (Rubblemound). The function also runs for floodwalls, but the floodwall overtopping equations do not use `gamma_f`
**Enable flag:** none of its own. It runs wherever the influence factor step of `chess.ProtectionSystem` runs ([[EurOtop Wave Runup R2p]], [[EurOtop Overtopping Discharge q]])

## What it models

The roughness factor `gamma_f` reduces run-up and overtopping on a rough slope relative to a smooth one. The function does not compute a roughness value from the surface material: the value is the user input `structure.roughness_ifactor` (from `config.roughness_ifactor`), with roughness values tabulated in the CEM and in EurOtop. The function only expands that scalar to one value per forcing row and applies a special rule for grass.

## The equation

The inputs are the scalar `gamma_f` and the array `Hm0`.

**Not grass (`gamma_f <= 1`):** the scalar is repeated for every forcing row.

```
gamma_f(i) = gamma_f_input
```

**Grass (`gamma_f > 1`; the input file uses 2 to flag grass):** EurOtop (2018) Eq. 5.23, with `Hm0` in metres.

```
gamma_f(i) = 1.15 * sqrt(Hm0(i))      if Hm0(i) < 0.75 m
gamma_f(i) = 1                        if Hm0(i) >= 0.75 m
```

Rows where `Hm0` is NaN fail both comparisons and keep the initial value 1. The input value itself (2) is not used as a factor.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `gamma_f` (input) | Structure roughness influence factor, scalar. A value above 1 flags grass | — | `structure.roughness_ifactor` (from `config.roughness_ifactor`) |
| `Hm0` | Spectral significant wave height at the toe | m | Project forcing at the toe |
| `gamma_f` (output) | Roughness influence factor, one value per forcing row, size of `Hm0` | — | Stored in `gammas.gamma_f`; passed to `chess.Equations.Eurotop_r2p_q_Final` as `gamma_f` |

## How CHESS applies it

The influence factor step of `chess.ProtectionSystem` calls `chess.Equations.surface_roughness_influence_factor(roughness_ifactor, Hm0_toe)` and stores the result in `gammas.gamma_f`. `chess.ProtectionSystem.runup_and_overtopping` passes it to `chess.Equations.Eurotop_r2p_q_Final`:

| Structure type | Use of `gamma_f` in `chess.Equations.Eurotop_r2p_q_Final` |
|---|---|
| 1 Levee, 2 <= cot(alpha) <= 9.99 | Multiplies the run-up terms (Eqs. 5.1, 5.2) and divides inside the overtopping exponentials (Eqs. 5.10, 5.11) |
| 1 Levee, 0.1 < cot(alpha) < 2 | Not used (run-up Eq. 5.6 and overtopping Eq. 5.18 contain no `gamma_f`) |
| 2 Floodwall | Not used |
| 3 Rubblemound, run-up | Used through `gamma_f_surge`: `gamma_f + (xi - 1.8)(1 - gamma_f)/8.2` for 1.8 < xi < 10, otherwise `gamma_f` (Eq. 6.1) |
| 3 Rubblemound, overtopping | Used only for 5 < xi < 10, through `gamma_f_OT = gamma_f + (xi - 5)(1 - gamma_f)/5` (Eq. 6.7). Otherwise the overtopping roughness is fixed at 1, or 0.6 when the notional permeability P > 0.1; for 5 < xi < 10 the blended value is also capped at 0.6 when P > 0.1. The input `gamma_f` is therefore not applied to rubble mound overtopping for xi <= 5 |

Here `xi` is the breaker parameter based on `Tm-1,0 = Tp / 1.1` ([[EurOtop Wave Runup R2p]]).

## Notes / limitations

- Only a scalar roughness per structure is supported; the factor varies with the forcing only through the grass rule.
- The grass rule makes the factor smaller than 1 for small waves (0.575 at `Hm0` = 0.25 m, for example), so small waves are reduced more than large ones.
- This `gamma_f` is a different computation from the `gamma_f` the z1p and u1p helpers compute internally ([[Wave Runup Exceedance z1p]], [[Crest Velocity Exceedance u1p]]).

## See also

[[Structure Response Equations]], [[Oblique Waves Influence Factor]], [[Wall Influence Factor]], [[EurOtop Wave Runup R2p]], [[EurOtop Overtopping Discharge q]]

## References

- EurOtop. 2018. *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual.* www.overtopping-manual.com/eurotop.pdf (Eq. 5.23 for grass).
