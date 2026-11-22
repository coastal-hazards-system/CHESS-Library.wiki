# Oblique Waves Influence Factor (gamma_beta)

**Source:** `chess.Equations.oblique_waves_influence_factor` (called by the influence factor step of `chess.ProtectionSystem`, used by `runup_and_overtopping`)
**Applies to:** `struc_type` 1 (Levee), 2 (Floodwall), 3 (Rubblemound), through the factors passed to `chess.Equations.Eurotop_r2p_q_Final`
**Enable flag:** none of its own. It runs wherever the influence factor step of `chess.ProtectionSystem` runs, that is, whenever the run-up or overtopping responses are computed ([[EurOtop Wave Runup R2p]], [[EurOtop Overtopping Discharge q]])

## What it models

The EurOtop oblique wave factors reduce run-up and overtopping when waves attack the structure at an angle to the shore-normal. **CHESS does not model oblique waves.** The function always returns a factor of 1 for both run-up and overtopping, so all waves are treated as normally incident. The in-code comment names the planned forms: EurOtop (2018) Eq. 6.9 for rubble mounds and Eqs. 5.28 to 5.31 for levees. Neither is implemented.

## The equation

```
gamma_beta_r2p = 1      (array of ones, size given by Nstrm)
gamma_beta_q   = 1      (array of ones, size given by Nstrm)
```

No wave angle, structure orientation or wave directional spreading enters the calculation.

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `Nstrm` (input) | Size vector of the output, passed straight to `ones`. the influence factor step of `chess.ProtectionSystem` passes `size(Hm0)`, so both outputs have the shape of the wave height array at the forcing rows | — | `size(Hm0_toe)` in the influence factor step of `chess.ProtectionSystem` |
| `gamma_beta_r2p` (output) | Oblique wave factor for run-up, `ones(Nstrm)` | — | Stored in `gammas.gamma_beta_r2p`; passed to `chess.Equations.Eurotop_r2p_q_Final` as `gamma_beta_r2p` |
| `gamma_beta_q` (output) | Oblique wave factor for overtopping, `ones(Nstrm)` | — | Stored in `gammas.gamma_beta_q`; passed to `chess.Equations.Eurotop_r2p_q_Final` as `gamma_beta_OT` |

## How CHESS calls it

The influence factor step of `chess.ProtectionSystem` runs once per forcing array (one call per storm in Timeseries mode) and calls

```matlab
[gammas.gamma_beta_r2p, gammas.gamma_beta_q] = chess.Equations.oblique_waves_influence_factor(size(Hm0_toe));
```

`chess.ProtectionSystem.runup_and_overtopping` then passes `gamma_beta_r2p` and `gamma_beta_q` to `chess.Equations.Eurotop_r2p_q_Final`, where they multiply the run-up terms (Eqs. 5.1, 5.2, 6.1) and divide inside the overtopping exponentials (Eqs. 5.10, 5.11, 5.18, 6.5). With a value of 1 they leave every result unchanged. The floodwall branch of `chess.Equations.Eurotop_r2p_q_Final` does not use the gamma factors at all.

## Notes / limitations

- Normal wave incidence is assumed for every structure type; there is no configuration field to change this.
- The returned arrays carry no information beyond their shape.

## See also

[[Structure Response Equations]], [[Surface Roughness Influence Factor]], [[Wall Influence Factor]], [[EurOtop Wave Runup R2p]], [[EurOtop Overtopping Discharge q]]

## References

- EurOtop. 2018. *Wave Overtopping of Sea Defences and Related Structures: Assessment Manual.* www.overtopping-manual.com/eurotop.pdf (Eq. 6.9 and Eqs. 5.28 to 5.31 are the forms named in the code comment as planned, not implemented).
