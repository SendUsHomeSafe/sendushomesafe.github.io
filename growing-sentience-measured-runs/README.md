# Growing Sentience — Measured Runs

Measured run reports and per-tick datasets for Growing Sentience, SUHS's developmental artificial organism. Every number below is taken directly from the `report.json` files in this folder. Nothing here is rounded up, projected, or extrapolated.

## What this is, and what it is not

- These are engineering measurements of a developing system: tick timing, memory counts, learned nonzero weights, prediction error.
- **No claim of consciousness or sentience is made.** The name of the project is the research direction, not a result.
- **No peer review or third-party validation.** These runs were executed and recorded by SUHS. Independent examination is invited; it has not happened yet.
- **Proprietary architecture is withheld.** Results and measured numbers are published; internal architecture detail is not.
- Each run started from a fresh organism with no checkpoints. Learning was enabled. All runs: CPU, aarch64, dt = 0.1 s, 2 warmup ticks before the measured ticks.

## The runs

### Run 1 — 2026-11-26, baseline, 100 measured ticks
Files: `run-2026-11-26-baseline-100ticks-report.json`, `run-2026-11-26-baseline-100ticks-ticks.csv`

Scope as stated in the report: "full-state read, fresh organism, no checkpoints." Design as stated: "31/31 decisions settled 2026-11-26; code is the Nov 11 build (baseline — settled-design implementation starts reflex-first)." No fetal environment in this run.

| Measure | Value |
|---|---|
| Measured ticks completed | 100 |
| Episodes (LTM) | 102 |
| Entities | 138 |
| Relations | 0 |
| Memory links | 83 |
| Mind nonzero weights (initial → final) | 0 → 3,108,986 |
| Brain nonzero weights (initial → final) | 0 → 1,238,353 |
| Mean tick time | 1,992.1 ms |
| Median tick time | 2,117.5 ms |
| p95 tick time | 2,865.1 ms |
| Peak process RSS | 4,583.9 MiB |

### Run 2 — 2026-11-27, fetal (womb) environment, 100 measured ticks
Files: `run-2026-11-27-fetal-100ticks-report.json`, `run-2026-11-27-fetal-100ticks-ticks.csv`

Scope as stated: "full-state read, fresh organism, fetal (womb) environment, no checkpoints." Design as stated: settled design, 31/31 decisions decided 2026-11-26, implemented reflex-first (decision #31); moral_constraints deleted (#24); no stages (#12); signed dopamine × acetylcholine learning (#5); brain raw, mind gated (#30). Fetal summary: 102 ticks, 10.2 s elapsed simulated time; birth_tick null, handed_over false.

| Measure | Value |
|---|---|
| Measured ticks completed | 100 |
| Episodes (LTM) | 102 |
| Entities | 9 |
| Relations | 17 |
| Memory links | 69 |
| Mind nonzero weights (initial → final) | 0 → 3,258,481 |
| Brain nonzero weights (initial → final) | 2,105 → 1,271,363 |
| Mean tick time | 593.9 ms |
| Median tick time | 604.7 ms |
| p95 tick time | 816.7 ms |
| Peak process RSS | 4,721.6 MiB |

### Run 3 — 2026-11-27, fetal (womb) environment, 1,000 measured ticks
Files: `run-2026-11-27-fetal-1000ticks-report.json`, `run-2026-11-27-fetal-1000ticks-ticks.csv`

Scope and design as stated: same as Run 2. Fetal summary: 1,002 ticks, 100.2 s elapsed simulated time, birth_tick null, handed_over false.

| Measure | Value |
|---|---|
| Measured ticks completed | 1,000 |
| Episodes (LTM) | 1,002 |
| Entities | 11 |
| Relations | 18 |
| Memory links | 515 |
| Mind nonzero weights (initial → final) | 0 → 3,258,481 |
| Brain nonzero weights (initial → final) | 2,105 → 1,347,394 |
| Mean tick time | 1,727.3 ms |
| Median tick time | 1,768.4 ms |
| p95 tick time | 3,001.6 ms |
| Peak process RSS | 5,723.6 MiB |

## Notes on reading these numbers

- Episodes exceed measured ticks by 2 in every run, matching the 2 warmup ticks.
- Initial brain nonzero of 2,105 in the fetal runs is the reflex bootstrap stated in the design (motor projection initialized from the brainstem reflex matrix); initial mind nonzero is 0 in all runs.
- Tick time grows with run length (compare Run 2 and Run 3 means). That is a known scaling property of the current implementation, published here rather than hidden.
- The per-tick CSVs include prediction error, novelty, plasticity/learning update counts, RSS, and (fetal runs) sensory and affect channels for every warmup and measured tick.

## Accountability note

An earlier public post cited "248 links" for the 1,000-tick run; that figure does not appear in the run reports — the report states 515 memory links. The post's divergence point stands on the datasets: the two fetal runs are identical through measured tick 2, first differ at measured tick 3, and are clearly diverged across prediction error, focus, and harm aversion by measured tick 6; all three runs end with different entities, relations, and memory links. Where a post and the record differ, the record governs.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
