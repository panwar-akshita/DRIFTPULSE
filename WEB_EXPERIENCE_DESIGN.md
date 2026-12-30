# DriftPulse — Web Experience & Visual Identity Design Specification

> **Implementation boundary:** This document is a **design & architecture specification only**. Per project instructions, no frontend application code has been written yet. Frontend work should begin only after the Python core verification and final audit are accepted.

---

## 1. Visual Identity & Anti-Template Philosophy

DriftPulse is **scientific ML infrastructure**, not a SaaS marketing template or generic admin panel.

### Explicitly Rejected Patterns
- Left sidebar + top header + uniform grid of rounded KPI cards.
- Purple/indigo/cyan neon gradients, glowing borders, glassmorphism, floating particles, or abstract "AI brain" artwork.
- Dark-only "hacker terminal" monotony.
- Decorative animations that convey no statistical meaning.

### Core Creative Direction: *Laboratory Instrument × Contemporary Editorial Journal*
Think of an **oscilloscope logbook printed by a modern design press**:
- **Surfaces alternate purposefully between light and dark bands:** crisp warm paper (`#F5F2EB`) for reading statistical evidence, explanations, and comparative tables; deep graphite (`#1B1D1C`) for live stream waveforms and calibration plots where high-contrast traces shine.
- **Hairline structure (`1px solid`), not drop shadows:** sections are divided by crisp editorial rules, asymmetric column proportions (e.g., `7fr / 5fr`, `3fr / 9fr`), generous whitespace, and index numbers (`01`, `02`, `03`) reminiscent of research instruments.
- **Honest status language:** every metric visually stamps its provenance tag — `LIVE STREAM`, `HISTORICAL RUN`, `DEMO SYNTHETIC`, or `ENERGY: UNAVAILABLE` — so users can never confuse illustrative data with measured artifacts.

---

## 2. Colour Palette & Typography Direction

### Palette (Light Editorial + Graphite Instrument)
| Role | Token | Hex | Usage |
| --- | --- | --- | --- |
| Primary paper surface | `--paper` | `#F5F2EB` | Main reading surface, evidence ledger, reports |
| Subtle inset surface | `--stone` | `#EAE5DA` | Table headers, secondary panels, rule bands |
| Primary ink | `--ink` | `#1C1E1C` | Headings, body text, high-contrast figures |
| Muted ink | `--ink-muted` | `#5E625D` | Captions, metadata, axis labels, provenance notes |
| Hairline rule | `--rule` | `#D2CCC0` | Section dividers, ledger rows, plot gridlines |
| Instrument canvas | `--graphite` | `#181B1A` | Live stream timeline & kernel/distribution overlays |
| Primary accent (healthy / calibrated) | `--forest` | `#2E5A44` | `MONITOR` state, calibrated thresholds, accepted gains |
| Secondary accent (caution / waiting) | `--olive` | `#7A7F3A` | `WAIT` state, persistence counting, delayed-label gaps |
| Alert accent (drift / rejected / harmful) | `--terracotta` | `#B84A2F` | Confirmed drift, `EVALUATE_RETRAIN`, calibration drop |
| Data-series neutral | `--slate` | `#4A5B66` | Baseline comparison traces (`fixed_interval`, `no_retrain`) |

### Typography
- **Display / Editorial Headings:** *Newsreader* or *Instrument Serif* (tight tracking, high-contrast optical size) — gives DriftPulse unmistakable scholarly authority, never startup boilerplate.
- **UI & Analytical Prose:** *Inter* or *IBM Plex Sans* (clean, legible tables and rationales).
- **Numerical Readouts, Equations & Detector Vectors:** *IBM Plex Mono* / *JetBrains Mono* with `font-variant-numeric: tabular-nums` so columns of p-values, statistics, and timings align vertically like a calibrated instrument.

---

## 3. Homepage Concept (No Generic Hero-Plus-Buttons)

Instead of a centered headline + subcopy + two buttons, the landing viewport opens as a **live, full-width horizontal *Pulse Strip*** — an asymmetric two-zone composition:

```text
+---------------------------------------------------------------------------------+
|  DRIFTPULSE                                         [Stream] [Lab] [Benchmarks] |
|  -----------------------------------------------------------------------------  |
|  Unsupervised distribution drift intelligence        PROVENANCE: DEMO SYNTHETIC |
|  & retraining governance for evolving ML.            ENERGY: UNAVAILABLE (WIN)  |
|                                                                                 |
|  +--- 01 / STREAM TRACE (graphite band) ------------------------------------+   |
|  |  ref dist (hairline)   w0  w1  w2  w3 | w4  w5  w6  w7  w8  w9  w10 w11  |   |
|  |  ~~~~\______/~~~~~ ~~~\___/~~  ~~\___/  |  == dependency flip ==         |   |
|  |  KS    : .  .  .  .  | .  .  .  .  .  .  .  .   (blind: 0.000)           |   |
|  |  Corr  : .  .  .  .  | #  #  #  #  #  #  #  #   (flagged: 2.14)          |   |
|  |  MMD   : .  .  o  .  | #  #  #  #  #  #  #  #   (flagged: 0.023)         |   |
|  |  State : M  M  W  M  | W  E* M  M  M  M  M  M   [E* = eval -> promote]   |   |
|  +--------------------------------------------------------------------------+   |
|                                                                                 |
|  02 / WHY NOT JUST RETRAIN?                                                     |
|  Three compact interactive hairline strips — user toggles scenario:             |
|  [ Harmless Shift ]  [ Dependency Flip ]  [ Pure Concept Drift ]                |
|  Side-by-side miniature SVG density + (x0,x1) scatter + prequential F1 delta.   |
+---------------------------------------------------------------------------------+
```

**Why this works:** In 3 seconds, without reading a single marketing buzzword, a visitor *sees*:
1. Chronological windows arriving against a frozen reference.
2. Detectors **disagreeing** honestly (KS flat, Correlation & MMD lighting up on a correlation flip!).
3. The governor waiting (`W`) on a single-window blip (`w2`), evaluating (`E*`) once persistent, and **NOT** retraining blindly.
4. Honest provenance & hardware energy status printed right in the colophon.

---

## 4. Information Architecture & Page Structure

Top-level editorial index (`4` focused views — no sidebar!):

1. **`/` — Pulse (Live Concept & Scenario Walkthrough):** Interactive stream ribbon explaining the pipeline end-to-end; lets visitors step window-by-window (`w0..w11`) through real saved JSON runs (e.g., Phase 1–6 artifacts) or trigger a live simulation via the Python backend.
2. **`/inspect` — Evidence Ledger (Per-Window Detector & Distribution Lab):**
   - Asymmetric split: **Left (45%)** interactive distribution comparator (overlaid reference vs current ECDF/KDE for marginals, `(x0, x1)` covariance contour flip ellipse, categorical frequency dumbbell chart showing `__UNSEEN__` buckets).
   - **Right (55%)** preserved **Evidence Ledger** — expandable hairline rows showing *every* detector's raw statistic, p-value, BH/Holm q-value, effect-size gate, reliability flag, execution time (ms), and plain-English explanation (never hidden behind one scalar score!).
3. **`/governor` — Decision & Validation Timeline:**
   - Horizontal **state rail** (`MONITOR` / `WAIT` / `EVALUATE_RETRAIN` / `COOLDOWN` / `ROLLBACK`) synchronized with the delayed-label horizon marker (`t - label_delay`, visually hatched as *"labels not yet arrived"* so anti-leakage is unmistakably visible!).
   - Interactive **candidate gate drawer**: shows paired McNemar 2×2 discordance table, bootstrap ΔF1 confidence interval whisker, Δlog-loss bar, and exact accept/reject rationale.
   - **Version lineage rail** showing archived, active, rejected, and rolled-back model versions.
4. **`/benchmarks` — Experimental Archive & Resource Telemetry:**
   - Loads **actual saved artifacts** (`reports/phase*/`) with provenance badges:
     - Interactive **Null Audit Forest Plot** (`seed_cluster_t_ci_95` vs `nominal_wilson_ci_95_iid_ref` across all 10 seeds — click any seed to inspect its false positives!).
     - **Detector Redundancy Matrix** (hover highlights correlated blocks: marginal `ρ≈0.92–0.998`, categorical `ρ=0.998`, orthogonal dependence `ρ∈[-0.13, +0.05]`).
     - **Effort vs. Predictive Quality Frontier** (interactive scatter toggling between `post_drift_f1`, `post_drift_log_loss`, and `wall_time_s`, highlighting honest negative findings like ELEC2 bootstrap wall-time inversion!).
     - **Hardware Telemetry Strip** separating directly measured wall/CPU/RSS/`tracemalloc` numbers from `ENERGY: UNAVAILABLE (Windows host without unprivileged RAPL)`.

---

## 5. Interactive Visualisation Concepts (Wireframes)

### A. Anti-Leakage Horizon Rail (`/governor`)
```text
w0    w1    w2    w3    w4    w5  |  w6  (now)  |  w7  w8  w9 ...
[---- labels available ----]      |  /////////  |  [future: locked]
                         ^           ^
               last labeled (t-d)  features only (X_t)
```
Hovering `w6` dims future windows and highlights the exact delayed slices used for candidate training (`train`) vs chronological validation (`val`).

### B. Detector Disagreement Strip (`/inspect`)
```text
Detector                   Stat      p/q-val   Gate      Status
-------------------------------------------------------------------
ks_marginal                0.102     0.840     >=0.15    QUIET
wasserstein_marginal       0.094     0.790     >=0.25    QUIET
correlation_frobenius      2.180     0.002     >=0.45    ● FLAG
rbf_mmd_pooled             0.022     0.002     >=0.005   ● FLAG
-------------------------------------------------------------------
Agreement: partial_disagreement  ·  Interpretation: dependence shift
```

### C. Cluster-Aware Null Audit Forest Plot (`/benchmarks`)
Displays each seed as a faint dot (`0%..33%`), overall mean as a crisp vertical tick, the **cluster-aware `t`-CI** as a thick ink bar, and the naive i.i.d. Wilson CI as a thin dotted bracket — visually teaching users *why* shared-reference windows widen uncertainty!

---

## 6. Frontend / Backend Integration Architecture

**Single Source of Truth:** The existing Python `driftpulse` package handles all statistics, simulations, model training, CSV loading, and saved artifact reading. Zero statistical logic is re-implemented in JavaScript.

```text
Browser (React/TypeScript)
   │  REST (JSON) + optional SSE stream for live stepping
   ▼
FastAPI Adapter (`src/driftpulse/api/`)   [future implementation]
   ├── GET  /api/health                  -> env, package versions, energy_probe
   ├── GET  /api/artifacts/phases        -> index of saved real CSV/JSON runs
   ├── GET  /api/artifacts/{phase}/{id}  -> verified raw tables & metadata
   ├── POST /api/simulate                -> runs existing driftpulse engine (seeded)
   ├── GET  /api/simulate/{run_id}/w/{t} -> per-window evidence + delayed labels
   └── POST /api/upload-csv              -> validates via data/loader.py
   │
   ▼
Existing `driftpulse.*` Core (unchanged) + `reports/` + `artifacts/`
```

---

## 7. Recommended Frontend Technology Stack
- **Framework:** **React + TypeScript + Vite** (clean, fast, zero SSR overhead, easily runs locally on Windows next to FastAPI).
- **Styling:** **Tailwind CSS v4** with custom CSS variables for `--paper`, `--stone`, `--graphite`, `--forest`, `--olive`, `--terracotta` (strictly avoiding default UI-kit chrome).
- **Visualisations:** **D3.js** (or **Visx**) for bespoke SVG distributions, covariance ellipses, pulse strips, forest plots, and horizon rails — *not* generic Chart.js/Recharts pie-and-bar templates.
- **Motion:** **Framer Motion** used sparingly and purposefully (e.g., morphing reference-to-current KDE curve and stepping window scrubber; respects `prefers-reduced-motion`).
- **Backend Bridge:** **FastAPI** (already installed globally in the owner's Python 3.13 environment — `fastapi 0.142.2`, `uvicorn 0.54.0` — though add explicitly to optional extra `[web]` in `pyproject.toml` when implementing).
- **Accessibility:** WCAG AA contrast on both `--paper` and `--graphite` surfaces, keyboard-navigable window scrubber, pattern/shape markers alongside color (`● FLAG`, `▲ WAIT`, `· QUIET`) for colorblind safety.

---

## 8. Key User Journeys
1. **Student / Reviewer Understanding Drift Types (2 min):** Opens `/` → toggles *Harmless Shift*, *Dependency Flip*, and *Pure Concept Drift* → sees why KS fails on correlation flips, why input-only tests fail on concept drift, and why the governor suppresses noise.
2. **ML Engineer Auditing One Retraining Decision (3 min):** Navigates to `/inspect` → selects window `w5` of `dependency_change` → inspects `correlation_frobenius` pair shift (`x0__x1: Δr=+1.51`) → jumps to `/governor` → inspects paired McNemar/bootstrap rationale and anti-leakage label horizon.
3. **Researcher Reproducing & Checking Negative Findings (5 min):** Opens `/benchmarks` → compares historical Phase 2 vs Phase 2.1 null audit forest plots → toggles Phase 6 ELEC2 `wall_time_s` vs `accepted_promotions` → downloads exact config YAML + raw CSV directly from the API.
