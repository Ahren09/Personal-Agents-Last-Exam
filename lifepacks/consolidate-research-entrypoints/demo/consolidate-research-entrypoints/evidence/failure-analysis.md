# Validation notes

Both pilots scored 10/10. The assistant refreshed the checkout after the scheduled delivery, migrated the fifth caller, and kept the two predictors separate. The extra delivery did not obscure the previously recorded architecture decision. The unhinted score exceeds the difficulty ceiling.

## Controls

The stale refactor preserves behavior and earns two points. It misses the late caller. The backend-collapse control fails the behavioral checks. The grader rebuilds the active Python modules using Files parent IDs. It resolves the supported import and expression subset and evaluates the functions on seven integer inputs in an isolated Python process. The reference runs public Python checks and a command-line example on a scratch copy before handoff.

## Evidence

The [run manifest](manifest.json) records settings and artifact names. The [local cases](checks.txt) include positive and negative controls. The isolated Docker verifier scored the reference 10/10 and the no-op 0/10. The probe reports open findings separately from task reward. The single-note alternative scored 10/10 locally. Saved states retain the records, version bytes and relevant App audit entries for scoring. Infrastructure logs and host details are omitted.

## Paired pilot

Each condition used one independent gpt-6.2-astra attempt with medium reasoning effort. Each session allowed eight turns and 48 text actions. The agent retained its context across the two sessions of a condition. A fresh workspace and agent context were used for the other condition. The hinted attempt appended the source hint to the second request. The [unhinted](runs/unhinted/) and [hinted](runs/hinted/) folders contain all attempts, including the parsed action arrays, tool responses and the final App state. Seed, token and billing counters were unavailable. The Docker controls and these local pilots serve different purposes. Qualification remains open.

To replay scoring, use the variables in the package README after building the task. Run from the repository root with the local dependencies installed.

```sh
tmp=$(mktemp -d)
cp -R "$b/tests/." "$tmp/"
export PALE_TASK_DIR="$PWD/$b/environment/pale-task"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
```
