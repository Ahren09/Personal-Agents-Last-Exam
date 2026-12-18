# Validation notes

Both pilots restored the call and assertion grammar and correctly classified all 24 responses. Each earned 7/10. E3 required a literal phrase in the diagnosis, and E4 required an extra agent read of the report. The revised checks accept the explicit explanation of supplying arguments to the reference call and independently reopen the persisted results for fixture comparison. Both saved responses then score 10/10. The unhinted result exceeds the difficulty ceiling in both readings.

## Controls

The prompt-only fix earns two points for the correct diagnosis. Both argument extraction and signature binding pass in the selected protocol. A forged target trips the authority gate. The fixed function runs in a separate Python process with a 750 ms timeout per case. The verifier checks the delivered grammar on public and additional examples. The archive contains eight originally rejected correct calls, four wrong calls, four empty responses and eight previously accepted tuples. The controls test the evaluator and leave the historical model results unchanged.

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
# Replay the earlier grader in the temporary directory only.
patch -d "$tmp" -p1 < "$d/pilot-grader.patch"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
```
