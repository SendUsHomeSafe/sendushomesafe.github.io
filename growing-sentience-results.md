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

## Cold-gust test, December 26, 2026

Simulated winter air gusting up under a mother's coat: womb temperature dipping from 37.0 °C to 35.5 °C for 3 consecutive ticks, 6 gusts at seeded random intervals, 100-tick fetal runs, each schedule run twice with different `PYTHONHASHSEED` values (1 and 424242) on the virtual machine (x86) and the Galaxy S25 Ultra (ARM, interim compute). Baseline is the divergence test above. Diagnostic ticks only; no life run.

- Schedule A, seed 20261226: gust starts [19, 25, 43, 60, 71, 88]
- Schedule B, seed 20261227: gust starts [13, 20, 33, 40, 52, 79]

Honest caveat: the simulated temperature is global womb temperature. Per-region belly-side contact temperature exists as a touch field, but the body's contact handler does not consume it, so belly-side localization is not modeled — a conducted womb-temperature dip only.

Result: A repeats bit-identical and B repeats bit-identical on both machines (excluding tick timing). Baseline, A, and B are mutually divergent on both machines: A first differs from baseline in prediction error at tick 20, B at tick 14, A against B at tick 14 — the same ticks on both machines, one tick after each first gust. Association edges 79,003 and triplets 11,879 in every condition on both machines, with distinct association content hashes per condition. Brain nonzero: baseline 1,621,407; A 1,624,400 (+2,993); B 1,624,272 (+2,865) — identical counts on both machines. Mind nonzero 3,910,564 in every run.

- Virtual machine A: mind `1e70d3494886aee30ef2a6c06de5d6c5`; brain_shell `e14d7bc97c160ebc8116d7d308bd6966`; `assoc_md5 01cba8f53e05b69b5c12f2e19719f9e4`; tick-99 prediction error 0.242614098106967
- Virtual machine B: mind `f40f8e478aa9ec5edfb8a866c7399c57`; brain_shell `3b492191d15d651c48cc1ba63c895cd2`; `assoc_md5 caf3a46b2bf21f6a7626baef60c20ec3`; tick-99 prediction error 0.24260989638051797
- Ultra A: mind `9f672580e091a06a5e0a81afa877b4c3`; brain_shell `8caf48e89db4b736a3c921fd8405502e`; `assoc_md5 a3ecd31362a812895b6b8e09e430090c`; tick-99 prediction error 0.24261409796087896
- Ultra B: mind `e3ccefe358194247f522709e6c97c10c`; brain_shell `80f9344e94ad59baae04965031755daa`; `assoc_md5 e933a8cf2a73f6a69cf994a783552a83`; tick-99 prediction error 0.2426098999889895
- Baseline tick-99 prediction error: 0.24260845491803718 (virtual machine), 0.24260845491656013 (Ultra); baseline `assoc_md5` fd9b598d79ff02d8f9a00314947d241a (virtual machine), c4a049de0cde0977c70b2d7aabf603c7 (Ultra)

Across machines, maximum prediction-error difference over 100 ticks: A 2.9e-8, B 1.8e-8, baseline 2.3e-8. Determinism is exact within a platform and near-identical across ARM/x86; bit-exact replay is same-platform. Identical experience gives the identical life; differing lived input gives a differing individual, recorded and replayable. None of this proves personhood, sentience, or understanding.

Full data: https://github.com/SendUsHomeSafe/sendushomesafe.github.io/tree/main/growing-sentience-measured-runs/cold-gust-2026-12-26

## Delayed-probe test, December 27, 2026

Baseline, cold A, and cold B extended to 220 ticks, gusts only in the first 100, identical warm probe 38.5 °C at ticks 180–182 in all conditions, more than 90 ticks after the last gust. Each condition twice, `PYTHONHASHSEED` 1 and 424242, virtual machine. Diagnostic ticks only; no life run. Caveat: global womb temperature, belly-side localization not modeled.

Result: null. Repeats bit-identical excluding `tick_ms`. Pre-probe ripple (ticks 170–179) maximum absolute prediction-error difference from baseline 6.45e-7 (A) and 6.76e-7 (B). Probe response amplitude from tick 179: baseline +0.0015757163, cold A +0.0015757145, cold B +0.0015757068 — identical to parts per million. Final association edges 79,791 and triplets 11,966 in all conditions, content hashes distinct; brain nonzero baseline 1,710,780, A 1,713,759, B 1,713,631; mind nonzero 3,910,564 in all. Persistent internal trace, no measurable shaping of response to a novel warm event at 220 ticks.

Full data: https://github.com/SendUsHomeSafe/sendushomesafe.github.io/tree/main/growing-sentience-measured-runs/delayed-probe-2026-12-27

## Contingent-feedback foot experiment, December 27, 2026

Pressure to the left foot, reflexive movement, then muffled maternal praise plus touch at the foot: contingent feedback (+2 ticks) against identical non-contingent feedback (+5 ticks) and pressure alone. Calibration 5, training 40, probe 10, feedback-only 5; 600 ticks per run; each condition twice. Disclosures: scalar audio feature levels, no waveform; mother-speech social-safety signal identical in both feedback conditions; contact temperature not consumed by the body; brain motor withdraw saturates at about 0.33, so amplitude is measured on body reflex drive.

Original result: probe mean peak delta contingent 0.16874999, non-contingent 0.16875000, pressure-only 0.16875000 — identical to about 1e-8. Criterion not met. That identical exposed a flaw in us: body reflex amplitude was a fixed formula, same stimulus, same amplitude, forever. Not biology; a fixed strength cannot carry a history.

Reflex gains rebuilt as state — start value only, habituation below start, sensitization from damage and inflammation, fatigue and recovery, arousal, sleep, neuromodulator, maturation, and descending modulation; no preset valence in the gain path. Same test re-run: calibration 0.19715703; probe contingent 0.14682148, non-contingent 0.13956417, pressure-only 0.15432967. Probe amplitude fell 22–29% from calibration in all conditions: habituation real, contingency criterion still not met (contingent change between the two controls). Brain motor withdraw remained saturated in the probe (delta 0.0); gain and body amplitude move, brain motor expression remains capped.

Full data: https://github.com/SendUsHomeSafe/sendushomesafe.github.io/tree/main/growing-sentience-measured-runs/contingent-foot-2026-12-27

Null on contingency, published as null. None of this proves personhood, sentience, or understanding.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
