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
- Owner gave the format (starting stack 400-500BB) and open ranges. Added `profile/ranges.md` (current ranges, course reference, proposed changes) and `knowledge/deep-stack-mtt.md` (plan by stack depth, exploits, one-buy-in risk).
- Owner gave the buy-in (800 credits early bird, 1000 regular, about 421 and 526 RMB at the usual credit discount). Added `profile/results.md` to track entries, finishes and ROI.
- Owner gave the payout structure: about the top 1/10 of entries paid, minimum cash 1000 credits, first prize tickets worth roughly 40000-50000 credits (top-heavy). Added to player profile, results notes and the deep-stack note. BTN range corrected to K8o+/K2s+ (matches the course closely); other positions interpolate between UTG and BTN.

## 2026-12-13 — Third live MTT hand (played 2026-12-12)
- Recorded `hands/20261212.md` (77 UTG+1, 2BB open, 854r, check-call flop and turn, river A check-check, lost to 99). Prices: flop about 17%, turn about 31%. Turn call close, not a clear mistake. No leak tagged; passive-line pattern on watch. Date and flop action (check vs c-bet) are inferred, pending the owner.

## 2026-12-24 — Simulated wet-board coaching

- [Session notes](../knowledge/20261224-wet-board-drills.md) cover As Js, Ah Js, Ah Qh and As Ad. Updated coaching preferences and study priorities. No new live hands, results or leak evidence.
- Next drill is BTN 9s 8s on Js 7d 6s. Give feedback immediately after the decision.

## 2026-12-24 — Middle-stage MTT follow-up

- Owner clarified typical 125BB starts and frequent exits around 15BB. Prioritize the pots leading there.
- Saved [simulated Hand 3](../knowledge/20261224-40bb-aqo.md), including the Ah Qd fold versus As Qd call. Next compare 25BB and 15BB. Live results and leak counts unchanged.

## 2026-12-25 — Short stacks and single-entry decisions

- Reviewed [88 and 66](../hands/20261225.md). Neither decision establishes a new L4 mistake.
- Recorded the [one-bullet policy](player.md). For future late-registration reviews, ask what would change if re-entry closed now. Separate observed changes in opponents’ ranges, chip EV, expected payout and personal risk tolerance. Keep the spending limit fixed.
