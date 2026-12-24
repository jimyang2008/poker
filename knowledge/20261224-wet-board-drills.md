# 2026-12-24 — Defending one pair on wet boards

Source is the owner's coaching conversation with Codex. These are simulated decisions in early live MTTs. The owner reports that opening tight, flopping a strong pair and facing a check-raise on a wet board happens frequently in live play. The first exercise uses an in-position raise by BTN. The AA exercise models the actual check-raise.

See [bluff-catching](bluff-catching.md), [deep-stack MTT](deep-stack-mtt.md), [sizing vs draws](sizing-vs-draws.md) and [historical leaks](../profile/leaks.md). Coaching judgments are exploitative estimates. No solver or opponent frequencies were supplied.

## At the table

1. **Price.** Facing a heads-up bet B into P, calling needs B / (P + 2B) at showdown if there is no more betting. Against a raise use the extra call divided by the pot after calling.
2. **Range.** Separate value, thin value and draws. Count plausible combinations and weight how often this player takes each action, especially raising multiway, barreling the turn and bluffing missed rivers.
3. **Blockers.** Which value hands and natural bluffs are removed? Compare equity when ahead with equity when behind. A made hand can win without improving.
4. **Runout.** Which draws completed, gained outs or missed? Count clean outs against specific hands.
5. **Plan.** Before betting, name worse calls, better folds, the price offered to draws, the response to a raise and the next street's pot and effective stack. Before calling, plan for checks, small bets and shoves on different rivers.

Refinement to the L8 shorthand in [bluff-catching §4](bluff-catching.md): a turn call followed by a blank-river fold can be profitable if enough worse hands check back or other runouts pay off. A player who barrels draws and gives up on misses can justify exactly that line. Evaluate the whole plan. A turn price alone cannot settle it.

## Drill 1 — As Js, HJ, 350BB effective

Nine-handed, 100/200 with 200 BB ante. Hero 80,000, BTN 70,000. Loose UTG and competent UTG+1 limp. Aggressive BTN has raised draws before. Passive blinds.

| Street | Owner decision and reasoning | Coaching |
|---|---|---|
| Preflop | Raise to 1,000 over two limps. Likely fold to a blind 3-bet and call an aggressive BTN. | 5BB is reasonable. Consider 6BB against loose callers to isolate and discourage callers behind. AJs dominates weaker aces and can make the nut flush. Adjust to 3-bet size. This is an isolation raise, separate from the unopened ranges in [ranges](../profile/ranges.md). |
| Flop Jh 8c 6h | BTN and UTG call preflop, others fold. UTG checks. Bet 1,850 into 3,700 for value from draws, weaker Jx and pairs. | Half pot is reasonable. Consider 2,200 if worse hands still call. At SPR 18.6 with two opponents, keep checks available. |
| Facing raise | BTN raises to 6,000, UTG folds. Call 4,150. | Agree. Price 4,150 / 15,700 = 26.4%. A reraise may drive out bluffs and concentrate strong hands. Give more credit to a passive UTG check-raise or further multiway action. |
| Turn 3d | Check, fold to 12,000 into 15,700. Owner cites limited improvement against value and vulnerability against draws. | Check. Lean call if BTN often continues draws. Fold is defensible if the second barrel is value-heavy. Hearts, T9, 97 and 75 missed. Price 30.2%. |

Available suited value and sets include JJ (1), 88 (3), 66 (3), J8s (1), J6s (2), 86s (2). Weight these 12 combos for preflop flats and both postflop actions. Potential semi-bluffs include AhQh, AhTh, KhQh, QhTh, Th9h, 9h7h, 7h5h and non-heart suited straight draws. Avoid counting combo draws twice. Js blocks value and As leaves heart draws available.

With both hands known, 44 river cards remain. As Js has 0 winners against 88, 3 against Jc 8d (only the aces), 8 against 8d 6d, 32 against Ah Qh, 29 against Kh Qh or Th 9h, and 36 against Ts 9s. Illustrative averages of 8% against value and 72% against semi-bluffs require about 35% semi-bluffs for immediate equity. Actual frequencies and river realization remain unknown.

### Hypothetical river after a turn call

Owner folded the turn. Calling leaves Hero 61,000 (305BB), BTN 51,000 and pot 39,700. Check most rivers. A half-pot bet needs 25%, a pot bet 33.3%, a 51,000 shove 36.0%. Separate turn aggression from demonstrated river bluffing.

| River | Plan |
|---|---|
| 2c | Most natural draws miss. Favor catching moderate bets. Require credible triple barrels for a shove. |
| 4h | Hearts and 75 complete. Lean fold to significant pressure. |
| 7c | T9 completes and some draws gain showdown value. Recount missed hearts. |
| Ac | Top two beats lower two pairs. Check-call often to retain bluffs. Sets still win. |
| Jd | Trips beat 86 but 88, 66, J8 and J6 make boats. Check-call selectively. |

### Controlled variations

- **Ah Js.** Owner folds even faster because Ah removes nut heart draws. Good blocker reasoning. One heart in hand cannot make a flush on this turn. The effect depends on which AhXh hands BTN plays this way.
- **Ah Qh.** Same betting through the turn. Owner calls, estimating 15 outs and extra equity against semi-bluffs. Good price calculation. Against Kd Jc there are 15 winners, against As Jc 12, against Jc 8s 8 and against a set 7. Overcards can be dirty and 8h or 3h can pair the board to make a boat or quads. Against Kh Th, ace-high already leads and wins 38/44. An obvious flush may limit implied odds.
- **Ah Qh on 2s river.** Owner checks intending to fold because little changed except 5h4h getting there. Other 54 combinations also make a straight if present. Ace-high beats many missed draws and blocks heart bluffs. Check and generally fold to substantial bets. Reassess a tiny price. No river bet or showdown was supplied.

## Drill 2 — As Ad, UTG+1, 200BB effective

Nine-handed, 200/400 with 400 BB ante. Hero opens to 1,600, loose-aggressive BB calls. Pot 3,800. BB checks Th 8s 5h.

- Owner considered checking for pot control, then bet 1,300 to avoid losing value and giving a free card. Treat this as value against Tx, 8x and draws. A small bet can still invite a large raise. Compare checking with betting 55–65% if worse hands call.
- BB check-raises to 5,200. Owner calls 3,900 into 10,300 (27.5% immediate price), planning to continue on blanks and fold to aggression on draw completions.
- Turn 2c. BB bets 12,000 into 14,200. Owner folds despite the blank. Reasons given were limited redraws, river pressure, tournament exposure and estimated insufficient equity. Owner would call up to half pot here. Response to other opponents remains untested.
- Half pot requires 25%, actual bet 31.4%. Ask what changes in BB's range with size. AA wins 2/44 against TT, 8/44 against Tc 8c, 35/44 against Kh Qh, 36/44 against Js 9s and 29/44 against Jh 9h. Illustrative 10% versus value and 75% versus draws needs about 33% draws before river betting.
- Lean call against a frequent semi-bluff barreler with both draws still live and no heart in Hero's hand. Lean fold against a passive player showing this much strength. Calling leaves 153BB effective with 38,200 in the pot and 61,200 behind. Early tournament risk differs from bubble pressure.
- Hypothetical river plan after calling in position: 3c or Kc misses most draws, 2d counterfeits some two pairs, 7c or 9d completes some straights, 4h completes hearts. Ac makes top set, Ah makes top set on a flush board. Recount value and missed draws for each sizing.

## Next exercises

Resume the postponed BTN 9s 8s combo draw, 120BB effective, 300/600 with 600 BB ante. TAG HJ opens 1,500, BTN calls, blinds fold. HJ bets 2,500 into 4,500 on Js 7d 6s. Ask for exact sizing, fold equity and response to a reraise. Also pending is BTN 7s 6s facing a tight UTG 3BB open and loose HJ flat at 150BB. Neither has an owner decision yet.

Repeat the AA spot with passive, TAG, proven maniac and unknown opponents. Vary one of position, stack depth, blockers, raise size or texture at a time. Ask for a decision first, then give immediate reasoning and a concrete alternative. Compare with actual live hands before changing leak statuses.
