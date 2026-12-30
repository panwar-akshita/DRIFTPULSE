# DriftPulse

**Working Title:** Unsupervised Real-Time Distribution Drift Intelligence and Energy-Aware Retraining Governor for Production Machine Learning Systems.

> **Current Status:** **Phases 0–7 + Final Integration Stage Implemented & Verified.**  
> CPU-first, local-only, reproducible Python research prototype with a thin **FastAPI adapter** (`src/driftpulse/api/`) and a distinctive **React + TypeScript + D3 scientific instrument web interface** (`web/`). Zero fabricated results, zero fabricated energy readings.

Key reports:
- [FINAL_AUDIT_REPORT.md](FINAL_AUDIT_REPORT.md) — engineering corrections & Phase 0–7 verification
- [FINAL_INTEGRATION_REPORT.md](FINAL_INTEGRATION_REPORT.md) — frontend, FastAPI, energy probe, `alibi-detect`, and Bike Sharing integration report
- [reports/bike_sharing/bike_sharing_report.md](reports/bike_sharing/bike_sharing_report.md) — second real-world chronological benchmark
- [reports/alibi_detect/alibi_detect_report.md](reports/alibi_detect/alibi_detect_report.md) — isolated Python 3.11.9 `alibi-detect 0.13.0` comparison
- [reports/energy/energy_telemetry_report.md](reports/energy/energy_telemetry_report.md) — honest hardware-gated CPU/GPU energy probe
- [docs/frontend_architecture.md](docs/frontend_architecture.md) · [docs/api_reference.md](docs/api_reference.md) · [EXPERIMENT_REPRODUCIBILITY.md](EXPERIMENT_REPRODUCIBILITY.md)

---

## Core Research Question

> *Can an unsupervised, multi-dimensional drift monitoring and resource-aware model-maintenance framework reduce unnecessary retraining while maintaining predictive performance under evolving data distributions?*

This is an **empirical research hypothesis**, not a guaranteed claim. DriftPulse reports both positive findings and honest negative results (including where simpler baselines match or outperform `driftpulse_v2`, e.g., `dependency_change` and `Bike Sharing Demand`).

---

## Quick Start (Windows PowerShell)

### 1. Core Python Engine & CLI
```powershell
# Recommended env vars for repeatable CPU timings & writable Matplotlib cache
$env:MPLCONFIGDIR = 'C:\Users\akshi\AppData\Local\Temp\mpl_dp'
$env:OMP_NUM_THREADS = '1'

# Validate environment, packages & hardware energy probe
.\.venv\Scripts\python.exe -m driftpulse.cli validate --config configs/default.yaml

# Run full automated test suite (42 unit + integration + API tests)
.\.venv\Scripts\python.exe -m pytest -q

# Run a single synthetic scenario simulation
.\.venv\Scripts\python.exe -m driftpulse.cli simulate --scenario dependency_change --policy driftpulse_governor --seed 42
```

### 2. FastAPI Backend + Scientific Instrument Web UI
Run in two separate PowerShell terminals:

```powershell
# Terminal 1 — FastAPI adapter (http://127.0.0.1:8000, OpenAPI at /docs)
$env:MPLCONFIGDIR = 'C:\Users\akshi\AppData\Local\Temp\mpl_dp'
$env:OMP_NUM_THREADS = '1'
.\.venv\Scripts\python.exe -m uvicorn driftpulse.api.app:app --host 127.0.0.1 --port 8000
```

```powershell
# Terminal 2 — React + Vite frontend (http://127.0.0.1:5173, proxies /api -> :8000)
npm.cmd --prefix web install
npm.cmd --prefix web run dev -- --host 127.0.0.1 --port 5173
```

To verify the production frontend bundle:
```powershell
npm.cmd --prefix web run build
```

> **Windows Note:** Use `npm.cmd` instead of `npm` if PowerShell ExecutionPolicy blocks `npm.ps1`.

### 3. Optional Isolated `alibi-detect 0.13.0` Cross-Check (Python 3.11)
Do **not** install `alibi-detect 0.13.0` into `.venv` (requires `numpy<2`, `pandas<3`, `Pillow<11`). Use the separate `.venv-alibi` environment:
```powershell
.\.venv\Scripts\python.exe experiments/export_for_alibi.py
.\.venv-alibi\Scripts\python.exe experiments/alibi_detect_comparison.py
```

---

## Repository Structure

```text
DRIFTPULSE/
├── README.md
├── AGENTS.md
├── FINAL_AUDIT_REPORT.md
├── FINAL_INTEGRATION_REPORT.md
├── PHASE_7_FINALISATION_REPORT.md
├── EXPERIMENT_REPRODUCIBILITY.md
├── WEB_EXPERIENCE_DESIGN.md
├── pyproject.toml
├── requirements.txt
├── configs/                          # default.yaml + phase experiment YAMLs
├── data/public/
│   ├── electricity.csv               # OpenML electricity (ELEC2 v1, 45,312 rows)
│   └── bike_sharing.csv              # OpenML Bike_Sharing_Demand v2 (17,379 rows, UCI CC BY 4.0)
├── src/driftpulse/
│   ├── data/                         # Schema validation & local chronological CSV loader
│   ├── simulation/                   # 10 reproducible synthetic drift scenarios
│   ├── windows/                      # Fixed non-overlapping anti-leakage window manager
│   ├── detectors/                    # KS, Wasserstein-1, PSI, JS, Chi-square (+MC), Corr Frobenius, RBF-MMD, calibration
│   ├── intelligence/                 # Evidence report, cross-detector correction, redundancy, weight sensitivity
│   ├── severity/                     # Consecutive, rolling k-of-m, hysteresis persistence & severity tiers
│   ├── governor/                     # MONITOR / WAIT / EVALUATE_RETRAIN v1 + v2 (fixed cooldown-on-promotion)
│   ├── models/                       # HistGB/RF/LogReg, paired McNemar/bootstrap/log-loss gate, rollback
│   ├── telemetry/                    # ComponentProfiler, wall/CPU/RSS/tracemalloc & hardware-gated RAPL/NVML probes
│   ├── evaluation/                   # Phase 1–6, final verification, and Bike Sharing benchmark runners
│   ├── api/                          # Thin FastAPI adapter (12 HTTP endpoints, zero duplicated engine logic)
│   └── cli.py                        # CLI entry point
├── web/                              # React 18 + TS + Vite 6 + Tailwind 3 + D3 scientific instrument UI
├── tests/                            # 42 unit & integration tests (incl. FastAPI adapter & anti-leakage)
├── experiments/                      # run_experiments.py, export_for_alibi.py, alibi_detect_comparison.py
├── docs/                             # architecture, methodology, frontend_architecture, api_reference, paper_outline, etc.
├── artifacts/                        # Saved raw CSV/JSON artifacts (historical Phase 1–6 preserved untouched)
└── reports/                          # Phase reports, Bike Sharing, Alibi comparison, energy telemetry, PNG plots
```

---

## Implemented vs. Unavailable / Optional Status

| Component | Status | Notes |
| --- | --- | --- |
| Core Engine (Phases 0–7) | Implemented & tested | `42 passed, 0 failed, 0 skipped` (`pytest -q`) |
| Real-world `ELEC2` benchmark | Implemented & verified | Historical Phase 6 + cross-model (`HistGB`, `RF`, `LogReg`) |
| Real-world `Bike Sharing` v2 | Implemented & verified | Reference-only median threshold (`57.0`); `driftpulse_v2` `-92%` prom vs `simple_multi`, `-0.0185` F1, `1.36s` faster |
| FastAPI Adapter (`driftpulse.api`) | Implemented & tested | 12 endpoints; JSON CSV upload; `NaN`/`Inf` sanitized; `test_api.py` passes |
| Web UI (`web/`) | Implemented & built | Alternating warm paper (`#F5F2EB`) + graphite (`#181B1A`) editorial instrument; zero sidebar SaaS layout |
| `alibi-detect 0.13.0` cross-check | Verified in isolated `.venv-alibi` | Exact KS (`4/4`) & Chi-square (Cramér's V = $\sqrt{\chi^2/N}$) parity; `MMDDrift` requires optional PyTorch/TF |
| CPU Energy (RAPL, Joules) | **`unavailable`** | Windows exposes no unprivileged Intel/AMD RAPL interface; TDP estimates intentionally excluded |
| GPU Power (NVML, Watts) | **`unavailable`** | `nvidia-smi` / `pynvml` returns `Insufficient Permissions` without admin elevation |

---

## Scientific Integrity & Novelty Policy
DriftPulse makes **no algorithmic novelty claim**. It integrates established statistical tests inside a strictly decoupled, reproducible research testbed and reports all negative results, overhead trade-offs, and hardware measurement limitations honestly.
