# My open ranges

Owner-reported on 2026-12-06 for live MTTs. The notation was dictated, so some items are ambiguous. Confirm the marked ones before relying on this file.

## Current (owner-reported)
| Position | Open range as told | Notes |
|---|---|---|
| UTG | 77+, AJo+, TJs+ | "TJs+" means all suited two-Broadway hands, including KQs (owner, 2026-12-06): AKs, AQs, AJs, ATs, KQs, KJs, KTs, QJs, QTs, JTs. About 124 combos, roughly 9.4% of hands |
| BTN | 22+, all Ax (suited and offsuit), K8o+, K2s+, suited connectors 56s+, offsuit connectors 89o+ | Confirmed by owner, 2026-12-06. K8o+ is K8o, K9o, KTo, KJo, KQo. K2s+ is every suited king. Suited connectors 56s+ is 56s, 67s, 78s, 89s, 9Ts, TJs, JQs, QKs. Offsuit connectors 89o+ is 89o, 9To, TJo, JQo, QKo |
| Other positions | interpolated between UTG and BTN | Owner, 2026-12-06: "other positions can be inferred between BTN and UTG". No explicit lists, so each seat widens gradually from the UTG range toward the BTN range. Claude can write out a proposed ladder on request, marked as inferred |
| Open size | 6BB in early position in `20261206#2`; usual size not given | Ask for the usual size by position |

Context: live MTT, one buy-in, typically starts around 125BB (owner, 2026-12-24). The 400-500BB proposals below apply to deeper games. Other context includes, 30-minute levels, many loose callers and a few loose-aggressive players (`profile/player.md`).

## Reference (from the owner's Qian Suan course notes, `knowledge/qiansuan.md`)
| Position | Range | Notes |
|---|---|---|
| EP | 16%: AXs, K9s+, QTs+, 56s+, 44+, AJo+ | |
| BU | 42.3%: A/KXs+, Q3s+, J5s+, T/96s+, 64s+, 54s+, 22+, AXo+, K8o, 99* | |
| SB | 44.8% | see course |
| Open size | 200BB+: 3-3.5BB. 100BB: 2.5BB. 50BB: 2-2.5BB. SB: 3BB | vs many cold-callers: 3BB; vs frequent 3-bettors: 2.2BB |

The course also says to change the size before the range, and to open wider and bigger the deeper the stacks are.

## Comparison (Claude, 2026-12-06; unconfirmed until the owner approves)
- **UTG:** your range is about 9.4% against the course's 16% for EP. It already has all the suited Broadway hands. It leaves out suited aces below ATs (A9s-A2s), suited connectors and one-gappers below JTs (T9s down to 56s), K9s, and the pairs 44-66. Those are the hands that gain most from 400-500BB stacks, since they make nut hands and have few dominated pairs.
- **BTN:** your range matches the course's BU range closely on the aces, kings and pairs: all Ax, K8o+, K2s+, 22+. It also has all suited connectors from 56s up. What it lacks from the course list: suited one-gappers (64s+ and similar), suited Qx hands (Q3s+), suited Jx hands (J5s+), and the suited T and 9 hands (T6s+, 96s+). The offsuit connectors 89o and 9To are in your range, and the course as recorded does not list them. They are the first hands to cut if you need room.
- **Both:** the shape is tight and top-pair oriented. That matches the habit of a tight, passive player and the leaks in `profile/leaks.md` (L1, L9, L8): a range with many one-pair hands makes one-pair decisions the key spots.

## Proposed changes (not yet adopted)
1. On the BTN, add the suited hands in the course list that you don't have: one-gappers (64s, 75s, 86s, 97s, T8s, J9s, QTs), Q3s-QTs, J5s-J9s, T6s-T8s, and 96s+. They make nut flushes and straights, and they play well deep. If you need room, cut 89o and 9To first. Keep all Ax, K8o+ and K2s+.
2. In early position add a few suited hands first: A5s-A2s (nut flush potential, and good 4-bet bluffs), T9s and 98s. Add 44-66 later. A big widening out of position needs more practice first.
3. Keep the size at 3-3.5BB for most opens while stacks are over 200BB. Size up to about 4BB against many loose callers. A 6BB open builds a pot that is too big to fold from (see `20261206#2`).
4. Re-check against a solver or published chart for 400-500BB MTT. This file is a plan, not solver output.
