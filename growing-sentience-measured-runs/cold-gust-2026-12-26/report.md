# Growing Sentience — cold-gust divergence test, December 26, 2026

No claim of consciousness, sentience, or personhood is made. This is a divergence measurement only. Proprietary architecture is withheld; results and measured numbers are published. Diagnostic ticks only; no life run.

## What was tested

If identical state, code, and inputs give the identical life, individuality has to enter through experience that actually differs. This test simulates winter air gusting up under a mother's coat: womb temperature dipping from 37.0 °C to 35.5 °C for 3 consecutive ticks, 6 gusts at seeded random intervals, in 100-tick fetal runs.

- Schedule A, seed 20261226: gust starts at ticks [19, 25, 43, 60, 71, 88]
- Schedule B, seed 20261227: gust starts at ticks [13, 20, 33, 40, 52, 79]

Each schedule was run twice with different `PYTHONHASHSEED` values (1 and 424242), on two machines: a virtual machine (x86) and a Galaxy S25 Ultra (ARM, interim compute). The baseline condition is the December 26, 2026 divergence test published beside this dataset (`divergence-2026-12-26/`).

Honest caveat: the simulated temperature is global womb temperature. Per-region belly-side contact temperature exists as a touch field, but the body's contact handler does not consume it, so belly-side localization is not modeled. This was a conducted womb-temperature dip, not a localized belly-side cold spot.

Files: `vm-cold-a1.txt`, `vm-cold-a2.txt`, `vm-cold-b1.txt`, `vm-cold-b2.txt`, `ultra-cold-a1.txt`, `ultra-cold-a2.txt`, `ultra-cold-b1.txt`, `ultra-cold-b2.txt`. Each run file begins with its gust schedule, then lists per tick: tick, prediction error, novelty, motor hash, brain learning updates, and mind plasticity updates, followed by final parameter hashes and association counts.

## Result: repeats identical, conditions divergent

On both machines, schedule A against its repeat and schedule B against its repeat are bit-identical excluding the `tick_ms` timing line. Baseline, schedule A, and schedule B are mutually divergent on both machines: schedule A first differs from baseline in prediction error at tick 20 (one tick after its first gust), schedule B at tick 14 (one tick after its first gust), and A against B at tick 14 — the same ticks on both machines.

Association counts are unchanged in every condition on both machines — 79,003 edges and 11,879 triplets — but the association content hashes are distinct per condition. Brain nonzero count rose under both cold schedules, by identical amounts on both machines: baseline 1,621,407; schedule A 1,624,400 (+2,993); schedule B 1,624,272 (+2,865). Mind nonzero is 3,910,564 in every run.

Virtual machine:

- Schedule A (both runs identical): mind `params_md5 1e70d3494886aee30ef2a6c06de5d6c5`; brain_shell `params_md5 e14d7bc97c160ebc8116d7d308bd6966`, nonzero 1,624,400; `assoc_md5 01cba8f53e05b69b5c12f2e19719f9e4`; tick-99 prediction error 0.242614098106967
- Schedule B (both runs identical): mind `params_md5 f40f8e478aa9ec5edfb8a866c7399c57`; brain_shell `params_md5 3b492191d15d651c48cc1ba63c895cd2`, nonzero 1,624,272; `assoc_md5 caf3a46b2bf21f6a7626baef60c20ec3`; tick-99 prediction error 0.24260989638051797
- Baseline tick-99 prediction error 0.24260845491803718; baseline `assoc_md5 fd9b598d79ff02d8f9a00314947d241a`

Galaxy S25 Ultra:

- Schedule A (both runs identical): mind `params_md5 9f672580e091a06a5e0a81afa877b4c3`; brain_shell `params_md5 8caf48e89db4b736a3c921fd8405502e`, nonzero 1,624,400; `assoc_md5 a3ecd31362a812895b6b8e09e430090c`; tick-99 prediction error 0.24261409796087896
- Schedule B (both runs identical): mind `params_md5 e3ccefe358194247f522709e6c97c10c`; brain_shell `params_md5 80f9344e94ad59baae04965031755daa`, nonzero 1,624,272; `assoc_md5 e933a8cf2a73f6a69cf994a783552a83`; tick-99 prediction error 0.2426098999889895
- Baseline tick-99 prediction error 0.24260845491656013; baseline `assoc_md5 c4a049de0cde0977c70b2d7aabf603c7`

## Across machines

Maximum prediction-error difference over 100 ticks between the virtual machine and the Ultra: schedule A 2.9e-8, schedule B 1.8e-8, baseline 2.3e-8. Counts and structure are identical; the hashes differ because ARM and x86 round floating-point arithmetic differently in the last bits. Determinism is exact within a platform and near-identical across platforms. Bit-exact replay is same-platform.

Identical experience gives the identical life. Differing lived input gives a differing individual, and the difference is recorded and replayable down to the gust schedule. None of this proves personhood, sentience, or understanding.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
