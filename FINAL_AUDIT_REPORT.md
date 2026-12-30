# DriftPulse — Final Engineering Correction & Independent Verification Audit

**Date:** 2026-12-30  
**Repository Root:** `C:\Users\akshi\OneDrive\Documents\Desktop\DRIFTPULSE`  
**Python / OS:** Python `3.13.5` on `Windows-11-10.0.26300-SP0` (`Intel64 Family 6 Model 183 Stepping 1, GenuineIntel`, 20 logical CPUs, 23.71 GB RAM)

---

## 1. Executive Summary

All targeted engineering corrections (**Tasks 1–3**) were implemented, regression-tested, and re-verified experimentally without modifying any historical Phase 1–6 outputs. Generalisation and validation-overhead checks (**Task 4**), telemetry/energy honesty review (**Task 5**), documentation cleanup (**Tasks 6–7**), and full independent verification (**Task 8**) are complete.

- **Automated Test Suite:** **`38 passed, 0 failed, 0 skipped`** in `15.12s` (`OMP_NUM_THREADS=1`).
- **Module & Config Audit:** `16/16` package modules imported cleanly; `4/4` YAML configs parsed cleanly.
- **CLI Smoke Checks:** `driftpulse.cli validate` (`Status: OK`) and `driftpulse.cli simulate --scenario dependency_change --policy driftpulse_governor --seed 42` (`4.77s`, exit `0`) verified directly.
- **Numerical Warnings on Real `ELEC2`:** **`0`** `RuntimeWarning`s across all 25 windows (`199` permutations each).
- **Hardware Energy Status:** **`unavailable`** (`method="none"` for CPU RAPL; `Insufficient Permissions` for GPU NVML). Zero energy readings fabricated.

---

## 2. What Was Corrected (Tasks 1–3)

### Task 1 — Rejected-Candidate Cooldown (`src/driftpulse/governor/policy.py`, `src/driftpulse/evaluation/phases3_to_6.py`)
- **Problem:** `register_evaluation(window_id)` activated the full `cooldown_windows=2` lockout even when a candidate was **rejected**, stalling adaptation on abrupt `dependency_change`.
- **Correction:** Added `accepted: bool = True` to `register_evaluation(window_id, accepted)` and `cooldown_on_reject_windows: int = 0`. Full cooldown now activates **only on candidate promotion**; rejections allow immediate retry on the next window.
- **Regression tests:** `test_task1_rejected_candidate_does_not_activate_full_cooldown`, `test_task1_severe_degradation_breaks_cooldown_for_recovery`.

### Task 2 — `wo_perf_trigger` × `use_cost_gate` Coupling (`src/driftpulse/governor/policy.py`)
- **Problem:** `estimated_loss_drop` was computed only inside `if self.use_performance_trigger:`, so disabling `use_perf_trigger` with `use_cost_gate=True` forced `est_benefit = 0.0 < 0.05` and produced `0.00` evaluations.
- **Correction:** Added explicit, configurable `drift_only_benefit_map` (`none=0.0, minor=0.04, moderate=0.08, severe=0.14`) used whenever `use_performance_trigger=False` and `use_cost_gate=True`.
- **Regression test:** `test_task2_wo_perf_trigger_decoupled_from_cost_gate`.

### Task 3 — Numerical Robustness in Correlation (`src/driftpulse/detectors/correlation.py`)
- **Problem:** `np.corrcoef` produced divide-by-zero `RuntimeWarning`s when a feature (e.g., `vicprice` on `ELEC2`) became constant inside a permuted sub-window.
- **Correction:** Replaced `np.corrcoef` / pandas `.corr` inside `_corr_matrix` with mathematically clean centered column norms (`norms > 1e-12` mask), setting invalid off-diagonals to `0.0` and diagonals to `1.0` with **zero warning suppression**. Handles Pearson, Spearman (`rankdata`), constant columns, zero variance, NaNs, Infs, and `n < 2` / `d < 2`.
- **Regression test:** `test_task3_correlation_zero_variance_nan_inf_no_warnings` (enforced with `warnings.simplefilter("error", RuntimeWarning)`) + live `ELEC2` check (`0` warnings).

---

## 3. Before-and-After Experimental Comparisons (Historical Preserved)

### 3.1 Task 1 — `dependency_change` (5 Seeds, `label_delay=1`)
Historical Phase 6 source: [phase6_benchmark_summary.csv](reports/phase6/phase6_benchmark_summary.csv)  
Verification source: [task1_dependency_change_comparison.csv](reports/final_verification/task1_dependency_change_comparison.csv)

| Policy | Mean F1 | Post-Drift F1 | Post-Drift Log Loss | Mean Evals | Accepted | Rejected | Mean Wall (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `driftpulse_v2` *(before fix, Phase 6)* | 0.5783 | 0.5127 | 1.2869 | 2.2 | 1.2 | 1.0 | 12.68 |
| **`driftpulse_v2_fixed` *(after fix)*** | **0.6156 (+0.0373)** | **0.5687 (+0.0560)** | **1.0540 (−0.2329)** | 2.6 | 1.4 | 1.2 | 15.96 |
| `fixed_interval` | 0.6687 | 0.6511 | 0.8623 | 4.0 | 4.0 | 0.0 | 1.69 |
| `simple_multi_detector` | 0.6816 | 0.6676 | 0.8076 | 8.0 | 8.0 | 0.0 | 3.00 |
| `no_retrain` / `simple_ks_threshold` | 0.4594 | 0.3344 | 1.8020 | 0.0 | 0.0 | 0.0 | 0.51 |

**Honest conclusion:** Fixing rejected-candidate cooldown produced a genuine, measured improvement (`+0.0560` post-drift F1, `−0.2329` log loss with only `+0.4` extra evals), yet `driftpulse_v2_fixed` **still trails** `fixed_interval` and `simple_multi_detector` on abrupt `dependency_change` because it waits for both persistence confirmation and delayed labels and still trains early candidates on mixed pre-/post-drift windows (`max_train_windows=4`).

### 3.2 Task 2 — Decoupled `wo_perf_trigger` Ablation (6 Scenarios × 3 Seeds)
Historical Phase 6 source: [phase6_ablation_summary.csv](reports/phase6/phase6_ablation_summary.csv)  
Verification source: [task2_ablation_comparison.csv](reports/final_verification/task2_ablation_comparison.csv)

| Ablation | Mean F1 | Post-Drift F1 | Mean Log Loss | Mean Evals | Accepted | Rejected | Unnec. Proms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `wo_perf_trigger` *(before fix — coupled bug)* | 0.6210 | 0.5766 | 0.8656 | **0.00** | 0.00 | 0.00 | 0.00 |
| **`wo_perf_trigger_decoupled` *(after fix)*** | **0.6495** | **0.6193** | **0.7766** | **2.50** | 0.78 | 1.72 | **0.39** |
| `complete_driftpulse_v2_fixed` *(after Task 1)* | **0.6596** | **0.6344** | **0.7333** | 2.72 | 0.83 | 1.89 | **0.28** |
| `wo_paired_gate_and_cost_fixed` *(after Task 1)* | 0.6545 | 0.6268 | 0.7656 | 2.11 | 0.94 | 1.17 | 0.28 |

**Interpretation update:** The historical `wo_perf_trigger` collapse (`0.00` evals) was caused by the coupling bug. Once properly decoupled, `wo_perf_trigger_decoupled` **actively evaluates (`2.50` evals)** and still trails `complete_driftpulse_v2_fixed` by **`−0.0151` post-drift F1**, **`+0.0433` log loss**, and **`+39%` unnecessary promotions (`0.39` vs `0.28`)** — giving a much cleaner, scientifically valid measurement of the performance trigger's true value.

### 3.3 Task 4 — Cross-Model Generalisation on Real-World `ELEC2` (25 Windows × 1,000 Rows, `seed=42, delay=1`)
Source: [task4_elec2_cross_model.csv](reports/final_verification/task4_elec2_cross_model.csv)

| Model | Policy | Mean F1 | Mean Acc | Mean Log Loss | Evals | Accepted | Rejected | Rollbacks | Retrain/Val (s) | Wall (s) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `HistGradientBoosting` | `no_retrain` | 0.4037 | 0.6358 | 1.1206 | 0 | 0 | 0 | 0 | 0.00 | 32.21 |
| `HistGradientBoosting` | `fixed_interval` | 0.6295 | 0.7624 | 0.8141 | 6 | 6 | 0 | 0 | 2.97 | 35.28 |
| `HistGradientBoosting` | `simple_multi_detector` | **0.6670** | 0.7747 | **0.6715** | 24 | 24 | 0 | 0 | 11.67 | 43.99 |
| `HistGradientBoosting` | `driftpulse_v2` | 0.6524 | **0.7770** | 0.7265 | **6** | **5** | 1 | 0 | 18.99 | 54.36 |
| `RandomForest` | `no_retrain` | 0.3955 | 0.6608 | 0.6973 | 0 | 0 | 0 | 0 | 0.00 | 33.69 |
| `RandomForest` | `fixed_interval` | 0.6418 | 0.7750 | 0.5263 | 6 | 6 | 0 | 0 | 5.61 | 39.96 |
| `RandomForest` | `simple_multi_detector` | **0.6712** | **0.7831** | **0.5063** | 24 | 24 | 0 | 0 | 22.25 | 56.20 |
| `RandomForest` | `driftpulse_v2` | 0.5667 | 0.7237 | 0.5531 | **6** | **4** | 2 | **1** | 21.11 | 57.56 |
| `LogisticRegression` | `no_retrain` | 0.2733 | 0.6417 | 0.5968 | 0 | 0 | 0 | 0 | 0.00 | 31.43 |
| `LogisticRegression` | `fixed_interval` | 0.5332 | 0.6706 | 0.5877 | 6 | 6 | 0 | 0 | 0.16 | 31.88 |
| `LogisticRegression` | `simple_multi_detector` | **0.5570** | **0.6904** | **0.5678** | 24 | 24 | 0 | 0 | 0.60 | 32.10 |
| `LogisticRegression` | `driftpulse_v2` | 0.5076 | 0.6798 | 0.5776 | **8** | **4** | 4 | **1** | 21.18 | 57.21 |

**Key generalisation finding:** On `ELEC2`, `driftpulse_v2` slashed promotions by **75–83%** across all 3 models, triggered **2 real rollbacks** (`RandomForest` and `LogisticRegression`), and achieved best accuracy on `HistGradientBoosting` (`0.7770`), **yet** trailed `simple_multi_detector` on F1 for `RandomForest` (`−0.1045`) and `LogisticRegression` (`−0.0494`) and incurred **dramatically higher wall time on `LogisticRegression`** (`57.21 s` vs `32.10 s`).

### 3.4 Single-Evaluation Validation Overhead on `ELEC2` (`HistGradientBoosting`)
- `fit_replace` (no validation gate): **`0.1022 s`**
- `simple_f1_gate` (val only `0.0242 s`): **`0.1208 s`**
- `paired_bootstrap_250` (val only `0.6535 s`): **`0.7481 s` (`7.32×` slower than replacing directly!)**

---

## 4. Energy-Awareness Verification (Task 5)

| Measurement Category | Status | What Is Actually Measured |
| --- | --- | --- |
| **Runtime & CPU time** | Measured directly | `time.perf_counter()`, `time.process_time()`, `ComponentProfiler` |
| **Memory & threads** | Measured directly | `psutil` RSS delta, `tracemalloc` peak Python alloc, `num_threads()` |
| **CPU package energy** | **Unavailable (`method="none"`)** | Windows host lacks unprivileged Intel/AMD RAPL counters |
| **GPU power / energy** | **Unavailable (`nvml`)** | `pynvml` returned `Insufficient Permissions` |
| **Estimated / TDP energy** | **Intentionally NOT used** | Zero TDP or cloud-carbon estimates fabricated or substituted |

- **Claimable:** DriftPulse reduces *retraining operations* (`75–97%` fewer promotions across harmless shifts and `ELEC2`), and measures exact CPU/wall time and Python memory overhead.
- **NOT claimable:** DriftPulse has **not** empirically proven Joule/Watt-hour energy savings on this Windows machine, nor can fewer retrains be equated to lower energy when a heavy bootstrap validation gate exceeds model retraining wall time.

---

## 5. Research Claims Assessment

### Supported by Executed Evidence
1. Marginal detectors (`KS`, `Wasserstein`, `PSI`, `JS numeric`) are blind to marginal-preserving correlation flips (`recall=0.000`), while `Correlation Frobenius` and `RBF-MMD` achieve `recall=1.000`.
2. All input-only drift detectors remain near null noise on `pure_concept_drift` (`UNION_holm`/`bonf` recall `0.000`).
3. Plus-one permutation p-value resolution (`1/(B+1)`) interacts directly with cross-detector multiplicity: `B=150` blocked single-detector `categorical_shift` across `m=8` detectors (`8/151=0.053 > 0.05`); `B=499` restored `recall=1.000`.
4. Reference-window subsampling (`200/600`) amplified cluster-level FPR variance for MMD (`0.0917–0.1000`, max seed `0.333`); full `600`-row reference + `min_mmd2=0.005` dropped null FPR to `0.0250`.
5. Marginal detectors are highly redundant (`ρ=0.84–0.998`), categorical detectors are redundant (`ρ=0.998`), and `correlation_frobenius` is orthogonal (`ρ ∈ [-0.129, +0.049]`); arbitrary Dirichlet weights swing F1 across `[0.284, 0.979]`.
6. Delayed-label performance monitoring recovers substantial F1 on `pure_concept_drift` (`0.2895 → 0.4342` at `d=1`) while reducing unnecessary promotions on harmless shifts (`0.0–0.4` vs `4.0–8.4`).
7. On lightweight tabular models (`ELEC2`), paired bootstrap validation can cost `7×–35×` more wall time than retraining directly.

### NOT Yet Supported (Do Not Claim)
1. **Energy savings in Joules/kWh** (no direct energy counters on this Windows host).
2. **Universal superiority over simple retraining policies** (`driftpulse_v2` trailed `simple_multi_detector` on `dependency_change`, `RandomForest` `ELEC2`, and `LogisticRegression` `ELEC2`).
3. **Generalisation beyond `ELEC2`** (only one real-world dataset tested).
4. **Algorithmic novelty** (all individual statistical tests are established methods).
5. **Production readiness** (local CLI research prototype only; web UI is a design spec in [WEB_EXPERIENCE_DESIGN.md](WEB_EXPERIENCE_DESIGN.md)).

---

## 6. What Remains Unresolved / Deferred
- Second real-world chronological dataset (not added here to avoid scope creep and keep verification strictly focused).
- Linux RAPL energy counter validation run.
- Adaptive fast-path validation (McNemar-only when retraining cost is low) and adaptive post-drift training window truncation.
- `alibi-detect 0.13.0` compatibility (conflicts with Python `3.13.5` / NumPy `2.5.4` / Pandas `3.1.0`).
- Unused legacy config keys retained in `configs/default.yaml` (`require_labels_for_auto_eval`, `wait_on_single_window_drift`).
- Web frontend implementation (deferred; design completed in [WEB_EXPERIENCE_DESIGN.md](WEB_EXPERIENCE_DESIGN.md)).
