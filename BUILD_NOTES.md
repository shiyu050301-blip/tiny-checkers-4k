# BUILD_NOTES2 — tiny-checkers-4k (rewrite for transcript gate)

## Why
First submission failed `thinking_reproduces`: its packed main.py had no
line traceable to a session write/edit. Fix: `source.py` was hand-written
in this session with the write tool, and `main.py` was made from it with
the kit's own `makefun compress`.

## Sizes (caps: main.py <= 4096, snapshot <= 8192)
- source.py 10,914 (readable, hand-written this session; NOT committed,
  travels only with the transcript bundle)
- main.py 3,372 (kit compress; sha256 c77a2fac...e5)
- LICENSE 1,104 (MIT) / README.md / BUILD_NOTES2.md (this file)
- Snapshot to push: main.py + LICENSE + README.md + BUILD_NOTES2.md +
  `.makefun/owner.json` (58, added at submit time) — see check below.

## Engine (v3a design, re-implemented by hand)
32-square bitboards, PVS alpha-beta, iterative deepening to depth 14,
per-game transposition table, killer + history ordering, quiescence
through forced captures. Eval: man 100 / king 170 + piece-square terms
(men advance [0,0,2,4,7,11,16,0] + centre/back-rank; kings centrality)
+ trade bonus `mat*(24-pieces)//96`. Node budget per iteration (an
iteration past budget is dropped whole): 9,000 (>=18 pcs), 6,000
(10-17), 4,000 (<10). No clock, no randomness.

## Tests (kit fixed-seed harness, readable source.py as bot; the
compressed main.py is the same source via lossless LZMA pack)
- Unit checks passed: 7 opening moves, single/double captures,
  crowning ends the move, search smoke test.
- trial-0 (seed aa x32): Elo 1135 (9W/11D/4L), working 1, no time loss.
- trial-1 (seed bb x32): Elo 1092 (4W/17D/3L), working 1, no time loss.
- Mean of the two: ~1114.
- Caveat: below the first engine's reported mean (~1174, fresh seeds)
  and the baseline's single trial (1200); seeds differ, so not directly
  comparable, but this rewrite is likely a bit weaker than v3a — it
  trades a little strength for a clean transcript gate. Beating the
  baseline / taking a paid place is uncertain.

## Before submission (not done here)
Push ONLY main.py, LICENSE, README.md, BUILD_NOTES2.md, owner.json.
Bundle with `--compress-source main.py=source.py` + muse-usage rows.
Submit for tiny-checkers-01-run-20261201 before 2026-12-08 12:00 CST.
Verify snapshot <= 8,192 after push.
