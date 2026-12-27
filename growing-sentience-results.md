# Growing Sentience — measured runs

Engineering measurements of a developing system, taken directly from the run reports. No claim of consciousness or sentience is made. No peer review or third-party validation has occurred; independent examination is invited. Proprietary architecture is withheld; results and measured numbers are published. Each run: fresh organism, no checkpoints, learning enabled, CPU (aarch64), dt = 0.1 s, 2 warmup ticks.

| Run | Measured ticks | Episodes | Entities | Relations | Memory links | Mind nonzero (final) | Brain nonzero (final) | Mean tick | Median tick | p95 tick | Peak RSS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-26, baseline (Nov 11 build) | 100 | 102 | 138 | 0 | 83 | 3,108,986 | 1,238,353 | 1,992.1 ms | 2,117.5 ms | 2,865.1 ms | 4,583.9 MiB |
| 2026-11-27, fetal environment, settled design reflex-first | 100 | 102 | 9 | 17 | 69 | 3,258,481 | 1,271,363 | 593.9 ms | 604.7 ms | 816.7 ms | 4,721.6 MiB |
| 2026-11-27, fetal environment, settled design reflex-first | 1,000 | 1,002 | 11 | 18 | 515 | 3,258,481 | 1,347,394 | 1,727.3 ms | 1,768.4 ms | 3,001.6 ms | 5,723.6 MiB |

Initial mind nonzero weights: 0 in all runs. Initial brain nonzero: 0 (baseline), 2,105 (fetal runs, the reflex bootstrap). Tick time grows with run length in the current implementation; that scaling property is published, not hidden.

Datasets (report + per-tick CSV for each run): https://github.com/SendUsHomeSafe/sendushomesafe.github.io/tree/main/growing-sentience-measured-runs

Accountability note: An earlier public post cited "248 links" for the 1,000-tick run; that figure does not appear in the run reports — the report states 515 memory links. Where a post and the record differ, the record governs.

## Divergence, updated December 26, 2026

The two November fetal runs are identical through measured tick 2, first differ at measured tick 3, and are clearly diverged across prediction error, focus, and harm aversion by measured tick 6; all three November runs end with different entities, relations, and memory links. The cause was not established at the time. A documented candidate was a timing race in memory consolidation: parallel work was merged in finish order against a short deadline, so thread timing could change consolidation order, change which links formed, and diverge two identical runs with no difference in input, code, or organism.

External audits on December 24, 2026 flagged that divergence could not be attributed to experience while that race existed. The race was fixed the same day with deterministic ordering in long-term memory: synchronous in-order retrieval, total-order sorts, sorted set sums, database-query tiebreaks, and content-derived episode IDs. A re-baseline on December 25, 2026 verified 100 ticks bit-identical across separate processes and hash seeds, and checkpoint restore reproducing the same trajectory.

December 26, 2026 live test: two fresh, identical-start fetal runs, 100 ticks each, different `PYTHONHASHSEED` values (1 and 424242), on two machines — a virtual machine (x86) and a Galaxy S25 Ultra (ARM, interim compute). On both machines the two runs are bit-identical excluding tick timing, including a hash of the association weights and triplets themselves.

- Virtual machine, both runs: mind `params_md5 23af1075bc64f3f202e2a0c8ecaf3dd6` (nonzero 3,910,564); brain_shell `params_md5 04a96c894df3e4c98db2969c84043cb8` (nonzero 1,621,407); association edges 79,003; triplets 11,879; `assoc_md5 fd9b598d79ff02d8f9a00314947d241a`; tick mean 591.3/595.3 ms.
- Galaxy S25 Ultra, both runs: mind `params_md5 48088b4084ac3b2b1e4adeef8c4aa353` (nonzero 3,910,564); brain_shell `params_md5 456fd431a88ce49d98a7a79708c5c8a3` (nonzero 1,621,407); association edges 79,003; triplets 11,879; `assoc_md5 c4a049de0cde0977c70b2d7aabf603c7`; tick mean 418.3 ms, median 416.0 ms.

Across machines, prediction error and novelty match through tick 2 and differ by about 1e-8 from tick 3 (tick 99 prediction error 0.24260845491803718 vs 0.24260845491656013); counts and structure are identical, and the hashes differ because ARM and x86 round floating-point arithmetic differently in the last bits. Determinism is exact within a platform and near-identical across platforms; bit-exact replay is same-platform.

Full data: https://github.com/SendUsHomeSafe/sendushomesafe.github.io/tree/main/growing-sentience-measured-runs/divergence-2026-12-26

The November observation stands. The attribution does not. Divergence from truly identical state, code, and inputs comes from an unrecorded variable, not from individuality. Individuality has to enter through genome, environment, and a lived history that actually differs. None of this proves personhood, sentience, or understanding.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
