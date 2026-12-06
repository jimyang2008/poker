# Progress log

Append-only. Newest entries at the bottom. One entry per session or review.

## 2026-12-06 — Structure takeover
- Reorganized the repo. `notes/` and `strategy/` became `knowledge/` (`principle.md` renamed `principles.md`, `middle_pair.md` renamed `middle-pair.md`). `poker-sim/` moved to `tools/poker-sim/`. Original hand files in `hands/` untouched.
- Added `CLAUDE.md`, `profile/` (player, leaks, study plan, progress), `hands/index.yaml`, `hands/TEMPLATE.md`, `knowledge/README.md`, `knowledge/sizing-vs-draws.md`, `tools/poker-sim/README.md`.
- First leak audit over 30 hands: 7 leaks identified (`profile/leaks.md`). Top two by evidence: undersized raises with strong hands (L3), paying off strong lines (L1).
- Open: the owner's answers to `profile/player.md` open questions.

## 2026-12-06 — First live MTT hand
- Recorded `hands/20261206.md` (AA with the nut-flush blocker, folded the river shove on a 3-flush board) and added it to `hands/index.yaml`. Fold judged defensible. Pending: pot size, flop sizing, whether the donker was the maniac.
- Second weekend hand still to come.
- Recorded the second weekend hand (`20261206#2`, KK on TT7, turn raise called, river fold) and opened leak `L8` (call turn, fold river) as `watch`. Pending: pot sizes, stacks, button's type, turn card.
- Owner reported the first villain showed a bluff and the second did not deny a missed draw. Updated both hands, added `L9` (folding the best hand to river aggression), and wrote `knowledge/bluff-catching.md` with a step-by-step method.
