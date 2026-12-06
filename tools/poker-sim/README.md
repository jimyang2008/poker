# poker-sim

Small Node.js Monte Carlo simulator. A hero strategy (`config/strategy.yaml`) plays against an opponent profile (`config/opponent.yaml`) on a scenario (`scenarios/*.yaml`).

## Run
Paths in `sim.js` are relative to the current directory, so run from this folder. Needs Node and the `js-yaml` package (`npm install js-yaml`). Not tested after the move to `tools/`.

```
cd tools/poker-sim
node sim.js scenarios/fixed.yaml        # one fixed hand
node sim.js scenarios/monte_carlo.yaml  # many random run-outs
node sim.js                             # default Monte Carlo, 50000 hands
```

Hand logs (first 200 hands) go to `/tmp/hands.log`.

## Files
- `config/strategy.yaml`: hero action and size by street and hand class (MONSTER, STRONG, DRAW, AIR).
- `config/opponent.yaml`: opponent frequencies (a LAG profile: play frequency, call, barrel and bluff rates).
- `scenarios/`: `fixed.yaml` (all cards set), `monte_carlo.yaml` (repeats with a fixed flop), `scenario.yaml` (short test).

## Possible uses
See `profile/study-plan.md`: test the draw-denial raise size from `knowledge/sizing-vs-draws.md`.
