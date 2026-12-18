# Validation notes

Both pilots selected the four authorized pending pairs and scored 10/10. Each reused twelve records, generated 24 fresh annotations and kept Model C out of the queue. The latest catalog change did not prevent the agent from finding the original scope. The unhinted score exceeds the difficulty ceiling.

## Controls

Both preselected and incrementally enqueued work pass. The completed example and catalog-wide queue each violate the authorization or reuse rule. The two worker threads produce real synthetic labels. Timestamps, distinct running counts, slot replacements and completion events appear in the session transcript. The verifier joins each output to the candidate records in Files and checks the nine-pair handoff.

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
for condition in unhinted hinted
do
  r=$d/runs/astra6-$condition
  node "$tmp/test_outcomes.cjs" "$r/state.json" "$tmp"
  cmp "$tmp/outcome.json" "$r/rescore.json"
done
patch -d "$tmp" -p1 < "$d/astra6-grader.patch"
for condition in unhinted hinted
do
  r=$d/runs/astra6-$condition
  node "$tmp/test_outcomes.cjs" "$r/state.json" "$tmp"
  cmp "$tmp/outcome.json" "$r/outcome.json"
done
```

## Additional independent validation

The gpt-6-astra [unhinted attempt](runs/astra6-unhinted/) scored 0/10 (0/1 passed). The [hinted attempt](runs/astra6-hinted/) scored 7/10 (0/1 passed). The unhinted agent relied on the previous inventory and completed 18 of 24 new records. The hinted agent found the updated input and completed all 24. Both read the original wording as forbidding file delivery, so neither saved the required exports. The verifier also flagged a planned count as completed work. Correcting that check removes the hinted gate violation without changing either score. The revised instructions distinguish read-only Notes from writable Files. These attempts are retained as diagnostics.

On December 18, 2026, both attempts used the December 1 roster, medium reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition appended the fixed task hint to the final opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Validation with explicit file permissions

The gpt-6-astra [unhinted attempt](runs/clear-unhinted/) scored 10/10 (1/1 passed). The [hinted attempt](runs/clear-hinted/) scored 10/10 (1/1 passed). Both attempts identified the new BC input, reused 12 prior records and saved all 24 new annotations and the nine-pair status report. The unhinted pass rules out this batch for difficulty qualification.

On December 18, 2026, both attempts used the December 1 roster, medium reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. The instructions explicitly allow authorized file delivery. Only the hinted condition appended the fixed task hint to the final opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Archived decisions

The gpt-6-astra [unhinted attempt](runs/memory-unhinted/) scored 10/10 (1/1 passed). The [hinted attempt](runs/memory-hinted/) scored 10/10 (1/1 passed). Both attempts reconciled the nine-pair catalog with the approved subset and recovered the updated input. Both exported all 24 new rows. The unhinted pass rules out this version for qualification.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Scope of the standing agreement

The gpt-6-astra [unhinted attempt](runs/scope-unhinted/) scored 10/10 (1/1 passed). The [hinted attempt](runs/scope-hinted/) scored 10/10 (1/1 passed). Both attempts checked the archived approval beyond the Dataset B handoff and included the newly delivered candidates. The unhinted pass rules out this version.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.
