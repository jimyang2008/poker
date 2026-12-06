# Leaks

Recurring mistakes, derived from the owner's own LESSON and analysis lines in `hands/`. Evidence lists hand IDs from `hands/index.yaml`. Status: `active` (recurring), `watch` (too little evidence), `improving`, `fixed`.

Counts are from 30 hands, mostly 2021, so they show tendencies, not proof. Poker variance is large and the sample is small.

Ranked by number of hands as evidence:

## L3 — Undersized raises and bets with strong hands · active · 6 hands
Strong hands (overpair, top two pair, made straight, aces) raise too small. Draws get a good price, and the pot is not built when you are ahead.
- Evidence: 20210507#1, 20210627#1, 20210703#1, 20210717#1, 20210808#1, 20211218#1
- Fix rule: charge the draw. On a draw-heavy flop, raise enough that the draw has worse than about 4:1 (formula in `knowledge/sizing-vs-draws.md`: raise to at least (Pot + 4*Bet)/3). Preflop with aces or kings, raise larger so the opponent must choose shove or fold. If a raise cannot be big enough to stop the draw, shove.

## L1 — Paying off strong lines · active · 8 hands
Calls or shoves when the opponent's line (check-raise, check-all-in, big river raise, calling a scary board) fits only better hands, often on paired boards or after the river pairs.
- Evidence: 20210507#1, 20210509#2, 20210530#1, 20210605#2, 20210821#1, 20210827#1, 20210918#1, 20211114#1
- Fix rule: before calling a big bet or raise, list the hands that play the line this way and count combinations that beat you. If you are mostly behind, fold. After the river pairs the board, re-evaluate from scratch. A check followed by an all-in over an obvious strong hand is strength unless pot odds and your win rate say call.
- Related: L6 is the opposite error (folding when you should continue). The skill behind both is reading ranges and doing the pot-odds math.

## L4 — Passive at shallow stacks, not using fold equity · active · 4 hands
With short stacks, or against short stacks, limps and calls where a shove would win the pot or isolate one player.
- Evidence: 20200612#1, 20210509#1, 20210529#1, 20211205#1
- Fix rule: under roughly 15 big blinds, think shove or fold with AXs, small pairs and suited connectors. Against a short-stack open, a 3-bet shove with a hand that plays badly postflop (22) beats calling. Shove over a donk bet when your outs are good.
- Open item: add an actual push/fold chart (see `profile/study-plan.md`).

## L5 — Unnecessary all-in risk with medium-strength hands · active · 3 hands
Shoves or calls off big stacks with JJ or AKo when waiting costs nothing, and continues after missing the flop.
- Evidence: 20210605#1, 20210829#1, 20210924#1
- Fix rule: from `knowledge/principles.md`: it is better to start a fight than answer one. With a medium pair or AKo, prefer calling or folding over shoving into a raise, and fold when the flop misses and the opponent shows strength.
- Tension with L4: depth matters. Shove when short, call or fold when deep. Check the stack in big blinds before choosing.

## L6 — Folding when odds or commitment say continue · active · 3 hands
Folds suited connectors with good implied odds, or folds with a large part of the stack already in and decent equity.
- Evidence: 20210509#3, 20210522#1, 20211114#2
- Fix rule: against loose, short or blind-shoving opponents, suited connectors are worth a call at the right price. Once more than about a third of the stack is in, compare pot odds to your outs before folding.

## L2 — Bets that only worse hands avoid · active · 3 hands
Value bets or bluffs where the only hands that call are better, or a bluff that does not stop curious callers.
- Evidence: 20210627#2, 20210827#1, 20221106#2
- Fix rule: write "WHO CALLS?" before every river bet (it is in `hands/TEMPLATE.md`). If the answer is "only better hands", check or bet small for blocking. For bluffs, size enough to stop callers, but do not jam.

## L7 — Loose calls with dominated hands against raises · watch · 1 hand
- Evidence: 20210710#1
- Fix rule: fold hands like KQo to a raise plus callers behind. Don't plan to float the flop.
- Promote to `active` if a second hand appears.

## Strengths
- Writes honest lessons after losing hands, which is the habit that makes leaks findable.
- Does the pot-odds and sizing math by hand (20210627#1, 20211205#1, 20211218#1).
- Has a clear principles file and theory notes from a structured course.

## Gaps in the data
- No hands recorded after 2022-11-06, and none that show winning decisions. Leaks are over-counted relative to what works.
- Results, stakes and sample size per session are unknown. See Open questions in `profile/player.md`.
- 20210613#1, 20211128#1 and 20221106#1 have no recorded lesson.

## L8 — Calling the turn with no river plan · watch · 2 hands
Calls a large turn bet or raise, then folds the river to an all-in when the river card changed nothing. The chips put in on the turn are wasted if the river plan was always a fold.
- Evidence: 20261206#1, 20261206#2 (both live MTT, same weekend)
- Fix rule: before calling the turn, decide what you will do against a river shove for each common river card. If the answer is fold, either fold the turn, or find the price that makes the call worth it without the river. Write the river plan in the hand's ANALYSIS line.
- Status: watch. Promote to active with a third hand. Sizes and pot odds in both hands are unconfirmed.

## L9 — Folding the best hand to river aggression · watch · 2 hands
Folds a strong one-pair hand to a big river bet or shove after calling earlier streets. In the first hand the maniac showed a bluff. In the second the button did not deny a missed flush draw. Opponents can learn that a big river bet folds you out.
- Evidence: 20261206#1, 20261206#2 (live MTT). Showdown confirmed in the first, unconfirmed in the second.
- Fix rule: price the call (equity needed = bet / (pot + 2 x bet)), count the bluff combos against the value combos, and call when the bluffs are plentiful and the price is right. Missed draws are the main bluff source on boards where a draw was possible. See `knowledge/bluff-catching.md`.
- Tension with L1: the older hands pay off strong lines. The common skill is counting combos and doing the price math, not a general habit of calling more or less. Do not over-correct into calling every shove.
- Caveat: two hands are a small sample, and one result does not make a decision wrong. With the pot and stack facts (2026-12-06), both river folds were close (about 43% and about 33% needed), so L9 is on watch until more hands show a pattern.
