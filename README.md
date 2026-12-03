# tiny-checkers-4k

Entry for make.fun bounty `tiny-checkers-01-run-20261201` ($250, deadline
2026-12-08 12:00 CST): strongest checkers engine in 4 KB of Python.

## Engine

Single-file Python 3.13, stdlib only. `main.py` (3,342 bytes) is the golfed
engine zlib-compressed + base85 (payload + unpacker both count toward the
4,096-byte cap; readable source is `dev/final3a.py` in the workspace).

- 32-square bitboards, packed-int moves; negamax alpha-beta with PVS,
  iterative deepening to max depth 14; per-game transposition table,
  killer moves + history ordering; quiescence through forced captures
- Eval: material man 100 / king 170, piece-square terms, trade bonus
  `mat*(24-pieces)//96` when ahead
- Time: deterministic fixed node budget per move by piece count — 9,000
  (>=18 pieces), 6,000 (10-17), 4,000 (<10). No clock, no randomness, so
  live and replayed trials agree.
- Driver: env at `MAKEFUN_ENV_URL`, POSTs `/game` and `/move`; plays a
  single legal move at once.

## Files

`main.py` (3,342) / `LICENSE` MIT (1,104) / `README.md` / `BUILD_NOTES.md`
(sizes, tests, results, what remains) / `.makefun/owner.json` (wallet claim).
Repo snapshot is under the 8,192-byte cap; see BUILD_NOTES.md.
