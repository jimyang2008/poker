# Deep-stack live MTT strategy (400-500BB start, one buy-in)

Written for the owner on 2026-12-06 from their format (`profile/player.md`), their ranges (`profile/ranges.md`), their leaks (`profile/leaks.md`) and the course notes (`qiansuan.md`). General poker principles, not solver output. Confirm close spots with a solver.

## The format in one paragraph
You start with 400-500BB and levels last 30 minutes, so the first levels play like a deep-stacked cash game, and the stage later in the day plays like a normal 100BB MTT, then a short-stack MTT. Chips are worth close to what they cost early (little ICM), and ICM pressure rises as the field shrinks and pay jumps near. With one buy-in there is no re-entry, which makes busting early costly. But early on you cannot win the tournament, you can only avoid losing it, and your style (tight, passive) already does that. The real risk is giving up chips slowly or folding good hands to pressure.

## Plan by effective stack, not by clock
Use your effective stack in big blinds (smaller of your stack and the opponent's). Use rules of thumb, then check them against `qiansuan.md` and a solver.

| Effective stack | What to do |
|---|---|
| Over 250BB (early) | Play like deep cash. Speculative hands (suited aces, suited connectors, small pairs) gain value from implied odds. One pair is a medium hand: keep pots small with it, and do not stack off with one pair against heavy aggression unless you have a read. Win pots with position and careful aggression. Open 3-3.5BB, up to about 4BB against loose callers. |
| 100-250BB | The transition. Overpairs and top pair become stronger as SPR falls. 3-betting in position and isolating weak players is profitable. SPR below about 4 means one pair is close to committed, so decide before the flop whether you accept that. |
| 40-100BB | Pressure stage. 3-bet shoves and re-steals work. Avoid medium-strength calls out of position. Watch the average stack and the number of players left to pay. |
| Under about 15-20BB | Push or fold. Use a chart (not yet in `knowledge/`). Do not limp short stacks (`L4`). |

## Preflop, for your ranges
- Your UTG range (about 9.4%, with all suited Broadway hands) is a sound base. Add suited aces (A5s-A2s) and suited connectors (T9s, 98s), not offsuit hands (`profile/ranges.md`).
- Your BTN range is close to the course's BU range: all Ax, K8o+, K2s+, 22+ and suited connectors from 56s. Add the suited one-gappers and the suited Qx, Jx, Tx and 9x hands that the course includes (`profile/ranges.md`), and cut 89o and 9To first if you need room.
- Position is worth more the deeper you are. Favor hands that make nut hands in position. Avoid dominated offsuit hands out of position.
- Open size: change the size before the range (course rule). Bigger against loose callers, smaller against frequent 3-bettors. A 6BB open is too big to fold from later (`20261206#2`).
- Against a 3-bet deep: you can fold most speculative hands and keep a few suited aces as 4-bet bluffs. The course's "no more than 50% folds" rule applies to defense frequency (`qiansuan.md`).

## Postflop
- **Multiway pots:** tighten value bets. Two pair or better to stack off. Check strong hands more and keep protection for the turn.
- **Sizing:** one size per street when possible (`heads-up.md`). Bigger bets with polarized hands and against calling stations. Smaller bets with many weak hands.
- **One pair deep:** it is a bluff-catcher, not a value hand against a big river bet. Use the price check in `bluff-catching.md` before folding or calling.
- **Plan the river before the turn** (leak `L8`).

## Exploiting your table
- **Loose callers:** value bet thinner, with fewer bluffs. They call too much, so bluffs fail.
- **Loose-aggressive deep-bankroll players:** let them bluff. Check-call with medium and strong hands, and raise strong hands for value. Do not try to out-bluff them. Calling them down needs a real price check (`bluff-catching.md`). 3-bet them for value in position.
- **Experienced regulars:** they respect aggression and will fold to well-timed pressure. They also notice a tight, passive player who folds to river bets, so mix in a few well-priced calls.
- **Write down what each player shows at showdown.** Reads from the log beat reads from a single hand.

## Risk management for one buy-in
- **Payout context (owner, 2026-12-06):** about the top 1/10 of entries are paid (14 places for 140 entries, 20 for 200), so about 90% of the field cashes nothing. Reaching the money is a big step, but paying places are far away for most of the day. Early, chips are worth close to what they cost, so build a stack. The bubble comes at about 1/10 of the field left (about 20 players in a 200-entry field). ICM matters most from about 30 players down to the final table, when a bust costs a lot and the pay jumps are largest. The minimum cash is about 1000 credits (one regular buy-in), so making the money returns a regular entry, and the first pay jump runs from zero to one buy-in. Larger jumps follow later. The first prize is MTT tickets worth roughly 40000-50000 credits (about 40-50 regular buy-ins), so the structure is top-heavy. The payouts between the minimum cash and first are unknown. In a top-heavy structure most of the profit comes from the top few finishes, and a min cash only breaks even. To profit you need to win chips and finish near the top, not just cash. Near the bubble, busting costs the whole entry while surviving returns it, so tighten up marginal calls and use your fold equity against short stacks.
- Early: avoid stacking off with one pair, do not lose chips slowly (small calls out of position), and do not over-fold priced-in spots. Accept some variance where the price is right.
- Near the bubble and at pay jumps: ICM raises the cost of busting. Fold more marginal bluff-catches. Use stacks that are shorter than yours as targets for pressure.
- If you are a short stack late, shove instead of waiting (`L4`).

## What this does not cover
- No chart for push/fold or for 3-bet and 4-bet shoves. Source one from a solver or a published chart (see `profile/study-plan.md`).
- ICM math. Only the places paid (about the top 1/10 of entries) the minimum cash (1000 credits) and the first prize (about 40000-50000 credits) are known. The payouts in between are not.
- Opponent-specific numbers. This is a framework for you to fill with reads.
