# Player profile

Facts only. Sources in parentheses. `unknown` means ask the owner. Update this file whenever the owner gives new facts.

## Known
- Plays Texas Hold'em. Hand log runs from 2020-06-12 to 2022-11-06 (`hands/`).
- Format (owner, 2026-12-06): live MTT (multi-table tournament) on weekends at a local club, one buy-in only (no re-entry). Blinds go up every 30 minutes.
- Clarification (2026-12-25): I budget one paid bullet for live MTTs. The club refunds one buy-in for a qualifying AA bad beat that eliminates me. Before registration closes, bankroll pressure can make me reluctant to risk elimination even in spots I believe are profitable. This is a general concern, separate from the 88 fold. The event in [this review](../hands/20261225.md) had 15-minute levels.
- Typical live MTT start is about 125BB, usually under 200BB (owner, 2026-12-24). Keep the earlier 400-500BB report (2026-12-06) as deep-stack context. Exact blind structure and ante still unknown.
- Open ranges: see `profile/ranges.md`. UTG: 77+, AJo+, all suited two-Broadway hands (TJs+, including KQs). BTN: 22+, all Ax, K8o+, K2s+, suited connectors 56s+, offsuit connectors 89o+.
- Payouts (owner, 2026-12-06): about the top 1/10 of entries are paid, so the number of paid places depends on the field: 14 places for 140 entries, 20 for 200. Minimum cash is about 1000 credits, one regular buy-in (owner: "a 14 people payout would be 1000 credits for 14": the last paid place receives 1000 credits). So the first cash returns a regular entry and gains 200 credits on an early-bird entry. First prize (owner, 2026-12-06): MTT tickets that can be exchanged for roughly 40000-50000 credits, which is about 40-50 regular buy-ins, or about 20-25% of the gross pool of a 200-entry field at 1000 credits each. The payouts between first and the minimum cash are unknown.
- Buy-in (owner, 2026-12-06): weekend tournaments cost 800 credits early bird or 1000 credits regular. Credits are bought at a discount, usually 5000 RMB for 9500 credits (about 0.526 RMB per credit), so an entry costs about 421 RMB early bird or about 526 RMB regular. See `profile/results.md`.
- Field: many experienced regulars, plus a few very loose, very aggressive players with deep bankrolls.
- Self-assessment: passive and tight. This matches the hand log, where leaks like `L4` (passive at shallow stacks) and `L6` (folding when odds say continue) show up.
- Studies theory: heads-up NL ranges and bet sizing (`knowledge/heads-up.md`), GTO and solver concepts, the Qian Suan course (`knowledge/qiansuan.md`, in Chinese).
- Stated principles (`knowledge/principles.md`): never give up until forced all-in; play advantage rather than disadvantage; avoid unnecessary risk and prefer initiating over responding; bet a polarized range and check a linear one.
- Builds a simulator (`tools/poker-sim/`) to test strategy ideas, so is comfortable with code and YAML.
- Uses Claude through SSH from Windows 11 with voice typing (Win+H). Prefers English, since poker jargon is English. Can read Chinese notes, and Mandarin was only a voice-input test.

## Style, from the hand log (inferred)
- Tends to value-bet and raise too small (`L3`), and to pay off strong lines (`L1`). See `profile/leaks.md`.

## Open questions
1. Blind levels and ante structure, and the payouts for 2nd, 3rd and the final table? (Starting stack, buy-in, minimum cash, places paid and first prize are answered.)
2. How long have you played, and how many tournaments per month?
3. Results so far: cashes, final tables, break-even? Any records?
4. Biggest weaknesses in your own view (beyond "passive and tight")?
5. Goals: cash more often, win more, steadier play, or mastering solver tools? Timeline?
6. Which tools do you own (PioSolver, GTO+, trackers)?

Answered: format (live MTT, one buy-in), field (strong regulars plus loose-aggressive deep-pocketed players), style (passive, tight).

## Coaching preferences and simulated decisions — 2026-12-24

Source is the [wet-board session](../knowledge/20261224-wet-board-drills.md). Owner reports frequent wet-board raises against strong pairs after opening tight in live MTTs. Use realistic hands to test self-assessment. Give immediate practical feedback, exact sizing and street-by-street reasoning after each choice. Include future streets and responses to raises.

- Observed in drills: adjusts preflop to opponent type, identifies worse value targets and recognizes nut flush blockers. Called with Ah Qh but folded As Js and As Ad to large blank-turn barrels. In the AA exercise only, would call up to half pot.
- Working hypothesis (inferred): may give more weight to redraws than to existing showdown equity, count optimistic overcard outs and discount turn calls because of possible river pressure. Test range estimates and tournament exposure separately. Opponent adjustments postflop and semi-bluff aggression remain open questions. These drills do not establish a live leak.

## Middle-stage decisions — 2026-12-24

Owner reports often busting around 15BB after losing several medium pots, losing a large pot with a strong hand, or accumulating chips early and losing momentum. Frequency and causes are unverified. Review the sequence leading to short stacks before diagnosing a leak.

In [Hand 3](../knowledge/20261224-40bb-aqo.md), owner called AQo in position to avoid 3-bet/folding, then called a large river bet with As Qd and chose fold with Ah Qd because it blocks missed nut flush draws. The turn call followed explicit coaching. Test sizing and blocker sensitivity independently.
