# Hand entry template

One file per session, named `YYYYMMDD.md`. Several hands per file, each under its own `##` heading. After writing, add an entry to `hands/index.yaml`.

```
## <position> <hero cards> <SB/BB(/ante)> [<stack>]
* Villain: <position, type if known, stack if known>
* PREFLOP
  * <actions, one per line, with chip amounts>
* FLOP: <cards>
  * <actions>
* TURN: <card>
  * <actions>
* RIVER: <card>
  * <actions>
* SHOWDOWN: <who showed what, who won>

* WHO CALLS? (before any river bet or raise: which worse hands call, which better hands call?)
* ANALYSIS: <ranges, pot odds or sizing math>
* LESSON: <one sentence the owner would act on next time>
* LEAK: <L-ids from profile/leaks.md, or "new: <description>">
```

Notes:
- Leave out lines that don't apply. Write `unknown` for what you don't know, and never guess.
- The WHO CALLS? line targets the most expensive recurring mistake (see `L2` in `profile/leaks.md`).
