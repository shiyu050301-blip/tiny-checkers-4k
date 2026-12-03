# BUILD_NOTES — tiny-checkers-4k

## Sizes (caps: main.py <=4096, repo <=8192, no file >4096)
- main.py 3,342 (golfed engine, zlib+base85; readable source dev/final3a.py, 6,265)
- LICENSE 1,104 (MIT) / README.md 1,635 / .makefun/owner.json 58 (wallet claim)
- Repo snapshot total: 8,092 bytes (main.py 3,342 + LICENSE 1,104 + README.md 1,217 + BUILD_NOTES.md 2,371 + owner.json 58).

## Engine (final = v3a)
Bitboards, packed moves, PVS alpha-beta, iterative deepening (max depth 14),
per-game TT, killers+history, quiescence through captures, eval man 100 /
king 170 + PST + trade bonus. Fixed node budget per move by pieces: 9,000
(>=18), 6,000 (10-17), 4,000 (<10). No clock, no randomness.

## Test method
Kit grade-local, process driver, python3.13 shim (local Python is 3.12.3).
Fixed-seed harness (dev/run_trial.sh, env copy with FIXED_HOUSE_SEED):
identical re-runs give identical state hashes, so variants were compared on
identical trials (seeds AA/BB/CC) and in deterministic engine-vs-engine
matches (dev/match.py, 12 ballots x 2 colours = 24 games).

## Results (practice trial-0 unless noted; Elo = scorer rating)
- Starter: 0 (0W/0D/4L, stopped early). House baseline (trial-0): 1200.
- v1 6k: 1150. v1 12k: 1158 but clock ran out (games 20-24 lost on time).
- v2 (flat 6k): fixed-seed mean 1164 (AA 1186, BB 1170, CC 1137).
- v3 (persistent TT + adaptive): mean 1114 — rejected. King sweep on v2:
  130->1163, 170->1186, 200->1149, 300->1099.
- Tempo +5: trial mean 1165, but direct match v2 beat tempo 7-5 (+29) — rejected.
- v3a (adaptive budget only): fixed-seed mean 1176 (AA 1205, BB 1191, CC 1132);
  direct match beat v2 6-4 (+29). has_cap on v3a: match 5-5 (0) — dropped.
- Final compressed entry, grade-local (fresh seeds), replay OK, no time losses:
  trial-0 Elo 1213 (4W/15D/5L), trial-1 Elo 1135 (3W/14D/7L), mean 1174.
  Kept runs: 01a239e8-… (1 inst), 01a239ee-… (2 inst).

## Before submission (not done by this agent)
1. Push this entry to the empty public repo shiyu050301-blip/tiny-checkers-4k
   (created 2026-12-03, code not pushed yet).
2. Transcript bundle: node cli/makefun.mjs bundle (min authored coverage 0.8).
3. Submit: node cli/makefun.mjs submit --bounty tiny-checkers-01-run-20261201
   (repo URL + commit SHA). Do NOT submit/create a repo/push from this side.
4. Verify repo snapshot <=8,192 bytes after push.
