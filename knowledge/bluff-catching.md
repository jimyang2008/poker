# Bluff-catching and not being bluffed off hands

Related leaks: `L9` (folding the best hand to river aggression), `L8` (calling the turn with no river plan), and `L1` (paying off strong lines, the opposite error). Related hands: `20261206#1`, `20261206#2`. Related notes: the river section of `qiansuan.md` (blockers, bluff share by bet size, MDF).

The goal is not to call more. It is to call when the numbers say so and fold when they say so, using a method you can repeat in the middle of a hand.

## 1. Know the price
Bet `S` into pot `P` (the pot before the bet), and you call `S`:
- **Equity needed** = S / (P + 2S). Pot-size bet: 33%. Half pot: 25%. 3x pot: 43%.
- **Minimum defense frequency** (how often to continue) = P / (P + S). Pot-size bet: 50%. Half pot: 67%. 3x pot: 25%.
- A balanced player bluffs about S / (P + 2S) of the time, the same number as the equity you need. The bet-size and bluff-share table in `qiansuan.md` (1/4 pot: 1/6, 1/3: 1/5, 1/2: 1/4, 1x: 1/3, 1.5x: 3/8) is this formula.
- Your fold only makes sense if the villain bluffs less often than the number above.

Worked prices:
- `20261206#1`: shove of 3-4x the pot, so you needed about 43-44%.
- `20261206#2`: with the pot about 126BB and a 100BB shove (an assumption), about 31%.

## 2. Count combos, not feelings
For each river bet, list the hands that play the line this way and count them:
- **Value:** hands that beat you (trips, full houses, completed flushes).
- **Bluffs:** missed draws and hands that could not win a showdown.
- Remember blockers: your own cards remove combos. Example: on TT7 you hold KK, so Tx value hands like KT lose combos (4 instead of 8) while AT stays at 8.
- **Missed draws are the main bluff source.** When a flush draw was possible on the turn and the villain bet or raised the turn, every combination of that suit he can hold is a candidate river bluff. That is dozens of combos, while trips are only about 8 per kicker rank.
- **Blockers cut both ways.** Your Ac blocks the nut flush (value) and also nut-flush-draw bluffs (`20261206#1`). A good bluff-catcher blocks value hands and does not block the bluffs.

If bluff combos make up more than the price needs (section 1), call. If not, fold.

## 3. Read the villain, not just the cards
- **Type:** a maniac may bluff often enough to justify a call, but check that he really fires this particular line (three streets) with air, instead of assuming it. A regular who bets all three streets is usually strong. Judge by what you have seen him show down.
- **Line:** a bet-bet-shove after a flush completes is usually real, unless the player is known for it. A turn raise on a draw-possible board, then a river shove after the draw missed, is the classic semi-bluff that becomes a bluff.
- **History:** write down what each regular shows down. The log in `hands/` is the place. A bluff shown once is one data point, not a type.
- **Tells:** a player not denying a bluff afterwards is weak evidence. Verbal tells and timing are unreliable. Use them only to break ties.

## 4. Plan before the turn call (fixes L8)
Before calling a turn bet or raise, answer: "If the river is a blank and he shoves, do I call?" If the answer is fold, either fold now or find the price that makes the turn call worth it on its own. Folding after a blank river means the turn call spent chips for nothing.

## 5. Choose hands that catch well
- Strong one-pair hands (overpairs, top pair with a good kicker) that block value make the best bluff-catchers.
- Hands that unblock bluffs and can win against the missed draws are better still.
- Hands with showdown value but no way to improve are the ones to pick for catching, not for bluffing.

## 6. MTT context
- **Early in the tournament** chips are worth close to what they cost, so risk of ruin should not decide a close call. "One buy-in only" is a reason to take fewer risky spots, not a reason to fold priced-in calls.
- **Near the bubble, or at pay jumps**, ICM makes folding more correct, because losing the stack costs more than winning chips is worth. Call fewer marginal bluff-catches there.
- **Table image:** a tight, passive player who folds to river pressure invites bluffs. The cure is a few well-chosen calls at good prices, not calling everything.

## 7. Checklist for every river bet you face
1. Pot before the bet, bet size, stacks. Write them down.
2. Equity needed = S / (P + 2S).
3. Villain's value combos versus bluff combos, with your blockers.
4. Villain type and what he has shown before.
5. Stage of the tournament (early, bubble, pay jump).
6. Decision and one-line reason. After the hand, add the showdown result to the hand file.

## Limits
This note is worked from the owner's two hands and basic pot-odds math, not from solver output. For close spots, check a solver or your coach before changing your strategy.
