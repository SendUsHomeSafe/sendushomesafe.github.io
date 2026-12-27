# Growing Sentience — divergence test, December 26, 2026

No claim of consciousness, sentience, or personhood is made. This is a divergence measurement only. Proprietary architecture is withheld; results and measured numbers are published.

## What was tested

Two fresh, identical-start fetal runs, 100 ticks each, different `PYTHONHASHSEED` values (1 and 424242), on the current deterministic build — run on two machines: a virtual machine (x86) and a Galaxy S25 Ultra (ARM, interim compute). Each run file lists, per tick: tick, prediction error, novelty, motor hash, brain learning updates, and mind plasticity updates, followed by final parameter hashes and association counts.

Files: `vm-run-a.txt`, `vm-run-b.txt`, `ultra-run-a.txt`, `ultra-run-b.txt`.

## Result: no divergence within either machine

On both machines, run A and run B are bit-identical excluding the `tick_ms` timing line — every per-tick value, and the final hashes, including a hash of the association weights and triplets themselves, not just their counts.

Virtual machine (both runs identical):

- mind `params_md5 23af1075bc64f3f202e2a0c8ecaf3dd6`, nonzero 3,910,564
- brain_shell `params_md5 04a96c894df3e4c98db2969c84043cb8`, nonzero 1,621,407
- association edges 79,003; association triplets 11,879
- `assoc_md5 fd9b598d79ff02d8f9a00314947d241a`
- tick time mean 591.3 ms (run A) / 595.3 ms (run B)

Galaxy S25 Ultra (both runs identical):

- mind `params_md5 48088b4084ac3b2b1e4adeef8c4aa353`, nonzero 3,910,564
- brain_shell `params_md5 456fd431a88ce49d98a7a79708c5c8a3`, nonzero 1,621,407
- association edges 79,003; association triplets 11,879
- `assoc_md5 c4a049de0cde0977c70b2d7aabf603c7`
- tick time mean 418.3 ms, median 416.0 ms

## Across machines

Prediction error and novelty are identical through tick 2 and differ by about 1e-8 from tick 3 (tick 99 prediction error: 0.24260845491803718 on the virtual machine, 0.24260845491656013 on the Ultra). Counts and structure are identical; the hashes differ because ARM and x86 round floating-point arithmetic differently in the last bits. Determinism is exact within a platform and near-identical across platforms. Bit-exact replay is same-platform.

## Why this test was run

The November 2026 fetal runs were identical through measured tick 2, first differed at measured tick 3, and were clearly diverged by measured tick 6. The cause was not established at the time. A documented candidate was a timing race in memory consolidation: parallel work was merged in finish order against a short deadline, so thread timing could change consolidation order, change which links formed, and diverge two identical runs with no difference in input, code, or organism.

External audits on December 24, 2026 flagged that divergence could not be attributed to experience while that race existed. The race was fixed the same day with deterministic ordering in long-term memory: synchronous in-order retrieval, total-order sorts, sorted set sums, database-query tiebreaks, and content-derived episode IDs. A re-baseline on December 25, 2026 verified 100 ticks bit-identical across separate processes and hash seeds, and checkpoint restore reproducing the same trajectory.

The November observation stands. The attribution does not. Divergence from truly identical state, code, and inputs comes from an unrecorded variable, not from individuality. Individuality has to enter through genome, environment, and a lived history that actually differs — and then the record shows every input that caused it.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
