# Release v2.1.0

Release v2.1.0 of the function-based library (the `CHESS_Library` folder of the `main` branch). It fixes a set of equation and uncertainty bugs, enforces validity rules that were applied unevenly (a dry toe, stone size limits, a minimum wave height), makes the hazard curves read on fixed grids down to 1e-6, adds up-front input checks, and adds one required input for rubble mounds, `nearshore_slope`. Results change for most workflows, so read [Upgrading](#upgrading) before re-running an existing project.

## Contents

1. [Upgrading](#upgrading)
2. [Bug fixes](#bug-fixes)
3. [Enforcements that change results](#enforcements-that-change-results)
4. [Hazard curves](#hazard-curves)
5. [Inputs and the GUI](#inputs-and-the-gui)
6. [Not changed](#not-changed)

## Upgrading

1. **Rebuild the storm databases.** The storm database is now curated when it is built (Hm0 floor, water level fill values) and when a storm `.mat` is imported (also storms without a water level). A database built by an earlier release holds none of that. Import the CHS files or the storm `.mat` again ([Model Inputs](Model-Inputs#datasets)).
2. **Delete the cached `project_forcing.mat` files** (or run every case as a Coldstart). The hotstart cache holds no library version, so a `project_forcing.mat` written by an earlier release passes as a `full` hit and its old forcing is reused silently: the forcing now has the Hm0 floor, NaN for a dry toe, the corrected uncertainty and the forcing-curve partition ([[Hotstart Levels]]).
3. **Add `nearshore_slope` to every rubble mound PSE and input file.** It is required (cot α of the seabed in front of the toe, template value 50). Without it the run stops at the input check. The rubble mound template in `PSE_Templates/` and the `CHESS_rubble_mound_inputs.xlsx` file have the row; PSEs created in the GUI before this release have to get it. `offshore_slope` is unchanged but no longer feeds the stone size ANN, so a mound that relied on it for `tan m` has to put that value in `nearshore_slope` to keep its stone sizes comparable ([config_reference](config_reference#3-structure-geometry)).
4. **Imperial projects are not supported.** The library never converted Imperial inputs, and the GUI now creates SI projects only. Use SI (m, s, kg).
5. **Expect different numbers.** Every change below that says "results change" is intended. Results of earlier runs and of this release should not be mixed in one comparison; re-run the alternatives that are compared together.

## Bug fixes

| Fix | Effect on results | Page |
|---|---|---|
| **EurOtop run-up, Eq. 5.6** (levees, `0.1 < cot α < 2`): `R2%/Hm0 = 0.8·cot α + 1.6`, limited to 1.8 and 3.0. The code used `0.8·Hm0/cot α + 1.6` | Run-up `R2p` and `R2p_SWL` of levees with steep slopes | [[EurOtop Wave Runup R2p]] |
| **Wave number** (`wavnum1_VG.m`): arrays are solved element by element. A NaN period or a negative depth no longer changes the other elements, and an element that does not converge in 50 iterations is NaN with a warning | About 5e-5 relative, up to about 2% where a NaN period was in the array: depth limitation, Goda pressures, Melby, submerged correction, damaging depth | [[Structure Response Equations]] |
| **Forcing uncertainty**: the absolute term is `U_a` (it was `U_a + value`), a zero term means "not given" instead of collapsing the band, and the standard deviation is never negative. One function (`combined_uncertainty.m`) serves the PROS replicates, the PROS-FB samples and the JPM confidence limits | Every PROS-RB replicate and the PROS-FB EB2 samples | [[Model Conventions]], [[CHESS PROS]] |
| **JPM confidence limits**: the relative term is `y·U_r` (it was multiplied by `y` once more), and a zero `U_a` or `U_r` no longer collapses the band | Confidence limits of every TC and CC response with a relative treatment | [[CHESS JPM]] |
| **LCS Peaks leeside limit state** (`chess_csr_peaks.m`): the run-up and crest velocity come from `z1p_calc` and `u1p_calc` with the seaward slope, like the damage progression (the leeside slope entered the run-up before). A dry toe gives NaN margins instead of a toe depth of 0.01 m | Peaks reliability and probability of failure of rubble mounds | [[CHESS LCS]] |
| **`z1p_calc` and `u1p_calc`** return NaN instead of complex numbers where `H < 0` or `z1% − Rc < 0` | None for valid rows; no complex values in the output | [[Wave Runup Exceedance z1p]], [[Crest Velocity Exceedance u1p]] |
| **LCS dashboard**: the confidence band of the running mean uses `lcs_convergence_confidence` (it used 1.96) | Plot only | [[Visualization]] |
| **Goda pressures** run in SI throughout, with no round trip through imperial units | Floodwall pressures differ by about 1e-7 relative | [[Goda Vertical Wall Pressures P1 P2 P3 Pu]] |

## Enforcements that change results

- **Dry toe.** A toe depth `h = SWL − toe_elevation ≤ 0` is a dry toe in every workflow. `Hm0_toe` is NaN (it was 0), and `R2p`, `R2p_SWL`, `q`, `q_wave_ot`, `Kt`, the Goda pressures, the Dn50 sizes, the nappe, the damaging depth and the LCS reliability are NaN; the LCS damage progression keeps the previous damage state. `Q_vol` adds nothing for those rows. The damaging depth is NaN for a dry toe (it was computed from `Hm0_offshore`) ([[Model Conventions]], [[Damaging Depth]]).
- **Stone size validity** (`stone_size_validity.m`, one place for the ANN and the legacy equations). Both sides: `Hs ≤ 0.1 m` or a dry toe. Leeside: no overtopping, no crest velocity, `Rc ≤ 0`, `Rc/Hs` outside [0.3, 6]. Seaside: `Rc/Dn50 < 1`. The leeside size is **NaN, not 0**, where there is no overtopping. Rule 7 of the leeside paper is not applied. The legacy equations (`dn50_use_legacy_model = 1`) go through the same rules, with the submerged correction taking `Rc < 0` ([[Rubblemound Stability ANN]]).
- **`nearshore_slope` drives the ANN.** The approach slope `tan m` is `1/nearshore_slope`, no longer `1/offshore_slope`. Rubble mound `Dn50` and `Dn50_Lee` change.
- **Storm database curation.** Every dataset: `Hm0 ≤ 0.01 m` becomes 0.01 m with the Wilson wind-sea period of that height (`Tp = 1.1·3.3·Hm0^0.63`), and `SWL ≤ -100 m` becomes NaN. On a storm `.mat` import, storms without a Peaks water level are removed from every dataset and, for TC, from the probability masses (`TC_Freq` rescaled to `TotalFreq`). The equations no longer test `SWL ≤ -100` themselves. The forcing uncertainty step applies the same Hm0 floor after perturbing `Hm0_offshore`, and the copula sampler of the LCS draws a storm again while `Hm0 < 0.1 m` (it set 0.05 m), so the random number sequence of LCS XC runs changes ([[Model Inputs]], [[CHESS LCS]]).
- **Forcing-curve partition** (PROS-RB and PROS-FB). The TC forcing curves (`SWL`, `Hm0_offshore`, `Tp`, `Hm0_toe`) are built from the z = 0 values with the first uncertainty partition in the replicates, and fitted with the uncertainty left after it. `Hm0_toe` now takes the absolute term `chs_hm0_u_a` as well. XC forcing curves use the z = 0 column only. All variables use JPM method 1 ([[CHESS PROS]], [[CHESS JPM]]).
- **LCS percentiles follow `project_CLs`.** The final-damage table, the repair statistics (`<Side>_Repair_<p>_Percentile` columns) and the yearly damage curves use the confidence levels of the project instead of a fixed 10/16/84/90 ([config_reference](config_reference#1-project--output-settings)).
- **Rubble mound stone size ANN** with `Hs ≤ 0.1 m` gives NaN (it was `< 0.1 m`).

## Hazard curves

- **Fixed response grid per response** (`response_hazard_grid.m`), the same for XC and TC so the CC curve reads both on it. It replaces the single grid 0.01 to 20 used for every response, which cut off discharges, volumes, pressures and forces. Fitted values outside the grid give the warning `response_hazard_grid:outsideRange`; a TC and XC grid mismatch is an error.
- **No frequency cuts.** The XC curve is no longer cut below AEF 1e-4 and the CC curve below AEP 5e-4.
- **Tables and plots go to 1e-6.** The AEF list has 22 rows (the XC tables had 16, to 1e-4); the AEP list has 18. The PST and JPM plots start at 1e-6 ([[CHESS PROS]], [[CHESS PST]]).

## Inputs and the GUI

- **Up-front input validation** (`validate_config.m`, run by `call_input_parser.m` and by the GUI before a run). One error lists every missing or invalid input, with combined checks (a usable tide file, a crest above the toe, at least one data type) ([config_reference](config_reference#input-validation)).
- **`nearshore_slope`** is a new required rubble mound input. The `offshore_slope` row of the templates is labelled with its uses (damaging depth; floodwall Goda breaking height). `nearshore_slope` is not inherited by a multi-line stage 2 and is not a hotstart dependency.
- **Storm database import** (library and GUI wizard) curates the data as above.
- **Projects are created in SI only.** The Unit System dropdown of the Project Creation Wizard offers SI.

## Not changed

- Overtopping Eq. 5.18 keeps its random draw, and the damaging depth keeps the uncertainty treatment noted on [[Damaging Depth]]. These are open items for the team.
- `offshore_slope` and `offshore_elevation` keep their meaning for the damaging depth and the multi-line stage 2 offshore end.
