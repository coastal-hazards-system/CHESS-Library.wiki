# Floodwall Nappe Flow Response

**Source:** `StormSim_Library/Structure_Reponses/Equations/floodwall_nappe_response.m`, dispatched from `compute_structure_response.m`.
**Applies to:** `struc_type = 2` (Floodwall) only.
**Enable flag:** `config.compute_nappe` (automatically forces `config.compute_q = 1`, since the nappe geometry needs an overtopping discharge rate as input — see [[EurOtop Overtopping Discharge q]]).

## What it models

When water overtops a floodwall, it leaves the crest as a falling jet ("nappe") that lands on the landward apron/ground some horizontal distance behind the wall. This response estimates the geometry of that impact zone (near and far landing distances, jet angle), the width and velocity of the impinging jet, and the resulting impact force per unit wall length — used to assess erosion/scour and structural loading immediately behind a floodwall. The in-code reference for this formulation is **TR-21-15** (an ERDC-CHL technical report; cited in-code as "AS PER TR-21-15" but not further bibliographically identified in the source file itself).

## Conceptual diagram

![Floodwall nappe jet trajectory diagram showing the overtopping jet arcing from the wall crest to the landward ground, with lower/upper trajectory angles, X_low/X_up landing distances, impact footprint width Bx, and jet width/velocity/force labels](images/nappe-jet-trajectory.png)

## The equation

Source: in-code comment "COMPUTE WALL NAPPE RESPONSE (AS PER TR-21-15)". No further author/year citation is present in the file itself — flagged here as a formulation whose specific literature source is only partially identified in the code (the report number TR-21-15 is stated, but not the full report title/authors).

```
q  [converted from L/s per m to m³/s per m]  =  q_input / 1000
h1 = SWL + Hm0 − h_wall                              (effective water column driving the jet)

A = −0.425 ; B = 0.055 ; C = 0.150 ; D = 0.559        (empirical trajectory coefficients)

X_low     = |h1| · [ (−B − √(B² − 4A(C + h_wall/|h1|))) / (2A) ]
θ_low     = atan( 2A·X_low/|h1| + B )

X_up      = |h1| · [ (−B − √(B² − 4A(C + D + h_wall/|h1|))) / (2A) ]
θ_up      = atan( 2A·X_up/|h1| + B )

Bx         = X_up − X_low                             (horizontal spread of impact zone)
X_c_surge  = (X_up + X_low) / 2                        (center of impact zone from wall)
θ_center   = (θ_low + θ_up) / 2

Bjet = Bx · sin(−θ_center)                             (impinging jet width)
Vjet = q / Bjet                                         (jet entry velocity)
Fjet = ρw · Bjet · Vjet²                                (impact force per unit wall length)
```

## Parameters

| Symbol | Meaning | Units | Source |
|---|---|---|---|
| `SWL` | Storm water level | m, datum | Project forcing |
| `Hm0` | Zero-moment significant wave height | m | Project forcing |
| `q` | Overtopping discharge rate (input assumed in L/s per m; see unit note on [[EurOtop Overtopping Discharge q]]) | L/s/m → converted to m³/s/m | Computed response, `Resp.q` |
| `h_wall` | Floodwall crest height above the wall base | m | `wall_bottom_elev + crest_elevation`, from `structure.wall_bottom_elevation` and `structure.crest_elevation` |
| `ρw` | Water density | kg/m³ | `config.water_density` |
| `X_low`, `X_up` | Near/far horizontal landing distances of the jet, measured from the wall | m | Computed |
| `θ_low`, `θ_up`, `θ_center` | Jet trajectory angles at the lower/upper/center of the impact geometry | degrees (per code comment; computed via `atan`) | Computed |
| `Bx` | Width of the jet impact footprint (`X_up − X_low`) | m | Computed |
| `X_c_surge` | Distance from the wall to the center of the jet impact zone | m | Computed |
| `Bjet` | Width of the impinging jet | m | Computed |
| `Vjet` | Jet entry velocity at impact | m/s | Computed |
| `Fjet` | Total force exerted by the jet, per unit wall length | N/m | Computed |

## Notes / limitations (from in-code comments)

- The empirical coefficients A, B, C, D are hard-coded and specific to this formulation; no sensitivity/validity range is documented in-file.
- The file also carries a block of alternative/candidate formulas (e.g., an `X_c_wave` distance using an assumed jet velocity `v1 = 3·√(g·toe)`) that are commented out and explicitly noted as **"PARAMETERS NOT FOUND IN TR-21-15 Appendix F"** — i.e., abandoned/unimplemented alternatives, not part of the active calculation.
- `θ_center` is explicitly noted in-code as "Did Not Find This In TR 12-15" (a derived average, not something drawn directly from the source report).

## References

- **Incomplete citation — flagged explicitly.** The only source identification anywhere in `floodwall_nappe_response.m` is the in-code comment `% COMPUTE WALL NAPPE RESPONSE (AS PER TR-21-15)`, plus later comments referencing "TR-21-15 Appendix F" and (with an inconsistent number) "TR 12-15." No report title, author, publisher, or full ERDC/CHL series designation is given anywhere in the file. A report numbered "TR-21-15" (consistent with an ERDC-CHL technical report numbering convention, e.g. `ERDC/CHL TR-21-15`) could not be independently confirmed or titled from this codebase alone. Do not cite this as a complete reference — it is recorded here exactly as it appears in-code, as an acknowledged gap rather than a resolved citation.
