# StormSim: PROS Workflow

**Entry points:** `StormSim_Library/Structure_Reponses/call_project_response.m` → `StormSim_Library/Structure_Reponses/PROS/stormsim_pros.m` → `StormSim_Library/Structure_Reponses/PROS/stormsim_pros_frequency_base.m`
**Workflow selector:** `config.workflow` = `1` (PROS), `2` (EVA — alias for `1`, remapped by `call_environment_setup.m`), `4` (PROS-FB)
**Sibling workflow:** `config.workflow = 3` is Life Cycle Simulation (LCS) — see the [[Structure Response Equations]] page for how the same per-storm response dispatcher (`compute_structure_response.m`) is shared between PROS and LCS.

## What PROS is

In the running code, PROS is announced to the user as **"StormSim: Probabilistic Response(s) Of Structures"** — this is the phrase actually printed to the console in `call_project_response.m` (`"Running StormSim: Probabilistic Response Of Structures (PROS) - Peaks/Timeseries...."`) and in `call_environment_setup.m` (`"StormSim: Probabilistic Responses of Structures (PROS)"`). `StormSim_Library/docs/config_reference.md` labels the same module **"Probabilistic Response Output System"** — a naming drift between the doc and the in-code banner text that is flagged here rather than silently resolved in one direction; both names refer to the same `config.workflow ∈ {1,2,4}` code path.

PROS is StormSim's **frequency-based / response-based** analysis: for a fixed population of storms (extratropical XC and/or tropical TC, drawn from CHS), it computes a structure response for every storm (or every replicate of every storm), then runs that population of responses through StormSim's extreme value engines — the Stochastic Simulation Technique (**SST**, for XC) and the Joint Probability Method (**JPM**, for TC) — to produce a **hazard curve**: response magnitude as a function of annual exceedance probability/frequency (AEP/AEF), together with confidence limits (CLs).

This is a fundamentally different question from what **LCS** (Life Cycle Simulation, `workflow = 3`) answers. LCS samples storms into simulated multi-year *life cycles* (Monte Carlo, Poisson-sampled storm arrivals) and tracks how a structure's condition evolves over time — e.g., cumulative rubblemound armor damage across repeated storm hits, with optional repair logic (`config.csr_call_dpa`, `config.csr_apply_structure_repair`). PROS asks "what is the R2% (or overtopping, or Dn50, etc.) associated with the 1%-AEP event," a single-storm-in-isolation, structure-condition-static question; LCS asks "how does this structure's condition change over 50 years of storms." Both workflows re-use the same underlying single-storm response equations (`compute_structure_response.m`, documented on [[Structure Response Equations]]) but assemble them into different probabilistic frameworks.

## The two response bases: RB1 (Peaks) vs. RB3 (Timeseries)

PROS can compute responses from two different kinds of CHS forcing data, controlled by `config.use_peaks` and `config.use_timeseries`:

- **RB1 — Peaks-derived.** Uses CHS *Peaks* files (storm-peak SWL/Hm0/Tp values only). Naming in the code and output folders uses `RB1` (or `FB1` for PROS-FB) as a prefix. Within Peaks, a project can optionally also process **WLP** (Water Level Priority) and/or **WHP** (Wave Height Priority) peak-matching datasets — enabled by `config.create_wlp` / `config.create_whp`, both of which additionally require `use_peaks=1` and `use_timeseries=1` to be set. `call_project_response.m` loops over whichever of `Default`/`WLP`/`WHP` peak fields are present under `project_forcing.Peaks`.
- **RB3 — Timeseries-derived.** Uses full CHS storm hydrograph *Timeseries* data (`project_forcing.Timeseries.Default`). Because a full timeseries is available, RB3 is also the only basis from which `compute_q_vol` (integrated overtopping discharge volume) can be computed — it is integrated over the storm's discharge timeseries rather than evaluated at a single peak.

Both bases funnel through the same `stormsim_pros.m` function; `call_project_response.m` just calls it once per Peaks match-type and once for the Timeseries default, saving results as `Resp.Peaks.<Default|WLP|WHP>` / `Resp.Timeseries.Default`.

## End-to-end pipeline

```
call_project_response.m  (workflow ∈ {1,2,4} branch)
   │
   ├─ per Peaks match-type (Default/WLP/WHP), if use_peaks
   │      └─ stormsim_pros.m  ──► HC_out.<Peaks match-type>
   │
   ├─ Timeseries.Default, if use_timeseries
   │      └─ stormsim_pros.m  ──► HC_out.Timeseries
   │
   └─ call_pros_plots.m       (if create_plots)
```

Inside `stormsim_pros.m`, for each requested `storm_sampling` type:

1. **XC branch** (`storm_sampling` contains `'XC'` or `'CC'`): `compute_structure_response.m` computes the response for every XC storm/replicate, then `call_hazard_curve_builder.m` calls `StormSim_PST` (SST) to fit/bootstrap a hazard curve per response variable.
2. **TC branch** (`storm_sampling` contains `'TC'` or `'CC'`): same response computation, but `call_hazard_curve_builder.m` calls `StormSim_JPM`, weighting storms by their Discrete Storm Weights (`project_forcing.TC.TC_Prob`).
3. **CC (combined) branch**: if both TC and XC hazard curves were produced, `call_hazard_curve_combiner.m` combines them into a single `HC_out.CC` hazard curve.
4. **Frequency-base secondary responses**: if any secondary-response switches are on (`config.compute_p2_p3`, `config.compute_nappe`) or `config.workflow == 4` (PROS-FB), `stormsim_pros_frequency_base.m` is called on the resulting hazard curves (see next section).

`call_hazard_curve_builder.m` is explicitly documented (in its own header) as supporting hazard-curve construction for: `SWL`/`SSL`, `Hm0`, `Tp`, `R2p`, `R2p+SWL`, `q`, `Dn50`, `Dn50_LCBW`, `p1` — i.e., the "primary" responses that can be computed directly, storm-by-storm, from raw forcing. It also reports whether AEP or AEF convention is used (`config.pros_use_aep`), applies percentile/confidence-limit computation (`config.project_CLs`), and — when `use_aep`/`pros_use_aep` is on — records a reciprocal table (`tbl_rsp_x`/`tbl_rsp_y`) used later to look up a response magnitude from an AEP/AEF directly.

## `stormsim_pros_frequency_base.m`: PROS-FB and secondary responses

Some structure responses cannot be computed directly per-storm from raw forcing because they themselves depend on a *primary* response's hazard curve (not the raw storm population). `stormsim_pros_frequency_base.m` takes the primary-response hazard curves already built (`SWL`/`SSL`, `Hm0`, `Tp`, and — for Type 2 floodwalls — `p1`/`q` if already computed) and derives secondary responses **from the hazard curve values themselves**, for both the plotted curve (`y_plot`) and the tabulated curve (`y_table`). It dispatches on `config.workflow`:

- **`workflow` 1 (or 2) — "EB1" branch.** Runs only when the RB1/RB3 primary-response hazard curves already contain what's needed: Goda uplift/toe pressures P2/P3 (`goda_forces_on_vertical_p2p3`, requires `config.compute_p2_p3=1` and an existing `p1` hazard curve) and/or the floodwall nappe-flow response (`floodwall_nappe_response`, requires `config.compute_nappe=1` and an existing `q` hazard curve). Both are strictly Type 2 (Floodwall) responses.
- **`workflow` 4 — "PROS-FB" / "EB2" branch.** Instead of reusing an already-computed primary hazard curve for every response, this branch samples a 10,000-draw Monte Carlo cloud (`MCsim = 10000`) of SWL/Hm0/Tp around each point on the primary hazard curves — applying epistemic forcing uncertainty (`config.chs_swl_u_a/u_r`, `config.chs_hm0_u_a/u_r`) via `pcha_forcing_uncertainty_EB2` (with a special TC/CC partitioning of the uncertainty budget, subtracting a fixed 0.1 partition before recombining) — then re-runs the **full** `compute_structure_response.m` dispatcher on the sampled cloud and picks off the percentile of interest (`hc_data(1).CL`) from the sorted Monte Carlo results. In this branch `config.pros_compute_forcing_HC` is forced to `1` and `config.compute_q_vol` is forced to `0` (an overtopping-volume hazard curve cannot be integrated from a discharge hazard curve).

> The exact meaning of the "EB1"/"EB2" abbreviation is not defined anywhere in the source comments — it appears only as an inline label in `stormsim_pros_frequency_base.m` (`% PROS-RB (Only Compute Secondary Responses As EB1`, `% PROS-EB2 (Compute All PSE Responses As EB2)`). This page reports the labels as found rather than guessing their expansion.

After computing secondary responses, results are merged back into the hazard-curve struct per storm type, with existing entries (matched by `var` name) taking priority over newly-computed ones (`rm_indx = ismember({Output.var}, {hc_data.var})`).

A related function, `StormSim_Library/Structure_Reponses/Frequency_Base/compute_frequency_base_responses.m`, implements a broader "recompute all primary responses from a proxy forcing built out of hazard-curve values" approach. **It is not called anywhere in the current codebase** (no other `.m` file references it) — it appears to be an earlier or alternate implementation that has been superseded by `stormsim_pros_frequency_base.m` for the active PROS-FB path. Treat it as historical/orphaned rather than as documentation of current behavior.

## Config fields

### PROS module switches (`config_reference.md` §9 — sourced from Excel, active only when `workflow` = 1 or 4)

| Field | Type | Default | Description |
|---|---|---|---|
| `pros_compute_forcing_HC` | integer | `1` | Compute hazard curves for the forcing variables themselves (SWL, Hm0, Tp) in addition to structure responses. Forced to `1` at runtime when `workflow=4` or when nappe/P2-P3 responses are requested. |
| `pros_use_aep` | logical | `0` | Hazard curve x-axis convention: `1`=AEP, `0`=AEF. |
| `pros_plot_hc` | logical | `1` | Plot individual response hazard curves. |
| `pros_plot_forcing_hc_w_pot` | logical | `1` | Plot forcing hazard curves with peaks-over-threshold (POT) storm scatter overlay. |
| `pros_plot_prioty_comp` | logical | `0` | Plot RB1 priority-dataset (Default/WLP/WHP) response comparisons against one another. |
| `pros_plot_hc_xsec` | logical | `1` | Plot hazard-curve cross-section (structure geometry + SWL/Hm0/R2p) plots. |

### Related fields consumed by PROS but documented elsewhere in `config_reference.md`

| Field | Section | Relevance to PROS |
|---|---|---|
| `workflow` | §1 | Selects PROS (`1`/`2`) vs. PROS-FB (`4`) vs. LCS (`3`). |
| `storm_sampling` | §1 | `'XC'`, `'TC'`, or `'CC'` — which of the SST/JPM/combined branches `stormsim_pros.m` runs. |
| `use_peaks` / `use_timeseries` | §1 | Selects RB1 (Peaks) vs. RB3 (Timeseries) response basis, or both. |
| `create_wlp` / `create_whp` | §1 | Adds Water-Level-Priority / Wave-Height-Priority peak-matching datasets to the RB1 Peaks loop; both require `use_peaks=1` **and** `use_timeseries=1`. |
| `project_CLs` | §1 | Confidence limit percentiles (max 4, 50th always included) computed onto every hazard curve. |
| `compute_p2_p3`, `compute_nappe` | §5 | Type 2-only secondary responses computed by `stormsim_pros_frequency_base.m` (EB1 branch) rather than directly by `compute_structure_response.m` inside PROS. |
| `compute_q_vol` | §5 | RB3-only (timeseries-integrated); forced to `0` for `workflow=4`. |
| `chs_swl_u_a/u_r`, `chs_hm0_u_a/u_r` | §6 | Epistemic forcing uncertainty sampled by the PROS-FB (workflow 4 / EB2) Monte Carlo cloud. |
| `Nyrs_XC` | §10 | Number of years of extratropical record; feeds `response_data.Nyrs` in `call_hazard_curve_builder.m` for the SST return-period calculation. |

No PROS-specific config fields were found beyond those listed above; all field descriptions here are taken verbatim or paraphrased from `StormSim_Library/docs/config_reference.md` and cross-checked against the source functions that consume them.

## Visualization

PROS plotting is currently orchestrated by `StormSim_Library/Visualization/PROS/call_pros_plots.m` (invoked from `call_project_response.m` when `create_plots` is true), fanning out to per-plot functions such as `plot_hazard_curves.m`, `peaks_hc_and_storms_stack_plot.m`, `peaks_hc_stack_plot.m`, `plot_structure_and_forcing.m`, and `response_base_comparison.m` gated by the `pros_plot_*` switches above.

**The entire `StormSim_Library/Visualization/` module is being reworked outside this repo** and its current implementation should not be treated as ground truth going forward — this page intentionally does not document individual plotting function signatures/behavior, since they are expected to change. Once the reworked module lands, this section should be revisited.

## Open questions / ambiguities

- **PROS name drift.** `config_reference.md` calls this module "Probabilistic Response Output System," while two in-code disp() banners call it "Probabilistic Response(s) Of Structures." Both were left in place here; readers should not assume one is more authoritative without checking with the maintainers.
- **`compute_frequency_base_responses.m` has no live caller** in the current codebase, and its logic overlaps substantially with `stormsim_pros_frequency_base.m`. It is documented above as historical/orphaned rather than as an active part of the PROS-FB pipeline — confirmed as accurate by the maintainer.
- **"EB1"/"EB2" terminology** used inside `stormsim_pros_frequency_base.m` is not spelled out in any comment or doc found during this investigation; the labels are reported as-is rather than expanded.
- **Visualization module is mid-rework** (see above) — plotting behavior described in earlier drafts of this page was intentionally dropped since it's being replaced outside this repo.
