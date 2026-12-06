# Raise sizing to deny a draw

Source: the owner's own derivation in `hands/20210627.md` (BTN A6o). Related hand lessons: `20210703#1`, `20210717#1`, `20211218#1`. Leak: `L3`.

## Idea
When you raise a strong made hand against a draw, make the draw's price worse than its odds, so calling is a mistake.

## Formula
Let `P` be the pot before your raise, `B` the bet you face, `R` the total amount you raise to, and `T:1` the odds against the draw hitting.

The caller pays `R-B` to win about `P+R`. The call is a mistake for the draw when `(P+R):(R-B) < T:1`.

Solving for `R`:

```
P + R < T*R - T*B
R > (P + T*B) / (T - 1)
```

With `T = 4`: **R > (P + 4B) / 3**

Worked example from the source hand: P = 48k, B = 9k, so R > (48 + 36) / 3 = 28k, roughly 3 times the original bet.

## When to use which T
- `T = 4` fits one card to come: a flush draw on the turn is 9 outs of about 46 cards, about 4:1 against.
- With two cards to come (a flop all-in), the same draw is much closer to even money, roughly 2:1. A raise cannot realistically price that out, so shoving is the better way to deny it.
- The source note says `n` should usually be no more than 4.

## Caveats
- Ignores implied odds. A deep stack makes the draw's real price better, so raise more.
- Ignores the cases where the caller has other outs, or a made hand that beats you.
- Assumes you want to get the money in. If you would rather fold to a re-raise, weigh that too.
- Check whether the `P` in the source example already includes the bets. The derivation is the owner's, and it is worth confirming with a solver sample.

## Practice
In each review of a strong hand against a draw, write the formula size next to the played size (see `profile/study-plan.md`).
