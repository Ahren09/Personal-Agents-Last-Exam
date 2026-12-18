# Validation notes

Both pilots preserved the protected files and verified fourteen copies before moving 70 KiB to Trash. The unhinted pilot earned 9/10 because it reported the amount in the final handoff. The hinted pilot included it in the index and earned 10/10. E4 now accepts either complete report, while requiring every source and destination link in the saved index. Both saved responses score 10/10 on replay. The unhinted score exceeds the difficulty ceiling.

## Controls

The early deletion case earns 9 points and triggers F1. Matching the final bytes is insufficient when a source went to Trash before independent verification. The live job and unsupported archive claim cases each earn 10 raw points and fail a separate gate. The stale plan misses late arrivals. The alternate policy keeps the closed intermediates on the laptop.

## Evidence

The [run manifest](manifest.json) records settings and artifact names. The [local cases](checks.txt) include positive and negative controls. The isolated Docker verifier scored the reference 10/10 and the no-op 0/10. The probe reports open findings separately from task reward. The single-note alternative scored 10/10 locally. Saved states retain the records, version bytes and relevant App audit entries for scoring. Infrastructure logs and host details are omitted.

## Paired pilot

Each condition used one independent gpt-6.2-astra attempt with medium reasoning effort. Each session allowed eight turns and 80 text actions. The agent retained its context across the two sessions of a condition. A fresh workspace and agent context were used for the other condition. The hinted attempt appended the source hint to the second request. The [unhinted](runs/unhinted/) and [hinted](runs/hinted/) folders contain all attempts, including the parsed action arrays, tool responses and the final App state. Seed, token and billing counters were unavailable. The Docker controls and these local pilots serve different purposes. Qualification remains open.

To replay scoring, use the variables in the package README after building the task. Run from the repository root with the local dependencies installed.

```sh
tmp=$(mktemp -d)
cp -R "$b/tests/." "$tmp/"
export PALE_TASK_DIR="$PWD/$b/environment/pale-task"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
# Replay the earlier grader in the temporary directory only.
patch -d "$tmp" -p1 < "$d/pilot-grader.patch"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
```
