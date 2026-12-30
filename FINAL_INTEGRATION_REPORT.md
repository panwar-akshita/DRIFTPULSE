# DriftPulse — Final Integration & Verification Report

> **Date:** 2026-12-30  
> **Scope:** Completion & verification of the 4 final development stage areas: (1) React + TypeScript + D3 Web UI + FastAPI adapter, (2) hardware-gated CPU/GPU energy probe verification, (3) isolated `alibi-detect 0.13.0` cross-check, and (4) second real-world dataset (`Bike Sharing Demand` v2) generalisation benchmark.

---

## 1. Summary of Completed Work

| Task | Status | Key Artifact / Evidence |
|---|---|---|
| **1. Frontend + FastAPI Adapter** | **Implemented, Built & Browser-Verified** | [`src/driftpulse/api/`](src/driftpulse/api/), [`web/`](web/), [`docs/api_reference.md`](docs/api_reference.md), [`docs/frontend_architecture.md`](docs/frontend_architecture.md) |
| **2. Real CPU/GPU Energy Probe** | **Verified & Honestly Reported `unavailable`** | [`reports/energy/energy_telemetry_report.md`](reports/energy/energy_telemetry_report.md) — Windows lacks unprivileged RAPL; NVML returns `Insufficient Permissions` |
| **3. `alibi-detect 0.13.0` Prototype** | **Verified in Isolated Python 3.11.9 Venv** | [`reports/alibi_detect/alibi_detect_report.md`](reports/alibi_detect/alibi_detect_report.md), [`reports/alibi_detect/alibi_comparison.csv`](reports/alibi_detect/alibi_comparison.csv) |
| **4. Second Real-World Dataset** | **Implemented, Executed & Registered in API** | [`reports/bike_sharing/bike_sharing_report.md`](reports/bike_sharing/bike_sharing_report.md), [`data/public/bike_sharing.csv`](data/public/bike_sharing.csv) |
| **5. Testing & Integration** | **Passed (`42/42` pytest, `0`-error Vite build, live browser E2E)** | `tests/integration/test_api.py` (`4` new API tests + `38` core tests) |
| **6. Clean Distributable Archive** | **Rebuilt & Integrity-Checked** | `DRIFTPULSE_FINAL.zip` (excludes `.venv`, `.venv-alibi`, `node_modules`, caches, logs) |

---

## 2. Verification Results (Actual Executed Outputs)

### A. Automated Test Suite (`pytest -q`, `OMP_NUM_THREADS=1`)
```text
42 passed, 1 warning in 21.86s
```
- `tests/integration/test_api.py`: `4 passed` (health/status/telemetry, experiments incl. `bike_sharing`, live simulate + distributions/evidence/governor/models + 404/422 error handling, JSON CSV upload validation)
- `tests/integration/test_end_to_end.py`: `3 passed`
- `tests/unit/test_data_and_simulation.py`: `4 passed`
- `tests/unit/test_detectors.py`: `6 passed`
- `tests/unit/test_final_corrections.py`: `4 passed`
- `tests/unit/test_governor_and_models.py`: `3 passed`
- `tests/unit/test_new_scenarios.py`: `5 passed`
- `tests/unit/test_phase2_detectors.py`: `7 passed`
- `tests/unit/test_phases3_4_5.py`: `6 passed`
- Single warning: `StarletteDeprecationWarning` (`httpx` vs `httpx2` inside `fastapi.testclient`).

### B. Frontend Production Build (`npm.cmd --prefix web run build`)
```text
tsc -b && vite build
✓ 65 modules transformed.
dist/index.html                   0.91 kB │ gzip:  0.50 kB
dist/assets/index--lWneQGg.css   21.12 kB │ gzip:  4.90 kB
dist/assets/index-Bu9qlzFW.js   225.73 kB │ gzip: 70.91 kB
✓ built in 1.48s
```

### C. CLI Commands
- `python -m driftpulse.cli validate --config configs/default.yaml`: exited `0`, `Status: OK`, energy probe `available=False (none)`.
- `python -m driftpulse.cli simulate --scenario dependency_change --seed 42`: exited `0`, `KS recall=0.0`, `Corr recall=1.0 (delay=0)`, `MMD recall=1.0 (delay=0)`, state progression `MONITOR -> WAIT -> EVALUATE_RETRAIN`, `wall_time_s=4.99s`.

### D. Live Browser E2E Verification (`http://127.0.0.1:5173` -> FastAPI `:8000`)
- Verified warm paper (`#F5F2EB`) + graphite (`#181B1A`) editorial-scientific identity with top horizontal navigation (`01 PULSE`, `02 EVIDENCE`, `03 GOVERNOR`, `04 ARCHIVE`, `05 TELEMETRY`) and **no** sidebar SaaS layout.
- Zero console errors; all core API endpoints returned `200 OK` (two transient React StrictMode initial-mount aborted fetches resolved cleanly before `200 OK` succeeded).
- Verified live run `7c2b143fb8a8` (`dependency_change` / `driftpulse_v2`, `9.51s` wall): `PulseStrip` populated `w0–w11`, clicking `w4` updated KDE marginals, joint scatter (`r_ref=0.77`, `r_cur=-0.76`), expandable `EvidenceLedger` (`correlation_frobenius`: `||R_ref - R_cur||_F = 2.178`), `GovernorLab` anti-leakage label horizon (`delay=1`, `800` accessible delayed rows), prequential F1/LL SVG curve, and `Model Lineage` (`v0 archived`, `v1 archived`, `v2 active`).
- Verified Benchmark Archive tabs: `bike_sharing` (5-row CSV table), `phase2_1` (13-row Null-Audit Forest Plot comparing cluster t-CI vs i.i.d. Wilson CI), and `phase3` (8×8 Spearman Redundancy Matrix).
- Verified honest telemetry panel: live CPU/RAM/wall/CPU-time measured; `CPU Energy (J): unavailable` and `GPU Power (W): unavailable` (`Insufficient Permissions`).
- Verified responsive layout at `1280×800`: zero horizontal overflow, zero overlaps, zero clipping.

---

## 3. Isolated `alibi-detect 0.13.0` Findings
- Installed cleanly inside `.venv-alibi` (Python `3.11.9`, `numpy 1.26.4`, `pandas 2.3.3`, `scipy 1.17.1`, `Pillow 10.4.0`, `numba 0.59.1`) without touching `.venv` (Python `3.13.5`).
- **`KSDetector` vs `KSDrift (fdr)`:** `4/4` decision agreement and exact statistic match (`0.12`, `0.6675`, `0.12`, `0.14`) across `stationary`, `harmful_marginal_shift`, `dependency_change`, and `categorical_shift`.
- **`ChiSquareDetector` vs `ChiSquareDrift (fdr)`:** exact decision agreement (`True/True`) and exact algebraic identity (`sqrt(163.049072 / 600) = 0.521295 = Cramér's V`).
- **`MMDDrift`:** unavailable in base `alibi-detect==0.13.0` without installing optional PyTorch or TensorFlow (`ImportError: Framework.PYTORCH not installed`).
- Decision: retain DriftPulse's lightweight NumPy/SciPy detectors in core `.venv`; keep `.venv-alibi` as an optional external verification benchmark.

---

## 4. Bike Sharing Demand (v2) Generalisation Findings
- Dataset: OpenML `Bike_Sharing_Demand` v2 / UCI CC-BY 4.0 (`17,379` rows, `14` chronological windows of `1,000` rows, `year`/`month` dropped, target binarized via **reference-only median `count = 57.0`**).
- `no_retrain`: F1 `0.9248`, acc `0.8964`, LL `0.3005`, `0` prom, wall `21.23s`.
- `fixed_interval`: F1 `0.9547`, acc `0.9354`, LL `0.1731`, `3` prom, wall `24.36s`.
- `simple_ks_threshold`: F1 **`0.9588`**, acc **`0.9411`**, LL **`0.1670`**, `12` prom, wall `29.30s`.
- `simple_multi_detector`: F1 `0.9561`, acc `0.9380`, LL `0.1708`, `13` prom, wall `29.62s`.
- `driftpulse_v2`: F1 `0.9376`, acc `0.9146`, LL `0.2392`, `2` evals / **`1` accepted (-92% vs multi)** / `1` rejected, wall **`28.27s`** (`1.36s` faster than `simple_multi_detector`).
- Honest caveat: on mild seasonal drift with a strong `no_retrain` baseline, `driftpulse_v2` cuts promotions sharply and runs slightly faster than `simple_multi_detector`, **but** trails `simple_ks_threshold` by `-0.0212` F1 and `fixed_interval` by `-0.0171` F1. Also, `unnecessary_evals`/`unnecessary_promotions` columns in the raw CSV are not ground-truth harm labels on real-world streams.

---

## 5. What Can and Cannot Legitimately Be Claimed

### Supported Claims
- DriftPulse provides a strictly decoupled, leak-free, reproducible monitoring + governance research testbed verified by `42` automated tests and an interactive editorial web instrument backed by FastAPI.
- Multi-dimensional detection catches structural `dependency_change` shifts (`Corr`/`MMD` recall `1.0`) that marginal `KS` completely misses (`recall 0.0`).
- `KSDetector` and `ChiSquareDetector` match `alibi-detect 0.13.0` mathematically on identical seeded inputs.
- On two real-world chronological streams (`ELEC2`, `Bike Sharing Demand`), `driftpulse_v2` substantially reduces accepted promotions (`5` vs `24` on `ELEC2`; `1` vs `13` on `Bike Sharing`), with measurable accuracy/runtime trade-offs clearly documented.

### Unsupported Claims (Explicitly Disclaimed)
- **No proven Joule/kWh/CO₂e energy savings** on this Windows host (hardware counters are `unavailable`).
- **No universal superiority** of `driftpulse_v2` over `fixed_interval` or `simple_multi_detector` (it trails on `dependency_change` and `Bike Sharing` F1, and incurs paired-bootstrap validation overhead on `ELEC2`).
- **No algorithmic novelty claim** over existing statistical detectors or published retraining frameworks.
- **No claim that input-only drift proves concept drift.**

---

## 6. Startup Commands (Local Reproduction)
```powershell
# Terminal 1 — FastAPI Backend
$env:MPLCONFIGDIR = 'C:\Users\akshi\AppData\Local\Temp\mpl_dp'
$env:OMP_NUM_THREADS = '1'
.\.venv\Scripts\python.exe -m uvicorn driftpulse.api.app:app --host 127.0.0.1 --port 8000

# Terminal 2 — Web Frontend
npm.cmd --prefix web run dev -- --host 127.0.0.1 --port 5173
```
Open `http://127.0.0.1:5173/` for the DriftPulse web interface and `http://127.0.0.1:8000/docs` for the OpenAPI schema.
