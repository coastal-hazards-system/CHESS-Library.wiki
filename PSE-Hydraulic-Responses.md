# PSE Hydraulic Responses

A **Protective System Element (PSE)** is a 1-D cross-section of a coastal structure, held by a `chess.ProtectionSystem` object (`Levee`, `Floodwall` or `RubbleMound`, [Class Reference](Class-Reference#chessprotectionsystem)). For every storm (PROS replicate, LCS storm or DET storm), CHESS computes the structure's hydraulic responses from the forcing at the toe: still water level (SWL), significant wave height (Hm0) and peak period (Tp). Two wave heights are carried: `Hm0_toe`, depth limited at the toe, drives every response except the Goda pressures and the damaging depth, which use `Hm0_offshore` (no depth limitation) and apply their own breaker limit ([[Model Conventions]]). The structure responses of one forcing dataset are computed by `model.compute_hydraulic_responses` (`chess.Model`), which calls the response methods of the protection system; each response has its own `config.compute_*` switch, and the structure type decides which responses apply. The method behind each response is listed on [[Structure Response Equations]].

## Which responses apply to which structure

| Response | Levee (1) | Floodwall (2) | Rubble mound (3) |
|---|:-:|:-:|:-:|
| [[EurOtop Wave Runup R2p]] | ✓ | | ✓ |
| [[EurOtop Overtopping Discharge q]] | ✓ | ✓ | ✓ |
| [[EurOtop Overtopping Discharge Volume Q vol]] (Timeseries) | ✓ | ✓ | ✓ |
| [[EurOtop Wave Transmission Kt]] (`Hm0t`) | ✓ | | ✓ |
| [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] | | ✓ | |
| [[Floodwall Nappe Flow Response]] | | ✓ | |
| [[Rubblemound Stability ANN]] (seaside `Dn50`, leeside `Dn50_Lee`) | | | ✓ |
| [[Damaging Depth]] | ✓ | ✓ | ✓ |
| [[Seaside Armor Damage Progression LCS CSR]] (LCS) | | | ✓ |
| [[Leeside Armor Damage Progression LCS CSR]] (LCS) | | | ✓ |

The low-crested breakwater structure type (formerly 4) was removed; low and submerged rubble mound crests are covered by the ANN.

`chess.Config.apply_rules` turns off the switches that do not apply to a structure type (from the response registry, `chess.Common.response_registry`), and enforces the dependencies: `compute_nappe` forces `compute_q`, `compute_q_vol` forces `compute_q`, and `compute_p2_p3` forces `compute_p1`. The transmission coefficient `Kt` is a method of every structure (`transmitted_wave_height`, also used to couple a multi-line stage 2 to its stage 1); the stored response `Hm0t` has a switch for levees and rubble mounds only.

## Responses by physical process

### Run-up and overtopping
How high waves run up the face and how much water passes the crest (`chess.ProtectionSystem.runup_and_overtopping`, `overtopping_volume`).
- [[EurOtop Wave Runup R2p]]: run-up exceeded by 2% of waves.
- [[EurOtop Overtopping Discharge q]]: mean overtopping rate, including weir overflow when the crest is submerged.
- [[EurOtop Overtopping Discharge Volume Q vol]]: overtopping volume over the storm hydrograph.
- Helpers used by the leeside armor equations: [[Wave Runup Exceedance z1p]], [[Crest Velocity Exceedance u1p]] (`chess.ProtectionSystem.RubbleMound.leeside_crest_velocity`).

### Transmission
How much wave energy passes over or through the structure (`transmitted_wave_height`).
- [[EurOtop Wave Transmission Kt]].

### Wall loads
Forces on and behind vertical walls (`chess.ProtectionSystem.Floodwall.wall_pressures`, `nappe_jet`).
- [[Goda Vertical Wall Pressures P1 P2 P3 Pu]]: wave pressures on the wall face and uplift.
- [[Floodwall Nappe Flow Response]]: where the overtopping jet lands behind the wall and how hard it hits.

### Armor stability
Stone size needed for a design damage level (`chess.ProtectionSystem.RubbleMound.stone_sizes`).
- [[Rubblemound Stability ANN]]: seaside and leeside `Dn50` from component-stability neural networks (`chess.Equations.ann_rubblemound_stability`), in every workflow (emergent, low and submerged crests).

Legacy equations (`chess.Equations.legacy_rubblemound_stability` and its parts), used instead of the ANN only when the rubble mound switch `dn50_use_legacy_model` is `1` (default `0`):
- [[Melby Seaside Armor Stone Stability Dn50]]: seaside armor (momentum flux). Its load model is also used by the LCS seaside damage progression.
- [[Van Gent Leeside Armor Stone Stability Dn50]]: rear-side armor under overtopping. Its load model is also used by the LCS leeside damage progression.
- [[Submerged Armor Stone Stability Dn50]]: correction when the crest is submerged, applied only with `dn50_legacy_submerged_correction = 1`.
- [[Melby Low Crested Breakwater Stability]]: the removed low-crested breakwater type.

### Damage progression and reliability (LCS)
Cumulative armor damage over a life cycle for an existing stone size (`chess.Model.LifeCycle.damage_progression`), and the armor limit states of the Peaks life cycles (`armor_reliability`).
- [[Seaside Armor Damage Progression LCS CSR]].
- [[Leeside Armor Damage Progression LCS CSR]].

### Hazard metrics
Site hazards independent of the structure geometry.
- [[Damaging Depth]]: water column from the offshore bed to the controlling wave crest (`chess.ProtectionSystem.damaging_depth`).

## Before reading an equation page

- Elevations are signed and slopes are entered as cot(α) ([[Model Conventions]]).
- A dry toe (`h ≤ 0`) gives NaN for wave-driven responses (`Kt` included), while surge-only responses are still computed. A storm without waves is kept: the database floors `Hm0` at 0.01 m.
- Shared symbols, influence factors and wave-period conversions are on [[Structure Response Equations]].
