# Hotstart Levels

Building project forcing can take a long time, especially LCS life cycles. When a case is run again (same project, PSE, alternative, workflow and storm database), CHESS compares the new `config` with the cached `*_config_file.mat` and reuses as much as it safely can. The class `chess.Hotstart` does it: `plan` compares the configurations (no disk writes), `apply` acts on the level, `resolve` does both and prints the level. The library (`chess.Model.create`) and the GUI share it ([[Class Reference]]).

## Levels

The first matching row wins.

| Level | Triggered by a change in | What is rebuilt | What is kept |
|---|---|---|---|
| `resample` | `mcs_nYears`, `mcs_nLC`, `lcs_restrict_sampling_rate`, the storm database build date; a request the cache does not cover (Peaks, WLP/WHP or Timeseries switched on, in every workflow, LCS included; a new storm type such as XC → CC). Switching `use_peaks` from 1 to 0 is covered (full reuse) | Everything: project forcing, and for LCS new life cycles (with the convergence check) | Nothing |
| `reuse_sampling` | `storm_duration`, `compute_storm_duration` (both set the forcing `storm_duration`); `multiline` (a multi-line stage 2 whose stage 1 was re-run or changed geometry); any forcing adjustment input: `apply_depth_limitation`, `apply_random_tides`, `tide_file`, `swl_slr`, toe / wall bottom / berm geometry, `struc_type` | Project forcing, rebuilt from the storm database; uncertainty and adjustments applied again | LCS: the same life cycles (storm IDs, years, order) from `*_sampling_seed.mat`, the XC copula values and the sampling mode. Tide start hours when the tide settings are unchanged |
| `full` | Nothing above | Nothing | The cached project forcing as it is (with its `forcing_stamp`) |
| `cold` | No cache, or a cache that fails to load | Everything | Nothing |

PROS and DET have no random sampling, so `reuse_sampling` and `resample` both rebuild their forcing from the storm database.

The field lists behind the table are returned by `chess.Hotstart.dependency_fields`: `lcs_sampling_fields` and `dataset_coverage_fields` (both `resample`), `forcing_build_fields`, `forcing_adjustment_fields` and `forcing_uncertainty_fields` (all `reuse_sampling`).

**Complete forcing only.** The forcing build (`chess.Model.build_forcing`, [Boundary conditions](Model-Architecture#boundary-conditions-step-3)) writes `project_forcing.mat` once, at its last step, and sets `config.forcing_stamp` there, so a forcing file on disk is always complete. Only a `full` hotstart carries the cached run's `forcing_stamp` into the new config (`chess.Hotstart.apply`); every other level deletes the cached forcing file. The pipeline's cache step (step 0) reuses the file only when the config has `forcing_stamp` and the file covers the request; otherwise it deletes the file and builds the forcing again. A storm database build in the same run (`chess.Model.prepare_storm_database`) discards the saved forcing of the run and removes its `forcing_stamp`. A forcing file saved before this rule (no `forcing_stamp`) is never reused: re-run those cases. The cache step also requires the current forcing layout (`chess.Hotstart.forcing_covers`): every PROS/DET dataset must carry `storm_duration`, and LCS Timeseries life cycles must have 12 columns. An older forcing is rebuilt (logged as missing `storm_duration (forcing layout)`), never converted.

**Multi-line stage 2.** A stage 2 never samples: its forcing is rebuilt from stage 1's saved forcing, not from the storm database ([Multi-line transects](Model-Conventions#multi-line-transects)). Stage 2 records the build stamp of stage 1's forcing (`config.multiline.stage1_stamp`, from stage 1's `forcing_stamp`), so a stage 1 re-run changes `multiline` and the next stage 2 run rebuilds its forcing. A `full` hotstart keeps the forcing and its stamp.

Only the run's own project forcing and LCS seed file are ever deleted, never folders: other storm databases share the workflow folder. Each level prints a `Hotstart:` line naming the field that triggered it.

## Why these levels

- **Responses are always recomputed.** Response inputs (crest, slopes, armor, switches) change only the responses step, which is cheap. `nearshore_slope` and `offshore_slope` are response inputs, not hotstart dependencies.
- **No version stamp.** The cache holds no library version, so a `project_forcing.mat` written by an earlier release passes as a `full` hit and its old forcing is reused. After upgrading from an earlier release (to v2.1.0, and again from v2 to v3) delete the cached `project_forcing.mat` files, or run a coldstart ([[Release v2.1.0]], [[Migrating from v2]]).
- **`reuse_sampling` keeps alternatives comparable.** Two LCS alternatives that differ only in geometry or adjustments see the same storms in the same years, so differences in the results come from the design, not from sampling noise.
- **`resample` protects against stale statistics.** A new life-cycle count, sampling mode or storm database invalidates the sampled population.

## Reusing another case (LCS)

With `load_project_forcing = 1` and `ref_case_name`, an LCS case reuses the **reference case's** life cycles instead of its own: storm identities from the reference's seed file, its sampling mode and its XC copula values. Storm values are rebuilt from the storm database. When the reference has no project forcing or no usable seed file, CHESS warns and samples fresh storms.

## GUI

Pressing **Run** on a case that already has results opens a dialog: **Hotstart / Coldstart / Load existing / Cancel**. It states the level and the reason. Hotstart is hidden when the level is `resample`, when the saved run has no `forcing_stamp` ("the saved run has no complete forcing"), or when the needed cache is missing. Every GUI run backs up the case first and restores it if the run fails.
