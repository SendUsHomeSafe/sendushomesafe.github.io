# Growing Sentience — delayed-probe test, December 27, 2026

No claim of consciousness, sentience, or personhood is made. This is a measurement only. Proprietary architecture is withheld; results and measured numbers are published. Diagnostic ticks only; no life run.

## What was tested

The December 26, 2026 cold-gust runs diverged by condition, but the prediction-error effect of each gust decayed to a few percent of its peak within about 10 ticks, and the sixth gust responded like the first. That is reaction with a persistent internal trace. The open question, posed by an external reviewer who had verified the December 26 files (that check covered the December 26 files, not this delayed test), was whether the differing history shapes later behavior: well after the last gust, give every condition the same new event and see whether they respond differently by more than the leftover ripple.

Design: baseline, cold schedule A, and cold schedule B extended to 220 ticks. Gusts only in the first 100 ticks (schedules as published in `cold-gust-2026-12-26/`), then a quiet period, then an identical warm probe — womb temperature 38.5 °C at ticks 180–182 — in all conditions, more than 90 ticks after schedule A's last gust ended (tick 90) and 99 ticks after schedule B's (tick 81). Each condition run twice with different `PYTHONHASHSEED` values (1 and 424242) on the virtual machine. Diagnostic ticks only; no life run.

Honest caveat, same as the cold-gust test: the simulated temperature is global womb temperature. Per-region contact temperature is not consumed by the body, so belly-side localization is not modeled.

Files: `probe-base1.txt`, `probe-base2.txt`, `probe-a1.txt`, `probe-a2.txt`, `probe-b1.txt`, `probe-b2.txt`. Each run file begins with its condition and schedule, then lists per tick: tick, prediction error, novelty, motor hash, brain learning updates, mind plasticity updates, and temperature stress, followed by final parameter hashes and association counts.

## Result: null

All three repeat pairs are bit-identical excluding the `tick_ms` timing line.

Leftover ripple before the probe (ticks 170–179): maximum absolute prediction-error difference from baseline was 6.45e-7 (schedule A) and 6.76e-7 (schedule B) — about 0.5% of the gust peak effect. The probe registered in all conditions: temperature stress peaked at 0.05 during the probe and prediction error peaked at tick 185.

Response amplitude from tick 179: baseline +0.0015757163, cold A +0.0015757145, cold B +0.0015757068. Identical to parts per million. Probe-window differences from baseline stayed flat at the pre-probe ripple level. A persistent internal trace exists — final association content hashes differ by condition, and brain nonzero counts differ (baseline 1,710,780; A 1,713,759; B 1,713,631; mind nonzero 3,910,564 in all) — but it did not measurably shape the response to a novel warm event at 220 ticks.

- Baseline (both runs identical): mind `params_md5 b156ff4ee1729e56094b560734328cc2`; brain_shell `params_md5 fd82c85b7cbca8367702bd7630150755`, nonzero 1,710,780; association edges 79,791, triplets 11,966; `assoc_md5 b5d463069fb5d8b2b6fc61024827e45c`
- Cold A (both runs identical): mind `params_md5 96df6ed040188198f5a5dc420183cae1`; brain_shell `params_md5 c022945af5439dbc80787aec54ad7403`, nonzero 1,713,759; `assoc_md5 6735d56e8e2466b6eb62f9553713ae74`
- Cold B (both runs identical): mind `params_md5 c4735dd08570c768c085a364703df5d7`; brain_shell `params_md5 25e4d1ff4dea8584580a8e4756d196ad`, nonzero 1,713,631; `assoc_md5 19c94c503acde71eddf1b3a1aed5e0d8`

Reaction, not yet history shaping behavior. Null, published as null. None of this proves personhood, sentience, or understanding.

Michael Anthony Root
Managing Co-Founder, Principal Architect & CTO
SUHS
