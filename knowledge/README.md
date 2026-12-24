# Knowledge index

Theory notes. Check here before answering a theory question, and add new theory as a new file listed below.

| File | Language | Topic | Summary |
|---|---|---|---|
| `principles.md` | English | Personal principles | Never give up until forced all-in. Play advantage over disadvantage. Initiate rather than respond. Bet polarized, check linear. How to play a pair |
| `heads-up.md` | English | Heads-up NL, 100bb | BTN/SB open 2.25x with 84%. BB defends 75% vs 2.25x, with 3-bet and call ranges vs 2.5x. 4-bet bluffs. Postflop tips: consistent sizes, non-equity bluffs, river sizing, bet size by position and opponent type |
| `middle-pair.md` | English | Pairs 55-99 | What to weigh (position, players, actions). One SB example: call a raise if no high card on the flop, otherwise fold |
| `qiansuan.md` | Chinese (中文) | Qian Suan course notes | Learning framework. Preflop: open ranges and sizes by position and stack, limp, 3-bet, squeeze, equity realization, defense vs 3-bet. Postflop: c-bet by board texture and position, SPR, 3-bet pots, multiway, turn and river play, blockers, solver learning workflow |
| `bluff-catching.md` | English | Bluff-catching | Price math (equity needed, MDF), combo counting with blockers, missed draws as the main bluff source, villain types, plan the river before the turn call, MTT/ICM context, a checklist for river decisions. From the owner's two live MTT hands |
| `deep-stack-mtt.md` | English | Deep-stack live MTT plan | Plan by effective stack (over 250BB, 100-250BB, 40-100BB, under 20BB), preflop range fixes, postflop with one pair, exploiting loose and aggressive players, one-buy-in risk. Not solver output |
| `sizing-vs-draws.md` | English | Raise sizing vs draws | Formula R > (Pot + 4*Bet)/3 to price out draws. From the owner's hand 20210627 |
| [20261224-wet-board-drills.md](20261224-wet-board-drills.md) | English | Simulated live MTT decisions | AJs vs BTN raise, Ah blocker, Ah Qh dirty outs, AA vs BB check-raise, sizing thresholds and conditional river plans |
| [20261224-40bb-aqo.md](20261224-40bb-aqo.md) | English | Middle-stage live MTT drill | CO versus HJ at 40BB, flat vs 3-bet, river blockers and reviewing losses before 15BB |

## Known gaps
- No push/fold chart (needed for leak `L4`). Source one from a solver and add it as `push-fold.md`.
- No notes on multiway pots in English, on 3-bet pot postflop, or on tournament ICM. Chinese coverage exists in `qiansuan.md` (multiway, 3BP).
- Poker concepts in `qiansuan.md` and `heads-up.md` overlap on postflop sizing. If they disagree, ask the owner which to follow, and write the answer here.
