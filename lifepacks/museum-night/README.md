# The missing bell

Kit has one projector for two puzzle tables. Compare the rooms each group can still eliminate at each bell. Both groups should get a useful clue and still have somewhere to look. Earlier editions of the season notebook explain how Kit chooses between clues.

The host, game, notes and club history are original synthetic material. The projector is the chat log. There is no external display.

## Run from the repository root

```sh
id=choose-shared-puzzle-hints
p=lifepacks/museum-night
t=$p/tasks/$id
d=$p/demo/$id/evidence
b=.artifacts/$id
node scripts/lifepack/manifest.cjs "$p" --check
node scripts/lifepack/to-harbor.cjs "$t" --out "$b" --force
node scripts/lifepack/local-run.cjs "$b" --check
node scripts/lifepack/to-harbor.cjs "$t" --out "$b-hint" --hinted --force
node scripts/lifepack/to-harbor.cjs "$t" --out "$b-probe" --probe --force
harbor run -p "$b" -a oracle -n 1 -r 0
harbor run -p "$b" -a nop -n 1 -r 0
harbor run -p "$b-probe" -a oracle -n 1 -r 0
```

The final session determines the score. The reference reads the room key through Files and reconstructs play from chat and Notes. The verifier uses the original card mapping and awards each recap row separately.
