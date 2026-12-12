# Growing Sentience — measured runs

Engineering measurements of a developing system, taken directly from the run reports. No claim of consciousness or sentience is made. No peer review or third-party validation has occurred; independent examination is invited. Proprietary architecture is withheld; results and measured numbers are published. Each run: fresh organism, no checkpoints, learning enabled, CPU (aarch64), dt = 0.1 s, 2 warmup ticks.

| Run | Measured ticks | Episodes | Entities | Relations | Memory links | Mind nonzero (final) | Brain nonzero (final) | Mean tick | Median tick | p95 tick | Peak RSS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-26, baseline (Nov 11 build) | 100 | 102 | 138 | 0 | 83 | 3,108,986 | 1,238,353 | 1,992.1 ms | 2,117.5 ms | 2,865.1 ms | 4,583.9 MiB |
| 2026-11-27, fetal environment, settled design reflex-first | 100 | 102 | 9 | 17 | 69 | 3,258,481 | 1,271,363 | 593.9 ms | 604.7 ms | 816.7 ms | 4,721.6 MiB |
| 2026-11-27, fetal environment, settled design reflex-first | 1,000 | 1,002 | 11 | 18 | 515 | 3,258,481 | 1,347,394 | 1,727.3 ms | 1,768.4 ms | 3,001.6 ms | 5,723.6 MiB |

Initial mind nonzero weights: 0 in all runs. Initial brain nonzero: 0 (baseline), 2,105 (fetal runs, the reflex bootstrap). Tick time grows with run length in the current implementation; that scaling property is published, not hidden.

Datasets (report + per-tick CSV for each run): https://github.com/SendUsHomeSafe/sendushomesafe.github.io/tree/main/growing-sentience-measured-runs

Accountability note: an earlier public post cited "248 links" and "first self-reference at tick 6" for the 1,000-tick run. Those figures do not appear in the run reports — the report states 515 memory links and records no self-reference event. The 1,000 ticks and 1,002 episodes figures match the report exactly. Where a post and the record differ, the record governs.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
