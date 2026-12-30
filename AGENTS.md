# DriftPulse Engineering & Research Rules (`AGENTS.md`)

These rules apply to all contributors and coding agents working in this repository.

## 1. Scientific Integrity
1. Never assume every detected drift requires retraining or causes performance degradation.
2. Never claim input-only drift detection proves concept drift.
3. Preserve individual detector outputs, statistics, p-values, and explanations; never hide all evidence behind a single opaque score.
4. Do not invent experimental results, citations, DOI numbers, energy readings, or novelty claims.
5. Clearly distinguish **implemented** code, **proposed** architecture, **hypotheses**, and **measured** results.
6. Never treat a p-value as a measure of practical severity.

## 2. Anti-Leakage Rules
1. Future batches, future observations, and future labels must never enter past window comparisons, detector calibration, severity estimation, governor decisions, or candidate model training/validation.
2. Reference windows and baseline models are fitted strictly on past/initial data.
3. Label delay must be respected explicitly: a decision at window `t` may only access labels from windows `<= t - label_delay`.

## 3. Architecture Separation
Keep these stages strictly decoupled:
1. **Detection** (`driftpulse.detectors`): raw statistical tests & effect sizes.
2. **Interpretation / Intelligence** (`driftpulse.intelligence`): structured evidence report, agreement/disagreement, multiple-testing summary.
3. **Decision / Governor** (`driftpulse.governor`): transparent state machine (`MONITOR`, `WAIT`, `EVALUATE_RETRAIN`) using evidence + cost + label availability.
4. **Candidate Validation** (`driftpulse.models`): chronological training, validation, acceptance/rejection, and version rollback.
5. **Telemetry** (`driftpulse.telemetry`): runtime, memory, and hardware-gated energy reporting (explicitly marked `unavailable` when unsupported).

## 4. Coding & Verification Standards
- CPU-first, Windows-compatible Python (`>=3.11`), zero mandatory cloud/paid APIs.
- Deterministic RNG seeding (`numpy.random.Generator` / explicit seeds) for all simulations, permutation tests, and model training.
- Separate software correctness tests (`pytest`) from scientific evaluation (experimental scripts).
- Every reported number must come from executing code on disk and reading the saved artifact.
- Never silently skip failing tests or failed experiments; investigate and document them.
