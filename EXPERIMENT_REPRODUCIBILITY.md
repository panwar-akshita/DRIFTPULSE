# DriftPulse — Experiment Reproducibility Guide

This document provides exact commands, configuration files, environment specifications, and expected output locations to reproduce every DriftPulse experiment cleanly from scratch.

---

## 1. Verified Reference Environment
From `artifacts/phase1/metadata.json` and `reports/phase5/phase5_telemetry_summary.json`:
- **OS:** `Windows-11-10.0.26300-SP0`
- **CPU:** `Intel64 Family 6 Model 183 Stepping 1, GenuineIntel` (`20` logical CPUs)
- **RAM:** `23.71 GB`
- **Python:** `3.13.5`
- **Key Packages:** `numpy 2.5.4`, `pandas 3.1.0`, `scipy 1.18.1`, `scikit-learn 1.10.0`, `matplotlib 3.11.2`, `psutil 7.2.2`, `PyYAML 6.0.3`, `pytest 9.1.1`
- **Energy Counter Status:** `unavailable` (`method="none"` — Windows does not expose unprivileged RAPL counters; no TDP estimate substituted)

---

## 2. Clean Installation (Windows PowerShell)

```powershell
# Option A: Inheriting existing scientific system packages (fast, verified on this machine)
python -m venv .venv --system-site-packages
.\.venv\Scripts\python.exe -m pip install scikit-learn matplotlib
.\.venv\Scripts\python.exe -m pip install -e . --no-deps

# Option B: Isolated fresh virtual environment (requires internet access)
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install -e . --no-deps
```

Set environment variables for single-threaded BLAS/OpenMP timing consistency and writable Matplotlib cache:
```powershell
$env:MPLCONFIGDIR = 'C:\Users\akshi\AppData\Local\Temp\mpl_dp'
$env:OMP_NUM_THREADS = '1'
```

---

## 3. Configuration Documentation

| Config File | Purpose | Key Settings |
| --- | --- | --- |
| `configs/default.yaml` | Default single-run CLI simulation | `n_reference=600`, `window_size=200`, `n_windows=12`, `label_delay_windows=1`, `alpha=0.05` |
| `configs/experiments/phase1_feasibility.yaml` | Phase 1 proof-of-feasibility | 4 scenarios × 4 policies × 3 seeds (`[42, 101, 202]`) |
| `configs/experiments/phase2_detectors.yaml` | Phase 2 detector benchmark & null audit | 10-seed null audit (`120` win), `B=150`, `max_samples=200`, 10 scenarios × 3 seeds |
| `configs/experiments/phase2_1_verify.yaml` | Phase 2.1 fixes verification | `B=499`, `max_ref_samples=600`, `min_mmd2=0.005`, `fallback_monte_carlo=true` |

> **Compatibility note:** `configs/default.yaml` retains two unused Phase 1 keys (`governor.require_labels_for_auto_eval`, `governor.wait_on_single_window_drift`) strictly for historical config continuity; they are not consumed by `RetrainingGovernor`.

---

## 4. Reproducing Tests & Every Experiment

```powershell
# Environment check
.\.venv\Scripts\python.exe -m driftpulse.cli validate --config configs/default.yaml

# Complete automated test suite (38 tests)
.\.venv\Scripts\python.exe -m pytest

# Phase 1 — End-to-End Feasibility (48 runs) -> artifacts/phase1/, reports/feasibility/
.\.venv\Scripts\python.exe -m driftpulse.cli evaluate --config configs/experiments/phase1_feasibility.yaml

# Phase 2 — Frozen-Reference Detector Benchmark & Null Audit -> artifacts/phase2/, reports/phase2/
.\.venv\Scripts\python.exe -m driftpulse.cli benchmark-phase2 --config configs/experiments/phase2_detectors.yaml

# Phase 2.1 — Fixes Verification -> artifacts/phase2_1/, reports/phase2_1/
.\.venv\Scripts\python.exe -m driftpulse.cli benchmark-phase2 --config configs/experiments/phase2_1_verify.yaml

# Phase 3 — Intelligence, Aggregation, Redundancy & Persistence -> artifacts/phase3/, reports/phase3/
.\.venv\Scripts\python.exe -m driftpulse.cli run-phase --phase 3

# Phases 4 & 5 — Governor Delay Sweep + Component Profiling -> artifacts/phase4/, reports/phase4/, reports/phase5/
.\.venv\Scripts\python.exe -m driftpulse.cli run-phase --phase 4-5

# Phase 6 — 10-Scenario Benchmark (250 runs), Ablations (144 runs) & ELEC2 -> artifacts/phase6/, reports/phase6/
.\.venv\Scripts\python.exe -m driftpulse.cli run-phase --phase 6 --real-csv data/public/electricity.csv

# Final Engineering Verification (Tasks 1-4: fixed cooldown, decoupled ablation, zero-warning ELEC2, cross-model)
.\.venv\Scripts\python.exe -m driftpulse.evaluation.final_verification
```

---

## 5. Public Dataset (`ELEC2`) Provenance
- Already bundled at `data/public/electricity.csv` (`45,312` rows × `9` columns).
- Re-download command (if missing):
```powershell
.\.venv\Scripts\python.exe -c "from pathlib import Path; from sklearn.datasets import fetch_openml; Path('data/public').mkdir(parents=True, exist_ok=True); d = fetch_openml(name='electricity', version=1, as_frame=True, parser='auto'); d.frame.to_csv('data/public/electricity.csv', index=False)"
```
- Preprocessing: chronological order preserved (no shuffling); raw `date` column dropped to prevent time-index overfitting; target `class` mapped `UP -> 1`, `DOWN -> 0`; reference = rows `[0:2000]`, initial validation = `[2000:2500]`, stream windows = 25 × 1,000 rows `[2500:27500]`.

---

## 6. Known Reproducibility Caveats
1. **Wall-time variability:** Absolute wall times depend on background OS load; use `OMP_NUM_THREADS=1` and run benchmarks sequentially (not in parallel) when comparing timing numbers.
2. **Energy readings:** Direct CPU package energy counters are unavailable on native Windows without privileged drivers; energy fields will reproducibly read `unavailable` / `null` until executed on a Linux host with readable `/sys/class/powercap/intel-rapl`.
3. **Note on historical vs. corrected outputs:** Re-running Phases 4 and 6 now uses the Task 1–3 fixes (`cooldown` on promotion only, decoupled `wo_perf_trigger`, zero-warning correlation), so new runs should be directed to a separate folder if you wish to preserve the original historical snapshots in `reports/phase4/` and `reports/phase6/`.
